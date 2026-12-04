---
title: "Steadea — Project Overview"
project: Steadea
version: "0.1"
status: DECIDED
source: "Spec v2.0 — 2026-11-26 + system analysis"
---

# Steadea — Project Overview

## Mục tiêu
Một sản phẩm duy nhất quản lý hồ sơ đăng ký doanh nghiệp: thu thập dữ liệu, xử lý nghiệp vụ, sinh tài liệu, duyệt, hỗ trợ nộp và xác nhận kết quả. Không phải CRM tổng quát, hệ thống ký số hay dịch vụ nộp tự động.

## Cách đọc tài liệu
- **SPEC**: nội dung được ghi trong Spec v2.0 (26/11/2026), không có nghĩa đã xác minh pháp luật hiện hành.
- **DECIDED**: lựa chọn người dùng đã xác nhận trong cuộc trao đổi.
- **DESIGN**: cách cụ thể hóa hoặc thiết kế đề xuất; cần review trước khi triển khai.
- **PROPOSAL**: thay đổi phạm vi, cách vận hành hoặc tiêu chí cần PO duyệt.
- **OPEN**: thiếu đầu vào hoặc chưa thống nhất; không tự suy đoán.

Ưu tiên quyết định đã chốt > spec gốc trong phần bị thay thế rõ ràng > thiết kế đề xuất. Nếu mâu thuẫn, ghi OPEN và hỏi PO; không dùng tài liệu này như căn cứ pháp lý. Bản text nguồn: [sources/Spec-v2.0-extract](sources/Spec-v2.0-extract.md) (trích từ DOCX, bảng phẳng, không chứa hình; đối chiếu DOCX gốc khi cần layout).

## Baseline đã xác nhận
| ID | Quyết định |
|---|---|
| DEC-001 | B — quản lý doanh nghiệp và lịch sử hồ sơ/snapshot |
| DEC-002 | B — quản lý workflow đến kết quả; ký ngoài app, con người nộp |
| DEC-003 | B — khách hàng là record nội bộ, không tài khoản; link riêng cho từng hồ sơ |
| DEC-004 | Stack B làm baseline: React/Vite, NestJS, PostgreSQL, Prisma, pg-boss, DOCX/PDF PoC, TypeScript Browser Assistant |

## Phạm vi SPEC §1
4 loại thành lập: HKD, TNHH 1TV (cá nhân/tổ chức), TNHH 2TV+, CTCP. 6 thay đổi: tăng vốn, đổi địa chỉ, đổi ngành, thay đổi thành viên TNHH 2TV, thông báo BO cho công ty trước 01/07/2025, tiếp tục kinh doanh trước thời hạn. Cấu hình 34 tỉnh/thành, OCR CCCD/VNeID/hộ chiếu/ERC, BO, PDF, Word ngoại lệ, Ops, trợ lý cổng. R10/R11 sau go-live.
Ngoài scope: FDI/IRC, chi nhánh/VPĐD/địa điểm kinh doanh, giải thể, tạm ngừng, các thay đổi chưa có mẫu, khách tải bộ hồ sơ, ký số, tự đăng nhập/captcha/nộp/lưu, sửa Word thay cho dữ liệu/template.

## Kế hoạch đề xuất
Pilot 1TV cá nhân 6–8 tuần; Full V1 18–24 tuần, ~5 FTE kỹ thuật; baseline 20 tuần và 370 MD gồm 20% dự phòng. Đây là ROM, không cam kết delivery. Scope sản phẩm không chia; chia milestone triển khai. Spec gốc dự kiến 8 tuần cho toàn bộ V1. Xem [12-WBS-Estimation-Roadmap](12-WBS-Estimation-Roadmap.md).

## Mục lục
- [01-Business-Domain](01-Business-Domain.md)
- [02-Roles-Permissions](02-Roles-Permissions.md)
- [03-Workflow-State-Machine](03-Workflow-State-Machine.md)
- [04-Functional-Requirements](04-Functional-Requirements.md)
- [05-Domain-Model-ERD](05-Domain-Model-ERD.md)
- [06-Business-Rules](06-Business-Rules.md)
- [07-Document-Generation](07-Document-Generation.md)
- [08-Portal-Integration](08-Portal-Integration.md)
- [09-Non-Functional-Requirements](09-Non-Functional-Requirements.md)
- [10-System-Architecture](10-System-Architecture.md)
- [11-Tech-Stack](11-Tech-Stack.md)
- [12-WBS-Estimation-Roadmap](12-WBS-Estimation-Roadmap.md)
- [13-Open-Questions](13-Open-Questions.md)
- [14-Decision-Log](14-Decision-Log.md)
- [15-PoC-Plan](15-PoC-Plan.md)
- [16-Product-Backlog](16-Product-Backlog.md)
- [Root CLAUDE.md](../../CLAUDE.md)
- [UI/UX reference — toàn bộ màn hình cần audit](../ui-ux/REFERENCE.md)
- [Superpowers SDD](../superpowers/README.md)
- [Bootstrap prompt](../../BOOTSTRAP-PROMPT.md)

## Giới hạn bản 0.1
Tổng hợp lại 12 phần đã phân tích, không phải bản sao nguyên văn hội thoại. FR/backlog được tái lập và đánh ID thống nhất (không khẳng định khớp catalog 180 FR từng đề cập). Chưa có Word template thật, bảng ngành, HTML cổng, benchmark, đánh giá team hay legal/security sign-off. Không có PoC nào được thực thi trong lần tạo tài liệu này.
