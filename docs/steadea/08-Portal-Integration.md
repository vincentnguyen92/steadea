---
title: "Portal Integration & PoC Design"
project: Steadea
version: "0.1"
status: DESIGN
source: "Spec v2.0 — 2026-11-26 + system analysis"
---

# Portal Integration & PoC Design

Nguồn SPEC §9c. Portal Assistant chỉ hỗ trợ người thao tác. Cổng bên ngoài không thuộc quyền kiểm soát Steadea. Khảo sát 26/11/2026 trong spec: WebForms + jQuery 1.12, PageRequestManager, wizard, cascading dropdown; chưa kiểm chứng lại. Không tự login, captcha, Nộp/Lưu, đọc cookie/password.

## Architecture
```mermaid
flowchart LR
 A[Approved Filing Revision] --> B[Portal API and session]
 C[Versioned mapping registry] --> B
 B --> D[Browser Assistant]
 D --> E[Portal DOM]
 E --> D
 D --> F[Verification report and PortalRun]
 G[Ops human] --> E
 G --> H[SubmissionAttempt]
```
Backend: Mapper, Session, Registry, Verification, History. Browser: Page Detector, DOM Resolver, control adapters, async controller, read-back, panel. Bookmarklet PoC theo spec; Chrome MV3 extension ứng viên production (cần PO/PoC); Playwright testing. Mapping chỉ data, không arbitrary code; runtime đóng gói extension, version/kill switch riêng. Manual mode có field-by-field copy và checklist là DESIGN.

## Mapping contract
```json
{"mapping_id":"FORMATION_ADDRESS_WARD","procedure_type":"FORMATION_LLC1","page_step":"HEAD_OFFICE_ADDRESS","source_field":"entity.address.ward_code","selector":"#example_ward","control_type":"SELECT","dependencies":["FORMATION_ADDRESS_PROVINCE"],"wait_condition":"TARGET_OPTIONS_READY","transform":"PORTAL_WARD_CODE","required":true,"verification_strategy":"SELECTED_VALUE"}
```
Selector giả định, không phải selector thật. Mapping theo procedure + step + version, detect origin/type/step/fingerprint; không chắc thì dừng. Select theo mã, không fuzzy match. Event-based wait cho AJAX/DOM readiness, timeout/cancel; không fixed sleep. Bảng động đọc trước, bổ sung dòng thiếu, không duplicate khi rerun, không tự xóa/ghi đè dữ liệu Ops đã sửa. Kiểm tra có hành động nào thực chất là Save trước khi tự động hóa.

## Session & security
SPEC one-time code 30 phút gắn Case/operator. DESIGN đổi code lấy session hạn chế Filing Revision, bước/phạm vi, expiry/revoke. Token hash, consume atomically, chống replay; CORS không phải auth, backend authorize từng request; không lưu PII lâu trên máy, không gửi raw HTML chứa PII. Tách token exchange khỏi cổng, least privilege, allowlist origin, kiểm soát release. Extension không tải JS tùy ý từ backend. Nếu automation không được phép: dừng và manual workflow.

## Read-back report
MATCHED/MISMATCHED/MISSING/UNMAPPED/UNVERIFIABLE. Normalizer tiền/ngày/code, list identity, đối chiếu toàn bộ trường hỗ trợ; không đọc được không tính match. Log người, giờ, bước, version, field status, không log PII thô. Ops xem sai lệch, sửa nguồn nếu cần, đối chiếu lại trước tự nộp. Guard nội bộ không ngăn được thao tác trực tiếp trên cổng. Checklist upload, auto attach chỉ nếu PoC được phép và đạt. PortalRun ≠ SubmissionAttempt; kết quả ERC/loại evidence khác xác nhận riêng.

## Maintenance
DOM thay đổi đơn giản sửa mapping; control/flow mới cần runtime release. Thu thập sanitized HTML và fixture, test, publish có version/rollback, monitor, emergency disable. Không khẳng định cổng đổi giao diện chỉ cần sửa mapping. HKD portal coverage OPEN.

## PoC
Inputs: HTML + screenshot + live behavior được phép của từng bước, test data, dropdown codes, table, upload checklist, phạm vi sử dụng được phép. Test PRT-T01..18 trong [15-PoC-Plan](15-PoC-Plan.md). Gate: đúng tất cả trường bắt buộc trong scope đã cam kết, phát hiện mọi mismatch test, no forbidden action, rerun an toàn, token expiry/revoke, fallback. Pilot 3 hồ sơ 1TV cá nhân theo spec. Đo input time, coverage, manual correction, mismatch, run success, input-related return, maintenance effort. Chưa có kết quả PoC.
