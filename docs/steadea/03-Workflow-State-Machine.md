---
title: "Business Workflow & State Machine"
project: Steadea
version: "0.1"
status: DESIGN
source: "Spec v2.0 — 2026-11-26 + system analysis"
---

# Business Workflow & State Machine

SPEC §10: draft, blocked_foreign, submitted, in_review, need_info, generated, approved, closed. SPEC §4/9b bổ sung vòng đời snapshot và sub_cases. DESIGN dưới đây mở rộng để đáp ứng DEC-002 (đến kết quả), không coi tất cả state mới là spec gốc.

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> BlockedForeign: foreign owner
    Draft --> Submitted: submit
    Submitted --> Reviewing: assign
    Reviewing --> NeedInfo: request fields
    NeedInfo --> Reviewing: resubmit
    Reviewing --> Processing: plan filings
    Processing --> Completed: all filings verified
    Completed --> Closed: close case
    Processing --> Cancelled: authorized cancel
```

## ServiceCase transitions (DESIGN)
| From | Event | To | Guard / actor |
|---|---|---|---|
| Draft | submit | Submitted | Customer/Sales; consent, rules pass or permitted explanation; revision frozen |
| Draft/Reviewing | detect foreign owner | BlockedForeign | R17; stop supported workflow; notify Ops |
| Submitted | accept review | Reviewing | assigned Ops |
| Reviewing | request info | NeedInfo | Ops selects fields, records reason, sends email |
| NeedInfo | resubmit | Reviewing | only allowed fields, new revision |
| Reviewing | plan filings | Processing | valid plan and base data |
| Processing | all completed | Completed | all required Filing results verified; explicit partial/cancel policy |
| Completed | close | Closed | Ops; start retention per policy |
| Nonterminal | cancel | Cancelled | authorized actor, reason; pending external filing handled separately |

## Filing lifecycle
```mermaid
stateDiagram-v2
    [*] --> Planned
    Planned --> WaitingPrerequisite
    WaitingPrerequisite --> Reviewing: satisfied
    Planned --> Reviewing
    Reviewing --> ReadyForDocuments: freeze revision
    ReadyForDocuments --> AwaitingApproval: valid documents
    AwaitingApproval --> Reviewing: rejected
    AwaitingApproval --> AwaitingSignature: approved
    AwaitingSignature --> ReadyToSubmit: signing recorded
    ReadyToSubmit --> AuthorityProcessing: record actual submission
    AuthorityProcessing --> Returned: returned
    Returned --> Reviewing: revise
    AuthorityProcessing --> VerifyingResult: result received
    VerifyingResult --> Completed: result confirmed
    VerifyingResult --> Reviewing: discrepancy needs resolution
```
Guard before generation: validated revision, BO conflicts resolved as required. Before submission: approved current documents, signature recorded, prerequisites and latest base checked, portal comparison or approved manual fallback. External portal cannot be technically prevented from manual submit. Returned case retains ID, new revision/attempt; old approval never transfers automatically. Cancellation after actual submission requires reconciliation, not just status edit.

## DocumentSet lifecycle
Queued → Generating → Generated → Validated → PendingApproval → Approved → Superseded (when material revision changes); Failed/Rejected return to appropriate review. Signature and submission refer to exact set and files; old signed versions preserved within retention. Generation retry is idempotent. Only successful required documents form a usable set. External Word edits not standard flow; see OPEN-07.

## Concurrent filing
Before execution compare base_snapshot_id against current snapshot. Stale → stop/rebase/revalidate; never silently overwrite. Proposal: multiple draft/review allowed, serialize filings changing same entity where necessary. If actual authority result conflicts, escalate and reconcile; do not overwrite external fact or silently discard.

## Aggregate status
ServiceCase status reflects overall work; Filing tracks procedure; DocumentSet tracks generation/approval; signature/submission tracked separately. Partial success and closure policy OPEN. API actions, not arbitrary status PATCH. See [10-System-Architecture](10-System-Architecture.md), [13-Open-Questions](13-Open-Questions.md).
