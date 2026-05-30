# Data Model Suggestion 1: Normalized Relational Database (PostgreSQL)

> Project: Digital Signature & Document Execution (Candidate #472)
> Model Type: Fully normalized relational schema on PostgreSQL 16+

---

## Design Philosophy

This model follows a traditional normalized relational approach where every entity has its own table, foreign keys enforce referential integrity, and data duplication is minimized through proper normalization (3NF). This is the most proven and widely understood pattern for transactional business applications. DocuSign, Adobe Sign, and most incumbents in the eSignature space built their initial architectures on relational foundations before layering on additional stores for scale.

For a digital signature platform, the relational model maps naturally to the domain: organizations contain users who create envelopes containing documents assigned to recipients who interact with fields and produce audit events. These hierarchical ownership chains and many-to-many relationships (e.g., a user can be a signer on envelopes across multiple organizations) are the bread and butter of relational databases.

---

## Complete Schema Definition

### Multi-Tenancy & Identity

```sql
-- =============================================================================
-- ORGANIZATIONS & MULTI-TENANCY
-- =============================================================================

CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    billing_email   VARCHAR(320),
    plan_tier       VARCHAR(50) NOT NULL DEFAULT 'free',
    -- Branding
    logo_url        TEXT,
    brand_color     VARCHAR(7),           -- hex color for white-label
    custom_domain   VARCHAR(253),         -- e.g. sign.acme.com
    -- Compliance
    data_residency  VARCHAR(10) NOT NULL DEFAULT 'us',  -- us, eu, ap
    hipaa_enabled   BOOLEAN NOT NULL DEFAULT FALSE,
    -- Lifecycle
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at      TIMESTAMPTZ           -- soft delete
);

CREATE INDEX idx_organizations_slug ON organizations (slug);
CREATE INDEX idx_organizations_custom_domain ON organizations (custom_domain) WHERE custom_domain IS NOT NULL;

-- =============================================================================
-- USERS & AUTHENTICATION
-- =============================================================================

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(320) NOT NULL,
    email_verified  BOOLEAN NOT NULL DEFAULT FALSE,
    full_name       VARCHAR(255) NOT NULL,
    phone           VARCHAR(20),
    avatar_url      TEXT,
    password_hash   TEXT,                  -- NULL for SSO-only users
    mfa_secret      TEXT,                  -- TOTP secret, encrypted at rest
    mfa_enabled     BOOLEAN NOT NULL DEFAULT FALSE,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at      TIMESTAMPTZ
);

CREATE UNIQUE INDEX idx_users_email ON users (email) WHERE deleted_at IS NULL;

-- =============================================================================
-- ORGANIZATION MEMBERSHIP & RBAC
-- =============================================================================

CREATE TABLE organization_memberships (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    role            VARCHAR(50) NOT NULL DEFAULT 'member',
        -- Values: owner, admin, manager, member, viewer, api_service_account
    status          VARCHAR(20) NOT NULL DEFAULT 'active',
        -- Values: active, suspended, invited
    invited_by      UUID REFERENCES users(id),
    invited_at      TIMESTAMPTZ,
    joined_at       TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, user_id)
);

CREATE INDEX idx_org_memberships_org ON organization_memberships (organization_id);
CREATE INDEX idx_org_memberships_user ON organization_memberships (user_id);

-- =============================================================================
-- TEAMS (optional grouping within an organization)
-- =============================================================================

CREATE TABLE teams (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE team_memberships (
    team_id         UUID NOT NULL REFERENCES teams(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id),
    role            VARCHAR(50) NOT NULL DEFAULT 'member',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (team_id, user_id)
);

-- =============================================================================
-- API KEYS & OAUTH CLIENTS
-- =============================================================================

CREATE TABLE api_keys (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(255) NOT NULL,
    key_hash        TEXT NOT NULL,         -- SHA-256 of the API key; raw key never stored
    key_prefix      VARCHAR(8) NOT NULL,   -- first 8 chars for identification
    scopes          TEXT[] NOT NULL DEFAULT '{}',
    environment     VARCHAR(10) NOT NULL DEFAULT 'test',  -- test, live
    last_used_at    TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    revoked_at      TIMESTAMPTZ
);

CREATE INDEX idx_api_keys_org ON api_keys (organization_id);
CREATE INDEX idx_api_keys_prefix ON api_keys (key_prefix);
```

### Templates & Document Preparation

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
        -- Values: draft, active, archived
    category        VARCHAR(100),         -- e.g. 'NDA', 'Employment', 'Sales'
    -- Signing workflow defaults
    signing_order   VARCHAR(20) NOT NULL DEFAULT 'sequential',
        -- Values: sequential, parallel, mixed
    expiration_days INTEGER DEFAULT 30,
    reminder_days   INTEGER DEFAULT 3,
    -- Metadata
    version         INTEGER NOT NULL DEFAULT 1,
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at      TIMESTAMPTZ
);

CREATE INDEX idx_templates_org ON templates (organization_id);
CREATE INDEX idx_templates_org_status ON templates (organization_id, status) WHERE deleted_at IS NULL;

-- =============================================================================
-- TEMPLATE DOCUMENTS (files attached to a template)
-- =============================================================================

CREATE TABLE template_documents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    template_id     UUID NOT NULL REFERENCES templates(id) ON DELETE CASCADE,
    file_name       VARCHAR(255) NOT NULL,
    file_type       VARCHAR(50) NOT NULL,  -- application/pdf, image/png, etc.
    file_size_bytes BIGINT NOT NULL,
    storage_key     TEXT NOT NULL,          -- S3/GCS object key
    storage_bucket  VARCHAR(255) NOT NULL,
    page_count      INTEGER,
    display_order   INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_template_docs_template ON template_documents (template_id);

-- =============================================================================
-- TEMPLATE ROLES (placeholder recipients in a template)
-- =============================================================================

CREATE TABLE template_roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    template_id     UUID NOT NULL REFERENCES templates(id) ON DELETE CASCADE,
    role_name       VARCHAR(100) NOT NULL,  -- e.g. 'Buyer', 'Seller', 'Witness'
    role_type       VARCHAR(50) NOT NULL DEFAULT 'signer',
        -- Values: signer, approver, cc, in_person_signer, notary
    signing_order   INTEGER,               -- NULL = parallel
    auth_method     VARCHAR(50) NOT NULL DEFAULT 'email',
        -- Values: email, sms_otp, kba, id_verification, certificate
    display_order   INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_template_roles_template ON template_roles (template_id);

-- =============================================================================
-- TEMPLATE FIELDS (signature, initials, date, text fields placed on templates)
-- =============================================================================

CREATE TABLE template_fields (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    template_id     UUID NOT NULL REFERENCES templates(id) ON DELETE CASCADE,
    document_id     UUID NOT NULL REFERENCES template_documents(id) ON DELETE CASCADE,
    role_id         UUID NOT NULL REFERENCES template_roles(id) ON DELETE CASCADE,
    field_type      VARCHAR(50) NOT NULL,
        -- Values: signature, initials, date_signed, text, checkbox,
        --         dropdown, radio, attachment, payment, stamp
    label           VARCHAR(255),
    placeholder     VARCHAR(500),
    is_required     BOOLEAN NOT NULL DEFAULT TRUE,
    -- Position on document page
    page_number     INTEGER NOT NULL,
    x_position      DECIMAL(10,4) NOT NULL,  -- percentage from left
    y_position      DECIMAL(10,4) NOT NULL,  -- percentage from top
    width           DECIMAL(10,4) NOT NULL,
    height          DECIMAL(10,4) NOT NULL,
    -- Validation rules
    validation_rule VARCHAR(100),           -- regex or built-in rule name
    default_value   TEXT,
    dropdown_options TEXT[],                -- for dropdown fields
    -- AI placement metadata
    ai_placed       BOOLEAN NOT NULL DEFAULT FALSE,
    ai_confidence   DECIMAL(5,4),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_template_fields_template ON template_fields (template_id);
CREATE INDEX idx_template_fields_document ON template_fields (document_id);
CREATE INDEX idx_template_fields_role ON template_fields (role_id);
```

### Envelopes & Signing Workflow

```sql
-- =============================================================================
-- ENVELOPES (the core signing transaction)
-- =============================================================================

CREATE TABLE envelopes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    template_id     UUID REFERENCES templates(id),    -- NULL if created ad-hoc
    -- Metadata
    subject         VARCHAR(500) NOT NULL,
    message         TEXT,                              -- message to recipients
    status          VARCHAR(30) NOT NULL DEFAULT 'draft',
        -- Values: draft, sent, delivered, partially_signed, completed,
        --         declined, voided, expired, correcting
    -- Workflow configuration
    signing_order   VARCHAR(20) NOT NULL DEFAULT 'sequential',
    -- Expiration
    expires_at      TIMESTAMPTZ,
    -- Reminders
    reminder_enabled   BOOLEAN NOT NULL DEFAULT TRUE,
    reminder_interval_days INTEGER DEFAULT 3,
    next_reminder_at   TIMESTAMPTZ,
    -- Completion data
    completed_at    TIMESTAMPTZ,
    voided_at       TIMESTAMPTZ,
    voided_reason   TEXT,
    declined_at     TIMESTAMPTZ,
    declined_by     UUID,
    declined_reason TEXT,
    -- Compliance
    jurisdiction    VARCHAR(10),           -- us, eu, uk, in, etc.
    signature_level VARCHAR(10) NOT NULL DEFAULT 'ses',
        -- Values: ses (Simple), aes (Advanced), qes (Qualified)
    -- Creator
    created_by      UUID NOT NULL REFERENCES users(id),
    sent_by         UUID REFERENCES users(id),
    sent_at         TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at      TIMESTAMPTZ
);

CREATE INDEX idx_envelopes_org ON envelopes (organization_id);
CREATE INDEX idx_envelopes_org_status ON envelopes (organization_id, status) WHERE deleted_at IS NULL;
CREATE INDEX idx_envelopes_created_by ON envelopes (created_by);
CREATE INDEX idx_envelopes_status ON envelopes (status) WHERE deleted_at IS NULL;
CREATE INDEX idx_envelopes_expires_at ON envelopes (expires_at) WHERE status IN ('sent', 'delivered', 'partially_signed');

-- =============================================================================
-- ENVELOPE DOCUMENTS (actual document files in an envelope)
-- =============================================================================

CREATE TABLE envelope_documents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    envelope_id     UUID NOT NULL REFERENCES envelopes(id) ON DELETE CASCADE,
    template_document_id UUID REFERENCES template_documents(id),
    file_name       VARCHAR(255) NOT NULL,
    file_type       VARCHAR(50) NOT NULL,
    file_size_bytes BIGINT NOT NULL,
    -- Original (unsigned) document
    original_storage_key    TEXT NOT NULL,
    original_storage_bucket VARCHAR(255) NOT NULL,
    original_hash_sha256    VARCHAR(64) NOT NULL,
    -- Signed (final) document
    signed_storage_key      TEXT,
    signed_storage_bucket   VARCHAR(255),
    signed_hash_sha256      VARCHAR(64),
    -- Document metadata
    page_count      INTEGER,
    display_order   INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_envelope_docs_envelope ON envelope_documents (envelope_id);

-- =============================================================================
-- RECIPIENTS (people who must act on an envelope)
-- =============================================================================

CREATE TABLE recipients (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    envelope_id     UUID NOT NULL REFERENCES envelopes(id) ON DELETE CASCADE,
    template_role_id UUID REFERENCES template_roles(id),
    -- Recipient identity
    email           VARCHAR(320) NOT NULL,
    full_name       VARCHAR(255) NOT NULL,
    phone           VARCHAR(20),
    user_id         UUID REFERENCES users(id),  -- linked if recipient is a platform user
    -- Role & ordering
    role_name       VARCHAR(100),              -- 'Buyer', 'Seller', etc.
    recipient_type  VARCHAR(50) NOT NULL DEFAULT 'signer',
        -- Values: signer, approver, cc, in_person_signer, notary, editor, witness
    signing_order   INTEGER,                   -- NULL = parallel
    -- Status tracking
    status          VARCHAR(30) NOT NULL DEFAULT 'pending',
        -- Values: pending, sent, delivered, viewed, signed, approved,
        --         declined, auto_responded, completed
    -- Authentication
    auth_method     VARCHAR(50) NOT NULL DEFAULT 'email',
        -- Values: email, sms_otp, kba, id_verification, certificate, eudi_wallet
    auth_verified   BOOLEAN NOT NULL DEFAULT FALSE,
    auth_verified_at TIMESTAMPTZ,
    -- Access
    access_token_hash VARCHAR(64),            -- SHA-256 of unique signing link token
    access_expires_at TIMESTAMPTZ,
    -- Signing timestamps
    sent_at         TIMESTAMPTZ,
    delivered_at    TIMESTAMPTZ,
    viewed_at       TIMESTAMPTZ,
    signed_at       TIMESTAMPTZ,
    declined_at     TIMESTAMPTZ,
    declined_reason TEXT,
    -- Client metadata captured at signing
    signing_ip      INET,
    signing_user_agent TEXT,
    signing_device_fingerprint VARCHAR(64),
    signing_geolocation POINT,
    -- Delegation
    delegated_to_id UUID REFERENCES recipients(id),
    delegated_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_recipients_envelope ON recipients (envelope_id);
CREATE INDEX idx_recipients_email ON recipients (email);
CREATE INDEX idx_recipients_user ON recipients (user_id) WHERE user_id IS NOT NULL;
CREATE INDEX idx_recipients_status ON recipients (status);
CREATE INDEX idx_recipients_access_token ON recipients (access_token_hash) WHERE access_token_hash IS NOT NULL;

-- =============================================================================
-- RECIPIENT FIELDS (field instances assigned to a specific recipient)
-- =============================================================================

CREATE TABLE recipient_fields (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    recipient_id    UUID NOT NULL REFERENCES recipients(id) ON DELETE CASCADE,
    envelope_id     UUID NOT NULL REFERENCES envelopes(id),
    document_id     UUID NOT NULL REFERENCES envelope_documents(id),
    template_field_id UUID REFERENCES template_fields(id),
    -- Field definition
    field_type      VARCHAR(50) NOT NULL,
    label           VARCHAR(255),
    placeholder     VARCHAR(500),
    is_required     BOOLEAN NOT NULL DEFAULT TRUE,
    -- Position
    page_number     INTEGER NOT NULL,
    x_position      DECIMAL(10,4) NOT NULL,
    y_position      DECIMAL(10,4) NOT NULL,
    width           DECIMAL(10,4) NOT NULL,
    height          DECIMAL(10,4) NOT NULL,
    -- Value (filled by signer)
    value           TEXT,
    filled_at       TIMESTAMPTZ,
    -- Validation
    validation_rule VARCHAR(100),
    dropdown_options TEXT[],
    -- AI placement
    ai_placed       BOOLEAN NOT NULL DEFAULT FALSE,
    ai_confidence   DECIMAL(5,4),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_recipient_fields_recipient ON recipient_fields (recipient_id);
CREATE INDEX idx_recipient_fields_envelope ON recipient_fields (envelope_id);
CREATE INDEX idx_recipient_fields_document ON recipient_fields (document_id);
```

### Signatures & Cryptographic Records

```sql
-- =============================================================================
-- SIGNATURES (cryptographic signature records)
-- =============================================================================

CREATE TABLE signatures (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    recipient_id    UUID NOT NULL REFERENCES recipients(id),
    envelope_id     UUID NOT NULL REFERENCES envelopes(id),
    document_id     UUID NOT NULL REFERENCES envelope_documents(id),
    field_id        UUID NOT NULL REFERENCES recipient_fields(id),
    -- Signature data
    signature_type  VARCHAR(20) NOT NULL,
        -- Values: drawn, typed, uploaded, certificate, stamp
    signature_image_key TEXT,              -- S3 key for rendered signature image
    typed_name      VARCHAR(255),          -- for typed signatures
    font_family     VARCHAR(100),          -- font used for typed signature
    -- Cryptographic evidence
    document_hash_at_signing VARCHAR(64) NOT NULL,  -- SHA-256 of document at moment of signing
    signature_hash  VARCHAR(64) NOT NULL,            -- hash of the signature data itself
    -- PKI (for Advanced/Qualified signatures)
    certificate_serial     VARCHAR(100),
    certificate_issuer     TEXT,
    certificate_subject    TEXT,
    certificate_not_before TIMESTAMPTZ,
    certificate_not_after  TIMESTAMPTZ,
    certificate_chain_pem  TEXT,           -- full PEM-encoded chain
    -- Timestamp authority
    tsa_url         TEXT,
    tsa_token       BYTEA,                -- RFC 3161 timestamp token
    tsa_timestamp   TIMESTAMPTZ,
    -- Signing context
    signed_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    signing_ip      INET NOT NULL,
    user_agent      TEXT,
    device_fingerprint VARCHAR(64),
    geolocation     POINT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_signatures_recipient ON signatures (recipient_id);
CREATE INDEX idx_signatures_envelope ON signatures (envelope_id);
CREATE INDEX idx_signatures_document ON signatures (document_id);

-- =============================================================================
-- IDENTITY VERIFICATION RECORDS
-- =============================================================================

CREATE TABLE identity_verifications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    recipient_id    UUID NOT NULL REFERENCES recipients(id),
    envelope_id     UUID NOT NULL REFERENCES envelopes(id),
    -- Verification method
    method          VARCHAR(50) NOT NULL,
        -- Values: email_link, sms_otp, kba_questions, government_id,
        --         liveness_check, certificate, eudi_wallet
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
        -- Values: pending, passed, failed, expired
    -- Method-specific data
    -- SMS OTP
    otp_hash        VARCHAR(64),          -- hashed OTP value
    otp_sent_at     TIMESTAMPTZ,
    otp_expires_at  TIMESTAMPTZ,
    otp_attempts    INTEGER DEFAULT 0,
    -- KBA
    kba_provider    VARCHAR(50),          -- e.g. 'idology', 'lexisnexis'
    kba_session_id  VARCHAR(255),
    kba_score       INTEGER,
    -- Government ID
    id_provider     VARCHAR(50),          -- e.g. 'onfido', 'jumio', 'veriff'
    id_document_type VARCHAR(50),         -- passport, drivers_license, national_id
    id_document_country VARCHAR(3),       -- ISO 3166-1 alpha-3
    id_verification_reference VARCHAR(255),
    id_match_score  DECIMAL(5,4),
    -- Liveness
    liveness_score  DECIMAL(5,4),
    liveness_provider VARCHAR(50),
    -- Results
    verified_at     TIMESTAMPTZ,
    failed_at       TIMESTAMPTZ,
    failure_reason  TEXT,
    -- Evidence
    verification_ip INET,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_id_verifications_recipient ON identity_verifications (recipient_id);
CREATE INDEX idx_id_verifications_envelope ON identity_verifications (envelope_id);
```

### Audit Trail

```sql
-- =============================================================================
-- AUDIT EVENTS (immutable, append-only)
-- =============================================================================

CREATE TABLE audit_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    -- Context
    organization_id UUID NOT NULL REFERENCES organizations(id),
    envelope_id     UUID NOT NULL REFERENCES envelopes(id),
    document_id     UUID REFERENCES envelope_documents(id),
    recipient_id    UUID REFERENCES recipients(id),
    actor_id        UUID REFERENCES users(id),        -- NULL for system events
    -- Event details
    event_type      VARCHAR(100) NOT NULL,
        -- Values: envelope.created, envelope.sent, envelope.viewed,
        --         envelope.completed, envelope.voided, envelope.expired,
        --         envelope.declined, envelope.corrected,
        --         recipient.sent, recipient.delivered, recipient.viewed,
        --         recipient.signed, recipient.declined, recipient.delegated,
        --         recipient.auth_passed, recipient.auth_failed,
        --         field.filled, field.cleared,
        --         document.uploaded, document.downloaded, document.viewed,
        --         signature.applied, signature.revoked,
        --         payment.initiated, payment.completed, payment.failed,
        --         reminder.sent, comment.added
    event_category  VARCHAR(50) NOT NULL,
        -- Values: envelope, recipient, document, signature, payment,
        --         authentication, system
    description     TEXT NOT NULL,
    -- Evidence
    ip_address      INET,
    user_agent      TEXT,
    device_fingerprint VARCHAR(64),
    geolocation     POINT,
    -- Integrity
    document_hash   VARCHAR(64),           -- hash of document at this point
    previous_event_hash VARCHAR(64),       -- hash chain for tamper evidence
    event_hash      VARCHAR(64) NOT NULL,  -- SHA-256 of this event's content
    -- Timestamps
    occurred_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Audit events are append-only; enforce with a trigger that prevents UPDATE/DELETE
-- Partitioned by month for performance
CREATE INDEX idx_audit_events_envelope ON audit_events (envelope_id);
CREATE INDEX idx_audit_events_org ON audit_events (organization_id);
CREATE INDEX idx_audit_events_type ON audit_events (event_type);
CREATE INDEX idx_audit_events_occurred ON audit_events (occurred_at);
CREATE INDEX idx_audit_events_recipient ON audit_events (recipient_id) WHERE recipient_id IS NOT NULL;

-- =============================================================================
-- CERTIFICATE OF COMPLETION
-- =============================================================================

CREATE TABLE certificates_of_completion (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    envelope_id     UUID NOT NULL REFERENCES envelopes(id) UNIQUE,
    -- Content
    certificate_data TEXT NOT NULL,         -- JSON summary of signing ceremony
    -- Cryptographic seal
    certificate_hash VARCHAR(64) NOT NULL,  -- SHA-256 of certificate_data
    sealed_hash     VARCHAR(128) NOT NULL,  -- HMAC or digital signature of the hash
    signing_key_id  VARCHAR(100) NOT NULL,  -- key identifier used for sealing
    -- Storage
    pdf_storage_key TEXT NOT NULL,          -- rendered PDF certificate
    pdf_storage_bucket VARCHAR(255) NOT NULL,
    -- Timestamps
    generated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Integrations, Payments & Webhooks

```sql
-- =============================================================================
-- WEBHOOK ENDPOINTS
-- =============================================================================

CREATE TABLE webhook_endpoints (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    url             TEXT NOT NULL,
    description     VARCHAR(255),
    secret_hash     VARCHAR(64) NOT NULL,  -- for HMAC signing payloads
    events          TEXT[] NOT NULL,        -- which event types to deliver
    status          VARCHAR(20) NOT NULL DEFAULT 'active',
        -- Values: active, paused, disabled
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE webhook_deliveries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    endpoint_id     UUID NOT NULL REFERENCES webhook_endpoints(id),
    audit_event_id  UUID NOT NULL REFERENCES audit_events(id),
    -- Delivery status
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
        -- Values: pending, delivered, failed, retrying
    attempt_count   INTEGER NOT NULL DEFAULT 0,
    max_attempts    INTEGER NOT NULL DEFAULT 5,
    -- Response data
    response_status INTEGER,
    response_body   TEXT,
    response_time_ms INTEGER,
    -- Scheduling
    next_attempt_at TIMESTAMPTZ,
    last_attempt_at TIMESTAMPTZ,
    delivered_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_webhook_deliveries_endpoint ON webhook_deliveries (endpoint_id);
CREATE INDEX idx_webhook_deliveries_status ON webhook_deliveries (status) WHERE status IN ('pending', 'retrying');
CREATE INDEX idx_webhook_deliveries_next ON webhook_deliveries (next_attempt_at) WHERE status IN ('pending', 'retrying');

-- =============================================================================
-- PAYMENTS (Stripe integration at point of signature)
-- =============================================================================

CREATE TABLE payments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    envelope_id     UUID NOT NULL REFERENCES envelopes(id),
    recipient_id    UUID NOT NULL REFERENCES recipients(id),
    -- Amount
    amount_cents    BIGINT NOT NULL,
    currency        VARCHAR(3) NOT NULL DEFAULT 'USD',
    description     TEXT,
    -- Stripe
    stripe_payment_intent_id VARCHAR(255),
    stripe_charge_id         VARCHAR(255),
    stripe_customer_id       VARCHAR(255),
    -- Status
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
        -- Values: pending, processing, succeeded, failed, refunded
    paid_at         TIMESTAMPTZ,
    failed_at       TIMESTAMPTZ,
    failure_reason  TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_payments_envelope ON payments (envelope_id);

-- =============================================================================
-- CRM INTEGRATIONS
-- =============================================================================

CREATE TABLE integration_connections (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    provider        VARCHAR(50) NOT NULL,
        -- Values: salesforce, hubspot, dynamics365, google_drive, dropbox,
        --         s3, azure_blob, slack, zapier
    status          VARCHAR(20) NOT NULL DEFAULT 'connected',
    -- OAuth tokens (encrypted at rest)
    access_token_encrypted  BYTEA,
    refresh_token_encrypted BYTEA,
    token_expires_at        TIMESTAMPTZ,
    -- Config
    config_data     TEXT,                  -- provider-specific JSON config
    -- Lifecycle
    connected_by    UUID NOT NULL REFERENCES users(id),
    connected_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    disconnected_at TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, provider)
);

-- =============================================================================
-- SSO CONFIGURATIONS (SAML 2.0 / OIDC)
-- =============================================================================

CREATE TABLE sso_configurations (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id) UNIQUE,
    protocol            VARCHAR(10) NOT NULL,  -- saml, oidc
    -- SAML
    saml_entity_id      TEXT,
    saml_sso_url        TEXT,
    saml_slo_url        TEXT,
    saml_certificate    TEXT,
    -- OIDC
    oidc_issuer         TEXT,
    oidc_client_id      TEXT,
    oidc_client_secret_encrypted BYTEA,
    -- Config
    enforce_sso         BOOLEAN NOT NULL DEFAULT FALSE,
    auto_provision      BOOLEAN NOT NULL DEFAULT FALSE,
    default_role        VARCHAR(50) NOT NULL DEFAULT 'member',
    -- Lifecycle
    enabled             BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================================================
-- BULK SEND JOBS
-- =============================================================================

CREATE TABLE bulk_send_jobs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    template_id     UUID NOT NULL REFERENCES templates(id),
    name            VARCHAR(255) NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
        -- Values: pending, processing, completed, failed, cancelled
    total_count     INTEGER NOT NULL DEFAULT 0,
    sent_count      INTEGER NOT NULL DEFAULT 0,
    failed_count    INTEGER NOT NULL DEFAULT 0,
    csv_storage_key TEXT NOT NULL,
    created_by      UUID NOT NULL REFERENCES users(id),
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE bulk_send_items (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    job_id          UUID NOT NULL REFERENCES bulk_send_jobs(id) ON DELETE CASCADE,
    envelope_id     UUID REFERENCES envelopes(id),
    row_number      INTEGER NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
    error_message   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_bulk_send_items_job ON bulk_send_items (job_id);
```

### Document Storage & Archival

```sql
-- =============================================================================
-- DOCUMENT STORAGE POLICIES (per-org archival rules)
-- =============================================================================

CREATE TABLE storage_policies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) UNIQUE,
    retention_days  INTEGER NOT NULL DEFAULT 2555,  -- ~7 years default
    archive_after_days INTEGER DEFAULT 365,
    archive_storage_class VARCHAR(50) DEFAULT 'GLACIER',
    encryption_type VARCHAR(50) NOT NULL DEFAULT 'aes_256_gcm',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================================================
-- COMMENTS & ANNOTATIONS
-- =============================================================================

CREATE TABLE envelope_comments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    envelope_id     UUID NOT NULL REFERENCES envelopes(id),
    document_id     UUID REFERENCES envelope_documents(id),
    author_id       UUID REFERENCES users(id),
    author_email    VARCHAR(320) NOT NULL,
    author_name     VARCHAR(255) NOT NULL,
    content         TEXT NOT NULL,
    page_number     INTEGER,
    x_position      DECIMAL(10,4),
    y_position      DECIMAL(10,4),
    parent_id       UUID REFERENCES envelope_comments(id),  -- threaded replies
    resolved        BOOLEAN NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at      TIMESTAMPTZ
);

CREATE INDEX idx_comments_envelope ON envelope_comments (envelope_id);
```

### Partitioning Strategy for Audit Events

```sql
-- =============================================================================
-- TABLE PARTITIONING (audit_events by month)
-- =============================================================================

-- In production, audit_events should be range-partitioned by occurred_at:
-- CREATE TABLE audit_events (...) PARTITION BY RANGE (occurred_at);
-- CREATE TABLE audit_events_2026_01 PARTITION OF audit_events
--     FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
-- CREATE TABLE audit_events_2026_02 PARTITION OF audit_events
--     FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
-- ... (auto-created by pg_partman or custom cron)
```

---

## Entity Relationship Summary

```
Organization ─1:N─> Users (via membership)
Organization ─1:N─> Templates
Organization ─1:N─> Envelopes
Organization ─1:N─> API Keys
Organization ─1:N─> Webhook Endpoints
Organization ─1:1─> SSO Configuration
Organization ─1:N─> Integration Connections

Template ─1:N─> Template Documents
Template ─1:N─> Template Roles
Template ─1:N─> Template Fields

Envelope ─1:N─> Envelope Documents
Envelope ─1:N─> Recipients
Envelope ─1:N─> Audit Events
Envelope ─1:N─> Payments
Envelope ─1:1─> Certificate of Completion

Recipient ─1:N─> Recipient Fields
Recipient ─1:N─> Signatures
Recipient ─1:N─> Identity Verifications

Envelope Document ─1:N─> Recipient Fields
Envelope Document ─1:N─> Signatures
```

---

## Pros and Cons

### Pros

1. **Battle-tested pattern.** Relational databases with normalized schemas are the most widely deployed architecture in enterprise SaaS. Every ORM, migration tool, backup system, and monitoring solution supports PostgreSQL natively. Hiring is straightforward.

2. **Strong data integrity.** Foreign keys, unique constraints, check constraints, and transactions ensure that the complex relationships between envelopes, recipients, documents, and signatures remain consistent. You cannot orphan a signature record or create a recipient without an envelope.

3. **ACID compliance for signing ceremonies.** The signing act — updating recipient status, creating the signature record, inserting audit events, and transitioning the envelope state — can be wrapped in a single transaction. This is critical for a legally binding platform where partial state is unacceptable.

4. **Mature tooling for compliance.** Row-level security (RLS) in PostgreSQL directly supports multi-tenant data isolation without application-level filtering. Audit table partitioning handles regulatory retention requirements. pg_crypto handles hashing. Full-text search covers document discovery.

5. **Straightforward reporting.** SQL queries across normalized tables produce compliance reports, signing volume analytics, and SLA tracking without needing a separate analytics data store for most use cases.

6. **Proven scale path.** PostgreSQL with read replicas, connection pooling (PgBouncer), and table partitioning handles millions of envelopes. DocuSign processed 1 billion+ users on a relational foundation before augmenting with additional stores.

### Cons

1. **Schema rigidity.** Adding new field types, authentication methods, or integration-specific metadata requires ALTER TABLE migrations. In a rapidly evolving product where field types and auth methods may change quarterly, this creates deployment friction.

2. **Audit table growth.** The audit_events table grows without bound (thousands of events per envelope). Even with partitioning, queries spanning long time ranges become expensive. The append-only nature means no pruning is possible for legal compliance.

3. **Complex joins for common queries.** Fetching a complete envelope view (envelope + documents + recipients + fields + signatures + recent audit events) requires joining 6+ tables. While PostgreSQL handles this well with proper indexing, the query complexity grows as the schema grows.

4. **Identity verification flexibility.** Different auth methods (SMS OTP, KBA, government ID, EUDI wallet) have very different data shapes. The identity_verifications table uses a wide-table pattern with nullable columns, which is wasteful. A JSONB column or separate tables per method would be more space-efficient.

5. **No native event replay.** Unlike an event-sourced model, you cannot reconstruct past states of an envelope by replaying events. The current-state tables are updated in place. If a bug corrupts state, recovery requires restoring from backups rather than replaying an event log.

6. **Horizontal scaling limits.** While PostgreSQL scales vertically very well and supports read replicas, true horizontal write scaling requires sharding, which adds significant complexity. For a platform targeting millions of concurrent signing ceremonies, this becomes a bottleneck earlier than with distributed event stores.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| Database | PostgreSQL 16+ with pgcrypto, pg_partman extensions |
| Connection pooling | PgBouncer or Supavisor |
| Migrations | golang-migrate, Flyway, or Prisma Migrate |
| ORM | Prisma (TypeScript), SQLAlchemy (Python), or JOOQ (Java) |
| Encryption at rest | AWS RDS encryption or self-managed LUKS |
| Backup | pg_basebackup + WAL archiving to S3, PITR |
| Monitoring | pg_stat_statements, PgHero, Datadog PostgreSQL integration |
| Multi-tenant isolation | Row-Level Security (RLS) policies on organization_id |
| Full-text search | PostgreSQL tsvector/tsquery for document metadata; consider Elasticsearch for document content search at scale |

---

## Migration and Scaling Considerations

### Initial Deployment (0-10K envelopes/month)
- Single PostgreSQL instance with daily pg_dump backups
- All tables in a single database
- Connection pooling via PgBouncer with ~50 connections

### Growth Phase (10K-500K envelopes/month)
- Read replicas for reporting and API read endpoints
- Partition audit_events table by month using pg_partman
- Add materialized views for dashboard aggregations (signing velocity, completion rates)
- Move to RDS Multi-AZ or equivalent for high availability
- Implement connection pooling with 200+ pool size

### Scale Phase (500K+ envelopes/month)
- Consider Citus extension for horizontal sharding on organization_id
- Move document content search to Elasticsearch/OpenSearch
- Archive completed envelope data to cold storage after retention period
- Implement async processing for webhook deliveries and bulk send via message queue (SQS/RabbitMQ)
- Add Redis caching layer for frequently accessed templates and organization settings
- Consider separating the audit_events table into its own database for independent scaling

### Data Migration Path
- Use blue-green deployments for zero-downtime schema migrations
- Large table alterations (adding columns, changing types) should use pg_repack or online DDL tools
- For the eventual move to a different architecture (event-sourced, sharded), the normalized schema provides clean extraction points — each table maps to a bounded context
