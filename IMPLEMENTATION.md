# HomeVault — Implementation Notes

A record of the authentication, deployment, and networking implementation for HomeVault running on a Raspberry Pi 5.

---

## Table of Contents

1. [Overview](#overview)
2. [Authentication](#authentication)
3. [Database — Auth Schema](#database--auth-schema)
4. [API Route Protection](#api-route-protection)
5. [Admin Portal](#admin-portal)
6. [Docker Deployment](#docker-deployment)
7. [HTTPS with Let's Encrypt + DuckDNS](#https-with-lets-encrypt--duckdns)
8. [LAN DNS with dnsmasq](#lan-dns-with-dnsmasq)
9. [Environment Variables](#environment-variables)
10. [Key Decisions & Trade-offs](#key-decisions--trade-offs)
11. [Google Drive Inbox Integration](#google-drive-inbox-integration) *(planned)*

---

## Overview

HomeVault is a single-homeowner document management system built with Next.js 16, TypeScript, SQLite (via Prisma 7 + better-sqlite3), and Tailwind/shadcn UI. It runs self-hosted on a **Raspberry Pi 5** (ARM64) and is accessible from any device on the home LAN at `https://<YOUR_SUBDOMAIN>.duckdns.org`. It can also be deployed to **Railway** (cloud) for shared beta access — see [`docs/railway-deployment.md`](./docs/railway-deployment.md).

```
Browser (Mac/iPhone)
  │  https://<YOUR_SUBDOMAIN>.duckdns.org
  │
  ▼  [dnsmasq on Pi resolves → <YOUR_PI_IP>]
  │
  ▼  nginx:443 (SSL termination, Let's Encrypt cert)
  │
  ▼  Next.js app:3000 (Docker container)
  │
  ▼  SQLite dev.db (bind-mounted from Pi filesystem)
```

---

## Authentication

**Stack:** Auth.js v5 (NextAuth) · Google OAuth 2.0 · PrismaAdapter · Allowlist-based access control

### How it works

1. User visits any page → middleware checks for a valid session
2. No session → redirect to `/login`
3. User clicks "Sign in with Google" → OAuth flow via Google
4. `signIn` callback checks `AllowedUser` table — only pre-approved emails can proceed
5. On first login, if the email matches `ADMIN_EMAIL`, the user's role is set to `admin`
6. Session is persisted in SQLite via PrismaAdapter

### `src/auth.ts`

```typescript
import NextAuth from "next-auth";
import Google from "next-auth/providers/google";
import { PrismaAdapter } from "@auth/prisma-adapter";
import { prisma } from "@/lib/prisma";

const ADMIN_EMAIL = "admin@example.com";

export const { handlers, auth, signIn, signOut } = NextAuth({
  adapter: PrismaAdapter(prisma),
  providers: [
    Google({
      authorization: {
        params: { prompt: "select_account" }, // always show account chooser
      },
    }),
  ],
  pages: { signIn: "/login", error: "/login" },
  callbacks: {
    async signIn({ user }) {
      if (!user.email) return false;
      const allowed = await prisma.allowedUser.findUnique({
        where: { email: user.email.toLowerCase() },
      });
      if (!allowed) return "/login?error=not_allowed";
      return true;
    },
    async session({ session, user }) {
      session.user.role = (user as { role?: string }).role ?? "user";
      session.user.id = user.id as string;
      return session;
    },
  },
  events: {
    async createUser({ user }) {
      // Auto-promote admin email to admin role on first login
      if (user.email === ADMIN_EMAIL) {
        await prisma.user.update({
          where: { id: user.id },
          data: { role: "admin" },
        });
      }
    },
  },
});
```

### `src/middleware.ts`

The middleware has two layers:

1. **In-memory burst rate limiter** — per-IP, per-minute window. Limits scraping and credential stuffing before auth checks run.
2. **Auth enforcement** — redirects unauthenticated users to `/login`, admin routes require `role: admin`.

```typescript
import { auth } from "@/auth";
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export const runtime = "nodejs"; // required — Prisma/better-sqlite3 need Node.js runtime

// Burst limits: requests per IP per 60-second window
const BURST_LIMITS: Record<string, number> = {
  "/api/documents/upload": 10,  // upload is expensive
  "/api/vault/chat":        20,  // Gemini calls
  "default":                60,  // all other API routes
};

export default auth((req) => {
  const { pathname } = req.nextUrl;
  const isLoggedIn = !!req.auth;

  // ── Burst protection on all API routes ──────────────────────────────────
  if (pathname.startsWith("/api/")) {
    const ip = req.headers.get("x-forwarded-for")?.split(",")[0]?.trim() || "unknown";
    if (!checkBurst(ip, pathname)) {
      return NextResponse.json(
        { error: "Too many requests. Please slow down and try again in a minute." },
        { status: 429, headers: { "Retry-After": "60" } }
      );
    }
  }

  // Public: login page and NextAuth API routes
  if (pathname.startsWith("/login") || pathname.startsWith("/api/auth")) {
    if (isLoggedIn && pathname.startsWith("/login"))
      return NextResponse.redirect(new URL("/", req.nextUrl));
    return NextResponse.next();
  }

  // Require auth for everything else
  if (!isLoggedIn) {
    const loginUrl = new URL("/login", req.nextUrl);
    loginUrl.searchParams.set("callbackUrl", pathname);
    return NextResponse.redirect(loginUrl);
  }

  // Admin-only routes
  if (pathname.startsWith("/admin") || pathname.startsWith("/api/admin")) {
    if (req.auth?.user?.role !== "admin")
      return NextResponse.redirect(new URL("/", req.nextUrl));
  }

  return NextResponse.next();
});

export const config = {
  matcher: ["/((?!_next/static|_next/image|favicon.ico|manifest.json|sw.js|apple-touch-icon.png|icons/).*)",],
};
```

> **Why `export const runtime = "nodejs"`?**
> Next.js middleware defaults to the Edge Runtime, which does not support Node.js built-ins (`node:path`, `node:fs`). Prisma with better-sqlite3 requires the Node.js runtime. Without this export the build succeeds but the server crashes at startup.

---

## Rate Limiting

HomeVault has a two-layer rate limiting strategy for the Railway multi-user beta deployment.

### Layer 1 — In-memory burst limiter (`src/middleware.ts`)

Runs in middleware before auth checks. Tracks requests per IP per 60-second window in a `Map`. Resets on server restart (acceptable since the DB-backed layer handles persistence).

| Route | Limit |
|---|---|
| `/api/documents/upload` | 10 req / IP / min |
| `/api/vault/chat` | 20 req / IP / min |
| All other `/api/*` | 60 req / IP / min |

Returns HTTP 429 with `Retry-After: 60` header when exceeded.

### Layer 2 — DB-backed per-user daily limiter (`src/lib/rate-limit-db.ts`)

Survives server restarts. Tracks counts per user per action per calendar day in the `RateLimit` table. Key format: `{userId}:{action}:{YYYY-MM-DD}`.

| Action | Daily limit |
|---|---|
| `upload` | 200 / user / day |
| `vault` | 200 / user / day |
| `reprocess` | 200 / user / day |
| `api` | 120 / user / day |

API routes call `checkUserRateLimit()` before processing and `incrementUserRateLimit()` after success. Expired rows are purged by `purgeExpiredRateLimits()` (safe to call hourly).

### Build Obfuscation

`next.config.ts` sets `productionBrowserSourceMaps: false` — minified production JS cannot be reverse-engineered back to readable source. Applied automatically to Railway and any production build.

---

## Database — Auth Schema

Auth.js requires four tables for session management. An additional `AllowedUser` table acts as the access control list.

```prisma
model User {
  id            String    @id @default(cuid())
  name          String?
  email         String    @unique
  emailVerified DateTime?
  image         String?
  role          String    @default("user") // "admin" | "user"
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt
  accounts      Account[]
  sessions      Session[]
}

model Account {
  id                String  @id @default(cuid())
  userId            String
  type              String
  provider          String
  providerAccountId String
  refresh_token     String?
  access_token      String?
  expires_at        Int?
  token_type        String?
  scope             String?
  id_token          String?
  session_state     String?
  user User @relation(fields: [userId], references: [id], onDelete: Cascade)
  @@unique([provider, providerAccountId])
}

model Session {
  id           String   @id @default(cuid())
  sessionToken String   @unique
  userId       String
  expires      DateTime
  user User @relation(fields: [userId], references: [id], onDelete: Cascade)
}

model VerificationToken {
  identifier String
  token      String   @unique
  expires    DateTime
  @@unique([identifier, token])
}

// Access control — only emails in this table can sign in
model AllowedUser {
  id        String   @id @default(cuid())
  email     String   @unique
  name      String?
  addedBy   String?
  createdAt DateTime @default(now())
}
```

### Prisma 7 adapter setup (`src/lib/prisma.ts`)

Prisma 7 with the `prisma-client` generator requires the `PrismaBetterSqlite3` adapter — you cannot call `new PrismaClient()` without passing an adapter.

```typescript
import { PrismaClient } from "@/generated/prisma/client";
import { PrismaBetterSqlite3 } from "@prisma/adapter-better-sqlite3";
import path from "node:path";

const globalForPrisma = globalThis as unknown as { prisma: PrismaClient | undefined };

function createPrismaClient() {
  const dbPath = path.join(process.cwd(), "dev.db");
  const adapter = new PrismaBetterSqlite3({ url: `file:${dbPath}` });
  return new PrismaClient({ adapter });
}

export const prisma = globalForPrisma.prisma ?? createPrismaClient();
if (process.env.NODE_ENV !== "production") globalForPrisma.prisma = prisma;
```

---

## API Route Protection

All API routes are protected using two helper functions in `src/lib/auth-helpers.ts`:

```typescript
import { auth } from "@/auth";
import { NextResponse } from "next/server";

export async function requireAuth() {
  const session = await auth();
  if (!session) {
    return { session: null, error: NextResponse.json({ error: "Unauthorized" }, { status: 401 }) };
  }
  return { session, error: null };
}

export async function requireAdmin() {
  const session = await auth();
  if (!session) {
    return { session: null, error: NextResponse.json({ error: "Unauthorized" }, { status: 401 }) };
  }
  if (session.user.role !== "admin") {
    return { session: null, error: NextResponse.json({ error: "Forbidden" }, { status: 403 }) };
  }
  return { session, error: null };
}
```

Usage in any route handler:

```typescript
export async function GET() {
  const { error } = await requireAuth();
  if (error) return error;

  // ... handler logic
}
```

---

## Admin Portal

Accessible at `/admin` (admin role only). Features:

- **User list** — shows all allowed users, whether they have logged in, their role and avatar
- **Add user** — adds an email to `AllowedUser` (pre-approval before first login)
- **Remove user** — deletes from `AllowedUser` and revokes all active sessions
- **Protected route** — both the page (via middleware) and the API (`/api/admin/users`) require admin role

The admin API (`src/app/api/admin/users/route.ts`) guards the primary admin email from deletion:

```typescript
if (normalized === "admin@example.com") {
  return NextResponse.json({ error: "Cannot remove the primary admin" }, { status: 403 });
}

// Also revoke active sessions on removal
const user = await prisma.user.findUnique({ where: { email: normalized } });
if (user) {
  await prisma.session.deleteMany({ where: { userId: user.id } });
}
```

---

## Docker Deployment

The app is built and run on the Pi using a **three-stage Docker build** targeting ARM64.

### `Dockerfile`

```dockerfile
# Stage 1: Install production dependencies only
FROM node:20-slim AS deps
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm ci --omit=dev

# Stage 2: Build the Next.js app
FROM node:20-slim AS builder
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm ci
COPY . .
RUN npx prisma generate
ENV NEXT_TELEMETRY_DISABLED=1
RUN npm run build

# Stage 3: Production runner
FROM node:20-slim AS runner
WORKDIR /app
ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1

# Build tools needed to rebuild better-sqlite3 native bindings at runtime
RUN apt-get update && apt-get install -y --no-install-recommends \
    python3 make g++ && rm -rf /var/lib/apt/lists/*

# Non-root user
RUN addgroup --system --gid 1001 nodejs && \
    adduser --system --uid 1001 nextjs

# Copy standalone build output
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public
COPY --from=builder /app/prisma ./prisma
COPY --from=builder /app/prisma.config.ts ./prisma.config.ts
COPY --from=builder /app/src/generated ./src/generated

# Rebuild better-sqlite3 for the target platform (ARM64)
COPY --from=deps /app/node_modules ./node_modules
RUN npm rebuild better-sqlite3

RUN mkdir -p /app/data/uploads && chown -R nextjs:nodejs /app
USER nextjs
EXPOSE 3000
CMD ["node", "server.js"]
```

> **Why rebuild better-sqlite3?** `better-sqlite3` includes a native C++ addon compiled for a specific CPU architecture. If the build machine (e.g. Mac x86_64) differs from the Pi (ARM64), the binary is incompatible. `npm rebuild` compiles it fresh inside the final container using the target architecture's toolchain.

### `docker-compose.yml`

```yaml
services:
  app:
    build: .
    restart: unless-stopped
    env_file: .env
    volumes:
      - ./dev.db:/app/dev.db          # SQLite DB (bind-mounted from Pi)
      - uploads:/app/data/uploads     # Uploaded files
    networks:
      - homevault

  nginx:
    image: nginx:alpine
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - /etc/letsencrypt:/etc/letsencrypt:ro  # Let's Encrypt certs
    depends_on:
      - app
    networks:
      - homevault
```

> **SQLite file permissions:** The container runs as `nextjs` (uid=1001). The host `dev.db` must have world-write permission so the container can write to it:
> ```bash
> chmod 666 ~/homevault/dev.db
> ```

---

## HTTPS with Let's Encrypt + DuckDNS

Google OAuth requires HTTPS in production. Since the Pi is on a private LAN (no public inbound port), a **DNS-01 challenge** is used instead of HTTP-01.

### Setup steps

**1. Register a DuckDNS subdomain**

Sign up at [duckdns.org](https://www.duckdns.org) and create a subdomain (e.g. `<YOUR_SUBDOMAIN>`). Point it at your Pi's local IP:

```bash
curl "https://www.duckdns.org/update?domains=<YOUR_SUBDOMAIN>&token=<TOKEN>&ip=<YOUR_PI_IP>"
```

**2. Install certbot on the Pi (native, not Docker)**

```bash
sudo apt install certbot python3-certbot-dns-duckdns
```

Or use the manual DNS-01 hook approach:

```bash
# auth hook: /tmp/duckdns-auth.sh
#!/bin/bash
curl -s "https://www.duckdns.org/update?domains=<YOUR_SUBDOMAIN>&token=<TOKEN>&txt=$CERTBOT_VALIDATION"
sleep 10

# cleanup hook: /tmp/duckdns-cleanup.sh
#!/bin/bash
curl -s "https://www.duckdns.org/update?domains=<YOUR_SUBDOMAIN>&token=<TOKEN>&txt=&clear=true"
```

```bash
chmod +x /tmp/duckdns-auth.sh /tmp/duckdns-cleanup.sh
sudo certbot certonly \
  --manual \
  --preferred-challenges dns \
  --manual-auth-hook /tmp/duckdns-auth.sh \
  --manual-cleanup-hook /tmp/duckdns-cleanup.sh \
  -d <YOUR_SUBDOMAIN>.duckdns.org
```

Cert is stored at `/etc/letsencrypt/live/<YOUR_SUBDOMAIN>.duckdns.org/`.

**3. Auto-renewal**

```bash
sudo systemctl enable --now certbot.timer
```

Or add a cron job:
```cron
0 3 * * * certbot renew --quiet && docker compose -f /home/<your-user>/homevault/docker-compose.yml restart nginx
```

### nginx config (on Pi — with HTTPS)

```nginx
upstream nextjs {
    server app:3000;
}

server {
    listen 80;
    server_name <YOUR_SUBDOMAIN>.duckdns.org <YOUR_PI_HOSTNAME>.local <YOUR_PI_IP>;
    return 301 https://<YOUR_SUBDOMAIN>.duckdns.org$request_uri;
}

server {
    listen 443 ssl;
    server_name <YOUR_SUBDOMAIN>.duckdns.org;

    ssl_certificate     /etc/letsencrypt/live/<YOUR_SUBDOMAIN>.duckdns.org/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/<YOUR_SUBDOMAIN>.duckdns.org/privkey.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_ciphers         HIGH:!aNULL:!MD5;

    client_max_body_size 25M;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto https;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";

    location /_next/static/ {
        proxy_pass http://nextjs;
        add_header Cache-Control "public, max-age=31536000, immutable";
    }

    location / {
        proxy_pass http://nextjs;
    }
}
```

### Google Cloud Console setup

In the Google Cloud Console → APIs & Services → Credentials → OAuth 2.0 Client:

- **Authorised JavaScript origins:** `https://<YOUR_SUBDOMAIN>.duckdns.org`
- **Authorised redirect URIs:** `https://<YOUR_SUBDOMAIN>.duckdns.org/api/auth/callback/google`

---

## LAN DNS with dnsmasq

Problem: `<YOUR_SUBDOMAIN>.duckdns.org` is a real public domain that resolves to the Pi's **private LAN IP** (`<YOUR_PI_IP>`). Public DNS returns this private IP — browsers on other networks get no response. We need LAN devices to resolve the domain to the Pi without editing every device's `/etc/hosts`.

### Solution: dnsmasq on the Pi

Install dnsmasq on the Pi and configure LAN devices to use the Pi as their DNS server.

```bash
sudo apt install dnsmasq
```

**`/etc/dnsmasq.d/homevault.conf`:**

```ini
port=53
interface=wlan0
bind-interfaces
no-dhcp-interface=wlan0

# Forward all other queries upstream
server=8.8.8.8
server=8.8.4.4
server=1.1.1.1

# Local overrides — resolve to the Pi
address=/<YOUR_SUBDOMAIN>.duckdns.org/<YOUR_PI_IP>
address=/<YOUR_PI_HOSTNAME>.local/<YOUR_PI_IP>
```

```bash
sudo systemctl enable --now dnsmasq
```

> **`bind-interfaces` is required** — without it, dnsmasq tries to listen on all interfaces including loopback and Docker bridge networks, which conflicts with `systemd-resolved` already running on port 53.

> **Upstream servers are required** — without them, the Pi's dnsmasq can only resolve `<YOUR_SUBDOMAIN>.duckdns.org` and `<YOUR_PI_HOSTNAME>.local`. When Mac/iPhone use the Pi as DNS, all other queries (google.com, etc.) fail, causing browsers to detect DNS problems and refuse to use that server.

### Per-device DNS configuration

On each LAN device, set the DNS server to `<YOUR_PI_IP>` (the Pi's IP):

- **Mac:** System Settings → Network → Wi-Fi → Details → DNS → add `<YOUR_PI_IP>`
- **iPhone:** Settings → Wi-Fi → (network) → Configure DNS → Manual → add `<YOUR_PI_IP>`

Alternatively, add a single line to `/etc/hosts` on the Mac (no DNS server change needed):

```
<YOUR_PI_IP>  <YOUR_SUBDOMAIN>.duckdns.org
```

---

## Environment Variables

**`.env` on the Pi** (at `~/homevault/.env`):

```env
# Database
DATABASE_URL="file:./dev.db"

# Auth.js
AUTH_SECRET="<random 32+ char secret>"
AUTH_URL="https://<YOUR_SUBDOMAIN>.duckdns.org"

# Google OAuth
AUTH_GOOGLE_ID="<client-id>.apps.googleusercontent.com"
AUTH_GOOGLE_SECRET="<client-secret>"

# AI APIs
GEMINI_API_KEY="<key>"
OPENAI_API_KEY="<key>"

# DuckDNS (for cert renewal scripts)
DUCKDNS_TOKEN="<token>"

# Uploads directory (for Docker volume bind mount)
UPLOAD_HOST_PATH="/home/<your-user>/homevault-data/uploads"
```

> **`AUTH_URL` is critical.** Auth.js uses this to construct the OAuth callback URL. Without it, the server uses the internal Docker network address (`http://0.0.0.0:3000`), which Google rejects as an invalid redirect URI.

---

## Key Decisions & Trade-offs

| Decision | Rationale |
|---|---|
| **SQLite, not PostgreSQL** | All data stays local on the Pi. No network DB means no connection pooling, no SSL cert for DB, no external dependency. SQLite is fast enough for a single-user app. |
| **DuckDNS, not a custom domain** | Free, simple, no annual renewal. DNS-01 challenge works for private LAN deployments where port 80/443 aren't exposed to the internet. |
| **dnsmasq on Pi, not router DNS** | The Yallo router doesn't allow custom DNS entries. Running dnsmasq on the Pi gives full control without touching router settings. Trade-off: each device must manually set DNS to the Pi's IP. |
| **Let's Encrypt, not self-signed cert** | Google OAuth rejects self-signed certs. Let's Encrypt is trusted by all browsers and renews automatically. |
| **`export const runtime = "nodejs"` in middleware** | The Edge Runtime can't load native Node.js modules (`node:path`, `better-sqlite3`). Setting Node.js runtime on middleware is necessary but means middleware runs slightly slower than Edge. |
| **Allowlist over open registration** | HomeVault is a single-owner app. Allowlist prevents accidental access if Google credentials are ever leaked; admin can add/remove users at runtime without redeployment. |
| **`prompt: "select_account"` on Google provider** | Without this, Google auto-selects the last used account. Explicit account chooser is important when multiple Google accounts are used on the same device. |

---

## Google Drive Inbox Integration

> **Status: Planned — not yet implemented.**
> This section is a complete technical spec ready for implementation.

### Overview

Replace (or complement) the local watched folder with a Google Drive folder. The user selects a Drive folder; HomeVault polls it and ingests any new PDFs or images automatically. The scanning pipeline (`/api/ingest/scan-folder`) stays identical — only the file source changes.

This solves the core problem on Pi: the Pi's watched folder is only useful if files can get there. With Drive integration, the user drops files into a Drive folder on their MacBook → Drive syncs to the cloud → HomeVault pulls them down on the Pi.

---

### Architecture

```
MacBook (user drops file)
  └─► Google Drive folder (cloud)
          └─► HomeVault Pi polls Drive API
                  └─► Downloads file to memory buffer
                          └─► POST /api/documents/upload  (existing pipeline)
                                  └─► Gemini extraction + embeddings + DB
```

No local sync agent (like rclone) is needed — HomeVault calls the Drive API directly from the server.

---

### Phase 1 — Google Cloud Setup (manual, one-time)

1. Open [Google Cloud Console](https://console.cloud.google.com) and create a project (e.g. `HomeVault`)
2. Enable the **Google Drive API** under APIs & Services
3. Create **OAuth 2.0 credentials** → type: **Web Application**
4. Add authorised redirect URIs:
   - `http://localhost:3000/api/auth/google-drive/callback`
   - `https://<YOUR_SUBDOMAIN>.duckdns.org/api/auth/google-drive/callback`
   - `http://<YOUR_PI_HOSTNAME>.local/api/auth/google-drive/callback`
5. Note the `Client ID` and `Client Secret`
6. Add to `.env` and `.env.pi`:
   ```
   GOOGLE_DRIVE_CLIENT_ID=your_client_id
   GOOGLE_DRIVE_CLIENT_SECRET=your_client_secret
   ```
7. Under **OAuth consent screen**: set scopes to `https://www.googleapis.com/auth/drive.readonly`
8. Add test users (your Gmail) while the app is unverified — testers see a "this app isn't verified" warning which is acceptable for internal use

> **Note:** This is a separate OAuth credential from the one used for Google Sign-In (`AUTH_GOOGLE_ID` / `AUTH_GOOGLE_SECRET`). The Drive credential only needs `drive.readonly` scope; keep them separate.

---

### Phase 2 — OAuth Flow (new API routes)

#### `GET /api/auth/google-drive`
Redirects the browser to Google's consent screen.

```typescript
// src/app/api/auth/google-drive/route.ts
import { redirect } from "next/navigation";
import { google } from "googleapis";

export async function GET() {
  const oauth2 = new google.auth.OAuth2(
    process.env.GOOGLE_DRIVE_CLIENT_ID,
    process.env.GOOGLE_DRIVE_CLIENT_SECRET,
    `${process.env.APP_URL}/api/auth/google-drive/callback`
  );
  const url = oauth2.generateAuthUrl({
    access_type: "offline",      // required for refresh_token
    prompt: "consent",           // always show consent to ensure refresh_token is returned
    scope: ["https://www.googleapis.com/auth/drive.readonly"],
  });
  redirect(url);
}
```

#### `GET /api/auth/google-drive/callback`
Exchanges the auth code for tokens and persists them.

```typescript
// src/app/api/auth/google-drive/callback/route.ts
export async function GET(request: NextRequest) {
  const code = new URL(request.url).searchParams.get("code");
  const oauth2 = buildOAuth2Client();
  const { tokens } = await oauth2.getToken(code!);
  // Save tokens to data/config.json under key "googleDrive"
  const config = await readConfig();
  config.googleDrive = {
    accessToken: tokens.access_token,
    refreshToken: tokens.refresh_token,
    expiryDate: tokens.expiry_date,
  };
  await writeConfig(config);
  redirect("/settings?section=watched-folder");
}
```

#### `DELETE /api/auth/google-drive`
Clears tokens and folder ID from config (Disconnect button).

---

### Phase 3 — Google Drive helper (`src/lib/google-drive.ts`)

```typescript
import { google } from "googleapis";
import { readConfig, writeConfig } from "./config";   // shared config helper

export async function getDriveClient() {
  const config = await readConfig();
  const creds = config.googleDrive as GoogleDriveTokens | undefined;
  if (!creds?.refreshToken) throw new Error("Google Drive not connected");

  const oauth2 = new google.auth.OAuth2(
    process.env.GOOGLE_DRIVE_CLIENT_ID,
    process.env.GOOGLE_DRIVE_CLIENT_SECRET
  );
  oauth2.setCredentials({
    access_token: creds.accessToken,
    refresh_token: creds.refreshToken,
    expiry_date: creds.expiryDate,
  });

  // Auto-save refreshed tokens
  oauth2.on("tokens", async (tokens) => {
    const c = await readConfig();
    c.googleDrive = { ...c.googleDrive, ...tokens };
    await writeConfig(c);
  });

  return google.drive({ version: "v3", auth: oauth2 });
}

/** List PDF and image files directly inside a Drive folder (non-recursive). */
export async function listFilesInFolder(folderId: string) {
  const drive = await getDriveClient();
  const res = await drive.files.list({
    q: `'${folderId}' in parents and trashed = false and (
      mimeType = 'application/pdf' or
      mimeType = 'image/png' or
      mimeType = 'image/jpeg' or
      mimeType = 'image/webp'
    )`,
    fields: "files(id, name, mimeType, size, modifiedTime)",
    pageSize: 100,
  });
  return res.data.files ?? [];
}

/** Download a Drive file into a Buffer. */
export async function downloadFile(fileId: string): Promise<Buffer> {
  const drive = await getDriveClient();
  const res = await drive.files.get(
    { fileId, alt: "media" },
    { responseType: "arraybuffer" }
  );
  return Buffer.from(res.data as ArrayBuffer);
}
```

**npm dependency to install:**
```bash
npm install googleapis
```

---

### Phase 4 — Folder selector in Settings

The `WatchedFolderCard` in `src/app/settings/page.tsx` gains a new **"Google Drive"** mode alongside the existing local folder mode.

#### config.json shape (extended)
```json
{
  "watchFolder": "/home/pi/HomeVault/inbox",
  "watchMode": "local",
  "pollIntervalMinutes": 60,
  "googleDrive": {
    "accessToken": "ya29...",
    "refreshToken": "1//...",
    "expiryDate": 1718000000000,
    "folderId": "1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs",
    "folderName": "HomeVault Inbox"
  },
  "ingestedDriveFileIds": ["abc123", "def456"]
}
```

#### New `watchMode` field
- `"local"` — existing behaviour, uses `watchFolder` path (default)
- `"google-drive"` — uses Drive API with `googleDrive.folderId`

#### UI changes in `WatchedFolderCard`
1. Add a **mode toggle**: two tabs — "Local Folder" / "Google Drive"
2. **Local Folder tab**: existing folder browser (no change)
3. **Google Drive tab**:
   - If not connected: show "Connect Google Drive" button → calls `GET /api/auth/google-drive`
   - If connected: show green "Connected as user@gmail.com" badge + "Disconnect" button
   - Show a text input to paste a Drive folder URL or ID
   - Resolve and display the folder name via Drive API once an ID is entered
   - Show last scan time and file count

#### Extracting folder ID from a Drive URL
Google Drive folder URLs look like:
```
https://drive.google.com/drive/folders/1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs
```
Extract the ID with:
```typescript
const match = url.match(/\/folders\/([a-zA-Z0-9_-]+)/);
const folderId = match?.[1] ?? url.trim(); // fall back to treating input as raw ID
```

---

### Phase 5 — Update scan routes

#### `GET /api/ingest/scan-folder` (updated)
```typescript
export async function GET() {
  const config = await readConfig();
  if (config.watchMode === "google-drive") {
    const folderId = config.googleDrive?.folderId;
    if (!folderId) return NextResponse.json({ error: "No folder selected" }, { status: 400 });
    const files = await listFilesInFolder(folderId);
    return NextResponse.json({
      mode: "google-drive",
      folderName: config.googleDrive?.folderName ?? folderId,
      count: files.length,
      files: files.map(f => ({ id: f.id, name: f.name })),
    });
  }
  // ... existing local folder logic unchanged
}
```

#### `POST /api/ingest/scan-folder` (updated)
```typescript
if (config.watchMode === "google-drive") {
  const folderId = config.googleDrive?.folderId;
  const files = await listFilesInFolder(folderId!);
  const alreadyIngested = new Set<string>(config.ingestedDriveFileIds ?? []);

  for (const file of files) {
    if (alreadyIngested.has(file.id!)) {
      results.push({ filename: file.name!, status: "duplicate" });
      continue;
    }
    try {
      const buffer = await downloadFile(file.id!);
      const blob = new Blob([buffer], { type: file.mimeType! });
      const form = new FormData();
      form.append("file", blob, file.name!);
      const res = await fetch(`${origin}/api/documents/upload`, {
        method: "POST",
        headers: { "x-internal-token": internalToken },
        body: form,
      });
      if (res.ok) {
        alreadyIngested.add(file.id!);
        results.push({ filename: file.name!, status: "ok" });
      } else {
        results.push({ filename: file.name!, status: "failed" });
      }
    } catch (err) {
      results.push({ filename: file.name!, status: "failed", error: String(err) });
    }
  }

  // Persist the updated ingested set
  config.ingestedDriveFileIds = [...alreadyIngested];
  await writeConfig(config);
}
```

**Key design decision:** Duplicate detection is done by Drive file ID (stored in `config.json`), not by filename or content hash. A file renamed in Drive won't be re-imported; a new file with the same name as a deleted one will be imported correctly.

---

### Phase 6 — Settings API (`/api/settings/watch-folder`)

Extend the `PUT` handler to accept and persist `watchMode` and `googleDrive.folderId`:

```typescript
export async function PUT(request: Request) {
  const body = await request.json();
  const config = await readConfig();

  config.watchFolder = body.watchFolder ?? config.watchFolder ?? "";
  config.pollIntervalMinutes = body.pollIntervalMinutes ?? 0;
  config.watchMode = body.watchMode === "google-drive" ? "google-drive" : "local";

  if (body.googleDriveFolderId) {
    config.googleDrive = {
      ...config.googleDrive,
      folderId: body.googleDriveFolderId,
      folderName: body.googleDriveFolderName ?? body.googleDriveFolderId,
    };
  }

  await writeConfig(config);
  return NextResponse.json({ watchFolder: config.watchFolder, watchMode: config.watchMode });
}
```

---

### Phase 7 — Environment Variables

Add to `.env` and `.env.pi`:

```bash
# Google Drive OAuth (separate from Google Sign-In credentials)
GOOGLE_DRIVE_CLIENT_ID=your_client_id_here
GOOGLE_DRIVE_CLIENT_SECRET=your_client_secret_here

# Base URL used in the OAuth redirect URI — must match what's registered in Google Cloud Console
# For local dev:   http://localhost:3000
# For Pi (LAN):    http://<YOUR_PI_HOSTNAME>.local
# For Pi (public): https://<YOUR_SUBDOMAIN>.duckdns.org
APP_URL=http://localhost:3000
```

> `APP_INTERNAL_URL` (already in `.env.pi`) is for the server-side fetch loopback.
> `APP_URL` is the public-facing base URL used in OAuth redirect URIs.

---

### Key Decisions for This Feature

| Decision | Rationale |
|---|---|
| **`drive.readonly` scope only** | Principle of least privilege — HomeVault only reads from Drive, never writes |
| **Flat folder scan (no recursion)** | Simpler Drive query, predictable behaviour. User puts files in one designated inbox folder |
| **File ID for duplicate detection** | More reliable than filename or hash. Drive IDs are permanent even if the file is renamed |
| **Tokens in `config.json`** | Consistent with existing config pattern; single-user app so no multi-user token isolation needed |
| **Separate OAuth credential from Sign-In** | Sign-In credential uses `openid email profile` scopes; Drive credential uses `drive.readonly`. Mixing them would require re-consent every time scopes change |
| **`access_type: "offline"` + `prompt: "consent"`** | Required to obtain a `refresh_token`. Without `prompt: "consent"`, Google only returns a refresh token on the first authorisation |
| **`googleapis` npm package** | Official Google client, handles token refresh, retry, and pagination automatically |
| **No rclone / no local sync agent** | HomeVault is self-contained. Pulling from the Drive API directly means no extra process to manage on the Pi |
| **`chmod 666` on dev.db** | The Docker container runs as `nextjs` (uid=1001), but the host file is owned by `<your-user>` (uid=1000). Making the file world-writable is the simplest fix for a single-user home server. A production system would align UIDs in the Dockerfile instead. |
