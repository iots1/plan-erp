# HANDOFF — Print Template Visual Designer (โหมดออกแบบรายงานแบบไม่ต้องเขียน HTML)

> **เอกสารออกแบบ + แผนงานของฟีเจอร์เดียว** — ยังไม่มีโค้ดสักบรรทัด · เขียนเมื่อ **2026-12-13**
> ตามคำขอ: หน้า admin console `…/iam/v1/views/print-templates/<id>/edit` ต้องมี "โหมดของ user"
> ที่ออกแบบใบพิมพ์ได้โดยไม่แตะ HTML เลียนแบบ **Jaspersoft Studio** — แต่แทนที่จะลาก field มาจาก
> **table ของฐานข้อมูล** ให้เลือกจาก **เส้น `GET` ใน Swagger (OpenAPI)** ของแต่ละ BC ว่าเอกสารชุดนี้
> ต้องยิง API เส้นไหนบ้าง แล้ว map ผลลัพธ์ลง JSON → HTML
>
> **สถานะ (2026-12-15): ✅ P0–P4 ขึ้น production แล้ว (PR #124 → #132, ล่าสุด `46025038`) · ⏸ P5 ค้างไว้ — ยังไม่เริ่ม รอเจ้าของงานสั่ง (ดู §9 "P5")** · ผลแต่ละ deploy: `HANDOFF-Feature.md` รายการ 2026-12-14
>
> สถานะเดิมตอนเขียนแผน: ⬜ ยังไม่เริ่ม — เคาะแล้ว 2026-12-13: **D-1, D-3, D-4, D-5, D-6** → ไม่มีข้อไหนบล็อก P1–P3 แล้ว ·
> ยังเปิด: D-2 (ไม่บล็อก), **D-7** (ใหม่จาก spike — ขนาดตัวหนังสือต่อ document type กับเทมเพลตโหมด designer) ·
> **P0 spike ทำแล้ว 2026-12-13 — ผลอยู่ใน §14** (อ่านก่อนเริ่ม P1: มี 6 จุดที่แก้ดีไซน์ใน §4–§7)
>
> **อ่านคู่กับ**
> - `HANDOFF-Document-Print-Pipeline.md` §2.2 / §2.3 — **ฟีเจอร์นี้ขัดกับข้อตัดสินใจเดิมตรงนั้นหนึ่งจุด** ดู §3
> - `apps/report-bc/src/modules/print-template/assets/templates/_README.md` — สัญญาของ band, ตัวแปรที่
>   report-bc ประกอบให้เอง (BE-17 … BE-67), runbook ลงทะเบียนเทมเพลต
> - `apps/report-bc/src/modules/print-template/assets/paginator.inline.js` — เอนจิน banded ตัวจริง
> - `.claude/rules/admin-ui-ejs.md`, `.claude/rules/permissions.md` (กับดักลำดับ deploy), `.claude/rules/module-boundaries.md`
>
> **โค้ดที่อ้างถึงตรวจกับ `origin/main` @ `13abf4e7` (2026-12-13)** — checkout ที่เป็น `develop`
> ตามหลัง main ~900 commits และ **ไม่มี** `document-print`, `report-export`, `print-item-columns` ฯลฯ
> อย่าใช้ `develop` เป็นฐานอ่านโค้ดของงานนี้ · ที่อ่านจริง: โมดูล `print-template` / `document-print` /
> `document-type` ของ report-bc, `form.ejs`, `bootstrap.util.ts` (ส่วน docs), `_README.md` ของเทมเพลต ·
> `print-templates.service.js` ดูแค่รายชื่อฟังก์ชัน ไม่ได้อ่านทั้งไฟล์
>
> บทความ Jaspersoft "Subreports" ที่เจ้าของงานแนบ: ตอนเขียนแผนเปิดไม่ได้ (403) — **อ่านแล้วตอน P0 ผ่านเบราว์เซอร์** ผลเทียบอยู่ใน §14.5

---

## 0 · สรุปสั้น (TL;DR)

| หัวข้อ | ข้อสรุป |
|---|---|
| **หน้าจอ** | แท็บจาก 2 → 3: **รายละเอียด** · **ออกแบบรายงาน** (ใหม่ — visual designer) · **ออกแบบรายงาน (ขั้นสูง)** (= แท็บ "รายงาน" วันนี้ ย้ายมาทั้งก้อน ไม่แก้พฤติกรรม) |
| **ไฟล์ออกแบบ** | เพิ่ม "report design" เป็น JSON (เทียบได้กับ `.jrxml`) — **compile ฝั่ง server เป็น `html_content` ของเอนจิน `banded` ที่มีอยู่แล้ว** → เส้นทาง render / Gotenberg / CSP / `document_prints` **ไม่เปลี่ยนเลย** |
| **ข้อมูล** | Jasper "Data Adapter + Dataset + Fields" → **API Catalog** (รายการเส้น `GET` ที่ sync มาจาก OpenAPI ของทุก BC) + **Dataset** ต่อเทมเพลต (เลือก operation, ผูก path/query param, map field, ใส่ format) |
| **ตารางใหม่** | `api_catalog_operations`, `api_catalog_syncs` (P2) · `print_template_runs` (P3) — ทั้งหมดใน `erp_report` |
| **คอลัมน์ใหม่** | `print_templates`: `editor_mode`, `design_bucket`/`design_path`/`design_hash`, `data_sources` (jsonb) · `print_template_histories`: `design_bucket`/`design_path`/`design_hash` |
| **ใครยิง `GET` ตอนพิมพ์จริง** | ✅ เคาะแล้ว (§3.3): report-bc ยิงเองด้วย **token ของผู้ที่กดพิมพ์** เฉพาะ "รายงานกำหนดเอง" · เอกสารภาษี 39 code เดิม**ยังพิมพ์ผ่าน mapper ของ BC เจ้าของเอกสารเหมือนเดิม** |
| **Subreport** | P2 ได้ dataset ลูกแบบ**หนึ่งต่อหนึ่ง** (เอกสาร → ลูกค้า) · สิ่งที่บทความ Jasper สาธิตคือ**รายการย่อยต่อแถวใน Detail** (แถวแม่ส่ง id ให้ลูก) — เอนจินรองรับแล้ว (ทดสอบใน P0) เหลืองานฝั่งดึงข้อมูล · แผนเดิมวางไว้ P4 มีข้อเสนอย้ายมาท้าย P2 (§14.5) |
| **ลำดับงาน** | P0 spike → **P1 designer + mock data** (ไม่ขึ้นกับข้อเคาะเรื่อง API) → P2 API catalog + dataset + preview ข้อมูลจริง → P3 พิมพ์จริงแบบ pull → P4 subreport/ตัวแปร/เงื่อนไข → P5 ย้ายเทมเพลตเดิม + เอกสาร |

---

## 1 · สถานะจริงวันนี้ (ตรวจโค้ด `origin/main` 2026-12-13)

### 1.1 หน้าแก้ไขเทมเพลต

| ของ | อยู่ที่ไหน | หมายเหตุ |
|---|---|---|
| view | `apps/iam/views/pages/print-templates/form.ejs` (232 บรรทัด) | 2 แท็บ: `details` / `report` (`data-on-click="switchPrintTemplateTab"` + `data-args`) · สร้างใหม่เปิดที่ `details`, แก้ไขเปิดที่ `report` · topbar: ประวัติ / ปรับใช้ / บันทึก ผ่าน `action` + `args` + `pass` (ไม่มี inline handler) |
| logic | `apps/iam/public/pages/user-management/js/print-templates.service.js` (1,153 บรรทัด) | CodeMirror (HTML/JS/JSON), split/resizer, Live Preview, ประวัติ/กู้คืน |
| API client | `…/js/report-api.js` → `window.__REPORT_API_BASE__` | cookie `access_token` เดียวกับ iam ใช้ข้าม BC ได้อยู่แล้ว |
| แท็บ "รายงาน" | ตัวแปร (`parameters[]`) · Mock Data (JSON) · HTML editor · Paginator JS (ขั้นสูง) · Live Preview | preview = `POST /report-bc/v1/print-templates/preview` → PDF จริงจาก Gotenberg แสดงใน `<iframe>` (ไม่ใช่ HTML จำลอง) |
| CSP ของ admin | `admin-content-security-policy.util.ts` | **`script-src 'self'` ไม่มี `'unsafe-inline'` ตั้งแต่ 2026-12-07** — designer ห้ามใช้ inline handler / `eval` / โหลด lib จาก CDN ต้อง bundle ผ่าน `build-assets.mjs` เท่านั้น |

### 1.2 ฝั่ง report-bc

| ของ | สถานะ |
|---|---|
| `print_templates` | HTML อยู่บน object storage (`reports/print-templates/<id>/…`) เก็บแค่ `html_bucket`/`html_path`/`html_hash` · `template_engine` = `simple` \| `banded` · `parameters` jsonb · `mock_data` jsonb · `layout_config` jsonb · `paper_size` (A4/A5/Letter/Legal/**Roll80**) |
| versioning | `print_template_histories` — snapshot ทุก field ที่แก้ได้ (`IPrintTemplateHistorySnapshot`) + pointer ไฟล์ HTML/JS ของเวอร์ชันนั้น · restore ได้ |
| เอนจิน `banded` | `<template data-band="page-header\|detail-header\|detail-row\|detail-extra\|filler-row\|summary\|page-footer[data-when=continuation\|last]">` · `{{path}}` + `<template data-repeat="key">` · ตัวแปรระบบ `__page`, `__pages`, `__next_page`, `__row_no` · **ไม่มีเงื่อนไข ไม่มี format ไม่มีสูตร** — ทุกค่ามาเป็น string ที่ mapper จัดรูปมาแล้ว |
| ข้อจำกัดของ paginator | **หน้าหนึ่งมีตารางรายการได้ตารางเดียว** (`.rp-box`) — `data-repeat` ใน band อื่นวนได้แต่ **ไม่ตัดหน้า** |
| พิมพ์เอกสารจริง | BC เจ้าของเอกสารประกอบ `params` เอง → RPC `report.printDocument` → `DocumentPrintsService` merge ค่าที่ server เป็นเจ้าของ (company profile, ลายน้ำ DRAFT, caption ผู้ทำรายการ, footer note, ต้นฉบับ/สำเนา, วันที่ พ.ศ., ขนาดตัวหนังสือ, คอลัมน์ที่ซ่อน) → render → เขียน `document_prints` (snapshot `params` + เวอร์ชันเทมเพลต) |
| ตัวอย่าง "ข้อมูลจาก client" ที่มีอยู่แล้ว | `report-export` — docblock เขียนชัดว่า *"Renders a table the client already composed. report-bc knows none of the reports"* และไม่เขียน `document_prints` (ไม่มีเอกสารต้นทาง) |
| ความปลอดภัยของ HTML | `GOTENBERG_CONTENT_SECURITY_POLICY` — `connect-src 'none'`, รูป/ฟอนต์จาก `data:` เท่านั้น · มี smoke `gotenberg-csp-ssrf.smoke.mjs` |

### 1.3 Swagger / OpenAPI — สมมติฐาน "เลือกจาก Swagger" ใช้ตรง ๆ ไม่ได้

ตรวจ `libs/common/src/utils/bootstrap.util.ts` (`setupApiDocs`):

1. เอกสาร OpenAPI สร้าง**ต่อ BC** ที่ `/<bc>/v1/json-docs` — ไม่มีไฟล์รวม
2. `resolveApiDocsExposure()` คืน `disabled` ใน staging/prod ที่ไม่ได้ตั้ง `SWAGGER_USERNAME`/`SWAGGER_PASSWORD` → **route ไม่ถูก mount เลย** · ถ้าตั้งไว้ก็ติด **basic auth**
3. ตัวแปร `document` ถูกสร้าง*หลัง*ด่าน exposure — ปิด docs = ไม่มี document อยู่ในโปรเซส

→ เบราว์เซอร์ของ admin **ดึง `json-docs` เองไม่ได้**ในสภาพแวดล้อมจริง ต้องมี **catalog ฝั่ง server** (§5)

ข้อดีที่ตรวจพบ: response DTO ของระบบ**พิมพ์ type ครบ** (`@ApiJsonApiResponse('quotations', 200, QuotationResponseDTO)`
มี field + description ไทย + nested `QuotationItemResponseDTO`) → **field tree ดึงจาก schema ได้จริง**
สำหรับเส้นส่วนใหญ่ · เส้นที่คืน `Record<string, unknown>` ต้อง fallback เป็น "อนุมานจากผลตัวอย่าง" (แบบ JSON Data Adapter ของ Jasper)

---

## 2 · แนวคิด Jaspersoft Studio → ระบบเรา

| Jaspersoft Studio | ในระบบนี้ | เฟส |
|---|---|---|
| Data Adapter (JDBC connection) | **BC หนึ่งตัว** ใน API Catalog (`sales-bc`, `finance-bc`, …) | P2 |
| เลือก table / เขียน query | เลือก **operation `GET`** จาก catalog + ผูก path/query param | P2 |
| Dataset + "Read Fields" | **Dataset** ของเทมเพลต · field tree จาก response schema (หรืออนุมานจากผลตัวอย่าง) | P2 |
| Field `$F{…}` | `{{dataset.field}}` / ในแถวรายการ `{{row.field}}` | P1 |
| Parameter `$P{…}` | **Report parameter** — ค่าที่ผู้พิมพ์ส่งมา เช่น `document_id`, ช่วงวันที่ (ต่อยอดจาก `parameters[]` เดิม) | P1 |
| Variable `$V{PAGE_NUMBER}` / `REPORT_COUNT` | `__page`, `__pages`, `__next_page`, `__row_no` (มีแล้ว) · sum/count = **computed field** ฝั่ง server | P1 / P4 |
| Pattern / Expression | **Format** ต่อ field (ตัวเลข, เงิน, วันที่ พ.ศ./ค.ศ., ภาษา th/en, ค่าเริ่มต้น) — ชุดปิด ไม่ใช่สูตรอิสระ | P2 |
| Title + Page Header | band `page-header` | P1 |
| Column Header | band `detail-header` | P1 |
| Detail | band `detail-row` (+ `filler-row` ที่ compiler สร้างให้เอง) | P1 |
| Summary | band `summary` | P1 |
| Page Footer / Last Page Footer | `page-footer` `data-when="continuation"` / `"last"` | P1 |
| Palette (Static Text, Text Field, Image, Line, Rectangle, Break) | Palette เดียวกัน — ชุดเล็กกว่า (§6.3) | P1 |
| Outline / Properties | แผง Outline + Properties | P1 |
| Preview | Live Preview เดิม (PDF จริงจาก Gotenberg) | P1 |
| **Subreport** + parameter mapping (master → sub) | **Dataset ลูก** ที่ param ผูกกับ field ของ dataset แม่ + element "รายการย่อย" (`data-repeat`) · เทมเพลตย่อยใช้ซ้ำ (fragment) | P4 |
| Compile `.jrxml` → `.jasper` | compile design JSON → `html_content` (banded) ตอน **save** | P1 |
| Print When Expression / Group / Crosstab / Chart | เงื่อนไขแบบง่าย = P4 · ที่เหลือ **ไม่อยู่ในขอบเขต** | — |

**เรื่อง Subreport (บทความที่อ้างถึง)**: ใน Jasper subreport คือรายงานอีกไฟล์ที่ฝังใน band ของ master
มี datasource ของตัวเอง และรับ parameter จาก master ต่อแถว · สิ่งที่เทียบได้และทำได้จริงบนเอนจินนี้:

1. **Dataset ลูกผูกกับแม่** — เช่น dataset `quotation` (`GET /quotations/{id}`) → dataset `customer`
   (`GET /customers/{id}`) โดย `id` ← `quotation.customer_id` (P2 ทำได้เลย เพราะเป็นแค่ลำดับการยิง)
2. **รายการย่อยใน band** — element "List" ที่ผูกกับ array → compile เป็น `<template data-repeat>` ·
   **ข้อจำกัด**: ไม่ตัดหน้า จึงเหมาะกับรายการสั้น (ช่องทางชำระเงิน, หมายเหตุหลายข้อ) ไม่ใช่ตารางหลักตัวที่สอง
3. **Fragment template** — ส่วนหัว/ท้ายที่ใช้ซ้ำหลายใบ (หัวบริษัท, ช่องลงนาม) เก็บเป็นเทมเพลตชนิด fragment
   แล้ว inline ตอน compile (P4)
4. **ตารางหลักสองตารางที่ต่างก็ตัดหน้าเอง** — ต้องแก้ paginator (วันนี้มี `.rp-box` เดียวต่อหน้า) = งานเอนจิน อยู่ท้าย P4 และยังไม่ผูกมัด

---

## 3 · 🔴 ข้อขัดแย้งกับดีไซน์เดิม — ใครยิง `GET` ตอนพิมพ์จริง

`HANDOFF-Document-Print-Pipeline.md` ตัดสินไว้เมื่อ 2026-09-06 และโค้ดทั้งระบบเดินตามแล้ว:

- §2.2 — **BC เจ้าของเอกสารเป็นคนประกอบ `params`** ไม่ใช่ report-bc วิ่งไปดึงข้าม BC (กัน report-bc ผูกกับทุก BC)
- §2.3 — **ไม่ให้ FE ประกอบ `params` เอง**สำหรับเอกสารภาษี (เลขบน PDF ต้องมาจาก server)

คำขอใหม่ ("เอกสารชุดนี้ต้องยิง API เส้นไหนบ้าง") คือทิศ **pull** ซึ่งเป็นสิ่งที่ §2.3 ปฏิเสธ → ต้องเลือกให้ชัด ไม่ใช่ปล่อยให้ implement ไปตามน้ำ

### 3.1 ทำไมเอา pull ไปแทน mapper ของเอกสารภาษีไม่ได้

ผลของ `GET /quotations/:id` **ไม่ใช่** `params` ที่เทมเพลตวันนี้ใช้ — ค่าต่อไปนี้ไม่มีอยู่ใน response ของเส้นไหนเลย
เพราะ mapper / `DocumentPrintsService` ประกอบขึ้นตอนพิมพ์:

`company_*` (ผู้ออกเอกสาร §86/4) · `draft_watermark_text` · `copy_label` + `__copies` (ต้นฉบับ/สำเนา นับจาก
`document_prints` ใต้ lock) · `issued_at_display` / `issued_by_name` · `footer_note` · `vat_label` /
`taxable_amount` / `non_taxable_amount` (จาก bucket ภ.พ.30 ที่ header **เก็บไว้** ห้ามคำนวณใหม่) ·
`item_sub_line` · จำนวนเงินเป็นตัวอักษร · `revision_label` · วันที่ `DD/MM/YYYY` พ.ศ.

ถ้าให้ designer ประกอบสิ่งเหล่านี้จาก raw API = เขียนกฎภาษีซ้ำเป็น "สูตรในเทมเพลต" ที่ลูกค้าแก้ได้ → ผิดตั้งแต่หลักการ

### 3.2 ทางเลือกของการ execute dataset ตอนพิมพ์

| | วิธี | ข้อดี | ข้อเสีย |
|---|---|---|---|
| **A** | **report-bc ยิง HTTP `GET` เอง โดย forward access token ของผู้ที่กดพิมพ์** | สิทธิ์ถูกตรวจโดย `AuthGuard`/`PermissionGuard` ของ BC ปลายทางตามปกติ — **ผู้พิมพ์เห็นได้เท่าที่ตัวเองมีสิทธิ์** · ไม่ต้องเขียนโค้ดต่อ BC · ข้อมูลประกอบฝั่ง server | report-bc ต้องรู้ base URL ของทุก BC (config ใหม่) · เป็น HTTP ไม่ใช่ RPC (ทางแรกของระบบที่ BC เรียก BC ผ่าน HTTP) · ต้องกัน SSRF เอง |
| B | เบราว์เซอร์/FE ยิง `GET` เองแล้วส่ง `params` ให้ `/render` | ไม่มีโค้ด server เพิ่ม · มี precedent (`report-export`) | ตัวเลขบน PDF แก้ได้ที่ client · ไม่มี server รับประกันอะไร — **รับได้เฉพาะรายงานที่ไม่ใช่เอกสารทางการ** |
| C | report-bc ยิงด้วย service account ของระบบ | ง่ายสุด | **คนออกแบบเทมเพลตพิมพ์ข้อมูลอะไรก็ได้ลง PDF** โดยผู้พิมพ์ไม่ต้องมีสิทธิ์ดูข้อมูลนั้น = ช่องยกระดับสิทธิ์ |
| D | BC เจ้าของเอกสาร push (ของเดิม) | ถูกกฎหมาย/ถูก boundary อยู่แล้ว | เอกสารใหม่ต้องเขียน mapper ทุกครั้ง |

### 3.3 ข้อตัดสิน (D-1 · ✅ เคาะ 2026-12-13 ตามที่เสนอ)

**แยกเทมเพลตเป็น 2 ชนิดตาม "ที่มาของข้อมูล" และห้ามปนกัน:**

| ชนิด (`data_sources[].source`) | ใช้กับ | ข้อมูลมาจาก | เส้นทางพิมพ์ | ผลต่อ designer |
|---|---|---|---|---|
| **`params`** (push) | **39 code เดิมทั้งหมด** + เอกสารทางการทุกใบในอนาคต | mapper ของ BC เจ้าของ ผ่าน `report.printDocument` — **ไม่เปลี่ยน** | เดิม (ทางเลือก D) | designer ใช้จัด **หน้าตา** อย่างเดียว · field tree มาจาก `parameters[]` + `mock_data` + ตัวแปรที่ report-bc ประกอบให้ (แสดงเป็นกลุ่ม "ระบบ" แก้ไม่ได้) |
| **`api`** (pull) | **รายงานกำหนดเอง** ที่ไม่ใช่เอกสารภาษี/เอกสารมีเลขรัน (รายการสินค้าคงเหลือ, ทะเบียนลูกค้า, ใบสรุปภายใน, ฉลาก) | operation `GET` จาก catalog | ใหม่ (ทางเลือก **A**) | เลือก API, map field, ใส่ format |

กฎบังคับฝั่ง server (ไม่ใช่แค่ UI):

1. เทมเพลตที่มี `document_types.print_template_id` ชี้มา **ห้ามมี dataset ชนิด `api`** → 400 ตอน save
   (เอกสารที่ผูกกับ document type คือเอกสารที่พิมพ์ผ่าน pipeline ทางการ)
2. **ห้าม service account (ทางเลือก C) ทุกกรณี** — executor ไม่มี credential ของตัวเอง ไม่มี token = ไม่ยิง
3. Operation ต้องอ้างด้วย **id จาก catalog** เท่านั้น — ไม่มีช่องให้พิมพ์ URL
4. ผลที่ resolve แล้ว (params ที่ส่งเข้า render) ถูกบันทึกเสมอ (§7.3) — พิสูจน์ย้อนหลังได้ว่าพิมพ์จากข้อมูลอะไร

> ถ้าเจ้าของงานต้องการให้เอกสารทางการ "เลือกจาก API" ได้ด้วยจริง ๆ ทางที่ไม่ทำลายกฎเดิมคือให้ BC เจ้าของ
> เปิด **`GET /<resource>/:id/print-params`** (คืนผลของ mapper ตัวเดิม ใต้สิทธิ์ `<resource>:print`) —
> เส้นนี้จะโผล่ใน catalog ให้เลือกเป็น dataset ได้ และ preview ด้วยข้อมูลจริงได้ โดย**ไม่**ย้ายกฎภาษีออกจาก BC ·
> เป็นงานเสริมต่อเอกสาร ไม่อยู่ใน P1–P3 (D-2)

designer + mock data ของ P1 ใช้ได้กับทั้งสองชนิด

---

## 4 · Report Design — โมเดลข้อมูล (JSON ของเรา = `.jrxml`)

### 4.1 หลักการ

1. **Design เป็นต้นฉบับ · HTML เป็นผล compile** — `ReportDesignCompilerService` (report-bc, TypeScript, pure function)
   แปลง design → `html_content` แบบ deterministic แล้ว**เก็บ HTML ที่ได้ลง storage เหมือนเดิม**
2. **ไม่ compile ตอนพิมพ์** — ตอนพิมพ์อ่าน `html_content` ที่เก็บไว้ตามเดิม → การแก้ compiler ภายหลัง
   ไม่เปลี่ยนหน้าตาเอกสารที่ออกไปแล้ว และ `document_prints.print_template_version` ยังย้อนสร้างได้เหมือนเดิม
3. **Compile ฝั่ง server ที่เดียว** — เบราว์เซอร์ไม่ generate HTML เอง (preview ส่ง `design` ไปให้ server compile)
   → ผู้ใช้โหมด designer **ไม่มีทางส่ง HTML ดิบเข้ามา** ซึ่งเป็นเหตุผลที่แยกสิทธิ์สองโหมดได้จริง (§8)
4. **ทางเดียว (one-way)** — ไม่มีการ parse HTML กลับเป็น design

### 4.2 `editor_mode` — เทมเพลตหนึ่งใบอยู่ได้โหมดเดียว

| `editor_mode` | ต้นฉบับ | แท็บ "ออกแบบรายงาน" | แท็บ "ขั้นสูง" |
|---|---|---|---|
| `html` (ค่าเริ่มต้น — **ทุกแถวที่มีอยู่วันนี้**) | `html_content` | แบนเนอร์ "เทมเพลตนี้ออกแบบด้วย HTML" + ปุ่ม **เริ่มออกแบบใหม่** (ยืนยันก่อน · HTML เดิมยังกู้ได้จากประวัติ) | ใช้งานเหมือนวันนี้ทุกอย่าง |
| `designer` | design JSON | ใช้งานเต็ม | HTML ที่ compile แล้ว **อ่านอย่างเดียว** + ปุ่ม **แยกออกไปแก้ด้วย HTML** (eject → `editor_mode = 'html'`, design ถูกแช่ไว้ในประวัติ ไม่ sync ต่อ) |

- เปลี่ยนโหมดทุกครั้ง = เวอร์ชันใหม่ใน `print_template_histories` (snapshot มี `editor_mode`) → restore พาโหมดกลับมาด้วย
- เทมเพลต 39 ใบที่ส่งมอบไปแล้วเป็น `html` ทั้งหมด **ไม่มี design** — จะเข้า designer ได้ต้อง "เริ่มออกแบบใหม่" หรือรอ P5

### 4.3 รูปร่างของ design JSON (schema v1 — ร่าง)

> **ที่ implement จริงใน P1 ต่างจากร่างข้างล่าง (2026-12-13)** — ของจริงคือ `interfaces/report-design.interface.ts` + `REPORT_DESIGN_EXAMPLE` ใน Swagger:
> ชื่อ boolean ตามกฎ prefix ของ repo → `should_wrap` (ไม่ใช่ `wrap`), `style.is_bold` / `is_italic` / `is_underlined` (ไม่ใช่ `bold`) ·
> `page.font_family` **ตัดออก** (ใบพิมพ์ฝัง TH Sarabun New ตัวเดียว — BE-39) · คอลัมน์ไม่มี `flex`: คอลัมน์ที่ไม่ใส่ `width_mm` กินที่ที่เหลือ ·
> `detail` มี `has_header` / `has_filler_rows` · `page_number` ใช้ `text` ที่มี `{page}` `{pages}` `{next_page}` (ไม่ใช่ `format`) ·
> `overflow` มีแค่ `ellipsis` | `clip` (`shrink` ยังไม่ทำ) · `detail.bind` ต้องเป็น `items` เท่านั้น · รูปรับเฉพาะ `data:` หรือ `bind`

หน่วยเป็น **มิลลิเมตร** ทั้งหมด (กระดาษจริงเป็น mm · `layout_config.margin_mm` เดิมก็เป็น mm)

```jsonc
{
  "schema_version": 1,
  "page": { "paper_size": "A4", "orientation": "portrait",
            "margin_mm": { "top": 10, "right": 10, "bottom": 10, "left": 10 },
            "base_font_size_px": 11, "font_family": "TH Sarabun New" },
  "bands": {
    "page_header": { "height_mm": 48, "elements": [
      { "id": "e1", "type": "image", "x": 0, "y": 0, "w": 35, "h": 20, "bind": "company_logo_src" },
      { "id": "e2", "type": "field", "x": 39, "y": 0, "w": 90, "h": 6, "bind": "company_name_th",
        "style": { "font_size_px": 14, "bold": true },
        "overflow": "ellipsis", "wrap": false },   // ค่าเริ่มต้นของทุก text/field (D-6)
      { "id": "e3", "type": "text",  "x": 130, "y": 0, "w": 60, "h": 8, "text": "ใบเสนอราคา",
        "style": { "font_size_px": 18, "bold": true, "align": "right" } },
      { "id": "e4", "type": "field", "x": 130, "y": 10, "w": 60, "h": 5, "bind": "document_number",
        "label": "เลขที่ / No." }
    ] },
    "detail": {                       // → detail-header + detail-row + filler-row
      "bind": "items",                // array ใน params
      "row_min_height_mm": 6,
      "columns": [
        { "id": "c1", "title": "#",            "width_mm": 8,  "bind": "__row_no", "align": "center" },
        { "id": "c2", "title": "รายการ",        "flex": 1,      "bind": "row.name_th", "sub_bind": "row.item_sub_line" },
        { "id": "c3", "title": "จำนวน",         "width_mm": 20, "bind": "row.qty", "align": "right" },
        { "id": "c4", "title": "ราคา/หน่วย",     "width_mm": 26, "bind": "row.unit_price", "align": "right",
          "column_key": "unit_price" }          // → class col-unit_price (BE-67)
      ]
    },
    "summary":          { "height_mm": 55, "elements": [ /* … */ ] },
    "page_footer":      { "height_mm": 10, "elements": [ { "id": "f1", "type": "page_number", "x": 150, "y": 2, "w": 40, "h": 5,
                                                          "format": "หน้า {page}/{pages}" } ] },
    "page_footer_last": null          // null = ใช้ page_footer ทั้งสองกรณี
  }
}
```

### 4.4 สิ่งที่ compiler ต้องปล่อยออกมาให้ครบ (ไม่งั้นฟีเจอร์เดิมพังเงียบ ๆ)

| ต้องมีใน HTML ที่ compile | ทำไม | อ้างอิง |
|---|---|---|
| `font-size: calc(Npx * var(--print-font-scale, 1))` ทุกจุด + `:root { --print-font-scale: 1 }` | ร้านตั้งขนาดตัวหนังสือต่อ document type | BE-66 |
| class `col-<key>` บน `<th>`, `<td>` **และ cell ของ `filler-row`** เมื่อคอลัมน์มี `column_key` | ซ่อนคอลัมน์ต่อ document type · filler เป็น positional | BE-67 |
| `filler-row` สร้างอัตโนมัติจาก `columns` | ตารางต้องเต็มหน้า | paginator |
| `.a4-page` (ขนาด/ขอบ/`page-break-after`) ตาม `page` | paginator สร้าง `div.a4-page.rp-page` เอง | paginator |
| `{{draft_watermark_text}}` + `{{copy_label}}` เป็น element ที่ designer ใส่ให้อัตโนมัติ (ลบไม่ได้ในเทมเพลตที่ผูก document type) | ลายน้ำฉบับร่าง + ต้นฉบับ/สำเนา บังคับฝั่ง server | §6.3 เดิม / BE-22 |
| ค่าทุกตัวผ่าน `{{…}}` เท่านั้น — static text ถูก HTML-escape ตอน compile | ไม่มีช่อง inject markup จาก designer | CSP |
| ไม่มี `<script>` จาก design · ไม่มี URL ภายนอก (รูป = `data:` จาก upload หรือ bind กับ `company_logo_src`) | `connect-src 'none'`, `img-src data: blob:` | CSP |

**จุดที่ต้องแก้ในโค้ดเดิม**: `resolvePrintFontScale()` อ่านขนาดฐานจาก `PRINT_TEMPLATE_BASE_FONT_SIZES`
(map ตาม `code`, default 11) — เทมเพลตโหมด designer ต้องให้ขนาดฐานมาจาก `design.page.base_font_size_px`
ไม่งั้น scale ผิดเมื่อผู้ใช้ตั้งฐานไม่ใช่ 11 · และ `resolveVisibleItemColumns()` map ตาม `code` เช่นกัน

### 4.5 ⚠️ ความเสี่ยงของการวางแบบ absolute

Jasper วาง element แบบพิกัดคงที่ + "stretch with overflow" · บนเอนจินเรา band เป็น HTML ธรรมดา:

- ที่อยู่ลูกค้ายาว 3 บรรทัดในกล่องสูง 5mm = **ล้น/ทับ** element ข้างล่าง
- **เคาะแล้ว (D-6 · 2026-12-13)**: band `page_header` / `summary` / `page_footer` เป็น **absolute ในกล่องสูงคงที่**
  และ element ข้อความ/ฟิลด์ทุกตัวมี 2 ตัวเลือกใน Properties:

  | คุณสมบัติ | ค่า | ค่าเริ่มต้น | compile เป็น |
  |---|---|---|---|
  | `overflow` (ข้อความยาวเกินกล่อง) | `ellipsis` · `clip` · `shrink` | **`ellipsis`** — ตัดแล้วต่อท้ายด้วย `…` | `overflow:hidden; text-overflow:ellipsis` |
  | `wrap` (ขึ้นบรรทัดใหม่) | `true` · `false` | **`false`** — บรรทัดเดียว ผู้ใช้ต้องเปิดเอง | `false` → `white-space:nowrap` · `true` → ตัดคำตามความกว้างกล่อง |

  - `wrap: true` + `ellipsis` → แสดงได้เท่าจำนวนบรรทัดที่กล่องสูงพอ บรรทัดสุดท้ายลงท้าย `…`
    (`-webkit-line-clamp` — จำนวนบรรทัด compiler คำนวณจาก `h` ÷ line-height; Gotenberg เป็น Chromium จึงน่าจะใช้ได้ แต่**ให้ P0 spike ยืนยันกับฟอนต์ TH Sarabun New**)
  - `wrap: true` ยัง**ไม่ดัน**ของข้างล่าง — กล่องสูงเท่าที่ผู้ใช้ลากไว้ อยากได้ 3 บรรทัดต้องลากกล่องให้สูงพอ
  - การขึ้นบรรทัดที่ผู้ใช้พิมพ์เองในข้อความคงที่ (Enter) มีผลเมื่อ `wrap: true` เท่านั้น (`white-space: pre-line`)
  - `shrink` = ย่อขนาดตัวหนังสือให้พอดีกล่อง (มีขนาดต่ำสุด) — ต้องมี script วัดในหน้า จึงทำ**หลัง** `ellipsis`/`clip` และอาจเลื่อนไป P4 ถ้า spike ชี้ว่ากระทบ paginator
  - cell ของตารางรายการ (Detail) ใช้คู่ตัวเลือกเดียวกันต่อคอลัมน์ — แต่ค่าเริ่มต้นของคอลัมน์ชื่อสินค้าควรเป็น `wrap: true`
    (แถวสูงตามเนื้อหาได้อยู่แล้ว เพราะ paginator วัดความสูงแถวจริง) ← **ข้อเสนอ ยังไม่ได้ถามเจ้าของงาน**
- "ดันของข้างล่างลง" (flow layout / stretch) เป็น P4 — ต้อง spike ก่อนว่า paginator วัดความสูง header ที่ยืดได้ถูกไหม
  (มันวัด `clientHeight` จริงอยู่แล้ว จึงน่าจะได้ แต่ยังไม่ได้พิสูจน์)

---

## 5 · API Catalog — "Swagger" ที่ admin console เลือกได้จริง

### 5.1 แหล่งข้อมูล

ทางที่เสนอ (**D-3**): **RPC กลางทุก BC** — `bootstrapApplication` สร้าง OpenAPI `document` **เสมอ**
(แยกออกจากด่าน exposure ของหน้า docs) แล้วทุก BC ตอบ cmd ใหม่ `ApiCatalogResources.GetOpenApiDocument`
→ report-bc เรียกทีละ BC ด้วย `sendWithContext` ตอน sync

| ทางเลือก | ผล |
|---|---|
| **RPC กลาง (เสนอ)** | ใช้ได้ใน prod ที่ปิดหน้า docs · ไม่ต้องมี basic-auth credential ใน report-bc · ไม่ต้องเปิด `json-docs` ออกนอก · ต้อง spike ว่า register handler กลางจาก `@lib/common` ได้โดยไม่ต้องเพิ่ม controller ทุก BC (+ `RmqAckInterceptor` บังคับ) |
| report-bc ยิง HTTP ไป `json-docs` | ต้องเปิด docs + เก็บ credential · ผูกกับ config ที่ prod ตั้งใจปิด |
| export ไฟล์ OpenAPI ตอน build แล้วแพ็กไปกับ report-bc | ไม่ต้องมี runtime call · แต่ catalog ผูกกับเวอร์ชันของ report-bc ไม่ใช่ของ BC ที่ deploy จริง (deploy แยก BC ได้) |

### 5.2 ตาราง `api_catalog_operations` (`erp_report`)

หนึ่งแถว = operation `GET` หนึ่งเส้น · เจ้าของ = `ApiCatalogOperationsService` (inject repository ที่เดียว)

| คอลัมน์ | ชนิด | หมายเหตุ |
|---|---|---|
| `id`, audit, soft-delete | `BaseEntity` | |
| `service` | `varchar(50)` | ชื่อ BC ตาม `apps/` เช่น `sales-bc` — คัดลอกจากชื่อ BC ที่ตอบ RPC (คนละ database ไม่มี FK) |
| `operation_id` | `varchar(200)` null | `operationId` จาก OpenAPI — **เก็บไว้แสดงผลเท่านั้น ไม่ใช่ตัวระบุ**: ไม่พบการตั้ง `operationIdFactory` ใน `bootstrap.util.ts` จึงน่าจะเป็นค่า default ของ Nest (`Controller_method`) ซึ่งเปลี่ยนเมื่อ rename method · ตัวระบุของ operation และกุญแจของ drift คือ **`service` + `method` + `path`** |
| `method` | `varchar(10)` | `GET` เท่านั้น — `@Check('chk_api_catalog_operations_method', …)` (**ต้องมี `@Check()` บน entity** ไม่งั้น `migration:generate` รอบหน้าลบทิ้ง) |
| `path` | `varchar(500)` | รูป OpenAPI: `/quotations/{id}` (ไม่รวม prefix `/<bc>/v1`) |
| `tag`, `summary` | `varchar` | ใช้จัดกลุ่ม/ค้นใน UI — `summary` ไม่ใส่ suffix `_th` (ไม่มีคู่ `_en` · `LocalizationInterceptor` จะไม่ไปยุบ) |
| `resource_type` | `varchar(100)` null | `type` ใน JSON:API (`quotations`) ถ้ารู้ |
| `response_kind` | `varchar(20)` | `single` \| `collection` \| `paginated` \| `raw` — ตัดสินว่าแกะ envelope ยังไง |
| `path_params` | `jsonb` | `[{ name, type, format, description }]` |
| `query_params` | `jsonb` | รวม `filter`/`or`/`sort`/`limit`/`relations` ที่เส้นนั้นรับ |
| `response_fields` | `jsonb` | field tree ที่ deref `$ref` แล้ว: `[{ path, type, format, is_localized, is_array, description, children }]` |
| `spec_hash` | `varchar(64)` | SHA-256 ของ operation — ใช้รู้ว่า "สัญญาเปลี่ยน" |
| `is_available` | `boolean` | `false` เมื่อ sync รอบล่าสุดไม่เจอเส้นนี้แล้ว (ไม่ลบ — เทมเพลตยังอ้างอยู่) |
| `last_synced_at` | `timestamptz` | |

- `uq_api_catalog_operations_service_method_path` · `idx_api_catalog_operations_service`
- **ไม่เก็บ** เส้นที่ไม่ใช่ `GET`, เส้น `@Public()`, เส้นที่คืน binary (PDF/blob), และเส้นของ `auth`/`storage`
  (denylist ต่อ service เป็น config — ไม่มีเหตุให้ใบพิมพ์อ่าน session หรือ signed URL)
- สิทธิ์ที่เส้นนั้นต้องใช้ (`@RequirePermission`) **ไม่อยู่ใน OpenAPI วันนี้** — ถ้าอยากโชว์ใน UI ว่า "ผู้พิมพ์ต้องมีสิทธิ์อะไร"
  ต้องเพิ่ม extension `x-permission` จาก decorator (งานเสริมเล็ก ๆ ใน `@lib/common` · P2 ถ้าทัน)

### 5.3 ตาราง `api_catalog_syncs`

รอบ sync หนึ่งครั้ง = หนึ่งแถว (รูปเดียวกับ `permission_sync_logs` / `POST /permission-syncs`):
`services` (text[]), `added_count`, `changed_count`, `removed_count`, `failed_services` (jsonb — BC ที่ไม่ตอบ),
`changes` (jsonb — รายการ operation ที่ `spec_hash` เปลี่ยน), `triggered_by`, `started_at`, `finished_at`

### 5.4 Endpoint (report-bc)

| Method · Path | Permission | ทำอะไร |
|---|---|---|
| `GET /api-catalog-operations` | `report:api_catalog_read` | list + `filter=service\|\|$eq\|\|sales-bc`, ค้น `summary`/`path` · paginated |
| `GET /api-catalog-operations/:id` | `report:api_catalog_read` | รายละเอียด + `response_fields` เต็ม |
| `POST /api-catalog-syncs` | `report:api_catalog_sync` | รัน sync (สร้างแถว log) |
| `GET /api-catalog-syncs` | `report:api_catalog_read` | ประวัติ sync |

### 5.5 Drift — เมื่อ API เปลี่ยนหลังออกแบบไปแล้ว

- ทุก dataset ของเทมเพลตเก็บ `spec_hash` ณ ตอนผูก · หลัง sync เทียบ: hash ไม่ตรง / `is_available = false`
  → หน้า list เทมเพลตขึ้นป้าย **"ต้องตรวจสอบ"** และ `GET /print-templates/:id` คืน `data_source_warnings`
- ไม่บล็อกการพิมพ์อัตโนมัติ (field ที่หายแค่พิมพ์ว่าง ตามพฤติกรรม `{{path}}` เดิม) — แต่ต้องมองเห็นได้
- sync ควรอยู่ใน `scripts/deploy-app.sh` หลัง deploy BC ใดก็ตาม (best-effort) + ปุ่มในหน้า admin

---

## 6 · หน้าจอ — 3 แท็บ

### 6.1 โครง

```
[ รายละเอียด ]  [ ออกแบบรายงาน ]  [ ออกแบบรายงาน (ขั้นสูง) ]
```

| แท็บ | `data-tab` | เนื้อหา | สิทธิ์ UI (manifest) |
|---|---|---|---|
| รายละเอียด | `details` | เหมือนเดิม · ย้าย select "เอนจิน" ไปแท็บขั้นสูง (โหมด designer บังคับ `banded`) | `page:view_print_templates` |
| ออกแบบรายงาน | `designer` | ใหม่ทั้งแท็บ (§6.2) | `component:print_template_designer` |
| ออกแบบรายงาน (ขั้นสูง) | `advanced` | **panel `report` เดิมยกมาทั้งก้อน** — parameters, mock data, HTML/JS editor, preview · เปลี่ยนแค่ id แท็บ + โหมดอ่านอย่างเดียวเมื่อ `editor_mode = 'designer'` | `component:print_template_html_editor` |

- แท็บเริ่มต้นตอนแก้ไข: ตาม `editor_mode` (`designer` → แท็บออกแบบ, `html` → แท็บขั้นสูง) · สร้างใหม่ → `details`
  และมีตัวเลือก "เริ่มด้วย: ออกแบบ / HTML" (default ออกแบบ)
- ปุ่ม topbar **ปรับใช้ / บันทึก / ประวัติ** ใช้ร่วมทั้ง 3 แท็บ — ยิงเส้นตามโหมด (§7.1)
- ผู้ใช้ที่ไม่มี `component:print_template_html_editor` **ไม่เห็นแท็บขั้นสูงเลย** = "โหมดของ user" ตามคำขอ
- ทุก handler ผูกแบบที่ `form.ejs` บน main ทำอยู่ (`data-on-click` / `data-on-submit` + `data-args` / `data-pass`, topbar ผ่าน `action`) — CSP เป็น `script-src 'self'` · `form.ejs` บน `develop` ยังเป็น `onclick` inline อย่าลอกจากตรงนั้น

### 6.2 แท็บ "ออกแบบรายงาน" — layout

> **หน้าจอจริงตั้งแต่ 2026-12-24 เป็น ribbon แบบโปรแกรมเอกสาร** — ดู §9 "UX — ใช้ง่ายแบบโปรแกรมเอกสาร" · ภาพด้านล่างเป็นร่างตอนวางแผน

```
┌────────────┬───────────────────────────────────────────────┬──────────────┐
│ ข้อมูล      │  [เลือก] [ข้อความ] [ฟิลด์] [รูป] [เส้น] [กรอบ]   │ คุณสมบัติ     │
│ ─ ชุดข้อมูล  │  [เลขหน้า] [รายการย่อย]   ⟲ ⟳  🔍 100%  ▦ grid  │ (ของ element │
│   ▸ quotation │ ┌───────────────────────────────────────────┐ │  ที่เลือก)    │
│     • number  │ │ Page Header                        48 mm  │ │ ตำแหน่ง x,y   │
│     • date    │ │   [โลโก้] [ชื่อบริษัท]     [ใบเสนอราคา]    │ │ ขนาด w,h      │
│   ▸ items[]   │ ├───────────────────────────────────────────┤ │ ผูกกับฟิลด์   │
│     • name    │ │ Detail (ตารางรายการ)                      │ │ รูปแบบ        │
│     • qty     │ │   # │ รายการ │ จำนวน │ ราคา/หน่วย │ รวม  │ │ ฟอนต์/ขนาด    │
│ ─ พารามิเตอร์ │ ├───────────────────────────────────────────┤ │ จัดแนว/เส้นขอบ│
│ ─ ระบบ       │ │ Summary                            55 mm  │ │ ล้น: ตัด/ย่อ   │
│   • เลขหน้า   │ ├───────────────────────────────────────────┤ ├──────────────┤
│   • ลายน้ำ    │ │ Page Footer                        10 mm  │ │ Outline      │
│ ─ ข้อมูลตัวอย่าง│ └───────────────────────────────────────────┘ │ (ต้นไม้ band │
│              │  [ ออกแบบ | ตัวอย่าง PDF ]                     │  → element)  │
└────────────┴───────────────────────────────────────────────┴──────────────┘
```

- **ซ้าย — ข้อมูล**: ชุดข้อมูล (field tree ลากลง canvas ได้) · พารามิเตอร์ของรายงาน · ตัวแปรระบบ · ข้อมูลตัวอย่าง
  (`mock_data` เดิม — แก้เป็น JSON ได้ หรือกด "ดึงจาก API" ใน P2)
- **กลาง — canvas**: กระดาษตามขนาดจริง (mm → px ตาม zoom), band เรียงบนลงล่าง ลากขอบปรับความสูง,
  snap กับ grid 1mm + เส้นนำสายตา, เลือกหลายชิ้น, จัดชิด/กระจาย, คัดลอก/วาง, undo/redo, ปุ่มลูกศรขยับ 0.5mm
- **Detail band ไม่ใช่ free-form** — เป็น **ตัวออกแบบคอลัมน์** (เพิ่ม/ลบ/ลากสลับ/ลากปรับกว้าง, หัวคอลัมน์, field,
  จัดแนว, บรรทัดย่อยใต้ชื่อ) เพราะเอนจินวางแถวเป็น `<tr>` และต้องสร้าง `filler-row` ให้ตรงตำแหน่ง
- **ขวา — คุณสมบัติ + Outline**
- **สลับ "ออกแบบ / ตัวอย่าง PDF"** — ตัวอย่างใช้ pipeline เดิม (PDF จริง) ส่ง `design` แทน `html_content` · debounce + ปุ่ม refresh
  (ไม่ re-render ทุกการลาก — Gotenberg รอบละ ~1–2 วิ และ `report-export` เคย 503 เมื่อ Gotenberg โดนใช้พร้อมกัน)
- กระดาษ `Roll80` (สลิป 80mm): ไม่มี band — P1 **ยังไม่รองรับใน designer** (แสดงข้อความให้ใช้โหมดขั้นสูง) · พิจารณาใน P4

### 6.3 Palette (P1)

| Element | compile เป็น | หมายเหตุ |
|---|---|---|
| ข้อความ (Static Text) | `<div>` + ข้อความ escape แล้ว | สองภาษาในกล่องเดียวพิมพ์เองได้ |
| ฟิลด์ (Text Field) | `<div>{{path}}</div>` | มี `label` นำหน้าได้ · ว่างแล้วซ่อนด้วย `:empty` (ต้องอยู่บรรทัดเดียว ไม่มี whitespace — บทเรียน BE-21) |
| รูป | `<img src="{{bind}}">` หรือ `data:` ที่ upload | upload → แปลงเป็น data URI ฝังใน design (จำกัดขนาด เช่น 200KB) |
| เส้น / กรอบ | `<div>` ที่มี border | สี `#000` เป็นค่าเริ่มต้น (BE-39: เทาหายบนกระดาษความร้อน) |
| เลขหน้า | `{{__page}}` / `{{__pages}}` / `{{__next_page}}` | |
| ตารางรายการ (Detail) | `detail-header` + `detail-row` + `filler-row` | หนึ่งตารางต่อเทมเพลต |
| รายการย่อย (List) — P4 | `<template data-repeat>` | ไม่ตัดหน้า |
| Fragment (subreport ใช้ซ้ำ) — P4 | inline ตอน compile | |

### 6.4 การเลือกเทคโนโลยีฝั่ง UI

- admin เป็น **EJS + vanilla JS bundle ด้วย esbuild** (`build-assets.mjs`) มี CodeMirror ใช้อยู่แล้ว — designer
  ควรเป็น **โมดูล vanilla แยกไฟล์** ใต้ `apps/iam/public/pages/print-templates/js/designer/` ไม่ใช่ยัดเพิ่มใน
  `print-templates.service.js` (1,153 บรรทัดแล้ว) และ **ไม่นำ framework เข้ามาเพื่อหน้าเดียว**
- ลาก/ปรับขนาด: เขียนบน Pointer Events เอง หรือใช้ไลบรารีเล็กที่ bundle ได้ (เช่น interact.js) — **เลือกใน P0 spike**
  เกณฑ์: ไม่มี `eval`/inline style ที่ชน CSP, bundle ได้, license เข้ากับโปรเจกต์
- ไม่ใช้ page-builder สำเร็จรูป (เช่น GrapesJS) — โมเดลของมันคือหน้าเว็บไหลต่อเนื่อง ไม่ใช่ band + พิกัด mm
  และ output เป็น HTML อิสระ ซึ่งขัดกับ "compile ฝั่ง server จาก design ที่ validate แล้ว"
- State: `design` object ตัวเดียว + command stack (undo/redo) · render canvas จาก state ทุกครั้ง

---

## 7 · Backend — schema · endpoint · service

### 7.1 `print_templates` / `print_template_histories` (P1)

**schema เริ่มที่ entity แล้ว `pnpm run migration:generate:report --name=…` เท่านั้น — ไม่เขียน DDL มือ**

| ตาราง | คอลัมน์ใหม่ | ชนิด | หมายเหตุ |
|---|---|---|---|
| `print_templates` | `editor_mode` | `varchar(20)` default `'html'` | `designer` \| `html` · `@Check('chk_print_templates_editor_mode', …)` · default ทำให้แถวเดิมทุกแถวถูกโดยไม่ต้อง backfill |
| | `design_bucket` / `design_path` | `varchar(255)` / `varchar(500)` null | design JSON อยู่บน storage โฟลเดอร์เดียวกับ HTML (`reports/print-templates/<id>/`) — เหตุผลเดียวกับ HTML: ไม่เอา blob เข้า Postgres |
| | `design_hash` | `varchar(64)` null | ข้าม upload เมื่อไม่เปลี่ยน (pattern เดียวกับ `html_hash`) |
| | `data_sources` | `jsonb` default `'[]'` | dataset + field mapping (§7.2) — **อยู่ใน Postgres** เพราะต้องอ่านทุกครั้งที่พิมพ์ และ query ย้อนได้ (`data_sources @> …` หาว่าเทมเพลตไหนใช้ operation นี้) |
| `print_template_histories` | `design_bucket` / `design_path` / `design_hash` | null | pointer ไฟล์ design ของเวอร์ชันนั้น (ไม่ลบ — เหมือน HTML) |

`IPrintTemplateHistorySnapshot` เพิ่ม `editor_mode`, `data_sources` → restore พาครบทั้งโหมด, dataset และไฟล์ design
(แก้ `buildSnapshot()`, `restoreVersion()`, `PrintTemplateHistoryResponseDTO`)

**Endpoint ที่เพิ่ม/แก้**

| Method · Path | Permission | หมายเหตุ |
|---|---|---|
| `PUT /print-templates/:id/design` | **`report:print_template_design`** (ใหม่) | รับ field ของแท็บรายละเอียด + `design` + `data_sources` + `mock_data` · **ไม่รับ** `html_content`/`js_content`/`template_engine` · server validate → compile → upload design + HTML → `editor_mode = 'designer'` → history |
| `PUT /print-templates/:id` (เดิม) | `report:print_template_update` (เดิม) | พฤติกรรมเดิม · เพิ่มกฎ: ถ้าแถวเป็น `designer` และ body มี `html_content` ต้องส่ง `editor_mode: 'html'` มาด้วย (= eject อย่างตั้งใจ) ไม่งั้น 400 — กัน client เก่า/สคริปต์ `PUT` ทับ design โดยไม่รู้ตัว |
| `POST /print-templates` (เดิม) | เดิม | รับ `editor_mode` + `design` ได้ (สร้างใหม่ในโหมด designer) — หรือแยก `POST /print-templates/designs`; เลือกตอน implement |
| `POST /print-templates/preview` (เดิม) | `report:print_template_render` | DTO เพิ่ม `design` (ทางเลือกแทน `html_content` — ต้องมีอย่างใดอย่างหนึ่ง) |
| `GET /print-templates/:id` (เดิม) | เดิม | hydrate `design` จาก storage (เหมือน `html_content`) + `data_source_warnings` |

> ⚠️ ทางที่ทับ design ของลูกค้าได้คือ **runbook `PUT /:id` ด้วยมือใน `_README.md`** ("Upload … deliberately"
> หลัง deploy แต่ละ BE-xx) — กฎ eject ข้างบนทำให้ `PUT` นั้นได้ 400 บนแถว `designer` แทนที่จะทับเงียบ ๆ ·
> ต้องเพิ่มใน runbook ว่าแถว `editor_mode = 'designer'` คือการแก้ของลูกค้า (เทียบ `html_hash` ไม่ได้แล้ว ให้ดู
> `editor_mode`) · `seed-print-templates.mjs` **ไม่ต้องแก้** — มันสร้างเฉพาะ code ที่ยังไม่มีแถว (`POST`) และไม่แตะแถวที่มีอยู่

**Service ใหม่ (โมดูล `print-template`)**

| Service | หน้าที่ |
|---|---|
| `ReportDesignValidatorService` | validate design ตาม schema v1: ชนิด element, พิกัดอยู่ในกระดาษ, `bind` เป็น path ที่ถูกรูป (`[\w.]+` — ตรงกับ regex ของ paginator), ขนาดรวม ≤ ขีดจำกัด, ไม่มี key แปลก |
| `ReportDesignCompilerService` | design → HTML banded (pure, ไม่มี I/O) — **มี unit spec แบบ golden file** |

### 7.2 `data_sources` — รูปร่าง (jsonb บน `print_templates`)

```jsonc
[
  { "key": "doc", "source": "params" },                       // push: ข้อมูลจากผู้เรียก (ของเดิม)

  { "key": "quotation", "source": "api",                      // pull (P2+)
    "api_catalog_operation_id": "<api_catalog_operations.id>",   // uuid ของแถว catalog ไม่ใช่ operationId ของ OpenAPI
    "spec_hash": "<hash ณ ตอนผูก>",
    "path_params":  { "id": { "from": "parameter", "key": "document_id" } },
    "query_params": { "relations": { "from": "constant", "value": "items" } },
    "root": "data.attributes",                                // จุดเริ่มหลังแกะ JSON:API envelope
    "fields": [
      { "key": "number",   "path": "quotation_number",  "type": "string" },
      { "key": "date",     "path": "document_date",     "type": "date",   "format": { "kind": "date", "calendar": "auto" } },
      { "key": "customer", "path": "customer_name",     "type": "localized", "format": { "kind": "localized", "locale": "auto" } },
      { "key": "total",    "path": "total",             "type": "number", "format": { "kind": "money", "decimals": 2 } },
      { "key": "items",    "path": "items", "type": "array", "fields": [
          { "key": "name", "path": "product_name", "type": "localized", "format": { "kind": "localized", "locale": "auto" } },
          { "key": "qty",  "path": "qty",          "type": "number",    "format": { "kind": "number", "decimals": 2 } } ] }
    ] },

  { "key": "customer", "source": "api",                       // dataset ลูก — param ผูกกับ field ของแม่ (= subreport parameter)
    "api_catalog_operation_id": "<…>",
    "path_params": { "id": { "from": "field", "dataset": "quotation", "path": "customer_id" } },
    "root": "data.attributes", "fields": [ /* … */ ] }
]
```

- ผลลัพธ์รวมเป็น `params` ก้อนเดียว: `{ quotation: {...}, customer: {...} }` → `{{quotation.number}}`,
  detail bind `quotation.items`
- `from`: `parameter` (ค่าที่ผู้พิมพ์ส่ง) · `field` (จาก dataset อื่น — ต้องไม่วน: ตรวจ DAG ตอน save, ลึกสุด 3 ชั้น) · `constant`
- **Format เป็นชุดปิด** (ไม่มีสูตรอิสระ ไม่มี `eval`): `text` · `number` · `money` · `date` / `datetime`
  (ผ่าน `toBusinessDate()`/`formatBusinessDateTime()` — `BUSINESS_TIMEZONE`, พ.ศ. เมื่อ locale = th, รูป
  `DD/MM/YYYY` ตาม BE-51) · `localized` (`{th,en}` → ตาม locale ของการพิมพ์, en ว่างถอยไป th) · `boolean`
  (ข้อความจริง/เท็จ) · `default` · `enum_label` (map ค่า → ป้าย) · P4: `baht_text`, `sum`/`count` ของ array
- validate ด้วย DTO ซ้อนชั้น (`class-validator`) — เป็น input จากผู้ใช้ที่ไป**ขับการเรียก API ภายใน**

### 7.3 Dataset executor (P2 preview · P3 พิมพ์จริง)

`DatasetResolverService` (report-bc) — รับ `data_sources` + report parameters + **token ของผู้เรียก** → คืน `params`

กฎความปลอดภัย (ทุกข้อบังคับ ไม่ใช่ข้อแนะนำ):

1. **URL ประกอบจาก catalog เท่านั้น**: `base_url[service]` (config allowlist) + prefix ของ BC + `path` ของ operation ·
   ค่า path param ถูก `encodeURIComponent` และ validate ตาม `format` (uuid → `isUUID`) — ไม่มีทางใส่ host/`..`/query เอง
2. **`GET` เท่านั้น** · ไม่ตาม redirect · timeout ต่อเส้น (เสนอ 10 วิ) · จำกัดขนาด response (เสนอ 5 MB) ·
   จำกัดจำนวน dataset ต่อเทมเพลต (เสนอ 8) และจำนวน request รวมต่อการพิมพ์ (เสนอ 20)
3. **Forward credential ของผู้เรียกเท่านั้น** (รูปแบบจริง — cookie หรือ Bearer — สรุปจาก spike ใน P0) — ไม่มี token = 401, ปลายทางตอบ 403 = ส่ง 403 ต่อพร้อมบอกว่า dataset ไหน
   (ไม่กลืนเป็นค่าว่าง — ใบพิมพ์ที่ "ว่างเพราะไม่มีสิทธิ์" อันตรายกว่า error)
4. **เส้น paginated**: ไล่หน้าจนครบหรือถึง `max_rows` (เสนอ default 500, เพดาน 5,000 — เท่ากับที่ `report-export` smoke ใช้) ·
   เกินเพดาน = error ชัดเจน ไม่ตัดทิ้งเงียบ ๆ
5. ยิง**นอก** transaction เสมอ (`.claude/rules/data-access.md` — ห้ามถือ pool slot ข้ามเครือข่าย)
6. log ต่อ dataset: operation, status, จำนวนแถว, ระยะเวลา — **ไม่ log เนื้อข้อมูล**

Config ใหม่ (report-bc): base URL ภายในของแต่ละ BC สำหรับ executor — เสนอ `<PREFIX>_INTERNAL_URL`
(ต้องตรวจตอน P2 ว่า deployment แบบ PM2 + Caddy/Kong มี address ภายในที่ report-bc เรียกถึงได้โดยไม่วนออก gateway;
ค่าจริงอยู่ใน `.env` เท่านั้น — ตัวอย่างในเอกสารใช้ `http://127.0.0.1:<port>` / `example.com`)

**Endpoint**

| Method · Path | Permission | เฟส |
|---|---|---|
| `POST /print-templates/data-previews` | `report:print_template_data_preview` | P2 — รับ `data_sources` (ยังไม่ save) + parameters → คืน `params` ที่ resolve แล้ว + สถิติต่อ dataset · ใช้เติม "ข้อมูลตัวอย่าง" และ preview ด้วยข้อมูลจริง |
| `POST /print-templates/:id/runs` | `report:print_template_run` | P3 — พิมพ์จริงแบบ pull: resolve → render → เก็บไฟล์ → เขียน `print_template_runs` → คืน signed URL |
| `GET /print-template-runs` | `report:print_template_run_read` | P3 — ประวัติการรัน |

### 7.4 ตาราง `print_template_runs` (P3 · `erp_report`)

ใช้กับเทมเพลตชนิด `api` เท่านั้น — เอกสารทางการยังเขียน `document_prints` ตามเดิม (สองตารางไม่ปนกัน:
`document_prints` ผูก `document_type_id` + เอกสารต้นทาง + ลำดับต้นฉบับ/สำเนา ซึ่งรายงานกำหนดเองไม่มี)

| คอลัมน์ | หมายเหตุ |
|---|---|
| `print_template_id` (FK ตารางเดียวกัน, `RESTRICT`), `print_template_version` | คัดลอกจาก `print_templates.current_version` ณ ตอนรัน |
| `parameters` jsonb | ค่าที่ผู้พิมพ์ส่งมา |
| `params` jsonb null | ข้อมูลที่ resolve แล้วและใช้ render จริง — **เก็บเต็ม 90 วัน** แล้ว job ล้างเป็น `null` (D-5) |
| `params_hash` `varchar(64)` | SHA-256 ของ `params` — อยู่ถาวร แม้ `params` ถูกล้างแล้ว |
| `expires_at` `timestamptz` | `run_at` + อายุเก็บ ณ ตอนรัน · `idx_print_template_runs_expires_at` |
| `purged_at` `timestamptz` null | เวลาที่ job ล้าง `params` + ลบไฟล์ PDF จาก storage (`bucket`/`path` คงไว้เป็นร่องรอย · `GET` ของแถวที่ล้างแล้วไม่คืน signed URL) |
| `dataset_stats` jsonb | ต่อ dataset: operation, status, rows, duration_ms |
| `locale`, `bucket`, `path`, `file_size` | ไฟล์ PDF — ถูกลบจาก storage พร้อม `params` เมื่อครบอายุ |
| `run_by` (อ้างอิง `users.id` ใน iam — คนละ database ไม่มี FK), `run_at` `timestamptz` | |
| `idempotency_key` null + unique | กันกดรัว |

---

## 8 · Permission — 2 plane + กับดักลำดับ deploy

### 8.1 api-plane (ใหม่ทั้งหมดอยู่ใน report-bc)

| Permission | ชื่อ (th / en) | เฟส |
|---|---|---|
| `report:print_template_design` | ออกแบบเทมเพลตพิมพ์เอกสาร (โหมดออกแบบ) / Design print template | P1 |
| `report:api_catalog_read` | ดูรายการ API สำหรับออกแบบรายงาน / View API catalog | P2 |
| `report:api_catalog_sync` | อัปเดตรายการ API / Sync API catalog | P2 |
| `report:print_template_data_preview` | ดึงข้อมูลตัวอย่างจาก API / Preview template data | P2 |
| `report:print_template_run` | พิมพ์รายงานกำหนดเอง / Run custom report | P3 |
| `report:print_template_run_read` | ดูประวัติการพิมพ์รายงานกำหนดเอง / View report runs | P3 |

`report:print_template_update` (เดิม) = สิทธิ์แก้ **HTML/JS ดิบ** ต่อไป → บทบาท "ผู้ออกแบบ" ได้
`_read` + `_design` + `_render` โดย**ไม่**ได้ `_update` — ฝั่ง server บังคับจริงเพราะเส้น `/design` ไม่รับ HTML

### 8.2 ui-plane — `apps/iam/ui-permissions.manifest.json`

ใต้ `page:view_print_templates` (component สืบ resource `page_print_templates` ของหน้า):
`component:print_template_designer` · `component:print_template_html_editor` · `component:api_catalog_sync`

### 8.3 ⚠️ ลำดับ deploy (`.claude/rules/permissions.md` — พังจริงมาแล้ว 2 รอบ)

pipeline รัน `migration:run` **ก่อน** `permissions:sync` ตัวจริง → grant migration ที่ไปพร้อม decorator ใหม่
หา row ใน `permissions` ไม่เจอ แล้ว **grant 0 แถวแบบเงียบ** ได้ 403 ตอนใช้งานจริง

→ **ทุกเฟสที่เพิ่ม permission ต้อง 2 deploy**: (1) โค้ด + `@RequirePermission()` + manifest → รอ sync สร้าง catalog row
(2) grant migration ใน `erp_iam` ให้ policy ที่ไม่ใช่ super admin (super admin ได้เองจาก sync) ·
ระหว่างสอง deploy ฟีเจอร์ใช้ได้เฉพาะ super admin — ยอมรับได้เพราะเป็นของใหม่ทั้งหมด

---

## 9 · แผนงานเป็นเฟส

ขนาดงานเป็น**ประมาณการหยาบ** (คน-วันของ dev 1 คนที่รู้โค้ดชุดนี้) — P0 จะปรับตัวเลขของ P1–P2 ให้

| เฟส | ได้อะไร | ขึ้นกับ | ขนาด |
|---|---|---|---|
| **P0** | Spike + เคาะ §10 | — | 2–3 วัน |
| **P1** | 3 แท็บ + designer ใช้งานได้กับ mock data + compile → banded | — (เคาะครบแล้ว) | 12–16 วัน |
| **P2** | API catalog + dataset + format + preview ข้อมูลจริง | — | 10–14 วัน |
| **P3** | พิมพ์จริงแบบ pull + ประวัติการรัน + job ล้างตามอายุ | P2 | 7–9 วัน |
| **P4** | subreport / รายการย่อย / fragment / ตัวแปรรวม / เงื่อนไข / flow layout | P1–P3 | 10–15 วัน (แบ่งย่อยได้) |
| **P5** | ย้ายเทมเพลตที่ส่งมอบแล้วมาเป็น design + เอกสาร + คู่มือ | P1 (+P4 บางส่วน) | 5–10 วัน |

### P0 — Spike + ตัดสินใจ

- [ ] เคาะที่เหลือ: D-2 (§10 — ไม่บล็อก) · spike ยืนยัน `-webkit-line-clamp` + ellipsis ใน Gotenberg (D-6)
- [ ] **Spike compiler**: เขียน design ของ `quotation.html` ด้วยมือ → compile → เทียบ PDF กับของจริง
      (เกณฑ์ผ่าน: จำนวนหน้า + ตำแหน่ง band ตรง, ต่างได้ระดับ sub-mm) — พิสูจน์ว่าโมเดล absolute + ตารางคอลัมน์พอ
- [ ] **Spike canvas**: ลาก/ปรับขนาด/snap บนหน้า EJS ภายใต้ CSP `script-src 'self'` + เลือกไลบรารี (หรือเขียนเอง)
- [ ] **Spike catalog RPC**: สร้าง OpenAPI document โดยไม่ mount docs + ตอบผ่าน RPC กลาง 1 BC ·
      วัดขนาด document (ถ้าใหญ่เกิน payload RMQ ที่สบายใจ → ส่งเฉพาะ `GET` ที่กรองแล้วจากฝั่ง BC)
- [ ] ยืนยัน base URL ภายในที่ report-bc เรียก BC อื่นผ่าน HTTP ได้ในทุกรูปแบบ deploy (dev, PM2+Caddy, HA)
- [ ] **Spike credential forwarding** (ทางเลือก A ของ §3.2 ยืนอยู่บนข้อนี้): admin console ยืนยันตัวด้วย **cookie
      `access_token`** ไม่ใช่ header `Authorization` และ OpenAPI ประกาศ `x-csrf-token` ไว้ด้วย — ต้องรู้ว่า executor
      ดึง credential ของผู้เรียกจาก request ยังไง, ส่งต่อเป็น Bearer แล้ว `AuthGuard` ปลายทางรับไหม, `GET` ต้องใช้ CSRF ไหม,
      และ access key (machine client) ผ่านทางเดียวกันได้ไหม
- [ ] เปิดบทความ Jaspersoft "Subreports" ที่เจ้าของงานแนบ (เปิดจากเบราว์เซอร์ — เครื่องมืออัตโนมัติโดน 403) แล้วเทียบกับ §2

### P1 — แท็บ + Designer MVP (ข้อมูลจาก `params`/mock เท่านั้น)

**Backend (report-bc)**
- [x] entity: `print_templates` (+`editor_mode`, `design_*`, `data_sources`), `print_template_histories` (+`design_*`) → `migration:generate:report`
      (ตรวจ SQL: ต้องเป็น `ADD COLUMN` ล้วน, default ครบ — ระวัง NOT NULL ไม่มี DEFAULT บนแถวเดิม)
- [x] `IPrintTemplateHistorySnapshot` + `buildSnapshot()` + `restoreVersion()` + response DTO
- [x] `ReportDesignValidatorService`, `ReportDesignCompilerService` (+ golden-file spec)
- [x] `PUT /print-templates/:id/design` + **`POST /print-templates/designs`** (สร้างใหม่ — แยก path เพราะ `POST /print-templates` บังคับ `html_content`) · `preview` รับ `design` · `GET /:id` hydrate `design` (แยกเป็น `findByIdWithDesign()` — `findById()` ที่การพิมพ์จริงใช้ไม่ดึงแบบ) · กฎ eject บน `PUT /:id`
- [x] `resolvePrintFontScale()` / `resolveVisibleItemColumns()` รองรับเทมเพลตโหมด designer (§4.4) — อ่าน `layout_config.base_font_size_px` / `item_column_keys` ที่ server เขียนตอนบันทึกแบบ · clamp 9–16px ตอนพิมพ์ (D-7 ตามข้อเสนอ — **ยังรอยืนยัน**)
- [x] `_README.md`: runbook `PUT` ต้องเช็ก `editor_mode` ก่อน (แถว `designer` = ของลูกค้า ห้ามทับ)
- [x] `@RequirePermission('report:print_template_design', …)` (deploy ที่ 1) · [x] grant migration `GrantPrintTemplateDesignerPermissionsToTemplateEditors` (deploy ที่ 2 หลัง PR #124 merge — ผู้ถือ `report:print_template_update` ได้ทั้ง 7 สิทธิ์)

**Admin UI (iam)**
- [x] `form.ejs`: 3 แท็บ · panel `report` → `advanced` (ย้าย ไม่เขียนใหม่) · panel `designer` ใหม่
- [x] โมดูล `designer/` (`design-model.js` + `report-designer.js`): state + undo/redo, canvas (Pointer Events + CSSOM), band resize, palette P1, properties, แผงข้อมูล (จาก `mock_data` + ตัวแปรระบบ), ตัวออกแบบคอลัมน์ของ Detail, ดูตัวอย่าง PDF, อัปโหลดรูปคงที่
      · **ลบได้ทุกส่วน (2026-12-14 · ผู้ใช้ถามว่าทำไมลบตารางไม่ได้):** เดิม Delete/Backspace ลบได้แค่กล่อง และตารางถอดได้เฉพาะ checkbox "แถบที่ใช้" ในแผงหน้ากระดาษ (ซ่อนอยู่ตอนเลือกตาราง) · ตอนนี้คลิกแถบใดก็ได้ → canvas รับ focus → Delete/Backspace/ปุ่มลบ ลบทั้งแถบ (`detail`/`summary`/`page_footer_last` → `null`; `page_header`/`page_footer` ที่ validator บังคับมี → `{ height_mm: 0, elements: [] }`) · ปุ่ม "ล้างทั้งหน้า" = หน้าเปล่า · smoke หน้าจอครอบ: Backspace ลบตาราง → undo กลับ, ล้างทั้งหน้า → preview PDF ได้
      · **ยังไม่ทำใน P1:** outline (รายการกล่องเป็น tree), เลือกหลายกล่อง/จัดแนว/snap เส้นนำ, copy-paste, handle ปรับขนาดมีมุมเดียว (ล่างขวา), field tree จาก `parameters[]` (ใช้ `mock_data` อย่างเดียว — Mock Data ยังแก้ที่แท็บขั้นสูง)
- [x] โหมด: แบนเนอร์/เริ่มออกแบบใหม่/eject (ใช้ `showConfirmDialog`) · แท็บขั้นสูงอ่านอย่างเดียวเมื่อ `designer` (ล็อก HTML/JS + ขนาดกระดาษ/แนว/เอนจินในแท็บรายละเอียด) · บันทึกในโหมด designer ไปเส้น `/design` / `/designs`
- [x] ประวัติ/กู้คืน ทำงานกับเวอร์ชันโหมด designer (preview เวอร์ชันเก่าใช้ HTML ที่ compile เก็บไว้ — ไม่ต้องแก้)
- [ ] manifest: `component:print_template_designer`, `component:print_template_html_editor` — **เลื่อนออกจาก P1 โดยตั้งใจ**: ถ้าครอบแท็บขั้นสูงด้วย `component:*` ใหม่ บทบาทเดิมที่ไม่ใช่ super admin จะมองไม่เห็น HTML editor ทันทีจนกว่าจะมี grant (ถอยหลัง) · ตอนนี้ปุ่ม "เริ่มออกแบบ" ซ่อนตามสิทธิ์ api `report:print_template_design` ฝั่ง client และ server บังคับจริง — ทำ manifest พร้อม grant migration ใน deploy ที่สอง

**Verify / Docs**
- [x] smoke `apps/report-bc/test/smoke/print-template-designer.smoke.mjs`: สร้างเทมเพลตโหมด designer → preview ได้ PDF →
      save → `GET` ได้ `editor_mode=designer` + `html_hash` → render ผ่าน `/render` → eject → restore กลับ designer ·
      ตรวจ `PUT /:id` + `html_content` บนแถว designer โดยไม่ส่ง `editor_mode` = 400 · ตรวจ font scale + ซ่อนคอลัมน์ยังทำงาน
      · **smoke ยังไม่ครอบ:** การซ่อนคอลัมน์ต่อประเภทเอกสารบนเทมเพลตโหมด designer (unit spec เท่านั้น — ส่วนการพิมพ์ใบเสนอราคาจริงผ่านเทมเพลตโหมด designer + clamp 20→16px มีใน smoke แล้ว) และการกู้คืน snapshot รุ่นก่อนมี `editor_mode` (ครอบด้วย default ในโค้ด ไม่มีข้อมูลเก่าให้ยิง)
- [x] `pnpm verify report-bc` + `pnpm verify iam` — เขียวทั้งคู่ 2026-12-13 (+ smoke หน้าจอ `apps/iam/test/smoke/print-template-designer-page.smoke.mjs`: headless Chrome ออกแบบ → ลาก → undo → บันทึก → เปิดใหม่ → preview)
      · ⚠️ **กับดักที่เจอ 2026-12-13:** DB ใช้ร่วมกับ main — ทุก deploy ของ main รัน `permissions:sync` จาก tree ที่ยังไม่มี decorator ของ branch นี้ แล้ว **soft-delete `report:print_template_design`** (เกิดจริง 2 นาทีหลัง sync จาก branch → smoke 403) · ก่อน verify ต้อง sync จาก branch ใหม่ทุกครั้งที่ main deploy (ตรวจ diff ก่อนว่าไม่ลบของ main) จนกว่า branch นี้จะ merge
- [ ] `srs-p6.html` (โมเดล design, `editor_mode`) · `api-workflow-guide.html` (เส้นใหม่) · `_README.md` (หัวข้อ designer + กฎ runbook `PUT`) · ตารางเฟสในไฟล์นี้

**เกณฑ์จบ P1**: ผู้ใช้ที่ไม่มีสิทธิ์ HTML สร้างใบเสนอราคาหน้าตาใช้งานได้จาก mock data, ผูกกับ document type แล้ว
พิมพ์ผ่าน `POST /quotations/:id/print` ได้จริง (ต้นฉบับ/สำเนา, ลายน้ำ DRAFT, ขนาดตัวหนังสือ ยังถูก)

### P2 — API Catalog + Dataset + Preview ข้อมูลจริง

- [x] `@lib/common`: สร้าง OpenAPI document เสมอ (lazy — สร้างตอนมีคนขอครั้งแรก) + RPC `common.api-catalog.get-open-api-catalog` (`ApiCatalogEventsController` ใน `CommonModule` · `RmqAckInterceptor` + `RpcExceptionsFilter`) · ตอบเฉพาะ GET + schema ที่อ้างถึง (sales-bc ≈ 242 KB) · `x-permission` ไม่ต้องทำ — มี `x-required-permission` อยู่แล้ว
      · **พบระหว่างทาง (แก้แล้ว):** `TRANSPORT=tcp` (fallback ที่ rule บอกว่ามี) ใช้ไม่ได้เลยสักเส้น — `RmqAckInterceptor` เรียก `getChannelRef()` บน TcpContext → ทุก RPC ตอบ 500 · แก้ให้ข้ามเมื่อไม่มี channel + unit test
- [x] โมดูลใหม่ `api-catalog` ใน report-bc: entity 2 ตัว → `migration:generate:report` · sync service (กรอง `GET`, deref `$ref`,
      จำแนก `response_kind`, flatten field tree, `spec_hash`, mark `is_available`) · controller 2 ตัว · proxy-service ต่อ BC ใต้ `integrations/`
- [x] `DatasetResolverService` + formatter ชุดปิด (unit spec ต่อ formatter — โดยเฉพาะวันที่ข้ามเที่ยงคืน/17:00 UTC) + `POST /print-templates/data-previews`
- [x] DTO validate `data_sources` (ซ้อนชั้น, DAG, ขีดจำกัด) · กฎ "เทมเพลตที่ผูก document type ห้ามมี `api`" (ทั้งตอน save เทมเพลต **และ** ตอนผูก document type → `DocumentTypesService`)
- [x] config `<PREFIX>_INTERNAL_URL` (ไม่บังคับ — ค่าเริ่มต้น loopback + `<PREFIX>_MODULE_HTTP_PORT`) + `.env.example` · deny-list = auth/storage ไม่อยู่ในแค็ตตาล็อกตั้งแต่ต้น
- [x] UI: "เพิ่มชุดข้อมูลจาก API" (เลือก BC → ค้น operation → ผูก param → ติ๊ก field/ตั้งชื่อ/format → "ทดสอบดึงข้อมูล") ·
      ปุ่ม "ใช้เป็นข้อมูลตัวอย่าง" (เขียนลง `mock_data`) · ป้าย drift · ปุ่ม sync catalog
- [ ] `scripts/deploy-app.sh`: sync catalog หลัง deploy (best-effort)
- [ ] permissions 3 ตัว (2 deploy) + manifest — ทำแล้ว 2 ตัว (`report:api_catalog_read`, `report:api_catalog_sync`, deploy ที่ 1) · `report:print_template_data_preview` มากับชิ้น dataset
- [ ] smoke `api-catalog.smoke.mjs` (`needs: ['sales-bc', 'inventory-bc']`): sync → เจอ `GET /quotations/{id}` →
      data-preview ด้วย token จริง ได้ field ตาม format · token ที่ไม่มี `quotation:view` → 403 · path param ที่ไม่ใช่ uuid → 400 ·
      **SSRF**: พยายามใส่ `api_catalog_operation_id` ปลอม / param ที่มี `../` / host → ถูกปฏิเสธ
- [ ] docs: `srs-p6.html`, `api-workflow-guide.html`, `backend-convention.html` (ถ้าเพิ่ม `x-permission`), ไฟล์นี้

**ผล P2 ชิ้นที่ 1 — API catalog (2026-12-13)**

- sync จริงครั้งแรก: **211 GET endpoint จาก 6 BC** · sync ซ้ำบนโค้ดเดิม = ไม่เพิ่ม/ไม่ลบอะไร (smoke `api-catalog.smoke.mjs`)
- ตาราง `api_catalog_operations` เพิ่ม `required_permission` (ไม่อยู่ใน §5.2 เดิม — ใช้บอกผู้ออกแบบว่าผู้พิมพ์ต้องมีสิทธิ์อะไร) · `api_catalog_syncs` เพิ่ม `unchanged_count`
- RPC ของ catalog ยิง **ครั้งเดียว ไม่ retry** (timeout 30 วิ) — sync ถามทุก BC พร้อมกันและตอบทาง HTTP จึงต้องจบใต้ read timeout 60 วิ ของ gateway
- verify บน RMQ ปกติใช้ได้ — ทุก BC ตอบ catalog RPC ครบในทุกรอบที่รัน (ข้อกังวลว่า consumer ของโค้ด main บน broker ร่วมจะแย่งข้อความ **ไม่เกิดจริง**) ·
  ถ้าต้องการตัด broker ออก: `TRANSPORT=tcp` + `*_MODULE_MICROSERVICE_HOST=127.0.0.1` + iam แยกพอร์ต (3402/4402) — ใช้ได้หลังแก้ `RmqAckInterceptor` ข้างบนแล้ว
- ⚠️ **แก้ข้อสรุป §14.3:** `*_MODULE_MICROSERVICE_HOST` **ไม่ใช่**ที่อยู่ที่ report-bc เรียก BC ทาง HTTP ได้เสมอ — ใน `.env` ของเครื่อง dev ค่าเหล่านี้ชี้ไปเครื่องอื่น ·
  executor ของ dataset (ชิ้นถัดไป) จะใช้ `<PREFIX>_INTERNAL_URL` ค่าเริ่มต้น `http://127.0.0.1:<PREFIX>_MODULE_HTTP_PORT` (PM2 เครื่องเดียว) และ deploy หลายเครื่องต้องตั้งเอง

**ผล P2 ชิ้นที่ 2 — dataset resolver (2026-12-13)**

- `POST /print-templates/data-previews` (`report:print_template_data_preview`) — โมดูลใหม่ `dataset` (ไม่ใส่ใน `PrintTemplateModule` เพื่อไม่ให้ต้อง import แค็ตตาล็อก)
- `data_sources[]` ที่ implement จริงต่างจากร่าง §7.2: `path_params`/`query_params` เป็น **array ของ `{ name, from, key, value, dataset, path }`** (ไม่ใช่ object) เพื่อให้ validate ด้วย DTO ได้ ·
  ไม่มี `root` (ตัดสินจาก `response_kind` ของแค็ตตาล็อก) · `format` เป็น `{ kind, decimals, true_label, false_label, labels }` · `default_value` ต่อฟิลด์ · `max_rows` ต่อชุด
- ขีดจำกัดที่สอดคล้องกัน: 500 แถว/หน้า (เท่า `QUERY_MAX_LIMIT` ค่าเริ่มต้น) · ≤ 20 request · `max_rows` ≤ 5,000 (= 10 request) · **รวมทั้งครั้ง ≤ 45 วิ** (timeout ต่อเส้นถูกตัดตามเวลาที่เหลือ) · key ห้ามลงท้าย `_th`/`_en`
- `from: field` อ่านได้เฉพาะชุด **ระเบียนเดียว** — ต่อแถวของ list คือ subreport (ยังไม่ทำ · รอคำตอบเรื่องย้าย subreport มา P2)
- smoke `print-template-data-preview.smoke.mjs`: อ่านใบเสนอราคาจริงพร้อม `relations=items` และ list ที่กรองด้วย constant · ตรวจค่ากับ DB ของ sales-bc · id ไม่ใช่ uuid / query สงวน / พารามิเตอร์ไม่ส่ง / operation ปลอม / แถวเกิน → ถูกปฏิเสธ · ผู้ใช้ที่มีแค่สิทธิ์ preview แต่ไม่มี `quotation:view` → **403 `DATASET_FORBIDDEN`** ระบุชุดและสิทธิ์
- ~~ยังเปิด: ชุดระเบียนเดียวที่มี `items` ซ้อนป้อนตารางไม่ได้~~ → ปิดในชิ้นที่ 3 ด้วย `is_item_rows`

**ผล P2 ชิ้นที่ 3 — บันทึก `data_sources` (2026-12-13)**

- `data_sources` ผ่าน `POST /designs` / `PUT /:id/design` (ไม่ส่ง = คงเดิม · `null`/`[]` = ล้าง) · ประทับ `spec_hash` จากแค็ตตาล็อกเมื่อไม่ได้ส่ง · `GET /:id` คืน `data_source_warnings`
- `is_item_rows` ต่อฟิลด์ array ระดับบนของชุดระเบียนเดียว → แถวไปที่ `items` ระดับบนสุด · แหล่งแถวได้แหล่งเดียวต่อเทมเพลต
- กฎสองทาง: `PRINT_TEMPLATE_USED_BY_DOCUMENT_TYPE` (บันทึกชุดข้อมูลบนเทมเพลตที่ประเภทเอกสารใช้) · `DOCUMENT_TYPE_TEMPLATE_READS_API` (ผูกประเภทเอกสารกับเทมเพลตที่อ่าน API — ตรวจใน transaction หลังเขียน จึง rollback ทั้งก้อน)
- ช่องโหว่ที่รู้และยอมรับ: บันทึกเทมเพลตกับผูกประเภทเอกสารพร้อมกันแบบ race ผ่านทั้งคู่ได้ (ตรวจแยก transaction) · กู้คืนเวอร์ชันจากประวัติที่มีชุดข้อมูลไม่ผ่านกฎนี้ — ยังไม่มีผู้ใช้ ทำทีหลังถ้าจำเป็น
- smoke `print-template-data-sources.smoke.mjs`

**ผล P2 ชิ้นที่ 4 — หน้าจอชุดข้อมูล (2026-12-14)**

- `apps/iam/public/pages/print-templates/js/designer/dataset-editor.js` + แผงในแท็บออกแบบ + dialog แก้ชุดข้อมูล/ผลทดสอบ · บันทึกพร้อมแบบ (`data_sources` ใน payload ของ `/design`)
- แก้ชุดข้อมูลแล้วกด "ใช้ชุดข้อมูลนี้" = ผูกกับสัญญาปัจจุบัน (`spec_hash` ใหม่) → ล้างป้าย drift ของชุดนั้น
- smoke iam `print-template-datasets-page.smoke.mjs` (headless Chrome: ค้น endpoint → ผูก → เลือกฟิลด์ + item rows → ทดสอบกับใบเสนอราคาจริง → ใช้เป็นข้อมูลตัวอย่าง → บันทึก → อ่านกลับ)
- **ยังไม่ทำใน P2:** ปุ่ม sync ใน `scripts/deploy-app.sh` (แก้ไฟล์นี้ = redeploy ทุก BC — ทำพร้อม deploy รอบอื่น) · ~~grant migration~~ → ทำแล้ว (ดูด้านบน)

### P3 — พิมพ์จริงแบบ pull

- [x] entity `print_template_runs` → migration · `PrintTemplateRunsService` (resolve นอก transaction → render → เก็บ → insert)
- [x] `POST /print-templates/:id/runs` (+ idempotency) · `GET /print-template-runs` (+ `/:id` พร้อม params และ URL)
- [x] `PrintTemplateRunJobsController` (`@Cron`): ล้าง `params` + ลบ PDF ของแถวที่ `expires_at` ผ่านแล้ว → `purged_at` ·
      dep tree ต้อง static (`ModuleRef`) และ lock ต่อ tick เพราะ PM2 มี 2 worker · ลบไฟล์ผ่าน RPC `Storage.Remove` นอก transaction ·
      smoke: แถวที่ตั้ง `expires_at` ย้อนหลัง ถูกล้างและ `GET` ไม่คืน URL
- [x] ปุ่ม "พิมพ์ทดสอบด้วยข้อมูลจริง" ในหน้า admin · ประวัติการรัน — ทำเป็น **dialog ต่อเทมเพลต** ในแผงชุดข้อมูล (ไม่ใช่หน้า list แยก: ไม่ต้องเพิ่มหน้า เมนู และ ui permission ใหม่) · หน้า list รวมทุกเทมเพลตเลื่อนไปทำเมื่อมีคนขอ
- [ ] FE: ส่ง issue ให้ทีม frontend — จุดเรียกใช้รายงานกำหนดเอง (เมนู/ปุ่มพิมพ์) + UI กรอก report parameter จาก `parameters[]`
- [ ] permissions 2 ตัว (2 deploy) · smoke `print-template-runs.smoke.mjs` · docs

**ผล P3 ชิ้นที่ 1 — พิมพ์แบบ pull (2026-12-14)**

- โมดูลใหม่ `print-template-run` · ตาราง `print_template_runs` (migration `AddPrintTemplateRuns`) · PDF เก็บใต้ `reports/print-template-runs/` (`render()` รับ `storage_key_prefix`)
- อายุเก็บ: env `PRINT_TEMPLATE_RUN_RETENTION_DAYS` (ไม่บังคับ, ค่าเริ่มต้น 90 — ตามข้อเสนอใน §10.1) · `expires_at` คิดตอนพิมพ์
- idempotency: key ซ้ำ = คืนการพิมพ์เดิม (`is_replay`) · สองคำขอพร้อมกันที่ key เดียวกัน → ตัวที่ insert ไม่ทันได้ผลของตัวที่ชนะ (PDF ของตัวแพ้ค้างใน storage โดยไม่มีแถวอ้าง — ยอมรับ)
- smoke `print-template-runs.smoke.mjs`

**ผล P3 ชิ้นที่ 2 — ล้างเมื่อครบอายุ (2026-12-14)**

- `@Cron` ทุกชั่วโมง นาทีที่ 17 (`ScheduleModule.forRoot()` ใน report-bc เป็นครั้งแรก) · resolve service ผ่าน `ModuleRef` · lock ต่อชั่วโมง (`ScheduledJobLockService`)
- `POST /print-template-run-purges` (`report:print_template_run_purge`): ล้างที่ครบอายุทันที หรือ `print_template_run_ids` = ลบก่อนครบอายุ (คำขอลบข้อมูลส่วนบุคคล) — และเป็นทางเดียวที่ smoke พิสูจน์การล้างได้ เพราะ DB helper ของ smoke เป็น read-only (ย้อน `expires_at` เองไม่ได้)
- ลบไฟล์ก่อนแล้วจึงล้างแถว · ลบไม่สำเร็จ = ลองใหม่รอบหน้า

### P4 — ความสามารถขั้นสูง (แบ่งส่งทีละชิ้น ไม่ต้องครบ)

- [x] Element **รายการย่อย** (`data-repeat`) — คอลัมน์ `list_bind`/`list_text`/`max_list_rows` อ่านข้อมูลที่ซ้อนมาแล้ว (P4 ชิ้นที่ 1, 2026-12-14)
- [x] dataset ลูกแบบ **ต่อแถว** สำหรับ endpoint ที่ไม่มี relation — `join` · batch `filter=<fk>||$in||…` ครั้งละ 40 id แล้วจับคู่กลับตาม fk (P4 ชิ้นที่ 2, 2026-12-14)
- [x] **Fragment template** (subreport ใช้ซ้ำ): `template_kind = fragment` + element `fragment` ที่เก็บ**สำเนา** + `design_hash` (pin) — compile ไม่ต้องอ่านต้นฉบับ (P4 ชิ้นที่ 5, 2026-12-15)
- [x] Computed: `sum`/`count`/`baht_text` — `aggregate` บนฟิลด์ + `totals` ของชุดแบบรายการ (P4 ชิ้นที่ 3, 2026-12-14)
- [x] เงื่อนไขแสดงผลแบบง่าย — `show_if: { bind, when: filled | empty }` บนกล่อง · ทำด้วย CSS `:has(:empty)` ใน compiler แทน class จาก resolver จึงใช้ได้กับการพิมพ์เอกสารด้วย (P4 ชิ้นที่ 4, 2026-12-15)
- [x] Flow layout / stretch-with-overflow (§4.5) — `should_stretch` + `max_lines`, CSS grid ต่อแถบ ไม่แก้ paginator (P4 ชิ้นที่ 6, 2026-12-15)
- [x] รองรับ `Roll80` — compile แบบไม่มี page band → ทางต่อเนื่องของ paginator (P4 ชิ้นที่ 7, 2026-12-15)
- [ ] (ไม่ผูกมัด) ตารางหลักตัวที่สองที่ตัดหน้าเอง — แก้ `paginator.inline.js`

**ผล P4 ชิ้นที่ 1 — รายการย่อยต่อแถว (2026-12-14)**

- `IReportDesignColumn` + `list_bind` (`row.<path>`), `list_text` (`{field}`), `max_list_rows` (1–25, ค่าเริ่มต้น 10) · compiler ออก `<template data-repeat="row.x">` แบบเดียวที่ `paginator.inline.js` อ่าน · **ไม่แก้ paginator**
- ข้อจำกัดของ paginator ที่กำหนดรูปแบบ: ภายใน repeat `row` คือสมาชิก (ฟิลด์แม่อ่านไม่ได้) · regex ไม่รองรับซ้อนสองชั้น · แถวไม่ถูกแบ่งข้ามหน้า (แถวสูงเกินหน้าถูกตัด) → จำกัดบรรทัดด้วย CSS `nth-child` + `…`
- smoke `print-template-sub-list.smoke.mjs` อ่านข้อความใน PDF: แถวไม่มี / 2 / 5 รายการ (cap 3) → ครบตาม cap, บรรทัดเกินไม่ถูกวาด, มี `…` · browser smoke ของตัวออกแบบตั้งรายการย่อยผ่านแผงคอลัมน์แล้วบันทึก

**ผล P4 ชิ้นที่ 2 — ชุดข้อมูลลูกต่อแถว (2026-12-14)**

- `data_sources[].join = { dataset, parent_path, child_path, as }` (เก็บใน jsonb เดิม — ไม่มี migration) · resolver `fetchJoined()` · ตรวจ: แม่และลูกเป็นรายการ, ลูกรับ `filter`, ไม่ join ตัวเอง, `as` ไม่ชนฟิลด์แม่, id แม่เป็น uuid
- smoke `print-template-dataset-join.smoke.mjs`: ลูกค้า 3 ราย (2 รายมีใบเสนอราคา 1 รายไม่มี) + ใบเสนอราคาต่อแถว → นับตรงกับ DB ของ sales-bc ใน **1 request** · unit: แบ่งก้อน 40 id, จับคู่, id ไม่ใช่ uuid, join กับชุดระเบียนเดียว
- หน้าจอ: ส่วน "รายการย่อยต่อแถว" ใน dialog ชุดข้อมูล (เลือกชุดแม่ + 3 ช่อง)
- **แก้ระหว่างทาง (กระทบ P2/P3 ด้วย):** resolver ใช้ `data.attributes` อย่างเดียว ซึ่งใน envelope JSON:API **ไม่มี `id`** (อยู่ข้าง `attributes`) → ฟิลด์ `id` ของทุก record อ่านได้ค่าว่าง (พิมพ์ `id` หรือผูก `from: field` กับ `id` ไม่ได้) · แก้ให้ใส่ `id` ของ resource กลับเข้า record — smoke join จับได้เพราะ unit test เดิมจำลอง envelope ผิด (ใส่ `id` ไว้ใน attributes)

**ผล P4 ชิ้นที่ 3 — ฟิลด์คำนวณ (2026-12-14)**

- `IDataSourceField.aggregate = { op: 'sum' | 'count', path }` — คำนวณจาก array ที่ `path` ชี้ แล้วพิมพ์ผ่าน `format` · format ใหม่ `baht_text` (`toThaiBahtText` ของ `@lib/common`) · `data_sources[].totals = [{ key, aggregate, format }]` = ยอดรวมทุกระเบียนของชุดแบบรายการ เป็นชื่อระดับบนสุด (เก็บใน jsonb เดิม — ไม่มี migration; แถวเดิมไม่มี key ใหม่ = `null`)
- บวกเป็นจำนวนเต็มหน่วย 1/10,000 จากค่าดิบ · `money` (`formatAmount`) และ `baht_text` ปัดสตางค์ด้วย `roundSatang()` ของ `@lib/common` (BE-79) แบบเดียวกัน · ⚠️ `toThaiBahtText()` เองยังปัดจาก float (`Math.round(value * 100)`) — ค่า 1.0050 ได้ "หนึ่งบาทถ้วน" ขณะที่ตัวเลขพิมพ์ 1.01 · ชุดข้อมูลปัดก่อนส่งเข้า จึงไม่โดน แต่ BC อื่นที่ส่งยอดที่ยังไม่ปัดเข้าไปตรง ๆ ยังเสี่ยง (ติดตามแยก)
- ค่าไม่ใช่ตัวเลข → 422 `DATASET_AGGREGATE_NOT_NUMERIC` · null → ไม่นับ · array ไม่มี → `default_value`
- ขอบเขตที่ตั้งใจ: ผลรวมต่อแถวของชุดที่ join ยังทำไม่ได้ (ลูกถูก map และแปะหลังแถวแม่ถูก map แล้ว) · ยอดรวมของชุด join ปฏิเสธ · `baht_text` เป็นภาษาไทยเสมอ
- หน้าจอ: ส่วน "ฟิลด์คำนวณ" ใน dialog — ค่าของฟิลด์ (สำเนาในอีกรูปแบบ) / ผลรวม / นับจำนวน · ต่อ array หรือ "ทุกแถวของชุดนี้" (= totals) · reload แล้วกลับมาครบ (ฟิลด์ path ซ้ำ/aggregate แยกเป็นแถวคำนวณ)
- smoke `print-template-computed-fields.smoke.mjs`: ใบเสนอราคาจริง — จำนวนบรรทัดและผลรวม `line_total` ตรงกับ DB ของ sales-bc, คำว่าสตางค์/บาทถ้วนตรงกับเศษ, totals ของรายการใบเสนอราคาของลูกค้าตรงกับ DB, และตัวอักษรทั้งบรรทัดอยู่ใน PDF (กล่องเปิด wrap) · browser smoke ของ dialog สร้างฟิลด์คำนวณ 2 แบบ บันทึก แล้วเปิดใหม่
- ⚠️ **กับดักใน smoke:** text layer ของ PDF ที่ `pdf-content.mjs` อ่านได้ **ทิ้งสระบน/ล่างและวรรณยุกต์ของไทย** (`ร้อย` → `รอย`, `ำ` → `ํา`) — เทียบข้อความไทยกับ PDF ต้องเทียบ "โครง" (ตัด U+0E31, U+0E34–0E3A, U+0E47–0E4E และ glyph PUA U+F700–F7FF ที่ฟอนต์ใช้แทนวรรณยุกต์ที่เลื่อนตำแหน่ง; ำ → า) ทั้งสองฝั่ง ไม่อย่างนั้น smoke แดงทั้งที่พิมพ์ครบ

**ผล P4 ชิ้นที่ 4 — เงื่อนไขแสดงผล (2026-12-15)**

- `IReportDesignElement.show_if = { bind, when }` · validator: `bind` เป็น path ของเอกสาร (ไม่ใช่ `row.…`), `when` ∈ `filled`/`empty`, ไม่รับ key อื่น
- compiler ห่อกล่องด้วย `<div class="cnd cnd-<when>"><span class="cw">{{bind}}</span>…</div>` (`display: contents`) + CSS `.cnd-filled:has(> .cw:empty)` / `.cnd-empty:has(> .cw:not(:empty))` → `display: none` · CSS ใส่เฉพาะแบบที่มีเงื่อนไข จึงไม่เปลี่ยน HTML ของแบบเดิม (golden file เดิมผ่าน) · **ไม่แก้ paginator** — เปลี่ยนจากแผนเดิม (class ที่ resolver ใส่) เพราะ resolver มีเฉพาะการพิมพ์แบบ pull
- ค่าว่าง = ค่าที่ paginator พิมพ์เป็นว่าง (ไม่มี, null, '') — `0` ไม่ว่าง · กล่องที่ซ่อนยังกินที่ (ไม่ดันของอื่น)
- หน้าจอ: "แสดงเมื่อ" + ฟิลด์ที่ใช้ตัดสิน · canvas ขอบเส้นประ, จางเมื่อข้อมูลตัวอย่างทำให้ซ่อน
- smoke `print-template-show-if.smoke.mjs`: preview แบบเดียวกันสองรอบ (มี/ไม่มี remark) อ่าน PDF — กล่อง filled/empty ขึ้นถูกฝั่งเท่านั้น · browser smoke ตั้งเงื่อนไขผ่านแผง เห็นกล่องจาง/ไม่จางตามข้อมูลตัวอย่าง แล้วบันทึกได้ `show_if` และ marker ใน HTML

**ผล P4 ชิ้นที่ 5 — ส่วนประกอบใช้ซ้ำ (fragment template) (2026-12-15)**

- ตัดสินใจ: **สำเนา + pin** แทนการอ้างถึงแล้ว inline ตอน compile — แต่ละเวอร์ชันของเทมเพลตเก็บ design ของตัวเองใน storage อยู่แล้ว การเก็บสำเนาจึงทำให้ compile ยังเป็น pure, restore เวอร์ชันเก่าไม่ต้องรู้จัก fragment, และลบต้นฉบับได้โดยไม่ทำให้แบบที่ใช้อยู่พัง · drift = เทียบ `design_hash` ตอนอ่าน (แบบเดียวกับ `data_source_warnings`)
- schema: `print_templates.template_kind` (`document` | `fragment`, default `document`, `@Check`) — migration `AddPrintTemplateKind` (เพิ่มคอลัมน์อย่างเดียว · รันบน DB ร่วมแล้ว 2026-12-15) · ไม่มี permission ใหม่ (ใช้เส้นและสิทธิ์ออกแบบเดิม)
- ด่านที่ปฏิเสธ fragment: `renderToBuffer` (ครอบ `/render`, การพิมพ์เอกสาร, pull run), document type (`assertTemplatePrintsDocuments`), eject ผ่าน `PUT /:id`, รูปทรงของ fragment ตอนบันทึก (ไม่มีตาราง/สรุป/ท้าย/ชุดข้อมูล/ซ้อน) · แบบที่อ้างเทมเพลตที่ไม่ใช่ fragment → 400
- validator: element `fragment` ต้องมี ref (uuid, code, hash 64 hex) + `elements` ที่ตรวจเหมือนกล่องในแถบ (เทียบกรอบของบล็อก, id แยกต่อบล็อก — วางบล็อกเดียวกันสองที่ในแถบเดียวได้) · ซ้อนไม่ได้ · ห้าม style · กล่องลูกนับรวมเพดานต่อแถบ
- หน้าจอ: ชนิดเทมเพลตในแท็บรายละเอียด (ล็อกหลังสร้าง) · แบบเริ่มต้นของ fragment · ปุ่ม "ส่วนประกอบ" + dialog เลือก · บล็อกวาดเป็นชิ้นเดียว (กล่องลูก `pointer-events: none`, ไม่มี handle ปรับขนาด) · แผงคุณสมบัติ: ตำแหน่ง, แสดงเมื่อ, อัปเดตเป็นล่าสุด, แยกเป็นกล่องธรรมดา, คำเตือน drift · หน้าประเภทเอกสารกรอง `template_kind = document`
- ตามแก้หลัง review: กล่องลูกที่ไม่ตั้งขนาดตัวหนังสือถูก**ประทับขนาดฐานของ fragment** ตอนวาง/อัปเดต (ไม่อย่างนั้นจะพิมพ์ตามขนาดฐานของแบบที่รับไป) · เปลี่ยนกระดาษ/ขอบแล้วบล็อก**เลื่อนเข้าที่เท่านั้น ไม่ถูกย่อ** (ย่อแล้วกล่องลูกล้นกรอบ → บันทึกไม่ผ่าน) · smoke เพิ่ม: eject fragment / ให้ชุดข้อมูลแก่ fragment ถูกปฏิเสธ, ลบ fragment แล้วแบบที่ใช้อยู่ยังพิมพ์สำเนาได้ + `fragment_warnings: missing`
- ปิดค้างจากชิ้นที่ 4: "แสดงเมื่อ" ที่ยังไม่ใส่ฟิลด์ถูกเตือนก่อนบันทึก · รูปไม่ใช้ `bind` ของตัวเองเป็นค่าเริ่มต้นของเงื่อนไข (จะคัดลอก `data:` URI ทั้งก้อนลง marker)
- smoke `print-template-fragment.smoke.mjs`: สร้าง fragment → แบบที่คัดลอกไปพิมพ์บล็อกได้ → แก้ fragment: แบบเดิมยังพิมพ์สำเนาเดิม + `fragment_warnings: changed` → อัปเดตสำเนา: พิมพ์บล็อกใหม่, ไม่มีคำเตือน · fragment ที่มีตาราง / render fragment / ผูกประเภทเอกสาร / อ้างเทมเพลตที่ไม่ใช่ fragment → ปฏิเสธ · browser smoke วางบล็อกจาก dialog แล้วบันทึก

**ผล P4 ชิ้นที่ 6 — ยืดตามข้อความ (flow layout) (2026-12-15)**

- schema: element `should_stretch` (ข้อความ/ฟิลด์ต้อง `should_wrap` + `max_lines` 1–50; กรอบ/เส้นไม่มี `max_lines`) · ปฏิเสธใน `page_footer`/`page_footer_last` (paginator สลับท้ายหน้าสุดท้ายเข้า**หลัง** PASS 4 วางแถว+filler แล้ว — ยืดได้ = ตัดแถวเงียบ) · ปฏิเสธในกล่องลูกของ fragment · page-fit ของ validator และ `designProblem()` บวก**กรณีเลวร้ายสุด** (ทุกกล่องที่ยืดเต็มเพดาน) — หัวกระดาษที่ยืดจนเต็มหน้าจะทำให้ `.rp-box` สูง 0 และได้หน้าละหนึ่งแถวที่ถูกตัด โดยไม่มี error
- compiler: แถบที่มีกล่องยืด → `display:grid` คอลัมน์เดียว, แถวกริดคั่นที่ขอบ y ทุกตัว (`minmax(Δ * --v, auto)`), กล่องวางด้วย `grid-row` + `margin-left` · ข้อความที่ยืด: `min-height` + `-webkit-line-clamp: max_lines` · กรอบ/เส้นที่ยืด: `align-self: stretch` · แถบอื่น/แบบเดิมไม่เปลี่ยน (golden file ผ่าน) · **paginator ไม่แตะ** (มันวัดความสูงจริงของหัว/สรุปผ่าน flex อยู่แล้ว)
- ข้อจำกัดที่บันทึกไว้: กล่องข้าง ๆ ที่ขอบล่างอยู่ในช่วงของกล่องที่ยืดอาจเลื่อนลงบางส่วน (grid กระจายความสูงที่เพิ่มให้ทุกแถวที่กล่องครอบ) · กล่องที่ถูกซ่อนด้วย "แสดงเมื่อ" ยังกินที่ — การยุบที่ว่างเป็นงานแยก
- smoke `print-template-flow-layout.smoke.mjs`: แบบเดียวพิมพ์ 3 รอบผ่าน preview (ที่อยู่ 1 บรรทัด / 4 บรรทัด / 8 บรรทัดเกินเพดาน 6) · ทุกรอบพิมพ์ครบ 80 แถวและสรุปครั้งเดียว กล่องใต้ที่อยู่ยังพิมพ์ · 4 บรรทัดพิมพ์ครบและหน้า 1 จุแถวน้อยลง (ถูกดันลงจริง) · เกินเพดานลงท้าย … และบรรทัดที่เกินไม่ถูกพิมพ์ · browser smoke เปิด "ยืด" แล้วบันทึกได้ `should_stretch` + `max_lines: 5`

**ผล P4 ชิ้นที่ 7 — สลิป 80mm (Roll80) (2026-12-15)**

- อ่านก่อนทำ: สลิปเดิม (`receipt-slip.html` ที่ commit แล้ว) ไม่มี `data-band` → paginator (`Object.keys(bands).length === 0`) render body ครั้งเดียว + `{{__pages}}` = 1 · แถวใช้ `<template data-repeat="items">` · Gotenberg ได้ `paperWidth/Height` = 3.15 × 11.69 นิ้วตาม `PRINT_TEMPLATE_PAPER_DIMENSIONS_IN.Roll80` (ไม่ได้ `preferCssPageSize`) — ทั้งหมดใช้ต่อได้ **ไม่ต้องแก้ paginator/Gotenberg**
- compiler: `compileRoll()` — หัว → `<table>` + `data-repeat="items"` → สรุป → ท้ายหน้าสุดท้าย · `@page { size: 80mm auto }` · ไม่มี `{{draft_watermark_text}}` (ลายน้ำตัวอย่างใช้ `applySampleWatermark` ทับเนื้อหาเหมือนสลิปเดิม)
- validator: `REPORT_DESIGN_PAPER_SIZES` มี Roll80 · แนวตั้งเท่านั้น · `has_filler_rows` false · ไม่มี `list_bind` (regex repeat ของ paginator ไม่รองรับซ้อน) · ข้ามการตรวจความสูงรวมกับหน้า
- หน้าจอ: Roll80 ในตัวเลือกกระดาษ (แท็บรายละเอียดเพิ่มตัวเลือกนี้ด้วย — เดิมเทมเพลต HTML ที่เป็น Roll80 โหลดเข้า select ที่ไม่มีตัวเลือกนี้) · สลับเป็น Roll80 → แนวตั้ง, ขอบ ≤ 2 มม., ปิดแถวว่าง, ล้างรายการย่อย · ซ่อนตัวเลือกที่ใช้ไม่ได้ · `designProblem()`/แถบสถานะไม่ตรวจความสูงหน้า · **ไม่มี browser smoke ของส่วนนี้** (เป็นการซ่อน/บังคับค่าใน UI ล้วน — กฎจริงอยู่ที่ validator ซึ่ง unit/smoke ครอบ)
- smoke `print-template-roll-slip.smoke.mjs`: 60 แถว (ยาวเกินหนึ่งแผ่น 297mm) → PDF กว้าง 80mm, ทุกแถวพิมพ์ครั้งเดียว, หัว/ยอดรวม/ท้ายพิมพ์**ครั้งเดียว** (ไม่ซ้ำต่อหน้าแบบแผ่นกระดาษ)

### UX — ใช้ง่ายแบบโปรแกรมเอกสาร (ribbon)

เจ้าของงานขอ 2026-12-24 (อ้างอิงแท็บ Insert/Layout ของ Word บนเว็บ) · U1 เป็น iam เท่านั้น ไม่แตะ design JSON, API, compiler, สิทธิ์ · U1 ขึ้น production แล้ว (PR #143 → `3e2a1952`)

- [x] **U1 — โครงหน้าจอ** (2026-12-24): ribbon 6 แท็บ + แท็บตามสิ่งที่เลือก (กล่อง/ตาราง), พื้นที่ทำงานเต็มความสูงจอ, แผงข้างปิดได้, แถบสถานะ + ซูม (พอดีความกว้างตอนเปิด), เต็มจอ, ค้นหาฟิลด์, พิมพ์บนกระดาษด้วยดับเบิลคลิก, เลือกทีละคอลัมน์, คัดลอก/ตัด/วาง/ทำสำเนา
- [x] **U1.5 — จัดตัวหนังสือ ตาราง มุมมอง** (2026-12-24 · iam + report-bc): เคอร์เซอร์ในข้อความ + Enter/Tab, สีตัวหนังสือ/ไฮไลต์/พื้น/เส้น, ขีดทับ, เต็มแนว, ล้างรูปแบบ, รูปแบบต่อคอลัมน์, เส้นขอบ/แถวสลับสี/สีหัวตาราง/รูปแบบสำเร็จ, นำหน้า-ส่งหลัง, ไม้บรรทัด, กริด + ดูดเข้ากริด, เลือก % ซูม · design JSON เพิ่ม key ไม่บังคับ (รายการใน `srs-p6.html`) ไม่มี migration/สิทธิ์ใหม่
  - **ไม่ได้ทำ:** เปลี่ยนฟอนต์ — พิมพ์ได้เฉพาะฟอนต์ที่ฝังใน `modules/print/assets/fonts` (TH Sarabun New) ถ้าจะเพิ่มต้องมีไฟล์ฟอนต์ที่ได้สิทธิ์ใช้ · จัดรูปแบบเฉพาะบางคำในกล่อง — ต้องเปลี่ยน `text` เป็น rich text ทั้ง validator/compiler/ตัวพิมพ์
- [ ] **U2 — จับวางบนกระดาษ**: ลากฟิลด์จากแผงซ้ายลงกระดาษ, จุดจับปรับขนาดครบ 8 ทิศ, เส้นนำ/snap กับกล่องข้างเคียง, ลากขอบคอลัมน์ปรับความกว้าง, เลือกหลายกล่อง + จัดชิด/กระจาย
- [x] **U3a — เรียกคำสั่งเร็ว** (2026-12-24 · iam เท่านั้น): เมนูคลิกขวา, ช่องค้นหาคำสั่ง (Alt/⌥+Q), คัดลอกรูปแบบ · ช่องค้นหาไม่มีรายการคำสั่งของตัวเอง — อ่านจากปุ่มบน ribbon (`designer/command-search.js`) เพิ่มปุ่มใหม่แล้วค้นเจอเอง · เมนูคลิกขวาอยู่ใน `#designerRibbon` เพื่อให้ `syncRibbon()` ซิงก์ให้ด้วย
- [x] **U3b — ช่วยเหลือ** (2026-12-24 · iam เท่านั้น): เตือนก่อนออกเมื่อยังไม่บันทึก (`js/leave-guard.js` + `editedState()` ใน `print-templates.service.js` — เพิ่มช่องใหม่ในฟอร์มต้องเพิ่มใน `editedState()` ด้วย ไม่งั้นแก้ช่องนั้นแล้วไม่เตือน), จำแผง/ซูม (`designer/view-memory.js` · localStorage ต่อเบราว์เซอร์ ไม่ใช่ต่อผู้ใช้) · **กับดัก:** Chrome ไม่ถาม `beforeunload` ถ้าหน้านั้นยังไม่เคยมีการคลิก/กดคีย์จริง — smoke ต้อง `clickAt` ก่อนถึงจะพิสูจน์ "ไม่ถาม" ได้
- [x] **U4 — พิมพ์เป็นบรรทัดแบบ Word** (2026-12-24 · iam เท่านั้น): คลิกครั้งเดียวที่ไหนบนกระดาษก็พิมพ์ได้, Enter ดันของข้างล่าง, ลูกศรข้ามกล่อง · การไหลทั้งหมดเป็นฟังก์ชันล้วนใน `designer/line-flow.js` ใช้ชุดเดียวกันทั้งตอนแสดงสดและตอนบันทึก · **ยังเป็นกล่องข้อความ ไม่ใช่เอกสารไหลต่อเนื่องแบบ Word:** จัดรูปแบบเฉพาะบางคำไม่ได้, ลากเลือกข้ามกล่องไม่ได้, Backspace ต้นกล่องไม่รวมกับกล่องบน · **กับดัก:** ดับเบิลคลิกท้ายบรรทัดใน textarea ของ Chrome จะเลือก `\n` ไว้ พิมพ์ต่อแล้วสองบรรทัดรวมกัน (กันแล้วใน `inline-editor.js`)
- [x] **แก้ข้อมูลตัวอย่างสองภาษาหายจากหน้าออกแบบ** (2026-12-24 · `libs/common`): `LocalizationInterceptor` เคยรวบคู่ `_th`/`_en` ที่อยู่ข้างใน `mock_data` ด้วย ช่องที่ผูก `company_name_th` จึงว่างทั้งบนกระดาษและใน PDF ตัวอย่าง และหน้าเว็บบันทึกรูปที่ถูกรวบกลับลงฐานข้อมูล · ตอนนี้ `mock_data` ส่งกลับตามที่เก็บ · การพิมพ์เอกสารจริงไม่เคยโดน เพราะไม่ใช้ `mock_data` · เทมเพลตที่เคยบันทึกผ่านหน้าเว็บไปแล้วไม่ได้ถูกแก้ย้อนหลัง
- [x] **หุบเมนูซ้ายได้ทุกหน้า admin** (2026-12-24 · iam เท่านั้น): ปุ่มซ้ายสุดของแถบบน · จำไว้ในเบราว์เซอร์ (`iam_view.sidebar.v1`) และตั้งก่อนวาดหน้าใน `boot/head.js` · กระดาษในหน้าออกแบบปรับขนาดตามที่ว่างเอง
- **ผลเทียบ `receipts/:id/print` กับ `print-templates/:id/runs`** (2026-12-24 · ใบกำกับภาษีเต็มรูปใบเดียวกัน, แบบเดียวกัน, 34 ช่อง): ยอดท้ายเอกสารตรงกัน แต่ runs ต่างที่ (1) ยอดต่อบรรทัดเป็นยอดก่อน VAT เสมอ (API ให้ `line_total`, ไม่มี `priced_line_total`) (2) กำหนดชำระขึ้นทั้งที่บิลหน้าร้านจ่ายแล้ว (3) ไม่มีต้นฉบับ/สำเนา, ลายน้ำร่าง/ยกเลิก, ข้อความชำระโดย, หมายเหตุท้าย, เลขอ้างอิง POS และไม่บันทึก `document_prints` → **ยังใช้แทนการพิมพ์เอกสารภาษีไม่ได้** · เวลา (service ในเครื่อง dev, DB/Gotenberg ผ่านเครือข่าย, มัธยฐาน 5 ครั้ง, ชุดเดียว): 4.8 วิ กับ 3.7 วิ · ส่วนที่อ่านผ่าน catalog ราว 0.3 วิ
- [ ] **แปลงเทมเพลต HTML เดิมเป็นแบบลากวาง**: ตอนนี้ "เริ่มออกแบบ" บนเทมเพลตที่เขียนด้วย HTML ได้แบบตั้งต้นใหม่ ไม่ได้ยกหน้าตาเดิมมา — ต้องวาดใหม่เอง

กติกาของ ribbon: markup เป็น static ใน `views/pages/print-templates/designer-ribbon.ejs` · `designer/ribbon.js` แค่ sync สถานะผ่าน `data-rb-*` **ไม่ render ใหม่** — render ใหม่ระหว่าง mousedown กับ click ทำให้คลิกหาย (ช่องที่กำลังพิมพ์ blur → commit → DOM ใหม่) · Enter ในช่องของตัวออกแบบ = ใช้ค่า ไม่ submit ฟอร์ม

กับดักที่เจอตอนกดด้วยเมาส์จริง (event จากสคริปต์มองไม่เห็นทั้งสามข้อ — smoke จึงใช้ `page.clickAt()` ที่ส่ง input จริงผ่าน CDP):
- เบราว์เซอร์ย้าย focus ไปที่ canvas **หลัง** `pointerdown` → ช่องพิมพ์ที่เปิดใน pointerdown ปิดทันที · เปิดตอน `pointerup` แทน
- Mock Data โหลดช้า (debounce 900ms) แล้วสั่งวาดกระดาษใหม่ทับช่องที่กำลังพิมพ์ · `refreshDesignerData()` ไม่วาด canvas ระหว่างพิมพ์
- lucide สร้าง `<svg>` ใหม่ทุกครั้งที่ `refreshIcons()` → กดโดนไอคอนแล้วคลิกหาย · `.dz-rb-btn > * { pointer-events: none }`
- ทุกอย่างที่วาดกระดาษใหม่ต้องปิดช่องพิมพ์ก่อน (`finishTyping()` ต้น `renderCanvas()`) ไม่งั้นข้อความที่พิมพ์ค้างหาย · การ apply อ้าง id ของกล่องตอนเปิด ไม่ใช่ `selection` ซึ่งเปลี่ยนไปแล้ว
- popover แบบ auto ปิดเมื่อปล่อยเมาส์นอกตัวมัน และ Mac ส่ง `contextmenu` ก่อน `pointerup` → เมนูคลิกขวาต้องเปิดให้อยู่ใต้เมาส์พอดี (`openMenuAtPointer`)
- Pico ตั้ง `background-repeat: no-repeat` → เส้นกริดขึ้นช่องเดียว · ต้องสั่ง `repeat` เอง

### P5 — ย้ายของเดิม + ส่งมอบ

> **⏸ ค้างไว้ 2026-12-15** — P4 ครบและ deploy แล้ว (`46025038`) เจ้าของงานให้พักไว้ก่อน ยังไม่มีโค้ดของ P5 สักบรรทัด
> คนที่หยิบต่อ: ตัด branch ใหม่จาก `main` (`feat/print-template-designer` merge หมดแล้ว — อย่าต่อบนนั้น)
> และอ่าน `assets/templates/_README.md` + `scripts/print-templates/seed-print-templates.mjs` ก่อน — เทมเพลต 39 ใบที่ส่งมอบเป็น `html` ทั้งหมด (§4.2)
>
> **ค้างนอก P5 (ไม่บล็อก P5):**
> - `toThaiBahtText()` ใน `@lib/common` ยังปัดจาก float (`Math.round(value*100)`) — ค่า x.xx5 อ่านไม่ตรงกับ `formatAmount` หลัง BE-79 · กระทบทุก BC → PR แยก
> - หน้า admin เก็บสิทธิ์ใน `localStorage` ครั้งเดียวตอน login — ข้อเสนอ: โหลด `/auth/me` ใหม่ทุกครั้งที่เปิดหน้า (รอเจ้าของงานตอบ)
> - issue FE **#126** (จุดเรียกใช้รายงานกำหนดเองใน frontend-web) ยังเปิด
> - P4 ที่ตั้งใจไม่ทำ: ตารางหลักตัวที่สองที่ตัดหน้าเอง, ยุบที่ว่างของกล่องที่ซ่อนด้วย show_if, ผลรวมต่อแถวของชุดที่ `join`

- [ ] แปลงเทมเพลตที่ใช้บ่อย (ใบเสนอราคา, ใบสั่งซื้อ, ใบกำกับภาษี A4) เป็น design ที่ส่งมอบ — เก็บใน repo คู่กับ HTML
      (`assets/templates/*.design.json`) + ให้ seed script รองรับ
- [ ] ปุ่ม "ทำสำเนาเทมเพลต" / นำเข้า-ส่งออก design JSON
- [ ] คู่มือผู้ใช้ (หน้า HTML ใน `docs/plan-erp` — ทำตาม `docs/plan-erp/CLAUDE.md`) + archive ไฟล์นี้เข้า `srs-p6.html`

---

## 10 · ข้อที่ต้องเคาะ

| # | คำถาม | ข้อเสนอ | บล็อกเฟส |
|---|---|---|---|
| ~~D-1~~ | ตอนพิมพ์จริง ใครยิง `GET` ด้วยสิทธิ์ใคร · เอกสารภาษี 39 code เข้า pull ด้วยไหม | ✅ **เคาะ 2026-12-13**: report-bc ยิงด้วย credential ของผู้พิมพ์ เฉพาะรายงานกำหนดเอง · เอกสารทางการคง mapper เดิม (§3.3) | — |
| **D-7** | เทมเพลตโหมด designer กับ "ขนาดตัวหนังสือต่อ document type" (BE-66, 8–32px): กล่องกว้างคงที่ ตัวหนังสือใหญ่ขึ้น = ข้อความถูกตัด `…` มากขึ้น | ข้อเสนอจาก spike (§14.1): ความสูง/ตำแหน่งแนวตั้งขยายตามตัวหนังสือ ความกว้างคงที่ และ**จำกัดช่วงที่ตั้งได้เป็น 9–16px** สำหรับเทมเพลตโหมด designer | P1 (ส่วน compile) |
| **D-2** | เปิด `GET /<resource>/:id/print-params` ให้เอกสารทางการ preview ด้วยข้อมูลจริงใน designer ไหม | ยังไม่ทำ — ใช้ mock data + "พิมพ์จริง 1 ใบแล้วดู `document_prints.params`" ไปก่อน | — |
| ~~D-3~~ | Catalog ได้ OpenAPI จากไหน | ✅ **เคาะ 2026-12-13: RPC กลางทุก BC** (§5.1) | — |
| ~~D-4~~ | `PUT /:id/design` แยกเส้น + สิทธิ์ `report:print_template_design` แยกจาก `_update` | ✅ **เคาะ 2026-12-13: แยก** | — |
| ~~D-5~~ | `print_template_runs.params` เก็บข้อมูลเต็มไหม | ✅ **เคาะ 2026-12-13: ทางเลือก C — เก็บเต็ม (params + PDF) 90 วัน แล้วล้าง** (§7.4, §10.1) | — |
| ~~D-6~~ | ข้อความยาวเกินกล่อง | ✅ **เคาะ 2026-12-13**: เป็นตัวเลือกต่อ element · ค่าเริ่มต้น = ตัดแล้วต่อ `…` · ขึ้นบรรทัดใหม่ผู้ใช้ต้องเปิดเอง (§4.5) · ดันของข้างล่างลง = P4 | — |

### 10.1 D-5 — ตัวอย่างให้เห็นว่ากำลังเลือกอะไร

สมมติรายงานกำหนดเอง **"ทะเบียนลูกค้าตามกลุ่ม"** (dataset = `GET /customers?filter=customer_group_id||$eq||…`)
พนักงานขายกดพิมพ์กลุ่มที่มีลูกค้า 300 ราย → แถวใน `print_template_runs` หน้าตาได้ 3 แบบ:

```jsonc
// A · เก็บเต็ม ไม่มีวันหมดอายุ (แบบเดียวกับ document_prints)
{ "parameters": { "customer_group_id": "…" },
  "params": { "customers": [ { "name": "บริษัท ก จำกัด", "tax_id": "0105…", "phone": "08…", "address": "…" }, /* อีก 299 ราย */ ] },
  "dataset_stats": [ { "key": "customers", "status": 200, "rows": 300, "duration_ms": 412 } ],
  "path": "reports/runs/….pdf" }

// B · ไม่เก็บข้อมูล เก็บแค่ร่องรอย
{ "parameters": { "customer_group_id": "…" },
  "params": null, "params_hash": "9f2c…",            // SHA-256 ของข้อมูลที่ใช้ render
  "dataset_stats": [ { "key": "customers", "status": 200, "rows": 300, "duration_ms": 412 } ],
  "path": null }                                      // PDF ส่งให้ผู้ใช้แล้วไม่เก็บถาวร

// C · เก็บเต็มแต่มีอายุ
{ /* เหมือน A */ "expires_at": "2027-03-13T00:00:00+07:00" }   // job ล้าง params + ไฟล์ PDF เมื่อครบ เหลือเท่ากับ B
```

| | รู้ว่า "ใครพิมพ์อะไร เมื่อไหร่ กี่แถว" | รู้ว่า "บนกระดาษเขียนว่าอะไร" | ข้อมูลส่วนบุคคลค้างนอก BC เจ้าของ | ขนาด (ตัวเลขสมมติ ~0.5 KB/แถว: 300 ราย ≈ 150 KB/ครั้ง · 5,000 แถว ≈ 2.5 MB/ครั้ง) |
|---|---|---|---|---|
| **A** | ✅ | ✅ ตลอดไป | ❌ ตลอดไป — ลูกค้าที่ถูกลบ/ขอลบข้อมูล (PDPA) ยังอยู่ครบในทุกครั้งที่เคยพิมพ์ | โตไม่จำกัด |
| **B** | ✅ | ❌ (ทำได้แค่เทียบ hash ถ้ามีคนเอาข้อมูลมาให้เทียบ) | ✅ ไม่มี | เล็กมาก |
| **C** | ✅ | ✅ ภายในอายุ (เช่น 90 วัน) | ⚠️ มี แต่มีกำหนดลบ | คุมได้ |

- **ต้องตัดสินพร้อมกันทั้ง `params` และไฟล์ PDF** — PDF มีข้อมูลชุดเดียวกัน เก็บ PDF ไว้ตลอดแต่ลบ `params` ไม่ได้ช่วยเรื่อง PDPA เลย
- เหตุที่ `document_prints` เก็บเต็มตลอด (แบบ A) คือกฎหมายภาษีบังคับเก็บสำเนา — **รายงานกำหนดเองไม่มีเหตุผลนั้น**
- **เคาะแล้ว: C — 90 วัน** · ตารางมี `expires_at` + `params_hash` + `purged_at` (§7.4) และ
  `PrintTemplateRunJobsController` (`@Cron`) ล้าง `params` + ไฟล์ PDF ของแถวที่ครบอายุ
- 90 วันเป็นค่าที่เคาะ — จะทำเป็นค่าคงที่หรือ setting ที่ปรับได้ **ยังไม่ได้ถามเจ้าของงาน** (ข้อเสนอ: env
  `PRINT_TEMPLATE_RUN_RETENTION_DAYS` default 90 — ถูกกว่าทำหน้า setting และเปลี่ยนต่อ deployment ได้)

## 11 · ไม่อยู่ในขอบเขต

- Chart / Crosstab / Group band / สูตรอิสระแบบ Groovy ของ Jasper
- แปลง HTML เดิม → design อัตโนมัติ
- เส้นที่ไม่ใช่ `GET`, เส้นนอกระบบ, URL อิสระ, service account สำหรับดึงข้อมูล
- เปลี่ยนเอนจิน render (ยังเป็น banded + Gotenberg) หรือเปลี่ยน flow ของ `report.printDocument`
- Designer บน frontend-web (งานนี้อยู่ใน admin console ของ iam เท่านั้น)

## 12 · ผลกระทบต่อไฟล์ (checklist ตอน implement — path บน `origin/main`)

| ไฟล์ / โฟลเดอร์ | เฟส | ทำอะไร |
|---|---|---|
| `apps/report-bc/src/modules/print-template/entities/*.entity.ts` | P1 | คอลัมน์ใหม่ |
| `…/print-template/interfaces/print-template-history-snapshot.interface.ts` | P1 | `editor_mode`, `data_sources` |
| `…/print-template/interfaces/report-design*.interface.ts` (ใหม่ — ไฟล์ละ interface, prefix `I`) | P1 | schema v1 |
| `…/print-template/dto/` (`update-print-template-design.dto.ts`, `report-design.dto.ts`, `print-template-data-source.dto.ts`, แก้ `preview-…`) | P1–P2 | |
| `…/print-template/services/report-design-{validator,compiler}.service.ts` (+spec) | P1 | |
| `…/print-template/services/print-templates.service.ts` | P1 | design upload/hydrate, eject, snapshot, restore |
| `…/print-template/controllers/print-templates.controller.ts` + `constants/print-template.swagger.ts` | P1 | เส้น `/design` |
| `…/print-template/utils/print-font-scale.util.ts`, `print-item-columns.util.ts` | P1 | รองรับโหมด designer |
| `apps/report-bc/src/modules/api-catalog/**` (ใหม่) | P2 | |
| `…/print-template/services/dataset-resolver.service.ts` + `utils/dataset-format.util.ts` | P2 | |
| `apps/report-bc/src/integrations/<bc>/…proxy-service.ts` | P2 | RPC catalog |
| `libs/common/src/utils/bootstrap.util.ts`, `enum/app-microservice.enum.ts`, `interfaces/` | P2 | document เสมอ + cmd ใหม่ |
| `apps/report-bc/src/modules/print-template-run/**` (ใหม่) | P3 | |
| `libs/database/src/migrations/erp_report/*` (generated) · `erp_iam/*` (grant — deploy ที่สอง) | ทุกเฟส | |
| `apps/iam/views/pages/print-templates/form.ejs` | P1 | 3 แท็บ |
| `apps/iam/public/pages/print-templates/js/designer/**` (ใหม่) · `…/user-management/js/print-templates.service.js` | P1–P2 | |
| `apps/iam/public/pages/print-templates/css/*` | P1 | canvas/แผง — ระวังกฎ specificity ของ light theme |
| `apps/iam/ui-permissions.manifest.json` | P1–P2 | |
| `scripts/print-templates/seed-print-templates.mjs` + `manifest.json` | P5 | รองรับไฟล์ `*.design.json` ที่ส่งมอบ (P1 ไม่ต้องแก้) |
| `scripts/deploy-app.sh` | P2 | sync catalog |
| `apps/report-bc/test/smoke/*.smoke.mjs` | ทุกเฟส | ไฟล์ smoke ต่อเฟส |
| `docs/plan-erp/srs-p6.html`, `api-workflow-guide.html`, `…/templates/_README.md` | ทุกเฟส | พร้อมโค้ด ไม่ใช่ doc-bump ทีหลัง |

## 13 · Log การตัดสินใจ

| วันที่ | เรื่อง | ผล |
|---|---|---|
| 2026-12-13 | เขียนแผน | ร่างแรก · ข้อเสนอทั้งหมดอยู่ใน §10 |
| 2026-12-13 | D-3 | Catalog ดึง OpenAPI ผ่าน RPC กลางทุก BC |
| 2026-12-13 | D-4 | แยกเส้น `PUT /:id/design` + สิทธิ์ `report:print_template_design` |
| 2026-12-13 | D-1 | pull เฉพาะรายงานกำหนดเอง ด้วย credential ของผู้พิมพ์ · เอกสารทางการ 39 code คง mapper เดิม |
| 2026-12-13 | D-5 | `print_template_runs`: เก็บ params + PDF เต็ม 90 วัน แล้วล้าง เหลือ hash + สถิติ |
| 2026-12-13 | D-6 | ข้อความเกินกล่อง: ตัวเลือกต่อ element · default ตัดแล้วต่อ `…` · ขึ้นบรรทัดใหม่ผู้ใช้เปิดเอง |

---

## 14 · ผล P0 spike (2026-12-13)

ทำใน worktree สาขา `spike/print-template-designer` (ตัดจาก main `14a73e77`) · **ไม่มีการแก้โค้ดใน repo, ไม่มี migration,
ไม่มี `permissions:sync`** · สคริปต์ทดลองเป็นของใช้แล้วทิ้ง (อยู่นอก repo) · render ผ่าน Gotenberg ของ dev ทีละไฟล์ รวม 13 ไฟล์

| # | Spike | ผล | กระทบแผน |
|---|---|---|---|
| 14.1 | Compiler: band ความสูงคงที่ + element แบบ absolute บน paginator ตัวจริง | ✅ ผ่าน — มีข้อแก้ 3 จุด | §4.3, §4.4, §4.5 |
| 14.2 | API catalog: เอกสาร OpenAPI ตัวจริงของ `sales-bc` | ✅ ผ่าน (ครึ่ง in-process) · ครึ่ง RPC **ยังไม่ได้ทดสอบ** | §5 ง่ายขึ้น |
| 14.3 | Credential forwarding + base URL ภายใน | ✅ ตอบได้จากโค้ด ไม่ต้องสร้างอะไร | §7.3: ไม่ต้องมี env ใหม่ |
| 14.4 | Canvas ภายใต้ CSP ของ admin | ⚠️ ตอบได้แค่ข้อจำกัด — **ยังไม่ได้ทำ prototype** | §6.4 |
| 14.5 | บทความ Jaspersoft Subreports | ✅ อ่านแล้ว — **แผนเดิมจัดเฟสผิด** | §2, P2/P4 |

### 14.1 Compiler

เขียน HTML "ที่ compiler ควรปล่อยออกมา" ด้วยมือ (ใบเสนอราคา: หัว 52mm, ตาราง 5 คอลัมน์, สรุป 42mm, ท้าย 8mm) ประกอบด้วย
`paginator.inline.js` + ฟอนต์ + CSP ตัวเดียวกับที่ `GotenbergService` ใช้ แล้ว render คู่กับ `quotation.html` ของจริง

- **ตัดหน้าถูก**: band ที่กำหนด `height` เป็น mm ชัดเจน (ลูกเป็น absolute) ถูก paginator วัดได้ตามปกติ — 5 แถว = 1 หน้า,
  45 แถว = 3 หน้า (ของจริง 4 หน้า เพราะหัว/สรุปของจริงสูงกว่า ไม่ใช่ข้อผิดพลาด), filler เต็มหน้า, สรุปไปอยู่หน้าสุดท้าย, เลขหน้าถูก
- **D-6 ใช้ได้จริงกับ TH Sarabun New**: `nowrap` + `text-overflow: ellipsis` และ `-webkit-line-clamp` ตัดแล้วขึ้น `…` ถูกทั้งสองแบบ ·
  สระบน/วรรณยุกต์ (น้ำ, ผู้, ปุ๋ย, กู้, ปู่) **ไม่ถูกตัด**ในกล่องสูงหนึ่งบรรทัด (4.5mm ที่ 11px, line-height 1.45)
- 🔧 **`:empty` ต้องผูกกับ element ชนิดฟิลด์เท่านั้น** — รอบแรกใส่ `.el:empty { display:none }` แล้ว**กรอบและเส้นหายทั้งใบ**
  (กรอบ/เส้นเป็น `<div>` ว่างโดยธรรมชาติ) → compiler ต้องแยก class ของ field ออกจาก shape
- 🔧 **Detail ต้องอยู่ที่ `items` ระดับบนสุดของ params** — paginator อ่าน `data.items` ตายตัว (PASS 1) · `bind: "quotation.items"`
  แบบในตัวอย่าง §7.2 **ใช้ไม่ได้** → `DatasetResolverService` ต้องยก array ที่ผูกกับ Detail ขึ้นมาเป็น `items` (ไม่แก้ paginator)
- 🔧 **ขนาดตัวหนังสือต่อ document type (BE-66) ชนกับกล่อง mm คงที่** — ที่ 32px ตัวหนังสือถูกตัดกลางตัวอักษรทั้งหัว/สรุป/ท้าย อ่านไม่ได้
  (ตารางรายการไม่เป็นไร เพราะแถวสูงตามเนื้อหา) · ทางแก้ที่ทดสอบแล้วได้ผล: **คูณ `top`/`height` ของทุก element และความสูง band ด้วย
  `var(--print-font-scale)` แต่คง `left`/`width`** — ที่ 16px ออกมาสะอาด กล่องสูงขึ้นตามตัวหนังสือ ข้อความที่ยาวเกินความกว้างขึ้น `…` ตาม D-6 ·
  แต่ยิ่งขยายยิ่งถูกตัดมาก จึงเสนอจำกัดช่วง (**D-7**) · หมายเหตุ: ที่ 32px เทมเพลต HTML ของจริงเองก็ออกมา 47 หน้า (แถวละหน้า) — ปลายช่วงนั้นใช้งานจริงไม่ได้อยู่แล้ว
- เวลา render ต่อครั้ง ~1.6–2.3 วิ → Live Preview ของ designer ต้อง debounce / กดเอง ตามที่วางไว้

### 14.2 API catalog (`sales-bc` build จาก main, เปิด ~10 วิ บนพอร์ตแยก แล้วปิด)

| วัดได้ | ค่า |
|---|---|
| ขนาดเอกสารทั้งก้อน | 422 KB · 60 path · 82 operation · **33 `GET`** · 91 schema |
| เฉพาะ operation `GET` (ยังไม่รวม schema ที่อ้าง) | 141 KB → **กรองฝั่ง BC ก่อนส่งผ่าน RPC** ไม่ส่งทั้งก้อน |
| `GET` ที่มี response schema | **33/33** |
| `operationId` | default ของ Nest (`QuotationsController_findOne`) ไม่ซ้ำกัน — เปลี่ยนเมื่อ rename method ตามที่คาด → ตัวระบุคง `service + method + path` |
| `path` | **รวม prefix แล้ว** (`/sales-bc/v1/quotations/{id}`) — §5.2 เขียนว่า "ไม่รวม prefix" → เก็บตามที่ OpenAPI ให้มา ไม่ต้องประกอบเอง |
| response | envelope → `data.attributes` → `$ref` DTO · `QuotationResponseDTO` 37 field · `{ th, en }` เห็นเป็น object ที่มี `th`/`en` (ตรวจจับ `localized` ได้) · `items` เป็น array ของ `$ref` (ซ้อนได้) |
| extension | **มี `x-required-permission` และ `x-resource-type` อยู่แล้วทุก operation** → งาน "เพิ่ม `x-permission`" ใน §5.2 / P2 **ตัดทิ้ง** |

ข้อที่ต้องรับมือใน P2:
- field วันที่เป็น `type: string` **ไม่มี `format`** (`document_date`) → เดาชนิด `date` จาก schema ไม่ได้ ต้องให้ผู้ใช้เลือกชนิดเอง (เดาจากชื่อ/ค่าตัวอย่างเป็นค่าเริ่มต้น)
- path param `id` เป็น `type: string` ไม่มี `format: uuid` → executor ตรวจ uuid จาก schema ไม่ได้ · ข้อเสนอ: **path param ทุกตัวต้องเป็น uuid เว้นแต่ catalog ระบุเป็นอย่างอื่น**
- เส้น `GET /…/{id}` ประกาศ query param ของ list มาด้วยทั้งชุด (`page`, `filter`, `sort`, …) → UI ผูก param ต้องกรองให้เหลือที่มีความหมาย (`relations`, `fields`)
- เซิร์ฟเวอร์ dev ตอบ **401** ที่ `/<bc>/v1/json-docs` ทุก BC (basic auth) — ยืนยัน §1.3 ว่าเบราว์เซอร์ดึงเองไม่ได้
- **ครึ่ง RPC ยังไม่ได้พิสูจน์** (สร้าง document โดยไม่ mount docs + handler กลางใน `@lib/common`) — ไม่ได้ลองบน RMQ vhost ที่ใช้ร่วมกัน
  เพราะ consumer ตัวอื่นที่ไม่มี handler ใหม่จะ nack แล้วอ่านผลผิด → งานแรกของ P2 ทำด้วย `TRANSPORT=tcp` + พอร์ต microservice แยก

### 14.3 Credential + base URL (อ่านจาก `auth.guard.ts`, `csrf.guard.ts`, `.env.example`)

- `AuthGuard.extractToken()`: `Authorization: Bearer` มาก่อน ไม่มีจึงใช้ cookie `access_token` → executor อ่านแบบเดียวกันแล้ว**ส่งต่อเป็น Bearer** ได้เลย
- `CsrfGuard` ตรวจเฉพาะ request ที่**แก้ข้อมูล**และมี cookie `csrf_token` → `GET` + Bearer ไม่เกี่ยว
- session ตรวจจาก Redis ด้วย `jti` ทุก request → token ที่**หมดอายุ/ถูกเพิกถอนกลางทาง** (ระหว่างไล่หน้า) ทำให้การรันล้มทั้งครั้ง — ถูกต้องแล้ว ไม่ต้องกลบ
- ผู้เรียกแบบ **access key (HMAC) ส่งต่อไม่ได้** (ไม่มี token) → รายงานแบบ pull ใช้ได้กับ user session เท่านั้น ตอบ 401/403 ชัด ๆ สำหรับ access key
- **ไม่ต้องเพิ่ม `<PREFIX>_INTERNAL_URL`** — มี `<PREFIX>_MODULE_MICROSERVICE_HOST` (ที่ Caddy ใช้เป็น upstream อยู่แล้ว) + `<PREFIX>_MODULE_HTTP_PORT` ครบทุก BC ·
  ข้อควรระวัง: `HTTP_BIND_HOST=127.0.0.1` (แนะนำเมื่อ gateway อยู่เครื่องเดียวกัน) ใช้ได้เมื่อ report-bc อยู่เครื่องเดียวกับ BC ปลายทางเท่านั้น — deploy หลายเครื่องต้องตรวจตอน P2

### 14.4 Canvas

CSP ของ admin: `script-src 'self'` และ **`style-src 'self' 'nonce-…'` — ไม่มี `'unsafe-inline'`** → `style="…"` ใน markup / `innerHTML` /
`setAttribute('style')` และ `<style>` ที่ inject โดยไม่มี nonce **ถูกบล็อก** · ใช้ได้เฉพาะ CSSOM (`el.style.left = …`) และ class จากไฟล์ CSS

→ **เขียน canvas เองบน Pointer Events + CSSOM** (ตัดตัวเลือกไลบรารีลาก/ปรับขนาดที่ inject style ทิ้ง) · ยังไม่ได้ทำ prototype —
ย้ายเป็นงานแรกของ P1 (1–2 วัน) เพราะความเสี่ยงที่เหลือคือปริมาณงาน UI ไม่ใช่ความเป็นไปได้

### 14.5 บทความ Jaspersoft "Subreports"

สิ่งที่บทความสาธิต: รายงานหลัก (รายชื่อบริษัท) วาง **subreport 2 ตัวใน Detail band** — แต่ละตัวมี query ของตัวเอง รับ parameter
`ACCOUNT_ID` ← field `ID` ของแถวแม่ แล้วพิมพ์**รายการย่อยของแถวนั้น** (อีเมล / เบอร์โทร) · ใช้ connection เดียวกับรายงานหลัก · ไม่มีเรื่อง return value

เทียบกับแผน:
- สิ่งนี้คือ **"dataset ลูกแบบต่อแถว + รายการย่อยในแถว"** ซึ่งแผนเดิมวางไว้ P4 — ส่วน "dataset ลูกผูก field ของแม่" ที่ TL;DR บอกว่าได้ใน P2
  เป็นแบบ**หนึ่งต่อหนึ่ง** (เอกสาร → ลูกค้า) ไม่ใช่สิ่งที่บทความทำ → **TL;DR ข้อ Subreport พูดเกินจริง**
- ฝั่งเอนจิน**รองรับแล้ววันนี้** (ทดสอบ): `<template data-repeat="row.contacts">` ซ้อนใน band `detail-row` วนรายการย่อยของแต่ละแถวได้
  อ่านค่าของแม่ได้ (`{{document_number}}`) แถวสูงตามจำนวนรายการย่อย และตัดหน้าถูก (12 แถว → 2 หน้า) — แถวหนึ่งไม่ถูกแบ่งข้ามหน้า
- ที่เหลือจึงเป็นงานฝั่งข้อมูลล้วน: ยิง `GET` ลูกต่อแถว (N+1) + เพดาน request + รวมเป็นก้อนเดียวเมื่อเส้นรองรับ `filter=…||$in||…`

**ข้อเสนอปรับเฟส** (รอเจ้าของงานเคาะ): ย้าย "dataset ลูกต่อแถว + element รายการย่อยใน Detail" จาก P4 มา **ท้าย P2** (+3–4 วัน)
เพราะเป็นแกนของสิ่งที่เจ้าของงานอ้างถึง และเอนจินไม่ต้องแก้ · fragment ที่ใช้ซ้ำ / ตารางหลักตัวที่สอง คง P4

### 14.6 ผลต่อประมาณการ

| เฟส | เดิม | หลัง spike | เหตุผล |
|---|---|---|---|
| P1 | 12–16 | **13–17** | + canvas prototype ที่เลื่อนมา, กฎขยายแนวตั้ง, แยก class field/shape · ความเสี่ยงของ compiler ลดลง (พิสูจน์แล้ว) |
| P2 | 10–14 | **9–13** (หรือ **12–17** ถ้ารับข้อเสนอย้าย subreport ต่อแถว) | − `x-permission`, − env ใหม่ · + ผู้ใช้เลือกชนิด field เอง |
| P3–P5 | — | ไม่เปลี่ยน | |
