# Steadea — SDD-ready repository v0.3

Repository skeleton, chưa có source code ứng dụng. Không có dependency lockfile, framework, secrets hoặc Git history. Dùng private repository vì có tài liệu nội bộ và link prototype.

## Bắt đầu
1. Giải nén ZIP và mở terminal trong thư mục `Steadea-Repository` (hoặc đổi tên thành `steadea`). Nếu đã có repository, merge tài liệu cẩn thận, không ghi đè source hiện có.
2. `git init` nếu cần tạo repo mới; không bắt buộc nếu đã có Git. Kiểm tra private visibility và tài liệu trước khi commit/push.
3. Mở Claude Code từ thư mục root, với Superpowers đã cài đặt. Root `CLAUDE.md` có nội dung sẵn; không cần tạo lại.
4. Copy toàn bộ [BOOTSTRAP-PROMPT.md](BOOTSTRAP-PROMPT.md) vào Claude Code. Chỉ phân tích/chuẩn bị SDD, không implement. Review kết quả trước khi duyệt Phase 0.

## Tài liệu
- [Project Knowledge Base](docs/steadea/00-Project-Overview.md): 17 tài liệu phân tích v0.1, FR catalog 83 capability, WBS và backlog.
- [UI/UX reference](docs/ui-ux/REFERENCE.md) và [Audit protocol](docs/ui-ux/AUDIT-PROTOCOL.md): tập màn hình UI/UX cần audit toàn bộ; coverage chưa xác minh.
- [Superpowers](docs/superpowers/README.md): nơi lưu feature specs/plans.
- [Discovery outputs](docs/discovery/README.md): nơi Claude Code lưu kết quả bootstrap.
- `docs/steadea/sources/`: DOCX gốc và bản text extract, không xác minh pháp lý độc lập.

## Baseline và giới hạn
Stack B được chọn; PoC DOCX/PDF, OCR và Portal Assistant chưa chạy. 8 tuần pilot / 18–24 tuần Full V1 là proposal, không phải cam kết. Các thư mục apps/packages/database/infrastructure/tests là placeholder `.gitkeep` để định hướng, được điều chỉnh sau thiết kế được duyệt. Gói v0.3 cập nhật repository, bootstrap và quy trình UI/UX audit, không tái lập FR/WBS hoặc giải quyết OPEN. Không có dữ liệu test định danh thật. Không đưa credentials vào repo.
