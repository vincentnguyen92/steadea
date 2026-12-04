---
title: "Tech Stack Selection — Stack B"
project: Steadea
version: "0.1"
status: DECIDED
source: "Spec v2.0 — 2026-11-26 + system analysis"
---

# Tech Stack Selection — Stack B

DEC-004: người dùng chọn Stack B làm baseline. Các library cụ thể là ứng viên thiết kế, pin version sau kiểm tra compatibility và license.

| Layer | Baseline / candidate | Notes |
|---|---|---|
| Frontend | React + TypeScript + Vite | SPA nghiệp vụ, không cần SSR/SEO mặc định |
| UI | Ant Design, React Router | Customer mobile-friendly, Ops desktop-first |
| Forms/data | React Hook Form, Zod, TanStack Query | schema validation, API server state |
| Specialized UI | React Flow, PDF.js | ownership graph và preview nội bộ |
| Backend | NestJS, Node.js LTS, TypeScript | REST/OpenAPI, modular monolith |
| DB / ORM | PostgreSQL JSONB, Prisma | exact numeric, migration, transaction |
| Jobs | pg-boss | PostgreSQL-backed; verify transaction integration, retry |
| DOCX/PDF | Docxtemplater + Gotenberg | PoC trước, font license/fidelity |
| Alternative docs | Aspose.Words, Syncfusion DocIO | commercial license; .NET worker nếu cần |
| OCR | jsQR/ZXing, Sharp, provider adapter | Gemini/FPT.AI/VNPT candidate; benchmark/privacy |
| Portal | TypeScript, WXT/Vite, Chrome MV3 | Bookmarklet PoC; extension conditional |
| Auth | Google Workspace OIDC + case-scoped Magic Link | no customer account, backend sessions |
| Storage | private object storage + Shared Drive archive | provider/region/retention OPEN |
| Email | Gmail API | Workspace delegation limited scope |
| Test | Vitest/Jest, Playwright, Testcontainers | unit, integration, golden/e2e |
| Infra | Docker, GitHub Actions, managed PostgreSQL | no Redis/K8s by default |
| Observability | OpenTelemetry candidate | redact PII |
| Repo | pnpm Workspaces | Nx/Turborepo not necessary upfront |

## Alternatives and trade-offs
Stack A React + ASP.NET Core/C# + EF Core + Hangfire + Aspose/DocIO: strong typing, document SDK, two languages. Stack C Java/Spring Boot/Modulith + Hibernate + JobRunr + docx4j/Aspose: strong boundaries/transactions, depends team Java skill. Python/Django/FastAPI and PHP/Laravel feasible, not preferred in current baseline. Stack D NestJS core + .NET document worker only if PoC justifies extra runtime. Team skills and doc fidelity not scored empirically. Backend need not change if converter alone fails.

Weights proposed: document 20, domain 15, maintainability 15, DB 10, security 10, jobs 10, AI-assisted 10, deployment/cost 5, team productivity 5. No claim of objective benchmark. TypeScript reduces cross-language contract/tooling overhead; runtime schemas still necessary. Money BigInt/decimal or exact safe range, no binary float for legal comparisons; serialization contract explicit. Supabase PostgreSQL can be retained as managed DB; frontend must not directly write core business data.

## Verification links (documentation entry points; verify versions/prices at procurement)
- https://react.dev/learn/build-a-react-app-from-scratch
- https://docs.nestjs.com/ ; https://www.prisma.io/docs ; https://www.postgresql.org/docs/
- https://github.com/timgit/pg-boss ; https://docxtemplater.com/docs/ ; https://docxtemplater.com/pricing/
- https://gotenberg.dev/ ; https://developer.chrome.com/docs/extensions/
- https://docs.aspose.com/words/ ; https://www.syncfusion.com/document-sdk/word-framework

No vendor license quote committed; review commercial modules, font licensing, provider data policy and actual region. PoCs in [15-PoC-Plan](15-PoC-Plan.md).
