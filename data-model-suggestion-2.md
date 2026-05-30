# Data Model Suggestion 2: Event-Sourced / CQRS Model

> Project: Digital Signature & Document Execution (Candidate #472)
> Model Type: Event Sourcing with CQRS on PostgreSQL + Event Store

---

## Design Philosophy

An event-sourced architecture treats the history of every envelope, every recipient action, every signature, and every verification as the single source of truth. Instead of storing the "current state" of an envelope in a mutable row, the system stores an ordered sequence of immutable domain events. The current state is derived by replaying those events.

This is a natural fit for digital signature platforms because:

1. **Audit trails are the product, not an afterthought.** In a traditional model, you maintain both a mutable "envelopes" table and an append-only "audit_events" table, keeping them in sync. With event sourcing, the audit trail IS the data model. Every state change is an event. The audit trail emerges for free.

2. **Legal compliance demands immutability.** The ESIGN Act, eIDAS, and UETA all require demonstrating the integrity of the signing process. An append-only event store with hash-chained events provides cryptographic proof that no records were altered after the fact.

3. **Signing workflows are inherently sequential state machines.** An envelope moves through draft -> sent -> delivered -> partially_signed -> completed (or declined/voided/expired). Each transition is a discrete event. Event sourcing models this state machine explicitly.

4. **Temporal queries are first-class.** "What was the state of this envelope at 2:47 PM on Tuesday?" is answered by replaying events up to that timestamp. This is invaluable for dispute resolution and legal proceedings.

CQRS (Command Query Responsibility Segregation) complements event sourcing by separating the write model (event store) from read models (projections). The write side appends events; the read side maintains denormalized views optimized for specific query patterns (dashboards, recipient views, API responses).

---

## Architecture Overview

```
                    ┌─────────────┐
                    │  Commands   │
                    │  (API/UI)   │
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │  Command    │
                    │  Handlers   │
                    │  (Domain)   │
                    └──────┬──────┘
                           │ append events
                    ┌──────▼──────┐
                    │  Event      │
                    │  Store      │
                    │ (PostgreSQL)│
                    └──────┬──────┘
                           │ publish events
              ┌────────────┼────────────┐
              │            │            │
       ┌──────▼─────┐ ┌───▼────┐ ┌─────▼──────┐
       │ Envelope   │ │ Search │ │ Analytics  │
       │ Read Model │ │ Index  │ │ Projection │
       │(PostgreSQL)│ │(Elastic│ │ (ClickHouse│
       └────────────┘ │ search)│ │  /TimescDB)│
                      └────────┘ └────────────┘
              │
       ┌──────▼──────┐
       │   Queries   │
       │  (API/UI)   │
       └─────────────┘
```

---

## Event Store Schema (PostgreSQL)

### Core Event Store Tables

```sql
-- =============================================================================
-- EVENT STREAMS (one stream per aggregate — typically one per envelope)
-- =============================================================================

CREATE TABLE event_streams (
    stream_id       UUID PRIMARY KEY,
    stream_type     VARCHAR(100) NOT NULL,
        -- Values: Envelope, Template, Organization, User, BulkSendJob
    tenant_id       UUID NOT NULL,            -- organization_id for multi-tenancy
    stream_version  BIGINT NOT NULL DEFAULT 0, -- optimistic concurrency
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    snapshot_version BIGINT,                  -- version of last snapshot
    snapshot_at     TIMESTAMPTZ,
    is_archived     BOOLEAN NOT NULL DEFAULT FALSE,
    metadata        JSONB                     -- stream-level metadata
);

CREATE INDEX idx_event_streams_tenant ON event_streams (tenant_id);
CREATE INDEX idx_event_streams_type ON event_streams (stream_type);
CREATE INDEX idx_event_streams_archived ON event_streams (is_archived) WHERE is_archived = TRUE;

-- =============================================================================
-- EVENTS (the immutable append-only event log)
-- =============================================================================

CREATE TABLE events (
    global_position BIGSERIAL,                     -- global ordering across all streams
    stream_id       UUID NOT NULL REFERENCES event_streams(stream_id),
    stream_version  BIGINT NOT NULL,               -- position within the stream
    event_id        UUID NOT NULL DEFAULT gen_random_uuid(),
    event_type      VARCHAR(200) NOT NULL,
    event_data      JSONB NOT NULL,                -- the event payload
    event_metadata  JSONB NOT NULL DEFAULT '{}',   -- causation, correlation, actor info
    -- Integrity
    event_hash      VARCHAR(64) NOT NULL,          -- SHA-256 of event_data
    previous_hash   VARCHAR(64),                   -- hash chain for tamper detection
    -- Timestamps
    occurred_at     TIMESTAMPTZ NOT NULL,          -- when the event actually happened
    stored_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    -- Constraints
    PRIMARY KEY (stream_id, stream_version),
    UNIQUE (event_id),
    UNIQUE (global_position)
);

-- Critical: this index powers projection catch-up
CREATE INDEX idx_events_global_position ON events (global_position);
CREATE INDEX idx_events_stream_id ON events (stream_id);
CREATE INDEX idx_events_type ON events (event_type);
CREATE INDEX idx_events_occurred ON events (occurred_at);
CREATE INDEX idx_events_tenant ON events ((event_metadata->>'tenant_id'));

-- Enforce append-only: no updates or deletes allowed
CREATE OR REPLACE FUNCTION prevent_event_mutation()
RETURNS TRIGGER AS $$
BEGIN
    RAISE EXCEPTION 'Events are immutable. UPDATE and DELETE operations are forbidden.';
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_events_immutable
    BEFORE UPDATE OR DELETE ON events
    FOR EACH ROW
    EXECUTE FUNCTION prevent_event_mutation();

-- =============================================================================
-- SNAPSHOTS (performance optimization for streams with many events)
-- =============================================================================

CREATE TABLE snapshots (
    stream_id       UUID NOT NULL REFERENCES event_streams(stream_id),
    stream_version  BIGINT NOT NULL,
    snapshot_type   VARCHAR(200) NOT NULL,
    snapshot_data   JSONB NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (stream_id, stream_version)
);

-- =============================================================================
-- PROJECTION CHECKPOINTS (track how far each projection has consumed)
-- =============================================================================

CREATE TABLE projection_checkpoints (
    projection_name VARCHAR(200) PRIMARY KEY,
    last_position   BIGINT NOT NULL DEFAULT 0,
    last_updated    TIMESTAMPTZ NOT NULL DEFAULT now(),
    status          VARCHAR(20) NOT NULL DEFAULT 'running',
        -- Values: running, paused, rebuilding, failed
    error_message   TEXT,
    events_per_second DECIMAL(10,2)         -- throughput metric
);

-- =============================================================================
-- SUBSCRIPTION CHECKPOINTS (for webhook/integration event delivery)
-- =============================================================================

CREATE TABLE subscription_checkpoints (
    subscription_id UUID PRIMARY KEY,
    subscriber_name VARCHAR(200) NOT NULL,
    last_position   BIGINT NOT NULL DEFAULT 0,
    filter_types    TEXT[],                  -- which event types this subscriber wants
    status          VARCHAR(20) NOT NULL DEFAULT 'active',
    last_updated    TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Domain Event Types

### Envelope Lifecycle Events

```sql
-- The event_type column holds these values; event_data is JSONB with the payload.
-- Below we define the event types and their expected payloads.
```

```
┌─────────────────────────────────────────────────────────────────┐
│ Event Type                    │ Description                     │
├─────────────────────────────────────────────────────────────────┤
│ EnvelopeCreated               │ New envelope initialized        │
│ EnvelopeUpdated               │ Subject/message/settings changed│
│ EnvelopeSent                  │ Envelope dispatched to signers  │
│ EnvelopeDelivered             │ All recipients received access  │
│ EnvelopeCompleted             │ All signatures collected        │
│ EnvelopeDeclined              │ A recipient declined to sign    │
│ EnvelopeVoided                │ Sender cancelled the envelope   │
│ EnvelopeExpired               │ Deadline passed without signing │
│ EnvelopeCorrected             │ Sender corrected and resent     │
│ EnvelopeDocumentAdded         │ A document was added            │
│ EnvelopeDocumentRemoved       │ A document was removed          │
│ EnvelopeTemplateApplied       │ Template was used as basis      │
│                                                                 │
│ RecipientAdded                │ A recipient was added           │
│ RecipientRemoved              │ A recipient was removed         │
│ RecipientOrderChanged         │ Signing order was modified      │
│ RecipientAccessLinkGenerated  │ Unique signing URL created      │
│ RecipientNotified             │ Email/SMS invitation sent       │
│ RecipientDelivered            │ Recipient received the envelope │
│ RecipientViewed               │ Recipient opened the document   │
│ RecipientAuthRequested        │ Auth challenge initiated        │
│ RecipientAuthPassed           │ Auth verification succeeded     │
│ RecipientAuthFailed           │ Auth verification failed        │
│ RecipientSigned               │ Recipient completed signing     │
│ RecipientDeclined             │ Recipient declined to sign      │
│ RecipientDelegated            │ Signing delegated to another    │
│ RecipientReminderSent         │ Reminder notification sent      │
│                                                                 │
│ FieldPlaced                   │ A field was placed on document  │
│ FieldMoved                    │ A field position was changed    │
│ FieldRemoved                  │ A field was removed             │
│ FieldFilled                   │ Recipient filled a field value  │
│ FieldCleared                  │ A field value was cleared       │
│ FieldAutoPlacedByAI           │ AI placed a field automatically │
│                                                                 │
│ SignatureApplied              │ Cryptographic signature created │
│ SignatureImageCaptured        │ Drawn/typed signature stored    │
│ CertificateAttached           │ PKI certificate linked          │
│ TimestampTokenObtained        │ TSA timestamp acquired          │
│ DocumentHashRecorded          │ Document hash at signing stored │
│                                                                 │
│ PaymentInitiated              │ Payment request created         │
│ PaymentSucceeded              │ Payment processed successfully  │
│ PaymentFailed                 │ Payment processing failed       │
│                                                                 │
│ CertificateOfCompletionGen    │ CoC PDF generated and stored    │
│ DocumentFinalized             │ Final signed PDF produced       │
│ DocumentArchivedToStorage     │ Document sent to long-term store│
└─────────────────────────────────────────────────────────────────┘
```

### Example Event Payloads

```json
// EnvelopeCreated
{
  "envelope_id": "a1b2c3d4-...",
  "organization_id": "org-123-...",
  "created_by": "user-456-...",
  "subject": "Employment Agreement - Jane Smith",
  "message": "Please review and sign your employment agreement.",
  "signing_order": "sequential",
  "jurisdiction": "us",
  "signature_level": "ses",
  "expires_at": "2026-07-01T00:00:00Z"
}

// RecipientSigned
{
  "envelope_id": "a1b2c3d4-...",
  "recipient_id": "rec-789-...",
  "email": "jane@example.com",
  "full_name": "Jane Smith",
  "signature_type": "drawn",
  "document_hash_at_signing": "e3b0c44298fc1c149afbf4c...",
  "signing_ip": "203.0.113.42",
  "user_agent": "Mozilla/5.0 ...",
  "device_fingerprint": "fp_abc123...",
  "geolocation": {"lat": 37.7749, "lng": -122.4194},
  "auth_method": "sms_otp",
  "auth_verified_at": "2026-06-15T14:30:00Z",
  "signed_at": "2026-06-15T14:32:17Z"
}

// SignatureApplied
{
  "envelope_id": "a1b2c3d4-...",
  "recipient_id": "rec-789-...",
  "document_id": "doc-012-...",
  "field_id": "fld-345-...",
  "signature_type": "drawn",
  "signature_image_key": "sigs/a1b2c3d4/rec-789/drawn.png",
  "document_hash_at_signing": "e3b0c44298fc1c149afbf4c...",
  "signature_hash": "7d793037a076...",
  "certificate_serial": null,
  "tsa_timestamp": "2026-06-15T14:32:17.123Z",
  "tsa_token_key": "tsa/a1b2c3d4/rec-789/token.der"
}
```

### Event Metadata Structure

Every event carries metadata alongside the domain payload:

```json
{
  "correlation_id": "corr-111-...",    // traces a user action across events
  "causation_id": "evt-222-...",       // the event that caused this event
  "tenant_id": "org-123-...",          // organization for multi-tenant filtering
  "actor_id": "user-456-...",          // who triggered the action (null for system)
  "actor_type": "user",               // user, system, api_key, webhook
  "api_key_id": "key-789-...",        // if triggered via API
  "source_ip": "203.0.113.42",
  "user_agent": "Mozilla/5.0 ...",
  "request_id": "req-333-...",        // HTTP request ID for tracing
  "schema_version": 1                 // event schema version for evolution
}
```

---

## Read Model Projections (CQRS Query Side)

### Envelope Summary Projection

This is the primary read model, optimized for listing envelopes and showing envelope detail views.

```sql
-- =============================================================================
-- READ MODEL: Envelope Summary (denormalized for fast reads)
-- =============================================================================

CREATE TABLE rm_envelope_summary (
    envelope_id     UUID PRIMARY KEY,
    organization_id UUID NOT NULL,
    -- Envelope data
    subject         VARCHAR(500) NOT NULL,
    message         TEXT,
    status          VARCHAR(30) NOT NULL,
    signing_order   VARCHAR(20) NOT NULL,
    jurisdiction    VARCHAR(10),
    signature_level VARCHAR(10),
    -- Creator
    created_by_id   UUID NOT NULL,
    created_by_name VARCHAR(255) NOT NULL,
    created_by_email VARCHAR(320) NOT NULL,
    -- Template
    template_id     UUID,
    template_name   VARCHAR(255),
    -- Timestamps
    created_at      TIMESTAMPTZ NOT NULL,
    sent_at         TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,
    voided_at       TIMESTAMPTZ,
    declined_at     TIMESTAMPTZ,
    last_activity_at TIMESTAMPTZ NOT NULL,
    -- Aggregated counts
    document_count  INTEGER NOT NULL DEFAULT 0,
    recipient_count INTEGER NOT NULL DEFAULT 0,
    signed_count    INTEGER NOT NULL DEFAULT 0,
    -- Denormalized recipient list (for display without join)
    recipients_summary JSONB NOT NULL DEFAULT '[]',
        -- [{name, email, status, role, signed_at}, ...]
    -- Search
    search_text     TSVECTOR,
    -- Projection metadata
    last_event_position BIGINT NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_envelope_org ON rm_envelope_summary (organization_id);
CREATE INDEX idx_rm_envelope_org_status ON rm_envelope_summary (organization_id, status);
CREATE INDEX idx_rm_envelope_org_created ON rm_envelope_summary (organization_id, created_at DESC);
CREATE INDEX idx_rm_envelope_search ON rm_envelope_summary USING GIN (search_text);
CREATE INDEX idx_rm_envelope_expires ON rm_envelope_summary (expires_at) WHERE status IN ('sent', 'delivered');

-- =============================================================================
-- READ MODEL: Recipient Inbox (what a signer sees)
-- =============================================================================

CREATE TABLE rm_recipient_inbox (
    recipient_id    UUID PRIMARY KEY,
    envelope_id     UUID NOT NULL,
    organization_id UUID NOT NULL,
    -- Recipient info
    email           VARCHAR(320) NOT NULL,
    full_name       VARCHAR(255) NOT NULL,
    recipient_type  VARCHAR(50) NOT NULL,
    status          VARCHAR(30) NOT NULL,
    signing_order   INTEGER,
    auth_method     VARCHAR(50) NOT NULL,
    -- Envelope context
    envelope_subject VARCHAR(500) NOT NULL,
    envelope_status VARCHAR(30) NOT NULL,
    sender_name     VARCHAR(255) NOT NULL,
    sender_email    VARCHAR(320) NOT NULL,
    -- Timestamps
    sent_at         TIMESTAMPTZ,
    viewed_at       TIMESTAMPTZ,
    signed_at       TIMESTAMPTZ,
    declined_at     TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,
    -- Documents and fields
    document_count  INTEGER NOT NULL DEFAULT 0,
    field_count     INTEGER NOT NULL DEFAULT 0,
    required_field_count INTEGER NOT NULL DEFAULT 0,
    filled_field_count   INTEGER NOT NULL DEFAULT 0,
    -- Access
    can_sign        BOOLEAN NOT NULL DEFAULT FALSE,
        -- TRUE only when it's this recipient's turn and auth is verified
    -- Projection metadata
    last_event_position BIGINT NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_recipient_email ON rm_recipient_inbox (email);
CREATE INDEX idx_rm_recipient_envelope ON rm_recipient_inbox (envelope_id);
CREATE INDEX idx_rm_recipient_status ON rm_recipient_inbox (status) WHERE status IN ('sent', 'delivered', 'viewed');

-- =============================================================================
-- READ MODEL: Organization Dashboard Metrics
-- =============================================================================

CREATE TABLE rm_org_dashboard (
    organization_id UUID PRIMARY KEY,
    -- Envelope counts by status
    draft_count     INTEGER NOT NULL DEFAULT 0,
    sent_count      INTEGER NOT NULL DEFAULT 0,
    completed_count INTEGER NOT NULL DEFAULT 0,
    declined_count  INTEGER NOT NULL DEFAULT 0,
    voided_count    INTEGER NOT NULL DEFAULT 0,
    expired_count   INTEGER NOT NULL DEFAULT 0,
    -- Period metrics (rolling 30 days)
    sent_30d        INTEGER NOT NULL DEFAULT 0,
    completed_30d   INTEGER NOT NULL DEFAULT 0,
    avg_completion_hours_30d DECIMAL(10,2),
    -- All-time metrics
    total_envelopes BIGINT NOT NULL DEFAULT 0,
    total_signatures BIGINT NOT NULL DEFAULT 0,
    -- Projection metadata
    last_event_position BIGINT NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================================================
-- READ MODEL: Audit Trail View
-- =============================================================================

CREATE TABLE rm_audit_trail (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    envelope_id     UUID NOT NULL,
    organization_id UUID NOT NULL,
    -- Event data (flattened from event store)
    event_type      VARCHAR(200) NOT NULL,
    event_category  VARCHAR(50) NOT NULL,
    description     TEXT NOT NULL,          -- human-readable description
    -- Actor
    actor_id        UUID,
    actor_name      VARCHAR(255),
    actor_email     VARCHAR(320),
    actor_type      VARCHAR(20),
    -- Evidence
    ip_address      INET,
    user_agent      TEXT,
    device_fingerprint VARCHAR(64),
    geolocation     POINT,
    document_hash   VARCHAR(64),
    -- Integrity
    event_hash      VARCHAR(64) NOT NULL,
    previous_hash   VARCHAR(64),
    -- Timestamps
    occurred_at     TIMESTAMPTZ NOT NULL,
    -- Projection metadata
    event_position  BIGINT NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_audit_envelope ON rm_audit_trail (envelope_id, occurred_at);
CREATE INDEX idx_rm_audit_org ON rm_audit_trail (organization_id, occurred_at DESC);
CREATE INDEX idx_rm_audit_type ON rm_audit_trail (event_type);

-- =============================================================================
-- READ MODEL: Template Library
-- =============================================================================

CREATE TABLE rm_template_library (
    template_id     UUID PRIMARY KEY,
    organization_id UUID NOT NULL,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    status          VARCHAR(20) NOT NULL,
    category        VARCHAR(100),
    version         INTEGER NOT NULL,
    -- Stats
    times_used      INTEGER NOT NULL DEFAULT 0,
    last_used_at    TIMESTAMPTZ,
    -- Config summary
    role_count      INTEGER NOT NULL DEFAULT 0,
    field_count     INTEGER NOT NULL DEFAULT 0,
    document_count  INTEGER NOT NULL DEFAULT 0,
    signing_order   VARCHAR(20),
    roles_summary   JSONB NOT NULL DEFAULT '[]',
    -- Creator
    created_by_name VARCHAR(255),
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL,
    -- Projection metadata
    last_event_position BIGINT NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_template_org ON rm_template_library (organization_id);
CREATE INDEX idx_rm_template_org_status ON rm_template_library (organization_id, status);
```

### Projection Processor Pseudocode

```
-- Projection processors run as background workers, reading from the event
-- store and updating read models. Each processor tracks its checkpoint.

FUNCTION process_envelope_summary_projection():
    checkpoint = SELECT last_position FROM projection_checkpoints
                 WHERE projection_name = 'envelope_summary'

    events = SELECT * FROM events
             WHERE global_position > checkpoint
             ORDER BY global_position
             LIMIT 1000

    FOR EACH event IN events:
        CASE event.event_type:
            'EnvelopeCreated':
                INSERT INTO rm_envelope_summary (...)
                VALUES (event.event_data->>'envelope_id', ...)

            'EnvelopeSent':
                UPDATE rm_envelope_summary
                SET status = 'sent', sent_at = event.occurred_at, ...
                WHERE envelope_id = event.event_data->>'envelope_id'

            'RecipientSigned':
                UPDATE rm_envelope_summary
                SET signed_count = signed_count + 1,
                    recipients_summary = update_recipient_in_json(...),
                    last_activity_at = event.occurred_at
                WHERE envelope_id = event.event_data->>'envelope_id'

            'EnvelopeCompleted':
                UPDATE rm_envelope_summary
                SET status = 'completed', completed_at = event.occurred_at
                WHERE envelope_id = event.event_data->>'envelope_id'

            -- ... handle all event types

        UPDATE projection_checkpoints
        SET last_position = event.global_position,
            last_updated = now()
        WHERE projection_name = 'envelope_summary'
```

---

## Aggregate State Reconstruction

The write side reconstructs envelope state by replaying events from the stream:

```
FUNCTION load_envelope_aggregate(envelope_id UUID):
    events = SELECT event_type, event_data, stream_version
             FROM events
             WHERE stream_id = envelope_id
             ORDER BY stream_version

    -- Check for snapshot first
    snapshot = SELECT snapshot_data, stream_version
               FROM snapshots
               WHERE stream_id = envelope_id
               ORDER BY stream_version DESC
               LIMIT 1

    IF snapshot EXISTS:
        state = deserialize(snapshot.snapshot_data)
        events = filter events WHERE stream_version > snapshot.stream_version
    ELSE:
        state = new EnvelopeState()

    FOR EACH event IN events:
        state = apply(state, event)

    RETURN state


FUNCTION apply(state, event):
    CASE event.event_type:
        'EnvelopeCreated':
            state.id = event.data.envelope_id
            state.status = 'draft'
            state.recipients = []
            state.documents = []
            ...

        'RecipientAdded':
            state.recipients.append({
                id: event.data.recipient_id,
                email: event.data.email,
                status: 'pending',
                ...
            })

        'RecipientSigned':
            recipient = state.recipients.find(event.data.recipient_id)
            recipient.status = 'signed'
            recipient.signed_at = event.data.signed_at
            -- Check if all required signers have signed
            IF all_signers_complete(state.recipients):
                -- The command handler would emit EnvelopeCompleted
                state.all_signed = TRUE

        'EnvelopeVoided':
            state.status = 'voided'
            state.voided_at = event.data.voided_at
            state.voided_reason = event.data.reason

    RETURN state
```

---

## Command Validation (Write Side)

```
FUNCTION handle_sign_command(cmd: SignEnvelopeCommand):
    -- Load current state from events
    state = load_envelope_aggregate(cmd.envelope_id)

    -- Validate business rules
    ASSERT state.status IN ('sent', 'delivered', 'partially_signed'),
        "Envelope is not in a signable state"

    recipient = state.recipients.find(cmd.recipient_id)
    ASSERT recipient IS NOT NULL, "Recipient not found"
    ASSERT recipient.status NOT IN ('signed', 'declined'), "Already acted"
    ASSERT recipient.auth_verified = TRUE, "Auth not verified"

    -- Check signing order
    IF state.signing_order = 'sequential':
        previous = state.recipients.filter(order < recipient.signing_order)
        ASSERT all(r.status = 'signed' FOR r IN previous),
            "Previous signers have not completed"

    -- Validate document hash
    ASSERT cmd.document_hash = compute_current_hash(cmd.document_id),
        "Document has been modified since last viewed"

    -- All validations passed — emit events
    events = [
        RecipientSigned { ... },
        SignatureApplied { ... },
        DocumentHashRecorded { ... }
    ]

    IF all_signers_complete(state.recipients + this_signer):
        events.append(EnvelopeCompleted { ... })
        events.append(CertificateOfCompletionGen { ... })
        events.append(DocumentFinalized { ... })

    -- Append events with optimistic concurrency
    APPEND events TO stream(cmd.envelope_id)
        EXPECTED_VERSION = state.version
    -- If version conflict: another event was appended concurrently; retry
```

---

## Supporting Tables (Non-Event-Sourced)

Some entities are better modeled as traditional CRUD tables because they do not benefit from event history:

```sql
-- =============================================================================
-- REFERENCE DATA (not event-sourced)
-- =============================================================================

CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan_tier       VARCHAR(50) NOT NULL DEFAULT 'free',
    data_residency  VARCHAR(10) NOT NULL DEFAULT 'us',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(320) NOT NULL UNIQUE,
    full_name       VARCHAR(255) NOT NULL,
    password_hash   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE organization_memberships (
    organization_id UUID NOT NULL REFERENCES organizations(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    role            VARCHAR(50) NOT NULL DEFAULT 'member',
    PRIMARY KEY (organization_id, user_id)
);

-- API keys, SSO configs, webhook endpoints, integration connections
-- are CRUD entities — same schema as in data-model-suggestion-1.md

CREATE TABLE api_keys (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(255) NOT NULL,
    key_hash        TEXT NOT NULL,
    key_prefix      VARCHAR(8) NOT NULL,
    scopes          TEXT[] NOT NULL DEFAULT '{}',
    environment     VARCHAR(10) NOT NULL DEFAULT 'test',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    revoked_at      TIMESTAMPTZ
);

CREATE TABLE webhook_endpoints (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    url             TEXT NOT NULL,
    secret_hash     VARCHAR(64) NOT NULL,
    events          TEXT[] NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'active',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================================================
-- FILE REFERENCES (documents are stored in object storage; this tracks keys)
-- =============================================================================

CREATE TABLE file_references (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    file_name       VARCHAR(255) NOT NULL,
    file_type       VARCHAR(50) NOT NULL,
    file_size_bytes BIGINT NOT NULL,
    storage_key     TEXT NOT NULL,
    storage_bucket  VARCHAR(255) NOT NULL,
    hash_sha256     VARCHAR(64) NOT NULL,
    page_count      INTEGER,
    uploaded_by     UUID,
    uploaded_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_file_refs_tenant ON file_references (tenant_id);
```

---

## Pros and Cons

### Pros

1. **Audit trail is inherent.** The event store IS the audit trail. There is no separate audit_events table that must be kept in sync with mutable state tables. Every state change is recorded as an immutable event with timestamp, actor, and context. This eliminates an entire category of data consistency bugs.

2. **Tamper evidence by design.** Events are immutable (enforced by database trigger) and hash-chained. Any attempt to modify historical events breaks the chain. This provides stronger legal defensibility than a mutable database with a separate audit log.

3. **Complete temporal queries.** "Show me the state of this envelope at 2:47 PM last Tuesday" is answered by replaying events up to that point. This is invaluable for dispute resolution, customer support, and regulatory inquiries. The traditional model cannot answer temporal questions without expensive CDC infrastructure.

4. **Natural fit for signing workflows.** An envelope's lifecycle (draft -> sent -> delivered -> signed -> completed) is inherently a sequence of state transitions. Event sourcing models this directly rather than flattening it into a status column.

5. **Independent read model optimization.** Each projection (dashboard, inbox, search, analytics) is optimized for its specific query pattern. The envelope summary projection is denormalized for fast listing; the recipient inbox is indexed by email for signer lookup. Adding new query patterns (e.g., a compliance export view) requires only a new projection, not schema changes.

6. **Webhook delivery is trivial.** Webhooks subscribe to the event stream directly. There is no need for a separate change-data-capture mechanism or dual-write to a webhook queue. The subscription checkpoint ensures exactly-once delivery semantics.

7. **Bug investigation and replay.** If a production bug causes incorrect state, you can identify the problematic event, fix the projection code, and rebuild the read model from the event store. The events are the truth; projections are disposable.

### Cons

1. **Significantly higher complexity.** Event sourcing adds architectural layers: command handlers, event store, projections, snapshot management, checkpoint tracking. The team must understand eventual consistency, idempotency, and event versioning. This is a meaningful learning curve.

2. **Eventual consistency in read models.** After a signer signs, the event is appended immediately, but the read model projection may take milliseconds to seconds to update. Users may see stale data briefly. This requires careful UX design (optimistic updates, loading states) and adds complexity to API design (consistency tokens, read-your-own-writes patterns).

3. **Event schema evolution is hard.** Once events are stored, they are immutable. If the RecipientSigned event schema needs to change (e.g., adding a new field), you need an upcasting strategy. Options include versioned event types (RecipientSigned_v2), lazy migration during replay, or schema-on-read transformers. All add complexity.

4. **Snapshot management overhead.** Envelopes with many recipients and fields can accumulate hundreds of events. Without snapshots, aggregate loading becomes slow. Snapshot creation and cache invalidation are additional operational concerns.

5. **Testing complexity.** Unit testing command handlers requires setting up event sequences. Integration testing requires verifying both event emission and projection updates. The testing surface area is roughly 2x that of a CRUD model.

6. **Operational monitoring.** You must monitor projection lag (how far behind is each read model?), event store growth, snapshot freshness, and subscription checkpoint health. This requires custom dashboards and alerting not needed in a traditional architecture.

7. **Storage growth.** Events are never deleted. A single envelope may generate 50-200 events over its lifecycle. At scale (millions of envelopes), the event store grows to billions of rows. While PostgreSQL can handle this with partitioning, storage costs are higher than a current-state model.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| Event store | PostgreSQL 16+ (Marten-style schema) or EventStoreDB for dedicated event storage |
| Read model database | PostgreSQL 16+ for projections (same instance or separate) |
| Framework | Marten (.NET), Axon Framework (Java), or custom (TypeScript/Python) |
| Message bus | PostgreSQL LISTEN/NOTIFY for simple; Apache Kafka or NATS for high throughput |
| Projection workers | Background processes consuming from event store, one per projection |
| Snapshot strategy | Snapshot every 100 events or when aggregate load exceeds 50ms |
| Search projection | Elasticsearch/OpenSearch for full-text document content search |
| Analytics projection | ClickHouse or TimescaleDB for time-series signing metrics |
| Monitoring | Custom metrics: projection lag, events/second, snapshot hit rate |

---

## Migration and Scaling Considerations

### Initial Deployment
- Single PostgreSQL instance hosting both event store and read models
- 3-5 projection workers as application background tasks
- Snapshots disabled initially (envelopes have <100 events each)
- LISTEN/NOTIFY for event publication within the same database

### Growth Phase (100K+ envelopes)
- Separate read model database from event store (dedicated instances)
- Enable snapshots for envelopes with >100 events
- Partition events table by month: `PARTITION BY RANGE (stored_at)`
- Add Kafka or NATS for reliable event distribution to projections
- Introduce projection rebuilding automation (drop and replay)

### Scale Phase (1M+ envelopes)
- Consider EventStoreDB as a dedicated event store for higher write throughput
- Horizontal scaling via tenant-based stream partitioning
- Multiple projection worker instances with partition assignment
- Archive old event partitions to cold storage (S3 + Athena for querying)
- Implement competing consumer pattern for webhook delivery at scale

### Migrating from CRUD to Event Sourcing
If starting with the normalized model (Suggestion 1) and migrating to event sourcing later:
1. Add an events table alongside existing tables
2. Implement dual-write: every CRUD operation also appends an event
3. Build projections from events, verify they match existing tables
4. Once projections are verified, switch reads to projections
5. Eventually make events the source of truth, drop CRUD tables
6. This is a multi-quarter migration — plan accordingly

### Migrating from Event Sourcing to Other Models
The event store is the ultimate migration source. Any target schema can be populated by replaying events through a new projection. This makes event sourcing the most flexible starting point for future architectural changes.
