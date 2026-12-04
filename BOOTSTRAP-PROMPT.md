# STEADEA — Bootstrap SDD & UI/UX Double Check

Repository greenfield đã có `CLAUDE.md` tại root, Knowledge Base, spec gốc và link UI/UX. Sử dụng obra/superpowers đã cài đặt. Mục tiêu phiên này: xác minh đầu vào, audit toàn bộ UI/UX, chuẩn bị Phase 0 và SDD; chưa implement.

## 1. Context & consistency
Đọc `CLAUDE.md`, `docs/steadea/00-Project-Overview.md`, Decision Log, OPEN list, FR, Rules, Domain Model, Workflow, Roles, backlog và tài liệu liên quan. Đối chiếu spec gốc trong `docs/steadea/sources/`. Kiểm tra các Superpowers skills thực tế đang có và tuân thủ workflow của chúng.

Giữ DEC-001/002/003 = B/B/B và DEC-004 = Stack B (React/Vite + NestJS + PostgreSQL/Prisma + pg-boss); PoC/ADR còn mở phải review. Phân biệt SPEC, DECIDED, DESIGN, PROPOSAL, OPEN; không tự giải quyết nghiệp vụ chưa chốt. Sử dụng ID FR/TASK hiện có trong KB, không tự ghi đè baseline. Ghi mâu thuẫn và blocker.

## 2. UI/UX Double Check — toàn bộ màn hình
Mở Claude Artifact tại `docs/ui-ux/REFERENCE.md` bằng khả năng truy cập của bạn và thực hiện `docs/ui-ux/AUDIT-PROTOCOL.md`.

- Đây là tập màn hình UI/UX, không mặc định chỉ Customer Wizard và không mặc định bao phủ toàn bộ sản phẩm. Khảo sát toàn bộ màn hình, menu, tab, vai trò, nhánh, modal và UI states có thể truy cập an toàn. Chỉ ghi nhận phạm vi đã quan sát.
- Đối chiếu với SPEC, DECIDED, FR, R01–R21, Role/Permission, State Machine và Domain Model. Mapping từng màn hình/field/action; phân biệt gửi hồ sơ vào Steadea và nộp thủ tục trên Cổng ĐKDN.
- Kiểm tra cả hai chiều: requirement chưa có UI quan sát được, UI chưa có requirement, thiếu trạng thái/nhánh, sai validation, sai role/state, mâu thuẫn scope. Không tự bổ sung chức năng; phân loại gap và đề xuất xử lý theo mức ưu tiên.
- Đánh giá UX: navigation, visual hierarchy, typography, spacing, component consistency, responsive, accessibility, lỗi/loading/empty/success. Đề xuất tái sử dụng component với Ant Design baseline. Phân biệt điều thấy được, interaction đã thử và suy luận; UI mock không chứng minh backend hoạt động.
- Nếu không mở được link hoặc có nhánh không kiểm tra được, ghi blocker/UNVERIFIED, không suy đoán. Không nhập dữ liệu thật, không thao tác nộp/lưu trên cổng hoặc thay đổi artifact.

Lưu kết quả audit trong `docs/ui-ux/`: `analysis.md`, `screen-inventory.md`, `user-flows.md`, `ui-requirement-matrix.md`, `design-system-review.md`, `gap-analysis.md`. Tuân thủ schema/coverage trong audit protocol; không tạo kết quả giả nếu thiếu bằng chứng.

## 3. Phase 0 & SDD preparation
Rà soát cấu trúc repo, module boundary, dependencies và backlog. Đề xuất thứ tự Document PoC, Portal PoC, OCR benchmark và foundation; mỗi PoC có input, phạm vi, test/acceptance gate, evidence, owner, blocker. Lập feature dependency map; đề xuất feature đầu tiên để chạy brainstorming → design spec → writing-plans theo Superpowers sau khi được duyệt. Không brainstorming lại quyết định đã chốt nếu không có mâu thuẫn.

Lưu `docs/discovery/context-summary.md`, `consistency-report.md`, `open-blockers.md`, `feature-dependency-map.md`, `phase-0-proposal.md`. Đề xuất cập nhật CLAUDE.md nếu cần, không sao chép skills. Dùng `docs/superpowers/specs/` và `docs/superpowers/plans/` về sau, hoặc ghi nhận đường dẫn do skill cấu hình.

## Constraints & stop condition
Chưa implement, scaffold framework/cài dependencies, chạy PoC thật, deploy hay commit/push nếu chưa được phép. Không dùng PII thật/secrets trong repo/prompt/test, không tự chốt pháp lý, không sửa prototype, không mở rộng scope và không tuyên bố đã kiểm tra điều chưa thực hiện.

Kết thúc bằng báo cáo phạm vi UI thực tế, màn hình/flow đã kiểm tra, gap ưu tiên, blocker, deliverables, quyết định cần PO/Tech Lead duyệt và đề xuất công việc kế tiếp. Dừng ở bootstrap review; chờ phê duyệt trước feature SDD hoặc PoC implementation.
