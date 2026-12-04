# Steadea — UI/UX Artifact reference

Status: USER-SUPPLIED REFERENCE / COVERAGE UNVERIFIED. Người dùng đính chính: Artifact là tập các màn hình UI/UX, không giới hạn mặc định ở luồng Customer Wizard. Phạm vi thực tế phải được kiểm tra; không khẳng định đã bao phủ toàn bộ sản phẩm.

[Claude Artifact — Steadea UI/UX](https://claude.ai/artifact/8nZRCQeRLUUxRr9zm5pdRH?sk=OP3I_PLsXYJ8Wipb4vdg4w#play-b03210cdb867)

## Audit scope
Mở link bằng khả năng truy cập của Claude Code. Khảo sát toàn bộ màn hình, menu, tab, route, modal, trạng thái, vai trò và nhánh có thể truy cập an toàn. Kiểm tra Customer, Sales, Ops, Team Lead, Admin, Company, Formation, Amendment, Document Review, Portal Assistant nếu xuất hiện; không giả định bất kỳ nhóm nào có hoặc không có. Phân biệt giao diện Steadea với giao diện cổng nhà nước, và gửi Case với nộp thủ tục chính thức.

Đối chiếu spec gốc, FR, rules, roles, workflow, data model và backlog. Ghi nhận bằng chứng màn hình/step/đường dẫn nội bộ hoặc ảnh đã loại dữ liệu nhạy cảm; phân biệt quan sát, suy luận và chưa kiểm tra. Mock data, nút không hoạt động hoặc màn hình tĩnh không chứng minh chức năng backend. Không tự thêm scope, tự xác minh pháp lý, hoặc chép prototype thành code production.

Chi tiết tiêu chí và deliverables: [UI/UX Audit Protocol](AUDIT-PROTOCOL.md). Link có tham số chia sẻ: giữ private, không lặp lại trong log/báo cáo công khai. Không nhập dữ liệu thật hoặc thực hiện hành động có tác động bên ngoài.
