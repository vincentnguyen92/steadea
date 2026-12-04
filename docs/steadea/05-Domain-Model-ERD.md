---
title: "Domain Model & Logical ERD"
project: Steadea
version: "0.1"
status: DESIGN
source: "Spec v2.0 — 2026-11-26 + system analysis"
---

# Domain Model & Logical ERD

Nguồn SPEC §4, §9b, §10. DESIGN: hybrid relational + JSONB; relational cho định danh, vòng đời và quan hệ; JSON có schema cho draft/revision/snapshot và payload module. Chưa phải physical ERD.

```mermaid
erDiagram
    CUSTOMER ||--o{ SERVICE_CASE : requests
    BUSINESS_ENTITY ||--o{ SERVICE_CASE : concerns
    BUSINESS_ENTITY ||--o{ COMPANY_SNAPSHOT : history
    SERVICE_CASE ||--o{ CASE_REVISION : freezes
    SERVICE_CASE ||--o{ FILING : contains
    FILING ||--o{ FILING_REVISION : versions
    CASE_REVISION ||--o{ FILING_REVISION : source
    FILING_REVISION ||--o{ CHANGE_REQUEST : applies
    COMPANY_SNAPSHOT o|--o{ FILING_REVISION : base
    FILING_REVISION ||--o{ DOCUMENT_SET : renders
    DOCUMENT_SET ||--o{ DOCUMENT : contains
    DOCUMENT_SET ||--o{ APPROVAL : decisions
    TEMPLATE_VERSION ||--o{ DOCUMENT : source
    FILING_REVISION ||--o{ PORTAL_RUN : verifies
    FILING ||--o{ SUBMISSION_ATTEMPT : attempts
    DOCUMENT_SET ||--o{ SUBMISSION_ATTEMPT : filed
    SUBMISSION_ATTEMPT ||--o{ FILING_RESULT : receives
    FILING_RESULT o|--o| COMPANY_SNAPSHOT : confirms
```

| Entity | Key fields / notes |
|---|---|
| Customer | id, name, email, phone; email not necessarily unique |
| BusinessEntity | id, entity_type, registration_number nullable, display_name, registration_status, current_snapshot_id nullable |
| CompanySnapshot | id, entity_id, version, previous_snapshot_id, source/evidence, schema_version, confirmed_at, data JSONB |
| ServiceCase | id, code, customer_id, entity_id, type, status, assignment, contact_snapshot, current_revision_id, closed_at |
| CaseDraft | case_id, payload, version, updated_by; optimistic concurrency |
| CaseRevision | id, case_id, revision_number, schema_version, immutable data, frozen_at |
| Filing | id, case_id, procedure_type, sequence, status, current_revision_id, authority_id |
| FilingRevision | id, filing_id, case_revision_id, base_snapshot_id, target_data, rule/reference versions, validation |
| ChangeRequest | id, filing_revision_id, change_type, schema_version, data |
| DocumentPlan/Job | filing_revision_id, required docs/template versions/signers, idempotency key, attempts, status |
| DocumentSet | id, filing_revision_id, version, status, generated_by/at, superseded_by |
| Document | id, set_id, type, template_version_id, pdf_asset_id, docx_asset_id, checksums |
| Approval | id, set_id, decision, actor, timestamp, comment |
| SignatureEvidence | set_id, status, evidence, recorded_by/at; DESIGN |
| SubmissionAttempt | filing_id, revision_id, set_id, number, external_ref, submitted_by/at, status |
| FilingResult | submission_attempt_id, result_type, evidence, extracted/compared data, verifier |
| PortalSession/Run | revision_id, operator, token hash/scope/expiry, mapping version, step, operation and report |
| FileAsset | id, storage_reference, mime, size, checksum, sensitivity, uploader; not public URL |
| OCRResult | asset ref, provider/model/prompt version, raw, field-level validation, confirmed fields |
| AuditEvent | actor, action, resource, timestamp, protected field diff; redact technical log |
| ConfigurationVersion | type, version, effective_from, published_at/by, content, previous_version |
| MagicLink | case_id, token_hash, expiry, revoked_at; session separate |
| User/Role/Permission | SSO subject, membership, scope, assignment |

## JSON contracts
Original Case JSON: meta, contact, entity, capital, parties[], ownership[], governance, business_lines[], accounting, beneficial_owners, business_profile, addons, consent, derived. Keep schema_version. Company snapshot excludes contact/consent/addons unless explicitly needed and lawful. Derived read-only, computed server-side. Provenance records stable party_id + field path, evidence and original/confirmed value, actor and timestamp. Do not use array offsets as identity.

Party scoped to revision/snapshot; type Individual/Organization, identities and addresses as SPEC §4; legal roles reference party_id. Ownership edge holder_party_id → target (organization or root entity), amount, exact percentage, shares/class. No global Party master in v1 proposal. Graph integrity: no cycles, incoming declared percentages ≤100, unknown branches explicit. No graph database required.

## Invariants
INV-001 one current confirmed snapshot per entity; INV-002 frozen revisions immutable; INV-003 document set references exact filing revision; INV-004 approval only its set; INV-005 submission references exact filed set; INV-006 prerequisites enforce sequence; INV-007 only confirmed results update snapshot; INV-008 valid Party references; INV-009 Case link scope; INV-010 retention-aware purge. Transactional guards and test coverage required.

## Aggregates & concurrency
Company (current pointer), ServiceCase (draft/revisions), Filing (changes/prerequisites/revisions), DocumentSet (docs/approval), Submission (attempt/result), Template (versions/release). Cross-module atomic confirmation via shared DB transaction. Lock or compare-and-swap current snapshot; if Case A changes capital from 1→3 billion while B changes address on old base, rebase B against 3 billion, not overwrite capital. External result already received requires human reconciliation.

## Physical design pending
Registration key uniqueness across HKD/company types, JSON indexes, migrations, status enums, money numeric representation, foreign keys, deletion policy, encrypted data access. Retention conflict between snapshots and case data is OPEN; immutability is not an exemption from lawful deletion. See [13-Open-Questions](13-Open-Questions.md).
