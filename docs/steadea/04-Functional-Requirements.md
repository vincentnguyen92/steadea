---
title: "Functional Requirement Catalog"
project: Steadea
version: "0.1"
status: DESIGN
source: "Spec v2.0 — 2026-11-26 + system analysis"
---

# Functional Requirement Catalog

Catalog tái lập 83 yêu cầu cấp capability/acceptance, theo 15 module của phân tích. ID mới của Knowledge Base; không tuyên bố khôi phục đúng 180 FR trong trao đổi trước. Tách thành user story/task nhỏ hơn ở refinement. SPEC không phải pháp lý đã xác minh. Mọi DESIGN/PROPOSAL phải qua review. Liên kết [06-Business-Rules](06-Business-Rules.md), [12-WBS-Estimation-Roadmap](12-WBS-Estimation-Roadmap.md), [16-Product-Backlog](16-Product-Backlog.md).

## FR-01 — Case Access & Magic Link

Nguồn: SPEC §5 bước 0, §10; WBS-01.

| ID | Status | Requirement | Acceptance criterion |
|---|---|---|---|
| FR-01-01 | SPEC | Xác nhận email, tạo link riêng từng Case; Sales tạo hộ và gửi link khách. | Email chưa xác nhận không có quyền hồ sơ; link A không đọc Case B. |
| FR-01-02 | SPEC | Token ngẫu nhiên ≥32 byte, lưu hash, hết hạn 30 ngày, cấp lại thu hồi cũ; rate limit IP/email. | Token hết hạn/thu hồi không dùng được; kiểm thử rate limit. |
| FR-01-03 | SPEC | Khách không có account, chỉ xem sau submit; không tải bộ văn bản. | Không có endpoint khách tải PDF/Word. |
| FR-01-04 | DESIGN | Session Case-scoped, revoke session cùng link, token không vào log/referrer. | Test cross-case, replay và revoke. |
## FR-02 — Dynamic Wizard

Nguồn: SPEC §4–5, §9b; WBS-02.

| ID | Status | Requirement | Acceptance criterion |
|---|---|---|---|
| FR-02-01 | SPEC | Wizard chọn thủ tục, loại hình, câu hỏi theo schema id/type/required/show_if/guide/path. | Nhánh HKD/1TV/2TV+/CTCP hiện đúng câu; hướng dẫn hai cột, mobile gập. |
| FR-02-02 | SPEC | Ba phương án tên VN/EN/viết tắt; Ops tra trùng tên thủ công. | Tên riêng, tiền tố và thứ tự được giữ; không gọi AI dịch/tra tên. |
| FR-02-03 | SPEC | Địa chỉ 2 cấp, VP ảo HCM/ĐN tự điền theo config; giá 6.600.000đ/năm gồm VAT theo spec. | Dropdown xã đúng tỉnh, địa chỉ ảo lấy đúng config. |
| FR-02-04 | SPEC | Thu thập vốn, ngành, quản trị, kế toán, BO, thông tin khác, summary/consent. | Ẩn mục không áp dụng; các field bắt buộc được kiểm tra. |
| FR-02-05 | SPEC | Ngành từ bảng, chọn đúng một ngành chính; mô tả ngành chưa có mã để Ops chốt. | Giữ mô tả và nguồn; R08 checkpoint cần duyệt. |
| FR-02-06 | DESIGN | Autosave có revision/concurrency check; complex widgets riêng, không generic builder. | Hai phiên sửa cùng version phát hiện conflict. |
| FR-02-07 | PROPOSAL | Thông báo xử lý dữ liệu trước upload/OCR thay vì chỉ cuối Wizard. | Chưa có căn cứ phù hợp thì không gửi dữ liệu ra provider. |
## FR-03 — Customer & Company

Nguồn: SPEC §4, §9b; WBS-03.

| ID | Status | Requirement | Acceptance criterion |
|---|---|---|---|
| FR-03-01 | DECIDED | Customer record nội bộ, link case riêng, không account/dashboard khách. | Hai Case cùng email vẫn độc lập quyền truy cập. |
| FR-03-02 | SPEC | Company một record; snapshot toàn bộ dữ liệu ĐKDN; dùng lại khi thay đổi. | Hồ sơ mới tham chiếu snapshot đã xác nhận. |
| FR-03-03 | DESIGN | Business Entity Proposed/Registered, current_snapshot_id; contact snapshot trên Case. | Sửa Customer không thay đổi lịch sử Case. |
| FR-03-04 | DESIGN | Base/Target/Confirmed, snapshot bất biến và provenance. | Approval chưa cập nhật current snapshot; chỉ kết quả xác nhận. |
## FR-04 — Case Management & Workflow

Nguồn: SPEC §2, §4, §10; WBS-04.

| ID | Status | Requirement | Acceptance criterion |
|---|---|---|---|
| FR-04-01 | SPEC | Hàng chờ lọc status, loại hình, tỉnh, cờ, người phụ trách. | Ops lọc đúng scope; không trả record ngoài quyền. |
| FR-04-02 | SPEC | Review dữ liệu/ảnh/cờ; yêu cầu bổ sung đúng trường, gửi email. | Khách chỉ sửa field được mở. |
| FR-04-03 | DESIGN | ServiceCase và Filing tách riêng; working draft vs revision bất biến. | Filing cũ không đổi khi draft cập nhật. |
| FR-04-04 | DESIGN | Ghi trạng thái ký, submission, return, verifying result, completion. | PortalRun không tự đánh dấu đã nộp. |
| FR-04-05 | DESIGN | Guard stale base, prerequisite, partial success. | Filing phụ thuộc chưa đạt điều kiện thì không tiếp tục. |
| FR-04-06 | SPEC | Đóng Case, bắt đầu retention 6 tháng. | Closed_at được ghi; purge theo policy đã duyệt. |
## FR-05 — Party & Ownership

Nguồn: SPEC §4, §5, §7; WBS-05.

| ID | Status | Requirement | Acceptance criterion |
|---|---|---|---|
| FR-05-01 | SPEC | Party cá nhân/tổ chức nhập một lần; role tham chiếu party_id. | Một người nhiều role không nhân bản trong revision. |
| FR-05-02 | SPEC | Khai tổ chức góp vốn, NĐDPL, đại diện phần vốn, cơ cấu sở hữu. | Ownership edge tham chiếu node hợp lệ; tỷ lệ ủy quyền lưu riêng. |
| FR-05-03 | SPEC | Cảnh báo trùng giấy tờ, chặn chu trình, tổng sở hữu tổ chức ≤100%. | R15 cảnh báo; cycle không được tính. |
| FR-05-04 | DESIGN | Party scope theo hồ sơ/snapshot, không master toàn hệ thống. | Update Party không sửa snapshot cũ. |
## FR-06 — OCR & Verification

Nguồn: SPEC §6; WBS-06.

| ID | Status | Requirement | Acceptance criterion |
|---|---|---|---|
| FR-06-01 | SPEC | OCR CCCD/VNeID/hộ chiếu/ERC; QR rồi vision, lưu raw kết quả. | Dữ liệu OCR được phân biệt với dữ liệu xác nhận. |
| FR-06-02 | SPEC | Đối chiếu QR/vision, kiểm CCCD, ngày cấp/hạn, địa chỉ VNeID chuẩn hóa. | Mismatch vàng, giấy tờ hết hạn đỏ; rule nơi cấp phải duyệt. |
| FR-06-03 | SPEC | Khách xác nhận từng field, sửa được; Ops xem ảnh cạnh giá trị và provenance. | Lưu giá trị gốc, người sửa, thời điểm. |
| FR-06-04 | SPEC | OCR bất đồng bộ, nhập tay khi lỗi; benchmark ≥98% trên ≥20 bộ ảnh được phép. | Đo đúng trước human confirmation, không dùng dữ liệu thật trái policy. |
| FR-06-05 | DESIGN | Provider adapter, job retry/timeout; không tự ghi revision đã duyệt. | Provider lỗi không ngăn nhập tay; retry không tạo duplicate. |
## FR-07 — Beneficial Ownership

Nguồn: SPEC §7; WBS-07.

| ID | Status | Requirement | Acceptance criterion |
|---|---|---|---|
| FR-07-01 | SPEC | Duyệt đường sở hữu, nhân tỷ lệ từng đường rồi cộng mọi đường theo cá nhân; ngưỡng 25%. | 25% đạt; 24.999% không đạt theo vốn; 18%+16%=34%. |
| FR-07-02 | SPEC | Chủ sở hữu nước ngoài mọi tầng dừng, cycle chặn, listed/state gắn cờ. | R17 dừng; listed/state policy cần pháp lý xác nhận. |
| FR-07-03 | SPEC | So computed BO với khai báo; thiếu BO đỏ cho gửi kèm giải thích; quyền chi phối khai riêng. | Kết quả văn bản là declared BO đã Ops duyệt. |
| FR-07-04 | DESIGN | Không cắt nhánh chỉ vì từng đường dưới ngưỡng; incomplete ≠ none. | 15%+12%=27%; thiếu dữ liệu báo indeterminate. |
## FR-08 — Business Rules

Nguồn: SPEC §8; WBS-08.

| ID | Status | Requirement | Acceptance criterion |
|---|---|---|---|
| FR-08-01 | SPEC | Registry R01–R21, rule deterministic, phạm vi, mức, message; R10/R11 sau go-live. | Test từng rule; không dùng AI quyết định pháp lý. |
| FR-08-02 | SPEC | Tính tiền bằng chữ, tỷ lệ, số cổ phần, cơ quan, nơi ký, ngày, tên ngành và BO. | R02/R04/R19 đúng; không dùng tỷ lệ làm tròn để quyết định. |
| FR-08-03 | DESIGN | Severity độc lập blocking action; checkpoint nhập/gửi/generate/verify/file. | R18 cho gửi kèm lý do nhưng guard duyệt xử lý conflict. |
| FR-08-04 | DESIGN | Rule/reference versioning; PASS/FAIL/NOT_APPLICABLE/INDETERMINATE. | Rule mới không silently thay revision đã chốt. |
## FR-09 — Formation

Nguồn: SPEC §1, §5, §9; WBS-09.

| ID | Status | Requirement | Acceptance criterion |
|---|---|---|---|
| FR-09-01 | SPEC | HKD, TNHH 1TV cá nhân/tổ chức, TNHH 2TV+, CTCP; số lượng theo R01. | Test 1/2/50/51 và CTCP 2/3. |
| FR-09-02 | SPEC | Tối đa 2 NĐDPL theo v1, chức danh theo mô hình; nước ngoài chỉ NĐDPL. | Foreign owner dừng, foreign rep không tự dừng. |
| FR-09-03 | SPEC | 1TV tổ chức có Chủ tịch hoặc HĐTV; CTCP mô hình đơn giản, R21 cảnh báo. | Mẫu đúng variant, case đặc thù flag. |
| FR-09-04 | SPEC | Cấu hình 34 tỉnh, cơ quan nhận, nơi ký, cam kết; HKD cấp xã theo mẫu duyệt. | Không hard-code danh mục chưa duyệt. |
| FR-09-05 | DESIGN | Pilot 1TV cá nhân trước, mở rộng trong cùng sản phẩm. | Ba hồ sơ thật theo gate spec. |
## FR-10 — Amendment

Nguồn: SPEC §9b; WBS-10.

| ID | Status | Requirement | Acceptance criterion |
|---|---|---|---|
| FR-10-01 | SPEC | Import hiện trạng từ snapshot hoặc ERC + điều lệ + danh sách thành viên/cổ đông, xác nhận. | Giữ evidence và base; thiếu dữ liệu không tự suy đoán. |
| FR-10-02 | SPEC | Tăng vốn: phần góp thêm, cổ phần, vốn mới, thành viên mới, BO. | R02/R04 và module thành viên nếu áp dụng. |
| FR-10-03 | SPEC | Đổi địa chỉ: 2 cấp/VP ảo, điều kiện thuế và cơ quan nhận. | Chờ prerequisite nếu đổi cơ quan thuế; pháp lý duyệt. |
| FR-10-04 | SPEC | Đổi ngành: thêm/bỏ, ngành chính. | Còn đúng một ngành chính trước sinh. |
| FR-10-05 | SPEC | Thay đổi thành viên 2TV: lý do, bên chuyển/nhận, vốn và giấy tờ hoàn tất. | Số lượng hợp lệ và prerequisite. |
| FR-10-06 | SPEC | Thông báo BO công ty trước 01/07/2025 theo spec. | BO đã Ops duyệt; gộp/tách OPEN. |
| FR-10-07 | SPEC | Tiếp tục KD trước hạn: ngày và thời gian tạm ngừng đã đăng ký, Filing riêng. | Ngày trước hạn; không gộp. |
| FR-10-08 | SPEC | Before/After, authority table, combine/split sequential, hồ sơ con dùng snapshot kết quả trước. | Hai loại thay đổi gộp đúng; phụ thuộc chặn. |
| FR-10-09 | DESIGN | Rebase khi base stale, không ghi đè snapshot. | Hai amendment đồng thời phát hiện xung đột. |
## FR-11 — Document Generation

Nguồn: SPEC §9, §9b; WBS-11.

| ID | Status | Requirement | Acceptance criterion |
|---|---|---|---|
| FR-11-01 | SPEC | Sinh DOCX từ mẫu có tag, điều kiện, vòng lặp, bảng động; PDF mặc định, ZIP. | Đúng mẫu và toàn bộ văn bản bắt buộc. |
| FR-11-02 | SPEC | 1TV 3 variants; tài liệu đại diện phần vốn theo từng người; checklist EN nếu NĐDPL nước ngoài. | Document plan đúng theo case đã duyệt. |
| FR-11-03 | SPEC | Trang ký cuối, Times New Roman, format VN, không email liên hệ trong văn bản. | R16/R19/R20 pass, kiểm layout. |
| FR-11-04 | DESIGN | Planner, composer, mapper, renderer, converter, validator; DOCX → PDF cùng nguồn. | Filing revision và template versions traceable. |
| FR-11-05 | SPEC | Mỗi lần sinh là version mới; Word chỉ ngoại lệ Ops/Admin, lý do ≥20 ký tự, log. | Không xuất Word nếu thiếu lý do; log chỉ thêm. |
| FR-11-06 | DESIGN | Generation job bền vững, idempotent, thất bại một tài liệu bắt buộc không finalize. | Retry không duplicate; không approve bộ lỗi. |
| FR-11-07 | SPEC | Admin upload/validate/golden set ~10/publish/rollback. | Mẫu chưa publish không dùng production. |
## FR-12 — Ops & Approval

Nguồn: SPEC §2, §9–10; WBS-12.

| ID | Status | Requirement | Acceptance criterion |
|---|---|---|---|
| FR-12-01 | SPEC | Ops xử lý cờ, chốt ngành, kiểm tên, sinh và review văn bản. | Mọi sửa trường có nguồn và audit. |
| FR-12-02 | SPEC | Team Lead duyệt, Ops xuất Drive đúng cây thư mục và gửi khách ký ngoài app. | Chỉ bộ đã duyệt được bàn giao; không ký điện tử. |
| FR-12-03 | DESIGN | Approval gắn đúng DocumentSet; thay đổi trọng yếu invalidate approval/signature. | V2 không kế thừa approval V1. |
| FR-12-04 | DESIGN | Track tình trạng ký ngoài app và evidence khi phù hợp. | ReadyToSubmit chỉ khi guard đã đạt. |
| FR-12-05 | SPEC | Báo cáo Word exception lọc người, mẫu, lỗi, thời gian; ghi xử lý template. | Không sửa log gốc khi đóng issue. |
## FR-13 — Portal Assistant & Result

Nguồn: SPEC §9c, §4; WBS-13.

| ID | Status | Requirement | Acceptance criterion |
|---|---|---|---|
| FR-13-01 | SPEC | Ops tự login/captcha/chọn thủ tục/nộp; trợ lý điền và đọc lại. | Không bấm Nộp/Lưu, không đọc credential/cookie. |
| FR-13-02 | SPEC | Mã dùng một lần 30 phút gắn case/người; versioned mapping và portal_runs. | Replay bị từ chối; log bước và lỗi. |
| FR-13-03 | SPEC | Control text/select/radio/checkbox/cascade/table, chờ AJAX. | Không chọn nhầm dropdown; đọc lại dữ liệu. |
| FR-13-04 | DESIGN | Page detection fail-safe, extension ứng viên production, bookmarklet PoC. | Sai origin/procedure/step dừng. |
| FR-13-05 | SPEC | Checklist file; auto attach chỉ khi PoC đạt. | Manual upload hoạt động. |
| FR-13-06 | DESIGN | Read-back normalizer, report match/mismatch/missing/unmapped/unverifiable. | Không đọc được không tính matched; chạy lại không duplicate. |
| FR-13-07 | DESIGN | Manual fallback và session scope revision, revoke khi đổi. | Portal hỏng không làm mất Case. |
| FR-13-08 | SPEC | Upload ERC mới, OCR đối chiếu target, báo lệch, xác nhận snapshot khi khớp. | Không cập nhật khi chưa xác minh. |
| FR-13-09 | DESIGN | SubmissionAttempt riêng và evidence phù hợp thủ tục không cấp ERC. | PortalRun thành công không tự tạo submission thật. |
## FR-14 — Administration

Nguồn: SPEC §4, §9–10; WBS-14.

| ID | Status | Requirement | Acceptance criterion |
|---|---|---|---|
| FR-14-01 | SPEC | Quản lý tỉnh, admin units, cơ quan, authorized_filers, pricing, links. | Cấu hình có version và người duyệt. |
| FR-14-02 | SPEC | Import Excel ngành v3, lỗi mã 4 số/thiếu tên/trùng, diff, publish. | Case đang điền giữ phiên bản cũ đến Ops update theo policy. |
| FR-14-03 | SPEC | Quản lý user và role, template/version, báo cáo Word. | Chỉ role phù hợp được publish/export. |
| FR-14-04 | DESIGN | Mapping registry và rule parameter versioned; không eval code tùy ý. | Config invalid bị từ chối. |
## FR-15 — Security & Audit

Nguồn: SPEC §6, §9c, §10–11; WBS-15.

| ID | Status | Requirement | Acceptance criterion |
|---|---|---|---|
| FR-15-01 | SPEC | SSO domain nội bộ; file private, kiểm quyền trước trả; không log PII/secrets. | Test truy cập chéo, revoked staff, file ID guessing. |
| FR-15-02 | SPEC | Retention app 6 tháng sau closed; Drive theo chính sách công ty. | Policy riêng snapshot/backup chưa chốt; không purge mù. |
| FR-15-03 | SPEC | Staging dữ liệu giả, security review độc lập trước mở khách. | Không có lỗi nghiêm trọng chưa xử lý theo gate. |
| FR-15-04 | DESIGN | RBAC + resource scope + workflow guard, threat model, audit append-only trong retention. | Các action trái quyền bị deny kể cả gọi API trực tiếp. |
| FR-15-05 | DESIGN | Backup/restore, monitoring, provider privacy review, deletion across copies. | Restore test, log không có PII; retention evidence. |
| FR-15-06 | PROPOSAL | Private application storage + Shared Drive archive nếu được duyệt. | Không lưu bản sao ngoài policy; quyền truy cập và xóa nhất quán. |
