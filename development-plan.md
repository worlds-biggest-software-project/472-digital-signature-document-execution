# Digital Signature & Document Execution — Phased Development Plan

> Project: 472-digital-signature-document-execution · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and the four `data-model-suggestion-*.md` files into a concrete, phased build. The data layer adopts **Data Model Suggestion 3 (Hybrid Relational + JSONB on PostgreSQL)** as the primary schema — relational tables and foreign keys for stable, well-known entities (organizations, users, envelopes, recipients, documents) and JSONB for inherently variable data (field definitions, auth-method evidence, integration config). The append-only, hash-chained audit trail from Suggestions 1 and 2 is layered on top because legal tamper-evidence is a core differentiator.

---

## Core Requirements (synthesis)

- **What it does.** An open-source, self-hostable platform to prepare, send, sign, and archive legally binding documents (PAdES-signed PDFs) with a tamper-evident audit trail and a certificate of completion. It eliminates per-envelope pricing and vendor lock-in.
- **Who uses it.** Developers and SaaS integrators (embeddable white-label signing, generous API), SMBs needing affordable signing, and enterprise procurement teams frustrated by overage fees.
- **Key differentiators.** (1) Self-hostable with enterprise-grade audit trail — no credible OSS equivalent exists; (2) AI-native field auto-placement, document classification, and signer risk scoring; (3) developer-first API with embeddable components and a test sandbox; (4) multi-jurisdiction compliance routing (SES/AES/QES) under eIDAS/ESIGN/UETA.
- **MVP (features.md "Must-have").** Email signing invitation + unique signer link + SMS OTP; multi-party sequential/parallel workflow; template library with drag-and-drop field placement; tamper-evident audit trail + certificate of completion; webhook notifications; REST API with OpenAPI spec + one SDK; embeddable signing component.
- **Post-MVP.** AI field auto-placement, bulk send from CSV, SAML 2.0 SSO + SCIM, document generation/data-merge, government ID + liveness verification, Stripe payment at signing, SES/AES/QES routing; then CLM, AI drafting, on-prem packaging, MCP server.
- **Deployment model.** Self-hosted (Docker Compose) first-class; cloud and hybrid supported. Single Postgres + object storage + Redis topology.
- **Integration surface.** SMTP/email provider, SMS provider (Twilio), object storage (S3/MinIO), Redis (queue + cache), LLM provider (field placement / classification), RFC 3161 TSA, Stripe, Salesforce/HubSpot, SAML/OIDC IdPs, outbound webhooks.
- **Standards compliance.** PAdES (ETSI EN 319 142) signed PDFs over ISO 32000-2; RFC 3161 timestamping; RFC 5280/6960 PKI + OCSP for AES/QES; OAuth 2.0 (RFC 6749/6750) + JWT (RFC 7519); OpenAPI 3.1 + JSON Schema 2020-12; CloudEvents 1.0 webhook envelope; SAML 2.0 + SCIM 2.0; NIST SP 800-63-3 IAL/AAL mapping; GDPR/HIPAA data handling.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Language | TypeScript (Node.js 22 LTS) | The project is API/integration/frontend-heavy (REST API, embeddable widget, SDKs, webhooks). TS gives one language across backend, embeddable component, and the Node SDK, and has the strongest ecosystem for PDF manipulation, OAuth/SAML, and Stripe. |
| Runtime/server | Fastify 5 | Lower overhead than Express, first-class JSON Schema validation that doubles as the OpenAPI source of truth, and a mature plugin ecosystem (`@fastify/jwt`, `@fastify/multipart`, `@fastify/rate-limit`). |
| API contract | OpenAPI 3.1 generated from Fastify JSON Schemas via `@fastify/swagger` | standards.md mandates OAS 3.1 for SDK auto-generation and ecosystem tooling. Schema-first validation means the spec never drifts from the implementation. |
| Database | PostgreSQL 16 (hybrid relational + JSONB) | Data Model Suggestion 3. Single engine = zero extra ops for self-hosters. Relational integrity for envelopes/recipients; JSONB for evolving field/auth shapes. RLS for tenant isolation; `pgcrypto` for hashing. |
| ORM / migrations | Drizzle ORM + drizzle-kit | Type-safe SQL-first ORM with first-class JSONB and partial-index support, generates SQL migrations checked into the repo (auditable), no heavyweight runtime. |
| Queue / cache | Redis 7 + BullMQ | Async workloads — webhook delivery with retry/backoff, email/SMS dispatch, reminder scheduling, bulk send, AI field placement, signed-PDF assembly — must run off the request path. BullMQ gives durable jobs, delayed jobs (reminders), and retries on Redis. |
| Object storage | S3-compatible via AWS SDK v3; MinIO in dev/self-host | Documents and rendered artifacts are blobs, not rows. S3 API is universal; MinIO ships in the Compose file so self-hosters need no cloud account. |
| PDF + signatures | `pdf-lib` (manipulation/flatten), `@signpdf/signpdf` + `node-forge` (PAdES/PKCS#7), `pdfjs-dist` (render to image for preview/AI) | PAdES (ETSI EN 319 142) over ISO 32000-2 is the required signed-document format. `node-forge` covers X.509/PKCS#7 (RFC 5280/8017); RFC 3161 TSA tokens are embedded for LTV. |
| Auth | `@fastify/jwt` (sessions + signer link tokens), OAuth 2.0 server (`@fastify/oauth2` for integrations), API keys (hashed) | OAuth 2.0 + JWT are the standards used by every incumbent API (standards.md). Signer links are short-lived signed tokens. |
| Enterprise SSO | `@node-saml/node-saml` (SAML 2.0), `openid-client` (OIDC), custom SCIM 2.0 router | Required for enterprise tier per features.md and standards.md (SAML/SCIM/OIDC). |
| LLM provider | Provider-agnostic `LlmClient` interface; default Anthropic Claude via `@anthropic-ai/sdk` | AI-native field placement, document classification, and risk scoring are differentiators. An interface keeps the platform model-neutral and lets self-hosters bring their own key/endpoint. |
| Frontend | Next.js 15 (App Router, React 19) admin/sender console + standalone embeddable signing widget (Vite + Preact, framework-agnostic `<iframe>`/web-component) | Senders need a dashboard SPA; the signing ceremony must embed in any third-party site as a tiny, dependency-light bundle. Separating them keeps the embeddable payload small. |
| Payments | Stripe (`stripe` SDK, PaymentIntents + webhooks) | features.md "Should-have": collect payment at point of signature. Stripe is the named integration. |
| Email / SMS | Nodemailer (SMTP, pluggable), Twilio SMS (pluggable `SmsProvider`) | Self-hosters point at their own SMTP; SMS OTP is an MVP auth method. |
| Testing | Vitest (unit + integration), Supertest/`fastify.inject` (HTTP), Playwright (signing-ceremony E2E), Testcontainers (real Postgres/Redis/MinIO) | Vitest is fast and TS-native; Testcontainers lets integration tests run against real infra in CI without mocks where correctness matters (signing transaction, hash chain). |
| Code quality | Biome (lint + format), `tsc --noEmit` (typecheck) | Single fast tool for lint+format; strict TS typechecking in CI. |
| Package manager / monorepo | pnpm workspaces + Turborepo | Monorepo holds API, web console, widget, SDKs, and shared schema/types. pnpm + Turbo give fast, cached builds and shared internal packages. |
| Containerisation | Docker + Docker Compose | README targets self-hosted/cloud/hybrid. Compose bundles api, worker, postgres, redis, minio, mailpit for one-command local + self-host. |

### Project Structure

```
digital-signature/
├── package.json                      # pnpm workspace root
├── pnpm-workspace.yaml
├── turbo.json
├── biome.json
├── tsconfig.base.json
├── docker-compose.yml                # postgres, redis, minio, mailpit, api, worker
├── Dockerfile.api
├── Dockerfile.worker
├── .env.example
├── packages/
│   ├── shared/                       # zod/JSON schemas, domain types, event names, enums
│   │   └── src/
│   │       ├── schemas/              # request/response + entity schemas (OpenAPI source)
│   │       ├── events/               # CloudEvents type definitions + event-name registry
│   │       └── types/
│   ├── db/                           # Drizzle schema, migrations, RLS policies, seed
│   │   ├── src/schema/               # one file per table group
│   │   ├── migrations/               # generated SQL, checked in
│   │   └── src/rls.sql
│   ├── crypto/                       # hashing, hash-chain, PAdES signing, TSA, cert-of-completion
│   │   └── src/
│   ├── pdf/                          # render, flatten fields, stamp signatures (pdf-lib/pdfjs)
│   ├── ai/                           # LlmClient interface + providers + prompts
│   └── sdk-node/                     # generated + hand-rolled Node SDK
├── apps/
│   ├── api/                          # Fastify REST API + OpenAPI
│   │   └── src/
│   │       ├── server.ts
│   │       ├── plugins/              # auth, db, redis, error handler, rate limit, swagger
│   │       ├── routes/               # envelopes, templates, recipients, signing, webhooks, auth...
│   │       ├── services/             # business logic (envelope, signing, audit, workflow)
│   │       └── integrations/         # stripe, salesforce, hubspot, saml, scim
│   ├── worker/                       # BullMQ processors: webhooks, email, sms, reminders, bulk, ai, pdf-assembly
│   │   └── src/queues/
│   ├── console/                      # Next.js sender/admin dashboard
│   └── widget/                       # Vite/Preact embeddable signing ceremony
└── tests/
    ├── fixtures/                     # sample PDFs, CSVs, SAML metadata, webhook payloads
    ├── integration/
    └── e2e/
```

The structure is additive: every later phase adds routes, services, queue processors, schema tables, and packages without restructuring earlier work.

---

## Phase 1: Foundation — Monorepo, Database, Auth, API Skeleton

### Purpose
Establish the buildable, testable skeleton: monorepo tooling, the hybrid Postgres schema for identity and multi-tenancy, RLS-based tenant isolation, authentication (sessions, API keys), the Fastify server with OpenAPI generation, and the Docker Compose dev environment. After this phase the API boots, serves a live OpenAPI spec, authenticates requests, and isolates tenants — nothing domain-specific yet, but everything else builds on it.

### Tasks

#### 1.1 — Monorepo, tooling, and Docker dev environment

**What**: pnpm + Turborepo workspace with Biome, TS strict config, and a one-command Docker Compose stack.

**Design**:
- `pnpm-workspace.yaml` lists `packages/*` and `apps/*`. `turbo.json` defines `build`, `lint`, `typecheck`, `test` pipelines with dependency-aware caching.
- `tsconfig.base.json`: `"strict": true`, `"noUncheckedIndexedAccess": true`, `"module": "NodeNext"`, `"target": "ES2023"`.
- `docker-compose.yml` services: `postgres:16` (with `pgcrypto`), `redis:7`, `minio` (+ `createbuckets` init), `mailpit` (SMTP sink with web UI), `api`, `worker`.
- `.env.example` keys: `DATABASE_URL`, `REDIS_URL`, `S3_ENDPOINT/S3_BUCKET/S3_ACCESS_KEY/S3_SECRET_KEY`, `SMTP_URL`, `JWT_SECRET`, `SIGNING_LINK_SECRET`, `PUBLIC_BASE_URL`, `LLM_PROVIDER/LLM_API_KEY`, `STRIPE_SECRET_KEY`, `TWILIO_*`.
- Config loaded once via a `zod`-validated `loadConfig()` in `packages/shared`; the process exits with a readable error listing missing/invalid keys.

**Testing**:
- `Unit: loadConfig with all required env → typed Config object with defaults applied`.
- `Unit: loadConfig missing DATABASE_URL → throws with "DATABASE_URL" in the message`.
- `Integration: docker compose up → api /healthz returns 200 and reports db+redis+s3 reachable`.

#### 1.2 — Database schema: identity, multi-tenancy, RLS (Drizzle)

**What**: The relational core tables plus RLS policies for tenant isolation.

**Design**: Implement these tables (from Data Model Suggestion 1/3) in `packages/db/src/schema`:
- `organizations` (id, name, slug unique, plan_tier, branding cols, `data_residency`, `hipaa_enabled`, soft delete).
- `users` (id, email, email_verified, full_name, phone, password_hash nullable, mfa_secret, timestamps; unique partial index on email where not deleted).
- `organization_memberships` (org_id, user_id, role enum `owner|admin|manager|member|viewer|api_service_account`, status, unique(org,user)).
- `api_keys` (org_id, name, `key_hash` SHA-256, `key_prefix`, `scopes text[]`, `environment test|live`, last_used_at, expires_at, revoked_at).
- `sessions` (id, user_id, refresh_token_hash, expires_at, ip, user_agent).

RLS (`packages/db/src/rls.sql`): enable RLS on tenant tables; policy `USING (organization_id = current_setting('app.current_org')::uuid)`. The DB plugin runs `SET LOCAL app.current_org = $1` at the start of each authenticated transaction.

```ts
// packages/shared/src/types/auth.ts
export type Role = 'owner'|'admin'|'manager'|'member'|'viewer'|'api_service_account';
export interface AuthContext {
  userId: string | null;        // null for API-key/service-account calls
  organizationId: string;
  role: Role;
  scopes: string[];
  via: 'session' | 'api_key';
  environment: 'test' | 'live';
}
```

**Testing**:
- `Integration (Testcontainers PG): apply migrations → all tables + indexes exist`.
- `Integration: insert two orgs + rows; query as org A with app.current_org=A → only A's rows returned (RLS)`.
- `Unit: api key generation → returns raw key once; only key_hash + key_prefix persisted`.

#### 1.3 — Fastify server, OpenAPI, error model, rate limiting

**What**: Boot the API with schema-validated routes, generated OpenAPI 3.1, a uniform error envelope, and per-key rate limiting.

**Design**:
- `@fastify/swagger` + `@fastify/swagger-ui` serve `/openapi.json` (OAS 3.1) and `/docs`. Every route declares `schema: { body, querystring, params, response }` from `packages/shared/src/schemas`.
- Uniform error envelope (JSON Schema 2020-12):
```jsonc
{ "error": { "type": "validation_error", "message": "string", "code": "string", "details": [ { "field": "string", "issue": "string" } ], "request_id": "uuid" } }
```
- `errorHandler` maps `ZodError`→422 `validation_error`, `NotFoundError`→404, `AuthError`→401/403, falls back to 500 `internal_error` (message hidden in prod, `request_id` logged).
- `@fastify/rate-limit` keyed by API key / session; defaults 100 req/min, configurable per plan tier.
- `GET /healthz` and `GET /v1/me` (returns `AuthContext`).

**Testing**:
- `Integration (inject): GET /openapi.json → valid OAS 3.1, contains /healthz and /v1/me`.
- `Integration: POST with bad body → 422 with field-level details and request_id`.
- `Integration: 101 rapid requests on a 100/min key → 429 with Retry-After`.

#### 1.4 — Authentication: sessions, API keys, signer-link tokens

**What**: Three auth paths feeding one `AuthContext`, plus the short-lived signer-link token used by the signing ceremony in later phases.

**Design**:
- `preHandler` auth plugin resolves, in order: `Authorization: Bearer <jwt>` (session), `Authorization: Bearer <api_key>` (prefix-matched, hash-compared, `last_used_at` touched), or signer token (Phase 3). Sets `request.auth: AuthContext`.
- Password hashing: `argon2id`. Session JWT: 15-min access + rotating refresh in `sessions`.
- Signer-link token (used Phase 3): `signLinkToken(recipientId, envelopeId, exp)` → HMAC-SHA256 (`SIGNING_LINK_SECRET`) compact token; `verifyLinkToken` checks signature + expiry + DB `access_token_hash` match.
- `requireScope(scope)` and `requireRole(...roles)` route guards.

**Testing**:
- `Unit: argon2 verify round-trips; wrong password → false`.
- `Integration: valid session JWT → /v1/me 200 with via:"session"`; `expired JWT → 401`.
- `Integration: valid live API key → 200 with environment:"live"`; `revoked key → 401`.
- `Unit: signer token tampered payload → verifyLinkToken throws`.

---

## Phase 2: Documents, Templates & Field Placement

### Purpose
Build document ingestion (upload to object storage, hash, page count, render previews) and the template system (template documents, roles, and JSONB field definitions with drag-and-drop coordinates). This is the preparation half of the product and the prerequisite for creating any envelope.

### Tasks

#### 2.1 — Document upload, storage, hashing, rendering

**What**: Upload PDFs to object storage, record SHA-256 + page count, and render per-page PNG previews.

**Design**:
- `POST /v1/documents` (`multipart`, `@fastify/multipart`, max 25 MB, `application/pdf` only) → streams to S3 key `org/{orgId}/docs/{uuid}/original.pdf`, computes SHA-256 while streaming, reads page count via `pdf-lib`.
- A worker job `pdf.render` rasterises each page to PNG (`pdfjs-dist`) at 150 DPI to `.../page-{n}.png` for the field-placement UI.
- `documents` table: id, org_id, file_name, file_type, file_size_bytes, storage_key, `original_hash_sha256`, page_count, `render_status pending|ready|failed`.
- `StorageService` interface (`put`, `get`, `getSignedUrl`, `delete`) with an S3 implementation; signed URLs expire in 15 min.

**Testing**:
- `Integration (MinIO): upload 3-page PDF → 201, object in S3, page_count=3, sha256 matches fixture`.
- `Integration: upload .docx → 415 unsupported_media_type`.
- `Integration: pdf.render job → page PNGs present, render_status=ready`.

#### 2.2 — Template CRUD with roles and JSONB fields

**What**: Reusable templates: documents, placeholder roles, and field definitions stored as JSONB.

**Design**:
- `templates` (org_id, name, description, status `draft|active|archived`, category, `signing_order sequential|parallel|mixed`, expiration_days, reminder_days, version, soft delete).
- `template_documents` links a `documents` row to a template with `display_order`.
- `template_roles` (template_id, role_name, role_type `signer|approver|cc|in_person_signer|notary`, signing_order, auth_method).
- Fields stored JSONB on `template_documents.fields` (Suggestion 3 hybrid approach) — array of:
```ts
export interface FieldDef {
  id: string;
  roleName: string;
  type: 'signature'|'initials'|'date_signed'|'text'|'checkbox'|'dropdown'|'radio'|'attachment'|'payment'|'stamp';
  page: number;
  x: number; y: number; w: number; h: number;   // 0..1 fraction of page
  required: boolean;
  label?: string;
  validation?: string;          // named rule or regex
  options?: string[];           // dropdown/radio
  defaultValue?: string;
  aiPlaced?: boolean; aiConfidence?: number;
}
```
- Endpoints: `POST/GET/PATCH/DELETE /v1/templates`, `POST /v1/templates/:id/documents`, `PUT /v1/templates/:id/fields` (replaces field array, validated against page count and known role names).

**Testing**:
- `Integration: create template + add document + PUT fields → fields persisted as JSONB, GET round-trips`.
- `Unit: field with page > document page_count → validation_error`.
- `Unit: field roleName not in template_roles → validation_error`.
- `Integration: archive template → status archived, excluded from default list`.

---

## Phase 3: Envelope Lifecycle & The Signing Ceremony (Core Value)

### Purpose
The heart of the product: create an envelope (from a template or ad-hoc upload), add recipients with a routing order, send it, let signers authenticate and fill/sign fields via a unique link, and transition the envelope through its lifecycle. After this phase a document can be signed end-to-end.

### Tasks

#### 3.1 — Envelope and recipient model + state machine

**What**: Envelope/recipient tables and an explicit, enforced state machine.

**Design**:
- `envelopes` (org_id, template_id nullable, subject, message, status, signing_order, expires_at, reminder fields, completion/void/decline fields, jurisdiction, `signature_level ses|aes|qes`, created_by, sent_by/at, soft delete).
- `envelope_documents` (envelope_id, file_name, original + signed storage keys, `original_hash_sha256`, `signed_hash_sha256`, `fields` JSONB snapshot copied from template at send).
- `recipients` (envelope_id, email, full_name, phone, role_name, recipient_type, signing_order nullable=parallel, status, auth_method, `auth_verified`, `access_token_hash`, access_expires_at, per-event timestamps, `signing_ip`, `signing_user_agent`, `device_fingerprint`, delegation cols).
- Envelope states: `draft → sent → delivered → partially_signed → completed`; plus `declined`, `voided`, `expired`, `correcting`. Recipient states: `pending → sent → delivered → viewed → signed|declined`.
- `WorkflowService.nextActionable(envelope)`: for sequential, returns the lowest-order recipient not yet `signed`; for parallel, all `pending` recipients. Transition functions are pure and reject illegal transitions (`InvalidTransitionError`).

```ts
export type EnvelopeStatus = 'draft'|'sent'|'delivered'|'partially_signed'|'completed'|'declined'|'voided'|'expired'|'correcting';
const ALLOWED: Record<EnvelopeStatus, EnvelopeStatus[]> = {
  draft: ['sent','voided'], sent: ['delivered','voided','expired'],
  delivered: ['partially_signed','completed','declined','voided','expired'],
  partially_signed: ['completed','declined','voided','expired'],
  completed: [], declined: [], voided: [], expired: ['correcting'], correcting: ['sent'],
};
```

**Testing**:
- `Unit: transition draft→completed → InvalidTransitionError`.
- `Unit: sequential nextActionable returns only order-1 until it signs, then order-2`.
- `Unit: parallel nextActionable returns all pending recipients`.

#### 3.2 — Create, send, and route envelopes

**What**: Endpoints to build an envelope and dispatch signer invitations.

**Design**:
- `POST /v1/envelopes` (from `template_id` + recipient role assignments, or ad-hoc `document_id`s + inline fields). Copies documents and field defs into `envelope_documents.fields` (snapshot — templates may later change).
- `POST /v1/envelopes/:id/send`: validates every required role is mapped to a recipient and every field has an owning recipient; transitions `draft→sent`; for each currently-actionable recipient generates a signer token, stores `access_token_hash`, and enqueues `email.send` (invitation with link `${PUBLIC_BASE_URL}/sign/{token}`); writes audit events (Phase 4).
- `POST /v1/envelopes/:id/void` (reason required), `POST /v1/envelopes/:id/resend`.
- Reminder + expiry: on send, schedule a delayed BullMQ `reminder.tick` per `reminder_interval_days` and an `envelope.expire` job at `expires_at`.

**Testing**:
- `Integration: send envelope missing a required-role recipient → 422`.
- `Integration: send sequential envelope → only order-1 recipient gets an email (Mailpit), status=sent`.
- `Integration: void sent envelope → status=voided, pending signer tokens rejected afterward`.

#### 3.3 — Signing ceremony API + embeddable widget

**What**: The signer-facing flow: open by token, authenticate (email/SMS OTP), view documents, fill fields, and submit signature — plus the embeddable widget that drives it.

**Design**:
- `GET /v1/sign/:token` (no session; signer token): returns envelope subject, the recipient's documents with signed preview URLs, the recipient's fields, and required auth method. Sets recipient `viewed`.
- SMS OTP: `POST /v1/sign/:token/otp` sends a 6-digit code (hashed, 10-min expiry, max 5 attempts) via `SmsProvider`; `POST /v1/sign/:token/otp/verify` marks `auth_verified`. Email-link method counts the link click as verification (IAL1 per NIST SP 800-63-3).
- `POST /v1/sign/:token/fields` saves field values (validated against `FieldDef`); `POST /v1/sign/:token/complete` requires all required fields filled, records the signature (Phase 5 wires cryptographic signing), transitions the recipient to `signed`, advances the workflow (notify next recipient or complete the envelope), and enqueues `pdf.assemble` on completion.
- `POST /v1/sign/:token/decline` (reason) → recipient `declined`, envelope `declined`.
- Widget (`apps/widget`): Preact bundle mountable as `<script>`-injected `<iframe>` or web component; `postMessage` events `loaded|viewed|signed|declined|completed` for the host page; uses only the `/v1/sign/*` endpoints.

**Testing**:
- `Integration: GET /v1/sign/:validToken → 200 with recipient fields; recipient.viewed_at set`.
- `Integration: complete with a required field empty → 422`.
- `Integration: OTP wrong 5x → locked, 6th attempt 429/403`.
- `E2E (Playwright): two-party sequential — signer 1 signs → signer 2 emailed → signer 2 signs → envelope completed`.
- `E2E: widget in a host page emits postMessage "completed"`.

---

## Phase 4: Tamper-Evident Audit Trail & Certificate of Completion

### Purpose
Implement the legal-evidence layer that differentiates this platform: an append-only, hash-chained audit log of every lifecycle event, and a sealed certificate of completion attached to every finished envelope. Required by ESIGN/UETA/eIDAS evidentiary expectations.

### Tasks

#### 4.1 — Append-only hash-chained audit events

**What**: Immutable audit log with a per-envelope hash chain for tamper evidence.

**Design**:
- `audit_events` table (from Suggestion 1): org_id, envelope_id, document_id?, recipient_id?, actor_id?, `event_type`, `event_category`, description, ip_address, user_agent, device_fingerprint, `document_hash?`, `previous_event_hash`, `event_hash`, occurred_at. A Postgres trigger raises on `UPDATE`/`DELETE` (append-only enforcement). Table is range-partitioned by month.
- `AuditService.record(event)`: computes `event_hash = sha256(canonicalJSON(payload) + previous_event_hash)` where `previous_event_hash` is the latest event for that envelope (serialised via `SELECT ... FOR UPDATE` on the envelope row to avoid races). Every state-changing service call goes through it.
- `verifyChain(envelopeId)`: recomputes hashes start-to-end; returns `{ valid, brokenAtEventId? }`.
- Event names follow a registry in `packages/shared/src/events` and map to CloudEvents `type` (Phase 6).

**Testing**:
- `Integration: sign flow → ordered audit events (envelope.sent, recipient.viewed, recipient.signed, envelope.completed) with linked hash chain`.
- `Integration: attempt UPDATE on audit_events → DB error`.
- `Unit: verifyChain on intact chain → valid:true`; `tamper one row's description in a test harness → valid:false with brokenAtEventId`.

#### 4.2 — Certificate of completion

**What**: Generate a sealed PDF certificate summarising the signing ceremony, attached to the completed envelope.

**Design**:
- On `envelope.completed`, worker job `cert.generate` builds a JSON summary (envelope id, subject, each recipient's name/email, auth method + IAL, timestamps, IP, document hashes) and renders a PDF (`pdf-lib`).
- `certificates_of_completion` table: envelope_id unique, `certificate_data` JSON, `certificate_hash` SHA-256, `sealed_hash` (HMAC over the hash with the platform signing key), `signing_key_id`, pdf storage key.
- `GET /v1/envelopes/:id/certificate` returns a signed URL to the PDF.

**Testing**:
- `Integration: complete envelope → certificate row + PDF in storage; sealed_hash verifies against certificate_hash`.
- `Integration: GET certificate before completion → 404/409`.
- `Unit: certificate_data contains every recipient and their IAL`.

---

## Phase 5: Cryptographic PAdES Signing & Trusted Timestamping

### Purpose
Turn "filled PDF" into a legally robust, independently verifiable signed document: flatten field values into the PDF, apply a PAdES (ETSI EN 319 142) PKCS#7 signature over ISO 32000-2, and embed an RFC 3161 trusted timestamp for long-term validation. This is what makes the output stand up as a Simple/Advanced electronic signature.

### Tasks

#### 5.1 — PDF assembly and field flattening

**What**: Compose the final PDF by stamping recipients' field values and signature images onto the original document.

**Design**:
- Worker job `pdf.assemble` (enqueued on envelope completion): loads the original from storage, for each `FieldDef` draws value/signature image/date at `(x,y,w,h)` converted from page fractions to PDF points (`pdf-lib`), flattens, computes `signed_hash_sha256`, stores to `.../signed.pdf`.
- Signature images: drawn signatures uploaded as PNG during the ceremony; typed signatures rendered server-side in a script font.

**Testing**:
- `Integration: assemble 2-signer doc → signed PDF has both signatures on correct pages; text fields rendered`.
- `Unit: fraction→points conversion correct for A4 and Letter at known coordinates`.

#### 5.2 — PAdES signature + RFC 3161 timestamp

**What**: Apply a detached PKCS#7/CMS signature embedded in the PDF per PAdES, with an embedded TSA timestamp.

**Design**:
- `crypto` package: `signPdfPades(pdfBytes, { cert, privateKey, tsaUrl })` using `@signpdf/signpdf` + `node-forge`. Builds the PKCS#7 SignedData (RFC 8017 RSA, SHA-256), requests an RFC 3161 token from the configured TSA, embeds it as an unsigned attribute (timestamp token) for LTV.
- Platform-held signing certificate (X.509, RFC 5280) configured per-org for SES/AES; cert chain (`certificate_chain_pem`) recorded in `signatures`.
- `signatures` table populated: signature_type, document_hash_at_signing, signature_hash, certificate fields, `tsa_token` (BYTEA), `tsa_timestamp`, signing_ip/user_agent/device_fingerprint.
- `verifySignature(pdf)` validates the embedded PKCS#7 and timestamp; exposed at `POST /v1/verify` (accepts an uploaded signed PDF).

**Testing**:
- `Integration (mocked TSA): sign assembled PDF → PDF validates in a PAdES verifier; signatures row populated`.
- `Integration: tamper one byte of signed PDF → verifySignature → invalid`.
- `Integration (real TSA, optional/marked): timestamp token present and within clock skew`.

---

## Phase 6: Webhooks, Developer SDK & API Sandbox

### Purpose
Deliver the developer-platform promise: CloudEvents-shaped webhooks with HMAC signing and durable retry, a test/live sandbox separation, and a published Node SDK generated from the OpenAPI spec. After this phase the platform is genuinely "developer-first".

### Tasks

#### 6.1 — Webhook endpoints, delivery, retries (CloudEvents)

**What**: Register endpoints and deliver lifecycle events reliably with signatures and backoff.

**Design**:
- `webhook_endpoints` (org_id, url, `secret_hash`, `events text[]`, status) and `webhook_deliveries` (endpoint_id, audit_event_id, status, attempt_count, max_attempts, response_status, next_attempt_at).
- On each `AuditService.record`, fan out a `webhook.deliver` job per matching endpoint. Payload is a CloudEvents 1.0 envelope:
```jsonc
{ "specversion": "1.0", "id": "<uuid>", "source": "/orgs/{orgId}", "type": "com.dsign.envelope.completed",
  "time": "<iso>", "datacontenttype": "application/json", "data": { /* event-specific */ } }
```
- HMAC-SHA256 signature over the raw body in `X-DSign-Signature`, timestamp in `X-DSign-Timestamp`. Retry with exponential backoff (1m, 5m, 30m, 2h, 6h), max 5; endpoint auto-`disabled` after sustained failure. `GET /v1/webhooks/:id/deliveries` for inspection; `POST /v1/webhooks/deliveries/:id/replay`.

**Testing**:
- `Integration (mock receiver): completed envelope → CloudEvents payload with valid HMAC delivered`.
- `Integration: receiver returns 500 → delivery retried per backoff, status=retrying`.
- `Integration: invalid signature recomputation in test → mismatch detected`.

#### 6.2 — Test/live sandbox separation

**What**: Full end-to-end testing without sending real emails/SMS or applying production signatures.

**Design**:
- API keys carry `environment test|live` → propagated into `AuthContext.environment` and stamped on every envelope. Test-mode: emails/SMS captured (not sent), signing certificate is a clearly-marked sandbox cert, certificate-of-completion watermarked "TEST".
- `GET /v1/envelopes?environment=test` lists only sandbox data; test and live data never mix.

**Testing**:
- `Integration: test-key envelope completes → no outbound email/SMS, watermarked cert`.
- `Integration: live-key cannot read test envelope and vice versa`.

#### 6.3 — Node SDK generation

**What**: A typed Node SDK published from the OpenAPI spec.

**Design**:
- `packages/sdk-node`: generate a typed client from `/openapi.json` (openapi-typescript + a thin fetch wrapper) plus hand-rolled helpers (`client.envelopes.createFromTemplate(...)`, webhook signature verification `verifyWebhook(body, sig, secret)`).
- README quickstart: create template → send envelope → handle webhook.

**Testing**:
- `Integration: SDK against running API (Testcontainers) → create+send envelope succeeds`.
- `Unit: verifyWebhook accepts a correctly signed body, rejects tampered body`.

---

## Phase 7: AI-Native Features

### Purpose
Deliver the AI differentiators from the README: field auto-placement on uploaded documents, document-type classification for template routing, and signer identity risk scoring. These are additive services behind the provider-agnostic `LlmClient`.

### Tasks

#### 7.1 — AI field auto-placement

**What**: Detect where signature/initials/date/text fields belong on an uploaded PDF and propose `FieldDef`s.

**Design**:
- `ai.placeFields` job: rasterised pages (Phase 2.1) + extracted text/coordinates sent to the LLM with a structured-output prompt returning candidate fields with bounding boxes and confidence. System prompt instructs it to find signature lines, date lines, initial blocks, and named-party fields and return strict JSON matching `FieldDef[]` (coordinates as page fractions).
- Results written as `FieldDef` with `aiPlaced:true` and `aiConfidence`; `POST /v1/documents/:id/suggest-fields` returns them for human review (never auto-finalised).

**Testing**:
- `Integration (mocked LLM): fixture PDF → returns valid FieldDef[] within page bounds, aiPlaced=true`.
- `Unit: malformed LLM JSON → repaired/validated or rejected with clear error, no partial fields persisted`.

#### 7.2 — Document classification & 7.3 — signer risk scoring

**What**: Classify an uploaded document to suggest a template/workflow; score a signing attempt for fraud risk.

**Design**:
- `ai.classify`: returns `{ category, suggestedTemplateId?, confidence }` from document text; surfaced at upload.
- `RiskService.score(signingAttempt)`: combines device fingerprint reuse, IP/geo vs. recipient history, time-to-sign anomalies, and an LLM assessment of context → `{ score 0..1, signals[], recommendation: allow|step_up|review }`. A score above threshold forces step-up auth (e.g. SMS OTP) before `complete`. Stored on the audit event.

**Testing**:
- `Integration (mocked LLM): NDA fixture → category "nda", confidence > 0.5`.
- `Unit: same device + new geo + sub-2s sign → high score, recommendation step_up`.
- `Integration: high-risk attempt with email-only auth → /complete blocked until OTP`.

---

## Phase 8: Enterprise — SSO (SAML/OIDC), SCIM, Bulk Send, Payments, Compliance Routing

### Purpose
Round out the enterprise and high-volume "Should-have" features so the platform is procurement-ready: SAML/OIDC SSO, SCIM provisioning, bulk send from CSV, Stripe payment at signing, and SES/AES/QES jurisdiction routing.

### Tasks

#### 8.1 — SAML 2.0 / OIDC SSO + SCIM 2.0 provisioning

**What**: Per-org enterprise SSO and automated user provisioning.

**Design**:
- `sso_configurations` (org_id unique, protocol `saml|oidc`, SAML entity/SSO/SLO URLs + cert, OIDC issuer/client creds encrypted, `enforce_sso`, `auto_provision`, `default_role`).
- SAML via `@node-saml/node-saml`: `GET /v1/auth/saml/:orgSlug/login`, `POST /v1/auth/saml/:orgSlug/acs`; OIDC via `openid-client`. Successful assertion → find/provision user + membership → issue session JWT.
- SCIM 2.0 router (RFC 7643/7644) under `/scim/v2` (Bearer token per org): `Users` and `Groups` CRUD mapping to users/memberships.

**Testing**:
- `Integration (fixture IdP metadata): SAML ACS with valid signed assertion → session issued, user provisioned`.
- `Integration: SCIM POST /Users → membership created; DELETE → deactivated`.
- `Integration: invalid SAML signature → 401`.

#### 8.2 — Bulk send from CSV

**What**: Send one template to many recipients from a CSV.

**Design**:
- `bulk_send_jobs` / `bulk_send_items` (from Suggestion 1). `POST /v1/templates/:id/bulk-send` uploads CSV (columns map to template roles + merge fields). Worker `bulk.process` creates and sends one envelope per row, updating counts; partial failures recorded per item.
- `GET /v1/bulk-send/:id` reports progress.

**Testing**:
- `Integration: 100-row CSV → 100 envelopes created/sent, sent_count=100`.
- `Integration: row with invalid email → that item failed, others succeed`.

#### 8.3 — Stripe payment at signing & 8.4 — SES/AES/QES routing

**What**: Collect payment during the ceremony; auto-select signature assurance level by jurisdiction/document.

**Design**:
- `payments` table + Stripe PaymentIntents. A `payment` field type in the ceremony collects funds before `complete`; Stripe webhook reconciles `succeeded|failed`.
- `ComplianceService.requiredLevel(jurisdiction, documentCategory)` → `ses|aes|qes`. SES = platform cert; AES = X.509 cert + OCSP/CRL checked signer cert; QES routes to a configured external trust service provider (interface only — `QesProvider` with one reference implementation hook). The chosen level drives the Phase 5 signing path and is recorded on the envelope.

**Testing**:
- `Integration (Stripe test mode): payment field → PaymentIntent succeeds → /complete allowed; declined card → blocked`.
- `Unit: requiredLevel(eu, "mortgage") → qes; requiredLevel(us, "nda") → ses`.
- `Integration: AES envelope → signer cert OCSP-checked before signing`.

---

## Phase 9: Sender Console, Hardening & Self-Host Packaging

### Purpose
Ship the human-facing dashboard, finalise security/compliance hardening (GDPR/HIPAA data handling, RLS coverage audit, rate-limit/abuse), and package the whole stack for one-command self-hosting — the project's core positioning.

### Tasks

#### 9.1 — Next.js sender/admin console

**What**: Dashboard to manage templates, create/track envelopes, view audit trails, and configure the org.

**Design**:
- Next.js 15 App Router app (`apps/console`) talking to the REST API with session auth. Screens: envelope list + status pipeline, template editor with drag-and-drop field placement (renders page PNGs, writes `FieldDef`s, surfaces AI suggestions), recipient routing builder, audit-trail viewer (with chain-verify badge), org settings (branding, API keys, webhooks, SSO).

**Testing**:
- `E2E (Playwright): create template via UI, place fields, send to two signers, watch status reach completed`.
- `E2E: audit viewer shows chain-valid badge; certificate downloadable`.

#### 9.2 — Hardening, compliance & self-host packaging

**What**: Security/compliance pass and production packaging.

**Design**:
- GDPR: `DELETE /v1/recipients/:id/pii` (right-to-erasure scrubs PII while preserving hash-chain integrity via tombstones); data-residency honoured by storage bucket region. HIPAA-mode flag toggles stricter retention + access logging.
- Audit: automated test asserting RLS is enabled on every tenant table; dependency and secret scanning in CI; per-endpoint rate limits reviewed.
- Packaging: production `docker-compose.prod.yml` + Helm chart; `make bootstrap` runs migrations, seeds an admin org, prints credentials. README self-host quickstart.

**Testing**:
- `Integration: erase recipient PII → fields nulled/tombstoned, verifyChain still valid`.
- `Test: every table with organization_id has an RLS policy (introspection assertion)`.
- `E2E: fresh docker compose up + make bootstrap → sign a document end-to-end with zero external accounts (MinIO + Mailpit + mock TSA)`.

---

## Phase 10 (Backlog): CLM, AI Drafting, MCP Server, Jurisdiction eSign

### Purpose
Differentiating "Nice-to-have" features captured for the roadmap once the core platform is solid: post-signature obligation tracking and renewal alerts, AI contract drafting from prompts, an MCP server exposing the API to LLM agents, and jurisdiction-specific eSign (Aadhaar/ZERTES, EUDI Wallet identity signal).

### Tasks (design sketch — implement after Phases 1–9)
- **10.1 Obligation tracking & renewals**: extract dates/obligations from completed PDFs (LLM), store as structured `obligations` rows, schedule renewal reminders.
- **10.2 AI drafting**: generate a draft agreement from structured deal terms + jurisdiction, producing a template.
- **10.3 MCP server**: an MCP-compliant server (per standards.md note) exposing `create_envelope`, `send`, `get_status` tools so any LLM agent can drive signing in natural language.
- **10.4 Jurisdiction eSign**: EUDI Wallet assertion as an IAL signal; Aadhaar eSign (India) and ZERTES (Switzerland) provider hooks behind the existing identity-verification interface.

**Testing**: each carries its own unit + mocked-integration tests following the patterns above; deferred until the backlog is scheduled.

---

## Phase Summary & Dependencies

```
Phase 1: Foundation (monorepo, DB, auth, API)        ─── required by everything
    │
Phase 2: Documents & Templates                       ─── requires 1
    │
Phase 3: Envelope Lifecycle & Signing Ceremony       ─── requires 2   ◀ CORE VALUE SHIPS HERE
    │
    ├── Phase 4: Audit Trail & Certificate            ─── requires 3
    │       │
    │       └── Phase 5: PAdES Signing & Timestamp    ─── requires 4 (audit) + 3 (assembly)
    │
    ├── Phase 6: Webhooks, SDK, Sandbox               ─── requires 3 (+4 for event fan-out)   ║ parallel with 5
    │
    └── Phase 7: AI Features                          ─── requires 2 (placement) + 3 (risk)   ║ parallel with 5,6
            │
Phase 8: Enterprise (SSO/SCIM/Bulk/Pay/Compliance)   ─── requires 3,5,6
    │
Phase 9: Console, Hardening, Self-Host Packaging     ─── requires all prior
    │
Phase 10: Backlog (CLM, AI drafting, MCP, eSign)     ─── requires 9
```

Parallelism: after Phase 3 lands, Phases **4, 6, and 7** can proceed concurrently (Phase 5 depends on 4). Phase 8's sub-tasks (8.1 SSO, 8.2 bulk, 8.3 payments, 8.4 compliance) are independent of each other and can be split across contributors.

---

## Definition of Done (per phase)

A phase is complete only when all of the following hold:

1. All tasks implemented and merged.
2. All unit and integration tests pass (Vitest); E2E tests for the phase pass (Playwright) where specified.
3. Biome lint + format pass with no errors.
4. `tsc --noEmit` typecheck passes across all affected workspace packages.
5. `docker compose up` builds and boots the full stack; `GET /healthz` reports all dependencies healthy.
6. The phase's user-facing capability works end-to-end against the local stack (MinIO + Mailpit + mock TSA — no external accounts required).
7. New configuration keys added to `.env.example` and documented.
8. New/changed API endpoints appear in the generated `/openapi.json` (OAS 3.1) and validate against JSON Schema.
9. Drizzle migrations generated, checked in, and reversible; RLS policies present on any new tenant table.
10. For phases touching signing or audit: `verifyChain` and signature verification pass on a freshly produced document.
```
