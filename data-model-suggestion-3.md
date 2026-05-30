# Data Model Suggestion 3: Hybrid Relational + Document (PostgreSQL JSONB)

> Project: Digital Signature & Document Execution (Candidate #472)
> Model Type: PostgreSQL with normalized tables for stable entities and JSONB columns for flexible/variable data

---

## Design Philosophy

This model occupies the pragmatic middle ground between the fully normalized relational approach (Suggestion 1) and the full event-sourced architecture (Suggestion 2). It uses PostgreSQL as a single database engine, leveraging traditional relational tables with foreign keys for entities whose shape is well-known and stable (organizations, users, envelopes, documents), while using JSONB columns for data that is inherently variable, evolving, or deeply nested.

The digital signature domain has several areas where JSONB excels:

1. **Field definitions vary by type.** A signature field, a text input field, a dropdown field, and a payment field each carry different attributes. In a normalized model, this requires either a wide table with many nullable columns or a table-per-field-type pattern. JSONB lets a single `fields` table store type-specific properties in a `properties` JSONB column.

2. **Identity verification methods have different data shapes.** SMS OTP verification stores an OTP hash and expiry. Government ID verification stores a provider reference, document type, country, and match score. KBA stores a session ID and question-answer results. JSONB handles this polymorphism naturally.

3. **Signing ceremony metadata is unpredictable.** Device fingerprints, geolocation data, browser capabilities, and AI confidence scores evolve as the platform adds new signals. A JSONB `signing_context` column absorbs new fields without schema migration.

4. **Integration configurations differ by provider.** Salesforce needs instance URL, consumer key, and refresh token. HubSpot needs a portal ID and access token. Slack needs a webhook URL. JSONB stores provider-specific config without a column for every possible provider attribute.

5. **Template field layouts need flexible storage.** The positions, validation rules, conditional logic, and dropdown options for template fields are complex nested structures that change frequently during product iteration. JSONB handles this gracefully.

The key principle: **use columns for data you query, filter, sort, and join on. Use JSONB for data you store and retrieve but rarely use in WHERE clauses.**

---

## Complete Schema Definition

### Multi-Tenancy & Identity (Relational Core)

```sql
-- =============================================================================
-- ORGANIZATIONS
-- =============================================================================

CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan_tier       VARCHAR(50) NOT NULL DEFAULT 'free',
    data_residency  VARCHAR(10) NOT NULL DEFAULT 'us',
    -- Branding and settings as JSONB (evolves frequently, rarely queried)
    settings        JSONB NOT NULL DEFAULT '{}',
        -- {
        --   "branding": {
        --     "logo_url": "https://...",
        --     "brand_color": "#1a73e8",
        --     "custom_domain": "sign.acme.com",
        --     "email_from_name": "Acme Contracts",
        --     "email_footer_html": "<p>Powered by ...</p>"
        --   },
        --   "compliance": {
        --     "hipaa_enabled": false,
        --     "default_jurisdiction": "us",
        --     "default_signature_level": "ses",
        --     "retention_days": 2555,
        --     "archive_storage_class": "GLACIER"
        --   },
        --   "defaults": {
        --     "expiration_days": 30,
        --     "reminder_interval_days": 3,
        --     "signing_order": "sequential",
        --     "auth_method": "email"
        --   },
        --   "features": {
        --     "ai_field_placement": true,
        --     "payment_collection": false,
        --     "in_person_signing": true,
        --     "bulk_send": true
        --   }
        -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at      TIMESTAMPTZ
);

-- =============================================================================
-- USERS
-- =============================================================================

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(320) NOT NULL,
    full_name       VARCHAR(255) NOT NULL,
    password_hash   TEXT,
    mfa_enabled     BOOLEAN NOT NULL DEFAULT FALSE,
    -- Profile and preferences as JSONB
    profile         JSONB NOT NULL DEFAULT '{}',
        -- {
        --   "phone": "+1234567890",
        --   "avatar_url": "https://...",
        --   "timezone": "America/New_York",
        --   "locale": "en-US",
        --   "notification_preferences": {
        --     "email_on_complete": true,
        --     "email_on_decline": true,
        --     "daily_digest": false
        --   },
        --   "saved_signatures": [
        --     {
        --       "type": "drawn",
        --       "image_key": "sigs/user-123/default.png",
        --       "created_at": "2026-01-15T..."
        --     },
        --     {
        --       "type": "typed",
        --       "typed_name": "Jane Smith",
        --       "font_family": "Dancing Script",
        --       "created_at": "2026-02-20T..."
        --     }
        --   ],
        --   "mfa_secret_encrypted": "...",
        --   "last_login_ip": "203.0.113.42"
        -- }
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at      TIMESTAMPTZ
);

CREATE UNIQUE INDEX idx_users_email ON users (email) WHERE deleted_at IS NULL;

-- =============================================================================
-- ORGANIZATION MEMBERSHIPS
-- =============================================================================

CREATE TABLE organization_memberships (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    role            VARCHAR(50) NOT NULL DEFAULT 'member',
    status          VARCHAR(20) NOT NULL DEFAULT 'active',
    -- Role-specific permissions as JSONB
    permissions     JSONB NOT NULL DEFAULT '{}',
        -- {
        --   "can_send": true,
        --   "can_manage_templates": true,
        --   "can_manage_team": false,
        --   "can_manage_integrations": false,
        --   "can_view_all_envelopes": false,
        --   "can_manage_billing": false,
        --   "max_daily_sends": 100,
        --   "allowed_auth_methods": ["email", "sms_otp"]
        -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, user_id)
);

CREATE INDEX idx_org_memberships_org ON organization_memberships (organization_id);
CREATE INDEX idx_org_memberships_user ON organization_memberships (user_id);
```

### Templates (Relational + JSONB Layout)

```sql
-- =============================================================================
-- TEMPLATES
-- =============================================================================

CREATE TABLE templates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    status          VARCHAR(20) NOT NULL DEFAULT 'draft',
    category        VARCHAR(100),
    version         INTEGER NOT NULL DEFAULT 1,
    -- Workflow configuration as JSONB
    workflow_config JSONB NOT NULL DEFAULT '{}',
        -- {
        --   "signing_order": "sequential",
        --   "expiration_days": 30,
        --   "reminder_enabled": true,
        --   "reminder_interval_days": 3,
        --   "auto_expire": true,
        --   "cc_on_complete": ["legal@acme.com"],
        --   "conditional_routing": [
        --     {
        --       "condition": "field('deal_value') > 50000",
        --       "action": "add_approver",
        --       "approver_role": "Legal Counsel"
        --     }
        --   ]
        -- }
    -- Roles defined inline (avoids separate template_roles table)
    roles           JSONB NOT NULL DEFAULT '[]',
        -- [
        --   {
        --     "role_id": "role-1",
        --     "role_name": "Buyer",
        --     "role_type": "signer",
        --     "signing_order": 1,
        --     "auth_method": "email",
        --     "display_order": 0
        --   },
        --   {
        --     "role_id": "role-2",
        --     "role_name": "Seller",
        --     "role_type": "signer",
        --     "signing_order": 2,
        --     "auth_method": "sms_otp",
        --     "display_order": 1
        --   },
        --   {
        --     "role_id": "role-3",
        --     "role_name": "Legal",
        --     "role_type": "cc",
        --     "signing_order": null,
        --     "display_order": 2
        --   }
        -- ]
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at      TIMESTAMPTZ
);

CREATE INDEX idx_templates_org ON templates (organization_id);
CREATE INDEX idx_templates_org_status ON templates (organization_id, status) WHERE deleted_at IS NULL;
-- GIN index for querying roles by role_type
CREATE INDEX idx_templates_roles ON templates USING GIN (roles jsonb_path_ops);

-- =============================================================================
-- TEMPLATE DOCUMENTS
-- =============================================================================

CREATE TABLE template_documents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    template_id     UUID NOT NULL REFERENCES templates(id) ON DELETE CASCADE,
    file_name       VARCHAR(255) NOT NULL,
    file_type       VARCHAR(50) NOT NULL,
    file_size_bytes BIGINT NOT NULL,
    storage_key     TEXT NOT NULL,
    storage_bucket  VARCHAR(255) NOT NULL,
    page_count      INTEGER,
    display_order   INTEGER NOT NULL DEFAULT 0,
    -- Field definitions for this document stored as JSONB
    -- This avoids a separate template_fields table with many nullable columns
    fields          JSONB NOT NULL DEFAULT '[]',
        -- [
        --   {
        --     "field_id": "fld-1",
        --     "role_id": "role-1",
        --     "field_type": "signature",
        --     "label": "Buyer Signature",
        --     "is_required": true,
        --     "page_number": 3,
        --     "position": {"x": 15.5, "y": 82.3, "width": 25.0, "height": 5.0},
        --     "ai_placed": true,
        --     "ai_confidence": 0.94
        --   },
        --   {
        --     "field_id": "fld-2",
        --     "role_id": "role-1",
        --     "field_type": "date_signed",
        --     "label": "Date",
        --     "is_required": true,
        --     "page_number": 3,
        --     "position": {"x": 60.0, "y": 82.3, "width": 15.0, "height": 3.0}
        --   },
        --   {
        --     "field_id": "fld-3",
        --     "role_id": "role-1",
        --     "field_type": "dropdown",
        --     "label": "State",
        --     "is_required": true,
        --     "page_number": 1,
        --     "position": {"x": 40.0, "y": 55.0, "width": 20.0, "height": 3.0},
        --     "options": ["California", "New York", "Texas", "Florida"],
        --     "default_value": "California",
        --     "validation": {"type": "enum"}
        --   },
        --   {
        --     "field_id": "fld-4",
        --     "role_id": "role-2",
        --     "field_type": "text",
        --     "label": "Company Name",
        --     "is_required": true,
        --     "page_number": 1,
        --     "position": {"x": 20.0, "y": 30.0, "width": 40.0, "height": 3.0},
        --     "validation": {"type": "regex", "pattern": "^.{2,100}$"},
        --     "placeholder": "Enter company name"
        --   }
        -- ]
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_template_docs_template ON template_documents (template_id);
-- GIN index for searching fields by type within documents
CREATE INDEX idx_template_docs_fields ON template_documents USING GIN (fields jsonb_path_ops);
```

### Envelopes (Relational Core + JSONB Extensions)

```sql
-- =============================================================================
-- ENVELOPES
-- =============================================================================

CREATE TABLE envelopes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    template_id     UUID REFERENCES templates(id),
    -- Core fields (queried frequently — relational columns)
    subject         VARCHAR(500) NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'draft',
    signing_order   VARCHAR(20) NOT NULL DEFAULT 'sequential',
    signature_level VARCHAR(10) NOT NULL DEFAULT 'ses',
    jurisdiction    VARCHAR(10),
    -- Timestamps (queried for filtering and sorting)
    sent_at         TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at      TIMESTAMPTZ,
    -- Extended configuration and metadata as JSONB
    config          JSONB NOT NULL DEFAULT '{}',
        -- {
        --   "message": "Please review and sign...",
        --   "reminder_enabled": true,
        --   "reminder_interval_days": 3,
        --   "next_reminder_at": "2026-07-01T...",
        --   "voided_reason": null,
        --   "declined_reason": null,
        --   "declined_by_recipient_id": null,
        --   "sent_by": "user-456",
        --   "cc_emails": ["legal@acme.com"],
        --   "custom_email_subject": null,
        --   "custom_email_body": null,
        --   "branding_override": {
        --     "logo_url": "https://...",
        --     "brand_color": "#1a73e8"
        --   },
        --   "merge_data": {
        --     "company_name": "Acme Corp",
        --     "deal_value": 150000
        --   }
        -- }
);

CREATE INDEX idx_envelopes_org ON envelopes (organization_id);
CREATE INDEX idx_envelopes_org_status ON envelopes (organization_id, status) WHERE deleted_at IS NULL;
CREATE INDEX idx_envelopes_created_by ON envelopes (created_by);
CREATE INDEX idx_envelopes_expires ON envelopes (expires_at)
    WHERE status IN ('sent', 'delivered', 'partially_signed');
-- GIN index for searching within config (e.g., merge_data)
CREATE INDEX idx_envelopes_config ON envelopes USING GIN (config jsonb_path_ops);

-- =============================================================================
-- ENVELOPE DOCUMENTS
-- =============================================================================

CREATE TABLE envelope_documents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    envelope_id     UUID NOT NULL REFERENCES envelopes(id) ON DELETE CASCADE,
    file_name       VARCHAR(255) NOT NULL,
    file_type       VARCHAR(50) NOT NULL,
    file_size_bytes BIGINT NOT NULL,
    display_order   INTEGER NOT NULL DEFAULT 0,
    page_count      INTEGER,
    -- Storage references
    original_storage_key    TEXT NOT NULL,
    original_storage_bucket VARCHAR(255) NOT NULL,
    original_hash_sha256    VARCHAR(64) NOT NULL,
    signed_storage_key      TEXT,
    signed_storage_bucket   VARCHAR(255),
    signed_hash_sha256      VARCHAR(64),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_envelope_docs_envelope ON envelope_documents (envelope_id);

-- =============================================================================
-- RECIPIENTS (relational core with JSONB for variable data)
-- =============================================================================

CREATE TABLE recipients (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    envelope_id     UUID NOT NULL REFERENCES envelopes(id) ON DELETE CASCADE,
    -- Core identity (always queried)
    email           VARCHAR(320) NOT NULL,
    full_name       VARCHAR(255) NOT NULL,
    recipient_type  VARCHAR(50) NOT NULL DEFAULT 'signer',
    status          VARCHAR(30) NOT NULL DEFAULT 'pending',
    signing_order   INTEGER,
    auth_method     VARCHAR(50) NOT NULL DEFAULT 'email',
    -- Key timestamps (queried for filtering)
    sent_at         TIMESTAMPTZ,
    viewed_at       TIMESTAMPTZ,
    signed_at       TIMESTAMPTZ,
    declined_at     TIMESTAMPTZ,
    -- Linked platform user (if applicable)
    user_id         UUID REFERENCES users(id),
    -- Access token
    access_token_hash VARCHAR(64),
    access_expires_at TIMESTAMPTZ,
    -- Variable signing context (captured at time of signing)
    signing_context JSONB,
        -- {
        --   "ip_address": "203.0.113.42",
        --   "user_agent": "Mozilla/5.0 ...",
        --   "device_fingerprint": "fp_abc123",
        --   "geolocation": {"lat": 37.7749, "lng": -122.4194},
        --   "browser_language": "en-US",
        --   "screen_resolution": "1920x1080",
        --   "timezone_offset": -480,
        --   "connection_type": "wifi",
        --   "os_name": "macOS",
        --   "os_version": "15.2"
        -- }
    -- Identity verification details (polymorphic by auth_method)
    auth_verification JSONB,
        -- For sms_otp:
        -- {
        --   "method": "sms_otp",
        --   "phone": "+1234567890",
        --   "otp_sent_at": "2026-06-15T14:28:00Z",
        --   "otp_verified_at": "2026-06-15T14:29:12Z",
        --   "attempts": 1
        -- }
        --
        -- For government_id:
        -- {
        --   "method": "government_id",
        --   "provider": "onfido",
        --   "verification_id": "ver_abc123",
        --   "document_type": "passport",
        --   "document_country": "USA",
        --   "match_score": 0.97,
        --   "liveness_score": 0.99,
        --   "verified_at": "2026-06-15T14:25:00Z"
        -- }
        --
        -- For kba:
        -- {
        --   "method": "kba",
        --   "provider": "idology",
        --   "session_id": "kba_xyz789",
        --   "questions_asked": 4,
        --   "questions_correct": 4,
        --   "score": 95,
        --   "verified_at": "2026-06-15T14:26:30Z"
        -- }
        --
        -- For eudi_wallet:
        -- {
        --   "method": "eudi_wallet",
        --   "wallet_provider": "eu-id-app",
        --   "assertion_id": "assertion_123",
        --   "assurance_level": "high",
        --   "verified_at": "2026-06-15T14:27:00Z",
        --   "country": "DEU"
        -- }
    -- Delegation info
    delegation      JSONB,
        -- {
        --   "delegated_to_id": "rec-new-123",
        --   "delegated_at": "2026-06-14T...",
        --   "reason": "Out of office"
        -- }
    -- Fields assigned to this recipient (replaces separate recipient_fields table)
    fields          JSONB NOT NULL DEFAULT '[]',
        -- [
        --   {
        --     "field_id": "fld-1",
        --     "document_id": "doc-abc",
        --     "field_type": "signature",
        --     "label": "Your Signature",
        --     "is_required": true,
        --     "page_number": 3,
        --     "position": {"x": 15.5, "y": 82.3, "width": 25.0, "height": 5.0},
        --     "value": null,
        --     "filled_at": null
        --   },
        --   {
        --     "field_id": "fld-2",
        --     "document_id": "doc-abc",
        --     "field_type": "text",
        --     "label": "Title",
        --     "is_required": true,
        --     "page_number": 3,
        --     "position": {"x": 15.5, "y": 88.0, "width": 25.0, "height": 3.0},
        --     "value": "VP of Engineering",
        --     "filled_at": "2026-06-15T14:31:00Z"
        --   }
        -- ]
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_recipients_envelope ON recipients (envelope_id);
CREATE INDEX idx_recipients_email ON recipients (email);
CREATE INDEX idx_recipients_status ON recipients (status);
CREATE INDEX idx_recipients_access_token ON recipients (access_token_hash) WHERE access_token_hash IS NOT NULL;
-- GIN indexes for JSONB queries
CREATE INDEX idx_recipients_fields ON recipients USING GIN (fields jsonb_path_ops);
CREATE INDEX idx_recipients_auth ON recipients USING GIN (auth_verification jsonb_path_ops);
```

### Signatures & Cryptographic Records

```sql
-- =============================================================================
-- SIGNATURES (relational — too critical for JSONB, needs strong referential integrity)
-- =============================================================================

CREATE TABLE signatures (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    recipient_id    UUID NOT NULL REFERENCES recipients(id),
    envelope_id     UUID NOT NULL REFERENCES envelopes(id),
    document_id     UUID NOT NULL REFERENCES envelope_documents(id),
    field_id        VARCHAR(100) NOT NULL,   -- references field_id within recipient.fields JSONB
    -- Core signature data
    signature_type  VARCHAR(20) NOT NULL,
    document_hash_at_signing VARCHAR(64) NOT NULL,
    signature_hash  VARCHAR(64) NOT NULL,
    signed_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    signing_ip      INET NOT NULL,
    -- Visual signature (image or typed text)
    visual_data     JSONB NOT NULL,
        -- For drawn: {"type": "drawn", "image_key": "sigs/.../drawn.png"}
        -- For typed: {"type": "typed", "typed_name": "Jane Smith", "font": "Dancing Script"}
        -- For uploaded: {"type": "uploaded", "image_key": "sigs/.../uploaded.png"}
        -- For stamp: {"type": "stamp", "stamp_key": "stamps/.../company.png"}
    -- PKI data (for AES/QES — optional, stored as JSONB because structure varies by certificate type)
    pki_data        JSONB,
        -- {
        --   "certificate_serial": "0A:1B:2C:...",
        --   "certificate_issuer": "CN=DigiCert...",
        --   "certificate_subject": "CN=Jane Smith...",
        --   "certificate_not_before": "2026-01-01T...",
        --   "certificate_not_after": "2027-01-01T...",
        --   "certificate_chain_pem": "-----BEGIN CERTIFICATE-----...",
        --   "signature_algorithm": "SHA256withRSA",
        --   "key_size": 2048
        -- }
    -- Timestamp authority (RFC 3161)
    tsa_data        JSONB,
        -- {
        --   "tsa_url": "https://timestamp.digicert.com",
        --   "tsa_token_key": "tsa/.../token.der",
        --   "tsa_timestamp": "2026-06-15T14:32:17.123Z",
        --   "tsa_policy_oid": "2.16.840.1.101.3.4.2.1"
        -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_signatures_recipient ON signatures (recipient_id);
CREATE INDEX idx_signatures_envelope ON signatures (envelope_id);
CREATE INDEX idx_signatures_document ON signatures (document_id);
```

### Audit Trail (Append-Only with JSONB Event Data)

```sql
-- =============================================================================
-- AUDIT EVENTS (append-only, JSONB for variable event detail)
-- =============================================================================

CREATE TABLE audit_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    -- Context (relational columns for querying)
    organization_id UUID NOT NULL,
    envelope_id     UUID NOT NULL,
    event_type      VARCHAR(100) NOT NULL,
    event_category  VARCHAR(50) NOT NULL,
    occurred_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    -- Actor identity (relational for common queries)
    actor_id        UUID,
    actor_email     VARCHAR(320),
    actor_type      VARCHAR(20) NOT NULL DEFAULT 'user',
    -- Network evidence (relational for compliance queries)
    ip_address      INET,
    -- Integrity chain
    event_hash      VARCHAR(64) NOT NULL,
    previous_hash   VARCHAR(64),
    -- Variable event details (different events carry different data)
    event_data      JSONB NOT NULL DEFAULT '{}',
        -- For recipient.signed:
        -- {
        --   "recipient_id": "rec-789",
        --   "recipient_email": "jane@example.com",
        --   "recipient_name": "Jane Smith",
        --   "document_id": "doc-012",
        --   "document_hash": "e3b0c44298fc...",
        --   "signature_type": "drawn",
        --   "auth_method": "sms_otp",
        --   "user_agent": "Mozilla/5.0 ...",
        --   "device_fingerprint": "fp_abc123",
        --   "geolocation": {"lat": 37.77, "lng": -122.42},
        --   "description": "Jane Smith signed the document"
        -- }
        --
        -- For envelope.voided:
        -- {
        --   "voided_by": "user-456",
        --   "reason": "Contract terms changed",
        --   "description": "Envelope voided by John Doe"
        -- }
        --
        -- For recipient.auth_failed:
        -- {
        --   "recipient_id": "rec-789",
        --   "auth_method": "sms_otp",
        --   "attempt_number": 3,
        --   "failure_reason": "incorrect_code",
        --   "description": "SMS OTP verification failed (attempt 3)"
        -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (occurred_at);

-- Create partitions by month
CREATE TABLE audit_events_2026_01 PARTITION OF audit_events
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
CREATE TABLE audit_events_2026_02 PARTITION OF audit_events
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
CREATE TABLE audit_events_2026_03 PARTITION OF audit_events
    FOR VALUES FROM ('2026-03-01') TO ('2026-04-01');
CREATE TABLE audit_events_2026_04 PARTITION OF audit_events
    FOR VALUES FROM ('2026-04-01') TO ('2026-05-01');
CREATE TABLE audit_events_2026_05 PARTITION OF audit_events
    FOR VALUES FROM ('2026-05-01') TO ('2026-06-01');
CREATE TABLE audit_events_2026_06 PARTITION OF audit_events
    FOR VALUES FROM ('2026-06-01') TO ('2026-07-01');
-- ... auto-created by pg_partman or application cron

-- Prevent mutation
CREATE OR REPLACE FUNCTION prevent_audit_mutation()
RETURNS TRIGGER AS $$
BEGIN
    RAISE EXCEPTION 'Audit events are immutable.';
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_audit_immutable
    BEFORE UPDATE OR DELETE ON audit_events
    FOR EACH ROW
    EXECUTE FUNCTION prevent_audit_mutation();

CREATE INDEX idx_audit_envelope ON audit_events (envelope_id, occurred_at);
CREATE INDEX idx_audit_org ON audit_events (organization_id, occurred_at DESC);
CREATE INDEX idx_audit_type ON audit_events (event_type);
CREATE INDEX idx_audit_actor ON audit_events (actor_id) WHERE actor_id IS NOT NULL;
-- GIN index for searching within event_data
CREATE INDEX idx_audit_event_data ON audit_events USING GIN (event_data jsonb_path_ops);

-- =============================================================================
-- CERTIFICATE OF COMPLETION
-- =============================================================================

CREATE TABLE certificates_of_completion (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    envelope_id     UUID NOT NULL REFERENCES envelopes(id) UNIQUE,
    -- Full ceremony data as JSONB (complex, deeply nested, read-only after creation)
    ceremony_data   JSONB NOT NULL,
        -- {
        --   "envelope": {
        --     "id": "...", "subject": "...", "created_at": "...",
        --     "completed_at": "...", "jurisdiction": "us",
        --     "signature_level": "ses"
        --   },
        --   "sender": {"name": "...", "email": "..."},
        --   "documents": [
        --     {"name": "contract.pdf", "pages": 5,
        --      "original_hash": "...", "final_hash": "..."}
        --   ],
        --   "recipients": [
        --     {
        --       "name": "Jane Smith", "email": "jane@example.com",
        --       "role": "Buyer", "status": "signed",
        --       "auth_method": "sms_otp", "signed_at": "...",
        --       "ip_address": "203.0.113.42",
        --       "fields_completed": [
        --         {"label": "Signature", "type": "signature", "page": 3},
        --         {"label": "Date", "type": "date_signed", "page": 3}
        --       ]
        --     }
        --   ],
        --   "timeline": [
        --     {"event": "created", "at": "...", "by": "John Doe"},
        --     {"event": "sent", "at": "...", "to": ["jane@example.com"]},
        --     {"event": "viewed", "at": "...", "by": "Jane Smith"},
        --     {"event": "signed", "at": "...", "by": "Jane Smith"},
        --     {"event": "completed", "at": "..."}
        --   ]
        -- }
    -- Integrity seal
    ceremony_hash   VARCHAR(64) NOT NULL,
    sealed_hash     VARCHAR(128) NOT NULL,
    signing_key_id  VARCHAR(100) NOT NULL,
    -- Rendered PDF
    pdf_storage_key TEXT NOT NULL,
    pdf_storage_bucket VARCHAR(255) NOT NULL,
    generated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Integrations & Webhooks

```sql
-- =============================================================================
-- INTEGRATION CONNECTIONS (JSONB for provider-specific config)
-- =============================================================================

CREATE TABLE integration_connections (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    provider        VARCHAR(50) NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'connected',
    connected_by    UUID NOT NULL REFERENCES users(id),
    connected_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    -- Provider-specific configuration (each provider has different fields)
    config          JSONB NOT NULL DEFAULT '{}',
        -- Salesforce:
        -- {
        --   "instance_url": "https://acme.my.salesforce.com",
        --   "api_version": "v59.0",
        --   "sync_objects": ["Opportunity", "Contract"],
        --   "field_mappings": {
        --     "recipient_email": "Contact.Email",
        --     "recipient_name": "Contact.Name"
        --   }
        -- }
        --
        -- HubSpot:
        -- {
        --   "portal_id": "12345678",
        --   "sync_deals": true,
        --   "pipeline_id": "default"
        -- }
        --
        -- Slack:
        -- {
        --   "webhook_url": "https://hooks.slack.com/...",
        --   "channel": "#contracts",
        --   "notify_on": ["completed", "declined"]
        -- }
    -- OAuth tokens (encrypted at application level)
    credentials     JSONB,
        -- {
        --   "access_token_encrypted": "...",
        --   "refresh_token_encrypted": "...",
        --   "token_expires_at": "2026-07-01T..."
        -- }
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, provider)
);

-- =============================================================================
-- WEBHOOK ENDPOINTS
-- =============================================================================

CREATE TABLE webhook_endpoints (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    url             TEXT NOT NULL,
    description     VARCHAR(255),
    secret_hash     VARCHAR(64) NOT NULL,
    events          TEXT[] NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'active',
    -- Delivery stats as JSONB (updated periodically, not queried for filtering)
    delivery_stats  JSONB NOT NULL DEFAULT '{}',
        -- {
        --   "total_delivered": 1523,
        --   "total_failed": 12,
        --   "last_delivered_at": "2026-06-15T...",
        --   "last_failure_at": "2026-06-10T...",
        --   "last_response_time_ms": 234,
        --   "avg_response_time_ms": 187
        -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE webhook_deliveries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    endpoint_id     UUID NOT NULL REFERENCES webhook_endpoints(id),
    audit_event_id  UUID NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
    attempt_count   INTEGER NOT NULL DEFAULT 0,
    -- Response as JSONB (varies by attempt)
    delivery_log    JSONB NOT NULL DEFAULT '[]',
        -- [
        --   {
        --     "attempt": 1,
        --     "at": "2026-06-15T14:33:00Z",
        --     "status_code": 500,
        --     "response_body": "Internal Server Error",
        --     "response_time_ms": 2340
        --   },
        --   {
        --     "attempt": 2,
        --     "at": "2026-06-15T14:38:00Z",
        --     "status_code": 200,
        --     "response_body": "OK",
        --     "response_time_ms": 187
        --   }
        -- ]
    next_attempt_at TIMESTAMPTZ,
    delivered_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_webhook_deliveries_pending ON webhook_deliveries (next_attempt_at)
    WHERE status IN ('pending', 'retrying');

-- =============================================================================
-- PAYMENTS
-- =============================================================================

CREATE TABLE payments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    envelope_id     UUID NOT NULL REFERENCES envelopes(id),
    recipient_id    UUID NOT NULL REFERENCES recipients(id),
    amount_cents    BIGINT NOT NULL,
    currency        VARCHAR(3) NOT NULL DEFAULT 'USD',
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
    -- Stripe-specific data as JSONB (avoids coupling table schema to Stripe API)
    provider_data   JSONB NOT NULL DEFAULT '{}',
        -- {
        --   "provider": "stripe",
        --   "payment_intent_id": "pi_1234...",
        --   "charge_id": "ch_5678...",
        --   "customer_id": "cus_9012...",
        --   "receipt_url": "https://...",
        --   "failure_code": null,
        --   "failure_message": null
        -- }
    paid_at         TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_payments_envelope ON payments (envelope_id);

-- =============================================================================
-- BULK SEND JOBS
-- =============================================================================

CREATE TABLE bulk_send_jobs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    template_id     UUID NOT NULL REFERENCES templates(id),
    name            VARCHAR(255) NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
    total_count     INTEGER NOT NULL DEFAULT 0,
    sent_count      INTEGER NOT NULL DEFAULT 0,
    failed_count    INTEGER NOT NULL DEFAULT 0,
    csv_storage_key TEXT NOT NULL,
    -- Per-item status stored as JSONB array (avoids bulk_send_items table for small batches)
    items           JSONB NOT NULL DEFAULT '[]',
        -- [
        --   {"row": 1, "envelope_id": "env-1", "status": "sent", "error": null},
        --   {"row": 2, "envelope_id": "env-2", "status": "sent", "error": null},
        --   {"row": 3, "envelope_id": null, "status": "failed",
        --    "error": "Invalid email: not-an-email"}
        -- ]
    -- Note: for jobs with >1000 items, a separate bulk_send_items table is
    -- more appropriate. The JSONB approach works well for typical bulk sends
    -- of up to a few hundred items.
    created_by      UUID NOT NULL REFERENCES users(id),
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================================================
-- SSO CONFIGURATION
-- =============================================================================

CREATE TABLE sso_configurations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) UNIQUE,
    protocol        VARCHAR(10) NOT NULL,
    enabled         BOOLEAN NOT NULL DEFAULT TRUE,
    enforce_sso     BOOLEAN NOT NULL DEFAULT FALSE,
    -- Protocol-specific configuration as JSONB
    config          JSONB NOT NULL,
        -- SAML:
        -- {
        --   "entity_id": "https://idp.acme.com/saml",
        --   "sso_url": "https://idp.acme.com/saml/sso",
        --   "slo_url": "https://idp.acme.com/saml/slo",
        --   "certificate": "-----BEGIN CERTIFICATE-----...",
        --   "name_id_format": "urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress",
        --   "attribute_mappings": {
        --     "email": "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress",
        --     "name": "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name"
        --   }
        -- }
        --
        -- OIDC:
        -- {
        --   "issuer": "https://accounts.google.com",
        --   "client_id": "abc123.apps.googleusercontent.com",
        --   "client_secret_encrypted": "...",
        --   "redirect_uri": "https://app.example.com/auth/callback",
        --   "scopes": ["openid", "email", "profile"]
        -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================================================
-- API KEYS
-- =============================================================================

CREATE TABLE api_keys (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(255) NOT NULL,
    key_hash        TEXT NOT NULL,
    key_prefix      VARCHAR(8) NOT NULL,
    scopes          TEXT[] NOT NULL DEFAULT '{}',
    environment     VARCHAR(10) NOT NULL DEFAULT 'test',
    last_used_at    TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    revoked_at      TIMESTAMPTZ
);

CREATE INDEX idx_api_keys_prefix ON api_keys (key_prefix);
```

---

## Query Examples

### Listing Envelopes with Recipient Summary

```sql
-- This query is efficient because status is a relational column (indexed)
-- and recipient details come from the recipients table, not nested JSONB
SELECT
    e.id,
    e.subject,
    e.status,
    e.sent_at,
    e.completed_at,
    e.expires_at,
    u.full_name AS sender_name,
    (SELECT COUNT(*) FROM recipients r WHERE r.envelope_id = e.id) AS recipient_count,
    (SELECT COUNT(*) FROM recipients r WHERE r.envelope_id = e.id AND r.status = 'signed') AS signed_count,
    (SELECT jsonb_agg(jsonb_build_object(
        'name', r.full_name,
        'email', r.email,
        'status', r.status,
        'role', r.recipient_type
    )) FROM recipients r WHERE r.envelope_id = e.id) AS recipients
FROM envelopes e
JOIN users u ON u.id = e.created_by
WHERE e.organization_id = $1
  AND e.status = $2
  AND e.deleted_at IS NULL
ORDER BY e.created_at DESC
LIMIT 50;
```

### Querying Auth Verification Details

```sql
-- Find all recipients who used government ID verification
SELECT
    r.full_name,
    r.email,
    r.auth_verification->>'provider' AS id_provider,
    r.auth_verification->>'document_type' AS id_type,
    (r.auth_verification->>'match_score')::numeric AS match_score,
    r.auth_verification->>'verified_at' AS verified_at
FROM recipients r
WHERE r.envelope_id = $1
  AND r.auth_method = 'id_verification'
  AND r.auth_verification IS NOT NULL;
```

### Searching Fields Across Recipients

```sql
-- Find all unfilled required fields for an envelope
SELECT
    r.full_name,
    r.email,
    field->>'field_id' AS field_id,
    field->>'field_type' AS field_type,
    field->>'label' AS label,
    field->>'page_number' AS page_number
FROM recipients r,
     jsonb_array_elements(r.fields) AS field
WHERE r.envelope_id = $1
  AND (field->>'is_required')::boolean = TRUE
  AND field->>'value' IS NULL;
```

---

## Pros and Cons

### Pros

1. **Single database engine.** The entire platform runs on PostgreSQL. No need for a separate document store, event store, or search engine for most use cases. This dramatically reduces operational complexity, backup procedures, and monitoring overhead.

2. **Natural handling of polymorphism.** The digital signature domain has several entities where data shape varies by type: field types (signature vs. dropdown vs. payment), auth methods (SMS vs. government ID vs. KBA), integration configs (Salesforce vs. HubSpot vs. Slack), and SSO protocols (SAML vs. OIDC). JSONB handles all of these without table-per-type proliferation or wide tables with nullable columns.

3. **Rapid iteration on evolving schemas.** Adding a new device fingerprint signal to signing_context, a new field type property, or a new integration config attribute requires no database migration. The application code simply writes the new key to the JSONB column. This is critical for a startup iterating rapidly on AI features (field auto-placement confidence scores, risk signals, etc.).

4. **ACID transactions with document flexibility.** Unlike a pure document database (MongoDB), this model preserves transactional integrity for critical operations. The signing ceremony can atomically update the recipient status, create the signature record, and append the audit event within a single PostgreSQL transaction.

5. **GIN indexing for JSONB queries.** PostgreSQL's GIN indexes on JSONB columns enable efficient containment queries (`@>` operator) and path existence checks. This means JSONB data is not a black box — it can be queried, filtered, and indexed when needed.

6. **Fewer tables, simpler migrations.** This schema has roughly 40% fewer tables than the fully normalized model. Template roles and template fields are embedded in their parent tables as JSONB. Recipient fields are embedded in the recipients table. This reduces the number of migrations, foreign key constraints, and ORM model definitions.

7. **Self-documenting data.** The JSONB columns with their JSON key names serve as semi-structured documentation. A developer can inspect a recipient's `auth_verification` JSONB and immediately understand what data was captured, without tracing through multiple related tables.

### Cons

1. **No referential integrity on JSONB contents.** When fields are stored as a JSONB array within the recipients table, there is no foreign key constraint ensuring that the `document_id` referenced in a field actually exists in `envelope_documents`. This validation must be enforced at the application level, which is error-prone.

2. **Harder to enforce uniqueness.** In the normalized model, a unique constraint on `(recipient_id, field_id)` prevents duplicate fields. With JSONB arrays, uniqueness must be enforced by application logic or a custom trigger.

3. **JSONB queries are slower than column queries for large datasets.** While GIN indexes help, filtering on deeply nested JSONB paths is inherently slower than filtering on indexed relational columns. As the dataset grows, queries like "find all recipients who used government ID verification with a match score above 0.95" may become slow.

4. **Schema validation is application-side.** Without a schema enforced at the database level, invalid JSONB data can be written. A bug in the application could store `{"methd": "sms_otp"}` (typo) without the database catching it. JSON Schema validation in the application layer or CHECK constraints with `jsonb_typeof()` can mitigate this, but it adds code.

5. **ORM mapping complexity.** ORMs like Prisma, TypeORM, and ActiveRecord have varying levels of JSONB support. Complex JSONB queries often require raw SQL, reducing the benefits of using an ORM. Prisma's JSONB support, while improving, still lacks the expressiveness of raw PostgreSQL JSONB operators.

6. **Reporting on JSONB is harder.** Analytics queries that need to aggregate across JSONB fields (e.g., "what percentage of signatures used government ID verification by month?") require `jsonb_array_elements()` and path extraction, which is less intuitive and harder to optimize than straightforward column aggregation.

7. **Backup and restore granularity.** JSONB columns are opaque to most database management tools. You cannot selectively restore a single field within a JSONB column without restoring the entire row. Point-in-time data recovery at the sub-document level requires application-level versioning.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| Database | PostgreSQL 16+ with GIN indexes, pg_partman for audit table partitioning |
| JSONB validation | Application-level with Zod (TypeScript), Pydantic (Python), or JSON Schema |
| ORM | Prisma with raw queries for JSONB operations, or Drizzle ORM (better JSONB support) |
| Migrations | Prisma Migrate or golang-migrate; JSONB columns need no migration for new keys |
| Monitoring | pg_stat_user_tables to track JSONB column bloat; TOAST table monitoring |
| JSONB size limits | Application-enforced max sizes (e.g., fields array max 200 items, ceremony_data max 1MB) |
| Search | PostgreSQL full-text search for metadata; Elasticsearch for document content at scale |
| Caching | Redis for frequently accessed templates and organization settings |

---

## Migration and Scaling Considerations

### JSONB Column Sizing
- PostgreSQL stores JSONB in TOAST tables when it exceeds ~2KB. Monitor TOAST table sizes.
- Set application-level size limits: recipient.fields should not exceed 500KB (covers ~200 fields per recipient, which is generous).
- Use `pg_column_size()` to monitor average JSONB column sizes in production.

### When to Promote JSONB to Relational Columns
- If a JSONB key appears in >50% of WHERE clauses across your query patterns, promote it to a relational column.
- If you need foreign key constraints on a JSONB value, extract it to a relational table.
- If you need to sort by a JSONB value in a large result set (>100K rows), promote it to a relational column with a B-tree index.

### Horizontal Scaling Path
- Same as normalized model: PgBouncer, read replicas, Citus sharding on organization_id.
- JSONB columns are included in WAL replication and work with read replicas without special handling.
- JSONB data compresses well with PostgreSQL's built-in TOAST compression (pglz or lz4).

### Data Residency
- For EU data residency requirements, deploy separate PostgreSQL instances per region.
- The organization.data_residency column determines routing.
- JSONB columns containing PII (auth_verification, signing_context) must follow the same residency rules as relational columns.
