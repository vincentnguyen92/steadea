---
title: "Proof of Concept Plan"
project: Steadea
version: "0.1"
status: PROPOSAL
source: "Spec v2.0 — 2026-11-26 + system analysis"
---

# Proof of Concept Plan

Status: NOT STARTED / DESIGN. Run early weeks 1–2; do not mark pass without evidence. Use synthetic data except approved OCR dataset in controlled environment. No real filing during technical PoC unless explicitly authorized; humans login/captcha/submit in pilot.

## POC-DOC — Document Engine
Owner BE2 + QA + Legal. Inputs: 1TV individual charter, 2TV member list, two legal reps, application, combined amendment resolution, authorization; approved expected docs. Compare Docxtemplater+Gotenberg first; Aspose/DocIO fallback if necessary.
| Test | Acceptance |
|---|---|
| DOC-P01 | all mapped placeholders/condition/loops correct; no missing required fields |
| DOC-P02 | dynamic table/header/page breaks/merged cells correct |
| DOC-P03 | long names/addresses, 50 members, Vietnamese glyphs/fonts, signature page |
| DOC-P04 | multi-change composition, numbering and authority grouping correct |
| DOC-P05 | DOCX/PDF semantic match; R16/R19/R20 pass; visual approved |
| DOC-P06 | controlled provider/privacy, license, deployment, timeout/retry |
| DOC-P07 | measured p50/p95 CPU/RAM/duration/concurrency, actual cost/license |
Score weights: DOCX 20, PDF 20, tables/loops 15, composition 15, privacy 15, deployment 5, performance 5, license 5. Reject mandatory privacy/fidelity failure regardless of score. Golden fixtures, rendered files, diffs, signed review. No claim fidelity until tested.

## POC-PORTAL
Owner BE2 + Lead + Ops + QA. Inputs sanitized HTML/steps, screenshots, live behavior in permitted scope, dropdown codes, test data. Bookmarklet PoC vs extension if needed. All P0 must pass in agreed scope; automatic attachment optional.
| ID | Test |
|---|---|
| PRT-T01 | correct origin/procedure/step detection |
| PRT-T02 | text/textarea |
| PRT-T03 | select/radio/checkbox |
| PRT-T04 | cascading dropdown |
| PRT-T05 | wait AJAX complete |
| PRT-T06 | rediscover DOM after update |
| PRT-T07 | dynamic industry rows |
| PRT-T08 | read back fields |
| PRT-T09 | seeded mismatches detected |
| PRT-T10 | rerun no duplicates |
| PRT-T11 | missing selector safe stop |
| PRT-T12 | token expiry/replay |
| PRT-T13 | wrong page safe stop |
| PRT-T14 | attachment checklist |
| PRT-T15 | attachment automation only if feasible/permitted |
| PRT-T16 | reload page/session compatibility |
| PRT-T17 | revision changed → revoke |
| PRT-T18 | no auto login/captcha/submit/save, no credential access |
Record coverage denominator and unsupported fields, 100% correct required supported fields and seeded mismatch detection, no prohibited actions, safe failure. Manual mode if failure; do not mark original automation gate passed without approval. Pilot acceptance 3 real 1TV cases per spec, no Word exception/input-related returns. Portal policy and actual access pending.

## POC-OCR
Owner BE2 + Ops/Legal + QA. ≥20 authorized image sets including glare, tilted, old/new IDs, VNeID; include passport/ERC when scope expands. Ground truth reviewed, same dataset/fields/provider. QR, vision, normalization and crosscheck separately measured. Exact field accuracy = correct expected fields / expected fields, missing counted incorrect; publish normalized-match policy, per-field and per-doc results, latency/error/cost. SPEC target ≥98% fields correct before user confirms. No raw PII in code/monitoring; provider/data region/consent approval before sending. Manual fallback, no hallucinated values. If below target, compare provider or refine and retest; changing target requires PO approval.

## Evidence template
PoC ID / run ID / date / commit / environment / version / dataset ID (sanitized) / test ID / expected / actual / pass-fail / evidence path / limitation / reviewer / next action. Summarize mandatory fail/pass, risks, proposed stack choice, reestimate WBS. Store synthetic fixtures in repo and protected evidence separately. See [12-WBS-Estimation-Roadmap](12-WBS-Estimation-Roadmap.md), [13-Open-Questions](13-Open-Questions.md).
