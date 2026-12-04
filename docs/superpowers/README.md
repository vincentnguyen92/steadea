# Superpowers SDD

User sử dụng [obra/superpowers](https://github.com/obra/superpowers). Dùng skills đã cài đặt trong Claude Code, không vendor plugin vào repository hoặc tự tái tạo workflow. Project KB là nguồn baseline; feature-level specs và plans là kết quả SDD sau khi được duyệt.

- `specs/`: feature design specifications.
- `plans/`: implementation plans đã được review hoặc có trạng thái rõ ràng.
- Nếu phiên bản skill cấu hình đường dẫn khác, ghi nhận và thống nhất trước khi chuyển file. Không tự chạy implementation trong bootstrap.

Mỗi spec/plan liên kết FR/TASK/Rule/ADR, nêu OPEN, acceptance tests, dependency và phạm vi UI nếu liên quan. Tuân thủ skill thực tế, TDD/review/verification và human approval gates.
