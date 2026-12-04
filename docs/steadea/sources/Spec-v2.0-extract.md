# Spec v2.0 — source text extract

> Trích văn bản từ DOCX gốc ngày 26/11/2026. Bảng được chuyển thành các dòng phân cách bằng dấu |, không tái tạo ảnh/sơ đồ hoặc layout. Nội dung nguồn có thể khác baseline đã chốt. Đối chiếu file DOCX gốc khi cần.

Spec v2.0 – Hệ thống hồ sơ đăng ký doanh nghiệp (Steadea): thành lập, thay đổi, nộp cổng
Nov 26, 2026 · @Someone · Nội bộ, bảo mật
1. Mục tiêu và phạm vi
Xây mới một web app: khách (hoặc sales) điền wizard, hệ thống tự sinh bộ hồ sơ thành lập hoặc thay đổi nội dung ĐKDN dạng PDF (xuất Word là ngoại lệ, bắt buộc ghi lý do và lưu log người thao tác), đội nội bộ review và gửi khách ký qua email. Khi nộp, trợ lý nộp cổng điền dữ liệu từ hệ thống lên Cổng ĐKDN; người chỉ đăng nhập, giải captcha, kiểm và bấm nộp. Một sản phẩm duy nhất, một lõi dữ liệu cho cả 3 phần.
Trong phạm vi v1
Thành lập 4 loại hình: Hộ kinh doanh, Công ty TNHH 1TV, Công ty TNHH 2TV trở lên, Công ty cổ phần.
Thay đổi nội dung ĐKDN (sửa ERC), v1 gồm 6 loại đã có template: tăng vốn điều lệ; đổi địa chỉ trụ sở; đổi ngành nghề; thay đổi thành viên TNHH 2TV; thông báo chủ sở hữu hưởng lợi (công ty thành lập trước 01/07/2025); tiếp tục kinh doanh trước thời hạn. Nhiều loại trong 1 hồ sơ (mục 9b).
Trợ lý nộp cổng: điền tự động và đối chiếu dữ liệu trên dangkyquamang.dkkd.gov.vn cho cả form thành lập và form thay đổi (mục 9c).
Toàn quốc (34 tỉnh/thành), cấu hình riêng theo tỉnh.
OCR giấy tờ: CCCD, VNeID, hộ chiếu, ERC (của tổ chức góp vốn và của chính công ty khi sửa ERC).
Truy chủ sở hữu hưởng lợi đến cá nhân cuối cùng + conflict check.
Sinh hồ sơ PDF từ template (Word là ngoại lệ có log), quản trị template và bảng ngành nghề.
Màn hình ops để review, gắn cờ, xuất Drive, nộp cổng.
Ngoài phạm vi v1
IRC/FDI (có nhà đầu tư nước ngoài), chi nhánh, văn phòng đại diện, địa điểm kinh doanh, giải thể, tạm ngừng.
Các loại thay đổi chưa có template (đổi tên, đổi người đại diện theo pháp luật, giảm vốn, đổi chủ sở hữu 1TV, thay đổi cổ đông...): thêm dần theo module khi Trang gửi template.
Khách tải hồ sơ về: hồ sơ chỉ trả về nội bộ.
Ký điện tử; tự đăng nhập, tự giải captcha hay tự bấm Nộp trên Cổng ĐKDN.
Sửa tay file Word thay cho sửa dữ liệu/template (xuất Word chỉ là ngoại lệ có lý do và log, xem mục 9).
Quyết định đã chốt
# | Chủ đề | Quyết định
1 | Thương hiệu | Form khách thấy mang tên Steadea; app không công bố, chỉ là chỗ thu thập thông tin. Pháp nhân: Công ty cổ phần Steadea; domain steadea.com (đã mua); chính sách bảo mật có sẵn
2 | Đăng nhập khách | Không đăng nhập. Khách nhập email → email xác nhận → link riêng cho hồ sơ
3 | Địa bàn | Toàn quốc; danh sách cơ quan ĐKKD 34 tỉnh do Claude research, Trang duyệt
4 | Hộ kinh doanh | Làm ngay giai đoạn 1
5 | Người nước ngoài | Chỉ làm người đại diện: đi qua tool. Có chủ sở hữu nước ngoài: popup + link book consult free 15 phút (Google Calendar, mỗi ngày 2 slot 11h và 14h)
6 | Chủ sở hữu hưởng lợi | Ngưỡng 25%, truy tới cá nhân cuối cùng, khách tick thêm "xác nhận không ai khác có quyền chi phối", nếu không tick thì hiện ra chỗ cho khách kê khai cá nhân có quyền chi phối. Báo đỏ vẫn cho gửi kèm giải thích, gắn cờ đỏ cho ops
7 | Kế toán | Chỉ thông tin kế toán trưởng. Thuế GTGT mặc định khấu trừ, dòng đỏ: Nếu công ty dùng phương pháp trực tiếp cho thuế GTGT thì liên hệ tư vấn riêng. Có nút bấm nảy lên popup tư vấn → màn hình chat với người thật (không phải chat AI)
8 | Người được ủy quyền nộp hồ sơ | Danh sách nhân sự cố định, code cứng tại từng thời điểm; admin nhập/sửa danh sách trên màn hình admin
9 | Giá | Hiện giá trong wizard chỗ địa chỉ: văn phòng ảo 6.600.000đ/năm. Nếu khách tick văn phòng ảo Đà Nẵng hay HCM thì tự điền địa chỉ của mình, không cần khách nhập. Launch kit đã bao gồm
10 | Sửa hồ sơ | Chỉ sửa trên dữ liệu rồi sinh lại; mặc định xuất PDF; muốn xuất Word phải ghi lý do sai ở đâu, hệ thống lưu log người thao tác để truy tới cá nhân; lỗi chung thì sửa template, không sửa từng case
11 | Bảng ngành | v3 là bản mới nhất; cập nhật hàng tuần nên phải có chỗ cho ops sửa. Cách ghi tên ngành dùng chung toàn quốc
12 | Template | Sửa hàng tuần giai đoạn đầu, sau ổn định sửa hàng quý; Trang chỉnh template theo yêu cầu kỹ thuật
13 | Mô hình CTCP | Mô hình đơn giản nhất: ĐHĐCĐ – HĐQT – Giám đốc/Tổng giám đốc, không Ban kiểm soát. Trường hợp luật bắt buộc có BKS thì báo vàng, ops xử lý tay
14 | Hạ tầng | Cloudflare (chạy app), Supabase (database), Google Shared Drive (file), Gmail API (email), Gemini Flash (chỉ dùng cho OCR; hạn chế AI tối đa, mọi việc khác là quy tắc cố định hoặc ops làm tay)
15 | Lưu trữ | Dữ liệu hồ sơ lưu 6 tháng sau khi đóng
16 | Người build | Claude build (code, test, deploy) qua Claude Code; Trang là chủ sản phẩm, duyệt pháp lý và test; không thuê dev
17 | Giao diện câu hỏi | 2 cột: câu hỏi bên trái, giải thích khái niệm bên phải; Trang viết text giải thích
Bổ sung v2.0:
# | Chủ đề | Quyết định
18 | Phạm vi sản phẩm | Một sản phẩm duy nhất gồm thành lập + sửa ERC + trợ lý nộp cổng; không chia phase sản phẩm
19 | Sửa ERC | Thiết kế theo module từng loại thay đổi; nhiều thay đổi ghép vào cùng 1 bộ văn bản chung; cặp không gộp được thì tự tách hồ sơ con theo thứ tự
20 | Nộp cổng | Bookmarklet: nút bookmark trên Chrome tải script mới nhất từ app, điền và đối chiếu trên cổng; người đăng nhập, giải captcha và bấm Nộp; có ngay từ giai đoạn thí điểm
Thuật ngữ cho dev
Thuật ngữ | Nghĩa
Steadea | Thương hiệu dịch vụ back-office; khách chỉ thấy tên này
ĐKKD / ĐKDN | Đăng ký kinh doanh / đăng ký doanh nghiệp: thủ tục thành lập với nhà nước
Cơ quan ĐKKD | Cơ quan nhà nước cấp tỉnh nhận hồ sơ thành lập công ty; mỗi tỉnh một tên
Cổng ĐKDN | Cổng thông tin quốc gia nơi ops nộp hồ sơ online (ngoài phạm vi tích hợp)
ERC | Giấy chứng nhận đăng ký doanh nghiệp: kết quả cuối cùng nhà nước cấp
HKD | Hộ kinh doanh: hình thức kinh doanh cá nhân, đăng ký ở cấp xã/phường
TNHH 1TV / 2TV+ | Công ty trách nhiệm hữu hạn 1 thành viên / 2–50 thành viên
CTCP | Công ty cổ phần, tối thiểu 3 cổ đông sáng lập
Chủ sở hữu / thành viên / cổ đông | Người góp vốn, tên gọi khác nhau theo loại hình
Người đại diện theo pháp luật (NĐDPL) | Người ký và chịu trách nhiệm cho công ty; tối đa 2 người trong v1
Người đại diện phần vốn | Cá nhân được tổ chức góp vốn cử ra để đại diện phần vốn của tổ chức đó
Chủ sở hữu hưởng lợi (BO) | Cá nhân cuối cùng sở hữu từ 25% vốn (trực tiếp hoặc gián tiếp) hoặc có quyền chi phối
CCCD | Thẻ căn cước công dân, có mã QR ở mặt sau
VNeID | App định danh điện tử của Bộ Công an; ảnh chụp màn hình VNeID có địa chỉ mới nhất
Địa chỉ 2 cấp | Từ 01/07/2025 đơn vị hành chính chỉ còn tỉnh và xã/phường/đặc khu (bỏ cấp huyện)
VSIC / mã ngành cấp 4 | Mã ngành kinh tế Việt Nam 4 chữ số; mỗi công ty đăng ký nhiều mã, 1 mã là ngành chính
Vốn điều lệ | Tổng vốn các chủ sở hữu cam kết góp
Ops | Đội nội bộ soạn, review, gửi khách ký và nộp hồ sơ
2. Người dùng và luồng tổng thể
Khách (hoặc sales) chỉ điền thông tin; hồ sơ sinh ra chỉ về nội bộ, ops duyệt rồi gửi khách ký và nộp thủ công.
luồng hồ sơ từ khách đến nộp cổng
Có chủ sở hữu nước ngoài ở bất kỳ tầng nào thì hồ sơ dừng ở popup consult; ops cần thêm thông tin thì mở lại đúng các trường cần sửa cho khách. Vai trò và trạng thái chi tiết ở mục 10. Thông tin nào mà khi ops kiểm tra hồ sơ chưa rõ thì sẽ liên hệ khách để làm rõ thông tin và nhập lại thông tin mới trên Wizard (Ops hoặc sales tự nhập).
3. Kiến trúc và stack
Một web app Next.js duy nhất chứa cả giao diện khách, ops và admin; mọi logic pháp lý nằm trong dữ liệu + cấu hình, không nằm trong template hay prompt. Ưu tiên đơn giản, chưa cần tối ưu chi phí: AI chỉ dùng cho OCR, bằng Gemini Flash của Google, chung project Google Cloud với Drive và Gmail; code tách lớp để đổi nhà cung cấp AI/OCR (ví dụ FPT.AI) mà không sửa chỗ khác.
kiến trúc · 1 app, 4 module, 5 dịch vụ ngoài
Các module chỉ đọc/ghi lõi dữ liệu; AI chỉ dùng cho OCR; gợi ý mã ngành, kiểm tra tên và mọi quy tắc khác đều là code cố định hoặc ops làm tay.
Thành phần | Chọn | Ghi chú
Frontend + backend | Next.js (TypeScript) trên Cloudflare Workers, adapter OpenNext | Một repo, một deploy; Trang đã có tài khoản Cloudflare
Database, auth | Supabase, region Singapore | Postgres JSONB cho hồ sơ, log, cấu hình; Supabase Auth cho Google SSO nội bộ
Lưu file | Google Shared Drive qua service account | Ảnh giấy tờ + hồ sơ Word/PDF; app tải file về rồi trả cho người xem sau khi kiểm quyền (Drive không có signed URL)
Đăng nhập nội bộ | Google Workspace SSO | Giới hạn domain công ty
AI / OCR | Gemini Flash (Google Cloud) | Chỉ OCR; phương án thay thế FPT.AI/VNPT eKYC nếu cần dữ liệu trong nước
Đọc QR | Thư viện JS thuần (jsQR hoặc tương đương) | Không dùng AI
Sinh Word | docxtemplater | Template upload qua admin
Word → PDF | CloudConvert / ConvertAPI | Dùng từ giai đoạn 1; Workers không chạy được LibreOffice
Email | Gmail API, tài khoản no-reply@steadea.com | Cần steadea.com trong Google Workspace + domain-wide delegation chỉ quyền gửi
Việc chạy nền | Cloudflare Queues | OCR, sinh hồ sơ, đẩy Drive chạy bất đồng
Chat tư vấn | Widget có sẵn (Crisp/tawk.to) hoặc nút Zalo OA | Người thật trả lời, không build chat
Secrets | Cloudflare Secrets | Key service account, API key không nằm trong code hay chat
Trợ lý nộp cổng là module thứ 5: 1 file JavaScript do chính app phục vụ (bookmarklet tải về mỗi lần bấm) + API trả dữ liệu hồ sơ theo mã dùng 1 lần (mục 9c).
4. Từ điển dữ liệu
Mỗi hồ sơ là một object JSON duy nhất; template, quy tắc và màn hình ops đều đọc từ đây. Template Word sẽ điều chỉnh lại theo yêu cầu của dev để đảm bảo làm dễ nhất.
Nguyên tắc
Mỗi người/tổ chức nhập một lần vào parties[]; các vai trò (chủ sở hữu, người đại diện, kế toán trưởng) chỉ trỏ party_id.
Danh sách có độ dài bất kỳ: chủ sở hữu, ngành nghề, người đại diện, chuỗi sở hữu.
Trường tính tự động nằm trong derived, không cho nhập tay.
Mỗi trường lưu nguồn: khách nhập / OCR / ops sửa, kèm lịch sử thay đổi.
Cấu trúc cấp 1
Nhóm | Nội dung chính | Ghi chú
meta | mã hồ sơ, trạng thái, người tạo (khách/sales), phiên bản template và bảng ngành đã dùng, cờ đỏ/vàng | 
contact | tên, email (đã xác nhận), điện thoại, địa chỉ nhận hồ sơ bàn giao | Email khách không bao giờ vào hồ sơ nộp
entity | loại hình, tỉnh đăng ký, 3 phương án tên (VN/EN/viết tắt), trụ sở, điện thoại, email công ty, website, số lao động | 
capital | vốn điều lệ / vốn kinh doanh (HKD), mệnh giá, loại cổ phần, thời hạn góp | CTCP mới có cổ phần
parties[] | cá nhân hoặc tổ chức, xem bảng dưới | 
ownership[] | holder_id → target (công ty mới hoặc 1 tổ chức trong parties), số vốn, tỷ lệ, số cổ phần | Cạnh của đồ thị sở hữu, dùng cho cả vốn góp trực tiếp và chuỗi đến ultimate holder
governance | mô hình quản trị, danh sách người đại diện (party_id + chức danh), chủ tịch/HĐTV/HĐQT | 
business_lines[] | mã VSIC cấp 4, tên ngành (cách ghi chung toàn quốc), chi tiết, cờ ngành chính, nguồn (bảng/ops) | 
accounting | party_id kế toán trưởng, phương pháp tính thuế GTGT (mặc định khấu trừ) | Ẩn với HKD
beneficial_owners | danh sách khách khai, tick "không ai khác có quyền chi phối", giải thích nếu lệch | So với derived.bo_computed
business_profile | mô tả sản phẩm/dịch vụ, khách hàng mục tiêu, cách thu tiền | Dùng để ops check ngành, không vào hồ sơ
addons | văn phòng ảo (có/không, HCM/ĐN) | 
consent | thời điểm đồng ý xử lý dữ liệu, phiên bản chính sách | 
derived | vốn bằng chữ, tỷ lệ %, tổng số cổ phần, cơ quan tiếp nhận, nơi ký, danh sách BO tính ra, ngày lập văn bản | Chỉ đọc
Bổ sung v2.0: công ty, ảnh chụp, thủ tục
company: mỗi công ty 1 bản ghi (mã số DN khi đã có).
company_snapshots[]: ảnh chụp toàn bộ thông tin ĐKDN tại 1 thời điểm, cùng cấu trúc với entity, capital, parties, ownership, governance, business_lines, accounting, beneficial_owners. Nguồn: hồ sơ thành lập đã được cấp ERC, hoặc OCR ERC + điều lệ + danh sách thành viên/cổ đông hiện hành, hoặc hồ sơ thay đổi đã được chấp thuận.
case.type: formation hoặc amendment.
Hồ sơ thay đổi: base_snapshot_id (hiện trạng), changes[] (loại thay đổi + dữ liệu riêng của module), target_snapshot (hiện trạng + thay đổi), sub_cases[] khi phải tách hồ sơ.
Vòng đời: nhận ERC mới → ops upload ERC → OCR đối chiếu với target_snapshot, lệch thì báo (bắt lỗi cơ quan nhà nước ghi sai) → đúng thì lưu thành snapshot mới.
portal_runs[]: log mỗi lần trợ lý nộp cổng điền/đối chiếu (người, thời điểm, bước, ô điền, ô lệch).
Đối tượng party
Loại | Trường
Cá nhân | họ tên, ngày sinh, giới tính, dân tộc, quốc tịch, loại giấy tờ (CCCD/hộ chiếu), số, ngày cấp, nơi cấp, ngày hết hạn, thường trú (số nhà / cấp + tên xã / cấp + tên tỉnh / quốc gia), liên lạc (cùng cấu trúc), điện thoại, ảnh giấy tờ, kết quả OCR
Tổ chức | tên, mã số DN, ngày cấp, nơi cấp, quốc gia, trụ sở, người đại diện theo pháp luật (party_id), người đại diện phần vốn (party_id + tỷ lệ được ủy quyền), loại đặc biệt (niêm yết / nhà nước / không)
Bảng cấu hình (ops sửa được, có phiên bản)
provinces: tên tỉnh, tên cơ quan ĐKKD, cam kết đặc thù, nơi ký.
admin_units: danh mục xã/phường/đặc khu theo mô hình 2 cấp.
industry_table: import từ file Bảng danh sách ngành nghề v3.
authorized_filers: nhân sự được ủy quyền nộp hồ sơ (admin nhập/sửa, template đọc danh sách đang hiệu lực).
pricing: văn phòng ảo 6.600.000đ/năm, địa chỉ VP ảo HCM/ĐN.
links: link book consult 15 phút, link chính sách bảo mật.
5. Cây câu hỏi wizard
Wizard gồm 12 bước; chủ sở hữu được hỏi sớm (bước 3) vì nó quyết định loại hình hợp lệ, người đại diện và chủ sở hữu hưởng lợi. Mỗi câu có ô hướng dẫn lấy từ bộ tài liệu tư vấn nội bộ (giao kèm); câu hỏi định nghĩa trong 1 file cấu hình (id, nhãn, kiểu, bắt buộc, show_if, hướng dẫn, trường dữ liệu đích) nên sửa flow không cần sửa code. Màn hình mỗi câu chia 2 cột: câu hỏi bên trái, giải thích khái niệm bên phải (trên điện thoại gập xuống dưới câu hỏi); text giải thích do Trang viết, lưu trong file nội dung riêng.
Bước 0. Mở hồ sơ
Khách nhập email → hệ thống gửi email xác nhận → bấm xác nhận mới sinh link riêng.
Sales tạo hộ hồ sơ từ màn hình nội bộ, nhập email khách, link gửi về khách.
Bước 0b. Chọn thủ tục
Thành lập mới → đi tiếp các bước 1–12 dưới đây.
Thay đổi nội dung ĐKDN → sang wizard sửa ERC (mục 9b): công ty đã có snapshot thì dùng luôn, chưa có thì upload ERC hiện tại để OCR.
Bước 1. Liên hệ và nơi đăng ký
Tên, điện thoại người liên hệ (email đã có từ bước 0).
Tỉnh/thành đặt trụ sở. Chọn văn phòng ảo thì tỉnh chỉ còn HCM hoặc Đà Nẵng.
Địa chỉ nhận hồ sơ bàn giao, con dấu.
Bước 2. Loại hình
Chọn 1 trong 4: HKD / TNHH 1TV / TNHH 2TV+ / CTCP. Bên cạnh là trợ lý tư vấn dựa trên bảng so sánh loại hình (giao kèm).
2TV+ hiện ghi chú "không khuyến khích".
Bước 3. Chủ sở hữu / thành viên / cổ đông
Thêm từng người: chọn cá nhân hay tổ chức, Việt Nam hay nước ngoài.
Nước ngoài (cá nhân hoặc tổ chức) → popup: cần thủ tục đầu tư riêng, link book consult free 15 phút. Hồ sơ dừng, ops nhận thông báo.
Cá nhân VN: upload CCCD 2 mặt + ảnh VNeID → OCR (mục 6) → khách xác nhận từng trường.
Tổ chức VN: upload ERC → OCR; thêm người đại diện theo pháp luật của tổ chức; thêm người đại diện phần vốn; khai cơ cấu sở hữu của tổ chức đó (mục 7).
Kiểm tra số lượng theo loại hình: HKD và 1TV = 1; 2TV+ = 2–50; CTCP ≥ 3 cổ đông sáng lập. Sai → gợi ý đổi loại hình. HKD: chủ hộ phải là cá nhân.
Bước 4. Tên công ty
3 phương án theo thứ tự ưu tiên, mỗi phương án: tiếng Việt, tiếng Anh, viết tắt.
Tiền tố loại hình tự điền theo bước 2; khách chỉ gõ tên riêng.
Tên tiếng Anh: khách tự nhập (ô giải thích có ví dụ cách dịch); hệ thống chỉ kiểm tra bằng quy tắc (đuôi loại hình tiếng Anh khớp loại hình, ký tự hợp lệ); ops kiểm tra dịch sát nghĩa khi review.
Tra trùng tên: ops làm trên Cổng ĐKDN (v1 chưa tự động).
Bước 5. Trụ sở
Chọn dùng văn phòng ảo (hiện giá 6.600.000đ/năm, đã gồm VAT) hoặc tự có địa chỉ. Chọn văn phòng ảo HCM hoặc Đà Nẵng thì hệ thống tự điền địa chỉ trụ sở từ cấu hình, khách không nhập.
Tự có: số nhà/đường (gõ tay) + xã/phường/đặc khu (dropdown theo tỉnh, từ admin_units).
Điện thoại công ty (cảnh báo sẽ công khai), email công ty (khuyên tạo Gmail mới), website nếu có.
Bước 6. Vốn
Vốn điều lệ (HKD: vốn kinh doanh). Hướng dẫn lấy từ tài liệu Vốn điều lệ (giao kèm).
Bảng phân bổ theo từng chủ sở hữu đã nhập ở bước 3: số tiền hoặc %.
CTCP: mệnh giá (mặc định 10.000đ), loại cổ phần (mặc định phổ thông), số cổ phần từng cổ đông tự tính.
Tài sản góp vốn mặc định tiền VNĐ; thời hạn góp mặc định 90 ngày.
Bước 7. Ngành nghề
Tick nhóm lĩnh vực (10 nhóm cố định + Khác, lấy từ bảng ngành).
Hệ thống đổ danh sách mã từ industry_table; khách bỏ bớt mã không cần.
Chọn 1 ngành chính.
Chọn Khác hoặc không thấy ngành phù hợp → khách mô tả bằng lời; ops tra và chốt mã cấp 4 thủ công khi review, gắn nguồn "ops" (không dùng AI). Ngành mới hay gặp thì ops bổ sung vào bảng ngành.
Mô tả sản phẩm/dịch vụ, khách hàng mục tiêu, cách thu tiền.
Bước 8. Quản trị và người đại diện theo pháp luật (ẩn với HKD)
1TV chủ sở hữu là tổ chức: chọn mô hình Chủ tịch công ty hoặc HĐTV. 1TV cá nhân: chủ sở hữu là Chủ tịch công ty.
CTCP: chỉ hỗ trợ ĐHĐCĐ – HĐQT – Giám đốc/Tổng giám đốc, không Ban kiểm soát. HĐQT 3–11 thành viên, chọn từ danh sách người đã nhập hoặc thêm mới, chọn Chủ tịch HĐQT. Thuộc diện bắt buộc có BKS thì báo vàng (R21).
Số người đại diện: 1 hoặc 2.
Chọn người từ parties hoặc thêm mới (upload giấy tờ → OCR). Người nước ngoài: hộ chiếu, không chặn.
Chức danh: dropdown lọc theo loại hình và mô hình.
Nhắc kiểm tra tình trạng thuế cá nhân của người đại diện (nếu đang đứng tên công ty nợ thuế/giải thể thì công ty mới khó xin hóa đơn).
Bước 9. Kế toán (ẩn với HKD)
Kế toán trưởng: chọn từ parties hoặc thêm mới.
Phương pháp tính thuế GTGT: hiển thị "Khấu trừ" cố định + dòng đỏ: "Nếu muốn áp dụng phương pháp trực tiếp, vui lòng liên hệ để được tư vấn riêng." Kèm nút "Tư vấn" mở popup chat với người thật (widget chat hoặc Zalo OA).
Bước 10. Chủ sở hữu hưởng lợi (mục 7)
Khách khai danh sách cá nhân sở hữu từ 25% trở lên (trực tiếp hoặc gián tiếp).
Tick: "Không có cá nhân nào khác có quyền chi phối doanh nghiệp."
Nếu lệch với kết quả hệ thống tính: báo đỏ, bắt buộc ghi giải thích, vẫn cho đi tiếp.
Bước 11. Thông tin khác
Số lao động dự kiến.
Ghi chú khác.
Bước 12. Tổng hợp và gửi
Màn hình tổng hợp toàn bộ, cờ đỏ/vàng còn lại hiện ngay trên đầu.
Tick đồng ý xử lý dữ liệu cá nhân theo chính sách của Steadea.
Gửi → link chuyển sang chế độ chỉ xem; khách nhận email xác nhận đã nhận hồ sơ.
6. Pipeline OCR giấy tờ
OCR chạy 4 lớp: đọc QR (chính xác tuyệt đối) → LLM vision đọc ảnh → kiểm tra chéo bằng quy tắc → người xác nhận. Không trường nào từ OCR được dùng khi chưa có người xác nhận.
Đầu vào theo loại giấy tờ
Loại | Ảnh bắt buộc | Trường lấy ra
CCCD (người VN) | Mặt trước, mặt sau (đủ 4 góc), ảnh chụp màn hình VNeID | Họ tên, số, ngày sinh, giới tính, quốc tịch, dân tộc, ngày cấp, nơi cấp, ngày hết hạn, địa chỉ thường trú
Hộ chiếu (người nước ngoài làm NĐDPL) | Trang thông tin | Họ tên, số, quốc tịch, ngày sinh, giới tính, ngày cấp, nơi cấp, ngày hết hạn (đọc thêm dải MRZ để đối chiếu)
ERC (tổ chức VN) | File PDF hoặc ảnh | Tên, mã số DN, ngày cấp lần đầu, trụ sở, NĐDPL, vốn điều lệ
Các bước
Upload: kiểm tra định dạng (jpg/png/heic/pdf), dung lượng, ảnh mờ/thiếu góc thì yêu cầu chụp lại ngay. Lưu vào storage private.
Đọc QR mặt sau CCCD bằng thư viện decode QR (không dùng LLM). QR chứa: số CCCD, số CMND cũ, họ tên, ngày sinh, giới tính, địa chỉ, ngày cấp. Giá trị từ QR được ưu tiên cao nhất, trừ địa chỉ.
Gọi Gemini Flash (vision) với tất cả ảnh của 1 người, ép trả về JSON đúng schema party + độ tin cậy từng trường.
Địa chỉ: lấy từ ảnh VNeID (đã theo mô hình 2 cấp). Địa chỉ trên thẻ/QR có thể còn 3 cấp cũ, chỉ dùng để tham khảo. Chuẩn hóa về admin_units: khớp đúng tên xã/tỉnh; không khớp thì tô vàng cho khách chọn lại từ dropdown.
Kiểm tra chéo bằng quy tắc (code, không dùng AI):
Số CCCD đủ 12 chữ số.
3 số đầu là mã tỉnh nơi đăng ký khai sinh hợp lệ; số thứ 4 mã hóa giới tính + thế kỷ sinh, phải khớp giới tính và năm sinh; 2 số tiếp theo = 2 số cuối năm sinh.
QR và vision khác nhau ở bất kỳ trường nào → vàng.
Giấy tờ hết hạn → đỏ.
Nơi cấp tự điền theo ngày cấp (quy tắc trong cấu hình, pháp lý xác nhận trước khi code).
Độ tin cậy LLM dưới ngưỡng → vàng.
Khách xác nhận: form hiện từng trường đã điền, trường vàng để đầu và bắt buộc tick xác nhận. Khách sửa được; mỗi lần sửa ghi lại nguồn "khách sửa" + giá trị OCR gốc.
Ops review: màn hình ảnh gốc bên trái, dữ liệu bên phải, highlight trường khách đã sửa khác OCR.
Yêu cầu kỹ thuật
Chạy bất đồng; khách thấy trạng thái "đang đọc" và có thể nhập tay nếu OCR lỗi.
Lưu raw output của QR và LLM để debug và đo độ chính xác.
Prompt và schema OCR nằm trong file cấu hình, không hard-code.
Bộ test: ít nhất 20 bộ ảnh thật (đã được phép dùng) gồm ảnh nghiêng, lóa, CCCD mẫu cũ và thẻ căn cước mới; mục tiêu ≥ 98% trường đúng trước khi khách xác nhận.
7. Chủ sở hữu hưởng lợi (BO)
Hệ thống tự tính danh sách BO từ đồ thị sở hữu, so với danh sách khách khai, lệch thì báo đỏ nhưng vẫn cho gửi kèm giải thích.
Thu thập đồ thị sở hữu
Nút gốc là công ty đang thành lập. Cạnh = ownership (holder → target, tỷ lệ %).
Mỗi tổ chức góp vốn có nút "Khai thành viên/cổ đông của tổ chức này"; lặp cho đến khi mọi nhánh kết thúc ở cá nhân.
Chỉ bắt buộc khai các chủ sở hữu có thể đạt ngưỡng; phần còn lại khai gộp "các cổ đông khác, mỗi người dưới X%".
Điểm dừng hợp lệ khác cá nhân: tổ chức niêm yết hoặc doanh nghiệp nhà nước → dừng, gắn cờ vàng cho ops (pháp lý xác nhận quy tắc trước khi code).
Gặp cá nhân hoặc tổ chức nước ngoài ở bất kỳ tầng nào → popup book consult như bước 3.
Chặn vòng lặp (A sở hữu B, B sở hữu A): phát hiện chu trình khi nhập, báo lỗi.
Tổng tỷ lệ khai cho mỗi tổ chức phải ≤ 100%.
Thuật toán
Với mỗi cá nhân P: duyệt mọi đường đi từ P đến công ty gốc.
Tỷ lệ của 1 đường = tích các tỷ lệ trên đường. Ví dụ: P sở hữu 60% tổ chức X, X sở hữu 50% công ty → 30%.
Tỷ lệ hiệu dụng của P = tổng tất cả đường (trực tiếp + gián tiếp).
P là BO nếu tỷ lệ hiệu dụng ≥ 25%. Ngưỡng nằm trong cấu hình.
Kết quả lưu vào derived.bo_computed kèm chi tiết từng đường để ops xem vì sao.
Nếu chủ sở hữu là tổ chức và không cá nhân nào đạt ngưỡng: hiển thị câu hỏi "Ai có quyền chi phối tổ chức này?" (NĐDPL/người điều hành) để khách khai.
Conflict check
Tình huống | Mức | Hành vi
Có cá nhân ≥ 25% mà khách khai "không có BO" | Đỏ | Bắt buộc giải thích, vẫn cho gửi, cờ đỏ cho ops
Khách khai thiếu 1 cá nhân ≥ 25% | Đỏ | Như trên
Khách khai thừa người dưới 25% | Vàng | Hỏi lại "người này có quyền chi phối?"; có thì giữ
Khách không tick "không ai khác có quyền chi phối" | Đỏ | Yêu cầu khai người chi phối
Có tổ chức chưa khai cơ cấu phía trên | Vàng | Cho gửi, ops bổ sung
Chuỗi dừng ở tổ chức niêm yết/nhà nước | Vàng | Ops xử lý
Danh sách BO cuối cùng đưa vào văn bản "Danh sách chủ sở hữu hưởng lợi" là danh sách khách khai sau khi ops duyệt, không phải danh sách máy tính.
8. Bộ quy tắc kiểm tra và tính tự động
Mọi quy tắc là code thuần (không dùng AI), khai báo trong 1 registry: id, mô tả, mức (đỏ = chặn chuyển bước / đỏ-cho-gửi = bắt buộc giải thích / vàng = cảnh báo), phạm vi (loại hình, tỉnh), thông điệp hiển thị. Chạy mỗi khi dữ liệu đổi và trước khi gửi. Mỗi lần hồ sơ bị cơ quan ĐKKD trả về, ops đề xuất thêm 1 quy tắc.
Quy tắc tính tự động (derived)
Vốn bằng chữ tiếng Việt từ số (viết hàm riêng, có unit test).
Tỷ lệ % từng chủ sở hữu; CTCP: số cổ phần = vốn góp / mệnh giá, tổng số cổ phần.
Cơ quan tiếp nhận: công ty → từ provinces; HKD → ghép từ xã/phường của trụ sở (mẫu tên cơ quan cấp xã do pháp lý cung cấp).
Nơi ký văn bản, ngày lập văn bản (mặc định ngày sinh hồ sơ, ops sửa được).
Tên ngành theo bảng ngành (ghi chung toàn quốc); thêm cam kết đặc thù của tỉnh (ví dụ Đà Nẵng có câu cam kết môi trường).
Tiền tố tên theo loại hình; tên viết hoa trong văn bản.
Danh sách BO tính ra (mục 7).
Quy tắc kiểm tra
ID | Quy tắc | Mức
R01 | Số chủ sở hữu đúng loại hình (HKD/1TV = 1; 2TV+ = 2–50; CTCP ≥ 3) | Đỏ
R02 | Tổng vốn góp = vốn điều lệ (100%) | Đỏ
R03 | Vốn điều lệ ≥ mức tối thiểu trong cấu hình (hiện khuyến nghị 50.000.000đ) | Vàng
R04 | CTCP: vốn góp từng cổ đông chia hết cho mệnh giá | Đỏ
R05 | Tiền tố tên khớp loại hình | Đỏ
R06 | Tên tiếng Anh có đuôi loại hình tiếng Anh khớp loại hình (quy tắc cố định); dịch sát nghĩa do ops kiểm khi review | Vàng
R07 | Địa chỉ trụ sở có xã/phường thuộc danh mục 2 cấp của đúng tỉnh | Đỏ
R08 | Có đúng 1 ngành chính; mã ngành 4 số có trong bảng hoặc đã được ops duyệt | Đỏ
R09 | Mã 8299 phải có chi tiết loại trừ; không ghi "xuất nhập khẩu" làm ngành | Vàng
R10 | Mã 6619 và các mã thuộc thẩm quyền cơ quan khác (danh sách trong cấu hình) | Vàng
R11 | Ngành nghề kinh doanh có điều kiện (cờ trong bảng ngành) | Vàng
R12 | Chức danh NĐDPL khớp loại hình và mô hình quản trị | Đỏ
R13 | NĐDPL đủ 18 tuổi; giấy tờ còn hạn | Đỏ
R14 | Có đủ thông tin kế toán trưởng (trừ HKD) | Đỏ
R15 | Cùng số giấy tờ xuất hiện 2 lần trong parties → đề nghị gộp | Vàng
R16 | Email khách không xuất hiện trong bất kỳ văn bản sinh ra | Đỏ (kiểm tra lúc sinh hồ sơ)
R17 | Có chủ sở hữu nước ngoài ở bất kỳ tầng nào | Dừng + popup
R18 | BO lệch (mục 7) | Đỏ-cho-gửi
R19 | Vốn bằng số và bằng chữ trong file xuất khớp nhau (kiểm tra lại trên văn bản đã sinh) | Đỏ
R20 | Mọi biến trong template đều có giá trị, không còn {...} hay ô trống trong file xuất | Đỏ
Bổ sung v1.1: R21 – CTCP thuộc diện bắt buộc có Ban kiểm soát (từ 11 cổ đông trở lên, hoặc tổ chức sở hữu từ 50% cổ phần trở lên) nằm ngoài mô hình hỗ trợ → vàng, ops xử lý tay. R10, R11 chuyển sang giai đoạn sau go-live.
Các quy tắc pháp lý (ngưỡng, mã ngành loại trừ, mẫu tên cơ quan) do Trang duyệt trước khi dev code.
9. Sinh hồ sơ và quản trị template
Mỗi loại hình có 1 bộ template Word gốc dùng vòng lặp và điều kiện; hệ thống điền dữ liệu rồi xuất PDF; xuất Word chỉ là ngoại lệ có lý do và log. Nguyên tắc vẫn là sai dữ liệu thì sửa dữ liệu, sai chung thì sửa template.
Bộ văn bản theo loại hình
Văn bản | HKD | 1TV | 2TV+ | CTCP | Điều kiện sinh
Giấy đề nghị đăng ký | x | x | x | x | Luôn
Điều lệ |  | x | x | x | 1TV: 3 biến thể (CSH cá nhân / tổ chức–Chủ tịch / tổ chức–HĐTV)
Danh sách thành viên / cổ đông sáng lập |  |  | x | x | Luôn
Danh sách chủ sở hữu hưởng lợi |  | x | x | x | Luôn
Văn bản ủy quyền người đại diện phần vốn |  | x | x | x | 1 bản cho mỗi người đại diện phần vốn của chủ sở hữu là tổ chức
Giấy ủy quyền nộp hồ sơ | x | x | x | x | Luôn; người được ủy quyền lấy từ authorized_filers
Checklist hồ sơ và hướng dẫn ký | x | x | x | x | Bản tiếng Anh nếu có NĐDPL nước ngoài, còn lại tiếng Việt
Bộ template hiện có (giao kèm) đang tách thành 19 folder theo số cổ đông, số NĐDPL và thành phố; việc đầu tiên là gộp về các biến thể trong bảng trên.
Cú pháp template (docxtemplater)
Biến: {entity.name_vi}; vòng lặp: {#owners}...{/owners} (kể cả lặp dòng bảng); điều kiện: {#has_second_rep}...{/has_second_rep}.
Logic phức tạp tính sẵn trong derived, template chỉ đọc; không viết biểu thức trong Word.
Ngày tháng, số tiền format sẵn theo kiểu Việt Nam (dd/mm/yyyy, 1.000.000).
Trang ký tách riêng ở cuối mỗi văn bản.
Xuất file
Mặc định xuất PDF: 1 file/văn bản + 1 file ZIP tên [Tên công ty]_Hồ sơ thành lập. Word → PDF qua CloudConvert/ConvertAPI, giữ đúng Times New Roman và ngắt trang. Bản Word gốc vẫn lưu nội bộ trong hệ thống nhưng không tải về được nếu không qua bước 2.
Xuất Word là ngoại lệ, chỉ Ops và Admin có quyền; không cần Team Lead duyệt (tránh nghẽn), kiểm soát bằng log và báo cáo. Bấm "Xuất Word" thì bắt buộc khai đủ, thiếu thì không xuất được:
Văn bản nào (chọn từ danh sách văn bản của hồ sơ; chỉ xuất Word đúng văn bản đó).
Loại lỗi: lỗi template / lỗi dữ liệu / case đặc thù template chưa hỗ trợ.
Sai ở đâu: mô tả cụ thể (điều/mục, nội dung đang sai, nội dung đúng), tối thiểu 20 ký tự.
Mỗi lần xuất Word ghi 1 dòng log chỉ thêm, không sửa/xóa được: tài khoản người thao tác (Google SSO), thời điểm, hồ sơ, văn bản, phiên bản template, loại lỗi, mô tả.
Admin có màn hình báo cáo xuất Word: lọc theo người, theo template/văn bản, theo loại lỗi, theo thời gian. Log lỗi template là đầu vào sửa template hàng tuần; sửa gốc xong thì admin đánh dấu "đã xử lý" kèm phiên bản template mới.
Mỗi lần sinh là 1 phiên bản mới; giữ lịch sử, ghi phiên bản template và bảng ngành đã dùng.
Quản trị template (tần suất sửa: hàng tuần giai đoạn đầu)
Admin upload file Word mới cho 1 văn bản.
Validator: mọi tag phải có trong từ điển dữ liệu, vòng lặp/điều kiện đóng mở đúng; lỗi thì từ chối kèm dòng lỗi.
Render thử trên bộ hồ sơ mẫu chuẩn (golden set, khoảng 10 case phủ mọi biến thể: 1 vs 2 NĐDPL, chủ sở hữu tổ chức, nhiều ngành, HKD...).
Ops xem file thử, bấm Phát hành. Chưa phát hành thì hồ sơ vẫn dùng phiên bản cũ.
Rollback về phiên bản trước bằng 1 nút.
Quản trị bảng ngành (tần suất sửa: hàng tuần)
Admin upload file Excel đúng format bảng ngành hiện tại (cột: lĩnh vực, mã, tên ngành, chi tiết; cách ghi dùng chung toàn quốc).
Parser báo dòng lỗi (mã không đủ 4 số, thiếu tên, trùng); hợp lệ thì hiện diff so với bản đang dùng.
Phát hành → phiên bản mới; hồ sơ đang điền giữ bản cũ cho đến khi ops bấm cập nhật.
Thêm cột cấu hình: cờ ngành có điều kiện, cờ thuộc thẩm quyền cơ quan khác (cho R10, R11 – sau go-live).
9b. Thay đổi nội dung ĐKDN (sửa ERC)
Mỗi loại thay đổi là 1 module; nhiều thay đổi ghép vào cùng 1 bộ văn bản chung, nên số template tăng theo số loại thay đổi chứ không theo số tổ hợp. Sửa cả địa chỉ + ngành nghề vẫn chỉ ra 1 Giấy đề nghị/Thông báo, 1 Quyết định/Nghị quyết, 1 Giấy ủy quyền chứa đủ 2 nội dung.
Wizard sửa ERC
Hiện trạng: dùng snapshot có sẵn, hoặc upload ERC hiện tại + điều lệ + danh sách thành viên/cổ đông → OCR → khách xác nhận từng trường.
Tick các loại thay đổi. Bảng kết hợp chạy ngay: cặp phải tách thì báo luôn và đề xuất thứ tự nộp.
Chỉ hiện câu hỏi của module đã tick (giao diện 2 cột như thành lập).
Màn hình so sánh trước/sau, cờ đỏ/vàng.
Cơ quan quyết định, văn bản quyết định và người ký lấy tự động từ bảng thẩm quyền; khách chỉ nhập ngày họp/ngày quyết định, người chủ trì, thư ký, tỷ lệ biểu quyết (nếu có).
Gửi → ops review → sinh hồ sơ → trợ lý nộp cổng, như thành lập.
Cấu trúc 1 module
Thành phần | Nội dung
Câu hỏi | Chỉ các câu riêng của loại thay đổi, có show_if theo loại hình
Dữ liệu | changes[i]: loại, giá trị trước, giá trị sau, dữ liệu bổ sung
Đoạn vào văn bản chung | Mục tương ứng trong Giấy đề nghị/Thông báo; 1 Điều trong Quyết định/Nghị quyết; 1 nội dung biểu quyết trong Biên bản; 1 dòng trong Giấy ủy quyền
Văn bản riêng | Chỉ sinh khi module có mặt
Quy tắc | Kiểm tra riêng của module, dùng chung registry mục 8
Điều kiện tiên quyết | Việc phải xong trước khi nộp (hiện checklist cho ops)
6 module v1
Module | Câu hỏi chính | Văn bản riêng | Quy tắc / lưu ý
Tăng vốn điều lệ | Vốn mới, phần góp thêm từng người, thời hạn góp; CTCP: số cổ phần chào bán, ĐHĐCĐ trực tiếp đăng ký hay giao HĐQT | 2TV: danh sách thành viên; CTCP: Nghị quyết HĐQT (nếu giao HĐQT), Giấy chứng nhận cổ phần từng cổ đông | Tổng góp khớp vốn mới; có thành viên mới → kéo theo module thành viên; tính lại BO
Đổi địa chỉ trụ sở | Địa chỉ mới (2 cấp) hoặc văn phòng ảo | – | Đổi sang cơ quan thuế quản lý khác: điều kiện tiên quyết hoàn tất nghĩa vụ với cơ quan thuế cũ; khác tỉnh: cơ quan ĐKKD nơi đặt trụ sở mới (Cần kiểm tra lại)
Đổi ngành nghề | Bổ sung, rút, đổi ngành chính | – | Dùng bảng ngành; luôn còn đúng 1 ngành chính
Thay đổi thành viên TNHH 2TV | Lý do (chuyển nhượng, thừa kế, tặng cho, thành viên chưa góp vốn, công ty mua lại; hoặc tăng vốn/chào bán), bên chuyển, bên nhận, phần vốn | Danh sách thành viên; danh sách BO; khách upload hợp đồng/giấy tờ hoàn tất chuyển nhượng | Còn ≥ 2 thành viên; chuyển nhượng phải hoàn tất trước khi nộp; cập nhật BO
Thông báo chủ sở hữu hưởng lợi (thành lập trước 01/07/2025) | Đồ thị sở hữu như mục 7 | CTCP: Danh sách để xác định CSH hưởng lợi; Danh sách CSH hưởng lợi | Dùng BO engine mục 7
Tiếp tục kinh doanh trước thời hạn | Thời gian tạm ngừng đã đăng ký, ngày tiếp tục | – | Ngày tiếp tục trước ngày hết tạm ngừng; hồ sơ riêng, không gộp
Văn bản chung: 1 template mỗi loại, đoạn có điều kiện + vòng lặp
Giấy đề nghị đăng ký thay đổi / Thông báo thay đổi nội dung ĐKDN: mỗi mục nội dung bọc điều kiện ({#doi_dia_chi}…{/doi_dia_chi}). Loại văn bản (đăng ký hay thông báo) chọn theo bảng phân loại trong cấu hình (Cần kiểm tra lại theo Nghị định 168/2025 và mẫu hiện hành).
Văn bản quyết định: 1TV – Quyết định của chủ sở hữu; 2TV – Nghị quyết + Biên bản họp HĐTV; CTCP – Nghị quyết + Biên bản họp ĐHĐCĐ (hoặc HĐQT theo bảng thẩm quyền). Vòng lặp qua changes[], tự đánh số Điều 1, 2, 3...
Giấy ủy quyền thực hiện thủ tục: 1 bản, liệt kê các nội dung thay đổi.
Điều lệ sửa đổi: bộ template hiện có chưa kèm; Trang xác nhận có cần sinh không.
Bộ template thay đổi hiện có (giao kèm) đang tách theo loại thay đổi × loại hình; khi convert, văn bản chung được gộp thành template có điều kiện, phần riêng của từng loại tách thành đoạn của module.
Bảng thẩm quyền (nháp, Trang duyệt trước khi code)
Loại hình | Văn bản quyết định | Người ký Giấy đề nghị/Thông báo | Ghi chú
TNHH 1TV (CSH cá nhân) | Quyết định của chủ sở hữu | Người đại diện theo pháp luật | 
TNHH 1TV (CSH tổ chức) | Quyết định của chủ sở hữu (do người đại diện của CSH ký) | Người đại diện theo pháp luật | Trường hợp đổi CSH: chủ sở hữu mới ký (ngoài v1)
TNHH 2TV+ | Nghị quyết + Biên bản họp HĐTV | Người đại diện theo pháp luật | 
CTCP | Nghị quyết + Biên bản ĐHĐCĐ; tăng vốn có thể kèm Nghị quyết HĐQT | Người đại diện theo pháp luật | Ngành nghề/địa chỉ có thuộc thẩm quyền HĐQT theo điều lệ hay không: Trang chốt
Bảng kết hợp (nháp, Trang duyệt)
Tăng vốn, đổi địa chỉ, đổi ngành, thay đổi thành viên: mặc định gộp được trong 1 hồ sơ.
Tiếp tục kinh doanh trước thời hạn: luôn là hồ sơ riêng.
Thông báo chủ sở hữu hưởng lợi: gộp chung hay tách riêng – Trang chốt.
Đổi địa chỉ sang cơ quan thuế khác: phải hoàn tất việc với cơ quan thuế cũ trước; hệ thống giữ hồ sơ ở trạng thái chờ điều kiện.
Dành sẵn cho module sau: giảm vốn phải xong trước rồi mới chuyển nhượng (từ log lỗi).
Cặp không gộp được → hệ thống tạo sub_cases[] theo thứ tự, hồ sơ con sau dùng snapshot kết quả của hồ sơ con trước.
9c. Trợ lý nộp cổng
Bookmarklet trên Chrome tải script mới nhất từ app, điền dữ liệu hồ sơ vào Cổng ĐKDN và đối chiếu lại; người đăng nhập, giải captcha và bấm Nộp. Không cài gì trên máy; sửa code trên app là lần bấm sau chạy bản mới.
Kết quả khảo sát cổng (26/11/2026)
dangkyquamang.dkkd.gov.vn chạy ASP.NET WebForms + jQuery 1.12; form là Wizard nhiều bước, ID ô cố định (ví dụ C_myWizard_CtlEntType_0).
Mã loại hình: LLC1 (TNHH 1TV), LLC2 (TNHH 2TV+), SC (cổ phần), PE (DNTN), PS (hợp danh), BR (chi nhánh), RO (VPĐD), BL (địa điểm kinh doanh).
Không có Content-Security-Policy ở trang đăng nhập và trang form → bookmarklet tải script ngoài được.
Có ASP.NET AJAX (PageRequestManager): dropdown nối nhau gọi về máy chủ; script chờ sự kiện tải xong rồi mới điền ô tiếp.
Luồng
Hồ sơ đã duyệt → ops bấm "Nộp cổng" → app tạo mã dùng 1 lần, sống 30 phút, gắn với hồ sơ và người bấm.
Ops tự đăng nhập cổng, chọn thủ tục, đến bước form.
Bấm bookmark "Steadea điền cổng" → script nhận diện bước hiện tại, điền ô theo bảng ánh xạ, tô xanh ô đã điền, đỏ ô lỗi, hiện bảng tóm tắt.
Chế độ Đối chiếu: đọc lại toàn bộ giá trị trên trang, so với hồ sơ, liệt kê chỗ lệch. Chạy bắt buộc trước khi bấm Nộp.
Checklist upload: liệt kê file scan cần đính kèm theo đúng mục; tự gắn file nếu test trên cổng thấy ổn.
Script không bao giờ bấm Nộp/Lưu thay người. Mọi lần điền/đối chiếu ghi portal_runs.
Bảng ánh xạ (cấu hình trong admin, có phiên bản)
Cột | Ý nghĩa
Thủ tục + bước cổng | Ví dụ: thành lập LLC1, bước 3
Selector | ID ô trên cổng
Trường dữ liệu | Đường dẫn trong JSON hồ sơ
Kiểu | text / select / radio / checkbox / dropdown nối nhau / dòng bảng lặp
Chuyển đổi | Ngày dd/mm/yyyy, số tiền, viết hoa, mã danh mục của cổng
Chờ | Có chờ tải lại 1 phần trang sau khi điền không
Cổng đổi giao diện thì chỉ sửa bảng này; script báo ô nào không còn tìm thấy.
Bảo mật
API chỉ trả dữ liệu khi có mã 1 lần hợp lệ; CORS chỉ mở cho origin dangkyquamang.dkkd.gov.vn.
Script không đọc, không gửi cookie hay thông tin đăng nhập của cổng; chỉ gửi về app log điền/đối chiếu.
Không lưu dữ liệu hồ sơ trên máy người dùng.
Phụ thuộc và rủi ro
Cần HTML từng bước form: ops lưu trang (Ctrl+S, kiểu HTML only) khi nộp hồ sơ thật, làm trước với thành lập TNHH 1TV, sau đó các loại hình và form thay đổi.
Nếu cổng thêm CSP sau này: chuyển sang Chrome extension không công khai, ép cài cho tài khoản ops qua Google Workspace; bảng ánh xạ vẫn nằm trên app.
Tự gắn file upload chưa chắc chạy được; phương án dự phòng là checklist cho ops tự upload.
10. Màn hình ops, trạng thái, bảo mật
Ops làm việc trên 1 hàng chờ hồ sơ; mọi thao tác sửa đều trên dữ liệu và được ghi log.
Vai trò
Vai trò | Đăng nhập | Quyền
Khách | Không; link riêng qua email | Điền và sửa hồ sơ của mình cho đến khi gửi; sau đó chỉ xem
Sales | Google Workspace SSO | Tạo hồ sơ hộ khách, điền cùng khách, xem trạng thái
Ops | Google Workspace SSO | Sửa dữ liệu, chốt mã ngành, xử lý cờ, sinh hồ sơ, chuyển trạng thái, xuất Word (bắt buộc lý do, có log)
Admin | Google Workspace SSO | Quản trị template, bảng ngành, cấu hình, người dùng
Link khách (magic link)
Token ngẫu nhiên ≥ 32 byte, chỉ lưu hash.
Hết hạn sau 30 ngày; khách nhập lại email để nhận link mới (link cũ bị thu hồi).
Rate limit gửi email theo IP và theo email.
Trạng thái hồ sơ
draft: khách/sales đang điền.
blocked_foreign: gặp chủ sở hữu nước ngoài, chờ consult.
submitted: khách đã gửi; ops nhận thông báo (email/Slack).
in_review: ops đang xử lý cờ, chốt ngành, tra trùng tên.
need_info: ops cần khách bổ sung; mở lại quyền sửa cho đúng các trường được yêu cầu, gửi email cho khách.
generated: đã sinh file hồ sơ (PDF), chờ Team Lead duyệt.
approved: đã duyệt, xuất vào Google Drive; ops gửi khách ký bằng email (ngoài hệ thống).
closed: hoàn tất; bắt đầu đếm 6 tháng xóa dữ liệu trong app.
Màn hình ops
Hàng chờ: lọc theo trạng thái, loại hình, tỉnh, cờ đỏ/vàng, người phụ trách.
Chi tiết hồ sơ: dữ liệu theo nhóm, ảnh giấy tờ cạnh trường tương ứng, danh sách cờ kèm giải thích của khách, đồ thị sở hữu và BO.
Log thay đổi: ai sửa trường nào, giá trị cũ → mới, lúc nào.
Nút: Yêu cầu bổ sung, Sinh hồ sơ, Duyệt, Xuất Drive.
Xuất Drive: tạo folder theo cấu trúc nội bộ (tên và cây folder trong cấu hình), đẩy file hồ sơ (PDF; kèm Word nếu có xuất ngoại lệ) + ảnh giấy tờ vào đúng thư mục.
Bảo mật và dữ liệu cá nhân
Database (Supabase) đặt ở region Singapore; file (ảnh giấy tờ, hồ sơ Word/PDF) nằm trong Google Shared Drive của công ty, app ghi qua service account. Khách và nhân sự không truy cập Drive trực tiếp qua app: app tải file về và trả cho người xem sau khi kiểm quyền.
Dữ liệu trong app tự xóa 6 tháng sau closed. File trên Drive thuộc hồ sơ khách, lưu theo chính sách lưu trữ của công ty (ngoài phạm vi app).
Gửi ảnh CCCD sang Gemini (Google) là chuyển dữ liệu cá nhân ra nước ngoài: cần câu đồng ý cụ thể trong wizard và hồ sơ tuân thủ do Trang làm; dùng gói API trả phí không dùng dữ liệu để train. Nếu chọn FPT.AI thì dữ liệu xử lý trong nước.
Không log nội dung giấy tờ ra console/monitoring.
Secrets (key service account, API key) chỉ nằm trong Cloudflare Secrets, không nằm trong code, chat hay tài liệu.
11. Kế hoạch, việc còn mở, next action
Claude làm toàn bộ phần build (code, test, deploy, convert template, research dữ liệu, lập bảng ánh xạ cổng); Trang chỉ làm việc Claude không làm được và review. Khoảng 8 tuần, 5 giai đoạn, mỗi giai đoạn có 1 cổng Trang duyệt. Thời gian phụ thuộc 3 thứ ngoài code: đầu vào Trang gửi đúng hẹn, review trong 1–2 ngày, và có hồ sơ thật để chạy thử.
Ai làm gì
Vai | Việc
Claude (Claude Code trên máy Trang, chạy dài theo task list) | Toàn bộ code, test tự động, deploy, convert template, research cơ quan ĐKKD và danh mục hành chính, lập bảng ánh xạ cổng từ HTML, soạn nháp bảng thẩm quyền/kết hợp, viết text giải thích nháp, cập nhật CLAUDE.md, spec và báo cáo trạng thái
Trang (chỉ việc Claude không làm được + review) | Tạo tài khoản + thanh toán, nhập secrets; mở phiên Claude Code; duyệt pháp lý (template, bảng thẩm quyền/kết hợp, text giải thích); duyệt cổng từng giai đoạn; quyết định go-live
Ops | Lưu HTML các bước form cổng; chạy hồ sơ thật qua hệ thống song song quy trình cũ; báo lỗi
Bên review bảo mật (thuê ngoài) | Review 1 lần trước khi mở cho khách
Cách làm việc
Code nằm trong repo GitHub private. File CLAUDE.md ghi bối cảnh, quyết định, cách chạy; mỗi phiên mới đọc CLAUDE.md + spec này trước khi làm, nên không phụ thuộc trí nhớ phiên trước.
Mỗi tính năng = 1 nhánh + 1 pull request. Cloudflare tự tạo link preview; Trang bấm thử trên preview rồi mới merge.
Hai môi trường: staging (chỉ dữ liệu giả) và production (dữ liệu thật). CCCD thật chỉ vào production.
Test tự động bắt buộc cho: quy tắc kiểm tra, thuật toán BO, vốn bằng chữ, render template trên golden set. OCR đo trên bộ ảnh test.
Mỗi cuối tuần Claude cập nhật trạng thái vào mục 11 của spec: xong gì, đang kẹt gì, cần Trang làm gì.
Checklist setup giai đoạn 0 (Trang làm, Claude hướng dẫn từng bước, khoảng 1 buổi)
☐ GitHub: tạo tài khoản/organization Steadea, repo private
☐ Cloudflare: tạo project Workers, trỏ subdomain (ví dụ app.steadea.com)
☐ Supabase: tạo 2 project (staging, production) region Singapore
☐ Google Cloud: project steadea-app, bật billing, bật Drive API, Gmail API, Gemini API
☐ Service account + key JSON; thêm email service account vào Shared Drive làm Content manager
☐ Google Workspace: thêm steadea.com (domain phụ hoặc Workspace riêng), tạo no-reply@steadea.com, cấp domain-wide delegation chỉ quyền gửi mail
☐ CloudConvert hoặc ConvertAPI: tài khoản + API key
☐ Nhập toàn bộ key vào Cloudflare Secrets (không gửi qua chat)
☐ Cài Claude Code trên máy, kết nối repo
Các giai đoạn
lộ trình · 5 giai đoạn, 5 cổng
Mỗi hình thoi là một cổng: Trang xác nhận đạt thì mới sang giai đoạn sau; chi tiết việc từng bên trong bảng dưới.
Giai đoạn | Claude làm | Trang/ops làm | Cổng kiểm tra
0. Nền móng (tuần 1) | Khung repo Next.js trên Cloudflare; schema Supabase gồm company + snapshot + case thành lập/thay đổi; Google SSO; import bảng ngành v3, danh mục hành chính 2 cấp, 34 cơ quan ĐKKD; convert template thành lập 1TV cá nhân; nháp bảng thẩm quyền/kết hợp | Checklist setup (1 buổi); gửi danh sách người được ủy quyền, địa chỉ VP ảo, 20 bộ ảnh test; chốt Gemini hay FPT.AI; ops lưu HTML form thành lập 1TV trên cổng | Duyệt danh sách 34 tỉnh và template 1TV đã convert
1. Thí điểm trọn luồng 1TV cá nhân (tuần 2–3) | Wizard → OCR → quy tắc → sinh PDF/xuất Word có log → màn hình ops cơ bản → xuất Drive → bookmarklet điền + đối chiếu form thành lập 1TV | Ops chạy 3 hồ sơ thật song song quy trình cũ, nộp bằng trợ lý cổng; Trang review | OCR ≥ 98% trên bộ test; 3 hồ sơ thật nộp cổng không phải xuất Word, không bị trả vì lỗi nhập liệu
2. Đủ thành lập (tuần 4–5) | HKD, 1TV tổ chức, 2TV+, CTCP; BO engine + conflict check; admin template, bảng ngành, người được ủy quyền; màn hình ops đầy đủ; ánh xạ cổng cho 3 loại hình còn lại | Gửi template còn thiếu; xác nhận 4 điểm pháp lý; ops lưu HTML form các loại hình khác | Mỗi loại hình ≥ 2 hồ sơ thật chạy sạch; toàn bộ case BO test đúng
3. Sửa ERC (tuần 6–7) | OCR ERC hiện tại → snapshot; 6 module; văn bản chung có điều kiện; bảng thẩm quyền/kết hợp; tách hồ sơ con; ánh xạ cổng cho form thay đổi; đối chiếu ERC mới nhận với hồ sơ đã nộp | Duyệt bảng thẩm quyền/kết hợp; ops lưu HTML form thay đổi | Mỗi module ≥ 2 hồ sơ thật (có ít nhất 1 hồ sơ gộp 2 loại thay đổi)
4. Mở cho khách (tuần 8) | Magic link + Gmail API; giao diện Steadea; câu đồng ý + chính sách bảo mật; widget chat/Zalo; link đặt lịch; rate limit; tự xóa dữ liệu sau 6 tháng; backup; báo cáo xuất Word | Chính sách bảo mật; hồ sơ chuyển dữ liệu ra nước ngoài (nếu dùng Gemini); thuê review bảo mật (bắt đầu từ tuần 6 cho kịp); quyết định go-live | Review bảo mật không còn lỗi nghiêm trọng; 5 hồ sơ nội bộ chạy sạch qua link khách
Sau go-live: ngành có điều kiện (R10, R11); mỗi hồ sơ bị trả về thành 1 quy tắc mới.
Đầu vào Trang cần gửi, theo giai đoạn cần dùng
Cần trước | Đầu vào
Giai đoạn 0 | Tài khoản theo checklist setup; 20 bộ ảnh CCCD + VNeID thật đã được đồng ý; chốt Gemini hay FPT.AI; danh sách người được ủy quyền; địa chỉ VP ảo HCM và Đà Nẵng; HTML các bước form thành lập TNHH 1TV trên cổng
Giai đoạn 1 | Quy tắc nơi cấp CCCD theo ngày cấp; duyệt text giải thích nhánh 1TV (Claude soạn nháp từ tài liệu tư vấn)
Giai đoạn 2 | Template Điều lệ 1TV mô hình Chủ tịch; template HKD dùng chung; 4 điểm pháp lý; HTML form cổng của HKD, 2TV+, CTCP
Giai đoạn 3 | Duyệt bảng thẩm quyền/kết hợp; có cần Điều lệ sửa đổi không; HTML form thay đổi trên cổng
Giai đoạn 4 | Chính sách bảo mật (đường dẫn folder); link đặt lịch; Zalo OA hay widget chat; steadea.com vào Workspace theo cách nào
Việc còn mở (Trang cung cấp/chốt)
☒ Pháp nhân đứng tên chính sách bảo mật: Công ty cổ phần Steadea; domain steadea.com đã mua
☒ Mô hình CTCP: ĐHĐCĐ – HĐQT – GĐ/TGĐ, không BKS
☒ Thời hạn lưu dữ liệu trong app: 6 tháng sau khi đóng hồ sơ
☒ Ngành có điều kiện / thẩm quyền cơ quan khác: để sau go-live
☒ Cách ghi tên ngành: dùng chung toàn quốc
☐ Danh sách cơ quan ĐKKD 34 tỉnh: Claude research, Trang duyệt (giai đoạn 0)
☐ Link book consult 15 phút, 2 slot/ngày 11h và 14h: Trang tạo Appointment schedule trên Google Calendar rồi gửi link
☐ Danh sách nhân sự được ủy quyền: Trang gửi sau, nhập qua màn hình admin
☐ Địa chỉ văn phòng ảo HCM và Đà Nẵng: Trang gửi sau
☐ Chính sách bảo mật: Trang lưu vào folder và báo đường dẫn
☐ Template HKD dùng chung; Điều lệ 1TV tổ chức mô hình Chủ tịch: Trang gửi sau
☐ OCR: Gemini Flash hay FPT.AI
☐ steadea.com: domain phụ trong Workspace obackerlaw.com hay Workspace riêng
☐ Chat tư vấn: Zalo OA hay widget chat trên web
Next action
Trang: làm checklist setup (1 buổi), gom 20 bộ ảnh test, chốt Gemini hay FPT.AI, giao ops lưu HTML form thành lập 1TV ở hồ sơ thật kế tiếp.
Claude: research 34 cơ quan ĐKKD + danh mục hành chính 2 cấp, soạn nháp bảng thẩm quyền/kết hợp ngay; có tài khoản là dựng khung repo.