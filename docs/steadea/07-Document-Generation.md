---
title: "Document Generation Design"
project: Steadea
version: "0.1"
status: DESIGN
source: "Spec v2.0 — 2026-11-26 + system analysis"
---

# Document Generation Design

Nguồn SPEC §9/9b. DOCX-based, PDF mặc định, Word ngoại lệ có audit. Chưa kiểm tra template thật.

```mermaid
flowchart TD
 A[Filing Revision] --> B[Document Planner]
 B --> C[Template Resolver]
 C --> D[Composer and Data Mapper]
 D --> E[DOCX Renderer]
 E --> F[PDF Converter]
 F --> G[Semantic and Layout Validation]
 G --> H[DocumentSet PDF DOCX ZIP]
 H --> I[Team Lead Approval]
```

| Document | HKD | 1TV | 2TV+ | CTCP |
|---|---|---|---|---|
| Giấy đề nghị | Có | Có | Có | Có |
| Điều lệ | — | 3 variants | Có | Có |
| DS thành viên/cổ đông | — | — | Có | Có |
| DS BO | — | Có | Có | Có |
| Ủy quyền đại diện vốn | — | Có điều kiện | Có điều kiện | Có điều kiện |
| Ủy quyền nộp | Có | Có | Có | Có |
| Checklist và hướng dẫn ký | Có | Có | Có | Có |

1TV cá nhân/tổ chức–Chủ tịch/tổ chức–HĐTV; một bản ủy quyền mỗi đại diện phần vốn, checklist EN nếu NĐDPL nước ngoài. Mẫu thực tế cần pháp lý xác nhận. 19 folder gốc chia theo số cổ đông/NĐDPL/thành phố: inventory và gộp bằng tag/loop/condition, không mặc định số template cuối. Tạo biến thể riêng nếu cấu trúc hoặc nội dung pháp lý khác đáng kể.

## Composition & contract
Mỗi AmendmentModule cung cấp ApplicationSection, ResolutionArticle, MeetingAgenda, AuthorizationItem, AdditionalDocumentRequirements. Planner quyết định thẩm quyền/signers/loại văn bản và nhóm điều khoản, Composer đánh số điều. Một Filing có thể cần nhiều nghị quyết nếu khác thẩm quyền (OPEN). Điều lệ sửa đổi chưa chốt. Không nhúng logic pháp lý vào Word.

```json
{"company_name":"CÔNG TY TNHH ABC","capital":{"amount":"1.000.000.000","words":"Một tỷ đồng"},"owners":[{"name":"Nguyễn Văn A","contribution":"1.000.000.000","ownership_percentage":"100%"}],"signatories":[{"title":"Chủ sở hữu","name":"Nguyễn Văn A"}]}
```
Render data schema riêng, allowlist field, không truyền toàn bộ Case/PII, không đưa email liên hệ. Template tags ví dụ `{company_name}`, `{#owners}...{/owners}`; flags tính sẵn. Format tiền/ngày tiếng Việt; Times New Roman, bảng qua trang, header lặp, merged cells, trang ký cuối đúng mẫu. DOCX và PDF cùng nguồn, không render hai engine độc lập nếu chưa cần.

## Versioning / lifecycle
TemplateType → Template variant → TemplateVersion; Draft → Validate → Golden test → Review → Published → Superseded. Upload kiểm tag/loop/schema và unsafe content; phát hành/rollback có quyền/audit. Không overwrite. Mỗi generation job cố định Filing Revision, template/rule/reference versions, render config; version mới, checksum file, report. Failed required doc không publish bộ thiếu. Retry idempotent; không tự dùng template mới giữa job. Approval chỉ version cụ thể, đổi dữ liệu invalidate bộ chưa nộp; nếu đã ký cần reapproval/resign theo policy.

## Output validation
R16 email liên hệ không xuất; R19 số/chữ đối chiếu nguồn; R20 không tag sót/ô bắt buộc trống. Check thêm tên, cổ phần, người ký, cơ quan. Text extraction không bảo đảm layout; visual regression + human legal review. PDF từng văn bản và ZIP tên chuẩn, DOCX nội bộ. Word exception chỉ đúng tài liệu, Ops/Admin, reason category + mô tả ≥20 ký tự, append-only log (người, lúc, Case, doc, template version); report theo người/mẫu/lỗi/thời gian; xử lý ghi record mới. Không biến sửa Word thành workflow thường; bản sửa ngoài app dùng chính thức là OPEN.

## Test plan
Golden ~10 case: HKD; 1TV cá nhân; 2 NĐDPL; 1TV tổ chức Chủ tịch/HĐTV; 2TV; 2TV tổ chức; CTCP; foreign rep; nhiều ngành/cam kết tỉnh. Stress: tên/địa chỉ dài, 50 thành viên, bảng nhiều trang, vốn lớn, trang ký. Amendment: 6 module riêng + gộp vốn/địa chỉ, nhiều module, khác thẩm quyền, Filing phụ thuộc. Kết quả baseline phải được duyệt; visual diff dùng môi trường font/render cố định. Không dùng dữ liệu thật trong repo. Xem [15-PoC-Plan](15-PoC-Plan.md).

## Technology candidate
Docxtemplater + Gotenberg self-hosted (LibreOffice) trước; nếu không đạt, đánh giá Aspose.Words/Syncfusion DocIO và license. Không Word Interop server. DOCX-based tốt cho nhân sự pháp lý sửa Word hơn HTML; chưa kết luận fidelity. Các vấn đề mẫu, trang ký, Word ngoại lệ, provider privacy và retention xem [13-Open-Questions](13-Open-Questions.md).
