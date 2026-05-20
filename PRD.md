# HomeVault — Product Requirements Document

**Version:** 1.1 (updated to reflect actual implementation)
**Original PRD date:** February 2026
**Status:** MVP built and deployed

> This file is the living PRD for HomeVault. It reflects the original v1.1 PRD adjusted for actual implementation decisions made during development. Sections marked **[BUILT]** are complete; **[BACKLOG]** items are deferred to a future phase.

---

## Revision History

| Version | Date | Changes |
|---|---|---|
| 1.0 | Feb 2026 | Initial PRD |
| 1.1 | Feb 2026 | Added: Vault AI, address-based onboarding, appliance label scan, HOA module, expense dashboard |
| 1.1-impl | Mar–May 2026 | Implementation adjustments: web-only scope, SQLite instead of PostgreSQL, Gemini instead of Claude/Vision API, HOA module excluded per user decision, incidents consolidated into ServiceRecord |
| 1.2 | May 2026 | Added: Railway cloud deployment (EU West, multi-user beta), DB-backed per-user rate limiting (upload/vault/reprocess 200/day), in-memory burst rate limiting in middleware, build obfuscation (`productionBrowserSourceMaps: false`), security headers (CSP, HSTS, X-Frame-Options), two-panel upload dialog, PDF preview fallback for cloud-mounted files, paid-tier Gemini API migration |

---

## 1. Executive Summary

HomeVault is a home document management system that eliminates the physical binder and scattered PDFs homeowners rely on for their most important documents. It provides a searchable, conversational knowledge base for your home — accessible from the web browser.

Core capabilities:
- Document capture (PDF upload, drag-and-drop) with OCR and LLM-based metadata extraction
- Structured entity management: appliances, vendors, service records, warranties, insurance
- Conversational AI home assistant ("Vault") that answers natural language questions using only stored documents
- Expense analytics dashboard with charts, filters, and export
- Maintenance scheduling with reminders
- Swiss localisation: CHF amounts, DD.MM.YYYY dates, QR-bill parsing, German document terminology

---

## 2. Problem Statement

### 2.1 Original Pain Points

- Physical documents (invoices, warranties, receipts, manuals) are stored in folders and binders, making retrieval slow and unreliable
- Digital documents are scattered across email inboxes and local folders with no consistent naming or tagging
- Warranty validation requires manually locating a purchase receipt and computing whether the current date falls within the warranty window
- Service history for appliances, contractors, and systems is not easily reconstructable
- Maintenance schedules are tracked informally or not at all, leading to missed service intervals
- Incident logging has no structured record, making insurance claims and contractor briefings harder
- Quote comparison across different vendors is manual and error-prone

### 2.2 Additional Pain Points Addressed in v1.1

- No aggregated spending view: no dashboard that answers "how much did I spend on plumbing this year?"
- Question answering requires document retrieval: asking "what size filter does my HVAC use?" means opening and reading a document rather than just asking and getting an answer

### 2.3 Target User

Single homeowner or tenant in Switzerland who accumulates documents related to their property and wants a single organised digital system. The user is comfortable with web applications. **Scope: single-household, single-user deployment.**

---

## 3. Goals & Success Metrics

### 3.1 Product Goals

1. Reduce document retrieval time from minutes to seconds via natural language search and conversational AI
2. Eliminate the need to maintain a physical document folder
3. Proactively surface upcoming warranty expirations and maintenance due dates
4. Provide a complete, searchable history for every appliance, vendor, and home system
5. Answer home-specific questions instantly using stored data, without requiring the user to find and open a document
6. Give a clear financial picture of home maintenance and repair spending over time

### 3.2 Success Metrics

| Metric | Target |
|---|---|
| Documents successfully processed | > 95% extraction accuracy on well-lit scans |
| Capture-to-indexed time | < 60 seconds from upload to searchable |
| NL search & AI chat relevance | > 90% first-result / first-answer accuracy |
| Warranty reminder lead time | 30 and 7 days before expiry |
| Vault response time | < 5 seconds for libraries up to 2,000 documents |

---

## 4. Scope

### 4.1 In Scope — Current Implementation

- **Web application** (Next.js) — full management interface on desktop and mobile browser
- PDF upload, drag-and-drop, with Gemini 2.5 Flash LLM extraction and metadata review
- LLM-based document understanding: type, vendor, product, date, amount, warranty period
- Structured data store: Home, Room, Appliance, Vendor, Document, ServiceRecord, Quote, InsurancePolicy, VaultChatSession
- Natural language search across all stored documents and metadata (hybrid semantic + structured)
- Conversational AI home assistant ("Vault") — RAG-powered, citations required
- Expense analytics dashboard: by category, vendor, appliance; CSV + PDF export; date range filter
- Warranty tracker with expiry alerts
- Maintenance schedule with templates and auto-advance
- Tax Prep Assistant (Swiss categories + auto-categorise)
- Service Records: maintenance, repair, incident (consolidated), inspection — with star rating and vendor reviews
- Insurance module with Swiss-specific types
- Vendor directory with Swiss fields (IBAN, UID, MWST, canton)
- In-app notification center (bell icon, configurable thresholds)
- Calendar iCal export
- Global search (Cmd+K)
- Document tagging with filter chips and suggestions
- Backup & Restore (zip archive)
- Settings: home profile, rooms (view), notification preferences
- Google OAuth authentication with allowlist-based access control
- Admin portal for user management
- Docker deployment on Raspberry Pi 5 (ARM64) with HTTPS via Let's Encrypt + DuckDNS
- **Railway cloud deployment** (EU West) with persistent volume, auto-deploy from GitHub, multi-user beta support
- **Per-user daily rate limiting** (DB-backed): upload 200/day, vault 200/day, reprocess 200/day
- **In-memory burst rate limiting** in middleware (per-IP, per-minute): 60 req/min general, 10/min upload, 20/min vault
- **Build obfuscation**: `productionBrowserSourceMaps: false` + HTTP security headers in production
- Two-panel upload dialog with live document preview and AI extraction side-by-side
- Swiss formatting throughout: CHF amounts, DD.MM.YYYY dates, German month names, QR-bill parsing

### 4.2 Out of Scope — Backlogged

- **iOS application** — web-only for current scope
- **HOA / Building Management module** — explicitly excluded by user decision
- Multi-user / household sharing on a single-tenant Pi deployment (multi-user is supported in the Railway beta environment with full data isolation per user)
- Address-based home profile onboarding (Google Places API) — manual form only
- Appliance label scan camera mode — web upload only, no dedicated scan mode
- Quotes UI page — API exists but no page built
- Room CRUD UI — view-only in Settings
- Swiss German dialect normalisation for search
- German warranty alert emails — in-app notifications only
- Email notifications — in-app popups only
- Android application
- Integration with external services (email import, bank statements)

---

## 5. Feature Specifications

### 5.1 Conversational AI Home Assistant — "Vault"

Vault answers natural language questions using only the user's stored documents and home data — not the general internet.

**Interaction Model:**
- Accessible from the sidebar on web
- User types a question in plain language; no special syntax required
- Vault retrieves relevant documents using hybrid search (semantic vector + structured SQL)
- Responds with a direct answer, followed by citation showing the source document
- User can click the citation to open the full source document
- Vault maintains context across a single session

**Example Interactions:**

| User asks | Vault responds |
|---|---|
| Is my dishwasher still under warranty? | Yes — your Bosch SMS46NI01E is under warranty until 14 March 2027. (Source: Bosch Invoice 2025-03-14) |
| What size filter does my HVAC use? | Your Daikin FTXM25R uses a 280 × 230 × 10mm filter. (Source: Daikin label scan 2025-08-01) |
| When did the plumber last come? | Helvetia Plumbing visited on 6 Nov 2025 to fix the bathroom tap. Cost: CHF 185. (Source: Invoice #HL-2025-881) |
| How much have I spent on the kitchen this year? | CHF 2,340 across 4 invoices in 2026 tagged to the Kitchen. See Expense Dashboard for details. |

**Technical Implementation:**
- Hybrid retriever: semantic vector search (sqlite-vec + OpenAI text-embedding-3-small) + structured metadata filters
- System prompt instructs the LLM to answer ONLY from retrieved context — no fabrication or external knowledge
- If no relevant data is found, Vault responds: "I couldn't find that in your HomeVault records" and suggests uploading the relevant document
- Session conversation history passed as context on each turn (up to configurable token limit)
- LLM: Gemini 2.5 Flash

**Functional Requirements:**
- FR-VAULT-01: Vault must be reachable in one click from the web sidebar
- FR-VAULT-02: Vault must cite the source document or record for every factual answer
- FR-VAULT-03: Vault must refuse to answer questions that require external knowledge not stored in HomeVault
- FR-VAULT-04: Vault must respond within 5 seconds for queries against a library of up to 2,000 documents

### 5.2 Address-Based Home Profile Setup **[BACKLOG]**

Manual home profile form is available in Settings. Address-based auto-population via Google Places API is deferred.

**Backlog items:**
- FR-ONBD-01 to FR-ONBD-06: address autocomplete, property data retrieval, default room generation

### 5.3 Appliance Label Scan **[BACKLOG]**

Web upload of appliance label photos is supported; dedicated camera scan mode with real-time quality feedback is deferred to a future phase.

**Backlog items:**
- FR-SCAN-01 to FR-SCAN-06: real-time quality overlay, 90-second flow, model DB enrichment

### 5.4 HOA / Building Management Module **[EXCLUDED]**

The HOA module was explicitly excluded from the current scope by user decision. HOA-related documents can still be stored as regular documents. The HOA entity model is documented here for reference if this feature is revisited.

**HOA Entity Model (for reference):**

| Field | Type | Description |
|---|---|---|
| hoa_id | UUID | Primary key |
| name | String | HOA / management company name |
| contact_name | String | Primary contact person |
| contact_email | String | Contact email |
| contact_phone | String | Contact phone |
| annual_fee | Decimal | Annual maintenance fee amount |
| fee_currency | String | ISO 4217 (e.g. CHF) |
| fee_frequency | Enum | monthly \| quarterly \| annual |
| next_payment_date | Date | Next fee due date |

**HOA Document Types (for reference):**
- `hoa_bylaw` — Building rules and bylaws
- `hoa_minutes` — General assembly or board meeting minutes
- `hoa_fee_schedule` — Quarterly or annual maintenance fee notices
- `hoa_special_assessment` — One-off levies for major building works
- `hoa_insurance` — Building insurance policy documents
- `hoa_permit` — Building permits or renovation approvals

### 5.5 Expense Analytics Dashboard **[BUILT]**

A live financial summary drawn entirely from documents already stored in HomeVault.

**Dashboard Views:**

| View | Description |
|---|---|
| Total Spending | Sum of all invoice/bill amounts by time period. Filterable by date range |
| By Category | Spending broken down by document type |
| By Vendor | Total spent per vendor/contractor |
| By Appliance | Lifetime cost per appliance: purchase price + all maintenance and repair invoices |
| Upcoming Costs | Known future obligations: next scheduled maintenance, next contract renewal |

**Chart Types:**
- Monthly spend bar chart for the current year (switchable to previous years)
- Category donut chart for a selected time period
- Appliance cost ranking — horizontal bar chart by lifetime cost

**Export:**
- CSV export of any dashboard view
- PDF summary report for any time period

**Functional Requirements:**
- FR-EXP-01: Aggregate amounts from all stored invoices and bills without additional user input
- FR-EXP-02: All views update in real time when a new document is processed
- FR-EXP-03: Filter all views by date range (custom, this month, this year, last year, all time)
- FR-EXP-04: Export any view as CSV and generate a PDF summary
- FR-EXP-05: Documents with no extracted amount must be flagged and excluded from totals
- FR-EXP-06: Upcoming Costs view shows all known future obligations with dates and amounts

---

## 6. User Stories

### 6.1 Document Capture
- As a user, I can upload a PDF or image so it is captured and indexed
- As a user, after uploading a document, the system automatically identifies: document type, vendor/supplier name, product name and model, purchase date, price paid, warranty period and expiry date
- As a user, I can review the extracted metadata and correct any field before saving
- As a user, documents are automatically linked to an existing appliance or vendor record if one matches

### 6.2 Vault AI Chat Assistant
- As a user, I can ask Vault "is my washing machine still under warranty?" and get an immediate yes/no answer with the expiry date and source document cited
- As a user, I can ask Vault "how much did I spend on plumbing last year?" and get an answer drawn from my stored invoices
- As a user, when Vault cannot find the answer in my records, it tells me clearly and suggests what document I should upload
- As a user, I can ask Vault follow-up questions within the same session without repeating context

### 6.3 Search
- As a user, I can type "show me the warranty for my washing machine" and see the relevant document and its expiry date
- As a user, I can search "invoices from 2024" or "maintenance done by Helvetia Plumbing" and get filtered results

### 6.4 Appliance & Asset Management
- As a user, I can create an Appliance record and attach all related documents to it
- As a user, I can see at a glance whether an appliance is in warranty, out of warranty, or expiring within 30 days
- As a user, I can log a maintenance event against an appliance

### 6.5 Alerts & Reminders
- As a user, I receive an in-app notification 30 days before a warranty expires
- As a user, I receive a reminder 7 days before a scheduled maintenance interval is due
- As a user, I can configure and disable individual notification types

### 6.6 Vendors & Service Records
- As a user, I can maintain a vendor directory with contact details, trade category, and job history
- As a user, I can log service records (maintenance, repair, incident, inspection) linked to an appliance and/or a vendor
- As a user, I can compare multiple quotes for the same job side by side and mark one as accepted

### 6.7 Expense Dashboard
- As a user, I can see my total home spending for this year broken down by category without entering any additional data
- As a user, I can view the lifetime maintenance and repair cost of each individual appliance
- As a user, I can filter the expense dashboard by date range, category, vendor, or appliance
- As a user, I can export my expense data as a CSV for tax purposes or insurance claims

---

## 7. Data Model

All entities carry `createdAt`, `updatedAt`, and optional `notes` fields by default.

### 7.1 Home (Property Profile)

| Field | Type | Description |
|---|---|---|
| id | String (cuid) | Primary key |
| address | String | Full street address |
| propertyType | Enum | apartment \| house \| villa \| other |
| buildYear | Integer | Year of construction |
| floorAreaSqm | Decimal | Floor area in square metres |
| floors | Integer | Number of floors / storey number |
| buildingType | String | e.g. concrete, timber frame |

### 7.2 Room

| Field | Type | Description |
|---|---|---|
| id | String (cuid) | Primary key |
| homeId | FK → Home | Parent property |
| name | String | e.g. Kitchen, Main Bathroom, Garage |
| category | Enum | kitchen \| bathroom \| bedroom \| living \| utility \| outdoor \| other |
| floor | Integer | Which floor the room is on |

### 7.3 Document

| Field | Type | Description |
|---|---|---|
| id | String (cuid) | Primary key |
| type | Enum | invoice \| warranty \| bill \| contract \| quote \| permit \| receipt \| manual \| insurance \| other |
| title | String | Auto-generated or user-set display title |
| vendorId | FK → Vendor | Linked supplier (optional) |
| applianceId | FK → Appliance | Linked appliance (optional) |
| roomId | FK → Room | Linked room (optional) |
| issueDate | DateTime | Date on the document |
| expiryDate | DateTime | Warranty or contract expiry |
| amount | Decimal | Total monetary value |
| currency | String | ISO 4217 (default: CHF) |
| fileUrl | String | Path to stored original file |
| ocrRaw | Text | Raw OCR output |
| llmSummary | Text | LLM-generated English summary |
| tags | String[] | User and auto-assigned tags |
| taxCategory | String | Swiss tax category |
| taxYear | Integer | Tax year |
| qrBill | Boolean | TRUE if Swiss QR-bill was detected |
| qrRaw | Text | Raw QR-bill payload |
| language | String | Detected document language (de-CH, de-DE, fr-CH, etc.) |
| invoiceNumber | String | Rechnungsnummer extracted from document |
| vatRate | Decimal | MwSt rate (e.g. 8.1) |
| vatAmount | Decimal | MwSt amount in CHF |
| amountNet | Decimal | Net amount before VAT (Nettobetrag) |
| embedding | Vector | Semantic vector for similarity search (sqlite-vec) |

### 7.4 Appliance

| Field | Type | Description |
|---|---|---|
| id | String (cuid) | Primary key |
| homeId | FK → Home | Parent property |
| roomId | FK → Room | Room the appliance is in (optional) |
| name | String | Friendly name (e.g. "Kitchen Dishwasher") |
| brand | String | Manufacturer |
| model | String | Model number |
| serialNumber | String | Serial / batch number |
| purchaseDate | DateTime | Date of purchase |
| warrantyTerms | String | Warranty description |
| warrantyDocumentId | FK → Document | Linked warranty document |
| category | Enum | kitchen \| laundry \| heating \| cooling \| electrical \| plumbing \| other |
| filterSize | String | Filter dimensions from label |

### 7.5 Vendor

| Field | Type | Description |
|---|---|---|
| id | String (cuid) | Primary key |
| name | String | Business name |
| category | String | Trade category (e.g. plumbing, electrical) |
| phone | String | Contact phone |
| email | String | Contact email |
| address | String | Business address |
| iban | String | Swiss IBAN (auto-populated from QR-bill) |
| uidNumber | String | Swiss UID (CHE-xxx.xxx.xxx) |
| mwstNumber | String | Swiss VAT registration number |
| canton | String | Swiss canton abbreviation (ZH, BE, GE, etc.) |
| averageRating | Decimal | Computed from service records |

### 7.6 ServiceRecord

Incidents, maintenance, repairs, and inspections are all unified in one table with a `type` discriminator field.

| Field | Type | Description |
|---|---|---|
| id | String (cuid) | Primary key |
| applianceId | FK → Appliance | Linked appliance (optional) |
| vendorId | FK → Vendor | Linked vendor (optional) |
| type | Enum | maintenance \| repair \| incident \| inspection |
| title | String | Short description |
| description | Text | Full description |
| performedAt | DateTime | When the service occurred |
| nextDueDate | DateTime | Next scheduled service date |
| cost | Decimal | Cost in CHF |
| rating | Integer | Star rating (1–5) |
| severity | String | For incidents: low \| medium \| high \| critical |
| status | String | For incidents: open \| in_progress \| resolved |

### 7.7 InsurancePolicy

| Field | Type | Description |
|---|---|---|
| id | String (cuid) | Primary key |
| homeId | FK → Home | Parent property |
| type | String | Swiss insurance types: Hausrat, Gebäude, Haftpflicht, etc. |
| provider | String | Insurance company name |
| policyNumber | String | Policy reference number |
| premium | Decimal | Annual/monthly premium in CHF |
| startDate | DateTime | Policy start date |
| endDate | DateTime | Policy end date / renewal date |

### 7.8 VaultChatSession

| Field | Type | Description |
|---|---|---|
| id | String (cuid) | Primary key |
| homeId | FK → Home | Scoped to property |
| startedAt | DateTime | Session start time |
| messages | JSON | Array of {role, content, citations, timestamp} |

### 7.9 Auth Tables (NextAuth / Auth.js v5)

| Model | Purpose |
|---|---|
| User | Authenticated user (email, role: admin \| user) |
| Account | OAuth provider account link |
| Session | Active session token |
| VerificationToken | Email verification |
| AllowedUser | Pre-approval allowlist — only listed emails can sign in |

---

## 8. System Architecture

### 8.1 Actual Implementation (as built)

| Component | Technology | Notes |
|---|---|---|
| Web Frontend | Next.js 16 + React 19 + TypeScript | App Router, Server Components |
| UI | Tailwind CSS + shadcn/ui | |
| Database | SQLite via Prisma 7 (better-sqlite3) | Pi: dev.db bind-mount; Railway: /data/prod.db on persistent volume |
| Vector search | sqlite-vec | Embedded in SQLite |
| LLM extraction | Gemini 2.5 Flash (paid tier) | Document OCR extraction, energy data |
| Embeddings | OpenAI text-embedding-3-small | Semantic search vectors |
| File storage | Local filesystem (data/uploads/) | Pi: bind-mounted; Railway: symlinked to persistent volume |
| Auth | Auth.js v5 (NextAuth) + Google OAuth | PrismaAdapter, allowlist-based |
| Hosting (Pi) | Raspberry Pi 5 (ARM64) | Docker Compose + nginx |
| Hosting (cloud) | Railway (EU West, Amsterdam) | Auto-deploy from GitHub main |
| HTTPS (Pi) | Let's Encrypt via DuckDNS DNS-01 | Domain: homevaultch.duckdns.org |
| HTTPS (Railway) | Railway managed TLS | Domain: \<app\>.up.railway.app |
| Rate limiting | DB-backed (RateLimit table) + in-memory (middleware) | Per-user daily + per-IP burst |
| Charts | Recharts | Expense dashboard, energy |
| PDF export | jsPDF | Expense reports, service records |
| Backup | archiver (zip) | Full backup & restore |
| Notifications | In-app only (bell icon + Sheet panel) | Polls for alerts |
| Calendar | iCal export (/api/calendar/export) | |

### 8.2 Original PRD Architecture (reference only — not implemented as specified)

The original PRD specified: FastAPI (Python) backend, PostgreSQL + pgvector, Cloudflare R2, Supabase Auth, Celery + Redis, APNs + SendGrid. These were not used. The implementation is a unified Next.js full-stack app with SQLite, self-hosted on a Raspberry Pi.

### 8.3 Vault Chat Architecture

Vault operates as a Retrieval-Augmented Generation (RAG) system:

1. User message received by Vault API endpoint
2. Retriever runs two parallel queries:
   - Semantic vector similarity search against document embeddings (sqlite-vec)
   - Structured SQL queries against entity tables (appliances, service records, expenses) based on intent classification
3. Top-k retrieved items assembled into context block, each tagged with source
4. LLM (Gemini 2.5 Flash) receives a system prompt instructing it to answer only from provided context, always cite the source, respond in the same language the user wrote in
5. Response and citations returned to client
6. Client appends this turn to the local session history; full session history sent on next turn

### 8.4 Document Processing Pipeline

Upload → quality validation → Gemini extraction → entity linking → embedding generation (OpenAI) → persistence

The LLM extraction prompt includes Swiss formatting rules (CHF amounts, DD.MM.YYYY dates, German terminology mapping).

---

## 9. Functional Requirements Summary

### 9.1 Document Capture
- FR-DOC-01: PDF upload and drag-and-drop supported
- FR-DOC-02: Quality validation before submission
- FR-DOC-03: Multi-page documents supported (up to 20 pages)
- FR-DOC-04: Optional user pre-annotation (e.g. "this is for my washing machine")

### 9.2 Processing & Extraction
- FR-EXT-01: LLM extraction populates ≥ 6 Document fields from a legible invoice or warranty card
- FR-EXT-02: Extracted fields presented for user review and correction before final save
- FR-EXT-03: Processing completes within 30 seconds for a single-page document
- FR-EXT-04: Failed extractions flagged; manual metadata entry available as fallback
- FR-EXT-05: Swiss QR-bill QR code detected and parsed before OCR step

### 9.3 Search
- FR-SRC-01: Search bar accepts free-text natural language queries up to 500 characters
- FR-SRC-02: Results within 2 seconds for a library of up to 2,000 documents
- FR-SRC-03: Results display document title, type, date, vendor, appliance, and a short excerpt
- FR-SRC-04: Structured filters complement natural language (date range, type, vendor, appliance, warranty status)

### 9.4 Notifications
- FR-NOT-01: In-app notification 30 days before warranty or contract expiry
- FR-NOT-02: Second notification 7 days before expiry
- FR-NOT-03: Maintenance due-date reminders 14 days in advance
- FR-NOT-04: User can configure and disable individual notification types

---

## 10. Non-Functional Requirements

### 10.1 Security & Privacy
- Pi deployment: all data stays local on the home server — no cloud database
- Railway deployment: data stored on Railway persistent volume in EU West (Amsterdam) — Swiss nDSG and GDPR compliant region
- Google OAuth with allowlist-based access control — only pre-approved emails can sign in
- HTTPS enforced via Let's Encrypt certificate on Pi; Railway provides managed TLS
- HTTP security headers on all routes: HSTS, X-Frame-Options (SAMEORIGIN), X-Content-Type-Options, Permissions-Policy, Referrer-Policy, X-XSS-Protection
- Per-user daily rate limits (DB-backed) + per-IP burst rate limits (in-memory) to prevent abuse
- Production source maps disabled (`productionBrowserSourceMaps: false`) — minified JS cannot be reverse-engineered
- No document content used to train third-party models
- Vault system prompt explicitly forbids the LLM from using knowledge outside the user's stored records

### 10.2 Performance
- Vault chat responds in < 5 seconds
- Expense dashboard queries respond in < 100ms
- Document processing (upload to indexed) in < 60 seconds

### 10.3 Scalability
- Single-user library of up to 10,000 documents and 50 GB of stored files supported without architectural changes

### 10.4 Data Portability
- Full backup as zip archive (documents + database)
- CSV export from expense dashboard
- iCal export for maintenance schedule

---

## 11. UX & Design Principles

### 11.1 Web Application Navigation (Left Sidebar — 12 items)

| Nav Item | Description |
|---|---|
| Dashboard | Overview: expense trend chart, quick actions, warranty countdowns, recent activity |
| Documents | Full document library with filters, tags, and search |
| Appliances | Appliance list with warranty status badges |
| Warranties | Warranty tracker with expiry dates and alert status |
| Service Records | Unified log: maintenance, repair, incident, inspection tabs |
| Maintenance | Maintenance schedule with templates and auto-advance |
| Vendors | Vendor directory with Swiss fields, ratings, and quote comparison |
| Insurance | Insurance policies with Swiss types |
| Expenses | Analytics dashboard with charts, filters, and export |
| Tax Prep | Swiss tax categories with auto-categorisation |
| Energy | Energy usage tracking with Gemini extraction and charts |
| Vault | Full-width AI chat panel |

### 11.2 Design Principles
- Swiss formatting everywhere: CHF amounts with apostrophe thousands separator (CHF 1'234.50), DD.MM.YYYY dates
- Card-based layout with status badges (warranty: green / amber / red)
- Global search (Cmd+K) accessible from any screen
- Responsive design for desktop and mobile browser

---

## 12. Technology Stack (As Built)

| Layer | Technology | Rationale |
|---|---|---|
| Web Frontend | Next.js 16 (App Router) + React 19 | SSR, fast routing, strong ecosystem |
| Language | TypeScript | Type safety across full stack |
| UI | Tailwind CSS + shadcn/ui | Rapid, consistent UI components |
| Database | SQLite (better-sqlite3) via Prisma 7 | Local-only, zero config, sufficient for single user |
| Vector search | sqlite-vec | Embedded in SQLite, no separate service needed |
| LLM | Gemini 2.5 Flash | Fast extraction; generous free tier |
| Embeddings | OpenAI text-embedding-3-small | High quality, low cost, multilingual |
| Auth | Auth.js v5 + Google OAuth | Easy OAuth integration, PrismaAdapter |
| File storage | Local filesystem | All data stays on device |
| Container | Docker + docker-compose | Reproducible deployment |
| Reverse proxy | nginx | SSL termination, static asset caching |
| SSL | Let's Encrypt (DNS-01 via DuckDNS) | Free, auto-renewing, works for private LAN |
| Hosting | Raspberry Pi 5 (ARM64) | Private, local, always-on |
| Charts | Recharts | React-compatible, flexible |
| PDF | jsPDF | Client-side PDF generation |
| Backup | archiver | Zip-based backup archive |

---

## 13. Phased Roadmap (Adjusted)

### Phase 1–3: Foundation + Core Features [COMPLETE]
- Document upload, OCR pipeline (Gemini), metadata extraction, review flow
- Appliances, Vendors, Service Records, Insurance, Quotes
- Expense Dashboard, Energy tracking
- Vault AI chat with RAG
- Swiss formatting (CHF, DD.MM.YYYY, QR-bill parsing)
- Global search, document tagging

### Phase 4: Enhancement Features [COMPLETE]
- Warranty Tracker, Maintenance Schedule, Tax Prep Assistant
- Dashboard enhancements (expense trend chart, quick actions)
- Notification center (in-app bell + configurable thresholds)
- PDF export, Backup & Restore, Calendar iCal export

### Phase 5: Deployment [COMPLETE]
- Google OAuth + allowlist auth + admin portal
- Docker deployment on Raspberry Pi 5 (ARM64)
- HTTPS via Let's Encrypt + DuckDNS
- LAN DNS via dnsmasq

### Phase 6: Beta Hardening [COMPLETE]
- Railway cloud deployment (EU West) with auto-deploy from GitHub
- DB-backed per-user daily rate limiting (RateLimit table)
- In-memory burst rate limiting in middleware (per-IP)
- Build obfuscation: `productionBrowserSourceMaps: false`
- HTTP security headers (HSTS, X-Frame-Options, Permissions-Policy, etc.)
- Two-panel upload dialog with live PDF preview and side-by-side AI extraction
- PDF preview fallback for cloud-mounted files (Google Drive on macOS)
- Paid-tier Gemini API (standard service tier, no free-tier quota)

### Future Phases [BACKLOG]
- Address-based onboarding (Google Places API)
- Appliance label scan camera mode
- Quotes UI page
- Room CRUD UI
- Swiss German dialect normalisation for search
- German warranty alert emails
- HOA module (if reinstated)
- iOS app (if required)

---

## 14. Open Questions

- **Vault grounding strictness:** Should Vault ever use general world knowledge to supplement answers (e.g. explaining what a heat pump is), or must it be strictly grounded in user data only? Current implementation: strictly grounded.
- **Expense dashboard currency:** For documents in multiple currencies (CHF, EUR), should amounts be converted to CHF for aggregate views? Current implementation: display as-is (CHF assumed).
- **Vault session persistence:** Should chat history be stored permanently or cleared on app restart? Current implementation: sessions stored in DB.
- **QR-bill extraction:** Currently parsed at upload time. Should re-parsing be offered for previously uploaded documents?

---

## 15. Appendix — Feature Source Mapping

| Feature | Inspired by | HomeVault Enhancement |
|---|---|---|
| Document capture (PDF, photo) | micasa.dev, Paperless-ngx | Gemini LLM extraction, not just tagging |
| OCR + LLM extraction | Paperless-ngx + Paperless-GPT | Full structured metadata extraction |
| Appliances, vendors, service records, quotes | micasa.dev | Swiss fields, star ratings, vendor reviews |
| Natural language search | Paperless-ngx + pgvector | Hybrid semantic + structured; Vault chat on top |
| Conversational AI assistant (Vault) | HomeLedger (Joe) | Strictly grounded in user data; citations required |
| Expense dashboard | HomeLedger (partial) | Full analytics: by category, room, appliance, vendor |
| Warranty & maintenance alerts | All competitors | Scoped to 30d / 7d warranty + 14d maintenance |
| Swiss localisation | Original | CHF format, DD.MM.YYYY, QR-bill, German terminology |
