# UI/UX Audit Protocol — bootstrap

Trạng thái: DESIGN / audit chưa thực hiện. Đây là hướng dẫn kiểm tra, không phải kết quả.

## 1. Khảo sát dựa trên bằng chứng
- Mở Artifact từ [REFERENCE.md](REFERENCE.md), ghi ngày, phiên bản nếu thấy, phương thức truy cập và giới hạn.
- Duyệt toàn bộ màn hình có thể truy cập, navigation, role switch, modal/drawer, tab, form, nhánh điều kiện. Thử các interaction không gây tác động thật với dữ liệu giả; ghi rõ thao tác nào chỉ nhìn thấy, thao tác nào đã thử, thao tác nào không kiểm tra được.
- Gán screen ID UI-001...; không suy diễn chức năng backend, quyền truy cập thực thi hoặc tính đầy đủ của sản phẩm từ hình ảnh/mock UI.
- Ghi rõ màn hình có thật nhưng ngoài scope V1, hoặc chưa có bằng chứng quan sát. Không đánh đồng chưa thấy với không tồn tại.

## 2. Đối chiếu nghiệp vụ và UX
- Nguồn: [FR](../steadea/04-Functional-Requirements.md), [Roles](../steadea/02-Roles-Permissions.md), [Workflow](../steadea/03-Workflow-State-Machine.md), [Domain](../steadea/05-Domain-Model-ERD.md), [Rules](../steadea/06-Business-Rules.md), [Decision Log](../steadea/14-Decision-Log.md), spec gốc trong sources.
- Đối chiếu toàn bộ nhóm vai trò, formation/amendment, approval, document, portal, result và admin; liệt kê phần không quan sát được. DEC-003 không có customer account/dashboard xuyên case; đánh dấu conflict nếu prototype khác. Kiểm tra phân biệt gửi Case, approval, ký ngoài app, nộp cổng thủ công, xác minh kết quả.
- Mapping từng field (required/show_if, source path, validation, read-only, role, state). Kiểm tra state loading/empty/error/success, need-info, expired link, upload/OCR failure và trường hợp bị block; không khẳng định prototype hỗ trợ nếu chưa thấy.
- Đánh giá visual hierarchy, typography, spacing, component consistency, responsive, accessibility (focus, label, keyboard, contrast nếu đo được), hành vi form và feedback. Tách kiểm tra UX khỏi yêu cầu pháp lý và security enforcement backend.
- Đánh giá mức phù hợp với React + Ant Design baseline; đề xuất dùng lại/tùy biến component; không tự đổi stack hoặc thiết kế lại.

## 3. Deliverables trong thư mục này
| File | Nội dung tối thiểu |
|---|---|
| `analysis.md` | Executive summary, phương pháp, bằng chứng, phạm vi thực tế, ưu/nhược và giới hạn |
| `screen-inventory.md` | UI-ID, tên màn hình, vai trò, route/navigation, trạng thái, evidence, observed/inferred/unverified |
| `user-flows.md` | Flow quan sát được, role và bước, nhánh, transition, điểm dừng; Mermaid nếu hữu ích |
| `ui-requirement-matrix.md` | UI-ID, FR-ID, Rule ID, field path, permission/state, coverage, evidence; cả FR chưa có UI và UI chưa có FR |
| `design-system-review.md` | Tokens/components quan sát được, responsive/accessibility, đề xuất Ant Design, các giới hạn đo |
| `gap-analysis.md` | GAP-ID, bằng chứng, nguồn đối chiếu, loại, severity, impact, đề xuất, owner, trạng thái, quyết định cần duyệt |

Coverage: MATCHED / PARTIAL / CONFLICT / UI_ONLY / NO_UI_OBSERVED / UNVERIFIED / NOT_APPLICABLE. `NO_UI_OBSERVED` không khẳng định thiếu nếu chưa kiểm tra hết. Phân loại gap: business, role/permission, data/validation, flow/state, UX/accessibility, visual, technical feasibility. P0 chặn triển khai hoặc gây sai nghiệp vụ/rủi ro dữ liệu; P1 quan trọng; P2 cải thiện. Severity và phạm vi là đề xuất cần review.

## 4. Review gate
Không sửa prototype, không implement, không đổi quyết định DECIDED, không đưa UI_ONLY vào scope. Báo cáo phần đã kiểm tra và chưa kiểm tra. Nếu không mở được link, ghi blocker và chỉ tạo deliverable có dữ liệu thực, đánh dấu UNVERIFIED cho phần còn lại. Chờ PO/Tech Lead duyệt gap, phạm vi UI và đề xuất trước feature SDD.
