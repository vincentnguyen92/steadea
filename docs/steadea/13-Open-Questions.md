---
title: "Open Questions & Risk Register"
project: Steadea
version: "0.1"
status: OPEN
source: "Spec v2.0 — 2026-11-26 + system analysis"
---

# Open Questions & Risk Register

Tất cả OPEN chưa được xác nhận. Owner là vai trò đề xuất; PO điều phối. P0 chặn workstream liên quan hoặc production, không chặn tất cả discovery.

| ID | Priority | Question / decision needed | Owner | Needed by |
|---|---|---|---|---|
| OPEN-01 | P0 | 6 tháng app vs reusable Company Snapshot; Customer, audit, backups, Drive, provider copies lưu/xóa thế nào? | PO/Legal | Foundation + before real data |
| OPEN-02 | P0 | Consent/căn cứ xử lý trước OCR, dữ liệu người khác, cross-border, provider contracts và region? | Legal | Before OCR real data |
| OPEN-03 | P0 | Inventory đủ 19 folder thành lập và toàn bộ template sáu thay đổi? | PO/Legal | PoC/each module |
| OPEN-04 | P0 | Layout bắt buộc, Times New Roman/font license, trang ký, allowable Word/PDF diff? | Legal/Ops | Doc PoC |
| OPEN-05 | P0 | R01 HKD hộ gia đình; R03 khuyến nghị; R14 kế toán; R21 BKS và mô hình CTCP? | Legal | Before rules coding |
| OPEN-06 | P0 | R08 cho submit mô tả chưa có mã? R16 email trùng email DN? R20 ô trống hợp lệ? | PO/Legal | Before relevant guards |
| OPEN-07 | P0 | Word sửa bên ngoài có được dùng chính thức không? Nếu có, xác minh nội dung, reapproval/resign và audit thế nào? | PO/Legal | Before export workflow |
| OPEN-08 | P0 | Team Lead/Filer/admin split, assignment, self-approval, quyền Ops/Sales và access scope? | PO/Ops | Foundation |
| OPEN-09 | P0 | Phạm vi automation được phép, HTML/live behavior, HKD coverage và upload? | PO/Ops | Portal PoC |
| OPEN-10 | P0 | Bảng thẩm quyền theo điều lệ, đăng ký vs thông báo, signer và cơ quan nhận? | Legal | Amendment |
| OPEN-11 | P0 | BO notice gộp/tách; combinations, tax prerequisite, thứ tự nhiều Filing? | Legal | Amendment |
| OPEN-12 | P0 | Có cần sinh Điều lệ sửa đổi? | PO/Legal | Amendment docs |
| OPEN-13 | P0 | BO chain listed/state, ownership vòng lặp thực tế, incomplete aggregate, quyền chi phối? | Legal | BO engine |
| OPEN-14 | P0 | Kết quả thủ tục không có ERC dùng bằng chứng gì; discrepancy/returned/cancel/partial success? | Ops/Legal | Pilot/Amendment |
| OPEN-15 | P0 | Concurrent amendments: serialize, rebase, lock, external reconciliation? | Ops/Lead | Amendment |
| OPEN-16 | P0 | OCR ≥20 bộ ảnh được phép; provider/model, ground truth và scoring? | PO/Legal/QA | PoC |
| OPEN-17 | P0 | Danh mục 34 tỉnh, admin units, agency name HKD, bảng ngành v3, cam kết địa phương? | PO/Legal | Foundation/formation |
| OPEN-18 | P1 | Authorized filers, VP ảo HCM/ĐN, booking 15 phút, Zalo/widget chat, Workspace domain? | PO | Before relevant release |
| OPEN-19 | P0 | Rule/template/reference effective date và transition policy cho hồ sơ đang xử lý? | Legal/Lead | Before publish |
| OPEN-20 | P0 | Private app storage + archive có được phép? File copying/retention policy? | PO/Legal/Lead | Foundation |
| OPEN-21 | P1 | Workload, peak, staff, files, hosting budget, SLA/RPO/RTO? | PO/Lead | NFR baseline |
| OPEN-22 | P0 | 5 FTE có sẵn, ai technical owner, security review và production on-call? | PM/PO | Kickoff |
| OPEN-23 | P0 | Milestone 8 tuần pilot hay Full V1; acceptance và thời gian hồ sơ thật? | PO | Kickoff |
| OPEN-24 | P1 | OCR issuer by issue date, text giải thích, cấu hình ngày ký, danh mục policy? | Legal | Before corresponding feature |
| OPEN-25 | P0 | Magic link read-only sau submit/closed, cấp lại/revoke, file viewing và step-up auth? | PO/Lead | Customer access |

## Risk register
| Risk | Impact | Mitigation / trigger |
|---|---|---|
| Template thiếu hoặc render sai | Critical | inventory, golden test, fallback SDK; reestimate if layout differs |
| Portal đổi DOM/chính sách | Critical | PoC, versioned mapping, kill switch, manual mode; stop when not permitted |
| Legal approval trễ | Critical | decision owner/deadline; block affected rule/template, không tự giải thích luật |
| OCR <98% | High | benchmark, alternative provider, manual; gate change only PO |
| PII leakage | Critical | threat model, auth tests, least privilege, review before real data |
| Scope creep/8-week full V1 pressure | High | baseline, CR, pilot milestone; capacity gap 210 MD |
| Real cases chưa có/kết quả chậm | High | schedule pilot ahead, status evidence; no fake acceptance |
| BE2 bottleneck / AI-generated complexity | High | prioritize PoCs, review, small tasks, rebalance team |
| External SDK licensing/data region | High | procurement/legal check before binding vendor |
| Retention deletes required snapshot | Critical | approved policy, reference-aware purge and restore test |

Probability chưa được đo; không gán xác suất số. Tracking: owner, due date, evidence, decision ID, impact on WBS; cập nhật hằng tuần. Xem [14-Decision-Log](14-Decision-Log.md), [15-PoC-Plan](15-PoC-Plan.md).
