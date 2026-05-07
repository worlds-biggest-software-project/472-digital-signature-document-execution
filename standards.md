# Standards & API Reference

> Project: Digital Signature & Document Execution · Generated: 2026-05-07

## Industry Standards & Specifications

### ISO Standards

**ISO 32000-2:2020 — Document management: Portable Document Format (PDF 2.0)**
- URL: https://www.iso.org/standard/75839.html
- The core specification governing the PDF format, including how digital signatures are embedded in PDF documents (Chapter 12.8). Any platform producing signed PDFs must conform to this standard for long-term verifiability and interoperability.

**ISO/TS 32002:2022 — Extensions to Digital Signatures in ISO 32000-2**
- URL: https://www.iso.org/standard/45875.html
- Extends PDF 2.0 digital signature support with additional elliptic curve families (NIST P-curves, Brainpool, EdDSA Ed25519/Ed448). Required for modern cryptographic algorithm support in signed PDF documents.

**ISO 19005-3:2012 (PDF/A-3) — Long-term preservation of electronic documents**
- URL: https://www.iso.org/standard/57229.html
- Defines archival-grade PDF format for signed documents requiring long-term preservation (e.g. 10+ years). Used in regulated industries and government procurement where audit trail longevity is mandated.

**ISO/IEC 27001:2022 — Information Security Management Systems**
- URL: https://www.iso.org/standard/27001
- The primary certification standard for information security management. All major eSignature SaaS platforms hold ISO 27001 certification as a baseline compliance requirement for enterprise procurement.

---

### W3C & IETF Standards

**RFC 3161 — Internet X.509 PKI Time-Stamp Protocol (TSP)**
- URL: https://www.rfc-editor.org/rfc/rfc3161.html
- Defines the protocol for a Trusted Timestamping Authority (TSA) to cryptographically bind data to a specific moment in time. Essential for proving that a signature existed before a certificate revocation or expiry — a core component of advanced and qualified electronic signatures under eIDAS.

**RFC 5280 — PKIX Certificate and CRL Profile (X.509 v3)**
- URL: https://www.rfc-editor.org/rfc/rfc5280.html
- Defines the structure of X.509 v3 digital certificates and Certificate Revocation Lists (CRLs). The foundational PKI specification underlying all certificate-based digital signatures. Signatures backed by X.509 certificates with OCSP/CRL revocation checking satisfy the technical requirements for Advanced Electronic Signatures.

**RFC 6960 — X.509 Internet PKI Online Certificate Status Protocol (OCSP)**
- URL: https://www.rfc-editor.org/rfc/rfc6960.html
- Defines real-time certificate status checking, allowing a verifier to query whether a signing certificate was revoked at the moment of signing without downloading a full CRL. Required for long-term signature validation (LTV) embedded in PAdES signatures.

**RFC 6749 / RFC 6750 — OAuth 2.0 Authorization Framework**
- URL: https://www.rfc-editor.org/rfc/rfc6749.html
- The standard authentication and authorisation protocol used by all major eSignature APIs (DocuSign, Dropbox Sign, Adobe Sign) for delegated access by third-party applications. Required for embedded signing, user consent flows, and CRM integrations.

**RFC 7519 — JSON Web Tokens (JWT)**
- URL: https://www.rfc-editor.org/rfc/rfc7519.html
- JWT is used by eSignature APIs for bearer token authentication and webhook payload signing. Relevant for implementing secure API integrations and validating webhook event payloads.

**RFC 8017 — PKCS #1: RSA Cryptography Specifications**
- URL: https://www.rfc-editor.org/rfc/rfc8017.html
- Defines RSA signature scheme standards used in digital certificates and signing operations. Relevant for implementing the cryptographic layer of a digital signature service.

---

### ETSI Advanced Electronic Signature Standards

These ETSI standards define the four signature formats recognised under eIDAS for Advanced and Qualified Electronic Signatures. All are freely downloadable from https://www.etsi.org.

**ETSI EN 319 132 — XML Advanced Electronic Signatures (XAdES)**
- URL: https://www.etsi.org/deliver/etsi_en/319100_319199/31913201/
- Defines XAdES baseline profiles for XML documents. Used in web services, EDI, and government filings where structured data carries the signature.

**ETSI EN 319 122 — CMS Advanced Electronic Signatures (CAdES)**
- URL: https://www.etsi.org/deliver/etsi_en/319100_319199/31912201/
- Defines CAdES baseline profiles for detached or enveloped binary signatures. Versatile format applicable to any file type, not just PDFs or XML.

**ETSI EN 319 142 — PDF Advanced Electronic Signature Profiles (PAdES)**
- URL: https://www.etsi.org/deliver/etsi_en/319100_319199/31914201/
- Defines PAdES baseline profiles for PDF-embedded signatures. The dominant format for electronically signed contracts and documents. Ensures signatures remain verifiable for decades through embedded certificate chains and timestamps.

**ETSI EN 319 162 — Associated Signature Containers (ASiC)**
- URL: https://www.etsi.org/deliver/etsi_en/319100_319199/31916201/
- Defines container formats (.asics, .asice) for bundling documents with their detached signatures. Used in EU government and interoperability contexts.

**ETSI EN 319 401 — Trust Service Provider General Policy Requirements**
- URL: https://www.etsi.org/deliver/etsi_en/319400_319499/319401/03.01.01_60/en_319401v030101p.pdf
- General policy requirements for Trust Service Providers (TSPs) that issue qualified certificates and timestamps. Relevant for selecting or building a compliant timestamping and certificate authority infrastructure.

**ETSI EN 319 411-2 — Policy and Security Requirements for Qualified Certificates**
- URL: https://www.etsi.org/deliver/etsi_en/319400_319499/31941102/
- Defines requirements for Trust Service Providers issuing EU Qualified Certificates for Electronic Signatures (QCesig). Required for implementing Qualified Electronic Signature (QES) workflows under eIDAS.

---

### Data Model & API Specifications

**OpenAPI Specification 3.1 (OAS 3.1)**
- URL: https://spec.openapis.org/oas/v3.1.0
- The industry-standard machine-readable API description format. DocuSign, Adobe Sign, PandaDoc, Dropbox Sign, and BoldSign all publish OpenAPI/Swagger specifications for their REST APIs. Building a new platform's API against OAS 3.1 ensures SDK auto-generation, API explorer tooling, and ecosystem compatibility.

**JSON Schema (Draft 2020-12)**
- URL: https://json-schema.org/specification
- Used for validating API request and response payloads and for structuring webhook event payloads. All major eSignature APIs use JSON as their data interchange format.

**Webhook Event Delivery (CloudEvents 1.0)**
- URL: https://cloudevents.io/
- An emerging standard for structuring event data from webhooks. Relevant for designing a standardised event schema for document lifecycle notifications (sent, viewed, signed, declined, expired).

---

### Security & Authentication Standards

**SAML 2.0 — Security Assertion Markup Language**
- URL: https://docs.oasis-open.org/security/saml/v2.0/
- Enterprise SSO standard used by DocuSign, Adobe Sign, and OneSpan Sign for corporate identity provider integration (Okta, Azure AD, Ping Identity). Required for enterprise deployment tier.

**SCIM 2.0 (RFC 7642/7643/7644) — System for Cross-domain Identity Management**
- URL: https://www.rfc-editor.org/rfc/rfc7642.html
- Standard for automated user provisioning and deprovisioning between corporate identity directories and SaaS applications. Required for SOC 2 and ISO 27001 compliance in multi-user enterprise deployments.

**OpenID Connect 1.0 (OIDC)**
- URL: https://openid.net/specs/openid-connect-core-1_0.html
- Authentication layer on top of OAuth 2.0. Used by eSignature platforms for consumer-facing SSO (Google, Microsoft login). Complements SAML 2.0 for enterprise deployments.

**NIST SP 800-63-3 — Digital Identity Guidelines**
- URL: https://pages.nist.gov/800-63-3/
- US federal framework defining Identity Assurance Levels (IAL) and Authentication Assurance Levels (AAL) for digital identity verification. Relevant for designing the identity verification tier within a signing platform (email-only = IAL1; government ID + liveness check = IAL2).

**GDPR — EU General Data Protection Regulation**
- URL: https://gdpr.eu/
- Applies to personal data (names, IP addresses, email addresses) captured in audit trails and signer metadata. Signing platforms operating in or serving EU customers must implement data minimisation, right to erasure, and data processing agreements.

**HIPAA — Health Insurance Portability and Accountability Act**
- URL: https://www.hhs.gov/hipaa/
- Applies to US healthcare document workflows. Platforms targeting healthcare must offer Business Associate Agreements (BAA) and HIPAA-compliant storage and audit trail configurations (SOC 2 Type II is typically the minimum).

---

### Legal Frameworks for Electronic Signatures

**eIDAS Regulation (EU) 910/2014 — Electronic Identification, Authentication and Trust Services**
- URL: https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=uriserv:OJ.L_.2014.257.01.0073.01.ENG
- EU regulation establishing legal equivalence between electronic and handwritten signatures across all EU member states. Defines three tiers: Simple Electronic Signature (SES), Advanced Electronic Signature (AES), and Qualified Electronic Signature (QES). By December 2026, EU citizens will have access to government-issued digital identity wallets enabling QES via mobile.

**US ESIGN Act (2000) — Electronic Signatures in Global and National Commerce**
- URL: https://www.fdic.gov/regulations/compliance/manual/10/x-3.1.pdf
- Federal US law granting electronic signatures the same legal force as handwritten signatures for interstate and international commerce. Technology-neutral single-tier model.

**US UETA — Uniform Electronic Transactions Act**
- URL: https://www.uniformlaws.org/committees/community-home?CommunityKey=2c04b76c-2b7d-4399-977e-d5876ba7e034
- Adopted by 47 US states and territories. Establishes legal equivalence of electronic records and signatures for intrastate commercial transactions. Works in concert with the ESIGN Act.

---

## Similar Products — Developer Documentation & APIs

### DocuSign eSignature
- **Description:** The market leader in cloud-based eSignature with 1M+ customers. Provides a comprehensive REST API for document preparation, sending, status tracking, and template management.
- **API Documentation:** https://developers.docusign.com/docs/esign-rest-api/
- **OpenAPI Specifications:** https://github.com/docusign/OpenAPI-Specifications
- **SDKs/Libraries:** Java, .NET (C#), PHP, Python, Ruby, Node.js — https://developers.docusign.com/docs/esign-rest-api/sdks/
- **Developer Guide:** https://developers.docusign.com/docs/esign-rest-api/quickstart/
- **Standards:** REST/JSON, OpenAPI 3.0, webhook (Connect), OAuth 2.0 JWT + Auth Code flow
- **Authentication:** OAuth 2.0 (JWT Grant for server-to-server, Auth Code for user-interactive)

### Adobe Acrobat Sign
- **Description:** Adobe's enterprise eSignature platform with deep PDF standards compliance. Supports PAdES qualified signatures via EU trust service providers.
- **API Documentation:** https://opensource.adobe.com/acrobat-sign/developer_guide/index.html
- **OpenAPI SDK:** https://developer.adobe.com/acrobat-sign/docs/overview/sdks/openapi
- **SDKs/Libraries:** Java REST samples, JavaScript examples — https://opensource.adobe.com/acrobat-sign/sdks/rest.html
- **Developer Guide:** https://experienceleague.adobe.com/en/docs/acrobat-services-learn/tutorials/acrobatsign/signapi
- **Standards:** REST/JSON, OAuth 2.0, PAdES / PDF 2.0 digital signatures
- **Authentication:** OAuth 2.0 (integration key or OAuth access token)

### Dropbox Sign (formerly HelloSign)
- **Description:** Developer-first eSignature API with official SDKs in six languages, embedded signing components, and a free test mode sandbox.
- **API Documentation:** https://developers.hellosign.com/api
- **SDKs/Libraries:** Python, Ruby, PHP, Java, Node.js, C# — https://developers.hellosign.com/
- **Developer Guide:** https://developers.hellosign.com/api/quickstart/
- **Standards:** REST/JSON, OAuth 2.0, webhook event delivery
- **Authentication:** OAuth 2.0 or API Key

### PandaDoc
- **Description:** Document creation, CPQ, and eSignature platform with a REST API covering document generation, template management, and signing workflows.
- **API Documentation:** https://developers.pandadoc.com/reference/about
- **Developer Portal:** https://developers.pandadoc.com/
- **SDKs/Libraries:** Postman Collection, REST samples — https://www.postman.com/pandadoc-api/pandadoc-s-public-workspace/documentation/
- **Developer Guide:** https://developers.pandadoc.com/
- **Standards:** REST/JSON, webhook notifications, OAuth 2.0
- **Authentication:** API Key or OAuth 2.0

### BoldSign
- **Description:** Developer-oriented eSignature API from Syncfusion with unlimited envelope pricing, custom branding, and white-label embedding.
- **API Documentation:** https://developers.boldsign.com/ (Syncfusion developer portal)
- **SDKs/Libraries:** .NET, Java, Python, Node.js client libraries
- **Developer Guide:** https://boldsign.com/help/api/
- **Standards:** REST/JSON, OpenAPI, webhook event delivery
- **Authentication:** API Key and OAuth 2.0

### airSlate SignNow
- **Description:** eSignature and document workflow platform offering a REST API with 250 free signature invites trial. Notable for its ChatGPT native integration (March 2026).
- **API Documentation:** https://www.signnow.com/api
- **Developer Guide:** https://documenter.getpostman.com/view/signnow/
- **Standards:** REST/JSON, OAuth 2.0, webhook delivery
- **Authentication:** OAuth 2.0

### OneSpan Sign
- **Description:** Enterprise eSignature platform supporting on-premises deployment, biometric identity verification, and Qualified Electronic Signatures. Strong compliance posture for banking and government.
- **API Documentation:** https://community.onespan.com/documentation/onespan-sign/guides/developer-editions/developer
- **SDKs/Libraries:** Java, .NET, iOS SDK, Android SDK
- **Developer Guide:** https://community.onespan.com/
- **Standards:** REST/JSON, ETSI PAdES/CAdES/XAdES, SAML 2.0 SSO, OAuth 2.0
- **Authentication:** API Key, OAuth 2.0, SAML 2.0 (enterprise SSO)

### Juro
- **Description:** AI-native CLM platform combining contract drafting, negotiation, eSignature, and obligation tracking. Relevant for teams seeking a full contract lifecycle alternative to DocuSign.
- **API Documentation:** https://developers.juro.com/
- **Developer Guide:** https://juro.com/learn/clm-contract-lifecycle-management-software
- **Standards:** REST/JSON, OAuth 2.0, webhook events
- **Authentication:** OAuth 2.0 (SSO via Okta, Google, Microsoft)

### Zoho Sign
- **Description:** eSignature platform within the Zoho ecosystem supporting KBA identity verification, Aadhaar eSign for India, and REST API access.
- **API Documentation:** https://www.zoho.com/sign/api/
- **Developer Guide:** https://www.zoho.com/sign/help/api-guide.html
- **Standards:** REST/JSON, OAuth 2.0, webhook events
- **Authentication:** OAuth 2.0 (Zoho OAuth server)

---

## Notes

**Emerging: EU Digital Identity Wallet (EUDI Wallet)**
By December 2026, the eIDAS 2.0 regulation mandates that all EU member states provide citizens with a government-verified digital identity wallet. This will make Qualified Electronic Signatures (QES) as accessible as unlocking a phone, fundamentally lowering the barrier to legally binding signing in all 27 EU member states. New platforms should architect their identity verification layer to accept EUDI Wallet assertions as an identity signal.

**Evolving: Model Context Protocol (MCP) for AI Agent Integration**
Anthropic's Model Context Protocol (https://modelcontextprotocol.io/) provides a standardised way for AI agents to invoke external tools and APIs. airSlate SignNow's March 2026 ChatGPT integration demonstrates market appetite for natural language-driven eSignature workflows. Exposing an MCP-compliant server interface would allow any LLM agent (Claude, GPT-4, Gemini) to prepare, send, and track documents via natural language without custom integration work.

**CloudEvents for Standardised Webhook Payloads**
The CloudEvents 1.0 specification (https://cloudevents.io/) is gaining adoption as a vendor-neutral event envelope format. Adopting it for webhook payloads from the outset would improve interoperability with event-streaming platforms (Kafka, AWS EventBridge, Azure Event Grid) and reduce integration friction for enterprise customers.
