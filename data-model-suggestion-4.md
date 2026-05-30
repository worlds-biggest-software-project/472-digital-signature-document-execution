# Data Model Suggestion 4: Graph Database + Specialized Storage (Neo4j + PostgreSQL + MinIO)

> Project: Digital Signature & Document Execution (Candidate #472)
> Model Type: Graph database (Neo4j) for relationships and workflows, PostgreSQL for transactional data, MinIO/S3 for documents, with an append-only audit ledger

---

## Design Philosophy

This model treats the digital signature platform as fundamentally a **relationship and workflow problem**, not just a data storage problem. The core insight is that the entities in this domain — organizations, users, templates, envelopes, documents, recipients, signatures, and audit events — form a rich, deeply interconnected graph where the **relationships themselves carry critical business meaning**.

Consider the questions a digital signature platform must answer efficiently:

- "Show me all envelopes where Jane Smith was a signer AND John Doe was the sender AND the template was the Standard NDA" — This is a multi-hop graph traversal.
- "Which organizations have users who have signed documents for other organizations?" — Cross-tenant relationship analysis.
- "What is the complete chain of custody for this document, including who created the template, who sent the envelope, who viewed it, and who signed it?" — A path traversal through the audit graph.
- "Which templates are most commonly used together? Which signing workflows correlate with faster completion times?" — Graph analytics.
- "Show me the delegation chain: Alice delegated to Bob, who delegated to Carol, who signed" — Recursive relationship traversal.

Relational databases answer these questions with expensive multi-table JOINs. Graph databases answer them by traversing relationships directly, which is both faster and more natural for this domain.

This model uses **polyglot persistence**: Neo4j for the relationship graph and workflow state, PostgreSQL for transactional operations and structured queries, and object storage (MinIO/S3) for document files. An append-only audit ledger in PostgreSQL provides the tamper-evident compliance layer.

---

## Architecture Overview

```
┌──────────────────────────────────────────────────────────────────┐
│                        API Layer                                  │
│                   (REST + GraphQL)                                │
└──────────────┬───────────────┬───────────────┬───────────────────┘
               │               │               │
    ┌──────────▼──────────┐ ┌──▼────────┐ ┌────▼──────────────┐
    │      Neo4j          │ │ PostgreSQL│ │ MinIO / S3        │
    │                     │ │           │ │                   │
    │ - Entity graph      │ │ - Auth    │ │ - Original PDFs   │
    │ - Workflow state    │ │ - Sessions│ │ - Signed PDFs     │
    │ - Relationships     │ │ - API keys│ │ - Signature images│
    │ - Audit graph       │ │ - Payments│ │ - TSA tokens      │
    │ - Template library  │ │ - Webhooks│ │ - Certificates    │
    │ - Signing ceremony  │ │ - Audit   │ │                   │
    │   state machine     │ │   ledger  │ │                   │
    │ - Analytics         │ │ (append)  │ │                   │
    └─────────────────────┘ └───────────┘ └───────────────────┘
```

---

## Neo4j Graph Schema

### Node Types

```cypher
// =============================================================================
// ORGANIZATION
// =============================================================================

CREATE CONSTRAINT org_id_unique IF NOT EXISTS
FOR (o:Organization) REQUIRE o.id IS UNIQUE;

// Example node:
// (:Organization {
//     id: "org-123",
//     name: "Acme Corporation",
//     slug: "acme-corp",
//     plan_tier: "business",
//     data_residency: "us",
//     settings: {
//         brand_color: "#1a73e8",
//         logo_url: "https://...",
//         default_expiration_days: 30,
//         default_auth_method: "email",
//         hipaa_enabled: false
//     },
//     created_at: datetime("2026-01-15T10:00:00Z"),
//     updated_at: datetime("2026-06-15T14:00:00Z")
// })

// =============================================================================
// USER
// =============================================================================

CREATE CONSTRAINT user_id_unique IF NOT EXISTS
FOR (u:User) REQUIRE u.id IS UNIQUE;

CREATE INDEX user_email_index IF NOT EXISTS
FOR (u:User) ON (u.email);

// (:User {
//     id: "user-456",
//     email: "john@acme.com",
//     full_name: "John Doe",
//     avatar_url: "https://...",
//     last_login_at: datetime("2026-06-15T09:00:00Z"),
//     created_at: datetime("2026-02-01T...")
// })

// =============================================================================
// TEMPLATE
// =============================================================================

CREATE CONSTRAINT template_id_unique IF NOT EXISTS
FOR (t:Template) REQUIRE t.id IS UNIQUE;

// (:Template {
//     id: "tmpl-789",
//     name: "Standard NDA",
//     description: "Non-disclosure agreement for vendor onboarding",
//     status: "active",
//     category: "Legal",
//     version: 3,
//     signing_order: "sequential",
//     expiration_days: 30,
//     created_at: datetime("2026-03-01T...")
// })

// =============================================================================
// TEMPLATE ROLE (placeholder for a signer position in a template)
// =============================================================================

CREATE CONSTRAINT template_role_id_unique IF NOT EXISTS
FOR (tr:TemplateRole) REQUIRE tr.id IS UNIQUE;

// (:TemplateRole {
//     id: "role-001",
//     role_name: "Disclosing Party",
//     role_type: "signer",
//     signing_order: 1,
//     auth_method: "email"
// })

// =============================================================================
// TEMPLATE DOCUMENT
// =============================================================================

CREATE CONSTRAINT template_doc_id_unique IF NOT EXISTS
FOR (td:TemplateDocument) REQUIRE td.id IS UNIQUE;

// (:TemplateDocument {
//     id: "tdoc-001",
//     file_name: "nda-template-v3.pdf",
//     file_type: "application/pdf",
//     file_size_bytes: 245760,
//     storage_key: "templates/tmpl-789/nda-template-v3.pdf",
//     storage_bucket: "docs-us-east-1",
//     page_count: 4,
//     display_order: 0
// })

// =============================================================================
// FIELD DEFINITION (placed on a template document for a specific role)
// =============================================================================

CREATE CONSTRAINT field_def_id_unique IF NOT EXISTS
FOR (fd:FieldDefinition) REQUIRE fd.id IS UNIQUE;

// (:FieldDefinition {
//     id: "fld-001",
//     field_type: "signature",
//     label: "Signature",
//     is_required: true,
//     page_number: 4,
//     x_position: 15.5,
//     y_position: 82.3,
//     width: 25.0,
//     height: 5.0,
//     ai_placed: true,
//     ai_confidence: 0.94
// })

// =============================================================================
// ENVELOPE (the signing transaction)
// =============================================================================

CREATE CONSTRAINT envelope_id_unique IF NOT EXISTS
FOR (e:Envelope) REQUIRE e.id IS UNIQUE;

CREATE INDEX envelope_status_index IF NOT EXISTS
FOR (e:Envelope) ON (e.status);

// (:Envelope {
//     id: "env-abc",
//     subject: "NDA - Acme / Globex Partnership",
//     message: "Please review and sign the attached NDA.",
//     status: "partially_signed",
//     signing_order: "sequential",
//     jurisdiction: "us",
//     signature_level: "ses",
//     expires_at: datetime("2026-07-15T00:00:00Z"),
//     sent_at: datetime("2026-06-15T10:00:00Z"),
//     completed_at: null,
//     created_at: datetime("2026-06-14T16:00:00Z")
// })

// =============================================================================
// ENVELOPE DOCUMENT (a document file within an envelope)
// =============================================================================

CREATE CONSTRAINT env_doc_id_unique IF NOT EXISTS
FOR (ed:EnvelopeDocument) REQUIRE ed.id IS UNIQUE;

// (:EnvelopeDocument {
//     id: "edoc-001",
//     file_name: "nda-acme-globex.pdf",
//     file_type: "application/pdf",
//     file_size_bytes: 256000,
//     original_storage_key: "envelopes/env-abc/original/nda-acme-globex.pdf",
//     original_hash_sha256: "e3b0c44298fc1c149afbf4c8996fb924...",
//     signed_storage_key: null,
//     signed_hash_sha256: null,
//     page_count: 4,
//     display_order: 0
// })

// =============================================================================
// RECIPIENT (a person who must act on an envelope)
// =============================================================================

CREATE CONSTRAINT recipient_id_unique IF NOT EXISTS
FOR (r:Recipient) REQUIRE r.id IS UNIQUE;

CREATE INDEX recipient_email_index IF NOT EXISTS
FOR (r:Recipient) ON (r.email);

CREATE INDEX recipient_status_index IF NOT EXISTS
FOR (r:Recipient) ON (r.status);

// (:Recipient {
//     id: "rec-xyz",
//     email: "jane@globex.com",
//     full_name: "Jane Smith",
//     recipient_type: "signer",
//     status: "signed",
//     signing_order: 1,
//     auth_method: "sms_otp",
//     access_token_hash: "a1b2c3...",
//     sent_at: datetime("2026-06-15T10:01:00Z"),
//     viewed_at: datetime("2026-06-15T14:20:00Z"),
//     signed_at: datetime("2026-06-15T14:32:17Z")
// })

// =============================================================================
// FIELD INSTANCE (a field assigned to a recipient within an envelope)
// =============================================================================

CREATE CONSTRAINT field_instance_id_unique IF NOT EXISTS
FOR (fi:FieldInstance) REQUIRE fi.id IS UNIQUE;

// (:FieldInstance {
//     id: "finst-001",
//     field_type: "signature",
//     label: "Your Signature",
//     is_required: true,
//     page_number: 4,
//     x_position: 15.5,
//     y_position: 82.3,
//     width: 25.0,
//     height: 5.0,
//     value: null,
//     filled_at: null
// })

// =============================================================================
// SIGNATURE (cryptographic signature record)
// =============================================================================

CREATE CONSTRAINT signature_id_unique IF NOT EXISTS
FOR (s:Signature) REQUIRE s.id IS UNIQUE;

// (:Signature {
//     id: "sig-001",
//     signature_type: "drawn",
//     signature_image_key: "sigs/env-abc/rec-xyz/drawn.png",
//     document_hash_at_signing: "e3b0c44298fc1c149afbf4c8996fb924...",
//     signature_hash: "7d793037a076...",
//     signed_at: datetime("2026-06-15T14:32:17Z"),
//     signing_ip: "203.0.113.42",
//     user_agent: "Mozilla/5.0 ..."
// })

// =============================================================================
// IDENTITY VERIFICATION
// =============================================================================

CREATE CONSTRAINT verification_id_unique IF NOT EXISTS
FOR (v:IdentityVerification) REQUIRE v.id IS UNIQUE;

// (:IdentityVerification {
//     id: "ver-001",
//     method: "sms_otp",
//     status: "passed",
//     verified_at: datetime("2026-06-15T14:29:12Z"),
//     details: {
//         phone: "+1234567890",
//         attempts: 1
//     }
// })

// =============================================================================
// AUDIT EVENT (node in the audit graph)
// =============================================================================

CREATE CONSTRAINT audit_event_id_unique IF NOT EXISTS
FOR (ae:AuditEvent) REQUIRE ae.id IS UNIQUE;

CREATE INDEX audit_event_type_index IF NOT EXISTS
FOR (ae:AuditEvent) ON (ae.event_type);

// (:AuditEvent {
//     id: "evt-001",
//     event_type: "recipient.signed",
//     event_category: "recipient",
//     description: "Jane Smith signed the document",
//     ip_address: "203.0.113.42",
//     user_agent: "Mozilla/5.0 ...",
//     event_hash: "abc123...",
//     previous_hash: "xyz789...",
//     occurred_at: datetime("2026-06-15T14:32:17Z")
// })

// =============================================================================
// CERTIFICATE OF COMPLETION
// =============================================================================

CREATE CONSTRAINT coc_id_unique IF NOT EXISTS
FOR (coc:CertificateOfCompletion) REQUIRE coc.id IS UNIQUE;

// (:CertificateOfCompletion {
//     id: "coc-001",
//     ceremony_hash: "abc123...",
//     sealed_hash: "def456...",
//     signing_key_id: "key-2026-06",
//     pdf_storage_key: "coc/env-abc/certificate.pdf",
//     generated_at: datetime("2026-06-15T15:00:00Z")
// })

// =============================================================================
// PAYMENT
// =============================================================================

CREATE CONSTRAINT payment_id_unique IF NOT EXISTS
FOR (p:Payment) REQUIRE p.id IS UNIQUE;

// (:Payment {
//     id: "pay-001",
//     amount_cents: 50000,
//     currency: "USD",
//     status: "succeeded",
//     provider: "stripe",
//     provider_reference: "pi_1234...",
//     paid_at: datetime("2026-06-15T14:35:00Z")
// })
```

### Relationship Types

```cypher
// =============================================================================
// ORGANIZATIONAL RELATIONSHIPS
// =============================================================================

// User belongs to organization with a specific role
// (:User)-[:MEMBER_OF {role: "admin", joined_at: datetime(...)}]->(:Organization)

// User created a template
// (:User)-[:CREATED]->(:Template)

// Template belongs to organization
// (:Template)-[:BELONGS_TO]->(:Organization)

// Template has roles
// (:Template)-[:HAS_ROLE]->(:TemplateRole)

// Template has documents
// (:Template)-[:HAS_DOCUMENT {display_order: 0}]->(:TemplateDocument)

// Field definitions are placed on template documents for specific roles
// (:FieldDefinition)-[:PLACED_ON]->(:TemplateDocument)
// (:FieldDefinition)-[:ASSIGNED_TO_ROLE]->(:TemplateRole)

// =============================================================================
// ENVELOPE RELATIONSHIPS
// =============================================================================

// Envelope belongs to organization
// (:Envelope)-[:BELONGS_TO]->(:Organization)

// Envelope created from template
// (:Envelope)-[:CREATED_FROM]->(:Template)

// User created/sent envelope
// (:User)-[:CREATED]->(:Envelope)
// (:User)-[:SENT {sent_at: datetime(...)}]->(:Envelope)

// Envelope contains documents
// (:Envelope)-[:CONTAINS_DOCUMENT {display_order: 0}]->(:EnvelopeDocument)

// Envelope has recipients
// (:Envelope)-[:HAS_RECIPIENT]->(:Recipient)

// =============================================================================
// RECIPIENT & SIGNING RELATIONSHIPS
// =============================================================================

// Recipient is linked to a platform user (if they have an account)
// (:Recipient)-[:IS_USER]->(:User)

// Recipient fills a role from the template
// (:Recipient)-[:FILLS_ROLE]->(:TemplateRole)

// Recipient has field instances to fill
// (:Recipient)-[:HAS_FIELD]->(:FieldInstance)

// Field instance is on a specific document
// (:FieldInstance)-[:ON_DOCUMENT]->(:EnvelopeDocument)

// Recipient applied a signature
// (:Recipient)-[:APPLIED_SIGNATURE]->(:Signature)

// Signature is on a specific field and document
// (:Signature)-[:ON_FIELD]->(:FieldInstance)
// (:Signature)-[:ON_DOCUMENT]->(:EnvelopeDocument)

// Recipient underwent identity verification
// (:Recipient)-[:VERIFIED_BY]->(:IdentityVerification)

// Recipient delegated to another recipient
// (:Recipient)-[:DELEGATED_TO {reason: "Out of office", delegated_at: datetime(...)}]->(:Recipient)

// Recipient made a payment
// (:Recipient)-[:MADE_PAYMENT]->(:Payment)
// (:Payment)-[:FOR_ENVELOPE]->(:Envelope)

// =============================================================================
// AUDIT GRAPH RELATIONSHIPS
// =============================================================================

// Audit event is about an envelope
// (:AuditEvent)-[:ABOUT_ENVELOPE]->(:Envelope)

// Audit event is about a specific recipient
// (:AuditEvent)-[:ABOUT_RECIPIENT]->(:Recipient)

// Audit event is about a specific document
// (:AuditEvent)-[:ABOUT_DOCUMENT]->(:EnvelopeDocument)

// Audit event was performed by a user
// (:AuditEvent)-[:PERFORMED_BY]->(:User)

// Audit events are chained chronologically (hash chain)
// (:AuditEvent)-[:FOLLOWED_BY]->(:AuditEvent)

// Audit event caused another event (causation tracking)
// (:AuditEvent)-[:CAUSED]->(:AuditEvent)

// =============================================================================
// COMPLETION RELATIONSHIPS
// =============================================================================

// Certificate of completion for an envelope
// (:Envelope)-[:HAS_CERTIFICATE]->(:CertificateOfCompletion)

// =============================================================================
// CROSS-ORGANIZATION RELATIONSHIPS (unique graph advantage)
// =============================================================================

// A user who signed as a recipient in one org may also be a member of another org.
// The graph naturally represents this without complex JOINs:
// (:User {email: "jane@globex.com"})
//     -[:MEMBER_OF]->(:Organization {name: "Globex Corp"})
// (:Recipient {email: "jane@globex.com"})
//     -[:IS_USER]->(:User {email: "jane@globex.com"})
// (:Envelope)-[:BELONGS_TO]->(:Organization {name: "Acme Corp"})
// (:Envelope)-[:HAS_RECIPIENT]->(:Recipient {email: "jane@globex.com"})
```

### Creating the Full Graph for an Envelope

```cypher
// Create a complete envelope with all relationships in a single transaction

// 1. Create the envelope
CREATE (env:Envelope {
    id: "env-abc",
    subject: "NDA - Acme / Globex Partnership",
    status: "draft",
    signing_order: "sequential",
    jurisdiction: "us",
    signature_level: "ses",
    expires_at: datetime("2026-07-15T00:00:00Z"),
    created_at: datetime("2026-06-14T16:00:00Z")
})

// 2. Link to organization and creator
WITH env
MATCH (org:Organization {id: "org-123"})
MATCH (creator:User {id: "user-456"})
MATCH (tmpl:Template {id: "tmpl-789"})
CREATE (env)-[:BELONGS_TO]->(org)
CREATE (creator)-[:CREATED]->(env)
CREATE (env)-[:CREATED_FROM]->(tmpl)

// 3. Create document
CREATE (doc:EnvelopeDocument {
    id: "edoc-001",
    file_name: "nda-acme-globex.pdf",
    original_storage_key: "envelopes/env-abc/original/nda-acme-globex.pdf",
    original_hash_sha256: "e3b0c44298fc1c149afbf4c...",
    page_count: 4
})
CREATE (env)-[:CONTAINS_DOCUMENT {display_order: 0}]->(doc)

// 4. Create recipients
CREATE (rec1:Recipient {
    id: "rec-xyz",
    email: "jane@globex.com",
    full_name: "Jane Smith",
    recipient_type: "signer",
    status: "pending",
    signing_order: 1,
    auth_method: "sms_otp"
})
CREATE (rec2:Recipient {
    id: "rec-abc",
    email: "bob@acme.com",
    full_name: "Bob Johnson",
    recipient_type: "signer",
    status: "pending",
    signing_order: 2,
    auth_method: "email"
})
CREATE (env)-[:HAS_RECIPIENT]->(rec1)
CREATE (env)-[:HAS_RECIPIENT]->(rec2)

// 5. Create field instances for each recipient
CREATE (f1:FieldInstance {
    id: "finst-001", field_type: "signature", label: "Signature",
    is_required: true, page_number: 4,
    x_position: 15.5, y_position: 82.3, width: 25.0, height: 5.0
})
CREATE (f2:FieldInstance {
    id: "finst-002", field_type: "date_signed", label: "Date",
    is_required: true, page_number: 4,
    x_position: 60.0, y_position: 82.3, width: 15.0, height: 3.0
})
CREATE (f3:FieldInstance {
    id: "finst-003", field_type: "signature", label: "Signature",
    is_required: true, page_number: 4,
    x_position: 15.5, y_position: 90.0, width: 25.0, height: 5.0
})
CREATE (rec1)-[:HAS_FIELD]->(f1)
CREATE (rec1)-[:HAS_FIELD]->(f2)
CREATE (rec2)-[:HAS_FIELD]->(f3)
CREATE (f1)-[:ON_DOCUMENT]->(doc)
CREATE (f2)-[:ON_DOCUMENT]->(doc)
CREATE (f3)-[:ON_DOCUMENT]->(doc)

// 6. Create initial audit event
CREATE (evt:AuditEvent {
    id: "evt-001",
    event_type: "envelope.created",
    event_category: "envelope",
    description: "Envelope created by John Doe",
    event_hash: "hash1...",
    occurred_at: datetime("2026-06-14T16:00:00Z")
})
CREATE (evt)-[:ABOUT_ENVELOPE]->(env)
CREATE (evt)-[:PERFORMED_BY]->(creator);
```

---

## Example Graph Queries

### Complete Envelope View (single traversal)

```cypher
// Fetch everything about an envelope in one query — no JOINs needed
MATCH (env:Envelope {id: $envelopeId})
OPTIONAL MATCH (env)-[:BELONGS_TO]->(org:Organization)
OPTIONAL MATCH (creator:User)-[:CREATED]->(env)
OPTIONAL MATCH (env)-[:CREATED_FROM]->(tmpl:Template)
OPTIONAL MATCH (env)-[cd:CONTAINS_DOCUMENT]->(doc:EnvelopeDocument)
OPTIONAL MATCH (env)-[:HAS_RECIPIENT]->(rec:Recipient)
OPTIONAL MATCH (rec)-[:HAS_FIELD]->(fi:FieldInstance)
OPTIONAL MATCH (rec)-[:APPLIED_SIGNATURE]->(sig:Signature)
OPTIONAL MATCH (rec)-[:VERIFIED_BY]->(ver:IdentityVerification)
RETURN env, org, creator, tmpl,
       collect(DISTINCT doc) AS documents,
       collect(DISTINCT rec) AS recipients,
       collect(DISTINCT fi) AS fields,
       collect(DISTINCT sig) AS signatures,
       collect(DISTINCT ver) AS verifications
```

### Full Audit Trail as an Ordered Chain

```cypher
// Follow the hash-chained audit events for an envelope
MATCH (first:AuditEvent)-[:ABOUT_ENVELOPE]->(:Envelope {id: $envelopeId})
WHERE NOT ()-[:FOLLOWED_BY]->(first)  // find the first event (no predecessor)
MATCH path = (first)-[:FOLLOWED_BY*0..]->(evt:AuditEvent)
OPTIONAL MATCH (evt)-[:PERFORMED_BY]->(actor:User)
OPTIONAL MATCH (evt)-[:ABOUT_RECIPIENT]->(rec:Recipient)
RETURN evt.occurred_at, evt.event_type, evt.description,
       actor.full_name AS actor_name, rec.full_name AS recipient_name,
       evt.ip_address, evt.event_hash
ORDER BY evt.occurred_at
```

### Cross-Organization Signer Analysis

```cypher
// Find all envelopes where a specific person was a recipient across all organizations
MATCH (u:User {email: $email})
OPTIONAL MATCH (rec:Recipient)-[:IS_USER]->(u)
OPTIONAL MATCH (env:Envelope)-[:HAS_RECIPIENT]->(rec)
OPTIONAL MATCH (env)-[:BELONGS_TO]->(org:Organization)
RETURN org.name AS organization,
       env.subject AS envelope_subject,
       env.status AS envelope_status,
       rec.status AS recipient_status,
       rec.signed_at AS signed_at
ORDER BY rec.signed_at DESC
```

### Delegation Chain Traversal

```cypher
// Find the complete delegation chain for a recipient
MATCH path = (original:Recipient {id: $recipientId})-[:DELEGATED_TO*1..]->(final:Recipient)
RETURN [node IN nodes(path) |
    {name: node.full_name, email: node.email, status: node.status}
] AS delegation_chain,
length(path) AS delegation_depth
```

### Template Usage Analytics

```cypher
// Find most used templates with completion rates
MATCH (tmpl:Template)-[:BELONGS_TO]->(org:Organization {id: $orgId})
OPTIONAL MATCH (env:Envelope)-[:CREATED_FROM]->(tmpl)
WITH tmpl,
     count(env) AS total_uses,
     count(CASE WHEN env.status = 'completed' THEN 1 END) AS completed,
     count(CASE WHEN env.status = 'declined' THEN 1 END) AS declined,
     avg(duration.between(env.sent_at, env.completed_at).hours) AS avg_hours_to_complete
RETURN tmpl.name, tmpl.category, total_uses, completed, declined,
       avg_hours_to_complete,
       CASE WHEN total_uses > 0
            THEN toFloat(completed) / total_uses * 100
            ELSE 0 END AS completion_rate
ORDER BY total_uses DESC
```

### Signer Network Graph (Analytics)

```cypher
// Find which users frequently co-sign documents (potential team detection)
MATCH (r1:Recipient)-[:IS_USER]->(u1:User),
      (r2:Recipient)-[:IS_USER]->(u2:User),
      (env:Envelope)-[:HAS_RECIPIENT]->(r1),
      (env)-[:HAS_RECIPIENT]->(r2)
WHERE u1.id < u2.id  // avoid duplicates
WITH u1, u2, count(env) AS co_sign_count
WHERE co_sign_count >= 3
RETURN u1.full_name, u1.email,
       u2.full_name, u2.email,
       co_sign_count
ORDER BY co_sign_count DESC
LIMIT 50
```

---

## PostgreSQL Tables (Transactional & Compliance Layer)

The following tables live in PostgreSQL for ACID transactions and strict data integrity:

```sql
-- =============================================================================
-- AUTHENTICATION & SESSION MANAGEMENT (PostgreSQL)
-- =============================================================================

CREATE TABLE user_credentials (
    user_id         UUID PRIMARY KEY,     -- matches Neo4j User.id
    password_hash   TEXT,
    mfa_secret      TEXT,
    mfa_enabled     BOOLEAN NOT NULL DEFAULT FALSE,
    last_login_at   TIMESTAMPTZ,
    failed_attempts INTEGER NOT NULL DEFAULT 0,
    locked_until    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE sessions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL,
    organization_id UUID NOT NULL,
    token_hash      VARCHAR(64) NOT NULL UNIQUE,
    ip_address      INET,
    user_agent      TEXT,
    expires_at      TIMESTAMPTZ NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_sessions_token ON sessions (token_hash);
CREATE INDEX idx_sessions_user ON sessions (user_id);

-- =============================================================================
-- API KEYS (PostgreSQL — needs secure hashing and fast lookup)
-- =============================================================================

CREATE TABLE api_keys (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL,
    name            VARCHAR(255) NOT NULL,
    key_hash        TEXT NOT NULL,
    key_prefix      VARCHAR(8) NOT NULL,
    scopes          TEXT[] NOT NULL DEFAULT '{}',
    environment     VARCHAR(10) NOT NULL DEFAULT 'test',
    last_used_at    TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,
    created_by      UUID NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    revoked_at      TIMESTAMPTZ
);

CREATE INDEX idx_api_keys_prefix ON api_keys (key_prefix);

-- =============================================================================
-- APPEND-ONLY AUDIT LEDGER (PostgreSQL — tamper-evident compliance record)
-- =============================================================================
-- This is a redundant copy of audit data that also exists in Neo4j.
-- The PostgreSQL ledger provides:
-- 1. ACID-guaranteed append-only storage (Neo4j lacks this enforcement natively)
-- 2. Efficient time-range queries for compliance exports
-- 3. Independent verification of the Neo4j audit graph
-- 4. Regulatory evidence that audit data is stored in an immutable relational store

CREATE TABLE audit_ledger (
    sequence_num    BIGSERIAL PRIMARY KEY,
    event_id        UUID NOT NULL UNIQUE,       -- matches Neo4j AuditEvent.id
    organization_id UUID NOT NULL,
    envelope_id     UUID NOT NULL,
    event_type      VARCHAR(100) NOT NULL,
    event_category  VARCHAR(50) NOT NULL,
    description     TEXT NOT NULL,
    actor_id        UUID,
    actor_email     VARCHAR(320),
    ip_address      INET,
    event_data      JSONB NOT NULL DEFAULT '{}',
    event_hash      VARCHAR(64) NOT NULL,
    previous_hash   VARCHAR(64),
    occurred_at     TIMESTAMPTZ NOT NULL,
    stored_at       TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (occurred_at);

-- Partitions by month (same as other models)
CREATE TABLE audit_ledger_2026_06 PARTITION OF audit_ledger
    FOR VALUES FROM ('2026-06-01') TO ('2026-07-01');

-- Immutability trigger
CREATE OR REPLACE FUNCTION prevent_ledger_mutation()
RETURNS TRIGGER AS $$
BEGIN
    RAISE EXCEPTION 'Audit ledger is immutable.';
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_ledger_immutable
    BEFORE UPDATE OR DELETE ON audit_ledger
    FOR EACH ROW
    EXECUTE FUNCTION prevent_ledger_mutation();

CREATE INDEX idx_audit_ledger_envelope ON audit_ledger (envelope_id, occurred_at);
CREATE INDEX idx_audit_ledger_org ON audit_ledger (organization_id, occurred_at DESC);
CREATE INDEX idx_audit_ledger_type ON audit_ledger (event_type);

-- =============================================================================
-- PAYMENTS (PostgreSQL — needs strong ACID for financial transactions)
-- =============================================================================

CREATE TABLE payments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    envelope_id     UUID NOT NULL,
    recipient_id    UUID NOT NULL,
    amount_cents    BIGINT NOT NULL,
    currency        VARCHAR(3) NOT NULL DEFAULT 'USD',
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
    stripe_payment_intent_id VARCHAR(255),
    stripe_charge_id VARCHAR(255),
    paid_at         TIMESTAMPTZ,
    failed_at       TIMESTAMPTZ,
    failure_reason  TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================================================
-- WEBHOOK ENDPOINTS & DELIVERY (PostgreSQL — needs reliable queue semantics)
-- =============================================================================

CREATE TABLE webhook_endpoints (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL,
    url             TEXT NOT NULL,
    secret_hash     VARCHAR(64) NOT NULL,
    events          TEXT[] NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'active',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE webhook_deliveries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    endpoint_id     UUID NOT NULL REFERENCES webhook_endpoints(id),
    event_id        UUID NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
    attempt_count   INTEGER NOT NULL DEFAULT 0,
    response_status INTEGER,
    response_body   TEXT,
    next_attempt_at TIMESTAMPTZ,
    delivered_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_webhook_deliveries_pending ON webhook_deliveries (next_attempt_at)
    WHERE status IN ('pending', 'retrying');

-- =============================================================================
-- SSO CONFIGURATION (PostgreSQL — sensitive credentials)
-- =============================================================================

CREATE TABLE sso_configurations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL UNIQUE,
    protocol        VARCHAR(10) NOT NULL,
    enabled         BOOLEAN NOT NULL DEFAULT TRUE,
    enforce_sso     BOOLEAN NOT NULL DEFAULT FALSE,
    config          JSONB NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================================================
-- BULK SEND JOBS (PostgreSQL — needs transactional job queue semantics)
-- =============================================================================

CREATE TABLE bulk_send_jobs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL,
    template_id     UUID NOT NULL,
    name            VARCHAR(255) NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
    total_count     INTEGER NOT NULL DEFAULT 0,
    sent_count      INTEGER NOT NULL DEFAULT 0,
    failed_count    INTEGER NOT NULL DEFAULT 0,
    csv_storage_key TEXT NOT NULL,
    created_by      UUID NOT NULL,
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE bulk_send_items (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    job_id          UUID NOT NULL REFERENCES bulk_send_jobs(id) ON DELETE CASCADE,
    envelope_id     UUID,
    row_number      INTEGER NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
    error_message   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Data Synchronization Strategy

### Write Path

```
1. API request received (e.g., "sign envelope")
2. Begin PostgreSQL transaction
   a. Insert audit_ledger record (immutable compliance record)
   b. Update payment status (if payment involved)
   c. Commit PostgreSQL transaction
3. Within the same request (or via async queue):
   a. Update Neo4j graph:
      - Update Recipient.status = "signed"
      - Create Signature node and relationships
      - Create AuditEvent node and chain relationship
      - Create IdentityVerification node
   b. If Neo4j write fails: log error, queue for retry
      (PostgreSQL ledger is the source of truth for compliance)
4. Trigger webhook delivery via PostgreSQL queue
```

### Consistency Model

- **PostgreSQL audit_ledger** is the compliance source of truth. It uses ACID transactions and is append-only.
- **Neo4j graph** is the operational data store, optimized for queries. It is eventually consistent with the ledger (typically within milliseconds).
- **Reconciliation job** runs periodically to verify Neo4j graph matches PostgreSQL ledger. Any discrepancies trigger alerts and automatic repair.

---

## Pros and Cons

### Pros

1. **Natural relationship modeling.** The digital signature domain is inherently a relationship graph: organizations have members, members create templates, templates spawn envelopes, envelopes have recipients, recipients apply signatures, signatures are linked to documents, and audit events form a chain. The graph model represents these relationships explicitly rather than encoding them as foreign keys in tables.

2. **Multi-hop queries are fast.** Questions like "find all envelopes where Jane was a signer, John was the sender, and the template was the Standard NDA" require zero JOINs in Neo4j. In PostgreSQL, this is a 4-table JOIN. As relationship complexity grows, the performance gap widens.

3. **Delegation chain traversal.** The signing delegation pattern (Alice delegates to Bob, Bob delegates to Carol) is a recursive relationship that Neo4j handles natively with variable-length path queries. In SQL, this requires recursive CTEs which are harder to write and slower to execute.

4. **Audit trail as a graph.** The hash-chained audit trail is naturally a linked list in the graph, with FOLLOWED_BY and CAUSED relationships. Traversing the complete audit chain, finding the causal relationship between events, or visualizing the signing ceremony timeline are all natural graph operations.

5. **Cross-tenant analytics.** When a person signs documents across multiple organizations, the graph naturally connects their User node to Recipient nodes across different Organization subgraphs. This enables analytics like "which people interact with your organization most frequently?" without complex cross-database queries.

6. **Schema evolution is painless.** Adding a new property to a node or relationship in Neo4j requires no migration. Adding a new relationship type is equally trivial. This flexibility matches the rapid iteration pace of a startup building AI-augmented features.

7. **Visualization-ready.** The graph model maps directly to visual representations of signing workflows, audit trails, and organizational hierarchies. Building a UI that shows "the journey of this document" is trivial when the data is already a graph.

### Cons

1. **Operational complexity of polyglot persistence.** Running both Neo4j and PostgreSQL (and MinIO) means three databases to provision, monitor, back up, secure, and scale. This is a significant operational burden, especially for a small team.

2. **Data synchronization challenges.** Keeping Neo4j and PostgreSQL in sync requires careful engineering. If the Neo4j write fails after the PostgreSQL audit_ledger commit, you have a consistency gap that must be detected and repaired. Distributed transactions across Neo4j and PostgreSQL are not practical.

3. **Neo4j lacks ACID for complex transactions.** While Neo4j supports ACID transactions within a single database, cross-database atomicity (e.g., updating the signing status in Neo4j AND recording the payment in PostgreSQL) requires application-level saga patterns. The signing ceremony — which must atomically update recipient status, create a signature, and record an audit event — needs careful orchestration.

4. **Limited ecosystem for Neo4j.** Compared to PostgreSQL's vast ecosystem of ORMs, migration tools, monitoring solutions, and managed cloud services, Neo4j's tooling is smaller. Hiring developers with Neo4j experience is harder and more expensive.

5. **Cost.** Neo4j Enterprise (required for clustering and advanced features) is significantly more expensive than PostgreSQL. Neo4j AuraDB (managed cloud) pricing is higher per GB than PostgreSQL equivalents. The Community Edition lacks important features like role-based access control and clustering.

6. **Backup and disaster recovery.** Neo4j backup and restore is less mature than PostgreSQL's pg_basebackup + WAL archiving. Point-in-time recovery is not natively supported in the same way. The operational runbook for a two-database system is substantially more complex.

7. **Query optimization is less transparent.** PostgreSQL's EXPLAIN ANALYZE provides detailed query plans. Neo4j's PROFILE is less intuitive. Index selection in Neo4j requires understanding label-property combinations. Performance tuning graph queries requires specialized knowledge.

8. **Testing complexity.** Integration tests must spin up both Neo4j and PostgreSQL. Test data setup requires creating graph relationships in Neo4j and rows in PostgreSQL. This roughly doubles the testing infrastructure compared to a single-database approach.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| Graph database | Neo4j 5.x Enterprise (or AuraDB managed) |
| Relational database | PostgreSQL 16+ for auth, payments, audit ledger, webhooks |
| Object storage | MinIO (self-hosted) or AWS S3 (cloud) |
| Neo4j driver | Official Neo4j driver for Node.js, Python, or Java |
| Synchronization | Application-level with retry queue (Redis or SQS) |
| Reconciliation | Scheduled job comparing Neo4j counts/hashes with PostgreSQL ledger |
| Monitoring | Neo4j Ops Manager + PgHero + custom sync-lag dashboards |
| Caching | Redis for session tokens and frequently accessed graph traversals |
| Search | Neo4j full-text search indexes or Elasticsearch for document content |
| Visualization | D3.js or Neo4j Bloom for audit trail and workflow visualization |

---

## Migration and Scaling Considerations

### Initial Deployment
- Neo4j Community Edition (free) + PostgreSQL on a single server
- MinIO single-node for document storage
- Application manages sync between databases
- Suitable for prototyping and validating the graph model's advantages

### Growth Phase (10K+ envelopes)
- Upgrade to Neo4j Enterprise for clustering and RBAC
- Neo4j read replicas for analytics queries
- PostgreSQL read replicas for webhook delivery and audit exports
- Introduce Redis-backed retry queue for Neo4j write failures

### Scale Phase (500K+ envelopes)
- Neo4j Causal Cluster (3+ nodes) for high availability
- Tenant-based graph segmentation (label-based or fabric-based multi-tenancy)
- PostgreSQL partitioning for audit_ledger
- Consider graph sharding for organizations with millions of envelopes
- Archive old audit graph data to cold storage with periodic graph compaction

### When to Choose This Model
This model is most appropriate when:
- Relationship traversal queries are central to the product (not just basic CRUD)
- Cross-organization analytics and signer network analysis are key features
- Audit trail visualization is a competitive differentiator
- The team has graph database experience or is willing to invest in it
- The product roadmap includes contract lifecycle management with complex dependency graphs

### When NOT to Choose This Model
Avoid this model when:
- The team is small and needs to minimize operational complexity
- The primary access pattern is simple envelope CRUD (list/create/update)
- Budget is constrained (Neo4j Enterprise licensing is expensive)
- The product does not differentiate on relationship analytics
- Regulatory requirements demand a single, well-understood data store for compliance audits

### Migration Path from Other Models
- From normalized PostgreSQL (Suggestion 1): Export tables to CSV, load into Neo4j with `LOAD CSV`, create relationships. The foreign keys map directly to Neo4j relationships.
- From event-sourced (Suggestion 2): Replay events through a graph projection that creates/updates Neo4j nodes and relationships. This is the cleanest migration path.
- From hybrid JSONB (Suggestion 3): Extract JSONB fields into separate node properties, promote JSONB array items (fields, roles) into separate nodes with relationships.
