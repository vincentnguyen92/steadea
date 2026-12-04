---
title: "Product Backlog & Traceability"
project: Steadea
version: "0.1"
status: PROPOSAL
source: "Spec v2.0 — 2026-11-26 + system analysis"
---

# Product Backlog & Traceability

Backlog reconstructed from [04-Functional-Requirements](04-Functional-Requirements.md) and [12-WBS-Estimation-Roadmap](12-WBS-Estimation-Roadmap.md). Each item is a capability/story to refine, not a committed sprint ticket. All start TODO. SPEC/DECIDED items are baseline requirements; DESIGN/PROPOSAL require review. Priority P0 for necessary scope/security and PoC; P1 for remaining scope. Workstream dependencies can be partial interfaces, not completion of entire packages. No individual story MD allocation yet; do not sum duplicated WBS estimates.
## Foundation and PoC
| ID | Task | WBS | Acceptance | Priority |
|---|---|---|---|---|
| TASK-16-01 | Inventory inputs and legal gaps | WBS-16 | documented inventory, OPEN owner/date | P0 |
| TASK-16-02 | Document PoC | WBS-16 | POC-DOC evidence and decision | P0 |
| TASK-16-03 | Portal PoC | WBS-16 | POC-PORTAL evidence and permission | P0 |
| TASK-16-04 | OCR benchmark | WBS-16 | POC-OCR result and privacy approval | P0 |
| TASK-17-01 | pnpm monorepo, local Docker, CI | WBS-17 | reproducible build/test | P0 |
| TASK-17-02 | staging/prod, DB migration, private storage | WBS-17 | isolation and secrets review | P0 |
| TASK-17-03 | pg-boss and durable dispatch | WBS-17 | restart/retry/idempotency tests | P0 |

## EPIC-01 — Case Access & Magic Link
Phase: Foundation/Pilot. Dependencies: WBS-17, OPEN-25. Estimate: WBS-01, see WBS file.
| Story ID | FR | Scope | Acceptance test | Status |
|---|---|---|---|---|
| TASK-01-01 | FR-01-01 (SPEC) | Xác nhận email, tạo link riêng từng Case; Sales tạo hộ và gửi link khách. | Email chưa xác nhận không có quyền hồ sơ; link A không đọc Case B. | TODO |
| TASK-01-02 | FR-01-02 (SPEC) | Token ngẫu nhiên ≥32 byte, lưu hash, hết hạn 30 ngày, cấp lại thu hồi cũ; rate limit IP/email. | Token hết hạn/thu hồi không dùng được; kiểm thử rate limit. | TODO |
| TASK-01-03 | FR-01-03 (SPEC) | Khách không có account, chỉ xem sau submit; không tải bộ văn bản. | Không có endpoint khách tải PDF/Word. | TODO |
| TASK-01-04 | FR-01-04 (DESIGN) | Session Case-scoped, revoke session cùng link, token không vào log/referrer. | Test cross-case, replay và revoke. | TODO |

## EPIC-02 — Dynamic Wizard
Phase: Pilot/Formation. Dependencies: WBS-01,03,04,08. Estimate: WBS-02, see WBS file.
| Story ID | FR | Scope | Acceptance test | Status |
|---|---|---|---|---|
| TASK-02-01 | FR-02-01 (SPEC) | Wizard chọn thủ tục, loại hình, câu hỏi theo schema id/type/required/show_if/guide/path. | Nhánh HKD/1TV/2TV+/CTCP hiện đúng câu; hướng dẫn hai cột, mobile gập. | TODO |
| TASK-02-02 | FR-02-02 (SPEC) | Ba phương án tên VN/EN/viết tắt; Ops tra trùng tên thủ công. | Tên riêng, tiền tố và thứ tự được giữ; không gọi AI dịch/tra tên. | TODO |
| TASK-02-03 | FR-02-03 (SPEC) | Địa chỉ 2 cấp, VP ảo HCM/ĐN tự điền theo config; giá 6.600.000đ/năm gồm VAT theo spec. | Dropdown xã đúng tỉnh, địa chỉ ảo lấy đúng config. | TODO |
| TASK-02-04 | FR-02-04 (SPEC) | Thu thập vốn, ngành, quản trị, kế toán, BO, thông tin khác, summary/consent. | Ẩn mục không áp dụng; các field bắt buộc được kiểm tra. | TODO |
| TASK-02-05 | FR-02-05 (SPEC) | Ngành từ bảng, chọn đúng một ngành chính; mô tả ngành chưa có mã để Ops chốt. | Giữ mô tả và nguồn; R08 checkpoint cần duyệt. | TODO |
| TASK-02-06 | FR-02-06 (DESIGN) | Autosave có revision/concurrency check; complex widgets riêng, không generic builder. | Hai phiên sửa cùng version phát hiện conflict. | TODO |
| TASK-02-07 | FR-02-07 (PROPOSAL) | Thông báo xử lý dữ liệu trước upload/OCR thay vì chỉ cuối Wizard. | Chưa có căn cứ phù hợp thì không gửi dữ liệu ra provider. | TODO |

## EPIC-03 — Customer & Company
Phase: Foundation. Dependencies: WBS-17, OPEN-01. Estimate: WBS-03, see WBS file.
| Story ID | FR | Scope | Acceptance test | Status |
|---|---|---|---|---|
| TASK-03-01 | FR-03-01 (DECIDED) | Customer record nội bộ, link case riêng, không account/dashboard khách. | Hai Case cùng email vẫn độc lập quyền truy cập. | TODO |
| TASK-03-02 | FR-03-02 (SPEC) | Company một record; snapshot toàn bộ dữ liệu ĐKDN; dùng lại khi thay đổi. | Hồ sơ mới tham chiếu snapshot đã xác nhận. | TODO |
| TASK-03-03 | FR-03-03 (DESIGN) | Business Entity Proposed/Registered, current_snapshot_id; contact snapshot trên Case. | Sửa Customer không thay đổi lịch sử Case. | TODO |
| TASK-03-04 | FR-03-04 (DESIGN) | Base/Target/Confirmed, snapshot bất biến và provenance. | Approval chưa cập nhật current snapshot; chỉ kết quả xác nhận. | TODO |

## EPIC-04 — Case Management & Workflow
Phase: Foundation/Pilot. Dependencies: WBS-03,17. Estimate: WBS-04, see WBS file.
| Story ID | FR | Scope | Acceptance test | Status |
|---|---|---|---|---|
| TASK-04-01 | FR-04-01 (SPEC) | Hàng chờ lọc status, loại hình, tỉnh, cờ, người phụ trách. | Ops lọc đúng scope; không trả record ngoài quyền. | TODO |
| TASK-04-02 | FR-04-02 (SPEC) | Review dữ liệu/ảnh/cờ; yêu cầu bổ sung đúng trường, gửi email. | Khách chỉ sửa field được mở. | TODO |
| TASK-04-03 | FR-04-03 (DESIGN) | ServiceCase và Filing tách riêng; working draft vs revision bất biến. | Filing cũ không đổi khi draft cập nhật. | TODO |
| TASK-04-04 | FR-04-04 (DESIGN) | Ghi trạng thái ký, submission, return, verifying result, completion. | PortalRun không tự đánh dấu đã nộp. | TODO |
| TASK-04-05 | FR-04-05 (DESIGN) | Guard stale base, prerequisite, partial success. | Filing phụ thuộc chưa đạt điều kiện thì không tiếp tục. | TODO |
| TASK-04-06 | FR-04-06 (SPEC) | Đóng Case, bắt đầu retention 6 tháng. | Closed_at được ghi; purge theo policy đã duyệt. | TODO |

## EPIC-05 — Party & Ownership
Phase: Pilot/Formation. Dependencies: WBS-04. Estimate: WBS-05, see WBS file.
| Story ID | FR | Scope | Acceptance test | Status |
|---|---|---|---|---|
| TASK-05-01 | FR-05-01 (SPEC) | Party cá nhân/tổ chức nhập một lần; role tham chiếu party_id. | Một người nhiều role không nhân bản trong revision. | TODO |
| TASK-05-02 | FR-05-02 (SPEC) | Khai tổ chức góp vốn, NĐDPL, đại diện phần vốn, cơ cấu sở hữu. | Ownership edge tham chiếu node hợp lệ; tỷ lệ ủy quyền lưu riêng. | TODO |
| TASK-05-03 | FR-05-03 (SPEC) | Cảnh báo trùng giấy tờ, chặn chu trình, tổng sở hữu tổ chức ≤100%. | R15 cảnh báo; cycle không được tính. | TODO |
| TASK-05-04 | FR-05-04 (DESIGN) | Party scope theo hồ sơ/snapshot, không master toàn hệ thống. | Update Party không sửa snapshot cũ. | TODO |

## EPIC-06 — OCR & Verification
Phase: Pilot/Formation/Amendment. Dependencies: WBS-16,05, OPEN-02/16. Estimate: WBS-06, see WBS file.
| Story ID | FR | Scope | Acceptance test | Status |
|---|---|---|---|---|
| TASK-06-01 | FR-06-01 (SPEC) | OCR CCCD/VNeID/hộ chiếu/ERC; QR rồi vision, lưu raw kết quả. | Dữ liệu OCR được phân biệt với dữ liệu xác nhận. | TODO |
| TASK-06-02 | FR-06-02 (SPEC) | Đối chiếu QR/vision, kiểm CCCD, ngày cấp/hạn, địa chỉ VNeID chuẩn hóa. | Mismatch vàng, giấy tờ hết hạn đỏ; rule nơi cấp phải duyệt. | TODO |
| TASK-06-03 | FR-06-03 (SPEC) | Khách xác nhận từng field, sửa được; Ops xem ảnh cạnh giá trị và provenance. | Lưu giá trị gốc, người sửa, thời điểm. | TODO |
| TASK-06-04 | FR-06-04 (SPEC) | OCR bất đồng bộ, nhập tay khi lỗi; benchmark ≥98% trên ≥20 bộ ảnh được phép. | Đo đúng trước human confirmation, không dùng dữ liệu thật trái policy. | TODO |
| TASK-06-05 | FR-06-05 (DESIGN) | Provider adapter, job retry/timeout; không tự ghi revision đã duyệt. | Provider lỗi không ngăn nhập tay; retry không tạo duplicate. | TODO |

## EPIC-07 — Beneficial Ownership
Phase: Formation. Dependencies: WBS-05,08, OPEN-13. Estimate: WBS-07, see WBS file.
| Story ID | FR | Scope | Acceptance test | Status |
|---|---|---|---|---|
| TASK-07-01 | FR-07-01 (SPEC) | Duyệt đường sở hữu, nhân tỷ lệ từng đường rồi cộng mọi đường theo cá nhân; ngưỡng 25%. | 25% đạt; 24.999% không đạt theo vốn; 18%+16%=34%. | TODO |
| TASK-07-02 | FR-07-02 (SPEC) | Chủ sở hữu nước ngoài mọi tầng dừng, cycle chặn, listed/state gắn cờ. | R17 dừng; listed/state policy cần pháp lý xác nhận. | TODO |
| TASK-07-03 | FR-07-03 (SPEC) | So computed BO với khai báo; thiếu BO đỏ cho gửi kèm giải thích; quyền chi phối khai riêng. | Kết quả văn bản là declared BO đã Ops duyệt. | TODO |
| TASK-07-04 | FR-07-04 (DESIGN) | Không cắt nhánh chỉ vì từng đường dưới ngưỡng; incomplete ≠ none. | 15%+12%=27%; thiếu dữ liệu báo indeterminate. | TODO |

## EPIC-08 — Business Rules
Phase: Pilot/Formation. Dependencies: WBS-05, OPEN-05/06. Estimate: WBS-08, see WBS file.
| Story ID | FR | Scope | Acceptance test | Status |
|---|---|---|---|---|
| TASK-08-01 | FR-08-01 (SPEC) | Registry R01–R21, rule deterministic, phạm vi, mức, message; R10/R11 sau go-live. | Test từng rule; không dùng AI quyết định pháp lý. | TODO |
| TASK-08-02 | FR-08-02 (SPEC) | Tính tiền bằng chữ, tỷ lệ, số cổ phần, cơ quan, nơi ký, ngày, tên ngành và BO. | R02/R04/R19 đúng; không dùng tỷ lệ làm tròn để quyết định. | TODO |
| TASK-08-03 | FR-08-03 (DESIGN) | Severity độc lập blocking action; checkpoint nhập/gửi/generate/verify/file. | R18 cho gửi kèm lý do nhưng guard duyệt xử lý conflict. | TODO |
| TASK-08-04 | FR-08-04 (DESIGN) | Rule/reference versioning; PASS/FAIL/NOT_APPLICABLE/INDETERMINATE. | Rule mới không silently thay revision đã chốt. | TODO |

## EPIC-09 — Formation
Phase: Pilot/Formation. Dependencies: WBS-02,05,08,11. Estimate: WBS-09, see WBS file.
| Story ID | FR | Scope | Acceptance test | Status |
|---|---|---|---|---|
| TASK-09-01 | FR-09-01 (SPEC) | HKD, TNHH 1TV cá nhân/tổ chức, TNHH 2TV+, CTCP; số lượng theo R01. | Test 1/2/50/51 và CTCP 2/3. | TODO |
| TASK-09-02 | FR-09-02 (SPEC) | Tối đa 2 NĐDPL theo v1, chức danh theo mô hình; nước ngoài chỉ NĐDPL. | Foreign owner dừng, foreign rep không tự dừng. | TODO |
| TASK-09-03 | FR-09-03 (SPEC) | 1TV tổ chức có Chủ tịch hoặc HĐTV; CTCP mô hình đơn giản, R21 cảnh báo. | Mẫu đúng variant, case đặc thù flag. | TODO |
| TASK-09-04 | FR-09-04 (SPEC) | Cấu hình 34 tỉnh, cơ quan nhận, nơi ký, cam kết; HKD cấp xã theo mẫu duyệt. | Không hard-code danh mục chưa duyệt. | TODO |
| TASK-09-05 | FR-09-05 (DESIGN) | Pilot 1TV cá nhân trước, mở rộng trong cùng sản phẩm. | Ba hồ sơ thật theo gate spec. | TODO |

## EPIC-10 — Amendment
Phase: Amendment. Dependencies: WBS-03,04,07,08, OPEN-10/11/12. Estimate: WBS-10, see WBS file.
| Story ID | FR | Scope | Acceptance test | Status |
|---|---|---|---|---|
| TASK-10-01 | FR-10-01 (SPEC) | Import hiện trạng từ snapshot hoặc ERC + điều lệ + danh sách thành viên/cổ đông, xác nhận. | Giữ evidence và base; thiếu dữ liệu không tự suy đoán. | TODO |
| TASK-10-02 | FR-10-02 (SPEC) | Tăng vốn: phần góp thêm, cổ phần, vốn mới, thành viên mới, BO. | R02/R04 và module thành viên nếu áp dụng. | TODO |
| TASK-10-03 | FR-10-03 (SPEC) | Đổi địa chỉ: 2 cấp/VP ảo, điều kiện thuế và cơ quan nhận. | Chờ prerequisite nếu đổi cơ quan thuế; pháp lý duyệt. | TODO |
| TASK-10-04 | FR-10-04 (SPEC) | Đổi ngành: thêm/bỏ, ngành chính. | Còn đúng một ngành chính trước sinh. | TODO |
| TASK-10-05 | FR-10-05 (SPEC) | Thay đổi thành viên 2TV: lý do, bên chuyển/nhận, vốn và giấy tờ hoàn tất. | Số lượng hợp lệ và prerequisite. | TODO |
| TASK-10-06 | FR-10-06 (SPEC) | Thông báo BO công ty trước 01/07/2025 theo spec. | BO đã Ops duyệt; gộp/tách OPEN. | TODO |
| TASK-10-07 | FR-10-07 (SPEC) | Tiếp tục KD trước hạn: ngày và thời gian tạm ngừng đã đăng ký, Filing riêng. | Ngày trước hạn; không gộp. | TODO |
| TASK-10-08 | FR-10-08 (SPEC) | Before/After, authority table, combine/split sequential, hồ sơ con dùng snapshot kết quả trước. | Hai loại thay đổi gộp đúng; phụ thuộc chặn. | TODO |
| TASK-10-09 | FR-10-09 (DESIGN) | Rebase khi base stale, không ghi đè snapshot. | Hai amendment đồng thời phát hiện xung đột. | TODO |

## EPIC-11 — Document Generation
Phase: Pilot/Formation/Amendment. Dependencies: WBS-16,04,08, OPEN-03/04/07. Estimate: WBS-11, see WBS file.
| Story ID | FR | Scope | Acceptance test | Status |
|---|---|---|---|---|
| TASK-11-01 | FR-11-01 (SPEC) | Sinh DOCX từ mẫu có tag, điều kiện, vòng lặp, bảng động; PDF mặc định, ZIP. | Đúng mẫu và toàn bộ văn bản bắt buộc. | TODO |
| TASK-11-02 | FR-11-02 (SPEC) | 1TV 3 variants; tài liệu đại diện phần vốn theo từng người; checklist EN nếu NĐDPL nước ngoài. | Document plan đúng theo case đã duyệt. | TODO |
| TASK-11-03 | FR-11-03 (SPEC) | Trang ký cuối, Times New Roman, format VN, không email liên hệ trong văn bản. | R16/R19/R20 pass, kiểm layout. | TODO |
| TASK-11-04 | FR-11-04 (DESIGN) | Planner, composer, mapper, renderer, converter, validator; DOCX → PDF cùng nguồn. | Filing revision và template versions traceable. | TODO |
| TASK-11-05 | FR-11-05 (SPEC) | Mỗi lần sinh là version mới; Word chỉ ngoại lệ Ops/Admin, lý do ≥20 ký tự, log. | Không xuất Word nếu thiếu lý do; log chỉ thêm. | TODO |
| TASK-11-06 | FR-11-06 (DESIGN) | Generation job bền vững, idempotent, thất bại một tài liệu bắt buộc không finalize. | Retry không duplicate; không approve bộ lỗi. | TODO |
| TASK-11-07 | FR-11-07 (SPEC) | Admin upload/validate/golden set ~10/publish/rollback. | Mẫu chưa publish không dùng production. | TODO |

## EPIC-12 — Ops & Approval
Phase: Pilot/Formation. Dependencies: WBS-04,11, OPEN-08. Estimate: WBS-12, see WBS file.
| Story ID | FR | Scope | Acceptance test | Status |
|---|---|---|---|---|
| TASK-12-01 | FR-12-01 (SPEC) | Ops xử lý cờ, chốt ngành, kiểm tên, sinh và review văn bản. | Mọi sửa trường có nguồn và audit. | TODO |
| TASK-12-02 | FR-12-02 (SPEC) | Team Lead duyệt, Ops xuất Drive đúng cây thư mục và gửi khách ký ngoài app. | Chỉ bộ đã duyệt được bàn giao; không ký điện tử. | TODO |
| TASK-12-03 | FR-12-03 (DESIGN) | Approval gắn đúng DocumentSet; thay đổi trọng yếu invalidate approval/signature. | V2 không kế thừa approval V1. | TODO |
| TASK-12-04 | FR-12-04 (DESIGN) | Track tình trạng ký ngoài app và evidence khi phù hợp. | ReadyToSubmit chỉ khi guard đã đạt. | TODO |
| TASK-12-05 | FR-12-05 (SPEC) | Báo cáo Word exception lọc người, mẫu, lỗi, thời gian; ghi xử lý template. | Không sửa log gốc khi đóng issue. | TODO |

## EPIC-13 — Portal Assistant & Result
Phase: PoC/Pilot/Expansion. Dependencies: WBS-16,04,11, OPEN-09/14. Estimate: WBS-13, see WBS file.
| Story ID | FR | Scope | Acceptance test | Status |
|---|---|---|---|---|
| TASK-13-01 | FR-13-01 (SPEC) | Ops tự login/captcha/chọn thủ tục/nộp; trợ lý điền và đọc lại. | Không bấm Nộp/Lưu, không đọc credential/cookie. | TODO |
| TASK-13-02 | FR-13-02 (SPEC) | Mã dùng một lần 30 phút gắn case/người; versioned mapping và portal_runs. | Replay bị từ chối; log bước và lỗi. | TODO |
| TASK-13-03 | FR-13-03 (SPEC) | Control text/select/radio/checkbox/cascade/table, chờ AJAX. | Không chọn nhầm dropdown; đọc lại dữ liệu. | TODO |
| TASK-13-04 | FR-13-04 (DESIGN) | Page detection fail-safe, extension ứng viên production, bookmarklet PoC. | Sai origin/procedure/step dừng. | TODO |
| TASK-13-05 | FR-13-05 (SPEC) | Checklist file; auto attach chỉ khi PoC đạt. | Manual upload hoạt động. | TODO |
| TASK-13-06 | FR-13-06 (DESIGN) | Read-back normalizer, report match/mismatch/missing/unmapped/unverifiable. | Không đọc được không tính matched; chạy lại không duplicate. | TODO |
| TASK-13-07 | FR-13-07 (DESIGN) | Manual fallback và session scope revision, revoke khi đổi. | Portal hỏng không làm mất Case. | TODO |
| TASK-13-08 | FR-13-08 (SPEC) | Upload ERC mới, OCR đối chiếu target, báo lệch, xác nhận snapshot khi khớp. | Không cập nhật khi chưa xác minh. | TODO |
| TASK-13-09 | FR-13-09 (DESIGN) | SubmissionAttempt riêng và evidence phù hợp thủ tục không cấp ERC. | PortalRun thành công không tự tạo submission thật. | TODO |

## EPIC-14 — Administration
Phase: Foundation/Formation. Dependencies: WBS-17, OPEN-17/19. Estimate: WBS-14, see WBS file.
| Story ID | FR | Scope | Acceptance test | Status |
|---|---|---|---|---|
| TASK-14-01 | FR-14-01 (SPEC) | Quản lý tỉnh, admin units, cơ quan, authorized_filers, pricing, links. | Cấu hình có version và người duyệt. | TODO |
| TASK-14-02 | FR-14-02 (SPEC) | Import Excel ngành v3, lỗi mã 4 số/thiếu tên/trùng, diff, publish. | Case đang điền giữ phiên bản cũ đến Ops update theo policy. | TODO |
| TASK-14-03 | FR-14-03 (SPEC) | Quản lý user và role, template/version, báo cáo Word. | Chỉ role phù hợp được publish/export. | TODO |
| TASK-14-04 | FR-14-04 (DESIGN) | Mapping registry và rule parameter versioned; không eval code tùy ý. | Config invalid bị từ chối. | TODO |

## EPIC-15 — Security & Audit
Phase: All phases. Dependencies: WBS-17, OPEN-01/02/08/20. Estimate: WBS-15, see WBS file.
| Story ID | FR | Scope | Acceptance test | Status |
|---|---|---|---|---|
| TASK-15-01 | FR-15-01 (SPEC) | SSO domain nội bộ; file private, kiểm quyền trước trả; không log PII/secrets. | Test truy cập chéo, revoked staff, file ID guessing. | TODO |
| TASK-15-02 | FR-15-02 (SPEC) | Retention app 6 tháng sau closed; Drive theo chính sách công ty. | Policy riêng snapshot/backup chưa chốt; không purge mù. | TODO |
| TASK-15-03 | FR-15-03 (SPEC) | Staging dữ liệu giả, security review độc lập trước mở khách. | Không có lỗi nghiêm trọng chưa xử lý theo gate. | TODO |
| TASK-15-04 | FR-15-04 (DESIGN) | RBAC + resource scope + workflow guard, threat model, audit append-only trong retention. | Các action trái quyền bị deny kể cả gọi API trực tiếp. | TODO |
| TASK-15-05 | FR-15-05 (DESIGN) | Backup/restore, monitoring, provider privacy review, deletion across copies. | Restore test, log không có PII; retention evidence. | TODO |
| TASK-15-06 | FR-15-06 (PROPOSAL) | Private application storage + Shared Drive archive nếu được duyệt. | Không lưu bản sao ngoài policy; quyền truy cập và xóa nhất quán. | TODO |

## EPIC-18 — Integration / release
| ID | Task | Acceptance |
|---|---|---|
| TASK-18-01 | E2E 1TV vertical slice | synthetic case through confirmed result |
| TASK-18-02 | Real pilot 1TV | 3 real filings per spec gate |
| TASK-18-03 | Formation regression/UAT | ≥2 real cases per type, BO golden tests |
| TASK-18-04 | Amendment regression/UAT | ≥2 real cases per module, one combined |
| TASK-18-05 | Security, load, recovery | approved review/remediation, tested restore |
| TASK-18-06 | Customer release | 5 clean cases via link, PO go-live decision |

## Definition of Ready
Requirement ID, business rule/ADR, actor, input/output, acceptance/negative cases, allowed code scope, dependency and reviewer. If OPEN blocks implementation, mark BLOCKED; no speculative legal logic.
## Definition of Done
Tests pass including permission/negative paths; module boundaries, migration, audit, PII safety; engineer review, docs and acceptance evidence updated; no production release without approval.
