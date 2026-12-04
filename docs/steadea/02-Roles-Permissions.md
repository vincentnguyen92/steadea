---
title: "User Roles & Permission Matrix"
project: Steadea
version: "0.1"
status: DESIGN
source: "Spec v2.0 — 2026-11-26 + system analysis"
---

# User Roles & Permission Matrix

Nguồn SPEC §2, §9, §10. DEC-003: không Customer Account. SPEC định nghĩa Customer/Sales/Ops/Admin; Team Lead xuất hiện ở bước duyệt nhưng chưa định nghĩa role chi tiết. Filer và phân tách admin dưới đây là DESIGN, một người có thể giữ nhiều role.

| Role | Authentication | Scope |
|---|---|---|
| Customer | Email verified, Case link | Một Case; không xem doanh nghiệp/hồ sơ khác |
| Sales | Google Workspace SSO | Case được giao; hỗ trợ nhập liệu |
| Ops | SSO | Case được giao; xử lý dữ liệu, sinh hồ sơ |
| Team Lead | SSO | Phạm vi nhóm; phê duyệt DocumentSet |
| Filer | SSO | Filing được giao; điền/đối chiếu và tự nộp |
| Business Admin | SSO | Template, rule/config, danh mục |
| System Admin | SSO | User, permission, system config; không mặc nhiên đọc PII |

## Permission matrix đề xuất
Ký hiệu Y: được phép trong scope + state guard; C: có điều kiện; —: mặc định không.

| Action | Customer | Sales | Ops | Lead | Filer | BizAdmin | SysAdmin |
|---|---|---|---|---|---|---|---|
| Create Case | Y | Y | Y | — | — | — | — |
| View assigned Case | Y | Y | Y | Y | Y | — | — |
| Edit draft | Y | Y | Y | — | — | — | — |
| Submit Case | Y | C | C | — | — | — | — |
| Request information | — | — | Y | C | — | — | — |
| Edit review data | — | C | Y | C | — | — | — |
| Resolve flags | — | — | Y | C | — | — | — |
| Generate PDF | — | — | Y | — | — | — | — |
| Export Word with reason | — | — | Y | — | — | C | — |
| Approve DocumentSet | — | — | — | Y | — | — | — |
| Export Drive/send to sign | — | — | Y | — | — | — | — |
| Portal session/verify | — | — | C | — | Y | — | — |
| Record submission/result | — | — | Y | — | Y | — | — |
| Confirm result | — | — | Y | C | C | — | — |
| Manage templates/catalog | — | — | — | — | — | Y | — |
| Manage staff/access | — | — | — | — | — | — | Y |

SPEC cho Ops/Admin xuất Word không cần Team Lead duyệt; cách gán cho BizAdmin cần PO chốt. SPEC cho Ops duyệt/phát hành template sau test; phân tách người upload/phát hành cần thống nhất. Không cấp quyền PII chung chỉ vì là admin. Xác định self-approval policy và case assignment ở [13-Open-Questions](13-Open-Questions.md).

## Customer access policy
Draft: sửa; Submitted/Review: chỉ xem; Need Info: sửa đúng field được mở; sau đó chỉ xem thông tin cho phép, không tải PDF/Word. Closed: theo link và retention; expired/revoked: không truy cập. Mỗi Case link độc lập, token ngẫu nhiên ≥32 byte, lưu hash, hết hạn 30 ngày, cấp lại thu hồi link cũ; rate limit theo IP/email. Session chỉ scope Case. Không tiết lộ Case khác khi cấp lại link. Đề xuất kiểm tra nhạy cảm và thu hồi session khi revoke.

Backend authorization = identity + role + resource scope + workflow guard. Kiểm tra file access riêng. Test: [04-Functional-Requirements](04-Functional-Requirements.md) FR-01, FR-12, FR-15; [09-Non-Functional-Requirements](09-Non-Functional-Requirements.md).
