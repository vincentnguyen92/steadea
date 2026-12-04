---
title: "Non-functional Requirements"
project: Steadea
version: "0.1"
status: DESIGN
source: "Spec v2.0 — 2026-11-26 + system analysis"
---

# Non-functional Requirements

SPEC §6, §9c, §10–11 và DESIGN. Các chỉ tiêu định lượng dưới đây là mục tiêu sơ bộ, không SLA đã duyệt.

| ID | Requirement | Target / verification | Status |
|---|---|---|---|
| NFR-SEC-01 | Staff Google Workspace SSO, domain allowlist | revoke/role scope tests; MFA đề xuất | SPEC/DESIGN |
| NFR-SEC-02 | Case link random ≥32 byte, hash, 30 ngày, rate limit | expiry/replay/cross-case tests | SPEC |
| NFR-SEC-03 | File private và server-side auth | unauthorized/guess ID tests | SPEC |
| NFR-SEC-04 | Không log PII/secrets, HTTPS, least privilege | log scan, threat model | SPEC/DESIGN |
| NFR-SEC-05 | Portal code 30 phút một lần, no credentials | replay/expiry tests | SPEC |
| NFR-SEC-06 | Provider privacy, consent timing, retention | legal review trước xử lý thật | OPEN |
| NFR-PERF-01 | API đọc/ghi thường | P95 ≤500/800 ms | DESIGN |
| NFR-PERF-02 | Rule validation, queue search, autosave | P95 ≤300 ms/1s/1s | DESIGN |
| NFR-PERF-03 | Màn hình chính | ≤3s theo test network | DESIGN |
| NFR-PERF-04 | OCR / document set chuẩn | ≤30s/60s; PoC | DESIGN |
| NFR-PERF-05 | Tạo background job | ≤1s | DESIGN |
| NFR-ACC-01 | OCR field accuracy | ≥98% trên ≥20 bộ ảnh thật được phép, trước human confirm | SPEC |
| NFR-REL-01 | Job durable, timeout, retry, idempotency | restart/retry test, no duplicate | DESIGN |
| NFR-REL-02 | OCR/manual, portal/manual fallback | integration failure tests | SPEC/DESIGN |
| NFR-REL-03 | Database integrity, immutable revisions | transaction + race tests | DESIGN |
| NFR-AVL-01 | Core availability | 99.5–99.9% mục tiêu; 216–43.2 phút/tháng 30 ngày | DESIGN |
| NFR-DR-01 | DB RPO/RTO | 15–60 phút / 4 giờ | DESIGN |
| NFR-DR-02 | File/template recovery | file tái tạo RPO 24h; gốc cần bền vững ngay upload; RTO 8h files/4h config | DESIGN |
| NFR-RET-01 | App retention | 6 tháng sau closed; Drive riêng | SPEC |
| NFR-RET-02 | Deletion snapshots/backups/providers | policy approved, tested; not soft-delete only | OPEN |
| NFR-MNT-01 | Module boundary, replace adapters, versioned migrations | architecture tests, CI | DESIGN |
| NFR-OBS-01 | Technical/security/business audit separated | latency/errors/jobs/metrics; no raw PII | DESIGN |
| NFR-ENV-01 | Staging giả lập, prod riêng | credentials/storage/db isolation | SPEC |
| NFR-QA-01 | Unit/decision/golden/security/e2e/recovery tests | CI gates, UAT | SPEC/DESIGN |
| NFR-QA-02 | External security review before customer release | no unresolved serious findings | SPEC |

## Data protection
Public reference / internal config / confidential business data / restricted identity documents / secrets. Map transfer to OCR/PDF provider, Gmail, Drive, backup, portal; check region, retention, training, deletion, contract. Consent/căn cứ xử lý trước upload/OCR, dữ liệu bên thứ ba do khách cung cấp, snapshot retention, provider cross-border là OPEN. Không dùng CCCD thật trong staging thông thường, repo, AI prompt; bộ test thật xử lý ở môi trường được duyệt. Auth = identity + role + resource scope + state guard. Cấp lại link thu hồi link cũ và session theo thiết kế; token không vào analytics/referrer.

## Workload model (giả định)
300 cases/tháng, 10 staff, 8 ảnh/case ×2 MB, 7 docs ×2 generations ×0.5 MB (DOCX+PDF) = 6.9 GB/tháng chưa ZIP/backup; 2.400 ảnh và 4.200 document renders/tháng; 22 ngày làm việc → 13.6 case/ngày. Không phải workload đo được. Worker throughput lý thuyết = concurrency×3600/job_seconds; 2 concurrent ×45s →160 jobs/h. Benchmark concurrency, peaks, storage và timeout trước SLA. Scale app và worker riêng khi có bottleneck; không multi-region/K8s mặc định.

## Observability & readiness
Metrics: API latency/error, DB connections, queue depth, job duration, CPU/RAM/storage, provider error; business: need-info, OCR correction, regeneration, Word exception, portal mismatch, authority return, processing time. Correlation ID không chứa PII. Backup/restore cả DB+files, runbook, tested release rollback, feature flags. Security review, UAT và remediation trước mở khách. NFR acceptance chưa được thực hiện.

## Cost model
Fixed hosting/DB/worker/monitoring/backup/license + variable OCR, conversion, email, storage/transfer. TCO thêm maintenance, Ops, security. Chưa có quotes hoặc workload, không dùng giả định giá để cam kết. Xem [12-WBS-Estimation-Roadmap](12-WBS-Estimation-Roadmap.md).
