---
title: "System Architecture"
project: Steadea
version: "0.1"
status: DESIGN
source: "Spec v2.0 — 2026-11-26 + system analysis"
---

# System Architecture

DESIGN v0.1: Modular Monolith + Background Workers + Browser Adapter + Hybrid Data Model. DEC-004 Stack B. SPEC một sản phẩm/lõi dữ liệu; thay runtime không thay mục tiêu nghiệp vụ.

```mermaid
flowchart TD
 U[Customer Wizard and Staff UI] --> API[NestJS Core API]
 P[Portal Assistant] --> API
 API --> MOD[Domain modules and application use cases]
 MOD --> DB[(PostgreSQL JSONB)]
 MOD --> FS[Private Storage]
 MOD --> Q[pg-boss durable jobs]
 Q --> W[Worker runtime]
 W --> FS
 W --> CV[Gotenberg]
 W --> OCR[OCR provider]
 W --> MAIL[Gmail and Drive]
 P --> GOV[Government portal human controlled]
```

## Architecture alternatives
Traditional monolith đơn giản nhưng boundary dễ mất; modular monolith giữ transaction và module ownership; serverless là deployment model có thể chạy monolith nhưng cần xem giới hạn long job/office; microservices tăng distributed consistency, ops và coordination, chưa cần. Core API độc lập UI framework. Worker deploy riêng, không mặc định microservice.

| Module | Owns |
|---|---|
| Identity | users, roles, case access |
| Customer | internal customer records |
| Company | business entity, snapshots |
| Case | draft/revisions/assignment/overall state |
| Filing | filing/revision/prerequisite |
| Registration | formation/amendment modules, plans |
| Rules | rule registry, BO, calculations |
| Documents | plan, render orchestration, set, approval |
| Submission | session, portal run, attempt, result |
| Configuration | template/dictionary/version/mapping |
| Evidence | file and OCR provenance |
| Audit | protected audit, security events, retention |

Practical DDD/Clean Architecture: presentation → application/use cases → domain; infrastructure implements ports. Domain không gọi DB/queue/provider. Không module write thẳng bảng module khác; use interface. Không ép mọi CRUD có abstraction sâu. Party scope revision; domain math pure test. Shared packages chỉ contract/pure domain thích hợp, không tạo dependency vòng.

## API and communication
REST typed contracts/OpenAPI. `POST /cases/{id}/submit`, `/request-information`, `PATCH /cases/{id}/draft` (version guard), `POST /filings/{id}/generate-documents`, `/portal-sessions`, `/submissions`, `/confirm-result`, `/document-sets/{id}/approve`. Không arbitrary status patch. Structured error: code, ruleId, field, severity, message. UI validation UX, backend authoritative. In-process direct calls; queue cho OCR/doc/mail/Drive/retention; polling trạng thái, chưa cần WebSocket. Domain events có mục đích, không Event Sourcing.

## Transactions
Submit: revision + state + audit + durable job request atomic. Approve: exact set + approval + audit. Confirm result: result + snapshot + current pointer + filing/case state + audit atomic; lock/CAS, reconcile stale base. External call ngoài DB transaction. Outbox hoặc job table cùng transaction, nếu pg-boss integration không atomic với Prisma thì outbox; at-least-once delivery, idempotency và retry. Worker không tự thay approved business data. No automatic submit on portal.

## Deployment
Single approved region, edge HTTPS/rate limit, React static, API container, worker container, Gotenberg private container, managed DB, private storage. Google Shared Drive archive nếu policy cho phép; access via backend. Secrets manager, staging/prod riêng, restore test, monitoring. No K8s, service mesh, Redis/broker mặc định, graph DB, generic rule/form/workflow platform, custom OCR/Office engine.

## Repo
`apps/web`, `apps/api`, `apps/worker`, `apps/portal-extension`; packages/contracts, domain, business-rules, bo-engine, amendment-engine, document-engine, portal-contracts, ui, test-fixtures; database/migrations, infrastructure, docs, tests, CLAUDE.md. Monorepo pnpm, CI theo app; server-only modules không import vào browser. Xem [11-Tech-Stack](11-Tech-Stack.md), [14-Decision-Log](14-Decision-Log.md).
