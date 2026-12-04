---
title: "WBS, Effort Estimation & Development Roadmap"
project: Steadea
version: "0.1"
status: PROPOSAL
source: "Spec v2.0 — 2026-11-26 + system analysis"
---

# WBS, Effort Estimation & Development Roadmap

PROPOSAL/ROM. 1 MD=8h; bottom-up estimate with AI support already included, module analysis/implementation/review/testing; cross-module testing separately. Full V1 cumulative includes Pilot. Excludes client legal/Ops labor, third-party security review, infra/license. Team skill/template inventory/PoCs not yet verified.

| WBS ID | Work package | Pilot MD | Full V1 MD |
|---|---|---:|---:|
| WBS-01 | Case Access & Magic Link | 3–5 | 6–9 |
| WBS-02 | Dynamic Wizard | 7–10 | 16–23 |
| WBS-03 | Customer & Company | 4–6 | 8–12 |
| WBS-04 | Case Management & Workflow | 9–13 | 18–25 |
| WBS-05 | Party & Ownership | 3–5 | 9–14 |
| WBS-06 | OCR & Verification | 5–8 | 12–18 |
| WBS-07 | Beneficial Ownership | 2–3 | 9–14 |
| WBS-08 | Business Rules | 4–6 | 11–16 |
| WBS-09 | Formation | 4–6 | 15–22 |
| WBS-10 | Amendment | 0–0 | 22–32 |
| WBS-11 | Document Generation | 9–14 | 24–36 |
| WBS-12 | Ops & Approval | 5–8 | 12–18 |
| WBS-13 | Portal Assistant & Result | 6–10 | 20–32 |
| WBS-14 | Administration | 3–5 | 12–18 |
| WBS-15 | Security & Audit | 5–8 | 12–18 |
| WBS-16 | Discovery, Technical Design & PoC | 8–12 | 12–18 |
| WBS-17 | Foundation, DevOps & CI/CD | 6–9 | 9–14 |
| WBS-18 | Integration, E2E, UAT support & Release | 8–12 | 20–30 |
| | Functional subtotal | 69–107 | 206–307 |
| | Cross-cutting subtotal | 22–33 | 41–62 |
| | Base total | 91–140 | 247–369 |
| | +20% contingency (rounded) | 109–168 | 296–443 |
| | Planning baseline | 140 | 370 |

## Detail — three high risk packages
| Document Generation | MD |
|---|---:|
| Planner | 3–4 |
| Resolver/Mapper | 3–4 |
| Composition | 4–6 |
| DOCX | 3–4 |
| PDF conversion | 2–3 |
| Template migration | 4–7 |
| Validation | 2–3 |
| Version/ZIP/Word exception | 2–3 |
| Golden tests | 1–2 |
| Total | 24–36 |

| Amendment | MD |
|---|---:|
| Foundation | 3–4 |
| Capital | 3–4 |
| Address | 2–3 |
| Industry | 2–3 |
| Member | 3–5 |
| BO notice | 1–2 |
| Resumption | 1–2 |
| Combine/dependency | 3–4 |
| Before/after & conflict | 2–3 |
| Tests | 2 |
| Total | 22–32 |

| Portal | MD |
|---|---:|
| Runtime | 3–4 |
| Page/control adapters | 3–5 |
| Session | 2–3 |
| Formation mapping | 3–5 |
| Amendment mapping | 4–7 |
| Verification | 2–3 |
| Extension UI/package | 1–2 |
| Regression/fallback | 2–3 |
| Total | 20–32 |

## Team and capacity
| Role | Allocation | Ownership |
|---|---:|---|
| Tech Lead/Architect | 0.75 | domain, architecture, security/review |
| BE1 | 1 | case, company, rules, amendment |
| BE2 | 1 | doc, OCR, portal (risk: bottleneck) |
| FE | 1 | Wizard, Ops, Admin, extension assistance |
| QA | 1 | test design, automation, UAT |
| DevOps | 0.25 | environments, CI, monitoring, recovery |
| Total technical | 5 FTE | excluding PO/Legal/Ops |
PO/PM 0.5–1 FTE, legal SME part-time, Ops pilot as needed. Capacity = FTE × 5 × weeks × 0.8 focus. 5 FTE =20 MD/week, 8 weeks=160 MD vs 370 (gap 210). Pilot 140 MD≈7 weeks capacity; range up to 168 >160. Full 370/20=18.5 weeks theoretical; 20-week baseline 400 MD, 30 MD capacity headroom; upper estimate 443 MD ~22.15 weeks plus dependencies. 8 weeks Full V1 needs 11.56 FTE theoretical, not guarantee. 4 FTE 23.1 weeks; 6 FTE 15.4; 8 FTE 11.6. No blanket additional AI discount. Estimate schedule review after PoC and actual velocity.

## SPEC original plan (section 11)
| Week | Stage | Gate |
|---|---|---|
| 1 | Foundation | 34 provinces and converted 1TV template approved |
| 2–3 | 1TV personal vertical slice | ≥98% OCR; 3 real filings no Word exception/no input-related return |
| 4–5 | All formation | ≥2 real cases each type, BO tests pass |
| 6–7 | Six amendments | ≥2 real cases each module, at least one combined |
| 8 | Open to customer | external security review no serious issue, 5 internal cases clean through customer link |
Spec review expects 1–2 days, timely inputs, real cases. Security review starts week 6. Spec expects Claude builds all, Trang reviews, no dev. Proposal: accountable engineers; 8 weeks pilot not whole V1. Real case turnaround not controlled by development team.

## Proposed 20-week roadmap
```mermaid
gantt
    title Relative roadmap (week units; dates illustrative only)
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    Discovery and PoC :a, 2027-01-04, 14d
    Foundation :b, 2027-01-04, 28d
    Pilot 1TV :c, 2027-01-18, 42d
    Formation :d, 2027-02-15, 42d
    Amendment :e, 2027-03-08, 56d
    Security and hardening :f, 2027-01-18, 119d
    UAT and release :g, 2027-04-26, 28d
```
Dates above are arbitrary anchors for diagram, not kickoff schedule. Relative week plan authoritative:
| Stage | Weeks | Deliverable / gate |
|---|---|---|
| Discovery/PoC | 1–2 | Document/portal/OCR feasibility, inventory, threat model, legal inputs |
| Foundation | 1–4 | Repo, CI, data, SSO, link/access, private files, queue, audit |
| Pilot 1TV | 3–8 | Full vertical slice, 3 real cases, verified snapshot; security before real PII |
| Formation | 7–12 | other types, BO, admin, templates/portal, ≥2 real cases per type |
| Amendment | 10–17 | existing snapshot, six changes, combine/split, authority, result; ≥2 each and combined |
| Hardening | 3–19 | security ongoing; independent review early enough for fixes |
| UAT/Release | 17–20 | 5 cases via link, recovery, retention, performance, release sign-off |
Overlap conditional on predecessor interfaces and review, not skipping mandatory gates; W2/4/8/12/17/20 milestones proposed. 18–24 weeks ROM. Critical chain: templates/legal/portal access → PoCs → core/vertical slice → real pilot → formation/amendment → UAT/security → release. Not CPM computed task schedule. If 8 weeks fixed, scope pilot 1TV personal, no public release by default, no other entities or 6 amendments; preserve data protection and manual filing. Pilot gate original includes portal and OCR target; changing gate requires PO approval.

## Budget
Internal cost = 370 × actual MD rate + extra (legal/security/license/infra not already included). Price = cost/(1−gross margin). Example hypothetical rate $200, extra $3,000 → $77,000 cost; 20% gross margin → $96,250 price; not quote. AI speed model: E = base×(1−eligible)+base×eligible/speed+extra review. 400 MD, 60%, 2x, 15 MD →295 MD, 26.25% saving; illustrative only, baseline already AI-adjusted.

## Re-estimation gate
At week 2 use actual template count/complexity, portal coverage, OCR metric and team throughput; rebaseline work packages and contingency. Report remaining scope, blockers, decision owners, acceptance evidence weekly. See [16-Product-Backlog](16-Product-Backlog.md), [13-Open-Questions](13-Open-Questions.md).
