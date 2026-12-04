---
title: "Business Domain Analysis"
project: Steadea
version: "0.1"
status: DESIGN
source: "Spec v2.0 — 2026-11-26 + system analysis"
---

# Business Domain Analysis

Nguồn: SPEC §1–5, §9b–10. Liên kết: [05-Domain-Model-ERD](05-Domain-Model-ERD.md), [03-Workflow-State-Machine](03-Workflow-State-Machine.md).

## Ngôn ngữ nghiệp vụ
| Khái niệm | Nghĩa |
|---|---|
| Customer | Người dùng dịch vụ/liên hệ; không mặc nhiên là chủ sở hữu; không account |
| Party | Cá nhân/tổ chức trong hồ sơ, có nhiều vai trò |
| Business Entity | Định danh doanh nghiệp/HKD; mã đăng ký khi có |
| Company Snapshot | Dữ liệu hiện trạng đã xác nhận tại một mốc |
| ServiceCase | Yêu cầu dịch vụ của khách; chứa một hoặc nhiều Filing (DESIGN) |
| Filing | Một đơn vị thủ tục hành chính; tương ứng cách tách sub_cases của spec |
| Case Revision | Dữ liệu hồ sơ tại mốc xử lý |
| Filing Revision | Dữ liệu cụ thể của thủ tục dùng sinh văn bản (DESIGN) |
| DocumentSet | Bộ văn bản sinh từ một revision, có phiên bản và approval |
| PortalRun | Lần điền/đối chiếu, không phải nộp thật |
| SubmissionAttempt | Lần nộp thật do người thực hiện |
| ERC | Giấy chứng nhận đăng ký doanh nghiệp; không mặc định mọi thủ tục đều cấp ERC mới |
| BO | Chủ sở hữu hưởng lợi theo spec: cá nhân đạt ngưỡng sở hữu hoặc quyền chi phối |

## Bounded contexts
Customer & Company; Case & Filing; Registration (Formation/Amendment); Party & Ownership; Rules; Documents; Submission; Evidence/OCR; Configuration; Identity/Audit. Một Core Domain, không tách microservices.

## Formation
Wizard theo SPEC §5: bước 0 xác nhận email; 0b chọn thủ tục; 1 liên hệ/tỉnh; 2 loại hình; 3 chủ sở hữu; 4 ba phương án tên VN/EN/viết tắt; 5 trụ sở; 6 vốn; 7 ngành; 8 quản trị/NĐDPL; 9 kế toán; 10 BO; 11 thông tin khác; 12 tổng hợp/consent/gửi. Hai cột hướng dẫn, mobile gập xuống. HKD ẩn mục không áp dụng. NĐDPL nước ngoài được hỗ trợ; chủ sở hữu nước ngoài ở bất kỳ tầng nào chuyển tư vấn. Tra trùng tên, chốt mã ngành chưa biết do Ops làm.

## Amendment
Base Snapshot + Change Requests → Target. Khi kết quả được kiểm tra và xác nhận mới ghi Confirmed Snapshot; không cập nhật hiện trạng lúc duyệt nội bộ. Nếu phải tách Filing, Filing sau dùng kết quả đã xác nhận của Filing trước. Cần xử lý partial success, stale snapshot và prerequisite. Xem [06-Business-Rules](06-Business-Rules.md).

## Design boundaries
- Customer không phải Party, User hay account; không xây dashboard khách xuyên hồ sơ.
- Công ty mới có thể mang internal ID khi Proposed, Registered khi có kết quả chính thức (DESIGN).
- Giữ lịch sử nghiệp vụ theo chính sách retention đã duyệt, không đồng nghĩa lưu PII vô hạn.
- Một Case có nhiều Filing, mỗi Filing có nhiều revision và lần nộp; không dùng một JSON/status duy nhất làm toàn bộ workflow.
- AI chỉ OCR trong runtime, các quyết định nghiệp vụ deterministic hoặc Ops xử lý.

## Ngoại lệ
Chủ sở hữu nước ngoài → tư vấn; ngành chưa có mã → Ops tra; OCR lỗi → nhập tay; cổng lỗi → manual mode đề xuất; hồ sơ trả về → sửa dữ liệu, sinh lại, duyệt/ký nếu cần. Không tự động tạo quy tắc pháp lý mới từ hồ sơ bị trả.
