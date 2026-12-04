---
title: "Business & Architecture Decision Log"
project: Steadea
version: "0.1"
status: DESIGN
source: "Spec v2.0 — 2026-11-26 + system analysis"
---

# Business & Architecture Decision Log

## Confirmed by user
| ID | Status | Decision | Rationale |
|---|---|---|---|
| DEC-001 | DECIDED | B: Company + history | hỗ trợ tái sử dụng và amendment |
| DEC-002 | DECIDED | B: workflow đến kết quả, ký ngoài app | quản lý quy trình đầy đủ |
| DEC-003 | DECIDED | B: Customer nội bộ, link riêng Case, không account | giống spec; thay lựa chọn C trước đó |
| DEC-004 | DECIDED | Stack B baseline | TypeScript-centric; PoC vẫn là điều kiện |

## Architecture ADR candidates
Các ADR chưa được duyệt riêng; không đồng nghĩa bắt buộc chỉ vì Stack B được chọn.
| ADR | Status | Decision | Trade-off / review |
|---|---|---|---|
| ADR-001 | DESIGN | Modular Monolith | tránh distributed overhead, cần enforce boundary |
| ADR-002 | DESIGN | Practical DDD / Clean Architecture | testability, tránh over-abstraction |
| ADR-003 | DESIGN | Relational + JSONB | schema validation/index/retention cần thiết kế |
| ADR-004 | DESIGN | Core Backend độc lập UI | API contract, deployment coordination |
| ADR-005 | DESIGN | Business action REST API | guards thay arbitrary CRUD status |
| ADR-006 | DESIGN | Module data ownership | shared DB nhưng không ghi chéo tùy ý |
| ADR-007 | DESIGN | Shared DB transactions | consistency của snapshot/approval/result |
| ADR-008 | DESIGN | Durable background jobs | idempotency/retry/timeout |
| ADR-009 | DESIGN | Transactional outbox nếu cần | không giả định queue exactly-once |
| ADR-010 | DESIGN | Ports & Adapters | OCR/PDF/storage/mail replaceable |
| ADR-011 | DESIGN | Browser Adapter independent | portal change isolation; extension conditional |
| ADR-012 | DESIGN | DOCX-based generation | Word template maintenance, fidelity PoC |
| ADR-013 | DESIGN | pnpm Monorepo | unified contract, CI boundaries |
| ADR-014 | DESIGN | Managed infrastructure khi phù hợp | region/cost/operator review |
| ADR-015 | DESIGN | Single approved region | NFR validation, no multi-region default |
| ADR-016 | DESIGN | No microservices in V1 | scale app/worker separately |
| ADR-017 | SPEC | Runtime AI OCR only, deterministic decisions | no AI legal decisions |
| ADR-018 | DESIGN | Security/testing from foundation | human review and release gates |

## Other design decisions
| ID | Status | Decision |
|---|---|---|
| DA-005 | DESIGN | ServiceCase/Filing split |
| DA-006 | DESIGN | Working Draft/Case Revision separate |
| DA-007 | DESIGN | Filing Revision source of docs |
| DA-008 | DESIGN | Party scoped to case/snapshot, no global master |
| DA-010 | DESIGN | rule/reference/template mapping versions |
| BRD-002 | DESIGN | severity vs blocking action; checkpoints |
| BRD-006 | DESIGN | BO engine with explainable paths, incomplete status |
| BRD-008 | DESIGN | Amendment planner combination/dependency |
| DD-001 | DESIGN | Document Planner distinct renderer |
| DD-008 | DESIGN | async document jobs, validation/versioning |
| PD-003 | SPEC | bookmarklet initial approach |
| PD-004 | PROPOSAL | extension preferred production candidate, not committed |
| PD-011 | DESIGN | portal session bound revision |
| PD-013 | PROPOSAL | manual fallback beyond upload checklist |
| TS-012 | PROPOSAL | private application storage + Drive archive |
| PLAN-001 | PROPOSAL | 8-week internal 1TV pilot, full V1 18–24 weeks |
| PLAN-002 | PROPOSAL | ~5 technical FTE, AI-assisted, human engineering owner |

## Change control
New ADR: ID, date, author, context, alternatives, decision, status, rationale, consequences, links (FR/Rule/WBS/Test), reviewer, supersedes. Never rewrite confirmed historical decision silently. PO/legal sign-off for changed business behavior; Tech Lead for technical design; security owner for production safeguards. OPEN list: [13-Open-Questions](13-Open-Questions.md).
