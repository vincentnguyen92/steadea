---
title: "Business Rules & Decision Tables"
project: Steadea
version: "0.1"
status: DESIGN
source: "Spec v2.0 — 2026-11-26 + system analysis"
---

# Business Rules & Decision Tables

Nguồn SPEC §6–8, §9b. Rule registry deterministic; Trang/Legal duyệt quy tắc pháp lý trước code. R10/R11 sau go-live. Không coi bảng dưới là tư vấn pháp luật hiện hành.

| ID | Rule theo SPEC | Severity | Checkpoint đề xuất |
|---|---|---|---|
| R01 | HKD/1TV=1; 2TV+ 2–50; CTCP ≥3 sáng lập | Đỏ | Step, submit, generate |
| R02 | Tổng vốn góp bằng vốn điều lệ | Đỏ | Step, submit, generate |
| R03 | Mức vốn cấu hình, khuyến nghị hiện 50 triệu | Vàng | Step, submit |
| R04 | CTCP vốn góp từng cổ đông chia hết mệnh giá | Đỏ | Step, generate |
| R05 | Tiền tố tên khớp loại hình | Đỏ | Step, generate |
| R06 | Đuôi tên EN khớp; Ops kiểm dịch | Vàng | Step, review |
| R07 | Xã/phường thuộc đúng tỉnh, danh mục 2 cấp | Đỏ | Step, generate |
| R08 | Đúng một ngành chính và mã 4 số hợp lệ/đã Ops duyệt | Đỏ | Step, generate; submit ngoại lệ OPEN |
| R09 | 8299 có chi tiết loại trừ, không ghi xuất nhập khẩu làm ngành | Vàng | Review |
| R10 | 6619 và mã thuộc thẩm quyền khác | Vàng | Sau go-live |
| R11 | Ngành kinh doanh có điều kiện | Vàng | Sau go-live |
| R12 | Chức danh NĐDPL khớp mô hình | Đỏ | Step, generate |
| R13 | NĐDPL ≥18 tuổi, giấy tờ còn hạn | Đỏ | Step, generate |
| R14 | Đủ thông tin kế toán trưởng, trừ HKD | Đỏ | Step, generate |
| R15 | Trùng số giấy tờ Party → đề nghị gộp | Vàng | Data change, review |
| R16 | Email khách không xuất hiện trong văn bản | Đỏ | After generation |
| R17 | Chủ sở hữu nước ngoài mọi tầng | Dừng | All relevant checkpoints |
| R18 | BO lệch | Đỏ cho gửi kèm giải thích | Submit, review, generate |
| R19 | Vốn số/chữ khớp trong file | Đỏ | After generation |
| R20 | Không tag chưa render hoặc ô trống | Đỏ | After generation |
| R21 | CTCP ≥11 cổ đông hoặc tổ chức sở hữu từ 50% theo wording spec → BKS | Vàng | Review, legal confirm |

## Execution policy (DESIGN)
Eligibility, Validation, Calculation, Decision, Document, Workflow rules. Result PASS/FAIL/NOT_APPLICABLE/INDETERMINATE. Severity không đồng nhất blocking action; R18 có thể submit với giải thích, cần xử lý trước generate/approve theo policy. R08 khi chưa mã ngành cần PO duyệt ngoại lệ submit. Backend là nguồn quyết định. Checkpoints ON_DATA_CHANGE, ON_STEP_EXIT, ON_CUSTOMER_SUBMIT, BEFORE_GENERATION, AFTER_GENERATION, BEFORE_FILING. Rule id/version, scope, parameters, message, blocking_actions; không generic DSL/eval. Config version có published_at và effective_from; quy định chuyển tiếp cần legal approval.

## Derived data
Money dùng integer/decimal chính xác; tổng vốn = sum contribution; tỷ lệ = contribution / total; số cổ phần = amount / par value (integer); chuyển số thành chữ; làm tròn chỉ hiển thị. Cơ quan nhận/nơi ký/ngày lập, prefix tên, tên ngành và cam kết tỉnh từ config đã duyệt. Default vốn bằng tiền VNĐ, 90 ngày, mệnh giá 10.000 theo SPEC §5 (chỉ mặc định, không kết luận pháp lý).

## BO algorithm
Graph holder→target, DAG. Effective(P) = tổng tích tỷ lệ trên mọi đường P đến root. Ví dụ 60%×30% + 40%×40% + 10%=44%; 15%+12%=27%, không prune từng nhánh dưới 25%. Threshold config ≥25%. Tính đường dẫn để giải thích. Chu trình lỗi; incoming sum >100% lỗi; thiếu cấu trúc → incomplete; listed/state dừng gắn vàng (chờ pháp lý); foreign any tier → R17. Không đạt ngưỡng vẫn có thể BO qua quyền chi phối.

| Computed | Declared | Action |
|---|---|---|
| ≥25% | Có | Khớp sở hữu |
| ≥25% | Không | Đỏ, giải thích, vẫn gửi |
| <25% | Có | Hỏi quyền chi phối; giữ nếu có |
| Bất kỳ | Không tick không ai khác chi phối | Yêu cầu khai người chi phối |
| Incomplete | Bất kỳ | Vàng, Ops bổ sung; không kết luận none |

Danh sách cuối đưa vào hồ sơ = khách khai sau Ops duyệt, không tự thay bằng computed. Rounding không dùng để so threshold. Test TC-BO-01 25%; 02 24.999%; 03 50%×50%; 04 nhiều path 34%; 05 cycle; 06 >100%; 07 incomplete; 08 control; 09 missing declared; 10 foreign tầng 3. Test R01 HKD/1TV 1 vs 2, 2TV 1/2/50/51, CTCP 2/3.

## Amendment decision table (SPEC draft)
| Module | Data & prerequisite | Riêng / dependency |
|---|---|---|
| Capital increase | Vốn mới, góp thêm, thời hạn, cổ phần | Thành viên mới kéo module member nếu áp dụng; tính BO; CTCP HĐQT nếu được giao |
| Address change | Địa chỉ 2 cấp, VP ảo | Đổi cơ quan thuế: hoàn tất việc với cơ quan cũ; cơ quan nhận khác tỉnh cần duyệt |
| Industry change | Add/remove/main | Còn 1 ngành chính |
| Member change LLC2 | Lý do, bên chuyển/nhận, vốn | Giấy tờ hoàn tất, danh sách thành viên/BO, số lượng hợp lệ |
| BO notice | Công ty trước 01/07/2025 theo spec | CTCP thêm danh sách xác định BO; gộp/tách OPEN |
| Resumption | Ngày tạm ngừng và tiếp tục | Trước hạn, Filing riêng |

4 module đầu mặc định gộp theo bảng nháp, chỉ khi đúng entity eligibility. Resumption luôn riêng; BO với module khác chưa chốt. Quan hệ COMBINABLE / SEPARATE / DEPENDS_ON / REQUIRES_MODULE. Lập kế hoạch thứ tự rồi chốt target từng Filing sau kết quả trước. Không suy ra mọi tổ hợp pairwise đều hợp lệ.

## Authority (SPEC draft, chưa legal sign-off)
| Entity | Decision document/body | Application signer |
|---|---|---|
| LLC1 individual | Quyết định CSH | NĐDPL |
| LLC1 organization | Quyết định CSH do đại diện CSH ký | NĐDPL |
| LLC2 | Nghị quyết + biên bản HĐTV | NĐDPL |
| JSC | Nghị quyết + biên bản ĐHĐCĐ; có thể thêm HĐQT | NĐDPL |

Thẩm quyền theo điều lệ và từng thay đổi cần duyệt. Không gộp nghị quyết khác thẩm quyền chỉ vì cùng Filing. Điều lệ sửa đổi, mẫu đơn đăng ký/thông báo và cơ quan tiếp nhận là OPEN. Mọi hồ sơ bị trả là issue để phân tích; không tự chuyển thành rule. Xem [07-Document-Generation](07-Document-Generation.md), [13-Open-Questions](13-Open-Questions.md).
