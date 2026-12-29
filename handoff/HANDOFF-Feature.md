# HANDOFF — สถานะงานและแผนต่อ

> **ไฟล์ชั่วคราวสำหรับส่งต่อ session** — ไม่ใช่เอกสารของ product · ลบทิ้งได้เมื่องานที่ค้างในนี้จบ
> เขียนเมื่อ 2026-09-02 · **แก้ล่าสุด 2026-09-11 (`low_stocks` ไม่เคยถูกเขียนเลยสักแถวตั้งแต่ deploy — Postgres 21000 จาก conflict target ที่แคบกว่า grain ของข้อมูล · แก้ + deploy แล้ว · gl_accounts ปิดจุดค้างที่ 1 · เพิ่ม Stop hook `docs-sync-reminder` — ดู §2 หัวข้อ **2026-09-11**)**
> ก่อนหน้า 2026-09-09 (อัปโหลดรูปสินค้า 503 — ปิดต้นเหตุจริงได้ทั้งสองชั้น: config ของ storage + exception filter ของ microservice ที่ไม่เคยถูกผูกเลยทั้งระบบ · ดู §2 หัวข้อ 2026-09-09 · storage 403 + RPC error taxonomy)**
> ก่อนหน้า 2026-09-08: audit doc drift — เอกสาร 3 ไฟล์เคยขัดกับโค้ดจริง แก้ให้ตรงแล้ว (ดู §0 แถว "doc drift" + §1)
> ก่อนหน้าในวันเดียวกัน (2026-09-08): `tax_configs` version อัตราภาษีได้แล้ว (constraint + supersede endpoint + Admin UI) · smoke runner รับ `needs:` · smoke ตัวแรกของ iam — ดู §2 หัวข้อ **2026-09-08**
> ก่อนหน้า 2026-09-07: Fiscal Year Closing / ยอดยกมา D2 — backend + Admin UI + smoke (§2) · storage — presigned URL เซ็นด้วย public origin, error taxonomy ของ S3 · docker log retention + PGDATA ของ postgres:18 · Discord notification ตอน deploy สำเร็จ (งาน infra ไม่มีหัวข้อใน §2 — ดู §1 "รอบ 2026-09-07")
> ก่อนหน้า 2026-09-06: Configurable Chart of Accounts + Admin UI (**ยังมี 2 จุดค้าง** — §2) · **document print pipeline P0→P2 — พิมพ์เอกสารครบวงจรได้จริงแล้ว 2 ใบ** (สถานะอยู่ที่ `HANDOFF-Document-Print-Pipeline.md` §7/§7.2 ไม่ได้ทำสำเนาไว้ใน §2)
> ก่อนหน้า 2026-09-05: P6 ครบ 4/4 read model + deploy แล้ว, `sales_summary` E2E ผ่านบน production ด้วยเอกสารจริง — `low_stock`/`expiry_alerts` **ยังไม่มีใครกลับไปยืนยันผล cron** (ค้างมาตั้งแต่คืน 2026-09-05, ดู §2 หัวข้อ P6 · low_stock + sales_summary)
> ก่อนหน้าในวันเดียวกัน: audit ช่องโหว่กฎหมาย/บัญชีจาก HANDOFF เดิม → เลือกทำ 3 จุด: A1 แยกใบกำกับเต็มรูป/อย่างย่อ, B1 RabbitMQ dead-letter exchange, C audit log กลางสำหรับ settings — ทั้งหมด implement + migrate + deploy + E2E บน production ผ่านแล้ว
> ก่อนหน้าในวันเดียวกัน (2026-09-03): #8 billing_notes ข้ามสกุล + DEBIT_NOTE ฝั่งซื้อ — ตัดสินใจแล้วทั้งคู่ + แก้บั๊กระหว่างทาง 3 จุด ·
> seed ตรวจซ้ำ ปิดงานแล้ว (`truncates:` ครบ ไม่ต้องแก้โค้ด) ·
> audit log กลาง (role/policy — ขอบเขตเริ่มเล็ก) เสร็จหมด + commit + push + deploy + E2E ผ่าน
> ก่อนหน้า: 2026-09-03 (P4 #12 unrealised FX/TFRS 21 — **commit `6254aee`+`2483cf4` + push + deploy แล้ว**) ·
> 2026-09-02 (dotenv tip mitigate + P3 #9 credit_limit เป็น THB — **commit `18f6acf`/`21b6bd4` + push แล้ว**) ·
> `meta.warnings` + บั๊ก auto-resolved price currency — **commit + push + deploy แล้ว** ·
> P2#5 + #6 + #7 — ปิด P2 audit ครบ · commit + push + deploy แล้ว · 2026-09-01 (C3 + currency enum + FX audit + P2#4 + column contracts + credit column precision)
>
> ✅ **2026-09-20 B5 ขายหน้าร้าน (POS) — endpoint เส้นเดียวที่ตัดสต็อก + ออกใบกำกับภาษี + รับชำระ ครบในคำขอเดียว** · `POST /sales-bc/v1/pos-sales` (+ `GET` list/detail + `POST /:id/void`) · ตาราง `pos_sales`/`pos_sale_items`/`pos_sale_number_counters` ใน `erp_sales` · default เป็น **ใบกำกับภาษีอย่างย่อ §86/6** (ราคาที่คีย์รวม VAT แล้ว ระบบถอดออก) สลับเป็น **ใบกำกับภาษีเต็มรูป §86/4** ได้ด้วย `document_type` ฟิลด์เดียว · finance-bc ได้ facade module ใหม่ (`PosSaleOperationsService` + RPC `financeBc.posSale.recordSale`/`voidSale`) ที่ทำ create→issue→payment ในคำสั่งเดียว เพราะ `ReceiptModule` กับ `PaymentModule` import กันไม่ได้ · `pnpm verify sales-bc` **และ** `finance-bc` เขียวครบทั้ง 6 ขั้น · **ยังไม่ commit / ยังไม่ deploy — รอ user สั่ง** · ดู §2 หัวข้อ **2026-09-20 · B5 POS**
> ✅ **2026-09-09 อัปโหลดรูปสินค้า 503 เป็น ๆ หาย ๆ — ปิดต้นเหตุแล้ว 2 ชั้น** · ชั้นที่ 3 (`STORAGE_S3_ENDPOINT` ชี้ public domain → CDN/WAF ตอบ 403 สุ่ม ๆ) เป็นเคสเดิมของ `runbook-image-confirm-storage-403.html` ที่ **ไม่เคยแก้ที่ต้นทางจริง** · ชั้นที่ 4 **เป็นของใหม่และกว้างกว่ามาก**: `connectMicroservice()` ผูก handler ทันทีก่อน return ทำให้ `useGlobalFilters()` ที่เรียกทีหลังถูกทิ้งเงียบ ๆ (Nest warn แล้วไปต่อ) — **ทุก BC ทั้งระบบ** ส่ง error ของ RPC ออกไปเป็น `{"status":"error","message":"Internal server error"}` ผู้เรียกจึงอ่านไม่ออกและยุบทุกอย่างเป็น "service unavailable" · แก้แล้ว: `.env` + secret ทั้ง 2 Environment, `deferInitialization` + `@UseFilters` 26 controller, คง 502/503/504 ไม่ยุบเป็น 500, smoke ตัวใหม่ที่ล็อกทั้งสามผลลัพธ์ — ดู §2 หัวข้อ **2026-09-09 · storage 403 + RPC error taxonomy**
> ✅ **2026-09-09 print pipeline P3 — พิมพ์เอกสารจริงได้ 2 ใบแล้ว** (`receipt_full_tax_invoice`, `quotation_standard` เป็น `banded` v3 บนโปรดักชัน) · mapper เลิกส่ง `items_text` เปลี่ยนเป็น `items[]` ที่ format มาแล้วทั้งหมด + `toThaiBahtText()`/`formatAmount()`/`formatQuantity()` ใน `@lib/common` · **เจอบั๊กจริง 3 ตัวที่ unit test จับไม่ได้เลย**: paginator หา `tbody` แบบไม่ scope (แถวสินค้าไปโผล่ในหัวเอกสาร หน้าเละแต่ไม่ error), `quotations-print.smoke.mjs` ไม่ได้ประกาศ `needs` (503 อ่านเหมือน sales-bc พัง), `mergeParams()` ให้ผู้เรียก override ตัวตนผู้ออกเอกสาร/ลายน้ำ DRAFT ได้ · **ค้าง (ไม่ใช่บั๊ก)**: `company_profiles` ยังว่างทุกช่อง เอกสารจึงพิมพ์โดยไม่มีผู้ออก — §86/4(1)–(2) บังคับ ต้องกรอกก่อนใช้จริง — ดู §2 หัวข้อ **2026-09-09**
> ✅ **2026-09-08 audit doc drift — เอกสารตรงกับโค้ดแล้ว 3 ไฟล์** · `HANDOFF-Document-Print-Pipeline.md` §7 ค้างที่ "P2 ⬜ ถัดไป" อยู่ 2 วันหลัง P2 ขึ้นโปรดักชัน (commit `d8b472b`) เพราะ doc-bump `10ab25d` แก้แต่ `api-workflow-guide.html` · `srs-p3.html` §"ยังไม่ได้ทำ · รอบถัดไป" ยังบอกว่า outbox/`stock.deducted`/`lot.created` ไม่ถูก emit จริง ทั้งที่ §07 ของหน้าเดียวกันเขียนไว้แล้วตั้งแต่ 2026-08 ว่ามีจริง และ Purchase Return ก็ทำแล้วใน P4 M4 · `HANDOFF-Backlog-Reporting-Print-Tax.md` §1 ยังพาดหัวว่า "พิมพ์เอกสารจริงไม่ได้เลยสักใบ" — **บทเรียน: doc-bump ที่ตามหลังโค้ดคนละคอมมิตคือจุดที่ drift เกิด · เฟส/งานที่ปิด ให้แก้ตารางสถานะในคอมมิตเดียวกับโค้ด**
> ✅ **2026-09-06 document print pipeline P0+P1+P2 — deploy แล้วทั้งสามเฟส** (`company_profiles`/`company_branches` · `document_prints` + `report.printDocument` RPC · `POST /quotations/:id/print` + `POST /receipts/:id/print`) — พิมพ์ครบวงจรจริง (RMQ → Gotenberg → storage → แถว `document_prints`) มี smoke คุมทั้งสองใบ · **ถัดไป P3** (HTML จริงแทน draft placeholder + เอนจิน `banded`) — เจ้าของสถานะคือ `HANDOFF-Document-Print-Pipeline.md` §7
> ✅ **2026-09-05 P6 — ครบ 4/4 read model + deploy แล้ว** (`profit_by_lot`, `expiry_alerts`, `low_stock`, `sales_summary`) — implement + migrate + commit + push + deploy ผ่านหมด, 1606/1606 test ผ่าน, eslint 0/0 · พบ+แก้บั๊กจริง 2 จุดระหว่างทาง (ดูรายละเอียด §2): `expiry_alerts` bind ผิด transport มาตั้งแต่เช้า (event จริงหายเข้า DLQ เงียบ ๆ) และ `processed_events` claim ชนกันเมื่อมี 2 consumer ต่อ 1 event · **`sales_summary` ยิง E2E บน production ด้วยเอกสารจริงผ่านแล้ว** (ยอดสะสมทับกันถูกต้อง) · `low_stock`/`expiry_alerts` รอ cron กลางคืนยืนยัน (ไม่มี endpoint กดรันเอง) — ดู §2 หัวข้อ **P6 · low_stock + sales_summary**
> ✅ **2026-09-05 audit ช่องโหว่กฎหมาย/บัญชี — 3 จุดที่เลือกทำเสร็จหมด + deploy + E2E บน production ผ่าน** (migration รันแล้วทั้ง 4 BC, `permissions:sync` + grant migration แล้ว, RabbitMQ broker policy ผูกแล้วจริง) — ดู §2 หัวข้อ **2026-09-05 · Legal/Accounting Audit**
> **P2 audit ปิดครบ 100% แล้ว — P3–P4 เหลือแค่ #10, #11 (รู้ไว้ ไม่ใช่บั๊ก ไม่ต้องรีบ, ตั้งใจไม่ทำถาวร)**
> ✅ **`meta.warnings` + บั๊ก auto-resolved price currency — commit `986b8b1` + push + deploy สำเร็จแล้ว** (deploy run 33639969936, 8 apps reload, ไม่มี migration)
> ✅ **dotenv tip mitigate — commit `18f6acf` + push แล้ว**
> ✅ **P3 #9 credit_limit เป็น THB เสมอ — commit `21b6bd4` + push แล้ว**
> ✅ **P4 #12 unrealised FX (TFRS 21) — เสร็จหมด + deploy แล้ว** (migration รันแล้ว, tests/lint/boot-check ผ่านหมด, `permissions:sync` + grant migration แล้ว, E2E จริงบน production ผ่าน) — ดู §2 หัวข้อ **P4 #12**
> ✅ **audit log กลาง (ขอบเขตเริ่มเล็ก) — เสร็จหมด + deploy แล้ว** (commit `92da11d`, grant migration เขียนพร้อมกันตั้งแต่แรก, E2E บน production ผ่านรอบแรกไม่มี 403) — ดู §2 หัวข้อ **audit log กลาง**
> ✅ **seed ตรวจซ้ำ — ปิดงานแล้ว** (`truncates:` ครบทุก 15 seeder, ไม่ต้องแก้โค้ด, แก้แค่ doc drift) — commit `aa4cdec`
> ✅ **#8 billing_notes ข้ามสกุล — ตัดสินใจ: เก็บพฤติกรรมเดิม + เอกสาร + WARN (C+)** และ
> ✅ **DEBIT_NOTE ฝั่งซื้อ — ยืนยันจงใจไม่ทำอีกรอบ** ทั้งคู่สำรวจโค้ดจริงก่อนตัดสินใจ (agent คู่ขนาน) +
> แก้บั๊กจริง 1 ตัว (AP credit note `update()` ตรวจผิดเพดาน) + error message ที่โกหกผู้ใช้ 1 จุด
> ระหว่างทาง — ดู §2 หัวข้อ **บั๊กที่แก้ระหว่างทาง**, **#8 billing_notes ข้ามสกุล**, **DEBIT_NOTE ฝั่งซื้อ**

## 0 · เปิด session ใหม่ — อ่านตรงไหน

**ไม่มีงานที่ค้างกลางคัน** — เริ่มงานใหม่ได้เลย ไม่ต้องสะสางอะไรก่อน · ค้างอย่างเดียวที่ต้องใช้ **คน**: manual QA หน้า `gl-accounts` (ต้องมี browser จริง — §2 หัวข้อ 2026-09-11)

**รอบล่าสุด 2026-09-20 · งบการเงิน D3 เสร็จครบทุกเฟส (P1–P5) และ deploy แล้วทั้งหมด** — JSON (run `35453572794`) · พิมพ์ (run `35457819522`) · Admin UI (run `35458688736`) · ค้างอย่างเดียว: **manual QA หน้าจอ** ต้องมีคนคลิกจริง · ดู §2 สามหัวข้อล่าสุด

| อยากรู้ว่า | ไปที่ |
|---|---|
| ตอนนี้ระบบอยู่สถานะไหน / commit อะไรไปบ้าง | §1 |
| 2026-09-05 audit ช่องโหว่กฎหมาย/บัญชี (A1/B1/C) — ทำไปถึงไหน | §2 หัวข้อ **2026-09-05 · Legal/Accounting Audit** (เสร็จหมด + deploy + E2E แล้ว) |
| `meta.warnings` — สถานะล่าสุด | §2 หัวข้อ **`meta.warnings`** (commit+deploy แล้ว) |
| บั๊ก auto-resolved price ไม่แปลงอัตราแลกเปลี่ยน | หัวข้อ **บั๊ก · auto-resolved price…** ต่อจาก `meta.warnings` ใน §2 (commit+deploy แล้ว) |
| dotenv tip / P3 #9 credit_limit — ทำไปถึงไหน | commit แล้วทั้งคู่ (`18f6acf`/`21b6bd4`) — ดู §2 หัวข้อ **P3 #9** |
| P4 #12 unrealised FX (TFRS 21) — ทำไปถึงไหน | §2 หัวข้อ **P4 #12** (เสร็จหมด + deploy + E2E บน production แล้ว 2026-09-03) |
| **พิมพ์เอกสาร** — ทำไปถึงไหน / เฟสถัดไปคืออะไร | `HANDOFF-Document-Print-Pipeline.md` §7 — **P0–P4 เสร็จครบ 25/25 ใบ** (§7.3–§7.4 = ผลตรวจสอบ) · เหลือ **P5** (ต้นฉบับ/สำเนา/ใบแทน §86/12 — **รอฝ่ายบัญชี** — และฟอร์ม ภ.พ.30) · ไฟล์นั้นเป็นเจ้าของสถานะ ไม่ใช่ที่นี่ |
| ทำไมพิมพ์ออกมาแล้วไม่มีชื่อบริษัทผู้ขาย | `company_profiles` ยังว่างทุกช่อง — กรอกผ่าน `PATCH /finance-bc/v1/company-profiles/:id` (ดู §2 หัวข้อ **2026-09-09** และ print pipeline §7.3) |
| ผังบัญชีที่ตั้งค่าได้ (`gl_accounts`) — เหลืออะไร | §2 หัวข้อ **2026-09-06 · Configurable Chart of Accounts** (**ค้าง 2 จุด**: smoke §8.3 ข้อ 6 ที่ยังไม่ตัดสินใจ + manual QA UI ที่ยังไม่มีใคร click-through) |
| ปิดปีบัญชี / ยอดยกมา (D2) — ทำไปถึงไหน | §2 หัวข้อ **2026-09-07 · Fiscal Year Closing / ยอดยกมา (D2)** (backend + Admin UI + smoke ครบ) · งานต่อยอดที่ยังไม่ทำอยู่ใน `HANDOFF-Fiscal-Year-Closing.md` §9 (งบการเงิน D3, manual journal entry, import/export ผังบัญชี D4) |
| `tax_configs` version อัตราภาษี — ทำไปถึงไหน | §2 หัวข้อ **2026-09-08 · `tax_configs`** (constraint + supersede + Admin UI + smoke ครบ) |
| **doc drift** — เอกสารไหนเคยไม่ตรงกับโค้ด และแก้อะไรไป | §1 ท้ายหัวข้อ ("รอบ 2026-09-08 · audit doc drift") — 3 ไฟล์: print pipeline §7, `srs-p3.html`, backlog §1 |
| งานที่ยังเหลือทั้งระบบ (ไม่ใช่แค่ในไฟล์นี้) | ~~`HANDOFF-Financial-Statements.md`~~ ✅ D3 ปิดครบทุกเฟสแล้ว · `HANDOFF-Backlog-Reporting-Print-Tax.md` (§3 FE, §4.4 ข้อ 2-3) · `HANDOFF-Document-Print-Pipeline.md` §7 (P5 — รอฝ่ายบัญชี) · `HANDOFF-Fiscal-Year-Closing.md` §9 · `HANDOFF-Postgresql.md` §2–§3 (**ไม่มี backup เลย = ความเสี่ยงสูงสุดในลิสต์ แต่ผู้ใช้เลื่อนไว้แล้ว ดูท้าย §0**) |
| **งบการเงิน (D3) — ทำไปถึงไหน** | **เสร็จครบทุกเฟสแล้ว** · เจ้าของสถานะคือ `HANDOFF-Financial-Statements.md` §10 (JSON) · §11 (พิมพ์) · §12 (Admin UI) — ค้างอย่างเดียวคือ manual QA หน้าจอ |
| `low_stocks`/`expiry_alerts` — cron ยืนยันหรือยัง | §2 หัวข้อ **2026-09-11** (ยืนยันครบ + เจอบั๊ก + แก้ + deploy แล้ว) |
| งานที่เหลือเลือกทำได้ (ทั้งหมดเป็น optional / ต้องถามลูกค้าก่อน) | §2 หัวข้อ **งานอื่นที่รู้อยู่** (#8, #10, #11) |
| จะทำ currency/FX ต่อ ต้องเข้าใจอะไรก่อน | §2 หัวข้อ **C3** (สองอัตรา) แล้วค่อย P2#4/#5/P4#12 |
| คำสั่งที่ใช้จริง (หลายตัวไม่ตรงกับที่เดาจาก `package.json`) | §3 |
| เคยพลาดอะไรมาแล้วบ้าง — **อ่านก่อนแตะ migration/deploy** | §4 |
| จะทำ audit หาช่องโหว่รอบใหม่ | §5 |

**ที่แนะนำถ้าจะทำต่อเลย** (ปรับใหม่ 2026-09-08 · ไม่มีข้อไหนบล็อกอีกข้อ):
1. **บันทึกข้อมูลบริษัทจริงทับข้อมูลตัวอย่างใน `company_profiles`** (ตอนนี้เป็น placeholder ที่ประกาศตัวเองบนเอกสาร) — จนกว่าจะกรอก เอกสารทุกใบที่พิมพ์ออกมาไม่มีชื่อ/เลขผู้เสียภาษี/ที่อยู่ผู้ขาย ซึ่ง §86/4(1)–(2) บังคับ · **ยังเป็นงานที่ต้องทำ และต้องใช้คนกรอกข้อมูลจริง** · ~~"P4 เหลือ 13 ใบ"~~ ตกยุคไปแล้ว — print P4 ปิดครบ **25/25** ตั้งแต่ 2026-09-09 (`HANDOFF-Document-Print-Pipeline.md` §7.4)
2. **ปิด 2 จุดค้างของ `gl_accounts`** — smoke §8.3 ข้อ 6 ถูกลงเยอะแล้วหลัง smoke runner รับ `needs:` (2026-09-08) · manual QA UI ทำได้เลยใน session ที่มี browser tool
3. ~~**ยืนยันผล cron `low_stock`/`expiry_alerts`**~~ ✅ **ปิดแล้ว 2026-09-11** — `expiry_alerts` ว่างอย่างถูกต้อง แต่ `low_stocks` **พังจริงมา 5 คืน** (Postgres 21000) แก้ + deploy แล้ว · ดู §2 หัวข้อ **2026-09-11**
4. ~~**§5 หนังสือรับรองหัก ณ ที่จ่าย** — บล็อกที่ `ap_invoices.supplier_tax_id`~~ ✅ **ปิดแล้ว 2026-09-09** — เพิ่ม snapshot ครบ 6 คอลัมน์ + `wht_income_type` + `POST /payment-entries/:id/wht-certificate` + e2e บนของจริง (`HANDOFF-Backlog-Reporting-Print-Tax.md` §5.6) · บรรทัดนี้เขียนไว้ 2026-09-08 แล้วงานแซงไปวันถัดมา
5. ~~`npm run seed -- --fresh --yes` บน scratch DB~~ ✅ **ปิดงานแล้ว 2026-09-03** — ดู §2 หัวข้อ **seed — ตรวจซ้ำ** (ผู้ใช้ตัดสินใจข้ามส่วน `--fresh` บน scratch DB) · ⚠️ กติกาเดิมยังใช้: **ห้ามรัน `--fresh` ใส่ DB จริง** (ดู §4 #10)
6. งานอื่นที่รู้อยู่ #8/#10/#11 — ทั้งหมด optional, ไม่ใช่บั๊ก (ดู §2 หัวข้อ **งานอื่นที่รู้อยู่**)

⚠️ **`HANDOFF-Postgresql.md` — ยังไม่มี backup เลยแม้แต่ชุดเดียว (§2.1) และ VM ทั้ง 7 อยู่บน hypervisor เดียว (§3.1)** · **ผู้ใช้ตัดสินใจ 2026-09-13 ว่ายังไม่ต้องทำ** เพราะยังเป็น environment ของ dev ไม่มีข้อมูลลูกค้าจริง (ตรวจแล้ว: ทุก `erp_*` รวม 77 MB, customers 3, receipts 11) — **อย่าเสนอซ้ำ** แต่กลับมาเป็นงานอันดับหนึ่งทันที เมื่อมีข้อมูลจริงเข้าระบบ/นัด go-live · เงื่อนไขครบ 4 ข้อและเหตุผลอยู่ที่ `HANDOFF-Postgresql.md` **§0**

---

## 1 · สถานะล่าสุด

**working tree สะอาดทั้งสอง repo · push + deploy ขึ้น production แล้ว**

| Repo | HEAD ปัจจุบัน |
|---|---|
| `iotechsoft-company/erp-api` | `71c519e` feat(common): accept the nested { th, en } i18n object on request bodies (push + deploy แล้ว run `35498771120`) |
| `iots1/plan-erp` (submodule) | `3e2fb49` docs: the API takes nested { th, en } on the way in too (pin bump อยู่ในคอมมิตแม่ `71c519e`) |

⚠️ **migration ของรอบ D3 รันบน DB จริงไปแล้ว 3 ตัว ก่อน deploy** (`erp_finance` 2 + `erp_iam` 1) —
ปลอดภัยเพราะทั้งสามเป็น additive ล้วน (คอลัมน์ nullable + DML ติดป้าย + grant permission) โค้ดเก่าที่รันอยู่
บนโปรดักชันไม่รู้จักคอลัมน์ใหม่และไม่เดือดร้อน · ตอน deploy `migration:run` จะข้ามทั้งสามเพราะบันทึกว่า
executed แล้ว (นี่คือเหตุผลที่ grant migration รอบนี้ปลอดภัยจากกับดักลำดับ deploy — ดู `.claude/rules/permissions.md`)

**`bb81622`** (versioned tax rates + fiscal year closing + admin UIs) คือคอมมิตฟีเจอร์ตัวล่าสุด —
ที่ตามมาหลังจากนั้นเป็นงาน storage/infra ของ 2026-09-07 กับ smoke runner ของ 2026-09-08

**รอบ 2026-09-08** (ดู §2 หัวข้อ **2026-09-08 · `tax_configs` เคย version อัตราภาษีไม่ได้เลย**) — ยืนยันด้วย
การรันจริงทุกข้อ ไม่ใช่เดา:

- `pnpm typecheck` ผ่าน · `nx lint finance-bc` + `nx lint iam` **0 error**
- unit **finance-bc 420/420 (18 suites)** · **iam 186/186 (25 suites)** · finance-bc e2e 28/28
- **`pnpm verify finance-bc --steps=smoke` ผ่านครบ 4/4 โดยไม่ต้องใส่ flag ใดๆ** หลังเพิ่ม `needs` —
  runner สตาร์ท sales-bc/report-bc/storage ให้เองตามที่ไฟล์ smoke ประกาศ
- **`pnpm verify iam --steps=build,smoke` ผ่าน** — smoke ตัวแรกของ iam ยิงหน้า admin ครบ 18 หน้า
  + create form 11 หน้า + เช็คว่า sidebar render ครบ 7 กลุ่มตามลำดับ
- migration `erp_finance` + `erp_iam` **pending 0 ทั้งคู่** · ยืนยันบน DB จริงว่า
  `uq_tax_configs_code_open` มี predicate ถูกต้องและไม่มี code ไหนมีแถวเปิดค้างเกิน 1 แถว ·
  `page:view_tax_configs` grant ให้ 2 policy แล้ว
- **deploy run แรกล้มเพราะ `git fetch` บน app server ต่อ `github.com:22` timeout** (ไม่เกี่ยวกับโค้ด —
  สคริปต์ตายก่อนถึงขั้น migrate/pm2 จึงไม่ค้างครึ่งทาง) re-run แล้วผ่าน — `deployed main @ bb816220`

**รอบ 2026-09-08 · audit doc drift** (งานเอกสารล้วน ไม่แตะโค้ด) — ผู้ใช้ถามว่า "จาก SRS P1–5 + HANDOFF
เหลืออะไรต้องทำอีก" แล้วการไล่เทียบกับโค้ดจริงเจอว่า **เอกสาร 3 ไฟล์เล่าสถานะผิด** จึงแก้ก่อนตอบต่อ:

- `HANDOFF-Document-Print-Pipeline.md` — §7 ค้างที่ **"P2 ⬜ ถัดไป"** ทั้งที่ P2 ขึ้นโปรดักชันไปแล้ว
  ตั้งแต่ 2026-09-06 (commit `d8b472b`, 27 ไฟล์: 2 endpoint + mapper + smoke 2 ไฟล์ + grant migration) ·
  ต้นเหตุ: doc-bump `10ab25d` อัปเดตแต่ `api-workflow-guide.html` (รายการ endpoint) ไม่ได้แตะตารางเฟส —
  **แก้แล้ว** + เขียน §7.2 (ผลตรวจสอบ P2 จากโค้ดจริง) + หัวไฟล์เป็น P0+P1+P2 ✅ / P3 ถัดไป
- `srs-p3.html` §"ยังไม่ได้ทำ · รอบถัดไป" — ยังบอกว่า outbox / `stock.deducted` / `lot.created`
  ไม่ถูก emit จริง **ขัดกับ §07 ของหน้าเดียวกัน** ที่เขียนไว้แล้วตั้งแต่ 2026-08 ว่า `outbox_events`
  + relay job มีจริงทั้ง inventory-bc และ finance-bc · และ Purchase Return ที่บรรทัดเดียวกันเรียกว่า
  "ช่องว่างเดียวที่เหลือของ D3" ก็ทำแล้วใน `srs-p4.html` M4 — **แก้แล้ว** เหลือ valuation strategy override
  ระดับ item เป็นข้อเดียวที่ค้างจริง (render-check ผ่าน, mermaid 0 error)
- `HANDOFF-Backlog-Reporting-Print-Tax.md` — §0 + พาดหัว §1 ยังเป็น "พิมพ์เอกสารจริงไม่ได้เลยสักใบ" ·
  **แก้แล้ว** ให้ §1 เป็นบันทึก as-is ของ 2026-09-04 และชี้ว่าเจ้าของสถานะเรื่องพิมพ์คือ
  `HANDOFF-Document-Print-Pipeline.md` §7 · §2 (report-bc ไม่มี consumer) ก็ปิดไปแล้วตอน P6 ครบ 4/4

**บทเรียนที่เข้า §4 ได้เลย**: drift เกิดตรงจุดที่ **doc-bump ตามหลังโค้ดคนละคอมมิต** — เฟส/งานที่ปิด
ให้แก้ตารางสถานะของมันในคอมมิตเดียวกับโค้ด ไม่ใช่รอ bump รอบถัดไป · และเวลาอ่านเอกสารเพื่อวางแผน
**อย่าเชื่อตารางสถานะเปล่า ๆ** — เทียบกับ `git log`/โค้ดจริงก่อนสรุปว่าอะไรยังไม่ทำ

**รอบ 2026-09-07 · storage + infra** (ไม่มีหัวข้อของตัวเองใน §2 — งานเล็กหลายชิ้น):

- `de36459` — presigned URL เคยถูกเซ็นด้วย endpoint ภายใน ทำให้ลิงก์ใช้จากนอกไม่ได้ · แยกเป็นเซ็นด้วย
  public origin แต่เรียก S3 ผ่านเน็ตเวิร์กภายใน (`.env.example` +17 บรรทัด) — คู่กับ
  `runbook-image-confirm-storage-403.html` ที่เขียนในรอบเดียวกัน
- `7fd2350` + `ae9abff` — error taxonomy ของ S3: แยก "ไม่พบไฟล์" ออกจาก "บริการล่ม" ใน `headObject()`
  และจัดชั้น error ที่เหลือ (`storage-object.service.ts` ใน `libs/common` + `apps/storage`)
- `cfa011e` — จำกัดขนาด container log ทั้ง 3 compose (infra-erp/kong/observability) + แก้ mount ของ
  `PGDATA` สำหรับ `postgres:18` · `bada866` — Discord notification ตอน deploy สำเร็จ
- ⚠️ **ยังไม่ได้ยืนยันในไฟล์นี้ว่ารอบ 09-07 ถูก deploy แล้วหรือยัง** — commit/push แล้วแน่นอน แต่ผล
  deploy ไม่ได้บันทึกไว้ ใครทำต่อให้เช็ค deploy run ก่อนสรุปว่าโปรดักชันมีของพวกนี้แล้ว

ไล่ commit ของรอบ 2026-09-05 (เรียงเก่า→ใหม่):

| Repo | commit | เรื่อง |
|---|---|---|
| `erp-api` | `197f53e` | feat: separate full/abbreviated vendor tax invoices, RMQ dead-letter exchange, settings audit log (50 ไฟล์ — A1+B1+C ทั้งชุด) |
| `plan-erp` | `3ed572d` | docs: RabbitMQ reliability guide + vendor tax invoice type + setting audit log (7 ไฟล์) |
| `erp-api` | `99dd443` | docs: bump plan-erp submodule |

**สุขภาพระบบตอนนี้** (ยืนยันด้วยการรันจริงทั้งหมด ไม่ใช่เดา — รอบ 2026-09-05):

- **1585 tests / 113 suites ผ่านทั้งหมด** (+ใหม่จากรอบนี้: 6 เคส AP invoice + 5 เคส finance-settings + 2 เคส tax-configs)
- **finance/sales/supplier `migration:generate` = `No changes`** หลังรัน migration รอบนี้ (3 ไฟล์ — 1 คอลัมน์ใหม่ `ap_invoices.vendor_tax_invoice_type` + 3 ตารางใหม่ `*_setting_audit_logs`) ·
  `npm run permissions:sync` แล้ว sync 3 permission ใหม่เข้า `erp_iam` + grant migration (`1788577073884-GrantSettingAuditLogPermissionsToMockPolicies`) รันแล้วบน DB จริง
- build ผ่านทั้ง finance-bc/sales-bc/supplier-bc/report-bc/iam (webpack compiled successfully)
- eslint **0 error 0 warning** ทั้ง repo
- **deploy production สำเร็จ** (run `33940617869`) — 8 apps reload, migration รายงาน `No migrations are
  pending` ทุก BC เพราะรัน migrate ไว้ก่อน deploy แล้ว (dev/prod ใช้ Postgres ตัวเดียวกัน — ดู §4 กับดัก #10)
- **E2E บน production จริงผ่านครบทุกจุด** (ดูรายละเอียดเต็มที่ §2 หัวข้อ **2026-09-05 · Legal/Accounting Audit**):
  submit ใบ AP invoice จริง 2 ใบ (full + abbreviated) ผ่าน GL posting แล้วยืนยัน ภ.พ.30 ไม่นับใบ abbreviated ·
  audit log endpoint คืน 200 (ไม่ 403) + บันทึก diff ถูกต้องจาก PATCH จริง · RabbitMQ broker policy ผูกครบ 8 คิวจริงบน production vhost `/`

**สิ่งที่ทำเสร็จในรอบก่อนหน้า** (ทั้งหมด implement + test + เอกสารครบ): Purchase Return, stock period
lock, AP Invoice + 3-way match, Credit Limit (SO), เพดาน WHT ที่ payment, Receipt↔Delivery Note
match, due_date + AR/AP aging, reorder alert job, VAT registration enforcement, Sales Return +
partial COGS reversal, D1–D3 (credit re-check ตอนส่งของ / price tolerance ตั้งค่าได้ + หน้า UI /
เพดานอนุมัติใบปรับยอดสต็อก), vendor credit note, **C3 multi-currency ตอนตัดชำระ + realised FX, currency
enum ระดับ DB, FX audit (P1 แก้ 3 ข้อ), P2#4 (FX บน quotation/SO/PO), shared column contracts (7
interface), credit column precision → numeric(18,4), **P2#5 (raw_* ระดับบรรทัด) + P2#6 (currency ใน
print) + P2#7 (party_currency_enforcement ตั้งค่าได้) — ปิด P2 audit ครบ + แก้บั๊ก deploy
`*_PUBLIC_URL` + E2E บน production (รอบ 2026-09-02 · commit + push + deploy ครบแล้ว)**

---

## 2 · งานที่ค้าง — เรียงตามที่แนะนำให้ทำ

### 2026-12-29 · ยกเลิกบิลของเดือนภาษีก่อน: ให้ใช้รับคืน (BE-102, `fix/be-102-void-prior-period` จาก main `8e38b991`) — 🟡 **ยังไม่ merge · migration erp_sales 1 ตัว (`pos_sales.void_started_at`) · สิทธิ์ใหม่ `pos_sale:void_prior_period` (ไม่มี grant migration) · ⚠️ FE-125 ต้องขึ้นก่อนหรือพร้อมกัน**

- `POST /pos-sales/{id}/void` ของใบกำกับเดือนก่อน → 409 `POS_SALE_VOID_PRIOR_PERIOD` ก่อนคืนสต็อก · รายละเอียด `srs-p4.html#p4-pos-void-prior-period`
- ใบที่ออกผิดใช้ `POST /pos-sales/{id}/void-prior-period` แทนการส่ง flag ใน body: `PermissionGuard` ตรวจสิทธิ์ให้ และ `permissions:sync` เห็นสิทธิ์เองจาก decorator
- **กับดัก:** บิลเปลี่ยนสินค้าที่หักกลบในใบเดียว (BE-41 ไม่อ้างบิลเดิม) รับคืนทั้งบิลไม่ได้ จึงเว้นจากด่านนี้ ถ้ากันไว้จะไม่มีทางออก
- **กับดัก:** `void()` คืนสต็อกก่อนแล้วค่อยเรียก finance-bc ถ้าค้างแล้วข้ามเดือน ด่านนี้จะขวางการทำต่อ จึงต้องมี `void_started_at`
- smoke: `apps/sales-bc/test/smoke/pos-void-prior-period.smoke.mjs`

### 2026-12-29 · สินค้ายกเว้น VAT บนใบเสร็จธรรมดาเข้า ภ.พ.30 (BE-106 ส่วนที่ 1, `fix/be-106-exempt-sales-in-vat-return` จาก main `43977e72`) — 🟡 **merge + deploy แล้ว 2026-12-29 18:29 (erp-api #197) ตรวจบนระบบแล้ว · migration erp_finance 2 ตัว (คอลัมน์ `customer_refunds.exempt_vat_price` + เติมยอดเดือนที่ยังไม่ปิด) · ไม่มีสิทธิ์ใหม่ · ไม่ต้องรอ FE**

- กติกา: `srs-p5.html#p5-exempt-plain-receipt` · เก็บยอดบนใบตอนออก ไม่คำนวณตอนทำรายงาน เดือนที่ยื่นแล้วจึงไม่ขยับและไม่ขึ้น `has_drift`
- บิลยกเว้นล้วนขายด้วยใบเสร็จธรรมดาได้แม้ปิด `pos_allow_plain_receipt`
- ⚠️ กับดัก: `RECEIPT` มีสองความหมาย ใบจากหน้าร้านคือการขาย ใบจาก `POST /receipts` คือหลักฐานรับชำระหนี้ นับใบหลังด้วยจะซ้ำ
- **ส่วนที่ 2 (`feat/be-106-exempt-only-bill-guard` จาก main `8e38b991`) — 🟡 merge + deploy แล้ว 2026-12-29 23:07 (erp-api #199) ตรวจบนระบบแล้ว · ไม่มี migration**: ใบกำกับที่ทุกบรรทัดเป็นของยกเว้นได้ 422 `POS_TAX_INVOICE_EXEMPT_GOODS_ONLY` ตอนขายและปิดบิลพัก · กติกา `srs-p4.html#p4-pos-plain-receipt`
  - ⚠️ กับดัก: บรรทัดรับคืนที่อ้างใบกำกับเดิมต้องใช้บิลชนิดเดียวกับใบเดิม (`DOCUMENT_TYPE_MISMATCH`) จึงยกเว้นจากด่านนี้ ไม่เช่นนั้นเปลี่ยนของยกเว้นกับของยกเว้นจะไม่มีใบชนิดไหนออกได้
  - การปิดบิลพักทุกใบถามประเภทภาษีจาก inventory-bc เพิ่ม โดยหยุดที่สินค้าเสีย VAT ตัวแรก

### 2026-12-29 · ตั้งหนี้ผู้ขาย: บังคับเลขผู้เสียภาษีและสาขาก่อนยืนยัน (BE-107, `fix/be-107-supplier-tax-identity` จาก main `be324b55`) — 🟡 **merge + deploy แล้ว 2026-12-29 17:05 (erp-api #196) รอทดสอบบนจอ · ไม่มี migration · ไม่มีสิทธิ์ใหม่ · ⚠️ FE-127 ต้องขึ้นก่อนหรือพร้อมกัน**

- `submit()` ของใบกำกับเต็มรูปที่มี VAT (รวมใบลดหนี้ผู้ขาย) ต้องมี `supplier_tax_id` และ `supplier_branch` · กติกาเต็มที่ `srs-p5.html#p5-ap-supplier-branch`
- ใบที่ไม่มี VAT ไม่บังคับ เพราะไม่ได้ใช้ภาษีซื้อ (ผู้ขายไม่จด VAT หรือของยกเว้นล้วน)
- เลขผู้เสียภาษีไม่มีทางแก้บนใบ ฉบับร่างที่ว่างจึงอ่านจากทะเบียนตอน submit นอกธุรกรรม · ไม่แทนเลขที่มีอยู่แล้ว
- ฟอร์มตั้งหนี้ยังไม่มีช่องสาขา ถ้า backend ขึ้นก่อน FE-127 ใบของผู้ขายที่ทะเบียนไม่มีสาขาจะยืนยันไม่ได้จากหน้าจอ
- `createSupplier` ของ smoke ใส่สาขาให้เป็นค่าเริ่มต้นแล้ว

### 2026-12-29 · ใบเสร็จรับเงินให้ลูกค้าตอนรับชำระหนี้ (BE-109, `feat/be-109-customer-payment-receipt` จาก main `e5571163`) — 🟡 **ยังไม่ merge · migration erp_finance `AddPaymentReceipts` · ไม่มีสิทธิ์ใหม่ · ⚠️ ต้องรัน SQL เติมข้อมูลของ BE-99 ก่อน และลงทะเบียนแม่แบบหลัง deploy**

- `POST /payment-entries/:id/print-receipt` · เล่มเลข `RCV` แยก (ชุดที่ 29 ใน document-number-settings) · กติกาเต็มที่ `srs-p5.html#p5-customer-payment-receipt`
- เก็บเป็นตารางแยก `payment_receipts` ไม่ใช่ `receipts` เพราะแถวใน `receipts` นับเป็นการขายและเข้า ภ.พ.30
- `source_document_id` ที่ส่งให้ report-bc คือ id ของใบเสร็จ ไม่ใช่ของรายการรับชำระ ใบสำคัญรับเงินที่พิมพ์ก่อนจึงไม่ทำให้ใบเสร็จกลายเป็นสำเนา
- เลขใบที่ชำระต้องคัดลอกไว้ เพราะการเปลี่ยนใบกำกับอย่างย่อเป็นเต็มรูปย้าย `payment_allocations` ไปชี้ใบใหม่ และการแก้บิล POS ทับเลขเดิมลดยอดที่ตัด
- **ก่อนขึ้นระบบจริง:** ถ้ายังไม่รัน `BE-99-backfill-is-counter-sale.sql` เงินของบิล POS เก่ายังเป็น `is_counter_sale = false` จึงดูเหมือนการรับชำระหนี้ และจะได้เลข `RCV` ถ้ามีคนกดพิมพ์
- **หลัง deploy:** `node scripts/print-templates/seed-print-templates.mjs --only=payment_receipt` · ก่อนลงทะเบียน การพิมพ์ล้มเหลว แต่เลขที่ออกแล้วไม่หาย

### 2026-12-29 · หมายเหตุใบที่ถูกแทนและใบที่ยกเลิกในรายงานภาษีขาย (BE-100, `feat/be-100-sales-register-notes` จาก main `b26036b1`) — 🟡 **ยังไม่ merge · ไม่มี migration · ไม่มีสิทธิ์ใหม่ · ไม่ต้องอัปโหลดแม่แบบ**

- `GET /vat-returns` เพิ่ม `sales_register_notes[]` ไม่มียอดเงิน: `replaced` ในเดือนที่ออกใบใหม่ (ป.86/2542 ข้อ 25(3)) · `voided` ในเดือนของใบที่ยกเลิกก่อนเดือนปิด · กติกาเต็มที่ `srs-p5.html#p5-sales-register-notes`
- อ่านแยกจาก `collectVatPeriod()` และ `compute()`: ยอด การยื่น และ `has_drift` ไม่เห็นหมายเหตุเลย
- การแทนก่อน BE-98 ใบใหม่ลงวันที่ต่างจากใบเดิม แถวใบใหม่จึงไม่อยู่ในเดือนของใบเดิม · ถ้าใบเดิมหลุดจากเดือนนั้น จะมีหมายเหตุในเดือนของใบเดิมด้วย
- ใบพิมพ์ ภ.พ.30 และ `vat-return-review.html` ไม่เปลี่ยน · หน้าจอและ export รอ FE-126

### 2026-12-29 · สลิปใบลดหนี้ POS: มูลค่าทุกช่องก่อนภาษี (BE-104, `fix/be-104-credit-note-slip-basis` จาก main `70f7b578`) — 🟡 **ยังไม่ merge · `pnpm verify` report-bc ผ่านบน local ครบ 6 ขั้น · ไม่มี migration · ไม่มีสิทธิ์ใหม่ · ⚠️ หลัง deploy ต้องอัปโหลด `pos-credit-note-slip.html`**

- เดิม "มูลค่าตามใบกำกับเดิม" และ "มูลค่าที่ถูกต้อง" รวม VAT แต่ "ผลต่าง" ก่อน VAT จึงลบกันไม่ลงตัว · ตอนนี้ก่อนภาษีทั้งสามช่อง แล้วตามด้วย VAT และยอดรวม · params มีอยู่แล้วตั้งแต่ BE-80 จึงแก้แม่แบบไฟล์เดียว
- เปิดภาพดูที่ 10/16/32px ทั้งยอดหลักร้อยและหลักล้าน ไม่ล้น (แม่แบบเดิมล้นที่ 32px เมื่อยอดหลักล้าน) · ยังไม่ได้พิมพ์บนเครื่องพิมพ์ความร้อนจริง
- **ค้างให้ตัดสิน:** บิลที่ลดหนี้มากกว่าหนึ่งครั้ง `corrected_*` หักสะสมทุกใบถึงใบนี้ แต่ผลต่างเป็นของใบนี้ใบเดียว ใบที่สองเป็นต้นไปจึงลบกันไม่ลงตัว ทั้ง A4 และสลิป (อยู่ที่ sales-bc `PosReturnsService.print()` และ `printExchangeCreditNote()` ไม่ใช่แม่แบบ)

### 2026-12-28 · รับชำระหนี้ลูกค้า: ใบค้างรายใบ + แยกเงินของบิล POS (BE-99, `feat/be-99-open-receipts` จาก main `cde26275`) — 🟡 **ยังไม่ merge · migration erp_finance `AddPaymentEntryIsCounterSale` · สิทธิ์หน้าใหม่ `page:view_receivables` · ต้องขึ้นก่อน FE-121**

- `GET /open-receipts?customer_id=` ใช้สูตรยอดค้างเดียวกับตัวกันตัดเกิน (`resolveReceiptSettlements()`) หน้าจอจึงไม่เสนอยอดที่ยืนยันแล้วถูกปฏิเสธ · อ่านจาก primary เพราะหน้าจอโหลดใหม่ทันทีหลังยืนยัน
- `payment_entries.is_counter_sale` ตั้งที่ facade ของ POS สองจุด (เงินที่รับ และการชำระด้วยใบลดหนี้ของบิลเปลี่ยนสินค้า) · ด่านห้ามยกเลิกอยู่ที่ `cancelByUser()` ไม่ใช่ `cancel()` เพราะการยกเลิกบิล POS เรียก `cancel()` กับแถวเดียวกัน
- error code ใหม่ 4 ตัวใน `PaymentErrorCode` · HTTP status เดิมไม่เปลี่ยน
- **ข้อมูลเก่ายังเป็น `false` จนกว่าจะรัน SQL เติมข้อมูล** หลักฐานอยู่คนละฐาน (`erp_sales`) จึงไม่ทำใน migration · ระหว่างนั้นเงินของบิล POS เก่ายังยกเลิกตรง ๆ ได้ และยังปนในรายการรับชำระหนี้
- หลัง deploy: `permissions:sync` แล้วผู้ดูแลให้สิทธิ์เองใน iam · อย่าให้ `page:view_receivables` กับพนักงานก่อน FE-122 ขึ้น

### 2026-12-27 · ใบเสร็จรับเงินธรรมดาขายได้เฉพาะสินค้ายกเว้น VAT (BE-97, `feat/be-97-plain-receipt-taxable-guard` จาก main `7f5e8b24`) — 🟡 **migration erp_sales `PosPlainReceiptTaxableSwitch` · ไม่มีสิทธิ์ใหม่ · ⚠️ frontend ต้องขึ้นก่อนหรือพร้อมกัน (hand-off FE-120)**

- ใบเสร็จธรรมดาไม่คิด VAT และไม่เข้า ภ.พ.30 การขายสินค้าเสีย VAT บนใบนี้จึงทำให้ภาษีขายหาย · ผู้ใช้ตัดสินให้กันที่ระบบ แทนมติ BE-36
- 422 `POS_PLAIN_RECEIPT_TAXABLE_GOODS` พร้อมรายการสินค้าใน `meta.products` · ผ่านเฉพาะ `exempt` เพราะ `zero_rated` (ม.80/1) ก็ต้องออกใบกำกับและลงรายงาน
- ตรวจ 5 จุด: ขาย · พักบิล · แก้บิลพัก · ปิดบิลพัก · แก้บิลที่ขายแล้ว (สินค้าที่บิลมีอยู่แล้วยังแก้จำนวนได้) · ปิดบิลพักที่สต็อกถูกตัดไปแล้วไม่ตรวจซ้ำ
- สวิตช์ใหม่ `sales_settings.pos_allow_taxable_on_plain_receipt` ค่าเริ่มต้นปิด สำหรับร้านที่ไม่ได้จด VAT
- หน้าขายตั้งค่าเริ่มต้นเป็นใบเสร็จธรรมดา (FE-40) ถ้า backend ขึ้นก่อน การขายสินค้าเสีย VAT ด้วยค่าเริ่มต้นจะได้ 422 ทุกบิล

### 2026-12-27 · ใบเต็มรูปที่ออกแทนใบย่อใช้วันที่ของใบเดิม (BE-98, `fix/be-98-conversion-original-date` จาก main `7f5e8b24`) — 🟡 **ไม่มี migration · ไม่มีสิทธิ์ใหม่ · ไม่ต้องแก้โค้ด frontend**

- ป.86/2542 ข้อ 25(2): เลขใหม่ วันที่ตรงใบเดิม · เดิมระบบลงวันที่ออกจริง ภาษีขายจึงย้ายเดือนเมื่อเปลี่ยนใบข้ามเดือน
- เดือนที่ปิดแล้วรับใบแทนได้ เพราะยอดเท่าใบเดิม (ล็อกเดือนยังถูกถือไว้ การยื่นที่ทำพร้อมกันจะเห็นทั้งคู่หรือไม่เห็นเลย)
- `collectVatPeriod()` ตัดใบที่ถูกแทนด้วยใบวันที่เดียวกันออกจากทุกเดือน ใบใหม่รับช่วงทั้งตอนยังใช้อยู่และหลังถูก void · ใบที่เปลี่ยนก่อนหน้านี้วันที่ไม่ตรงกัน จึงคงยอดเดิม
- GL: กลับรายการใบเดิมและลงใบใหม่วันเดียวกัน (วันที่เปลี่ยนใบ) ไม่เขียนงวดที่ปิดแล้ว
- หมายเหตุการยกเลิกในรายงานภาษีขายของ**เดือนที่ออกใบใหม่** (ข้อ 25(3)): ทำใน BE-100

### 2026-12-27 · แก้ประเภทภาษีของใบเสร็จธรรมดาเก่า 6 ใบ (BE-89, `fix/be-89-old-plain-receipts` จาก main `7f5e8b24`) — 🟡 **data migration 2 ตัว · ไม่มี schema เปลี่ยน · ไม่มีสิทธิ์ใหม่ · สถานะ deploy เติมหลัง merge**

- ใบเสร็จธรรมดาที่ออกก่อน BE-89 เก็บทุกบรรทัดเป็น `standard` · 6 ใบมีของยกเว้นภาษี: RCPT-2026-00002, 00003, 00004, 00061, 00074, 00077
- erp_finance `ExemptLinesOnOldPlainReceipts` แก้ `receipt_items.vat_treatment` · erp_sales `ExemptLinesOnOldPlainReceiptSales` แก้ `pos_sale_items.vat_treatment` แล้วรวม `pos_sales.total_standard_vat_price` / `total_exempt_vat_price` ใหม่จากบรรทัด
- ยอดเงินของใบ, `vat_amount` และ ภ.พ.30 ไม่เปลี่ยน · ยอดสุทธิที่ย้ายจากฝั่งเสียภาษีไปไม่เสียภาษีในรายงานขายคือ 1,170 (พ.ย. 35 · ธ.ค. 1,135)
- ระบุเลขใบและ SKU ตรงตัว ฐานที่ไม่มีใบเหล่านี้ไม่ถูกแตะ · รันซ้ำไม่มีผล · มี `down()`
- งานต่อที่เปิดใบไว้ (hand-off `pos-2026-11`): BE-97 กันใบเสร็จธรรมดากับของเสีย VAT · BE-98 ใบเต็มรูปที่ออกแทนใบย่อใช้วันที่ใบเดิม

### 2026-12-27 · ปิดโฆษณาและปุ่มของ Scalar ในหน้าเอกสาร API (`fix/api-docs-promo`) — 🟡 **ยังไม่ merge · ไม่มี migration · ไม่มีสิทธิ์ใหม่ · แก้ `libs/common` = redeploy ทุก BC**

- **อาการ:** เปิด `/api-docs` ผ่าน localhost แล้วมีป๊อปอัปโฆษณาบังหน้า และมีปุ่ม Share · Generate SDK · Ask AI (มาจาก bundle บน CDN ที่เป็นรุ่นล่าสุดเสมอ จึงโผล่มาเองโดยเราไม่ได้อัปเดต)
- **แก้:** `showDeveloperTools: 'never'` และ `agent: { disabled: true }` ใน `setupApiDocs()` (`bootstrap.util.ts`) · smoke `security-headers` ตรวจว่าค่านี้ยังอยู่

### 2026-12-27 · อัปเดต pm2 และ Scalar (`chore/deps-scalar-pm2`) — ✅ **merge และ deploy แล้ว 2026-12-27 (PR #186) · pm2 บนเซิร์ฟเวอร์อัปเดตแล้ว 2026-12-27 · ไม่มี migration · ไม่มีสิทธิ์ใหม่ · lockfile เปลี่ยน = redeploy + migrate ทุก BC**

- **`pnpm audit`:** high 8 → 0 · critical 0 · moderate 20 (เฉพาะ production 13)
- **Scalar:** `@scalar/nestjs-api-reference` 1.0.15 → 1.2.51 (ยัง pin รุ่น) · โค้ดเราไม่ต้องแก้ · หน้า `/api-docs` โหลด bundle แบบ ES module จาก CDN เดิม จึงต้องใช้เบราว์เซอร์ที่ต่ออินเทอร์เน็ตได้เหมือนเดิม
- **pm2:** 7.0.3 → 7.1.4 ทั้งใน `package.json` และตัว global บนเซิร์ฟเวอร์ (daemon ใช้ตัว global ไม่ใช่ตัวใน repo ดังนั้น deploy ไม่ได้อัปเดตให้)
- **systemd `pm2-root`:** เดิมผูก path ของรุ่น 7.0.3 ใน pnpm store ถ้าลบรุ่นนั้นออก หลัง reboot service จะไม่กลับมา → เปลี่ยนเป็น `/root/.local/share/pnpm/bin/pm2` ซึ่งไม่ผูกกับรุ่น · รัน `pm2 startup` ใหม่เมื่อไร path จะกลับไปผูกรุ่นอีก · ยังไม่ได้ทดสอบด้วยการ reboot จริง
- **วิธีที่ใช้:** จับ lock ของ deploy (`/tmp/ovh-dev-pm2-deploy.lock`) → `pm2 save` + สำรอง dump และ unit → `pnpm add -g pm2@7.1.4` → `pm2 update` → เช็ก `/health/ready` ครบ 8 BC → `pm2 save` · รอบนี้ `pm2 update` ไม่ค้างเหมือนตอนสลับ Node (2026-10-26) แต่ให้เตรียม dump สำรองไว้เสมอ
- **กับดัก:** ถ้ายืม environment ของ daemon เดิมมารัน `pm2` ต้องตัด `NODE_CHANNEL_FD` ออก
- **ลบออกจาก pm2:** `system-admin-bc` ของอีกระบบ ซึ่งล้มวนซ้ำกว่า 200,000 ครั้งเพราะต่อฐานข้อมูลไม่ได้ (โค้ดบนเครื่องยังอยู่)

### 2026-12-27 · อัปเดตเครื่องมือ dev ที่มีช่องโหว่ (`chore/dev-tooling-audit`) — ✅ **merge และ deploy แล้ว 2026-12-27 (PR #185) · ไม่มี migration · ไม่มีสิทธิ์ใหม่ · แพ็กเกจที่รันบนเซิร์ฟเวอร์ไม่เปลี่ยน แต่ lockfile เปลี่ยน = redeploy + migrate ทุก BC**

- **`pnpm audit` (รวม dev):** critical 3 · high 30 · moderate 42 → critical 0 · high 8 · moderate 22
- **อัปเดต:** `nx` และ `@nx/*` 23.0.1 → 23.3.3 · `concurrently` → 9.2.5 · `ts-jest` → 29.4.15 · `browserslist`, `source-map-js` ในช่วงเดิม
- **override หนึ่งตัว:** `nx>undici` = 7.30.1 ใน `pnpm-workspace.yaml` เพราะ nx 23.3.3 ล็อก 7.29.0 ที่มีช่องโหว่ · ลบออกได้เมื่อย้ายไป nx 24.2.1 ขึ้นไป
- **กับดัก:** nx 23.3 ที่ AI agent เป็นคนรันจะไม่พิมพ์ข้อความของ task ที่ล้ม ให้แค่ path ของ log (CI และเทอร์มินัลปกติยังพิมพ์ครบ) → `scripts/verify.mjs` ตั้ง `NX_DEFAULT_OUTPUT_STYLE=static` · รัน `nx` เองใน agent ให้ใส่ `--output-style=static`
- **high ที่เหลือ 8:** มาจาก `pm2` และ `@scalar/nestjs-api-reference` แก้ใน `chore/deps-scalar-pm2`

### 📌 ส่งต่อ session — 2026-09-27 → 29 (อ่านอันนี้ก่อน)

**ขึ้น main + deploy + ทดสอบบนโดเมนแล้วทั้งหมด** (erp-api เก่า → ใหม่): `0c48cd1` submit ลูกบนแม่ที่ยกเลิก + ยกเลิก GR ใต้ใบแจ้งหนี้ SUBMITTED ·
`cd271d7` ใบลดหนี้ฝั่งขาย: เพดาน / void ใบต้นทางใต้ใบปรับปรุง / issue หลังใบต้นทาง void · `a577f06` ยอดค้างหักใบลดหนี้ (ขาย+ซื้อ) ·
`e063288` งวดชำระหักใบลดหนี้ (งวดท้ายก่อน) · `2a25f15` เครดิตลูกค้า (CA- / RFD-) · `c139782` เครดิตผู้ขาย (SCA- / SRF-) + ยกเลิกใบแจ้งหนี้ใต้ใบลดหนี้ผู้ขาย ·
`c5982a7` AP aging `credit_available` + เพดานกลุ่มใบลดหนี้ (bug 19) · `e24d0e7` AR aging `credit_available` — รายละเอียดคือรายการถัดลงไป · บั๊กของรอบ: `bugfix-log.html` bug 15–19

**ของที่ต้องรู้ก่อนทำงานต่อ**
- เครดิตลูกค้า/ผู้ขายคำนวณที่เดียว: `finance-bc/modules/customer-credit/utils/customer-credit.util.ts` และ `supplier-credit/utils/supplier-credit.util.ts` (ฟังก์ชันบน EntityManager — ReceiptModule/PaymentModule ถามกลับจะเป็น cycle) · ยอดค้างทุกจุด = total − ใบลดหนี้ − เครดิตที่ตัดเข้า − ที่ชำระ · spec เดิมหลายไฟล์ `jest.mock` util สองตัวนี้ไว้ — เพิ่มฟังก์ชันใหม่ต้องเพิ่มใน mock ด้วย
- ใบลดหนี้หลายใบบนใบต้นทางเดียว **แชร์ส่วนเกินก้อนเดียว** — ตรวจทั้งต่อใบและต่อกลุ่ม (`resolveCreditNoteGroups`)
- AR/AP aging: `total` = ที่ค้าง (ต่อใบ ไม่ติดลบ) · `credit_available` = ที่อีกฝ่ายติดเรา · `net_total` — FE ที่เคยใช้ `total` เป็นยอดสุทธิต้องเปลี่ยนเป็น `net_total`
- ทดสอบสดบนโดเมน: รัน smoke ผ่าน wrapper ที่ชี้ `api`/`apiFor` ไปที่ domain (โดเมน/วิธี login อยู่ใน memory ของเครื่อง ไม่อยู่ใน repo) · ตัวช่วย `db.query` ห่อด้วย `json_agg(t)` — **ห้ามตั้งชื่อคอลัมน์ว่า `t`** (ชนแล้วได้ค่าผิดโดยไม่ error)
- permission ใหม่: **ไม่ต้องใส่ `POL_SUPERADMIN_FULL_ACCESS` ใน grant migration แล้ว** — sync grant ให้ policy `is_super_admin` เอง (2026-10-02) · policy อื่นยังต้องรัน `permissions:sync` ก่อนเขียน grant migration (DB เดียวกับ prod) · ชื่อ constraint ต้อง ≤ 63 ตัวอักษร (Postgres ตัดเงียบ ๆ)
- สร้าง migration: `npm_config_name=<Name> pnpm run migration:generate:<bc>` (`--name=` ใช้กับ pnpm ไม่ได้)

**ค้าง — เรียงตามที่แนะนำ**
1. ~~แบบฟอร์มพิมพ์ CA / RFD / SCA / SRF~~ ✅ 2026-09-29 (รายการ "พิมพ์ใบตัดเครดิต / ใบคืนเงิน") · ~~หน้า admin~~ ✅ 2026-09-30 (รายการ "หน้า admin ใบตัดเครดิต / ใบคืนเงิน")
2. ก่อน go-live: ล้างข้อมูลทดสอบ — เลขเอกสารที่ smoke ใช้ทุกรอบ (INV/CN/DN/APINV/APCN/CA/RFD/SCA/SRF/PMT/PO/GRN), `product_sku_counters`, GL ค้าง `DN-2026-00008` (`1140-02 −250 / 5110-00 +250`)

### 📌 ส่งต่อ session — 2026-09-26 → 27 (ก่อนหน้า)

**ขึ้น main + deploy แล้วทั้งหมด** (erp-api เรียงเก่า → ใหม่): `1699599` SKU อัตโนมัติ ITM/VAR/SET · `a0b14ce` กันแก้/ลบสินค้าที่มีประวัติ ·
`b4d1c87` seed reset counter · `50fd2fb` master data ที่ถูกอ้างลบไม่ได้ · `9e0cab7` hook cwd + `commit-guard` ·
`ae9b31a` ลบซ้ำ 404 + base รับ `manager` + refactor ~77 จุด · `bb77b9d` ยกเลิก DN / void ใบกำกับผิดลำดับ → 409 + พิมพ์ใบรับคืน ·
`0c48cd1` submit ลูกบนแม่ที่ยกเลิก → 409 (SO→DN, GR→AP) + ยกเลิก GR ใต้ใบแจ้งหนี้ SUBMITTED → 409 (RPC ใหม่ไป finance-bc)
— รายละเอียดแต่ละตัวคือรายการถัดลงไปในหัวข้อนี้ · บั๊กทั้งหมดของรอบ: `bugfix-log.html` รอบ 2

**ของที่ต้องรู้ก่อนทำงานต่อ**
- base: ทุก method รับ `manager?` ท้ายสุด + `createEntity`/`updateEntity` — ห้าม soft delete / ประทับ audit เอง (`.claude/rules/data-access.md`)
- hook `commit-guard` บล็อก `git commit` ถ้า BC ที่แก้ยังไม่มี `pnpm verify` เขียวที่ใหม่กว่าการแก้ — แก้อะไรหลัง verify ต้องรันใหม่
- facade modules ที่เพิ่มรอบนี้ (controller ย้ายไปอยู่): `product-operations`, `item-group-operations` (inventory-bc) · `delivery-note-operations` (sales-bc)
- COGS ใน GL ผูกกับ **รายการ** ใบส่งของ (`ref_doc_type = DELIVERY_LINE`) ไม่ใช่ id ใบส่งของ · รับคืนเต็มจำนวนจะลบแถว `cogs_entries` ตามการกลับรายการ
- ทดสอบบน dev ได้ (ยังไม่มีลูกค้า) — สคริปต์ curl ที่ใช้รอบนี้ไม่ได้ commit; รูปแบบที่ได้ผล: ยิงทั้งสายจริง แล้วตรวจ lot / stock_movements / ledger (ยอดสุทธิต่อบัญชี ไม่ใช่แค่ debit = credit) / cogs_entries ใน Postgres

**ค้าง — เรียงตามที่แนะนำ**
1. ~~ยกเลิกผิดลำดับที่ยังไม่ทดสอบ~~ ✅ 2026-09-27 (รายการถัดลงไป "submit ลูกบนแม่ที่ยกเลิก") · รวมช่องข้าม BC ที่เจอระหว่างทาง (ยกเลิก GR ใต้ใบแจ้งหนี้ผู้ขาย SUBMITTED) — แก้แล้วเช่นกัน
2. ~~ใบลดหนี้/ใบเพิ่มหนี้ (CN/DN ของ receipts) ยังไม่ทดสอบสดเลย~~ ✅ 2026-09-27 ทดสอบสด 2 ชุด (13 + 7 เคส) เจอ 4 ช่อง แก้แล้ว (รายการถัดลงไป "ใบลดหนี้/เพิ่มหนี้" และ "ยอดค้างชำระหักใบลดหนี้") · งวดชำระหักใบลดหนี้แล้ว · refund/หักบิลถัดไป ✅ ทั้งลูกค้าและผู้ขาย (รายการ "เครดิตลูกค้า" / "เครดิตผู้ขาย") · เครดิตผู้ขายใน AP aging ✅ · AR aging `credit_available` ✅ · ค้างต่อ: แบบฟอร์มพิมพ์ CA/RFD/SCA/SRF
3. ข้อมูลค้างบน dev: GL ของรายการ `DN-2026-00008` เหลือ `1140-02 −250 / 5110-00 +250` (ต้นทุนขายไม่มีการขาย — ก่อนแก้ `bb77b9d`) · journal ปรับปรุง หรือปล่อยไว้
4. ~~`api-workflow-guide.html` ยังไม่บอกเรื่อง COGS ผูกกับรายการใบส่งของ~~ ✅ 2026-09-27 กล่อง `#cogs-per-delivery-line` ใต้ B3
5. เลข SKU ที่ smoke/curl ใช้ไป: `product_sku_counters` ต้อง reset ก่อน go-live (วิธีอยู่ในรายการ "SKU ไม่บังคับกรอก")

### 2026-12-26 · พรีวิวใบพิมพ์ของแม่แบบจากระบบอื่นไม่มีช่องว่าง + ตรวจ 503 ตอนยิงพร้อมกัน (BE-77, `fix/be-77-print-preview-gaps`) — 🟡 **merge + deploy แล้ว 2026-12-27 10:55 (erp-api #187 · plan-erp #108 · `bddfde42`) · ทดสอบซ้ำบนจอผ่าน 2026-12-27 · ค้าง: สาเหตุ 503 ยังไม่ยืนยัน · ข้อมูลตัวอย่างของแม่แบบ `PAYMENT_RECEIPT` แทนด้วยข้อมูลสมมติแล้ว 2026-12-27 เหลือสำเนาเดิมในประวัติเวอร์ชัน · ไม่มี migration · ไม่มีสิทธิ์ใหม่ · frontend ไม่ต้องแก้**

- **อาการ 1:** พรีวิวประเภท `invoice` (แม่แบบ `PAYMENT_RECEIPT`) ว่างทั้งลูกค้า เลขที่ รายการ และยอดรวม เพราะแม่แบบมาจากระบบ POS อื่นและใช้ชื่อฟิลด์ของตัวเอง ข้อมูลตัวอย่างในโค้ดจึงไม่ตรง
- **แก้ 1:** ประเภทและแม่แบบที่โค้ดไม่รู้จัก ใช้ `print_templates.mock_data` ทับข้อมูลตัวอย่างทั่วไป · ประเภทที่รู้จักไม่เปลี่ยน · แม่แบบนี้ไม่มีใน local จึงต้องดูบน env หลัง deploy ว่า `mock_data` กรอกครบ
- **อาการ 2:** 2026-12-13 ยิงพรีวิวพร้อมกัน 8 คำขอบน env ได้ 503 ปน 2 ครั้ง
- **ผลตรวจ 2:** local ทำซ้ำไม่ได้ ทั้งโค้ดก่อนและหลัง `5cb86d69`/`cc108c1e` (8 คำขอหลายรอบ และ 40 คำขอ ได้ 200 ครบ) · Chromium รีสตาร์ตทุก 100 งานไม่ทำให้เกิด · ทำให้เกิดได้เมื่อมีงาน 5,000 แถว 6 งานครองคิว: คำขอเล็กรอ 45 วินาทีแล้วได้ `hard timeout: context deadline exceeded` · **ยังไม่ยืนยันว่าเป็นเหตุบน env** ต้องดู log `Gotenberg returned` ของ report-bc · ไม่ได้แก้โค้ดส่วนนี้
- **กติกา:** `srs-p6.html#be77-print-settings-preview`

### 2026-12-26 · access key ไม่ถูกนับว่าลายเซ็นผิดเมื่อ iam ไม่ตอบ (#179, `fix/access-key-iam-outage` จาก main `15c3c70f`) — 🟡 **`pnpm verify` iam ผ่านบน local ครบ 6 ขั้น · ไม่มี migration · ไม่มีสิทธิ์ใหม่**

- **แก้:** `AccessKeyGuard` ตอบ 503 เมื่อ iam ติดต่อไม่ได้หรือตอบ 5xx และไม่แตะตัวนับครั้งที่ล้มเหลว · iam ตอบว่าลายเซ็นไม่ผ่าน ยังเป็น 401 และนับตามเดิม
- **ผลวันนี้:** ยังไม่มี route ไหนติด `@UseAccessKey()` จึงไม่มีใครเจออาการนี้ · route แรกที่ใช้ต้องมี smoke ของตัวเอง เพราะ guard นี้มีแค่ unit test
- **บทเรียน:** `null` จาก `sendWithContext` แปลว่าไม่มีคำตอบ ห้ามตีความเป็นคำตอบปฏิเสธ (เรื่องเดียวกับ #166)

### 2026-12-26 · อัปเดต Fastify / Nest ที่มีช่องโหว่ระดับ high (#155, `chore/deps-fastify-nest`) — ✅ **merge และ deploy แล้ว 2026-12-27 (PR #184) · `pnpm verify` ครบ 6 ขั้นผ่านบน local ทั้ง 8 BC บนฐาน main `4318e4d9` (2026-12-27) · ไม่มี migration · ไม่มีสิทธิ์ใหม่ · lockfile เปลี่ยน = redeploy + migrate ทุก BC**

- **`pnpm audit --prod`:** critical 1 · high 51 · moderate 40 · low 9 → critical 0 · high 8 · moderate 15 · low 0
- **อัปเดต:** กลุ่ม Nest 11.1.28 → 11.2.15 · `fastify` 5.10.0 → 5.12.10 · `@fastify/static` 9.3.0 → 10.1.12 · `find-my-way` → 9.10.1/9.11.0 · `engine.io` → 6.6.13 · `ws` (socket.io) → 8.23.4 · `cross-spawn` → 7.1.2 · ตัวที่มากับแพ็กเกจอื่นและมีรุ่นแก้ในช่วงเดิม (`fast-uri`, `joi`, `@grpc/grpc-js` ฯลฯ) · ไม่ใช้ override
- **`TRUST_PROXY` เป็นตัวเลขไม่ได้แล้ว:** Fastify รุ่นนี้รับตัวเลขแต่ไม่เชื่อ proxy ตัวใดเลย ผู้ใช้ทุกคนจะได้ IP เดียวกัน (ล็อกบัญชีและ rate limit รวมกัน) จึงให้ service **ไม่ยอมเริ่มทำงาน**พร้อมข้อความบอก (`trust-proxy.util.ts`) · ใส่เป็นรายการ IP/CIDR เท่านั้น
- **broker หลุดระหว่างรอ RPC:** Nest ตอบ `Connection closed` ทันทีแทนที่จะเงียบจน timeout — เพิ่มข้อความนี้ในกลุ่มที่ retry ได้ ไม่งั้นการเรียกข้าม BC จะเลิก retry
- **ค่าที่เปลี่ยนตาม framework:** body ที่ควรเป็น object แต่ส่ง array มา ตอบ 400 · preflight ของ CORS ถูกตอบก่อน access log จึงไม่มีบรรทัด `OPTIONS` ใน log · ข้อความ RMQ เกิน 16 MiB ถูกปฏิเสธ (ก้อนใหญ่สุดของเราคือไฟล์ 5 MB)
- **กับดัก Jest:** `@fastify/middie` เรียก `path-to-regexp` 9 ที่เป็น ESM ล้วน Node โหลดได้แต่ Jest ไม่ได้ → `libs/common/test/jest-esm-dependency-transform.js` · ใส่เป็นไฟล์ เพราะ `@nx/jest` สร้าง project graph จาก `['ts-jest', options]` ไม่ได้
- **smoke ใหม่:** `request-targets.smoke.mjs` (iam) — path ผิดรูปต้องไม่ผ่าน guard และไม่ตอบ 500 · ไฟล์ static ยังมี ETag/304/HEAD
- **ยอมรับไว้ (ไม่อยู่ในเส้นทางรับ request ของ API):**
    - `pm2` 7.0.3 (`ws`, `js-yaml`, `semver`, `basic-ftp`) — เป็นตัวคุม process บนเครื่องจริง ต้องอัปเดตพร้อม daemon แยกงาน
    - `@scalar/nestjs-api-reference` 1.0.15 (`nanoid`, `zod`) — ใช้เฉพาะหน้าเอกสาร และ pin รุ่นไว้
    - `typeorm` 0.3 (`glob`, `minimatch`) — แก้ได้เมื่อย้ายไป typeorm 1.x · pattern มาจากโค้ดเรา ไม่ได้มาจากผู้ใช้
    - `@opentelemetry/*` instrumentation (moderate) — ต้องยกทั้งชุด SDK
- **เครื่องมือ dev** (`nx`, `concurrently`, `ts-jest`) แยกไปทำใน `chore/dev-tooling-audit` (2026-12-27)

### 2026-12-26 · บรรทัดเอกสารทุกประเภทเรียงตามที่กรอก (#174, `fix/document-line-order`) — 🟡 **`pnpm verify` sales-bc · finance-bc · supplier-bc · inventory-bc ผ่านบน local ครบ 6 ขั้น · migration erp_sales · erp_finance · erp_supplier · erp_inventory (เพิ่มคอลัมน์ + backfill) รันบนฐานข้อมูลร่วมแล้ว 2026-12-26 · ไม่มีสิทธิ์ใหม่ · frontend ไม่ต้องแก้**

- **อาการ:** แก้ใบเสนอราคา ใบสั่งซื้อ หรือใบกำกับแล้วบรรทัดสลับ ทั้งบนจอและตอนพิมพ์ เพราะไม่มีคอลัมน์บอกลำดับ และการแก้เก็บแถวเดิมไว้
- **แก้:** `line_no` อยู่ที่ `DocumentLineItemEntity` ตัวเดียว ครบ 13 ตาราง · server ใส่เลขตามลำดับ `items` ที่ส่งมา · `BaseServiceOperations` เรียงให้ทุกทางที่อ่าน จึงไม่ต้องเรียงเองในแต่ละ service
- **แถวเก่า:** backfill ตามลำดับที่ถูกบันทึก · ใบที่เคยสลับบรรทัดมาก่อนกู้ลำดับเดิมไม่ได้
- **ช่วงที่โค้ดเก่ายังรันบนฐานเดียวกัน:** แถวที่โค้ดเก่าเขียนได้ `line_no = 0` และอ่านต่อท้ายใบตาม `id`
- **กับดัก:** service ที่อ่านบรรทัดด้วย `manager.find()` เองไม่ผ่าน base ต้องเรียก `sortDocumentLines()` · ตารางบรรทัดใหม่ต้องใส่ `line_no` ตอนเขียน ไม่อย่างนั้นได้ 0
- **กติกา:** `api-workflow-guide.html#document-line-order`

### 2026-12-26 · เอกสารสต็อกและใบสั่งซื้อลงวันที่ล่วงหน้าแล้วยืนยันไม่ได้ (#167, `fix/stock-purchase-future-dates`) — 🟡 **ไม่มี migration · ไม่มีสิทธิ์ใหม่**

- **อาการ:** สต็อกขยับทันทีที่ยืนยัน แต่เอกสารบอกวันที่ยังไม่ถึง และผ่านการล็อกงวดสต็อกได้เสมอ
- **แก้:** `assertNotFutureDated()` ใน `StockSettingsService.assertPeriodOpen()` ซึ่งเอกสารสต็อกทุกใบผ่าน (ใบรับ ใบส่งคืนผู้ขาย เอกสารสต็อก ใบปรับสต็อก ใบรับคืน) และใน `PurchaseOrdersService.approve()` → 400
- **ใบส่งของ:** ไม่เคยมีปัญหานี้ เพราะตอนยืนยันระบบลงวันที่เป็นเวลานั้นเสมอ (BE-14)
- **ไม่บล็อก:** ร่างที่ลงวันที่ล่วงหน้า, `expected_date`, `expiry_date` และการยกเลิกเอกสาร
- **รอผู้ใช้ยืนยัน:** spec ไม่ได้ระบุใบสั่งซื้อไว้ชัด เลือกบล็อกตอนอนุมัติเพราะหลังจากนั้นแก้วันที่ไม่ได้ · ใบเสนอราคาและใบสั่งขายยังรับวันที่ล่วงหน้า

### 2026-12-26 · smoke ไม่หยิบสินค้าหรือคลังที่ถูกลบแล้ว (#165, `fix/smoke-deleted-products`) — 🟡 **แก้เฉพาะ smoke ไม่แตะโค้ดระบบ · ไม่มี migration · ไม่มีสิทธิ์ใหม่**

- **อาการ:** `pnpm verify` แดงด้วย 404 ทั้งที่โค้ดถูก เพราะ smoke หยิบสินค้า/คลังจากใบรับหรือใบสั่งซื้อล่าสุด ซึ่งเป็นของชั่วคราวที่ smoke อีกชุดลบไปแล้ว
- **แก้:** หยิบผ่าน helper ที่กรองของที่ถูกลบ (`newestReceivedLine`, `newestOrderedLine`) · หยิบจาก `/products` เรียงเก่าสุดก่อน · ชุดที่พิมพ์เอกสารล่าสุดข้ามร่างที่อายุไม่ถึง 1 ชั่วโมง
- **กฎสำหรับ smoke ใหม่:** `.claude/rules/testing.md`
- **ยังค้าง:** smoke ของ finance-bc กรองสินค้าแล้ว แต่ยังไม่กรองคลังที่ถูกลบ และชุดพิมพ์ของ finance-bc ยังหยิบร่างใหม่ล่าสุดได้

### 2026-12-26 · ยกเลิกบิล/ใบรับคืน POS แล้ว finance ตอบช้า ไม่ค้าง `COMPLETED` อีก (#176, `fix/pos-undo-overlap` จาก main `8231e3bf`) — 🟡 **`pnpm verify` finance-bc ผ่านบน local ครบ 6 ขั้น · ไม่มี migration · ไม่มีสิทธิ์ใหม่**

- **อาการ:** finance-bc ใช้เวลาเกิน 15 วินาที เอกสารการเงินถูกยกเลิกแล้ว แต่ผู้ใช้ได้ 409 และบิล/ใบรับคืนค้าง `COMPLETED` จนกว่าจะกดยกเลิกซ้ำ (กดซ้ำครั้งเดียวจบถูกต้อง)
- **สาเหตุ:** RPC ที่ส่งซ้ำอ่านสถานะก่อนได้ล็อก แล้วยกเลิกเอกสารที่รอบแรกยกเลิกไปแล้ว
- **แก้:** `voidSale()` และ `cancelReturn()` ถือว่าทำแล้ว ถ้าถูกปฏิเสธแต่เอกสารเป็น `CANCELLED`/`VOID` · endpoint ที่ยกเลิกเอกสารโดยตรงยังตอบ 409
- **ยกเลิกด้วยเหตุผลอื่น:** ใบรับเงินหรือใบคืนเงินที่คนอื่นยกเลิกไปก่อนนับว่าทำแล้ว (เงินไม่ผูกกับบิลแล้ว เหตุผลเดิมยังอยู่) · **ยกเว้น**ใบกำกับที่ `VOID` เพราะถูกแทนด้วยใบเต็มรูป ตอบ 409 เพราะการขายยังอยู่บนใบใหม่
- **ไม่ได้แก้:** การเปลี่ยนเป็นใบกำกับเต็มรูปไม่มีปัญหานี้ ทดสอบสดแล้ว
- **smoke:** `pos-slow-finance-replay` เพิ่มการยกเลิกบิลและยกเลิกใบรับคืน

### 2026-12-26 · iam ไม่ตอบระหว่าง login/refresh ได้ 503 แทน session ที่ไม่มีสิทธิ์ (#166, `fix/auth-permissions-outage`) — 🟡 **`pnpm verify` auth · iam ผ่านบน local ครบ 6 ขั้น · ไม่มี migration · ไม่มีสิทธิ์ใหม่**

- **auth:** iam ติดต่อไม่ได้หรือตอบ 5xx ทั้งขั้นดึงผู้ใช้และดึงสิทธิ์ → 503 · ไม่ออก session ไม่ใช้ refresh token ใบเดิม ไม่นับเป็นรหัสผิด · คำตอบ 4xx ของ iam ส่งต่อตามเดิม · ถ้า iam ปิดอยู่ทั้งตัว 503 มาหลังรอราว 30 วินาที
- **ผู้ใช้ที่ไม่มี role จริง** ยัง login ได้ และได้ session ที่ไม่มีสิทธิ์ตามเดิม
- **หน้า admin:** refresh ได้ 5xx หรือไม่มีคำตอบ ไม่ล้าง session แล้ว · เฉพาะ 4xx ที่ถือว่า session หมดอายุ
- **frontend:** refresh ที่ได้ 5xx ไม่ล้าง cookie อยู่แล้ว (erp-frontend #153) · ถ้าเปิดหน้าใหม่ตอน access token หมดอายุ จะถูกพาไปหน้า login แต่ session เดิมใช้ต่อได้เมื่อ iam กลับมา · ข้อความ TH/EN ของ 5xx ในหน้า login อยู่ใน erp-frontend #157
- **บทเรียน:** อย่าใช้ค่าว่างเป็นค่าสำรองของ `sendWithContext` ถ้าค่าว่างเป็นคำตอบที่ถูกต้องได้

### 2026-12-26 · finance ตอบช้าแล้วใบรับคืน/การแก้บิล POS ไม่ถูกย้อนทิ้งอีก (#168, `fix/pos-finance-timeout-replay` จาก main `6cd911e5`) — 🟡 **`pnpm verify` finance-bc ผ่านบน local ครบ 6 ขั้น · sales-bc แดง 1 smoke ที่แก้แล้วบน main (`pos-credit-note-print-details`) · ไม่มี migration · ไม่มีสิทธิ์ใหม่**

- **อาการ:** finance-bc ใช้เวลาเกิน 15 วินาที ใบลดหนี้ออกและคืนเงินแล้ว แต่ใบรับคืนเป็น `FAILED` และสต็อกถูกย้อน · การแก้บิลเป็นแบบเดียวกัน
- **สาเหตุ:** sales-bc ส่ง RPC ซ้ำเองเมื่อหมดเวลา process ที่สองของ finance-bc จึงทำทับรอบแรก แล้วตอบ 409 ซึ่ง sales-bc อ่านว่า "finance ไม่ได้ทำอะไร"
- **แก้:** `recordReturn()` และ `reviseSale()` ดูซ้ำใต้ล็อกใบกำกับว่าทำไปแล้วหรือยัง ถ้าทำแล้วตอบผลเดิม · RPC timeout ไม่เปลี่ยน
- **กับดัก:** process เดียวไม่เห็นบัคนี้ เพราะ RMQ prefetch = 1 แต่ production รัน 2 process → smoke `pos-slow-finance-replay` เปิด finance-bc ตัวที่สองเอง
- **กติกาสำหรับ RPC ใหม่:** ถ้า sales-bc ชดเชยเมื่อได้ 4xx ปลายทางห้ามตอบ 4xx ให้คำขอซ้ำของงานที่สำเร็จแล้ว

### 2026-12-26 · บรรทัดบิล POS เรียงตามที่ขายทุกครั้งที่อ่าน (#172, `fix/pos-sale-line-order`) — 🟡 **ไม่มี migration · ไม่มีสิทธิ์ใหม่**

- **อาการ:** `GET /pos-sales` ที่ขอ `relations=items` คืนบรรทัดสลับได้เป็นบางครั้ง และทำให้ smoke BE-81 แดงบน branch ใดก็ได้
- **สาเหตุ:** query builder กลางโหลด relation ด้วย query แยก ซึ่ง TypeORM ทำ**หลัง** `@AfterLoad` การเรียงบน entity จึงไม่เห็นบรรทัด
- **แก้:** `PosSalesService.findOneOrQuery()` และ `findPaginated()` เรียงซ้ำหลังโหลดเสร็จ
- **กับดัก:** อย่าใช้ `@AfterLoad` กับ relation ที่มาจาก `?relations=`
- **ต่อยอดแล้ว:** บรรทัดของเอกสารอื่นใช้กติกาเดียวกันใน #174 (รายการข้างบน) และย้ายการเรียงไปไว้ที่ base service

### 2026-12-26 · การล็อก login ใช้กติกาเดียวกับทุก username (#164, `fix/auth-lockout-uniform`) — 🟡 **`pnpm verify` auth · iam ผ่านบน local ครบ 6 ขั้น · ไม่มี migration · ไม่มีสิทธิ์ใหม่**

- **กติกาเดิม ใช้ครบทุก username:** ผิด 5 ครั้งต่อแหล่ง หรือ 100 ครั้งรวมทุกแหล่ง ล็อก 30 นาที ไม่ว่ามีบัญชีหรือไม่ · นับจาก `login_histories.username` แทน `user_id`
- **ผู้ใช้ที่ถูกล็อกยังรู้ตัว:** คำตอบ 403 เดิมไม่เปลี่ยน frontend จึงไม่ต้องแก้ · เพดาน 30 ครั้งต่อแหล่ง (429) เหมือนเดิม
- **ผู้ดูแล:** `security_logs` ระบุ username ที่ถูกล็อก · `user_id` เป็น null เมื่อไม่มีบัญชี · แถวใน `blocked_users` ของ username แบบนี้ใช้ UUIDv8 ที่คำนวณจาก username จึงไม่ตรงกับผู้ใช้คนใด
- **บทเรียน:** ทำคำตอบแรกให้เหมือนกันยังไม่พอ ต้องเทียบทุกครั้งที่ลองจนเลยจุดล็อก

### 2026-12-26 · ความปลอดภัยของ login/refresh และถอด route ทดสอบ (#153 · #156 · #158, `fix/auth-iam-hardening`) — 🟢 **PR #163 merge แล้ว 2026-12-26 · `pnpm verify` auth · iam ผ่านบน local ครบ 6 ขั้น · ไม่มี migration · ไม่มีสิทธิ์ใหม่**

- **#153:** refresh token หนึ่งใบแลกได้ครั้งเดียวแม้คำขอมาพร้อมกัน — `AuthService` เพิกถอนใบเดิมด้วย UPDATE แบบมีเงื่อนไขในทรานแซกชันเดียวกับการออกใบใหม่ · ตรวจ iam และเซ็น token ก่อนเพิกถอน iam ล่มชั่วคราวจึงไม่ทำให้ผู้ใช้หลุด
- **หน้า admin:** แท็บที่ refresh ไม่ทันใช้ session ที่อีกแท็บเพิ่งได้ ไม่เด้งออก · frontend ต้องทำแบบเดียวกัน
- **#156:** ถอด route ทดสอบ graceful shutdown ออกจาก iam · path เดิมตกไปที่ `GET /users/:id` จึงตอบ 401 (ไม่มี token) หรือ 400 (มี token) ไม่ใช่ 404
- **#158:** login ที่ไม่ผ่านตอบเหมือนกันและใช้ขั้นตอนเท่ากัน ไม่ว่ามี username หรือไม่ · "บัญชีถูกปิดใช้งาน" ตอบหลังรหัสผ่านถูกเท่านั้น
- **บทเรียน:** hash เทียบอย่างเดียวไม่พอ query ที่ต่างกันก็วัดเวลาได้ ต้องเดินขั้นตอนเดียวกันทั้งเส้น

### 2026-12-26 · การชำระของบิล POS ตอนพิมพ์ใบเสร็จอ่านจาก primary (#33, `fix/pos-payments-read-primary`) — 🟡 **เปิด PR แล้ว ยังไม่ merge · `pnpm verify` sales-bc ผ่านบน local ครบ 6 ขั้น · ไม่มี migration · ไม่มีสิทธิ์ใหม่ · ไม่ต้องแก้ pgpool**

- **อาการ:** พิมพ์ใบกำกับทันทีหลังขายหรือหลัง convert แล้ว sales-bc อาจตอบว่า "ไม่มีบิล" เพราะอ่านจาก standby ที่ยังตามไม่ทัน
- **แก้:** `PosSalesService.findPaymentsByReceipt()` ใส่ `.comment(PRIMARY_READ_COMMENT)` บน query ที่หาบิล
- **หลักฐาน:** รัน SQL ที่ method นี้สร้างจริงผ่าน pgpool 4.3.7 ของ dev เปิด session ใหม่ทุกครั้ง · มี comment ไป primary 40/40 · ไม่มี comment ตก standby 26/40 · ครอบด้วย `BEGIN` อย่างเดียวยังตก standby 27/40
- **กับดัก:** pgpool ไม่ได้อ่านคำว่า `NO LOAD BALANCE` แต่ไม่กระจาย SELECT ที่ขึ้นต้นด้วย comment ใดๆ **ตราบใดที่ `allow_sql_comments = off`** (ค่า default และค่าที่ dev ใช้อยู่) · เปิดเป็น `on` เมื่อไร การอ่านจาก primary ทุกจุดเลิกทำงานเงียบๆ
- **คงการถามซ้ำของ finance-bc ไว้:** กันกรณีค่า pgpool เปลี่ยน และยังไม่มีหลักฐานว่าไม่ถูกใช้
- **ยังไม่ได้ตรวจ:** log `POS_PAYMENTS_LOOKUP_RECOVERED` / `POS_PAYMENTS_LOOKUP_NO_BILL` บน production ซึ่ง #33 ขอให้ดูก่อน และค่า `allow_sql_comments` ของ production

### 2026-12-26 · ค่าที่ฐานข้อมูลเก็บไม่ได้ตอบ 400 แทน 500 (#154, `fix/bad-input-400`) — 🟢 **PR #162 merge แล้ว 2026-12-26 · `pnpm verify` inventory-bc · finance-bc · sales-bc ผ่านบน local ครบ 6 ขั้น · ไม่มี migration · ไม่มีสิทธิ์ใหม่**

- **อาการ:** ข้อความที่มีอักขระ NUL และตัวเลขเกิน `numeric(18,4)` ไปถึง Postgres แล้วตอบ 500 พร้อมชื่อตาราง
- **แก้:** `RejectNulBytePipe` (body, `@Query()`, param), `@ValidatedQuery` และ `validateDto()` ปฏิเสธ NUL · ตัวแปลง error กลางแปลง `22021`/`22003` เป็น 400 ทั้ง HTTP และ RPC (`22003` ยัง log เป็น error)
- **เพดานตัวเลข:** `qty`/`unit_price` ของบรรทัด POS และใบเสร็จไม่เกิน `NUMERIC_18_4_MAX` เพราะ POS ตัดสต็อกก่อน finance บันทึกราคา
- **กับดัก:** global pipe ไม่เห็น query ดิบของ `@ValidatedQuery` และ body ที่ route อ่านเอง จึงต้องตรวจในตัวของมันเอง
- **ยังค้าง:** SQLSTATE อื่นที่ไม่ได้แปลงไว้ ยังตอบ 500 พร้อมชื่อตาราง

### 2026-12-26 · เอกสารตามกฎหมายลงวันที่ล่วงหน้าแล้วออกเลขไม่ได้ (#157, `fix/finance-future-dates`) — 🟢 **PR #161 merge และ deploy แล้ว 2026-12-26 · `pnpm verify` finance-bc · sales-bc ผ่านบน local ครบ 6 ขั้น · ไม่มี migration · ไม่มีสิทธิ์ใหม่**

- **อาการ:** ใบกำกับ ใบตั้งหนี้ หรือใบรับ/จ่ายเงินที่ลงวันที่ปีหน้า ออกเลขของปีหน้าและลงบัญชีในงวดที่ยังไม่ถึง
- **แก้:** `assertNotFutureDated()` (`document-date.util.ts`) เทียบ**วันตามปฏิทินไทย** ตอน issue/submit ก่อนดึงเลข · POS ตรวจก่อนตัดหรือคืนสต็อก · ปิดงวด `upto` เกินวันนี้ไม่ได้
- **ไม่บล็อก:** ร่างที่ลงวันที่ล่วงหน้า และวันครบกำหนด · เช็คลงวันที่ล่วงหน้าเก็บเป็นร่างจนถึงวันนั้น
- **ผลข้างเคียงที่ต้องบอกฝ่ายบัญชี:** ปิดงวดก่อนวันสุดท้ายของงวดไม่ได้แล้ว
- **ต่อจากนี้:** เอกสารสต็อกและใบสั่งซื้อทำใน #167

### 2026-12-26 · ส่งใบรับคืน POS ซ้ำพร้อมกันไม่ขึ้นว่า "คืนไม่ได้" อีก (#152, `fix/pos-return-replay` จาก main `b27356b6`) — 🟢 **PR #160 merge และ deploy แล้ว 2026-12-26 · `pnpm verify` supplier-bc · sales-bc ผ่านบน local ครบ 6 ขั้น · ไม่มี migration · ไม่มีสิทธิ์ใหม่**

- **อาการ:** ส่ง `POST /pos-returns` ด้วย `Idempotency-Key` เดิมพร้อมกัน ใบแรกสำเร็จ แต่ใบที่เหลือได้ 400 `POS_RETURN_QTY_EXCEEDS_SOLD` หรือ 409 `23505`
- **สาเหตุ:** ตรวจจำนวนคงเหลือก่อนดู key และใบที่ `PROCESSING` ถูกทำต่อทั้งที่คำขอแรกยังทำอยู่
- **แก้:** ระหว่างทำ จอง key ไว้ใน Redis (`IdempotencyStoreService.runExclusive`) คำขอซ้ำได้ `409001` · ดู key ซ้ำใต้ล็อกบิลก่อนตรวจจำนวน · การแก้บิล POS (`/pos-sales/{id}/revisions`) มีช่องเดียวกัน แก้แบบเดียวกัน
- **ไม่ใช้ `@Idempotent()`** เพราะตัวนั้นเก็บ key ไว้ 24 ชม. หลัง 5xx ซึ่งเป็นตอนที่ใบรับคืนต้องทำต่อได้
- **เซิร์ฟเวอร์ดับกลางทาง:** key ว่างเองใน 2 นาที (แก้บิล 4 นาที) แล้วส่ง key เดิมเพื่อทำต่อได้ ทดสอบสดแล้วกับใบรับคืน
- **frontend:** เจอ `409001` ให้รอแล้วส่ง key เดิม ห้ามสร้าง key ใหม่
- **ที่เคยค้าง:** สองรอบชนกันเมื่อ finance-bc ตอบช้าเกิน 15 วินาที แก้แล้วใน #168

### 2026-12-25 · ยืนยันเอกสารการเงินพร้อมกัน ไม่ตัดยอดเกิน ไม่ตั้งหนี้ซ้ำ ไม่ตอบ 500 (#149 #150 #151, `fix/finance-concurrency` จาก main `b27356b6`) — 🟢 **PR #159 merge และ deploy แล้ว 2026-12-26 · `pnpm verify` finance-bc ผ่านบน local ครบ 6 ขั้น · ไม่มี migration · ไม่มีสิทธิ์ใหม่**

- **ต้นเหตุ:** submit ใบจ่าย/รับเงินล็อกแค่แถวของตัวเอง ไม่ล็อกใบที่ตัดยอด · ใบตั้งหนี้รวมยอดที่ตั้งไปแล้วโดยไม่มี lock ร่วมกัน · `issue()` ของใบกำกับมีช่องเดียวกันที่บรรทัดใบส่งของ
- **แก้:** ลำดับ lock เดียวทั้ง finance-bc (ใบกำกับ/ใบตั้งหนี้ → ใบรับ/จ่ายเงิน → บรรทัดรับ/ส่งของ → เดือน VAT → ตัวนับเลข) อยู่ที่ `settlement-locks.util.ts` — โค้ดใหม่ที่ล็อกเอกสารการเงินต้องทำตามลำดับนี้
- **#151 มีสองชั้น:** (1) query ใน transaction ที่ไม่ใช้ `manager` เปิด connection ที่สอง (2) ถึงแก้ข้อแรกแล้ว ตัวที่รอตัวนับเลขก็ยังถือ connection จนเต็ม pool → `inPostingTransaction()` ให้ต่อคิว**ก่อน**ขอ connection (พร้อมกันได้ 3 ต่อ process) ไม่ได้เพิ่ม pool · ห้ามเรียกซ้อนกัน ให้ส่ง `manager` ต่อ
- **พิสูจน์:** smoke `concurrent-settlement` — โค้ดเก่าตัดยอดเกิน 3 เท่าและได้ 500 · โค้ดใหม่ผ่านใบเดียว และออกใบกำกับ/ยืนยันรับเงิน 15 ใบพร้อมกันผ่านครบ
- **ยังค้าง:** RPC ข้าม BC ที่เรียกระหว่าง transaction เปิดอยู่ (AP submit, receipt issue) ถือคิวไว้ด้วยเมื่อปลายทางช้า · pool เต็มยังตอบ 500 ในทุก BC
- **smoke 8 ชุด** ที่หยิบสินค้าจากใบเสนอราคาล่าสุด ใช้ `_quotation-line-fixture.mjs` แล้ว (ข้ามสินค้าที่ลบ)

### 2026-12-25 · event ที่ทำไม่สำเร็จได้ลองใหม่ แทนที่จะหายเงียบ (`feat/event-retry` จาก main `e214c8d6`) — 🟡 **push `main` 2026-12-25 · `pnpm verify` report-bc · finance-bc ผ่านบน local ครบ 6 ขั้น · ไม่มี migration · ไม่มีสิทธิ์ใหม่**

- **ช่องโหว่:** finance-bc/report-bc รับ event แล้ว handler throw → ถูก ack ทิ้ง ขณะที่ outbox ผู้ส่งนับว่าส่งแล้ว · นับใน DB ที่ dev ใช้ (outbox เก็บ 7 วัน): 1,098 event ถูกประมวลผลครบ **ไม่พบว่าหายจริง** · `inventory.warehouse.updated` 20 ตัวตรวจไม่ได้ เพราะไม่ claim `processed_events`
- **แก้:** `RmqAckInterceptor` + `event-retry.util.ts` — ลองใหม่หลัง 30 วินาที, 2 นาที, 10 นาที, 1 ชั่วโมง แล้วไป `erp.dlq` · ดูและส่งกลับด้วย `scripts/rmq-dead-letters.mjs` · รายละเอียดอยู่ที่ `rabbitmq-reliability-guide.html#event-retry`
- **กับดัก:** สอง handler ของ event เดียวกันในแอปเดียวใช้ข้อความ RMQ ตัวเดียวกัน ต้องส่งสำเนาและ ack ครั้งเดียว · อย่าคัดลอก header `x-death` ไปกับสำเนา broker จะเห็นเป็นวงวนแล้วทิ้งข้อความ
- **smoke finance-bc 9 ชุด** หยิบสินค้าจากใบรับสินค้าล่าสุด แดงเมื่อสินค้านั้นถูกลบ — ตอนนี้ข้ามสินค้าที่ลบแล้ว · ชุดของ inventory-bc/supplier-bc ที่หยิบแบบเดียวกันยังไม่ได้แก้
- **ยังไม่มี:** alert เมื่อ `erp.dlq` มีของค้าง (มีแค่ error log) · `TRANSPORT=tcp` ไม่มี retry

### 2026-12-25 · ส่งคำขอซ้ำไม่ได้เอกสารใบที่สอง: `@Idempotent()` กลาง + key ของการพิมพ์ (`feat/idempotent-requests` จาก main `6e72fca7`) — 🟡 **push `main` 2026-12-25 · `pnpm verify` supplier-bc · finance-bc · report-bc · sales-bc · inventory-bc ผ่านบน local ครบ 6 ขั้น (แก้ smoke เดิม 6 ชุดที่แดงเพราะข้อมูลที่หยิบมา ไม่ใช่โค้ดรอบนี้) · ไม่มี migration · ไม่มีสิทธิ์ใหม่**

- **`@Idempotent()`** (`libs/common`) รับ header `Idempotency-Key` แบบไม่บังคับ เปิดใช้แล้วที่ `POST /purchase-orders` และ
  `POST /payment-entries` · กติกา: `srs-p3.html#p3-idempotent-requests` · วิธีใช้: `.claude/rules/api-contract.md`
- interceptor ต้องลงทะเบียน**ก่อนตัวอื่น**ใน `registerGlobalMiddleware` จึงจะเก็บ response ที่ห่อ envelope แล้ว
- การพิมพ์: ส่งซ้ำหลัง timeout ไม่ได้สำเนาซ้ำ, key ผูกกับเอกสาร, เลขรันไม่วนกลับ — `HANDOFF-Document-Print-Pipeline.md` §6.6
- **frontend** (erp-frontend PR #148 — merge + deploy แล้ว 2026-12-25): หน้าขาย POS และหน้าสั่งซื้อส่ง key แล้ว · หน้าจอยังไม่มีหน้าที่เรียก `payment-entries`
- **ยังค้าง:** บังคับ header, เปิดใช้กับ endpoint อื่น, แยกคิวพิมพ์, event ที่ล้มแล้วหาย (§6.6) · smoke อย่างน้อย 3 ชุด
  (BE-43 สองชุด, submit guard) ลบสินค้าชั่วคราวแต่ทิ้งใบเสนอราคา APPROVED ไว้ ชุดอื่นที่หยิบใบล่าสุดจึงแดงได้

### 2026-12-26 · ประเภทภาษียกเว้นอ้างมาตราถูกข้อ และเพิ่มยา/เคมีภัณฑ์พืชสัตว์ (BE-75, `fix/be-75-tax-category-legal-reference` จาก main `4318e4d9`) — ✅ **merge + deploy แล้ว 2026-12-26 22:58 (erp-api #183 · plan-erp #107 · `b119e29e`) · ทดสอบซ้ำบนจอผ่าน 2026-12-27 · data migration erp_inventory `FixExemptTaxCategoryLegalReferences`**

ที่มา: hand-off `pos-2026-11/BE-75` (พบใน MAN-03)

- ปุ๋ยและอาหารสัตว์: `81(1)(จ)` → `81(1)(ค), (ง)` · แถวที่คนแก้ข้อความเองแล้วไม่ถูกทับ
- เพิ่ม "ยกเว้นภาษี — ยาและเคมีภัณฑ์สำหรับพืชหรือสัตว์" `81(1)(จ)` (migration + seed)
- ไม่เปลี่ยนประเภทภาษีของสินค้าตัวไหน: ตัวไหนยกเว้นให้ร้านกับนักบัญชีตัดสิน และยังไม่มีเครื่องมือตั้งทีละหลายตัว

### 2026-12-25 · เลขผู้เสียภาษีผิดรูปแบบของผู้ขายและลูกค้าถูกปฏิเสธที่ API (BE-74, `fix/be-74-party-tax-id` จาก main `e0d4f5fd`) — ✅ **merge + deploy แล้ว 2026-12-25 12:10 (erp-api #148 · plan-erp #106 · `8c1baca2`) · ทดสอบซ้ำผ่าน 2026-12-27 (ยิง API · ไม่ได้ลองแก้ไขรายเดิม) · ไม่มี migration · ไม่มีสิทธิ์ใหม่**

ที่มา: hand-off `pos-2026-11/BE-74` (พบใน MAN-02) · คู่กับ FE-82

- ปัญหา: DTO ตรวจแค่ความยาวไม่เกิน 20 จึงบันทึกเลขไทย 12 หลักได้
- แก้: `assertValidPartyTaxId()` (libs/common) ที่ `SuppliersService` และ `CustomersService` ใช้ร่วมกัน · ตรวจเมื่อประเทศว่างหรือ TH · เลขว่างผ่าน
- แถวเก่าที่เลขผิด: ส่งเลขเดิมกลับมาได้ จึงแก้ช่องอื่นผ่าน API ได้ · **แต่ฟอร์มบนจอ (FE-82 และฟอร์มลูกค้า) ตรวจทั้งฟอร์ม จึงยังบังคับให้แก้เลขก่อนบันทึก**
- กติกา: `srs-p2.html#be74-party-tax-id`
- smoke: `supplier-tax-id`, `customer-tax-id` · เส้นทางแถวเก่าทดสอบด้วย unit เท่านั้น (smoke เขียน DB ตรงไม่ได้)
- กับดัก: เลขตัวอย่าง `0105558000001` check digit ผิด ใช้ `0105558000006` · smoke สองตัวที่ยืมข้อมูลจากชุดอื่น (`supplier-name-en-nullable`, `stock-ledger-document-numbers`) แดงเพราะข้อมูลค้าง แก้ให้กรองแล้ว

### 2026-12-25 · ใบรับสินค้ารับเกินใบสั่งซื้อไม่ได้อีก แม้ยืนยันพร้อมกันหรือแยกบรรทัด (BE-95, `fix/be-95-over-receipt-guard` จาก main `fa39bacd`) — ✅ **merge + deploy 2026-12-25 11:00 (erp-api #147 `e0d4f5fd` · plan-erp #105) · `pnpm verify` inventory-bc · sales-bc ผ่านบน local ครบ 6 ขั้น (2026-12-25) · ไม่มี migration · ไม่มีสิทธิ์ใหม่ · ไม่ต้องอัปโหลดแม่แบบ · frontend ไม่ต้องแก้ (409 ข้อความเดิม) · ใบเก่าที่รับเกินไปแล้วไม่แก้**

ที่มา: hand-off `pos-2026-11/BE-95` (พบใน BE-93)

- ปัญหา: ด่านรับเกินเทียบกับ `received_qty` ของ supplier-bc ซึ่งอัปเดตหลัง commit ใบรับคนละใบของ PO เดียวกันจึงผ่านทั้งคู่ถ้ายืนยันพร้อมกัน หรือใบแรกส่งยอดไม่สำเร็จ · บรรทัดซ้ำของ `po_item_id` เดียวกันถูกตรวจทีละบรรทัด
- แก้ใน `GoodsReceiptsService.assertWithinOverReceiptBound()` ด่านเดียวที่ `submit()` และ `createAndSubmit()` ใช้ร่วมกัน: ล็อกต่อ `po_id` → รวมใบรับ `SUBMITTED` ของ inventory-bc → ใช้ค่าที่มากกว่าเทียบกับ `received_qty` → รวม `qty` ต่อ `po_item_id` ก่อนเทียบเพดาน
- ต้องอ่านผลรวม**หลัง**ได้ล็อก และเป็นคนละ statement: ใน READ COMMITTED statement ถัดไปจึงเห็นใบที่เพิ่ง commit
- ไม่มี RPC เพิ่มใน transaction
- ยกเลิกใบรับแล้วส่งยอดกลับไม่สำเร็จ: `received_qty` ค้างสูง ใบใหม่ได้ 409 จนกว่าจะเรียก `POST /goods-receipts/:id/sync-purchase-order` ของใบที่ยกเลิก (เลือกกันเกินไว้ก่อน)
- กติกา: `srs-p3.html#be95-over-receipt-bound`
- smoke: ต่อใน `goods-receipt-create-and-submit` (แยกล็อตเกิน/ไม่เกิน · 3 ใบพร้อมกันทั้งแบบคำขอเดียวและแบบยืนยันใบร่าง) · `delivery-note-submit-guard` (sales-bc) สร้างสินค้าเอง ไม่ยืมจากใบเสนอราคาล่าสุดแล้ว

### 2026-12-24 · ใบลดหนี้ POS แบบ A4 พิมพ์ต้นฉบับ + สำเนา เลือกชุดได้ (BE-94, `feat/be-94-credit-note-original-and-copy` จาก main `6da6b5fb`) — ✅ **merge + deploy 2026-12-24 17:00 (erp-api #146 `18ae27bd` · plan-erp #104) · อัปโหลดแม่แบบแล้ว 2026-12-25 11:14 (BE-96) · ยังไม่ได้พิมพ์ตรวจบนจอ · `pnpm verify` sales-bc · report-bc ผ่านบน local ครบ 6 ขั้น (2026-12-24 · smoke 52 + 39 ชุด) · เปิด PDF ดูแล้ว (โลโก้กว้าง ชื่อร้านยาว ฟอนต์ 11/16/32px) · ไม่มี migration · ไม่มีสิทธิ์ใหม่ · frontend: ใบ FE-115**

ที่มา: hand-off `pos-2026-11/BE-94` (ผู้ใช้สั่ง 2026-12-24) · ต่อจาก BE-22, BE-83

- แก้: `copies` ใน `PrintPosReturnDTO` · `resolvePosCreditNotePrintCopies()` ตัวเดียวใช้ทั้ง `print()` และ `printExchangeCreditNote()` · ตรวจ 400 ก่อนเรียก report-bc
- สลิป และใบรับคืนของบิลใบเสร็จรับเงินธรรมดา: พิมพ์ชุดเดียวเหมือนเดิม ส่ง `copies` = 400
- แม่แบบใช้ร่วมกับ `receipt_credit_note` / `receipt_debit_note` ของ finance-bc ซึ่งไม่ส่ง `copies`: ป้ายว่างและซ่อน (smoke อ่านข้อความใน PDF)
- พรีวิวค่าตั้งใบพิมพ์: เพิ่ม `pos_credit_note` ใน `PRINT_SAMPLE_COPY_LABELLED_CODES` ไม่งั้นพรีวิวไม่มีป้ายทั้งที่ใบจริงมี (ใบงานไม่ได้เขียนไว้)
- ระยะรอบป้ายคูณ `--print-font-scale`: ค่าคงที่แบบ `delivery-note.html` ทำให้วรรณยุกต์ของชื่อเอกสารแตะขอบป้ายที่ฟอนต์ 32px
- `pageTexts()` อ่านวรรณยุกต์ที่ยกขึ้นไม่ได้ ("ต้นฉบับ" → "ตนฉบับ") และแยกสระอำ: เทียบข้อความไทยใน PDF ต้องตัดวรรณยุกต์ก่อน
- แถวแม่แบบเก่าได้ 2 ชุดแต่ไม่มีป้าย: smoke แดงพร้อมบอกให้อัปโหลด
- กติกา: `srs-p5.html#be94-credit-note-original-and-copy` · payload: `api-workflow-guide.html#print-original-and-copy`
- smoke: ต่อใน `pos-credit-note-print-details` · `pos-exchange-credit-note` (sales-bc) · `pos-plain-receipt-print` · `print-original-and-copy-scope` (report-bc) ใช้ตัวช่วยร่วม `original-and-copy-print-check.mjs`

### 2026-12-24 · สร้างและยืนยันใบรับสินค้าในครั้งเดียว ไม่เหลือใบร่างค้าง (BE-93, `feat/be-93-goods-receipt-create-and-submit` จาก main `e4690961`) — ✅ **merge + deploy แล้ว 2026-12-24 15:42 (erp-api #145 `6da6b5fb` · plan-erp #103) · `pnpm verify` inventory-bc ผ่านบน local ครบ 6 ขั้น · sales-bc · iam ผ่านครบเมื่อรัน smoke ซ้ำ (2026-12-24 · รอบแรกแดงอย่างละ 1 ชุดจากข้อมูลที่ smoke อื่นทิ้งไว้และ `*_PUBLIC_URL` ที่ worktree ไม่ได้ตั้ง) · migration erp_inventory `AddGoodsReceiptIdempotencyKeys` (ตารางใหม่) · ไม่มีสิทธิ์ใหม่ ไม่มี grant migration · ไม่ต้องอัปโหลดแม่แบบ · frontend: ใบ FE-113 · ใบร่างเก่าที่ค้างไม่ลบ**

ที่มา: hand-off `pos-2026-11/BE-93` (จาก BE-76) · ผู้ใช้เลือกแบบ ก

- ปัญหา: หน้าจอยิงสร้างแล้วยืนยันสองครั้ง ครั้งที่สองล้ม (เช่น รับเกิน) เหลือใบร่าง กดใหม่ได้ร่างเพิ่ม
- แก้: `POST /goods-receipts/submissions` · แยก `create()`/`submit()` เป็น `prepareReceipt` · `insertDraft` · `assertSubmittable` · `postDraft` แล้วให้ทั้งสามทางเรียกชุดเดียวกัน ไม่มีด่านซ้ำ
- PO อ่านครั้งเดียวก่อนเปิด transaction · ส่งยอดไป supplier-bc หลัง commit เหมือนเดิม
- เลข GRN ไม่กระโดดเมื่อล้ม: ตัวนับอยู่ใน transaction เดียวกัน (smoke เทียบตัวนับก่อน/หลัง 409)
- `Idempotency-Key` บังคับ · เก็บ key ใน transaction เดียวกับใบรับ ต่างจาก POS ที่ต้องจองล่วงหน้าเพราะข้าม BC ก่อน commit จึงไม่มี 409001 และไม่ต้องคืน key · คำขอซ้ำที่มาช้าจน PO ปิดแล้วจะล้มที่ด่าน PO จึงค้น key อีกครั้งหลังล้ม
- `libs/common`: `@AlsoRequirePermission()` ใหม่ ให้ `PermissionGuard` ตรวจหลายสิทธิ์ (ต้องผ่านทุกตัว) · `permissions:sync` ไม่สแกน decorator นี้ จึงใส่ได้เฉพาะสิทธิ์ที่มี endpoint ประกาศไว้แล้ว · ย้าย `IdempotencyKey` และ `hashRequest` (เดิม `hashPosRequest`) จาก sales-bc มาใช้ร่วม ค่า hash เท่าเดิม
- ข้อจำกัดเดิมที่ยังอยู่ (มีใน `submit()` ก่อนแล้ว ไม่ได้แก้): `received_qty` อัปเดตหลัง commit ใบรับคนละใบ (คนละ key) ของ PO เดียวกันที่ยืนยันพร้อมกันพอดีจึงผ่านด่านรับเกินได้ทั้งคู่ · บรรทัดซ้ำของ `po_item_id` เดียวกันในใบเดียวถูกตรวจทีละบรรทัด ไม่รวมยอด
- กติกา: `srs-p3.html#be93-create-and-submit` · payload: `api-workflow-guide.html#be93-create-and-submit`
- smoke ใหม่: `inventory-bc/test/smoke/goods-receipt-create-and-submit.smoke.mjs`

### 2026-12-24 · ยกเลิกใบส่งคืนไม่ได้ถ้าของนั้นลดหนี้ไปแล้ว (BE-92, `fix/be-92-cancel-return-after-credit-note` จาก main `fd540d26`) — ✅ **merge + deploy แล้ว 2026-12-24 14:51 (erp-api #144 `e4690961` · plan-erp #102) · `pnpm verify` inventory-bc · finance-bc ผ่านบน local ครบ 6 ขั้น (2026-12-24 · smoke finance-bc รอบแรกแดง 2 ชุดเพราะข้อมูลที่ smoke อื่นทิ้งไว้ รันซ้ำผ่าน) · ไม่มี migration · ไม่มีสิทธิ์ใหม่ · ไม่ต้องอัปโหลดแม่แบบ · frontend: ข้อความ 409 และ `meta.warnings` → ใบ FE-112 · ข้อมูลเก่ายังไม่แก้**

ที่มา: hand-off `pos-2026-11/BE-92` (พบใน BE-91)

- ต้นเหตุ: `PurchaseReturnsService.cancel()` ไม่ถาม finance-bc → คืน 2 ลดหนี้ 2 แล้วยกเลิกใบส่งคืนได้ ของกลับเข้าสต็อกแต่หนี้และภาษีซื้อยังลดอยู่
- แก้: RPC ใหม่ `financeBc.apInvoice.getCreditedByGrnItems` (ใช้ `sumSubmittedQty()` ตัวเดิม) · ยกเลิกได้เมื่อใบส่งคืนอื่นยังรองรับยอดลดหนี้ของทุก `grn_item_id` · ไม่พอ 409 `PURCHASE_RETURN_ALREADY_CREDITED` · finance-bc ไม่ตอบ 503
- ยกเลิกใบส่งคืนสองใบพร้อมกัน: รวมยอดใบอื่น**หลัง**ล็อกล็อตครบทุกบรรทัด ใบที่สองจึงเห็นว่าใบแรกยกเลิกแล้ว
- ชนกับการยืนยันใบลดหนี้ (ผู้ใช้เลือก "ตรวจซ้ำแล้วเตือน" 2026-12-24): สองฐานล็อกข้ามกันไม่ได้ · RPC ถือ advisory lock ชุดเดียวกับใบลดหนี้จึงรอใบที่กำลัง submit · ถามซ้ำหลัง commit แล้วเตือนใน `meta.warnings` — เป็นการตรวจพบ ไม่ใช่การกัน
- ผลรวมที่ใช้เป็นด่านอ่านจาก primary (`PRIMARY_READ_COMMENT`) ทั้งสองฝั่ง ไม่งั้น standby ที่ตามไม่ทันจะไม่เห็นใบที่เพิ่งยืนยัน
- แถม: ด่าน `billed − credited` ของใบลดหนี้ปัดด้วย `roundQty` (0.3 − 0.1 แล้วลด 0.2 ได้)
- deploy: inventory-bc ใหม่คุยกับ finance-bc เก่าได้ 503 ตอนยกเลิกใบส่งคืนชั่วคราว ไม่มีอะไรเปลี่ยน ลองใหม่ได้
- กติกา: `srs-p5.html#be92-cancel-credited-return` · payload: `api-workflow-guide.html#be92-cancel-return`
- smoke ใหม่: `inventory-bc/test/smoke/purchase-return-cancel-credited.smoke.mjs`

### 2026-12-24 · ส่งคืนผู้ขายแล้วใบสั่งซื้อยังปิดอยู่ ค้างรับไม่เพิ่ม (BE-76, `fix/be-76-po-stays-closed-after-return` จาก main `8fb6680b`) — 🟡 **merge + deploy แล้ว 2026-12-24 11:32 (erp-api #142 · plan-erp #101 · `fd540d26`) · ทดสอบซ้ำ 2026-12-27 ผ่านส่วนรายงาน ยังไม่ได้ลองคืนของด้วยใบใหม่ · ใบเก่า 2 ใบแก้สถานะแล้ว 2026-12-27 ผ่าน `sync-purchase-order` · migration comment `purchase_order_items` (erp_supplier) · ไม่มีสิทธิ์ใหม่ · ไม่ต้องแก้โค้ด frontend**

ที่มา: hand-off `pos-2026-11/BE-76` (พบใน MAN-04 / MAN-13)

- ต้นเหตุ: สถานะและค้างรับใช้ยอดสุทธิ `received_qty − returned_qty` แต่ด่านรับเกินของใบรับใช้ยอดรวม `received_qty` → คืน 2 จาก 100 ใบกลับเป็น PARTIAL แต่รับของแทนไม่ได้ ค้างในแท็บรอรับและรายงานตลอดไป
- ผู้ใช้ตัดสิน (2026-12-22) แบบ (ข): คืนแล้วใบยังปิด ของแทนเปิดใบสั่งซื้อใหม่
- แก้: ค้างรับ = `stock_qty − received_qty` ทั้ง `applyDerivedReceiptStatus()` และ `OUTSTANDING_QTY` ของรายงานจัดซื้อ · `received_qty` ใน `/purchase-reports/outstanding` เป็นยอดรวมด้วย (สั่ง − รับ = ค้างรับ)
- ไม่เปลี่ยน: ด่านรับเกิน · จำนวน/มูลค่าที่ส่งคืน · สต็อก · ใบลดหนี้ · `cancel()` และขั้นต่ำของการแก้ใบ (BE-18b) ยังวัดยอดสุทธิ
- ผลตามมา: ใบที่รับครบแล้วคืน**ทั้งหมด**เป็น RECEIVED จึงยกเลิกไม่ได้แล้ว (เดิมกลับเป็น SENT ยกเลิกได้)
- กติกา: `srs-p4.html#be76-return-keeps-closed` · รายงาน: `srs-p6.html` RULE รายงานจัดซื้อ
- smoke ใหม่: `supplier-bc/test/smoke/purchase-return-keeps-order-closed.smoke.mjs`
- ใบเก่าที่ค้าง PARTIAL/SENT: รายงานถูกทันทีหลัง deploy (คำนวณสด) แต่สถานะในแท็บรอรับไม่เปลี่ยนเองจนกว่าจะมีการรับ/คืนครั้งถัดไป
- ยังไม่ทำ: สร้างและยืนยันใบรับในครั้งเดียว (จดในใบ BE-76)

### 2026-12-24 · ใบลดหนี้ผู้ขายลดรวมได้ไม่เกินจำนวนที่คืนจริง (BE-91, `fix/be-91-credit-note-exceeds-returned` จาก main `a664d455`) — 🟡 **`pnpm verify` finance-bc ผ่านบน local ครบ 6 ขั้น (2026-12-24) · ไม่มี migration · ไม่มีสิทธิ์ใหม่ · ไม่ต้องอัปโหลดแม่แบบ · ไม่ต้องแก้โค้ด frontend**

ที่มา: hand-off `pos-2026-11/BE-91` (พบใน FE-104)

- ต้นเหตุ: `assertCreditNoteBounds()` เทียบจำนวนกับของที่คืนโดยไม่หักใบลดหนี้เดิม → คืน 2 ลดหนี้ 2 ซ้ำได้จนเกือบครบใบตั้งหนี้ หนี้และภาษีซื้อลดเกินจริง
- แก้: หักใบลดหนี้ SUBMITTED ทุกใบบน `grn_item_id` เดียวกัน (`sumSubmittedQty()` ใช้ร่วมกับ `sumAlreadyInvoiced()`) · ยอดเงินยังคุมต่อใบตั้งหนี้ด้วย `sumBilledAndCredited()` เหมือนเดิม
- submit พร้อมกัน: ล็อกแถวใบตั้งหนี้กันได้เฉพาะใบลดหนี้ของใบเดียวกัน จึงเพิ่ม `pg_advisory_xact_lock` ต่อ `grn_item_id` (`CREDIT_NOTE_GRN_ITEM_LOCK_NAMESPACE`) ก่อนอ่านยอด เรียงคีย์กัน deadlock
- กติกา: `srs-p5.html#p5-ap-credit-note-bounds` · payload: `api-workflow-guide.html` A5
- smoke ใหม่: `finance-bc/test/smoke/ap-invoice-credit-note-returned-once.smoke.mjs`
- หลัง deploy: ค้นแบบอ่านอย่างเดียวว่ามี `grn_item_id` ที่ลดหนี้รวมเกินจำนวนคืนแล้วไหม
- ยังไม่แก้ (นอกขอบเขต · จดในใบ BE-91): ยกเลิกใบส่งคืนได้แม้ของนั้นลดหนี้ไปแล้ว · ด่านตามใบตั้งหนี้ลบทศนิยมโดยไม่ปัด

### 2026-12-22 · บิลเปลี่ยนสินค้า: ยอดของภาษีประเภทใดก็ห้ามติดลบ ปฏิเสธก่อนตัดสต็อก (BE-88, `fix/be-88-exchange-tax-group-guard` จาก main `9e42d2c6`) — ✅ **merge + deploy แล้ว 2026-12-24 09:42 (erp-api #140 · plan-erp #99 · `a664d455`) · ทดสอบซ้ำผ่าน 2026-12-27 (ยิง API) · ใบเก่า 1 ใบ VAT ถูกแล้ว รอนักบัญชียืนยันว่าคงไว้ได้ · ไม่มี migration · ไม่มีสิทธิ์ใหม่ · ไม่ต้องอัปโหลดแม่แบบ**

ที่มา: hand-off `pos-2026-11/BE-88` (BUGS #55) · คู่กับ FE-108 ที่กันบนจอแล้ว

- ต้นเหตุ: `assertCounterReturnTotals()` (finance-bc) ดูแค่ VAT รวมกับยอดก่อน VAT รวม ขายเสียภาษี 107 คืนยกเว้น 50 → ยกเว้น −50 แต่ยอดรวมเป็นบวก จึงผ่านเข้า ภ.พ.30
- แก้: finance-bc ตรวจสามยอดหลังปัดระดับเอกสารด้วย รหัสเดิม `POS_NEGATIVE_LINE_VAT_BELOW_ZERO` เพิ่มสามยอดใน `meta`
- กับดัก: ด่านของ finance-bc ทำงาน**หลัง** sales-bc ตัดสต็อกแล้ว (ปฏิเสธแล้วค่อยคืนสต็อก) → เพิ่ม `assertReturnVatGroups()` ใน sales-bc ให้ตรวจก่อนจองอะไรทั้งสิ้น ทั้ง `createSale` และ `sellHeldBill` · ยอดใน `meta` ฝั่งนี้ยังรวม VAT (`is_vat_included: true`) เพราะอัตราภาษีเป็นของ finance-bc
- ไม่กระทบ: บรรทัดที่อ้างบิลเดิมบนใบย่อ (ออกใบลดหนี้แยก) · ใบเสร็จรับเงินธรรมดา · ตอนพักบิล
- smoke ที่เพิ่มข้อ: `sales-bc/…/pos-exchange-credit-note` (ขายทันที + ปิดบิลพัก · ไม่มี movement) · `finance-bc/…/counter-sale-return-lines` (ไม่มีใบเสร็จเกิด)

### 2026-12-22 · ใบเสร็จรับเงินธรรมดาเก็บประเภทภาษีจริงของสินค้า รายงานขายแบ่งเสีย/ไม่เสียภาษีถูก (BE-89, `fix/be-89-receipt-tax-treatment` จาก main `ef9b23e0`) — ✅ **merge + deploy แล้ว 2026-12-22 16:13 (erp-api #138 · plan-erp #97 · `9e42d2c6`) · ทดสอบซ้ำบนจอผ่าน 2026-12-27 · ใบเก่า 6 ใบมี migration แล้ว ยังไม่ merge · migration comment `receipt_items.vat_treatment` (erp_finance) · ไม่มีสิทธิ์ใหม่ · ไม่ต้องอัปโหลดแม่แบบ · ไม่ต้องแก้โค้ด frontend**

ที่มา: hand-off `pos-2026-11/BE-89` (BUGS #33) · ผู้ใช้ตัดสิน 2026-12-22 ให้แบ่งตามประเภทภาษีของสินค้า ไม่เพิ่มช่อง "ไม่ออกใบกำกับ"

- ต้นเหตุ: `buildValidatedLines()` (finance-bc) บังคับ `vat_treatment = standard` ทุกบรรทัดของใบที่ไม่คิด VAT → sales-bc คัดลอกไปลงถังเสียภาษีทั้งใบ
- แก้: เก็บประเภทจริงของสินค้า · `vat_rate` / `vat_amount` / ถัง ภ.พ.30 บนหัว `receipts` ยังเป็น 0 · sales-bc ไม่ต้องแก้ (รับคืนคัดลอกประเภทจากบรรทัดใบเสร็จอยู่แล้ว)
- กับดัก: ใบเสร็จ A4 พิมพ์ `row.vat_label` จากค่านี้ ถ้าไม่กันไว้บรรทัดยกเว้นจะพิมพ์ "ยกเว้น" เพิ่ม → `toPrintParams()` ส่งว่างเมื่อเอกสารไม่อยู่ใน `VAT_BEARING_RECEIPT_DOCUMENT_TYPES`
- ภ.พ.30 รวมจากถังบนหัวใบ ไม่อ่านบรรทัด · ใบลดหนี้อ้างใบเสร็จธรรมดาไม่ได้ จึงไม่กระทบทั้งคู่
- smoke ใหม่: `finance-bc/test/smoke/pos-plain-receipt-vat-groups.smoke.mjs` (214 / 150 ถึงรายงานขาย · ไม่อยู่ใน ภ.พ.30 · ใบพิมพ์ · รับคืน)
- บิลก่อน deploy ยังเป็น `standard` ทุกบรรทัด · แก้บิล (BE-18a) หลัง deploy จะได้ประเภทจริงของสินค้า ณ วันที่แก้

### 2026-12-22 · พิมพ์ใบกำกับเต็มรูป/ใบส่งของซ้ำ ได้ต้นฉบับ + สำเนา (BE-83, `fix/be-83-reprint-original-and-copy` จาก main `cf69ff36`) — 🟡 **โค้ด + unit test เสร็จ · `pnpm verify` report-bc · finance-bc · sales-bc ผ่านบน local ครบ 6 ขั้น (2026-12-22) · ฝั่ง finance-bc ข้ามข้อพิมพ์ซ้ำใบกำกับ เพราะ DB local ไม่มีใบ ISSUED · migration comment `document_prints.is_original` (erp_report) · ไม่มีสิทธิ์ใหม่ · ไม่ต้องอัปโหลดแม่แบบ · ไม่ต้องแก้โค้ด frontend**

ที่มา: hand-off `pos-2026-11/BE-83` · ผู้ใช้ยืนยัน 2026-12-22 ให้ยกเลิกข้อตัดสิน BE-22 ข้อ 2 (พิมพ์ซ้ำ = สำเนา 2 ชุด)

- กติกา: `srs-p5.html#p5-print-original-and-copy` · payload: `api-workflow-guide.html#print-original-and-copy`
- `resolvePrintCopySets()` ตัด `has_original_been_printed` และ `is_draft` ออกจาก state เหลือแค่ `is_cancelled` · ชุด `original` ซ้ำในการพิมพ์เดียวกันยังได้ใบเดียว · `isOriginal` ของเอกสารพิมพ์เป็นชุด = มีชุดต้นฉบับในครั้งนี้ · เอกสารพิมพ์ชุดเดียวยังเป็นต้นฉบับเฉพาะครั้งแรก (`!hasOriginalBeenPrinted`)
- ไม่เปลี่ยน: `copies: ['copy']` = สำเนาใบเดียว · ใบยกเลิก (BE-82) สำเนาเสมอ · ใบร่างไม่นับต้นฉบับ · ใบย่อ/สลิป
- ผลที่ตามมา (แจ้งฝ่ายบัญชี): กระดาษ "ต้นฉบับ" ของเลขเดียวกันมีได้หลายแผ่น · เรื่องใบแทน ม.86/12 ยังค้างจาก BE-22 · ใช้ `copy_number` ตรวจย้อนหลังได้
- frontend: ไม่ต้องแก้ ข้อความ "พิมพ์ออกมาเป็นสำเนาทั้งหมด" ขึ้นตาม `copies` จึงหายเอง · คู่มือ `b08.md` แก้แล้ว
- ยังไม่แก้ (นอกขอบเขต · จดในใบ BE-83): `copy_number` ซ้ำเมื่อคำขอเหลื่อมเวลา (ล็อกไม่ครอบคลุมแถวที่ยังไม่มี)

### 2026-12-21 · ยอดเงินบนเอกสารมาจากยอดที่เก็บไว้ ไม่สร้างกลับจาก `qty × import_cost` (BE-87, `fix/be-87-document-money-from-stored-amounts` จาก main `f6ff425a`) — 🟡 **`pnpm verify` inventory-bc · finance-bc ผ่านบน local ครบ 6 ขั้น (2026-12-21) · erp-api PR #136 · plan-erp PR #95 · รอ merge · migration `AddApInvoiceItemVendorLineTotal` (erp_finance) · ไม่มีสิทธิ์ใหม่ · ไม่ต้องอัปโหลดแม่แบบ**

ที่มา: hand-off `pos-2026-11/BE-87` (ผู้ใช้สั่ง 2026-12-20: "ซื้อของ 20,000 ก็ต้องเห็นราคา 20,000 ไม่ใช่ 19,999.99")

- กติกา: `srs-p5.html#p5-document-money-stored-amounts` · payload: `api-workflow-guide.html` A5 (`agreed_unit_price`, `billable_total_incl_vat`)
- ใบส่งคืนสินค้า (พิมพ์): `line_total` = `vat_base` · `total` = `net_amount` · ใบก่อน BE-19 ใช้ `qty × unit_cost` ตามเดิม
- ใบลดหนี้ผู้ขาย: บรรทัดที่ลดครบจำนวนที่เหลือได้มูลค่าที่เหลือพอดี (`settleCreditNoteRemainder`) + หัวใบปิดยอดด้วย `settleCreditNoteRounding` ของ BE-79 (ใช้ตัวเดิมของ receipt module) · ไม่เขียนทับใบที่ออกไปแล้ว มีผลกับใบลดหนี้ที่สร้าง/แก้หลัง deploy
- test แดงก่อนแก้ทุกข้อ: พิมพ์ 18,691.58 → 18,691.59 · ลดครบ 66,666.70 → 66,666.67 · สุ่ม 5,000 ใบ (ใบส่งคืน + ใบลดหนี้) ต่างกันไม่ถึงสตางค์
- smoke ใหม่: finance-bc `ap-invoice-stored-amounts` (billable 100 / 20,000.00 · 67/67/66 · ลดหนี้ 26,666.68 + 39,999.99 = 66,666.67 · `vendor_line_total`) · inventory-bc `purchase-return-print-stored-amounts` (พิมพ์ 18,691.59 + 1,308.41 = 20,000.00)
- กับดัก smoke: แถวจาก `expectEnvelope(...).map(i => i.attributes ?? i)` ไม่มี `id` — หาแถว billable ด้วย `grn_item_id` · DB local มีใบรับ SUBMITTED ใบเดียวและสินค้าหน่วยไม่เป็นจำนวนเต็ม เลือกต้นแบบจากใบรับสถานะไหนก็ได้ที่สินค้า/คลังยังอยู่
- **deploy inventory-bc ก่อนหรือพร้อม finance-bc** — ไม่งั้น `agreed_unit_price` / `billable_total_incl_vat` เป็น `null` (ไม่พัง)
- ใบตั้งหนี้: ช่องไม่บังคับ `items[].vendor_line_total` (ยอดบรรทัดตามใบผู้ขาย ก่อนส่วนลด) แทน `qty × unit_cost` ต่างได้ ≤ 0.01 + 0.00005 × qty ไม่งั้น 400 `VENDOR_LINE_TOTAL_OUT_OF_RANGE` (ผู้ใช้อนุญาตทำข้อ 4 2026-12-21)
- จุดอื่นที่พบ (จดในใบ BE-87 · ยังไม่แก้): การปันยอด VAT ของใบรับ/ใบส่งคืนบางส่วน (`prorateVatLine`) ไม่มี "ใบสุดท้ายรับยอดที่เหลือ" · ใบรับพิมพ์ใช้ `qty × import_cost` เมื่อไม่มีบรรทัดใบสั่งซื้อ · `line_total` ของบรรทัดใบรับ/ใบส่งคืนใน API คือมูลค่าสต็อก ไม่ใช่ยอดเอกสาร

### 2026-12-20 · ใบตั้งหนี้ผู้ขาย: ของที่ลดหนี้แล้วตั้งหนี้ซ้ำไม่ได้ · กรอบราคาดู VAT · ราคาใบลดหนี้ · VAT ตามใบผู้ขาย (BE-84 + BE-85, `fix/be-84-85-ap-invoice` จาก main `5a3ab0e7`) — 🟡 **`pnpm verify` finance-bc · inventory-bc · report-bc ผ่านบน local (report-bc ตก smoke `tax-invoice-branch-print` รอบแรก เพราะหยิบใบเสนอราคาของสินค้าที่ smoke อื่นลบไปแล้ว แก้ smoke แล้วรันขั้น smoke ซ้ำผ่าน) · เปิด PR แล้ว · สถานะ deploy เติมหลัง merge · มี migration `AddApInvoiceVendorVatAmount` (erp_finance) · ไม่มีสิทธิ์ใหม่ · ไม่ต้องอัปโหลดแม่แบบ**

ที่มา: hand-off `pos-2026-11/BE-84`, `BE-85` (จาก MAN-12)

- กติกา: `srs-p5.html#p5-ap-credit-note-bounds` (BE-84) · `srs-p5.html#p5-ap-vendor-vat` (BE-85) · payload: `api-workflow-guide.html` A5
- smoke ใหม่: `ap-invoice-credit-note-bounds` · `ap-invoice-vendor-vat`
- ใบพิมพ์: param `vendor_tax_invoice_type` ส่งเป็นชื่อไทย/อังกฤษแทนรหัส ใช้ชื่อ param เดิม แม่แบบที่ร้านปรับเองไม่ต้องแก้
- **deploy inventory-bc ก่อนหรือพร้อม finance-bc** — ไม่งั้น `is_vat_included` ของ `billable-grn-items` เป็น `null` (ไม่พัง) · ใบรับก่อน BE-19 ที่ยังไม่ backfill ก็เป็น `null`
- **แจ้ง frontend ก่อน deploy:** หน้าจอยังเตือนด้วยกรอบราคาเดิมจนกว่า FE-105 จะขึ้น
- **ข้อจำกัดที่ไม่ได้แก้:** แก้ฉบับร่างโดยส่งแค่ส่วนลด / `is_vat_included` / `document_date` ไม่ส่ง `items` ยอดบนใบไม่ถูกคิดใหม่ (เป็นมาก่อน · BE-85 คิดใหม่เฉพาะเมื่อมี `vendor_vat_amount` เกี่ยวข้อง) · แก้ฉบับร่างใบลดหนี้หยิบอัตรา VAT ของวันที่ใบ ไม่ใช่ของใบเดิม (มีผลเมื่ออัตราเปลี่ยนเท่านั้น)

### 2026-12-15 · รายการเข้าออกมีเลขใบ stock entry / ใบรับคืน + บรรทัดบิล POS เรียงตามที่ขาย (BE-78 + BE-81, `fix/be-78-81-ledger-doc-number` จาก main `e602aac6`) — 🟡 **`pnpm verify` inventory-bc · sales-bc ครบ 6 ขั้นบน local · ยังไม่ commit · มี migration `AddLineNoToPosSaleItems` (erp_sales) · ไม่มีสิทธิ์ใหม่**

ที่มา: hand-off `pos-2026-11/BE-78`, `BE-81` (จาก MAN-05/MAN-07)

- ledger: `entry_type`, `return_document_id`, `return_document_type` + เติม `source_doc_number` — `srs-p3.html` กล่อง RULE ใต้ "LEDGER ระบุเอกสารแม่ได้เอง" · RPC ใหม่ 2 ตัว จึง **deploy sales-bc พร้อมหรือก่อน inventory-bc** (ไม่งั้นแถวรับคืนได้เลข `null` ไม่พัง)
- บรรทัดบิล: `srs-p4.html#p4-pos-line-order`
- **กับดัก:** อ่าน `pos_sale_items` โดยไม่สั่ง `ORDER BY` ได้ลำดับตาม heap — แถวที่ถูก UPDATE (รับคืน) ย้ายไปท้าย · `created_at` ใช้เรียงไม่ได้เพราะทุกบรรทัดของบิลเท่ากัน
- **ข้อจำกัด:** บิลที่รับคืนไปแล้วก่อน deploy (เช่น POS-2026-00889) ยังเรียงสลับ — ทดสอบซ้ำบนจอให้ใช้บิลใหม่

### 2026-12-15 · ใบพิมพ์: ใบที่จ่ายครบไม่มีวันครบกำหนด · จำนวนเงิน A4 ฐานเดียวกับราคา · ใบลดหนี้สองฐาน (BE-80 ข้อ 2–4, `feat/be-80-print-invoice-details` จาก main `e602aac6`) — ✅ **merge + deploy แล้ว 2026-12-24 09:37 (erp-api #139 · plan-erp #98 · `960c39d8`) · อัปโหลดแม่แบบ A4 3 ไฟล์แล้ว 2026-12-25 11:14 (BE-96) · ทดสอบซ้ำบนจอผ่าน 2026-12-27 · ไม่มี migration · ไม่มีสิทธิ์ใหม่**

ที่มา: hand-off `pos-2026-11/BE-80` (MAN-07) · ข้อ 1 ย้ายไป BE-82 แล้ว · มติผู้ใช้ 2026-12-15: ข้อ 3 ฐานเดียวกับราคา + หัวคอลัมน์บอกฐาน ·
ข้อ 4 แสดงมูลค่าเดิม/ที่ถูกต้องทั้งสองฐาน + ช่องส่วนลดใบลดหนี้ POS แสดงยอดที่ปันมา

- กติกา `srs-p5.html#p5-print-invoice-details` · สัญญา params `api-workflow-guide.html#print-invoice-details` · ออกแบบ `HANDOFF-Document-Print-Pipeline.md` §6.3b
- **หลัง deploy:** อัปโหลด `receipt-tax-invoice.html` (3 แถว), `receipt-non-tax.html` (3 แถว), `receipt-adjustment.html`
  (`receipt_credit_note` / `receipt_debit_note` / `pos_credit_note`) ด้วย `PUT /print-templates/{id}` — เทียบ HTML ในแถวกับเวอร์ชันใน git ก่อน
  (บน local ทั้ง 9 แถวตรงกับ `637b7d16` อัปโหลดแล้ว)
- smoke ใหม่: finance-bc `invoice-print-due-date-and-basis` (ลูกค้าเครดิต 30 วัน จ่ายสดครบ → `due_date` ว่าง แต่ใบเก็บวันครบกำหนด · ขายเชื่อ → มีวันที่ ·
  2 × 107 = 214.00 หัว "รวม VAT") · sales-bc `pos-credit-note-print-details` (บิล 3 × 107 ลด 10% คืน 1 → ส่วนลด 10.70, 96.30, 270.00/288.90 → 180.00/192.60)
- กับดัก: อีก session สลับ branch ใน checkout หลักระหว่างทำงาน ไฟล์ที่ยังไม่ commit จึงติดไปอยู่บน branch ของอีกงาน และ verify รอบแรกรันบนโค้ดผสม ·
  ถ้ามีงานขนานกัน ให้แยก worktree พร้อมพอร์ตของตัวเองตั้งแต่ต้น (skill `fix-in-worktree`) และดู `git branch --show-current` ก่อนรัน verify

### 2026-12-15 · ใบที่ยกเลิกแล้วพิมพ์มีตรา "ยกเลิก · CANCELLED" และไม่มีชุดต้นฉบับ (BE-82, `feat/be-82-cancelled-print-stamp` จาก main `87a6ce5e`) — 🟡 **`pnpm verify` report · finance · sales · inventory · supplier ครบ 6 ขั้นบน local (หลัง rebase บน PR #132) · PR erp-api #133 · plan-erp #92 รอ merge · smoke ใหม่ `cancelled-*-print` 5 ไฟล์ผ่าน · เปิด PDF ดูแล้ว 4 แบบ · ไม่มี migration · ไม่มีสิทธิ์ใหม่ · ไม่ต้องอัปโหลดแม่แบบ**

ที่มา: hand-off `pos-2026-11/BE-82` (จาก MAN-07/MAN-09) — ABB และ IVTX ที่ void แล้วพิมพ์ซ้ำได้หน้าตาเหมือนใบจริง บางใบมีป้าย "ต้นฉบับ"

- `IPrintDocumentRequest.cancelled_at` (บังคับ) · report-bc ประทับตราตอน render (`applyCancelledStamp()`) + บังคับสำเนาทุกชุด — กติกา `srs-p5.html#p5-print-cancelled-stamp` · ออกแบบ `HANDOFF-Document-Print-Pipeline.md` §6.3a
- **ลำดับ deploy ไม่สำคัญ**: report-bc ใหม่ + BC เก่า = ไม่มีตรา (เหมือนเดิม) · BC ใหม่ + report-bc เก่า = ช่องเกินถูกเมิน
- กับดัก: spec ที่ mock `findById` ของ print ต้อง mock `findByIdFromPrimary` ด้วย (print อ่านจาก primary แล้ว)
- กับดัก: ตราแบบตัวอักษรเส้นขอบโปร่ง (`-webkit-text-stroke` + `color: transparent`) Chromium วาดเป็น path — คำหายจาก PDF · smoke BE-22 `receipt-original-and-copy-print` เลือกเฉพาะใบ ISSUED แล้ว (ใบ VOID ไม่มีต้นฉบับอีกต่อไป)

### 2026-12-14 · ยอดท้ายเอกสารปัดเศษครั้งเดียวให้บวกลงตัว (BE-79, `fix/be-79-document-rounding` จาก main `e57fe263`) — 🟡 **`pnpm verify` sales · finance · supplier · inventory · report ครบ 6 ขั้นบน local (smoke ใหม่ `pos-document-rounding` · `print-template-dataset-join` ต้องมีลูกค้าที่ไม่มีใบเสนอราคาใน DB) · ไม่มี migration · ไม่มีสิทธิ์ใหม่ · เปิด PR แล้ว · สถานะ deploy เติมหลัง merge**

ที่มา: hand-off `pos-2026-11/BE-79` (คู่ FE-97) — ใบกำกับพิมพ์ 172.53 + 129.40 + 12.08 แต่ยอดรวม 314.00 และบิล 89.991 จ่าย 89.99 ไม่ได้

- **กติกา:** srs-p5 `#p5-document-rounding` · กฎสำหรับคนเขียนโค้ดอยู่ที่ `.claude/rules/business-documents.md`
- **ทำที่ `@lib/common` จุดเดียว:** `roundSatang()` · `resolveHeaderVatAmounts()` · `summarizeVat()` คืน `total` เพิ่ม · `computeDocumentTotals()` · `splitPosTenders()` — sales · finance · supplier · inventory · ตัวอย่างใบพิมพ์ของ report-bc ใช้ตามกันหมด · WHT ท้ายใบปัด 2 ตำแหน่งด้วย
- **ใบลดหนี้ใบสุดท้ายรับเศษ:** `settleCreditNoteRounding()` · เงินคืนบิลใบเสร็จธรรมดาทำแบบเดียวกันใน `CustomerRefundsService`
- **ใบเก่า:** ไม่ backfill · พิมพ์ซ้ำได้ตัวเลขเดิม (ผู้ใช้ตัดสิน 2026-12-14) · ตัวที่แยกยอดใหม่ดู `isWholeSatang()` ของหัวเอกสารก่อน
- **ภ.พ.30:** ไม่แตะโค้ดรายงาน แต่ใบใหม่เข้ารายงานเป็นยอด 2 ตำแหน่งทันทีที่ deploy — **ให้ฝ่ายบัญชียืนยันก่อน merge**

**กับดัก / ข้อจำกัดที่รู้อยู่:**
1. **ใบกำกับจากใบส่งของหลายเที่ยวปัดแยกใบ** ผลรวมจึงต่างจากใบสั่งขายได้ 0.01 (smoke `delivery-note-tax-invoice` · `sales-documents-uom` ยอมรับส่วนนี้)
2. **เอกสารที่คีย์ราคาไม่รวม VAT:** `net_amount` เป็นผลต่าง จึงต่างจากผลรวมบรรทัดได้ 0.01
3. **รายงานที่แบ่งยอดจากบรรทัด** (จัดซื้อ: รับแล้ว/คืน/ค้างรับ และแท็บสินค้า) ยังเป็น 4 ตำแหน่ง รวมแล้วต่างจากยอดสรุปได้ครึ่งสตางค์ต่อใบ (smoke `purchase-report-vat-basis` ยอมรับเท่านี้)
4. **ยังไม่ได้ทำ:** "เรื่องเล็ก" ของใบงาน — สลิปพิมพ์บรรทัดหลังหักส่วนลด แต่ "รวมเป็นเงิน" เป็นยอดก่อนหัก · รอผู้ใช้เลือก เพราะกระทบการพิมพ์ซ้ำใบเก่า

### 2026-12-14 · ตัวออกแบบเทมเพลตพิมพ์ (visual designer) P1 + P2 + พิมพ์แบบ pull (`feat/print-template-designer` → PR #124) — ✅ **merge + deploy 2026-12-14 (erp-api PR #124 → `19863905`) · แผนและผลทุกชิ้นอยู่ที่ `handoff/features/HANDOFF-Print-Template-Visual-Designer.md`**

- **อะไรขึ้นไป:** โหมดออกแบบของเทมเพลต (`editor_mode`, design JSON compile เป็น HTML ตอนบันทึก) · RPC แค็ตตาล็อก OpenAPI ในทุก BC (`libs/common`) + แก้ `RmqAckInterceptor` ให้ `TRANSPORT=tcp` ใช้ได้ · แค็ตตาล็อก API ใน report-bc · ชุดข้อมูลจาก API + `data-previews` · บันทึก `data_sources` · หน้าจอชุดข้อมูลใน iam · `print_template_runs` + `POST /print-templates/:id/runs` + job ล้างทุกชั่วโมง (report-bc มี `ScheduleModule` เป็นครั้งแรก) · migration report 3 ตัว (รันบน DB ร่วมก่อน merge แล้ว) · สิทธิ์ใหม่ 7 ตัว
- **กับดักที่จ่ายไปแล้ว (ระหว่างพัฒนาบน branch):** DB ร่วม + deploy ของ main ทุกรอบ soft-delete สิทธิ์ใหม่ของ branch (main ยังไม่มี decorator) → smoke ของ branch 403 ทุกครั้งหลัง main deploy · ต้อง diff แล้ว `permissions:sync` คืนก่อน verify — **จบแล้วเมื่อ PR merge:** sync ของ deploy `19863905` ลบ 0 รายการ
- **live-verify หลัง deploy `19863905` (โดเมนจริง `https://erp-api.example.com`, ไม่ใช้ credential):** deploy run สำเร็จ (resolve + deploy) · ทั้ง 8 BC ตอบ `/health` version `19863905` · เส้นใหม่ 8 เส้นตอบ **401** ไม่มี token (มีจริงและมี guard — `designs`, `:id/design`, `api-catalog-operations`, `api-catalog-syncs`, `data-previews`, `:id/runs`, `print-template-runs`, `print-template-run-purges`) · เส้นเดิม `GET /report-bc/v1/print-templates` **401** ตามเดิม · path ที่ไม่มีจริง **404** (ตัวควบคุม) · หน้า `/iam/v1/views/print-templates/new` มี markup ของตัวออกแบบและแผงชุดข้อมูล · ใน DB: สิทธิ์ 7 ตัว live, migration report 3 ตัวบันทึกแล้ว
- **ยังไม่ได้ยิงบนโดเมน (ต้องใช้ credential):** sync แค็ตตาล็อกผ่าน broker ของเครื่องจริง, `data-previews` และพิมพ์แบบ pull บนเครื่องจริง — ยืนยันด้วย smoke บนโค้ดและ DB ชุดเดียวกันแล้ว (`api-catalog`, `print-template-data-preview`, `print-template-runs`, browser smoke ของ iam 2 ไฟล์)
- **deploy ที่สอง — PR #125 → `b017de09` (2026-12-14) ✅:** grant migration `GrantPrintTemplateDesignerPermissionsToTemplateEditors` (ผู้ถือ `report:print_template_update` ได้สิทธิ์ทั้ง 7 — วันนี้ `POL_STAFF_GENERAL_ACCESS`) + ปุ่มพิมพ์จริงและ dialog ประวัติการพิมพ์ในตัวออกแบบ · deploy run สำเร็จ · iam/report-bc/auth ตอบ version `b017de09` · หน้าแก้ไขเทมเพลตมี dialog ประวัติ · sync ของ deploy เพิ่ม 0 ลบ 0 · migration บันทึกแล้ว · ใน DB: `POL_STAFF_GENERAL_ACCESS` และ `POL_SUPERADMIN_FULL_ACCESS` ถือครบ 7
- **P4 ชิ้นที่ 1 — รายการย่อยต่อแถว · PR #127 → `58f1d60e` (2026-12-14) ✅:** คอลัมน์ `list_bind`/`list_text`/`max_list_rows` · ไม่แก้ `paginator.inline.js` · deploy run สำเร็จ · report-bc/iam ตอบ version `58f1d60e` · `POST /print-templates/preview` ไม่มี token **401** ตามเดิม · bundle ของหน้าแก้ไขเทมเพลตที่เสิร์ฟมีตัวควบคุมรายการย่อย · ยังไม่ได้ render ผ่านโดเมน (ต้องใช้ credential) — smoke `print-template-sub-list` อ่านข้อความใน PDF บน local แล้ว
- **P4 ชิ้นที่ 2 — ชุดข้อมูลลูกต่อแถว (`join`, batch `$in`) + แก้ `id` ของ record · PR #128 → `725a1542` (2026-12-14) ✅:** deploy run สำเร็จ · report-bc/iam ตอบ version `725a1542` · `POST /print-templates/data-previews` ไม่มี token **401** ตามเดิม · ยังไม่ได้ resolve ผ่านโดเมน (ต้องใช้ credential) — smoke `print-template-dataset-join` บน local: ลูกค้า 3 ราย → ใบเสนอราคา 1/1/0 ใน 1 request
- **ลบตาราง/แถบได้ + ล้างทั้งหน้า (iam เท่านั้น) · PR #129 → `e57fe263` (2026-12-14) ✅:** ผู้ใช้ถามว่าทำไมฟอร์มดูถูก fix ไว้ ลบตารางไม่ได้ — เดิม Delete/Backspace ลบได้แค่กล่อง และตารางถอดได้เฉพาะ checkbox ในแผงหน้ากระดาษ · ตอนนี้คลิกแถบแล้ว Delete/Backspace ลบทั้งแถบ (หัว/ท้ายกระดาษที่บังคับมี → ว่าง สูง 0) + ปุ่ม "ล้างทั้งหน้า" · deploy run สำเร็จ · iam ตอบ version `e57fe263` (report-bc ไม่ถูก deploy ใหม่ — ไม่มีไฟล์ของมันเปลี่ยน) · bundle `print-templates/js/bundle.js` ที่เสิร์ฟมี `designerClearPage` · การลบบนหน้าจริงยังไม่ได้กดผ่านโดเมน (ต้อง login) — smoke หน้าจอบน local ครอบแล้ว
- **P4 ชิ้นที่ 3 — ฟิลด์คำนวณ (`sum`/`count`/`baht_text`, `totals` ของชุดรายการ) · PR #131 → `87a6ce5e` (2026-12-14) ✅:** deploy run สำเร็จ · report-bc และ iam ตอบ version `87a6ce5e` · `POST /print-templates/data-previews` ไม่มี token **401** ตามเดิม · bundle ของหน้า print-templates ที่เสิร์ฟมีส่วนฟิลด์คำนวณ · ยังไม่ได้ resolve ผ่านโดเมน (ต้อง login) — smoke `print-template-computed-fields` บน local: ใบเสนอราคาจริง ผลรวม/จำนวนบรรทัดตรงกับ DB ของ sales-bc และตัวอักษรครบใน PDF · ⚠️ ติดตาม: `toThaiBahtText()` ใน `@lib/common` ยังปัดจาก float (ค่า x.xx5 ที่ยังไม่ปัด อ่านไม่ตรงกับ `formatAmount` หลัง BE-79)
- **P4 ที่เหลือ — แสดงเมื่อ (show_if), ส่วนประกอบใช้ซ้ำ (fragment template), ยืดตามข้อความ (flow layout), สลิป 80mm (Roll80) · PR #132 → `46025038` (2026-12-15) ✅ — P4 ครบ:** deploy run สำเร็จ · report-bc และ iam ตอบ version `46025038` · migration `AddPrintTemplateKind` รันบน DB ร่วมไว้ก่อน merge แล้ว (เพิ่มคอลัมน์ที่มี default อย่างเดียว) · ไม่มี permission ใหม่ · `POST /print-templates/data-previews` และ `GET /print-templates` ไม่มี token ตอบ **401** ตามเดิม · bundle ของหน้า print-templates ที่เสิร์ฟมี dialog ส่วนประกอบ, Roll80, ยืดตามข้อความ, แสดงเมื่อ และฟิลด์คำนวณ · ยังไม่ได้ลองออกแบบ/พิมพ์ผ่านโดเมน (ต้อง login) — smoke บน local ครอบทุกชิ้น · ไม่ได้ทำ (ตั้งใจ): ตารางหลักตัวที่สองที่ตัดหน้าเอง, การยุบที่ว่างของกล่องที่ซ่อน, ผลรวมต่อแถวของชุดที่ join, `toThaiBahtText()` ปัดจาก float (ติดตามแยก)
- **กับดักที่เจอ:** หน้า admin เก็บรายการสิทธิ์ใน `localStorage` ครั้งเดียวตอน login (`login.service.js` → `/auth/me` → `setUser`) — สิทธิ์ที่ได้หลัง login ไม่ขึ้นใน UI จน login ใหม่ (superadmin เห็น "ยังไม่มีสิทธิ์ใช้ตัวออกแบบ" ทั้งที่ DB ถือครบ) · แก้ชั่วคราว = login ใหม่ · ข้อเสนอ: โหลด `/auth/me` ใหม่ทุกครั้งที่เปิดหน้า
- **ต่อ:** issue FE **#126** (จุดเรียกใช้รายงานกำหนดเองใน frontend-web) เปิดแล้ว
- **หน้าจอแบบ ribbon (U1, iam เท่านั้น) · PR #143 → `3e2a1952` (2026-12-24) ✅:** deploy run สำเร็จ · iam ตอบ version `3e2a1952` (report-bc/auth ไม่ถูก deploy ใหม่ — ไม่มีไฟล์ของมันเปลี่ยน) · หน้า print-templates/new ตอบ 200 และมี ribbon ครบ 8 แท็บ · bundle และ `layout.css` ที่เสิร์ฟมีโค้ดใหม่ · `GET /print-templates` ไม่มี token **401** ตามเดิม · ไม่มี migration/สิทธิ์ใหม่ · ยังไม่ได้ลองออกแบบผ่านโดเมน (ต้อง login) — smoke บน local ครอบด้วยเมาส์จริง · ต่อ: U2/U3 ใน handoff ของฟีเจอร์ §9 "UX"
- **⏸ P5 ค้างไว้ (2026-12-15):** ย้ายเทมเพลตเดิมเป็น design, ทำสำเนา/นำเข้า-ส่งออก, คู่มือผู้ใช้ — ยังไม่เริ่ม รอเจ้าของงานสั่ง · รายการที่ค้างทั้งหมดอยู่ใน `features/HANDOFF-Print-Template-Visual-Designer.md` §9 "P5"

### 2026-12-13 · พรีวิวใบพิมพ์ด้วยค่าตั้งที่ยังไม่บันทึก (BE-77, `feat/be-77-print-settings-preview` จาก main `13abf4e7`) — ✅ **merge + deploy แล้ว 2026-12-13 17:25 (erp-api #120 · plan-erp #89) · งานต่อยอดอยู่ที่หัวข้อ 2026-12-26 (BE-77) · ไม่มี migration · ไม่มีสิทธิ์ใหม่**

ที่มา: hand-off `pos-2026-11/BE-77` (คู่ FE-94) — ผู้ใช้ตั้งขนาดตัวหนังสือผิดแถวเพราะไม่เห็นว่ากำลังแก้ใบไหน

- **ทำ:** `POST /document-types/:id/print-settings/preview` → PDF · กติกาที่ srs-p6 `#be77-print-settings-preview` · API ที่ api-workflow-guide `#print-settings-preview`
- **ใช้ร่วมกับใบจริง:** `PrintTemplatesService.renderToBuffer()` (แยกจาก `render()` ซึ่งเหลือหน้าที่อัปโหลด) · `mergePrintParams()` (แยกจาก private `mergeParams` ของ `DocumentPrintsService`) — แก้หน้าตาใบจริงแล้วพรีวิวตามเอง
- **route อยู่ใน `DocumentPrintModule`** ไม่ใช่ `DocumentTypeModule` ไม่งั้นเป็น module cycle
- **เวลาตอบบน local:** 39 ประเภท median 1,294 ms · p95 1,368 ms · สูงสุด 1,691 ms

**กับดัก:**
1. **เพิ่มแม่แบบใหม่ต้องเพิ่มข้อมูลตัวอย่าง** ใน `print-sample-params.util.ts` — `print-sample-params.util.spec.ts` ไล่ทุกแม่แบบใน `manifest.json` ถ้ามี placeholder ไม่ถูกเติมจะแดง
2. **`previewRender()` เดิมใช้แทนไม่ได้** — ไม่ส่ง `margins`/`emulatedMediaType` สลิป 80mm ขอบจะไม่ตรงใบจริง
3. **smoke พรีวิวทุกประเภทใกล้เพดาน 60/นาที** — เจอ 429 แล้วรอหน้าต่างถัดไปเอง
4. **พรีวิวใช้แม่แบบใน DB เหมือนใบจริง** — ถ้ายังไม่อัปโหลดแม่แบบรุ่น BE-66/BE-67 เปลี่ยนขนาดแล้วพรีวิวไม่เปลี่ยน หรือสลิปขนาดใหญ่ตัวเลขซ้อนกัน (ใบจริงก็ออกแบบเดียวกัน) · เทียบ `html_hash` กับไฟล์ใน repo ก่อนสงสัยโค้ด

### 2026-12-11 · ตัวกรองรายงานขาย/จัดซื้อ: พนักงาน · ลูกค้า/ผู้ขาย · คลังที่รับเข้า (BE-72, `feat/be-72-report-filters` จาก main `6a00f735`) — ✅ **merge + deploy + backfill บน env แล้ว 2026-12-11 (erp-api PR #118 → `6357ce3e` · plan-erp PR #87) · `pnpm verify supplier-bc` · `inventory-bc` · `sales-bc` ครบ 6 ขั้นบน local (smoke ใหม่ `purchase-report-filters` · `goods-receipt-po-warehouse` · `sales-report-customer-filter` + ทุกไฟล์เดิมผ่าน) · migration `AddPurchaseOrderReceiptWarehouse` รันบน env โดย deploy · backfill บน env ครบรอบเดียว**

ที่มา: hand-off `pos-2026-11/BE-72` (คู่ FE-78) — ผู้ใช้ขอช่องค้นหาพนักงาน · ลูกค้า/ผู้ขาย · คลัง ในรายงานขายและจัดซื้อ

- **sales-bc:** `customer_id` ใน `SalesReportRangeQueryDTO` (ทุก `/sales-reports/*` รวม `product-lines`) → `ISalesReportFilter.customer_id` → กรองใน `pos-sale-report-queries.util.ts` (บิล + แถวรับคืนในบิล BE-41 + payment) · `pos-return-report-queries.util.ts` (`pos_returns.customer_id`) · `delivery-note-report-queries.util.ts` (ทั้ง roll-up และ product-lines) — แบบเดียวกับ `warehouse_id` · บิลขาจรไม่ติดตัวกรอง · `GET /pos-sales?filter=customer_id|created_by|warehouse_id||$eq||…` ใช้ได้อยู่แล้ว (ไม่มี allowlist) smoke ยืนยันกับจำนวนในตาราง
- **supplier-bc:** `created_by` / `supplier_id` / `warehouse_id` ใน `PurchaseReportRangeQueryDTO` · คลัง = **คลังที่รับเข้า** เก็บใหม่ที่ `purchase_order_receipts.warehouse_id` (uuid null + index) · `IApplyGoodsReceiptLine.warehouse_id` optional ฝั่ง supplier (deploy คนละจังหวะได้) · เมื่อกรองคลัง SQL สร้างยอดจากบรรทัด × `wh.qty` (qty ที่ใบรับที่ยังไม่ยกเลิกนำเข้าคลังนั้น — subquery join ใน `warehouseItems()`) — **ผู้ใช้เลือกแบบ (ก) "ตามบรรทัดที่รับเข้าคลังนั้น" 2026-12-11** · ค้างรับไม่มีคลัง → outstanding ใช้ EXISTS (ใบที่เคยรับเข้าคลังนั้น) · `GET /purchase-orders?received_warehouse_id=` (หา `po_id` แล้วต่อ `id||$in||…` · ไม่มีเลย = nil UUID → ว่าง)
- **inventory-bc:** ส่ง `grn.warehouse_id` ทุกบรรทัดของ `ApplyGoodsReceipt` · RPC ใหม่ `GoodsReceiptResources.GetWarehousesByGrnIds` (`findWarehousesByIds` — ทุกสถานะ รวมแถวที่ soft-delete)
- **backfill:** `POST /supplier-bc/v1/purchase-order-receipt-warehouse-backfills` (facade `PurchaseOrderReceiptWarehousesService` → `PurchaseOrdersService` เจ้าของตาราง + `GoodsReceiptsProxyService`) · สิทธิ์ใหม่ `purchase_order:backfill_receipt_warehouse` (ผู้ใช้เลือก 2026-12-11 แทนการยืม `purchase_order:backfill_vat`) · ไม่มี grant migration — superadmin ได้จาก sync · **หลัง deploy ต้องเรียกจน `remaining_grn_count = 0`** ไม่งั้นตัวกรองคลังไม่เห็นการรับเข้าเก่า

**ผล deploy + live-verify บน env (2026-12-11 · Sonnet 5.5 · ดูเฉพาะ status code กับจำนวน ไม่สร้างเอกสารใหม่):**
- Deploy run ของ main `6357ce3e` สำเร็จ (scope: 8 แอป · migrate=supplier) · `GET /{supplier-bc,sales-bc,inventory-bc}/v1/health` คืน `version` = `6357ce3edbbf` ครบสามตัว
- migration `AddPurchaseOrderReceiptWarehouse1796966751510` รันโดย deploy (ล็อก "executed successfully") · สิทธิ์ `purchase_order:backfill_receipt_warehouse` ถูก sync เข้า catalog + ผูก super admin โดยขั้น pre-migration `permissions:sync` ของ deploy เอง — ไม่ต้องรัน sync มือ
- **backfill** `POST /supplier-bc/v1/purchase-order-receipt-warehouse-backfills {"limit":1000}` → 201 รอบเดียว: scanned_grn_count 65 · updated_row_count 66 · unknown_grn_ids [] · remaining_grn_count 0
- รายงานจัดซื้อ `summary`: ไม่กรอง po_count 10 / ค้างรับ 950 · `warehouse_id` 7 / 450 · `supplier_id` 5 / 950 · `created_by` 10 / 950 · ครบสามตัว 2 / 450 · warehouse uuid มั่ว 200 ผลว่าง · ผิดรูป 400 · `/purchase-orders?received_warehouse_id=` ได้ 7 ใบ (ตรงกับ po_count ของรายงาน) · uuid มั่ว 200 ว่าง · ผิดรูป 400
- รายงานขาย `summary?customer_id=`: ลูกค้าที่มีบิลได้ bill_count 9 ตรงกับแถวของลูกค้าคนนั้นในแท็บลูกค้า · ลูกค้ามั่ว 200 ศูนย์ · ผิดรูป 400
- **BE-73:** บน env policy ที่ถือ `stock_entry:view` มี 2 ตัว (Staff General Access · Superadmin Full Access) และทั้งสองถือ `page:view_stock_transfers` แล้ว
- ที่ตรวจไม่ได้: ผล UI จริงของผู้ใช้ที่ไม่ใช่ super admin (ตรวจที่ระดับ policy statement เท่านั้น)

**กับดักที่เจอ:**
1. **migration `AddStockSettingsSingleton` ล้มบน DB local ด้วย "column is_singleton already exists"** — schema ตรงกับ migration ทุกอย่างแล้วแต่ไม่มีแถวใน `migrations` (น่าจะมาจาก worktree อื่นที่ใช้ DB เดียวกัน) · แก้บน local โดย INSERT แถว migration นั้นเอง แล้วรัน `DedupeStockSettings` ต่อ · ใครเจอซ้ำให้เทียบ `\d stock_settings` กับไฟล์ migration ก่อน
2. **`expect.objectContaining()` คืน `any`** — ใส่ตัวแปรหรือ spread ใน spec แล้ว lint ตก `no-unsafe-assignment`/`no-unsafe-argument` · cast `as unknown` ก่อนส่งเข้า `toHaveBeenCalledWith`
3. **`filter=id||$in||` ว่างเป็น 400 (uuid cast)** — จึงใช้ nil UUID (`PURCHASE_ORDER_NO_MATCH_ID`) แทนรายการว่าง

**ช่องว่างที่ยังเปิด (นอกขอบเขต จดไว้ในใบ BE-72):**
- `purchase_order_returns` ไม่มีคลัง → `returned_*` เมื่อกรองคลังเป็นสัดส่วนตามที่รับเข้า (ตรงเมื่อบรรทัดรับเข้าคลังเดียว)
- `received_warehouse_id` ส่ง id ของ PO ทั้งหมดที่รับเข้าคลังนั้นเป็น `IN (…)` — ร้านที่มี PO หลายหมื่นใบในคลังเดียวควรย้ายไปเป็น hook `where` ของ base
- ส่ง `filter=id||…` คู่กับ `received_warehouse_id` ไม่ได้ (key `id` ชนกัน — swagger บอกไว้)

### 2026-12-08 · คลังหน้า/คลังหลัง: guard ลบ/เปลี่ยนคลัง · restore · rebuild-tree · `stock_settings` เป็น singleton (`feat/warehouse-guards-restore-rebuild-tree` จาก main `bc57a63d`) — 🟡 **`pnpm verify inventory-bc` typecheck/lint/unit/e2e/build ผ่าน · smoke ใหม่ `warehouse-stock-guards.smoke.mjs` ผ่าน + ทุกไฟล์เดิมผ่าน ยกเว้น `goods-receipt-cancel-guard` (ดูด้านล่าง ไม่เกี่ยวกับงานนี้) · migration 2 ตัวรันบน DB ร่วมแล้ว generate ซ้ำ "No changes" · ยังไม่ merge/deploy · ต่อยอด 2026-12-09 บน branch เดิม (PR #116): US-7 + หน้า admin iam + manifest `page:view_stock_transfers` — `pnpm verify inventory-bc` · `report-bc` · `iam` ผ่านครบ 6 ขั้น (smoke ใหม่ `report-bc/…/warehouse-rename-event.smoke.mjs`, ขั้น 6 ของ `iam/…/admin-page-clicks.smoke.mjs`)**

ที่มา: handoff "คลังหน้า / คลังหลัง และระบบโอนย้ายคลัง" (Claude Doc, 2026-12-08) — เครื่องลูกค้าถูกแก้ด้วย SQL ตรง เพราะ API ปล่อยให้ลบคลังที่ยังมีสต็อก และปล่อยให้ `stock_settings` มีหลายแถว ฝั่ง backend ของเอกสารนี้ทำแล้ว **US-1 ถึง US-4** · **ทำเพิ่มใน PR เดียวกัน (2026-12-08):** US-7 (event `inventory.warehouse.updated` → report-bc), ปุ่มในหน้า admin ของ iam (restore · คลังเริ่มต้น · 409 WAREHOUSE_IN_USE · ซ่อมโครงสร้าง), manifest `page:view_stock_transfers` · **ยังไม่ทำ:** งาน erp-frontend ทั้งหมด (หน้าโอนสต็อก US-5, POS ใช้ `default_warehouse_id` US-6), **grant migration ของ `page:view_stock_transfers`** (ต้องรอให้ deploy + `permissions:sync` สร้างแถวใน catalog ก่อน แล้วค่อยออก migration ใน commit ถัดไป — ห้ามส่งพร้อม manifest), คอลัมน์ “ยอดคงเหลือ” ต่อคลังในหน้า admin (ไม่มี API ที่รวมระดับคลังเดียว), ทดสอบ consumer ใน report-bc จนเห็นชื่อในแถว `low_stocks` เปลี่ยนจริง (ไม่มี endpoint สร้างแถว read model และ smoke เขียน DB ไม่ได้ ดูกับดักข้อ 8)

- **guard ลบ/เปลี่ยน `is_group`** อยู่ใน facade ใหม่ `WarehouseOperationsModule` (ย้าย `WarehousesController` มาไว้ที่นั่น) เพราะ Stock/StockEntry/GoodsReceipt/StockAdjustment/StockSetting ต่าง import `WarehouseModule` อยู่แล้ว — `WarehousesService` จึงเรียกพวกมันตรง ๆ ไม่ได้โดยไม่เกิด cycle · `WarehousesService.deleteGuarded/updateGuarded` รับ callback ที่รัน **ใน transaction เดียวกับ tree write** · แต่ละ service เจ้าของข้อมูลเพิ่ม method นับแบบแคบ (`LotsService.countWithBalanceInWarehouse/countAllInWarehouse`, `*.countDraftsForWarehouse`, `StockAdjustmentsService.countOpenForWarehouse`, `StockSettingsService.isDefaultWarehouse`)
- **error ใช้ `code` + `meta` ตาม api-contract** (`WAREHOUSE_IN_USE`, `WAREHOUSE_GROUP_CHANGE_BLOCKED`, `WAREHOUSE_NOT_DELETED`, `WAREHOUSE_RESTORE_PARENT_UNAVAILABLE`) — ไม่ได้ทำข้อความไทย+อังกฤษตามที่เอกสารต้นทางขอ เพราะ `detail` ต้องเป็น prose ที่ client ไม่ parse
- **ไม่มี permission ใหม่** (restore/rebuild-tree ใช้ `warehouse:update`) → ไม่ติดกับดัก grant migration
- **US-7 `inventory.warehouse.updated`:** `WarehousesService.updateGuarded()` stage event ผ่าน outbox **ใน transaction เดียวกับการแก้ชื่อ** (relay ส่งหลัง commit — ต่างจาก `item.updated` ที่ stage นอก transaction) เมื่อ `name_th`/`name_en` เปลี่ยนจริงเท่านั้น (สร้าง/ลบ/กู้คืน/เปลี่ยนคลังแม่ไม่ยิง เพราะ read model เก็บแค่ชื่อ) · `DomainEvent.WarehouseUpdated = 'inventory.warehouse.updated'` → routing ไป report-bc · report-bc มี `WarehouseSnapshotModule` (facade เหนือ `LowStockModule`/`ExpiryAlertModule` ซึ่งเป็นเจ้าของตารางของตัวเอง — export service เพิ่ม `renameWarehouse()`) + `WarehouseSnapshotEventsController` (string `@EventPattern` + `RpcExceptionsFilter` + `RmqAckInterceptor`) · `UPDATE … SET warehouse_name_th/en` ธรรมดา จึง idempotent ไม่ต้อง claim `processed_events` · ข้อจำกัดที่ยอมรับ: event แก้ชื่อสองครั้งที่มาสลับลำดับจะได้ชื่อเก่าจนกว่าสแกนรายคืนจะทับ, สองตารางอัปเดตคนละ statement · ตัวกรองตามคลังของรายการต่ำกว่าจุดสั่งซื้อ **มีอยู่แล้ว** (`GET /reorder-alerts?warehouse_id=`, `GET /low-stocks?filter=warehouse_id||$eq||<id>`) ไม่ต้องเพิ่ม
- **หน้า admin iam `/views/warehouses`:** ตัวกรอง “แสดงคลังที่ถูกลบ” + ปุ่มกู้คืน (409 `WAREHOUSE_RESTORE_PARENT_UNAVAILABLE` → แสดงข้อความ server แล้วเปิด dialog เลือกคลังแม่ใหม่) · ป้าย “คลังเริ่มต้น” + ปุ่มตั้งคลังเริ่มต้น (อ่าน `GET /stock-settings` สดแล้ว `PUT` กลับทั้งแถวเปลี่ยนแค่ `default_warehouse_id`) · ลบแล้วได้ 409 `WAREHOUSE_IN_USE` เปิด dialog แจกแจงจำนวนจาก `errors[0].meta` + บอกให้โอนสต็อกก่อน · ปุ่ม “ซ่อมโครงสร้างคลัง” (`rows_fixed`) · ใช้สิทธิ์เดิมทั้งหมด (`warehouse:update`, `stock_setting:view/update`) ไม่มี `data-permission` ใหม่ (`UI_PERMISSION_LITERAL` จับเฉพาะ `page:`/`component:`) · ปุ่มซ่อมโครงสร้างผูกกับ `warehouse:update` ไม่ใช่ “super admin” เพราะฝั่ง API ก็ใช้สิทธิ์นี้ และหน้าเว็บไม่มี flag super admin ให้เช็ก · smoke เบราว์เซอร์ `admin-page-clicks.smoke.mjs` เพิ่มขั้น 6 กดทุกปุ่มใหม่ภายใต้ CSP
- **สิทธิ์หน้าใหม่ของ frontend:** `page:view_stock_transfers` ใน `apps/frontend-web/ui-permissions.manifest.json` (ชื่อพหูพจน์ให้ตรง `page:view_goods_receipts`) — ส่ง manifest อย่างเดียว ไม่เขียน grant migration (กับดัก deploy-order ใน `.claude/rules/permissions.md`) · super admin ได้จาก `permissions:sync` หลัง deploy · policy อื่นต้องรอ grant migration รอบถัดไป · **ไม่ได้รัน `permissions:sync` กับ DB ร่วม** (DB dev/prod ใช้ร่วมกัน — sync จะเพิ่มแถวและ grant ให้ super admin บนเครื่องจริงทันที) ตรวจแค่ว่า `scanUiPermissions()` อ่าน manifest แล้วได้ `resource=page_stock_transfers`

**กับดักที่เจอ (อ่านก่อนแตะเรื่องนี้อีก):**
1. **dedupe `stock_settings` ให้เก็บแถวที่แอปอ่านอยู่ ไม่ใช่แถว `updated_at` ล่าสุด** (เอกสารต้นทางว่าไว้อย่างหลัง) — `getOrCreate()` อ่าน `created_at ASC, id ASC` และ `PUT` แก้แถวนั้นเสมอ เลือกแถวอื่นจะสลับค่าที่ตั้งจริงด้วยแถวที่ไม่มีใครแตะ · migration `DedupeStockSettings` (เขียนมือ เพราะเป็นข้อมูล) ต้องอยู่ก่อน migration ที่ generate (`is_singleton` + unique + check) — timestamp จึงเรียงตามนี้
2. **`lft`/`rgt` ของแถวที่ถูกลบไม่ตรงกับ parent ไม่ใช่ข้อมูลเสีย** — `rebuildNestedSetTable` อ่านเฉพาะ `is_deleted = false` แถวที่ลบจึงเก็บค่าเก่าไว้ (กรณีในเอกสารต้นทางที่ lft/rgt ของคลังแม่ไม่ตรงกับคลังลูกคือลูกที่ถูกลบ) · restore rebuild ให้อีกครั้ง
3. **UPDATE ของ TypeORM ข้ามแถวที่ `deleted_at` ไม่ว่าง** (และ `UpdateQueryBuilder` ไม่มี `withDeleted()`) → restore ใช้ `repo.restore()` ก่อน แล้ว `repo.update()` ที่เหลือ
4. **`?filter=is_deleted||$eq||true` ใช้เปิดดูแถวที่ลบไม่ได้** — base list ตรึง `deleted_at IS NULL` ไว้ จึงต้องมี `findPaginatedIncludingDeleted` (ผ่าน `TypeOrmQueryBuilder` ตัวเดียวกัน)
5. **`@ResourceType` ระดับ method ถูกเมินเงียบ ๆ** (interceptor อ่านจาก class) → `rebuild-tree` เป็น controller ของตัวเอง ตอบ `warehouse-tree-rebuilds` ไม่ใช่ `warehouses`
6. **`MATERIAL_TRANSFER` ต้องมี `source_lot_id` ทุกบรรทัด** — ปฏิเสธคลังกลุ่ม/คลังที่ถูกลบ/ต้นทาง = ปลายทางอยู่แล้ว (ยืนยันด้วย smoke) · US-5 ฝั่ง backend จึงไม่ต้องสร้าง endpoint ใหม่
7. **smoke อ่าน DB ได้อย่างเดียว** (`db.query` ปฏิเสธ non-SELECT เพราะ DB ร่วมกับเครื่องจริง) — จึงทดสอบ rebuild-tree ด้วยการตรวจว่า tree ถูกและรอบสองได้ `rows_fixed = 0` ทดสอบกรณี lft/rgt เพี้ยนจริงได้เฉพาะใน unit
8. **ทดสอบ consumer ของ report-bc ผ่าน smoke ได้แค่ครึ่งเดียว** — แถว `low_stocks`/`expiry_alerts` เกิดจากสแกน cron เท่านั้น (ไม่มี endpoint) และ smoke เขียน DB ไม่ได้ จึงพิสูจน์ได้เฉพาะ "แก้ชื่อ → มีแถว outbox ปลายทาง `REPORT_SERVICE` ใน transaction เดียวกัน → relay ตั้ง `published_at`" (`report-bc/test/smoke/warehouse-rename-event.smoke.mjs`) · ตัว consumer ยืนยันด้วย unit + ยิงข้อความเข้าคิว `erp_report_queue` ตรง ๆ แล้วเห็น log `[WarehouseSnapshot] Renamed warehouse …` · broker (`/local-pp`) ใช้ร่วมกัน ถ้ามี report-bc อีกตัวแย่ง consume คิวเดียวกันอยู่ (dev อีกเครื่อง) log ของรอบ verify อาจไม่เห็นข้อความ — ตรวจ `outbox_events.published_at` แทน
9. **`?include_deleted=true` เดิมตอบแถวที่ลบโดยไม่มี `is_deleted`/`deleted_at`** — `TypeOrmQueryBuilder` ตัดคอลัมน์ soft-delete ออกจากทุก select (`EXCLUDED_RESPONSE_COLUMNS`) และ smoke เดิม assert `deleted_at !== null` ซึ่ง `undefined` ก็ผ่าน จึงไม่มีใครเห็นจน smoke เบราว์เซอร์ของหน้า admin หาปุ่ม “กู้คืน” ไม่เจอ · แก้ใน `findPaginatedIncludingDeleted` โดยเติม 4 คอลัมน์กลับเข้า `select` + smoke assert `is_deleted === true` และ `typeof deleted_at === 'string'` จริง · บทเรียน: assert ว่า "ไม่ใช่ null" กับ field ที่อาจหายทั้งก้อนไม่พิสูจน์ว่ามี

**ช่องว่างที่ยังเปิด:**
- guard เช็กแล้ว commit แต่ stock posting ไม่ได้ล็อกแถวคลัง จึงมีหน้าต่างเล็กมากที่ lot ใหม่เข้ามาระหว่างเช็กกับ commit
- บิล POS ที่พักไว้ (เอกสารต้นทางอ้าง) อยู่ฝั่ง sales-bc และ `pos_sales` ไม่มีสถานะ DRAFT → ไม่ได้นับ
- `erp-frontend` ยังมี fallback `selectStockWarehouses` ที่ใช้ทุกคลังเมื่อหาคลังปกติไม่เจอ ควรตัดพร้อมกับ guard ใหม่ ไม่งั้นข้อมูลเสียจะยังไม่มีใครเห็น
- ข้อมูลบนเครื่องลูกค้าที่แก้ด้วย SQL ไปแล้วไม่มีประวัติใน audit log — migration `DedupeStockSettings` จะรันบนเครื่องนั้นตอน deploy และเป็น no-op ถ้าเหลือแถวเดียว

**smoke ที่ตกและไม่เกี่ยว:** `goods-receipt-cancel-guard.smoke.mjs` ยืม AP invoice ที่ SUBMITTED จาก `erp_finance` มาใช้ (ไม่สร้างเอง) แต่ DB ร่วมตอนนี้ไม่มี → ตก precondition "need one SUBMITTED AP invoice" ไม่แตะโค้ดคลัง · เป็นรูปเดียวกับ "fixture ที่ยืมมาหายไป" ใน rules/testing.md

### 2026-12-07 · ยอดคงเหลือที่ยังตั้งหนี้ได้ของบรรทัดใบรับสินค้า สำหรับหน้าใบตั้งหนี้ (BE-71, `feat/be-71-ap-invoice-billable-grn-items` จาก main `fed0dd34`) — 🟡 **`pnpm verify finance-bc` + `pnpm verify inventory-bc` ครบ 6 ขั้นบน local (smoke ใหม่ `ap-invoice-billable-grn-items.smoke.mjs` + `goods-receipt-billable-by-supplier.smoke.mjs`) · `tsc -p tsconfig.json` 0 · ยังไม่ commit · สถานะ deploy เติมหลัง merge**

- **ทำ:** `GET /finance-bc/v1/ap-invoices/billable-grn-items?supplier_id=&exclude_ap_invoice_id=&s=&page=&limit=` (สิทธิ์ `ap_invoice:create` เดิม · ประกาศก่อน `:id`) · RPC ใหม่ฝั่ง inventory-bc `GoodsReceiptResources.GetSubmittedItemsBySupplier` (อ่านอย่างเดียว · ไม่มี migration) · สูตร "เหลือเท่าไร" แยกเป็น `remainingBillableQty()` (`ap-invoice/utils/billable-qty.util.ts`) ให้ create, update, submit และ endpoint ใช้ตัวเดียวกัน · `invoiced_qty` มาจาก `sumAlreadyInvoiced()` เดิม (SUBMITTED เท่านั้น สุทธิใบลดหนี้)
- **ต่างจากใบงาน:** ① ใบงานเขียนว่าเกิน 1 หน่วย → 400 แต่ของจริงคือ **409** (`ConflictException` ตอน create/submit) — ยึดพฤติกรรมจริง ② ไม่มี RPC "ทุกบรรทัดของผู้ขาย" มาก่อน (มีแต่ `GetGoodsReceiptItemById` ทีละ id) จึงเพิ่มที่ inventory-bc ใน PR เดียวกัน (ผู้ใช้เลือก) ③ ไม่ทำ `ignore_limit` — ใช้ `limit` สูงสุด 2000 ④ VAT ส่งเป็นข้อมูลแสดงผล (`vat_treatment` ปัจจุบันของสินค้า ค่าเดียวกับที่ create ใช้) ไม่เปลี่ยน contract ของ create (ผู้ใช้เลือก)
- **ข้อควรรู้:** แบ่งหน้าในหน่วยความจำของ finance-bc (ต้องรู้ยอดที่ตั้งหนี้ก่อนจึงรู้ว่าบรรทัดไหนเหลือ — inventory-bc แบ่งหน้าให้ไม่ได้) · ดึงสินค้าทีละ id เฉพาะหน้าที่ตอบ · inventory-bc ไม่ตอบ → 503 ไม่ใช่รายการว่าง · เทียบ DRAFT: ไม่นับว่าตั้งหนี้แล้ว (เหมือน create)
- **ไม่มีสิทธิ์ใหม่ · ไม่มี migration · ไม่มี error code ใหม่** · deploy: **inventory-bc ก่อน finance-bc** (finance-bc เรียก RPC ใหม่ — ถ้า inventory-bc ยังไม่ deploy endpoint จะตอบ 503/ไม่มีรายการ)
- **ต่อ:** FE-77 (หัวข้อ "แจ้ง frontend (FE-77)" ท้ายใบ BE-71)

### 2026-12-08 · IP จริงของผู้ใช้ใน log และ audit: เอา `request.ip` ที่ตรวจว่าเป็น IP จริง ๆ มาใช้ทุกจุด 🟡 **`pnpm verify auth` + `pnpm verify iam` ครบ 6 ขั้นบน local (smoke ใหม่ `login-client-ip.smoke.mjs`) · libs/common unit ผ่าน · `tsc -p tsconfig.json` 0 · ยังไม่ commit**

- **ช่องที่เจอ 2 จุด** (ส่วน login · access key · ABAC ใช้ `request.ip` อยู่แล้ว): ① `client_ip` ใน access log (`pino-http.config.ts`) อ่าน `X-Forwarded-For` **ค่าแรก** ซึ่ง client เขียนเองได้ → log ปลอมได้ ② `_context.user.ip_address` ที่ `MicroserviceClientService` ส่งต่อทุก BC อ่าน header `x-client-ip` / `x-client-user-agent` ซึ่ง **ไม่มีโค้ดไหนใน erp-api ตั้งค่า** (คอมเมนต์เดิมอ้าง `contextMiddleware` ที่ไม่มีในรีโปนี้) → ได้ `N/A` หรือค่าที่ client ส่งมาเอง
- **ที่แก้:** `resolveClientIp()` (`libs/common/src/utils/client-ip.util.ts`) = `request.ip` เฉพาะเมื่อ `net.isIP()` ยอมรับ ไม่งั้น socket peer ไม่งั้น `null` เพราะ peer ที่อยู่ใน `TRUST_PROXY` (127.0.0.1 ค่า default) ส่งข้อความอะไรมาเป็น `request.ip` ก็ได้ — ข้อความยาวเกิน `login_histories.ip_address varchar(64)` ทำให้ login ตอบ 500 · ใช้ใน login controller, `AccessKeyGuard`, ABAC `context.ip`, access log, call context · call context เอา IP/UA จาก request จริง และบน TCP hop ต่อ ๆ ไปใช้ `_context.user` ของต้นทาง (id, roles, ip, ua) แทนที่จะส่ง `N/A` ต่อ
- **กับดักที่จ่ายแล้ว:** log `client_ip` ต้องมาจาก `request.ip` แต่ pino-http เห็นแค่ raw request และ serialize `req` ครั้งเดียวใน middleware ซึ่ง Nest รันจาก `onRequest` hook ตัวแรกของ adapter → `addHook('onRequest')` ธรรมดา **รันช้าไป** (log ได้ `127.0.0.1` ทั้งที่ส่ง `X-Forwarded-For: 198.51.100.7`) ต้องใช้ `adapter.setOnRequestHook` (ช่องของ adapter เอง ยังไม่มีที่อื่นใช้) · ตรวจแล้วจาก `logs/verify/auth.run.log`: `client_ip` เป็น IP ที่ส่งมา และค่า junk ไม่หลุดเข้า log
- **ไม่ได้ port:** default `TRUST_PROXY` แบบเชื่อทุกวง private (ต้นทางที่ port มาเองก็แนะนำไม่ให้ใช้) — erp-api คง `127.0.0.1` + `100.64.0.0/10` และให้ตั้งรายการ proxy จริงต่อ env
- **smoke พิสูจน์ไม่ได้:** ว่า entry ที่ hop ซึ่ง *ไม่* อยู่ใน trust list เขียนมาถูกข้าม (runner ยิงจาก 127.0.0.1 ซึ่งเชื่อถืออยู่เสมอ) → ครอบด้วย unit test ของ resolver + ขั้นตอน curl 3 ข้อใน `infrastructure/README.md` § "Testing the client IP" (ต้องรันบนโดเมนจริงหลัง deploy) · `.env.example` มีคำอธิบาย `TRUST_PROXY` แล้ว
- **live-verify 2026-12-08 (deploy run ผ่าน · เครื่องรัน commit ที่ใหม่กว่าและรวมงานนี้ตามสาย ancestry · โดเมนจริง `https://erp-api.example.com`):** login ด้วย username ที่ไม่มีจริง 4 แบบ → **401 ทั้งหมด** (`X-Forwarded-For` ปลอมค่าเดียว · ปลอมเป็นสาย `10.9.9.9, 198.51.100.7` · ข้อความ 80 ตัวอักษร · ไม่ส่ง header) · ทั้ง 4 แถวใน `login_histories` เก็บ **IPv6 เดียวกัน = ที่อยู่ของเครื่องผู้ทดสอบ** (เทียบกับ `api64.ipify.org`) และ `source_key` เป็น /64 ของมัน · ไม่มีแถวไหนเก็บค่าปลอมหรือข้อความ junk · ลบแถวทดสอบ 4 แถวแล้ว → `TRUST_PROXY` บนเครื่อง deploy ครอบทุก hop และ Kong ต่อท้ายจริง · **ยังไม่ได้ทดสอบ:** เส้นทาง SSR/BFF (ไม่มีหน้าเว็บที่เรียก API จากฝั่ง server ใน erp-api) และ `client_ip` ใน access log บนเครื่องจริง (ไม่ได้เปิด log ของเครื่อง — ยืนยันบน local แล้วจาก `logs/verify/auth.run.log`)
- **ยังค้าง:** ~~live-verify บนโดเมนจริงหลัง deploy~~ → ทำแล้ว ดูบรรทัดบน · ถ้ามี SSR/BFF หน้า API ต้องส่ง `x-forwarded-for` ของผู้ใช้ต่อ (erp-api ฝั่ง iam เรียก auth ผ่าน TCP ไม่ใช่ HTTP จึงไม่มีปัญหานี้)

### 2026-12-07 · เครื่องมือ: `commit-guard` ตัดสินจาก checkout ที่ commit ลงจริง · `pnpm verify` ระบุชื่อ smoke ที่ตก · skill ใหม่ `fix-in-worktree` + `post-deploy-check` (`chore/tooling-hook-root-verify-tail-skills` จาก main `e3233fa4`) ✅ **ไม่แตะ `apps/**`/`libs/**` → ไม่มี `pnpm verify` ของ BC ที่ต้องรันเพิ่ม · ทดสอบตรง: matrix ของ hook 11 เคส + smoke `auth` บน local ผ่านพร้อมไฟล์ตกจำลอง**

- **เจอจาก:** งานแก้ช่องรั่ว basic auth (entry ด้านล่าง) ทำใน git worktree แต่ `commit-guard` อ่านสถานะของ checkout หลักเสมอ (หา root จากตำแหน่งไฟล์ hook) → commit จาก worktree ที่สะอาดถูกบล็อกเพราะ session อื่นมีงาน `apps/iam` ที่ยังไม่ verify ค้างในเครื่องหลัก · และ `pnpm verify` ตก smoke 1 ไฟล์โดยบอกแค่ "1 failed" เพราะ `--tail` 40 บรรทัดตัดชื่อไฟล์ที่ตกออก
- **`commit-guard`:** ตามรอย `cd` / `git -C` เริ่มจาก `cwd` ใน input ของ hook แล้ว `git rev-parse --show-toplevel` → ได้ root ของ checkout (worktree นับเป็น checkout ของตัวเอง, submodule plan-erp ข้ามเหมือนเดิม) · resolve ไม่ได้ (`cd $VAR`, โฟลเดอร์ไม่มี) → ตกกลับไปใช้ checkout ที่ไฟล์ hook อยู่ ไม่ปล่อยผ่าน · `scripts/hooks/lib/verify-state.mjs` รับ root เป็นพารามิเตอร์ (ค่าเริ่มต้นเดิม — Stop hook ไม่เปลี่ยน)
- **ข้อจำกัดที่ยอมรับ:** Stop hook (`verify-reminder`, `docs-sync-reminder`) ไม่รู้ว่า commit ลงที่ไหน จึงยังอ่าน checkout ที่ session เริ่ม — งานใน worktree คุมด้วย `commit-guard` กับ `pnpm verify` ไม่ใช่ Stop nudge และ Stop nudge อาจเตือนเรื่องงานของ session อื่นในเครื่องหลัก · เขียนไว้ใน `.claude/hooks/README.md`
- **`scripts/verify.mjs`:** hint ของขั้น smoke ระบุชื่อ + path ของทุกไฟล์ที่ตก (ลง `summary.json` ด้วย) และเขียน output เต็มไว้ที่ `logs/verify/<bc>.smoke.log`
- **skill ใหม่:** `fix-in-worktree` (ลำดับงานตั้งแต่ pull → worktree → ชุดพอร์ตของตัวเอง → test แดงก่อน → verify → docs → submodule ก่อน pin → rebase ทั้งสอง repo ถ้า main ขยับ → ลบ worktree) · `post-deploy-check` (รอ run → เทียบ version ด้วย ancestry ไม่ใช่เท่ากัน → ยิงตรวจแต่ status code → อ่านค่า env จาก `.env` บนเครื่อง ไม่ใช่รายชื่อ secret → ลำดับเปลี่ยน `ENV_FILE`)
- **กับดัก:** (1) worktree ทุกอันผูกพอร์ต 3001–3008 เหมือนกัน และ `pnpm verify` **adopt** process ที่ฟังอยู่แล้ว — สอง session ทดสอบโค้ดของกันและกันโดยไม่รู้ตัว (รอบทดสอบนี้เจอจริง: 3 ไฟล์ smoke ที่ไม่เกี่ยวตกเพราะ adopt) · ทางแก้: ย้าย `*_MODULE_HTTP_PORT` / `*_PUBLIC_URL` / `CORS_ORIGIN` ใน `.env` ของ worktree (ไม่ commit) ไปชุด 31xx/32xx แล้วดูบรรทัด `started` · Postgres กับ RabbitMQ vhost ยังใช้ร่วมกัน (2) `git worktree remove` ปฏิเสธ worktree ที่มี submodule — ต้อง `--force` หลังเช็กว่าสะอาดและ push ครบทั้งสอง repo (3) คำสั่ง Bash ที่มีข้อความ git กับ commit ติดกันอยู่ในสคริปต์ ถูก `commit-guard` ตัวเก่าตีเป็นการ commit — เขียนไฟล์ด้วยเครื่องมือเขียนไฟล์แทน heredoc ในคำสั่ง

### 2026-12-07 · หน้า admin ถอด `style-src 'unsafe-inline'` · self-host ฟอนต์ Sarabun · `report-uri` ✅ **`pnpm verify iam` 6/6 · libs/common unit 588/588 · `tsc -p tsconfig.json` 0 · commit `f909718f` · `54a3a960` · `d30a7268` · `80118d5c` · `d6faa825` → push main 2026-12-07 · deploy + live-verify ผ่าน (ดูด้านล่าง)**

- **ทำ:** CSP หน้า admin เหลือ `script-src 'self'` · `style-src 'self' 'nonce-…'` · `font-src 'self'` · `report-uri /iam/v1/csp-reports` — ไม่มี `'unsafe-inline'` และไม่มี origin ของ third-party เหลือในส่วน script/style/font
- **style:** `style="…"` 6 จุด → class (`um-skeleton-w-*`, `um-sidebar-nav-restoring`, `um-tree-cell`/`um-tree-toggle-spacer`) · ระยะเยื้องของต้นไม้ gl-accounts ตั้งผ่าน CSSOM หลัง render (`data-depth` → `el.style.paddingLeft` ซึ่ง CSP ไม่จำกัด) · **CodeMirror ใส่ theme เป็น `<style>`** (style-mod ใช้ `<style>` เสมอเมื่อ root เป็น document) — smoke ใน browser จับได้ 5 violation บน `print-templates/new` · แก้ด้วย nonce ต่อ response: `libs/common` `bootstrap.util.ts` ออก nonce ใหม่ทุก request ใต้ `/views` ที่ `preHandler` (ไม่ใช่ `onRequest` เพราะ @fastify/view ล้าง `reply.locals` ใน onRequest ของมันเอง) ส่งให้ template เป็น `cspNonce` และเติมแทน `'nonce-{nonce}'` ใน header (`applyContentSecurityPolicyNonce` — response ที่ไม่มี nonce เช่น 404 จะถูกตัด source นี้ทิ้ง) · หน้าได้ nonce ผ่าน `#adminPageConfig` → `window.__CSP_NONCE__` → `EditorView.cspNonce` ในตัว editor ทั้ง 3 ไฟล์ · nonce ใช้กับ style เท่านั้น ไม่ใช้กับ script
- **ฟอนต์:** `@fontsource/sarabun@5.3.0` (devDependency แบบ exact · ไม่ใช้ 5.3.1 เพราะเพิ่งออก 2026-12-06 · lockfile เขียนด้วย pnpm 10 แบบ `--lockfile-only` เหมือนรอบ lucide) · `public/vendor/fonts.entry.css` import น้ำหนัก 300–700 → esbuild รวมเป็น `vendor/fonts.css` + ไฟล์ฟอนต์ 40 ไฟล์ (484 KB รวมทุก subset — browser โหลดเฉพาะ subset ที่ใช้ตาม `unicode-range`) · เลิกใช้ `fonts.googleapis.com`/`fonts.gstatic.com`
- **report-uri:** โมดูลใหม่ `apps/iam/src/modules/csp-report` — `POST /iam/v1/csp-reports` (`@Public` + `@SkipCsrfCheck` เพราะ browser ส่งพร้อม cookie แต่ไม่มี header CSRF และผลของ request มีแค่บรรทัด log) · รับทั้ง `application/csp-report` และ `application/reports+json` (content-type parser จำกัด 16 KB ลงทะเบียนใน `onModuleInit`) · log ระดับ warn `CSP violation on <page>: <directive> blocked <what>` เก็บแค่ origin+path ของ URL (ตัด query ที่อาจมี token) · จำกัด 30 รายการ/นาที/process ส่วนที่เกินจะสรุปเป็นบรรทัดเดียว
- **ทดสอบ:** unit `csp-reports.service.spec.ts` (ทั้งสองรูปแบบรายงาน, ตัด query, จำกัดจำนวน) · libs `content-security-policy.util.spec.ts` (เติม/ตัด nonce, `isViewsRequest`) · smoke `security-headers` เพิ่มการตรวจ: ไม่มี stylesheet ข้าม origin · `script-src`/`font-src` เป็น `'self'` อย่างเดียว · `style-src` = `'self'` + nonce ที่ตรงกับ `adminPageConfig.cspNonce` และเปลี่ยนทุก response · `vendor/fonts.css` และไฟล์ฟอนต์เสิร์ฟได้ · `POST csp-reports` ทั้งสอง content type ได้ 204 แม้มี cookie csrf แต่ไม่มี header · smoke `admin-page-clicks` เพิ่มการตรวจว่าโหลด Sarabun ได้จริง (`document.fonts` มี face ที่ `loaded`)
- **Live-verify (deploy run 47857801973 — full deploy เพราะ lockfile เปลี่ยน · ทุก migration "No migrations are pending"):** ทุก BC `/health` = `a26d1e9f` · header หน้า login: `script-src 'self'` · `style-src 'self' 'nonce-…'` (nonce เปลี่ยนทุก response) · `font-src 'self'` · `report-uri /iam/v1/csp-reports` · HTML ไม่มี `fonts.googleapis.com` และไม่มี `style=` · `vendor/fonts.css` + woff2 ได้ 200 `font/woff2` · Chrome headless บนโดเมน (ไม่ login): Sarabun โหลดจริง (`document.fonts` face `loaded`, computed font = Sarabun) · `window.__CSP_NONCE__` มีค่า · ไม่มี violation อื่นนอกจาก beacon ของ Cloudflare · `POST /iam/v1/csp-reports` ได้ 204 และ**ขึ้นใน log ของ iam บนเครื่องจริง** พร้อมรายงานจริงจาก browser เรื่อง beacon ของ Cloudflare · editor CodeMirror ใน print template ต้อง login จึงยืนยันบนโดเมนไม่ได้ (ไม่ login บนโดเมนลูกค้า) — ยืนยันด้วย smoke `admin-page-clicks` บน local แทน (ก่อนแก้ 5 violation → หลังแก้ 0)
- **ข้อสังเกต → แก้แล้ว:** beacon ของ Cloudflare Web Analytics ถูกรายงานทุกครั้งที่เปิดหน้า admin · ผู้ใช้เลือกกรองออกจาก log (ไม่ปิดที่ Cloudflare) → `CspReportsService` ข้ามรายงานที่ blocked origin เป็น `https://static.cloudflareinsights.com` (`IGNORED_BLOCKED_ORIGINS`) · CSP ยังบล็อก beacon เหมือนเดิม เพียงไม่ log · ตรงกับ origin เป๊ะ ๆ — host อื่นที่ชื่อคล้ายยังถูก log (unit `csp-reports.service.spec.ts`) · commit `a7075e96`

### 2026-12-07 · basic auth ของเอกสาร API เทียบ path แบบ raw — สะกด path ต่างจาก canonical แล้วหน้า Scalar หลุด (`fix/api-docs-basic-auth-case-bypass` จาก main `4b21a06c`) 🟡 **`pnpm verify iam` ครบ 6 ขั้นบน local (รันโหมด basic auth: smoke `security-headers` เช็ก 3 path = 401 + variant ทุกตัวไม่ได้ 200) · spec 49/49 · หลัง rebase บน main `a26d1e9f` รอบแรกตก smoke 1 ไฟล์ (ไม่เห็นข้อความ เพราะ `--tail` default 40 ตัดท้าย log — ไฟล์ที่ไม่มีบรรทัด PASS คือ `abac-conditions` หรือ `admin-page-clicks`) รันซ้ำ `--steps=smoke --tail=400` ผ่านครบ 13 ไฟล์ · ยังไม่ merge/deploy**

- **เจอจาก:** ผู้ใช้เปิด `/iam/v1/api-docs` บนโดเมนจริงแล้วไม่ถูกถามรหัส → ยิงตรวจพบว่า (1) ฝั่งเซิร์ฟเวอร์ตอบ 401 ตามปกติ — ที่เปิดได้คือ cache รหัสของ browser (2) แต่ระหว่างไล่ตรวจเจอช่องจริงอีกเรื่อง: หน้า Scalar ของทั้ง 8 BC เปิดได้โดยไม่ใส่รหัสเมื่อสะกด path ต่างจาก canonical · หลุดแค่เปลือก HTML (ไม่ฝัง spec) — `/json-docs` ที่โดเมนจริงยังได้ 401 ทุก variant ที่ลอง
- **ต้นเหตุ:** `createApiDocsBasicAuthMiddleware` เทียบ `req.url` ดิบแบบแยกตัวพิมพ์ แต่ router จับ route ไม่ตรงแบบนั้น — middie (Scalar) ไม่แยกตัวพิมพ์ และ find-my-way (`/json-docs` `/classic-docs`) ถอด percent-encoding ก่อนจับ · ตัวตรวจกับ router จึงเห็น "path เดียวกัน" ไม่เหมือนกัน · บน spec ที่บูต Nest + Fastify จริงพบว่าฝั่ง `/json-docs` ก็หลุดได้เช่นกัน (โดเมนจริงไม่หลุดเพราะมี Kong ด้านหน้า — อย่าพึ่ง proxy เป็นด่านเดียว)
- **แก้:** `libs/common/src/utils/api-docs-basic-auth.util.ts` — normalize path ก่อนเทียบ (ตัด query/`;params`, ถอด encoding, ยุบ `/` ซ้ำ, resolve dot segment, lowercase) ทั้งฝั่ง request และ path ที่ครอบ · ถอดรหัสไม่ได้ → เทียบแบบ raw (over-match = ท้าทายเพิ่ม ไม่เคยปล่อยผ่าน) · spec เพิ่ม variant ต่อทั้ง 3 path บน harness Nest/Fastify จริง (แดง 8 ตัวก่อนแก้ → เขียว) · smoke `security-headers` ข้อ 4b: ถ้า canonical ไม่ใช่ 200 variant ต้องไม่ได้ 200
- **กับดัก:** (1) smoke นี้พิสูจน์ guard ได้เฉพาะตอน `SWAGGER_*` ตั้งอยู่ — `.env` local ไม่มี จึงเป็นโหมดเปิดและข้ามข้อ 4b · รัน `SWAGGER_USERNAME=… SWAGGER_PASSWORD=… pnpm verify iam` ถึงจะทดสอบจริง (2) `ENV_FILE` อ่านกลับไม่ได้ — ดูว่าตั้ง `SWAGGER_*` แล้วหรือยังให้อ่าน `.env` บนเครื่อง (ถูกเขียนทับจาก secret ทุก deploy จึงสะท้อน secret) แล้วยิงโดเมนจริง ไม่ใช่ดูรายชื่อ secret (3) `NODE_ENV=dev` + ไม่มี `SWAGGER_*` = เอกสารเปิด public
- **ยังค้าง:** merge เข้า main → deploy ทุก BC (แก้ใน `libs/common`) แล้วยิง variant บนโดเมนจริงซ้ำ · ไม่มีการเปลี่ยน endpoint/schema → ไม่แก้ SRS / api-workflow-guide

### 2026-12-07 · หน้า admin ถอด `script-src 'unsafe-inline'` · ปิด stored XSS ใน onclick ของแถวตาราง ✅ **`pnpm verify iam` 6/6 (smoke ใหม่ `admin-page-clicks.smoke.mjs` ใช้ Chrome headless) · `tsc -p tsconfig.json` 0 · commit `61ff48ce` · `75a4fabe` · `b32fe5ec` · `79dd26a6` · `ea2540dc` → push main 2026-12-07 · ผล deploy เติมด้านล่าง**

- **ปัญหาที่เจอระหว่างทำ (ร้ายกว่าที่วางแผนไว้):** ปุ่มในแถวตารางที่ JS ประกอบเป็นสตริง เช่น `onclick="confirmDeleteUser('${id}', '${escapeHtml(name).replace(/'/g, "\\'")}')"` — `escapeHtml()` เปลี่ยน `'` เป็น `&#39;` ไปก่อน `.replace` จึงไม่มีผล และ browser ถอด `&#39;` กลับเป็น `'` ก่อนรัน handler · ผู้ใช้ชื่อ `x'); …; ('` จึงรันโค้ดใน session ของแอดมินที่กดปุ่มลบ/รีเซ็ตรหัสในแถวนั้น · ยืนยันใน Chrome แล้วว่ารันจริง · รูปเดียวกันอยู่ใน users, roles, warehouses, uoms, tax-categories, tax-configs, document-types, print-templates, access-keys, permissions, sessions, gl-accounts · CSP เดิมมี `'unsafe-inline'` จึงไม่ได้กัน
- **แก้:** `public/js/page-actions.js` — markup บอกชื่อฟังก์ชันใน `data-on-<event>` (click | change | input | keyup | submit) · arguments เป็น JSON ใน `data-args` (อ่านด้วย `JSON.parse` ไม่ถูก eval) · ค่าสดใน `data-pass` = `value`/`checked`/`el`/`event` · listener ตัวเดียวต่อ event ที่ `document` แบบ capture (ลำดับเหมือน inline handler เดิม) · JS template ใช้ `actionAttrs(name, { on, args, pass })` ส่งค่าดิบ · `createAdminPage({ globals })` / `login.controller.js` ลงทะเบียนแทน `Object.assign(window, …)` · built-in `navigate`/`submitForm` แทน `location.href=` / `requestSubmit()` บนปุ่ม topbar · component `toolbar-action-button`/`topbar` (`action`/`args`/`pass`), `pager` (`pageAction`), `modal-head` (`closeAction`), `form-actions`, `form-header` ใช้ partial `ui/action-attrs.ejs` · `<script>` inline 6 จุด → `public/boot/head.js` (theme ก่อน paint + config globals + กัน form submit แบบ native ก่อน bundle โหลด) และ `boot/shell.js` (เปิด shell หรือส่งไป login + คืน scroll ของ sidebar) ทั้งคู่เป็น `<script src>` แบบ blocking ไม่ต้องใช้ nonce · config ของหน้า (`window.__*_API_BASE__`, timezone) มาจาก `<script type="application/json" id="adminPageConfig">` (เป็นข้อมูล ไม่ถูกรัน) แทน `config.ejs` ที่ลบแล้ว · CSP หน้า admin = **`script-src 'self'`**
- **smoke:** `apps/iam/test/smoke/admin-page-clicks.smoke.mjs` ขับ Chrome ผ่าน DevTools protocol ด้วย WebSocket ของ Node (`scripts/lib/headless-chrome.mjs` ไม่เพิ่ม dependency) · login ผ่านฟอร์มจริง · เปิด 34 หน้า (list + `/new`) ตรวจว่าไม่มี CSP violation หรือ uncaught error, ไม่มี `on*=` หรือ `<script>` inline และทุก `data-on-*` ถูกลงทะเบียน (915 element) · คลิกจริง: theme switch, tab, ปุ่ม toolbar เปิด modal แล้วปิดด้วย modal-head, เพิ่ม/ลบแถวเงื่อนไขของ policy · ฉีด `<img onerror>` ต้องถูกบล็อก · สร้างผู้ใช้ชื่อมี `'` แล้วกดลบในตาราง → dialog แสดงชื่อตรงตัว ไม่มีโค้ดรัน (ลบผู้ใช้ทิ้งท้าย suite) · smoke เดิม 3 ไฟล์ (gl-accounts, credit-documents, financial-statements) เปลี่ยนจาก regex `onclick=` เป็น `data-on-*`
- **กับดัก:** ① browser ต้องเปิดหน้าที่ host เดียวกับ `AUTH_PUBLIC_URL` (`localhost` ≠ `127.0.0.1`) ไม่งั้น login fetch ล้มเพราะ CORS — smoke เปลี่ยน host ให้เอง ② **smoke ของ iam รันพร้อมกับอีก session ไม่ได้** — port 3001–3008 และคิว RMQ ใช้ร่วมกัน อีก session ยึดหรือปิด port กลางทาง (auth หายไปโดยไม่มี error ใน log) ผลของทั้งสองฝั่งจึงเชื่อไม่ได้ · ดู `ps … verify.mjs` ก่อนรัน หรือย้าย port ใน `.env` ของ worktree ③ `boot/*.js` ต้องเป็น `<script src>` ธรรมดา (ไม่ใส่ `defer`/`async`/module) เพราะ theme ต้องลงก่อน paint
- **~~ยังเหลือ~~ → ทำแล้ว (ดู entry "หน้า admin ถอด `style-src 'unsafe-inline'`"):** `style-src 'unsafe-inline'` · Google Fonts · `report-uri`
- **Live-verify (deploy run 47850001048 — เฉพาะ iam, ไม่มี migration):** iam `/health` = `4b21a06c` · header หน้า login = `script-src 'self'` · HTML ไม่มี `on*=`/`<script>` inline · `boot/head.js`/`shell.js` ได้ 200 · Chrome headless บนโดเมน (ไม่ login): เปิด `/views/users` ตอนยังไม่ login → `shell.js` พาไป `/views/login?next=…` · theme มืดที่บันทึกไว้ขึ้นก่อน paint · config globals ครบ · ปุ่มแสดงรหัสผ่านทำงาน · ไอคอนครบ · ฉีด `onerror` ถูกบล็อก ไม่รัน
- **เจอระหว่าง live-verify:** Cloudflare แทรก `static.cloudflareinsights.com/beacon.min.js` (Web Analytics) เข้า HTML ที่ edge และถูก CSP บล็อก — เป็นแบบนี้มาตั้งแต่มี CSP (2026-12-04) ไม่ใช่ของรอบนี้ · ตั้งใจปล่อยให้บล็อก (หน้า admin ไม่รัน script ของ third-party) · ถ้าอยากให้ console สะอาด ให้ปิด auto-inject ของ Web Analytics สำหรับ hostname นี้ที่ Cloudflare

### 2026-12-07 · Branding & Themes — ชื่อระบบ/โลโก้/favicon/ธีมสีแบบ WordPress (เฟส A1 = API + เฟส B = Admin Console, `feat/iam-branding-theme-api` จาก main `a26d1e9f`) — 🟡 **`pnpm verify iam` ครบ 6 ขั้นบน local (smoke ใหม่ `branding.smoke.mjs` + `admin-page-clicks` ที่เปิดหน้าใหม่ใน Chrome ภายใต้ CSP + ทุกไฟล์เดิมผ่าน) · ทดสอบ flow จริงใน headless Chrome 27 จุด (อัปโหลดไป MinIO จาก browser, ตัวแก้สี, สำเนาธีม) · `tsc -p tsconfig.json` 0 · migration 2 ตัวรันบน local แล้ว generate ซ้ำ "No changes" · ยังไม่ commit · สถานะ deploy เติมหลัง merge**

- **มติ (ผู้ใช้ 2026-12-07):** ไม่ทำ microservice ใหม่ (อยู่ใน iam) · ธีม = ชุดสี light+dark + แบรนด์ ไม่ใช่สลับ layout · Admin Console ใช้แค่ชื่อ/โลโก้/favicon (ไม่ re-skin ตามธีม) · โลโก้ระบบแยกจากโลโก้บริษัทบนใบกำกับ (`company_profiles`) · seed ธีมเริ่มต้นต้องเป็นหน้าตาที่ frontend ใช้อยู่ → `io-flow-erp`
- **ทำ:** โมดูล `themes` + `branding` ใน `apps/iam` · ตาราง `themes`, `branding_settings` (migration `1796656454296-CreateBrandingAndThemes` generate จาก entity, แก้เฉพาะ prettier ของไฟล์ — SQL เหมือนเดิมทุกไบต์) · `1796656467963-SeedBuiltInThemes` (ข้อมูลล้วน: `io-flow-erp` = ค่า MUI ที่ frontend ใช้จริง flatten เป็น hex, `brand` = โทน Admin Console) · แถว `branding_settings` สร้างเองตอนอ่านครั้งแรกชี้ `io-flow-erp` · endpoint ทั้งหมดดู `api-workflow-guide.html#branding-theme` · SRS: `srs-p1.html` ส่วน 13
- **ต่างจากแผนที่อนุมัติ (ตั้งใจ):** ① สิทธิ์ตั้งชื่อ `theme:read|create|update|delete` และ `branding_setting:read|update` (ตาม `role:read` ของ iam ไม่ใช่ `:view`) ② ใช้ `PATCH` สำหรับแก้ ③ ไม่ทำ ETag — ใช้ `Cache-Control` อย่างเดียว ④ URL ภาพที่ `GET /branding` ตอบเป็น path แบบ relative (`/iam/v1/branding/logo?v=<sha1 ของ key>`) ⑤ เส้นทางภาพ (302) ไม่มี `@ResourceType` เหมือน PDF ของ report-bc ⑥ ธีมระบบแก้ไม่ได้ = 403, ลบธีมที่ใช้อยู่ = 409 โดย `ThemesService.delete` อ่าน `branding_settings` ด้วยชื่อตาราง (แบบ `RolesService` อ่าน `users_roles`) เพื่อไม่ให้ `ThemesModule ↔ BrandingModule` วนกัน
- **Rule of Second Use:** ตรรกะอัปโหลดโลโก้เป็นการใช้ครั้งที่ 2 ของ `CompanyLogoService` (finance-bc) — รอบนี้ **คัดลอกแล้วปรับ** เป็น `BrandAssetService` (รองรับ logo+favicon) ยังไม่ดึงขึ้น `libs/common` · ควรทำเป็นงานแยก: ย้ายตัวช่วยกลาง + spec + ทั้งสองจุดเรียกในครั้งเดียว (smoke `company-logo.smoke.mjs` คุมฝั่ง finance)
- **กับดัก/ข้อสังเกตที่เจอ:**
  1. `permissions:sync` **insert ซ้ำชน `uq_permissions_service_permission` เมื่อแถวนั้นถูก soft-delete ไปแล้ว** (ตอบ `422` "Key (service, permission)=… already exists") — มันไม่ "ชุบ" แถวที่ลบไป · เจอบน DB ร่วมเพราะ stack ของ session อื่นที่รันจาก main checkout สแกนโค้ดที่ยังไม่มี controller ของ branch นี้แล้ว soft-delete สิทธิ์ใหม่ทุกครั้งที่ sync · แก้ชั่วคราวด้วยการ restore 6 แถว (`is_deleted=false, deleted_at=null`) แล้ว smoke ผ่าน · ควรเปิด issue แยก: ให้ sync ชุบแถวที่ถูกลบ (ผลกระทบจริงเมื่อมีคนลบ route แล้วเพิ่มกลับ)
  2. `migration:generate:<bc> --name=` ต้องเรียกด้วย **`npm run`** (สคริปต์อ่าน `$npm_config_name`) — `pnpm run … --name=` ตอบ "Unknown argument: name"
  3. migration ที่ generate ใช้ double quote → `pnpm verify` ขั้น lint ตก (prettier) · รัน `eslint --fix` กับไฟล์นั้นก่อน
  4. data migration ที่ใช้ `$1` ทั้งใน `SELECT` และ `WHERE` ต้อง cast (`$1::varchar`) ไม่งั้น "inconsistent types deduced for parameter $1"
  5. `db.query()` ใน smoke อ่านอย่างเดียวและไม่รับ params — ลบ/แก้ข้อมูลผ่าน API เท่านั้น
  6. เฟส B ต้องจำ: ภาพจาก `/branding/logo` เป็น 302 ไป origin ของ MinIO → CSP ของหน้า admin ต้องเพิ่ม origin นั้นใน `img-src` (และ `connect-src` สำหรับ PUT จาก browser)
- **deploy + live-verify (2026-12-07, push main `776c9684` → deploy run สำเร็จ, เครื่องรัน `8e912e98` ซึ่งมี `776c9684` อยู่ใน ancestry):** บน `example.com` (env dev, ไม่ใช้ credential) `GET /iam/v1/branding` **200** ได้ชื่อ + ธีม `io-flow-erp` พร้อม token ครบ · `/branding/logo` และ `/branding/favicon` **404** (ยังไม่อัปโหลด) · `/branding/banner` **400** (ไม่ใช่ logo|favicon) · `/branding-settings` และ `/themes` **401** ไม่มี token · `/views/login` `/views/branding` `/views/themes` **200** · หน้า login แสดงชื่อระบบที่ตั้งไว้ · **ยังไม่ได้ยิงฝั่งที่ต้อง login บนโดเมนจริง** (ไม่มี credential ในเซสชัน) — ฝั่งนั้นพิสูจน์แล้วด้วย smoke + Chrome จริงบน local
- **เจอหลัง deploy:** ชื่อระบบบน dev เป็นค่าชั่วคราวของ smoke ("ระบบทดสอบ …") — บั๊กใน `branding.smoke.mjs` เอง: ขั้นคืนค่าอ่าน `system_name_th` ซึ่ง response ไม่มี (ถูกรวมเป็น `system_name: { th, en }`) จึงคืนไม่ได้ · แก้ + เพิ่ม assert แล้ว (commit แยก) · ข้อมูลบน DB ร่วมคืนเป็น "IO Flow ERP" ด้วย SQL ตรง (cache ของ `GET /branding` ใน Redis ค้างได้ ≤ 5 นาทีหลังนั้น เพราะ SQL ไม่ล้าง cache) · **บทเรียน:** smoke ที่แก้ข้อมูลร่วมต้อง assert ว่าคืนค่าสำเร็จ และอ่านชื่อฟิลด์แบบที่ response ส่งจริง ไม่ใช่ชื่อคอลัมน์
- **ไม่มี error code ใหม่ · สิทธิ์ใหม่ 6 ตัว** (`theme:*` 4 · `branding_setting:*` 2) — superadmin ได้เองหลัง `permissions:sync`
- **เฟส B (Admin Console) ทำแล้ว:** หน้า `branding` (singleton แบบ system-setting) + `themes` (list + form + modal ทำสำเนา, audit columns) · sidebar กลุ่ม "ระบบ" · manifest `page:view_branding` / `page:view_themes` (ไม่ใช้ migration seed ตาม Step 7 ของ skill `init-view` ซึ่งล้าสมัย — `permissions.md` ระบุว่า sync สแกน manifest และ superadmin ได้เอง) · `BrandingViewInterceptor` (global, เฉพาะ handler ที่มี `@Render`) เติม `branding` ให้ทุกหน้า → แท็บ/แถบด้านข้าง/หน้า login · โลโก้ที่อัปโหลดอยู่บน "chip" สีอ่อน (sidebar เป็นกรมท่าทั้งสองธีม) · CSP `connect-src` เพิ่ม origin ของ storage (`STORAGE_S3_PUBLIC_ENDPOINT` ?? `STORAGE_S3_ENDPOINT`) · `img-src` เดิมอนุญาต `https: http:` อยู่แล้วจึงไม่แก้ · **สีของ Console ไม่เปลี่ยนตามธีม** (ตามมติ)
- **แก้บั๊กระหว่างทาง (commit แยก):** `permissions:sync` ในแอปไม่ชุบแถวที่ถูก soft-delete — `repo.findOne` ต้องใส่ `withDeleted: true` (CLI ใช้ `ON CONFLICT … DO UPDATE` ถูกอยู่แล้ว) · เจอเพราะ stack ของ session อื่นรันจาก main checkout แล้ว sync ลบสิทธิ์ใหม่ของ branch นี้ทุกรอบ · **ผลต่อ deploy:** DB ร่วมที่มีแถวถูกลบอยู่ก่อนจะทำให้ sync ตอน deploy ชนเหมือนกัน → ต้อง merge commit นี้ **ก่อน/พร้อม** A1
- **กับดัก env ของ worktree ที่เลื่อน port (31xx):** นอกจาก `*_MODULE_HTTP_PORT` ต้องเลื่อน `CORS_ORIGIN` (ไม่งั้น login ของ browser smoke ถูก CORS บล็อก) และตั้ง `INVENTORY/SUPPLIER/SALES/FINANCE_PUBLIC_URL` ให้ตรง port (ไม่งั้นหน้า admin เรียกไป default `:3003…` แล้ว `Failed to fetch`) · `pnpm verify --steps=smoke` **ไม่ build ใหม่** (ใช้ dist เดิม) ต้องใส่ `--steps=build,smoke` หลังแก้ `src/**` · `--keep-alive` ปล่อย auth ตาย ต้องสตาร์ตเองถ้าจะทดสอบมือ · smoke ที่ใช้สิทธิ์ใหม่ต้อง `permissions:sync` ก่อน login ของ runner (JWT ถือสิทธิ์ ณ ตอน login)
- **ยังไม่ทำ:** A2 migration grant ให้ policy ที่ไม่ใช่ superadmin (ต้องรอ deploy A1 รอบหนึ่งก่อน ไม่งั้น grant 0 แถวเงียบ ๆ — ดู `.claude/rules/permissions.md`) · เฟส C frontend → issue `iotechsoft-company/erp-frontend#115` (assign perzent-pn; ดึง `GET /branding` ที่ `apps/web/app/layout.tsx`, `BrandingProvider`, `generateMetadata`) · dark mode ของ frontend ต้องทำ CSS-variables mode แยก · ทำสำเนาโลโก้ของ finance (`CompanyLogoService`) ขึ้น `libs/common` (Rule of Second Use)

### 2026-12-07 · สถานประกอบการของร้านบนหัวรายงานภาษีและใบพิมพ์ (BE-70, `feat/be-70-company-branch-on-tax-reports` จาก main `47e0cd44` · BE-69 merge แล้วก่อนเริ่ม) — 🟡 **`pnpm verify finance-bc` ครบ 6 ขั้นบน local (smoke ใหม่ `company-profile-tax-filing-branch.smoke.mjs` + ทุกไฟล์เดิมผ่าน) · `pnpm verify report-bc` 5 ขั้นผ่าน แต่ smoke ตก 1 ไฟล์ที่ไม่เกี่ยวกับงานนี้ (ดูด้านล่าง) · `tsc -p tsconfig.json` 0 · migration รันบน local แล้ว generate ซ้ำ "No changes" · `seed --dry-run` 15/15 · ยังไม่ commit · สถานะ deploy เติมหลัง merge**

- **มติ (ผู้ใช้ 2026-12-07):** สาขาเป็นข้อความอิสระ (ไม่เลือกจาก `company_branches`) · ส่งออกทั้ง `GET /vat-returns` และ `meta` ของ sales/purchase-documents · เลิก "สำนักงานใหญ่" ตายตัวในใบพิมพ์ทุกใบใน PR นี้
- **ทำ:** `company_profiles.tax_filing_branch` (varchar 100 nullable · PATCH ไม่ส่ง = คงค่าเดิม, null/"" = ล้าง) · `vat_return_filings.company_branch` (snapshot ตอนยื่น อ่านใต้ล็อกเดือน) · migration `1796631937111-AddCompanyTaxFilingBranch` (erp_finance · ไม่มี enum drift) · `GET /vat-returns` → `company_branch` · `meta.company_branch` ของทั้งสองรายการ · RPC `GetCompanyProfile` ส่ง `branch_label` = ค่าตั้งร้าน ไม่ตั้ง = "สำนักงานใหญ่" (`toIssuerBranchLabel()`) · แม่แบบ `vat-return.html` พิมพ์ `vat_return_branch_note_th`
- **ต่างจากใบงาน:** ① เลิกตายตัวที่ finance-bc จุดเดียว — ใบพิมพ์ 6 แม่แบบอ่าน `company_branch_label` อยู่แล้วจึง**ไม่ต้องอัปโหลดแม่แบบเหล่านั้น** · ต้องอัปโหลดแค่ `vat-return.html` ② ภ.พ.30 ใช้ param แยกและ snapshot ตอนยื่น เพราะ `company_branch_label` เป็นค่าสดที่ report-bc เติม จะทำให้เดือนที่ยื่นแล้วพิมพ์ซ้ำไม่เหมือนเดิม ③ ใบพิมพ์อื่นเป็นค่า ณ ตอนพิมพ์ ไม่ snapshot ต่อใบ
- **ไม่กระทบยอด:** เพิ่มฟิลด์ข้อความอย่างเดียว · unit ตรวจ `box_*` เท่ากันทั้งมี/ไม่มีสาขา · smoke ภ.พ.30 เดิมทุกไฟล์ผ่าน
- **ไม่มีสิทธิ์ใหม่ · ไม่มี error code ใหม่** · deploy: finance-bc + migration `erp_finance` · หลัง deploy อัปโหลดแม่แบบ `vat-return.html` ด้วย `PUT /report-bc/v1/print-templates/:id` (ไม่อัปโหลด = ข้อความเดิม ไม่พัง)
- **smoke report-bc ที่ตก (ไม่เกี่ยวกับงานนี้ · ยังไม่ได้ลองบน main):** `print-issued-caption.smoke.mjs` หยิบใบเสร็จ `RECEIPT` `is_counter_sale` สถานะ DRAFT ใหม่สุดบน DB ร่วม (ค้างจาก 2026-12-06 ไม่มีบิล POS ผูก) แล้ว finance-bc ปฏิเสธพิมพ์ด้วย 503 ตามกติกา BE-36 · ตกซ้ำ 2 รอบ · ทางแก้ที่ควรทำแยก: ให้ suite สร้างใบของตัวเอง หรือกันใบ DRAFT ที่ไม่มีบิลออกจากการเลือก

### 2026-12-07 · รายงานภาษีซื้อแสดงใบที่ไม่ได้สิทธิเครดิตภาษีเป็นตัวเลือก (BE-69, `feat/be-69-purchase-register-non-creditable` จาก main `bc051fa2`) — 🟡 **`pnpm verify finance-bc` ครบ 6 ขั้นบน local (smoke ใหม่ `vat-return-non-creditable-purchases.smoke.mjs` + ทุกไฟล์เดิมผ่าน) · `tsc -p tsconfig.json` 0 · ไม่มี migration · ยังไม่ commit · สถานะ deploy เติมหลัง merge**

- **มติ (ผู้ใช้ 2026-12-07):** query flag `include_non_creditable` บน `purchase-documents` (ไม่ใช่ endpoint แยก) · ใบที่ไม่ได้สิทธิ์จัดตามเดือนของ `document_date` · ยกเลิกข้ามเดือนใช้กติกา BE-58 · ใบผู้ขายไม่จด VAT **คงยอดเดิม แค่ติดป้าย**
- **ทำ:** `APInvoicesService.collectNonCreditableVatPeriod()` (ใบ `abbreviated_tax_invoice` · จัดด้วย `placeInVatPeriod()` จาก `document_date`) · แยกส่วนกลาง `findVatPeriodRows()` + `placeVatPeriodRows()` ให้ `collectVatPeriod()` ใช้ร่วม (พฤติกรรมเดิม) · ทุกแถวมี `is_input_vat_creditable` + `non_creditable_reason` (`APInvoiceNonCreditableReason` · `nonCreditableReasonOf()`) · `VatReturnPurchaseDocumentsQueryParamsDTO` · `meta.non_creditable_totals` มีเฉพาะเมื่อส่ง flag
- **ต่างจากใบงาน:** ① ใบงานเข้าใจว่าใบของผู้ขายไม่จด VAT ไม่อยู่ในรายงาน — จริง ๆ ใบเต็มรูป (ค่าเริ่มต้นของ `vendor_tax_invoice_type`) ของผู้ขายไม่จด VAT **อยู่ในรายการและใน `purchases_*_vat_price` ของ ภ.พ.30 มาตลอด** (vat 0 แต่ยอดซื้อเข้าถัง) → ผู้ใช้เลือกคงยอดเดิม ติดป้าย `supplier_not_vat_registered` · แถวที่ต่อท้ายด้วย flag จึงมีแค่ใบย่อ ② ใบที่เข้าทั้งสองเหตุแสดง `abbreviated_tax_invoice` (เหตุที่ทำให้ไม่เข้ายอด) ③ `vat_claim_period_start` ของแถวเป็น nullable ใน response (ใบย่อ = null)
- **ไม่กระทบยอด:** `GET /vat-returns` / print / filing ยังอ่าน `collectVatPeriod()` อย่างเดียว · unit กระทบยอดมี/ไม่มี flag · smoke `vat-return-non-creditable-purchases.smoke.mjs` ตรวจ `meta.totals` = `GET /vat-returns` = ผลรวมแถว
- **ไม่มี migration · ไม่มีสิทธิ์ใหม่ · ไม่มี error code ใหม่** · deploy: finance-bc อย่างเดียว
- **ค้าง (นอกขอบเขต):** ยอดซื้อจากผู้ขายไม่จด VAT ยังเข้าช่องยอดซื้อที่มีสิทธิของ ภ.พ.30 — ต้องตัดสินแยก (กระทบเดือนที่ยื่นแล้ว) · FE (หัวข้อ "แจ้ง frontend" ท้ายใบ BE-69)

### 2026-12-07 · สาขาของผู้ขายบนใบตั้งหนี้ (ข้อความอิสระ) สำหรับรายงานภาษีซื้อ (BE-61 ข้อ 3, `feat/be-61-supplier-branch` จาก main `47066a84`) — 🟡 **`pnpm verify supplier-bc` + `pnpm verify finance-bc` ครบ 6 ขั้นบน local (smoke ใหม่ `supplier-branch.smoke.mjs` + `ap-invoice-supplier-branch.smoke.mjs` + ทุกไฟล์เดิมผ่าน) · `tsc -p tsconfig.json` 0 · migration รันบน local แล้ว generate ซ้ำ "No changes" ทั้งสอง BC · `seed --dry-run` 15/15 · ยังไม่ commit · สถานะ deploy เติมหลัง merge**

- **มติ (ผู้ใช้ 2026-12-07 · ใช้แทนการยืนยันของสำนักงานบัญชี):** สาขาเป็น**ข้อความอิสระ**ช่องเดียว ไม่ตรวจรูปแบบ · ค่าเริ่มต้นมาจาก supplier แก้บนใบได้ · ใบเก่าว่าง · ไม่บังคับกรอก (ผู้ขายที่ยังไม่บันทึกสาขาเป็นค่าว่างได้) · เล่มที่/เลขที่ = `vendor_document_number` ช่องเดียว · วันที่ = วันที่บนใบของผู้ขาย แสดงในเดือนที่ใช้สิทธิ · ยอดติดลบของใบลดหนี้/ยกเลิกข้ามเดือนคงเดิม
- **ทำ:** `suppliers.branch` (supplier-bc · varchar 100 nullable · migration `1796626641802-AddSupplierBranch` · seed เติมค่า) · `ap_invoices.supplier_branch` (finance-bc · varchar 100 nullable · migration `1796626743697-AddApInvoiceSupplierBranch` · ไม่ backfill) · snapshot ตอนสร้าง: ค่าที่ส่ง > ใบที่อ้างถึง (ใบลดหนี้) > `suppliers.branch` ผ่าน RPC เดิม (`ISupplierLookupResult.branch`) · `PUT` ขณะ DRAFT แก้ได้ · trim + ข้อความว่าง = null (`ap-invoice/utils/supplier-branch.util.ts`) · ส่งออกใน `GET /ap-invoices`, `GET /vat-returns/purchase-documents`, `GET /vat-returns` → `prior_month_cancels[]`
- **ต่างจากใบงาน:** ① ใบงานขอ `supplier_branch_type` + `supplier_branch_code` แบบฝั่งขาย — ผู้ใช้เลือกข้อความอิสระช่องเดียว ② supplier-bc ไม่เคยมีข้อมูลสาขาเลย จึงต้องเพิ่มที่ supplier ด้วย (ใบงานเขียนเฉพาะ finance-bc) ③ ไม่มีแม่แบบ "รายงานภาษีซื้อ" ใน report-bc — PDF มาจาก report export ทั่วไปที่ FE ส่งคอลัมน์เอง จึงไม่แตะ report-bc
- **ไม่กระทบยอด:** แค่ select คอลัมน์เพิ่มใน `collectVatPeriod()` · smoke ตรวจว่า `input_vat` ขยับเท่า VAT ของใบเท่านั้น · smoke ภ.พ.30 เดิมทุกไฟล์ผ่าน
- **ไม่มีสิทธิ์ใหม่ · ไม่มี error code ใหม่** · ไม่ต้องอัปโหลดแม่แบบ · deploy: supplier-bc + finance-bc + migration `erp_supplier` และ `erp_finance` (finance-bc อ่าน `branch` แบบ optional จึง deploy ลำดับไหนก็ได้ — supplier-bc ยังไม่ deploy = ค่าเริ่มต้นเป็น null)
- **แยกใบ:** BE-69 แสดงใบที่ไม่ได้สิทธิเครดิตภาษีเป็นตัวเลือก · BE-70 สาขาของร้านบนหัวรายงาน (ค่าตั้งร้าน)
- **ต่อ:** FE (หัวข้อ "แจ้ง frontend — ข้อ 3" ท้ายใบ BE-61)

### 2026-12-07 · เดือนที่ใช้สิทธิภาษีซื้อแยกจากวันที่ใบของผู้ขาย — ใบซื้อมาช้าไม่ย้อนเข้าเดือนที่ปิดแล้ว (BE-60, `feat/be-60-ap-input-vat-claim-month` จาก main `cc8c4a25`) — 🟡 **`pnpm verify finance-bc` ครบ 6 ขั้นบน local (smoke ใหม่ `ap-invoice-vat-claim-month.smoke.mjs` + ทุกไฟล์เดิมผ่าน) · `tsc -p tsconfig.json` 0 · migration รันบน local แล้ว generate ซ้ำไม่มี diff · `seed --dry-run` 15/15 · ยังไม่ commit · สถานะ deploy เติมหลัง merge**

- **มติ (ผู้ใช้ 2026-12-07):** ก(1) อัตโนมัติ + เลือกเองได้ภายในกรอบ · ข(2) ทุกเดือนในกรอบปิด → ปฏิเสธ submit · ค backfill = เดือนของ `document_date` · ง หมดประเด็น (BE-59 merge แล้ว) · ส่งเดือนทาง body ของ `POST /ap-invoices/:id/submit` · **นักบัญชียืนยันกติกา ม.82/3 แล้ว**: กรอบ = เดือนของใบ M ถึง M+6 · ใบลดหนี้ผู้ขายลดในเดือนที่ได้รับ เลื่อนไม่ได้
- **ทำ:** คอลัมน์ `ap_invoices.vat_claim_period_start` (timestamptz nullable + index · migration `1796617484179-AddApInvoiceVatClaimPeriodStart` = generate + backfill ใบเต็มรูป SUBMITTED/CANCELLED) · `resolveVatClaimPeriod()` (`ap-invoice/utils/vat-claim-period.util.ts`) ตัดสินเดือนตอน submit โดยถามแต่ละเดือนผ่าน `VatPeriodLocksService.isPeriodOpenLocked()` (shared advisory lock ถือจน commit) · `collectVatPeriod()` เลือกใบด้วย `vat_claim_period_start` และส่งเดือนนี้เข้า `placeInVatPeriod()` แทน `document_date` → BE-58 ตัดสินจากเดือนที่ใช้สิทธิ · error code 400 ใหม่ 7 ตัว (`APInvoiceErrorCode` · รายการใน srs-p5 RULE `p5-vat-claim-month`)
- **ต่างจากใบงาน:** ① คอลัมน์ nullable ไม่ใช่ NOT NULL — DRAFT ยังไม่มีเดือน และใบกำกับอย่างย่อไม่ใช้สิทธิ (ม.82/5) ② ใบลดหนี้ผู้ขาย: ระบบไม่มี "วันที่ได้รับ" จึงใช้เดือนแรกที่ยังเปิดนับจากเดือนของใบ (ไม่มีเพดาน) และเลือกเดือนอื่นไม่ได้ ③ ใบเต็มรูปที่ VAT = 0 ไม่ถูกปฏิเสธเมื่อเกิน 6 เดือน (ไม่มีภาษีให้หมดสิทธิ) — ลงเดือนแรกที่ยังเปิด ④ `APInvoiceModule` import `VatReturnFilingModule` (ทางเดียว ไม่วน)
- **ข้อกฎหมาย:** ไม่มีค่าตั้งหรือการเลือกใดย้ายภาษีซื้อเข้าเดือนที่ปิดแล้ว · ใบที่ submit แล้วไม่ถูกย้ายเดือนเมื่อมีการยื่นภายหลัง · ยอด `GET /vat-returns` / `POST /vat-returns/print` ของทุกเดือนเดิมไม่เปลี่ยน (backfill ตรวจบน local: 319 แถว ไม่มีแถวที่เดือนต่างจาก `document_date`)
- **ไม่มีสิทธิ์ใหม่** · ไม่ต้องอัปโหลดแม่แบบ · deploy: finance-bc + migration `erp_finance`
- **trap ที่จ่ายแล้ว:** smoke ที่ต้องการ "เดือนก่อน tracking ที่ปิดติดกัน 7 เดือน" สุ่มไม่เจอบน DB local เพราะ suite อื่น reopen เดือนเก่าค้างไว้ถาวรทุกรอบ — ต้องไล่หาตามลำดับ (ดูใน smoke) และต้องเริ่ม 2020-01 เพราะ VAT7 ใน local เริ่มปีนั้น (ใบ VAT 0 ไม่มีวันหมดสิทธิ)
- **ต่อ:** FE-67 (หัวข้อ "แจ้ง frontend (FE-67)" ท้ายใบ BE-60)

### 2026-12-06 · แปลงสินค้า A ↔ B: จำคู่ + อัตราล่าสุด · ข้ามคลัง · ติดลบตามสวิตช์ · ยกเลิกลง movement ใหม่ · ป้ายในความเคลื่อนไหว (BE-68, `feat/be-68-product-conversion` จาก main `36af9768`) — 🟡 **`pnpm verify inventory-bc` ครบ 6 ขั้นบน local (smoke ใหม่ `product-conversions.smoke.mjs` + ทุกไฟล์เดิมผ่าน) · `tsc -p tsconfig.json` 0 · migration รันบน local แล้ว generate ซ้ำไม่มี diff · ยังไม่ commit · สถานะ deploy เติมหลัง merge**

- **ทำ:** module `product-conversion` ใน inventory-bc ต่อยอด REPACK (ไม่มีกลไกตัด/รับใหม่) · ตาราง `product_conversions` (1:1 กับ `stock_entries`, `idempotency_key` unique, ไม่มีคอลัมน์สถานะ — อ่านจากใบ) + `product_conversion_pairs` (คู่ไม่มีทิศ `product_a_id < product_b_id` CHECK) · migration `erp_inventory` `AddProductConversions1796556942959` · endpoint 6 ตัว (api-workflow-guide `#product-conversion`) · กติกาเต็ม srs-p3 §08 D12
- **REPACK เปลี่ยน:** รับ `to_warehouse_id` ได้ (เดิมต้อง null) · `StockEntriesService.prepareRepack()` / `postRepack()` สร้าง+submit ในทรานแซกชันของผู้เรียก · `cancel()` รับ `manager` + ตัวเลือกดึงคืนจากล็อตอื่น (ใช้เฉพาะการแปลง — ยกเลิกใบ REPACK ตรงยังใช้กฎเดิม) · SOURCE ที่ตัดลงล็อตค้างตัดยกเลิกได้แล้ว
- **ตัดสินใจ (ผู้ใช้ 2026-12-06):** ① ต้นทางไม่พอ + เปิดสวิตช์ → ส่วนที่ขาดคิดต้นทุนรับเข้าล่าสุดของต้นทาง (ไม่เคยรับ = 0) ไม่ปรับย้อน และ **ไม่ส่ง `stock.backorder_costed`** ตอนหักล้างหนี้ของ `STOCK_ENTRY` (finance-bc `handleBackorderCosted` ผูกกับ placeholder ของบิลขาย) — `BACKORDER_UNCOSTED_SOURCE_DOC_TYPES` · ② ยกเลิกตอนปลายทางถูกใช้: ดึงคืนจากล็อตที่สร้างก่อน → ล็อตอื่นของ B ในคลังนั้น FIFO/FEFO → ไม่พอ: เปิดสวิตช์ติดลบ / ปิด 409 `INSUFFICIENT_STOCK` · ③ หน่วยสต็อกเท่านั้น
- **ย้าย:** `reverseBackorderSlice` จาก `DeliveryIssuesService` ไป `StockPostingService` (ใช้ร่วมกับการยกเลิก REPACK) — `DeliveryIssuesService` ไม่ inject `BackordersService` แล้ว
- **ledger:** `GET /stock-ledger-entries` มี `conversion` ต่อแถว (LEFT JOIN หลัง LIMIT ไม่กระทบยอดสะสม/COUNT) · ใช้ SQL join แทน inject service เพื่อไม่ให้ module วน
- **ไม่มีสิทธิ์ใหม่** (`product:view` / `product:update`) · ไม่มี grant migration · หลัง deploy เช็คว่า role ที่ต้องแปลงสินค้ามี `product:update` จริง
- **กฎที่เปลี่ยน:** D10 (`allow_negative_stock` มีผลกับการแปลงด้วย) — srs-p3 + `.claude/rules/business-documents.md`
- **ต่อ:** FE-75

### 2026-12-06 · คอลัมน์ตารางสินค้าในใบพิมพ์ต่อประเภทเอกสาร — รหัสสินค้าไม่แสดงเป็นค่าเริ่มต้น (BE-67, `feat/be-67-print-item-columns` จาก main `69173f0e`) — 🟡 **`pnpm verify report-bc` ครบ 6 ขั้นบน local · `tsc -p tsconfig.json` 0 · ยังไม่ commit · สถานะ deploy เติมหลัง merge**

- **ทำ:** `document_types.print_visible_item_columns text[] null` (migration `erp_report` `AddDocumentTypePrintVisibleItemColumns1796551995930`) · ฟิลด์ใหม่ใน `…/print-settings`: `available_item_columns` / `default_visible_item_columns` / `visible_item_columns` · `PUT` รับ `visible_item_columns` (ค่านอก available → 400001) · กติกาที่ srs-p6 `#be67-print-item-columns` · API ที่ api-workflow-guide `#print-item-columns`
- **ตัดสินใจ:** `PUT …/print-settings` เปลี่ยนเป็น **ไม่ส่งคีย์ = คงค่าเดิม** ทั้ง `font_size` และ `visible_item_columns` (`null` = ค่าเริ่มต้น · body ว่าง → 400) — ย้อนข้อ "ต้องส่ง font_size ทุกครั้ง" ของ BE-66 (เข้ากันได้ย้อนหลัง: FE ที่ส่งทั้งคู่ยังทำงาน) · ค่าตั้งต่อ template code อยู่ `print-item-columns.constants.ts` (`PRINT_TEMPLATE_ITEM_COLUMNS`)
- **ตอนพิมพ์:** `toItemSubLines(items, { show_sku, show_name_en })` ประกอบบรรทัดรองฝั่ง server (ใช้ได้ทันทีหลัง deploy) · `PrintTemplatesService.render(id, params, options)` — options = `{ font_scale, hidden_item_columns }` แทนพารามิเตอร์ที่ 3 เดิม · `applyHiddenItemColumns()` ฉีด `<style>.col-<key>{display:none !important}</style>` · snapshot `params.print_visible_item_columns`
- **แม่แบบ 15 ไฟล์** ใส่ `col-<key>` + `.item-sub:empty{display:none}` · สลิป `receipt-slip` ใส่ที่ `<tr class="sku-row">` · `pos-credit-note-slip` แยก sku/vat เป็น span ของตัวเอง · ⚠️ **หลัง deploy ต้องอัปโหลดแม่แบบ (รวมของ BE-66 ครั้งเดียว)** ไม่งั้นคอลัมน์ในตารางไม่ซ่อน (บรรทัดรองไม่มีรหัสทันที)
- **ไม่มีสิทธิ์ใหม่** (ใช้ `document_print_setting:read|update` ของ BE-66)
- **ต่อ:** FE-73

### 2026-12-06 · ขนาดตัวหนังสือใบพิมพ์ต่อประเภทเอกสาร (BE-66, `feat/be-66-print-font-size` จาก main `5b625d5a`) — 🟡 **`pnpm verify report-bc` ครบ 6 ขั้นบน local · `tsc -p tsconfig.json` 0 · ยังไม่ commit · สถานะ deploy เติมหลัง merge**

- **ทำ:** `document_types.print_font_size smallint null` (migration `erp_report`) · `GET /document-types/print-settings` · `GET|PUT /document-types/:id/print-settings` `{ font_size: 8–32 | null }` · response มี `default_font_size` (ขนาดฐานของแม่แบบ อ่านจาก `PRINT_TEMPLATE_BASE_FONT_SIZES` ต่อ `print_templates.code` — 11 ทั่วไป, 10 สลิปใบลดหนี้/คืน, 10.5 ภ.พ.30) · กติกาที่ srs-p6 `#be66-print-font-size` · API ที่ api-workflow-guide `#print-font-size`
- **ตอนพิมพ์:** `applyPrintFontScale()` ใส่ `--print-font-scale` เป็น inline style บน `<html>` · แม่แบบ 21 ไฟล์เปลี่ยนทุก `font-size: Npx` เป็น `calc(Npx * var(--print-font-scale, 1))` · snapshot `params.print_font_size`
- **สลิป `receipt-slip.html`:** ตารางสินค้าเปลี่ยนจาก 4 คอลัมน์ mm ตายตัวเป็นบรรทัด flex — ที่ 20px ยอดหลักแสน "ราคา" กับ "รวม" เคยพิมพ์ทับกัน · ที่ขนาดเดิมภาพ render เหมือน main
- **สิทธิ์ใหม่** `document_print_setting:read|update` + UI `page:view_document_print_settings` / `component:btn_update_document_print_setting` · ไม่มี grant migration (ผู้ดูแลให้ผ่าน Policy Generator) — ⚠️ หลัง deploy ต้อง `permissions:sync` แล้วให้สิทธิ์ role ร้านก่อน FE-73 ใช้งาน
- **หลัง deploy อัปโหลดแม่แบบ 21 ไฟล์** (`PUT /print-templates/:id` เทียบ `html_hash`) — ก่อนอัปโหลดค่าที่ตั้งไม่มีผล · ถ้าทำ BE-67 ต่อทันที อัปโหลดครั้งเดียวหลัง BE-67
- **ข้อจำกัดที่รู้:** A4 ที่ 32 กรอบหัวเอกสาร/หัวคอลัมน์แคบล้น (ที่ 20 ปกติ) — ไม่ลดเพดานตามที่ใบงานสั่ง · ถ้าร้านใช้จริงเกิน ~24 บน A4 ค่อยเปิดใบจัดหัว A4 ใหม่
- **ต่อ:** BE-67 (เพิ่มคอลัมน์ที่แสดงในตารางสินค้าบนโครง print-settings เดียวกัน) → FE-73

### 2026-12-05 · ตั้งค่า "แสดงชื่อสินค้าเต็ม" ขาย/จัดซื้อ (BE-64, `feat/be-64-show-full-product-name-setting` จาก main `d6d0a791`) — ⏳ **สถานะ deploy เติมหลัง merge**

- **ทำ:** คอลัมน์ `should_show_full_product_name boolean NOT NULL DEFAULT false` ใน `sales_settings` และ `supplier_settings` · GET/PUT endpoint เดิม · PUT ไม่ส่งคีย์หรือส่ง `null` = คงค่าเดิม · ลง setting audit log · กติกาที่ srs-p4 `#be64-full-product-name`
- **ไม่มีสิทธิ์ใหม่** (สวิตช์อยู่ใต้ `sales_setting:update` / `supplier_setting:update` เหมือนสวิตช์ข้างเคียง) · ไม่แตะ response ของสินค้า/เอกสารและใบพิมพ์
- **ต่อ:** FE-71 (สวิตช์ในหน้าตั้งค่า + ส่ง `expanded` ให้ `TruncatedText`)

### 2026-12-05 · หน้า admin ไม่โหลด script จาก CDN: lucide + Pico self-host · แผนถอด `'unsafe-inline'` ⏳ **`pnpm verify iam` 6/6 · Chrome headless: ไอคอน render ครบ · commit `eeb792a2` → push main 2026-12-05 (lockfile เปลี่ยน → redeploy ทุก BC)**

- **ปัญหา:** `head-assets.ejs` โหลด `https://unpkg.com/lucide@latest` (ไม่ pin, ไม่มี SRI) ทุกหน้า admin — เวอร์ชันใหม่ที่ unpkg เสิร์ฟ (หรือ package ที่ถูกยึด) รันในหน้าที่แอดมิน login อยู่ทันที · Pico จาก `cdn.jsdelivr.net` pin แค่ `@2`
- **แก้:** `lucide@1.87.0` + `@picocss/pico@2.1.1` เป็น devDependency แบบ exact — lockfile สร้างด้วย **pnpm 10 (เวอร์ชันเดียวกับ CI)** แบบ `--lockfile-only` (pnpm 12 ในเครื่องเขียน key ของ 430 snapshot ใหม่ทั้งที่ไม่มีเวอร์ชันไหนเปลี่ยน เสี่ยง `--frozen-lockfile` บน CI) · ไม่ใช้ 1.88.0 ซึ่งเป็น `@latest` ตอนนั้น เพราะเพิ่งออก 3 ชั่วโมง — pnpm 12 จะใส่ `minimumReleaseAgeExclude` ข้ามกฎอายุขั้นต่ำให้เอง (ลดการป้องกัน supply-chain ในงานที่ตั้งใจเพิ่ม) · ไอคอนทุกชื่อที่หน้า admin ใช้ (55 ชื่อตรง + ชื่อที่ JS ประกอบ) มีใน 1.87.0 · `apps/iam/public/vendor/lucide.entry.js` รวม lucide และคงรูป `window.lucide.createIcons()` (เรียกที่ `utils.js` จุดเดียว) · `build-assets.mjs` `VENDOR_JS` / `VENDOR_FILES` ออกไปที่ `dist/public/vendor/` · CSP หน้า admin เหลือ `script-src 'self' 'unsafe-inline'` และ `style-src` มีแค่ Google Fonts · smoke `security-headers` ตรวจว่าไม่มี `<script src>` ข้าม origin และ vendor เสิร์ฟจาก origin ตัวเอง · ขนาด `lucide.js` 955 KB ดิบ แต่ gzip 122 KB เท่ากับ UMD เดิม · **lockfile เปลี่ยน → deploy รอบนี้ redeploy + migrate ทุก BC** (ไม่มี migration ค้าง)
- **~~ยังเหลือ~~ → ทำแล้ว 2026-12-07 (ดู entry "หน้า admin ถอด `script-src 'unsafe-inline'`" — dispatcher `data-on-*` + `boot/*.js` แทน nonce) · แผนเดิม:** ถอด `script-src 'unsafe-inline'` ต้องย้าย inline handler 121 จุดใน 48 ไฟล์ (81 ใน EJS, 40 ใน HTML ที่ JS ประกอบเป็นสตริง, 91 ฟังก์ชัน) และ `<script>` inline 6 จุด · ปัจจุบันฟังก์ชันถูกผูกเข้า `window` ที่ `admin-page.js` (`Object.assign(window, …)`) และ argument เป็น JS inline (`updateConditionRow('${id}', 'condition_key', this.value)`) · แผน: dispatcher กลางตัวเดียวฟัง `click`/`change`/`input`/`submit` ที่ `document` อ่าน `data-action` + `data-*` · ย้ายทีละหน้า · `<script>` inline ที่ต้องรันก่อน paint (theme) ใช้ nonce ต่อ response แทน · เพิ่ม smoke ที่ใช้ headless Chrome คลิกจริงต่อหน้า (smoke ตอนนี้เช็คแค่ render + การผูก handler) · สุดท้ายถอด `'unsafe-inline'` แล้วเปิด `report-uri` ดูว่ามีอะไรหลุด · Google Fonts ยังเป็น third-party (CSS + font, ไม่ใช่ script) — self-host ได้ภายหลัง

### 2026-12-05 · Gotenberg allow-list: `--chromium-allow-list=^file:///tmp/.*` บนเครื่องจริง + repo ✅ **ใส่บนเครื่องแล้ว · smoke report-bc 21/21 ผ่านกับตัวจริง · repo compose commit `9ddfde0d` → push main 2026-12-05**

- **พบ:** container ที่รันอยู่บนเครื่อง deploy **ไม่มี allow-list หรือ deny-list เลย** — `/root/infra-erp/docker-compose.yml` บนเครื่องเป็นไฟล์ที่ copy มาวางเอง (ไม่ใช่ git) จึงไม่ตรงกับ repo · deny-list ใน repo ก็ยังรั่ว: เทียบแค่ตัวเลข IP (127/10/172.16/192.168/169.254) ไม่ครอบ `localhost` และชื่อ service ใน network เดียวกัน (`erp-minio`, `erp-redis`, `erp-db`, `erp-rabbitmq`) · CSP meta ที่ report-bc ฉีดกันได้แค่ subresource กัน `location.href = ...` ไม่ได้ และพอร์ต 3009 บนเครื่องเปิดทั้ง LAN (ใครใน LAN ก็ส่ง HTML ตรงเข้าได้ ข้าม CSP)
- **ทดสอบก่อนใส่ (container ชั่วคราว 2 ตัวบนเครื่อง, loopback, network `infra-erp_default`, `gotenberg:8`):** ไม่มี list (= ตัวจริงตอนนั้น) → template `fetch('http://erp-minio:9000/...', {mode:'no-cors'})` ส่งถึง (`FETCH-SENT`) และ `location.href` ไป MinIO **พิมพ์หน้า MinIO ลง PDF ได้** · มี allow-list → fetch ถูกบล็อก (`FETCH-BLOCKED`) และ navigation ได้แค่หน้า error ของ Chrome · template ที่มีฟอนต์ `data:` (THSarabunNew), รูป `data:` และ JS ได้ผลเหมือนกันทั้งสองตัว (allow-list ไม่กรอง `data:`) · สัญญาณอ่านจาก `/Title` ของ PDF (เครื่องไม่มี pdftotext) · ลบ container ทดสอบแล้ว
- **ใส่จริง:** backup `/root/infra-erp-backups/docker-compose.yml.*.before-gotenberg-allow-list` → เพิ่ม flag หลัง `--api-timeout=30s` → `docker compose up -d erp-gotenberg` (healthy ใน 1 วินาที) → ยิงชุดเดิมกับตัวจริง: render ✅ fetch BLOCKED ✅ navigation blocked ✅ → `pnpm verify report-bc --steps=smoke` 21/21 ผ่าน (รวม logo, ฟอนต์, banded paginator, สลิป, ภ.พ.30, export 5,000 แถว)
- **repo:** `infrastructure/infra-erp/docker-compose.yml` เปลี่ยน deny-list → allow-list พร้อมเหตุผล (ตรวจด้วย `docker compose config` บนเครื่อง ใส่ค่าหลอกให้ตัวแปรที่บังคับ) · ไม่อยู่ใน `INFRA_PREFIXES` จึงไม่ trigger redeploy BC
- **พอร์ต 3009 เปิด LAN — ตัดสินใจปล่อยไว้ (ผู้ใช้เลือก 2026-12-05):** เครื่อง dev ของทีมตั้ง `GOTENBERG_URL` ชี้มาที่เครื่องนี้ · เมื่อมี allow-list ผู้ส่งตรงจาก LAN อ่านได้แค่ไฟล์ชั่วคราวของงานตัวเอง เหลือแค่ใช้ CPU ฟรี · กลับไป bind `127.0.0.1` ตอนแยกเครื่อง production จริง (ทางเลือก basic auth ต้องแก้ `GotenbergService` + `.env` ทุกเครื่อง — ไม่ได้ทำ)
- **ค้าง / ต้องรู้:** compose บนเครื่องยังเป็นไฟล์แยกจาก repo — แก้ที่หนึ่งต้องแก้อีกที่ด้วยมือ · ~~**erp-installer** (repo แยก, `erp-installer-guide.html`) ใช้ deny-list ของตัวเอง ("เว็บภายนอกผ่าน") — ควรพิจารณา allow-list แบบเดียวกัน เพราะ template ของ erp-api ใช้แค่ `data:` อยู่แล้ว (CSP บังคับ)~~ → **ทำแล้ว 2026-12-08:** erp-installer `0d6259e` เปลี่ยน `infra/docker/compose.yaml` เป็น `--chromium-allow-list=^file:///tmp/.*` (network `pdf` แยกยังอยู่) · ทดสอบ 8.40.0 (เวอร์ชันที่ installer ตรึง — เครื่อง dev ยังเป็น 8.34.0) ด้วย container ทิ้งบนเครื่อง deploy เทียบกับตัวควบคุมที่ไม่มี list: ตัวควบคุมรั่วทั้ง fetch ไป container อื่น, `location.href` ไป container อื่น และ fetch https://example.com · ตัวที่มี allow-list บล็อกครบ · inline JS + รูป `data:` render เหมือนกัน · ลบ container / network / image ทิ้งแล้ว ไม่แตะ `erp-gotenberg` ตัวจริง · เครื่องลูกค้าที่ติดตั้งแล้วต้องรัน `install-infra.ps1` ซ้ำ (`docs/windows.md` ของ installer)

### 2026-12-05 · ยิงยืนยัน + แก้ช่องโหว่ auth/ABAC จากการอ่านโค้ด (ข้อ ④ ของ entry 2026-12-04) ✅ **(d)(a)(b) commit `7c4bee94` · `239c54d4` · `e581a418` → push main 2026-12-05 (migration รันบน DB ร่วมก่อนแล้ว) · `pnpm verify auth` + `pnpm verify iam` 6/6 · `tsc -p tsconfig.json` 0 · รอบ 2 (IPv6 /64 + เพดานบัญชี + (c)): `pnpm verify auth` + `pnpm verify iam` 6/6 · `tsc -p tsconfig.json` 0 · migration 2 ตัวรันบน DB ร่วมแล้ว · commit `1578073a` · `ddf1b903` · `1a566663` + smoke `84a342e0` → push main 2026-12-05 · deploy + live-verify ผ่าน (ดูด้านล่าง)**

- **ยิงยืนยันบน local (ผู้ใช้ทดสอบ `sec5-*` เท่านั้น ลบทิ้งหลังทดสอบ):** (c) เปลี่ยนรหัสผ่าน session A แล้ว session B ยังใช้ได้ (200) และ refresh token ของ B ยังต่ออายุได้ (200) · (d) อีกคนยิงรหัสผิด 5 ครั้ง → เจ้าของใส่รหัสถูก 403 "This account is currently blocked." · (a) ปกติ 403 → เติม `?context.ip=<IP ที่เงื่อนไขอนุญาต>` ได้ 200 · (b) ยืนยันจากโค้ด (ยังไม่มี route ใช้ `@UseAccessKey`) · เงื่อนไข ABAC ใน DB ตอนนี้มีแค่ 2 แถวของ policy ทดสอบที่ลบแล้ว → (a) ยังไม่เปิดจริง แต่จะเปิดทันทีที่แอดมินตั้งเงื่อนไข
- **(d) ล็อกบัญชี → ล็อกคู่ (บัญชี, IP):** `blocked_users.ip_address` (null = ทั้งบัญชี) + index `login_histories (ip_address, logged_in_at)` (migration `ScopeLoginLockoutToSourceAddress`, TypeORM generate) · ผิด 5 ครั้ง/15 นาทีจาก IP เดียว → ล็อกคู่นั้น 30 นาที · IP เดียวผิดรวม 30 ครั้ง/15 นาที (ทุก username รวมที่ไม่มีจริง) → 429 ก่อนค้นบัญชี · นับเฉพาะครั้งที่ผิดใน DB (ข้าม process) ไม่ใช้ `@fastify/rate-limit` เพราะนับทุก request ต่อ process และจะจำกัดทั้งออฟฟิศที่ออก IP เดียว · refresh ตรวจเฉพาะการล็อกทั้งบัญชี · `request.ip` บนเครื่อง deploy เป็น IP จริงของผู้ใช้ (login_histories 3 วัน: IP สาธารณะ 7 ค่า, `TRUST_PROXY` ตั้งไว้) — **ถ้า `TRUST_PROXY` ผิด ทุกคนจะเป็น IP ของ Kong และ cap 30 ครั้งจะจำกัดทุกคนรวมกัน** · smoke `apps/auth/test/smoke/login-lockout.smoke.mjs` (จำลอง IP ด้วย `X-Forwarded-For` เพราะ trustProxy default เชื่อ 127.0.0.1 · ใช้ IPv6 `2001:db8::/32` สุ่มต่อรอบ กันนับข้ามรอบ)
- **(a) ABAC context:** `libs/common/src/utils/abac-evaluation-context.util.ts` — `context.ip` / `context.current_time` เขียนทีหลังสุด เขียนทับไม่ได้ · ค่าจาก request ใส่ prefix `request.params.*` / `request.query.*` / `request.body.*` · คีย์อื่นไม่มีค่า → fail closed · `context.current_time` เติมศูนย์ (`09:05`) — เดิม `9:05` ซึ่งเทียบสตริงแล้วมากกว่า `18:00` ทำให้ "ห้ามหลัง 18:00" มีผลตั้งแต่ 9 โมง · แก้ตัวอย่าง key ใน DTO และรายการแนะนำในหน้า policy (เดิม `department`/`created_by`/… ไม่มีตัวไหน server ตั้งให้เลย) · smoke `apps/iam/test/smoke/abac-conditions.smoke.mjs`
- **(b) Access key:** source IP จาก `request.ip` (ผ่าน `TRUST_PROXY`) แทน `X-Forwarded-For` ตัวแรก · string-to-sign รวม query (`method\npath?query\ntimestamp\nsha256(body)`) · spec `access-key.guard.spec.ts`
- **live-verify รอบ 1 (deploy `ad272989`, โดเมนจริง `https://erp-api.example.com`):** ทุก BC ตอบ version ที่ push · migration `ScopeLoginLockoutToSourceAddress` บันทึกแล้ว (deploy ตอบ "No migrations are pending" เพราะรันก่อน) · login ด้วย username ที่ไม่มีจริง 4 ครั้ง → 401 ทั้งหมด, บันทึก 4 แถว **address เดียว (IP จริงของผู้ทดสอบ)**, ส่ง `X-Forwarded-For` ปลอมไปแล้ว **ไม่ถูกบันทึก** → ปลอม IP ผ่านโดเมนหลบการนับไม่ได้ · ไม่ login ด้วยรหัสจริงบนโดเมน customer-facing และไม่ยิงถึง cap 30 เพราะจะล็อกทั้งออฟฟิศที่ออก IP เดียวกัน
- **พบจาก live-verify → แก้รอบ 2: IPv6.** client ของผู้ทดสอบเข้าทาง IPv6 · ลูกค้าหนึ่งรายได้ทั้ง /64 → นับราย address = เปลี่ยน address หลบ cap 30 และหลบล็อก (บัญชี, IP) ได้ไม่จำกัด → เดารหัสบัญชีเดียวได้ไม่จำกัด (แย่กว่าก่อนแก้ซึ่งล็อกทั้งบัญชี) · แก้: `login_histories.source_key` = IPv4 หรือ IPv6 /64 (`apps/auth/src/modules/auth/utils/login-source-key.util.ts`) ใช้นับและล็อกแทน `ip_address` (ยังเก็บ IP ดิบไว้ audit) · `blocked_users.ip_address` เก็บ source key · เพิ่มเพดานบัญชี: ผิดรวม 100 ครั้ง/15 นาทีจากทุกแหล่ง → ล็อกทั้งบัญชี 30 นาที (ต้องใช้ 20 แหล่งถึงจะล็อกเจ้าของได้) · migration `CountLoginFailuresPerIpv6Prefix` (ลบ index `ip_address` เพิ่ม `source_key` + index)
- **(c) แก้รอบ 2:** `refresh_tokens.session_jti` (migration `LinkRefreshTokensToSessions`) ผูก refresh token กับ session ที่ออก · `SessionsService.endUserSessions(user, reason, by, keepJti?)` · เปลี่ยนรหัสเอง → ตัด session + refresh token เครื่องอื่น เก็บเครื่องที่เปลี่ยน (token ที่ออกก่อนมีคอลัมน์ = null → ถูกตัด) · แอดมินรีเซ็ตรหัส → ตัดทั้งหมด (เดิมแค่ตั้ง must_change บน session) · iam ตั้งสถานะเป็นไม่ active / ลบผู้ใช้ → RPC ใหม่ `auth.sessions.end-all-for-user` (`SessionEventsController`) ตัดทั้งหมด · RPC ไม่ตอบ → iam log error ไม่ fail (การเปลี่ยนใน iam commit แล้ว และ refresh ถาม iam อยู่แล้ว) · ลบผ่าน `manager` ของ caller → ไม่เรียก RPC (ห้ามข้าม BC ใน transaction ที่ยังเปิด) · smoke `apps/auth/test/smoke/sessions-end-on-password-change.smoke.mjs` · หน้าบ้าน: เปลี่ยนรหัสแล้วเครื่องอื่นได้ 401 และ login อาจได้ 429 (api-workflow-guide)
- **live-verify รอบ 2 (deploy `84a342e0`, โดเมนจริง `https://erp-api.example.com`):** ทุก BC ตอบ version ที่ push · deploy ตอบ "No migrations are pending" (รัน 2 ตัวไว้ก่อนแล้ว) · บน DB: `login_histories.source_key` + `refresh_tokens.session_jti` มีแล้ว, index `source_key` ใหม่อยู่ index `ip_address` เดิมถูกลบ, migration ทั้งสองบันทึกแล้ว · login ด้วย username ที่ไม่มีจริง 3 ครั้ง → 401 ทั้งหมด · ทั้ง 3 แถวมี `source_key` เป็นรูป **IPv6 /64** (client ผู้ทดสอบเข้าทาง IPv6) และ `X-Forwarded-For` ปลอมไม่ถูกบันทึกทั้ง IP ดิบและ source key · **ยังไม่ได้ยิงบนโดเมน:** การตัด session (ต้อง login ด้วยรหัสจริงบนโดเมน customer-facing — ยืนยันด้วย smoke บนโค้ดและ DB ชุดเดียวกัน) · `session_jti` บน refresh token จริงยังไม่มีให้ดู (ไม่มี login หลัง deploy ตอนตรวจ) — ตรวจได้ด้วย `select count(*), count(session_jti) from refresh_tokens where created_at > '<เวลา deploy>'`
- **smoke เพิ่ม `apps/iam/test/smoke/user-shutout-ends-sessions.smoke.mjs`** (`84a342e0`): `check:branch` ขอ smoke ใน iam เพราะ `apps/iam/src` เปลี่ยน · ครอบกรณีลบผู้ใช้ที่ยังไม่มี smoke · แยก commit (ไม่ rebase เข้า `1a566663`) เพราะ SHA ถูกบันทึกใน HANDOFF ที่ push แล้ว
- **บั๊กที่เจอระหว่างทาง (ผู้ใช้เลือกยังไม่แก้):** soft delete ผู้ใช้/role ไม่ลบแถว `users_roles` / `roles_policies` → role/policy ที่เคยผูกกับของที่ลบแล้วลบผ่าน API ไม่ได้อีกเลย (409 ตลอด) และ API ถอดออกจาก parent ที่ลบแล้วไม่ได้ (404) · ข้อมูลทดสอบค้าง 2 ตัวด้วยเหตุนี้: role `SEC5_ROLE_*`, policy `SMOKE_ABAC_*` (ไม่มีผลกับใคร) · smoke ABAC ถอดความผูกก่อนลบทุกครั้งแล้ว · อีกข้อ: บัญชี `is_active=false` ตอบ "This account has been disabled" ก่อนตรวจรหัส → รู้ได้ว่ามี username นี้
- **กับดัก:** `createApi().post(path, body)` รับ body ตรง ๆ (ห่อ `{ body }` แล้ว server ได้ field ว่าง → 400 "must be a string") · migration ที่ generate ต้อง `eslint --fix` (เอา `public` ออก, quote) — SQL ไม่เปลี่ยน · seed dry-run ตอนนี้ 14/15: `products` "No item_groups" (ข้อมูล inventory ไม่เกี่ยวงานนี้)


### 2026-12-05 · ปิดเอกสาร API บนเครื่อง deploy ด้วย basic auth + หน้า Scalar หลุด basic auth (แก้ในโค้ด) ✅ **ตั้งค่าเครื่องแล้ว · โค้ดแก้ Scalar commit `aa4c9dc9` → deploy ทุก BC (run `47399045161`) · live-verify ผ่าน · `pnpm verify iam` 6/6 + โหมด basic auth บน local ผ่าน · `tsc -p tsconfig.json` 0**

- **ตั้งค่าเครื่อง deploy (2026-12-04 ~23:53 ICT):** เพิ่ม `SWAGGER_USERNAME`/`SWAGGER_PASSWORD` ใน `.env` บนเครื่อง (สุ่มรหัสบนเครื่อง ไม่เคยออกนอกเครื่อง · backup ไฟล์เดิมไว้ที่ `/root/erp-api-env-backups/` นอก checkout) → push ขึ้น `ENV_FILE` ทั้ง production + development (ทั้งสองไม่ได้ตั้ง `DEPLOY_DIR` จึงใช้ `/root/erp-api` เดียวกัน) → Deploy แบบ `workflow_dispatch` `scope=all` `skip_migrations=true` (run `47381098884`) · `NODE_ENV` คง `dev` · รหัสอ่านได้จาก `.env` บนเครื่อง
- **live-verify:** `/json-docs` และ `/classic-docs` ทุก BC — ไม่ใส่รหัส 401 + `WWW-Authenticate: Basic`, รหัสผิด 401, รหัสถูก 200 (iam 22 paths) · **แต่ `/api-docs` (Scalar) ยังได้ 200 โดยไม่ใส่รหัส** — เป็นเปลือก HTML 3.4 KB ที่ไม่ฝัง spec (spec ยังถูกกัน) แต่ basic auth ไม่ครอบหน้านี้
- **ต้นเหตุ (บั๊กเดิมตั้งแต่ก่อนงาน 2026-12-04):** ตัวตรวจรหัสเป็น Fastify `onRequest` hook แต่ Scalar mount ด้วย `app.use()` · `NestFactory.create` register middie ทันที (`httpServer.init()`, nest-factory.js) → middleware ทุกตัวรันใน hook `onRequest` ของ middie ซึ่งมาก่อน hook ที่ bootstrap เพิ่มทีหลัง → Scalar ตอบก่อน · `/json-docs` `/classic-docs` เป็น Fastify route จึงโดน hook ตามปกติ
- **แก้:** `libs/common/src/utils/api-docs-basic-auth.util.ts` — ตัวตรวจเป็น middleware register **ก่อน** Scalar ครอบทั้ง 3 path แทน hook · spec บูต Nest + Fastify จริง: hook แบบเดิมปล่อยหน้าแบบ Scalar ผ่าน (200) ส่วน middleware กัน (401) · smoke `security-headers` บังคับให้ทั้ง 3 path ตอบเหมือนกัน (เปิดทั้งหมด / 401 ทั้งหมด / 404 ทั้งหมด) · ทดสอบโหมด basic auth จริงบน local: ทั้ง 3 path ไม่ใส่/ผิด/ถูก = 401/401/200 และ smoke ผ่าน
- **live-verify หลัง deploy `aa4c9dc9` (โดเมนจริง `https://erp-api.example.com`):** ทั้ง 8 BC × 3 path (`/api-docs` `/json-docs` `/classic-docs`) — ไม่ใส่รหัส 24/24 ได้ 401 + `WWW-Authenticate: Basic realm="API Documentation"` · รหัสผิด 401 · รหัสถูก (ยิงจากบนเครื่อง รหัสไม่ออกนอกเครื่อง) 24/24 ได้ 200 และหน้า Scalar โหลด UI จริง · API ปกติไม่กระทบ (`/iam/v1/users` ไม่มี token 401 · หน้า login 200)
- **พอร์ต BC 3001–3008 — ตัดสินใจปล่อยไว้ (ผู้ใช้เลือก 2026-12-04):** Kong services ชี้ `<LAN IP>:300x` (ไม่ใช่ loopback หรือ docker bridge) และเครื่อง dev ยืม BC ผ่าน LAN (`infrastructure/caddy/Caddyfile`) → ตั้ง `HTTP_BIND_HOST` เป็นอะไรก็ตามที่ไม่ใช่ `0.0.0.0` ทำให้ Kong 502 และการยืม BC พัง · ไม่มี firewall (ufw ปิด) แต่ port เปิดแค่ LAN/VPN (โดเมนเข้าทาง cloudflared) และทุก endpoint มี auth · ทำเมื่อแยกเครื่อง production จริง: ชี้ Kong service ไปที่ gateway ของ docker bridge + bind IP นั้น + firewall
- **กับดัก:** `pnpm verify` **adopt** process ที่ค้างบนพอร์ต (กับดักที่เคยบันทึกไว้แล้ว เจอซ้ำ) — process ทดสอบที่เปิดจาก build เก่าค้างไว้ ทำให้ smoke ทดสอบโค้ดเก่าโดยไม่รู้ตัว · ปิด process ค้างก่อน verify และดูบรรทัด `started` ไม่ใช่ `adopted` · `@scalar/*` เป็น ESM-only โหลดใน ts-jest ไม่ได้ — spec ใช้ middleware ตัวแทนที่ shape เดียวกัน

### 2026-12-04 · ทดสอบ API security + ปิด 4 ข้อ: bind host · เอกสาร API · CSP · SSRF ใบพิมพ์ ✅ **commit `5208ec30` (M1–3) · `35cf6e07` (M4) · pin `7951720e` · push main 2026-12-04 → deploy สำเร็จ (redeploy ทุก BC เพราะแก้ `infrastructure/kong/setup-routes.sh`) · `pnpm verify iam`+`auth` ครบ 6 ขั้น · `report-bc` ขั้น 1–5 + smoke ใหม่ `gotenberg-csp-ssrf` ผ่าน (smoke export เดิมล้มเพราะ Gotenberg OOM ไม่เกี่ยวงานนี้) · live-verify บนโดเมนจริงผ่าน (ดูท้าย entry)**

- **ทดสอบ (ยิงจริงบน local ทั้ง 8 BC):** GET 205 path ไม่มี token → 401 ครบ · token ที่ไม่มีสิทธิ์ → 403 ครบ (เหลือ `/auth/me`) · JWT ปลอม 6 แบบ → 401 · SQLi ผ่าน `filter`/`sort`/`s` 11 แบบ → เป็นค่าธรรมดา ไม่ถึง SQL · mass assignment (`is_deleted`/`id`/`created_by`) ถูกทิ้ง · CSRF · revoke session · refresh token ใช้ซ้ำ → 401 · รหัสผิด 5 ครั้ง → บล็อก 30 นาที · ไม่มี stack/ข้อความ Postgres หลุด
- **แก้ 1 — `HTTP_BIND_HOST`** (default `0.0.0.0` เท่าเดิม): ก่อนนี้ `listen` เขียนตายตัว port 3001–3008 จึงเข้าตรงจาก LAN ได้โดยไม่ผ่าน gateway · ตั้ง `127.0.0.1` แล้ว LAN ต่อไม่ได้ทั้ง 8 port, loopback และ Caddy ยังได้ · **default ไม่เปลี่ยน** เพราะ Kong ใน container และการยืม BC ข้ามเครื่องต้องใช้ — เครื่อง deploy ต้องตั้งเองหรือใช้ firewall
- **แก้ 2 — เอกสาร API ปิดเองใน `staging`/`prod`:** ไม่มี `SWAGGER_USERNAME`/`SWAGGER_PASSWORD` → ไม่ mount (404 ทั้ง 3 path) · มีครบ → basic auth · `local`/`dev`/`test` เปิดเหมือนเดิม (`api-docs-exposure.util.ts`) · `NODE_ENV` จึงมีผลต่อพฤติกรรมเป็นครั้งแรก
- **แก้ 3 — CSP ต่อ response** (`content-security-policy.util.ts`, hook `onSend` ใน bootstrap): JSON → `default-src 'none'; frame-ancestors 'none'` · หน้า admin → policy ของ iam (`admin-content-security-policy.util.ts`, `connect-src` มาจาก `*_PUBLIC_URL`) · เอกสาร API และ PDF/รูป/CSS ไม่ใส่ · เปิดหน้า login ใน Chrome: icon, font, Pico, bundle, PDF preview แบบ blob ใช้ได้ · script และ fetch ไป origin อื่นถูกบล็อก
- **ข้อจำกัดของ CSP หน้า admin (ปิดแล้ว 2026-12-07 — `script-src 'self'` ดู entry "หน้า admin ถอด `script-src 'unsafe-inline'`"):** ตอนนั้นยังมี `script-src 'unsafe-inline'` เพราะหน้ามี `<script>` inline 6 จุดและ `onclick=` — **ยังไม่กัน inline script ที่ถูกฉีด** กันได้แค่ script/fetch ข้าม origin, `<base>`, plugin, การถูกฝัง frame · จะถอดได้ต้องย้าย inline ทั้งหมดเข้า bundle ก่อน
- **แก้ 4 — SSRF ใบพิมพ์:** `GotenbergService` ฉีด `<meta http-equiv=Content-Security-Policy>` ลงทุกเอกสารก่อนส่ง Chromium ใน Gotenberg (`gotenberg-content-security-policy.constants.ts`) — template เป็น HTML/JS ที่ผู้ใช้เขียน รันจากในเน็ตเวิร์กภายใน จึง `fetch`/ฝัง URL ภายในแล้วพิมพ์ผลลง PDF ได้ · นโยบาย `default-src 'none'`, รูป/ฟอนต์แค่ `data:`/`blob:`, `connect-src/frame-src 'none'` · inline script/style ยังรันได้ (banded paginator + ฟอนต์ data-URI ต้องใช้) · meta วางหลัง doctype (regex linear-time) · **ชั้นในเท่านั้น** — meta กัน top-level navigation ไม่ได้ Gotenberg ต้องรัน `--chromium-allow-list=^file:///tmp/.*` เป็นชั้นนอก (ตั้งแล้วทั้งเครื่องจริงและ repo 2026-12-05 — ดู entry "Gotenberg allow-list") · ยืนยัน: preview ที่ `fetch('http://localhost:3000/...')` ได้ PDF พิมพ์ว่า `BLOCKED:Failed to fetch` · unit `gotenberg.service.spec.ts` · smoke `apps/report-bc/test/smoke/gotenberg-csp-ssrf.smoke.mjs` (ยิง `POST /print-templates/preview` บน Chromium จริง: รูป `data:` ฝังลง PDF ได้, รูป `https:` นอกเน็ตเวิร์กถูกบล็อกไม่ติดใน PDF — ยืนยัน `img-src data: blob:` บังคับใช้จริง)
- **report-bc verify:** ขั้น 1–5 ผ่าน · smoke ล้มไฟล์เดียว `report-export-pdf.smoke.mjs` (export 5,000 แถว → Gotenberg 503 ที่ ~25s) **เฉพาะตอนรัน smoke พร้อมกันทั้งชุด** · ยิงเดี่ยว 5,000 แถว = 200 ใน 11s (มี CSP แล้ว) · ยิงพร้อมกัน 4 ชุด = 503 ทั้งหมด ~50s → Gotenberg กลาง (`<infra host>:3009`) อิ่มตัว ไม่เกี่ยวกับ CSP (meta ~250 bytes) · เหตุคือ RAM/OOM ของ Chromium (ดู §P6 report-export: 5,000 แถวใช้ ~1.4 GiB/การ render, หลาย render พร้อมกันทะลุ 2G → OOM kill → 503) ไม่เกี่ยว CSP · ไม่ใช่ regression จากงานนี้ แต่ `verify report-bc` ยังไม่เขียวตราบใดที่ Gotenberg กลางถูกยิงพร้อมกัน
- **Live-verify หลัง deploy (curl บนโดเมนจริง `https://erp-api.example.com`, 2026-12-04):** health ทุก BC ตอบ `version` = commit ที่ push (`7951720e…`) · CSP ติดทุก JSON response รวม 400/401 (`default-src 'none'; frame-ancestors 'none'` + `x-content-type-options: nosniff`) · หน้า admin `/iam/v1/views/login` (HTML) ได้ policy iam เต็ม — `connect-src 'self' https://erp-api.example.com` build จาก `*_PUBLIC_URL` origin จริง, `object-src 'none'`, `script-src … https://unpkg.com` · เอกสาร API (`/iam/v1/api-docs` 200, `/iam/v1/json-docs` 200) **ไม่มี** CSP header (ตามดีไซน์ docs = null policy) และยัง**เปิด**เพราะ `NODE_ENV=dev` (ตรงตาม `resolveApiDocsExposure`) · error ทุกเคสเป็น JSON มีโครงสร้าง ไม่มี stack/ข้อความ Postgres หลุด · M1 (bind) ดูจากนอกไม่ได้โดยธรรมชาติ — ยืนยันโดยอ้อมว่า routing ผ่าน proxy ทุก BC ยังทำงานหลัง bind เปลี่ยน · **ไม่ได้ login จริง** เพราะโดเมนนี้ customer-facing (ไม่ใช่ localhost/test-host) เลยเลี่ยงการกรอกรหัส ใช้เคส 401/400 ที่ไม่ต้อง auth ยืนยัน guard + CSP แทน
- **ยังค้าง:** ① ~~เครื่อง deploy: ตั้ง `SWAGGER_*` และจำกัด port 3001–3008~~ → basic auth ตั้งแล้ว · port ตัดสินใจปล่อยไว้ — ดู entry 2026-12-05 ② ~~`https://unpkg.com/lucide@latest` ไม่ pin version ไม่มี SRI~~ → lucide + Pico รวมเข้า bundle จาก npm แบบ pin — ดู entry 2026-12-05 "หน้า admin ไม่โหลด script จาก CDN" ③ ~~ไม่มี limit เฉพาะ `/auth/login`~~ → cap ความผิดต่อแหล่ง (IPv4 / IPv6 /64) + เพดานบัญชี — ดู entry 2026-12-05 "ยิงยืนยัน + แก้ช่องโหว่ auth/ABAC" ④ (ยิงยืนยันและแก้แล้ว — ดู entry 2026-12-05 "ยิงยืนยัน + แก้ช่องโหว่ auth/ABAC") จากการอ่านโค้ด: `PermissionGuard.buildEvaluationContext` ให้ key จาก body/query ทับ `context.ip`/`context.current_time` ของเงื่อนไข ABAC · `AccessKeyGuard` อ่าน `X-Forwarded-For` ตรง ๆ และไม่รวม query string ใน string-to-sign · เปลี่ยนรหัสผ่าน/ปิดผู้ใช้ไม่ล้าง session และ refresh token ที่มีอยู่ (`invalidateAllForUser` ไม่มีผู้เรียก) · ล็อกบัญชีจากรหัสผิดใช้ล็อกบัญชีคนอื่นได้ · smoke ใหม่: `apps/iam/test/smoke/security-headers.smoke.mjs`

### 2026-12-04 · `synchronous_commit` กลับเป็น `on` บน primary · #14 ปิดโดยคง load balance ✅ **ทำบน cluster จริงแล้ว · ไม่มีโค้ดเปลี่ยน**

- **ทำ:** ผู้ใช้รัน `ALTER SYSTEM RESET synchronous_commit` + `pg_reload_conf()` บน primary เอง ผ่าน psql (ไม่ restart) · ทั้ง 3 node เป็น `on | default` — standby เป็น default มาแต่แรก มีแค่ primary ที่ถูก `ALTER SYSTEM … off` ไว้เมื่อ 2026-10-06 · ปิดช่องทาง ① ของการเสีย commit ที่ยืนยันแล้ว (`HANDOFF-Infra-Durability-Replication.md` §0, §5.1)
- **ทดสอบหลังเปลี่ยน (โดเมนจริง):** `inventory-bc/update-right-after-create` (25 × POST+PUT) · `finance-bc/receipt-print-right-after-create` · `sales-bc/pos-sales-idempotency` ผ่านครบ · ทวนขั้นตอนของ #14 (6 worker × 10 ใบเสนอราคา POST → GET/PUT ×4 = 240 คู่) **0 ครั้ง 404**
- **standby เห็น commit เร็วขึ้นมาก (วัด A/B ด้วย `SET LOCAL`):** `off` เห็นตั้งแต่ถามครั้งแรก 18/50 · max 358ms → `on` 50/50 — walsender ส่งเฉพาะ WAL ที่ flush แล้ว · ดู Known Gap 21
- **#14 ปิด — ไม่ปิด `load_balance_mode`:** บัคในโค้ดแก้ครบแล้ว (`preload` 2026-12-03 · print #34) · standby รับแค่ ~25% ของ SELECT (`select_cnt` 2026-12-04) · Known Gap 21 ยังใช้
- **ยังค้าง (ต้องทำก่อนใบกำกับจริงใบแรก):** synchronous replication อย่างน้อย 1 standby (ช่องทาง ② · §5.2) และ backup/PITR

### 2026-12-04 · ล็อกเดือนภาษีที่ปิดแล้ว (BE-59 PR 2, `feat/be-59-vat-period-lock` จาก main `b2042d39`) — ✅ merge + deploy 2026-12-04 (erp-api #98 → `5a5e99cf`)

- **ทำ:** ออกใบที่มี VAT ลงวันที่ในเดือนที่ปิด และแก้บิล POS ทับเลข (BE-18a) ในเดือนนั้น → 409 `VAT_PERIOD_FILED` · เดือนปิดที่ `closed_at = min(การยื่นครั้งแรก, กำหนดยื่น)` · ค่าตั้ง `vat_filing_deadline_day` (15) / `vat_filing_tracked_from` (migration ตั้ง 2026-11) · `is_filing_overdue` · เปิดเดือนที่ไม่มีบันทึกการยื่น `POST /vat-returns/period-reopenings` — กติกาเต็ม `srs-p5.html#p5-vat-period-lock`
- **ช่องที่ BE-63 ฝากไว้ปิดแล้ว:** การยื่นถือ advisory lock ของเดือนแบบ exclusive แล้วคำนวณยอดซ้ำบน transaction เดียวกับการบันทึก (อ่านใน transaction หลัง `pg_advisory_xact_lock` = ไป primary เสมอ) · ยอดต่างจากรอบแรก → 409 `VAT_FILING_FIGURES_CHANGED` · ฝั่งออกใบถือ shared lock ของเดือนเดียวกันจน commit
- **กับดัก:** (1) smoke ที่ออกใบลงวันที่เดือนก่อนล้มหลังวันที่ 15 ของเดือน ถ้าไม่เปิดเดือนก่อน — ใช้ `ensureVatPeriodOpen()` ใน `apps/finance-bc/test/smoke/_vat-period-fixture.mjs` (2) ลำดับล็อกต้องเป็น advisory ก่อน row lock ทุกทาง (reopen อ่านแถวแบบไม่ล็อกก่อนเพื่อรู้เดือน) ไม่งั้น deadlock กับการยื่น (3) การแก้บิล POS ในเดือนที่ปิดทดสอบได้แค่ระดับ unit — บิล POS ลงวันที่วันนี้เสมอ
- **ยังไม่ทำ:** PR 3 เกณฑ์ void ข้ามเดือน · AP submit ย้อนเดือนที่ปิด (BE-60 → ✅ ทำแล้ว 2026-12-07 · ภาษีซื้อลงเดือนแรกที่ยังเปิด) · ข้อความ Swagger ของ sales-bc ที่ค้าง → ✅ แก้ใน BE-65
- **กับดัก CI:** แก้แค่ข้อความใน `apps/<bc>/src/**/constants/*.swagger.ts` ก็โดน `check:branch` ข้อ `smoke-missing` · ข้อความของ check บอกให้ override ด้วย commit message แต่ CI ทำไม่ได้ และพอ step นี้ล้ม CI จะ**ข้าม lint/test/e2e/build ทั้งหมด** (run 47275823125) — จึงถอด swagger ออกจาก #98 · ✅ BE-65: check ไม่นับ `constants/*.swagger.ts` แล้ว (DTO/enum/constants อื่นยังต้องมี smoke) · BE-65 แก้ข้อความเก่าครบทั้ง `POST /pos-sales/:id/revisions`, `PUT /sales-settings` และ comment คอลัมน์ `pos_sale_edit_window_days` (migration `1796377665457` erp_sales)

### 2026-12-04 · การยื่น ภ.พ.30 อ่านยอดจาก primary (BE-63, `fix/be-63-vat-filing-primary-read` จาก main `ffc6d7c4`) — ✅ **ทดสอบซ้ำบน env แล้ว 2026-12-08: ยอดเก่า 0/120 (ผ่านทั้งหมด)**

- **อาการ (เห็นบน env ระหว่างทดสอบ BE-59 PR 1):** ออกใบกำกับแล้วยื่นเดือนนั้นห่างกัน 367 ms → แถว `vat_return_filings` ตรึง `sales_standard_vat_price = 0` (ควรเป็น 100) และ `is_print_mismatch_acknowledged = false` ทั้งที่คำขอก่อนหน้าเห็นยอดใหม่แล้ว · ยิง `GET /vat-returns` พร้อมกัน 15 คำขอทันทีหลังออกใบ 8 รอบ ได้ยอดเก่า 9/120 (อ่านทีละคำขอ 36/36 สด) · ตัวเลขที่ตรึงผิดถาวรจนกว่าจะ reopen
- **สาเหตุ:** `collectVatPeriod()` ของ receipt และ AP invoice เป็น query แบบ autocommit → pgpool กระจายไป async standby (Known Gap 21 — กลไกเดียวกับ #14, #34) แล้ว `VatReturnFilingWorkflowService.file()` เอาผลนั้นไปตรึง · local ไม่มี standby จึงมองไม่เห็นใน smoke/unit
- **แก้:** (1) `ReceiptsService.collectVatPeriod()` / `APInvoicesService.collectVatPeriod()` ใส่ `.comment(PRIMARY_READ_COMMENT)` บน query builder (`getMany()` ไม่มี `take` — ยังเป็น statement เดียวแม้ receipt มี `leftJoin` ใบที่ถูกแทน · ตรวจจาก SQL จริงใน log ของ smoke แล้ว) — ทุกทางที่คำนวณ ภ.พ.30 (`GET /vat-returns`, รายใบ BE-61, พิมพ์, ยื่น) จึงอ่านจาก primary (2) `VatReturnFilingsService.findLatestForPeriod()` เมื่อไม่มี `manager` และ `listForPeriod()` → query builder `setFindOptions({ …, comment })` + `getOne()`/`getMany()` · ทางที่มี `manager` (row lock ใน `record()`/`reopen()`) ไม่แตะ (3) `findByIdFromPrimary()` ใน `GET /vat-returns/filings/:id`, presign/confirm/download ไฟล์หลักฐาน และ `replaceAttachment()` — กัน "ยื่นแล้วแต่ GET บอกยังไม่ยื่น" และ 404 ตอนแนบไฟล์ทันทีหลังยื่น (สองข้อหลังยังไม่เห็นจริง อ่านจากโค้ด)
- **ไม่ทำในใบนี้:** คำนวณซ้ำใน transaction ที่บันทึก — ช่อง "ออกใบระหว่าง compute กับ record" เป็นงานของ BE-59 PR 2 (ล็อกเดือน) — ✅ ปิดแล้วใน BE-59 PR 2 (รายการข้างบน) · ไม่แตะ config pgpool · ไม่กวาด primary read ไปรายงานอื่น
- **ยืนยัน:** `pnpm verify finance-bc` ครบ 6 ขั้น · unit ใหม่ 5 เคสล้มก่อนแก้ · smoke `vat-return-filing` เพิ่มอ่าน `GET /vat-returns/filings/:id` ทันทีหลังยื่น
- **ทดสอบซ้ำบน env (2026-12-08, หลัง deploy ของ main ที่มี #97 `b2042d39` — Deploy ของ `ea53a962` สำเร็จ):** เดือน 2020-01 · reopen ฉบับที่ยื่นไว้ → 8 รอบ { สร้าง + issue `FULL_TAX_INVOICE` ลงวันที่ 2020-01-15 ราคา 1 → `GET /vat-returns` พร้อมกัน 15 คำขอ } → **ยอดเก่า 0/120 = ผ่านทั้งหมด** (เดิมได้ยอดเก่า 9/120 · ทุกรอบทั้ง 15 คำขอได้ยอดใหม่ 189→196) · แล้ว ออกใบ → ยื่นทันที (`POST /vat-returns/filings`) → ฉบับ 5 ตรึง `sales_standard_vat_price = 197` = ฐานก่อนออกใบ 196 + ใบที่เพิ่งออก (ถูก) · ใบทดสอบ 9 ใบ void ครบ ลูกค้าทดสอบลบแล้ว · เดือน 2020-01 กลับเป็น filed
- **pgpool:** ยืนยันจากผลลัพธ์ ไม่ได้อ่าน config บนเครื่อง pgpool (ไม่มีสิทธิ์เข้าเครื่อง) — `/* NO LOAD BALANCE */` ถูกเคารพ (0/120 บน env ที่เดิมพลาด 9/120 · #34 วัดไว้ 12/12) แม้ `install-pgpool.sh` ใน repo ยังไม่ตั้ง `allow_sql_comments` · ตัวเลขนี้พิสูจน์พฤติกรรม ไม่ได้พิสูจน์ว่าค่านั้นตั้งหรือไม่ — ถ้าจะเอาเป็นสัญญา infra ต้องตรวจ `SHOW pool_status` บนเครื่องจริง
- **ผลข้างเคียงที่ผู้ใช้อนุญาต:** ใบ 2020 ที่ void (9 ใบ ฐานขาย 9 บาท · VAT 0) เป็นรายการหักใน ภ.พ.30 ของเดือนปัจจุบัน และกินเลข `INV-2020-*` · เดือน 2020-01 มี filing ใหม่ (ฉบับ 5) ลบผ่าน API ไม่ได้

### 2026-12-04 · ล้าง backlog: #47 (generate ไม่มี drift แล้ว) · smoke finance-bc ที่ล้มประจำ 3 ไฟล์ · #35 #36 ปิด (`fix/backlog-35-36-47-finance-smokes` จาก main `66e695a2`)

- **#47 — `migration:generate` สะอาดทั้ง 7 BC:** drift ที่ตัดทิ้งด้วยมือมาตลอด (BE-54, BE-57, BE-02, …) มาจาก entity เอง ไม่ใช่ DB local: (1) `enumName` ที่ตั้งเท่ากับชื่อ default ของ TypeORM `<table>_<column>_enum` — `customers.branch_type`, `receipts.customer_branch_type`, `pos_sale_revisions.status`, `pos_sale_revisions.refund_method` — TypeORM อ่านชนิดจาก DB กลับมาเป็น `enumName: undefined` จึงถือว่าคอลัมน์เปลี่ยนทุกครั้งแล้ว rebuild type (ล็อก `ACCESS EXCLUSIVE`) · ลบ `enumName` 4 จุด (`purchase_order_revisions_status_enum` ไม่แตะ — ตั้งใจให้ 2 คอลัมน์ใช้ type ร่วม ชื่อไม่ชน default) (2) `receipt_revisions.payments` เขียน default เป็น `'[]'::jsonb` → `'[]'` · **ไม่มี migration** — ชื่อ type และ default ใน DB เหมือนเดิม · ยืนยัน: generate ทั้ง 7 BC ได้ "No changes in database schema were found" · กฎใหม่ใน `.claude/rules/migrations-and-seed.md`
- **smoke ที่ล้มประจำ 3 ไฟล์ — บัคของ smoke ทั้งหมด ระบบถูกต้อง:** (1) `ap-invoice-submit-guard`: หยิบสินค้าที่ยังค้างส่ง (backorder lot ติดลบ) → submit ใบรับสินค้าแล้วระบบตัดค้างส่งจาก lot ใหม่ทันที (`BACKORDER_SETTLE`, BE-15) → ยกเลิกใบรับไม่ได้ 409 · แก้ให้เลือกสินค้าที่ไม่ค้างส่งในคลังนั้น (2) `receipt-slip-line-amount`: คาดค่า `Math.max(0, …)` แต่บรรทัดคืน BE-41 พิมพ์ติดลบ (คิดจากขนาดแล้วใส่ลบ แบบ `toPrintParams`) (3) `sale-line-profit`: นับบรรทัดติดลบของบิล POS (BE-41) เป็นบรรทัดขาย แต่รายงานนับเป็นการคืน (`findPosReportNettedReturns`) → uncosted 15 ≠ 12 ส่วนต่าง 3 = บรรทัดติดลบ 3 บรรทัดพอดี · แก้ทั้งฝั่งขายและฝั่งคืนของ smoke
- **smoke sales-bc ที่ล้ม 3 ไฟล์ (เจอระหว่าง verify รอบนี้) — บัคของ smoke เช่นกัน:** (1)(2) `pos-sales-error-codes` / `pos-sales-idempotency` ขายเกินสต็อกเพื่อให้ได้ `INSUFFICIENT_STOCK` แต่ cluster ที่ใช้ร่วมเปิด `stock_settings.allow_negative_stock` อยู่ (BE-15) → ขายผ่าน 201 เป็น backorder · **รอบ verify นี้ทิ้งบิล `COMPLETED` ไว้ 2 ใบ (`ABB-2026-00333` 1,007 หน่วย, `ABB-2026-00338` 1,000,000 หน่วย ยอด 100 ล้าน)** — void ทั้งสองแล้ว 2026-12-04 สต็อกคืนครบ (ไม่มี backorder lot ติดลบเกิน 100 เหลือ) · แก้: helper `apps/sales-bc/test/smoke/_stock-settings.mjs` `setNegativeStock()` ปิดค่าให้ suite นั้นแล้วคืนค่าเดิมใน `finally` + ถ้าการขายเกินสต็อกผ่านขึ้นมาอีกให้ void ทิ้งก่อนล้ม (3) `sales-reports`: เทียบ `/summary` กับ `pos_sales.total` แต่รายงานบวกบรรทัดติดลบ (BE-41) กลับเข้ายอดขายแล้วย้ายไปนับเป็นการคืน → ต่าง 103.33 บาท = ยอดบรรทัดติดลบ · แก้ query ของ smoke ให้บวกกลับแบบเดียวกัน (ตรวจกับโดเมนจริงแล้วตรงทุกค่า) · **บทเรียน:** smoke ที่ "ทำให้ระบบปฏิเสธ" ต้องกำหนดค่าตั้งที่ทำให้ปฏิเสธเอง ไม่ใช่เดาจากค่าที่ cluster มีอยู่
- **#35 ปิด:** `tsc -p tsconfig.json` 0 error แล้ว (8 จุดใน issue ถูกแก้ไปก่อนหน้า)
- **#36 ปิด (ทำซ้ำไม่ได้):** โดเมนจริงมีบรรทัดมีต้นทุน 24 / ไม่มี 12 ปนกัน — Σ `/products` = `/summary` ทุกตัว (net, gross profit, cogs, uncosted, total) ทั้ง pos / delivery / all · สองหน้าใช้ `costOf()` ตัวเดียวกัน ผลรวมจึงเท่ากันโดยโครงสร้าง · smoke `sales-reports` ตรวจความเท่ากันนี้บนข้อมูลจริงอยู่แล้ว

### 2026-12-04 · พิมพ์ใบเสร็จอ่านจาก primary (#34, `fix/34-receipt-print-primary-read` จาก main `dfd96555`)

- **ปัญหา (จาก issue, วิเคราะห์จากโค้ด):** `ReceiptsService.print()` โหลดใบด้วย `findById` แบบ autocommit → pgpool กระจายไป async standby ได้ → พิมพ์ทันทีหลังออก/แปลงใบอาจได้ 404 ทั้งที่ใบมีอยู่
- **แก้:** base method ใหม่ `findByIdFromPrimary(id, relations)` (`libs/common`) = query builder `setFindOptions({ where, relations, comment: PRIMARY_READ_COMMENT })` + `getOne()` · `PRIMARY_READ_COMMENT = 'NO LOAD BALANCE'` → TypeORM ใส่ `/* NO LOAD BALANCE */` หน้า SQL ซึ่ง pgpool ส่งไป primary (วัด 12/12 · ไม่มี comment ตก standby 8/12) · `print()` ใช้ตัวนี้
- **กับดัก:** `findOne({ comment })` **ไม่พอ** — `findOne` ใส่ `take: 1` เอง และเมื่อ join collection (`items`) TypeORM แตกเป็น `SELECT DISTINCT … FROM (<query ที่มี comment>)` ก่อน ซึ่ง**ไม่ได้ขึ้นต้นด้วย comment** จึงยังตก standby ได้ (ดู SQL จริงแล้ว: findOne 2 statement, `getOne()` ไม่มี take 1 statement)
- **ทำซ้ำบนโดเมนจริงไม่ได้:** ก่อนแก้ สร้างใบแล้วพิมพ์ทันที 10/10 ผ่าน และสร้างแล้ว GET ทันที 25/25 ผ่าน (ต่างจาก PUT ของ inventory-bc ที่ได้ 404 18/25) — น่าจะเพราะ connection ใน pool ของ finance-bc เคย write แล้วทั้งหมดจึงถูกปักไว้ที่ primary · smoke ใหม่ `receipt-print-right-after-create` จึงเป็นตัวกันถอยหลัง ไม่ใช่ตัวพิสูจน์
- **ใช้ที่ไหนได้อีก:** การอ่านที่ "ไม่พบ" แล้วกลายเป็นบัคที่ผู้ใช้เห็น เช่น #33 (POS payments lookup ของ sales-bc) · อย่าใช้พร่ำเพรื่อ ทุกครั้งที่ใช้คือภาระของ primary ที่รับ write ทั้งหมดอยู่แล้ว
- **deploy:** ไม่มี migration / สิทธิ์ใหม่ · แก้ `libs/common` (เพิ่มอย่างเดียว) → ทุก BC redeploy

### 2026-12-03 · ภาษีซื้อใน ภ.พ.30 ของเดือนที่ผ่านไปแล้วไม่เปลี่ยนเมื่อยกเลิกใบตั้งหนี้ข้ามเดือน (BE-58, `fix/be-58-ap-vat-stable-after-cross-month-cancel` จาก main `66e695a2`) 🟡 **`pnpm verify` ครบ 6 ขั้นบน local ทั้ง finance-bc · report-bc (2026-12-04) · `tsc -p tsconfig.json` 0 · เปิด PR แล้ว ยังไม่ merge/deploy**

- **ทำไม:** `ap_invoices` นับเฉพาะ `SUBMITTED` ใบที่ยกเลิกเดือนถัดไปจึงหายจากเดือนที่ยื่นแล้ว และไม่ปรากฏในเดือนใดเลย · มติผู้ใช้ 2026-12-03: ก(1) นับเดือนเดิม หักในเดือนที่ยกเลิก
- **ตัวตัดสินย้ายแล้ว:** `placeReceiptInVatPeriod()` → `vat-return/utils/vat-period-placement.util.ts` `placeInVatPeriod({ is_live, is_reversed, document_date, reversed_at })` ใช้ทั้งสองฝั่ง · กติกาฝั่งซื้ออยู่ที่ `APInvoicesService.collectVatPeriod()`
- **สัญญา:** `GET /vat-returns` เพิ่ม `purchases_prior_month_cancel_standard_vat_price`/`_zero_vat_price`/`_exempt_vat_price`, `input_vat_prior_month_cancel`, `prior_month_cancels[]` (เลขที่ผู้ขายชื่อ `vendor_document_number`) · `purchase-documents` ส่ง `voided_later`/`prior_month_void` + `voided_at` = `cancelled_at` · ใบพิมพ์ใช้ band `prior_month_void_note_lines` เดิม มีได้ 2 แถว ไม่แก้แม่แบบ
- **ไม่มี migration ไม่มีสิทธิ์ใหม่** · deploy finance-bc อย่างเดียว · เดือนเก่าที่มีการยกเลิกข้ามเดือนอยู่แล้วจะเปลี่ยนตัวเลขตอน deploy (คำนวณสด)
- **กับดัก:** smoke `vat-return-cross-month-void` เคยบังคับว่าหมายเหตุมีแถวเดียว — ตอนนี้ต้องกรองแถว `ยอดในช่อง 1-5` ก่อน
- **ทดสอบ:** unit `ap-invoices.service.spec` (ข้ามเดือน, เดือนเดียวกัน, ใบลดหนี้, ขอบเดือน 23:30/00:10) + `vat-period-placement.util.spec` (ย้ายมา `vat-return/`) · smoke `vat-return-period-documents` เพิ่มรอบ PO → GRN → ใบตั้งหนี้ลงวันที่เดือนก่อน → cancel (ยกเลิก GRN/PO คืนแล้ว) · `report-bc/vat-return-layout` เพิ่มกรณี 2 แถว · ตรวจแยกด้วย preview: 0/1/2 แถว ได้ A4 หน้าเดียว
- **ยังย้อนแก้เดือนเดิมได้:** ~~submit ใบตั้งหนี้ลงวันที่ย้อนหลัง (BE-60)~~ ✅ BE-60 2026-12-07 · BE-59 จะเปลี่ยนเกณฑ์เป็น "ยื่นแล้ว/เลยกำหนด" ซึ่งตอนนี้แก้ที่ `placeInVatPeriod()` จุดเดียว

### 2026-12-03 · บิลพัก POS เปิดกลับมาได้ครบ: ผู้ซื้อบนใบลดหนี้ + ข้อมูลบิลเดิมของบรรทัดคืน (BE-57, `feat/be-57-held-pos-sale-restore-fidelity` จาก main `9cbf098c`) ✅ **`pnpm verify sales-bc` ครบ 6 ขั้นบน local · ยังไม่ commit**

- **ทำไม:** ผู้ใช้สั่ง 2026-12-03 ว่าบิลพักต้องแสดงกลับมาได้เหมือนเดิม แม้ข้ามวันหรือข้ามเครื่อง · BE-56 รับผู้ซื้อตอน `/complete` อย่างเดียว และบรรทัดคืนที่โหลดกลับมาเหลือแค่ `return_of_pos_sale_item_id`
- **สัญญา:** hold (`is_held=true`) และ `PUT /pos-sales/:id` รับ `credit_note_buyer_name` / `credit_note_buyer_address` · `/complete` ไม่ส่ง = ใช้ค่าที่เก็บ, ส่งมา (รวม `null`) = ทับและบันทึกลงบิล · `GET /pos-sales` และ `/:id` แนบ `items[].return_reference` ให้บิล `HELD`
- **migration:** `erp_sales` `PosSaleHeldCreditNoteBuyer1796289767455` (2 คอลัมน์ nullable บน `pos_sales`) — ตัด enum noise ของ erp-api issue #47 ออกจากไฟล์ที่ generate · ไม่มีสิทธิ์ใหม่ ไม่มีแม่แบบ ไม่มี RPC ใหม่
- **ต่อ:** FE-64

### 2026-12-03 · ภ.พ.30 ของเดือนที่ผ่านไปแล้วไม่เปลี่ยนเมื่อ void ใบข้ามเดือน (BE-55, `fix/be-55-vat-return-stable-after-cross-month-void` จาก main `fb50c5e4` หลัง BE-56 merge) ✅ **`pnpm verify` ครบ 6 ขั้นบน local ทั้ง finance-bc · report-bc · `tsc -p tsconfig.json` 0 · ไม่มี migration · `check:branch` 0 · commit `b80925cb` `c3c529af` `ffbe8501` · erp-api PR #90 · plan-erp PR #64 · ยังไม่ merge/deploy**

- **ทำไม:** ภ.พ.30 คำนวณสดจากใบ `ISSUED` ตาม `document_date` — ใบเดือนก่อนที่ถูก void เดือนนี้ (void บิล POS, แปลงใบย่อ→ใบเต็มรูป BE-06, ยกเลิกใบรับคืน BE-07, `POST /receipts/:id/void`) หายจากรายงานเดือนที่ยื่นไปแล้ว และไม่ปรากฏในเดือนใดเลย · มติผู้ใช้ 2026-12-02: ก(1) นับในเดือนที่ออก หักเป็นรายการปรับปรุงในเดือนที่ void · ข(1) ข้ามเดือน = เดือนของ `document_date` ≠ เดือนของ `voided_at` ตามเวลาธุรกิจ · ค(3) BE-18a คงเดิม
- **จุดแก้จุดเดียว:** ทุกทาง void ผ่าน `ReceiptsService.void()` (ตั้ง `voided_at`) จึงแก้แค่ `sumVatBucketsForPeriod` — ไม่มี guard/รหัส error ใหม่ ไม่แตะ sales-bc · query ดึงผู้สมัคร (`status IN (ISSUED, VOID)` และ (ลงวันที่ในเดือน **หรือ** VOID ที่ `voided_at` ในเดือน) — ทั้งสองขาใช้ index เดิม) แล้ว `placeReceiptInVatPeriod()` (util ใหม่ pure) ตัดสิน: ลงวันที่ในเดือนและยัง ISSUED หรือ void หลังสิ้นเดือน → นับ · ลงวันที่ก่อนต้นเดือนและ void ในเดือน → หัก (ใบลดหนี้ที่ void = บวกกลับ) · นอกนั้นไม่นับ (ออกและ void เดือนเดียวกัน, VOID ไม่มี `voided_at`, ใบลงวันที่ล่วงหน้าที่ void ก่อนถึงเดือนของมัน)
- **สัญญา:** `GET /vat-returns` — `sales_*`/`output_vat`/`net_payable` ยังเป็นยอดสุทธิที่ลงแบบ (รวมรายการปรับปรุงแล้ว) · เพิ่ม `sales_prior_month_void_standard_vat_price`/`_zero_vat_price`/`_exempt_vat_price`, `output_vat_prior_month_void`, `prior_month_voids[]` · `POST /vat-returns/print` ส่ง param ใหม่ `prior_month_void_note_lines` (0/1 แถว) · `vat-return.html` เพิ่ม band `data-repeat` ใต้หมายเหตุเดิม
- **ทดสอบ:** unit `vat-period-placement.util.spec.ts` (ขอบเดือนตามเวลาไทย 23:30/00:10 ด้วย `businessMonthRange` จริง, ใบลงวันที่ล่วงหน้า) + `receipts.service.spec` 5 เคสใหม่ + `vat-returns.service.spec` + `vat-return-print-params.util.spec` 4 เคส · smoke `finance-bc/vat-return-cross-month-void` (ออก ABB ลงวันที่ 15 ของเดือนก่อน → void → เดือนก่อนเท่าเดิมทุก field, เดือนนี้ขยับเท่ายอดใบ + มีในรายการ + หมายเหตุอยู่ใน `document_prints.params`) — ออกเลขจริง 1 ใบ/รอบบน DB local แล้ว VOID ไว้ · `report-bc/vat-return-layout` (preview แม่แบบมี/ไม่มีหมายเหตุ)
- **กับดัก:** ค่า `-0` จากการกลับเครื่องหมายถังที่เป็น 0 — `toEqual` แยก `-0` กับ `0` จับได้ แก้ให้คืน `0` · hook `thai-code-comment` ไม่ให้ใช้ ก/ข ในคอมเมนต์ (ใช้ A1/B1)
- **deploy:** finance-bc เท่านั้นสำหรับตัวเลข · **อัปโหลดแม่แบบ `vat-return.html` ใหม่หลัง deploy** (แถวเดิมไม่แสดงหมายเหตุ แต่ตัวเลขถูก) · ไม่มี migration ไม่มีสิทธิ์ใหม่ · FE-63 ทำต่อได้
- **ยังย้อนแก้เดือนเดิมได้ (นอกขอบเขต):** BE-18a แก้บิลทับเลข (มติ ค(3)) · ออกใบลง `document_date` ย้อนหลัง · ฝั่งภาษีซื้อ `ap_invoices` ที่ยกเลิกข้ามเดือน (รูปเดียวกัน ยังไม่แก้)

### 2026-12-03 · ภ.พ.30 มี endpoint รายใบของเดือนภาษี (BE-61 ส่วนแรก: ข้อ 1, 2, 4, 6 ของตาราง "แจ้ง backend", `feat/be-61-vat-return-period-documents` จาก main `9cbf098c`) ✅ **`pnpm verify finance-bc` ครบ 6 ขั้นบน local · `tsc -p tsconfig.json` 0 · `check:branch` 0 · commit `e17a2c7f` `af1eb546` · erp-api PR #93 · plan-erp PR #66 · ✅ merge + deploy แล้ว 2026-12-03**

- **สัญญา:** `GET /vat-returns/sales-documents` · `/purchase-documents?year=&month=&page=&limit=` (`vat_return:view`) · `meta.totals` เท่ากับ `GET /vat-returns` · แถวขายมี `placement` (`current`/`voided_later`/`prior_month_void`), `voided_at`, snapshot ผู้ซื้อ, `replaces_document_number` · `prior_month_voids[]` เพิ่ม `customer_name`/`customer_tax_id`/`customer_branch_type`/`customer_branch_code`
- **กติกาอยู่ที่เดียว:** `collectVatPeriod()` คืนทั้งยอดและรายการจากลูปเดียว (`sumVatBucketsForPeriod` เหลือคืนครึ่งยอด) · แบ่งหน้าในหน่วยความจำ เพราะยอดต้องอ่านทุกแถวอยู่แล้ว
- **swagger:** `ReceiptResponseDTO`/`APInvoiceResponseDTO` ประกาศ field ที่ response ส่งจริงแต่ตกหล่น (สาขาผู้ซื้อ, `replaces_receipt_id`, `supplier_tax_id` ฯลฯ) · `APInvoiceResponseDTO` เปลี่ยน `supplier_name_th/_en`, `remark_th/_en` เป็น `supplier_name`/`remark` `{ th, en }` ตาม response จริง
- **ไม่มี migration ไม่มีสิทธิ์ใหม่** · deploy finance-bc อย่างเดียว
- **ยังไม่ทำ:** สาขาผู้ขายบนใบตั้งหนี้ (ข้อ 3) · grant สิทธิ์หน้า ภ.พ.30 (ข้อ 5) · การเลือกใบในรายงานตรวจสอบ · ภาษีซื้อยกเลิกข้ามเดือน (BE-58 — ทำแล้ว ดูหัวข้อ BE-58)
- **พบระหว่างทำ:** `prior_month_voids[]` (และจำนวนใบในหมายเหตุใบพิมพ์) นับใบที่ไม่มี VAT ซึ่ง void ข้ามเดือนด้วย (ยอด 0) — รายการ `sales-documents` ไม่นับ จำนวนแถวจึงอาจไม่เท่ากัน

### 2026-12-06 · รายงานตรวจสอบภาษีขายแบบเลือกรายการ (BE-61 ส่วนที่เหลือ: ข้อ 2–5 ของหัวข้อ "งาน", `feat/be-61-vat-review-selection` จาก main `2c79d9d7`) ✅ **`pnpm verify finance-bc` ครบ 6 ขั้นบน local · `tsc -p tsconfig.json` 0 · seed `--dry-run` ผ่าน · ยังไม่ commit** (รอผู้ใช้สั่ง)

- **ข้อกฎหมาย (ห้ามเปลี่ยน):** การเลือกใบ/สวิตช์ต้องไม่เปลี่ยนยอด `GET /vat-returns` · `POST /vat-returns/print` · รายงานภาษีขายฉบับเต็ม — ใบที่มี VAT ถูกนับครบทุกใบ · เลือกได้เฉพาะรายงานตรวจสอบ ไม่ใช้แม่แบบ ภ.พ.30 ไม่นับเป็นสำเนาของเดือน
- **สัญญา:** `POST /vat-returns/review-prints` (`vat_return:export_selection`) body `{ year, month, document_types[]?, receipt_ids[]?, locale?, idempotency_key?, print_reason? }` · สองอย่าง**รวมกัน** (union) · อนุญาตประเภทไม่มี VAT · error 422 `VAT_REVIEW_SELECTION_DISABLED` / `VAT_REVIEW_SELECTION_EMPTY` / `VAT_REVIEW_DOCUMENT_NOT_IN_PERIOD` (รูป BE-08)
- **ค่าตั้ง:** `finance_settings.is_vat_review_selection_enabled` (ค่าเริ่มต้นปิด · migration `AddVatReviewSelectionSetting` สร้างจาก `migration:generate`) · อยู่ในรายการ audit ของ `finance-setting-audit-logs` จึงรู้ว่าใครเปิด/ปิดเมื่อไร
- **โครงสร้างที่กันยอดเพี้ยน:** `collectVatPeriod()` รับ option `is_non_vat_listed` ซึ่งขยายแค่ *รายการ* — ยอดสะสมก่อนสร้างรายการและไม่อ่าน option · `VatReturnReviewsService` อ่านอย่างเดียว กรองในหน่วยความจำ ไม่เรียก `compute()` · unit ตรวจว่า `collectVatPeriod` ถูกเรียกพร้อม option และ smoke เทียบ `GET /vat-returns` ก่อน/หลัง
- **ใบพิมพ์:** document type `vat_return_review` · แม่แบบใหม่ `vat-return-review.html` (banded) หัว "รายการที่เลือก — ไม่ใช่รายงานสำหรับยื่นภาษี" ทุกหน้า + "เลือก X จาก Y ใบ" · เลข `PP30R-ปี-เดือน` · id = UUIDv5 (namespace แยก) ของเดือน+ชุดที่เลือก
- **Log:** `document_prints.printed_by` + `params.review_*` (ใบที่เลือก/ประเภท) + log `VAT_REVIEW_PRINTED` ฝั่ง finance-bc
- **สิทธิ์:** `permissions:sync` เพิ่ม `vat_return:export_selection` และ auto-grant ให้ super admin แล้ว · **ไม่ทำ grant migration** (ผู้ใช้ตัดสิน 2026-12-06: super admin ครบ role อื่นให้แอดมินให้ผ่าน Policy Generator)
- **ข้ามโดยตั้งใจ:** ข้อ 3 (สาขาผู้ขายบนใบตั้งหนี้) — ยังไม่ได้รับคำยืนยันคอลัมน์จากสำนักงานบัญชี · เรื่องบิล `RECEIPT` ของร้านจด VAT ("พบระหว่างตรวจ") ไม่เปลี่ยนพฤติกรรม รอผู้ใช้/สำนักงานบัญชีตัดสิน
- **deploy:** finance-bc + migration · **ลงทะเบียน document type `vat_return_review` + อัปโหลดแม่แบบ `vat-return-review.html` บน env** (ถ้าไม่ทำ สวิตช์เปิดแล้วพิมพ์ไม่ได้) · แล้วค่อยเปิดสวิตช์
- **BE-61b (2026-12-08):** dev ยังไม่มีแถว `vat_return_review` → พิมพ์ได้ 404 · ไม่มี seed ต้องสร้างผ่าน API (`POST /print-templates` แล้ว `POST /document-types`) · ขั้นตอนเต็มอยู่ใน `apps/report-bc/src/modules/print-template/assets/templates/_README.md` หัวข้อ "Registering a template on a fresh environment" · ทำบน dev แล้ว พิมพ์ได้ PDF · **staging/prod ต้องทำเองหลัง deploy** · กับดัก: ตรวจ `html_hash` กับ git ก่อน `PUT` ทับแถวที่มีอยู่
- **กับดัก:** `pnpm verify report-bc` ล้มที่ smoke ใบเสร็จเคาน์เตอร์ ("sales-bc has not shown the counter sale") — **ล้มเหมือนกันบน main ที่สะอาด** ไม่เกี่ยวกับงานนี้ (ยังไม่ได้สอบหาสาเหตุ)

### 2026-12-03 · ช่องชื่อ-ที่อยู่ผู้ซื้อ (ไม่บังคับ) บนใบลดหนี้ของบิลเปลี่ยนสินค้าที่บิลเดิมเป็นขาจร + `<title>` แท็บ PDF ใบลดหนี้ A4 (BE-56, `feat/be-56-exchange-credit-note-buyer` จาก main `5ea8b7d4` หลัง BE-54 merge) ✅ **`pnpm verify` ครบ 6 ขั้นบน local ทั้ง sales-bc · finance-bc · report-bc · `tsc -p tsconfig.json` 0 · `seed --dry-run` 15/15 · ยังไม่ commit**

- **ทำไม:** ใบลดหนี้ต้องมีชื่อ-ที่อยู่ผู้ซื้อ (ม.86/10 · REF §7) แต่บิลใบย่อขาจรไม่มีผู้ซื้อ · หน้ารับคืน POS (BE-07) มีช่อง `buyer_name`/`buyer_address` ไม่บังคับอยู่แล้ว ใบลดหนี้อัตโนมัติของบิลเปลี่ยนสินค้า (BE-54) ยังไม่มี · มติผู้ใช้ 2026-12-02: ไม่บังคับ แบบเดียวกับ BE-07 · ใช้เฉพาะเมื่อบิลเดิมไม่มีลูกค้า
- **สัญญา:** `POST /pos-sales` และ `POST /pos-sales/:id/complete` รับ `credit_note_buyer_name` (≤ 255) / `credit_note_buyer_address` (≤ 1000) ไม่บังคับ · บิลเดิมมีลูกค้า → ใช้ของลูกค้า ค่าที่ส่งถูกเพิกเฉย (ไม่ error) · บิลไม่มีใบลดหนี้ → เพิกเฉย · บิลพักรับตอน `/complete` เท่านั้น (ไม่เก็บตอนพัก ไม่มีคอลัมน์ใหม่ในบิลพัก)
- **libs/common:** `IRecordPosSaleCreditNote` + `IRecordPosSaleCreditNoteResult` + `IRecordedPosSaleCreditNote` เพิ่ม `buyer_name`/`buyer_address` (optional บนสาย — finance-bc ตัวเก่าอ่านเป็น "ไม่มี")
- **finance-bc:** `draftExchangeCreditNote` ส่ง `buyer` ให้ `createCreditNoteForCounterExchange` ตั้ง `customer_name_th`/`customer_address` เฉพาะเมื่อใบเดิม `customer_id` เป็น null (แบบเดียวกับ `createCreditNoteForPosReturn`) · ผลลัพธ์ของใบลดหนี้ (`RecordSale` และ `FindRecordedSale`) ส่งค่าที่เก็บจริงกลับ
- **sales-bc:** `IPlannedPosCreditNote.reference_customer_id` (จากบิลเดิมตอน `planExchangeCreditNotes`) · `toRecordSaleCreditNotes` ใส่ผู้ซื้อเฉพาะใบที่ `reference_customer_id === null` · `pos_sale_credit_notes.buyer_name`/`buyer_address` (migration `PosSaleCreditNoteBuyer`) เก็บ**จากค่าที่ finance-bc ส่งกลับ** ไม่ใช่จาก body — กรณีกู้บิลผ่าน `resolve-completion` ไม่มี request ก็ยังได้ชื่อ · เก็บเฉพาะบิลเดิมขาจร · `printExchangeCreditNote` ใช้ `note.buyer_name`/`buyer_address` เมื่อบิลเดิมขาจร (เดิมส่ง `buyer_address: null` เสมอ) · response `credit_notes[]` เพิ่ม 2 field
- **report-bc:** `receipt-adjustment.html` `<title>` "ใบกำกับภาษี" → "ใบลดหนี้ / ใบเพิ่มหนี้" ข้อความตายตัว — engine `banded` แทนค่า `{{…}}` ที่ paginator ฝั่งหน้าเว็บเฉพาะใน `<body>` ไม่แตะ `<head>` จึงใช้ `{{document_title_th}}` ใน `<title>` ไม่ได้
- **smoke:** `sales-bc/pos-exchange-credit-note` เพิ่มข้อ 7 — (a) บิลเดิมขาจร + กรอกชื่อ/ที่อยู่ → อยู่ที่ `pos_sale_credit_notes` และ `receipts.customer_name_th`/`customer_address` ของใบลดหนี้ และใบพิมพ์ A4 (b) บิลเดิมมีลูกค้า + กรอกค่ามา → ใช้ของลูกค้า ค่าที่กรอกถูกเพิกเฉย (c) ไม่กรอก = ว่าง ยังออกใบ (d) กรอกบนบิลที่ไม่มีใบลดหนี้ = เพิกเฉย · unit: finance (`pos-sale-operations`) + sales (util · `create` · `completeHeld` · `printExchangeCreditNote`)
- **กับดัก:** `migration:generate:sales` บน DB dev ติด enum `customers_branch_type_enum` / `pos_sale_revisions_*_enum` มาด้วย (drift เดิม เหมือน BE-54) — ตัดทิ้ง เก็บเฉพาะ 2 คอลัมน์ (**ต้นเหตุแก้แล้ว 2026-12-04, #47** — ตอนนี้ generate ไม่มี drift) · `pnpm run migration:generate:<bc> --name=…` ไม่ส่ง `--name` ต่อ (ใช้ `npm run …`) · spec ที่สร้าง DTO ของบิล POS ต้องใส่ `credit_note_buyer_*: null` (`createDto`/`completeDto`) — `tsc -p tsconfig.json` จับได้ unit test ไม่เห็น
- **deploy:** migrate `erp_sales` (2 คอลัมน์ nullable) · finance-bc ก่อนหรือพร้อม sales-bc (ตัวเก่าไม่รู้จักช่องใหม่ ออกใบลดหนี้ได้แต่ไม่มีผู้ซื้อ — ไม่ error) · ไม่มีสิทธิ์ใหม่ · **ต้องอัปโหลดแม่แบบ `receipt-adjustment.html` 3 แถว (`receipt_credit_note`, `receipt_debit_note`, `pos_credit_note`) หลัง deploy** — ผู้ใช้ทำเอง · FE-62 ทำต่อได้

### 2026-12-02 · แก้บัคจาก QA E2E: issue ใบกำกับจาก DN ที่ยกเลิก (#30) · ยกเลิกใบปรับสต็อกที่รออนุมัติ (#18) · item-group ไม่ส่ง parent (#13) · item-group deadlock (#15) — 4 branch จาก main `8ff41d14` (#15 ซ้อนบน #13) · erp-api PR #85 #86 #87 #88 (merge แล้ว 2026-12-03) + งานต่อ `fix/tree-write-lock-warehouses-gl-accounts` ✅ **`pnpm verify` ครบบน local: inventory-bc ทั้ง 3 branch (smoke ผ่านทุกไฟล์รวม smoke ใหม่) · finance-bc ขั้น 1–5 ผ่าน, smoke ล้ม 3 ไฟล์ที่ไม่เกี่ยวกับงานนี้ — ดูด้านล่าง**

- **#30 (`fix/qa-30-receipt-issue-cancelled-dn`, finance-bc):** `ReceiptsService.issue()` ตรวจ `dn_status = SUBMITTED` ซ้ำก่อนดึงเลข (409, ไม่มีเลข/GL/AR) — เดิมตรวจแค่ตอน create/update · ยกเว้น `is_issued_on_delivery` เพราะ sales-bc เรียก issue ใบของ DN เองขณะ DN ยัง `INVOICING` (ถ้าไม่ยกเว้น DN submit ทุกใบพัง) · **หลัง BE-14 (2026-11-18) ทางนี้แทบปิดอยู่แล้ว**: สร้างใบมือที่อ้าง DN ซึ่งออกใบเองแล้วได้ 409 `DELIVERY_NOTE_ALREADY_INVOICED` · DB ตอนนี้ไม่มีใบมือที่อ้าง DN เลย (ตรวจ 2026-12-02: มีแต่ `is_issued_on_delivery` ISSUED 3 / VOID 9) จึง**ไม่มี smoke** — สร้างสถานะนี้ผ่าน API ไม่ได้ และ smoke เขียน DB ตรงไม่ได้ · คุมด้วย unit 3 เคส (CANCELLED → 409 ไม่ดึงเลข/GL/outbox · SUBMITTED ผ่าน · ใบของ DN เองขณะ INVOICING ผ่าน)
- **#18 (`fix/qa-18-cancel-pending-stock-adjustment`, inventory-bc):** `cancel()` ข้ามการย้อนสต็อกเมื่อใบเป็น `PENDING_APPROVAL` (แยกลูปเป็น `reverseAdjustmentLines`) · เดิมใช้ guard ของ SUBMITTED กับทุกสถานะ ได้ 409 ทุกครั้ง **และถ้าล็อตบังเอิญเท่ากับ `counted_qty` จะเขียน `system_qty` ที่ค้างทับยอดจริง** · smoke ใหม่ `stock-adjustment-cancel-pending` อ่าน threshold อย่างเดียว (ไม่แตะ shared settings; ไม่ได้ตั้ง threshold = log แล้วจบ)
- **#13 (`fix/qa-13-item-group-omitted-parent`, inventory-bc):** `create()` ถือว่า ไม่ส่ง / `null` = root (`''` ยังเป็น 400 จาก `@IsUUID` ของ DTO) · เดิมไม่ส่งฟิลด์ → `assertValidParent(undefined)` → `findOne({ where: { id: undefined } })` ซึ่ง TypeORM ตัดเงื่อนไขทิ้งแล้วคืนกลุ่มแรกในตาราง → 400/201 แล้วแต่ข้อมูล (QA เห็น 201 ตอน 2026-11-19 เพราะบังเอิญ ไม่ใช่เพราะแก้แล้ว) · unit spec ใหม่ `item-groups.service.spec.ts` (mock เลียน TypeORM, ไม่มี fix ล้ม 2/6) · smoke ใหม่ `item-group-optional-parent`
- **#15 (`fix/qa-15-item-group-tree-lock`, inventory-bc, ซ้อนบน #13):** create/update/delete ของ item-group ผ่าน `inTreeTransaction()`: **(1) ต่อคิว promise ใน process ก่อนขอ connection** แล้ว **(2) `SELECT pg_advisory_xact_lock(ITEM_GROUP_TREE_LOCK_KEY)`** เป็นคำสั่งแรกของ transaction (กันข้าม PM2 worker) · ชั้น (1) จำเป็น: รอบแรกที่มีแต่ advisory lock smoke ได้ 500 `timeout exceeded when trying to connect` 8/12 — ตัวที่รอ lock ถือ connection ไว้ตลอด pool (`max: 5`, `connectionTimeoutMillis: 2000`) เต็ม ซึ่งจะลาก endpoint อื่นของ inventory-bc ล่มไปด้วย · เดิมทุกการเขียน rebuild `lft/rgt` ทั้งตาราง (`find()` ไม่มี ORDER BY แล้ว `save()` ทุกแถว) ถ้ารันพร้อมกันจะล็อกแถวชุดเดียวกันคนละลำดับจนได้ `40P01` → 500 และตัวที่ snapshot ไม่เห็นแถวใหม่ของอีกตัวเขียน `lft/rgt` ทับซ้อนได้ · lock ยังปิดช่อง "เช็กว่าไม่มีลูกแล้วลบ" ขณะมีคนสร้างลูกพร้อมกันด้วย · smoke ใหม่ `item-group-concurrent-writes` (PUT + POST 11 ตัวพร้อมกัน × 3 รอบ → ตรวจ nested set ทั้งตาราง → ลบพร้อมกัน) **รันกับโค้ดเก่าแล้วได้ 500 deadlock 4/12 ตั้งแต่รอบแรก** · unit 6 เคส (lock ต้องมาก่อนการอ่าน · มี transaction เปิดพร้อมกันได้ทีละ 1 · write ที่ล้มไม่ทำให้คิวค้าง)
- **กับดัก (ใช้ได้ทั่วไป): lock ที่รอใน Postgres = connection ที่ถูกถือไว้** — ทุกครั้งที่จะเพิ่ม lock ที่อาจมีคนรอนาน (advisory / `FOR UPDATE` บนแถวที่แย่งกันบ่อย) ให้คิดเรื่อง pool `max: 5` ต่อ process ด้วย
- **งานต่อจาก #15 (`fix/tree-write-lock-warehouses-gl-accounts`, 2026-12-03) ✅ smoke ผ่านทั้ง inventory-bc และ finance-bc:** ย้าย `inTreeTransaction` ไปเป็น helper กลาง `NestedSetWriteQueue` ใน `libs/common` (Rule of Second Use) แล้วใช้กับ**ทุกต้นไม้ที่ rebuild `lft/rgt`**: `item_groups` (`ITEM_GROUP_TREE_LOCK_KEY`) · `warehouses` (`WAREHOUSE_TREE_LOCK_KEY`) · `gl_accounts` create/update/delete (`GL_ACCOUNT_TREE_LOCK_KEY` — key แบบ single bigint จึงไม่ชนกับ two-key lock ของ COGS ใน erp_finance; `moveRole` ไม่ rebuild จึงไม่ใส่) · ระหว่างทำพบ**บัคแบบ #13 ใน `warehouses`**: ไม่ส่ง `parent_warehouse_id` → คลังแรกในตารางเป็น parent (บน DB dev คลังแรกเป็น leaf จึงได้ 400) — แก้ให้ไม่ส่ง = root · smoke ใหม่ `warehouse-tree-writes` และ `gl-account-tree-writes` (ยิงพร้อมกัน × 3 รอบ → ตรวจ nested set ทั้งตาราง → ลบพร้อมกัน) · **smoke รอบแรกของ `gl-account-tree-writes` ล้ม `fetch failed`:** lock ถูกต้องและผังบัญชีไม่เสีย แต่การเขียนหนึ่งครั้งใช้ ~10 วินาที (จากเครื่องที่ต่อผ่าน VPN) เพราะ `rebuildTree` เรียก `save()` ทีละแถวทั้ง 250 แถว และ `find()` ไม่มี ORDER BY ทำให้ลำดับพี่น้องสลับทุกครั้ง (แทบทุกแถวเปลี่ยน) — คิวลบ 33 ตัวรอนานเกินที่ client รอได้ · แก้ด้วย helper `rebuildNestedSetTable` (`libs/common`): เรียงพี่น้องคงที่ (`item_groups`/`warehouses` ตาม `id`, `gl_accounts` ตาม `code`) แล้วเขียนเฉพาะแถวที่เปลี่ยนด้วย `UPDATE … FROM unnest(…)` ครั้งเดียว ไม่แตะ `updated_at` · **ผลที่มองเห็น:** ลำดับบัญชีในผังบัญชี/งบการเงิน (เรียงตาม `lft`) เรียงตาม `code` ภายใต้พ่อแม่เดียวกันเสมอ — เดิมสลับทุกครั้งที่มีการเขียน · · ต้นไม้ใหม่ในอนาคต: ใช้ `NestedSetWriteQueue` พร้อม key ของตัวเองที่ไม่ซ้ำใน DB เดียวกัน
- **กับดัก (ใช้ได้ทั่วไป):** `where: { id: undefined }` ใน TypeORM **ไม่ใช่ "ไม่พบ" แต่คือ "แถวไหนก็ได้"** — ทุก `findByIdOrNull` ที่รับค่าจาก DTO optional ต้องกัน `undefined` ก่อน
- **finance-bc smoke ล้ม 3 ไฟล์เดิมทั้ง 2 รอบ ไม่เกี่ยวกับ #30** (log ไม่มีข้อความ guard ใหม่เลย และไม่มีไฟล์ไหนออกใบมือที่อ้าง DN · ยังไม่ได้รันเทียบบน main): `ap-invoice-submit-guard` (lot ของ smoke ถูกหักหมดก่อนยกเลิก GR — 409 จาก inventory-bc) · `receipt-slip-line-amount` (เจอบรรทัดคืนติดลบแบบ BE-41 แต่ smoke คาดว่าบวก) · `sale-line-profit` (ต้นทุนรายงาน POS ไม่ตรงเมื่อมีรายการคืน — อาการแบบ #36) · ต้องตามแก้แยก
- **ผลเทสบนโดเมนจริง (2026-12-03, หลัง deploy `c34ce9f4` — รันไฟล์ smoke ตัวเดิมชี้ไปที่โดเมน):** #13 ✅ · #15 ✅ (รอบแรก) · #18 ✅ (ใบที่รออนุมัติยกเลิกได้ สต็อกไม่ขยับ) · warehouses ✅ (ไม่ส่ง parent = root, ยิงพร้อมกัน/ลบพร้อมกัน 2xx, ต้นไม้ถูกต้อง) · ผังบัญชี ✅ (ยิงพร้อมกัน 2.3 วินาที, ผังถูกต้อง, พี่น้องเรียงตาม `code` ครบ 217 บัญชี) · #30 ไม่มีทางทดสอบผ่าน API (คุมด้วย unit) · **#15 รอบสองล้ม 404 หนึ่งตัว → เจอต้นเหตุ #14 ในโค้ด** (ข้อถัดไป)
- **#14 ส่วนที่เป็นบัคในโค้ด ✅ แก้แล้ว (`fix/base-update-read-in-transaction`, 2026-12-03):** `BaseServiceOperations._updateEntity` (ทุก PUT/PATCH ทุก BC) โหลดแถวด้วย `Repository.preload()` ซึ่ง **TypeORM 0.3.31 ไม่ใช้ transaction ที่ส่งไป** — `EntityManager.preload` อ่านผ่าน `connection.manager` = connection อื่นใน pool แบบ autocommit → pgpool กระจายไป async standby ที่ยัง replay ไม่ถึง → PUT ทันทีหลัง POST ได้ 404 · **วัดบนโดเมนจริงก่อนแก้: 18/25 ครั้ง** (smoke ใหม่ `update-right-after-create`) · และถ้าอ่านได้ค่าเก่าแทน การ save จะเขียนค่าเก่าของคอลัมน์อื่นทับ · แก้: helper `_loadAndMerge()` = `findOneBy({ id })` บน repository ของ transaction + `merge()` แทน `preload()` ทั้ง 3 จุดในไฟล์ (update ทีละตัว, bulk upsert, `_preloadAndUpdate`) · ยืนยันกับ pgpool แล้วว่า statement ใน transaction หลัง `pg_advisory_xact_lock` ไป primary 12/12 (pgpool ถือ volatile function เป็น write) แต่ autocommit / ก่อน write ตกไป standby ~ครึ่งหนึ่ง · spec 11 ไฟล์ที่ mock `preload` ย้ายเป็น `findOneBy` + `merge`
- **#14 ที่เหลือ (ต้องตัดสินใจระดับ infra, Known Gap 21):** GET ทันทีหลัง write ข้าม connection/ข้าม service ยังอาจเห็นค่าเก่า — ใช้ response ของ action นั้นเอง หรือปิด load balancing
- **deploy:** ไม่มี migration / สิทธิ์ใหม่ · #30 / #18 / #13 อิสระต่อกัน · #15 ต้อง merge หลัง #13 (แก้ `create()` ตรงเดียวกัน)

### 2026-12-02 · บรรทัดติดลบที่อ้างบิล ABB เดิม → ใบลดหนี้อัตโนมัติคู่กับใบกำกับใหม่ยอดเต็ม (BE-54, `feat/be-54-referenced-return-credit-note` จาก main `41b05857` หลัง BE-53 merge) ✅ **`pnpm verify` ครบ 6 ขั้นบน local ทั้ง finance-bc · sales-bc · `tsc -p tsconfig.json` 0 · `seed --dry-run` 15/15 · ยังไม่ commit**

- **ทำไม:** BE-41 หักกลบบรรทัดคืนในใบกำกับใหม่ ซึ่งไม่ใช่วิธีที่ ม.86/10 เขียนไว้ · เมื่อบรรทัดคืน**อ้างบิลเดิมที่เป็นใบกำกับอย่างย่อ** ระบบออกใบลดหนี้อ้างใบเดิมให้เอง · มติผู้ใช้ 2026-12-02: ก–จ ตามข้อแนะนำของใบงาน (เฉพาะ ABB · ปนอ้าง/ไม่อ้างได้ · เสมอใต้สวิตช์เดิม · void ทั้งชุด · คืนเงินตามใบลดหนี้ + รับเงินตามใบใหม่) · อ้างบิลเดิมหลายใบได้ (ใบลดหนี้ใบละบิลเดิม) · ตารางใหม่ `pos_sale_credit_notes` (ไม่ใช่แถว `pos_returns` — รายงานจะนับคืนซ้ำ) · ขาเงินภายในอยู่ใน finance-bc เท่านั้น
- **finance-bc:** `RecordSale.credit_notes[]` → ร่างใบกำกับใหม่ (เฉพาะบรรทัดขาย + บรรทัดคืนที่ไม่อ้าง) → ร่างใบลดหนี้ต่อใบเดิม (`createCreditNoteForCounterExchange` ผ่าน `prepareDraft` ปกติ: อ้างใบเดิม ผู้ซื้อของใบเดิม เพดานคงเหลือ) → split tender กับ **ยอดใบใหม่ − Σ ใบลดหนี้** → ธุรกรรมเดียว: issue ใบใหม่ + ทุกใบลดหนี้ + tender + ต่อใบลดหนี้ `refundCreditNoteSurplus` (เงินสด เต็มใบ ไม่เต็ม = 409 ย้อนทั้งหมด) + payment entry เงินสดยอดเดียวกันตัดใบใหม่ · migration `ReceiptExchangeCreditNotes` (`receipts.exchange_receipt_id` FK + `exchange_payment_entry_id`) · `FindRecordedSale` คืน `credit_notes[]` และตัด payment entry ของใบลดหนี้ออกจาก `payment_entries` · `VoidSale.credit_note_ids` (void หลังใบใหม่) · ป้ายพิมพ์ `CREDIT_NOTE` = "ใบลดหนี้"
- **sales-bc:** `planExchangeCreditNotes` (ABB + บรรทัดที่อ้างบิล → จัดกลุ่มตามบิลเดิม · บิลเดิมไม่มีใบกำกับ = 400 `POS_NEGATIVE_LINE_REFERENCE_INVALID` reason `NO_TAX_INVOICE`) ใช้ทั้ง create / complete บิลพัก / resolve-completion · `toBillFinance` ทำให้บิลคง**รูปแบบ BE-41** (`total` = ยอดจ่ายสุทธิ, บรรทัดคืนติดลบจากยอดใบลดหนี้) · migration `PosSaleCreditNotes` · relation `credit_notes` (GET รายใบคืนเสมอ) · void ส่งใบลดหนี้/ใบคืนเงิน/payment ของใบลดหนี้ · `FindPaymentsByReceipt` ใส่บรรทัด `CREDIT_NOTE` (seq 0) ให้สลิป · `FindReceiptNumbersByItemIds` ตอบเลขใบลดหนี้ให้บรรทัดคืนที่อ้าง (หน้าเคลื่อนไหวล็อต — inventory-bc ไม่ต้องแก้) · route `POST /pos-sales/:id/credit-notes/:credit_note_id/print` อยู่ใน pos-return module (`PosSaleCreditNotesController`, สิทธิ์ `pos_return:print` เดิม ไม่ต้อง grant) · ใบลดหนี้ BE-07 ของบิลเดิมพิมพ์ "มูลค่าเดิม" เป็นยอดใบกำกับจริง (`invoiceTotalOf`) และ "มูลค่าที่ถูกต้อง" หักใบลดหนี้จากบิลเปลี่ยนสินค้าก่อนหน้าด้วย
- **กับดักที่กันไว้:** ใบใหม่ต้องยอดเต็ม ห้ามหักบรรทัดที่ออกใบลดหนี้ซ้ำ — unit test (finance + sales util) และ smoke ยืนยัน Σ ใบใหม่ − Σ ใบลดหนี้ = ยอดที่ tender ตัด · `pos_sales.total` ≠ ยอดใบกำกับของบิลเปลี่ยนสินค้า — ใช้ `invoiceTotalOf` (total + Σ `credit_notes[].total`) เมื่อต้องการ "มูลค่าใบกำกับ"
- **ตรวจแล้วว่าไม่ค้าง/ไม่ซ้ำ:** คำขอที่ finance-bc ปฏิเสธหลังร่าง (เช่น 409 คืนเงินไม่เต็มใบ) ทิ้งใบลดหนี้ DRAFT ไว้ได้ — ไม่มีผล: เพดานยอดและตัวกัน void/แปลงใบของใบเดิมนับเฉพาะ ISSUED (`findIssuedAdjustments`) และ DRAFT ไม่มีเลข · report-bc รับ `invoice.issued` ของใบลดหนี้แต่ไม่บวกยอด (`sales_summaries` มาจาก `profit.calculated`) รายงานขาย sales-bc นับบรรทัดคืนครั้งเดียว (smoke ยืนยัน) · ส่งซ้ำด้วย `Idempotency-Key` เดิมได้บิลเดิมพร้อม `credit_notes` ไม่ออกใบลดหนี้ใหม่ (`findReplayedBill` โหลด `credit_notes` แล้ว)
- **migration local ตัด drift ที่ไม่เกี่ยวออก:** generate ทั้งสอง BC ได้ enum `*_branch_type_enum` / `pos_sale_revisions_*_enum` สร้างใหม่ และ default `receipt_revisions.payments` ติดมา (DB เครื่อง dev ต่างจาก entity) — ไม่ใช่ของงานนี้ เก็บเฉพาะคอลัมน์/ตารางของ BE-54
- **smoke:** `sales-bc/pos-exchange-credit-note` (ราคาเท่ากัน · ส่งซ้ำ key เดิม · รายงานขายนับคืนครั้งเดียว · รับคืน POS ของจากบิลเปลี่ยนสินค้าได้ · แพงกว่า · ปน · VAT → ยกเว้น VAT · ปฏิเสธแล้วไม่มีใบลดหนี้ค้าง · void · พิมพ์ใบลดหนี้ + สลิปใบใหม่ · GL เงินสด/ลูกหนี้/ภาษีขายสุทธิ 0) · `finance-bc/counter-sale-return-lines` เพิ่มขั้น BE-54 (ใบใหม่ยอดเต็ม · ใบลดหนี้ `exchange_receipt_id` · คืนเงิน + รับชำระ เงินสด · ใบใหม่ชำระครบ) · `sales-bc/pos-negative-line` ข้อ 4 (อ้างบิลบน ABB) ตอนนี้วิ่งผ่านทางใบลดหนี้ ยอดบิลยังเท่าเดิม
- **deploy:** migrate erp_finance + erp_sales · finance-bc ก่อนหรือพร้อม sales-bc (finance-bc ตัวเก่าไม่รู้จัก `credit_notes` จะทิ้งบรรทัดที่ไปใบลดหนี้ — ส่วนใหญ่ตอบ 400 `PAID_AMOUNT_TOO_LOW` (sales-bc คืนสต็อก) แต่ถ้าแคชเชียร์ยื่นเงินสดเกินจะออกใบกำกับยอดเต็มโดยไม่มีใบลดหนี้) · ไม่ต้องอัปโหลดแม่แบบ (ใช้ `pos_credit_note` / `pos_credit_note_slip` ที่มีบน env แล้ว) · FE-61 ทำต่อได้

### 2026-12-02 · บิล POS ยอดรวม 0 ปิดได้โดยไม่ส่งวิธีชำระ (BE-53 จาก FE-49, `fix/be-53-zero-total-pos-sale-no-tender` จาก main `9a1a2d57`) ✅ **`pnpm verify` ครบ 6 ขั้นบน local ทั้ง finance-bc · sales-bc · `tsc -p tsconfig.json` 0 · ยังไม่ commit**

- **ปัญหา:** BE-41 ให้บิลเปลี่ยนสินค้ายอด 0 ปิดได้ แต่ DTO บังคับวิธีชำระ และ `amount > 0` · FE-49 จึงส่ง CASH 1 บาทแล้วทอน 1 บาท สลิปพิมพ์ "รับเงิน 1.00 ทอน 1.00" และรายงานวิธีชำระมีรายการ 1 บาทปน
- **แก้:** `splitPosTenders([], total)` (libs/common) — ยอด 0 = split ว่าง · ยอด > 0 = 400 `PAID_AMOUNT_TOO_LOW` (`meta.paid_amount: 0`) · `assertPosTendersCoverBill` ใช้ split ตรงเมื่อไม่มีวิธีชำระ (VAT บนยอด 0 ก็ยัง 0) · sales-bc: `payment_method` ใน `CreatePosSaleDTO`/`CompleteHeldPosSaleDTO` เป็น `@IsOptional()` (DTO ไม่รู้ยอด) · create/complete/resolve-completion อ่านวิธีชำระที่ไม่ส่งเป็น `[]` ให้กติกาเดิมตัดสิน · `summarizePosPaymentMethods()` ไม่มีวิธีชำระ = `null` (เดิมตกเป็น `MIXED`) ใช้ทั้งตอนปิดบิลและแก้บิล BE-18a · finance-bc `resolveTenders` เลิกตอบ 400 กับรายการว่าง ให้ split กับยอดจริงของ draft ตัดสิน
- **ผล:** `COMPLETED`, ไม่มีแถว `pos_sale_payments`, `payment_method: null`, `paid_amount`/`change_amount` 0, ใบกำกับออกเลขโดยไม่มีใบรับชำระ · ส่วน "ชำระโดย" ของใบพิมพ์ซ่อนเองอยู่แล้ว (`toPaymentParams` + CSS `:empty`) **ไม่ต้องอัปโหลดแม่แบบ** · ส่งวิธีชำระมากับยอด 0 ยังรับได้ (ทอนทั้งหมด) · ใช้กับบิลส่วนลดเต็มจำนวนด้วย ไม่ใช่เฉพาะ BE-41
- **ไม่มี** migration / สิทธิ์ใหม่ · **deploy:** finance-bc ก่อนหรือพร้อม sales-bc (finance-bc ตัวเก่าตอบ 400 กับรายการชำระว่าง แล้ว sales-bc คืนสต็อก — ไม่เสียหายแต่ปิดบิลไม่ได้)
- **กับดัก:** `pos_sales.payment_method = null` ตอนนี้มีสองความหมาย (บิลพัก / บิลยอด 0 ที่ปิดแล้ว) — ดู `status` เสมอ
- **smoke:** `sales-bc/pos-negative-line` เลิกส่ง 1 บาท + เพิ่ม ยอด 0 ส่งเงินสด 20 (ทอน 20) และยอด 107 ไม่ส่ง = 400 · `finance-bc/counter-sale-return-lines` เพิ่มเปลี่ยนสินค้ายอด 0 ไม่ส่งวิธีชำระ → ใบกำกับ ISSUED มีเลข ไม่มี `payment_allocations` · ผ่านทั้งสองไฟล์

### 2026-12-01 · บรรทัดจำนวนติดลบในบิลขาย POS = รับของคืนในบิลใหม่ / เปลี่ยนสินค้า (BE-41 รวม BE-40, `feat/be-41-negative-qty-sale-line` จาก main `4b9a02c9`) ✅ **merge + deploy แล้ว 2026-12-01** (erp-api PR #82 merge `9a1a2d57` · plan-erp PR #56 · `pnpm verify` ครบ 6 ขั้นบน local ทั้ง inventory-bc · finance-bc · sales-bc)

- **ตรวจหลัง deploy (2026-12-02 · อ่านอย่างเดียว):** workflow Deploy ของ `9a1a2d57` ผ่าน — migration `CounterReturnReceipts1796114599873` (erp_inventory) และ `PosNegativeQtyLines1796115417789` (erp_sales) รันสำเร็จใน log · pm2 reload inventory-bc/finance-bc/sales-bc ที่เวอร์ชัน `9a1a2d57bc9a` online ทุกตัว · routing outbox `stock.counter_returned`/`stock.counter_return_reversed` → finance-bc (`domain-event-routing.constant.ts`) · GET บน env ✅ `/iam/v1/system-status` ทั้ง 8 service `ok` เวอร์ชัน `9a1a2d57bc9a` · `/sales-bc/v1/sales-settings` มี `pos_allow_negative_qty_line = false` (ค่าเริ่มต้น) · ยังไม่ได้ทดสอบบิลจริงบน env (สวิตช์ปิด) · **ก่อนร้านเปิดสวิตช์:** นักบัญชียืนยัน ม.86/10

- **ผู้ใช้ตัดสิน (2026-12-01):** สวิตช์ `sales_settings.pos_allow_negative_qty_line` ปิดเป็นค่าเริ่มต้น ไม่มี permission ใหม่ · เฉพาะ RECEIPT/ABB ไม่ขายเชื่อ · ยอดรวมบิล ≥ 0 (= กติกา "เปลี่ยนสินค้าราคาไม่ต่ำกว่าเดิม" ของ BE-40) · อ้างบิลเดิมได้ไม่บังคับ — อ้าง = ราคา/ล็อต/ต้นทุนของบรรทัดเดิม ประเภทเอกสารต้องตรงกัน และนับเป็นยอดคืนของบรรทัดเดิม · ไม่อ้าง = ราคาที่ส่งมา (แก้ได้) เข้าล็อตล่าสุดที่ขายออกจากคลังนี้ ไม่มี = ล็อตใหม่ต้นทุนรับเข้าล่าสุด · หักกลบในใบเดียว **ไม่ออกใบลดหนี้** (⚠️ ม.86/10 — ให้นักบัญชียืนยันก่อนเปิดใช้) · รายงานขายนับเป็นยอดคืน
- **inventory-bc:** RPC `ConfirmPosSaleStock`/`ReversePosSaleStock` (facade `PosSaleStockService` ธุรกรรมเดียว รับคืนก่อนตัด) · แยก `confirmDelivery`/`reverseDelivery`/`confirmSalesReturn`/`reverseSalesReturn` เป็น `prepare*` + `apply*(manager)` (RPC เดิมทำงานเหมือนเดิม) · ตารางใหม่ `counter_return_receipts` (ledger ของการคืนแบบไม่อ้าง) · movement `POS_SALE_RETURN`/`POS_SALE_RETURN_REVERSAL` (ledger BE-45 แสดงเลขใบเสร็จ) · `postSalesReturn` บันทึก `source_doc_number` · `postCounterReturnLot` เปิดล็อตด้วย `SALES_RETURN` ไม่หักล้างล็อตค้างตัด · event `stock.counter_returned`/`stock.counter_return_reversed` → finance-bc
- **finance-bc:** `RecordSale` รับ `items[].is_return` (qty บวก) → `buildValidatedLines(…, lineReturns)` กลับเครื่องหมายบรรทัดคืน ส่วนลดท้ายบิลปันเฉพาะบรรทัดขาย · ปฏิเสธ total/net/VAT ติดลบ (`POS_NEGATIVE_LINE_VAT_BELOW_ZERO` เมื่อสองฝั่งต่างประเภท VAT — GL ลงภาษีขายติดลบไม่ได้) · `CogsService.handleCounterReturned/Reversed` (GL `Dr Inventory/Cr COGS` + P&L `RETURN`/`RETURN_CANCEL` · ไม่เขียน `cogs_entries`) · รายได้ของแถว RETURN เติมตอน `PriceSaleLines` (`priceCounterReturnLines` — แถวที่ยังเป็น 0) · ใบพิมพ์ต่อท้ายชื่อ "(คืน)"/"(Return)" และ `priced_line_total` ติดลบ — **ไม่ต้องอัปโหลดแม่แบบ**
- **sales-bc:** DTO `qty` เป็น `@NotEquals(0)` + `return_of_pos_sale_item_id` · คอลัมน์ใหม่ `pos_sale_items.return_of_pos_sale_item_id` + `sales_settings.pos_allow_negative_qty_line` · กติกาใน `prepareReturnLines`/`assertReturnBillTotal`/`assertHeldReturnLinesCompletable` · `computeProvisionalTotals` คิดบรรทัดคืนแยกจากฐานส่วนลด · ต่อสาย create/hold/updateHeld/completeHeld/resolve/void/ชดเชย ผ่าน `confirmBillStock`/`reverseBillStock` (บิลไม่มีบรรทัดติดลบใช้ RPC เดิม) · `applyReferencedReturns` ขยับ `returned_stock_qty` ของบิลเดิม — **จองจำนวนก่อนเรียก inventory/finance** (`claimReferencedReturns`, commit แยก ตรวจบิลเดิมยัง COMPLETED) คืนการจองทุกทางที่สต็อกไม่ขยับ/ถูกคืน (`releaseReferencedReturns` · ยกเลิกบิลพักที่สต็อกค้างตัดคืนใน transaction เดียวกับที่ล้าง flag) คงไว้ทาง COMPLETING/สต็อกค้างตัด · ยอดเงินบวกตอน commit · void คืนทั้งจำนวนและยอด · 409 `POS_SALE_HAS_NEGATIVE_LINES` กับแก้บิล/แปลงใบ · รายงานขาย `findPosReportNettedReturns` · ราคาขายล่าสุดของลูกค้าไม่นับบรรทัดติดลบ
- **migration:** erp_inventory `CounterReturnReceipts` · erp_sales `PosNegativeQtyLines` (ตัด enum drift ของ `customers`/`pos_sale_revisions` ที่ generator ติดมาออกแล้ว) · ไม่มี backfill · ไม่ต้องแก้ seed
- **deploy:** inventory-bc + finance-bc ก่อน (หรือพร้อม) sales-bc — sales-bc เรียก RPC ใหม่ทันทีที่บิลมีบรรทัดติดลบ (สวิตช์ปิดอยู่จึงไม่มีบิลแบบนี้จนกว่าร้านเปิด)
- **ข้อจำกัดที่รู้แล้ว:** ของที่ได้จากบิลเปลี่ยนสินค้ายอด 0 คืนผ่าน POS return ไม่ได้ (ใบลดหนี้เกินยอดใบกำกับ) — เปลี่ยนต่อด้วยบรรทัดติดลบที่อ้างบรรทัดนั้นได้ · ทางออกใบลดหนี้แยกเมื่ออ้างบิลเดิมจดไว้ BE-90 ข้อ 6 · ประวัติรายการสินค้า (BE-33) ยังแสดงบรรทัดติดลบเป็นบรรทัดของบิล
- **smoke:** `sales-bc/pos-negative-line` (สวิตช์ · ไม่อ้าง/อ้าง/ล็อตใหม่ · ยอดติดลบ · void คืนยอดบิลเดิม) · `inventory-bc/pos-sale-stock-return-line` (ธุรกรรมเดียว · ledger) · `finance-bc/counter-sale-return-lines` (ใบเดียว · GL · P&L · void) · fixture `sales-bc/_pos-negative-line-fixture.mjs` สร้างสินค้า + stock entry ของตัวเอง (ข้อมูล local มีสินค้าที่มีของแค่ 1 ตัวต่อคลัง)

### 2026-12-01 · บรรทัดย่อยสินค้าในใบพิมพ์ไม่มีตัวคั่นค้าง (BE-52, `fix/be-52-item-subline-separator` จาก main `980c305e`) ✅ **`pnpm verify report-bc` ครบ 6 ขั้นบน local · ยังไม่ merge/deploy · ยังไม่อัปโหลดแม่แบบ**

- อาการ: สินค้าไม่มีชื่ออังกฤษพิมพ์ `ITM-000069 ·` — 12 แม่แบบเขียน `{{row.sku}} · {{row.name_en}}` และ banded engine ไม่มีเงื่อนไข
- แก้: report-bc ประกอบ `items[].item_sub_line` (`toItemSubLines()` ใน `mergeParams`) ใส่ตัวคั่นเฉพาะเมื่อมีทั้งสองค่า · แม่แบบพิมพ์ `{{row.item_sub_line}}` · ไม่แตะ mapper ของ BC อื่น ไม่กระทบยอด/ภาษี
- **หลัง deploy (ลำดับสำคัญ):** deploy report-bc **ก่อน** แล้วอัปโหลด 12 ไฟล์ `ap-invoice` · `delivery-note` · `goods-receipt` · `pos-return-receipt` · `purchase-order` · `purchase-return` · `quotation` · `receipt-adjustment` · `receipt-non-tax` · `receipt-tax-invoice` · `sales-order` · `sales-return` ตาม `_README.md` — HTML ใหม่บนโค้ดเก่าจะพิมพ์บรรทัดย่อยว่าง (รหัสหายด้วย)
- `POST /print-templates/preview` และ `/:id/render` ไม่ประกอบค่าให้ แถวตัวอย่างต้องส่ง `item_sub_line` เอง

### 2026-12-01 · หน้าตั้งค่าเลขเอกสาร: เลขถัดไป + prefix ทุกชุดทุก BC (BE-42, `feat/be-42-document-number-settings` จาก main `03624ca5`) ✅ **`pnpm verify` ครบ 6 ขั้นบน local ทั้ง supplier-bc · inventory-bc · sales-bc · finance-bc (smoke ใหม่ 4 ไฟล์ผ่าน) · `tsc -p tsconfig.json` 0 · `seed --dry-run` 15/15 · push แล้ว erp-api PR #80 · plan-erp PR #54 · ยังไม่ merge/deploy**

- **ผู้ใช้ตัดสิน:** ขอบเขตทุกกลุ่ม (finance/sales/supplier/inventory · 28 ชุด) · ตั้งได้ตลอดแต่ต้องมากกว่าเลขล่าสุด · ตั้ง prefix ได้ · prefix ชนกัน = **ถามยืนยัน ไม่ห้าม** (2026-12-01) · แก้ปีที่ผ่านมาได้เมื่อเปิดสวิตช์ (2026-12-01)
- **โครง:** ต่อ BC มี `document_number_prefixes` + `document_number_setting_logs` (โมดูล leaf `document-number-prefix`) และ `document-number-setting` (owner side + `DocumentNumberSettingEventsController` RPC) · ตรรกะร่วมอยู่ `libs/common` (`BaseDocumentNumberPrefixService`, `BaseDocumentNumberSettingsService`, `document-number-counter.util.ts`, `DOCUMENT_NUMBER_TYPES`) · finance-bc เป็น facade HTTP `/document-number-settings` (ตรวจปีที่ผ่านมา + prefix ชนข้าม BC ภายใต้ Redis lock)
- **number service 19 ตัว** อ่าน prefix จากตารางใน transaction เดียวกับที่ล็อก counter และเปิด `readLastNumber/lockLastNumber/writeLastNumber` (`IDocumentNumberSeries`) ให้ settings ใช้ lock เดียวกัน · `RECEIPT_NUMBER_PREFIX_BY_DOCUMENT_TYPE` → `RECEIPT_DOCUMENT_NUMBER_TYPE` · `AP_INVOICE_NUMBER_PREFIX_BY_DOCUMENT_TYPE` → `AP_INVOICE_DOCUMENT_NUMBER_TYPE` (map ไปคีย์ของ registry แทน prefix) · ลบ `SALES_RETURN_NUMBER_PREFIX`
- **migration:** erp_sales · erp_supplier · erp_inventory · erp_finance (ตารางใหม่ 2 ตาราง/BC + `finance_settings.is_past_year_document_number_edit_enabled`) · ไม่มี backfill (ไม่มีแถว = ใช้ค่าเริ่มต้น)
- **สิทธิ์ใหม่:** `document_number_setting:view|update` (finance-bc) + UI `page:view_document_number_settings` / `component:btn_update_document_number_setting` · **ไม่มี grant migration** (กับดัก deploy order) — superadmin ได้จาก sync · role อื่นทำ PR แยกหลัง deploy ที่ sync แล้ว
- **deploy:** ต้องขึ้นครบ 4 BC พร้อม migration ก่อนเปิดหน้าจอ (BC ใดยังไม่มี RPC → 503) · `PATCH /finance-settings` เปลี่ยน `price_tolerance_percent` เป็นไม่บังคับ (client เดิมไม่กระทบ)
- **กับดัก:** prefix ที่ยืนยันทั้งที่ชนกับชุดที่**ใช้อยู่** (`is_current: true`) จะทำเลขเอกสารซ้ำได้จริงแบบบั๊ก `DN-` ของ BE-35 · ใบ finance ที่ลงวันที่ย้อนปีใช้ counter ของปีนั้นแต่ prefix ปัจจุบัน · smoke เลื่อน counter `FX_REVALUATION` ของปีปัจจุบันบน local ไปข้างหน้าทีละ 1 ต่อรอบ (ย้อนไม่ได้ ตั้งใจ) · query DTO ตัวเลข (`?year=`) ต้องมี `@Type(() => Number)` — `@ValidatedQuery` ไม่แปลงให้ (smoke จับได้ unit ไม่เห็น) · migration ที่ generate บนเครื่องนี้ติด enum drift ของ `customers`/`pos_sale_revisions`/`receipts` + default `receipt_revisions.payments` มาเหมือนเดิม — ตัดออกแล้ว

### 2026-11-30 · ใบส่งของ/ใบกำกับภาษี (ขายเชื่อ) ออกเลข `IVTX-` เล่มของตัวเอง (BE-37, `feat/be-37-delivery-note-invoice-series` จาก main `901a1a75`)

- **เปลี่ยน:** `ReceiptsService.issueForDeliveryNote` ออก `INV_TAX_INVOICE` (ค่าคงที่ `DELIVERY_NOTE_INVOICE_DOCUMENT_TYPE`) แทน `FULL_TAX_INVOICE` → counter `IVTX-` แยกจาก `INV-` ของใบเต็มรูปหน้าร้าน · `ORIGINAL_AND_COPY_RECEIPT_DOCUMENT_TYPES` เพิ่ม `INV_TAX_INVOICE` (ถ้าไม่เพิ่ม ใบส่งของใบใหม่จะพิมพ์ชุดเดียว — ถอยหลังจาก BE-22)
- **ไล่ทุกจุดที่เช็ก `FULL_TAX_INVOICE`** (finance-bc / sales-bc / report-bc): ชุดกติกาใบเต็มรูป (`BUYER_IDENTITY_REQUIRED`, `VAT_BEARING`, `ADJUSTABLE`, `ALLOCATABLE`) มี `INV_TAX_INVOICE` อยู่แล้ว · ภ.พ.30 (`sumVatBucketsForPeriod`) นับทุกใบ ISSUED ไม่ดูประเภท · GL ลงบัญชีขายเชื่อเหมือนกัน · ที่เหลือเป็นของ POS (`PosSaleDocumentType`, แปลงใบย่อ, POS ขายเชื่อ, `resolveIsVatIncluded` override) ซึ่งตั้งใจคงเป็น `FULL_TAX_INVOICE` · report-bc ไม่มีโค้ดอ้างประเภท (ต้นฉบับ+สำเนามาจาก finance-bc)
- **ไม่ย้ายใบเก่า:** ใบที่ใบส่งของออกก่อน deploy คง `FULL_TAX_INVOICE`/`INV-` · ชื่อบนกระดาษยังผูก `is_issued_on_delivery` จึงพิมพ์ซ้ำได้ชื่อเดิม
- **ไม่มี** migration / สิทธิ์ใหม่ / แม่แบบใหม่ · หลัง deploy ตรวจว่าแถว `receipt_inv_tax_invoice` บน env มี `html_hash` เท่าแถว `receipt_full_tax_invoice` และผูกหมายเหตุท้ายเอกสารกับ `receipt_inv_tax_invoice` ถ้าร้านใช้กับใบส่งของ
- **กับดัก:** หมายเหตุท้ายเอกสาร (BE-21) ผูกต่อ document type — ใบ IVTX ไม่เห็นหมายเหตุของ `receipt_full_tax_invoice`

### 2026-11-30 · วันที่ พ.ศ. ทุกใบพิมพ์ + ยอดบรรทัดสลิปรวม VAT (BE-51, `fix/be-51-pos-bill-template-gaps` จาก main `63615ae6`) ✅ **`pnpm verify` ครบ 6 ขั้นบน local ทั้ง finance-bc · report-bc**

| เรื่อง | รายละเอียด |
|---|---|
| ทำอะไร | report-bc แปลงทุก param ที่เป็นวันที่ `YYYY-MM-DD` ทั้งค่า (รวมใน `items`) เป็น `dd/mm/พ.ศ.` (en = ค.ศ.) ตอนพิมพ์ — ทุกเอกสารโดยไม่แก้ mapper ของ BC · งบการเงินที่เขียนวันที่ในประโยคแก้ที่ finance-bc · สลิปใช้ `priced_line_total` (รวม VAT) แทน `line_total` (ก่อน VAT) · `srs-p6.html` `#be51-printed-dates` |
| ไม่ทำ | ชื่อเอกสาร (มติผู้ใช้คงเดิม) · A4 ยังพิมพ์จำนวนเงินก่อน VAT |
| หลัง deploy | อัปโหลด `receipt-slip.html` + `receipt-non-tax.html` (`<title>` + ยอดบรรทัด) · วันที่เปลี่ยนเองทุกใบไม่ต้องอัปโหลด |
| กับดัก | ใครอ่าน `document_prints.params` แล้ว parse วันที่เป็น ISO จะพัง — ตอนนี้เป็นรูปแบบที่พิมพ์ · วันที่กลางข้อความไม่ถูกแปลง (ตั้งใจ — กันเลขล็อต) |

### 2026-11-30 · บิลขายหน้าร้าน 3 แบบจัดรูปตามบิลจริงของร้าน + หมายเลขเครื่อง POS (BE-48, `feat/be-48-pos-bill-layout` จาก main `d019b7fd`) ✅ **`pnpm verify` ครบ 6 ขั้นบน local ทั้ง report-bc · finance-bc · `tsc -p tsconfig.json` 0 · ยังไม่ commit**

| เรื่อง | รายละเอียด |
|---|---|
| ทำอะไร | สลิป 80mm (ใบเสร็จธรรมดา + ใบย่อ) และ A4 (ใบเต็มรูป/ใบย่อ/ใบส่งของ-ใบกำกับ + ใบเสร็จธรรมดา) จัดวางแบบบิลตัวอย่างของร้าน — ข้อตกลงของ layout + param ใหม่อยู่ `srs-p6.html` `#be48-pos-bill-layout` · สัญญา API `api-workflow-guide.html` `#pos-bill-layout` |
| ของใหม่ | คอลัมน์ `company_profiles.pos_terminal_id` (migration `erp_finance`) รับใน `PATCH /company-profiles` — **ไม่ส่ง = คงค่าเดิม** (ต่างจากฟิลด์อื่นของ PATCH นี้ ซึ่งไม่ส่ง = ล้าง) · param report-bc `company_phone_line` / `company_tax_id_line` / `company_pos_terminal_line` / `issued_time_display` / `footer_note_lines` · param finance-bc `source_reference_number` |
| ไม่ลด | คอลัมน์ตาราง A4 ครบเดิม + คอลัมน์ "หน่วย" แยก · แถวสรุปครบทุกแถว (สลิป 7 · A4 ใบกำกับ 7 · A4 ใบเสร็จธรรมดา 6) · ชำระโดย/เงินทอน · ป้ายต้นฉบับ/สำเนา/ฉบับแก้ไข · watermark ร่าง |
| เปลี่ยนพฤติกรรม | สลิปเลิกพิมพ์ "(VAT INCLUDED)" (ข้อความ §86/6 ใน `tax_note_th` ยังอยู่) และ "ขอบคุณที่ใช้บริการ / เอกสารนี้ออกโดยระบบ ERP อัตโนมัติ" — ร้านใส่เองผ่านหมายเหตุท้ายเอกสาร · ลายเซ็น A4 เป็น "ผู้รับสินค้า / ผู้รับเงิน" (เดิม "ผู้รับเงิน / ผู้มีอำนาจลงนาม") |
| หลัง deploy | migration `erp_finance` · อัปโหลดแม่แบบ 5 ไฟล์ (`receipt-slip`, `receipt-tax-invoice`, `receipt-non-tax`, `pos-credit-note-slip`, `pos-return-receipt-slip`) ด้วย `PUT` — เทียบ `html_content` กับเวอร์ชันก่อนหน้าใน git ก่อนทับ · พิมพ์ทดสอบบนเครื่องพิมพ์ความร้อนจริง |
| กับดัก | `migration:generate:finance` ยังพ่น drift เก่า (`receipts_customer_branch_type_enum`, default ของ `receipt_revisions.payments`) — ตัดออก · `:has()` ใช้ได้ใน Chromium ของ Gotenberg (ใช้จัด POS ID กึ่งกลางเมื่อซ่อนที่อยู่) |
| ค้าง (ไม่ทำ) | เบอร์โทรลูกค้า + เครดิตเทอม "n วัน" บน A4 (receipt ยังไม่ snapshot) · POS ID แยกตามเครื่อง/ลิ้นชัก (BE-90) · FE-56 |

### 2026-11-30 · export รายงานเป็น PDF (BE-34, `feat/be-34-report-export-pdf` ย้ายขึ้น main `53b032b6`) ✅ **`pnpm verify report-bc` + `pnpm verify iam` ครบ 6 ขั้นบน local · `tsc -p tsconfig.json` 0**

| เรื่อง | รายละเอียด |
|---|---|
| ทำอะไร | `POST /report-bc/v1/report-exports/pdf` — FE ส่งตารางที่ประกอบแล้ว report-bc จัดรูปและ render (`srs-p6.html` §09 · `api-workflow-guide.html` E3.3) · แม่แบบเป็นไฟล์ใน repo ไม่ต้องอัปโหลดหลัง deploy |
| โลโก้ | หัวกระดาษมีโลโก้ร้านของ BE-32 (ซ้ายบน · `CompanyLogoService` ตัวเดียวกับใบพิมพ์ · ดึงไม่ได้ = พิมพ์ต่อโดยไม่มีโลโก้) · ฟอนต์ TH Sarabun New ฝังโดย `GotenbergService` (BE-39) |
| สิทธิ์ | `report_export:pdf` + `component:btn_export_reports` ให้ผู้ถือ `sales_report:view` / `purchase_order:view` — migration `erp_iam` upsert แถว catalog เอง จึง deploy รอบเดียวได้ · ทดสอบ grant ด้วย policy ชั่วคราวใน transaction แล้ว rollback (รันซ้ำไม่เกิดแถวซ้ำ · `down` ถอนได้) |
| บั๊กเดิมที่แก้ (กระทบใบพิมพ์ทุกใบ) | (1) `BandedRenderService` ใช้ `replace()` แบบ string — ค่าที่มี `$&` / `$\'` ทำให้เอกสารเพี้ยน (2) `<!--<script` ในค่าทำให้ script ข้อมูลไม่ปิด (3) ค่าที่มี `{{...}}` ใน `data-repeat` ถูกแทนซ้ำรอบสอง |
| กับดัก | (1) ตาราง HTML ก้อนเดียวราว 3,000 แถว Gotenberg ตอบ `400 page is too large` — ต้องตารางแยกต่อหน้า (2) paginator วัดความสูงที่ความกว้าง viewport ไม่ใช่กระดาษ → ต้องล็อก `body { width }` ให้เท่าพื้นที่พิมพ์ ไม่งั้นแถวสุดท้ายถูกตัด (3) route ที่รับ body เกิน 1 MB ต้องประกาศ `routeBodyLimits` ใน `main.ts` (4) `pnpm run permissions:sync` **ไม่มี `--dry-run`** — ใส่แล้วก็เขียนจริง |
| ค้าง (ยังไม่ตรวจ/ไม่แก้) | แม่แบบ A4 เดิมไม่ได้ล็อกความกว้าง `body` เช่นกัน (ตามกับดัก 2 อาจตัดแถวเมื่อหน้าเต็ม — ยังไม่ได้ลองกับใบจริง) · FE-37 ต่อปุ่ม PDF |

### 2026-11-30 · อัปโหลดโลโก้ร้าน + พิมพ์บนหัวใบ (BE-32, `feat/be-32-company-logo-upload` จาก main `b7eba4c5`) · โค้ด + เอกสารเสร็จ · merge + deploy แล้ว (erp-api PR #74) · อัปโหลดแม่แบบ + พิมพ์จริงแล้ว 2026-11-30

| เรื่อง | รายละเอียด |
|---|---|
| ของใหม่ | `company-profiles/logo` 4 route + param `company_logo_src` — สัญญาที่ api-workflow-guide `#company-logo` |
| ไม่มี | migration · สิทธิ์ใหม่ |
| หลัง deploy | ✅ 2026-11-30 อัปโหลดแม่แบบ 18 ไฟล์บน env ที่ deploy (`html_hash` ตรง git) · ตั้งโลโก้ · พิมพ์ใบย่อ slip / ใบเต็มรูป A4 / ใบสั่งซื้อ เห็นโลโก้ |
| ข้อสังเกต | ไฟล์โลโก้ที่มีขอบว่างกว้างจะพิมพ์ออกมาเล็ก และพื้นหลังที่ไม่ขาวสนิทเห็นเป็นกรอบจางบน slip → ครอปและทำพื้นขาวก่อนอัปโหลด |
| กับดัก | ข้อมูลบริษัทถูก cache ใน Redis ที่ report-bc — เจ้าของข้อมูลล้างเองด้วย `buildMicroserviceCacheKey` |
| กับดัก | header ที่มีรูปต้อง decode รูปก่อน paginator วัดความสูง (`paginator.inline.js`) |
| ต่อ | FE-41 (ต้องเพิ่ม prefix `finance/company-logos/` ใน allowlist ของ presigned-upload) · BE-48 จัดตำแหน่งหัวบิล 3 ใบต่อ |

### 2026-11-29 · รายงานสินค้า + ประวัติขาย/รับเข้ารายสินค้า (BE-33, `feat/be-33-product-report` จาก main `54d86616`) ✅ **`pnpm verify` ครบ 6 ขั้นบน local ทั้ง inventory-bc · sales-bc · iam · `npx tsc -p tsconfig.json --noEmit` = 0 · merge + deploy production ครบ 2 รอบแล้ว (erp-api PR #71 `ae966b3` · #72 `67e35c0` · plan-erp PR #47)**

| เรื่อง | รายละเอียด |
|---|---|
| ของใหม่ | `GET /inventory-bc/v1/product-reports` · `GET /inventory-bc/v1/goods-receipts/lines` · `GET /sales-bc/v1/sales-reports/product-lines` · `stock-ledger-entries?type=` — สัญญาเต็มที่ api-workflow-guide `#e1-product-report` · กติกาที่ srs-p3 `#p3-product-report` |
| ผู้ใช้ตัดสิน | ส่งต้นทุนทั้งเฉลี่ยและรับเข้าล่าสุด (FE แสดงเฉลี่ย) · ให้เลือกรายการราคาเอง (ระบบไม่มีรายการค่าเริ่มต้น) · แท็บภาษีตาม BE-20 · ประวัติรับเข้าทำทั้ง ledger และรายบรรทัด GRN · `product-lines` ค่าเริ่มต้น `channel=all` |
| สิทธิ์ | ใหม่ `product_report:view` + `page:view_product_report` · grant migration `GrantProductReportPermissionsToSalesReportHolders` ให้ผู้ถือ `sales_report:view` ได้ `product_report:view` `stock_balance:view` `stock_ledger:view` `price_list:view` + หน้า · **ไม่แจก** `goods_receipt:view` |
| deploy | รอบ 1 (#71): `permissions:sync` สร้าง 2 สิทธิ์ใหม่ + migration `BackfillStockEntryReceiptNumbers` · รอบ 2 (#72): migration `GrantProductReportPermissionsToSalesReportHolders` · health check ผ่านทั้งสองรอบ · รอบ 1 ครั้งแรกล้มเพราะ app server resolve `github.com` ไม่ได้ชั่วคราว (ก่อนแตะของที่รันอยู่) รัน job ซ้ำผ่าน |
| target ของ statement | ไม่มีผลกับสิทธิ์ — `PermissionResolverService` ยังไม่ enforce `statement_targets` (คำเตือนเดิมให้ตรวจ target ก่อน deploy ผิด) |
| ยังไม่ได้ยืนยัน | จำนวนแถวที่ grant บน production และการเข้าหน้าด้วยผู้ใช้ที่ไม่ใช่ super admin (ต้อง login ใหม่ก่อน) |
| กับดัก | `permissions:sync` บน DB local ที่ใช้ร่วมกับ worktree อื่น จะ soft-delete สิทธิ์ที่มีแค่ใน branch อื่น (โดน `report_export:pdf` ของ BE-34 — คืนค่าแล้ว) |
| ค้าง/ข้อจำกัด | `returned_stock_qty` คือยอดคืนทั้งหมดถึงปัจจุบัน ไม่ตัดตามช่วงวัน · ยอดขายของ `product-lines` ทำ roll-up ในหน่วยความจำแบบเดียวกับรายงานขาย · ยังไม่เพิ่ม index (local 5 ms) — `stock_movements` ยังไม่มี index บน `type` |

### 2026-11-29 · ตาราง routing ของ outbox ชี้ report-bc ที่ไม่มี handler → nack ทิ้งทุกบิล (BE-49, `fix/be-49-report-bc-event-routing` จาก main `ad5e0e58`) ✅ **`pnpm verify` ครบ 6 ขั้นบน local ทั้ง inventory-bc · finance-bc · sales-bc · report-bc · `npx tsc -p tsconfig.json --noEmit` = 0 · commit + push แล้ว เปิด PR แล้ว · ยังไม่ merge/deploy**

| เรื่อง | รายละเอียด |
|---|---|
| อาการ | log ของ report-bc ขึ้น `An unsupported event was received … Pattern: stock.deducted` (และ `stock.deduction_reversed`, `sales_return.received/reversed`) ซ้ำทุกบิล POS / ใบส่งของ / รับคืน |
| สาเหตุ | `DOMAIN_EVENT_ROUTING` ใส่ report-bc เป็นปลายทาง 9 คู่ แต่ report-bc มี `@EventPattern` แบบ **string** แค่ `profit.calculated` (×2) กับ `invoice.issued` · ข้อความที่ไม่มี handler ถูก RMQ nack ทิ้ง ส่วนแถว outbox ถูกมาร์กว่าส่งสำเร็จ → ดู outbox แล้วเข้าใจผิดว่ามีผู้ประมวลผล · ถ้าเปิด DLX policy `erp.dlq` จะเต็มไปด้วย event ปกติ · comment เดิมอ้างว่า "report-bc undoes the read model" ซึ่งไม่เคยมีโค้ดทำ |
| ผู้ใช้ตัดสิน | ทาง ก. (2026-11-29): ตัด routing ให้ตรงผู้รับจริง · **ไม่ทำ consumer** (หน้าจอไม่ได้อ่าน `sales-summaries` / `profit-by-lots` ของ report-bc · รายงานขายอ่านจาก sales-bc ซึ่งหักคืน/void แล้ว · แผนรายงานสินค้า BE-33/FE-36 ก็ query สดจาก inventory-bc + sales-bc ไม่ใช้ read model ของ report-bc) |
| ตัดอะไร | 9 คู่ → `[]`: `lot.created` · `goods_receipt.submitted` · `stock.adjusted` · `item.updated` · `expiry.approaching` · ตัดเฉพาะ Report ออก (Finance คงเดิม): `stock.deducted` · `stock.deduction_reversed` · `sales_return.received` · `sales_return.reversed` · **finance-bc ตรงครบ 5/5** ไม่ต้องแก้ · ไม่มี event ที่มีสองปลายทางอีกแล้ว |
| `expiry.approaching` | relay ส่ง string (`client.emit(row.event_name, …)`) แต่ handler ผูก `{ cmd: 'expiry.approaching' }` ซึ่ง Nest ถือเป็นคนละ route key · ในทางปฏิบัติไม่เคยผ่าน outbox เลย (ไม่มีใคร `stage()` มัน) inventory-bc ยิงตรงด้วย `emitWithContext()` ซึ่ง pattern ตรง handler อยู่แล้ว → read model `expiry_alerts` / `low_stocks` ไม่กระทบ |
| ผลข้างเคียงที่ต้องรู้ | `stage()` ข้าม event ที่ไม่มีปลายทาง → 6 event ข้างบนเป็น `[]` จึง**ไม่มีแถวใน `outbox_events` เลย** (ไม่ใช่มีแต่ส่งไม่ได้) ถามว่า "`lot.created` หายไปไหนใน outbox" = ตั้งใจ · docblock ของตารางที่เคยเขียนว่า "ยังแสดงใน outbox" ผิด แก้แล้ว |
| โค้ด | `libs/common/src/constants/domain-event-routing.constant.ts` (ตาราง + comment) · spec ใหม่ `domain-event-routing.constant.spec.ts` · `apps/inventory-bc/test/unit/outbox/outbox.service.spec.ts` (เทสต์ fan-out เดิมอาศัยว่า `stock.deducted` มีสองปลายทาง → ใช้ `jest.replaceProperty` ใส่รายการสองปลายทางเฉพาะในเทสต์ + เพิ่มเทสต์ "event ที่ไม่มีปลายทางไม่ stage") |
| เทสต์กันถอยหลัง | อ่านซอร์ส `apps/*/src/**/*.ts` ไม่ import controller (libs ห้ามพึ่ง apps) · ล้มถ้า (ก) ปลายทางไม่มี string `@EventPattern` ของ event นั้น หรือ (ข) มี handler ที่ไม่มี routing ชี้มา · ตัด comment ก่อนสแกน · `@EventPattern({ cmd })` ไม่นับ (relay ส่ง string) · decorator ที่จัดประเภทไม่ได้ = throw ไม่ข้ามเงียบ · ยืนยันแล้วว่า**แดง 9 คู่ตรงตามที่คาด** ก่อนแก้ตาราง แล้วเขียว 7/7 หลังแก้ · รันด้วย `npx jest --config libs/common/jest.config.js` — **`pnpm verify <bc>` ไม่รันสเปคของ libs** |
| หลักฐาน (local) | `logs/verify/report-bc.run.log` หลังรอบ finance-bc / sales-bc / report-bc = `An unsupported event` **0** · `unknown delivery tag` **0** · `Channel closed` **0** (รอบ sales-bc มี `profit.calculated` 13 · `invoice.issued` 53 ครั้ง → มี traffic จริง ไม่ใช่สะอาดเพราะเงียบ) · รอบ inventory-bc มี 1 บรรทัด `stock.deduction_reversed` ที่วินาทีเดียวกับ report-bc บูต — **ตีความ**ว่าเป็นข้อความเก่าที่ค้างในคิวตอน report-bc ไม่ได้รัน (ไม่ได้เห็นต้นทางตรง ๆ · หลักฐานที่รองรับ: โผล่เฉพาะวินาทีบูต · แถว outbox ใหม่ไม่มีที่ชี้ `REPORT_SERVICE` · รอบถัดไปเป็น 0 ทั้งที่ชุด verify นี้สร้าง `stock.deduction_reversed` ใหม่ 81 แถว ซึ่งไปที่ finance-bc) · แถว outbox ใหม่ของ inventory-bc หลังแก้ไป `FINANCE_SERVICE` อย่างเดียว (`stock.deducted` 81 · `stock.deduction_reversed` 81 · `sales_return.*` 14/14 · `stock.backorder_costed` 6) ไม่มีที่ชี้ `REPORT_SERVICE` · คิว `erp_report_queue` / `erp.dlq` ว่าง |
| หลัง deploy | ไม่มี migration · ไม่มี `@RequirePermission` ใหม่ · deploy inventory-bc (ตัวที่ stage) พอ · **relay อ่านปลายทางจากคอลัมน์ `destination` ของแถว ไม่ได้อ่านตาราง routing** → แถวเก่าที่ยัง `published_at IS NULL` และ `destination = 'REPORT_SERVICE'` จะยังถูกส่งแล้วโดน nack อีกครั้งเดียวจนหมด (ไม่ทำให้อะไรพัง) · ตรวจด้วย `select event_name, count(*) from outbox_events where destination='REPORT_SERVICE' and published_at is null group by 1` · ถ้าเปิด DLX policy ให้ดู `erp.dlq` แล้วล้างข้อความ event ปกติ — **ถามผู้ใช้ก่อนลบ / ก่อนแตะ broker บน env ที่ deploy** |
| ค้างต่อ (ไม่ทำรอบนี้) | **read model ของ report-bc ไม่หักการคืน/void** ยังค้าง · ถ้าจะใช้ต้องเพิ่ม consumer ของ `stock.deduction_reversed` / `sales_return.received` / `sales_return.reversed` (idempotent ต่อ event · รับลำดับสลับได้ ดู BE-25/BE-28) **พร้อม**เพิ่ม `AppMicroservice.Report.name` กลับใน routing ในการเปลี่ยนเดียวกัน (สเปคจะล้มถ้าลืมอย่างใดอย่างหนึ่ง) · ที่ดูเหมือนควรมี consumer แต่ไม่มี: `lot.created` / `stock.adjusted` (srs-p3 เคยระบุ "inventory summary" ที่ไม่เคยมี) · `goods_receipt.submitted` (supplier-bc reconcile PO ผ่าน RPC `applyGoodsReceipt` อยู่แล้ว ไม่ได้ฟัง event) · `item.updated` (ชื่อสินค้าที่ copy ใน `low_stocks` / `expiry_alerts` ถูก upsert ทับทุกคืนเฉพาะแถวที่สแกนยังรายงาน แถวที่หลุดเกณฑ์แล้วคงชื่อเก่า — ยอมรับได้) |
| เอกสารที่แก้ | `srs-p3.html` §04 (ตาราง + กล่อง RULE `#p3-routing-handler` + กล่องค้าง + บรรทัด 633/880/903/915) · `srs-p6.html` (LISTENS เหลือ 4 · ตาราง read model · กล่อง `#p6-listens-be49` · เอา `so.confirmed` / `delivery.confirmed` / `payment.received` ที่ไม่เคยมี handler ออกด้วย) · `erp-architecture.html` (แถว `item.updated` / `stock.adjusted`) |

### 2026-11-29 · POS ประเภทใบที่ 3 "ใบเสร็จรับเงิน (ไม่ใช่ใบกำกับภาษี)" เลขชุด `RCPT-` (BE-36, `feat/be-36-pos-plain-receipt` จาก main `cd3721b`) ✅ **`pnpm verify` ครบ 6 ขั้นบน local ทั้ง sales-bc · finance-bc · report-bc (smoke ใหม่ 3 ไฟล์ผ่าน) · `npx tsc -p tsconfig.json --noEmit` = 0 · `seed --dry-run` 15/15 · push แล้ว erp-api PR #80 · plan-erp PR #54 · ยังไม่ merge/deploy**

| เรื่อง | รายละเอียด |
|---|---|
| ทำอะไร | `PosSaleDocumentType.RECEIPT` (ชื่อตรง finance-bc ข้าม RPC ไม่ต้อง map) · VAT = 0 เสมอ · เลขรันจาก counter `(year, document_type)` เดิม → แยกชุดกับ ABB-/INV- เอง · ลูกค้าไม่บังคับ · กติกาเต็ม `srs-p4.html#p4-pos-plain-receipt` + `srs-p5.html#p5-pos-plain-receipt` |
| ผู้ใช้ตัดสิน (2026-11-29) | ① ส่วนหัวใบ (โลโก้ · ชื่อร้าน · ที่อยู่+เลขผู้เสียภาษี · ลูกค้า) **ให้ผู้ใช้ตั้งเอง** ใน sales-settings 4 สวิตช์ `should_show_*_on_plain_receipt` ค่าเริ่มต้นปิดทั้งหมด ② รับคืนใช้ใบคืนเงิน `RFD-` อ้างใบ RCPT ตรง (ไม่สร้างเอกสารลดยอดชนิดใหม่) ③ `is_vat_included: true` บน RECEIPT = 400 `POS_PLAIN_RECEIPT_VAT_INCLUDED` (ไม่แก้ค่าเงียบ ๆ) + แจ้ง FE ให้ครบว่ารวม/ไม่รวมภาษีเปลี่ยนอะไร ④ แก้บิล RECEIPT ที่ปิดแล้ว (BE-18a) ได้ภายใต้สวิตช์เดิม ⑤ บิลพัก RECEIPT ที่ปิดตอนสวิตช์ปิด = 422 |
| sales-bc | สวิตช์ `pos_allow_plain_receipt` (ค่าเริ่มต้นเปิด) ตรวจตอนสร้าง · เปลี่ยนชนิดใบของบิลพัก · ปิดบิลพัก → 422 `POS_PLAIN_RECEIPT_DISABLED` · แปลงเป็นใบเต็มรูป → 409 `POS_SALE_NOT_ABB_TAX_INVOICE` ที่ sales-bc ก่อนยิง RPC · ขายเชื่อ → 400 `CREDIT_SALE_REQUIRES_FULL_TAX_INVOICE` (มีอยู่แล้ว เพิ่มเทสต์) · ยอดชั่วคราวของบิลพัก RECEIPT ถือเป็นยอดจริง (`pos-provisional-total.util.ts`) · `/sales-reports/summary` เพิ่ม `by_document_type[]` · รับคืนบิล RECEIPT: `credit_note_id` = null พิมพ์ใบรับคืนด้วยแม่แบบใหม่ |
| finance-bc | `receipts.is_counter_sale` (RecordSale ตั้ง) · `isAllocatableReceipt()` แทนชุดค่าคงที่ใน payment-entries · receipts ×3 · credit-applications (ใบวางบิลคงเดิม) · GL RECEIPT หน้าร้าน = Dr ลูกหนี้ / Cr รายได้ ไม่มี VAT · `CustomerRefundsService.refundPlainReceiptReturn()` ออก RFD- ลง Dr รายได้ / Cr เงินสด idempotent ด้วย `customer_refunds.pos_return_id` (unique partial) · print params `*_display_class` ตามสวิตช์ที่ sales-bc ส่งมากับ `FindPaymentsByReceipt` |
| report-bc | `receipt-slip.html` / `receipt-non-tax.html` ซ่อนแถว VAT ทุกแถวบน RECEIPT + ส่วนหัวตามสวิตช์ · แม่แบบใหม่ `pos-return-receipt.html` (A4) / `pos-return-receipt-slip.html` (document type `pos_return_receipt` / `pos_return_receipt_slip`) |
| migration | `erp_sales` `1795944462007-AddPosPlainReceipt` (5 คอลัมน์ sales_settings + ขยาย enum `pos_sales.document_type` / `pos_returns.sale_document_type` แบบ rename-create-drop type) · `erp_finance` `1795944477126-AddCounterSalePlainReceipt` (`receipts.is_counter_sale` · `customer_refunds.pos_return_id` + unique index) · ตัด drift เดิมของ local (`customers_branch_type`, enum ของ `pos_sale_revisions`) ออกจากไฟล์ที่ generate แล้ว |
| แก้นอกขอบเขต (ผู้ใช้สั่ง) | `RmqAckInterceptor` ack ซ้ำเมื่อ event เดียวมีสอง handler → report-bc ปิด channel แล้ว smoke พิมพ์ของ sales-bc ล้มแทบทุกรอบ · แก้ให้ ack ครั้งเดียวต่อข้อความ + spec `libs/common/src/utils/rmq-ack-interceptor.util.spec.ts` · commit `fix(common)` แยก · กับดักข้อ 33 |
| ตรวจ | unit ใหม่ใน `pos-sales` · `pos-returns` · `sales-report` · `receipts` · `receipt-gl-posting` · `customer-refunds` · `pos-sale-operations-return` · `allocatable-receipt.util` · smoke ใหม่ `sales-bc/pos-plain-receipt` (ขายสลับ 3 ชนิดเลขแยก · VAT 0 · ขายเชื่อ/แปลงถูกปฏิเสธ · คืนของ · void · ปิดสวิตช์ 422 แล้วเปิดคืนใน `finally`) · `finance-bc/pos-plain-receipt-ledger` (GL · allocation · journal คืนเงิน) · `report-bc/pos-plain-receipt-print` · render ใบ RECEIPT ผ่าน Gotenberg local ด้วย params จริงจาก `document_prints` (session ก่อนหน้า ก่อนติด limit) |
| หลัง deploy | migrate `erp_sales` + `erp_finance` (enum ของ `pos_sales` ถูก recreate = ล็อกตารางชั่วครู่ ทำนอกเวลาขาย) · **อัปโหลดแม่แบบ** receipt slip/A4 ที่แก้ และลงทะเบียน document type ใหม่ 2 ตัว + แม่แบบ ต่อ env (BE-27) ไม่งั้นพิมพ์ใบรับคืนบิล RECEIPT ไม่ได้ · ไม่มี `@RequirePermission` ใหม่ → ไม่ต้อง `permissions:sync` · deploy sales-bc + finance-bc พร้อมกัน (finance เก่าไม่รู้จัก RECEIPT จาก POS) |
| ผลบน env | ✅ 2026-11-30 อัปโหลด `receipt-slip.html` / `receipt-non-tax.html` และลงทะเบียน `pos_return_receipt` / `pos_return_receipt_slip` แล้ว · พิมพ์ใบเสร็จและใบรับคืนจริงผ่าน (slip + A4) · ยังไม่ได้ลองเปิดสวิตช์ `should_show_*_on_plain_receipt` · A4 ใบเสร็จธรรมดายังมีหัวคอลัมน์ ภาษี/VAT ค่าว่าง |
| ไม่ทำ | แปลง RECEIPT → ใบเต็มรูป (งานรอ BE-90 ถ้าผู้ใช้ต้องการ) · ขายเชื่อด้วย RECEIPT |

### 2026-11-29 · รับคืนบิลที่ขายติดลบได้โดยไม่ติดเงื่อนไขสต็อก (BE-43, `fix/be-43-return-oversold-line` จาก main `cd3721b`) ✅ **`pnpm verify` ครบ 6 ขั้นบน local ทั้ง inventory-bc (smoke 24/24) · finance-bc · sales-bc · `tsc -p tsconfig.json` 0 · ยังไม่ commit**

| เรื่อง | รายละเอียด |
|---|---|
| อาการ | รับคืน 1 จากบิลแกลบดำ 10 กระสอบ (POS-2026-00225 / ABB-2026-00147 บน env ที่ deploy) ล้ม `only 0 remain un-returned` · PRT-2026-00021/22 `FAILED` |
| พิสูจน์ | อ่านจาก env ที่ deploy ผ่าน API (GET อย่างเดียว ไม่ได้สร้างเอกสาร): บรรทัดมี movement เดียว `ISSUE −10` ลงล็อต `BACKORDER` (`available_qty −10`) และล็อตนั้นไม่มี `BACKORDER_SETTLE` เลย = ยังไม่หักล้างแม้แต่หน่วยเดียว · ข้อมูลบน local ไม่มีเคสนี้ (เลขเอกสารชนกันแต่คนละใบ) · **ข้อสังเกต:** คลังที่ขายไม่มีล็อตจริงของสินค้านี้ ยอดยกมา 112 อยู่อีกคลัง — ทั้ง 10 จึงลงหนี้ ควรให้หน้างานตรวจการตั้งคลัง |
| สาเหตุ | `resolveRemainingByLot` (BE-15) นับส่วนที่ลงล็อตค้างตัดเป็นของคืนได้เฉพาะที่มี `backorder_settlements` — ส่วนที่ยังค้างถูกข้าม ("ของไม่เคยอยู่บนชั้น") |
| มติผู้ใช้ 2026-11-29 | (1) คืนได้เสมอ **ดูจากบรรทัด ไม่ดูสวิตช์** — ปิด `allow_negative_stock` ทีหลังก็คืนได้ · ยกเลิกใบรับคืนก็ตั้งหนี้กลับโดยไม่ดูสวิตช์ (2) คืนแบบผสม **หักหนี้ที่ยังค้างก่อนทั้งบรรทัด** แล้วจึงย้อนตามลำดับที่ตัด |
| แก้ inventory-bc | คอลัมน์ใหม่ `backorder_issues.returned_qty` + CHECK เปลี่ยนชื่อเป็น `chk_backorder_issues_settled_returned_qty_range` (`settled + returned ≤ qty`) — migration `1795939919663-BackorderIssueReturnedQty` (generate) · `openBackorderQty()` (`utils/backorder-open-qty.util.ts`) เป็นที่เดียวที่ลบ `qty − settled − returned` — ใช้ใน `findOpenLocked` · `settleBackorder` · `remaining_qty` ของ `stock.backorder_costed` · `reverseBackorderIssue` · `StockPostingService.postBackorderSalesReturn` / `reverseBackorderSalesReturn` (movement `SALES_RETURN` ต้นทุน 0 บนล็อตค้างตัด) · `SalesReturnReceiptsService` คืนหนี้ก่อน แล้วล็อตจริง · allocation ของ event มี `is_cost_pending` |
| แก้ finance-bc | `handleSalesReturnReversed` สร้าง placeholder กลับเป็น `is_cost_pending` (เดิม default false = ขายต้นทุน 0 → กำไรล้วน และ `backorder_costed` ครั้งหน้าหา placeholder ไม่เจอ) · `handleBackorderCosted` price P&L **หักรายได้ส่วนที่คืนแล้ว** (เดิมรายได้เต็มบรรทัด — บั๊กเดิมของ BE-15 ที่โผล่ได้ตั้งแต่คืนส่วนที่หักล้างแล้วก่อนบรรทัดได้ต้นทุนครบ) · บรรทัดที่มีแถว SALE แล้ว (ยกเลิกใบรับคืนหลังได้ต้นทุน) price **เฉพาะล็อตใหม่** รายได้ = ที่ยังเหลือ − ที่ลงไปแล้ว (ไม่งั้นชน `uq_profit_loss_records_cogs_entry` แล้ว event หาย) — เมธอดเดียว `priceFullyCostedLine` ใช้ทั้งใน `handleBackorderCosted` และ `priceSaleLine` (ตาข่าย reconcile) · เดิม `priceSaleLine` เจอบรรทัดที่ price ไว้บางล็อตจะ log `PROFIT_LOSS_PARTIALLY_PRICED` แล้วข้ามทุกรอบ — สภาพนี้เกิดได้จริงตั้งแต่ BE-43 (sales-bc ไม่ตอบตอนล็อตใหม่ได้ต้นทุน) · `handleSalesReturnReceived` ใช้ได้เดิม (หด placeholder ต้นทุน 0) |
| error code | `SALES_RETURN_EXCEEDS_ISSUED` (409 meta `dn_item_id, product_id, issue_source_doc_type, requested_qty, returnable_qty`) · `SALES_RETURN_SALE_REVERSED` (409 meta `dn_item_id`) — enum TS ใน `SalesErrorCode` ไม่มี migration · ประโยคอังกฤษเดิม `… remain un-returned in the lots …` คงไว้ทุกตัวอักษร เพราะ `pos_returns.failure_reason` เก็บแค่ข้อความ |
| ตรวจ | unit ใหม่ inventory 16 (แดงก่อนแก้ 15 + DELIVERY 1) · finance 5 (แดง 4) · smoke ใหม่ 3: `pos-return-oversold-line` (inventory · คืน 1 จาก 10 ที่ค้างตอนปิดสวิตช์ → รับเข้า 12 หักล้างแค่ 9 → ยกเลิกใบคืน หนี้ −1 กลับ → รับเข้า 1 ชำระ · ผสม: ขาย 8 ชั้นมี 3 → รับเข้า 2 → คืน 5 = หนี้ 3 + ล็อตชั้น 2) · `pos-return-oversold-cost` (finance · placeholder 10 → 9 → ต้นทุน 9×40 P&L 900 → ยกเลิก → pending 1 → ต้นทุน 1×60 P&L +100 แถวเดียว) · `sales-return-oversold-delivery` (sales-bc · ใบส่งของขายเกิน 4 → ปิดสวิตช์ → ใบรับคืน 1 submit ได้ หนี้ −3 → ยกเลิก −4) · ทุก smoke ใช้สินค้า throwaway (`_oversold-return-fixture.mjs`) เพราะล็อตค้างตัดผูกสินค้า×คลัง ใบรับเข้าของ suite อื่นจะมาชดเชยหนี้ของเราได้ · บิลที่ไม่ได้ขายติดลบ: `pos-return-lots` เดิมผ่าน |
| กับดัก | (1) TypeORM `migration:generate` **ไม่เห็นการเปลี่ยน expression ของ CHECK ที่ชื่อเดิม** (เทียบด้วยชื่อ) → ต้องตั้งชื่อใหม่จึงได้ DROP/ADD (2) ไฟล์ migration ที่ generate ไม่ผ่าน lint (`public`, quote คู่) → `eslint --fix` เฉพาะไฟล์ (3) fixture ของ `BackorderIssue` ใน spec ที่ไม่มี `returned_qty` ได้ `NaN` จาก `openBackorderQty` — ใส่คอลัมน์ให้ครบ (4) `pnpm run seed -- --dry-run` ใช้กับ pnpm ไม่ได้ (`Unknown argument: --`) → `pnpm run seed --dry-run` (5) **ลำดับล็อก (ยังไม่แก้ เสนอเป็นงานต่อ):** การคืนล็อก ล็อตค้างตัด → แถวคิว → ล็อตจริง ส่วน `postIssue` (ขาย) และ `reverseDelivery` (void) ล็อกล็อตจริงก่อนล็อตค้างตัด — คืนแบบผสมที่คืนเข้าล็อตจริงที่ยังมีของ พร้อมกับการขายเกิน/void สินค้า×คลังเดียวกัน **deadlock ได้** · ผลคือ Postgres ยกเลิกฝั่งหนึ่ง rollback สะอาด: ใบคืน POS ได้ 503 `POS_RETURN_INCOMPLETE` ส่งซ้ำด้วย Idempotency-Key เดิมได้ · ทางแก้ที่ถูกคือล็อกล็อตจริงที่จะคืนก่อนล็อตค้างตัด (อ่าน settlement แบบไม่ล็อกก่อน) |
| ไม่ทำ / ข้อสังเกต | คืนแบบผสมที่ทำให้ placeholder หมดเพราะการคืนเอง: P&L ถูกเขียนโดยตาข่าย `reconcileProfitLoss` (ทุก 5 นาที) ไม่ใช่ทันที · ยกเลิกใบส่งของตอนมีใบรับคืนค้างถูก guard ไว้แล้ว (`delivery-note-cancel-guard`) · `DOMAIN_EVENT_ROUTING` ส่ง `sales_return.*` ไป report-bc แต่ report-bc ไม่มี handler (ของเดิม ไม่อยู่ในใบนี้) · `failure_reason` ไม่มีคอลัมน์ code — ใบที่ `FAILED` แล้ว GET กลับมาได้แค่ข้อความ |
| หลัง deploy | `migration:run:inventory` ก่อน start inventory-bc (คอลัมน์ใหม่ default 0 แถวเดิมผ่าน CHECK) · deploy inventory-bc + finance-bc พร้อมกัน (ลำดับไม่บังคับ: finance เดิมรับ allocation ล็อตค้างตัดได้อยู่แล้ว ส่วน `is_cost_pending` ตอนยกเลิกต้องใช้ finance ใหม่) · ไม่มีสิทธิ์ใหม่ · บิลจริง PRT-2026-00021/22 ยัง `FAILED` — ให้หน้าร้านคืนใหม่หลัง deploy |

### 2026-11-29 · สต็อก ledger ส่งเลขใบเสร็จของบิล POS (BE-45, `fix/be-45-ledger-pos-receipt-number`) ✅ **`pnpm verify inventory-bc` + `pnpm verify sales-bc` ครบ 6 ขั้นบน local · เปิด PR แล้ว ยังไม่ merge/deploy**

| เรื่อง | รายละเอียด |
|---|---|
| ปัญหา | `GET /stock-ledger-entries` ส่ง `source_doc_number` ของแถว `POS_SALE` เป็น `POS-…` เสมอ ไม่ใช่เลขบนสลิป (`ABB-…`/`INV-…`) |
| ทางเลือก | **อ่านสดจาก sales-bc** (เลือก) · คัดลอกลง `stock_movements` ใช้ไม่ได้: สต็อกถูกตัด**ก่อน** finance-bc ออกเลข (ตอนตัดเป็น null) และเลขเปลี่ยนตอนแปลงเป็นใบเต็มรูป (BE-06) ต้องซิงก์ทุกเส้นทาง + backfill ข้ามฐานข้อมูล · ให้ FE จับคู่เองก็ได้ แต่ FE-43 เลือกให้ BE ส่งมา |
| แก้ | RPC ใหม่ `PosSaleResources.FindReceiptNumbersByItemIds` (sales-bc) · ledger ถามครั้งเดียวต่อหน้าด้วย `source_doc_id` (= `pos_sale_items.id`) ของแถว `POS_SALE` **และ `DELIVERY_REVERSAL`** (รายการคืนสต็อกตอน void/แก้บิล id เดียวกับตอนตัดแต่ไม่มีเลขเอกสาร) · ฟิลด์ใหม่ `source_receipt_number` + `source_previous_receipt_number` (BE-44) · `source_doc_number` **ยังเป็น `POS-…`** เพราะหน้าพิมพ์ค้นบิลด้วย `pos_number` |
| กับดัก | แก้บิล (BE-18a) ตั้ง `is_deleted` + `deleted_at` ให้บรรทัดเดิม แต่ movement ของมันยังอยู่ใน ledger → query ฝั่ง sales-bc ต้อง `.withDeleted()` แล้วใส่ `sale.deleted_at IS NULL` เอง ไม่งั้นแถวเก่าไม่มีเลข |
| sales-bc ล่ม | ledger ไม่ล้มตาม: คืนครบ สองฟิลด์เป็น `null` + log warn (ledger คือรายงานตรวจสอบ เลขเป็นแค่ป้าย) |
| ตรวจ | smoke ใหม่ `stock-ledger-pos-receipt-number` (inventory-bc · ขายจริง → แปลงเป็นใบเต็มรูป → เลขใน ledger ตามไปเป็น `INV-…` + เลขเดิมเป็น previous) |
| ไม่ทำ | แถวรับคืน (`SALES_RETURN` — `source_doc_id` เป็น id บรรทัดใบรับคืน ไม่ใช่บรรทัดบิล) ยังไม่ได้เลขใบเสร็จ · ไม่มี search ฝั่ง server (ledger ไม่เคยมี · FE กรองแถวที่โหลดเอง) · ไม่มี schema / migration / สิทธิ์ใหม่ |
| หลัง deploy | deploy **sales-bc ก่อน inventory-bc** (ถ้ากลับกัน ledger ถาม pattern ที่ยังไม่มี → ได้ null ชั่วคราว ไม่พัง) · ไม่ต้อง `permissions:sync` · FE-43 แท็บ ledger ใช้ `source_receipt_number ?? source_doc_number` ได้ทันที |

### 2026-11-29 · ล้าง type error ค้างใน spec 34 → 0 + ด่านกันงอกใหม่ (BE-31, `chore/be-31-spec-typecheck` จาก main) ✅ **`pnpm verify` ครบ 6 ขั้นบน local ทั้ง finance-bc · sales-bc · inventory-bc · supplier-bc (smoke ผ่านทุก BC) · จำนวน unit เท่าเดิม 732 / 648 / 473 / 209 · ยังไม่ commit**

| เรื่อง | รายละเอียด |
|---|---|
| ผล | `npx tsc -p tsconfig.json --noEmit` จาก **34 → 0** (วัดจริงก่อนแก้ได้ 34 ตรงใบงาน) · แตะแต่ไฟล์ spec 11 ไฟล์ + `scripts/` + `.github/workflows/ci.yml` (comment) + `.claude/rules/testing.md` · **ไม่แตะ `src/`** |
| แก้อย่างไร | Print DTO 27 ตัว (receipt 17 · goods-receipt 3 · quotation 2 · delivery-note 1 · purchase-order 3 + POS 1) → factory `printDto(overrides)` / `createDto` ที่ระบุฟิลด์ `timezone`/`copies` เป็น `null` ชัดเจน · constructor arity 6 ตัว → เติม `{} as unknown as PrintDocumentProxyService` (idiom เดิมของ finance-bc) · `delivery-note-operations` → ตัด cast `as DeliveryNote` ที่อ้างชื่อไม่มีอยู่และซ้ำซ้อน (`jest.fn()` เป็น `Mock<any>`) · assertion ไม่เปลี่ยนสักตัว |
| ข้อตัดสินใจ | **ไม่แก้ DTO เป็น `?:`** ตามที่ใบงานเสนอ — `.claude/rules/api-contract.md` § Optional body fields ห้าม `?:` บน body DTO (`@IsOptional()` + `T \| null`) และ mock ใน spec ต้องเป็น object ครบ · เทสต์ "VAT-inclusive by default" ของ POS ที่พึ่งการ**ไม่ส่ง** `is_vat_included` → `createDto` ใส่ `true` แล้วเทสต์ 2 ตัวนั้น `delete` คีย์ออกอย่างตั้งใจ จึงยังทดสอบ default จริง |
| ด่าน | `pnpm check:branch` มี error ใหม่ `spec-typecheck` (รัน `tsc -p tsconfig.json --noEmit` เมื่อ branch แตะ `.ts` ใน `apps/`/`libs/`) · CI รัน `check:branch` ทุก push อยู่แล้ว จึงไม่ต้องเพิ่ม step · **ไม่ใส่ใน `pnpm verify`** (tsc ทั้ง repo 1–2 นาที จ่ายซ้ำทุก BC ทุกรอบ) · ทดสอบแล้วทั้งทางผ่านและทางล้ม (วาง spec ที่ type ผิดชั่วคราว → จับได้) |
| ช่องว่างที่พบ | `print()` ของ `CreditApplicationsService` · `CustomerRefundsService` · `SupplierCreditApplicationsService` · `SupplierRefundsService` **ไม่มี unit test เลย** — `PrintDocumentProxyService` ถูกใช้ใน `print()` ที่เดียว spec 4 ไฟล์นี้ไม่เคยเรียก จึงได้แค่ stub ให้ตรง arity ไม่ได้ครอบ dependency ใหม่ (smoke ก็ยังไม่มีแถวพิมพ์ของ 4 ประเภทนี้บน local ตามที่จด BE-17) |
| กับดัก | `eslint --fix` ลบ cast ที่ซ้ำซ้อนให้เอง ทำให้ import ที่เพิ่งเติมกลายเป็น unused → ตรวจ lint หลัง fix ทุกครั้ง · `scripts/*.mjs` ไม่ถูก eslint ครอบ (indent 4 ช่องของเดิม) อย่ารัน `eslint --fix` กับไฟล์เหล่านี้ |

### 2026-11-29 · รายงานจัดซื้อปนฐานรวม/ไม่รวม VAT (BE-46, `fix/be-46-purchase-report-vat-basis`) ✅ **`pnpm verify supplier-bc` ครบ 6 ขั้นบน local (smoke 13/13) · เปิด PR แล้ว ยังไม่ merge/deploy**

| เรื่อง | รายละเอียด |
|---|---|
| สาเหตุ | `purchase_orders.total` เป็นยอดตามราคาที่คีย์ (ใบ `is_vat_included` = รวม VAT แล้ว) แต่รายงานรวมคอลัมน์นี้ข้ามใบ · `received/returned/outstanding` และ `/products` คิดจาก `line_total` ปนฐานเหมือนกัน และไม่หักส่วนลดท้ายบิล |
| แก้ | ทุกยอดของ `/purchase-reports/*` เป็นฐานรวม VAT (`total_incl_vat` / `line_total_incl_vat`) · `total_discount` คงตามที่คีย์ · บรรทัดที่ยังไม่ backfill กระจายส่วนลดท้ายบิลใน SQL · ไม่มี schema / endpoint / สิทธิ์ใหม่ · ดู `srs-p6.html#p6-purchase-report` |
| กับดัก | อย่า `SUM(total)` ของใบสั่งซื้อข้ามใบ · smoke BE-18b ที่เทียบ `total_amount` กับยอดก่อน VAT ต้องแก้เป็นเทียบ `net_amount` |
| ตรวจ | smoke ใหม่ `purchase-report-vat-basis` (fail ก่อนแก้) · สูตรใหม่กับใบทั้งหมดในเครื่อง 335 ใบ: หัวใบและบรรทัดลงตัว 0 ใบผิด (รวมใบยังไม่ backfill ที่มีส่วนลดท้ายบิล 4 ใบ) |
| หลัง deploy | deploy supplier-bc อย่างเดียว ไม่มี migration / `permissions:sync` · FE ไม่ต้องแก้ |
| ยังไม่แก้ | description ของคอลัมน์และ Swagger ใบสั่งซื้อ `total_incl_vat` ยังเขียนว่า "total ยังเป็นยอดก่อน VAT" (แก้ comment คอลัมน์ต้องมี migration) |

### 2026-11-29 · ค้นบิล POS ด้วยเลขใบกำกับอย่างย่อเดิมหลังแปลงเป็นใบเต็มรูป (BE-44, `fix/be-44-search-replaced-receipt-number`) ✅ **`pnpm verify sales-bc` ครบ 6 ขั้นบน local (smoke 39/39) · เปิด PR แล้ว ยังไม่ merge/deploy**

| เรื่อง | รายละเอียด |
|---|---|
| ทำอะไร | `pos_sales.previous_receipt_number` (migration `erp_sales` `AddPosSalePreviousReceiptNumber`) เก็บตอนแปลง · `/customers/{id}/bills` ค้นและตอบฟิลด์นี้ · `/pos-sales` ตอบและกรองด้วย `?s=` ได้ · finance-bc ไม่แก้ |
| backfill | `POST /sales-bc/v1/pos-sale-previous-receipt-number-backfills` สิทธิ์ใหม่ `pos_sale:backfill_previous_receipt_number` (ผู้ใช้เลือก 2026-11-29) อ่านเลขผ่าน RPC `FindRecordedSale` ที่มีอยู่ · local เติม 171/171 ใบ · super admin ได้สิทธิ์จาก `permissions:sync` ไม่มี grant migration |
| หลัง deploy | 1) migration `erp_sales` → โค้ด sales-bc → `permissions:sync` 2) super admin เรียก backfill ซ้ำจน `remaining = 0` · ดู `skipped` ที่เป็น `NO_DOCUMENT_NUMBER` ด้วยคน |
| ที่เจอระหว่าง verify | smoke สองรอบแรกตกรอบละ 1 ชุด (คนละชุด) จาก report-bc `500 Channel closed` (`PRECONDITION_FAILED unknown delivery tag` — ack ซ้ำ ปัญหาเดิม ดูท้ายใบ BE-17) รอบที่สามผ่านหมด · ✅ แก้แล้ว 2026-11-29 ใน BE-36 (`fix(common)` RmqAckInterceptor ack ครั้งเดียวต่อข้อความ · กับดักข้อ 33) |

### 2026-11-29 · ใบพิมพ์สีดำ + font TH Sarabun New ฝังในระบบ (BE-39, `fix/be-39-print-black-text`) ✅ merge แล้ว (erp-api PR #62 · plan-erp PR #38)

- แม่แบบ 19 ไฟล์: ตัวอักษร/เส้น `#000` · slip ตัวหนาทั้งใบ · `font-family` ขึ้นต้น `TH Sarabun New` (ฝังโดย `GotenbergService` จาก `print/assets/fonts/` · `size-adjust: 135%` · ผู้ใช้เลือก 2026-11-29 แทน Sarabun ของ Google)
- ✅ `pnpm verify report-bc` ครบ 6 ขั้น (รวม smoke `print-fonts` ใหม่) · ดู PDF จาก Gotenberg ในเครื่องด้วยแม่แบบใหม่ + ข้อมูลสมมติ: slip 1 หน้า, ใบกำกับ A4 40 รายการ 4 หน้า ฝัง TH Sarabun New · แม่แบบไฟล์อื่นตรวจด้วย unit test เท่านั้น ยังไม่ได้ดูด้วยตา
- หลัง deploy: อัปโหลดแม่แบบใหม่ทั้งชุด (วิธีเดียวกับ BE-27) แล้วพิมพ์ทดสอบบนเครื่องพิมพ์ความร้อนจริง
- 2026-11-30: แม่แบบชุดที่มีหัวร้านและใบรับคืนอัปโหลดแล้ว (ในรอบ BE-32) · **ยังค้าง** `wht-certificate`, `vat-return`, `financial-statement` (4 แถว: `wht_certificate`, `vat_return`, `income_statement`, `balance_sheet`) · ยังไม่ได้พิมพ์บนเครื่องพิมพ์ความร้อนจริง
- FE-45 (หน้าจอ ปัจจุบันเป็น IBM Plex Sans Thai) ต้องใช้ TH Sarabun New ตัวเดียวกัน
- กับดัก: เครื่อง dev เป็น pnpm 11 แต่ CI เป็น pnpm 10 — เพิ่ม package ด้วย `npx pnpm@10 add --lockfile-only` ไม่อย่างนั้น lockfile ถูกเขียนใหม่เกือบทั้งไฟล์

### 2026-11-28 · เลขใบเพิ่มหนี้ชนใบส่งของ + สิทธิ์สะกดผิด (BE-35, `fix/be-35-document-number-series`)

- ใบเพิ่มหนี้ (finance-bc) เปลี่ยน prefix `DN` → `DBN` · ใบส่งของคง `DN` · ไม่แก้เลขเก่า counter เดินต่อ
- prefix ทุกเอกสารอยู่ที่ `libs/common/src/constants/document-number-prefixes.ts` · **เพิ่มเอกสารใหม่ต้องลงทะเบียนที่นี่** (spec คู่กันตรวจค่าซ้ำ และตรวจว่า `*-number.service.ts` ไม่เขียน prefix เอง)
- `component:btn_fiter_date` → `component:btn_filter_date` · migration `erp_iam` ย้าย grant ตามไป ไม่ขึ้นกับลำดับ sync/migration · FE-39 ใช้ชื่อใหม่
- `pnpm verify` ครบ 6 ขั้น finance-bc · iam · supplier-bc · inventory-bc · sales-bc บน local
- DB local ไม่มีใบ `DEBIT_NOTE` · **ยังไม่ได้ตรวจบน env ที่ deploy** (ผลไม่กระทบวิธีแก้)

### 2026-11-27 · ราคาอ้างอิง/ราคาตามกฎหยิบราคาของหน่วยอื่น — ทุกการถามราคาระบุหน่วย (BE-29, `fix/be-29-effective-price-uom` จาก main `2a1e47e`) ✅ **`pnpm verify` ครบ 6 ขั้น sales-bc (smoke 38/38) · supplier-bc (smoke 11/11) · inventory-bc (smoke 22/22 — รอบแรกล้มที่ supplier-bc ขึ้นไม่ทัน รันขั้น smoke ซ้ำผ่าน) · ยังไม่ commit**

| | |
|---|---|
| ปัญหา (ทำซ้ำด้วย smoke ก่อนแก้) | `ItemPricesService.findEffectivePrice` ไม่กรอง `uom_id` (`valid_from DESC LIMIT 1`) แต่ผู้เรียกถือเป็นราคาหน่วยฐาน · ข้อมูล: ชิ้น 50 · ลัง (×6) 240 ใหม่กว่า · กฎลด 10% → ใบเสนอราคา 1 ชิ้นได้ 216 (ควร 45) · 1 ลังได้ 1,296 · PO 1 ชิ้นราคา 50 ถูกปฏิเสธ ราคา 240 ผ่าน · รายการราคาที่มีแต่ราคาลังตั้งราคาชิ้นเป็น 240 |
| แก้ (ผู้ใช้เลือก 1ข + 2ข) | ลบ `GetEffectivePrice` + `findEffectivePrice` + `PricingRuleResources.ResolvePrice` + `resolvePrice()` (ไม่เหลือผู้เรียก) · RPC ใหม่ `PricingRuleResources.FindBestRule` คืนกฎ ไม่คืนราคา · RPC ใหม่ `ItemPriceResources.GetSupplierRatesByUom` (ราคาทุกหน่วยของผู้ขาย พร้อม `price_list_id`/`currency`) · `libs/common` `rateForUnit` (ย้ายจาก sales-bc) + `priceUnitByRule` ใช้ร่วม 3 ที่ (ใบเสนอราคา · กรอบ PO · `SellableItemsService`) · ใบเสนอราคา: `RATE` × factor · `DISCOUNT_PERCENT` ลดจากราคาของหน่วยบรรทัด (เดิม BE-03 ลดจากหน่วยฐาน × factor) · PO: เทียบราคาหน่วยที่สั่งก่อน ไม่มีจึงหน่วยฐาน × factor ตรวจสกุลเงินเฉพาะแถวที่ใช้ · แถวเสมอกันเรียง `created_at DESC` · `sellable-items/resolve` ถามขั้นต่ำ `min_qty` ของกฎด้วย `qty × factor` (หน่วยฐาน) ให้ตรงใบเสนอราคา (เดิมใช้จำนวนหน่วยที่ขาย — เจอระหว่างแก้) · กฎเต็ม srs-p4 `#be29-reference-price-unit` |
| ที่เปลี่ยนพฤติกรรมโดยตั้งใจ | ใบเสนอราคาที่ราคาอัตโนมัติมาจากรายการราคาไม่ตรวจสกุลเงินกับ RPC อีก (เดิมตรวจ `currency` ที่ `ResolvePrice` ส่งมา) — rates เป็นของรายการราคาที่ตรวจตอน resolve price context แล้ว เหมือนกรอบราคาที่พิมพ์เอง (ข้อตัดสินใจ BE-03 ข้อ 4) |
| test | unit: inventory-bc (rates by uom · supplier rates · `FindBestRule` handler) · sales-bc (proxy · DISCOUNT ลดจากราคาลังเอง / จากหน่วยฐาน × factor / ไม่มีราคาชิ้น = 400) · supplier-bc (กรอบลังจากราคาลังเอง · ราคาลังใหม่กว่าไม่ปนกรอบชิ้น · มีแต่ราคาลัง = ไม่ตรวจ · สกุลเงินเฉพาะแถวที่ใช้) · libs/common `price-reference.util.spec` · smoke ใหม่ `inventory-bc/item-price-reference-unit` (ชิ้น/ลัง ฝั่งขาย + ฝั่งซื้อ 7 กรณี — แดงทุกข้อกับโค้ดเดิม) |
| กับดัก | smoke inventory-bc รอบแรก `supplier-bc never became ready` — เครื่องช้าตอน build 5 BC ติดกัน service ขึ้นแล้วแต่เกินเวลารอ รันขั้น smoke ซ้ำ · `prettier --write apps/*/src` แตะแม่แบบ report-bc (html/md) ด้วย — อย่าใช้ glob กว้าง |
| หลัง deploy | deploy inventory-bc + sales-bc + supplier-bc พร้อมกัน (ฝั่งเก่าที่ถาม RPC ที่ถูกลบได้ null: PO ไม่มีกรอบ · ใบเสนอราคาไม่มีกฎ/ราคาอัตโนมัติ) · ไม่มี migration/สิทธิ์/แม่แบบ · เอกสารที่บันทึกไปแล้วด้วยราคาผิดหน่วยไม่ซ่อม (ยังไม่ได้ตรวจข้อมูลจริง) |
| ไม่ทำ (แยกใบ hand-off) | **BE-30** แก้ใบเสนอราคา DRAFT แล้วอัตราแลกเปลี่ยนของบรรทัดไม่ตรงหัวใบ (`resolveLineBuildContext` ทางลัดใช้อัตรา 1 · เปลี่ยนรายการราคาข้ามสกุลยกอัตราเดิมมา · ใบสกุลต่างประเทศเท่านั้น) · **BE-31** type error ค้างใน spec 34 ตัว (`tsc -p tsconfig.json` · ใบนี้ไม่ได้เพิ่ม · ✅ เสร็จ 2026-11-29 ดูหัวข้อ BE-31 ด้านบน) · **BE-90 ข้อ 11** รายการราคาที่ลบ/ปิดใช้ยังตั้งราคาใบ DRAFT ที่แก้โดยไม่ส่ง `price_list_id` (`findEffectiveRatesByUom` ไม่ join `price_lists`) — รอตัดสินเชิงผลิตภัณฑ์ |

### 2026-11-25 · คู่ตัด/คืนสต็อกมาสลับลำดับแล้ว COGS ค้าง — แก้ race ใน finance-bc (BE-28, `fix/be-28-cogs-reversal-race` จาก main) ✅ **`pnpm verify finance-bc` ครบ 6 ขั้นบน local (unit ใหม่ 11 · smoke 36/36 รวม `cogs-refused-sale-reversal`) · ยังไม่ commit**

| | |
|---|---|
| สาเหตุ (อ่านโค้ดแล้ว ยืนยันสมมติฐานในรายการ 2026-11-25 ด้านล่าง) | บิล POS ที่ finance-bc ปฏิเสธ 4xx หลังตัดสต็อกถูกคืนทันที → `stock.deducted` / `stock.deduction_reversed` ของบรรทัดเดียวกันห่าง < 1 วินาที · finance-bc หลาย worker (`prefetchCount` กันได้แค่ต่อ consumer) · `handleStockDeducted` เรียก `getSaleRevenue` ก่อนเปิด transaction จึงช้ากว่า → reversal ลบ 0 แถว จบ แล้ว deducted claim event ของตัวเองผ่าน (claim กันแค่ event_id เดียวกัน) ลง COGS + GL · **คู่ `sales_return.received` / `.reversed` มีรูเดียวกัน** (`PosReturnsService.compensateStock` ถอนการรับคืนทันทีเมื่อ finance ปฏิเสธ): reversed ก่อน = บวกต้นทุนคืนที่ไม่เคยหัก + แถว `RETURN` ที่ไม่มี `RETURN_CANCEL` · พร้อมกันจริง = lost update บนแถว `cogs_entries` เดียวกัน (ไม่มีล็อก) |
| แก้ | (1) ทุก handler ที่เขียน `cogs_entries` ของบรรทัด (deducted, deduction_reversed, return received/reversed, backorder_costed) เริ่ม transaction ด้วย `pg_advisory_xact_lock(COGS_SALE_LINE_LOCK_NAMESPACE, hashtext(sale_id))` ก่อน claim — ล็อกต่อบรรทัดขาย ไม่ใช่ต่อ issue เพราะเป็น key เดียวที่ทุก handler มี (backorder ไม่มี `delivery_issue_id`) และเป็น advisory เพราะตอน reversal มาก่อนยังไม่มีแถวให้ล็อก (2) เครื่องหมาย = แถว claim ของอีกครึ่งใน `processed_events` ค้นด้วย `aggregate_id` (= `delivery_issue_id` / `sales_return_receipt_id` ที่ inventory-bc ตั้งเป็น aggregate อยู่แล้ว) ผ่าน `FinanceProcessedEventsService.hasProcessed` · ไม่เพิ่มตาราง ไม่ต้อง backfill (ผู้ใช้เลือก 2026-11-25) · migration `erp_finance` `AddProcessedEventsAggregateIdIndex` (generate — ตัด 2 statement ของ drift บนเครื่องที่ไม่เกี่ยวออก) (3) deducted เจอ reversal แล้ว → ไม่เขียน ไม่ลง GL แต่ claim + log `COGS_DEDUCTION_ALREADY_REVERSED` · return received เจอ reversed → ข้าม · return reversed ที่ received ยังไม่มา → ไม่บวกคืน · event ที่ `aggregate_id` ≠ id ใน payload → log `COGS_EVENT_AGGREGATE_MISMATCH` · ไม่เปลี่ยน PM2 / ลำดับของ sales-bc · กฎเต็ม: srs-p5 `#p5-cogs-pair-order` |
| ยืนยัน issue id ใหม่ทุกการตัด | `uq_delivery_issues_source_doc_id` + `confirmDelivery` ข้าม line id ที่เคยตัด (แม้ถูกคืนแล้ว) · บิลพักที่ปิดการขายล้ม 4xx แล้วคืนสต็อกสำเร็จ → `releaseCompletionClaim({ shouldRekeyLines: true })` ให้ line id ใหม่ · คืนสต็อกล้ม (`has_pending_stock_cut`) → id เดิม แต่ตัดซ้ำเป็น no-op ไม่มี `stock.deducted` ที่สอง → `delivery_issue_id` ↔ `sale_id` 1:1 ข้อ (ง) ของใบเกิดไม่ได้ (ยังมี unit กันไว้) |
| test | unit ใหม่ `cogs-reversal-race.spec.ts` — fake แบบมี state ร่วม (claim ที่ `hasProcessed` อ่านได้, GL รวมยอดต่อบรรทัดได้, mutex จริงหลัง advisory lock ปล่อยตอนจบ transaction): (ก) deducted→reversed (ข) reversed→deducted ไม่มี entries/GL (ค) deducted ซ้ำด้วย event_id ใหม่หลังคืน (ง) issue อื่นไม่ถูกบล็อก + race แบบ dev (reversal ลงระหว่างรอ `getSaleRevenue`) + สอง worker พร้อมกัน (deducted พักหลังเช็ก ก่อนเขียน — reversal ต้องรอล็อก) + คู่ return 3 ลำดับ · 8/11 ล้มกับโค้ดเดิม · smoke ใหม่ `finance-bc/cogs-refused-sale-reversal` (บิล FULL_TAX_INVOICE ให้ลูกค้าไม่มีที่อยู่ → 400 หลังตัด → รอ finance claim ทั้งสอง event ของ issue → ไม่มี `cogs_entries` และ journal `DELIVERY_LINE` ของบรรทัดสุทธิ 0 ทุกบัญชี) — race จริงบังคับจาก smoke ไม่ได้ (worker เดียวทำตามลำดับ) |
| ข้อมูลเก่า | 7 แถวกำพร้าบน dev ไม่ซ่อม (ผู้ใช้ตัดสิน — DB ล้างก่อน go-live) · ยังบัง cron reconcile ต่อไปจนกว่าจะล้าง |
| หลัง deploy | `migration:run:finance` (index อย่างเดียว) · deploy finance-bc · ไม่มีสิทธิ์/แม่แบบใหม่ |

### 2026-11-25 · ปิดงานหลัง deploy ชุด POS 2026-11 + grant สิทธิ์ใหม่ให้ role อื่น + Next-Steps §3.2 ข้อ 9/10 (`fix/pos-post-deploy-closeout` จาก main) ✅ **`pnpm verify` ครบ 6 ขั้น iam (smoke 9/9) · sales-bc (smoke 38/38) · report-bc (smoke 12/12) บน local · ยังไม่ commit**

| | |
|---|---|
| ตรวจบน env dev ที่ผู้ใช้ให้ (DB ล้าง 2026-11-20 · อ่านอย่างเดียว เว้นที่ระบุ · ผู้ใช้ตัดสิน: ไม่ต้องทำซ้ำบน production) | **backfill** (BE-09a/19/20): ใบสั่งซื้อ 13 · ใบรับ 6 · ใบคืน 1 · บิล POS COMPLETED 6 + VOIDED 156 มี VAT ครบทุกใบ → เรียก POST ทั้งสามด้วย `limit: 1` (ผู้ใช้ยืนยัน) ได้ `scanned 0 / remaining 0` ทุกตัว — DB ของ env นี้ถูกล้าง 2026-11-20 เอกสารที่มีจึงสร้างหลังโค้ด VAT ทั้งหมด · **document type** (BE-07): `pos_credit_note` (A4) + `pos_credit_note_slip` (Roll80) ลงทะเบียนแล้วตั้งแต่ 2026-11-21 แม่แบบ `html_hash` ตรง git · **สิทธิ์**: แคตตาล็อกมีครบ (sync รันแล้ว) · `POL_STAFF_GENERAL_ACCESS` (ROLE_STAFF/MANAGER/TEST1) มี `edit_completed`/`edit_submitted` จาก grant เดิม แต่ไม่มี `pos_return:*`, `credit_sale`, `convert_tax_invoice`, `document_footer_note:*` (แต่มีปุ่ม `component:btn_pos_return` อยู่แล้ว → กดแล้ว 403) · **BE-25**: `POST /profit-loss-reconciliations` (ผู้ใช้ยืนยัน) → `scanned 7, reconciled 0, still_pending 7` — ไม่ใช่ค้างของ BE-25 ดู "พบระหว่างตรวจ" · บิลที่ยังไม่ถูกคืน 5 ใบมีแถว SALE ครบ · `uncosted_line_count 2` = POS-2026-00001 (ขายก่อน BE-25 แล้วคืนครบก่อนถูก price — ข้อจำกัดที่จดไว้ใน BE-25) · ตัวเลข "ก่อนล้าง" หาไม่ได้แล้ว (cron ทำงานไปก่อน) |
| grant | migration `erp_iam` `GrantPosCloseoutPermissionsToHolders` (ผู้ใช้สั่ง 2026-11-25) — SQL ชุดเดียวกับ `GrantEditCompletedPosSaleToVoiders` ทำต่อกลุ่ม: ผู้ถือ `pos_sale:void` ได้ `pos_return:create/view/cancel/print` + `pos_sale:convert_tax_invoice` + ปุ่ม `btn_pos_return`/`btn_pos_convert_tax_invoice` · ผู้ถือ `pos_sale:create` ได้ `pos_sale:credit_sale` + `btn_pos_credit_sale` · ผู้ถือ `report:document_type_update` ได้ `document_footer_note:*` + `page:view_document_footer_note_settings` · ผู้ถือ `report-bc` `sales_summary:view` ได้ `sales-bc` `sales_report:view` (ผู้ใช้สั่งเพิ่ม 2026-11-25 — STAFF ไม่มีมาตั้งแต่ BE-09) · ผู้ใช้ยืนยันคงตัวตั้งต้นทั้งหมด · ข้าม super admin, policy ที่ deny ตัวตั้งต้น, สิทธิ์ที่ policy อ้างอยู่แล้ว · แคตตาล็อกมีแถวครบบน env แล้วจึงไม่ติดกับดัก deploy-order |
| ข้อ 9 | `GET /quotations/:id` ใช้ `QuotationDetailQueryParamsDTO` (relations อย่างเดียว) แทน DTO ของ list ที่มี `customer_id` — Swagger ไม่โชว์อีก และส่งมา = `400002` (เดิมรับแล้วเงียบ) · frontend `getQuotationApi` ส่งแค่ `relations` จึงไม่กระทบ |
| ข้อ 10 | `paginator.inline.js` ทางไม่มี band (สลิป 80mm) render ด้วย scope ที่มี `__page = 1` (สำเนาของ `__RP_DATA__`) — เดิมใช้ `D` ตรง ๆ `{{__page}}` จึงว่าง · ตอนนี้ไม่มีแม่แบบสลิปตัวไหนใช้ `{{__page}}` (บั๊กแฝง) · สคริปต์ถูกแทรกตอน render และไม่มีแม่แบบบน env ที่มี `js_content` ของตัวเอง → deploy report-bc อย่างเดียว ไม่ต้องอัปโหลดแม่แบบ |
| test | iam smoke ใหม่ `pos-closeout-grants` (ทุก policy ที่ถือตัวตั้งต้นมีสิทธิ์ที่ grant ครบ) — DB local ไม่มี policy ปกติที่ถือตัวตั้งต้น จึงพิสูจน์ด้วย revert → สร้าง policy ทดสอบ 2 ตัว (ผู้ถือ / ผู้ถือที่มี deny) → run → smoke ตรวจ 16 คู่ผ่าน ผู้ถือได้ api 12 + ui statement ใหม่ 4 ตัว policy ที่ deny ไม่ได้อะไร → ลบ policy ทดสอบ · sales-bc e2e +3 (detail ปฏิเสธ `customer_id` 400002 — ล้มกับโค้ดเดิม, detail รับ `relations`, list รับ alias) + smoke `quotations` ขั้น 3 · report-bc unit ใหม่ `paginator-unbanded` (รันไฟล์จริงผ่าน `node:vm` + DOM จำลองสามจุด — 2 เคสล้มกับโค้ดเดิม) + smoke `slip-page-number` (preview Roll80 ที่ใช้ `{{__page}}` ผ่าน Gotenberg ได้ PDF — สคริปต์ยังถึง `__PAGINATION_DONE`) |
| พบระหว่างตรวจ (→ ใบงาน BE-28 · แก้โค้ดแล้ว ดูรายการ BE-28 ด้านบน · ผู้ใช้ตัดสิน 2026-11-25: ไม่ซ่อมข้อมูล dev เพราะจะล้าง DB) | **COGS ค้างจากบิล POS ที่ล้มหลังตัดสต็อก**: env มี `cogs_entries` 7 แถว (สินค้าตัวเดียว qty 1 × 104 · 2026-11-21 07:22–08:55 UTC ช่วงรัน smoke) ที่ไม่ใช่บรรทัดของบิล/ใบส่งของที่มีอยู่ — stock movement เป็น `ISSUE` (POS-2026-00014, …00133) ตามด้วย `DELIVERY_REVERSAL` ในวินาทีเดียวกัน แต่ finance-bc ยังเก็บ COGS และ GL `DELIVERY_LINE` Dr 104 / Cr 104 × 7 = **728 บาท ไม่มีรายการกลับ** · สมมติฐาน (มีหลักฐาน ยังไม่ได้อ่านโค้ด consumer): `stock.deduction_reversed` ถูกประมวลผลก่อน `stock.deducted` ของบรรทัดเดียวกัน (relay ส่งรอบเดียวกัน) → reversal ไม่เจออะไรให้ลบ แล้ว deducted มาจองต้นทุนทีหลัง — บิล void ปกติ (POS-2026-00203…00205) ใช้ `DELIVERY_REVERSAL` เหมือนกันแต่ห่าง 9–20 วินาที COGS ถูกลบ GL 4 บรรทัด · กำพร้าห่าง ~1 วินาที GL 2 บรรทัด · **ผิดที่ GL ไม่ใช่แค่รายงาน** · ผล: cron reconcile สแกน 7 แถวนี้ทุก 5 นาทีโดยไม่มีวันสำเร็จ (ถ้าเกิน 200 แถวจะบังแถวจริงที่อยู่หลังคิว) · ตัวกรอง `filter=vat_amount\|\|$isnull` (ไม่มีค่า) ไม่มีผล — คืนทุกแถว (`$notnull` ก็เช่นกัน) ยังไม่ได้ตรวจโค้ด |
| trap ที่จ่ายไป | smoke รอบแรกของ sales-bc แดงที่ขั้นใหม่ (`?customer_id=` ตอบ 200) เพราะเครื่องมี `node dist/apps/*/main.js` 7 ตัวรันค้างจากเช้า — `service-runner.mjs` **ใช้บริการที่ตอบอยู่แล้วซ้ำ** smoke จึงยิงโค้ดก่อนแก้ทั้งที่ขั้น build ผ่าน · ก่อน verify ให้ดู `lsof -iTCP -sTCP:LISTEN \| grep node` ถ้ามีของค้างให้ปิดก่อน · ตัวกรอง `?filter=x\|\|$isnull` ที่ไม่มีค่าไม่มีผล → นับ "ยังไม่มี VAT" ผิดเป็นทุกใบ ต้องดูค่าทีละใบ |
| หลัง deploy | `migration:run:iam` (grant — ก่อน deploy staff ยัง 403) · deploy sales-bc + report-bc · ไม่มีสิทธิ์ใหม่ ไม่มี schema ไม่ต้องอัปโหลดแม่แบบ · หลัง deploy ต้องพิสูจน์: รัน `probe-readonly.mjs login,item3` (หรือดู Policy Generator) ว่า `POL_STAFF_GENERAL_ACCESS` มีสิทธิ์ที่ grant ครบ — migration ที่ join ไม่เจอแถวก็ยังบันทึกว่ารันแล้ว |

### 2026-11-23 · ใบเสนอราคา / ใบสั่งขาย / ใบส่งของ / ใบรับคืน เก็บหน่วยที่ขาย ยอดส่ง/คืนเป็นหน่วยฐาน (BE-03, `feat/be-03-uom-on-sales-documents` จาก main หลัง BE-04 merge) ✅ **`pnpm verify` ครบ 6 ขั้นบน local ทั้ง sales-bc (smoke 38/38) · finance-bc · inventory-bc · report-bc ขั้น 1–5 (ไม่ได้แก้โค้ด) · ยังไม่ commit**

| | |
|---|---|
| ปัญหา | บรรทัดเอกสารขายทั้งสี่ไม่มีหน่วย ทุกจำนวนเป็นหน่วยฐาน · ใบงานเขียนก่อน BE-11/14/15/20/23 จึงรวมเข้าขอบเขต (รายการเต็มท้ายใบงาน BE-03) |
| ทำแล้ว | **sales-bc:** `quotation_items` / `sales_order_items` / `delivery_note_items` / `sales_return_items` + `uom_id`, `uom_name_th/en`, `conversion_factor`, `stock_qty` (`IDocumentLineStockQuantity`) · ใบเสนอราคารับ `uom_id` resolve ด้วย `ResolveDocumentUnits` (sales) ครั้งเดียวต่อใบ · ซ้ำคู่ที่ resolve แล้ว = 400 · ราคา §4.5 ผ่าน RPC ใหม่ `GetEffectiveRatesByUom` (กรอบราคาและราคาอัตโนมัติที่ไม่มีกฎ) · กฎราคาถามด้วย `stock_qty` แล้ว × factor · แปลงเป็นใบสั่งขายคัดลอก 4 ค่า + ตรวจสต็อกรวมต่อสินค้า · `delivered_qty`/`returned_qty` เป็นหน่วยฐาน (สถานะ ส่งเกิน เครดิตค้างส่ง) · ใบส่งของ qty เป็นหน่วยใบสั่งขาย ตัด `stock_qty` · ปันมูลค่าเที่ยวส่ง/รายงานขาย/`GetSaleRevenue` เป็นหน่วยฐาน · ใบรับคืนรับหน่วยฐานหรือหน่วยของบรรทัดใบส่งของ ราคาและ VAT ปันตาม `stock_qty` · ประวัติการซื้อ (BE-23) อ่านหน่วยของบรรทัดใบสั่งขาย + `SUM(stock_qty)` · พิมพ์ 4 ชนิด `qty` = "2 ลัง" **finance-bc:** ใบกำกับของเที่ยวส่ง (BE-14) เก็บหน่วยลง `receipt_items` (`IIssueDeliveryNoteInvoiceLine.uom_*` optional) **inventory-bc:** handler `ItemPriceResources.GetEffectiveRatesByUom` ห่อ `findEffectiveRatesByUom` (BE-11) **libs/common:** `formatQuantityWithUnit` ย้ายจาก finance-bc (ใช้สอง BC แล้ว) |
| ข้อตัดสินใจ | (1) ใบส่งของไม่รับ `uom_id` — ส่งในหน่วยของบรรทัดใบสั่งขายเท่านั้น ถามความเป็นจำนวนเต็มของหน่วยฐานจาก inventory-bc เฉพาะบรรทัด factor ≠ 1 (client เก่าไม่มี RPC เพิ่ม) (2) ใบรับคืนไม่ส่งหน่วย = หน่วยฐาน (DTO เดิมเขียนว่า "หน่วยนับสต็อก") หน่วยที่สาม = 400 `UOM_NOT_SELLABLE` (3) ไม่แก้ไฟล์แม่แบบ: หน่วยอยู่ใน `qty` เหมือนใบกำกับ BE-02 จึงไม่มีงานอัปโหลด (ไม่มีแถวเพิ่มใน BE-27) (4) ราคาอ้างอิงของรายการราคาไม่ตรวจสกุลเงินต่อแถวอีก — ทุกแถวเป็นสกุลของรายการราคาที่ตรวจแล้วตอน resolve price context |
| migration | `erp_sales` `AddUomToSalesDocumentLines` — ตัด enum drift ของเครื่องนี้ (`customers_branch_type_enum`, `pos_sale_revisions_*`) · เติม `conversion_factor = 1` (DEFAULT แล้ว DROP) และ `stock_qty = qty` ทั้ง 4 ตาราง `uom_id` คง null · generate ซ้ำหลังรัน = drift อย่างเดียว · `erp_finance` `ReceiptItemUomFromDeliveryNotes` comment อย่างเดียว (ตัด drift `receipts_customer_branch_type_enum`, `receipt_revisions.payments`) · ไม่มี seeder · ไม่มีสิทธิ์ใหม่ |
| smoke | ใหม่ `sales-bc/sales-documents-uom` — conversion ×4 → เสนอ 2 ลัง (พิมพ์ "2 ลัง") → สั่งขาย → ส่ง 1 ลัง (ตัด 4, PARTIAL, ใบกำกับ "1 ลัง × 400") → ส่งเกิน 409 → ส่งอีก 1 ลัง (CLOSED ที่ 8, ใบกำกับรวม = ใบสั่งขาย) → คืน 3 กล่อง (ราคา 100/กล่อง, VAT 3/4, เติม 3, PARTIAL) → คืนเกิน 409 · เอกสารเก่าเปิด+พิมพ์ทุกชนิด + แปลงใบเสนอราคาเก่า → ใบส่งของร่างได้ · ใหม่ `inventory-bc/item-price-rates-by-uom` (ราคาลังของตัวเองชนะ base × factor ทั้งราคาอัตโนมัติและกรอบราคา) · ใหม่ `finance-bc/delivery-note-invoice-uom` (ใบกำกับของเที่ยวส่งพิมพ์ "1 ลัง") · smoke ที่ตัดสต็อก/ออกเลขรันหลังผู้ใช้อนุญาต |
| กับดัก | prints ใน smoke ชน `Channel closed` (report-bc double-ack `profit.calculated` — บั๊กเดิมท้ายใบ BE-17) บ่อยขึ้นเพราะ suite นี้ปล่อย event ตัดสต็อก/คืนติดกันก่อนพิมพ์ → suite ใหม่ส่งพิมพ์ซ้ำด้วย idempotency key เดิมเฉพาะคำตอบนี้ · `/uoms` คืนชื่อเป็น `name: { th, en }` ไม่ใช่ `name_th` |
| หลัง deploy | (1) `migration:run:sales` + `migration:run:finance` (2) deploy sales-bc กับ inventory-bc พร้อมกัน — sales-bc ใหม่เรียก RPC `GetEffectiveRatesByUom` (inventory-bc เก่าไม่มี → ไม่ได้ราคาอ้างอิง/ราคาอัตโนมัติจากรายการราคา) ; finance-bc เก่ากับ sales-bc ใหม่ยังออกใบกำกับได้ แค่ไม่มีหน่วย (3) ไม่ต้องอัปโหลดแม่แบบ |
| ไม่ทำ (นอกขอบเขต) | `GetEffectivePrice` เดิม (ฐานของกฎ `DISCOUNT_PERCENT`, supplier-bc) ยังไม่เลือกแถวตามหน่วย (→ แก้แล้ว BE-29 2026-11-27) · ส่งของที่คืนแล้วซ้ำ (re-ship) เพดานยังคิดจาก `delivered_qty` รวม · `POST /sales-orders` (BE-90) · หน้าจอ FE ยังไม่มีใบงาน |

### 2026-11-23 · บรรทัดใบสั่งซื้อเก็บหน่วยที่สั่ง ยอดค้างรับเป็นหน่วยฐาน (BE-04, `feat/be-04-uom-on-purchase-orders` จาก main) ✅ **`pnpm verify` ครบ 6 ขั้นบน local ทั้ง supplier-bc (smoke 11/11) · inventory-bc (smoke 20/20) · report-bc (แม่แบบ) · ยังไม่ commit**

| | |
|---|---|
| ปัญหา | `purchase_order_items` ไม่มีหน่วย สั่งซื้อได้แต่หน่วยฐาน แล้วไปเลือกหน่วยตอนรับ (`goods_receipt_items` มีหน่วยครบอยู่แล้ว) · ใบงานเขียนก่อน BE-18b/BE-19 จึงรวมสองงานนั้นเข้าขอบเขต |
| ทำแล้ว | **supplier-bc:** `purchase_order_items` + `uom_id`, `uom_name_th/en`, `conversion_factor` (numeric 10,4), `stock_qty` (numeric 18,4) ตาม `IDocumentLineStockQuantity` · บรรทัดรับ `uom_id` · `UomConversionsProxyService.resolvePurchaseUnits()` เรียก `ResolveDocumentUnits` (RPC ของ BE-02) ด้วย `uom_type: purchase` ครั้งเดียวต่อใบ · ซ้ำคู่ `(product_id, uom_id)` ที่ resolve แล้ว = 400 · `stock_qty` ผิดกติกาหน่วยฐาน = 400 · กรอบราคาอ้างอิง = ราคาอ้างอิง × factor · สถานะรับครบเทียบ `stock_qty` · revision (BE-18b) เทียบ `stock_qty` กับยอดรับสุทธิ + snapshot มีหน่วย · sync บรรทัดเก่าที่ไม่มีหน่วยจับคู่กับหน่วยฐาน · รายงานจัดซื้อ `ordered_qty`/`outstanding_*` ใช้ `stock_qty` · print ส่ง `uom_th`/`uom_en` **inventory-bc:** เพดานรับเกินตอน submit, VAT ปันส่วน, ราคา/ส่วนลดที่พิมพ์ในใบรับ อ่านบรรทัด PO เป็นหน่วยฐาน (`purchase-order-line-units.util.ts` — PO จาก supplier-bc รุ่นเก่าที่ไม่มี `stock_qty` = `qty`) **report-bc:** `purchase-order.html` คอลัมน์ "หน่วย / UNIT" |
| ข้อตัดสินใจ | (1) ใบรับสินค้าไม่เอาหน่วยของ PO เป็นค่าเริ่มต้นฝั่ง API — client เก่าที่ไม่ส่ง `uom_id` ส่ง qty เป็นหน่วยฐาน ถ้าเปลี่ยนจะกลายเป็น "60 ลัง" · หน้าจอเติมจาก `uom_id` ใน response ของ PO แทน (ใบงานข้อ 3 อนุญาต) (2) แก้บรรทัดเดิม: หน่วย/factor ประทับใหม่จากการ resolve ครั้งนี้ (เหมือน BE-02 `updateHeld`) (3) error code ใช้ 400 ธรรมดาเหมือน PO เดิม ไม่เพิ่ม enum ใหม่ ยกเว้น meta `stock_qty` ใน `PURCHASE_ORDER_QTY_BELOW_RECEIVED` |
| BE-19 | VAT คิดจาก `line_total` ซึ่งเป็นของหน่วยที่สั่งอยู่แล้ว ไม่ต้องแก้สูตร · backfill เดิม (`purchase-order-vat-backfills`, `purchase-vat-backfills`) ไม่ต้องรันใหม่ — บรรทัดเก่า factor 1 ตัวเลขไม่เปลี่ยน |
| migration | `erp_supplier` `AddUomToPurchaseOrderItems` — generate แล้วไม่มี enum drift ติดมา · เติม `conversion_factor = 1` (DEFAULT แล้ว DROP) และ `stock_qty = qty` ให้ทุกแถว `uom_id` คง null (หน่วยฐานอยู่คนละ DB) · generate ซ้ำหลังรัน = ไม่มี diff · ไม่มี seeder ที่เขียนบรรทัด PO · ไม่มีสิทธิ์ใหม่ |
| smoke | ใหม่ `supplier-bc/purchase-order-uom` — conversion purchase ×12 + sales-only ของตัวเอง → ซ้ำหน่วยฐาน 400 · หน่วยขายอย่างเดียว 400 · ใบเดียว 10 ลัง + 3 หน่วย (stock_qty 120 / 3) · ไม่ส่งหน่วย = factor 1 · รายงานค้างรับ 123 · พิมพ์ "10" + ชื่อหน่วย · บรรทัดเก่า factor 1 · ใหม่ `inventory-bc/goods-receipt-uom` — สั่ง 10 ลัง → รับ 5 ลัง (60, PARTIAL) → รับเกิน 61 = 409 → รับ 60 หน่วย → RECEIVED · บรรทัด PO เก่าที่ยังค้างรับ: ใบรับร่าง 1 หน่วยผ่าน · `finally` ยกเลิกใบรับ (ย้อนล็อต) ยกเลิก PO ลบ conversion |
| หลัง deploy | (1) `migration:run:supplier` (2) อัปโหลด `purchase-order.html` ไป `purchase_order_standard/blanket/planned/contract` ด้วย `PUT /report-bc/v1/print-templates/:id` (เทียบ `html_content` เดิมกับ git log ก่อนทับ) — ยังไม่อัปโหลดก็พิมพ์ได้แต่ไม่มีคอลัมน์หน่วย (3) deploy supplier-bc กับ inventory-bc พร้อมกัน — inventory-bc ใหม่อ่าน PO เก่าได้ (fallback `qty`) แต่ inventory-bc เก่ากับ PO ที่สั่งเป็นลังจะเทียบเพดานรับเกินด้วยจำนวนลัง |
| ไม่ทำ (นอกขอบเขต) | RPC ราคาอ้างอิง `GetEffectivePrice` ไม่เลือกแถว `item_prices` ตามหน่วย (ใช้แถวล่าสุดถือเป็นราคาหน่วยฐาน) — REF §4.5 อยากให้หาแถวของหน่วยก่อน (→ แก้แล้ว BE-29 2026-11-27) · ใบรับสินค้า/ใบคืนสินค้าผู้ขายไม่แก้ (ใบงานห้าม) · หน้าจอ FE ยังไม่มีใบงาน |

### 2026-11-23 · พิมพ์ซ้ำบิล POS ที่ถูกแก้ แสดง "ฉบับแก้ไขครั้งที่ n" (BE-18c, `feat/be-18c-print-revision-label` จาก main) ✅ **`pnpm verify` ครบ 6 ขั้น sales-bc · finance-bc · report-bc**

| | |
|---|---|
| ทำแล้ว | **sales-bc:** `sales_settings.should_print_pos_sale_revision_label` (ค่าเริ่มต้นเปิด · audit · migration `AddPosSaleRevisionLabelSetting`) · RPC `FindPaymentsByReceipt` ส่ง `revision_count` + `should_print_revision_label` เพิ่ม (optional) — true เฉพาะบิลที่แก้แล้ว + สวิตช์เปิด + receipt ที่ถามคือ `receipt_id` ปัจจุบัน **finance-bc:** `toPrintParams` ประกอบ `revision_label` ตาม `locale` ("ฉบับแก้ไขครั้งที่ n" / "Revision n") **report-bc:** `receipt-tax-invoice.html` (กล่องข้าง `copy_label`) + `receipt-slip.html` (ใต้เลขที่/วันที่) ซ่อนด้วย `:empty` · smoke `pos-sale-revision-print-label` |
| ข้อตัดสินใจ (ผู้ใช้ 2026-11-23 ตามค่าที่ใบงานแนะนำ) | สวิตช์ค่าเริ่มต้นเปิด · ภาษาเดียวตาม `locale` แบบ BE-22 · A4 ต่อท้าย `copy_label` / สลิปใต้เลขที่ · ใช้กับใบกำกับ A4 + สลิปของบิล POS เท่านั้น · ไม่พิมพ์รายละเอียดการแก้ |
| ต่างจากแผน | ใบย่อเดิมที่ void ตอนเปลี่ยนเป็นใบเต็มรูป (`previous_receipt_id`) ไม่มีป้าย — การแก้ทับเฉพาะใบปัจจุบัน ใบเดิมพิมพ์ซ้ำตามที่ออกไว้ |
| หลัง deploy | (1) migration erp_sales รันเอง (2) อัปโหลดแม่แบบ 2 ไฟล์ `receipt-tax-invoice.html`, `receipt-slip.html` ด้วย `PUT /report-bc/v1/print-templates/:id` (เทียบ `html_content` เดิมกับ git log ก่อนทับ) — ยังไม่อัปโหลดก็พิมพ์ได้แต่ไม่มีป้าย (3) แจ้ง FE-25 PR 1: สวิตช์ใหม่ในหน้าตั้งค่าขาย · ไม่มี permission ใหม่ |

### 2026-11-22 · แก้บิล POS ที่ขายสำเร็จแล้ว ทับเลขบิล/เลขใบกำกับเดิม (BE-18a, `feat/be-18a-edit-completed-pos-sale` จาก main) ✅ **`pnpm verify` ครบ 6 ขั้นบน local ทั้ง sales-bc · finance-bc · iam**

| | |
|---|---|
| ปัญหา | ร้านต้องการแก้บิล POS ที่ขายจบแล้ว (ลด/ลบ/เพิ่มรายการ) โดยไม่ void แล้วออกเลขใหม่ — ⚠ ขัด ม.86 (ใบกำกับที่ออกแล้วโดยหลักแก้ไม่ได้) จึงทำเป็นการตั้งค่า ปิดเป็นค่าเริ่มต้น · นักบัญชียืนยันความเสี่ยงแล้ว (ผู้ใช้แจ้ง 2026-11-22) |
| ผู้ใช้ตัดสิน (2026-11-22) | (1) **รวมเพิ่มบรรทัด/เพิ่มจำนวน** และ**แก้ราคา/ส่วนลดได้ทั้งหมด** (ไม่มีกรอบราคา เหมือนตอนขาย — เขียนเตือนใน swagger) (2) เงินส่วนต่าง = **เอกสารใหม่ลงวันที่วันที่แก้**: ยอดเพิ่ม = รับชำระเพิ่มตามกติกา BE-12 (CREDIT ได้ ตรวจวงเงินกับส่วนที่เพิ่ม) · ยอดลด = หักยอดเชื่อค้างก่อน คืนเงินส่วนที่เหลือตาม `refund_method` (BE-07) (3) `pos_sale_edit_window_days` ค่าเริ่มต้น 30 · **0 = ไม่จำกัด** ใช้ร่วมกับงวดบัญชีที่ปิด (4) grant สิทธิ์ให้ผู้ที่ void ได้ แต่**ย้าย grant migration ไป PR ถัดไป** (5) พิมพ์ซ้ำ "ฉบับแก้ไขครั้งที่ n" + การตั้งค่าเปิด/ปิด — **ทำหลัง PR #52 (BE-22) merge** |
| ทำแล้ว | **sales-bc:** `sales_settings.allow_edit_completed_pos_sale` + `pos_sale_edit_window_days` (audit) · ตาราง `pos_sale_revisions` (saga record + snapshot บิลทั้งใบก่อน/หลัง jsonb · `Idempotency-Key` บังคับ unique) · `pos_sales.revision_count`/`last_revised_at`/`pending_revision_id` (จองบิล — void/รับคืน/เปลี่ยนใบ/แก้ซ้อน = 409 `POS_SALE_REVISION_IN_PROGRESS`) · `pos_sale_payments.pos_sale_revision_id`/`customer_refund_id` (แถวใหม่บวก/ติดลบ แถวเดิมไม่แก้) · `PosSaleRevisionsService` + `POST/GET /pos-sales/:id/revisions` (สิทธิ์ใหม่ `pos_sale:edit_completed`, ปุ่ม `component:btn_pos_edit_completed`) · error code ใหม่ 9 ตัวใน `SalesErrorCode` · **finance-bc:** RPC `CheckSaleRevisable` (งวด/ISSUED/ใบลดหนี้/ผู้เก็บเงินอื่น) + `ReviseSale` (idempotent ต่อ `pos_sale_revision_id`) · `ReceiptsService.prepareCounterSaleRevision()` คิดราคาใหม่ด้วยอัตรา VAT/`is_vat_included` เดิม · ตาราง `receipt_revisions` · `ReceiptGlPostingService.postRevision()` · `PaymentEntriesService.releaseReceiptAllocations()` + `CustomerRefundsService.refundPosRevisionSurplus()` · `VoidSale` ยกเลิก `customer_refund_ids` ก่อนใบรับชำระ · **inventory-bc: ไม่มีการแก้** — ใช้ `ReverseDelivery`/`ConfirmDelivery` เดิม |
| ออกแบบที่ต้องรู้ | **ย้อนสต็อกทุกบรรทัดแล้วตัดใหม่ด้วย id ใหม่ทุกครั้ง** (id ที่ถูก reverse ใช้ซ้ำไม่ได้ · ส่วนลดท้ายบิลเปลี่ยน `line_total` ทุกบรรทัด · `priceSaleLine` ไม่คิดบรรทัดที่มีแถว SALE แล้วซ้ำ) — ย้อนก่อนตัด · บรรทัดเดิม soft-delete (ไม่แก้ PK เพราะ `pos_return_items` ของใบรับคืนที่ยกเลิกแล้วอาจยังอ้าง) · **GL ลงเฉพาะส่วนต่าง** ใต้ `ref_doc_id` ของใบเดิม วันที่ของใบ (`reverse()` ไม่ flag ต้นฉบับ — ถ้าย้อนแล้วลงใหม่ void ทีหลังจะย้อนซ้ำ) · ยอดลด: ย้ายยอดตัดของใบรับชำระ (ล่าสุดก่อน) ไปเป็น unallocated แล้วออก `customer_refunds` อ้างใบรับชำระ (GL ของใบรับชำระไม่ขยับ เพราะ allocated + unallocated = paid) · ตัดสต็อกใหม่ลงวันที่วันที่แก้ → **ต้นทุนของบรรทัดที่แก้อยู่วันที่แก้ รายได้อยู่วันที่ขาย** · ปฏิเสธจาก BC ปลายทาง = ตัดยอดเดิมกลับด้วย `restore_item_ids` + ย้ายบรรทัด แล้ว FAILED · BC ไม่ตอบ = PROCESSING + 503 ส่ง key เดิมซ้ำ |
| smoke | ใหม่ `sales-bc/pos-sale-revisions` — บิล ABB 2 × 107 · ปิดการตั้งค่า 409 · ไม่มี key 400 · เปลี่ยนลูกค้า 400 · ยอดลดไม่ส่งวิธีคืน 400 (ไม่มีแถว revision) · 2→1 คืนเงินสด 107: เลขบิล/เลขใบเดิม, `receipts.total` 107, `receipt_revisions`, `customer_refunds` 107, AR ของใบสุทธิ 107, ตัดเดิม reversed ตัดใหม่ live, แถว SALE ของบรรทัดใหม่มาเอง (BE-25) · replay key เดิม = revision เดิม · 1→2 เงินสด 200 = ใบรับชำระ 107 ทอน 93 · ประวัติ 2 แถวใหม่สุดก่อน · void หลังแก้: ใบคืนเงิน CANCELLED ทุกตัดคืนครบ · ใหม่ `finance-bc/pos-sale-revision-ledger` — บิลเชื่อใบเต็มรูป 2 × 100 แก้เป็น 1: ยอดลดหักหนี้ 100 ไม่มีใบคืนเงิน, snapshot ก่อน/หลัง, AR สุทธิ 100, void แล้ว**ทุกบัญชีของใบเป็นศูนย์** (ยืนยันว่าไม่ย้อนซ้ำ) · ทั้งสองไฟล์เปิดการตั้งค่าชั่วคราวแล้วคืนค่าเดิม |
| migration | `erp_sales` `AddPosSaleEditSettings` + `AddPosSaleRevisions` · `erp_finance` `AddReceiptRevisions` — generate แล้ว**ตัด drift `customers_branch_type_enum` / `receipts_customer_branch_type_enum` ที่ติดมาออก** (DB local ต่างจาก entity อยู่ก่อน ไม่เกี่ยวกับงานนี้ — ควรตรวจแยก) · seeder ไม่แตะ `sales_settings` (แถวสร้างเองตอนอ่าน) |
| หลัง deploy | (1) `permissions:sync` (deploy ทำ) → super admin ได้ `pos_sale:edit_completed` อัตโนมัติ (2) grant migration `GrantEditCompletedPosSaleToVoiders` (erp_iam · ให้ทุก policy ที่มี `pos_sale:void` แบบ BE-18b) แยกเป็น PR ของตัวเอง 2026-11-23 เพื่อให้ออกใน deploy ถัดจาก BE-18a ตามลำดับ deploy ใน `permissions.md` — ถ้าลง production แล้วยังไม่มี role ไหนได้สิทธิ์ ให้ตรวจว่าแถว catalog มีอยู่ก่อน migration รัน (3) เปิดการตั้งค่าเฉพาะร้านที่นักบัญชียอมรับ ม.86 แล้ว |
| trap | **(ยังไม่แก้ จดไว้)** ถ้าการแก้ถูกปฏิเสธ แล้วขั้นตัดยอดเดิมกลับ (restore) สำเร็จ แต่การเขียน FAILED ฝั่ง sales-bc ล้ม การแก้ค้าง PROCESSING — ส่ง key เดิมซ้ำจะลองตัดบรรทัดใหม่อีก ถ้าสำเร็จจะมี**ตัดสต็อกสองชุด** (restore + ใหม่) ต้องปรับสต็อกมือ · `permissions:sync` บน DB local ที่ใช้ร่วมกันทุก branch จะ soft-delete สิทธิ์ของ branch อื่น (sync จาก BE-18a ลบ `purchase_order:edit_submitted` ของ BE-18b) — สลับ branch แล้ว sync ใหม่ · `pnpm migration:generate:* --name=` ใช้ไม่ได้กับ pnpm (ไม่ส่ง `npm_config_name`) ใช้ `npm run` |
| ไม่ทำ (นอกขอบเขต) | read model ของ report-bc (`sales_summaries`/`profit_by_lots`) ไม่เห็นการแก้ — `InvoiceIssued` ไม่ออกซ้ำ (เหมือน void) · ป้ายพิมพ์ "ฉบับแก้ไขครั้งที่ n" (รอ BE-22) · บิลที่มีใบรับคืนยังมีผล แก้ไม่ได้ |

### 2026-11-22 · ใบกำกับภาษีเต็มรูปและใบส่งของ พิมพ์ต้นฉบับ + สำเนา ใน PDF ไฟล์เดียว (BE-22, `feat/be-22-print-original-and-copy` จาก main) ✅ **`pnpm verify` ครบ 6 ขั้นบน local ทั้ง report-bc · finance-bc · sales-bc**

| | |
|---|---|
| ทำไม | requirement 2026-11-18 ข้อ 14 — ใบกำกับเต็มรูป (รวมใบที่ BE-14 ออกจากใบส่งของ) และใบส่งของ ต้องได้ต้นฉบับ + สำเนาในการพิมพ์ครั้งเดียว · ใบกำกับอย่างย่อ / สลิป / ใบอื่นไม่เปลี่ยน |
| ผู้ใช้ตัดสิน (2026-11-22) | (1) **เพิ่ม** `copies` (`original` / `copy`, ไม่ส่ง = ทั้งสอง) (2) พิมพ์ซ้ำหลังมีต้นฉบับแล้ว = **สำเนา 2 ชุด** (3) ป้าย**ภาษาเดียว**ตาม `locale` — "ต้นฉบับ"/"สำเนา" · "Original"/"Copy" (4) ใบ DRAFT พิมพ์ **2 ชุดมีป้าย + ลายน้ำ** ไม่นับเป็นต้นฉบับ |
| report-bc | `paginator.inline.js` วางเอกสารซ้ำหนึ่งรอบต่อ `params.__copies` (ทุกชุดครบทุกหน้า `{{__page}}/{{__pages}}` นับต่อชุด) · Gotenberg ยังเรียกครั้งเดียว ไม่ต้อง merge PDF · `DocumentPrintsService` ประกอบ `__copies` + `copy_label: ''` เอง (ผู้เรียกส่งป้ายเองไม่ได้ เหมือนลายน้ำ) · `resolvePrintCopySets()` ใช้กฎ "ต้นฉบับมีครั้งเดียว" · `claimCopyNumber()` อ่าน `hasOriginalBeenPrinted` ใต้ lock เดิม · `is_original` = ครั้งนี้มีชุดต้นฉบับ (เอกสารชุดเดียว = `copy_number = 1` เท่าเดิม) · การพิมพ์ 1 ครั้ง = แถว `document_prints` เดียว · result มี `copies` เฉพาะการพิมพ์แบบชุด · replay ด้วย `idempotency_key` อ่าน `copies` จาก snapshot |
| แม่แบบ | `receipt-tax-invoice.html` + `delivery-note.html` กล่อง `.copy-label` `{{copy_label}}` บนหัว `.doc` มุมบนขวาทุกหน้า `:empty` ซ่อน (ใบ ABB/INV ที่ใช้ไฟล์เดียวกันจึงไม่เห็น) · `_README.md` อัปเดต · **ยังไม่อัปโหลดขึ้น DB** ต้องอัปโหลดทั้งสองไฟล์ตั้งใจหลัง deploy — แถวที่ยังเป็นแม่แบบเก่าพิมพ์ 2 ชุดได้แต่ไม่มีป้าย |
| finance-bc / sales-bc | `PrintReceiptDTO.copies` / `PrintDeliveryNoteDTO.copies` (`@ArrayMinSize(1)` `@ArrayMaxSize(2)` `@ArrayUnique` enum) · `ORIGINAL_AND_COPY_RECEIPT_DOCUMENT_TYPES = {FULL_TAX_INVOICE}` · `copies` กับใบชนิดอื่น/สลิป → 400 · `resolveRequestedPrintCopies()` (`@lib/common` ใช้สอง BC) เรียงต้นฉบับก่อนเสมอ · `PrintCopy` enum ใน `@lib/common` |
| migration | `erp_report` `DocumentPrintIsOriginalComment` (generate — เปลี่ยน COMMENT ของ `is_original` อย่างเดียว) · seeder ไม่ต้องแก้ · ไม่มีสิทธิ์ใหม่ |
| test | unit report-bc 8 (ชุดคู่ / อังกฤษ / พิมพ์ซ้ำ / copy-only ไม่ใช้ต้นฉบับ / DRAFT / ป้ายจากผู้เรียกถูกทับ / ใบอื่นชุดเดียว / replay) · finance-bc 7 · sales-bc 2 · libs/common 2 · smoke ใหม่ `finance-bc/receipt-original-and-copy-print` (ร่างใบกำกับของลูกค้าทดสอบเอง → 2 ชุด = หน้าเป็นสองเท่าของชุดเดียว, เรียงลำดับ, อังกฤษ, 400, RECEIPT ชุดเดียว, ใบที่มีเลขแล้วพิมพ์ 2 ครั้ง → `[original,copy]` แล้ว `[copy,copy]`) · `sales-bc/delivery-note-original-and-copy-print` (ใบส่งของที่มีอยู่) · `report-bc/print-original-and-copy-scope` (ใบเสนอราคา / ใบสั่งขาย / ABB A4 + สลิป ยังชุดเดียว) — ไม่ได้สร้างเอกสารที่ตัดสต็อกหรือออกเลข |
| หลัง deploy | (1) migrate `erp_report` (2) อัปโหลด `receipt-tax-invoice.html` ไปทั้ง `receipt_full_tax_invoice` / `receipt_inv_tax_invoice` / `receipt_abb_tax_invoice` และ `delivery-note.html` ไป `delivery_note` — เทียบ `html_content` เดิมกับ git log ก่อนทับ (3) แจ้ง FE (ใบงาน BE-22 หัวข้อ "แจ้ง frontend") |
| ไม่ทำ (นอกขอบเขต) | ข้อความ "ใบแทน" ตาม ม.86/12 (ยังรอฝ่ายบัญชี — `print_reason` ยังไม่บังคับ) · การพิมพ์แบบชุดในแม่แบบที่มี `js_content` ของตัวเอง (ไม่มีสักแถววันนี้) |

### 2026-11-22 · แก้ใบสั่งซื้อที่ผ่านร่างแล้วทับเลขเดิม + revision (BE-18b, `feat/be-18b-edit-submitted-purchase-order` จาก main) ✅ **`pnpm verify supplier-bc` ครบ 6 ขั้นบน local (smoke 10/10)**

| | |
|---|---|
| ปัญหา | requirement 2026-11-18 ข้อ 7: รายงานจัดซื้อดูรายละเอียดได้แล้ว (FE-26 ส่วน 1) แต่ใบสั่งซื้อที่ผ่าน DRAFT แก้ไม่ได้เลย — `PUT` ตอบ 409 ทุกสถานะอื่น ผู้ขายปรับราคาหรือส่งไม่ครบก็ต้องยกเลิกแล้วเปิดใบใหม่ |
| ผู้ใช้ตัดสิน (2026-11-22) | (1) แก้ได้ใน APPROVED / SENT / PARTIAL (2) ใบที่รับแล้วบางส่วน: qty ≥ จำนวนรับสุทธิ · ลบบรรทัดที่เคยรับไม่ได้ · คำนวณสถานะใหม่ (ลดจนเท่าที่รับ = RECEIVED) (3) ราคาบรรทัดที่รับไปแล้วแก้ได้ มีผลกับใบรับใบต่อไป · ใบรับที่ submit แล้วไม่อยู่ในงานนี้ (4) แยก endpoint `POST /purchase-orders/:id/revisions` (5) revision = หัว + snapshot ก่อน/หลัง (jsonb) (6) หัวใบแก้ได้: ส่วนลด, `is_vat_included`, วันนัดส่ง, หมายเหตุ · ล็อกผู้ขาย / ประเภท / วันที่เอกสาร / สกุลเงิน (7) ลบบรรทัดที่มี GR ร่างอ้างได้ (GR ร่างติดตอน submit) (8) grant ตามผู้ถือ `purchase_order:approve` (9) smoke submit GR จริงได้ (ยกเลิกทิ้งตอนจบ) |
| ทำแล้ว | `supplier_settings.allow_edit_submitted_purchase_order` (ค่าเริ่มต้น false · ลง `supplier_setting_audit_logs` · `PUT /supplier-settings` ไม่ส่งคีย์ = คงค่าเดิม หน้า System Settings ของ iam จึงไม่ต้องแก้) · ตาราง `purchase_order_revisions` (owner `PurchaseOrderRevisionsService`, `revision_no` ต่อใบภายใต้ row lock + unique) · `PurchaseOrdersService.update()` แยกเป็น `prepareEdit()` (RPC ก่อน transaction) + `applyEdit()` (เขียน) ใช้ร่วมกับ `reviseSubmitted()` — ยอด ส่วนลด VAT กรอบราคาอ้างอิงจึงเป็นโค้ดชุดเดียวกับ DRAFT · hook `assertLineSync` เห็นแผน insert/update/delete ก่อนเขียนบรรทัด · `GET /purchase-orders/:id/revisions` (`PurchaseOrderRevisionsController`, type `purchase-order-revisions`) · enum `PurchaseOrderErrorCode` ใน supplier-bc (5 ตัว ดู srs-p4 RULE BE-18b) · สิทธิ์ `purchase_order:edit_submitted` + ปุ่ม `component:btn_purchase_order_edit_submitted` ใต้ `page:view_purchase_orders` ใน `frontend-web` manifest + grant migration `GrantEditSubmittedPurchaseOrderToApprovers` |
| ตรวจแล้ว | รายงานจัดซื้ออ่าน `purchase_orders` ตรง จึงได้ตัวเลขหลังแก้โดยไม่ต้องแก้ query (smoke เทียบ `total_amount` ของผู้ขาย) · grant migration ลองใน transaction ที่ rollback: policy ที่ถือ approve ได้ทั้งสองสิทธิ์ (รันซ้ำไม่ซ้ำ) policy ที่มี deny approve ไม่ได้ · local มีแต่ superadmin ถือ approve จึง grant 0 แถว (ถูก) · `seed --dry-run` 15/15 (ไม่มี seeder เป็นเจ้าของตารางใบสั่งซื้อ/การตั้งค่า) |
| สังเกต | APPROVED ไม่คำนวณสถานะใหม่ เพราะ `applyDerivedReceiptStatus` มีพื้นที่ SENT จะเลื่อนสถานะเอง · บรรทัดที่ใบรับถูกยกเลิกแล้วก็ลบไม่ได้ — แถว ledger ยังถือ FK อยู่ (ลบจะได้ 23503) · snapshot ออกเป็น `remark: { th, en }` เพราะ interceptor รวมแบบ recursive · global `ValidationPipe` ไม่ได้ `forbidNonWhitelisted` จึงตรวจฟิลด์ที่ล็อกใน service (ไม่ประกาศใน DTO = ถูกตัดทิ้งเงียบ ๆ) |
| deploy | `migration:run:supplier` (2 ไฟล์) · `permissions:sync` **ก่อน** `migration:run:iam` — ถ้า presync ล้ม grant migration จะ grant 0 แถวเงียบ ๆ ต้องเขียน migration ใหม่ re-apply (ดู `.claude/rules/permissions.md`) · การตั้งค่าปิดอยู่จนกว่าผู้ดูแลเปิดเอง |
| smoke | ใหม่ `supplier-bc/purchase-order-revisions` — ผู้ขายของตัวเอง → PO 2 บรรทัด → DRAFT 409 → ปิดการตั้งค่า 409 + audit log → APPROVED: ไม่มีเหตุผล 400, ผู้ขาย/ประเภทเปลี่ยน 400 `FIELD_LOCKED` (pointer), ส่งค่าเดิมกลับผ่าน → send → GR 4 หน่วย submit → PARTIAL → qty 3 = `QTY_BELOW_RECEIVED` · ตัดบรรทัดที่รับ = `RECEIVED_LINE_REMOVED` · ลด A เหลือ 4 + ตัด B → RECEIVED → แก้อีก 409 → revisions 2 แถว → รายงานจัดซื้อ · `finally` ยกเลิก GR (ย้อนล็อต) + ยกเลิก PO + คืนค่าการตั้งค่า |
| ไม่ทำ (นอกขอบเขต) | แก้ใบรับสินค้าที่ submit แล้วตามราคาใหม่ (inventory-bc · ล็อต/ต้นทุน) · เตือน GR ร่างที่อ้างบรรทัดที่ถูกลบ · สวิตช์การตั้งค่าในหน้าจอ (FE-26 ส่วน 2) |

### 2026-11-22 · ประวัติการซื้อของลูกค้า: ราคาขายล่าสุด + ยอดรวม VAT (BE-23 + BE-26, `feat/be-23-26-customer-purchase-history` จาก main) ✅ **`pnpm verify sales-bc` ครบ 6 ขั้นบน local (หลัง rebase บน #49)**

| | |
|---|---|
| ปัญหา | (BE-23) หน้าขายหา "ราคาขายล่าสุด" ของลูกค้าจากใบเสนอราคาอย่างเดียว เพราะ `purchased-products` มีแค่ `avg_price` ต่อหน่วยฐาน ไม่มีราคา/หน่วยของบิลล่าสุด · (BE-26) `line_total` ของ POS เป็นยอดก่อน VAT แต่ของ SO เป็นยอดตามฐานที่คีย์ → `/bills` แสดงบิล ABB 4 × 30 เป็น 112.15 และ `total_amount` ของ `/purchased-products` บวกสองฐานเข้าด้วยกัน |
| ผู้ใช้ตัดสิน (2026-11-22) | (1) `last_unit_price` ส่งตามที่เก็บ (ฐานที่คีย์) + `last_is_vat_included` ให้ FE เทียบฐานกับตะกร้าเอง — BE แปลงฐานไม่ได้ (บรรทัด POS ไม่เก็บอัตรา VAT และห้ามใช้อัตรา literal) (2) ยอดรวม VAT ของสินค้าที่มีบรรทัด POS ยังไม่ backfill แม้บรรทัดเดียว = **null ทั้งแถว** ไม่ใช่รวมแบบข้าม null |
| ทำแล้ว | `aggregateCustomerProducts()` ทั้ง `PosSalesService`/`SalesOrdersService` อ่าน `last_*` ทุกช่องด้วย `ARRAY_AGG(… ORDER BY NEWEST_LINE_FIRST)[1]` (`document_date DESC, item.created_at DESC, item.id DESC`) ให้ทุกช่องมาจากบรรทัดเดียวกัน (sku/ชื่อที่แสดงก็ใช้ลำดับเดียวกันแล้ว) · SO ส่ง `last_uom_*` null + factor 1 (ยังไม่มีหน่วยจนกว่า BE-03) · facade รวมสองฝั่งโดยเอาแถวที่ใหม่กว่าทั้งก้อน · `?product_ids=` (csv uuid ไม่ซ้ำ 1–100, transform `toCsvList` ในโมดูล) · `total_amount_incl_vat`: POS `CASE WHEN BOOL_OR(line_total_incl_vat IS NULL) THEN NULL ELSE SUM(...)`, SO `SUM(vat_base + vat_amount)` · `/bills` หัวบิล `is_vat_included`, บรรทัด `line_total_incl_vat` · sort ใหม่ `total_amount_incl_vat` (null ท้ายเสมอ) · swagger อธิบายฐานของ `line_total`/`total_amount`/`avg_price` เดิม · raw row + mapper ย้ายเป็น `ICustomerProductAggregateRawRow` + `toCustomerProductAggregate()` ใช้ร่วมสองฝั่ง |
| ตรวจแล้ว (ตามใบงาน) | `purchased-products` นับ SO + POS เท่านั้น ใบส่งของไม่นับ · Σ `vat_base + vat_amount` ของ SO = `total` ของหัวใบพอดี (`applyTaxLayer` สร้าง `total` จากตัวเลขชุดเดียวกัน · SO ก่อนมี VAT รายบรรทัดถูก backfill `vat_base = line_total`, `vat_amount = 0`) · smoke ยืนยันกับข้อมูลจริงทั้ง SO และ POS |
| สังเกต | บรรทัด POS ใหม่ที่ไม่ส่ง `uom_id` เก็บ `uom_id` ของหน่วยฐานจริง (ไม่ใช่ null) — `last_uom_id` null จึงเกิดเฉพาะ SO กับบรรทัด POS ก่อน BE-02 · `line_total_incl_vat` ของ SO รวมส่วนลดท้ายบิลที่ปันมาแล้ว แต่ `line_total` ของ SO ยังไม่หัก จึงต่างกันได้แม้ใบรวม VAT · response ส่งชื่อหน่วยเป็น `last_uom_name: { th, en }` (interceptor รวม `_th/_en`) — smoke รอบแรกแดงเพราะอ่าน `last_uom_name_th` ตรง ๆ |
| smoke | ใหม่ `sales-bc/customer-last-sold-price` — ลูกค้าทดสอบของตัวเอง ขาย 4 บิล (หน่วยฐาน → หน่วยที่สอง ×2 → บิลที่ void ทันที → หน่วยฐาน) ตรวจ `last_*` สลับตามบิลล่าสุดที่ไม่ void · `product_ids` กรองได้/ผิดรูป 400 · ยอดรวม VAT = คอลัมน์ใน DB · Σ `line_total_incl_vat` = `total` ของบิล · void ทุกบิลใน `finally` · `customer-purchase-history` เดิมเพิ่มการตรวจฟิลด์ใหม่ + ยอดรวม VAT ของสินค้าอันดับแรกเทียบ SQL (SO + POS) + Σ บรรทัด = `total` ทุกบิลในหน้า |
| ไม่มี | migration · permission ใหม่ · การเปลี่ยนความหมายฟิลด์เดิม (เพิ่มอย่างเดียว ไม่ breaking) |
| ไม่ทำ (นอกขอบเขต) | หักยอดรับคืน POS (BE-07) ในประวัติการซื้อ · แก้ docblock `unit_price` ของ `pos-sale-item.entity.ts` ที่บอกว่าฐานมาจาก `document_type` (โค้ดใช้ `is_vat_included` ของหัวบิล) — จดไว้ในใบ BE-26 แล้ว |

### 2026-11-22 · กำไรต่อล็อตของบิล POS มาเองโดยไม่ต้อง reconcile (BE-25, `feat/be-25-pos-profit-loss-timing` จาก main) ✅ **`pnpm verify` ครบ 6 ขั้นบน local ทั้ง finance-bc และ sales-bc** · ยังไม่ commit

| | |
|---|---|
| ปัญหา | บิล POS ตัดสต็อก**ก่อน**เป็น `COMPLETED` → ถ้า `stock.deducted` ถึง finance-bc ก่อน (relay 5 วินาที สุ่มต่อบิล) `GetSaleRevenue` ตอบ null → ลง COGS + GL แต่แถว SALE ใน `profit_loss_records` รอ `POST /profit-loss-reconciliations` ซึ่งไม่มีอะไรเรียก ตั้งแต่ POS เปิด (2026-09-20) · กระทบกำไรในรายงานขาย (BE-09), read model `profit_by_lots`/`sales_summaries` ของ report-bc, และแถว RETURN ของ BE-24 |
| ผู้ใช้ตัดสิน (2026-11-22) | (1) bundle ที่ถูกคืนก่อน price: sales-bc ส่ง `returned_qty` (= `pos_sale_items.returned_stock_qty`) มากับ `GetSaleRevenue` แล้ว finance-bc คิด `revenue × (qty − returned_qty) ÷ qty` (2) cron ตาข่ายทุก **5 นาที** |
| ทำแล้ว | **sales-bc:** หลัง transaction ที่ทำให้บิลเป็น `COMPLETED` commit (`createSale()` และ `finalizeCompletion()` ซึ่งครอบทั้ง `completeHeld()` ขั้น 3 และ `resolveCompletion()` ทาง `receipt_id`) ส่ง `financeBc.profitLoss.priceSaleLines { sale_ids }` แบบ `void` ไม่รอผล — ไม่ตอบ = warn `POS_SALE_PL_PRICE_DEFERRED` การขายไม่ล้ม · method ใหม่ `SaleLineProfitProxyService.priceSaleLines()` · `findSaleRevenue()` ส่ง `returned_qty` · **finance-bc:** `CogsService.reconcileSaleLines()` (handler ใน `ProfitLossEventsController`, เพดาน `SALE_LINE_PROFIT_MAX_IDS`) · `reconcileProfitLoss()` กับ `reconcileSaleLines()` ผ่าน `priceSaleLine()` ตัวเดียว: ถามรายได้นอก transaction → ล็อก `cogs_entries` ของบรรทัด (`pessimistic_write`) → price เฉพาะเมื่อยังไม่มีแถว SALE · error ของบรรทัดหนึ่ง log `PROFIT_LOSS_PRICE_FAILED` แล้วไปบรรทัดถัดไป · `CogsJobsController` ใหม่ (`*/5 * * * *`, resolve `CogsService` ผ่าน `ModuleRef` เพราะเป็น request-scoped, lock Redis ต่อรอบ TTL 4 นาที, log เฉพาะรอบที่เขียนได้ > 0) · `writeProfitLossRecords()` ได้ option `should_net_earlier_returns` (เปิดเฉพาะทาง price ทีหลัง): บรรทัดปกติ `revenue × Σentries.qty ÷ revenue.qty`, bundle ใช้ `returned_qty` |
| แก้ของเดิมไปด้วย | `reconcileProfitLoss(limit)` เดิมส่ง**เฉพาะ entries ในรอบ**ไปปันรายได้ — บรรทัดที่ล็อตคร่อม limit จะได้รายได้เต็มบรรทัดสองรอบ · ตอนนี้โหลดทุกล็อตของบรรทัดใหม่ภายใต้ล็อก · และไม่มีอะไรกันสองทางเขียนบรรทัดเดียวกันพร้อมกัน (จะชน `uq_profit_loss_records_cogs_entry` แล้ว 409 ทั้งรอบ) |
| ข้อจำกัด (จดไว้ใน srs-p5 `#p5-pl-timing`) | บรรทัดที่ถูกคืน**ก่อน** price ไม่มีแถว RETURN — แถว SALE เป็นส่วนที่เหลือแล้ว รายงานขายนับบรรทัดคืนนั้นใน `uncosted_return_line_count` และกำไรฝั่งขายของบรรทัดสูงไปเท่ากำไรของส่วนที่คืน · หลัง BE-25 เกิดได้เฉพาะคืนภายในไม่กี่วินาทีหลังขาย หรือขณะ finance-bc ล่ม · bundle: `returned_stock_qty` นับใบคืนตั้งแต่จอง (`PROCESSING`) ถ้า price ตรงช่วงก่อน event คืนต้นทุนถึง รายได้จะต่ำไปเล็กน้อย · ใบส่งของไม่ส่ง `returned_qty` (price ตอนตัดสต็อกเสมอ) · race ที่เหลือ: `stock.deducted` ถามรายได้ (null) ก่อน commit บิล แต่เขียน COGS หลัง RPC สแกนไปแล้ว → cron รับ (≤ 5 นาที) |
| smoke | ใหม่ `finance-bc/pos-sale-profit-loss-timing` — ขายบิล 1 ใบ ไม่เรียก reconcile → แถว SALE มาเองภายใน 15 วินาที (บนเครื่อง 3.3 วินาที) ทุก COGS entry มีคู่ รายได้ = `net_amount` และ `profit.calculated` ออก**ครั้งเดียว** · `sales-bc/sales-report-returns` **ลบขั้น reconcile ชั่วคราวของ BE-24** แล้วบังคับว่าแถว SALE ต้องมาก่อนรับคืน และแถว RETURN ต้องตามมา (เดิมข้ามได้ถ้าไม่มี SALE) · smoke อื่นที่ยังเรียก reconcile (`profit-calculated-document-id`, `customer-optional`) ไม่ได้แตะ — เป็น no-op แล้ว |
| trap ที่เจอ | `@nestjs/schedule` 12 เป็น ESM — spec ที่ import `*-jobs.controller.ts` ตายด้วย `Unexpected token 'export'` (ยังไม่เคยมี spec ของ jobs controller) → `jest.mock('@nestjs/schedule', () => ({ Cron: () => () => undefined }))` ใน spec (`cogs-jobs.controller.spec.ts`) · fixture ใน `cogs.service.spec.ts` ใช้ `revenue.qty` ไม่ตรงกับ Σ allocation (10 vs 3) — สูตรตามจำนวนที่เหลือจึงใช้เฉพาะทาง price ทีหลัง ไม่ใช้ตอนรับ `stock.deducted` |
| หลัง deploy (สำคัญ) | (1) นับค้างก่อน: `POST /finance-bc/v1/profit-loss-reconciliations` ตอบ `still_pending` — จดตัวเลขลงท้ายใบงาน BE-25 (2) เรียกซ้ำจน `still_pending = 0` (หรือรอ cron ~200 entries / 5 นาที) = backfill บิล POS ตั้งแต่ 2026-09-20 พร้อม `profit.calculated` ให้ report-bc · ต้อง deploy โค้ดนี้ก่อน (สูตรใหม่) ไม่งั้นบรรทัดที่เคยรับคืนจะได้รายได้เต็มบรรทัด (3) แจ้งผู้ใช้ว่ากำไรขั้นต้น POS ย้อนหลังจะ "เพิ่มขึ้น" — คือตัวเลขที่ขาดมาตลอด ไม่ใช่บั๊กใหม่ |
| ไม่ทำ (ตามใบงาน) | outbox ใน sales-bc (ทาง ค.) · report-bc หักการคืน/void ใน read model · BE-18a ต่อยอดได้แล้ว (มีแถว SALE เสมอ) |

### 2026-11-21 · Primary key ทุกตารางเป็น UUID v7 (`uuidv7()` ของ PostgreSQL 18) ✅ **migrate 7 DB บน dev · `pnpm verify` ครบ 6 ขั้นเขียวทั้ง 7 BC (auth · iam · inventory · supplier · sales · finance · report) + storage 5 ขั้น (ไม่มีไฟล์ smoke) · push ขึ้น main**

| | |
|---|---|
| ทำไม | ผู้ใช้สั่ง 2026-11-21 — v7 เรียงตามเวลา แทรก B-tree ของ PK ต่อท้ายแทนการกระจายแบบสุ่มของ v4 · migration `EnableUuidV7Extension` (erp_iam / erp_auth) ชื่อชวนเข้าใจผิด — มันแค่ `CREATE EXTENSION pgcrypto` ไม่เคยมีการใช้ v7 จริง |
| entity | `BaseEntity.id` จาก `@PrimaryGeneratedColumn('uuid')` (= `DEFAULT uuid_generate_v4()`) เป็น `@PrimaryColumn({ type: 'uuid', default: () => 'uuidv7()', comment: 'รหัสอ้างอิงหลัก' })` · **สร้าง id ใน DB ไม่ใช่ใน Node** — `insert().values()` และ raw SQL (seeders) ข้าม `@BeforeInsert` แล้วจะชน NOT NULL · TypeORM อ่าน id กลับด้วย `RETURNING` เหมือนเดิม · TypeORM อ่าน `uuidv7()` เป็น default ธรรมดา (นับเป็น "generated" แค่ `gen_random_uuid()`/`uuid_generate_v*()`) จึงไม่มี diff วนซ้ำหลัง migrate |
| migration | `UseUuidV7PrimaryKeys` ทั้ง 7 DB (auth 5 ตาราง · iam 12 · inventory 42 · supplier 10 · sales 25 · finance 42 · report 12) — generate แล้วใช้ตามที่ generator ออกมา **ไม่แก้ SQL** (ผู้ใช้ตัดสิน 2026-11-21) รวม FK drop/re-add และ enum rebuild ด้านล่าง · `down()` คืน `uuid_generate_v4()` |
| id ที่สร้างฝั่งแอป | เปลี่ยนเป็น `v7()` จาก `uuid` เฉพาะ PK ที่ต้องรู้ก่อน insert: `products.service.ts` (id สินค้า ใช้เป็น path รูปใน storage) · `print-templates.service.ts` (id แม่แบบ ใช้เป็น path ไฟล์) · `pos-sales.service.ts` (id บรรทัดบิล = idempotency key ของการตัดสต็อก + rekey) · `pos-returns.service.ts` (id บรรทัดรับคืน) · `delivery-notes.service.ts` (rekey บรรทัด) · seeders 15 ไฟล์ · **คงไว้ที่ v4**: `jti` ของ auth, `journal_id` ของ GL (ไม่ใช่ PK), `id` ใน response ของการพิมพ์, ชื่อไฟล์/object key, trace/span id |
| DTO ที่ล็อก v4 | **7 DTO ใช้ `@IsUUID('4')` ซึ่งปฏิเสธ id v7 ทุกตัวด้วย 400** — เจอจาก smoke `master-data-delete-guards` (`generate-variants`: "each value in value_ids must be a UUID") · แก้เป็น `@IsUUID('all', …)` / `@IsUUID()` เหมือนอีก 138 จุด: `set-credential` (auth) · `attach-policy` / `assign-role` / `set-statements` / `attach-access-key-policy` (iam) · `generate-variants` (inventory) · `replace-document-type-footer-notes` (report) · ไม่แก้ก่อน deploy = ผูก role/policy/สิทธิ์ให้ user ใหม่ไม่ได้ · smoke ใหม่ `iam/uuid-v7-ids` (role + policy ใหม่ได้ id v7 แล้ว `PUT /roles/:id/policies` ด้วย id v7 → 204) · `ParseUuidParamPipe` ใช้ `isUUID(value)` ไม่ระบุเวอร์ชันอยู่แล้ว |
| **ต้องมี PostgreSQL 18+** | `uuidv7()` เป็น built-in ของ PG 18 — dev/prod เป็น 18.4 และ `infra-erp/docker-compose.yml` ใช้ `postgres:18` อยู่แล้ว · CI ไม่มี Postgres จึงไม่กระทบ · installer ต้องเช็กเวอร์ชันก่อน migrate |
| ข้อมูลเดิม | id v4 ที่มีอยู่ใช้ได้เหมือนเดิม (คอลัมน์ยังเป็น `uuid`) — แค่แถวใหม่ได้ v7 · migration เก่ายังเรียก `uuid_generate_v4()` ตอน `CREATE TABLE` **database ใหม่จึงยังต้องมี extension `uuid-ossp`** |
| หลักฐาน | ทุกแถวที่สร้างหลัง migrate ใน 7 DB เป็น v7 (ตัวอักษร hex ตัวที่ 13 = `7`) รวม id ที่แอปสร้างเอง (`pos_return_items`, สินค้า): auth 84 · iam 16 · inventory 1494 · supplier 72 · sales 654 · finance 3564 · report 386 แถว **ไม่มี v4 สักแถว** · smoke ใหม่ `iam/uuid-v7-ids` ผ่าน |
| fixture บน dev (ผู้ใช้อนุมัติ 2026-11-21) | DB dev ว่างหลังล้าง 2026-11-20 ทำให้ smoke ที่ "ยืมเอกสาร" แดง 23 suite ใน 5 BC — สร้างผ่าน API จริง (ไม่ insert ตรง) และ**ทิ้งไว้ให้ smoke ยืม**: ผู้ขาย `FIXTURE-S-MWQ5F3JU` · `PO-2026-00007` (approve + send) → `GRN-2026-00001` SUBMITTED (60 × 150 + 40 × 120) → `APINV-2026-00001` SUBMITTED · ลูกค้า `FIXTURE-C-MWQ5FI6S` · `QT-2026-00007` APPROVED → `SO-2026-00001` → `DN-2026-00001` SUBMITTED (ออก `INV-2026-00019` อัตโนมัติ) · คุณลักษณะ `FIXTURE ขนาด …` + ค่า เล็ก/ใหญ่ · ลงทะเบียน `print_templates` + `document_types` `pos_credit_note` (receipt-adjustment.html, A4) และ `pos_credit_note_slip` (pos-credit-note-slip.html, Roll80) ตาม `_README.md` — งานหลัง deploy ข้อ (3) ของ BE-07 จึงเสร็จแล้วบน DB นี้ |
| verify บนเครื่องที่มี installer รันอยู่ | installer build ยึดพอร์ต 3001–3008 → รัน verify ด้วย `*_MODULE_HTTP_PORT=1300x` / `*_MODULE_MICROSERVICE_PORT=1400x` (ดู trap ข้อ 3 ด้านล่าง) |
| trap ที่เจอ | (1) **เปลี่ยนแค่ default ของ PK ทำให้ TypeORM drop + re-add ทุก FK ที่ชี้มาที่คอลัมน์นั้น** (`RdbmsSchemaBuilder.updateExistColumns()` ทำกับทุกคอลัมน์ที่ "เปลี่ยน" ไม่ว่าเปลี่ยนอะไร) — รอบนี้ 130 FK · เทียบกับ `pg_get_constraintdef` แล้วนิยามตรงกันทุกตัว (ต่างแค่ลำดับ `ON DELETE`/`ON UPDATE` ใน iam 4 ตัว) · ไม่เปลี่ยน schema แต่ต้อง lock + validate FK ใหม่ทุกตัวตอน migrate (2) generator ของ sales / finance **ยัง rebuild `customers_branch_type_enum` / `receipts_customer_branch_type_enum` ทุกครั้ง** ทั้งที่ค่าใน DB ตรงแล้ว (`{head_office, branch}`) — `DecimalQuantities` / `AddDeliveryNoteInvoicing` / `PosPartialReturn` ตัดบรรทัดเหล่านี้ทิ้งด้วยมือ รอบนี้ปล่อยไว้ (no-op แต่ rewrite ตาราง `customers` / `receipts`) · ต้นเหตุใน entity ยังไม่แก้ — issue #47 (`iotechsoft-company/erp-api`) — ลบ `enumName` ที่ซ้ำกับชื่อ default ออกจาก entity ทั้งสอง (3) `pnpm verify` **adopt service ที่รันอยู่แล้วบนพอร์ตเดียวกัน** แม้เป็นของโปรเจกต์อื่น (installer build รันอยู่บน 3001–3008 ต่อ DB อื่น → login 401) — override `*_MODULE_HTTP_PORT` / `*_MODULE_MICROSERVICE_PORT` ใน shell ได้ เพราะ `loadEnv()` ให้ `process.env` ทับ `.env` |

### 2026-11-20 · หักยอดรับคืน POS ในรายงานขาย + P&L ของการรับคืน (BE-24, `feat/be-24-pos-return-report` จาก main) ✅ **`pnpm verify` ครบ 6 ขั้นบน local ทั้ง finance-bc และ sales-bc**

| | |
|---|---|
| ผู้ใช้ตัดสิน (2026-11-20) | (1) หักยอดคืน ณ **วันที่ใบรับคืน** (วันที่ใบลดหนี้ = งวด ภ.พ.30) ไม่ย้อนไปวันขาย (2) **เพิ่มฟิลด์ใหม่** ไม่เปลี่ยนความหมายฟิลด์เดิม (ไม่ breaking ต่อ FE-19) (3) P&L **เขียนแถวแยก** เก็บประวัติไว้ในตาราง ไม่แก้แถวขาย (4) BE-07 deploy แล้ว — ไม่ได้ตัดสินเรื่อง backfill ชัด ทำแบบ BE-13: แก้โค้ด ไม่ซ่อมข้อมูลเก่า (ดูแถว "ข้อมูลเก่า") |
| เจอระหว่างทำ (ใบงานเขียนไว้ไม่ครบ) | ก่อน BE-24 ตอนรับคืน finance-bc ลดแค่ `cogs_entries` — `profit_loss_records` (ที่รายงานขายใช้คิดต้นทุน) **ไม่ลดทั้งรายได้และต้นทุน** เมื่อคืนบางส่วนในล็อต และ **ถูก CASCADE ลบทั้งแถว** เมื่อคืนครบล็อต · ยกเลิกใบคืนที่สร้างแถว COGS ใหม่ทำให้ reconcile เขียน SALE ซ้ำด้วยรายได้เต็มบรรทัด |
| finance-bc | `profit_loss_records.record_type` (`SALE` / `RETURN` / `RETURN_CANCEL`) + `source_doc_id` (บรรทัดใบรับคืน) · `cogs_entry_id` nullable, FK `ON DELETE SET NULL` · `handleSalesReturnReceived` เขียนแถว RETURN (รายได้ที่ล็อตยังเหลือ × qty คืน ÷ qty ที่ยังรับรู้ · คืนครบ = หักที่เหลือทั้งหมด) · `handleSalesReturnReversed` เขียนแถวกลับเครื่องหมาย + ผูกแถว SALE กลับเข้าแถว COGS ที่สร้างใหม่ · `handleStockDeductionReversed` ลบแถว P&L ของบรรทัดตรง ๆ (แทน cascade) · `SumBySaleLines` นับเฉพาะ SALE · RPC ใหม่ `SumByReturnLines` · ใช้ร่วมกับรับคืนใบส่งของด้วย (handler เดียวกัน) |
| sales-bc | `PosReturnsService.findSalesReportReturns()` (`pos-return-report-queries.util.ts`) · `PosReturnModule` export service · รายงานขายทุก roll-up เพิ่ม `return_count`, `returned_total/net/vat_amount`, `returned_cogs_amount`, `returned_gross_profit`, `uncosted_return_line_count`, `after_returns_total/net/vat_amount`, `after_returns_gross_profit` · `/products` เพิ่ม `returned_qty` · `/payment-methods` เพิ่ม `refund_count`, `refunded_amount`, `after_refunds_amount` · ใบคืนจัดใต้ลูกค้า/ผู้ขายของบิล (`created_by` filter = ผู้ขายของบิล) |
| migration | `erp_finance` `AddProfitLossRecordReturnRows` (generate แล้วตัด enum `receipts_customer_branch_type` ที่ generator พ่วงมา — drift เดิม · `down()` ลบแถวที่รูปแบบเดิมเก็บไม่ได้ก่อน `SET NOT NULL`) · ไม่มี permission ใหม่ · ไม่มี migration ฝั่ง sales |
| test | unit sales-bc +7 (คืนข้ามงวด, ผลรวม roll-up, ลูกค้า/สินค้าที่มีแต่รับคืน, finance ไม่ตอบ → null, คืนเงินตามวิธี) · finance-bc +9 (แถว RETURN/RETURN_CANCEL, คืนครบลงตัว, ไม่มี SALE ไม่เขียน, ผูกแถวกลับ, void ลบ P&L, RPC ใหม่) · smoke ใหม่ `sales-bc/sales-report-returns` (ขาย 214 คืน 107 → returned +107 / after_returns +107 · roll-up รวมตรง · คืนเงินสดถึง payment-methods · P&L SALE 200 → RETURN −100 → ยกเลิกกลับ 200 · ใบที่ยกเลิกหลุดจากรายงาน) · ขยาย `finance-bc/sale-line-profit` (นับ SALE เท่านั้น + ต้นทุนรับคืนตรง DB) |
| หลัง deploy | (1) migrate `erp_finance` **ก่อนหรือพร้อม** sales-bc (sales-bc เรียก RPC ใหม่ — finance เก่าไม่ตอบ = ต้นทุนรับคืนเป็น `null` ยอดเงินยังแสดง) (2) แจ้ง frontend: ฟิลด์ใหม่ทั้งหมดเพิ่มเฉย ๆ ฟิลด์เดิมไม่เปลี่ยน — ยังไม่มีใบ FE |
| ข้อมูลเก่า (ไม่ซ่อม) | ใบรับคืน (POS และใบส่งของ) ที่ประมวลผลก่อน deploy BE-24 ไม่มีแถว RETURN และแถว SALE ค้างเต็มยอดหรือถูกลบไปแล้ว → รายงานนับบรรทัดเหล่านั้นใน `uncosted_return_line_count` และกำไรของบรรทัดขายเดิมอาจสูง/ต่ำผิด · ยอดเงินรับคืน (`returned_*_amount`) ถูกต้องเพราะอ่านจาก `pos_returns` ตรง |
| ยังไม่ทำ / ข้อสังเกต | ใบรับคืนของใบส่งของ (`sales_returns`) ยังไม่หักในรายงานขาย (นอกขอบเขต) · report-bc `sales_summaries` / `profit_by_lots` บวกจาก `profit.calculated` อย่างเดียว ไม่หักทั้งการคืนและการ void (มีมาก่อน) · ล็อตที่ SALE ยังรอ reconcile ตอนรับคืนจะไม่ได้แถว RETURN แล้ว reconcile ภายหลังจะใส่รายได้เต็มบรรทัดเทียบต้นทุนที่ลดแล้ว (edge case) |
| trap ที่เจอ | **POS ตัดสต็อกก่อนบิลเป็น `COMPLETED`** → ถ้า `stock.deducted` ถึงก่อน (relay ทุก 5 วินาที — สุ่มต่อบิล) `GetSaleRevenue` ตอบ null → แถว SALE รอ `POST /profit-loss-reconciliations` ซึ่งไม่มีตัวเรียกอัตโนมัติตั้งแต่ POS เปิด (2026-09-20) → กำไร POS ในรายงานขายและ read model ของ report-bc ขาดไปบางบิล · **ใบงาน BE-25** (ทำต่อทันทีหลัง BE-24 ก่อน BE-18a) · smoke ใบนี้ reconcile เองชั่วคราว (✅ BE-25 2026-11-22 ลบออกแล้ว — แถว SALE มาเอง) · `POST /pos-returns/:id/cancel` ตอบ 200 ไม่ใช่ 201 · frontend dev server จับ port 3001 → รัน verify ด้วย `AUTH_MODULE_HTTP_PORT=3011` |

### 2026-11-20 · รับคืนสินค้าบางส่วนจากบิล POS + ใบลดหนี้ + คืนเงิน (BE-07, `feat/be-07-pos-partial-return` จาก main) ✅ **`pnpm verify` ครบ 6 ขั้นทั้ง 4 BC บน local (sales-bc · finance-bc · inventory-bc · report-bc)**

| | |
|---|---|
| ผู้ใช้ตัดสิน (2026-11-20) | คืนเงินบิลขาจร = ให้ `customer_refunds.customer_id` เป็น null ได้ · ยิงซ้ำ = จองแถว `PROCESSING` ก่อน + `Idempotency-Key` · บิลขายเชื่อ = ใบลดหนี้ลดหนี้ก่อน คืนเงินเฉพาะส่วนเกิน · หักยอดคืนในรายงานขาย/P&L แยกเป็นใบงานใหม่ (BE-24) |
| sales-bc | โมดูลใหม่ `pos-return` (`pos_returns` + `pos_return_items` + counter `PRT-YYYY-#####`) · `PosSalesService.loadLockedForReturn()` / `applyReturnDelta()` (โมดูลรับคืน import `PosSaleModule` ทางเดียว) · `pos_sale_items.returned_stock_qty`, `pos_sales.return_status`/`returned_amount` · void guard 409 `POS_SALE_HAS_RETURNS` · พิมพ์ใบลดหนี้ผ่าน report-bc |
| inventory-bc | `ConfirmSalesReturn` รับ `issue_source_doc_type` (`DELIVERY` ค่าเดิม / `POS_SALE`) หาล็อตจาก movement ของการตัดนั้น · คอลัมน์ `sales_return_receipts.issue_source_doc_type` · ปฏิเสธเมื่อการตัดถูก reverse แล้ว (`DeliveryIssuesService.isIssueStandingLocked` ล็อกแถวเดียวกับ `reverseDelivery`) |
| finance-bc | RPC `PosSaleResources.RecordReturn` / `CancelReturn` ใน facade `PosSaleOperationsService` (import `CustomerCreditModule` ทางเดียว) · `receipts.pos_return_id` (unique partial) · `customer_refunds.customer_id` nullable · `CustomerRefundsService.refundCreditNoteSurplus()` · COGS ใช้ handler `sales_return.received` เดิม (keyed ด้วย `sale_id` = line id อยู่แล้ว) |
| report-bc | แม่แบบใหม่ `pos-credit-note-slip.html` (Roll80) · A4 ใช้ `receipt-adjustment.html` |
| migration | `erp_sales` / `erp_inventory` / `erp_finance` `PosPartialReturn` (generate แล้วตัด enum `customers_branch_type`/`receipts_customer_branch_type` ที่ generator พ่วงมา — drift เดิม) · สิทธิ์ใหม่ `pos_return:create|view|cancel|print` (grant role อื่นรอบ deploy ถัดไป ตามกฎ deploy-order) |
| test | unit sales-bc 19 (คำนวณยอด/เศษ, claim/process/ชดเชย/ยิงซ้ำ/ยกเลิก, mapper ใบพิมพ์) + void guard · finance-bc 7 (`recordReturn`/`cancelReturn`) · inventory-bc 4 · smoke ใหม่ `sales-bc/pos-returns` (ขาย 1 หน่วย ×4 คืน 1 → partial, replay ได้ใบเดิม, คืนเกิน 400, void 409, คืนอีก 3 → full ยอดใบลดหนี้รวม = บิล, ยกเลิกทั้งสอง → none) · `finance-bc/pos-return-credit-note` (ใบลดหนี้ + ใบคืนเงินลง GL และกลับรายการ) · `inventory-bc/pos-return-lots` (ล็อต/ต้นทุนเดิม) · `report-bc/pos-credit-note-print` (A4 + สลิป ครบ §86/10 — ดู PDF ด้วยตาแล้ว) |
| หลัง deploy | (1) migrate 3 DB (2) `permissions:sync` แล้ว grant `pos_return:*` ให้ role อื่น — ✅ 2026-11-25 `GrantPosCloseoutPermissionsToHolders` (ผู้ถือ `pos_sale:void`) (3) ลงทะเบียน document type `pos_credit_note` (แม่แบบจาก `receipt-adjustment.html`, A4) และ `pos_credit_note_slip` (`pos-credit-note-slip.html`, Roll80) — ✅ ตรวจแล้ว 2026-11-25 มีบน env ที่ deploy ตั้งแต่ 2026-11-21 (4) แจ้ง FE-11 |
| ยังไม่ทำ / ข้อสังเกต | ~~หักยอดรับคืนในรายงานขาย + รายได้ P&L (BE-24)~~ ✅ 2026-11-20 (หัวข้อด้านบน) · ใบลดหนี้ของบิลขาจรไม่มีชื่อผู้ซื้อถ้าไม่กรอก — รอนักบัญชียืนยัน (REF §7) · บรรทัดใบลดหนี้ใน finance-bc เป็น qty 1 × ยอดคืน (ยอดตามสัดส่วนของบรรทัดที่มีส่วนลด ไม่ลงตัวเป็นราคาต่อหน่วย) จำนวนจริงอยู่ที่ `pos_return_items` และใบพิมพ์ของ sales-bc · ช่วงสั้นมากที่ void กับรับคืนยิงพร้อมกันยังเหลือเคส void ผ่านการตรวจก่อนรับคืนจองแถว แล้วรับคืนเครดิตก่อน void reverse (สองฝั่งล็อกแถวการตัดเดียวกันแล้ว แต่ `reverseDelivery` ยังไม่ดูใบรับคืน) |
| trap ที่เจอ | (1) MinIO หายจาก Docker บนเครื่อง dev และ `minio/minio` ทั้ง Docker Hub/quay ดึงไม่ได้แล้ว — ใช้ `cgr.dev/chainguard/minio` แทน แม่แบบทุกแถวต้องอัปโหลดใหม่ และ `PUT` ที่ hash เดิมไม่อัปโหลด object ซ้ำ ต้องวางไฟล์ลง `html_path` เอง (2) เทียบ `created_at` ด้วยค่า Date จาก JS (ms) กับ Postgres (µs) ทำให้แถวตัวเองหลุด — เทียบใน SQL |

### 2026-11-20 · หมายเหตุท้ายใบ ตั้งค่าได้ต่อประเภทเอกสาร (BE-21, `feat/be-21-document-footer-note` จาก main) ✅ **`pnpm verify report-bc` ครบ 6 ขั้นบน local**

| | รายละเอียด |
|---|---|
| ทำไม | requirement 2026-11-18 ข้อ 13 — หมายเหตุหลายบรรทัด เลือกได้ว่าใบไหนแสดงอันไหน · ตัดสิน 2026-11-20: **ทางเลือก ก.** ตารางหมายเหตุ + ตารางเชื่อมหลายต่อหลาย (ไม่ใช่คอลัมน์บน `document_types`) |
| report-bc | โมดูลใหม่ `document-footer-note`: `document_footer_notes` (`name`, `content_th/en`, `is_active`) + `document_type_footer_notes` (`sort_order`) · CRUD `/footer-notes` · `GET`/`PUT /document-types/:id/footer-notes` (แทนทั้งชุด, hard delete ลิงก์เก่าแบบ `payment_schedules`) · `DocumentPrintsService` ใส่ `footer_note` เอง (server ทับค่าที่ผู้เรียกส่ง) ตามภาษา — en ไม่มีใช้ไทย · หมายเหตุ inactive/ลบแล้วไม่พิมพ์ |
| แม่แบบ | 15 ไฟล์ (ทุกใบที่มีบรรทัด BE-17 รวม slip) แถบ `.doc-footer-note` `white-space: pre-line` + `:empty` ซ่อน · A4 ใน summary band เหนือช่องลงนาม · slip เหนือ issued-line · ชื่อ class ไม่ใช่ `.footer-note` เพราะ slip ใช้ชื่อนั้นกับ "ขอบคุณที่ใช้บริการ" อยู่แล้ว · `_README.md` อัปเดต |
| migration / สิทธิ์ | `erp_report` `AddDocumentFooterNotes` (generate จาก entity สร้าง 2 ตาราง + FK + partial unique) · สิทธิ์ใหม่ `document_footer_note:create|read|update|delete|assign` + UI `page:view_document_footer_note_settings` · superadmin ได้จาก `permissions:sync` · **ไม่มี grant migration รอบนี้** (กฎ deploy-order: ship สิทธิ์ก่อน grant รอบถัดไป) |
| test | report-bc unit ใหม่ 8 (compose ลำดับ/ภาษา/inactive, replace/400/404) + print 3 · **`apps/report-bc/jest.config.js` เดิมไม่รัน `test/unit/**` เลย** (regex แค่ `src/`) — แก้ให้เหมือน BC อื่น (+ stub `@scalar` + `@apps/*`) ทำให้ spec เดิม 5 ไฟล์ที่ไม่เคยรันได้รันและผ่าน · smoke ใหม่ `report-bc/document-footer-notes` (สร้าง 2 หมายเหตุ → PUT ผูกกับประเภทของใบเสนอราคา → พิมพ์ใบเสนอราคา/ใบสั่งขาย/en/inactive → คืนค่าเดิม) · ทดลอง render PDF ผ่าน Gotenberg: ขึ้นบรรทัดถูก `<b>` พิมพ์เป็นตัวอักษร |
| trap ที่จ่ายไป | heredoc python ที่มีภาษาไทยยาวพัง "Non-UTF-8" — เขียนไฟล์ด้วย Write แล้ว `python3 -I` · report-bc unit "ผ่าน" มาตลอดเพราะรันแค่ 1 suite |
| หลัง deploy | 1) migration `erp_report` รันเอง · 2) อัปโหลดแม่แบบ 15 ไฟล์ด้วย `PUT /print-templates/:id` (ดู `_README.md` ก่อนทับแถวที่ลูกค้าแก้) · 3) grant สิทธิ์ `document_footer_note:*` + หน้า UI ให้ role อื่นด้วย migration ในรอบ deploy ถัดไป — ✅ 2026-11-25 `GrantPosCloseoutPermissionsToHolders` (ผู้ถือ `report:document_type_update`) · แจ้ง FE-30 |

### 2026-11-20 · คอลัมน์สินค้าเสีย/ไม่เสียภาษี + สรุปยอดสองกลุ่ม ในใบพิมพ์ (BE-20, `feat/be-20-print-vat-column` จาก main)

| | รายละเอียด |
|---|---|
| ทำไม | requirement 2026-11-18 ข้อ 9, 10 · ตัดสิน 2026-11-20: สรุป **2 บรรทัด** (DB เก็บ 3 ถังเหมือนเดิม) · คอลัมน์ `7%` / `0%` / `ยกเว้น` · ใบส่งของคอลัมน์อย่างเดียว · ใบรับคืนเก็บ VAT ครบ · รายงานขายส่งยอดสองกลุ่มด้วย |
| libs/common | `vat-group-print.util.ts` — `toVatLabelPrintParams()` (อัตราจาก snapshot ของบรรทัด, standard อัตรา 0 = ว่าง) + `toVatGroupPrintParams()` (ถังใด null = `-`) · ย้าย `prorateVatLine` / `summarizeProratedVat` (เดิม `summarizePurchaseVat`) จาก inventory-bc มา `prorated-vat.util.ts` เพราะ sales-bc ใช้ด้วย |
| sales-bc | `pos_sales` ถังสามช่อง (ผลรวม `line_total` ตาม `vat_treatment` ที่ finance-bc คืน · null ระหว่าง HELD/COMPLETING) เขียนตอน create / complete / resolve และตอน line-VAT backfill · `sales_returns`/`sales_return_items` VAT เพื่อแสดง ปันจาก `delivery_note_items` · รายงานขาย `taxable_amount`/`non_taxable_amount` บน summary/periods/customers/staff · mapper ใบเสนอราคา/ใบสั่งขาย/ใบส่งของ/ใบรับคืน |
| finance-bc · supplier-bc · inventory-bc | mapper ใบเสร็จ (ทุกแบบรวม slip), AP invoice, ใบสั่งซื้อ, ใบรับสินค้า, ใบคืนสินค้า ส่ง `row.vat_label` + `taxable_amount`/`non_taxable_amount` (ไม่มี schema ใหม่ — ถังมีอยู่แล้ว) |
| report-bc | แม่แบบ 11 ไฟล์ A4 เพิ่มคอลัมน์ `.c-vat` (ใบส่งของคอลัมน์อย่างเดียว) + 2 แถวสรุป · `receipt-slip.html` 2 แถวสรุป · `_README.md` อัปเดต |
| migration | `erp_sales` `SalesVatBuckets` — generate จาก entity (ตัด noise `customers_branch_type_enum` ของเครื่องนี้ออก) + backfill ข้อมูลในไฟล์เดียวกัน (SQL ข้อมูลล้วน อ่านแค่ตารางใน `erp_sales`): ใบรับคืนจากใบส่งของ, `pos_sales` จากบรรทัด · local: บิล POS 1,102 ใบได้ถัง ผลรวมเท่ากับ `net_amount` พอดี · ไม่มี permission ใหม่ |
| test | libs/common +9 (label/group) · sales-bc +8 (ถัง POS 3, ใบรับคืนปัน VAT 2, รายงาน 1, print 4 ไฟล์) · finance/supplier/inventory print spec อัปเดต · smoke ใหม่ `sales-bc/sales-vat-groups` (SO → ส่งของ → ใบกำกับ → ใบรับคืน DRAFT → พิมพ์ทุกใบ → รายงาน → ถัง POS) · เติม assertion ใน print smoke เดิม 5 ไฟล์ |
| trap ที่จ่ายไป | `"0%"` บน standard ของใบที่ไม่คิด VAT อ่านเป็นอัตราศูนย์ (ม.80/1) ทั้งที่ไม่ใช่ → พิมพ์ว่าง · ใบรับคืนบน DB local อ้างใบส่งของก่อน BE-09 ทั้งหมด (ไม่มี `vat_base`) → ได้ null ถูกต้อง smoke ต้องสร้างใบส่งของเอง |
| หลัง deploy | 1) migration `erp_sales` รันเอง (backfill อยู่ในตัว) · 2) บิล POS ที่ยังไม่มี VAT รายบรรทัด: `POST /sales-bc/v1/pos-sale-line-vat-backfills` จน `remaining = 0` (เติมถังหัวบิลให้ด้วย) · 3) อัปโหลดแม่แบบ 12 ไฟล์ด้วย `PUT /print-templates/:id` (ดู `_README.md` ก่อนทับแถวที่ลูกค้าแก้) · 4) ถ้าจะแสดงยอดสองกลุ่มในหน้ารายงานขาย ต้องเปิดใบ frontend |

### 2026-11-19 · VAT ในใบสั่งซื้อ / ใบรับสินค้า / ใบคืนสินค้า — เก็บค่า + พิมพ์ (BE-19, `feat/be-19-purchase-vat` จาก main) ✅ **`pnpm verify` ครบ 6 ขั้น supplier-bc · inventory-bc · report-bc บน local**

| | รายละเอียด |
|---|---|
| ทำไม | requirement 2026-11-18 ข้อ 8 — ผู้ใช้ต้องการเห็น VAT ในใบพิมพ์และหน้าจอจัดซื้อ (กลับข้อตัดสินใจเดิม "PO ไม่มีภาษี") · ตัดสิน 2026-11-19: `total` คงความหมายเดิม + คอลัมน์ใหม่ · backfill แบบ endpoint (BE-09a) · finance-bc ไม่ตอบตอนสร้าง/แก้ = 0% |
| supplier-bc | PO บรรทัด `vat_treatment/vat_rate/vat_base/vat_amount/line_total_incl_vat` · หัวใบ `vat_rate/net_amount/total_*_vat_price/vat_amount/total_incl_vat` + `raw_*` (ทั้งหมด nullable = ยังไม่ backfill) · `TaxConfigsProxyService` ใหม่ (RPC `ResolveEffectiveRate`) · `applyPurchaseOrderVat()` ใช้ `vat.util.ts` ชุดเดียวกับใบเสนอราคา · update คิดใหม่ทุกครั้ง เขียนเฉพาะบรรทัดที่ VAT เปลี่ยน · `POST /purchase-order-vat-backfills` (`purchase_order:backfill_vat`) · รายงานจัดซื้อเพิ่ม `net_amount/vat_amount` (ใบยังไม่ backfill: net = total, VAT 0) |
| inventory-bc | ใบรับ/ใบคืน บรรทัด + หัวใบ (ไม่มี raw) · ใบรับปันจากบรรทัด PO ตามจำนวนที่รับ + snapshot `is_vat_included` (คอลัมน์ที่สืบทอดมาแต่เดิมไม่ได้ใช้) · ใบคืนปันจากบรรทัดใบรับ · `POST /purchase-vat-backfills` (`purchase_vat:backfill`) ทำใบรับก่อนแล้วใบคืน |
| libs/common | `IPurchaseVatLine`, `IPurchaseVatHeader`, `toPurchaseVatPrintParams()` (แถวสรุป + หมายเหตุ "ไม่ใช่ภาษีซื้อ" — ใช้ร่วมสามใบ) |
| report-bc | แม่แบบ `purchase-order.html` / `goods-receipt.html` / `purchase-return.html`: ยอดก่อนภาษี / VAT / รวมทั้งสิ้น + `vat_note_th/en` · `_README.md` อัปเดต |
| migration / สิทธิ์ | `erp_supplier` `AddPurchaseOrderVat` · `erp_inventory` `AddPurchaseDocumentVat` (generate จาก entity, เพิ่มคอลัมน์ nullable ล้วน) · สิทธิ์ใหม่ 2 ตัว superadmin ได้จาก `permissions:sync` (ไม่มี grant migration) |
| test | supplier-bc unit +11 (VAT ตอนสร้าง/ราคารวม VAT/exempt/0%, backfill 4 กรณี, print 2) · inventory-bc unit +8 (prorate util, backfill ใบรับ 4 + ใบคืน 2) · smoke ใหม่ `supplier-bc/purchase-order-vat` (สร้าง → PUT is_vat_included → พิมพ์ → รายงาน → backfill) · `inventory-bc/goods-receipt-vat` (PO → ใบรับ DRAFT ครึ่งหนึ่ง → VAT ครึ่งหนึ่ง → พิมพ์ → backfill) |
| trap ที่จ่ายไป | smoke เทียบตัวเลขบนใบพิมพ์ (ปัด 2 ตำแหน่ง) ด้วยค่าคลาด 4 ตำแหน่งแล้วแดง — ตัวเลขที่ format แล้วต้องเทียบด้วยค่าคลาด 0.005 · harness ของ unit test PO ต้องประกาศ mock ใหม่ในชนิด harness ด้วย ไม่งั้น `tsc -p tsconfig.json` ฟ้อง (verify ไม่ตรวจ spec) |
| หลัง deploy | 1) `POST /supplier-bc/v1/purchase-order-vat-backfills` จน `remaining = 0` · 2) `POST /inventory-bc/v1/purchase-vat-backfills` จนทั้งสองฝั่ง `remaining = 0` · 3) อัปโหลดแม่แบบสามไฟล์ด้วย `PUT /print-templates/:id` · 4) grant สิทธิ์ backfill ให้ role อื่นถ้าต้องการ (รอบ deploy ถัดไป) · แจ้ง FE-27 |

### 2026-11-19 · วันเวลาที่ทำรายการ + ผู้ทำรายการ บนใบพิมพ์ทุกใบ (BE-17, `feat/be-17-print-issued-at-by` จาก main) ✅ **`pnpm verify` ครบ 6 ขั้นทั้ง 5 BC บน local (report-bc · sales-bc · finance-bc · inventory-bc · supplier-bc) · smoke ใหม่พิมพ์จริง 15/18 ประเภท (3 ประเภทไม่มีแถวบน local)**

| | รายละเอียด |
|---|---|
| ทำไม | requirement 2026-11-18 ข้อ 5, 6 · ผู้ใช้ตัดสิน 2026-11-19: ใช้ `created_at`/`created_by` ทุกใบ · ประกอบที่ report-bc จุดเดียว · รวมใบสำคัญรับ/จ่าย ใบวางบิล เอกสารเครดิต · รูปแบบ `DD/MM/YYYY HH:mm` ปี พ.ศ. เมื่อ locale th · **เปลี่ยนหลัง merge (2026-11-19, ภาคต่อ `feat/be-17-print-timezone`): FE ส่ง `timezone` (IANA) ใน body ของคำสั่งพิมพ์ ไม่ผูกกับ `TIMEZONE` ของ server** — ไม่ส่ง = env `TIMEZONE` |
| libs/common | `IPrintDocumentRequest.issued_at` / `issued_by` (optional) · `formatBusinessDateTime(value, locale)` ใน `business-date.util.ts` |
| report-bc | `UsersProxyService` (iam `FindById`, cache 5 นาที, ไม่ throw: `full_name` → `username` → `''`) · `DocumentPrintsService` ถามชื่อ**ก่อน**เปิด transaction แล้ว merge `issued_at_display` / `issued_by_name` เป็นคีย์ของ server (BC ส่งทับไม่ได้) · แม่แบบ 15 ไฟล์: A4 บรรทัด `.ftr-issued` ใต้ท้ายกระดาษทั้งสอง page-footer band · สลิปหนึ่งบรรทัดก่อน "ขอบคุณ" |
| BC ที่พิมพ์ | 15 จุดเรียก `printDocument` ส่ง `issued_at: x.created_at, issued_by: x.created_by, timezone: dto.timezone` (sales 4 · supplier 1 · inventory 2 · finance 8) · DTO พิมพ์ 13 ตัวมี `timezone` + `@IsTimeZone()` (ผิด = 400) · report-bc ตรวจซ้ำด้วย `isKnownTimeZone()` แล้ว fallback เป็นเวลาธุรกิจ (caption ห้ามทำให้พิมพ์ไม่ได้) · ไม่ส่ง: งบการเงิน, ภ.พ.30, ทวิ 50 (ช่องว่าง) |
| migration / สิทธิ์ | ไม่มี · body/response ของ endpoint พิมพ์ไม่เปลี่ยน |
| test | libs/common +3 · report-bc +4 (พ.ศ./ค.ศ., ไม่ส่งไม่ถาม iam, BC ปลอมชื่อไม่ได้) · sales/finance/supplier ตรวจ payload `issued_at/issued_by` · smoke ใหม่ `report-bc/print-issued-caption` พิมพ์แถวล่าสุดของทุกประเภทผ่าน endpoint จริงแล้วเทียบ `document_prints.params` กับชื่อใน `erp_iam` · render-check PDF จริง (ใบเสนอราคา A4, สลิป, ใบสั่งซื้อ) |
| trap ที่จ่ายไป | **route แก้แม่แบบคือ `PUT /print-templates/:id` ไม่ใช่ `PATCH`** — `_README.md` และ api-workflow-guide (BE-12b) เขียน PATCH ซึ่งตอบ 404 (แก้แล้ว) · แม่แบบ `receipt-tax-invoice` บน local ยังเป็นรุ่นก่อน BE-14 (ไม่เคยอัปโหลด) — ก่อนทับให้เทียบกับต้นฉบับทุกรุ่นใน git ไม่ใช่แค่รุ่นล่าสุด · smoke `supplier-name-en-nullable` ใช้ `unit_cost: 100` ตายตัวจนแดงเมื่อ PO ล่าสุดเป็นสินค้าราคาอื่น — เปลี่ยนเป็นราคาของบรรทัดที่คัดลอกมา |
| ภาคต่อ timezone | libs/common +2 (นาฬิกาตาม timezone, `isKnownTimeZone`) · report-bc +2 (UTC, ชื่อไม่รู้จัก → เวลาธุรกิจ) · smoke: print smoke ของ 4 BC ส่ง `Mars/Olympus` → 400 · `print-issued-caption` พิมพ์ใบเสนอราคาด้วย `Asia/Tokyo` แล้วเทียบเวลาโตเกียว · แจ้ง FE ใบงาน FE-31 |
| หลัง deploy | อัปโหลดแม่แบบ 15 ไฟล์ (30 แถว `print_templates`) ด้วย `PUT` — แทนเฉพาะแถวที่ตรงกับต้นฉบับรุ่นใดรุ่นหนึ่งใน git · แถวที่ลูกค้าแก้เองให้ใส่บรรทัดเข้าไปแทนการทับ |

### 2026-11-19 · POS ขายเชื่อ: ตัดสต็อกทันที ใบกำกับเต็มรูป ตั้งลูกหนี้ (BE-16, `feat/be-16-pos-credit-sale` จาก main) ✅ **`pnpm verify sales-bc` + `pnpm verify finance-bc` ผ่านครบ 6 ขั้นบน local (smoke sales-bc 30/30 · finance-bc 28/28)**

| | รายละเอียด |
|---|---|
| ทำไม | requirement 2026-11-18 ข้อ 3 · ผู้ใช้ตัดสิน: ขายเชื่อ = วิธีชำระ `CREDIT` ของหน้า POS (2026-11-18) · ผสมกับวิธีอื่นได้เพื่อรับมัดจำ · วงเงินให้ตั้งค่า off/warn/block โดย warn = ถามก่อนแล้วยืนยัน · สิทธิ์ API ใหม่ (2026-11-19) |
| libs/common | `splitPosTenders` รู้จัก `is_credit`: CREDIT ≤ 1, ยอด = total − มัดจำ, มัดจำ < total, ไม่มีเงินทอน, `credit_amount` ในผล · error code ใหม่ 5 ตัว (`CREDIT_TENDER_INVALID`, `CREDIT_SALE_REQUIRES_FULL_TAX_INVOICE`, `CREDIT_SALE_FORBIDDEN`, `CREDIT_LIMIT_EXCEEDED`, `POS_SALE_INVOICE_STILL_COLLECTED`) · RPC ใหม่ `financeBc.posSale.findVoidBlockers` |
| sales-bc | `PosPaymentMethod.CREDIT` · `PosSaleCreditService` (สิทธิ์ `pos_sale:credit_sale` จาก session, ลูกค้า + FULL_TAX_INVOICE, วงเงินผ่าน `SalesOrdersService.describeCustomerCredit` ใหม่) ตรวจก่อนจอง Idempotency-Key/ก่อนตัดสต็อก · `GET /pos-sale-credit-checks` (ประกาศสิทธิ์ใหม่ให้ `permissions:sync` เห็น) · `pos_sales.credit_amount` + snapshot วงเงิน 3 คอลัมน์ · `sales_settings.pos_credit_limit_enforcement` (default warn) · void ถาม finance-bc ก่อนคืนของ · resolve-completion ยอมยอดค้าง = ยอด CREDIT · UI manifest `component:btn_pos_credit_sale` |
| finance-bc | `recordSale`: CREDIT ไม่ออก payment entry (มัดจำออกตามปกติ) + บังคับ FULL_TAX_INVOICE/ลูกค้า · `ReceiptsService.findVoidBlockers` (แยก `findCollectingHolders` ออกจาก `assertNothingStillCollects` ไม่เปลี่ยนพฤติกรรม void) · ใบพิมพ์ของบิลที่มี CREDIT ใช้หัว "ใบแจ้งหนี้ / ใบกำกับภาษี" + ป้าย "ค้างชำระ (ขายเชื่อ)" |
| migration | `erp_sales` `PosCreditSale` (enum CREDIT 2 ตัว + 4 คอลัมน์ pos_sales + 1 คอลัมน์ settings · ตัดบรรทัด `customers_branch_type_enum` ที่ generator พ่วงมา — drift เดิมของเครื่อง) · finance-bc ไม่มี migration |
| สิทธิ์ | ใหม่ `pos_sale:credit_sale` (api) + `component:btn_pos_credit_sale` (ui) · super admin ได้จาก sync เอง · **ยังไม่มี grant migration ให้ role อื่น** — ตาม trap ใน permissions.md ต้องรอ deploy ที่ sync สร้างแถวแคตตาล็อกก่อน แล้วค่อยส่ง grant migration รอบถัดไป |
| test | unit sales-bc +15 (ขายเชื่อทั้งบิล/มัดจำ, ไม่มีสิทธิ์, ABB, มัดจำครบยอด, warn → ยืนยัน + snapshot + key ไม่ถูกจอง, block, off, บิลจ่ายครบไม่แตะกติกา, void ติดรับชำระ/503/ผ่าน/บิลปกติไม่ถาม, ปิดบิลพัก) · libs/common +8 · finance-bc +7 (recordSale credit 3, findVoidBlockers 2, print 2) · smoke ใหม่ `pos-credit-sale` (refusal 3 แบบ, credit check, warn 409 → ยืนยัน, มัดจำ 50 + เชื่อ 150 ตรวจถึง payment_entries, รายงาน CREDIT แยก, A4 หัวใบแจ้งหนี้, void) |
| หลัง deploy | (1) migrate `erp_sales` (2) `permissions:sync` (3) grant `pos_sale:credit_sale` + ปุ่มให้ role ที่ร้านกำหนดด้วย migration รอบถัดไป — ✅ 2026-11-25 `GrantPosCloseoutPermissionsToHolders` (ผู้ถือ `pos_sale:create`) (4) ตั้ง `pos_credit_limit_enforcement` ถ้าไม่ใช้ warn (5) แจ้ง FE-23 — api-workflow-guide B5.2 |
| ข้อสังเกต | smoke `delivery-note-submit-guard` แดงหนึ่งรอบบน local เพราะสุ่มได้สินค้าหน่วยจำนวนเต็มแล้วส่ง qty 1.5 (ไม่เกี่ยวกับ BE-16 รอบถัดไปผ่าน) · บิลจ่ายครบ (ไม่มี CREDIT) ยังไม่ถาม `findVoidBlockers` ก่อน void — ใบย่อที่ถูกใบลดหนี้/ใบวางบิลอ้างยังคืนของก่อนแล้วค่อยติด 409 จาก finance-bc เหมือนเดิม |

### 2026-11-18 · ขายติดลบได้ (POS + ใบส่งของ) เมื่อเปิด `allow_negative_stock` — ล็อตค้างตัด (BE-15, `feat/be-15-negative-stock-sale` จาก main) ⏳ **verify inventory-bc ครบ 6 ขั้น (smoke 15/17 — 2 ตัวแดงเพราะข้อมูล local ไม่เกี่ยวกับ BE-15) · finance-bc/sales-bc ดูผลในใบงาน BE-15 · ยังไม่ deploy**

| | รายละเอียด |
|---|---|
| ทำไม | requirement 2026-11-18 ข้อ 2 · `stock_settings.allow_negative_stock` มีมาตั้งแต่แรกแต่ไม่มีโค้ดส่วนไหนอ่าน · ผู้ใช้เลือก (2026-11-18): ล็อตค้างตัด · หักล้างทุกครั้งที่เกิดล็อตใหม่ · ใบสั่งขายข้ามการตรวจเมื่อเปิด · มีผลเฉพาะ POS + ใบส่งของ |
| inventory-bc | `lots.is_backorder` + partial unique `uq_lots_backorder_product_id_warehouse_id` + `chk_lots_available_qty_by_kind` (แทน `_gte_0`: ล็อตจริง ≥ 0, ล็อตค้างตัด ≤ 0) · ตารางใหม่ `backorder_issues` (คิวต่อบรรทัดขาย) + `backorder_settlements` (ล็อตจริงที่จ่ายหนี้) · movement ใหม่ `BACKORDER_SETTLE` · `postIssue(allow_backorder)` ส่งมาจาก `confirmDelivery` เท่านั้น · `postReceipt`/`postTransfer` เรียก `settleBackorder` · `postAdjustment` ปฏิเสธล็อตค้างตัด (ใบปรับยอดปฏิเสธตั้งแต่ร่าง) · `reverseDelivery` แยกส่วนที่ค้าง/ที่หักล้างแล้ว · sales return คืนได้เฉพาะส่วนที่หักล้างแล้ว (เข้าล็อตจริงที่จ่าย) (⚠️ เปลี่ยนแล้วโดย BE-43 2026-11-29: ส่วนที่ยังค้างคืนได้โดยลดหนี้) · ยอดคงเหลือ `HAVING <> 0`, resolve/CheckAvailability/reorder นับล็อตค้างตัด (ติดลบได้) · `CheckAvailability` ตอบ `is_backorder_allowed` · event ใหม่ `stock.backorder_costed` → finance-bc |
| finance-bc | `cogs_entries.is_cost_pending` (placeholder 0 บาท) · `handleStockDeducted` ไม่เขียน P&L ถ้ามี placeholder · `handleBackorderCosted` หด/ลบ placeholder + ลงแถวล็อตจริง (sold_at เดิม) + GL ที่วันรู้ต้นทุน + เขียน P&L เมื่อ placeholder หมด · `reconcileProfitLoss`/`countPendingProfitLoss` ข้ามบรรทัดที่มี placeholder |
| sales-bc | `SalesOrdersService.assertAvailable` ไม่บล็อกเมื่อ `is_backorder_allowed` · POS/ใบส่งของไม่ต้องแก้ (ตัดผ่าน `ConfirmDelivery` อยู่แล้ว) |
| migration | `erp_inventory` `BackorderLots` · `erp_finance` `CogsPendingCost` (ตัดบรรทัด enum `receipts_customer_branch_type` ที่ generator พ่วงมา — drift เดิม) · ไม่มี permission ใหม่ · ไม่มี endpoint ใหม่ |
| test | unit inventory-bc `stock-posting` (+5: ยังปฏิเสธเมื่อไม่อนุญาต, ตัดล็อตจริงก่อนแล้วลงล็อตค้างตัด, หักล้าง FIFO ตามบิล + event ต่อบรรทัด, รับเข้าเมื่อไม่มีหนี้, ปรับยอดล็อตค้างตัด 409) · `delivery-issues` (+3: ส่ง flag ตาม setting, ปิดไม่ส่ง, reverse แยกส่วน) · finance-bc `cogs.service` (+4: placeholder ไม่มี P&L, costed ครบเขียน P&L + GL วันรู้ต้นทุน, costed บางส่วน, placeholder หาย) · sales-bc `sales-orders` (+1) · smoke ใหม่ `apps/inventory-bc/test/smoke/negative-stock-sale.smoke.mjs` |
| ผล smoke local | `negative-stock-sale`: ขาย 30 จากชั้น 28 → ล็อตค้างตัด −2 ต้นทุน 0, `/stock-balances` = −2, finance placeholder 2 หน่วย 0 บาท ไม่มี P&L → stock entry รับ 5 @37.5 → ล็อตค้างตัด 0, คู่ `BACKORDER_SETTLE`, ยอด 3, finance แทนเป็น 2 @37.5 + P&L 2 แถว → ปิดสวิตช์ขายเกิน 409 `INSUFFICIENT_STOCK` → void บิล (2 หน่วยคืนล็อตที่รับเข้า) + ยกเลิก stock entry ได้ + คืนสวิตช์ · ตัวแดงที่ไม่เกี่ยว: `sellable-items-resolve` (BE-11 ตั้งชื่อ price list ตายตัว ชน unique กับแถวที่ soft-delete จากรอบก่อน — รันซ้ำบนฐานเดิมไม่ได้) และ `goods-receipt-cancel-guard` (ต้องมี AP invoice SUBMITTED ใน erp_finance — local ไม่มี) · smoke รอบแรกแดงเพราะ db helper คืน boolean เป็น `true` ไม่ใช่ `'t'` และ POS ตรวจเงินที่รับก่อนสต็อก (แก้ใน smoke แล้ว) |
| หลัง deploy | (1) migrate `erp_inventory` + `erp_finance` (2) สวิตช์ยังปิดอยู่จนกว่าจะเปิดเองที่หน้าตั้งค่า (3) แจ้ง FE-22: ยอดติดลบได้, `is_backorder` บนล็อต, สวิตช์อยู่ที่ `GET/PUT /stock-settings` · api-workflow-guide E1.1 |
| ยังไม่ทำ / ข้อสังเกต | รับคืน POS บางส่วน (BE-07) ✅ ทำแล้ว 2026-11-20 — ใช้ `resolveRemainingByLot` เดิม จึงแตกล็อตค้างตัดแบบเดียวกับ sales return · ล็อตค้างตัดของสินค้าที่ถูกลบ (`hasStockOnHand` ดูแค่ > 0) ยังลบสินค้าได้ |

### 2026-11-18 · ส่งของ = ออกใบกำกับภาษีเต็มรูปอัตโนมัติ (BE-14 · ม.78(1), `feat/delivery-note-tax-invoice` จาก main) ⏳ **`pnpm verify sales-bc` (smoke 28/28) และ `pnpm verify finance-bc` (smoke 27/27) ผ่านครบ 6 ขั้นบน local · report-bc static ผ่าน (เปลี่ยนแค่แม่แบบ) · ยังไม่ commit/merge/deploy · ยังไม่เคยรันกับ pgpool จริง**

| | รายละเอียด |
|---|---|
| ทำไม | ม.78(1) ความรับผิด VAT ของสินค้าเกิดเมื่อส่งมอบ + ม.86 ให้ออกใบกำกับทันที — เดิมขายเชื่อสร้างใบกำกับเองทีหลังผ่าน `POST /receipts` ลงวันที่ไหนก็ได้ (เจอระหว่าง BE-09) · ผู้ใช้เลือกทางเลือก ก. (2026-11-17): submit/approve ใบส่งของ = ออก `FULL_TAX_INVOICE` ของเที่ยวนั้นในคำขอเดียว |
| ลำดับ | claim `INVOICING` (ใต้ lock ใบส่งของ + ใบสั่งขาย, ปันยอด, `document_date` = เวลาที่กด) → `ConfirmDelivery` → `financeBc.deliveryNoteInvoice.issue` → `SUBMITTED` + `receipt_id/receipt_number` · RPC นอก transaction ทั้งหมด · กติกาเต็ม srs-p4 `#p4-delivery-tax-invoice` |
| ตอนล้ม | finance-bc 4xx = ไม่ได้ออก → คืนสต็อก กลับสถานะก่อน claim (DRAFT/PENDING_APPROVAL — ผู้ใช้เลือก ต่างจากใบงาน) + **เปลี่ยน id บรรทัดใหม่** (ConfirmDelivery ข้าม id ที่เคยบันทึกแม้ reverse แล้ว) · ไม่ตอบ/5xx/เขียนในเครื่องล้ม = ค้าง `INVOICING` 503 `DELIVERY_NOTE_INVOICE_UNKNOWN` → `POST /delivery-notes/{id}/resume-invoicing` (สิทธิ์ `delivery_note:submit` เดิม ไม่มี permission ใหม่) ทำซ้ำได้ทุกขั้น |
| ไม่ออกซ้ำ | partial unique index `uq_receipts_delivery_note_id_issued_on_delivery` + issue ซ้ำคืนใบเดิม · ตัวแพ้ race อ่านใบตัวชนะ**แบบ lock** (ไป primary เสมอ — §4 ข้อ 21) หาไม่เจอ = 5xx ไม่ใช่ 4xx · หลัง commit ใช้ใบที่ `issue()` อ่านใน transaction เดียวกัน · void/find ก็อ่านแบบ lock |
| ราคา | จากใบสั่งขาย ปันตอน claim เก็บที่ `delivery_note_items.vat_base/vat_amount` · เที่ยวที่ส่งครบรับเศษ → Σ ใบกำกับ = ยอดใบสั่งขายพอดี · รายงานขาย (`findDeliveryReportDocuments`) และ P&L (`findSaleRevenue`) อ่านยอดที่เก็บก่อนสูตร (null = ใบก่อน BE-14 ใช้สูตรเดิม) · อัตรา VAT เปลี่ยนระหว่างรอส่ง = ออกที่อัตราใหม่ (ผู้ใช้เลือก) แต่รายงาน/P&L ยังเป็นการแยกตามใบสั่งขาย |
| ผู้ซื้อ | `findMissingTaxInvoiceBuyerFields` + `isValidThaiTaxId` ย้ายไป `@lib/common` (Rule of Second Use) · sales-bc ตรวจก่อนเช็กวงเงินและก่อนตัดสต็อก ทั้ง submit/approve |
| ยกเลิก / สร้างเอง | void ใบกำกับก่อนคืนสต็อก (มีรับชำระ/ใบวางบิล/ใบลดหนี้ = 409) · `POST /receipts` อ้างใบส่งของที่มีใบอัตโนมัติ (รวม VOID) = 409 `DELIVERY_NOTE_ALREADY_INVOICED` · ใบส่งของก่อน deploy ยังสร้างเองได้ ไม่บังคับวันที่ |
| พิมพ์ | ใช้ A4 `receipt-tax-invoice.html` เดิม หัวเรื่อง "ใบส่งของ / ใบกำกับภาษี" ผ่าน param (มีผลทันที) + บรรทัดอ้างอิงเลขใบส่งของ `delivery_note_line` (**ต้องอัปโหลดแม่แบบใหม่หลัง deploy** — ไฟล์เดียวใช้ 3 code) |
| migration | `erp_sales` `AddDeliveryNoteInvoicing` (enum INVOICING + 4 คอลัมน์) · `erp_finance` `AddReceiptIssuedOnDelivery` (2 คอลัมน์ + unique index) · generate จาก entity ทั้งคู่ — ตัดบรรทัด enum `branch_type` ที่ generator พ่วงมา (drift เดิม ไม่เกี่ยว) ออกตอนรีวิว |
| test | unit sales-bc `delivery-notes.service.spec.ts` (+20: claim, double-submit, 4xx/5xx/null, reverse ล้ม, finalize ล้ม, resume, ปันเศษ, ส่งเกิน, cancel+void) · `delivery-note-allocation.util.spec.ts` · finance-bc `receipts.service.spec.ts` (+11: ออกใบ, idempotent, race มี/ไม่มีผู้ชนะ, 409 ธุรกิจ, อัตราเปลี่ยน, ยอดไม่ลงตัว, กันสร้างเอง, void) · `@lib/common` `tax-invoice-buyer.util.spec.ts` · smoke ใหม่ `delivery-note-tax-invoice` (2 เที่ยว 1+2 ลดท้ายบิล 10% → Σ ใบกำกับ = ใบสั่งขาย, รายงานตรง, ส่งซ้ำ 409, สร้างเอง 409, ยกเลิก = VOID) · finance-bc smoke ใหม่ `delivery-note-invoice` (ส่ง 1 หน่วยผ่าน sales-bc → ใบ `is_issued_on_delivery` + `delivery_note_number` + `due_date`, สร้างเองซ้ำ 409, **พิมพ์จริง** params หัวเรื่อง "ใบส่งของ / ใบกำกับภาษี" + `delivery_note_line`) · `delivery-sale-revenue` สร้างลูกค้าที่ครบเอง · `sales-reports` เทียบยอดเก็บ |
| ผล smoke local | `delivery-note-tax-invoice`: ใบสั่งขาย 3 หน่วย ลดท้ายบิล 10% ส่ง 1+2 → INV สองใบ 256.6395 + 513.279 = ใบสั่งขาย 769.9185 พอดี · ใบลงวันที่ submit ไม่ใช่วันร่าง (ร่างย้อน 3 วัน) · submit ซ้ำ 409 · `POST /receipts` ซ้ำ 409 `DELIVERY_NOTE_ALREADY_INVOICED` · รายงาน `channel=delivery` ของลูกค้านั้น = ผลรวมใบกำกับ · ยกเลิกเที่ยว 2 → ใบ VOID เลขคงอยู่ · smoke ใช้เลข INV จริงในฐาน local ทุกรอบ · เครื่อง local ไม่มี `psql` (Postgres อยู่ใน Docker) — รันด้วย shim `docker exec … psql` ใน PATH · ระหว่างทางเจอ flaky ที่ไม่เกี่ยว 3 ครั้ง (ผ่านเมื่อรันซ้ำ): `sales-reports` GP ของ POS (event `profit.calculated` มาไม่ทันระหว่าง /summary กับ /customers), `documents-print` 500 "Channel closed" (RMQ), e2e `quotations` socket hang up |
| หลัง deploy | (1) อัปโหลด `receipt-tax-invoice.html` ไปที่ `receipt_full_tax_invoice` (และอีก 2 code ถ้าต้องการบรรทัดเดียวกัน) (2) ลูกค้าขายเชื่อที่ข้อมูลไม่ครบจะส่งของไม่ได้ (400) — ตรวจรายชื่อก่อน (3) ใบส่งของที่ค้าง DRAFT/PENDING_APPROVAL ก่อน deploy จะออกใบกำกับตอน submit/approve ครั้งถัดไป · แจ้ง FE-20: สถานะ `INVOICING`, error code 4 ตัว, `receipt_id/receipt_number`, endpoint resume |

### 2026-11-18 · ใบแรกของบิล POS ไม่ขาดส่วน "ชำระโดย" อีก — print ถาม sales-bc ซ้ำเมื่อได้ "ไม่มีบิล" (BE-12b ภาคต่อ, `fix/pos-first-print-payment-lines` จาก main) ⏳ **`pnpm verify sales-bc` (smoke 26/26) และ `pnpm verify finance-bc` (smoke 25/25) ผ่านครบ 6 ขั้นบนเครื่อง local · ยังไม่เคยรันกับ pgpool จริง · ยังไม่ merge/deploy**

| | รายละเอียด |
|---|---|
| อาการ | รัน `pos-print-split-payment` บน env ที่ deploy แล้ว: สลิป ABB ครบสองวิธีชำระ แต่ **A4 ฉบับแรก** หลัง convert (BE-06) ได้ `payment_lines: []` · พิมพ์ซ้ำภายหลังครบ — ฉบับแรกคือต้นฉบับที่ให้ลูกค้า แก้ด้วยสำเนาไม่ได้ |
| สาเหตุ (ยืนยันจากโค้ด + config ได้แค่นี้) | `findPaymentsByReceipt` คืน `pos_sale_id: null` ได้ก็ต่อเมื่อ query ไม่เจอแถวที่ `receipt_id` **หรือ** `previous_receipt_id` เท่ากับ id ที่ถาม — บิลที่ convert commit แล้วจะเป็นแบบนี้ได้ก็ต่อเมื่ออ่านเห็นแถว**ก่อน** UPDATE ของ convert (ไม่มีทางอื่นในโค้ดที่ทำให้บิลหลุด query) · และ `install-pgpool.sh` ตั้ง `load_balance_mode = on` + `statement_level_load_balance = off` (เลือก backend ต่อ session) + `disable_load_balance_on_write = 'always'` (ปักหมุดเฉพาะ session ที่เคย write) → connection ของ sales-bc ที่ไม่เคย write หรือเพิ่งเปิดใหม่ตกไป async standby ที่ยัง replay ไม่ถึงได้ — กลไกเดียวกับ Known Gap 21 · **ยังไม่ได้พิสูจน์ว่าครั้งนั้นตกที่ standby จริง** (ไม่มี log/pgpool node log ในเครื่องพัฒนา) — log ใหม่ด้านล่างคือหลักฐานจาก production |
| ทางที่เลือก | **ก** (retry ฝั่ง finance-bc) · ไม่เลือก ข (`/*NO LOAD BALANCE*/` ใน sales-bc): `install-pgpool.sh` ไม่ตั้ง `allow_sql_comments` ซึ่ง `HANDOFF-Infra-Durability-Replication` ระบุว่าต้องเปิดคู่กับคอมเมนต์ → เป็นการแก้ config ของ pgpool ทั้ง 3 node และต้องพิสูจน์กับ pgpool ที่ deploy จริงว่าตีความ query ที่ TypeORM สร้าง ซึ่งทำจากเครื่องพัฒนาไม่ได้ |
| โค้ด | `ReceiptsService.findPosPaymentsForPrint`: ประเภท POS-issuable ที่ได้ `pos_sale_id: null` ถูกถามซ้ำอีก `POS_PAYMENTS_LOOKUP_RETRIES` (3) ครั้ง ห่าง `POS_PAYMENTS_LOOKUP_RETRY_DELAY_MS` (200 ms) → รอสูงสุด ~600 ms แล้วเชื่อคำตอบสุดท้าย · lag ที่วัดไว้ใน Known Gap 21 คือ ~4 ms จึงเหลือ headroom มาก · ใบที่ระบุ `delivery_note_id` (counter sale ไม่มีทางมี) ถามครั้งเดียว ไม่รอ · `null` จาก transport = 503 ทันที (`sendWithContext` retry ให้แล้ว) · ครอบทั้งสลิปหลังขายและ A4 หลัง convert |
| log | `POS_PAYMENTS_LOOKUP_RECOVERED` (warn — ครั้งแรกไม่เห็นบิล ครั้งถัดไปเห็น = ยืนยัน read-after-write lag) · `POS_PAYMENTS_LOOKUP_NO_BILL` (ถามจนหมดรอบยังไม่เห็น: **warn + 503** เมื่อ `is_conversion: true`, info เมื่อเป็นใบอื่น) · ถ้าเจอ warn ตัวนี้ แปลว่า lag ยาวกว่า ~600 ms หรือสาเหตุอื่น ต้องตามต่อ |
| หมดรอบแล้วยังไม่เห็นบิล | **ใบที่ `replaces_receipt_id` ไม่ null (ออกจากการ convert ของ POS เท่านั้น → พิสูจน์ได้ว่าเป็นของ counter sale) = 503 ไม่พิมพ์** ตามหลัก "Refuse what does not add up" (ผู้ใช้เลือก 2026-11-18) — ต้นฉบับที่ขาดส่วนชำระแก้ด้วยสำเนาไม่ได้ ผู้ใช้กดพิมพ์ใหม่ได้ · ใบ ABB/FULL อื่นที่ไม่มี `delivery_note_id` (เช่นสร้างผ่าน `/receipts` ตรง ๆ) ยังพิมพ์โดยไม่มีส่วนชำระ แต่รอ ~600 ms ต่อการพิมพ์ 1 ครั้ง · ผลข้างเคียงที่ยอมรับ: ถ้าแถว `pos_sales` ของใบที่ convert ถูกลบจริง ๆ ใบนั้นจะพิมพ์ไม่ได้ถาวร (บิล POS ไม่ถูกลบ ใช้ void) |
| ผล smoke local (2026-11-18) | `pos-print-split-payment` ผ่านทั้งสลิป (เงินสด 1,000 + บัตร 300 · รับเงิน 1,300 · เงินทอน 500) และ **A4 หลัง convert** · local ไม่มี pgpool จึงพิสูจน์ได้แค่ว่า retry ไม่ทำให้เส้นทางเดิมพัง ไม่ได้พิสูจน์ว่าแก้ lag จริง — ต้องดู log `POS_PAYMENTS_LOOKUP_RECOVERED` บน env ที่ deploy · finance-bc เคยล้ม 3 ตัวเพราะข้อมูล local: `en-names-optional` (company profile มี `tax_id` ว่าง → PATCH คืนค่าเดิมไม่ผ่าน validation → ตั้ง `tax_id` ปลอมใน DB local), `receipt-slip-print` + `receipt-void-guard` (ต้องมี ABB ที่ ISSUED ค้างและมี payment ถืออยู่ แต่ POS smoke void ทุกบิล → สร้าง ABB ฝั่ง finance-bc ล้วนพร้อม payment ที่ submit แล้วทิ้งไว้) · **อย่าทิ้งบิล POS ที่ไม่ void ไว้เป็นข้อมูลตั้งต้น** — `sales-reports.smoke` เทียบ Σ `/products` กับ `/summary` แล้วแดงเมื่อมีทั้งบรรทัดที่มีต้นทุนและไม่มีต้นทุนปนกัน |
| ตั้ง smoke บนเครื่อง local ให้พิมพ์ได้ (กับดักที่เจอ) | (1) `erp_report` ว่างเปล่า (`document_types`/`print_templates` = 0 แถว) → ทุก print ตอบ 404 `DocumentType with code '…' not found` — seed ผ่าน `POST /report-bc/v1/print-templates` + `/document-types` จากไฟล์ใน `apps/report-bc/src/modules/print-template/assets/templates/` ตาม `_README.md` (ไม่มี seeder) (2) ต้องมี MinIO + Gotenberg + bucket `erp-storage`: `docker compose up -d erp-gotenberg` ได้ แต่ image `minio/minio` ดึงจาก Docker Hub ไม่ได้ในเครื่องนี้ (pull access denied) — ใช้ S3-compatible ตัวอื่นแทนได้เฉพาะ local (3) `psql` อยู่ที่ `/opt/homebrew/opt/libpq/bin` ไม่อยู่ใน PATH → smoke ล้มทั้งชุดด้วย `spawnSync psql ENOENT` (4) `--keep-alive` ทิ้ง service บางตัวที่ตายแล้ว — เปิดเองก่อน seed แล้วปิดให้หมดก่อนรัน verify อีกครั้ง ไม่งั้นพอร์ตชน (5) `documents-print` เคยแดงครั้งเดียวด้วย 500 "Channel closed" (RMQ) แล้วผ่านเมื่อรันซ้ำ |
| test | unit (`receipts.service.spec.ts`, fake timers): เจอที่ครั้งที่ 3 → พิมพ์พร้อมส่วนชำระ · เจอที่ครั้งที่ 2 → หยุดถาม · หน่วงตาม delay จริง · ไม่เจอเลยแม้แต่ครั้งเดียว = ถาม 1+3 ครั้งแล้วพิมพ์ไม่มีส่วนชำระ และไม่เหลือ timer · มี `delivery_note_id` = ถามครั้งเดียว · transport null กลางทาง = 503 ไม่พิมพ์ · ใบที่ convert มาแล้วไม่เห็นบิลทุกครั้ง = 503 ถาม 1+3 ครั้ง ไม่พิมพ์ · ตั้ง retries = 0 แล้ว 4 เคสแดง · smoke finance-bc `receipt-slip-print`: ABB ที่ไม่มีบิล POS ต้องพิมพ์ได้โดยไม่มีส่วนชำระและไม่ค้าง (วัด ~2 s รวม render) ส่วน ABB ที่มีบิล POS ต้องมี tenders · smoke `pos-print-split-payment`: อ่าน `receipt_id` ใหม่จาก response ของ convert แทนอ่าน `pos_sales` ตรง ๆ และรอ `document_prints` ด้วย `eventually()` (เดิมอ่านทันทีหลัง write ข้าม service = แดงเป็นช่วง ๆ บน cluster ที่มี standby) |

### 2026-11-17 · จำนวน (qty) เป็นทศนิยม 4 ตำแหน่งทั้งระบบ — ตาม `is_whole_number` ของหน่วยสต็อก ✅ **push ขึ้น main 2026-11-18 (บน main หลัง PR #37) — deploy + migrate 5 BC พร้อมกัน · verify ครบ 6 ขั้น 5 BC: inventory/supplier smoke ผ่านหมด · sales ผ่าน · finance 27/27 · report ผ่านยกเว้น `sales-summary-recognition` (บั๊กคนละเรื่อง ดูรายการ 2026-11-12) · `seed --dry-run` 15/15 · นำเข้าสินค้าจริงบน dev 2026-11-18: lot ทศนิยม 51 lot (19.5 / 4.9 กก. ฯลฯ) มูลค่ารวมตรงไฟล์**

| | ของใหม่ / ที่แก้ |
|---|---|
| ที่มา | นำเข้าข้อมูลสินค้าจากระบบเดิมของลูกค้า: 49 รายการคงเหลือเป็นทศนิยม (เชือก/ถุงเพาะชำ/ตาข่ายขายเป็น กก., PE เป็นเมตร) แต่ทุกคอลัมน์จำนวนเป็น `int` · ยา/ปุ๋ยที่แบ่งขายก็ไม่ลงตัวแม้ใช้หน่วยเล็กสุด · SRS เขียนไว้แต่แรกว่าหน่วยที่ `is_whole_number=false` ใช้ทศนิยมได้ (srs-p3 CONVERSION ROUND CHECK) โค้ดเคย "เข้มกว่า SRS" เพราะคอลัมน์เป็น int |
| schema | ~35 คอลัมน์ `int` → `numeric(18,4)` + `NumericTransformer`: `DocumentLineItemEntity.qty` (ทุก line item) · inventory `lots.received_qty/available_qty`, `stock_movements.qty/qty_after_transaction`, allocations, `delivery_issues`, `sales_return_receipts`, `stock_adjustment_items.counted/system_qty`, `bundle_items.quantity`, `reorder_levels.alert_qty`, `pricing_rules.min_qty` · sales `sales_order_items.delivered/returned_qty`, `pos_sale_items.stock_qty` · supplier `purchase_order_items.received/returned_qty`, `purchase_order_receipts/returns.qty` · finance `cogs_entries.qty` · report `expiry_alerts`, `low_stocks`, `profit_by_lots` · migration `DecimalQuantities` ใน `erp_inventory/1794899726374`, `erp_sales/1794899732226`, `erp_supplier/1794899746261`, `erp_finance/1794899750036`, `erp_report/1794899759175` |
| กฎ | `@lib/common/utils/quantity.util.ts`: `roundQty()` (4 ตำแหน่ง คู่กับ `roundMoney()`) · `assertQtyForUom()` / `isValidQtyForUom()` — หน่วย whole-number รับเฉพาะจำนวนเต็ม หน่วยอื่น ≤ 4 ตำแหน่ง (เกิน → 400 ไม่ปัด) · `isStockUomWholeNumber(lookup)` · DTO `qty` ทุกตัว `@IsInt()` → `@IsNumber({ maxDecimalPlaces: 4 })` |
| ใครตรวจ | inventory: `ProductsService.assertQtyFitsStockUom()` / `isStockUomWholeNumber()` — stock entry, stock adjustment, delivery issue (DN + POS, ตรวจทุก demand หลังแตกชุดก่อนเปิด transaction), bundle component, GR/PR conversion · POS (BE-02 ขายเป็นหน่วยอื่น): กฎตัดสินที่ `stock_qty = qty × conversion_factor` ไม่ใช่ `qty` ที่ขาย — ครึ่งลังของสินค้าชิ้นที่ได้ 6 ชิ้นขายได้ · ไม่ลงตัว/เกิน 4 ตำแหน่ง → 400 `UOM_FRACTIONAL_STOCK_QTY` · sellable-items: `available_uom_qty` ของหน่วยสต็อกเองไม่ปัดลง (19.25 กก.) หน่วยอื่นยังนับเฉพาะแพ็กเต็ม · อีก BC อ่าน `stock_uom` ที่ `GetProductById` RPC ส่งมาเพิ่ม (`IProductLookupResult.stock_uom`) — quotation, PO, POS, receipt, AP invoice · lookup ที่ไม่มี `stock_uom` (inventory-bc รุ่นเก่า) ถือเป็น whole-number |
| เลขคณิต | ทุกจุดที่บวก/ลบจำนวนผ่าน `roundQty()` — FIFO `postIssue`, `postAdjustment` (ปัดทั้ง target และ delta), transfer/return, ยอดค้างส่ง/ค้างคืน/ค้างตั้งหนี้, COGS, ชุด (`explodeDemands`, จำนวนชุดที่ขายได้) · raw query ที่อ่านคอลัมน์ qty ตรงๆ แปลง `Number()` (driver คืน numeric เป็น string — reorder-levels, stock-ledger, expiring lots) |
| test | unit ใหม่: `quantity.util.spec`, posting (FIFO 0.1+0.2 ไม่เหลือเศษ), GR/stock entry/PR/delivery/adjustment/bundle, POS/quotation/PO/receipt · smoke `apps/inventory-bc/test/smoke/decimal-quantities.smoke.mjs` (รับ 19.5 กก. → ตัด 0.25 → lot 19.25 · ชิ้น 1.5 → 400 · 1.23456 → 400) — **ยังไม่ได้รัน** ต้องรอ migrate |
| ปิดแล้ว (2026-11-19) | (1) migrate 5 BC + deploy โค้ด**พร้อมกัน** ✅ — โค้ดเก่าที่อ่านคอลัมน์ qty โดยไม่มี transformer จะได้ string `"5.0000"` (`+ 1` กลายเป็นต่อ string) จึงต้องไปคู่กัน (2) smoke 5 BC ✅ (3) `pnpm run seed -- --dry-run` ✅ · smoke ที่เคยแดงระหว่างรอบนี้แต่ไม่เกี่ยวกับทศนิยม: finance `customer-credit` (ยอดชำระ 300 ตายตัว → คิดจากยอดใบแจ้งหนี้ ×0.75) และ `profit-calculated-document-id` (บิล POS แข่งกับ `stock.deducted` → รอ `cogs_entries` แล้วเรียก `POST /profit-loss-reconciliations` ก่อนรอ outbox) |

### 2026-11-17 · รายได้ขายเชื่อใน P&L ใช้ `vat_base` แทน `line_total` (BE-13, `fix/delivery-sale-revenue` จาก main) ⏳ **verify static sales-bc ผ่าน (typecheck/lint/unit/e2e/build) · smoke `delivery-sale-revenue` ผ่านบน local (ส่ง 1 จาก 2 หน่วย ลดท้ายบิล 10%: revenue 239.85 = `vat_base` 479.7 ÷ 2 · สูตรเก่าจะได้ 266.5) · ยังไม่ commit/merge/deploy**

| | รายละเอียด |
|---|---|
| สาเหตุ | `DeliveryNotesService.findSaleRevenue()` คิดราคาสุทธิต่อหน่วยจาก `sales_order_items.line_total / qty` ซึ่งคือ `qty × unit_price − ส่วนลดรายบรรทัด` เท่านั้น → **ไม่หักส่วนลดท้ายบิล** (ถูกปันส่วนลงบรรทัดตอนคิด VAT แล้วเก็บที่ `vat_base`) และ **ไม่ถอด VAT** เมื่อใบสั่งขายตั้งราคารวม VAT |
| แก้ | ใช้ `vat_base / qty` (ก่อน VAT หลังหักส่วนลดทั้งสองชั้น · Σ `vat_base` = `net_amount` ของหัวเอกสาร) · สูตรเดียวกับรายงานขาย BE-09 · ไม่แตะ `line_total` (พิมพ์/แก้เอกสารใช้ความหมายเดิม) · ไม่แตะ GL (ลงบัญชีด้วยต้นทุน) |
| **ข้อมูลเก่าไม่ได้ซ่อม** (ตัดสิน 2026-11-17) | `finance-bc.profit_loss_records.revenue/gross_profit`, `report-bc.profit_by_lots`, `report-bc.sales_summaries.total_sales/gross_profit` ของขายเชื่อ**ก่อนวันที่ deploy** ที่มีส่วนลดท้ายบิลหรือราคารวม VAT **อาจผิด** (รายได้สูงเกินจริง) — เอกสารที่ไม่มีส่วนลดท้ายบิลและตั้งราคาไม่รวม VAT ถูกอยู่แล้ว (`line_total = vat_base`) · **ห้ามส่ง `profit.calculated` ซ้ำเพื่อ "แก้"** — consumer บวกเพิ่ม ยอดจะซ้อน · POS และรายงาน `/sales-reports` ไม่กระทบ |
| ทดสอบ | smoke `apps/sales-bc/test/smoke/delivery-sale-revenue.smoke.mjs` (ตัดสต็อกจริง 1 หน่วยต่อรอบ — ยกเลิกใบส่งของ/ใบสั่งขายคืนให้แล้ว แต่แถว `profit_loss_records` และเลข DN/SO-2026-00011, 00012 ค้างบน local · อ่าน `profit_loss_records` ผ่าน `dbFor('finance-bc')`) · unit 5 กรณีใน `delivery-notes.service.spec.ts` (ไม่มีส่วนลดท้ายบิล+ไม่รวม VAT ผลเท่าเดิม · มีส่วนลดท้ายบิล · ราคารวม VAT · qty สั่ง = 0 · ไม่พบบรรทัด) |
| ถึงทีม BE-14 | ใบกำกับอัตโนมัติตอนส่งของต้องใช้ `vat_base` เหมือนกัน — สามตัวเลข (P&L, ใบกำกับ, รายงานขาย) ต้องตรงกัน |

### 2026-11-17 · รายงานการขายสรุปที่ server (BE-09, `feature/pos-sales-report` ต่อจาก BE-09a) ⏳ **verify static sales-bc/finance-bc/supplier-bc ผ่าน · smoke `sales-reports` (ขาย+void 1 บิล), `sale-line-profit`, `purchase-report` ผ่านบน local · ยังไม่ commit/merge/deploy**

| | รายละเอียด |
|---|---|
| ตัดสินใจ (ผู้ใช้ 2026-11-17) | ทำใน sales-bc · `channel` ไม่ส่ง = POS ล้วน · ยอดหลัก = **รวม VAT** · ขายเชื่อนับ ณ วันส่งของ รวม VAT (ม.78(1)) · ไม่รับ `timezone` |
| endpoint | `GET /sales-bc/v1/sales-reports/{summary,periods,products,customers,staff,payment-methods}` · สิทธิ์ใหม่ `sales_report:view` · กติกาเต็ม srs-p6 `#p6-sales-report` |
| ข้าม BC | finance-bc RPC ใหม่ `financeBc.profitLoss.sumBySaleLines` (≤1,000 id/ครั้ง) + index `idx_profit_loss_records_sale_id` (migration `AddProfitLossRecordSaleIdIndex`) · iam `iam.users.find-by-id` (มีอยู่แล้ว) สำหรับชื่อผู้ขาย |
| refactor | `sortRows`/`paginate` ของรายงานจัดซื้อย้ายไป `libs/common/src/utils/report-rows.util.ts` (Rule of Second Use) — หน้าว่างตอบ `total_pages: 1` แทน 0 (ตาม `buildPagination`) |
| หลัง deploy | ต้อง deploy **หลัง BE-09a** และรัน backfill ของ BE-09a ให้ครบก่อน (ไม่งั้นรายสินค้ามี `vat_unknown_line_count`) · finance-bc ก่อนหรือพร้อม sales-bc (ไม่งั้นต้นทุนเป็น `null`) · `permissions:sync` · role อื่นนอก super admin ต้องมี grant migration ของ `sales_report:view` ใน deploy ถัดไป · แจ้ง FE-19 |
| ข้อสังเกตนอกขอบเขต | `DeliveryNotesService.findSaleRevenue` ใช้ `sales_order_items.line_total / qty` เป็นรายได้ ซึ่ง**ยังไม่หักส่วนลดท้ายบิล** และถ้าใบสั่งขายตั้งราคารวม VAT ก็**ยังไม่ถอด VAT** → `profit_loss_records.revenue/gross_profit` ของขายเชื่ออาจผิด · รายงานนี้เลี่ยงโดยใช้เฉพาะ `cogs` แล้วคิดกำไรจาก `vat_base` เอง · smoke `purchase-report` อ่าน `supplier_name_th` ทั้งที่ interceptor รวมเป็น `supplier_name { th, en }` แล้ว — แก้ในงานนี้ |
| local | ฐาน local ไม่มีบิล POS COMPLETED (smoke เก่า void หมด) และ event ตัดสต็อกแทบไม่ถึง finance-bc (มี `profit_loss_records` 2 แถว) — ต้นทุนจริงตรวจได้ผ่านใบส่งของ 1 ใบเท่านั้น |

### 2026-11-17 · VAT รายบรรทัดบนบิล POS + backfill (BE-09a, `feature/pos-line-vat` จาก main) ⏳ **verify static sales-bc/finance-bc ผ่าน · smoke `pos-line-vat` ผ่านบน local (backfill 219 บิล ข้าม 0) · ยังไม่ commit/merge/deploy**

| | รายละเอียด |
|---|---|
| ทำไม | ฐานของรายงานขาย BE-09: ยอดหลักบนจอคือยอด**รวม VAT** (เงินที่ลูกค้าจ่าย ตรงกับ `pos_sale_payments.applied_amount`) แต่ `pos_sale_items` เดิมมีแค่ `line_total` ก่อน VAT · ปันส่วน VAT จากหัวบิลลงบรรทัดผิด เพราะสินค้ายกเว้น VAT จะได้ VAT ไปด้วย (ผู้ใช้ตัดสิน 2026-11-17 ให้เก็บแยกคอลัมน์) |
| schema | `pos_sale_items.vat_treatment` / `vat_amount` / `line_total_incl_vat` (nullable) · migration `AddPosSaleItemLineVat` |
| contract | `IRecordPosSaleLineResult` + `IRecordedPosSaleLine` เพิ่ม `vat_treatment?`, `vat_amount?` (optional → ลำดับ deploy สลับได้ ฝั่งเก่าทำให้คอลัมน์เป็น `null` ไม่เดา) · finance-bc `PosSaleOperationsService` map จาก `receipt_items` |
| backfill | `POST /sales-bc/v1/pos-sale-line-vat-backfills` (สิทธิ์ใหม่ `pos_sale:backfill_line_vat` — super admin ได้จาก `permissions:sync` · role อื่นต้องมี grant migration ใน deploy ถัดไป) · ไม่ใช่ script เพราะ repo ไม่มี script ที่เรียก RPC ข้าม BC แบบอย่างคือ `POST /profit-loss-reconciliations` · ตรวจ Σ ต่อบิลกับ `total` ก่อนเขียน ไม่ตรง = ข้ามและรายงาน |
| หลัง deploy | deploy finance-bc + sales-bc → `permissions:sync` → เรียก backfill ซ้ำจน `remaining` = 0 · ดู `skipped` ที่ไม่ใช่ `FINANCE_UNAVAILABLE` ด้วยคน |
| ข้อสังเกตนอกขอบเขต | ม.78(1) ประมวลรัษฎากร: ความรับผิด VAT ของการขายเกิดเมื่อส่งมอบ (หรือก่อนนั้นถ้ารับเงิน/โอนกรรมสิทธิ์/ออกใบกำกับก่อน) และต้องออกใบกำกับทันที · ยังไม่ได้ตรวจว่าใบกำกับขายเชื่อใน finance-bc ลงวันที่วันส่งของหรือวันที่ออกทีหลัง — ถ้าเป็นอย่างหลังขัดกฎหมาย (จดไว้ท้ายใบ BE-09) |

### 2026-11-16 · สลิป/A4 ของบิล POS แสดงทุกวิธีชำระและเงินทอน (BE-12b, `feature/pos-print-split-payment` ต่อจาก BE-12) ⏳ **verify static sales-bc/finance-bc ผ่าน · smoke `pos-print-split-payment` ผ่านขั้น RPC แต่แดงที่ report-bc (local ไม่มี `document_types`/MinIO) · ยังไม่ commit/merge/deploy**

| | รายละเอียด |
|---|---|
| ตัดสินใจ | ข้อมูลมาจาก sales-bc ตอนพิมพ์ (ผู้ใช้เลือก 2026-11-16) ไม่เพิ่ม `payment_entries.tendered_amount` — finance-bc ไม่รู้เงินที่ยื่น/เงินทอน/พร้อมเพย์ และเงินสดที่เป็นเงินทอนล้วนไม่มี payment entry |
| RPC | `salesBc.posSale.findPaymentsByReceipt` (`PosSaleEventsController` ใหม่ใน sales-bc) ค้น `pos_sales.receipt_id` **หรือ** `previous_receipt_id` · สัญญา `libs/common/src/interfaces/pos-sale-payments-lookup.interface.ts` · finance-bc ยิงเฉพาะ `ABB_TAX_INVOICE`/`FULL_TAX_INVOICE` (`POS_ISSUABLE_RECEIPT_DOCUMENT_TYPES`) · ไม่ตอบ = 503 ไม่พิมพ์ · **deploy sales-bc ก่อนหรือพร้อม finance-bc** ไม่งั้นพิมพ์ใบ ABB/FULL ได้ 503 ทุกใบ |
| params | `payment_heading_th/_en`, `payment_lines[]`, `payment_totals[]`, `paid_amount`, `change_amount` (`toPrintParams(receipt, posPayments)`) — ใบที่ไม่ใช่ POS ได้ค่าว่างทั้งหมด |
| แม่แบบ | `receipt-slip.html` + `receipt-tax-invoice.html` เพิ่มส่วน "ชำระโดย" — **ต้องอัปโหลดผ่าน `PATCH /print-templates/:id` หลัง deploy** (แถว `receipt_slip`, `receipt_abb_tax_invoice`, `receipt_full_tax_invoice`; ถ้าลูกค้าแก้แม่แบบเอง ให้ใส่ส่วนนี้เข้าไปแทนการทับ) · render-check ด้วย headless Chrome + paginator จริงแล้ว (POS: สองบรรทัด + เงินทอน 500 · ไม่ใช่ POS: ไม่มีอะไรโผล่) |
| กับดักที่เจอ | ใบงานเดิมบอกว่า engine `banded` วนได้แค่ `D.items` — **ไม่จริง**: `<template data-repeat="key">` วน array ไหนก็ได้ในทุก band (และในสลิปที่ไม่มี band) แต่ซ้อน template กันไม่ได้ (regex non-greedy) |
| ตรวจหลัง deploy | smoke `apps/sales-bc/test/smoke/pos-print-split-payment.smoke.mjs` (needs inventory/finance/report): บิล 800 จ่ายเงินสด 1,000 + บัตร 300 → สลิปมีสองบรรทัด รับเงิน 1,300.00 เงินทอน 500.00 · แปลงเป็นใบเต็มรูปแล้ว A4 ของใบใหม่ยังแสดงเหมือนเดิม — local ยืนยันได้แค่ว่า RPC ไปกลับจริง (log ทั้งสองฝั่ง) ส่วน `document_prints.params` ตรวจได้บน env ที่มี print pipeline เท่านั้น |

### 2026-11-16 · POS จ่ายหลายวิธีในบิลเดียว (BE-12, `feature/pos-split-payment`) ⏳ **verify sales-bc/finance-bc ครบ 6 ขั้น (smoke `pos-sales-split-payment` ผ่านบนเครื่อง local) · ยังไม่ commit/merge/deploy**

| | รายละเอียด |
|---|---|
| ขาเข้า | `payments: [{ method, amount, reference? }]` 1–10 รายการ บน `POST /pos-sales`, `/complete`, `/resolve-completion` · แบบเดิม `payment_method + paid_amount + reference` ยังรับ = รายการเดียว · ส่งทั้งสองแบบ = 400 |
| กติกาเงิน | `splitPosTenders()` (`@lib/common`, ใช้ทั้ง sales-bc และ finance-bc): ผลรวม ≥ ยอดบิล (`PAID_AMOUNT_TOO_LOW`) · ผลรวมที่ไม่ใช่เงินสด ≤ ยอดบิล (`NON_CASH_OVERPAYMENT` ใหม่) · เงินทอนหักจากเงินสดรายการท้ายสุด → `applied_amount` ต่อรายการ รวมเท่ายอดใบกำกับพอดี |
| finance-bc | `recordSale` ตรวจชุดการชำระกับยอดจริงของ draft **ก่อนออกเลข** แล้ว issue + ใบรับชำระทุกใบใน**ธุรกรรมเดียว** (`PaymentEntriesService.create/submit` รับ `outerManager` + `resolveParty` ทำก่อนเปิดธุรกรรม) — 4xx จากฝั่งรับชำระจึงแปลว่าไม่ได้ออกอะไรจริง (เดิม rewrap เป็น 5xx) · `VoidSale` รับ `payment_entry_ids[]` · `FindRecordedSale` คืน `payment_entries[]` · ยังรับคำขอแบบเดิม (ไม่มี `payments`) → **deploy finance-bc ก่อน sales-bc** |
| schema | `pos_sale_payments` ใหม่ (migration generate `1794838728535-AddPosSalePayments`) + `pos_sales.payment_method` enum เพิ่ม `MIXED` · data backfill `1794838753697-BackfillPosSalePayments` (บิล COMPLETED/VOIDED เดิมได้ 1 แถว) |
| เปลี่ยนพฤติกรรม | ใบเต็มรูปที่คีย์ราคาไม่รวม VAT แล้วเงินที่รับไม่ถึงยอดหลังบวก VAT: เดิมบันทึกว่าจ่ายพอดี (`Math.max`) → ตอนนี้ 400 ก่อนออกเลข และคืนสต็อก · บัตร/โอนที่ส่ง `paid_amount` เกินยอด: เดิมได้เงินทอน → ตอนนี้ 400 `NON_CASH_OVERPAYMENT` |
| permission | ไม่มีใหม่ (ใช้ `pos_sale:create` / `pos_sale:resolve` / `pos_sale:void` เดิม) |
| ยังไม่ทำ | สลิป/A4 แสดงรายการชำระ/เงินทอน → ทำในใบงาน **BE-12b** (หัวข้อถัดขึ้นไป — ใช้ RPC ถาม sales-bc ไม่ได้เพิ่ม `tendered_amount`) · รายงานตามวิธีชำระอ่าน `applied_amount` ใน BE-09 |

### 2026-11-16 · BE-02 บรรทัดบิล POS เก็บหน่วยที่ขาย (`feature/pos-sale-item-uom`) ⏳ **typecheck/lint/unit/e2e/build ผ่าน (inventory-bc, finance-bc, sales-bc) · migrate erp_sales + erp_finance บนเครื่อง dev แล้ว · smoke `pos-sales-uom` ผ่านบนเครื่อง dev 2026-11-16 (2 บิล void แล้ว on-hand กลับเท่าเดิม conversion ทดสอบถูกลบ) · ยังไม่ merge/deploy**

- **ทำอะไร** — `pos_sale_items` เพิ่ม `uom_id`, `uom_name_th/en`, `conversion_factor numeric(10,4)`, `stock_qty int` · `receipt_items` เพิ่ม `uom_id`, `uom_name_th/en` · request บรรทัด POS รับ `uom_id` (ไม่รับ factor) · RPC ใหม่ inventory-bc `UomConversionResources.ResolveDocumentUnits` (`DocumentUnitsService`, ใช้ซ้ำได้ใน BE-03/BE-04 ด้วย `uom_type`) · ตัด/คืนสต็อกด้วย `stock_qty` ต่อ line id · `documentLineKey()` ใน `@lib/common` ทำให้ `assertNoDuplicateProductLines`/`planDocumentLineSync` คีย์ `(product_id, uom_id)` เมื่อบรรทัดมีหน่วย (เอกสารที่ไม่มีหน่วยทำงานเหมือนเดิม) · column contract ใหม่ `IDocumentLineUnit` / `IDocumentLineStockQuantity` · error code `UOM_NOT_SELLABLE`, `UOM_FRACTIONAL_STOCK_QTY` · กติกา: `srs-p4.html#p4-pos-sale-item-uom`, `api-workflow-guide.html#b5-sold-in-unit`
- **ต่างจากใบงาน** — ใบงานให้ migration เติม `uom_id` = หน่วยฐานของบรรทัดเก่า แต่ `products.stock_uom_id` อยู่ใน erp_inventory คนละ DB · ผู้ใช้เลือก (2026-11-16): `uom_id`/ชื่อ nullable, บรรทัดเก่า = null + factor 1 + `stock_qty = qty` (186 แถวบนเครื่อง dev) · ต้องแตะ inventory-bc + libs/common เพิ่ม (ผู้ใช้อนุมัติ) · report-bc ไม่ต้องแก้โค้ด: ช่อง `row.qty` ที่ finance-bc ส่งให้ template กลายเป็น "1 ลัง" เอง template ที่ deploy แล้วจึงไม่ต้อง re-upload
- **trap** — (1) `npm run migration:generate` ใส่ `ADD … NOT NULL` ให้ `conversion_factor`/`stock_qty` ซึ่งล้มบนตารางที่มีแถว — แก้ใน migration เป็น DEFAULT 1 แล้ว DROP DEFAULT / เพิ่ม nullable → `UPDATE stock_qty = qty` → SET NOT NULL (schema ปลายทางตรง entity, generate ซ้ำไม่มี diff) (2) `DUPLICATE_LINE` meta `uom_id` เปลี่ยนจาก null เป็นหน่วยที่ resolve แล้ว — FE-14 ต้องรู้ (3) `findSaleRevenue()` คืน qty/ราคาต่อ**หน่วยฐาน** แล้ว และ `total_qty` ในประวัติการซื้อเป็นหน่วยฐาน

### 2026-11-12 · `sales_summary` รับรู้ยอดขายตอนส่งมอบ (`profit.calculated`) แทน `invoice.issued` — **แก้ไขเพิ่มเติมจากข้อสรุปเดิมของ 2026-09-05** (`fix/sales-summary-revenue-recognition`) ✅ **แก้บั๊ก claim key แล้ว (`e026fec6`, deploy 2026-11-19) · smoke `sales-summary-recognition` ผ่านบนโดเมน · ค้าง: backfill ยอดที่หายช่วง 2026-11-12 → 2026-11-19 10:45 (เวลาไทย)**

| | รายละเอียด |
|---|---|
| ที่มา | ทดสอบ end-to-end จากฝั่ง erp-frontend (สร้างสินค้า → ซื้อเข้า → ขายทุกประเภทบิล → ดูรายงานขาย) แล้วเทียบตัวเลขรายงานกับบิลจริง |
| อาการ | ยอดขายรวม 1,949 บาท / 3 บิล แต่กำไรขั้นต้นขึ้น 1,042.50 · กำไรจากบิลที่นับจริงคือ 871.50 · ส่วนต่าง **171 = กำไรของใบส่งของ (DN) ที่ส่งแล้วแต่ยังไม่ออกใบเสร็จ** — DN เข้ากำไรแต่ไม่เข้ายอดขายและไม่นับเป็นบิล · นอกจากนี้ `total_sales` เดิมเป็นยอด**รวม VAT** (ตาม `invoice.issued.total`) ขณะที่กำไรเป็นฐาน**ไม่รวม VAT** |
| ต้นเหตุ | `sales_summaries` เป็น rollup ที่ป้อนจากสอง event คนละจังหวะ: `total_sales`/`order_count` จาก `invoice.issued` (ตอนออกใบกำกับ/ใบเสร็จ) กับ `gross_profit` จาก `profit.calculated` (ตอนส่งมอบ) — สองค่าในแถวเดียวกันจึงอยู่คนละฐานเวลาและคนละฐานภาษี ข้อสรุปเดิม 2026-09-05 เลือก `invoice.issued` เพื่อให้ตรง `credit_limit`/aging ซึ่งถูกสำหรับลูกหนี้ แต่ไม่ได้คิดถึงว่ายอดขายใน rollup นี้ถูกใช้คู่กับกำไร |
| หลักการที่ใช้ตัดสิน | รับรู้รายได้เมื่อ**การควบคุมสินค้าโอนให้ลูกค้า** (IFRS 15 / TFRS 15 — สินค้ามีตัวตนคือตอนส่งมอบ) และรับรู้ต้นทุนขายในงวดเดียวกับรายได้ (TAS 2) · ระบบรับรู้ COGS/กำไรตอนส่งมอบอยู่แล้ว จึงย้ายยอดขายมาตอนเดียวกัน · รายได้ไม่รวม VAT เพราะ VAT เป็นภาษีที่เก็บแทนรัฐ · บิล POS ไม่เปลี่ยนเพราะส่งมอบกับออกใบกำกับเป็นขั้นตอนเดียว |
| finance-bc | `profit.calculated` เพิ่ม `document_id` (= `delivery_note_id` จาก `ISaleRevenueLookupResult`) — เพิ่มฟิลด์อย่างเดียว · เหตุที่ต้องมี: event ถูก stage **ต่อรายการสินค้า** (`sale_id` = `delivery_note_items.id`) จึงนับ "เอกสาร" จาก `sale_id` ไม่ได้ |
| report-bc | `handleProfitCalculated` เพิ่ม `total_sales` += `total_revenue` (ไม่รวม VAT, ตกกลับไปใช้ผลรวม `lots[].revenue` ถ้า event เก่าไม่มี) + `gross_profit` + `order_count` += 1 ต่อเอกสาร (claim `document_id` ใน `processed_events` — เดิมเขียน `document:<document_id>` ซึ่งไม่ใช่ uuid ดูแถว 🐞 ภายใต้ consumer `sales_summary_document` ในทรานแซกชันเดียวกัน ไม่ต้องมีตารางใหม่) · `handleInvoiceIssued` ยัง claim แต่**ไม่บวกยอดแล้ว** · รวมเป็น `incrementSummary` เดียว (`INSERT … ON CONFLICT (period) DO UPDATE` เพิ่มค่าทับเหมือนเดิม) |
| migration | `1794480016000-RecogniseSalesSummaryAtDelivery` (erp_report) — เปลี่ยน COMMENT ของ `total_sales`/`order_count` เท่านั้น ไม่แตะข้อมูลหรือโครงสร้าง · `down` คืน COMMENT เดิม |
| ทดสอบ | `sales-summaries.service.spec.ts` เขียนใหม่ (9): invoice.issued ไม่บวกยอด · event เดียวบวก ยอด/กำไร/1 เอกสาร · สองบรรทัดของเอกสารเดียวนับเป็น 1 · สองเอกสารนับ 2 และสะสมไม่ทับ · event เก่าไม่มี `document_id`/`total_revenue` ตกกลับถูก · claim ซ้ำ no-op · `cogs.service.spec.ts` ล็อก `document_id` ใน payload |
| ⚠️ ข้อควรระวังตอน deploy | (1) แถวรายวันก่อนวันนี้ยังเป็นยอด**รวม VAT ตามใบเสร็จ** — **ไม่ได้ backfill** เพราะ event เก่าไม่มี `document_id` จึงนับเอกสารย้อนหลังไม่ได้ รายงานที่คร่อมวัน deploy จะมีสองฐานปนกัน (2) DN ที่ประมวลผลไปแล้วก่อน deploy ไม่ถูกนับย้อนหลัง (3) deploy **finance-bc และ report-bc คู่กัน** — report-bc ทน payload เก่าได้แต่นับ `order_count` ไม่ได้จนกว่า finance-bc ส่ง `document_id` (4) **ยังไม่ได้รัน smoke/infra จริง** — ก่อน merge ควรส่ง DN จริงหนึ่งใบแล้วดู `GET /report-bc/v1/sales-summaries` ว่า `total_sales` = ยอดไม่รวม VAT, `order_count` +1, `gross_profit` ไม่ซ้ำ |
| ⚠️ นโยบาย | นี่คือการเปลี่ยนนโยบายรับรู้ยอดขายของรายงาน (จากเอกสารภาษี → ส่งมอบ) ควรให้ทีมบัญชี/เจ้าของ product รับทราบก่อน merge · เหตุผลเต็มอยู่ที่ srs-p6.html §03 กล่อง "แก้ไขเพิ่มเติม 2026-11-12" |
| 🐞 บั๊กหลัง deploy (พบ 2026-11-19) | claim เอกสารใช้ key `document:<document_id>` แต่ `processed_events.event_id` เป็นคอลัมน์ `uuid` → INSERT ล้มทุกครั้ง ทรานแซกชันทั้งก้อน rollback (รวม claim ของ event และการบวกยอด) และ `RmqAckInterceptor` ack ทิ้งเงียบ → `sales_summaries` **ไม่ได้รับ `profit.calculated` สักตัว** ตั้งแต่ deploy · unit ไม่เห็นเพราะ claim เป็น mock · **แก้**: claim ด้วย `document_id` ตรง ๆ (เป็น uuid อยู่แล้ว — consumer name `sales_summary_document` แยกจาก event id จริงอยู่แล้ว) + unit ล็อกว่า key เป็น uuid เปล่า · smoke ตรวจ unique index ผ่าน `pg_index` (เป็น INDEX `uq_processed_events_event_id_consumer` ไม่ใช่ constraint — ดูใน `pg_constraint` ไม่เจอ) และ flush pending ด้วย `POST /profit-loss-reconciliations` ก่อนอ่าน baseline · **หลัง deploy (2026-11-19)**: smoke `sales-summary-recognition` ผ่านบนโดเมน (ต้องรันหลัง deploy เท่านั้น — report-bc ที่ deploy แย่ `profit.calculated` จาก RMQ ร่วม) · เทียบ outbox กับ `processed_events`: `profit.calculated` ทุกตัวตั้งแต่ 03:46:49 UTC ถูก claim ทั้ง `profit_by_lot` และ `sales_summary` · 11 ตัวก่อน 03:45:15 UTC (โค้ดเก่า + ช่วงสลับ worker ตอน deploy) หายจาก rollup · **ยังค้าง**: backfill `sales_summaries` ช่วง 2026-11-12 → 2026-11-19 ~10:45 (เวลาไทย) — ตอนนี้ไม่มีแถววันที่ 11-12 ถึง 11-18 เลย แถว 11-19 ขาด 11 event · ยังไม่ได้ทำ รอผู้ใช้ตัดสิน · คำนวณใหม่ได้จาก `profit_by_lots` (claim ครบทุกตัว) แต่ `order_count` ต้องการ `document_id` ซึ่งอยู่ใน payload ของ outbox ฝั่ง finance-bc |
| frontend (งานตามมา) | หน้ารายงานขายใน erp-frontend ยังคำนวณการ์ดยอดขายรวม/จำนวนบิลจากบิล POS ในเบราว์เซอร์ (รวม VAT) · ควรเปลี่ยนไปใช้ `total_sales`/`order_count` จาก `GET /report-bc/v1/sales-summaries` หลัง deploy |

### 2026-11-12 · รายงานการจัดซื้อ — endpoint สรุปฝั่งซื้อใน supplier-bc (`feature/purchase-report`) ⏳ **typecheck/lint/unit 160/e2e/build ผ่าน (supplier-bc และ sales-bc) · smoke ยังไม่ได้รัน**

| | ของใหม่ / ที่แก้ |
|---|---|
| ที่มา | erp-frontend ต้องมีหน้า "รายงานการจัดซื้อ" คู่กับรายงานการขาย (KPI + แท็บ) แต่ฝั่งซื้อไม่มี endpoint สรุปเลย — report-bc ยังไม่มี read model ฝั่งซื้อ และหน้ารายการใบสั่งซื้อเป็นหน้าจัดการ ไม่ใช่รายงาน |
| supplier-bc | module ใหม่ `purchase-report`: `GET /purchase-reports/summary · /periods?group_by=day\|month\|year · /suppliers · /products · /outstanding` · สิทธิ์ `purchase_order:view` เดิม (ไม่มี grant migration จึงไม่ติดกับดักลำดับ deploy) · ไม่มีตาราง/migration ใหม่ · query รวมอยู่ใน `purchase-order/utils/purchase-order-report-queries.util.ts` เรียกจากเมธอดอ่านเฉพาะกิจของ `PurchaseOrdersService` (ตารางหนึ่งเจ้าของ) ส่วน `PurchaseReportService` จัดรูป/เรียง/แบ่งหน้า — กฎอยู่ที่ srs-p6 "RULE · รายงานจัดซื้อคำนวณสดจากใบสั่งซื้อ" |
| libs/common | ย้าย `resolveBusinessDateWindow` (+ `IDateWindow`) และ `toContainsLikePattern` ขึ้น `libs/common` ตามกฎ Rule of Second Use (sales-bc กับ supplier-bc ใช้ร่วมกัน) · sales-bc ชี้ call site ใหม่ ไม่เปลี่ยนพฤติกรรม · commit แยก `refactor(common)` |
| ข้อควรรู้ | ใบรับสินค้า/ใบส่งคืนอยู่ inventory-bc แต่ `purchase_order_items.received_qty/returned_qty` ถูก sync ลงใบสั่งซื้อแล้ว จึงไม่ต้องข้าม BC · ยอดรับ/คืน/ค้างรับนับตาม **วันที่ใบสั่งซื้อ** และ **ไม่หักส่วนลดระดับเอกสาร** (มีแต่ `total_amount` ที่เท่ากับ `SUM(total)` ตรงตัว) · ไม่นับ DRAFT/CANCELLED (CANCELLED นับแยกเป็น `cancelled_count`) · `@Type(() => Boolean)` อ่าน `"false"` เป็น true — `is_overdue_only` จึงใช้ `@Transform` และมี unit spec ล็อกไว้ |
| ทดสอบ | unit `purchase-report.service.spec.ts` (ช่วงวัน/ค้นหา/ปัดเงิน 4 ตำแหน่ง/เรียง/แบ่งหน้า/overdue_days ด้วย fake timer/`is_overdue_only`) + `purchase-report-dto.spec.ts` · smoke `purchase-report.smoke.mjs` เขียนแล้ว (เทียบจำนวนใบ/ยอดรวม/จำนวนผู้จัดจำหน่ายและสินค้ากับตาราง, ผลรวมแต่ละ `group_by` เท่ากับ summary, ใบค้างรับรวมเท่ากับ `outstanding_amount`, หน้าต่างวัน 2099 ว่าง, 400/401) |
| ⚠️ ที่ยังไม่ได้ทำ | **`pnpm verify supplier-bc` ขั้น smoke ไม่เคยรันผ่าน** — เครื่องที่เขียนไม่มี infra (Docker daemon ไม่รัน, Postgres/Redis/RMQ ปิด) · เห็นแค่ SQL ที่ TypeORM generate ออกมา (`COUNT(*) FILTER`, `ARRAY_AGG … ORDER BY`, `DATE_TRUNC … AT TIME ZONE` + `GROUP BY period`, `GROUP BY doc.id … HAVING`) แต่ไม่เคยเห็นมันรันบน Postgres จริง · **ก่อน merge/deploy ให้รัน `pnpm verify supplier-bc --steps=smoke` บนเครื่องที่มี infra แล้วแก้ผลที่แดงก่อน** |
| frontend | หน้า `/reports/purchases` ใน erp-frontend ใช้ได้หลัง deploy erp-api เท่านั้น |

### 2026-11-12 · แก้ผลทดสอบรายงานจัดซื้อบน dev — `@ResourceType` ระดับ class, ป้ายสินค้า, `is_overdue_only` (`fix/purchase-report-resource-type`, `fix/purchase-report-product-label`) ⏳ **typecheck/lint/unit ผ่าน · smoke ยังไม่ได้รัน**

| หัวข้อ | รายละเอียด |
|---|---|
| ที่มา | ทดสอบ `/reports/purchases` บน dev พบ KPI เป็น 0 และแท็บสรุปยอดว่าง — `TransformInterceptor` อ่าน `@ResourceType` จาก **class** เท่านั้น ตัวที่วางไว้ระดับ method ถูกข้าม response จึงไม่มี envelope (ใช้กับ `purchase-reports` และ `customer-purchase-history`) · แก้โดยย้ายเป็น class-level (`purchase-reports`, `customer-purchase-histories`) |
| ป้ายสินค้า | แท็บตามสินค้าเลือก SKU/ชื่อจากบรรทัดล่าสุดที่ **ไม่เป็น NULL** (บรรทัดเก่าไม่มี snapshot ทำให้แถวว่าง) |
| `is_overdue_only` | ค่าที่ไม่ใช่ `true`/`false` ตอบ 400 แทนที่จะถือเป็น false เงียบ ๆ |
| ⚠️ | smoke ยังไม่ได้รัน (ไม่มี infra) — เพิ่ม assertion ป้ายสินค้ากับ 400 ของ `is_overdue_only` แล้ว และเปลี่ยน type ที่คาดใน smoke ทั้ง supplier-bc และ sales-bc |

### 2026-11-11 · ประวัติการซื้อของลูกค้า — endpoint รวม SO + POS ฝั่ง server (`feature/customer-purchase-history`) ⏳ **typecheck/lint/unit 367/e2e 35/build ผ่าน · smoke ยังไม่ได้รัน** · `9abe2ae`

| | ของใหม่ / ที่แก้ |
|---|---|
| ที่มา | modal รายละเอียดลูกค้าใน erp-frontend ดึง SO/POS อย่างละ 100 แถวแล้วรวมและคำนวณยอดในเบราว์เซอร์ — ช้าและยอดผิดเมื่อบิลเยอะ · ไม่มี endpoint รวมยอดต่อลูกค้า (`report-bc/sales-summaries` เป็นยอดรายวันของทั้งร้าน) |
| sales-bc | module ใหม่ `customer-purchase-history`: `GET /customers/{id}/purchase-summary` · `/bills` · `/purchased-products` · สิทธิ์ `customer:view` เดิม (ไม่มี grant migration จึงไม่ติดกับดักลำดับ deploy) · ไม่มีตาราง/migration ใหม่ · `SalesOrdersService` + `PosSalesService` เพิ่มเมธอดอ่านเฉพาะกิจ ส่วน facade รวมผล — กฎอยู่ที่ srs-p4 "RULE · ประวัติการซื้อของลูกค้า" |
| ทดสอบ | unit `customer-purchase-history.service.spec.ts` 15 เคส (รวมหน้า/ตัวกรองกลุ่มสถานะ/หน้าลึกเกินเพดาน/รวมสินค้าสองเอกสาร/ขอบวันตามเวลาธุรกิจ) · smoke `customer-purchase-history.smoke.mjs` เขียนแล้ว (เทียบจำนวนบิลกับตาราง, ค้นเลขที่บิล/SKU, หน้าต่างวัน 2099 ว่าง, 404/400002/401) |
| ⚠️ ที่ยังไม่ได้ทำ | **`pnpm verify sales-bc` ขั้น smoke ไม่เคยรันผ่าน** — เครื่องที่เขียนไม่มี infra (`.env` ชี้ Postgres `localhost:5432` ที่ไม่ได้เปิด, Redis/RMQ ไม่มี, ไม่มี `ERP_E2E_USERNAME/PASSWORD`) · จึงยังไม่เคยเห็น SQL ดิบ (`COUNT(*) FILTER`, `ARRAY_AGG … ORDER BY`, `EXISTS` ค้นสินค้า) รันบน Postgres จริง · **ก่อน merge/deploy ให้รัน `pnpm verify sales-bc --steps=smoke` บนเครื่องที่มี infra แล้วแก้ผลที่แดงก่อน** |
| frontend | modal ลูกค้าใน erp-frontend เปลี่ยนไปเรียกสามเส้นนี้แล้ว (แบ่งหน้า + ช่วงวัน) — ใช้งานได้หลัง deploy erp-api เท่านั้น |

### 2026-11-02 · ขายสดหน้าร้าน (POS) ลูกค้าเป็น nullable ได้ (ABB_TAX_INVOICE / RECEIPT) ✅ **migrate 3 BC + verify sales/finance/report ครบ 6 ขั้น + deploy (`221628f`) + smoke 5 ไฟล์บนโดเมน 5/5** · PR #5 merge `221628f` · smoke POS เลือกสต็อกที่ขายได้จริง `816de21` (#6)

| | ของใหม่ / ที่แก้ |
|---|---|
| ช่องโหว่ / ที่มา | บิลขายสดหน้าร้าน walk-in เดิมบังคับต้องเลือกลูกค้า ทำให้ไม่สะท้อนการขายจริงหน้าร้านที่ลูกค้าไม่ประสงค์ระบุตัวตน |
| sales-bc | `pos_sales.customer_id` เป็น nullable · ไม่ระบุลูกค้าได้เฉพาะ `ABB_TAX_INVOICE` และบิลพัก ส่วน `FULL_TAX_INVOICE` บังคับ `customer_id` เสมอ · migration: `1793603130277-MakePosSalesCustomerNullable.ts` |
| finance-bc | `receipts.customer_id`, `customer_name_th`, `customer_name_en`, `customer_tax_id` เป็น nullable สำหรับ `ABB_TAX_INVOICE` และ `RECEIPT` (รวมถึง CN/DN ที่อ้างอิงบิลไม่มีลูกค้า) · `payment_entries.party_id` nullable สำหรับ `RECEIVE` ที่ตัดบิลไม่มีลูกค้าเต็มจำนวน · aging รวมบิลไม่มีลูกค้าเป็นแถวเดียว `customer_id: null` (ใบลดหนี้ walk-in ไม่นับเป็น `credit_available`) · migration: `1793585742802-MakeFinanceCustomerNullable.ts` |
| report-bc | `profit_by_lots.customer_id` เป็น nullable (แถวมาจาก `profit.calculated` ของบิล walk-in) · migration: `1793585747619-MakeReportCustomerNullable.ts` |
| smoke | sales `pos-sales-customer-optional` · finance `customer-optional` · report `customer-optional` (บิล POS walk-in → `cogs_entries` → `POST /profit-loss-reconciliations` → `profit_by_lots.customer_id` NULL — ขายหน้าร้านได้ `stock.deducted` ก่อนบิล `COMPLETED` จึงต้องให้ reconciliation ตั้งราคา) |
| ที่เจอระหว่างรีวิว | smoke POS เดิม 7 ตัวได้ 409 "Insufficient stock" — เลือกสินค้าด้วย `total_qty` ที่ยังนับล็อตหมดอายุ (§4 ข้อ 22) · `pnpm verify <bc>` ไม่ lint `libs/database` ทำให้ migration ที่ผิด lint ผ่าน verify แต่ CI แดง (§4 ข้อ 23) · ทั้งสองข้อแก้แล้ว |

### 2026-10-27 · บิลพักที่ไม่รู้ว่าออกใบกำกับหรือยัง → ค้าง `COMPLETING` + endpoint กู้บิล `resolve-completion` ✅ **verify sales/finance ครบ 6 ขั้น + permissions:sync (`pos_sale:resolve`) + deploy (`9f3c0d0`) + smoke POS 7 ไฟล์บนโดเมน 7/7** · `32658cc`, `dffc2e2`, `9f3c0d0` · HANDOFF-Next-Steps §3.2 ข้อ 8

| | ของใหม่ / ที่แก้ |
|---|---|
| ช่องโหว่ | `compensateFailedCompletion()` คืนสต็อก + คืนบิลเป็น `HELD` **ทุกกรณี** รวม timeout/5xx ที่ใบกำกับอาจออกไปแล้วแต่คำตอบหาย → แคชเชียร์ปิดซ้ำได้**ใบกำกับใบที่สอง** |
| แก้ | คืนเฉพาะ 4xx (สัญญา finance: 4xx = ยังไม่ได้เขียนอะไร) · null/5xx → ค้าง `COMPLETING` + 503 + log `POS_SALE_COMPLETE_FINANCE_UNKNOWN` |
| endpoint ใหม่ | `POST /pos-sales/{id}/resolve-completion` `{ receipt_id, payment_method, resolution_reason }` สิทธิ์ `pos_sale:resolve` · มี receipt → อ่านผ่าน RPC `FindRecordedSale` (finance `ReceiptsService.findSettlement`) ตรวจว่าเป็นของบิลนี้แล้ว `COMPLETED` จากตัวเลขใบนั้น (วันที่ = วันที่ใบกำกับ) · ไม่มี → คืนสต็อก + re-key + `HELD` · log `POS_SALE_COMPLETION_RESOLVED` / `_REOPENED` พร้อมเหตุผล |
| smoke | sales `pos-sales-resolve-completion` (route/สิทธิ์/409 บนบิล HELD) · finance `pos-sale-recorded-lookup` — ขายจริง 1 บิลแล้วรัน join เดียวกับ `findSettlement` บน erp_finance: ใบ ISSUED ลูกค้า/สินค้าตรง ชำระครบด้วย `payment_entry_id` ที่ sales-bc เก็บ และหลัง void ไม่นับเป็นชำระแล้ว · ตัว RPC เต็มเส้นยังทดสอบได้แค่ unit เพราะสร้างบิล `COMPLETING` ผ่าน API ไม่ได้ |
| ราคาที่จ่าย | ช่วง finance-bc ล่ม บิลพักที่ปิดไม่ผ่านต้องรอหัวหน้า (ผู้ใช้ตัดสิน 2026-10-27: ใบกำกับซ้ำแก้ยากกว่าบิลค้าง) |
| ค้าง | grant `pos_sale:resolve` ให้ policy อื่นนอก superadmin — ผู้ใช้ตัดสิน 2026-10-27: **ยังไม่ให้** (superadmin อย่างเดียว) · frontend: หน้าจอกู้บิล + ห้ามปุ่ม "ลองอีกครั้ง" บนบิล COMPLETING |

### 2026-10-27 · POS: finance-bc ปฏิเสธหลังตัดสต็อก → คืนสต็อกเฉพาะ 4xx + คู่ส่วนลดท้ายบิลนอก header/both เป็น null ✅ **verify sales/finance ครบ 6 ขั้น + deploy (`189a50d`) + smoke POS 5 ไฟล์บนโดเมน 5/5** · `ac71535`, `0a3ea92`, `189a50d`

| | ของใหม่ / ที่แก้ |
|---|---|
| บั๊ก | `sendWithContext` **โยน** 4xx ของปลายทาง ไม่ได้คืน `null` → ใน `PosSalesService.create()` การปฏิเสธของ finance-bc หลังตัดสต็อกหลุดข้ามการตรวจ `null` — ไม่มี log `POS_SALE_FINANCE_FAILED` และสต็อกค้างตัดโดยไม่มีบิล (docblock ของ proxy ทั้งสองบอกผิดว่าคืน `null`) |
| กับดักที่เจอระหว่างแก้ | แนวแก้ใน HANDOFF ("คืนสต็อกเมื่อ 4xx") **ไม่พอ** — finance ออกใบกำกับกับรับเงินคนละ transaction ถ้ารับเงินล้มด้วย 4xx หลังออกเลขแล้ว การคืนสต็อกจะเหลือใบกำกับที่ลูกค้าถือแต่ของไม่ถูกตัด |
| สัญญาใหม่ | finance `recordSale`: ทุกความล้มเหลว**หลัง**ได้เลขใบกำกับ → `500` ที่ระบุเลข (log `POS_SALE_PAYMENT_AFTER_ISSUE_FAILED`) · sales `failCounterSaleFinance()`: 4xx → คืนสต็อกหนึ่งครั้ง + ส่ง error ของ finance ต่อ · null/5xx → ไม่คืน + 503 + log |
| ข้อ 6 | คู่ `discount_type`/`discount_value` ของการขายปกติเป็น `null` นอก `header`/`both` (ใช้ `appliesHeaderDiscount` แบบ `hold()`) |
| เทสต์ | unit sales +6 · finance spec ใหม่ 4 เคส · smoke ใหม่ `pos-sales-finance-refusal` (FULL ให้ลูกค้า `is_vat_registered=false` → 400, on hand 5 → 5) + `pos-sale-refusal-writes-nothing` (finance ไม่มี receipt/payment) · บนโดเมน 5/5 รวม POS เดิม 3 ไฟล์ |
| ค้าง | `completeHeld()` ยังคืนสต็อกทุกกรณีรวม timeout/5xx → รวมไว้กับ HANDOFF-Next-Steps §3.2 ข้อ 8 · type error ใน spec (`tsc -p tsconfig.json`) 23 ตัว**มีอยู่ก่อนแล้ว** (ไม่ใช่ 0 อย่างที่ `testing.md` เขียน) — งานนี้ไม่ได้เพิ่ม |

### 2026-10-27 · `discount_mode: both` — ส่วนลดรายสินค้า + ส่วนลดท้ายบิลในเอกสารเดียว (`feature/discount-mode-both`) ✅ **migrate 3 BC + `schema:log` ไม่มี diff + verify sales/supplier/finance/inventory ครบ 6 ขั้น + deploy + smoke `both` 4 ไฟล์บนโดเมน 4/4** · `1c1320a`, merge `ecb143d` (+ `5be81a0` smoke อ่าน DB ผ่าน `eventually`)

| | ของใหม่ / ที่แก้ |
|---|---|
| ที่มา | หน้า POS / ใบเสนอราคาของ frontend รวมส่วนลดสองแบบบนหน้าจอ แต่ส่ง `header` → server ทิ้งส่วนลดรายสินค้า **ลูกค้าจ่ายมากกว่าหน้าจอ** · ผู้ใช้ตัดสิน: ต้องใช้สองแบบพร้อมกันได้ (ความยืดหยุ่นหน้าร้าน) — ทุกเอกสาร ทั้งขายและซื้อ |
| กฎ | `DiscountMode.BOTH = 'both'`: ลดรายบรรทัดก่อน แล้วลดท้ายบิล (บังคับ `discount_type`/`discount_value`) จาก `sub_total − Σ ส่วนลดรายการ` — % ท้ายบิลไม่ลดซ้ำบนเงินที่ลดไปแล้ว · จำนวนเงินท้ายบิลเกินยอดหลังลดรายการ → 400 · `total = sub_total − total_discount` ยังจริงทุกโหมด |
| โค้ดกลาง | `appliesLineDiscount()` / `appliesHeaderDiscount()` ใน `document-totals.util.ts` แทนการเทียบ `=== HEADER` / `=== PER_ITEM` ทุกจุด (เทียบตัวเดียว = ทิ้งครึ่งหนึ่งของเอกสาร `both` เงียบ ๆ) · `IDocumentTotals.header_discount` = ส่วนท้ายบิลอย่างเดียว ใช้ปันลงบรรทัดก่อนคิด VAT |
| VAT | ปันเฉพาะส่วนท้ายบิลตามยอด**หลัง**ลดรายการ — ใบเสร็จเดิมถ่วงด้วย gross (ใน `header` ผลเท่ากัน แต่ใน `both` บรรทัดที่ลดรายการเยอะจะได้ส่วนท้ายบิลเกินสัดส่วน) · ใบแจ้งหนี้ผู้ขาย / ใบเสนอราคาเดิมปัน `total_discount` ทั้งก้อน → ตอนนี้ปัน `header_discount` |
| พิมพ์ | label `ส่วนลดตามรายการ + ท้ายบิล (10% หลังส่วนลดรายการ)` · ใบรับสินค้าที่พิมพ์: ส่วนลดรายบรรทัดตาม PO + ส่วนท้ายบิลของ PO × (ยอดหลังลดรายการของใบนี้ ÷ ของ PO) |
| migration | generate sales / supplier / finance — enum 6 ตัว (quotations, sales_orders, pos_sales, purchase_orders, receipts, ap_invoices) เพิ่ม `both` + comment คอลัมน์ · รันบน DB แล้ว · `schema:log` ไม่มี diff · `down()` ล้มถ้ามีแถว `both` (ไม่มี mapping ที่ไม่เสียข้อมูล) |
| เทสต์ | unit: util (BOTH 7 เคส + predicate), ใบเสร็จ (ปัน VAT ตามยอดหลังลดรายการ 500/400), ใบเสนอราคา, ใบรับสินค้าพิมพ์ · บั๊กที่ unit จับได้ระหว่างทำ: ผลรวมส่วนลดรายการติดลบจากการปัดเศษสร้าง `header_discount` ปลอม → clamp ก่อน · smoke: POS `both` 100 − 10 − 10% = **81** + ใบเสร็จ finance ตรงกัน · PO `both` (400 เมื่อท้ายบิลเกินยอดหลังลดรายการ, PUT % คิดจากบรรทัดที่เก็บไว้) · ใบเสร็จ DRAFT `both` (ปันเฉพาะส่วนท้ายบิล) · ใบรับสินค้าพิมพ์จาก PO `both` รับครึ่งเดียว 1,250 − 237.50 = 1,012.50 · smoke POS เดิมอ่าน `pos_sales.discount_mode` ทันทีหลังสร้าง → ล้ม 1 ใน 5 รอบบนโดเมน (pgpool ส่งไป standby) แก้เป็น `eventually` |
| ส่งต่อ frontend | `HANDOFF-Next-Steps-2026-10-26.md` §2.1 — ส่ง `both` + คิด % ท้ายบิลจากยอดหลังลดรายการ |

### 2026-10-26 · ทุกช่อง `*_en` ทั้งระบบไม่บังคับ (`chore/optional-en-columns`) ⏳ **migrate 6 BC + `schema:log` 7 DB ไม่มี diff + verify iam/inventory/supplier/sales ครบ 6 ขั้น · finance/report กำลังรัน · ยังไม่ merge**

| | ของใหม่ / ที่แก้ |
|---|---|
| คอลัมน์ต้นทาง 17 ช่อง | finance: `tax_configs` · `gl_accounts` `.name_en` · `company_profiles` / `company_branches` `.name_en` + `.address_en` · iam: `roles` · `policies` `.name_en` · `permissions.permission_name_en` · inventory: `item_groups` · `uoms` · `warehouses` · `price_lists` · `tax_categories` `.name_en` · sales/supplier: `customer_groups` / `supplier_groups` `.name_en` · report: `document_types` · `print_templates` `.name_en` + snapshot `warehouse_name_en` ใน `low_stocks` / `expiry_alerts` → `nullable: true` + `string \| null` |
| DTO / interface | body DTO ทุกตัวที่มี `*_en` = `@IsOptional()` + `T \| null` · interface lookup ข้าม BC (`ICompanyProfileLookupResult`, `IPriceListLookupResult`), contracts role/policy, response DTO, event payload `stock.low` / `expiry.approaching` รับ null · print mapper ส่ง `company_name_en ?? ''` |
| ไม่มี fallback | profile บริษัทที่สร้างอัตโนมัติครั้งแรกเก็บ `name_en`/`address_en` = `NULL` (เดิม `''`) · permission ที่สร้างมือไม่ส่ง = `NULL` · ข้อความ error ของ UOM ใช้ `name_en ?? name_th` (ข้อความถึงคน ไม่ใช่ข้อมูล) |
| unique | `uq_*_name_en` (price list, tax category, กลุ่มลูกค้า/ผู้ขาย) คงไว้ — `NULL` หลายแถวไม่ชนกัน · `down()` backfill ไทยอาจชน unique ถ้าชื่อไทยแถวหนึ่งเท่ากับชื่ออังกฤษอีกแถว ต้องแก้มือก่อน rollback |
| migration | generate 6 BC (`Make<Bc>EnColumnsNullable1793027…`) รันบน DB แล้ว · `schema:log` ครบ 7 database ไม่มี diff |
| กันพลาด | check `en-column-not-null` ใน convention-guard + กฎใน `entities-and-schema.md` · smoke `*en-optional*.smoke.mjs` 6 BC: สร้าง master ไม่ใส่ชื่ออังกฤษ → DB `NULL` + response `{ th, en: null }` |
| ส่งต่อ frontend | ฟอร์ม master data ทุกตัวไม่ต้องบังคับชื่ออังกฤษ (ฝั่ง frontend ทำรอไว้แล้ว) |

### 2026-10-26 · รีวิว + แก้ `feature/optional-cus-supplier` แล้ว merge เข้า main ✅ **verify sales/supplier/finance/inventory ครบ 6 ขั้น + sales-bc หลัง merge smoke 11/11 + migrate + drift ไม่มี diff** · merge `21aa675`

| | ของใหม่ / ที่แก้ |
|---|---|
| `customers.name_en` / `suppliers.name_en` ไม่บังคับ | branch เดิมใส่ `name_en ?? name_th` แค่ 3 จุด → ลบ fallback ทั้งหมด (response ต้องตรงความจริง `en: null`) และทำ snapshot ทั้ง 14 ตารางให้ nullable — finance-bc 7 ตารางเดิมจะทำให้ลูกค้าไม่มีชื่ออังกฤษออกใบเสร็จไม่ได้ · ใบคืนเงินเลิกเขียน `''` |
| DTO | field ไม่บังคับใน body DTO = `@IsOptional()` + `T \| null` ไม่ใช้ `?:` (กฎ `api-contract.md` + check `optional-dto-marker`) · DTO บิลพักแก้ตามแล้ว |
| migration | migration เขียนมือของ branch ยังไม่เคยรัน → ลบ แล้ว generate ใหม่ sales/supplier/finance รันบน DB แล้ว |

### 2026-10-26 · รีวิว + แก้ `feature/product` และ `feature/suspend-sales` (พักบิล POS) แล้ว merge เข้า main ✅ **verify 5 BC ครบ 6 ขั้น (product) + sales-bc หลัง merge ครบ 6 ขั้น smoke 10/10 + migrate + drift check 5 BC ไม่มี diff** · merge `53a494d`

| | ของใหม่ / ที่แก้ |
|---|---|
| `products.name_en` ไม่บังคับ | snapshot `product_name_en` ทุกตาราง (quotation/SO/POS/receipt/AP items, low_stocks, expiry_alerts) nullable ตามไปด้วย — เดิม branch เปลี่ยนแค่ต้นทาง สินค้าไม่มีชื่ออังกฤษจะออกเอกสารใดก็ไม่ได้ · `IProductLookupResult.name_en: string \| null` · กฎใหม่ `entities-and-schema.md` § Changing a source column |
| POS `discount_mode` | infer `per_item` **เฉพาะตอนไม่ส่ง** และมีบรรทัดมีส่วนลด · ส่งมาชัดเจนใช้ตามนั้น (`resolveDiscountMode`) · ข้อยกเว้นเขียนใน `business-documents.md` |
| quotations `?customer_id=` | alias ของ `?filter=customer_id\|\|$eq\|\|<uuid>` ประกอบใน service |
| พักบิล (HELD) | ไม่ตัดสต็อก/ไม่เรียก finance/ไม่คิด VAT ตอนพัก · `PUT /pos-sales/:id` sync บรรทัด · `POST /:id/complete` claim เป็น `COMPLETING` ก่อนเรียกข้าม BC (กันออกใบกำกับซ้ำ) ตรวจเงินก่อนทุกอย่าง ลงวันที่ ณ วันปิดบิล · `POST /:id/cancel` · finance ปฏิเสธ → คืนสต็อก + re-key บรรทัด (ConfirmDelivery idempotent แม้ id ที่ reverse แล้ว) |
| migration | inventory/sales/finance/report (name_en) + sales (HELD/COMPLETING/CANCELLED, `has_pending_stock_cut`) รันบน DB แล้ว — deploy จะข้าม |
| เครื่องมือ | `pnpm check:branch` + CI รันทุก push ของ feature branch · convention-guard ใหม่ 4 ข้อ · skill `review-branch` · rule `branches-and-commits.md` |
| Node | server ย้ายเป็น v24.22.1 (PM2 daemon + systemd unit) · `deploy-app.sh`/CI/`.nvmrc` ตาม — ระหว่างสลับ `pm2 update` ค้างทำให้ทุก app ล่ม ~7 นาที (14:14–14:21 UTC) กู้ด้วย `pm2 resurrect` จาก dump ที่สำรองไว้ · **ครั้งหน้าใช้ `pm2 kill` + `pm2 resurrect` แทน `pm2 update`** |

**ยังค้าง** — `create()` ปกติของ POS ยังเก็บ `discount_type/value` นอกโหมด `header` (ขัดกฎ มีมาก่อน) · `sendWithContext` **throw** เมื่อ BC ปลายทางตอบ 4xx/5xx แต่ docblock ของ proxy บอกว่าคืน `null` → `create()` ที่ finance ปฏิเสธหลังตัดสต็อกจะไม่ log · บิลค้าง `COMPLETING` (crash หลังออกใบกำกับ) ยังไม่มี API กู้ · erp-frontend `deploy-app.sh` ยัง default `v24.18.0` (ยังติดตั้งไว้บน server)

### 2026-10-23 · รีวิว + แก้ branch `feature/purchase-discound-document` แล้ว merge เข้า main ✅ **verify 5 BC ครบ 6 ขั้น + migrate + deploy + ทดสอบบนโดเมน** · `c7e1fae`…`903a171`

| | ของใหม่ / ที่แก้ |
|---|---|
| ใบรับสินค้าที่พิมพ์ | ยอดเงิน = เงื่อนไข PO × จำนวนที่รับจริง (เดิมเอายอดรวมทั้งใบของ PO มาพิมพ์ ผิดเมื่อรับไม่ครบ) · supplier-bc ไม่ตอบ = 503 ไม่พิมพ์ (เดิม `catch {}` เปล่าที่ไม่เคยทำงาน) · `formatDiscountModeLabel()` ย้ายไป `libs/common` ใช้ร่วม PO |
| สลิปใบเสร็จ 80mm | `format: slip` ได้เฉพาะ `RECEIPT`/`ABB_TAX_INVOICE` (อื่น 400) · enum `ReceiptPrintFormat` · `receipt_slip` **ลงทะเบียน template + document type บน DB จริงด้วย API แล้ว — ไม่ใช่ migration** environment อื่นต้องทำเอง |
| stock ledger | `stock_movements.source_doc_number` (เลข GRN/DN/POS) · `source_doc_type` ของ POS = `POS_SALE` ตรงกันทั้ง movement และ event |
| เลข POS | ดึงก่อนตัดสต็อก นอก transaction → บิลที่ล้มข้ามเลขได้ — **ตัดสินใจยอมรับ** เพราะไม่ใช่เลข §86/4 (เลขใบกำกับของ finance-bc ยังไม่ขาด) · บันทึกใน srs-p4 |
| setting | `sales_settings.default_receipt_format` เป็น enum ระดับ DB · FE อ่านแล้วส่งเป็น `format` เอง |
| migration | inventory + sales รันบน DB ก่อน deploy (deploy ข้าม) · report (comment-only) CI รันให้ |
| deploy | run `39902079798` รอบแรก SSH หลุดตอน `git reset` บน box (exit 255, ไม่มีอะไรเปลี่ยน) → re-run ผ่าน · ทุก service `/health` = `903a171` |
| ทดสอบบนโดเมน | slip / sales-settings / GR print / POS ผ่าน · POS ล้ม 1 ครั้งจาก read-after-write ข้าม connection (§4 ข้อ 21) → smoke รอสถานะแล้ว ผ่าน 5/5 รอบติด + จำลองล้มกลางทางแล้วบิลถูก void ครบ |

**ข้อมูลทดสอบที่ทิ้งไว้** — บิล POS ทุกใบจากรอบทดสอบเป็น `VOIDED` (เลขใบกำกับที่ void ไปแล้วยังนับว่าใช้ ตามกฎ gapless) · `POS-2026-00058` ค้าง `COMPLETED` จาก smoke รอบแรก → void ด้วยมือแล้ว
**ยังค้าง** — commit pin submodule `9d81fd6` ใน `0a114ae` ไม่เคยอยู่บน remote (pin ปัจจุบัน `d8e1de9` ใช้เป็นหลัก) · `npx tsc -p tsconfig.json` ยังมี error เดิม 7 จุดใน spec (finance credit + `delivery-note-operations`) ไม่เกี่ยวกับรอบนี้

### 2026-10-02 · `permissions:sync` grant ทุก permission ให้ policy `is_super_admin` เอง ✅ **implement + migrate + verify iam ครบ 6 ขั้น + deploy + ทดสอบบนโดเมน** · `e17ec65` (+ pin fix `7a7318d`)

| | ของใหม่ |
|---|---|
| ทำไม | grant migration 68 ไฟล์ใน `erp_iam` ทุกไฟล์ต้องใส่ superadmin · กับดักลำดับ deploy (migrate ก่อน sync) ทำให้ 403 บน live มาแล้ว 2 ครั้ง · permission ใหม่ทุกตัวต้องแยก 2 deploy |
| schema | `policies.is_super_admin` (default false · backfill `POL_SUPERADMIN_FULL_ACCESS`) · `permission_sync_logs.auto_granted` jsonb + `auto_granted_count` — migration `1790874530349-AddSuperAdminAutoGrant` (เขียนมือตอน DB ต่อไม่ได้ · ภายหลังรัน `migration:generate` เทียบแล้ว DDL ตรงทุกบรรทัด) · **รันบน DB จริงแล้ว** (additive ล้วน — โค้ดเก่าบน prod ไม่รู้จักคอลัมน์ใหม่และไม่เดือดร้อน · ตอน deploy `migration:run` จะข้ามเพราะบันทึกว่า executed แล้ว) |
| logic | `libs/database/src/scripts/super-admin-grant.util.ts` — ใช้ร่วม CLI + `PermissionsSyncService` (รับ `SqlRunner` แทน connection) · รันหลัง upsert ครบสอง plane ใน transaction เดียวกัน · ข้าม permission ที่ policy อ้างอยู่แล้วใน statement ใดก็ได้ (deny/condition ไม่ถูกทับ) · ลง allow statement ไม่มี condition ตัวเก่าสุดของ plane ไม่มีก็สร้าง · ถอดออกในหน้า Policy Generator จะกลับมาในรอบ sync ถัดไป (จำกัดด้วย deny) |
| security | flag ไม่อยู่ใน `CreatePolicyDTO` — global `whitelist: true` ตัดทิ้ง (ไม่งั้นใครมี `policy:update` ก็ติด flag ให้ตัวเองได้) · `PolicyResponseDTO` แสดงแบบอ่านอย่างเดียว · smoke ยิง `POST /policies` พร้อม `is_super_admin: true` แล้วเช็คใน DB ว่าเป็น false |
| deploy | `deploy-app.sh` เพิ่ม `presync_permissions` (best-effort) **ก่อน** `run_migrations` — ปิดกับดักลำดับใน deploy ปกติ · fail ได้ถ้า migration ของ `erp_iam` รอบนั้นเพิ่มคอลัมน์ที่ sync ใหม่อ่าน (**deploy รอบนี้เองจะ fail ตรงนั้นแน่นอน** เพราะ `is_super_admin` ยังไม่มี — ตั้งใจ, warn แล้วไปต่อ) · sync หลัง migrate ยังเป็นรอบจริง |
| UI | หน้า "ประวัติการ Sync Permissions" มีคอลัมน์ "Grant Super Admin" · toast ของปุ่ม Sync บอกจำนวน |
| เทสต์ | unit `super-admin-grant.util.spec.ts` (libs/database) + `permissions-sync.service.spec.ts` (iam) · smoke ใหม่ `super-admin-auto-grant.smoke.mjs`: ยิง `POST /permission-syncs` จริง → เช็ค Postgres ว่า policy flag ไม่ขาด permission ใดเลย → รอบสอง `auto_granted_count = 0` (idempotent) → flag ตั้งผ่าน API ไม่ได้ |

**บั๊กที่ smoke จับได้ (แก้แล้ว)** — `INSERT … SELECT pol.id, 'allow', $1 … WHERE ps.plane = $1` → Postgres `text versus character varying` (อนุมานชนิด `$1` สองที่ไม่ตรงกัน) → ทั้ง sync rollback · unit test มองไม่เห็นเพราะ mock SQL · แก้เป็น `$1::varchar` ทั้งสองจุด

**ผลบน DB จริง** — ก่อน sync superadmin ขาด 4 ตัว ฝั่ง ui ทั้งหมด (`frontend-web` `page:view_reports` + 2 component, `iam` `page:view_dashboard`) · sync รอบแรก (smoke) grant 4 ตัวนั้น · รอบสอง 0 · CLI `permissions:sync` 0 · ทดสอบเส้น "policy flag ใหม่ยังไม่มี statement" ใน transaction ที่ ROLLBACK: สร้าง allow statement ทั้งสอง plane (target `*`/`*` และ `frontend-ui`/`*`) + grant 294 (256 api + 38 ui) รอบสอง 0 · smoke ทิ้ง policy `POL_SMOKE_SUPER_<ts>` ไว้หนึ่งแถว (soft-deleted ถูกต้อง)

**deploy (run `36998378762`)** — presync **ผ่าน ไม่ได้ fail** อย่างที่คาดไว้ (migration ถูกรันบน DB จริงไปก่อน deploy คอลัมน์จึงมีแล้ว) · ทั้ง presync และ sync หลัง migrate: `Added 0 · Unchanged 294 · Auto-granted 0` (4 ตัวถูก grant ไปแล้วตอน smoke) · ⚠️ commit แรก `e17ec65` pin submodule ที่ push ไม่ขึ้น (non-fast-forward — มี commit ของเพื่อนร่วมทีมเข้ามาก่อน) → rebase + push แล้ว bump pin ใหม่ใน `7a7318d` · deploy ไม่ได้ checkout submodule จึงไม่กระทบ

**ทดสอบบนโดเมน (iam `/health` = `7a7318d`)** — `super-admin-auto-grant.smoke.mjs` ผ่าน (sync 0, ไม่มีช่องว่าง, รอบสอง 0, ตั้ง flag ผ่าน API ไม่ได้) · `admin-pages.smoke.mjs` ผ่าน · หน้า `/views/permission-sync-logs` มีคอลัมน์ "Grant Super Admin" · login ใหม่เป็น superadmin → `GET /auth/me` ได้ permission 292 รายการ รวม 4 ตัวที่ grant ใหม่ (`page:view_dashboard`, `page:view_reports`, 2 component) · 292 ไม่ใช่ 294 เพราะ session เก็บตามชื่อ และ `page:view_dashboard` (frontend-web + iam) กับ `expiry_alert:view` (report-bc + inventory-bc) ซ้ำข้ามบริการ — ครบแล้ว
**ทดสอบบนโดเมนรอบสอง — 14/14 ผ่าน** (สคริปต์อยู่ใน scratchpad ไม่ commit · ใช้ policy ทิ้ง `POL_LIVE_AUTOGRANT_<ts>` ผ่าน API จริง flag ด้วย SQL เพราะ API ตั้งไม่ได้ · **ไม่แตะ superadmin ตัวจริง**): ① `POST /policies` ส่ง `is_super_admin: true` → false · `GET /policies/:id` แสดงค่า ② ตั้ง deny `brand:view` + allow มี condition `brand:update` แล้ว sync → grant 292 = 294 − 2 (deny ไม่ถูกทับ, conditional ไม่ถูกซ้ำเป็น allow เปล่า) · สร้าง allow statement ให้ plane ละหนึ่ง target ตรง seed · Postgres: อ้างครบ 294 · `GET /permission-syncs/:id` มี `auto_granted` ③ sync ซ้ำ → 0 ④ ถอด `brand:create` ผ่าน `PUT /policies/:id/statements` (Policy Generator) → sync คืนให้ตัวเดียวพอดี ⑤ ปลด flag แล้วถอดอีกครั้ง → sync ไม่คืน · ทุกรอบ superadmin ตัวจริงได้ 0 และหลังจบ gap = 0 · ของทดสอบ: policy ทิ้ง 5 แถว (smoke 2 + สคริปต์ 3) soft-deleted ทั้งหมด ไม่ flag ไม่ผูก role · `permission_sync_logs` เพิ่มแถวตามรอบที่ยิง (เป็นประวัติ ไม่ลบ)
**กับดักสคริปต์ (ไม่ใช่บั๊กระบบ)** — `brand:delete` ไม่มีใน catalog (inventory-bc มีแค่ create/view/update) → id ว่าง → 400 "must be a UUID" · `PUT /policies/:id/statements` ตอบ **204** ไม่ใช่ 200

**ข้อควรรู้** — permission **ไม่อยู่ใน JWT** (payload มีแค่ sub/username/fullname/email/jti) อยู่ใน Redis session ที่สร้างตอน login → ตรวจด้วย `GET /auth/v1/auth/me`
**ไม่ได้แตะ** — grant migration เก่าทั้ง 68 ไฟล์ (รันไปแล้ว ไม่มีผล) · policy อื่น (`POL_STAFF_GENERAL_ACCESS`) ยังต้องใช้ grant migration เหมือนเดิม

### 2026-09-30 · หน้า admin ใบตัดเครดิต / ใบคืนเงิน (CA / RFD / SCA / SRF) ✅ **implement + permissions + verify iam + smoke + ดูหน้าจริงด้วย headless Chromium + deploy + ทดสอบบนโดเมน** · `fdb8f96`

| | ของใหม่ |
|---|---|
| ขอบเขต | ผู้ใช้เลือก **ดู + จัดการ** — รายการ (ค้นเลข/ชื่อคู่ค้า, กรองสถานะ, เรียง, แบ่งหน้า, คอลัมน์ audit) · dialog รายละเอียดรายบรรทัด (เครดิตจาก → นำไปตัด/คืนเป็น) · ยืนยัน DRAFT · ลบ DRAFT · ยกเลิก SUBMITTED พร้อมเหตุผล · พิมพ์ (เปิด PDF แท็บใหม่) · **ไม่มีฟอร์มสร้าง** (จับคู่แหล่งเครดิตกับใบค้างเป็นงาน FE หลัก) — เป็นหน้าเอกสารธุรกรรมชุดแรกใน admin console |
| โครง | 4 route แต่ template เดียว `views/pages/credit-documents/index.ejs` + `CreditDocumentsViewController` (4 `@Get`) · JS ร่วม `credit-documents.service.js` (ตาราง `KINDS` = path / resource / party / dateField / relations ต่อเอกสาร) + `credit-document-page.js` · แต่ละหน้ามี bundle ของตัวเอง (`public/pages/<route>/js`) หน้าบอก bundle ว่าเป็นเอกสารไหนผ่าน `data-credit-document-page` · sidebar กลุ่มใหม่ "เครดิตและการคืนเงิน" · `formatAmount` ย้ายไป `utils.js` (ใช้ซ้ำครั้งที่สอง) · `.um-summary-value-text` ใน `table.css` |
| permissions | `page:view_credit_applications` / `_customer_refunds` / `_supplier_credit_applications` / `_supplier_refunds` ใน `ui-permissions.manifest.json` — **sync แล้ว** + grant `GrantCreditDocumentPagePermissionsToMockPolicies` **รันแล้ว** (4 × 2 policy) · ปุ่มในแถวใช้สิทธิ์ api ของเอกสารเอง (`credit_application:submit` ฯลฯ) ไม่มี `component:*` ใหม่ |
| เทสต์ | unit `credit-documents.controller.spec.ts` · smoke ใหม่ `credit-documents-pages.smoke.mjs` (needs finance-bc) — ดึง `relations` / ฟิลด์ค้นหา / ฟิลด์วันที่ **ออกจาก bundle ที่ build จริง** แล้วยิง finance-bc ตรง ๆ (relation ผิด = 400002 ตอนเปิด dialog ซึ่งเทสต์อื่นมองไม่เห็น) · `admin-pages.smoke.mjs` เพิ่ม 4 หน้า + กลุ่ม nav + ตรวจลำดับคอลัมน์ audit ด้วย label "จัดการ" แทน class แรก (คอลัมน์เงินชิดขวาก็ใช้ `um-th-right`) · ดูหน้าจริงด้วย playwright + headless Chromium (Chrome extension ต่อไม่ได้): 4 หน้าโหลดรายการ, dialog รายละเอียดถูก, filter CANCELLED ถูก, **ไม่มี JS error** |

**ทดสอบบนโดเมน (หลัง deploy `fdb8f96`)** — headless Chromium login จริงผ่านหน้า login ของ console: sidebar แสดงกลุ่มใหม่ครบ 4 รายการ (สิทธิ์ `page:view_*` ใช้ได้บน prod) · ทั้ง 4 หน้าโหลดรายการ (CA 12 / RFD 17 / SCA 11 / SRF 11 แถว) · dialog รายละเอียดแสดงบรรทัดถูก · **กดปุ่มพิมพ์จริงทั้ง 4 หน้า** → `POST …/print` 200 → เปิดแท็บ PDF (`%PDF-`) · ไม่มี JS error บนหน้าใหม่ (มีแค่ fetch ของ dashboard ที่ถูก abort เพราะสคริปต์เปลี่ยนหน้าหนีเอง)
**ยังไม่ได้ทดสอบกับตา** — ปุ่มยืนยัน/ลบ/ยกเลิกบนหน้า (บน dev ไม่มี DRAFT/SUBMITTED ค้าง — smoke ล้างเองทุกรอบ); endpoint เดียวกัน smoke ของ finance-bc ครอบแล้ว ส่วนการผูกปุ่ม smoke ตรวจว่าทุก handler อยู่ใน bundle
**ข้อควรรู้ทดสอบ headless บนเครื่อง** — service ฟัง IPv4 แต่หน้า login ยิง `localhost` → Chromium ต้อง `--host-resolver-rules=MAP localhost 127.0.0.1` · `--keep-alive` ของ verify ไม่ได้อยู่ยาว (service ปิดเองระหว่างทาง) — สตาร์ท `node dist/apps/<bc>/main` เองจะนิ่งกว่า

### 2026-09-29 · พิมพ์ใบตัดเครดิต / ใบคืนเงิน ทั้งลูกค้าและผู้ขาย ✅ **implement + permissions + ลงทะเบียน template + verify finance-bc + smoke + deploy + ทดสอบบนโดเมน** · `04c81de`

| | ของใหม่ |
|---|---|
| endpoint | `POST /credit-applications/{id}/print`, `/customer-refunds/{id}/print`, `/supplier-credit-applications/{id}/print`, `/supplier-refunds/{id}/print` — body แบบใบวางบิล (`locale`, `idempotency_key`, `print_reason`) · mapper `customer-credit-print-params.util.ts` / `supplier-credit-print-params.util.ts` |
| template | ไฟล์เดียว `apps/report-bc/.../templates/credit-document.html` (แถว = เครดิตจาก → นำไปตัดใบ/คืนเป็น) — ข้อความที่ต่างกันมาเป็น params · **สร้างแถว `print_templates` + `document_types` 4 ชุดผ่าน API ของ report-bc บน DB จริงแล้ว** (`credit_application`, `customer_refund`, `supplier_credit_application`, `supplier_refund` — banded, A4) · สคริปต์ลงทะเบียนอยู่ใน scratchpad ไม่ได้ commit (ทำตาม `_README.md`: HTML ใน repo คือต้นฉบับ แถวใน DB คือของจริง) |
| permissions | `*:print` 4 ตัว — sync แล้ว + grant `1790687142030-GrantCreditDocumentPrintPermissionsToMockPolicies` รันแล้ว (4 / 28) |
| เทสต์ | unit `customer-credit-print-params.util.spec.ts`, `supplier-credit-print-params.util.spec.ts` · smoke `customer-credit` / `supplier-credit` พิมพ์จริงทั้งสองเอกสาร ตรวจ snapshot ใน `document_prints` (ชื่อเอกสาร + จำนวนบรรทัด) และดาวน์โหลด PDF (`%PDF-`) |

**ทดสอบบนโดเมน (หลัง deploy `04c81de`)** — smoke `customer-credit` + `supplier-credit` ผ่าน wrapper ที่ชี้ไปโดเมน: ALL PASS ทั้งคู่ · พิมพ์ได้จริง 4 ใบ (CA-2026-00011, RFD-2026-00016, SCA-2026-00009, SRF-2026-00009) และ**เปิดดู PDF ด้วยตาแล้ว** — หัวเอกสาร/ผู้ออก/แถว เครดิตจาก → นำไปตัด·คืนเป็น/ยอดรวม/ช่องเซ็นถูกทั้ง 4 ใบ ·
เจอ 1 จุด: ใบฝั่งผู้ขายป้ายคู่ค้าเป็น `ผู้ขาย / CUSTOMER` → แก้เป็น `ผู้ขาย / SUPPLIER` ใน `supplier-credit-print-params.util.ts` + เพิ่ม assert `party_label` ใน unit spec

**ยังไม่มี** — หน้า admin ของ 4 เอกสาร

### 2026-09-27 · AR aging แบบเดียวกับ AP: `credit_available` + `net_total` ✅ **implement + verify finance-bc + smoke + deploy + ทดสอบบนโดเมน** · `e24d0e7`

| | ของใหม่ |
|---|---|
| `GET /receipt-agings` | แถวใบกำกับ = total − ใบลดหนี้ − เครดิตที่ตัดเข้า − ที่รับชำระ (ไม่ติดลบ — ตัวเลขเดียวกับ `findOutstanding`) · **ใบลดหนี้ไม่เป็นแถวติดลบใน bucket แล้ว** · `credit_available` (ส่วนเกินใบลดหนี้ + เงินรับล่วงหน้าที่ยังไม่ใช้, `sumAvailableCredit`) · `net_total` · ลูกค้าที่มีแต่เครดิตมีแถว (เดิมกรองแถว net ≤ 0 ทิ้ง) |
| **พฤติกรรมที่เปลี่ยน** | ลูกค้าที่มีใบลดหนี้: ตัวเลขใน bucket เปลี่ยน — ใบลดหนี้เคยลงช่อง `no_due_date` เป็นยอดติดลบ ตอนนี้หักที่ช่องของใบต้นทาง · `total` = ผลรวมยอดค้างรายใบ (ไม่หักเครดิตส่วนเกิน) — ของเดิมที่ต้องการยอดสุทธิให้ใช้ `net_total` |
| วงเงินเครดิต | `findCustomerOutstanding` ไม่เปลี่ยน · พิสูจน์แล้วว่าเท่ากับ max(0, total − ส่วนของใบลดหนี้ใน credit_available) — เงินรับล่วงหน้าไม่ลดวงเงิน โดยตั้งใจ |
| เทสต์ | unit `receipts.service.spec.ts` +2 (เดิมไม่มีเทสต์ aging) · smoke `customer-credit` ตรวจ `credit_available` +367.5 และ `total` ไม่เปลี่ยน |
| หลัง deploy `e24d0e7` | smoke บนโดเมน `customer-credit` / `supplier-credit` / `receipt-adjustment-guards` **ผ่านทั้งหมด** · ชุดใบลดหนี้ 2 **7/7** · aging ยิงสด **4/4** อ่าน `net_total`: 642 → ออกใบลดหนี้ 267.5 → 374.5 → คืนเงินครบ → 642 (สคริปต์เดิมที่อ่าน `total` ได้ 642 ตลอด — ตรงกับพฤติกรรมใหม่ที่ตั้งใจ) |

### 2026-09-27 · AP aging แสดงยอดที่ผู้ขายติดเรา + ปิดช่องดึงเครดิตเกินส่วนเกินกลุ่มใบลดหนี้ ✅ **implement + verify finance-bc + smoke + deploy + ทดสอบบนโดเมน** · `c5982a7`

| | ของใหม่ |
|---|---|
| AP aging | `GET /ap-invoice-agings` แต่ละแถวเพิ่ม `credit_available` (ส่วนเกินใบลดหนี้ผู้ขาย + เงินจ่ายล่วงหน้าที่ยังไม่ใช้ — **ไม่** นับรวมใน bucket/`total`) และ `net_total = total − credit_available` · ผู้ขายที่มีแต่เครดิตได้แถวของตัวเอง (`document_count: 0`) · `APInvoicesService.resolveSupplierCredit` → `sumAvailableCredit` · field ใหม่เท่านั้น ของเดิมไม่เปลี่ยนความหมาย |
| bug 19 | ใบลดหนี้หลายใบบนใบต้นทางเดียวแชร์ส่วนเกินก้อนเดียว แต่ตรวจทีละใบ → เอกสารเดียวดึงจากสองใบเกินได้ · `resolveCreditNoteGroups` + ตรวจเพิ่มใน `assertSourcesAvailable` (ทั้ง `customer-credit` และ `supplier-credit`) → **409** |
| เทสต์ | unit `ap-invoices.service.spec.ts` +2 (credit ข้างแถว, ผู้ขายที่มีแต่เครดิต) · smoke `supplier-credit` ตรวจ aging `credit_available` +367.5 · smoke `customer-credit` เคสสองใบลดหนี้แชร์ส่วนเกิน 300 → 409 |

**หลัง deploy `c5982a7`** — smoke บนโดเมน `supplier-credit` (aging `credit_available` +367.5) + `customer-credit` (สองใบลดหนี้แชร์ส่วนเกิน 300 → 409) + `receipt-adjustment-guards` **ผ่านทั้งหมด** · ฝั่งซื้อ **4/4** · aging ขาย **4/4**
**AR aging** — ทำแบบเดียวกันแล้ว (รายการถัดขึ้นไป)

### 2026-09-27 · เครดิตผู้ขาย: ใบตัดเครดิตผู้ขาย (SCA-) + ใบรับคืนเงินจากผู้ขาย (SRF-) + ยกเลิกใบแจ้งหนี้ใต้ใบลดหนี้ผู้ขาย → 409 ✅ **implement + migrate + permissions + verify finance-bc + smoke + deploy + ทดสอบบนโดเมน** · `c139782`

**ที่มา** — ต่อจากเครดิตลูกค้า (รายการถัดลงไป) ฝั่งเจ้าหนี้ · srs-p5 `#supplier-credit` · bugfix-log bug 18

| | ของใหม่ |
|---|---|
| โมดูล | `finance-bc/modules/supplier-credit` — กระจกของ `customer-credit` (สร้างด้วยการแปลงโค้ดแล้วแก้จุดที่บัญชีกลับทิศ): `/supplier-credit-applications` (ไม่ลง GL), `/supplier-refunds` (Dr เงินสด / Cr เจ้าหนี้) |
| schema | `supplier_credit_applications` (+ lines, counters), `supplier_refunds` (+ lines, counters) + voucher `SUPPLIER_REFUND` — migration `1790580943187-AddSupplierCredit` **รันแล้ว** · ชื่อ FK ของบรรทัดย่อเป็น `fk_supplier_credit_application_lines_application_id` (ชื่อเต็ม 67 ตัวเกินเพดาน 63 ของ Postgres จะถูกตัดเงียบ ๆ แล้ว generate ครั้งหน้าเห็นเป็น diff) |
| permissions | `supplier_credit_application:*` / `supplier_refund:*` — **sync แล้ว** + grant `1790580984628-GrantSupplierCreditPermissionsToMockPolicies` **รันแล้ว** (10 / 70 statement) |
| ผูกกับของเดิม | ยอดค้างจ่าย −เครดิตที่ตัดเข้า ใน `PaymentEntriesService` (เพดาน PAY) และ `APInvoicesService.findOutstanding` (AP aging) · ยกเลิก PAY: `assertSupplierCreditNotUsedElsewhere` · ยกเลิก AP invoice: `assertNothingStillAdjustsOrCredits` |
| บั๊กที่ปิดไปด้วย | ยกเลิกใบแจ้งหนี้ผู้ขายได้ทั้งที่ใบลดหนี้ผู้ขาย SUBMITTED ยังอ้างอยู่ → ตอนนี้ **409** |
| เทสต์ | unit `supplier-credit/*.spec.ts` (16) + `ap-invoices` (+3) + `payment-entries` (+1) — รวม finance-bc 549 · smoke `supplier-credit.smoke.mjs` (PO 6 → GR → ใบแจ้งหนี้ A 4 / B 2 → จ่าย A เต็ม → คืน 1 → ใบลดหนี้ → จ่ายล่วงหน้า 100 → ตัดเครดิต 100+60 เข้า B → ผู้ขายคืน 167.5 · guard 5 ข้อ → 409 · เก็บกวาด ledger 0 ล็อต 0) |

**หลัง deploy `c139782`** — smoke บนโดเมน `supplier-credit` (SRF-2026-00002) + `customer-credit` + `ap-invoice-submit-guard` + `goods-receipt-cancel-guard` **ผ่านทั้งหมด** · ฝั่งซื้อ **4/4** · ชุดใบลดหนี้ 2 **7/7**
**ยังไม่มี** — ส่วนเกินที่ผู้ขายติดเรา (เครดิตผู้ขาย) ไม่แสดงเป็นยอดติดลบใน AP aging · แบบฟอร์มพิมพ์ SCA/SRF

### 2026-09-27 · เครดิตลูกค้า: ใบตัดเครดิต (CA-) + ใบคืนเงิน (RFD-) ✅ **implement + migrate + permissions + verify finance-bc + smoke + deploy + ทดสอบบนโดเมน** · `2a25f15`

**ที่มา** — งานค้างข้อ 1 (refund เมื่อออกใบลดหนี้หลังรับชำระเต็ม) แบบ ค. ที่ผู้ใช้เลือก: รองรับทั้งหักบิลถัดไปและคืนเงิน · ออกแบบใน `srs-p5.html` `#customer-credit`

| | ของใหม่ |
|---|---|
| โมดูล | `finance-bc/modules/customer-credit` — `CreditApplicationsService` (`/credit-applications`, ไม่ลง GL), `CustomerRefundsService` + `CustomerRefundGlPostingService` (`/customer-refunds`, Dr AR / Cr Cash) · ไม่มี PUT (ลบ DRAFT แล้วสร้างใหม่) |
| schema | `credit_applications`, `credit_application_lines`, `credit_application_number_counters`, `customer_refunds`, `customer_refund_lines`, `customer_refund_number_counters` + `ledger_entries.voucher_type` เพิ่ม `CUSTOMER_REFUND` — migration `1790552873158-AddCustomerCredit` **รันกับ DB แล้ว** |
| permissions | `credit_application:*` / `customer_refund:*` (create/view/delete/submit/cancel) — **sync แล้ว** + grant `1790552962027-GrantCustomerCreditPermissionsToMockPolicies` **รันแล้ว** (catalog มีก่อน migration จึงไม่ติดกับดักลำดับ deploy) |
| คำนวณ | `customer-credit/utils/customer-credit.util.ts` — แหล่งเดียวของเครดิตคงเหลือ, ยอดที่ตัดเข้า, guard `assertCreditNoteGroupsCovered` · ยอดค้าง −เครดิตที่ตัดเข้า ใน `PaymentEntriesService` (bound + findOutstanding), `BillingNotesService`, `PaymentSchedulesService`, `ReceiptsService` (ยอดค้างลูกค้า + aging — ใบลดหนี้นับติดลบเฉพาะส่วนที่ยังไม่ถูกใช้) |
| guard | ยกเลิกการรับชำระที่เป็นแหล่งเครดิต / ที่ทำให้ส่วนเกินของใบลดหนี้หาย · void ใบลดหนี้ที่ถูกใช้ · void ใบที่ถูกตัดเครดิต · ยกเลิกใบตัดเครดิตที่ทำให้ส่วนเกินหาย → **409** ระบุเลขใบ |
| เทสต์ | unit ใหม่ `credit-applications.service.spec.ts` (11), `customer-refunds.service.spec.ts` (5) + guard ใน `payment-entries` (+2), `receipts` (+2) · spec เดิม 4 ไฟล์ mock util นี้ · smoke `customer-credit.smoke.mjs` (สร้างเอง: ใบกำกับ 2 · ใบลดหนี้ 1 · รับชำระ 2 · ตัดเครดิต 100+60 → B ค้าง 375 · คืน 167.5 · 167.51 → 409 · guard 4 ข้อ → 409 · เก็บกวาด ledger สุทธิ 0) |

**หลัง deploy `2a25f15`** — smoke บนโดเมน `customer-credit` + `receipt-adjustment-guards` + `receipt-void-guard` **ผ่านทั้งหมด** (RFD-2026-00002) · ชุดใบลดหนี้ 2 **7/7** · ฝั่งซื้อ **4/4** · aging ยิงสด **4/4**: จ่ายครบ 642 → ออกใบลดหนี้ 267.5 → aging 374.5 → คืนเงินครบ → 642 · เก็บกวาดทุกบัญชีสุทธิ 0
**เปลี่ยนจากที่เสนอผู้ใช้** — ใบคืนเงินเป็นเอกสารแยก (`customer_refunds`, เลข `RFD-`) แทน `payment_type = REFUND` บน `payment_entries`: payment_entries แตกทาง RECEIVE/PAY ผ่านตรรกะหลายสกุลเงิน + WHT ราว 15 จุด · ผลที่ผู้ใช้อนุมัติยังครบ (เลข RFD- แยก, Dr AR / Cr Cash, ไม่มีแบบฟอร์มพิมพ์รอบแรก)
**ตกหล่นระหว่างทาง (แก้แล้ว)** — grant migration รอบแรกถูกสร้างด้วยรายการ `pos_sale:*` (สคริปต์แทนที่ไม่ติด) รันเป็น no-op เพราะ `NOT EXISTS` · ลบแถวใน `erp_iam.migrations` แก้ไฟล์ แล้วรันใหม่ (ไม่ใช้ revert เพราะ `down()` จะลบสิทธิ์ `pos_sale`) · ไฟล์ไม่เคย commit/deploy
**ยังไม่มี** — ฝั่งซื้อ (ผู้ขายคืนเงิน/เครดิตผู้ขาย) · แบบฟอร์มพิมพ์ CA/RFD · หน้า admin

### 2026-09-27 · ยอดค้างชำระหักใบลดหนี้ (ขาย + ซื้อ) ✅ **ทดสอบสด + แก้ + verify finance-bc + smoke + deploy + ทดสอบซ้ำบนโดเมน** · `a577f06`

**ที่มา** — ทดสอบสดรอบที่ 2 ของ CN/DN หลัง deploy `cd271d7` (ชุดแรกซ้ำ **14/14 ผ่าน**) · ชุดที่ 2: 7 เคส ผ่าน 4 · ไม่ผ่าน 3 จากต้นเหตุเดียว — `bugfix-log.html` bug 17

| | ผล |
|---|---|
| ถูกต้องอยู่แล้ว | ภ.พ.30 หักใบลดหนี้ในงวด (`sales_standard_vat_price` −500, `output_vat` −35) · aging ฝั่งขาย −535 · รับชำระตัดใบลดหนี้ → 400 · รับชำระตัดใบเพิ่มหนี้ได้ |
| บั๊ก | รับชำระ 1,337.50 บนใบที่ลดหนี้ 535 แล้วได้ → ลูกหนี้ −535 · หลังจากนั้นยอดจริง 802.50 กลับรับไม่ได้ (ค้าง 0) · ใบวางบิลตอบ "already settled" |
| แก้ | ยอดค้าง = total − ใบลดหนี้ − allocated ใน `PaymentEntriesService` (RECEIVE + **PAY**), `findOutstanding` (ขาย + `APInvoicesService`), `BillingNotesService` · utils `receipt/utils/credited-by-receipt.util.ts`, `ap-invoice/utils/credited-by-ap-invoice.util.ts` |
| ฝั่งซื้อ | ช่องเดียวกัน พบจากโค้ด · AP aging เคยนับใบแจ้งหนี้ผู้ขายเต็มหน้าใบ ตอนนี้หักแล้ว |
| หลัง deploy `a577f06` | ขายชุด 1 **14/14** · ชุด 2 **7/7** (รับชำระเต็ม 1,337.50 → 400 "outstanding 802.5", ยอดสุทธิรับได้, ใบวางบิล 802.5) · **ซื้อยิงสดครั้งแรก 4/4**: PO → GR 4 ชิ้น → APINV-2026-00019 1,070 → คืน 1 ชิ้น → APCN-2026-00002 267.50 → จ่าย 1,070 → 400 · จ่าย 802.50 ได้ · เจ้าหนี้ `2120-01` สุทธิ 0 · AP aging 802.50 · เก็บกวาดแล้ว ล็อต `LIVE-APCN-*` = 0 และทุกบัญชีสุทธิ 0 (บรรทัดกลับรายการมี `is_cancelled=true` — ตรวจยอดสุทธิให้รวมทุกบรรทัด) |
| เทสต์ | unit +4 + util spec ใหม่ · smoke `receipt-adjustment-guards.smoke.mjs` ข้อ D |
| docs | `bugfix-log.html` bug 17 · `srs-p5.html` RULE · OUTSTANDING IS NET OF CREDIT NOTES · `api-workflow-guide.html` แถว C4 + CREDIT_NOTE |

**งวดชำระ — ทำแล้ว (รอบถัดมา, ยังไม่ commit ณ ตอนเขียน)**: `PaymentSchedulesService.findStatusByReceipt()` หักใบลดหนี้จากงวดท้ายสุดก่อน (field ใหม่ `credited` ใน response) แล้วเงินรับชำระตัดงวดเก่าสุด · unit +2 · smoke ข้อ E (321 + 214 → ค้าง 267.5 + 0, credited 53.5 + 214)
**ยังไม่รวม** — ใบวางบิล/รับชำระที่ **ISSUED ก่อน** ออกใบลดหนี้ไม่ถูกปรับตาม (ใบลดหนี้ที่ออกหลังรับชำระเต็ม = ต้องคืนเงินลูกค้า — ยังไม่มีเอกสาร refund)

### 2026-09-27 · ใบลดหนี้/ใบเพิ่มหนี้ฝั่งขาย: เพดาน + ใบต้นทางต้องยังยืนอยู่ ✅ **ทดสอบสด + แก้ + verify finance-bc + smoke**

**ที่มา** — ข้อ 2 ของรายการค้าง: ยิงสดบนโดเมนจริง 13 เคส (สคริปต์ใน scratchpad ไม่ได้ commit) · ผ่าน 10 · ไม่ผ่าน 3 — `bugfix-log.html` bug 16

| | ผล |
|---|---|
| ถูกต้องอยู่แล้ว | เลข `CN-`/`DN-` แยกชุด · สืบทอด `vat_rate` 7% · GL ใบลดหนี้ Dr 4100-01 500 + Dr 2135-00 35 / Cr 1130-01 535 · ใบเพิ่มหนี้กลับทิศ · void ทั้งสองแบบกลับรายการสุทธิ 0 ต่อบัญชี · 400 เมื่อไม่มีเหตุผล / ไม่อ้างใบต้นทาง / อ้างใบลดหนี้ |
| A ใบลดหนี้เกินใบต้นทาง | 13,375 บน 1,337.50 ออกเลขได้ → `assertCreditNoteWithinReference()` ≤ total + DN ISSUED − CN ISSUED อื่น → **409** (create/update + issue) |
| B void ใบต้นทางใต้ CN/DN ISSUED | → `assertNothingStillCollects` นับ CN/DN ISSUED → **409** ระบุเลข |
| C issue CN DRAFT หลังใบต้นทาง void | → `assertReferenceStillAdjustable()` ล็อกใบต้นทาง ต้อง ISSUED → **409** ก่อนออกเลข |
| เทสต์ | unit `receipts.service.spec.ts` +6 (harness: `issuedAdjustments`, `manager.find(Receipt)` แยกจากบรรทัด) · smoke `receipt-adjustment-guards.smoke.mjs` (finance-bc) |
| docs | `bugfix-log.html` bug 16 · `srs-p5.html` RULE ใหม่หลัง §86/22 INHERITS · `api-workflow-guide.html` แถว C1 + ตาราง CREDIT_NOTE |

**เลขตามกฎหมายที่ใช้ไปในการทดสอบ** (void คงไว้ทั้งหมด): `INV-2026-00022…00024`, `CN-2026-00001…00003`, `DN-2026-00001` + smoke ใช้ INV/CN เพิ่มรอบละ 1 เลข — ต้องรวมอยู่ในการล้างข้อมูลก่อน go-live
**ยังไม่ทดสอบ** — ใบลดหนี้ใน ภ.พ.30 (หักภาษีขายในงวด) · ใบวางบิล/การรับชำระที่ตัดใบเพิ่มหนี้ · aging เมื่อมีใบลดหนี้

### 2026-09-27 · submit ลูกบนแม่ที่ยกเลิกแล้วถูกปฏิเสธ (SO→DN, GR→AP) + ยกเลิก GR ใต้ใบแจ้งหนี้ SUBMITTED ✅ **แก้ + verify sales-bc/finance-bc/inventory-bc + smoke + deploy + ทดสอบบนโดเมนจริง** · `0c48cd1`

**ที่มา** — ไล่ข้อ 1 ของรายการค้าง (ยกเลิกผิดลำดับ 4 จุด) จากโค้ด: ลูก DRAFT ไม่ขวางการยกเลิกแม่ และ `submit()` ของลูกไม่เช็กแม่ซ้ำ — `bugfix-log.html` bug 15

| จุด | ผล |
|---|---|
| ใบเสนอราคาที่แปลงเป็น SO แล้ว | มี guard อยู่แล้ว → 409 · ทดสอบสดแล้วใน smoke ใหม่ |
| PO ขณะมี GR DRAFT | ปลอดภัยอยู่แล้ว — `GoodsReceiptsService.submit()` ดึง PO ใหม่ เช็ก SENT/PARTIAL → 400 |
| SO ขณะมี DN DRAFT/รออนุมัติ | **รั่ว** — submit/approve ตัดสต็อกจริง + บวก `delivered_qty` บน SO ที่ CANCELLED · แก้: `DeliveryNotesService.assertSalesOrderStillDeliverable()` ใน `submit()` (ก่อนเช็กวงเงิน) และ `approve()` → **409** |
| GR ขณะมี AP invoice DRAFT | **รั่ว** — submit ตั้งหนี้สำหรับของที่ถูกกลับออกแล้ว · แก้: `APInvoicesService.submit()` เช็ก `grn_status === SUBMITTED` ต่อบรรทัด → **409** ก่อนลง GL |
| GR ขณะมี AP invoice **SUBMITTED** (เจอระหว่างทาง) | **รั่ว** — ล็อตยังไม่ถูกเบิกก็ยกเลิกได้ หนี้ผู้ขายค้างโดยไม่มีของ · แก้: RPC ใหม่ `financeBc.apInvoice.findSubmittedNumbersForGoodsReceipt` (`APInvoiceEventsController` ใหม่ + `APInvoicesService.findSubmittedNumbersForGoodsReceipt`) · inventory-bc `APInvoicesProxyService` + `GoodsReceiptsService.assertNotBilled()` ก่อนเปิดทรานแซกชัน → **409** ระบุเลขใบ / **503** ถ้า finance-bc ไม่ตอบ |
| เทสต์ | unit `delivery-notes.service.spec.ts` (+3), `ap-invoices.service.spec.ts` (+3), `goods-receipts.service.spec.ts` (+2) · smoke `delivery-note-submit-guard.smoke.mjs` (sales-bc), `ap-invoice-submit-guard.smoke.mjs` (finance-bc), `goods-receipt-cancel-guard.smoke.mjs` (inventory-bc — ใช้ `GRN-2026-00001` ที่มี APINV-00001/00002 ผูก ไม่สร้างเอกสาร) |
| docs | `bugfix-log.html` bug 15 · `api-workflow-guide.html` `#draft-child-under-cancelled-parent-2026-09-27` + แถว A3 · `srs-p3.html` D3 · `srs-p4.html` sequence DN submit · `srs-p5.html` RULE AP 3-WAY MATCH |

**ทดสอบบนโดเมนจริงหลัง deploy (2026-09-27)** — ทั้ง 3 BC รายงาน `version=0c48cd1…` · รัน smoke 4 ไฟล์ (3 ไฟล์ใหม่ + `delivery-note-cancel-guard`) ผ่านโดเมนแทน localhost → **4/4 ผ่าน** · ตรวจ Postgres: SO-2026-00009 CANCELLED `delivered_qty=0` ไม่มี DN ค้าง · APINV ทดสอบถูกลบ ไม่มี ledger · GRN ทดสอบ CANCELLED ล็อต `available_qty=0` stock movement สุทธิ 0 · `GRN-2026-00001` ยัง SUBMITTED
**ลูก DRAFT: กันที่ submit ของลูก · ลูก SUBMITTED: กันที่การยกเลิกแม่** — ลูก DRAFT ยังไม่มีผลอะไร (ตรงกับรูปแบบ PO → GR) ส่วนลูกที่ submit แล้วมีผลจริงจึงต้องขวางแม่ (แบบ `bb77b9d`) · **GR cancel ตอนนี้พึ่ง finance-bc** — finance-bc ล่ม = ยกเลิก GR ไม่ได้ (503) โดยตั้งใจ
**smoke สองตัวนี้สร้างเอกสารจริงทุกครั้งที่ verify** (ไม่มีข้อมูลรูปนี้บน dev ให้ใช้): sales-bc ทิ้งใบเสนอราคา APPROVED + SO CANCELLED ไว้ · finance-bc ทิ้ง PO + GR CANCELLED (ล็อตรับเข้าแล้วกลับเป็น 0) และใช้เลข APINV ไป 1 เลข (ใบ DRAFT ถูกลบ) — เลขพวกนี้ไม่ใช่เลขตามกฎหมาย

### 2026-09-27 · ยกเลิก/void ผิดลำดับถูกปฏิเสธ + พิมพ์ใบรับคืนได้ ✅ **แก้ + verify + smoke + deploy** · `bb77b9d`

**ที่มา** — ยิง e2e ที่มีผลจริงบน dev (submit ทั้งสายขาย/จัดซื้อ/คลัง) แล้วยกเลิกย้อนทีละใบ รวมถึงตั้งใจยกเลิกผิดลำดับ — `bugfix-log.html` bug 12–14

| ที่ | แก้ |
|---|---|
| sales-bc | โมดูลใหม่ `delivery-note-operations` (facade + ย้าย `DeliveryNotesController`) · ยกเลิกใบส่งของ → **409** ถ้ามีใบรับคืน DRAFT/SUBMITTED ผูก — ตรวจก่อน `reverseDelivery` · `SalesReturnsService.findLiveNumbersForDeliveryNote()` |
| finance-bc | `ReceiptsService.void` → **409** ถ้ามีใบวางบิล DRAFT/ISSUED หรือการรับชำระ DRAFT/SUBMITTED ผูก (ใน transaction หลังล็อกแถว) · `BillingNotesService.findLiveNumbersForReceipt()` · `PaymentAllocationsService.findLivePaymentNumbersForReceipt()` (ไม่นับที่ยกเลิกแล้ว — POS void ยังทำงาน) · `ReceiptModule` import `BillingNoteModule` + `PaymentModule` |
| sales-bc (บั๊กแฝง) | `SalesReturnsService.print` relation `items.sales_order_item` → `items.delivery_note_item.sales_order_item` — พิมพ์ใบรับคืนพังมาตั้งแต่ `c82c964` แต่ dev ไม่เคยมีใบรับคืน |
| เทสต์ | unit `delivery-note-operations.service.spec.ts`, `receipts.service.spec.ts` (+2), `payment-allocations.live-for-receipt.spec.ts` · smoke `delivery-note-cancel-guard.smoke.mjs` (sales-bc), `receipt-void-guard.smoke.mjs` (finance-bc) — ทั้งสองไม่มีผลข้างเคียงถ้า guard ทำงาน |
| docs | `bugfix-log.html` รอบ 2 (bug 10–14 + บทเรียน) · `api-workflow-guide.html` ตารางกลับรายการ B3/C1/C3 + กล่อง `#reverse-chain-2026-09-27` |

**ข้อมูลค้างบน dev** — จากการทดสอบก่อนแก้: GL ของรายการใบส่งของ `DN-2026-00008` ยังเหลือ `1140-02 −250 / 5110-00 +250`
(ต้นทุนขายที่ไม่มีการขายจริง) · แก้ด้วย journal ปรับปรุง หรือปล่อยไว้ (ข้อมูลทดสอบ) — ยังไม่ได้ทำ
**ยังไม่ตรวจ** — ยกเลิกใบสั่งขายขณะยังมีใบส่งของ DRAFT ผูก · ยกเลิกใบรับสินค้าขณะใบแจ้งหนี้ผู้ขาย DRAFT ผูก (ถูกกันทางอ้อมด้วยล็อตถ้ามีการเบิก)

### 2026-09-27 · base operations เป็น single source of truth ทั้งระบบ (รวมใน transaction) ✅ **refactor + verify ทุก BC**

**ต้นเหตุ** — บั๊ก DELETE ซ้ำ (รายการถัดลงไป) ต้องไล่แก้ 4 ที่ เพราะ service ที่ทำงานใน transaction เรียก `super.*` ไม่ได้
(base ใช้ repository ที่ inject มาเสมอ) จึง copy การประทับ `created_by`/`updated_by`/`deleted_*` และการกรองแถวที่ลบแล้วไว้เอง

| ที่ | ของใหม่ |
|---|---|
| `libs/common` base | ทุก method รับ `manager?: EntityManager` ท้ายสุด — `findById` / `findByIdOrNull` / `create` / `update` / `delete` (ส่งมาแล้วทำงานใน transaction ของผู้เรียก) · protected `createEntity(payload)` / `updateEntity(id, patch)` typed `DeepPartial<Entity>` สำหรับเขียนข้อมูลภายในที่มีคอลัมน์นอก DTO (เลขเอกสาร, สถานะ, snapshot) โดยไม่ต้อง cast · ทั้งคู่เรียก implementation ภายในตรง ไม่ผ่าน `this.create/update` จึงไม่ recursion เมื่อ subclass override |
| services 6 BC | audit 126 service → แทนที่ของที่เขียนเองประมาณ 77 จุดด้วย `super.*` / `createEntity` / `updateEntity` (inventory 34 · finance+report 21 + ลบ cast `as unknown as` ใน tax-configs · sales/supplier/iam 22) |
| คงไว้โดยตั้งใจ (~20 จุด) | read ที่ต้อง `lock: pessimistic_write` (`loadLocked*`) · status transition ที่แก้ row ที่ล็อกแล้ว save · bulk insert audit log · read ที่จงใจไม่กรองแถวที่ลบ (`roles`/`users`) |
| เทสต์ | unit ใหม่ `base-service-operations.manager.spec.ts` (manager ทุก method + กัน recursion) · fake repo ใน spec ของ BC ได้ `target` + `preload` · เพิ่มเทสต์ hard/soft delete ของเอกสาร · ทั้ง repo 2011 เทสต์ผ่าน |
| docs | `.claude/rules/data-access.md` หัวข้อ "Inside a transaction too — pass the `manager`" · `backend-convention.html` RULE ใหม่ |

**พฤติกรรมที่เปลี่ยน (เล็กน้อย)** — ข้อความ 404 ของจุดที่แทนที่เป็นแบบ base (`<table> with ID '…' not found.` แทน `GlAccount with ID …`) exception ยังเป็น
`NotFoundException` · เอกสารที่เคยประทับแค่ `created_by` ตอนสร้าง (billing note, payment entry, fx revaluation, fiscal close) ตอนนี้ประทับ `updated_by` ด้วย ·
`updateEntity` ทำ `preload` เพิ่ม 1 SELECT ใน transaction เดิม
**ครอบคลุมด้วย typecheck/smoke เท่านั้น** — `print-templates` / `document-prints` (report-bc), update ของ delivery notes / sales returns, settings update

### 2026-09-27 · DELETE ซ้ำบนของที่ลบแล้ว → 404 และไม่เขียนทับ audit อีก ✅ **แก้ + verify ทุก BC**

**ต้นเหตุ** — `BaseServiceOperations._deleteEntity` soft delete ด้วย `update(id, …)` ไม่กรองแถวที่ลบแล้ว:
DELETE ซ้ำได้ `204` และ**เขียนทับ `deleted_at`/`deleted_by`** (ประวัติว่าใครลบครั้งแรกหาย) · เจอระหว่างยิง curl
ทั้งที่ `_deleteBulkEntities` กรอง `softDeleteFilter` อยู่แล้ว

| ที่ | แก้ |
|---|---|
| `libs/common` base | soft delete `update({ id, ...softDeleteFilter }, …)` → แถวที่ลบแล้ว `affected=0` → 404 (โค้ดเดิม) |
| service ที่ soft delete เอง | `ItemGroupsService`, `WarehousesService` (inventory-bc), `GlAccountsService` (finance-bc) → `update({ id, is_deleted: false }, …)` |
| ตรวจแล้วไม่ต้องแก้ | เอกสาร submittable 10 ตัว (`loadLocked*` กรอง `is_deleted: false` แล้ว 404 ก่อน), orphan children ใน base `update()`, `permissions-sync` (diff จากแถวที่ยัง live) |
| เทสต์ | unit ใหม่ `base-service-operations.delete.spec.ts` + เคสลบซ้ำใน `gl-accounts.service.spec.ts` · แก้ assertion ที่ตรึงรูปแบบเก่า (`customer-groups.service.spec.ts`) · smoke: `gl-accounts.smoke.mjs` และ `master-data-delete-guards.smoke.mjs` ยิง DELETE ซ้ำ → 404 + `deleted_at` ไม่เปลี่ยน (base + ที่เขียนเอง) |
| docs | `backend-convention.html` RULE ใหม่ · `api-workflow-guide.html` `#delete-twice-404-2026-09-27` · `.claude/rules/data-access.md` |

**FE ต้องรู้** — retry DELETE แล้วได้ 404 ให้ถือว่าลบแล้ว

### 2026-09-27 · master data ที่สินค้ายังอ้างอยู่ ลบไม่ได้ ✅ **implement + verify + smoke**

**ต้นเหตุ** — soft delete ไม่ติด FK: ลบกลุ่มสินค้า/ยี่ห้อ/ประเภทภาษี/UOM/คุณลักษณะที่สินค้ายังอ้างอยู่ได้เงียบ ๆ
และพลิกกลุ่ม leaf ที่มีสินค้าเป็น node (`is_group=true`) ได้ ทั้งที่สินค้าต้องอยู่ใต้ leaf เท่านั้น

| ที่ | ของใหม่ → **409** พร้อมจำนวน + ตัวอย่าง SKU ≤ 5 |
|---|---|
| กลุ่มสินค้า | โมดูลใหม่ `item-group-operations` (facade + ย้าย `ItemGroupsController` มา — `ProductModule` import `ItemGroupModule` อยู่แล้ว) · DELETE ที่ยังมีสินค้า · PUT `is_group: true` บน leaf ที่มีสินค้า |
| ยี่ห้อ / ประเภทภาษี | `BrandsService.delete` / `TaxCategoriesService.delete` ถาม `ProductsService.findUsageBy()` (import `ProductModule` ตรง ไม่มี cycle) |
| UOM | `UomsService.delete` เพิ่มจาก `is_system`: เป็น stock UOM, มีอัตราแปลงหน่วย (`UomConversionFactorsService.countForUom`), มีแถวราคา (`ItemPricesService.countForUom`) · เอกสารที่บันทึกแล้วจงใจไม่ตรวจ |
| คุณลักษณะ / ค่า | `ItemAttributesService.delete` / `ItemAttributeValuesService.delete` ถาม `ItemVariantAttributesService.findUsageBy()` (กรอง variant ที่ลบแล้วออก) |
| ร่วม | `IReferenceUsage` + `describeReferenceUsage()` ใน `product/` · `ProductModule` export `ItemVariantAttributesService` เพิ่ม |
| เทสต์ | unit `item-group-operations.service.spec.ts`, `master-data/master-data-delete-guards.spec.ts`, `describe-reference-usage.util.spec.ts` · smoke `master-data-delete-guards.smoke.mjs` (สร้างชุด master data ส่วนตัว → 409 ครบ 8 เคส → ลบตัวอ้างออก → 204 ครบ) |
| docs | `srs-p2.html` `#master-data-in-use` · `api-workflow-guide.html` `#master-data-in-use-2026-09-27` |

**หน้า admin ของ iam** (UOM/ประเภทภาษี ฯลฯ) ไม่ต้องแก้ — `json-api-client.js` `toApiError` แสดง `errors[0].detail` อยู่แล้ว
**ยังไม่ตรวจ** — บาร์โค้ด `target_type=item_group` ที่ชี้กลุ่มที่ลบ · รูปสินค้าที่ผูก `attribute_value_id`

### 2026-09-27 · สินค้า: กันแก้/ลบของที่มีประวัติ + generate-variants ตรวจ input ✅ **implement + verify + smoke**

**ต้นเหตุ** — audit logic สินค้าหลังงาน SKU เจอ 3 จุดที่บันทึกผ่านเงียบ: (1) PUT เปลี่ยน `type`/`has_variants`
ของสินค้าที่มีประวัติได้ (มี lot, เป็นสินค้าย่อยใน BOM, เป็นชุดที่มี BOM, เป็นต้นแบบที่มี variant) ·
(2) ลบต้นแบบที่ยังมี variant และลบสินค้าที่ยังมีสต็อกได้ · (3) `generate-variants` ไม่ตรวจว่า value เป็นของ attribute ที่ส่ง และรับ attribute ซ้ำ

| ที่ | ของใหม่ |
|---|---|
| inventory-bc `ProductsService` | `assertShapeChangeAllowed` → **409** เมื่อเปลี่ยน type/has_variants แล้วมี lot (รวม lot ที่ลบแล้ว) หรือปิด has_variants ขณะยังมี variant · `generate-variants` → **400** เมื่อ value ไม่ใช่ของ attribute, attribute ซ้ำ, value ซ้ำ · `findLiveVariantSkus()` |
| inventory-bc `ProductOperationsService` | PUT ผ่าน facade แล้ว: สินค้าย่อยใน BOM ต้องเป็นสินค้าเดี่ยวธรรมดา, ชุดที่มี BOM ต้องเป็นชุด → **409** · DELETE เพิ่ม: ต้นแบบที่มี variant, สต็อกคงเหลือ (รวมล็อตหมดอายุ) → **409** · โมดูล import `StockModule` เพิ่ม |
| inventory-bc อื่น ๆ | `LotsService.hasStockOnHand()` · `BundleItemsService.findComponentSkus()` · แก้คอมเมนต์ `barcode-target-type.enum.ts` ที่ยังบอกว่าไม่มี `bundle_items` |
| เทสต์ | unit `product-operations.service.spec.ts` (เขียนใหม่ 9 เคส), `products.service.spec.ts` (+8) · smoke `product-shape-guards.smoke.mjs` เพิ่ม 6 เคส รวม type change บนสินค้าที่มี lot จริง (request ย้อนตัวเองถ้า guard พัง) |
| docs | `api-workflow-guide.html` rulebox ใหม่ `#products-2026-09-27` + แก้ `/bundles` → `/products/{id}/bundle-items` · `srs-p2.html` ตาราง B4/C4/สรุป |

**ลบสินค้าที่มีสต็อก ทดสอบสดแล้ว (2026-09-27)** — curl `DELETE` บน production ใส่สินค้าจริง 2 ตัวที่มีสต็อก (`EQP-TOOL-T01-M` 20, `FERT-CHM-T01-25KG` 140) → **409** ทั้งคู่ ตรวจ DB แล้วไม่ถูกแตะ · ยังไม่อยู่ใน smoke ถาวร เพราะ smoke รันทุก verify และ helper DB เป็น read-only (ถ้า guard พังวันหน้าจะลบสินค้าจริงโดย smoke กู้คืนเองไม่ได้)
**ข้อ 4–7 จาก audit** — ทำแล้ว 2026-09-27 ดูรายการถัดขึ้นไป · ราคา/ซัพพลายเออร์ที่ผูกไว้ก่อนเปลี่ยนประเภท (`item_prices`/`item_suppliers`) ยังไม่ได้ตรวจ แต่ถูกกันทางอ้อมถ้าสินค้ามี lot แล้ว

### 2026-09-26 · SKU ไม่บังคับกรอก — ระบบรันให้ตามประเภท ✅ **implement + migrate + verify + smoke**

| ที่ | ของใหม่ |
|---|---|
| inventory-bc | `CreateProductDTO.sku` optional · ไม่ส่ง/ส่ง `""` → `ProductSkuNumberService` ออก `ITM-000001` (เดี่ยว) / `VAR-000001` (ต้นแบบ หรือ variant ที่ส่ง `template_product_id` เอง) / `SET-000001` (ชุด) · เลขชนกับ SKU ที่กรอกเอง (รวมแถวที่ลบแล้ว) → ข้ามไปเลขถัดไป, ครบ 50 ครั้ง → 409 · `PUT` ส่ง `sku: ""` → 400 |
| schema | ตารางใหม่ `product_sku_counters` (prefix unique, `last_number` bigint, ไม่แยกปี) — migration `1790438842912-AddProductSkuCounters` **รันกับ DB แล้ว** (DB เดียวกับ prod) |
| env | `SKU_PREFIX_ITEM` / `SKU_PREFIX_VARIANT` / `SKU_PREFIX_BUNDLE` (ค่าเริ่มต้น ITM/VAR/SET · ผิดรูปแบบ = service ไม่ start) — อยู่ใน `.env.example` แล้ว ไม่ต้องตั้งถ้าใช้ค่าเริ่มต้น |
| เทสต์ | unit `product-sku-number.service.spec.ts` + เคส SKU ใน `products.service.spec.ts` · smoke `product-sku-generation.smoke.mjs` |

**ต้องรู้** — smoke ไฟล์นี้ออกเลขจริงทุกครั้งที่รัน verify (สินค้าทดสอบถูก soft delete แต่เลขถูกใช้ไปแล้ว)
รอบแรกใช้ `ITM-000001/2`, `VAR-000001`, `SET-000001` ไป สินค้าจริงตัวแรกจึงเริ่มเลขถัดจากนั้น — เลข SKU ไม่ต้องต่อเนื่อง จึงไม่ผิด
ถ้าจะให้ของจริงเริ่มที่ 1: seeder `products` ล้าง `product_sku_counters` ด้วยแล้ว (2026-09-27) ·
`--fresh` ที่รวม seeder `products` (เช่น `pnpm run seed --fresh --yes`) ก่อน go-live จะรีเซ็ตเลข — แต่ `--fresh` ปฏิเสธถ้าตารางธุรกรรม
(`lots`, `bundle_items`, `goods_receipts`, …) ยังมีแถว (ตอนนี้ `lots` มี 3 แถว) ต้องล้างข้อมูลธุรกรรมทดสอบก่อน
หรือถ้าไม่อยากล้างทั้งหมด `TRUNCATE product_sku_counters;` บรรทัดเดียวก็พอ (เลขที่ชนกับ SKU ทดสอบที่ลบแล้วระบบข้ามให้เอง)

### 2026-09-26 · รูปแบบสินค้าผิดชุด + ลบสินค้าย่อยของชุด บันทึกผ่านเงียบ ✅ **แก้ + verify + smoke** *(ยังไม่ commit · ยังไม่ deploy)*

**ต้นเหตุ** — (1) `POST/PUT /products` ตรวจทีละคอลัมน์ ไม่ตรวจ `type` × `has_variants` × `template_product_id`
รวมกัน ชุดที่ไม่มีส่วนไหนรองรับ (ชุดที่เป็นต้นแบบ, ชุดที่เป็น variant, ต้นแบบซ้อนต้นแบบ) จึงบันทึกได้ ·
(2) `DELETE /products/:id` เป็น soft delete จึงไม่ติด RESTRICT ของ `bundle_items.component_product_id`
ลบสินค้าย่อยแล้ว BOM ยังชี้หามัน ไปพังตอนขายชุด

| ที่ | ของใหม่ |
|---|---|
| inventory-bc | `ProductsService.assertValidShape()` → **400** ทั้ง create (JSON + multipart) และ update · update ตรวจกับแถวหลังแก้ (ส่งมา + ค่าเดิม) |
| inventory-bc | โมดูล `product-operations` — facade `ProductOperationsService` + ย้าย `ProductsController` มาอยู่ที่นี่ (route เดิมทุกเส้น) · DELETE สินค้าที่ชุดที่ยังไม่ถูกลบมี BOM อ้างอยู่ → **409** พร้อม SKU ของชุด · `BundleItemsService.findBundleSkusContainingComponent()` |
| เทสต์ | unit `products.service.spec.ts` (shape ทั้ง create/update) · `bundle-items.service.spec.ts` · `product-operations.service.spec.ts` · smoke `product-shape-guards.smoke.mjs` |
| docs | `srs-p2.html` §2 "ความสัมพันธ์ข้อมูลสินค้าแบบละเอียด" (เคส A/B/C ทุกแบบ) + ข้อความบาร์โค้ดของชุดที่ยังบอกว่า "ยังไม่มี `bundle_items`" |

**ทำไมเป็น facade** — `BundleModule` import `ProductModule` อยู่แล้ว (เช็ก component ผ่าน `ProductsService`)
ถ้า `ProductsService` เรียก `BundleItemsService` กลับจะเป็น cycle — แพทเทิร์นเดียวกับ `uom-conversion-operations`
**ยังค้าง** — (a) ข้อมูลเก่าที่ผิดรูปแบบไปแล้วไม่ได้ถูกแก้ ตรวจด้วย
`SELECT sku FROM products WHERE is_deleted=false AND ((type='bundle' AND (has_variants OR template_product_id IS NOT NULL)) OR (has_variants AND template_product_id IS NOT NULL));`
และ BOM ที่ชี้สินค้าที่ลบไปแล้ว (`bundle_items` join `products.is_deleted=true`) · (b) ยังไม่กัน: เปลี่ยนสินค้าที่อยู่ใน BOM
ให้เป็นต้นแบบ/ชุดผ่าน PUT, ปิด `has_variants` ของต้นแบบที่มี variant แล้ว, ลบต้นแบบที่ยังมี variant

### 2026-09-26 · บาร์โค้ด pack ยิงได้ `qty_per_scan: null` ถาวร ✅ **แก้ + verify + smoke** *(ยังไม่ commit · ยังไม่ deploy)*

**ต้นเหตุ** — สร้างบาร์โค้ด `target_type=pack` ระบบตรวจว่ามี `uom_conversion_factors` ของ product + uom
แต่ลบ/ย้ายอัตรานั้นทีหลังไม่ได้ตรวจกลับ ป้ายที่ติดของไปแล้วจึงยิงเจอแต่แปลงจำนวนไม่ได้อีกเลย

| ที่ | ของใหม่ |
|---|---|
| inventory-bc | โมดูล `uom-conversion-operations` — facade `UomConversionOperationsService` + ย้าย `UomConversionFactorsController` มาอยู่ที่นี่ (route เดิมทุกเส้น) · PUT ที่เปลี่ยน `product_id`/`uom_id` และ DELETE ของ**แถวสุดท้าย**ของคู่ที่ยังมีบาร์โค้ด pack (รวมป้ายปิดใช้) → **409** พร้อมรายชื่อบาร์โค้ด |
| inventory-bc | `GET /barcodes/lookup` (+ RPC `BarcodeResources.Lookup`) คืน `uom_id` ของแพ็ก — FE ส่ง GRN เป็น "N แพ็ก" ให้ GRN ใช้อัตรา `purchase` เองได้ (`qty_per_scan` ใช้อัตราแถวไหนก็ได้ของหน่วยนั้น) |
| เทสต์ | unit `uom-conversion-operations.service.spec.ts` · smoke `pack-barcode-conversion.smoke.mjs` (สร้าง → ยิง → 409 → ลบ ครบวงจรบน DB จริง) |

**ทำไมเป็น facade** — `BarcodeModule` import `UomConversionModule` อยู่แล้ว ถ้า uom-conversion เรียก
`BarcodesService` กลับจะเป็น cycle · `UomConversionModule` จึงเหลือแค่ service ไม่มี controller
**ยังค้าง** — ข้อมูลเก่าที่ลบอัตราไปก่อนวันนี้ยังยิงได้ null อยู่ ต้องเติมอัตรากลับเอง (วิธีดู `api-workflow-guide.html` §A3.1)

### 2026-09-20 · B5 ขายหน้าร้าน (POS) — เส้นเดียวจบ ✅ *(ยังไม่ commit)*

**ของใหม่ทั้งหมด** — เดิมระบบไม่มีทางขายหน้าร้านเลย มีแต่วงจร B2B (ใบเสนอราคา → SO → ใบส่งของ)
ซึ่งกิน 5 request และบังคับให้ทุก SO สืบย้อนไปหาใบเสนอราคา (`sales_orders.quotation_id` เป็น
`NOT NULL` + FK จริง) จึงลัดไม่ได้ · ดู `api-workflow-guide.html` §B5 สำหรับสัญญา API เต็ม

| ที่ | ของใหม่ |
|---|---|
| sales-bc | โมดูล `pos-sale` — `pos_sales` + `pos_sale_items` + `pos_sale_number_counters` (`POS-{YYYY}-{00001}`), `PosSalesService`, `PosSalesController` (4 route), proxy ใหม่ไป finance-bc |
| finance-bc | โมดูล `pos-sale` — **facade ล้วน ไม่มี entity/ตาราง** · `PosSaleOperationsService` + `PosSaleEventsController` |
| `@lib/common` | `IRecordPosSale*` / `IVoidPosSale*` contract + `PosSaleResources` ใน `AppMicroservice.Finance.cmd` |
| migration | `erp_sales` `AddPosSales` (รันแล้ว) · `erp_iam` `GrantPosSalePermissionsToMockPolicies` (รันแล้ว) |

**สามอย่างที่ตัดสินใจไว้และเหตุผล**

1. **ทำไมต้องมีตาราง `pos_sales` ไม่ใช่แค่ยิงตรงไป finance-bc** — สามข้อ: (ก) การตัดสต็อกต้องมี
   `source_doc_id` ที่อยู่ถาวรไว้กลับรายการ (`pos_sale_items.id` ทำหน้าที่เดียวกับ
   `delivery_note_items.id`), (ข) **COGS ต้องมีคู่รายได้** — `stock.deducted` พกแต่ต้นทุน
   finance-bc ต้องถาม sales-bc กลับ ถ้าไม่มีแถวนี้ บิล POS ทุกใบจะลงต้นทุนโดยไม่มีรายได้
   รายงานกำไรต่อล็อตจะอ่านเป็นขาดทุนล้วน, (ค) การขายเป็นข้อเท็จจริงของ sales-bc
2. **ทำไม finance-bc ต้องมีโมดูล facade** — งานอยู่คนละโมดูล (`ReceiptModule` ออกใบกำกับ,
   `PaymentModule` รับเงิน) และสองตัวนี้ import กันไม่ได้ (`PaymentModule` อ่าน `receipts`
   ตรง ๆ อยู่แล้วเพื่อเลี่ยง cycle) · โมดูลที่สาม import ทั้งคู่คือรูปที่
   `.claude/rules/module-boundaries.md` กำหนดไว้ · **และต้องเป็น RPC เดียวไม่ใช่สาม** เพราะ
   ระหว่างสอง RPC ลูกค้าเดินออกจากร้านไปแล้ว เหลือใบกำกับ §86/4 ที่ออกเลขแล้วแต่ไม่มีเงินคู่
3. **`create`/`issue`/`payment` ไม่ได้อยู่ transaction เดียวกัน และจงใจ** — สี่เมธอดนั้นเปิด
   transaction ของตัวเองและไม่รับ `EntityManager` จากข้างนอก · การร้อย manager ทะลุทั้งสี่คือ
   การ refactor service ที่กฎหนาแน่นที่สุดในระบบ ใหญ่และเสี่ยงกว่าฟีเจอร์ที่ขอเอง ·
   จึงเดินหน้าอย่างเดียวและ**เขียนทางกู้ไว้ชัด ๆ แทนที่จะซ่อน** (ดู docblock ของ
   `PosSaleOperationsService`): issue ล้ม = ไม่มีอะไรเกิด ไม่เปลืองเลข · payment ล้มหลัง issue =
   ใบกำกับยืนอยู่ถูกต้องแล้วแค่ยังไม่ได้ตัดชำระ ให้ไปลงรับชำระตามปกติกับเลขใบที่ error บอก

**ลำดับ "ของจริงก่อน แล้วค่อยลงบัญชีตัวเอง"** — เหมือน `DeliveryNotesService.submit()` ทุกประการ:
ตัดสต็อก → บันทึกที่ finance-bc → ค่อย commit แถว `pos_sales` โดย**ไม่มี transaction ของ sales-bc
เปิดค้างคร่อม RPC เลย** · `source_doc_id` pre-generate ด้วย `randomUUID()` ก่อน insert เพราะ
inventory-bc ต้องรู้ค่านั้นก่อนที่แถวจะมีจริง

**บั๊กของตัวเองที่เจอระหว่างเขียน smoke แล้วแก้ไปแล้ว 2 ตัว**

- **เช็คเงินที่ลูกค้ายื่นหลังตัดสต็อก** — เดิมเทียบ `paid_amount` กับ `finance.total` ซึ่งรู้ค่าได้
  ก็ต่อเมื่อ finance-bc ตอบกลับมาแล้ว แปลว่าแคชเชียร์ที่พิมพ์ `1` แทน `1000` จะโดนตัดสต็อกและ
  **ออกเลขใบกำกับไปแล้ว** ก่อนระบบจะปฏิเสธ เหลือใบกำกับลอยที่ถอนเลขคืนไม่ได้ · ย้ายไปเช็คก่อน
  ทุกอย่างโดยคิดยอดเองด้วย `computeDocumentTotals` (เป๊ะสำหรับ ABB, เป็นขั้นต่ำสำหรับ FULL)
- **ปฏิเสธสินค้าชุด (bundle) เข้มกว่าใบกำกับที่ตัวเองไปสร้าง** — finance-bc
  (`resolveInvoiceableProduct`) ปฏิเสธเฉพาะ variant template · ถ้า POS ปฏิเสธ bundle ด้วย
  จะเป็นการปฏิเสธบิลที่ใบกำกับรับได้อยู่แล้ว แก้ให้ตรงกัน (inventory-bc แตก bundle ตอนตัดจริงอยู่แล้ว)

**smoke พิสูจน์ VAT ครบทั้งสองทิศแล้ว 2026-09-20** — `apps/sales-bc/test/smoke/pos-sales.smoke.mjs`
ขายของจริง ออกใบกำกับจริง แล้ว void คืน (เลขใบกำกับยังถูกใช้ไปแล้วถาวร คืนไม่ได้ตามกฎ §86/4 —
นั่นคือราคาที่ต้องจ่ายเพื่อพิสูจน์เส้นนี้)

เดิม dataset มีสินค้าที่มีสต็อกอยู่ตัวเดียวและเป็น `exempt` (ปุ๋ย ยกเว้น VAT จริงตามกฎหมาย)
assertion ที่พิสูจน์การถอด VAT จึงไม่เคยรัน · **แก้แล้วด้วยการรับ `EQP-TOOL-T01-M`
(standard-rated, 20 หน่วย) เข้าสต็อกผ่านเส้นทางจริง A2→A3** ไม่ใช่ยัดล็อตเข้า DB ตรง ๆ
เพราะล็อตต้องมี `import_cost` จริงถึงจะคิด COGS ได้ · ผลที่ได้ตอนนี้:

| ประเภทเอกสาร | ราคาที่คีย์ | ผลลัพธ์ |
|---|---|---|
| `ABB_TAX_INVOICE` | 100 (ราคาป้าย) | net **93.4579** + vat **6.5421** = **100** — ถอด VAT ออกจากราคา |
| `FULL_TAX_INVOICE` | 100 (ก่อน VAT) | total **107** — บวก VAT ทับ |

สองแถวนี้คือหัวใจของฟีเจอร์ และตอนนี้มีเทสต์จริงคุมทั้งคู่ · suite ยัง log WARNING ไว้เผื่อวันหนึ่ง
สินค้าที่ standard-rated หมดสต็อกแล้วมันเงียบ ๆ ตกไปใช้กิ่งที่พิสูจน์อะไรไม่ได้อีก

**กับดักที่เจอตอนรับของ** — ใบรับสินค้าลงได้เฉพาะคลังที่เป็น **stock leaf**
(`is_group=false`, `warehouse_type=stock`) · หยิบ `warehouses[0]` มาใช้ตรง ๆ จะได้ node ที่เป็น
group แล้วโดนปฏิเสธ

**ค้าง** — ยังไม่ commit, ยังไม่ push, ยังไม่ deploy · ตอน deploy ต้องระวัง**กับดักลำดับ
permission** (`.claude/rules/permissions.md`): grant migration ถูกเขียนหลังรัน
`permissions:sync` บน `erp_iam` จริงแล้ว (แถว catalog มีอยู่ก่อน migration จึง JOIN เจอ) —
ถ้า environment ไหนรัน migration บน DB ที่ยังไม่ sync ต้องออก migration ใบใหม่ re-apply
ห้ามแก้ไฟล์เดิม

### 2026-09-20 · เก็บบั๊กที่เหลือจากรอบทดสอบ + เขียนเทสต์คุมให้ครบ ✅

รอบก่อนหน้าเจอบั๊กระหว่างยิงจริงแล้วแก้ไป 2 ตัว (rate limit 500, links สอง `?`) · รอบนี้เก็บที่เหลือ
และเติมเทสต์ในจุดที่ "ของพังได้โดยไม่มีอะไรเห็น"

**บั๊กที่แก้เพิ่ม**

1. **`fields=` ทำให้ i18n โกหก** — `?fields=id,code` คืน `name: { th: null, en: null }` ทั้งที่ชื่อจริง
   ไม่ได้เป็น null · ต้นเหตุ: property ของคลาสใน TS เกิดเป็น own property ค่า `undefined`
   (target ES2023 → `useDefineForClassFields`) แถวที่ select แค่บางคอลัมน์จึง **มี** คีย์
   `name_th`/`name_en` อยู่ interceptor เลยยุบให้เป็นคู่ null · แก้: ถ้าทั้งสองด้านเป็น `undefined`
   = ไม่ได้ถูก select → ไม่ส่งคีย์นั้นออก · `null` (โหลดมาแล้วว่าง) ยังยุบเป็น `{ th: null, en: null }`
   ตามสัญญาเดิมทุกประการ
2. **`pnpm test` ที่ root พังมาตลอด 88 suites** — Jest ตั้ง `NODE_ENV=test` เองเมื่อไม่ได้ตั้งไว้
   แต่ schema ของ `libs/config` อนุญาตแค่ `[local, dev, staging, prod]` · ทุก suite ที่แตะ
   `ConfigModule` จึงตายตั้งแต่ validate · `nx test <bc>` (ที่ verify loop ใช้) ไม่เจอเพราะคนละ path
   — บั๊กเลยมองไม่เห็นจากทางที่ทุกคนใช้ · เพิ่ม `test` เข้า valid list (ไม่มีอะไร branch ตามค่านี้
   มันโผล่แค่ใน `GET /health`) · **ผลหลังแก้: 144 suites / 1867 tests ผ่านหมด**
3. **`errorResponseBuilder` ของ rate limit ไม่มีเทสต์คุมต้นเหตุ** — รอบก่อนแก้ให้คืน `HttpException`
   แล้วแต่เทสต์คุมแค่ฝั่ง filter ที่ render ออกมา ไม่ได้คุมว่า "สิ่งที่คืนต้องเป็น `Error`" ซึ่ง
   **คือตัวบั๊กจริง** · แยกออกมาเป็น `buildRateLimitException()` ใน
   `libs/common/src/utils/http-exception/rate-limit-error.util.ts` แล้วเขียนเทสต์ยิงตรงที่ข้อนั้น

**เทสต์ที่เพิ่ม (ทั้งหมดเป็น unit ไม่ต้องพึ่งของจริง)**

| ไฟล์ | คุมอะไร |
|---|---|
| `localization-interceptor.util.spec.ts` (ใหม่ · 8 เคส) | interceptor ตัวนี้**ไม่เคยมี spec เลย** ทั้งที่เป็นครึ่งหนึ่งของสัญญา i18n · คุม: ยุบคู่ปกติ · null ยังส่ง `{th,en}` · `undefined` ทั้งคู่ไม่ส่ง · ด้านเดียวที่ select มายังยุบ · half pair ไม่แตะ · ไล่ array/nested · Date/string/null/number ผ่านตรง · ยุบข้างใน jsonb ด้วย (ฝั่ง response ตั้งใจให้ดูจากรูปทรง ต่างจากฝั่ง request ที่ดูจาก schema) |
| `all-exceptions-filter.spec.ts` (ใหม่ · 13 เคส) | ทุกกิ่งของ filter: `400002`/`400001` พร้อม `source` · `404000`/`409000`/`400000`/`503000` · composite ที่ผู้โยนกำหนดเอง (`409001`) · bare status ที่ถูกขยาย · SQLSTATE บน `errors[].code` · `QueryFailedError` → `422000` · catch-all → `500000` ไม่ leak อะไร · **object เปล่าที่ถูกโยนใส่ → ตกกิ่ง catch-all จริง** (ตัวบั๊ก rate limit) · exception ของ rate limit → `429/429000` |
| `rpc-exceptions-filter.spec.ts` (ใหม่ · 9 เคส) | ฝั่ง RPC: rethrow เมื่อไม่ใช่ context rpc · HttpException → composite ทั้ง `status` และ `errors[]` · 409/404 ไม่ยุบเป็น 500 · sub-code เดิมของ validation · legacy `{status_code: 409}` ถูกขยาย · legacy ที่เป็น composite อยู่แล้วไม่ถูกแตะ · string → `500000` · unknown → `500000` · payload ที่รูปถูกอยู่แล้วผ่านตรง |
| `rate-limit-error.util.spec.ts` (ใหม่ · 4 เคส) | **ต้องเป็น `Error`** (ข้อที่บั๊กจริงพลาด) · 429 + `429000` · message ที่ตั้งเอง/ดีฟอลต์ |

**ยืนยัน**: `pnpm verify` ครบ 8 BC · `nx test common` 37 suites / 363 tests · `pnpm test` ที่ root
กลับมาใช้งานได้ 144/144 suites

### 2026-09-20 · ยิงทดสอบทุกข้อที่เอกสารอ้าง — เจอของพัง 2 จุดที่ไม่มีเทสต์ไหนเห็น ✅ **แก้ + deploy + ยืนยันสด**

**ที่มา**: "เอกสารไหนที่ตรงหรือไม่ได้ทดสอบช่วยทดสอบให้หน่อย" พร้อมสิทธิ์ ssh เข้าเครื่อง dev เพื่อแก้ `.env`
และ reload pm2 · ผลคือข้อความในเอกสารสองข้อที่เขียนไว้ตรง ๆ **ไม่เคยเป็นจริงเลย**

#### 1 · rate limit ตอบ 500 ไม่ใช่ 429 (ไม่เคยทำงานเลยตั้งแต่ต้น)

ลด `RATE_LIMIT_MAX=5` บนเครื่อง dev แล้วยิงรัว → ครั้งที่ 6 เป็นต้นไปได้ **`500 / 500000
INTERNAL_SERVER_ERROR`** · ใน log เป็น `Unhandled Exception: [object Object]` ตามด้วย envelope 429
ที่ประกอบไว้สวยงามแต่ไม่มีใครได้เห็น

- **ต้นเหตุ**: `@fastify/rate-limit` **โยน**สิ่งที่ `errorResponseBuilder` คืน (`index.js:341` ·
  default ของมันเองสร้าง `Error` พร้อม `statusCode`) — เราคืน object เปล่า มันจึงกลายเป็น exception
  ที่ `AllExceptionsFilter` ไม่รู้จัก แล้วตกกิ่ง catch-all
- **แก้**: คืน `HttpException` (เป็น `Error` อยู่แล้ว) ให้ filter กิ่ง `HttpException` ประกอบ envelope
  ต่อเอง · **ยืนยันสดหลัง deploy**: 5 ครั้งแรก `200/200000` ครั้งที่ 6+ `429/429000
  TOO_MANY_REQUESTS` พร้อม `retry-after: 58`, `x-ratelimit-limit: 5`, `x-ratelimit-remaining: 0`
- **หมายเหตุ**: store เป็นหน่วยความจำต่อ process ไม่ได้ผูก Redis — แต่วัดผ่าน Caddy แล้ว trip ที่ค่าที่ตั้ง
  พอดี เพราะ reverse proxy ถือ keep-alive ไป worker เดิม

#### 2 · `links` ของ response ที่แบ่งหน้าใช้ไม่ได้ทุกครั้งที่มี query string

`GET /customers?limit=1` คืน `links.next = ".../customers?limit=1?page=2&limit=1"` — เครื่องหมาย `?`
ตัวที่สองทำให้ `page` กลายเป็นส่วนหนึ่งของค่า `limit` · ต้นเหตุ: `TransformInterceptor` สร้าง
`baseUrl` จาก `request.url` ซึ่งมี query ติดมา แล้ว `createPaginatedResponse` ต่อ `?page=` เข้าไปอีก ·
แก้ให้กิ่ง paginated ใช้ path ล้วน (ส่วน `self` ของ response ที่ไม่ได้แบ่งหน้ายังสะท้อน query เดิม) ·
**ยืนยันสด**: `next = /sales-bc/v1/customers?page=2&limit=1`

#### ข้อที่ยิงแล้ว "ตรงตามเอกสาร" (ไม่ต้องแก้อะไร)

`?limit=500` → `200000` · `?limit=501` → clamp เหลือ 500 + `200002` (พิสูจน์ว่า **`QUERY_MAX_LIMIT`
ดีฟอลต์ 500 จาก Joi** ไม่ใช่ 2000) · `?limit=2001` → `400002` · `?page=99999999` → `400002` ·
`?filter[]=` → `400002 "property filter[] should not exist"` · query param แปลกปลอม → `400002`
(ต่างจาก body ที่ถูก strip เงียบ ๆ) · `?relations=not_a_relation` → **`400000`** ไม่ใช่ `400002` ·
`?get_count_only=true` → `data: []` + pagination ครบ · `?ignore_limit=true` บน route ที่ไม่ติดป้าย →
คืนครบทุกแถว เพราะ `IGNORE_LIMIT_STRICT` ดีฟอลต์ `false` · PUT ที่มี content-type json แต่ไม่มี body →
ถึง handler จริง ไม่ใช่ `FST_ERR_CTP_EMPTY_JSON_BODY` · `meta.pagination` มีครบ
`page/page_size/total/total_records/total_pages`

#### กับดักใหม่ที่เพิ่งรู้ · `fields=` ตัดฟิลด์ i18n ไม่ได้

`?fields=id,code` บนลูกค้าที่มีชื่อจริง คืน `name: { th: null, en: null }` — คอลัมน์ไม่ได้ถูก select
จาก DB แต่ property ของคลาส entity มีอยู่เป็น `undefined` ตัว `LocalizationInterceptor` จึงเห็นครบคู่
แล้วยุบตามสัญญา "ส่ง `{ th, en }` เสมอ" · **client แยกไม่ออกระหว่าง "ไม่ได้ขอมา" กับ "null จริงใน DB"**
— เขียนเตือนไว้ใน §05 แล้ว

**ยืนยัน**: `pnpm verify sales-bc` เขียว + spec ใหม่ 2 ไฟล์ล็อกทั้งสองรูป (`transform-interceptor.links.spec.ts`,
`all-exceptions-filter.rate-limit.spec.ts`) · deploy sales-bc ด้วย `scripts/deploy-app.sh
--only=sales-bc --skip-migrations` เพราะ GitHub runner คิวค้าง (BC อื่นยังเป็น `90eb3b7` จนกว่า
คิวนั้นจะเดิน) · `.env` บนเครื่อง dev คืนค่าเดิมครบ (`RATE_LIMIT_MAX=10000`,
`RATE_LIMIT_WINDOW_MS=900000`) ตรวจซ้ำผ่าน header `x-ratelimit-limit: 10000` แล้ว

### 2026-09-20 · `backend-convention.html` ไล่เทียบกับโค้ดจริงทั้งไฟล์ ✅ **13 → 17 หัวข้อ + แก้ของที่เล่าผิด**

**ที่มา**: คำสั่ง "เพิ่มเติมเอกสารให้ครบ ห้ามตกหล่นตามพฤติกรรมจริงของ source code" — ไล่ทุกหัวข้อของ
`.claude/rules/*.md` เทียบกับไฟล์นี้ แล้วเทียบต่อกับโค้ดจริงอีกชั้น

**หัวข้อใหม่ 4 ตัว** (ของเดิมไม่มีเลย ทั้งที่มี rule file กำกับอยู่แล้ว)

| § | ครอบคลุม |
|---|---|
| 14 · Files &amp; Storage | presigned (ค่าเริ่มต้น) เทียบ multipart · ห้ามเก็บ signed URL · ตรวจ prefix ความเป็นเจ้าของ object · error ตอนวน multipart part = 400 เสมอ · ห้ามเอา latin1→UTF-8 กลับมา |
| 15 · Scheduled Jobs | `*JobsController` · dependency tree ต้อง static (ModuleRef ต่อ tick) · ล็อกต่อ tick ด้วย `ScheduledJobLockService` และข้อยกเว้นของ outbox relay (`SKIP LOCKED`) · `@Cron` ห้ามปล่อย rejection หลุด |
| 16 · Business Documents | ตาราง util ทั้ง 6 ตัว · `update()` = sync ไม่ใช่ลบ-ใส่ใหม่ · `DiscountMode` สามแบบแยกขาด · classification (inventory) เทียบ rate (finance) · ส่วนลด header ต้องปันก่อนคิด VAT · WHT ไม่ลด total · เลขที่ gapless ดึงตอน issue() |
| 17 · Admin UI (EJS) | list/form แยกไฟล์ · pager + audit columns บังคับ · กับดัก bundle ค้างเมื่อแก้ `public/**` · `:root:not([data-theme="dark"])` ในไฟล์ component คือกับดักธีม |

**ที่เติมในหัวข้อเดิม**: §02 interface ต้องอยู่ไฟล์ของตัวเอง + Swagger constants · §05 ชื่อฟิลด์
`meta.pagination` จริง, `meta.warnings`, `200002`, ลำดับ interceptor · §06 แถว `429000` + ทำไม
rate-limit ประกอบ envelope เอง · §07 ตาราง `QueryParamsDTO` ครบทุกฟิลด์ + `@AllowIgnoreLimit` +
กับดัก class default ชนะ .env · §08 `TRANSPORT`, retry/idempotency, `@UseFilters` ต้องเป็น class
decorator, ต้องพิสูจน์ด้วย smoke · §10 `BaseEntity` + กับดัก soft-delete filter ลงไปที่ตาราง join ·
§12 สายของ guard ทั้ง 4 ตัว, decorator ยกเว้นทั้งชุด, CSRF ผูกกับคุกกี้ไม่ใช่ `@Public()`,
permission sync สอง plane + กับดักลำดับ deploy

**ของที่เล่าผิดและแก้แล้ว (เจอเพราะไล่เทียบโค้ด ไม่ใช่เดา)**

1. **`?limit=` เกิน 2000 ไม่ใช่ 422** — คอมเมนต์ใน `pagination.constants.ts` กับ `query-params.dto.ts`
   เขียนว่า "rejected with a 422" มาตลอด · ยิงจริงบนเครื่อง deploy: `?limit=5000` → **400 /
   `400002`** `"limit must not be greater than 2000"` และ `?page=99999999` → `400002` เช่นกัน
   (`InvalidParameterException` เป็น `HttpStatus.BAD_REQUEST` ตรง ๆ) · แก้คอมเมนต์ทั้งสองจุด +
   เขียนผลการยิงไว้ในเอกสาร
2. **`@fastify/rate-limit` ตอบ `status.code: 429` เลข 3 หลัก** — มันประกอบ envelope เองใน
   `registerSecurity()` ก่อนที่ filter ของ Nest จะได้ทำงาน จึงรอดจากการแก้รอบ 6 หลักไปเงียบ ๆ ·
   แก้เป็น `toEnvelopeStatusCode(429)` แล้ว และเขียนกำกับไว้ว่า "ที่ไหนก็ตามที่ประกอบ envelope เอง
   นอก filter ต้องมาอัปเดตด้วย"
3. **ตัวอย่าง envelope ที่เขียน `errors[].code: "400001"`** — ของจริงเป็น slug (`VALIDATION_ERROR`)
   หรือ SQLSTATE (`23505`) แก้ตัวอย่างแล้ว (ดูรอบ `status.code` 6 หลักด้านล่าง)
4. **กฎ interface ซ้ำสองที่** (§02 กับ §10) — ยุบให้ §10 ชี้มา §02 เพื่อไม่ให้ทั้งสองฉบับ drift กันเอง

**ยืนยัน**: `pnpm verify` เขียวครบทั้ง 8 BC (โค้ดที่แตะคือ `bootstrap.util.ts` + คอมเมนต์สองไฟล์) ·
render-check ด้วย headless Chrome ทั้งหน้า · well-formedness ผ่าน · `.claude/rules/api-contract.md`
อัปเดตตามข้อ 1 ด้วยเพื่อให้ quick-reference กับฉบับ render ตรงกัน

### 2026-09-20 · `status.code` เป็น 6 หลักครบทุก response แล้ว ✅ **implement + verify 8 BC**

**ที่มา**: เจอตอนยิง curl ตรวจงาน i18n รอบก่อนหน้า — `409` ตอบ `status.code` เป็นเลข 3 หลักดิบ
ทั้งที่ `backend-convention.html` + `.claude/rules/api-contract.md` เขียนไว้ตั้งแต่แรกว่าเป็น 6 หลัก
(HTTP × 1000 + serial) · ของเดิมมีแค่ success (`200000`/`201000`) กับ 400 สองตัว (`400001`
validation, `400002` invalid parameter) ที่ทำตามกติกา ที่เหลือหลุดเป็น HTTP status เปล่า —
client เลยต้องเช็คสองความกว้างแล้วแต่ว่าเจอ error ตัวไหน

**กติกาที่ตกลง**: serial `000` = รูปธรรมดาของสถานะนั้น (`409000`, `404000`, `500000`) ·
serial อื่นสงวนไว้ให้เคสที่ต้องแยกให้ออกจริง ๆ (`400001`, `400002` ของเดิม, ถัดไปคือ `409001` ฯลฯ)

- `libs/common/src/utils/http-exception/status-code.util.ts` — `toEnvelopeStatusCode(status,
  serial)` + `normalizeEnvelopeStatusCode(value, fallback)` + ค่าคงที่ `VALIDATION_FAILED_STATUS_CODE`
  / `INVALID_PARAMETER_STATUS_CODE` แทนเลขดิบที่เคยฝังอยู่ใน filter ทั้งสองตัว
- `AllExceptionsFilter` — ทุกกิ่ง (HttpException / QueryFailedError / catch-all) ส่ง composite ·
  ถ้าคนโยนใส่ `status` มาเองใน body จะ normalize ให้: ใส่ `409001` มาก็เคารพตามนั้น ใส่ `409`
  เปล่า ๆ ก็ขยายเป็น `409000`
- `RpcExceptionsFilter` — เหมือนกัน รวมถึง payload legacy ที่ส่ง `status_code: 409` มา
- **ฝั่งรับไม่ต้องแก้**: `resolveRpcHttpStatus()` รองรับทั้ง 3 และ 6 หลักอยู่แล้ว BC ที่ยังรันโค้ดเก่า
  จึงคุยกับตัวใหม่ได้ไม่พัง (สำคัญมากเพราะ deploy ทีละตัวไม่ได้พร้อมกันเป๊ะ)
- `errors[].code` **ไม่เปลี่ยน** — ยังเป็น slug (`NOT_FOUND`, `CONFLICT`, `VALIDATION_ERROR`,
  `UNIQUE_VIOLATION`) คนละหน้าที่กับ `status.code` · ตัวอย่างใน `backend-convention.html` ที่เขียนว่า
  `"code": "400001"` ผิดมาตั้งแต่ต้น แก้เป็น `VALIDATION_ERROR` แล้ว

**ยืนยัน**: `pnpm verify` เขียวครบ 6 ขั้นทั้ง 8 BC · unit ใหม่ 6 เคสใน `status-code.util.spec.ts` ·
e2e ใหม่ใน `customers.e2e-spec.ts` ล็อก `404000` + `409000` ผ่าน pipeline จริง

⚠️ **breaking สำหรับ client ที่ match `status.code === 404` ตรง ๆ** — ถ้ามี FE ที่เช็คแบบนั้นต้องแก้เป็น
`404000` หรือหารด้วย 1000 · ตัว HTTP status เองไม่เปลี่ยน (ยังเป็น 404/409 ตามเดิม) ฉะนั้น client
ที่ดู `response.status` ไม่กระทบ

### 2026-09-20 · i18n · API รับ nested `{ th, en }` ตอนส่งเข้าได้แล้ว ✅ **implement + verify 8 BC + deploy + curl 22/22 บนเครื่องจริง**

**ที่มา**: คำถามว่า "ถ้า request เหมือน response จะทำให้ AI frontend พลาดน้อยลงไหม" — ไล่โค้ดแล้วเจอว่า
ของเดิมไม่ใช่แค่ "ไม่สะดวก" แต่ **พังเงียบ**: `forbidNonWhitelisted` default `false` ทั้งแพลตฟอร์ม
(`bootstrap.util.ts`) ดังนั้นคีย์ nested ที่ client ส่งมาโดน `whitelist` ตัดทิ้งก่อนถึง DTO →
`POST` ไปตายที่ `NOT NULL` (PG 23502 → 400 ที่ชี้ผิดจุด) ส่วน **`PUT` ตอบ 200 โดยไม่ได้บันทึกอะไรเลย**
ซึ่งเป็นเคสที่เจ็บที่สุดเพราะไม่มี error ให้ใครเห็น

**สิ่งที่ทำ — รับเพิ่ม ไม่ได้เปลี่ยนสัญญาเดิม**

- `libs/common/src/pipes/localized-body.pipe.ts` + `utils/localized-input.util.ts` — ลงทะเบียน
  **ก่อน** `ValidationPipe` ใน `registerGlobalMiddleware()` แปลง `name: { th, en }` ใน body กลับเป็น
  `name_th`/`name_en` ก่อน validation · DTO ทั้ง **62 ไฟล์ไม่ต้องแก้แม้แต่บรรทัดเดียว**
- **แปลงตาม schema ไม่ใช่เดาจากรูปทรง** — แปลงเฉพาะฟิลด์ที่คลาสประกาศครบคู่ (อ่านจาก
  `getMetadataStorage()` ของ class-validator จึงเห็นของที่ `PartialType(Create…DTO)` สืบมาด้วย)
  และไล่ลงไปเฉพาะ property ที่มี `@Type(() => X)` (อ่านจาก `defaultMetadataStorage` ของ
  class-transformer) · นี่คือสิ่งที่กัน `print_templates.mock_data` / render `params` ซึ่งเป็น
  jsonb อิสระที่ผู้ใช้ใส่ `{ "customer_name": { "th": …, "en": … }}` ได้จริง ไม่ให้โดนเขียนทับ
- **semantics ของ PATCH/PUT**: ใช้ `!== undefined` ไม่ใช่ `in` — `{ name: { th: 'x' } }` เขียนแค่
  `name_th`, `name_en` คงค่าเดิม · ส่ง `null` = ล้างด้านนั้นชัดเจน
- **ส่งมาทั้งสองแบบ = flat ชนะ + `meta.warnings` `LOCALIZED_INPUT_IGNORED`** (ไม่ 400 เพราะจะทำให้
  client ที่เผลอส่งทั้งคู่พังทันที) · ชนะเป็นราย "ด้าน" ไม่ใช่รายฟิลด์
- `validateDto()` ใน `multipart-json-body.util.ts` ได้ alias เดียวกัน — route ที่รับ
  `multipart/form-data` ต้องไม่มีสัญญาแคบกว่า JSON บน route เดียวกัน
- `applyLocalizedRequestSchemas()` เติม property nested (optional) ข้างคู่ `_th/_en` ใน OpenAPI
  document — **ข้อนี้คือหัวใจของคำถามตั้งต้น** เพราะ AI/SDK generator อ่าน spec ไม่ได้อ่านเอกสาร

**กับดักที่จ่ายไปแล้ว (อย่าไปเหยียบซ้ำ)**

- `class-transformer@0.5.1` export `defaultMetadataStorage` ที่ `class-transformer/cjs/storage`
  แต่วาง type ไว้ที่ `types/storage.d.ts` ซึ่ง `moduleResolution: nodenext` ไม่มองหา → import แล้วได้
  `any` เงียบ ๆ (repo ตั้ง `noImplicitAny: false`) แล้ว `no-unsafe-*` ยิงรัว · แก้ด้วย ambient
  declaration ของเราเอง `libs/common/src/types/class-transformer-storage.d.ts` ประกาศ
  `findTypeMetadata` เป็น **optional** เพื่อให้เวอร์ชันหน้าที่ย้าย/ถอด export นี้ degrade เป็น
  "ไม่ไล่ลง nested DTO" แทนที่จะพังตอน boot · ยืนยันว่าไฟล์นี้ load-bearing จริงโดยลองย้ายออกแล้ว lint
  ฟ้อง 6 error ทันที
- `SchemaObject` ไม่ได้ re-export จาก `@nestjs/swagger` และ `exports` map ปิด deep path ไว้ →
  ต้อง derive type จากรูปของ `OpenAPIObject` เอง
- `pnpm test` (jest ที่ root) **พังอยู่ก่อนแล้ว** 88 suites — `NODE_ENV=test` ไม่ผ่าน config
  validation (`must be one of [local, dev, staging, prod]`) · ยืนยันด้วยการ stash แล้วรันซ้ำ:
  88 failed เท่าเดิม · ทางที่ใช้ได้คือ `nx test <bc>` ที่ `pnpm verify` เรียก

**ยืนยัน**: `pnpm verify` เขียวครบ 6 ขั้น **ทั้ง 8 BC** (sales-bc, finance-bc, report-bc, supplier-bc,
inventory-bc, iam, auth, storage) · unit ใหม่ 11 เคสใน `localized-input.util.spec.ts` ·
e2e ใหม่ 1 เคสใน `customers.e2e-spec.ts` (พิสูจน์ว่า service ได้ flat key และไม่มี `name` หลงเข้าไป) ·
smoke ใหม่ `apps/sales-bc/test/smoke/localized-input.smoke.mjs` ยิงของจริง: สร้างด้วย nested →
เช็คคอลัมน์ `name_th/name_en` ใน `erp_sales` ตรง · `PUT` ครึ่งเดียว → อีกด้านไม่ขยับ ·
ส่งทั้งสองแบบ → flat ชนะ + warning ขึ้นจริง · payload flat แบบเดิมยังทำงานเหมือนเดิม

**deploy แล้ว** — commit `71c519e` run `35498771120` · `/sales-bc/v1/health` บนเครื่องจริงรายงาน
`version: 71c519ecca42` ตรงกับคอมมิต

**ยิง curl ตรวจบนเครื่อง deploy จริงแล้ว 22/22 เคส** (ผ่าน ssh tunnel ไป 127.0.0.1:3001/3005/3007 —
บริการทุกตัว bind localhost หลัง Caddy) ครอบคลุม:

| กลุ่ม | เคส |
|---|---|
| ทางหลัก | สร้างด้วย nested → 201 + คอลัมน์ flat ใน `erp_sales.customers` ตรง · สร้างด้วย flat แบบเดิม → 201 · `PUT { name: { en } }` → `name_th` ไม่ขยับ · `GET` ยังคืน nested |
| ทั้งสองแบบพร้อมกัน | flat ชนะเป็นราย "ด้าน" + `meta.warnings` `LOCALIZED_INPUT_IGNORED` ขึ้นจริง |
| edge · ห้ามแปลง | `{th,en,zz}` · `{th: 42}` · `{}` → ไม่แปลง แล้วตกที่ `400001` ตามเดิม |
| edge · error พูดภาษา flat | ส่ง `{ th }` อย่างเดียวตอน create → error ชี้ `name_en` (ไม่กุอีกด้านให้) · ส่ง `{th:null,en:null}` → ชี้ทั้ง `name_th`/`name_en` |
| edge · ของแปลกปลอม | ฟิลด์ nested ที่ DTO ไม่รู้จัก → ถูก strip เหมือนเดิม 201 · query `filter=code||$eq||…` ไม่ถูกแตะ |
| BC ที่สอง + โครงสร้างซ้อน | `print-templates`: `name`/`description` nested + `parameters[].label` nested (ลงไปทาง `@Type(() => DTO)`) แปลงครบ |
| jsonb อิสระ | `mock_data: { customer_name: { th, en } }` กลับมาค่าเดิมครบ ไม่มีคีย์ `_th/_en` งอกขึ้นมา — กับดักที่ตั้งใจกันไว้ ยืนยันบนเครื่องจริงแล้ว (หมายเหตุ: jsonb ของ Postgres จัดลำดับคีย์ใหม่เอง เทียบ "ตรงทุก byte" ไม่ได้ ต้องเทียบค่า) |
| `null` = ล้าง | `PUT { description: { th: null, en: null } }` → ล้างทั้งคู่ และ response ยังส่ง `{ th: null, en: null }` ตาม contract |
| OpenAPI | `CreateCustomerDTO` ใน `/json-docs` มี property `name` (th/en) อยู่ข้างคู่ `name_th`/`name_en` จริง |

ข้อมูลทดสอบถูกลบ (soft delete) หมดทุกแถวในรอบเดียวกัน — เหลือแถว `code LIKE 'CURL-I18N-%'`
ที่ `is_deleted = true` ไว้ตามกลไกปกติของระบบ · ฝั่ง FE ไม่ต้องแก้อะไร ของเดิมใช้ได้ต่อทั้งหมด
แค่เลิกต้องแบนมือเองได้เมื่อไรก็ได้

### 2026-09-20 · งบการเงิน D3 · P5 Admin UI ✅ **implement + verify + deploy** (ค้าง manual QA)

หน้าใหม่ `/views/financial-statements` ใน `apps/iam` + ช่อง `statement_section` ในฟอร์ม `gl-accounts` ·
รายละเอียดเต็ม: `HANDOFF-Financial-Statements.md` **§12**

- **หน้าเดียวรับทั้งสองงบ** — อ่านเหมือนกันทุกประการ ต่างกันแค่แกนเวลา ซึ่ง dropdown ตัวแรกสลับให้
  (ช่อง "ตั้งแต่วันที่" ซ่อนตัวเองเมื่อเลือกงบดุล) · ฝั่ง API ยังแยกเป็นสอง resource ตามเดิม — คนละเรื่องกับจำนวนเมนู
- **หน้าเดียวในระบบที่อ่าน `meta.warnings`** จึงเรียก API ผ่าน `fetchWithAuth` ตรง ๆ ไม่ผ่าน `financeGet`
  (client กลางแกะเอาแต่ `data`) · ถ้า warning หาย หน้าจะโชว์กำไรขั้นต้นที่ต่ำกว่าจริงอย่างหน้าตาเฉย
  ซึ่งแย่กว่าฟีเจอร์หาย — smoke ล็อกไว้แล้ว
- **ช่อง `statement_section`** เปลี่ยนตัวเลือกตามหมวดบัญชี และปิดตัวเอง+ล้างค่าสำหรับบัญชีงบดุล
- CSS อยู่ใน `table.css` ที่ใช้ร่วมกัน ทุกสีเป็น token (`admin-theme-tokens.spec.ts` บังคับ)

**ยืนยัน**: `pnpm verify iam` เขียวครบ 6 ขั้น · `admin-pages.smoke.mjs` นับ **19 หน้า** แล้ว ·
`NODE_ENV=local npx jest` = **1845/1845 (139 suites)** · permission ui-plane 2 ตัว sync + grant migration
(`ps.plane = 'ui'` — คนละ statement กับฝั่ง api) รันบน DB จริงแล้ว

**deploy แล้ว** — commit `01df0d5` run `35458688736` · ยืนยันบนเครื่องจริง: `/views/financial-statements`
ตอบ 200 และ bundle ของหน้าเสิร์ฟได้ (`/assets/pages/financial-statements/js/bundle.js` → 200)

⬜ **ค้าง — manual QA** เหมือนรอบ `gl-accounts`: session นี้ต่อ browser tool ไม่ได้ · smoke ทดแทนได้แค่
"ทุก id ที่ EJS ประกาศถูก bundle อ้างจริง + ทุก onclick มีตัวจริง + คลาสย่อหน้ายังมีใน CSS" ·
ที่ยังต้องใช้ตาคน: ตัวเลขเรียงตรงหลักไหม · ย่อหน้าอ่านออกไหมตอนผังลึก 4 ชั้น · ปุ่มพิมพ์เปิดแท็บ PDF ได้จริงไหม ·
แถบ warning อ่านออกทั้งธีมสว่างและมืด

### 2026-09-20 · งบการเงิน D3 · P4 พิมพ์งบ ✅ **implement + verify + smoke + deploy**

`POST /finance-bc/v1/income-statements/print` + `POST /balance-sheets/print` → presigned URL ของ PDF ·
รายละเอียดเต็ม: `HANDOFF-Financial-Statements.md` **§11**

สิ่งที่ต้องรู้ถ้าจะทำรายงานอื่นที่ไม่มีแถวเอกสารต่อ (แบบ ภ.ง.ด. ฯลฯ):

- **งวดแทน id** — UUIDv5 ของงวด, namespace **คนละตัวกับ ภ.พ.30** (คนละสายเอกสาร ห้ามชนกัน) ·
  **`detail` ไม่อยู่ใน seed ของ id** โดยตั้งใจ: พิมพ์ full แล้ว summary ของงวดเดียวกัน = สำเนา 2 ใบของงบใบเดียว
- **mapper แผ่ต้นไม้เป็นแถวแบนให้เสร็จก่อน** — print engine แทนที่ได้แค่ `{{row.field}}` ไม่มี conditional
  ไม่ recurse เข้า `children[]` · ระดับชั้นจึงมาเป็น CSS class ใน `row_class` และยอดที่ไม่ยืนยันมาเป็นค่าว่าง
- **บรรทัดผลต่างของงบดุลถูก "ไม่ใส่" ไม่ใช่ "ใส่แล้วซ่อน"** — engine ไม่มี conditional "แสดงเฉพาะตอนสำคัญ"
  จึงต้องแปลว่า "ตอนที่ mapper ใส่ลง `items[]`"
- **เทมเพลต + document_type ไม่ได้อยู่ใน migration** — `html_content` อยู่ใน object storage มีแต่ API ที่อัปโหลดได้
  (`assets/templates/_README.md`) · สร้างบน cluster นี้ผ่าน API แล้วทั้ง 2 code · smoke ขั้นที่ 0 เช็คให้ว่ามีจริง
  พร้อมบอกวิธีถ้าหาย — environment ใหม่ต้องทำขั้นนี้ซ้ำ

**ยืนยันด้วยการรันจริง**: `pnpm verify finance-bc` เขียวครบ 6 ขั้น · `NODE_ENV=local npx jest` = **1845/1845
(139 suites)** · e2e 42/42 · smoke ใหม่ยิงพิมพ์จริงผ่าน Gotenberg ได้ PDF **77,302 bytes** แล้วเช็คว่า
จำนวนแถวบัญชีบนใบที่พิมพ์ตรงกับที่ `GET /income-statements` รายงาน · `permissions:sync` เพิ่ม 2 สิทธิ์
(`income_statement:print`, `balance_sheet:print`) + grant migration รันบน DB จริงแล้ว

**deploy แล้ว** — commit `23fc2cb` run `35457819522` · ยืนยันบนเครื่องจริง: `POST` ทั้งสอง route ตอบ 401 ผ่าน guard

### 2026-09-19 · งบการเงิน D3 (งบกำไรขาดทุน + งบดุล) ✅ **implement + verify + smoke + deploy — JSON เท่านั้น**

**ที่มา**: ถามว่า handoff เหลืออะไรบ้าง → D3 เป็นก้อนเดียวที่ออกแบบครบแล้วแต่ติดคำถาม 3 ข้อใน §5 ·
ผู้ใช้ตอบว่า "ทำ JSON ไปก่อน" แล้ว**ส่งไฟล์งบกำไรขาดทุนจริงของฝ่ายบัญชีมาให้** (Excel 4 ชั้น) ซึ่งกลายเป็น
สิ่งที่ตอบ §5 ให้เกือบหมดและปลดตัวบล็อกที่ค้างมาตั้งแต่ 2026-09-13

**ผลที่ไม่คาดคิดจากไฟล์นั้น — ชื่อบรรทัดบนงบไม่ต้องเดาเลย**: ไล่เทียบทุกบรรทัดกับผังบัญชีที่ seed ไว้แล้ว
**ตรงกันทุกบรรทัด** (`รายได้จากการให้บริการ` = 4100-02, `ค่าจ้างทำโปรเจค` = 5230-00,
`เงินสมทบกองทุนประกันสังคม` = 5412-12, `เบี้ยปรับเงินเพิ่ม` = 5490-02, …) — ผังมาตรฐานที่ seed ไว้ถอดมาจาก
ระบบบัญชีตัวเดียวกับที่ออกไฟล์นี้ · ข้อกังวลเดิมที่ว่า "ถ้าไม่มีแบบฟอร์มจริง ชื่อบรรทัดจะเป็นการเดา"
จึงหมดไป ชื่อมาจาก `gl_accounts.name_th` ตรง ๆ

**สิ่งที่ทำ** (รายละเอียดเต็มทุกการตัดสินใจ: `HANDOFF-Financial-Statements.md` **§10**):

- **โมดูลใหม่ `financial-statement`** ใน finance-bc — `GET /income-statements` (ช่วงเวลา) +
  `GET /balance-sheets` (ณ วันที่) · ไม่มีตารางของตัวเอง คำนวณสดทุกครั้ง
- **คอลัมน์ใหม่ `gl_accounts.statement_section`** (enum 4 ค่า, nullable) — ตัวที่ทำให้คำนวณ**กำไรขั้นต้น**ได้
  เพราะ `account_type` บอกได้แค่ว่าบัญชีอยู่งบไหน ไม่ได้บอกว่าอยู่บรรทัดไหน (ผังเก็บต้นทุนขาย 5100/5200 กับ
  ค่าใช้จ่าย 5300/5400/5500 ไว้ใต้ราก `5000-00` เดียวกัน) · **ไม่ใช้กฎจากรหัสบัญชี** เพราะลูกค้าเปลี่ยนรหัสได้
  ตามดีไซน์ของ chart-of-accounts · ติดป้าย 7 บัญชีคุม → จัดกลุ่มบัญชีกำไรขาดทุนทั้ง 124 บัญชี
- **สร้างบน `TrialBalancesService.build()` ไม่ query ledger เอง** — ทำให้ "งบต้องตรงกับงบทดลอง" เป็นจริง
  เชิงโครงสร้าง ไม่ใช่แค่ตั้งใจ
- **smoke ไฟล์ใหม่** ที่เทียบงบกับ `/trial-balances` ของช่วงเดียวกันทุกหมวด + เช็คว่าไม่มีบัญชีไหนหายไป
  + `profit_for_period` ของงบดุลต้องเท่ากับ `net_profit` ของงบกำไรขาดทุนปีเดียวกัน

**2 กับดักที่เจอระหว่างทาง (ทั้งคู่จับได้ด้วย unit test ไม่ใช่ตอน review)**:

1. **flip เครื่องหมายต้องตาม `account_type` ไม่ใช่ `normal_balance`** — ที่ออกแบบไว้เดิม (§3.3 ของ handoff นั้น)
   ผิด: `4100-03 รับคืนสินค้า` เป็น REVENUE ที่ `normal_balance = DEBIT` ถ้า flip ตาม normal_balance
   จะกลายเป็น**บวกรับคืนสินค้าเข้ายอดขาย** · docblock ของ `NormalBalance` เตือนเรื่องบัญชีปรับมูลค่าไว้อยู่แล้ว
   แต่เตือนคนละทิศกับที่ต้องใช้ตรงนี้
2. **ยอดห้ามไต่ขึ้นไปหาบรรพบุรุษที่ "หมวดตรงกันเพราะตกหมวดสำรอง"** — กติกาแรกที่เขียนทำให้ราก `5000-00`
   กลืน subtree ต้นทุนขายเข้ามารวมในหมวดค่าใช้จ่ายด้วย นับซ้ำข้ามหมวดทันที · แก้เป็น "ไต่ผ่านบรรพบุรุษที่
   **เป็นเจ้าของหมวดนั้นจริง** (ติดป้ายเอง/สืบทอดจากที่ติดป้าย) เท่านั้น"

**ยืนยันด้วยการรันจริงทุกข้อ**: `pnpm verify finance-bc` เขียวครบ 6 ขั้น · `pnpm typecheck` ผ่าน ·
`NODE_ENV=local npx jest` = **1834/1834 (138 suites)** · finance-bc e2e 36/36 · smoke 6 ไฟล์ผ่านหมด
(`assets 900, L+E 900, difference 0, is_balanced=true`) · `migration:generate` รายงาน **No changes** ·
`permissions:sync` เพิ่ม 2 สิทธิ์ (`income_statement:view`, `balance_sheet:view`) แล้ว grant migration รันจริง

⚠️ **ฝั่ง P&L ของคลัสเตอร์นี้ยังแทบว่าง** (EXPENSE ที่มีรายการ 1 บัญชี ยอดสุทธิ 0, REVENUE ยังไม่มีเลย)
ตามที่ handoff §1.2 บอกไว้ — smoke จึงยืนยัน**ความสอดคล้อง**ไม่ใช่ตัวเลข ส่วนตัวเลขพิสูจน์ด้วย unit test
ที่สร้างผังจำลองแล้วได้ผลตรงกับไฟล์งบจริงทุกบรรทัด (ตัวเลขอยู่ในเทสต์ใน repo `erp-api` ซึ่งเป็น private —
เอกสารในซับโมดูลนี้ใช้ตัวเลขสมมติ เพราะ `plan-erp` เป็น public repo) · **ถ้าจะพิสูจน์ตัวเลขบนของจริง
ต้องมีรายได้จริงเข้าระบบก่อน อย่าสร้างเอกสารปลอมบน DB ที่ใช้ร่วมกับ production (§4 กับดัก #10)**

**deploy แล้ว** — commit `80e1bd3` (+ ซับโมดูล `ab3ae30`) · run `35453572794` ผ่านรอบเดียว ·
ยืนยันบนเครื่องจริงแล้ว: `GET /finance-bc/v1/income-statements` และ `/balance-sheets` ตอบ **401** (ถึง guard
แปลว่า route ถูก map จริง) ส่วน path ที่ไม่มีอยู่ตอบ 404 · **ยังไม่ได้ยิง E2E ผ่านโดเมนจริง** — smoke วิ่งบน
DB ชุดเดียวกับโปรดักชันอยู่แล้ว ส่วนที่ยังไม่ถูกทดสอบคือชั้น Kong เท่านั้น (ซึ่งรอบนี้ไม่ได้แก้อะไร)

**เหลืออะไร**: P4 ฟอร์มพิมพ์ 2 ใบ (~1.5–2 วัน, ไม่มีตัวบล็อกแล้ว) · P5 Admin UI (~1.5 วัน) ·
ช่อง `statement_section` บนหน้า `gl-accounts` (ตอนนี้ตั้งค่าได้ผ่าน API เท่านั้น — ควรทำคู่กับ P5) ·
`HANDOFF-Financial-Statements.md` §10.5

### 2026-09-18 · FE แจ้ง `403 supplier_group:view` (เคสจาก 2026-09-16) ✅ **แก้ + verify + smoke ครบ 2 BC**

**อาการ**: `GET /supplier-bc/v1/supplier-groups?limit=100` ตอบ
`403 Missing required permission: supplier_group:view` **แม้แต่ superadmin**

**ต้นเหตุ — ไม่ใช่กับดักลำดับ deploy (`.claude/rules/permissions.md`) รอบนี้**: `supplier_group:*` และ
`item_supplier:*` ขึ้นมาพร้อมกันตั้งแต่ commit `13e4879` (`feat: add price list and supplier group
management`) มี `@RequirePermission()` ครบ และ `permissions:sync` สร้างแถวใน catalog ให้แล้วด้วย —
แต่**ไม่เคยมี grant migration ตามมาเลย** จึงไม่มี policy statement ไหนชี้มาที่ทั้ง 6 สิทธิ์ ·
catalog row ที่ไม่มีใคร grant = default-denied ทุกคน ไม่มีข้อยกเว้นให้ superadmin (ไม่มี bypass ใน
`PermissionGuard`) · ตรวจซ้ำทั้งระบบด้วย query "api-plane permission ที่ไม่ได้ผูกกับ
`POL_SUPERADMIN_FULL_ACCESS`" — เจอ **6 แถวนี้เท่านั้น** ไม่มีที่อื่นค้างอีก

**ต้นเหตุที่ 2 — ทำไมแก้ผ่านหน้า Policy admin ไม่ได้**: `PUT /policies/:id/statements` ตีกลับ
`สิทธิ์ "report:print_template_restore" อยู่ในระนาบ (plane) "api" จึงใช้กับ statement ระนาบ "ui" ไม่ได้` ·
ใน DB มี `statement_actions` เก่า 4 แถว (`report:print_template_restore`,
`report:print_template_history_read` × 2 policy) ที่แขวน permission ระนาบ `api` ไว้บน statement ระนาบ
`ui` — เขียนไว้ก่อนที่ `PoliciesService.assertPermissionsUsable()` จะมีอยู่ · หน้าฟอร์มโหลด statement เดิม
มาแล้ว PUT กลับทั้งก้อน แถวพิษจึงถูกส่งซ้ำทุกครั้ง → **policy นั้นบันทึกไม่ได้อีกเลย** ไม่ว่าจะแก้อะไร
และลบแถวพิษออกจาก UI ก็ไม่ได้เพราะ UI บันทึกไม่ผ่านตั้งแต่แรก

**ที่แก้** (migration รันบน DB จริงแล้ว — dev/prod ใช้ Postgres ตัวเดียวกัน, §4 กับดัก #10):

- `1789742065734-GrantSupplierGroupAndItemSupplierPermissionsToMockPolicies` — grant ทั้ง 6 สิทธิ์
  (`supplier_group:` + `item_supplier:` × view/create/update) ให้ `POL_SUPERADMIN_FULL_ACCESS` +
  `POL_STAFF_GENERAL_ACCESS` ตาม pattern เดิมทุกประการ
- `1789742065735-RemovePlaneMismatchedStatementActions` — ลบแถวที่ plane ของ permission ไม่ตรงกับ
  plane ของ statement **ทั้งหมด** (เขียนเป็นเงื่อนไขทั่วไป ไม่ hardcode 4 id) · ไม่มีใครเสียสิทธิ์:
  `PermissionResolverService` แบนสิทธิ์รวมโดยไม่สนใจ plane อยู่แล้ว และทั้งสอง policy ถือ
  `report:*` คู่นั้นบน statement ระนาบ `api` อยู่ก่อนแล้ว · `down()` ตั้งใจย้อนไม่ได้
- smoke ใหม่ 2 ไฟล์ที่จะจับ 403 แบบนี้ได้ตั้งแต่ก่อนถึงมือ FE —
  `apps/supplier-bc/test/smoke/supplier-groups.smoke.mjs` และ
  `apps/inventory-bc/test/smoke/item-suppliers.smoke.mjs` ·
  `pnpm verify supplier-bc` + `pnpm verify inventory-bc` เขียวทั้งคู่ (200 จริงผ่าน guard จริง)

**สิ่งที่ผู้ใช้ต้องทำ**: สิทธิ์ถูก resolve ตอน login แล้วเก็บใน Redis session (ไม่ได้อยู่ใน JWT — JWT มีแค่
identity + `jti`) · **token เดิมยังโดน 403 ต่อจนกว่าจะ login ใหม่หรือ refresh** ไม่ต้อง deploy อะไร
เพราะเป็นข้อมูลใน `erp_iam` ล้วน

### 2026-09-12 · ฟอร์ม ภ.พ.30 พิมพ์ได้จริง ✅ **implement + verify + smoke** (ข้อ 4 ของคิว 7→6→4→8)

`POST /finance-bc/v1/vat-returns/print` — เรนเดอร์ช่อง 1-16 ของแบบจริงผ่าน print engine เดิม ·
รายละเอียดเต็ม + เหตุผลของทุกการตัดสินใจ: `HANDOFF-Backlog-Reporting-Print-Tax.md` **§4.6**

สิ่งที่ต้องรู้ถ้าจะทำแบบ ภ.ง.ด. ตัวต่อไป:

- **เอกสารที่ไม่มีแถวของตัวเอง ใช้ UUIDv5 ของงวดแทน `source_document_id`** — pipeline นับสำเนาต่อ id
  นั้น การพิมพ์ซ้ำเดือนเดิมจึงต่อเลขสำเนาได้ถูกต้อง (ดู `VAT_RETURN_PERIOD_ID_NAMESPACE` — **ห้ามเปลี่ยน
  ค่า** เพราะจะรีเซ็ตประวัติสำเนาของทุกงวดที่พิมพ์ไปแล้ว)
- **ช่องที่ระบบไม่รู้ ให้พิมพ์ว่าง + เขียนข้อสมมติไว้บนใบ** ไม่ใช่เติม 0.00 (ช่อง 10/13/14/15/16)
- **`company_tax_id_digits` มีให้ใช้แล้วทุกเทมเพลต** (13 ช่องต่อ 1 ตัวเลข ประกอบที่ `mergeParams()`)
  แบบ ภ.ง.ด.3/53 ที่ตีช่องเลขผู้เสียภาษีเหมือนกันเรียกใช้ได้เลย
- permission `vat_return:print` sync + grant migration รันบน DB จริงแล้ว (`1789227196321`) ·
  `print_templates.code='vat_return'` + `document_types.code='vat_return'` สร้างผ่าน API แล้ว
  (เทมเพลตต้นฉบับอยู่ที่ `apps/report-bc/src/modules/print-template/assets/templates/vat-return.html`)

**deploy แล้ว** — commit `8bb83f3` · run `34707791768` ขึ้น ❌ รอบแรกเพราะ ssh หลุดตอน reload ตัวสุดท้าย
ทั้งที่ reload ครบแล้วจริง (ดู §4 กับดัก #18) · re-run แล้วเขียว · ยืนยันบนเครื่อง: route
`POST /finance-bc/v1/vat-returns/print` mapped ทั้งสอง worker · **ยังไม่ได้ยิง E2E ผ่านโดเมนจริง** —
smoke วิ่งบน DB/broker/Gotenberg/storage ชุดเดียวกับโปรดักชันอยู่แล้ว ส่วนที่ยังไม่ถูกทดสอบคือชั้น Kong
เท่านั้น (ซึ่งไม่ได้แก้อะไรในรอบนี้)


### 2026-09-11 · `low_stocks` ไม่เคยถูกเขียนเลยสักแถว ✅ **แก้ + deploy แล้ว** · gl_accounts ปิดจุดค้างที่ 1

**ที่มา**: ตามข้อ 3 ของลิสต์ §0 (ยืนยันผล cron) — ปรากฏว่าไม่ใช่ "รอ cron" แต่เป็นบั๊กเงียบ

**`expiry_alerts` — ว่างอย่างถูกต้อง** ปิดเคส: log ทุกคืนคือ `[Expiry Alert] Scanned 0 lot(s) expiring
within 30 day(s)` และใน `erp_inventory` มี `lots` 2 แถว **ไม่มีแถวไหนมี `expiry_date`** เลย → ไม่มีอะไร
ให้เตือน สแกนจึงไม่ยิงอีเวนต์ (chunk_count = 0)

**`low_stocks` — พังทุกคืนตั้งแต่ deploy 2026-09-05** ไล่หลักฐานครบสาย: cron ยิงจริง
(`[Reorder Alert] Scanned 114 product/warehouse pair(s) below their reorder point (113 out of stock)`)
· report-bc รับจริง (`[LowStock] Received stock.low chunk 1/1, 114 product(s)`) · แล้วตายที่
`ERROR [DB Error] code 21000 in low_stocks — ON CONFLICT DO UPDATE command cannot affect row a second time`

ต้นเหตุ: `low_stocks` unique ที่ **`product_id` เดี่ยว** แต่ `reorder_levels` ตั้งจุดสั่งซื้อ**ต่อสินค้า
ต่อคลัง** — ข้อมูลจริง 114 แถว / **70 สินค้า** (ซ้ำ 44 แถว เพราะสินค้าเดียวต่ำใน 2–3 คลัง) Postgres จึง
ปฏิเสธทั้ง statement ทั้งคืนหายหมด ไม่ใช่แค่แถวซ้ำ · `expiry_alerts` รอดเพราะคีย์เป็น `lot_id`

**แก้**: unique + conflict target → `(product_id, warehouse_id)` (entity + service) · migration
`1789060158848-FixLowStockNaturalKeyToProductWarehouse` (generate จาก entity diff, รันบน DB จริงแล้ว) ·
unit test เพิ่มเคส "สินค้าเดียวกัน 2 คลังใน chunk เดียว" · **smoke ไฟล์แรกของ report-bc**
(`low-stocks.smoke.mjs`) เช็ค natural key บน DB จริง + เทียบจำนวนแถวกับที่ inventory-bc รายงาน ·
พิสูจน์บน DB จริงด้วย statement รูปเดียวกับที่พัง → `INSERT 0 2` แล้ว `ROLLBACK` · commit `e98120c`
push + deploy สำเร็จ (run `34543189180`, 4m8s)

**ยืนยันบนโปรดักชันแล้ว 2026-09-12** — scan รอบ 02:00 (19:00 UTC 2026-09-11) เขียนลงจริง: **114 แถว / 70 สินค้า / 6 คลัง / 113 แถว out of stock**, `last_scanned_at = 2026-09-11 19:00:00+00` ตรงกับที่ log ฝั่งยิงรายงานทุกตัวเลข · รอบก่อนหน้า (02:00 ของ 2026-09-11) ยังพังอยู่ด้วย **42P10** `there is no unique or exclusion constraint matching the ON CONFLICT specification` เพราะ migration ขึ้นก่อน deploy — เป็นช่วงคาบเกี่ยวที่รู้ตัวอยู่แล้ว และเป็นหลักฐานยืนยันการวินิจฉัยอีกทาง

⚠️ **ลำดับที่ต้องระวังถ้าเจอแบบนี้อีก**: migration รันก่อน deploy = โค้ดเก่าบนเครื่องส่ง
`ON CONFLICT (product_id)` ที่ไม่มี constraint รองรับแล้ว → error เปลี่ยนจาก 21000 เป็น 42P10 (ยังพัง
เหมือนเดิม) ช่วงคาบเกี่ยวนี้ต้องปิดให้ทันก่อนรอบ cron ถัดไป

**`gl_accounts` จุดค้างที่ 1 (smoke §8.3 ข้อ 6) ✅ ปิดแล้ว** — ไม่ต้องตัดสินใจอะไรเพิ่ม: smoke ที่มีอยู่
ทำครบแล้วหลัง runner รับ `needs` · รันจริงรอบนี้: ย้าย role CASH ไป `1111-02` → สร้าง+submit ใบสำคัญ
รับเงินจริง → ยืนยันว่า Cash line โพสต์เข้าบัญชีที่เพิ่งย้าย role → ยกเลิกใบ + คืน role กลับ `1111-01`
(`pnpm verify finance-bc --steps=smoke` เขียวครบ 4 ไฟล์)

**`gl_accounts` จุดค้างที่ 2 (manual QA UI) — ยังไม่ปิด** browser tool ใน session นี้ต่อไม่ได้อีกเหมือนเดิม
· สิ่งที่ทำแทนได้และทำไปแล้ว: `apps/iam/test/smoke/gl-accounts-page.smoke.mjs` — เช็คว่า id ที่ EJS ประกาศ
ถูก bundle อ้างจริง, ทุก `onclick="fn(...)"` ในเทมเพลตแถว/dialog มีตัวจริงลงทะเบียนเป็น global (ไม่งั้นคลิก
แล้ว ReferenceError เงียบ ๆ), key `localStorage` ของ expand/collapse ยังอยู่, dialog ย้าย role ยังโชว์
เจ้าของ role เดิมก่อนยืนยัน · **ยังต้องมีคนคลิกจริง** สำหรับ tree indent/expand/collapse/CRUD


### 2026-09-09 · storage 403 + RPC error taxonomy ✅ **ปิดต้นเหตุทั้ง 2 ชั้น — config live แล้ว, โค้ดรอ deploy**

**อาการที่ผู้ใช้เจอ** — แก้ไขสินค้าใน drawer แล้วแนบรูป: `POST /products/:id/images` ตอบ `503
"Failed to verify the uploaded object — the storage service is unavailable."` สองครั้งติด แล้วสำเร็จ
ในครั้งที่สาม (frontend retry เอง — `confirmProductImage` retry เฉพาะ 503, backoff 400/800 ms) ·
ไฟล์ขึ้น bucket ครบตั้งแต่ครั้งแรกเสมอ

**ชั้นที่ 3 · ต้นเหตุเดิมที่ไม่เคยแก้ที่ต้นทาง** — `.env` บนเครื่องยังเป็น
`STORAGE_S3_ENDPOINT=<public domain>` และไม่มี `STORAGE_S3_PUBLIC_ENDPOINT` เลย ⇒ `HeadObject`
ของ storage-bc เองวิ่งออกอินเทอร์เน็ตผ่าน CDN/WAF แล้วโดน 403 เป็นบางครั้ง (repro สด: signed HEAD
ผ่าน public **403 ปนมา 1/8** · ผ่าน internal **200 ทั้ง 8/8**) · เกิดมาแล้ว 09-06 (6 ครั้ง), 09-07
(8 ครั้ง), 09-09 (5 ครั้ง ใน 3 ช่วง) — runbook เขียนวิธีแก้ไว้ตั้งแต่ 09-07 แต่แก้แค่โค้ด ไม่ได้แก้ค่า

**ชั้นที่ 4 · ของใหม่ กระทบทั้งระบบ** — `app.connectMicroservice()` เรียก `registerListeners()` +
`setIsInitialized(true)` **ทันทีก่อน return** และนั่นคือขั้นที่ผูก handler เข้ากับ enhancer ·
`bootstrap.util.ts` เรียก `useGlobalInterceptors()`/`useGlobalFilters()` **หลังจากนั้น** → Nest warn
`Cannot apply global exception filters: registration must occur before initialization.` แล้วทิ้งไป
⇒ `RpcExceptionsFilter` **ไม่เคยทำงานเลยสักครั้งในทุก BC** ⇒ exception ทุกตัวจาก `@MessagePattern`
กลายเป็น envelope default ของ Nest ⇒ `sendWithContext` อ่านไม่ออก ตกไปทาง `defaultValue` ·
หลักฐาน: log ฝั่ง inventory-bc มี `error_message: {"status":"error","message":"Internal server error"}`
22 ครั้ง และไม่มี `MICROSERVICE_RPC_ERROR_*` แม้แต่บรรทัดเดียวทั้งเครื่อง · **ชั้นนี้บังชั้น 3 มิด**
จนวินิจฉัยผิดไปหนึ่งรอบว่า "RPC ไปไม่ถึง storage" (ทั้งที่ trace เห็น hop ครบและ storage log 403 ไว้)

**ที่แก้**

| จุด | ทำอะไร |
|---|---|
| `.env` (บนเครื่อง) + secret `ENV_FILE` **ทั้ง production และ development** | `STORAGE_S3_ENDPOINT` → internal · `STORAGE_S3_PUBLIC_ENDPOINT` → public domain · สำรองไฟล์เดิมไว้ที่ `.env.bak-2026-09-09-storage-endpoint` · **ต้องแก้ secret ทั้งสอง Environment** ไม่งั้น deploy จากอีก branch เขียนทับกลับ |
| `libs/common/.../bootstrap.util.ts` | `connectMicroservice(options, { deferInitialization: true })` → ผูก enhancer → `registerListeners()`/`setIsInitialized()`/`setIsInitHookCalled()` เอง · **ไม่ใช้ `init()`** เพราะจะรัน `onModuleInit`/`onApplicationBootstrap` ซ้ำบน container ที่แชร์กับ HTTP app |
| RPC controller 26 ไฟล์ | `@UseFilters(RpcExceptionsFilter)` ระดับคลาส คู่กับ `@UseInterceptors(RmqAckInterceptor)` — metadata ของคลาสไม่ขึ้นกับลำดับ lifecycle จึงพังเงียบไม่ได้อีก |
| `libs/common/.../microservice-client.service.ts` | `resolveRpcHttpStatus()` — คง 502/503/504 ไม่ยุบเป็น 500 (500 = "อาจเขียนไปแล้ว อย่า retry" ซึ่งตรงข้ามกับความจริงของเคสนี้) + แปลง composite code `400001` → 400 |
| `apps/inventory-bc/test/smoke/product-images.smoke.mjs` | ใหม่ — presign → PUT → confirm จริง + ล็อกทั้งสามผลลัพธ์ (201 / 400 "ไม่เคยอัป" / 503 ที่ต้องมีคำของ storage-bc เอง) |

**วัดผลจริง** — span `HEAD` ของ storage: ก่อน 403 ใน 628 ms พร้อม dns+tcp+**tls** (ทั้ง request 650 ms)
· หลัง 200 ใน **1.9 ms** ยิงตรงในวง ไม่มี DNS/TLS (ทั้ง request 62 ms) · ยิงครบ flow **5/5 ได้ 201** ·
local curl e2e แยกครบสามเคส · และย้อนโค้ด bootstrap กลับแล้ว smoke **FAIL** พร้อม payload เดียวกับ
ที่ผู้ใช้เจอเป๊ะ = เป็น regression lock จริง ไม่ใช่ test ที่ผ่านเพราะบังเอิญ

**บทเรียนที่แพงที่สุดของรอบนี้** — runbook เขียนไว้ถูกต้องตั้งแต่ 09-07 แต่ยังเกิดซ้ำอีก 2 วัน เพราะ
**"แก้โค้ดแล้ว" ไม่เท่ากับ "แก้ค่าที่ deploy ใช้จริงแล้ว"** · และ **ข้อความ error ที่ผู้ใช้เห็นเป็นของ
*ผู้เรียก* ไม่ใช่ของ service ที่พัง** — ถ้าไม่ไล่ดูว่าใครเป็นเจ้าของประโยคนั้น จะไล่ผิดชั้นทั้งรอบ

**ค้าง** — โค้ดยังไม่ deploy (dist บนเครื่องเป็นของ 09-08) · `nx lint` ของ finance-bc/storage แดงอยู่
จากงานคนอื่น/หนี้เดิมใน HEAD ไม่เกี่ยวกับรอบนี้ · orphan object ใน bucket ยังไม่มีใครเก็บกวาดเป็นรอบ

### 2026-09-09 · print pipeline P3 + P4 ✅ **พิมพ์ได้ครบ 25/25 ใบ · 11 endpoint · 5 BC**

รายละเอียดเต็ม: `HANDOFF-Document-Print-Pipeline.md` §7.3 · สรุปสั้น:

**ส่งมอบ** — `receipt_full_tax_invoice` (ใบกำกับภาษีเต็มรูป/ใบเสร็จรับเงิน) และ `quotation_standard`
(ใบเสนอราคา) เป็นเทมเพลต `banded` จริง: ตารางรายการมีเส้นครบพร้อม filler เต็มกล่อง, หัวเอกสาร/หัว
คอลัมน์ซ้ำทุกหน้า, "มีต่อหน้า N", สรุปยอดแยก VAT (§86/4(6)), จำนวนเงินเป็นตัวอักษร, ช่องเซ็น, ลายน้ำ
DRAFT · ต้นฉบับ HTML เก็บใน repo ที่ `apps/report-bc/.../assets/templates/` (แหล่งความจริงยังเป็นแถวใน
`print_templates` — ไฟล์มีไว้ review + apply ซ้ำกับ deployment ใหม่)

**บั๊กจริง 3 ตัวที่เจอ** (ทุกตัวมองไม่เห็นจาก unit test — ต้องพิมพ์จริงถึงเจอ):
1. paginator หา `tbody`/`thead` แบบไม่ scope → แถวสินค้าไปโผล่ในตารางของหัวเอกสาร **หน้าเละแต่ไม่ error**
2. `quotations-print.smoke.mjs` ไม่ได้ประกาศ `needs` → 503 ที่อ่านเหมือน sales-bc พัง (กับดักตาม `CLAUDE.md`)
3. `mergeParams()` ให้ BC ผู้เรียก override `company_*` และ `draft_watermark_text` ได้ → ปลอมตัวตนผู้ออก
   เอกสาร/พิมพ์ร่างแบบไม่มีลายน้ำได้ · สลับให้คีย์ของเซิร์ฟเวอร์ชนะเสมอ

**เพิ่ม schema** — `customer_address` ทั้ง `receipts` และ `quotations` (§86/4(3) บังคับให้ใบกำกับภาษี
แสดงที่อยู่ผู้ซื้อ แต่ไม่เคย snapshot มาก่อน) + `address` ใน `ICustomerLookupResult` · migration รันบน
DB จริงแล้วทั้ง 2 BC (nullable ไม่ backfill — เอกสารเก่าไม่มีค่านี้จริง)

**🔴 ค้างจริง (ไม่ใช่โค้ด)** — `company_profiles` ของ deployment นี้**ว่างทุกช่อง** (P0 จงใจ seed แถว
เปล่าแทนที่จะเดาค่า) เอกสารทุกใบจึงพิมพ์โดยไม่มีชื่อ/เลขผู้เสียภาษี/ที่อยู่ผู้ขาย · smoke เตือนทุกครั้ง
แต่ไม่ทำให้ verify แดง เพราะเป็นข้อมูลของ deployment ไม่ใช่ความถูกต้องของโค้ด · **ต้องกรอกก่อนเอา
เอกสารไปให้ลูกค้า**

**P4 ต่อทันทีในรอบเดียวกัน — 12/25** (`HANDOFF-Document-Print-Pipeline.md` §7.4): ไม่ได้เขียน HTML
12 ไฟล์ แต่แยกไฟล์ตามความต่าง **เชิงโครงสร้าง** 4 ไฟล์ (ใบกำกับภาษี / เอกสารไม่มี VAT / ใบลดหนี้-
เพิ่มหนี้ / ใบเสนอราคา) แล้วให้ชื่อเอกสารกับโน้ตภาษีมาเป็น params ตามแพตเทิร์น `wht_line` ของ P3 ·
**ใบลดหนี้/เพิ่มหนี้ต้องแก้ mapper จริง**: §86/10 ขอสามตัวเลข (มูลค่าเดิม/ที่ถูกต้อง/ผลต่าง) แต่ระบบ
เก็บแค่ผลต่าง — ต้องโหลด relation `reference_receipt` ตอน print แล้วคำนวณ · **สาเหตุการออกเอกสาร
ยังไม่มีคอลัมน์ของตัวเอง** ใช้ `remark_th` ไปก่อน (ถ้าจะทำให้ถูกเต็มรูปต้องคุยเรื่อง schema ก่อน) ·
เหลืออีก 13 ใบที่**ยังไม่มี `POST /:id/print` เลย** — งานต่อใบคือ endpoint+mapper+smoke ของ BC
เจ้าของ ไม่ใช่แค่ HTML

**รอบสอง (ตามที่ผู้ใช้สั่งให้เน้นใบหลัก)** — 3 อย่าง:
1. **`adjustment_reason` เป็นคอลัมน์จริงแล้ว** (ไม่ใช้ `remark_th` แทนอีก) — บังคับกรอกเมื่อ
   `document_type=CREDIT_NOTE|DEBIT_NOTE` ตาม §86/10 และถูกบังคับเป็น `null` สำหรับอีก 6 ประเภท ·
   `update()` ประเมินใหม่ทุกครั้งเพราะ `document_type` ยังเปลี่ยนได้ตอน DRAFT
2. **กรอก `company_profiles` ด้วยข้อมูลตัวอย่าง** ตามที่ผู้ใช้สั่ง (ผู้ใช้จะบันทึกข้อมูลจริงทีหลัง) —
   `tax_id = 0000000000000` และที่อยู่มีคำว่า "(ข้อมูลตัวอย่าง — รอบันทึกข้อมูลจริง)" ติดอยู่บนตัว
   เอกสารเอง เพื่อไม่ให้เผลอส่งออกไปโดยคิดว่าเป็นข้อมูลจริง · เอกสารที่พิมพ์มีบล็อกผู้ออกครบแล้ว
3. **`POST /goods-receipts/:id/print`** (inventory-bc) — เทมเพลต `goods-receipt.html` เป็นใบเดียวที่มี
   **คอลัมน์ล็อต/วันหมดอายุ** และพิมพ์จำนวนสองชุด (หน่วยสต็อก + ที่ผู้รับกรอก) · **GRN ไม่ snapshot
   อะไรเลยนอกจาก id** — เพิ่มชื่อ/SKU สินค้าบนบรรทัด และ `po_number`/ชื่อผู้ขายบนหัวเอกสาร ได้ฟรีจาก
   lookup ที่ validate อยู่แล้วทั้งคู่ ไม่ต้องยิงข้าม BC ตอนพิมพ์
4. **`POST /purchase-orders/:id/print`** (supplier-bc) — endpoint ใหม่ตัวแรกหลัง P2 + เทมเพลต
   `purchase-order.html` (ไม่มี VAT เลย เพราะภาษีจบที่ใบกำกับของผู้ขาย) · **เจอว่า
   `purchase_order_items` ไม่เคย snapshot ชื่อ/SKU สินค้า** — ใบที่พิมพ์จะไม่มีรายการสินค้า · เพิ่ม 3
   คอลัมน์ + ให้ RPC เดิมที่ validate สินค้าอยู่แล้วคืนค่ามาเก็บ (เดิมทิ้งผลลัพธ์ไปเปล่า ๆ)

**ยืนยัน** — `pnpm verify finance-bc`/`sales-bc`/`supplier-bc`/`report-bc` เขียวครบ · smoke ยิงพิมพ์จริงผ่าน
RMQ → Gotenberg → storage แล้วเช็คกลับว่าเป็น `banded` v3, snapshot มี `items[]`, ลายน้ำตรงสถานะ,
PDF จริง ~70KB · **พิมพ์ใบลดหนี้จริงด้วย** แล้วเช็คว่า `original_total` ไม่ว่าง (พิสูจน์ว่า relation
ถูกโหลด — ถ้าลืมขอจะว่างเงียบ ๆ) และเลขเดินถูก `original 360.80 → corrected 270.60` · render ด้วย
Chrome ในเครื่องแล้วดูหน้ากระดาษจริงทั้ง 4 แบบ (34 บรรทัด → 3 หน้า)

---

### 2026-09-08 · `tax_configs` เคย version อัตราภาษีไม่ได้เลย ✅ **แก้ constraint + supersede endpoint + Admin UI + smoke — ครบ**

**ตารางถูก ship มาด้วย `UNIQUE (code)` เปล่าๆ ซึ่งขัดกับทุกอย่างที่สร้างทับบนมัน** — `effective_from`/
`effective_upto` มีอยู่เพื่อทำ versioning, `assertNoOverlappingPeriod()` เขียนไว้รองรับหลายแถวต่อ code
ที่ช่วงไม่ทับกัน, และ `resolveEffectiveRate()` ก็จัดการเคสเจอหลาย candidate แล้ว (ถึงขั้น 409 ปฏิเสธการเดา)
แต่**ไปไม่ถึงโค้ดพวกนั้นเลย** เพราะ Postgres ตี `VAT7` แถวที่สองตกก่อน ผลคือทางเดียวที่จะเปลี่ยนอัตราตาม
ประกาศรัฐคือ**เขียนทับแถวเดิม** ซึ่งทำลายช่วงเวลาที่อัตราเก่าเคยมีผล → เอกสารที่ backdate เข้าไปในช่วงนั้น
จะ resolve ได้อัตราใหม่ (ผิด)

**Constraint** — เปลี่ยนเป็น partial unique index บนแถวที่ยังมีผลอยู่:
`(code) WHERE effective_upto IS NULL AND deleted_at IS NULL` (migration
`1788713267769-FixTaxConfigsCodeVersioning`) ประวัติทำได้แล้ว แต่ยังกัน "สองแถวเปิดค้างพร้อมกันต่อ 1 code"
ไว้ — เพราะสองแถวเปิดจะทำให้ `resolveEffectiveRate()` เจอ 2 candidate ทุกวันหลังแถวหลังเริ่ม แล้ว 409
**ตอนออกใบกำกับ** ซึ่งเป็นจังหวะที่แย่ที่สุด ส่วนช่วงที่ปิดแล้วทับกันปล่อยให้
`assertNoOverlappingPeriod()` คุม (index เขียน range check ไม่ได้) · `deleted_at IS NULL` อยู่ใน predicate
เพราะแถวเป็น soft-delete ถ้าไม่ใส่ แถวที่ลบแล้วจะยึดช่อง "เปิด" ของ code นั้นไว้ตลอดกาล

**`POST /tax-configs/:id/supersede`** — ปิดอัตราที่มีผลอยู่ + เปิดอัตราใหม่ใต้ code เดิม ใน transaction เดียว
ใต้ row lock (`pessimistic_write`) **ที่ต้องเป็น endpoint เดียวเพราะลำดับการเขียนไม่สมมาตร**: สร้างแถวใหม่
ก่อนจะ fail สะอาดที่ index เอง แต่ปิดแถวเก่าก่อนจะเปิดช่องที่ code นั้น**ไม่มีอัตราใดมีผลเลย** —
`resolveEffectiveRate()` คืน `null` และ `ReceiptsService` ตีความว่า 0% แล้วออกเอกสารต่อ (จงใจ เพราะบริษัท
ที่ไม่จด VAT ไม่มีอัตรา) → **ใบกำกับภาษีที่ออกในช่องนั้นจะไม่มี VAT และไม่มีอะไรเตือน** · อัตราเดิมถูกปิดที่
**วันก่อนหน้า** วันเริ่มของอัตราใหม่ตามปฏิทินไทย (ทั้งสองขอบเป็น inclusive calendar day ถ้าแชร์วันเดียวกัน
วันนั้นจะมีสองอัตรา)

**Admin UI** (`apps/iam`) — `views/tax-configs` list + form ตาราง**เดียว**อ่านเป็น version history
(คอลัมน์ช่วงที่มีผล + badge `ใช้อยู่ปัจจุบัน`/`ยังไม่เริ่ม`/`ถูกแทนที่แล้ว`/`ปิดใช้งาน` คำนวณฝั่ง client) ·
filter 3 ตัว: ค้นหา, ประเภท VAT/WHT, ช่วงเวลา (ใช้ `effective_upto||$isnull||true|false`) · ปุ่ม
"ปรับอัตราใหม่" เปิด dialog เรียก supersede — โผล่เฉพาะแถวที่ยังไม่ปิด **จงใจไม่ทำเป็น "แก้ไขอัตรา"
เพราะนั่นคือสิ่งที่งานนี้ทั้งงานพยายามกันไม่ให้เกิด** · ทุก input วันที่ผ่าน
`toDateInputValue`/`fromDateInputValue` ที่มีอยู่แล้วใน `utils.js` (`<input type="date">` ให้
`YYYY-MM-DD` เปล่าซึ่ง `@IsISO8601()` ปฏิเสธ และ slice ISO ดิบจะเพี้ยนไปหนึ่งวันสำหรับ instant หลัง 17:00)

**Refactor เมนูซ้าย** — กลุ่ม `ระบบ` เดิมโตจนกลายเป็นถังรวมของ 3 bounded context (คลังสินค้า, ผังบัญชี,
เทมเพลตพิมพ์ อยู่ปนกัน) แยกเป็น **ตั้งค่าบัญชีและการเงิน / ตั้งค่าคลังสินค้า / ตั้งค่าเอกสาร** ตามเจ้าของข้อมูล
URL เดิมทั้งหมด (bookmark/permission ไม่กระทบ) · เปลี่ยน `ประเภทภาษี` → **`ประเภทภาษีสินค้า`** เพื่อไม่ให้
อ่านเป็นคำเดียวกับหน้า `อัตราภาษี` ใหม่ — inventory-bc จัดประเภทสินค้า, finance-bc บอกอัตรา, ใบกำกับต้องอ่าน
ทั้งสองแหล่ง (srs-p5 §2)

**Permission** — ไม่สร้าง permission ใหม่เลย: supersede ใช้ `tax_config:update` เดิมร่วมกับ PUT/DELETE
(ถ้าไว้ใจให้แก้อัตราก็ไว้ใจให้ supersede ได้ — และเลี่ยงกับดัก deploy-order ไปเลย) · ui-plane
`page:view_tax_configs` ใช้ self-upsert pattern (`SeedTaxConfigsUiPermission1788755781581`) ปลอดภัย
ไม่ว่าจะรันก่อน/หลัง `permissions:sync`

**Smoke** (`apps/finance-bc/test/smoke/tax-configs.smoke.mjs`) — จุดสำคัญคือ**เคสนี้ unit test มองไม่เห็น
โดยหลักการ** เพราะมัน mock repository จึง "insert" แถวที่ Postgres จะตีตกได้อย่างสบายใจ ใช้ `code` สุ่มต่อรัน
+ ลงวันที่ปี 2090+ (กันไม่ให้อัตรา smoke resolve ชนเอกสารที่ smoke ไฟล์อื่นออกวันนี้) + `WHT` (ไม่มีอะไรใน
suite ออกเอกสารที่แบก WHT) และ soft-delete คืนใน `finally` ซึ่งคืนช่อง "เปิด" ของ code ให้รันซ้ำได้

**เพิ่มเติมที่ทำติดไปในรอบเดียวกัน** — `needs` ใน smoke runner: `scripts/verify.mjs` เดิมสตาร์ทแค่
`auth`+`iam`+BC ที่เทส ทำให้ smoke ที่ข้าม BC ได้ 503 ซึ่ง**หน้าตาเหมือน regression ของ BC ที่กำลังเทส**
(gl-accounts + receipts-print แดงอยู่วันนึงเพราะเรื่องนี้ และตอนแรกวินิจฉัยผิดว่าเป็นเพราะ `account_role`
enum เพิ่ม role) ตอนนี้ไฟล์ smoke ประกาศ `needs: ['report-bc', 'storage']` เองแล้ว runner สตาร์ทให้ ·
และเพิ่ม `apps/iam/test/smoke/admin-pages.smoke.mjs` ตัวแรกของ iam — iam โฮสต์หน้า admin 18 หน้าโดย
**ไม่มี smoke แม้แต่ไฟล์เดียว** ทั้งที่ typecheck/lint ไม่เคยเปิดไฟล์ `.ejs` และ unit test ทดสอบแค่
view controller คืนชื่อ template ไม่ใช่ template resolve ได้จริง → include พิมพ์ผิด/ลืมลงทะเบียนใน
`build-assets.mjs` จะเขียวแล้ว 500 บน production ตอนคลิกครั้งแรก

---

### 2026-09-07 · Fiscal Year Closing / ยอดยกมา (D2) ✅ **backend + Admin UI + smoke — implement ครบ**

Backlog D2 จากแผน chart-of-accounts (`HANDOFF-Configurable-Chart-Of-Accounts.md` §9/§11) — เต็มแผนอยู่ที่
`HANDOFF-Fiscal-Year-Closing.md`. สรุปสั้น:

**Backend** (`apps/finance-bc/src/modules/fiscal-year-close/`, โมดูลใหม่คัดลอกโครง `fx-revaluation/`) —
`finance_settings.fiscal_year_start_month` (1-12, default 1) + `resolveFiscalYear()`/`fiscalYearBounds()`
ใหม่ใน `@lib/common/utils/fiscal-year.util.ts` · `POST /fiscal-year-closes` ปิดปีบัญชีถาวร (guard 3 ชั้น:
ปิดซ้ำไม่ได้, ต้องเรียงลำดับ, ต้องปิดงวดรายเดือนครบทั้งปีก่อน) โพสต์ direct-method closing entry ล้าง
REVENUE/EXPENSE เข้า role ใหม่ `RetainedEarnings` (บัญชีที่ 15, ผูกกับ `3200-00` ที่ seed ไว้แล้ว) · snapshot
ถาวร `gl_account_year_end_balances` (opening/period_activity/closing_balance แบบ raw debit-credit
เหมือน `TrialBalancesService.build()`) · `GET /gl-account-year-end-balances` คือ endpoint "ยอดยกมา"
ที่ตอบโจทย์ `balances[]` ของระบบอ้างอิงที่เทียบไว้ตอนเริ่มทำ chart-of-accounts

**เจอบั๊กจริงระหว่างทำที่ unit test (mock) จับไม่ได้แต่ smoke (DB จริง) จับได้**: `Repository.findOne({
order: {...} })` ที่ไม่มี `where` เลย — TypeORM เวอร์ชันปัจจุบัน throw `"You must provide selection
conditions"` แทนที่จะคืนแถวแรกตาม order เฉยๆ (ต่างจากพฤติกรรมเก่าที่คุ้นเคย) ต้องใส่ `where: {}` เสมอ
(ตรงกับที่ `FinanceSettingsService.getOrCreate()` ทำอยู่แล้วโดยบังเอิญ) — แก้แล้ว เพิ่มคอมเมนต์เตือนไว้

**Admin UI** (`apps/iam`) — หน้าเดียว `views/fiscal-year-closes` (list + ปุ่ม "ปิดปีบัญชี" เปิด dialog
ยืนยัน ไม่มีฟอร์มสร้าง/แก้เลยเพราะเป็น action ทางเดียว) ปุ่ม "ดูยอดยกมาต่อบัญชี" ลิงก์ตรงไป raw API
response (ไม่ได้ทำหน้าตารางแยกให้ `gl_account_year_end_balances` เต็มรูปตามที่แผนเสนอไว้ — ลดขอบเขต
เพื่อความเร็ว ถ้าต้องการหน้าเต็มทีหลังค่อยทำเพิ่ม)

**Smoke** (`apps/finance-bc/test/smoke/fiscal-year-close.smoke.mjs`) — **ไม่ปิดปีบัญชีจริง**: การปิดปีบัญชี
ไม่มี reverse เลย (ต่างจาก gl-accounts/payment ที่ cancel คืนได้) ปิดปีจริงบน DB ที่ใช้ร่วมกันจะกินเลข
ปีถาวรและบังคับให้ปีถัดไปต้องปิดตามลำดับตลอดไป — ทดสอบด้วยการยิง `POST /fiscal-year-closes` กับปีปัจจุบัน
(ที่ยังไม่ปิดงวดครบแน่ๆ) แล้วเช็คว่าถูกปฏิเสธ 400 ถูกต้อง (พิสูจน์ guard/permission/route จริงโดยไม่ทำ
irreversible action) · ระหว่างทางเจอ **CASH role ค้างอยู่ที่บัญชีผิด** (`1111-02` แทนที่จะเป็น `1111-01`)
จาก run ก่อนหน้าที่ crash กลางคันเพราะ auth service ไม่เสถียรในเครื่อง — แก้กลับด้วย SQL ตรงแล้ว ยืนยันว่า
`1111-01` (`is_locked=true`) ถือ CASH role ถูกต้องแล้ว

**Permission 2-plane** — ทำถูกตั้งแต่ต้นรอบนี้ (เรียนจากบั๊ก gl-accounts): `permissions:sync` ก่อน แล้วค่อย
`GrantFiscalYearClosePermissionsToMockPolicies` (api-plane 3 ตัว) · ui-plane 2 ตัว
(`page:view_fiscal_year_closes`/`component:close_fiscal_year`) ใช้ `SeedFiscalYearClosesUiPermission`
self-upsert pattern ปลอดภัยไม่ว่าจะรันก่อน/หลัง sync

---

### 2026-09-06 · Configurable Chart of Accounts (`gl_accounts`) ✅ **backend + Admin UI + permission fix — ยังมี 2 จุดค้าง**

รายละเอียดเต็ม/decision log: `HANDOFF-Configurable-Chart-Of-Accounts.md`. สรุปสั้น:

**Backend** (`apps/finance-bc`, commit `c5c61e4`) — `gl_accounts` เป็น nested-set tree ที่ตั้งค่าได้ต่อ
deployment แทน `GlAccount` TS enum เดิม (ลบทิ้งแล้ว) · seed มาตรฐาน 216 บัญชี · 14 `account_role`
คงที่ (`resolveIdByRole()`, cache ในหน่วยความจำ, invalidate ทุกครั้งที่เขียน) ที่ posting service ทั้ง 5
ตัว (payment/receipt/COGS/AP invoice/FX revaluation, รวม 32 จุด) เรียกแทนการ hard-code `code` ·
ย้าย role ข้ามบัญชีได้ผ่าน `PATCH /gl-accounts/:id/role` โดยไม่ต้องแก้โค้ด · migration C (backfill
`ledger_entries.account` enum → `account_id` FK) ผ่าน mapping รหัสเดิม→รหัสผังใหม่ 14 คู่ ตรวจ
`ledger_entries` ทุกแถวมี `account_id` ที่ resolve ได้จริงก่อนรัน — verify แล้วด้วย `pg_dump` ก่อน/หลัง

**เจอบั๊กแพลตฟอร์มจริงระหว่างทำ**: `TransformInterceptor`'s bare-array branch (`GET
/gl-accounts/tree` เป็น endpoint แรกในทั้งระบบที่คืน array เปล่าผ่าน `@ResourceType()`) ไม่เคยใส่
`status` เข้า envelope เลย เพราะ `createSuccessCollectionResponse()` ไม่มี default เหมือนฝั่ง
paginated — แก้ใน `libs/common` แล้ว + regression test 5 เคส (ไม่กระทบ BC อื่น ตรวจแล้ว)

**Admin UI** (`apps/iam`, commit `709dbe4`) — hosted ที่ `apps/iam/views/pages/gl-accounts/`
เหมือนทรัพยากรข้ามบริบทอื่น (`warehouses`/`uoms`) · list เป็น **indented tree จริง** (ต่างจาก
`warehouses` ที่เป็น flat table แม้เป็น nested-set เหมือนกัน — แผนสั่งให้ทำ tree เพราะยังไม่มี
tree-rendering component ให้ก็อปในระบบเลย) พร้อม expand/collapse (localStorage) + search/type filter
(flatten เมื่อ filter active) · ย้าย role แยกเป็น dialog ต่างหาก ไม่ใช่ฟิลด์ในฟอร์ม edit ปกติ (กระทบบัญชี
อีกใบเสมอ)

**แก้กับดัก permission 2-plane** (commit ถัดมา, migration `SeedGlAccountsUiPermission` +
`ReapplyGlAccountPermissionsToMockPolicies`) — grant migration เดิม (`GrantGlAccountPermissionsToMockPolicies`)
shipped **ใน commit เดียวกัน**กับ `@RequirePermission()` ที่มันพึ่งพา ซึ่งเป็นกับดักเดียวกับที่ §4
เตือนไว้ (ดู `ReapplyVatReturnPermissionsToMockPolicies`) — เขียน migration ใหม่ 2 ไฟล์แก้:
ui-plane (4 permission ใหม่ `page:view_gl_accounts`+3 `component:*`) ใช้ pattern self-upsert
(`ON CONFLICT ... DO UPDATE`) ที่ปลอดภัยไม่ว่าจะรันก่อน/หลัง `permissions:sync`, ส่วน api-plane
เป็น Reapply migration แบบเดิม (idempotent, `NOT EXISTS`-guard) — รันทั้งคู่แล้วบน DB จริง ยืนยันด้วย
query ตรงว่าทั้ง 8 permission (4 api + 4 ui) ผูกกับทั้ง 2 mock policy ครบ **หมายเหตุ**: dev/prod ใช้
Postgres ตัวเดียวกัน (§4 กับดัก #10) — migration ที่รันตอน implement ก็คือรันบน production ไปแล้ว
ไม่ใช่แค่ dev เฉยๆ

**ยังค้างจริง (ไม่ใช่แค่ backlog D2-D4 ที่ตัดออกจากขอบเขตแล้วตามคำสั่งผู้ใช้)**:
1. **Smoke test §8.3 ข้อ 6** — ยังไม่ได้ยิงเอกสารจริงที่โพสต์ GL (เช่น submit AP Invoice/Payment Entry)
   **หลัง**ย้าย role เพื่อพิสูจน์ว่า posting เดินตาม role ใหม่ ไม่ใช่ค้าง cache เก่า — ตรวจแล้วพบว่าทุก
   flow ที่โพสต์ GL จริงต้องมี valid `customer_id`/`supplier_id` ที่ verify ผ่าน RPC ข้าม BC จริง (ไม่ใช่แค่
   UUID เปล่าๆ) ยกเว้น `POST /finance-settings/close-period` ซึ่ง**เป็น one-way ratchet ปิดงวดถาวร** —
   ไม่ควรเรียกมั่วบน DB ที่ใช้ร่วมกับ production (ตาม §4 กับดัก #10) เพื่อเทสเฉยๆ ยังไม่ได้ตัดสินใจว่าจะทำ
   ยังไง (รอ user เลือก: เพิ่ม sales-bc เป็น dependency ของ smoke suite / เชื่อ unit test ที่ mock
   `resolveIdByRole()` ต่อ posting service ทั้ง 5 ตัวว่าครอบความเสี่ยงจริงพอแล้ว)
2. **Manual QA UI (§8.4)** — เครื่องมือ browser (claude-in-chrome) ใช้ไม่ได้ใน session ที่ทำงานนี้ —
   ตรวจได้แค่ curl ดู HTML/bundle render ไม่พัง (ไม่ error, element id ครบ) ยังไม่มีใคร click-through จริง
   (tree expand/collapse, สร้าง/แก้/ลบ, ย้าย role ผ่าน dialog) — รอ session ที่มี browser tool หรือมนุษย์ตรวจ

---

### 2026-09-05 · P6 · profit_by_lot + expiry_alerts ✅ **2/4 read model แรก — implement + migrate + deploy แล้ว**

หลังปิด A1/B1/C (ด้านล่าง) ผู้ใช้ถามว่า P6 เสร็จหรือยัง (**ยัง 0%**) แล้วสั่งให้ทำ "task ที่ไม่ติด block"
ตามลำดับความสำคัญ — สำรวจโค้ดจริงก่อนออกแบบ (agent คู่ขนาน 2 ตัว) พบว่า `DOMAIN_EVENT_ROUTING`
route ทุก event ที่มีอยู่จริงไปหา report-bc แล้ว แต่ report-bc มี **0 consumer** เลยสักตัว และ
srs-p6.html §03 อ้างอิง event 3 ตัว (`so.confirmed`/`invoice.issued`/`stock.low`) ที่**ไม่มีอยู่จริงใน
`DomainEvent` enum** — จึงตัดขอบเขตเหลือ 2 read model ที่ event ต้นทางมีอยู่จริงแล้ว: `profit_by_lot`
(จาก `profit.calculated`) และ `expiry_alerts` (จาก `expiry.approaching`)

**สถาปัตยกรรม** — คัดลอก pattern ของ finance-bc's `CogsModule` (`StockEventsController`, consumer
ตัวแรกของทั้งแพลตฟอร์ม) ทุกจุด:
- `ReportProcessedEvent extends ProcessedEventEntity` + `ReportProcessedEventsService extends
  BaseProcessedEventService` — module ใหม่ `processed-event/` แยกต่างหาก (ไม่ผูกกับ feature module ไหน)
  เพราะมี 2 consumer ใช้ร่วมกันตั้งแต่วันแรก ต่างจาก finance-bc ที่ยังมีแค่ 1 consumer จึงเก็บไว้ใน
  `cogs` module เดียว — ทั้ง `profit-by-lot`/`expiry-alert` module import โมดูลนี้แบบทางเดียว (ตรงกับ
  pattern `FinanceSettingAuditLogModule` ของ A1/C ด้านล่าง)
- `profit_by_lots` — **insert-only**, `@Unique('sale_id', 'lot_id')` (เหมือน `cogs_entries`) เพราะ 1
  event ต่อ 1 sale เกิดครั้งเดียว
- `expiry_alerts` — **upsert ต่อ `lot_id`** (คนละแบบกับข้างบน) เพราะสแกนของ inventory-bc รันซ้ำทุกวันและ
  ส่งล็อตเดิมมาซ้ำเสมอพร้อม `days_to_expiry` ที่เปลี่ยนไป — `processed_events` (claim ต่อ `event_id`)
  กันแค่ raw redelivery ของ chunk เดิม ส่วนการ "สแกนวันใหม่ส่งล็อตเดิมมาซ้ำ" ต้อง upsert ถึงจะถูก
- **`lot.created` ไม่ได้ consume** แม้ §03 ของ srs-p6.html เขียนว่า `expiry_alerts` กินทั้งสอง event —
  payload ของ `expiry.approaching` เป็น snapshot ครบทุกฟิลด์ต่อล็อตอยู่แล้ว (ชื่อสินค้า/คลัง/ต้นทุน)
  ไม่มีอะไรที่ `lot.created` ต้องเติม เป็นการตัดขอบเขตที่ตั้งใจ บันทึกไว้ตรงๆ ใน docblock ของ entity
- ทั้งสอง query API เป็น read-only ล้วน (`BaseServiceOperations`/`BaseControllerOperations`, ไม่มี
  create/update/delete) เหมือน `LedgerEntriesController`

**migration** `1788608230132-AddP6ProfitByLotAndExpiryAlertReadModels.ts` (`erp_report`) — `CREATE
TABLE` ล้วน 3 ตาราง (`profit_by_lots`, `expiry_alerts`, `processed_events`) ไม่มี data risk รันแล้ว
บน DB จริง verify `migration:generate:report` = `No changes`

**permission ใหม่ 2 ตัว**: `profit_by_lot:view`, `expiry_alert:view` — sync เข้า `erp_iam` แล้ว
(ยืนยัน 2 added, 0 removed, 219 unchanged) **ก่อน** เขียน grant migration เสมอ (เรียนจากบั๊ก P4#12) —
`1788608297222-GrantP6ReadModelPermissionsToMockPolicies.ts` รันแล้วบน DB จริง

**เทสต์ที่เพิ่ม (+20)**: claim/idempotency ของทั้งสอง consumer, multi-lot payload → multi-row insert
(profit_by_lot), upsert-by-lot_id + "สแกนใหม่ทับค่าเก่าไม่ error" (expiry_alerts), redelivery เป็น no-op
ทั้งคู่

**ตรวจแล้ว**: 1594/1594 test ผ่าน (113→115 suites) · eslint 0/0 · `nx build report-bc` ผ่าน · boot จริง
(`nest start report-bc`) แมป route ครบทั้ง `GET /profit-by-lots(/:id)`/`GET /expiry-alerts(/:id)` DI
resolve ไม่มี error, dead-letter exchange (`erp.dlx`/`erp.dlq` จากงาน B1 เมื่อเช้า) ยัง setup สำเร็จตอน
บูตเหมือนเดิม · **ยังไม่ได้ E2E ด้วย event จริง** — ต่างจาก AP invoice/settings ที่ยิงทดสอบเองผ่าน POST
เดียวจบได้ `profit.calculated`/`expiry.approaching` ต้องรอการขายจริง (COGS posting) หรือรอบสแกนหมดอายุ
ถัดไปของ inventory-bc เกิดขึ้นเอง — ทิ้งไว้เป็นการตรวจสอบที่ยังติดค้าง เมื่อมีโอกาสธรรมชาติ (ขายจริง/
สแกนรอบถัดไป) ควรเช็ค `GET /report-bc/v1/profit-by-lots`/`expiry-alerts` ว่ามีแถวใหม่ขึ้นจริง

**ที่ยัง blocked จริง ไม่ใช่แค่ยังไม่ทำ**: `sales_summary` (ต้องการ `so.confirmed`/`invoice.issued`)
และ `low_stock` (ต้องการ `stock.low`) — ทั้งสามชื่อนี้ไม่มีอยู่ใน `DomainEvent` enum เลย ต้องมีคน
ตัดสินใจ+emit ฝั่ง producer (sales-bc/inventory-bc) ก่อนถึงจะทำฝั่งรับที่ report-bc ได้ นี่คืองานคนละ
ขนาดกับที่ทำรอบนี้ (ต้องแก้ business logic ฝั่งขาย/สต็อกด้วย ไม่ใช่แค่เพิ่ม consumer)

**เอกสาร**: `srs-p6.html` §06 (as-built) อัปเดตสถานะ 2/6→ชัดเจนว่า 2 ตัวทำแล้ว + rulebox ใหม่อธิบาย
ว่า 3 event ที่เหลือยังไม่มีจริง · `api-workflow-guide.html` E2 ใหม่ (เทียบกับ `GET
/inventory-bc/v1/expiry-alerts` ของจริงที่ยังสดกว่า — คนละ endpoint แม้ permission ชื่อเดียวกัน) +
endpoint index (report-bc 16→21, พบ+แก้ doc drift เดิม `POST .../invoices/mock-pdf` หายจาก index) ·
`HANDOFF-Backlog-Reporting-Print-Tax.md` §3 อัปเดตสถานะเต็ม (ดูรายละเอียดกฎ/เหตุผลออกแบบที่นั่น §3.4)

---

### 2026-09-05 · P6 · low_stock + sales_summary ✅ **4/4 read model ครบแล้ว — implement + migrate + deploy แล้ว, sales_summary E2E ผ่าน**

ผู้ใช้สั่งต่อ P6 ให้ครบหลังจาก `profit_by_lot`/`expiry_alerts` (ด้านล่าง) — วิจัยก่อนแก้โค้ดพบ **บั๊กจริงใน
สิ่งที่ deploy ไปแล้วเมื่อเช้าวันเดียวกัน** และเปลี่ยนขอบเขตงานที่วางแผนไว้ทั้งหมด:

**บั๊ก #1 (แก้แล้ว) — `ExpiryAlertEventsController` bind ผิด transport มาตั้งแต่เช้า**:
`expiry.approaching`/`stock.low` **ไม่ได้ผ่าน outbox/relay** เหมือน `profit.calculated` — inventory-bc
ยิงตรงด้วย `MicroserviceClientService.emitWithContext(client, { cmd: '...' }, payload)` ซึ่ง pattern เป็น
**object** ไม่ใช่ string เปล่า และ envelope บนสายเป็น `IMicroservicePayload<T>` (`{ payload, _context }`)
ไม่ใช่ `IDomainEventEnvelope` — **ไม่มี UUID event_id ให้ claim เลย** `ExpiryAlertEventsController` ที่ผมเขียน
เมื่อเช้า bind ด้วย `@EventPattern(DomainEvent.ExpiryApproaching)` (string เปล่า) ซึ่ง**ไม่มีวันแมตช์กับ
object pattern จริง** — ยืนยันจากซอร์ส NestJS เอง (`transformPatternToRoute()` normalize คนละ route key
ระหว่าง object กับ string) เหตุการณ์จริงทุกตัวหายเข้า `erp.dlq` เงียบ ๆ ตั้งแต่ deploy เมื่อเช้า (ไม่ crash
เพราะ DLX ที่เพิ่งทำไปพอดี — บั๊กหนึ่งซ่อนอีกบั๊กหนึ่งไว้ได้พอดิบพอดี) **แก้แล้ว**: เปลี่ยนเป็น
`@EventPattern({ cmd: AppMicroservice.Report.cmd.InventoryEventResources.ExpiryApproaching })` +
`@Payload() message: IMicroservicePayload<T>` + เอา `processed_events` claim ออก (ไม่มี event_id ให้ claim
— ใช้ upsert-by-`lot_id` เป็นตัวกัน redelivery แทน ซึ่งเดิมก็เป็นตัวกันหลักอยู่แล้ว)

**บั๊ก #2 (พบระหว่างทาง, แก้แล้ว) — `processed_events.event_id` unique เดี่ยว ๆ กันสองคนละ consumer ไม่ได้**:
`sales_summary` ต้อง consume `profit.calculated` ซ้ำ (ตัวที่สองอิสระจาก `profit_by_lot`) — ถ้า claim ด้วย
`event_id` เดี่ยว ๆ ตัวที่สองจะแพ้ claim ของตัวแรกเสมอแล้ว**ไม่ทำงานเลยแบบเงียบ ๆ** แก้โดยเพิ่มคอลัมน์
`consumer_name` และเปลี่ยน unique key เป็น `(event_id, consumer_name)` ใน `ProcessedEventEntity`
(shared abstract class) — กระทบทุก BC ที่มีตาราง `processed_events` จริง คือ report-bc (0 แถว ตอนนั้น) และ
finance-bc's `CogsService` (2 แถวจริง ต้อง backfill `consumer_name = 'cogs'` ก่อนตั้ง `NOT NULL`)

**ขอบเขตที่ตัดสินใจกับผู้ใช้ — `sales_summary` ใช้ `invoice.issued` เท่านั้น ไม่ใช้ `so.confirmed`**:
§03 เดิมของ srs-p6.html ระบุทั้งสองตัว — `so.confirmed` ต้องสร้าง outbox module แรกของ sales-bc ทั้งหมด
เพื่อรับรู้รายได้ตอน order commitment ซึ่งไม่ตรงกับที่อื่นในระบบ (`credit_limit`/aging ยึดเอกสารที่ออก
จริงเสมอ) — ผู้ใช้เลือก `invoice.issued` เป็นตัวขับเดียว (แนะนำ) `low_stock` กลับพบว่า `stock.low` **มีอยู่
แล้วในโปรดักชัน** จากสแกนกลางคืนของ `ReorderAlertModule` (`ReorderAlertsService.scanAndEmit()`) — ไม่ต้อง
เพิ่มฝั่ง producer เลย ต่างจากที่บันทึกไว้เมื่อเช้าว่า "ทั้งสามชื่อนี้ไม่มีอยู่จริง" (คลาดเคลื่อน — `stock.low`
มีอยู่จริง แค่ไม่ใช่ `DomainEvent` enum member แต่เป็น `AppMicroservice.Report.cmd.InventoryEventResources.StockLow`
คนละ mechanism)

**สถาปัตยกรรมที่สร้างใหม่**:
- `low_stocks` — mirror `expiry_alerts` เป๊ะ (upsert ต่อ `product_id`, ไม่มี `processed_events` claim,
  เหตุผลเดียวกัน) — ไม่ต้องแตะฝั่ง producer เลยเพราะ `stock.low` มีอยู่แล้ว
- `sales_summaries` — **daily rollup ไม่ใช่ per-event snapshot** แบบตารางอื่น: `period` (timestamptz,
  เที่ยงคืน Bangkok ผ่าน `businessDayStart(toBusinessDate(...))` — ไม่ใช่ `date` column ตามกฎ CLAUDE.md)
  เขียนด้วย `INSERT ... ON CONFLICT (period) DO UPDATE SET x = sales_summaries.x + EXCLUDED.x`
  (เพิ่มค่าทับ ไม่ใช่ upsert เขียนทับ) สองอีเวนต์คนละคอลัมน์: `invoice.issued` → `total_sales`/
  `order_count`, `profit.calculated` → `gross_profit` (คนละ handler ใน `SalesSummaryEventsController`
  เดียวกัน ทั้งคู่ผ่าน outbox/relay จริงเหมือน `profit_by_lot` — claim ปกติด้วย `consumer_name = 'sales_summary'`)
- `ReceiptsService.issue()` (finance-bc) เพิ่ม `this.outboxService.stage(manager, [...])` ในทรานแซกชัน
  เดียวกับขึ้นเลข/เปลี่ยนสถานะ (ที่เดิม log ไว้ว่า "receipt.issued (no subscriber yet)" — แทนที่แล้ว) —
  ยิงทุก `document_type` ไม่กรองเฉพาะใบกำกับภาษี เพราะใบเสร็จเงินสดก็เป็นรายได้ที่รับรู้จริง

**migration**: `1788622105389-AddLowStockReadModel.ts`, `1788622410420-AddConsumerNameToProcessedEvents.ts`
(erp_report, 0 แถว ก่อนแก้), `1788622456246-AddConsumerNameToProcessedEvents.ts` (erp_finance, **มี
backfill** เพราะมี 2 แถวจริงอยู่แล้ว — เพิ่มคอลัมน์แบบ nullable ก่อน, `UPDATE ... SET consumer_name =
'cogs'`, แล้วค่อย `ALTER COLUMN ... SET NOT NULL`), `1788622882556-AddSalesSummaryReadModel.ts` — รันแล้ว
บน DB จริงทั้งหมด verify `migration:generate` = `No changes` ทุก BC

**permission ใหม่ 2 ตัว**: `low_stock:view`, `sales_summary:view` — sync เข้า `erp_iam` แล้ว (ยืนยัน 2
added, 0 removed, 221 unchanged) ก่อนเขียน grant migration เสมอ —
`1788622929728-GrantP6LowStockAndSalesSummaryPermissionsToMockPolicies.ts` รันแล้วบน DB จริง

**ตรวจแล้ว**: 1606/1606 test ผ่าน (117 suites) · eslint 0/0 · `nx build report-bc`/`finance-bc` ผ่าน ·
migration ครบทุก BC ที่แตะ (report/finance/iam) = `No changes` after

**commit `a5563e5` (erp-api) + `8f8e962` (plan-erp) + push แล้ว → deploy pipeline รันอัตโนมัติสำเร็จ**
(GitHub Actions run `33976232115`, 6m13s) — **`sales_summary` ยิง E2E ด้วยเอกสารจริงบน production แล้ว**:
สร้าง+issue ใบเสร็จทดสอบ 2 ใบ (ลูกค้า `CUST-TEST-01`) — `RCPT-2026-00002` (฿100) แล้ว `RCPT-2026-00003`
(฿250) — `GET /report-bc/v1/sales-summaries` ตอบกลับแถวเดียวถูกต้อง `total_sales: 100→350`,
`order_count: 1→2`, `period` ตรง Bangkok midnight ของวันที่ออกจริง (`2026-09-04T17:00:00.000Z` =
เที่ยงคืน 2026-09-05 เวลาไทย) — ยืนยันว่า **การเพิ่มค่าทับ (ไม่ใช่เขียนทับ) ทำงานถูกต้องจริงบน Postgres จริง**
(ก่อนหน้านี้ตรวจแค่ unit test เท่านั้น) และ `processed_events` composite key ใหม่ไม่ชนกับของ
`profit_by_lot` เลย

**`low_stock`/`expiry_alerts` ยังไม่ได้ยิง E2E จริง** — ทั้งสองรันเฉพาะตอน `@Cron` กลางคืน
(expiry `0 1 * * *`, reorder `0 2 * * *` เวลาไทย) ไม่มี endpoint ให้กดรันเองได้ ตรวจได้แค่ route/permission
ทำงานถูกต้อง (`GET .../low-stocks`, `GET .../expiry-alerts` ตอบ `200` ข้อมูลว่างเปล่า ถูกต้องเพราะยังไม่ถึง
รอบสแกนหลัง deploy) — ต้องรอ cron รอบถัดไปคืนนี้ถึงจะยืนยันบั๊ก transport ที่แก้ไปว่าใช้ได้จริงกับ event จริง

**เอกสาร**: `srs-p6.html` §06 อัปเดตเป็น 4/4 + rulebox ใหม่อธิบายบั๊กทั้งสอง + การตัดขอบเขต so.confirmed ·
`api-workflow-guide.html` E2 เพิ่ม endpoint 2 ตัว + rulebox อธิบายบั๊ก transport · ไฟล์นี้ (ย่อหน้านี้) +
`HANDOFF-Backlog-Reporting-Print-Tax.md` §3 อัปเดตสถานะเต็ม

**ที่ยังไม่ทำ**: `document_types` ผูกกับการออกเลขจริงของเอกสาร P4/P5 ยังเป็นงานค้าง ·
`inventory_summary`/`customer_by_province` ในไดอะแกรม §04 ยังเป็น doc drift (ไม่มีอยู่ใน mapping §03)
ไม่ใช่งานที่ต้องทำตาม · **ยังไม่ได้เช็คผล low_stock/expiry_alerts หลัง cron คืนนี้ — งานค้างต่อ**

---

### 2026-09-05 · Legal/Accounting Audit — A1 + B1 + C ✅ **เสร็จหมด + deploy + E2E บน production ผ่าน**

ผู้ใช้ให้รีวิว `HANDOFF-Feature.md` + `HANDOFF-Backlog-Reporting-Print-Tax.md` หาช่องโหว่ที่ไม่ถูกต้องตาม
กฎหมายไทย/ไม่สอดคล้องกับการทำงานจริง (P1–P5) + จุดที่ควรมี audit log พิเศษ — เจอ 6 ประเด็น (2 legal เสี่ยงสูง,
2 business practice, จุด audit log ที่ขาด) ผู้ใช้เลือกทำ 3 จุดจากที่เสนอ: **A1** (แยกใบกำกับเต็มรูป/อย่างย่อ),
**B1** (RabbitMQ dead-letter exchange), **C** (audit log กลางสำหรับ settings) — ที่เหลือ (หนังสือรับรองหัก
ณ ที่จ่าย/ทวิ 50, ภ.ง.ด. filing, 6-เดือนอายุเครดิตภาษีซื้อ) ยังเป็น backlog เหมือนเดิม

#### A1 · แยกใบกำกับภาษีเต็มรูป/อย่างย่อ — ปิดช่องโหว่เครดิตภาษีซื้อเกินสิทธิ์

**ปัญหาที่พบ**: `APInvoicesService.sumVatBucketsForPeriod()` (ภ.พ.30 ฝั่งซื้อ) นับทุก AP Invoice ที่
`SUBMITTED` เท่ากันหมด ไม่แยกว่าใบที่ผู้ขายออกให้เป็นใบกำกับภาษีเต็มรูปหรืออย่างย่อ — ตาม ป.รัษฎากร §82/5
เครดิตภาษีซื้อต้องมาจาก**ใบกำกับภาษีเต็มรูปเท่านั้น** ใบอย่างย่อ (§86/6 — สิทธิ์ของผู้ขายค้าปลีก) ใช้เครดิต
ไม่ได้เลยแม้ผู้ขายจะจด VAT ก็ตาม (`is_supplier_vat_registered` เป็นคนละคำถาม) — ถ้าเอาเลขจาก endpoint นี้
ไปยื่นจริงตอนนั้น มีความเสี่ยงเครดิตภาษีซื้อเกินสิทธิ์ตามกฎหมาย

**แก้จริง**: enum ใหม่ `VendorTaxInvoiceType` (`full_tax_invoice` default / `abbreviated_tax_invoice`) +
คอลัมน์ `ap_invoices.vendor_tax_invoice_type` — AP Clerk ระบุจากใบกระดาษตอน create/update (DRAFT เท่านั้น)
· ใบลดหนี้ (`CREDIT_NOTE`) **สืบทอดจากใบที่อ้าง** เหมือน `vat_rate`/FX snapshot ไม่ resolve ใหม่ ·
`sumVatBucketsForPeriod()` กรอง `WHERE vendor_tax_invoice_type = 'full_tax_invoice'` — ตัดออก**ทั้งแถว**
(ไม่ใช่แค่ `vat_amount`) เพราะเอกสารทั้งใบไม่ใช่หลักฐานที่ใช้รายงานภาษีซื้อได้เลย

**เทสต์ที่เพิ่ม (+6)**: default เป็น `full_tax_invoice`, AP Clerk ระบุ `abbreviated_tax_invoice` เองได้,
credit note inherit จากบิลแม้บิลเป็น abbreviated, update() แก้ได้เฉพาะ non-credit-note, query filter
ที่ `sumVatBucketsForPeriod()` ต่อ `vendor_tax_invoice_type`

**migration** `1788576929502-AddVendorTaxInvoiceTypeAndSettingAuditLogs.ts` (`erp_finance`, รวมกับ C) —
`ADD COLUMN ... NOT NULL DEFAULT 'full_tax_invoice'` ปลอดภัยเพราะมี default (ค่านี้ = พฤติกรรมเดิมที่นับ
ทุกใบเป็นเครดิตได้ ไม่เปลี่ยน retroactively) — **รันแล้วบน DB จริง** verify `migration:generate:finance` =
`No changes`

**E2E บน production จริง**: สร้าง AP invoice จริง 2 ใบจาก GRN จริง (`APINV-2026-00001` full_tax_invoice,
`APINV-2026-00002` abbreviated_tax_invoice) → submit ผ่าน GL posting ทั้งคู่ (Dr 1150/Cr 2110 balance
ถูกต้อง) → `GET /vat-returns?year=2026&month=9` **`purchases_exempt_vat_price` คงที่ 450 หลัง submit ใบ
full เพียงใบเดียว และ**ไม่ขยับเป็น 900**หลัง submit ใบ abbreviated เพิ่ม** — พิสูจน์ว่ากรองถูกต้องจริงด้วย
ข้อมูลจริงบน production ไม่ใช่แค่ unit test (เอกสารทดสอบทั้งสองใบผู้ใช้ยืนยันให้เก็บไว้ได้ ไม่ต้องลบ — dev DB)

**เอกสาร**: `api-workflow-guide.html` A5 (ตัวอย่าง body + rulebox §82/5 vs §86/6) + C8 (ลบ "ยังไม่รองรับ"
ที่ล้าสมัย + rulebox ยืนยันผลทดสอบจริง) · `srs-p5.html` rulebox ใหม่ `RULE · VENDOR TAX INVOICE TYPE`

#### B1 · RabbitMQ Dead-Letter Exchange — ปิด (บางส่วน) ช่องโหว่ event หายเงียบ

**ปัญหาเดิม** (จาก `HANDOFF-Backlog-Reporting-Print-Tax.md` §2): RMQ server ทุก BC ตั้ง `noAck:false` +
`prefetchCount:1` — event ที่ route ไปหา BC ที่ไม่มี `@EventPattern` ตรงกันเลย (report-bc/sales-bc/
supplier-bc ทั้งสามยังไม่มี consumer เลยสักตัว) จะโดน `nack(msg,false,false)` แล้ว**หายถาวรอย่างเงียบๆ**
ไม่มี error ไม่มี log

**แก้จริง**: `ensureDeadLetterInfrastructure()` ใหม่ใน `microservice-transport.util.ts` — ประกาศ exchange
`erp.dlx` (fanout, durable) + queue `erp.dlq` (durable) + binding ทุกครั้งที่ BC บูต (idempotent, best-effort
ไม่บล็อกบูตถ้า broker ต่อไม่ติด) เรียกจาก `bootstrapApplication()` ก่อน `buildServerOptions()` ·
**ไม่แก้ที่ `queueOptions.arguments` ของคิวเดิมโดยตรง** — RabbitMQ ปฏิเสธการ redeclare คิวที่มีอยู่แล้วด้วย
arguments ต่างกัน (`PRECONDITION_FAILED`) ซึ่งจะทำทุก client ข้าม BC ต่อไม่ติดทันทีที่ deploy — ใช้ **broker
policy** แทน (ไม่ต้อง redeclare คิวเลย):

```bash
rabbitmqctl set_policy dlx-erp '^erp_.*_queue$' \
  '{"dead-letter-exchange":"erp.dlx"}' --apply-to queues
```

**ยืนยันจริงบน production**: ผ่าน RabbitMQ Management API (`172.16.0.220:15672`, vhost `/` คือ production
จริง ต่างจาก `/local-pp` ที่เป็น dev เครื่องนี้) — `erp.dlx`/`erp.dlq` ถูกสร้างจริงหลัง deploy · policy
`dlx-erp` apply แล้ว ทั้ง 8 คิว (`erp_auth_queue` ... `erp_supplier_queue`) โชว์ `policy: "dlx-erp"` โดย
`arguments` ยังเป็น `{}` เหมือนเดิม (ไม่กระทบ consumer ที่ต่ออยู่แม้แต่วินาทีเดียว)

**ยังไม่แก้ต้นเหตุ** — report-bc/sales-bc/supplier-bc ยังไม่มี `@EventPattern` เลย (คือ P6 CQRS Read Model
ที่ยังไม่ได้ทำ) event ที่ route มาตอนนี้จะไปนอนรอที่ `erp.dlq` แทนที่จะหายถาวร แต่ยังต้องมีคนทำ P6 จริงถึงจะ
ใช้ข้อมูลนั้นได้ — ดู `srs-p6.html` (แก้ note ให้ตรงกับโค้ดจริงแล้ว) และ backlog handoff §2/§3

**เอกสาร**: หน้าใหม่ `rabbitmq-reliability-guide.html` (7 หัวข้อเต็ม — ack contract, head-of-line block
vs silent message loss, ทำไมต้องใช้ broker policy, วิธี monitor/กู้คืนจาก DLQ, checklist ก่อนเพิ่ม consumer
ใหม่) ลงทะเบียนใน `index.html`/`components.js` แล้ว · ลิงก์จาก `backend-convention.html`/`srs-p6.html`

#### C · Audit Log กลางสำหรับ Settings — ปิดช่องโหว่ "แก้ค่าควบคุมแล้วไม่มีร่องรอย"

**ปัญหาที่พบ**: `finance_settings`/`sales_settings`/`supplier_settings` เป็น**แถวเดี่ยวที่ถูกเขียนทับ**
ทุกครั้งที่ `PATCH`/`PUT` — มีแค่ `updated_at`/`updated_by` จาก `BaseEntity` บอก "ใครแก้ล่าสุด" **ไม่มี
ประวัติว่าเคยเป็นค่าอะไรมาก่อน** — ถ้ามีคนดัน `price_tolerance_percent` ขึ้นชั่วคราวเพื่อดันใบราคาผิดปกติผ่าน
แล้วเซ็ตกลับ ไม่มีร่องรอยเหลือเลย (ต่างจาก `role_policy_audit_logs`/`user_role_audit_logs` ของ iam-bc ที่มี
audit log อยู่แล้ว — แต่คุมแค่สิทธิ์ ไม่คุม settings ทางการเงิน/ราคา)

**แก้จริง**: util ใหม่ `diffAuditableFields()` ใน `@lib/common` (ใช้ร่วม 3 BC) + ตารางใหม่ 3 ตัว
(`finance_setting_audit_logs` คุมทั้ง `finance_settings` และ `tax_configs` ด้วย `entity_name` แยก,
`sales_setting_audit_logs`, `supplier_setting_audit_logs`) — 1 แถวต่อ 1 ฟิลด์ที่เปลี่ยนจริง (ไม่เปลี่ยน =
ไม่เขียนแถว) ไม่ผูก FK กลับตารางต้นทาง (เหตุผลเดียวกับ `role_policy_audit_logs`) · `finance-setting-audit-log`
เป็นโมดูลแยกต่างหาก (ไม่ใช่ของ `finance-setting` หรือ `tax-config` เอง) เพราะทั้งสองโมดูลต้องเขียนเข้ามันและ
ห้าม import กันเอง (root CLAUDE.md § "Cross-module data access") — ทั้งสองโมดูล import โมดูลนี้แบบทางเดียว
แทน · endpoint `GET /*-setting-audit-logs` read-only ล้วน (เหมือน `LedgerEntriesController`)

**ฟิลด์ที่คุม**: `price_tolerance_percent`/`party_currency_enforcement`/`ledger_frozen_upto` (settings) +
`rate`/`effective_from`/`effective_upto`/`is_active` (`tax_configs`) — เฉพาะ business control ไม่ใช่
`code`/`name_th`/`name_en` ที่เป็น cosmetic

**permission ใหม่ 3 ตัว**: `finance_setting_audit_log:view`, `sales_setting_audit_log:view`,
`supplier_setting_audit_log:view` — **เรียนจากบั๊ก P4#12**: รัน `npm run permissions:sync` (ยืนยัน 3 added,
0 removed, 216 unchanged) **ก่อน** เขียน grant migration เสมอ — migration
`1788577073884-GrantSettingAuditLogPermissionsToMockPolicies.ts` (`erp_iam`) รันแล้วบน DB จริง

**migration**: `1788576929502-AddVendorTaxInvoiceTypeAndSettingAuditLogs.ts` (`erp_finance`, รวมกับ A1) ·
`1788576954611-AddSalesSettingAuditLogs.ts` (`erp_sales`) ·
`1788576975252-AddSupplierSettingAuditLogs.ts` (`erp_supplier`) — ทั้งหมด `CREATE TABLE` ล้วน ไม่มี data
risk เลย รันแล้วบน DB จริงทั้ง 3 BC verify `migration:generate` = `No changes` ทุกตัว

**เทสต์ที่เพิ่ม (+7)**: `applyPeriodLock`/`updateSettings` บันทึก diff ถูกต้อง + ไม่เขียนแถวเมื่อไม่เปลี่ยน
(finance) · เช่นกันสำหรับ `TaxConfigsService.update()`

**E2E บน production จริง**: `GET /finance-setting-audit-logs`/`sales-setting-audit-logs`/
`supplier-setting-audit-logs` → **200** (ไม่ 403 — permission grant ทำงานตั้งแต่ login ครั้งแรก ไม่ต้องรอ
login ใหม่เหมือน P4#12) · `PATCH /finance-settings {price_tolerance_percent: 25}` (จาก 20) → `GET
finance-setting-audit-logs` เห็นแถวใหม่ `{field_name: "price_tolerance_percent", old_value: "20",
new_value: "25", created_by: <user จริง>}` ทันที → revert กลับ 20 แล้ว (มีแถว audit ของการ revert ด้วย)

**เอกสาร**: `api-workflow-guide.html` C9 ใหม่ (endpoint + ตัวอย่าง response จริงจาก production) + แถวใน
Master Data table + endpoint index (finance-bc 56→57, sales-bc 46→47, supplier-bc 26→27 endpoints) ·
`srs-p5.html` rulebox ใหม่ `RULE · SETTING AUDIT LOG` (อ้างอิง COSO Internal Control Framework)

**ตรวจแล้วรวมทั้ง 3 จุด**: 1585/1585 test ผ่าน (113 suites) · eslint 0/0 ทั้ง repo · build ผ่านทั้ง
finance-bc/sales-bc/supplier-bc/report-bc/iam · deploy production สำเร็จ (run `33940617869`, 8 apps
reload, 4 BC migration รายงาน `No migrations are pending` เพราะรันไว้ก่อน deploy แล้ว) · commit + push
ทั้งสอง repo แล้ว (`erp-api` `197f53e`+`99dd443`, `plan-erp` `3ed572d`)

**ที่ยังเป็น backlog** (ไม่ได้เลือกทำรอบนี้ — อยู่ใน backlog handoff เดิม): หนังสือรับรองหัก ณ ที่จ่าย/ทวิ 50
(ต้องเพิ่ม `ap_invoices.supplier_tax_id` + `tax_configs.income_type` ก่อน), การยื่น ภ.ง.ด. ต่อกรมสรรพากร
(ไม่เคยถูกพูดถึงในเอกสารเดิมเลย — คนละเรื่องกับหนังสือรับรอง), 6-เดือนอายุเครดิตภาษีซื้อ (§82/3), ยอดยกไป/
สถานะ "ยื่นแล้ว" ต่อเดือนของ ภ.พ.30

### `meta.warnings` ใน JSON:API envelope ✅ **เสร็จสมบูรณ์ 2026-09-02 — commit `986b8b1` + push + deploy สำเร็จ**

ลูกค้าเลือกทำอันนี้ก่อนจากรายการ "ที่แนะนำถ้าจะทำต่อเลย" รอบก่อน (§0) — ตอนนี้ mode `warn` ของ
`party_currency_enforcement` ส่งข้อความ mismatch กลับใน response ด้วยแล้ว ไม่ใช่แค่ server log

**กลไก — AsyncLocalStorage, ไม่ใช่ DI**: `TransformInterceptor`/`LocalizationInterceptor` เป็น
`new`'d ตรงๆ ใน `bootstrap.util.ts` (`app.useGlobalInterceptors(...)`) ไม่ผ่าน `APP_INTERCEPTOR`
เลย **เป็น `Scope.REQUEST`/`@Inject(REQUEST)` ไม่ได้** และ service ที่ตรวจ party-currency
(`assertPartyCurrency` ใน 5 service) อยู่ลึกหลายชั้นจาก controller โดยไม่มี `@Req()` เลยสักตัว —
ทางเดียวที่ให้ service ส่งค่าขึ้นไปถึง interceptor ได้คือ ambient state ตาม async causality chain
ของ Node เอง (แนวเดียวกับที่ `nestjs-cls`/`cls-hooked` ใช้)

**โครงสร้าง `meta.warnings` — object ทรงเดียวกับ `errors`, ไม่ใช่ string เปล่า** (แก้หลัง code
review รอบสอง): ตอนแรก implement เป็น `string[]` แล้วผู้ใช้ทักว่าไม่สอดคล้องกับ `errors:
IErrorObject[]` ที่มีโครงสร้าง `{code, title, detail, ...}` อยู่แล้วในทุก envelope — ทำให้ client ต้อง
string-match ข้อความแทนที่จะเช็ค `code`) จึงเปลี่ยนเป็น `IWarningObject[]` (`{ code, detail }` —
mirror แค่ 2 field ที่ `IErrorObject` ใช้จริง ไม่ใส่ `source`/`field`/`meta` ที่ยังไม่มี use case) ·
พิจารณาแล้วว่า**ไม่ใช้ `status.code` แทน** (แบบ `200002` ที่มีอยู่แล้วสำหรับ large-dataset) เพราะ
`status.code` มีได้ค่าเดียวต่อ response และ message เป็น static template ต่อ code ขณะที่ warning
ของ party-currency เป็น dynamic text ผูกกับข้อมูลจริง (ชื่อลูกค้า/สกุลเงิน) และในอนาคตอาจมีมากกว่า 1
แหล่งพร้อมกัน — `meta` (extension point ตาม JSON:API spec) + array เหมาะกว่า

**ไฟล์:**
- ใหม่: `interfaces/response/warning-object.interface.ts` (`IWarningObject`) +
  `interfaces/response/paginated-data.interface.ts` (`IPaginatedData` — ย้ายมาจาก interface
  `PaginatedData` ที่เคย inline อยู่ใน `transform-interceptor.util.ts` เอง ตาม convention "local
  interface ต้องแยกไฟล์" ใน root `CLAUDE.md`)
- `libs/common/src/utils/http-success/request-warnings.util.ts` — เก็บ**ทั้ง lifecycle**ของ
  warnings ไว้ที่เดียว: `withRequestWarningsContext`/`addRequestWarning`/`consumeRequestWarnings`
  (AsyncLocalStorage) + `requestWarningsMiddleware` (connect-style, เข้า context ก่อน routing) +
  `attachWarnings<T>(envelope: IJsonApiResponse<T>)` (ย้ายมาจาก `TransformInterceptor` เอง —
  อยู่ไฟล์เดียวกับ `consumeRequestWarnings` ที่มันเรียกเข้าท่ากว่า)
- `bootstrap.util.ts` — `app.use(requestWarningsMiddleware)` เป็นบรรทัดแรกใน
  `registerGlobalMiddleware()` (ต้องมาก่อน guard/interceptor/controller ทั้งหมด)
- `TransformInterceptor` — เรียก `attachWarnings(...)` (import จาก request-warnings.util) ทุก
  branch (single/created/collection/paginated) · ไม่มีอะไรเลย = ไม่มี key `warnings` (ไม่ใช่ array
  ว่าง) ตอบเหมือนเดิม 100% กับ response ที่ไม่เคยเตือน
- `IMeta.warnings?: IWarningObject[]`
- 5 service (`quotations`, `sales-orders.convertFromQuotation`, `receipts`, `ap-invoices`,
  `purchase-orders`) — `assertPartyCurrency` เรียก
  `addRequestWarning({ code: 'PARTY_CURRENCY_MISMATCH', detail: warning })` ควบคู่กับ
  `this.logger.warn(...)` เดิม (ของเดิมไม่ถูกถอด — log ฝั่ง server ยังมีไว้ audit เหมือนเดิม)
- เอกสาร: `api-workflow-guide.html` รูลบอกซ์ "สกุลเงินเอกสารต้องตรง billing_currency…" แก้ตรง
  `warn` ว่าตอนนี้มากับ `meta.warnings` ด้วย (object `{code, detail}` ไม่ใช่ string) — render-check
  ผ่าน (mermaid 0 error)

**⚠️ กับดักที่เจอระหว่างทำ (จำไว้ถ้าจะแก้ `TransformInterceptor`/`request-warnings.util` อีก)**:
1. ผูก `attachWarnings` เข้ากับ interface ที่มี index signature (`[key: string]: unknown`) แล้วรับ
   `IJsonApiResponse<T>` เป็น argument **ผ่าน jest แต่ tsc/webpack build จริงพัง** —
   `TS2345: Index signature for type 'string' is missing in type 'IJsonApiResponse<...>'`
   เพราะ jest (ts-jest) ไม่ type-check ข้าม module boundary เข้มเท่า `tsc`/webpack —
   **เจอตอนบูตจริงเท่านั้น** ไม่ใช่ตอน `npx jest` (ทุกเทสต์ผ่านตอนนั้นทั้งที่ build จริงพัง) ·
   แก้โดย type `attachWarnings<T>(envelope: IJsonApiResponse<T>): IJsonApiResponse<T>` ตรงๆ
   (ไม่ต้องมี custom interface คั่นเลย เพราะ `IJsonApiResponse.meta` เป็น required field อยู่แล้ว) ·
   **ย้ำอีกที** ว่าทำไม `CLAUDE.md`/`HANDOFF` เดิมถึงสั่งให้ boot จริง (`nest start`) ก่อนเชื่อว่าเสร็จ
   ทุกครั้งที่แตะ global interceptor/filter — รอบนี้คือตัวอย่างจริงที่ jest เขียวหมดแต่ของพัง
2. เทสต์ที่ `expect(consumeRequestWarnings()).toEqual([{ code, detail: expect.stringContaining(...) }])`
   โดน eslint `@typescript-eslint/no-unsafe-assignment` เพราะ `expect.stringContaining()` type เป็น
   `any` — ห่อด้วย `expect.objectContaining({...})` **ไม่พอ** ต้อง cast ตัว matcher เองเป็น
   `as unknown` ด้วย (ตาม pattern ที่มีอยู่แล้วในไฟล์เดียวกัน: `expect.any(Date) as unknown`)

**E2E บน environment จริง (ยิงผ่าน `localhost` boot จริง ไม่ใช่ mock — 2026-09-02):** boot
`auth`/`iam`/`inventory-bc`/`sales-bc` ทั้ง 4 ตัวจริงในเครื่อง (เช็คก่อนว่า `RABBITMQ_VHOST=/local-pp`
เป็น vhost แยกของเครื่อง dev **ไม่ปนกับ RMQ consumer ของ production** แม้ Postgres จะแชร์กันจริงตาม
§4 #10 ก็ตาม) → login จริงด้วย `superadmin` → สร้าง USD price list + item price ชั่วคราวใน
inventory-bc (ไม่มี price list ต่างประเทศอยู่เลยในข้อมูลจริงตอนนี้) → ตั้ง `sales_settings.
party_currency_enforcement=warn` → สร้าง quotation จริงให้ `CUST-TEST-03` (billing_currency=THB ที่
รอบก่อนเหลือไว้ให้ใช้ซ้ำได้) → **response กลับมามี `meta.warnings: [{code:
"PARTY_CURRENCY_MISMATCH", detail: "Customer 'CUST-TEST-03' is billed in THB, but this document is
in USD..."}]` ตรงตามที่ออกแบบทุกประการ** → cleanup ครบ: ลบ quotation/item-price/price-list ทดสอบ
(verify 404 ทั้งคู่), revert `party_currency_enforcement` กลับ `off`, ไม่แตะ `CUST-TEST-03`, ปิด
เซอร์วิสทั้ง 4 (verify port ว่างหมด), ลบไฟล์ token ใน scratchpad

**ตรวจแล้ว**: 1496/1496 test ผ่าน · eslint 0/0 ทั้ง repo · `nest start sales-bc` build จริงผ่าน
(webpack compiled successfully) ทั้งก่อนและหลัง refactor เป็น `IWarningObject` DI resolve ครบ ไม่มี
error route map เหมือนเดิมทุกเส้น (46 routes) · E2E จริงผ่านตามด้านบน

**Commit + push + deploy**: ผู้ใช้อนุมัติแล้ว 2026-09-02 — `erp-api` commit `986b8b1` (รวมกับบั๊ก
pricing ด้านล่างในคอมมิตเดียว เพราะไฟล์ทับกันจน `git add -p` ไม่คุ้ม), `docs/plan-erp` commit
`e4a4dd6`/`ab891a7` · deploy run `33639969936` สำเร็จ — 8 apps reload (`auth`, `iam`,
`inventory-bc`, `supplier-bc`, `sales-bc`, `finance-bc`, `report-bc`, `storage`), ไม่มี migration
ใหม่ (`no BC migrations changed this deploy`)

### บั๊ก · auto-resolved price ของ price list ต่างประเทศไม่แปลงอัตรา ✅ **แก้แล้ว 2026-09-02**

เจอระหว่าง E2E ของ `meta.warnings` ด้านบน (คนละเรื่องกัน) — ราคาที่ auto-resolve ให้ (บรรทัดที่ไม่ส่ง
`unit_price` มา ให้ pricing rule engine/`item_prices` เสนอราคาเอง) **ไม่ถูกแปลงเป็น book currency
ก่อนบันทึก** เมื่อใช้ price list สกุลต่างประเทศ — ทดสอบจริงกับ USD price list rate=10, currency_rate=35
ได้ `unit_price` (book/THB) = 10 ทั้งที่ควรเป็น 350

**ต้นตอ — currency หายไประหว่างข้าม RPC boundary ไม่ใช่แค่ "ลืมแปลง"**: ตรวจแล้วว่า
`quotations.service.ts` จุด reference-bound check (~บรรทัด 508, สำหรับ `unit_price` ที่ client พิมพ์
เอง) เรียก `toBookCurrency(reference.rate, documentCurrencyRate)` ถูกต้อง แต่จุด auto-resolve
(~บรรทัด 538–570, `pricingRuleProxyService.resolvePrice(...)`) ใช้ผลลัพธ์ตรงๆ **ไม่แปลงเลย** ·
สืบเข้าไปใน inventory-bc's `PricingRulesService.resolvePrice()` พบว่า `IItemPriceLookupResult`
(ที่ reference-check ใช้) มี `currency` มาด้วยอยู่แล้ว แต่ `IResolvePriceResult` (ที่ auto-resolve ใช้)
**ทิ้ง `currency` ทันทีที่ประกอบ response** — สายที่เรียก `findEffectivePrice()` ภายใน `resolvePrice()`
เห็น `base.currency`/`fallback.currency` แต่ไม่เคยส่งต่อออกมาให้ sales-bc รู้เลย ไม่ใช่แค่ "ลืมเรียก
`toBookCurrency`" แต่ฝั่ง caller ไม่มีข้อมูลพอจะรู้ด้วยซ้ำว่าต้องแปลงไหม

**ความซับซ้อนที่ทำให้แก้แบบ "ครอบ `toBookCurrency` ทุกกรณี" ผิด**: ผลจาก `resolvePrice()` มี 2 กรณีที่
ต้องแยก — rule แบบ `RATE` คืนค่าที่ admin ตั้งเป็นราคาเด็ดขาด **ไม่ผูกกับ price list ใดเลย** (เป็น book
currency อยู่แล้วโดยธรรมชาติ แปลงซ้ำจะกลายเป็นบั๊กใหม่) ส่วน `DISCOUNT_PERCENT`/fallback มาจาก
`item_prices` จริง (ผูกกับ price list ก็ต้องแปลง) ทั้งสองกรณีนี้แยกไม่ได้จาก `pricing_rule_id !== null`
เพราะ `DISCOUNT_PERCENT` ก็มี `pricing_rule_id` ไม่เป็น null เหมือนกัน

**แก้จริง — เพิ่ม `currency: Currency | null` ใน contract ข้าม RPC**:
- `IResolvePriceResult` (ทั้ง 2 ที่ที่ประกาศซ้ำกันอยู่ — inventory-bc's
  `pricing-rule/interfaces/resolve-price-result.interface.ts` และ sales-bc's
  `integrations/inventory-bc/interfaces/resolve-price.interface.ts`, ไม่ได้ dedup เป็น
  `@lib/common` เพราะเกินขอบเขตของบั๊กนี้) เพิ่ม `currency: Currency | null` —
  `null` = RATE-type (ไม่ต้องแปลง), ค่าจริง = มาจาก price list นั้น (ต้องแปลง)
- `pricing-rules.service.ts::resolvePrice()` — ใส่ `currency: null` ใน branch RATE,
  `currency: base.currency`/`fallback.currency` ใน อีกสอง branch (inventory-bc **ไม่แปลงเอง** —
  แค่ relay currency ต่อ เหมือนที่ `getEffectivePrice` ทำอยู่แล้ว ให้ผู้บริโภคแปลงเองเมื่อรู้อัตราของ
  เอกสารตัวเอง)
- `quotations.service.ts` — เมื่อ `resolution.currency !== null` เรียก
  `assertReferencePriceCurrencyMatches(...)` (guard เดียวกับจุด reference-check) แล้ว
  `toBookCurrency(resolution.unit_price, documentCurrencyRate)` ก่อนเก็บลง
  `resolvedPriceByProductId` · เมื่อ `null` ใช้ค่าตรงๆ (RATE-type ไม่แปลง)

**เทสต์ที่เพิ่ม/แก้ (+4 ใหม่ · แก้ของเดิม 6 ตัวที่พังเพราะ `IResolvePriceResult` เปลี่ยน shape)**:
`pricing-rules.service.spec.ts` — แก้ 3 เทสต์เดิมให้ expect `currency` ที่ถูกต้อง + เพิ่ม 1 เทสต์ยืนยันว่า
currency ที่ไม่ใช่ THB ก็ relay ผ่านตรงๆ (ไม่ถูกแปลงเองที่ inventory-bc) ·
`quotations.service.spec.ts` — แก้ 3 เทสต์เดิม (เติม `currency: null`) + เพิ่ม 3 เทสต์ใหม่: (1) RATE-type
ไม่ถูกแปลงแม้เอกสารไม่ใช่ THB, (2) auto-resolve จาก USD price list แปลงถูกต้อง (10 USD × 35 = 350 THB
ตรงกับที่เจอจริงตอน E2E), (3) ปฏิเสธเมื่อ currency ที่ resolve ได้ไม่ตรงกับเอกสาร

**ขอบเขตที่ตรวจแล้วว่าไม่กระทบ** (สำรวจ 4 service ที่มี currency เป็นของตัวเอง): บั๊กนี้อยู่ที่
`quotations.service.ts` เท่านั้น — `purchase-orders`/`receipts`/`ap-invoices` ไม่มี auto-resolve
path เลย (`unit_cost`/`unit_price` เป็น required field ใน DTO เสมอ ไม่มี `@IsOptional()`) ·
`sales-orders.convertFromQuotation` ไม่ re-price อะไรเลย copy `unit_price`/`line_total` จาก
quotation มาตรงๆ (จะรับสืบทอดบั๊ก/การแก้ของ quotation มาเองโดยอัตโนมัติ ไม่ต้องแก้ซ้ำ)

**ตรวจแล้ว**: 1500/1500 test ผ่าน (+4 ใหม่) · eslint 0/0 ทั้ง repo · `nest start` ทั้ง `inventory-bc`
และ `sales-bc` build จริงผ่าน (webpack compiled successfully) route map ครบทุกเส้น ไม่มี error

---

### ~~C3 · multi-currency ตอนตัดชำระ~~ ✅ **เสร็จแล้ว 2026-09-01**

ลูกค้าตอบคำถามทั้ง 4 ข้อครบแล้ว (ผ่าน `AskUserQuestion` แบบ D1–D3) และ implement ตามคำตอบเรียบร้อย:

| คำถาม | คำตอบที่ได้ |
|---|---|
| ขายเป็นสกุลต่างประเทศจริงไหม | **มี** (USD/อื่น) → ทำ C3 |
| FX gain/loss ลงบัญชีอะไร | **แยกสองบัญชี `4300` กำไร / `5300` ขาดทุน** ตามธรรมเนียม Thai SME — ตั้งเป็นมาตรฐานของแพลตฟอร์ม |
| ใช้อัตราไหนตอนตัดชำระ | **ผู้ใช้กรอกเองต่อใบจ่าย** (อัตราที่ธนาคารให้จริง) เทียบกับ snapshot บนใบกำกับเพื่อหา FX |
| ซื้อเป็นสกุลต่างประเทศด้วยไหม | **ทั้งซื้อและขาย** → `ap_invoices` ได้ `raw_*` ครบชุดด้วย |

**แกนของสิ่งที่ทำ — สองอัตรา ไม่ใช่อัตราเดียว** (นี่คือส่วนที่ต้องเข้าใจก่อนแก้อะไรต่อ):

- เอกสาร (`receipts`/`ap_invoices`) snapshot อัตราที่ **หนี้ถูกบันทึก**
- `payment_entries` มี `currency_rate` ของตัวเอง = อัตราที่ **เงินเคลื่อนไหวจริง**
- ผลต่างของสองอัตรานี้ **เฉพาะบนส่วนที่ตัดหนี้จริง** = realised FX → `4300`/`5300`

**invariant ย้ายไปฝั่ง `raw_*` ทั้งชุด** — `chk_payment_entries_allocated_within_settleable` (THB)
ถูก **drop** แล้วแทนด้วย `chk_payment_entries_raw_allocated_within_settleable` เพราะฝั่ง THB
*ไม่ถูกต้อง*เมื่อมีสองอัตรา: ใบ USD 100 บันทึกไว้ที่ 35 (AR 3,500) จ่ายครบที่ 36 (เงินสด 3,600)
จะถูกปฏิเสธว่าเกินยอดทั้งที่ปิดหนี้พอดี และในทางกลับกันจะปล่อยยอดขาดจริงผ่าน

**คอลัมน์ THB บน `payment_entries` ไม่ใช่การแปลงตรงๆ จาก `raw_*` — จุดเดียวในแพลตฟอร์มที่เป็นแบบนี้:**

| คอลัมน์ | อัตราที่ใช้ | เหตุผล |
|---|---|---|
| `paid_amount` / `wht_amount` | ของ**ใบจ่ายนี้** | เงินสดเคลื่อนที่อัตรานั้น · WHT certificate ออกตามอัตราวันจ่าย |
| `allocated_amount` | ของ**แต่ละใบที่ถูกตัด** | ต้องลด AR/AP ด้วยมูลค่าที่บันทึกไว้จริง ไม่งั้นใบที่จ่ายครบจะเหลือเศษค้างใน AR ที่ไม่มีใบจ่ายไหนล้างได้ |
| `unallocated_amount` | ของ**ใบจ่ายนี้** | ยังไม่ปิดหนี้ใบใด จึงยังไม่เกิด FX |

ดังนั้น `allocated + unallocated ≠ paid + wht` เมื่ออัตราต่างกัน — **ช่องว่างนั้นคือ FX พอดี** และ
`PaymentGlPostingService` คิดเป็น **residual** (`fx = (paid+wht) − allocated − unallocated`)
ไม่ใช่คำนวณซ้ำจากอัตรา เพื่อให้ voucher balance ถึงระดับสตางค์โดยโครงสร้าง ไม่ขึ้นกับการปัดเศษ
· เมื่อ `currency=THB` ทุกอัตราเป็น 1 → residual = 0 → ไม่มีบรรทัด FX → journal เหมือนเดิมทุกตัวอักษร

**ไฟล์ที่แตะ (20 ไฟล์):**

- **ใหม่ใน `@lib/common`** — `utils/currency.util.ts` (`BOOK_CURRENCY`, `resolveCurrencyContext`,
  `toRawCurrency`, `toBookCurrency`, `resolveRealisedFxDifference`) + `interfaces/currency-context.interface.ts`
  · **ย้ายมาจาก `receipts.service.ts`** (เดิมเป็น private method ที่นั่น) แล้ว `receipts.service` /
  `ap-invoices.service` / `payment-entries.service` ใช้ตัวเดียวกัน — ลบ `receipt-currency-context.interface.ts` ทิ้ง
- `GlAccount` +`ForeignExchangeGain='4300'` +`ForeignExchangeLoss='5300'`
- `payment_entries` +`currency`/`currency_rate`/`currency_date`/`raw_paid_amount`/`raw_wht_amount`/
  **`raw_allocated_amount`/`raw_unallocated_amount`** (สองตัวหลังเกินจาก scope เดิมใน HANDOFF แต่**จำเป็น** —
  ไม่มีก็ไม่มีที่เก็บ invariant ฝั่ง raw ให้ CHECK ตรวจได้)
- `payment_allocations` +`raw_allocated_amount` (ไม่ใช่แค่ audit — invariant กับการเฉลี่ย WHT คิดจากตัวนี้)
- `ap_invoices` +`currency`/`currency_rate`/`currency_date` + `raw_*` ครบ 6 ตัว (mirror `receipts`) ·
  credit note **inherit FX snapshot** จากใบที่อ้างอิง ด้วยเหตุผลเดียวกับที่ inherit `vat_rate`
- `PaymentEntriesService` — refactor จริง: แยก `assertAllocationTargetsWellFormed()` ออกมา, เพิ่ม
  `resolveAllocationRates()` (โหลด FX ของเอกสารปลายทาง + **ปฏิเสธการตัดข้ามสกุล**), `resolveWithholdingSplit()`
  เฉลี่ยในสกุลที่ทำรายการแล้วแปลงกลับที่อัตราของแต่ละใบ, `sumRawAllocations()`
- `PaymentGlPostingService` +`fxLine()` · `APInvoiceGlPostingService` **ไม่ต้องแก้** (อ่านแต่คอลัมน์ THB —
  FX เกิดตอน *ตัดชำระ* ไม่ใช่ตอนรับรู้หนี้) เพิ่มแต่ docblock อธิบาย
- migration `1788271413628-AddMultiCurrencyToPaymentsAndAPInvoices.ts` — **hand-edit 3 จุดจาก generated diff**
  (ดู docblock ในไฟล์): `currency_date` ต้อง add nullable → backfill → set NOT NULL, `raw_*` ต้อง
  backfill จากคอลัมน์ THB ไม่ใช่ปล่อยเป็น 0 (ไม่งั้น `chk_payment_allocations_raw_allocated_amount_gt_0`
  **fail ทันที**บนแถวเดิมทุกแถว), และ drop CHECK ตัวเก่า
- เอกสาร: `srs-p5.html` (ER diagram 3 ตาราง + rulebox `MULTI-CURRENCY SETTLEMENT & REALISED FX` +
  แก้ invariant ใน `RULE · PAYMENT ALLOCATION`) · `api-workflow-guide.html` (currency ใน request body +
  rulebox เตือน FE ว่า `allocated_amount` คิดที่อัตราของ**ใบกำกับ** ไม่ใช่ของใบจ่าย) — render-check ผ่านทั้งคู่

**เทสต์ที่เพิ่ม (+30):** `currency.util.spec.ts` (15) · FX ใน `payment-gl-posting.service.spec.ts` (7 —
รวมเคสเศษสตางค์ที่ยืนยันว่า voucher balance) · multi-currency ใน `payment-entries.service.spec.ts` (8)

**unrealised FX (TFRS 21 อีกครึ่ง) — ✅ เสร็จแล้ว 2026-09-03**: การตีราคา AR/AP ที่ยังเปิดอยู่ ณ วันสิ้นงวด
ผูกกับ `finance_settings.ledger_frozen_upto` ตามที่วางแผนไว้ตรงนี้ — ดู §2 หัวข้อ **P4 #12** ด้านล่างสำหรับรายละเอียด

---

### FX / currency audit — จัดระดับ P0–P4 (ตรวจ 2026-09-01)

ตรวจทั้ง repo หา "หลุดเคส/ช่องโหว่เรื่องอัตราสกุลเงินซื้อ-ขาย" ด้วยสองวิธีใน §5
(หาคอลัมน์ที่ประกาศแล้วไม่มีใครอ่าน + เทียบความสมมาตรซื้อ↔ขาย)

**P0 — ไม่พบ.** ไม่มีจุดใดที่พังหรือทำข้อมูลเสียในการใช้งาน THB ล้วนตามปกติ · ทางตัดชำระถูกปิดไปแล้วใน C3

#### P1 — แก้แล้วรอบนี้ (มีเทสต์คุมทั้งสามข้อ)

| # | ช่องโหว่ | ผลถ้าไม่แก้ |
|---|---|---|
| 1 | **ใบลดหนี้ฝั่งขายไม่ inherit FX snapshot** — `receipts` รับ `currency` จาก client ตรงๆ ขณะที่ `ap_invoices` inherit ตั้งแต่วันแรก (asymmetry ซื้อ↔ขาย) | ใบลดหนี้ที่ปรับใบ USD@35 ออกเป็น THB หรือ USD@40 ได้ → net กับ AR ผิดอัตรา เหลือเศษค้างที่**ไม่มีใบจ่ายไหนล้างได้** และไม่มี FX event อธิบาย · guard ตัดข้ามสกุลจับไม่ได้เพราะใบปรับยอดลง ledger ตรงๆ ไม่ผ่านใบจ่าย |
| 2 | **`price_lists.currency` ถูกทิ้งที่ BC boundary** — `IItemPriceLookupResult` ส่งแค่ `{rate, price_list_id}` แม้ query จะ join `price_list` อยู่แล้ว | `assertPriceWithinReferenceBound` เทียบเลขสองตัวเสมือนหน่วยเดียวกัน · price list USD อ้างอิง 100 กับบรรทัด THB 3,600 → **ปฏิเสธเอกสารที่ถูก** และบรรทัด THB 100 → **ผ่าน** ทั้งที่ควรตก = ขายต่ำกว่าราคาไป ~36 เท่า **ผ่าน guard ที่มีไว้กันการขายต่ำราคาเอง** |
| 3 | **3 ใน 6 คอลัมน์ currency ไม่ได้ validate ISO เลย** — `customers.billing_currency`, `suppliers.billing_currency`, `price_lists.currency` มีแค่ `@IsString()` | เก็บ `'ZZ'`/`'usd'`/คำอะไรก็ได้ลง DB ได้ · ปิดด้วย enum ระดับ DB (ดู §2 ด้านล่าง) |

#### P2 — ✅ ปิดครบทั้ง 4 ข้อแล้ว (2026-09-02)

| # | เรื่อง | สถานะ |
|---|---|---|
| ~~4~~ | ~~**`quotations` / `purchase_orders` ไม่มี currency เลย**~~ | ✅ **เสร็จแล้ว 2026-09-01** — ดู §"P2#4" ด้านล่าง |
| ~~5~~ | ~~**`receipt_items` / `ap_invoice_items` ไม่มี `raw_*`**~~ | ✅ **เสร็จแล้ว 2026-09-02** — ดู §"P2#5+#6+#7" ด้านล่าง |
| ~~6~~ | ~~**report-bc print ไม่รู้จัก currency เลย**~~ | ✅ **เสร็จแล้ว 2026-09-02** — mock invoice + `formatMoney` |
| ~~7~~ | ~~**`billing_currency` ทั้งสองฝั่งยังไม่มีใครอ่าน**~~ | ✅ **เสร็จแล้ว 2026-09-02** — ลูกค้าเลือก "enforcement mode ตั้งค่าได้ + ทุกเอกสาร party-facing" |

#### P3–P4 — รู้ไว้ ไม่ต้องรีบ

| # | ระดับ | เรื่อง |
|---|---|---|
| ~~8~~ | ~~P3~~ | ~~**`billing_notes` รวมใบข้ามสกุลได้**~~ ✅ **ตัดสินใจแล้ว 2026-09-03 — เก็บพฤติกรรมเดิม + เอกสาร + WARN** ดู §"#8 billing_notes ข้ามสกุล" ด้านล่าง |
| ~~9~~ | ~~P3~~ | ~~**`credit_limit`/`credit_exposure` เป็น THB**~~ ✅ **เสร็จแล้ว 2026-09-02** — ดู §"P3 #9" ด้านล่าง |
| 10 | P4 | **`item_prices` ไม่มี currency ของตัวเอง** — สืบทอดจาก price list ซึ่ง docblock ระบุไว้แล้วว่าจงใจ (ตรงกับ SAP/Odoo/NetSuite) · **ไม่ใช่บั๊ก** บันทึกไว้เพราะ audit ต้องยืนยัน |
| 11 | P4 | **เพิ่มสกุลเงินใหม่ = 4 migration** (finance/sales/supplier/inventory) — ราคาของ enum ต่อ database · จงใจ เขียนไว้ใน docblock ของ `Currency` |
| ~~12~~ | ~~P4~~ | ~~**unrealised FX ยังไม่ทำ**~~ ✅ **เสร็จแล้ว 2026-09-03** — ดู §"P4 #12" ด้านล่าง |

---

### P3 #9 · credit_limit/credit_exposure เป็น THB เสมอ — เขียนเป็น platform standard ✅ **เสร็จแล้ว 2026-09-02 — commit `21b6bd4` + push แล้ว**

งานเอกสารล้วน (ผู้ใช้ยืนยันชัดเจนว่าไม่แตะ logic) — `customers.credit_limit` และ snapshot ทั้งคู่
(`sales_orders`/`delivery_notes`) ถูกต้องอยู่แล้วในฐานะสกุลบัญชี (ยืนยันจากโค้ดจริง:
`SalesOrdersService.resolveCreditExposure()`/`evaluateCredit()` อ่านแต่ `unit_price`/`total` —
คอลัมน์ book/THB — ไม่แตะ `raw_*`/`currency` เลยสักจุด) แต่ไม่มีที่ไหนเขียนไว้เป็นลายลักษณ์อักษรว่าเป็น
กติกาของทั้งแพลตฟอร์ม ไม่ใช่แค่บังเอิญ

**ทำไมต้องเขียนตอนนี้**: M11 (`party_currency_enforcement`, 2026-09-02) เพิ่งทำให้
`customers.billing_currency` มีความหมายจริงเป็นครั้งแรก — ก่อนหน้านั้นค่านี้ไม่เคยถูกอ่านเลย
พอลูกค้าจริงเริ่มมี `billing_currency = USD` ได้ คำถาม "แล้ววงเงินเครดิตของเขาเป็นสกุลไหน" จึงเพิ่ง
กลายเป็นคำถามที่มีคนถามได้จริง — ก่อน M11 มันเป็นคำถามที่ไม่มีทางเกิดขึ้น

**ไฟล์ที่แตะ (เอกสาร + entity comment เท่านั้น ไม่มี business logic เปลี่ยน):**
- `customers.entity.ts` — comment คอลัมน์ `credit_limit` เพิ่ม "เสมอเป็น THB ไม่ผูกกับ billing_currency"
  · แก้ class docblock ที่ยังเขียนผิดว่า "NOT YET ENFORCED ANYWHERE" ทั้งที่บังคับใช้จริงมาตั้งแต่
  2026-08-30 (M8) — เจอระหว่างอ่านโค้ดเพื่อยืนยันเรื่อง currency
- `sales-order.entity.ts` / `delivery-note.entity.ts` — comment คอลัมน์ `credit_limit_snapshot` เพิ่ม
  ข้อความเดียวกัน (`credit_exposure_snapshot` อ้างอิงกลับไปที่ comment ของ `credit_limit_snapshot`
  อยู่แล้ว ไม่ต้องแก้ซ้ำ)
- migration `1788363515188-DocumentCreditLimitAlwaysThb.ts` — **รันแล้ว** บน `erp_sales` เป็น
  `COMMENT ON COLUMN` ล้วน 3 คำสั่ง ไม่มี data/schema risk เลย (`migration:generate:sales` ยืนยัน
  `No changes` หลังรัน)
- `srs-p4.html` — เพิ่ม paragraph "เพดานและยอดใช้วงเงินเป็น THB เสมอ — platform standard" ต่อท้าย
  rulebox `RULE · CREDIT LIMIT` เดิม (ไม่ทำ rulebox ใหม่แยก เพราะเป็นเรื่องเดียวกัน) อ้างอิงกลับไปที่
  `RULE · CURRENCY เป็น ENUM ระดับ DB` ใน srs-p5.html
- `api-workflow-guide.html` — เพิ่มบรรทัดเดียวกันในรูลบอกซ์ FE-facing (B2 · แปลงเป็นใบสั่งขาย) —
  **เจอบั๊กเอกสารจริงข้างๆ กันระหว่างแก้**: บรรทัดเดิมเขียนว่า "finance-bc ไม่ตอบ RPC = **ปล่อยผ่าน**
  ไม่บล็อกการขาย" ซึ่ง**ตรงข้ามกับโค้ดจริง** — `evaluateCredit()` ให้ `PENDING_APPROVAL` (hold) เมื่อ
  finance-bc ไม่ตอบ ไม่ใช่ปล่อยผ่าน (ตรงกับที่ srs-p4.html เขียนถูกอยู่แล้ว) แก้ให้ตรงกันในคราวเดียว
  เพราะเป็นย่อหน้าเดียวกับที่กำลังแก้อยู่แล้ว

**render-check ผ่านทั้งคู่** (mermaid 0 error, เนื้อหาใหม่ปรากฏจริง)

**ตรวจแล้ว**: 1500/1500 test ผ่าน (ไม่เพิ่ม/ไม่ลด — ไม่มี logic เปลี่ยน) · eslint 0/0 ทั้ง repo
(รวม migration file ที่ต้อง `--fix` ให้ตรง prettier/`explicit-member-accessibility` ก่อน) ·
`nest start sales-bc` build จริงผ่าน ไม่มี error · `migration:run:sales` สำเร็จบน DB จริง (dev/prod
ใช้ร่วมกัน — ดู §4 #10) แล้ว verify `migration:generate:sales` = `No changes` อีกครั้ง

---

### P4 #12 · unrealised FX (TFRS 21) — period-end retranslation ✅ **เสร็จแล้ว 2026-09-03**

การตีราคา AR/AP ต่างสกุลที่ยังเปิดอยู่ ณ วันปิดงวดใหม่ — ครึ่งที่ C3 (realised FX ตอนตัดชำระ) จงใจ
เว้นไว้เพราะเป็น period-end adjustment ของทั้ง ledger ไม่ใช่ผลของเอกสารใบใดใบหนึ่ง ผู้ใช้ยืนยัน 4
ทางเลือกออกแบบก่อนเริ่ม (ทั้งหมดเป็นตัวเลือกที่แนะนำ):

- **ตัวขับ**: ผูกกับ `POST /finance-settings/close-period` — ปิดงวดแล้วต้องตีราคาเสมอ ไม่มี endpoint
  แยกที่ปิดงวดโดยไม่ตีราคา (กันไม่ให้ operator ลืมตีราคาบางงวด)
- **อัตราปิดงวด**: ผู้ใช้กรอกเองต่อสกุลเงิน (`closing_rates: [{currency, rate}]`) เหมือนที่ผู้ใช้กรอก
  อัตราจริงตอนตัดชำระใน C3 — ไม่ lookup จากที่ไหน
- **บัญชี GL**: แยกบัญชีใหม่ `4301`/`5301` (unrealised gain/loss) ไม่ reuse `4300`/`5300` ของ
  realised — เพราะเป็นตัวเลขประมาณการที่จะถูกกลับทั้งหมดที่ต้นงวดถัดไป ผสมกับกำไร/ขาดทุนจริงจะทำให้
  งบไม่สะท้อนว่าส่วนไหนคือเงินสดจริง
- **การกลับรายการ**: auto-reverse ทั้ง run ก่อนหน้าที่ยัง `POSTED` ณ ต้นงวดถัดไป (ก่อนตีราคารอบใหม่
  เสมอ) แล้วคำนวณสดจากอัตราที่เอกสารบันทึกไว้จริง — ไม่ต่อยอดจากอัตราปิดงวดคราวก่อน (ถูกต้องเพราะ
  ledger ถูกกลับกลับไปที่มูลค่าตามบัญชีเดิมก่อนคำนวณรอบใหม่เสมอ)

**สถาปัตยกรรม — โมดูลใหม่ `fx-revaluation`** (`apps/finance-bc/src/modules/fx-revaluation/`):
- `FxRevaluation`/`FxRevaluationLine` (header+line, ตาม pattern `SubmittableDocumentEntity`/
  `DocumentLineItemEntity`) + `FxRevaluationNumberCounter` (`FXR-{YYYY}-{00001}`)
- `FxRevaluationsService.closePeriodWithRevaluation()` — ทำทั้งหมดใน 1 transaction: reverse run
  เก่า → หา open exposure (`ReceiptsService.findOpenForeignCurrencyReceipts()` /
  `APInvoicesService.findOpenForeignCurrencyInvoices()`, เมธอดใหม่ทั้งคู่) → เช็ค `closing_rates`
  ครบทุกสกุล (ไม่ครบ = 400 ระบุชื่อสกุลที่ขาด) → โพสต์ 1 journal ต่อ 1 เอกสาร (ไม่ใช่ 1 journal ต่อ
  ทั้ง run — `ref_doc_id` ของแต่ละบรรทัดคือ `fx_revaluation_lines.id` ของตัวเอง กัน `reverse()` ปน
  กับ issue/cancel ของเอกสารต้นทาง) → `FinanceSettingsService.applyPeriodLock()` เลื่อนล็อก
- **ทำไมไม่ใส่ไว้ใน `FinanceSettingModule`**: `FinanceSettingModule` ต้อง "depend on nothing else"
  เพราะ `GeneralLedgerModule` import กลับมาแล้ว — ถ้าให้ `FinanceSettingsService` เรียกกลับหา
  `FxRevaluationsService` จะกลายเป็น cycle (`FinanceSettingModule → FxRevaluationModule →
  GeneralLedgerModule → FinanceSettingModule`) แก้ด้วยการย้าย route `POST
  /finance-settings/close-period` เองไปอยู่ใน `fx-revaluation` module แทน (`ClosePeriodController`,
  ยังคง mount ที่ `finance-settings` เหมือนเดิม) — ตรงกับแพทเทิร์น "reconsider where the route
  lives" ใน root CLAUDE.md (เหมือน `ReorderLevelsController`) · `FinanceSettingsService` ได้เมธอด
  ใหม่ `applyPeriodLock(upto, manager, currentUser)` ให้ orchestrator เรียกกลับแทน `closePeriod()`
  เดิม (ลบทิ้ง)
- debit/credit ของบรรทัดควบคุม (AR/AP) คิดตามฝั่งบัญชี ไม่ใช่ทิศทางอัตราเฉยๆ — AR (debit-normal)
  มูลค่าขึ้น = debit เพิ่ม = กำไร, AP (credit-normal) มูลค่าขึ้น = credit เพิ่ม = ขาดทุน (ตรวจมือครบ
  4 combination: AR gain/loss, AP gain/loss)
- `resolveUnrealisedFxDifference()` ใหม่ใน `currency.util.ts` — คู่กับ `resolveRealisedFxDifference()`
  เดิมของ C3 แต่เทียบ valuation 2 จุดของ**ยอดที่ยังไม่ตัดชำระ** แทนยอดที่ตัดชำระจริง

**migration** `1788394702124-AddFxRevaluation.ts` (`erp_finance`) — สร้าง 3 ตารางใหม่
(`fx_revaluations`/`fx_revaluation_lines`/`fx_revaluation_number_counters`) + widen
`ledger_entries.account` (+`4301`/`5301`) และ `.voucher_type` (+`FX_REVALUATION`) ด้วย
enum-widen pattern ปลอดภัย (rename→create→`ALTER COLUMN...USING`→drop เดิม ไม่ใช่ DROP+ADD
COLUMN) — **รันแล้วบน DB จริง** (dev/prod ใช้ร่วมกัน — ดู §4 #10) แล้ว verify
`migration:generate:finance` = `No changes`

**เทสต์ที่เพิ่ม**: `resolveUnrealisedFxDifference` ใน `currency.util.spec.ts` (4) ·
`fx-revaluations.service.spec.ts` ใหม่ทั้งไฟล์ (12 — ครอบ missing-rate rejection, reversal-then-post
ordering, debit/credit ครบ 4 combination, zero-fx-amount filtering, no-exposure-skips-run) ·
`findOpenForeignCurrencyReceipts`/`findOpenForeignCurrencyInvoices` ใน spec เดิมของ
receipts/ap-invoices (9 รวมกัน) — พบและแก้ spec เก่าที่ค้าง (`finance-settings.service.spec.ts`
เทสต์ `closePeriod` เดิมที่ถูกลบไปแล้ว ต้องแก้เป็น `applyPeriodLock`)

**เอกสาร**: `srs-p5.html` — rulebox ใหม่ `RULE · UNREALISED FX (TFRS 21)` + แก้ rulebox
`MULTI-CURRENCY SETTLEMENT & REALISED FX` เดิมที่เคยเขียนว่า "ยังไม่ทำ" ให้ชี้มาที่ rulebox ใหม่ ·
`api-workflow-guide.html` (C6) — เพิ่ม `closing_rates` ใน request body, endpoint
`GET /fx-revaluations(/:id)` ใหม่, rulebox อธิบาย flow auto-reverse-then-revalue — render-check
(tag-balance) ผ่านทั้งคู่

**permission ใหม่**: `fx_revaluation:view` — sync เข้า `erp_iam` แล้วผ่าน `npm run permissions:sync`
(scan เจอ 1 permission ใหม่ตรงตามคาด ไม่มีอะไรหลุด/เปลี่ยนโดยไม่ตั้งใจ)

**บั๊กที่เจอตอน E2E บน production (แก้แล้ว)**: `permissions:sync` sync เข้า catalog อย่างเดียว
ไม่เคย grant ให้ policy ไหนใช้ได้จริง (ตรงกับที่ root `CLAUDE.md` เขียนเตือนไว้อยู่แล้วว่า "ยังต้องมี
grant migration แยก") — ตอนแรกลืมเขียน migration นี้ ทำให้แม้แต่ `superadmin` เองก็โดน
`403 Missing required permission: fx_revaluation:view` จริงบน production ตอนยิง
`GET /fx-revaluations` ทดสอบ (ส่วน `period:*` ไม่กระทบเพราะ grant ไว้แล้วตั้งแต่รอบก่อน) · แก้ด้วย
migration `1788419843315-GrantFxRevaluationPermissionsToMockPolicies.ts` (`erp_iam`, mirror
`GrantPeriodPermissionsToMockPolicies`) — **รันแล้วบน DB จริง** ยืนยันด้วยการ login ใหม่ (JWT
permissions resolve ตอน login เท่านั้น ต้องได้ token ใหม่ถึงจะเห็นสิทธิ์ใหม่) แล้วยิง
`GET /fx-revaluations` ซ้ำ ได้ `200` list ว่าง (ถูกต้อง — ยังไม่มีใครปิดงวดจริงเลย)

**ตรวจแล้ว**: 1525/1525 test ผ่าน (จากเดิม 1500 — เพิ่ม test ใหม่ทั้งหมด 25 ไม่มีของเดิมหาย) ·
eslint 0/0 ทั้ง repo (รวม migration/spec ใหม่ที่ต้อง `--fix` ก่อน) · `nx build finance-bc` /
`nx serve finance-bc` build+boot จริงผ่าน ไม่มี error ต่อ DB จริงหลัง migrate ·
**E2E บน production จริง (`erp-api.example.com`)**: `GET /fx-revaluations` /
`GET /finance-settings` / `POST /finance-settings/close-period` ตอบ `401` ตอนไม่ auth (ยืนยัน
routing/deploy จริง) → login จริงด้วย superadmin → `GET /finance-settings` ได้ `200` ข้อมูลจริง →
`GET /fx-revaluations` เจอ `403` ตามบั๊กด้านบน → แก้แล้วได้ `200` list ว่างถูกต้อง ·
**ไม่ได้ยิง `POST /finance-settings/close-period` จริงบน production** — เป็น one-way ratchet ที่ปิด
งวดบัญชีจริง จึงหยุดแค่ยืนยัน routing/auth (401) ไม่ทำ state-changing test บนข้อมูลจริง ·
`migration:run:finance` สำเร็จบน DB จริงแล้ว verify `migration:generate:finance` = `No changes`

---

### currency → enum ระดับ DB ✅ **เสร็จแล้ว 2026-09-01**

ทั้ง **6 คอลัมน์** เป็น Postgres enum แล้ว: `receipts.currency`, `ap_invoices.currency`,
`payment_entries.currency`, `price_lists.currency`, `customers.billing_currency`,
`suppliers.billing_currency` · source of truth เดียวคือ `Currency` ใน `@lib/common/enum/currency.enum.ts`

- **157 ค่า** — generate จากรายการ ISO 4217 ชุดเดียวกับที่ class-validator ใช้ (179 code point)
  แล้วตัด 22 ตัวที่เป็น ISO จริงแต่**ไม่ใช่สกุลเงินที่ทำรายการได้**: โลหะมีค่า (`XAU`/`XAG`/`XPT`/`XPD`),
  bond unit (`XBA`–`XBD`), unit of account (`XDR`/`XSU`/`XUA`), code สงวน (`XTS` ทดสอบ, `XXX` = ไม่มีสกุลเงิน),
  fund/index ที่ทับสกุลจริง (`BOV`/`CHE`/`CHW`/`CLF`/`COU`/`MXV`/`USN`/`UYI`/`UYW`)
  · **แต่เก็บ `XAF`/`XOF`/`XPF`/`XCD` ไว้** เพราะเป็นเงินหมุนเวียนจริงของ 14 ประเทศ ไม่ใช่โลหะ
  · **ถ้าลูกค้าอยากได้ครบ 179 ตัวจริงๆ** แก้ที่ exclude list ในไฟล์เดียว แล้ว regenerate + migration
- **DTO เปลี่ยนเป็น `@IsEnum(Currency)`** แทน `@IsISO4217CurrencyCode()` — นิยาม "สกุลเงินที่ถูกต้อง" สองชุด
  คือทางที่ API จะเริ่มรับ code ที่ DB ปฏิเสธแล้วกลายเป็น 500 แทน 400 · ตัวพิมพ์เล็กยัง normalize ที่ขอบด้วย
  `toCurrencyCode` (`@Transform`) จึง **ไม่ breaking** กับ client ที่ส่ง `'usd'` มาอยู่แล้ว
- **`resolveCurrencyContext` ไม่ `.toUpperCase()` อีกแล้ว** — ย้ายไปที่ขอบ DTO โดยเจตนา: ซ่อมค่าลึกๆ ใน service
  เท่ากับกลบเกลื่อน caller ที่ข้าม validation ไปแทนที่จะให้มันพัง
- **seed folder แก้ครบ** — `IPriceListDef.currency` เป็น `Currency` และ `facility.data.ts` ใช้ `Currency.THB`
  (seeder เขียน raw SQL ไม่ผ่าน entity จึงไม่มีอะไร type-check ให้)

---

### P2#4 · FX snapshot บนเอกสารก่อน booking ✅ **เสร็จแล้ว 2026-09-01**

`quotations`, `sales_orders`, `purchase_orders` ได้ `currency`/`currency_rate`/`currency_date`
+ ชุด `raw_*` แล้ว — สกุลเงินไม่โผล่ขึ้นมากลางทางที่ใบกำกับอีก

**currency เดินตามเส้นทางเดียวกับ `is_vat_included` เป๊ะๆ ไม่ได้คิดกฎใหม่:**

| เอกสาร | currency มาจากไหน | เหตุผล |
|---|---|---|
| Quotation | **คัดลอกจาก `price_lists.currency`** (ไม่มีใน DTO) | เส้นทางเดียวกับ `is_vat_included` · ให้ client ส่งมาด้วยจะมีสองแหล่งของข้อเท็จจริงเดียวที่ขัดกันได้ — price list USD แต่ quote เป็น THB คือเอกสารที่ทุกตัวเลขผิดไปเท่าอัตราแลกเปลี่ยน · ขายสกุลต่างประเทศ = เสนอราคาจาก price list สกุลนั้น |
| Sales Order | **คัดลอกจาก quotation** | เหมือนทุก money field ที่ SO คัดลอกมาอยู่แล้ว · อ่านอัตราใหม่ตอน convert = restate เอกสารที่ลูกค้าอนุมัติแล้วแบบเงียบๆ |
| Purchase Order | **ผู้จัดซื้อระบุ** (มีใน DTO) | ไม่มีเอกสารต้นทางที่ตอบให้ — เหตุผลเดียวกับ `PurchaseOrder.is_vat_included` |

`currency_rate` มาจาก client เสมอ เพราะ inventory-bc เก็บราคา ไม่ได้เก็บอัตราแลกเปลี่ยน ·
price list ที่ไม่ใช่ THB **บังคับ** ต้องส่ง `currency_rate` ไม่งั้น 400 (ไม่ใช่ปล่อยให้เอกสารมีมูลค่าศูนย์)

**`IPriceListLookupResult` เพิ่ม `currency`** — docblock ของมันเขียนไว้เองตั้งแต่แรกว่าค่าที่
denormalize ข้าม BC ต้องพา "ความหมาย" ไปด้วย (ซึ่งเป็นเหตุผลที่ `is_vat_included` อยู่ในนั้น) ·
handler ส่ง entity ทั้งตัวอยู่แล้ว currency จึงอยู่บนสายมาตลอด แค่ interface ไม่ประกาศ

**เจอปัญหาออกแบบเพิ่มจากการเขียนเทสต์ (ไม่ได้อยู่ใน audit เดิม):** guard ±20% เทียบ
`unit_cost`/`unit_price` (ซึ่งเป็น THB) กับ reference rate (สกุลของ price list) **โดยไม่แปลงค่า** ·
แค่บังคับให้สกุลตรงกันยังไม่พอ — ตอนนี้ reference ถูก **แปลงเป็นสกุลบัญชีด้วยอัตราของเอกสารเอง**
ตอน resolve เลย (`toBookCurrency`) แล้ว bound check ไม่ต้องรู้เรื่องสกุลเงินอีก ·
`assertReferencePriceInBookCurrency` จึงกลายเป็น `assertReferencePriceCurrencyMatches` ที่เทียบกับ
สกุลของ **เอกสาร** ไม่ใช่ THB ตายตัว (USD quote จาก USD price list ผ่านได้แล้ว)

---

### Refactor · shared column contracts ✅ **เสร็จแล้ว 2026-09-01**

Scan ทั้ง 112 entity หากลุ่มคอลัมน์ที่ซ้ำกันแล้วยังไม่มีสัญญาคุม ได้ **7 interface ใหม่**
(รายละเอียดครบอยู่ใน root `CLAUDE.md` § "Shared column contracts"):

`ICurrencySnapshot` (6 entity) · `IRawVatDocumentTotals` (4) · `IDiscountableDocumentHeader` (5) ·
`IDiscountableDocumentLine` (5) · `IVatBucketedDocumentHeader` (4) · `IWithholdingTaxDocument` (2) ·
`ISubmittedAudit` (**8** — แต่ละตัวประกาศคอลัมน์คู่เดียวกันด้วยมือทั้งหมด)

- **ไม่มีคอลัมน์ใหม่ ไม่มี schema เปลี่ยน** — เป็น type-level contract ทั้งหมด · ทั้ง 6 DB ยัง `No changes`
- **tsc ผ่านทันทีทั้ง 17 entity โดยไม่ต้องแก้อะไรเลย** = พิสูจน์ว่าชนิดตรงกัน byte-for-byte อยู่แล้ว
  ไม่ได้บังคับให้เหมือน · interface ที่ต้องแก้ entity ให้เข้าพวกคือ interface ที่กำลังอธิบาย "ความต่าง"
  ไม่ใช่ "แนวคิดร่วม"
- **ทำไมเป็น interface ไม่ใช่ abstract class**: `ICurrencySnapshot` — `currency_rate` ของเอกสารคือ
  อัตราที่หนี้ถูก**บันทึก** แต่ของ `PaymentEntry` คืออัตราที่เงิน**เคลื่อนไหวจริง** การสืบทอดจะยืนยัน
  ความเท่ากันที่เป็นเท็จ (และผลต่างของสองอันนี้คือแกนทั้งหมดของ C3) · `ISubmittedAudit` — ถ้าย้าย
  `submitted_*` ไปไว้บน `SubmittableDocumentEntity` จะไปเพิ่ม 2 คอลัมน์ให้ `Quotation`/`PurchaseOrder`
  ที่ไม่มีขั้น submit เลย (มันถูก *ส่ง* และ *อนุมัติ*) = แก้ schema เพื่อให้ refactor สวย
- **`PurchaseOrder` ถูกเว้นจาก `IVatBucketedDocumentHeader` โดยเจตนา** — PO ไม่มีขั้น VAT เลย
  บังคับให้ implement = เพิ่ม 5 คอลัมน์ที่ไม่มีใครคำนวณ ซึ่งคือ pattern ช่องโหว่ที่ audit เจอ 6/6 ครั้ง

---

### Money precision · credit columns ขยายเป็น `numeric(18,4)` ✅ **เสร็จแล้ว 2026-09-01**

Scan ทั้ง 155 numeric column ในโปรเจกต์ (ผู้ใช้ถามตรงว่าเงินครบ 4 ตำแหน่งหมดหรือยัง) พบ
**5 คอลัมน์เป็น `numeric(18,2)`** ทั้งหมดอยู่ sales-bc เรื่องวงเงินเครดิต:
`customers.credit_limit`, `sales_orders`/`delivery_notes` คู่ `credit_limit_snapshot` +
`credit_exposure_snapshot`

- **`credit_exposure_snapshot` เป็นจุดที่ตัดข้อมูลจริง ไม่ใช่แค่เบี่ยง convention** — มันคำนวณจาก
  `receipts.total`/`sales_orders.total` ซึ่งเป็น `numeric(18,4)` ผ่าน `roundMoney()` แล้วเขียนลง
  คอลัมน์ 2 ตำแหน่งแบบเงียบๆ ทำให้ snapshot ที่เก็บไว้ต่างจากตัวเลขที่ใช้ตัดสินอนุมัติได้ถึงครึ่งสตางค์
  — ขัดกับ comment ของคอลัมน์เองที่บอกว่า "เก็บไว้ให้ผู้อนุมัติเห็นตัวเลขที่ใช้ตัดสินจริง"
- `credit_limit_snapshot`/`credit_limit` เองไม่เคยตัดจริง (รับค่าจากกันเองที่ ≤2 ตำแหน่งอยู่แล้ว) —
  ขยายเพื่อความสม่ำเสมอทั้งระบบตามที่สั่ง ไม่ใช่เพราะเป็นบั๊ก
- migration `1788278222823-WidenCreditColumnsToScale4.ts` เป็น `ALTER COLUMN TYPE numeric(18,4)`
  ตรงๆ **ไม่ต้องแก้มือ** เพราะเป็นการขยาย scale ล้วนๆ (Postgres cast กว้างขึ้นให้เองแบบ implicit
  ไม่มี `DROP COLUMN`) — ต่างจาก currency enum conversion ที่ต้องแก้มือเพราะเปลี่ยนข้าม type
- DTO `create-customer.dto.ts` แก้ `maxDecimalPlaces: 2 → 4` คู่กัน ไม่งั้น API จะบล็อกค่า 4
  ตำแหน่งที่ DB รับได้แล้ว
- (7,4)/(18,7)/(10,4)/(5,2) ที่เหลือใน numeric ทั้งหมด ตรวจแล้วว่า**ไม่ใช่เงิน** (เปอร์เซ็นต์/อัตรา/
  factor) จึงไม่ต้องแก้ · `timestamptz`: ตรวจครบ 112 entity แล้ว **0 ข้อผิด**

**ยังไม่ทำ**: ไม่มีการบันทึกเรื่องนี้ใน `srs-p5.html` — เป็น schema-precision fix ล้วนๆ ไม่ใช่
business rule ใหม่ จึงตัดสินใจไม่เพิ่ม rulebox ให้ ถ้าเห็นต่างบอกได้

---

### P2#5 + #6 + #7 · ปิด P2 audit ครบ ✅ **เสร็จแล้ว 2026-09-02** (commit + push + deploy + E2E แล้ว)

ลูกค้าตอบ 3 คำถามผ่าน `AskUserQuestion`: (1) mismatch policy = **enforcement mode ตั้งค่าได้**
(off/warn/block ต่อ BC เหมือน `price_tolerance_percent`) · (2) scope = **ทุกเอกสาร party-facing**
(quotation, SO, PO, receipt, AP invoice) · (3) batch = **#5 + #6 + #7 + seed re-verify**

**P2#7 — `party_currency_enforcement`:**
- ใหม่ใน `@lib/common`: `enum/party-currency-enforcement.enum.ts` (`OFF|WARN|BLOCK`) +
  `utils/party-currency.util.ts` (`assertPartyCurrencyMatchesBilling` — คืน `{warning}` ใน WARN,
  throw `422` ใน BLOCK, no-op อื่น ๆ รวมถึง mode ที่อ่านมาเป็น `undefined` จาก settings row เก่า)
- คอลัมน์ enum `party_currency_enforcement` (default `off`) เพิ่มบน `sales_settings` /
  `supplier_settings` / `finance_settings` · migration ต่อ BC (`ADD ... NOT NULL DEFAULT 'off'` ปลอดภัยบน
  singleton row เดิม ไม่ต้องแก้มือ) · DTO ทั้ง 3 เพิ่ม field แบบ `@IsOptional()` (body เดิมที่ส่งแค่
  `price_tolerance_percent` ยังใช้ได้)
- `ICustomerLookupResult` + `ISupplierLookupResult` (สำเนา finance-bc) เพิ่ม `billing_currency?` —
  RPC handler ส่ง entity เต็มอยู่แล้ว ค่าจึงอยู่บนสายมาตลอด แค่ interface ไม่ประกาศ
- 5 service เรียก `assertPartyCurrency(...)` ตอน create (+ update ที่ currency/party เปลี่ยนได้) ·
  quotation/PO เทียบ local repo, receipt/AP เทียบผ่าน RPC lookup, SO เทียบตอน convert
  (customer.billing_currency อาจเปลี่ยนหลัง quotation อนุมัติ) · WARN → `logger.warn` `action:
  PARTY_CURRENCY_MISMATCH` (ยังไม่ทำ `meta.warnings` ใน envelope — เป็น follow-up ถ้าต้องการให้ client เห็น)
- iam System Settings: การ์ดใหม่ "การบังคับสกุลเงินคู่ค้า" + 3 `<select>` · `build:assets:iam` แล้ว

**P2#5 — `raw_*` ระดับบรรทัด:**
- `receipt_items` / `ap_invoice_items` เพิ่ม 5 คอลัมน์ `numeric(18,4)`:
  `raw_unit_price`/`raw_unit_cost`, `raw_discount`, `raw_header_discount_amount`, `raw_vat_amount`,
  `raw_line_total` · `implements IRawDocumentLineTotals` (interface ใหม่ใน `@lib/common` — 4 คอลัมน์
  ร่วม, per-unit แยกเพราะชื่อคอลัมน์ต่างกัน)
- **`raw_line_total`/`raw_vat_amount` เฉลี่ยแบบ pro-rata จากยอด raw ของหัวเอกสาร** (`allocateRawLineTotals`
  ใหม่ใน `currency.util.ts` เรียก `allocateProRata`) ไม่ใช่แปลงทีละบรรทัด → `Σ raw_line_total ===
  raw_net_amount` ตรงถึงสตางค์โดยโครงสร้าง · หัวเอกสาร `raw_*` **ไม่เปลี่ยนวิธีคิด** (แปลงยอดรวมทีเดียวเหมือนเดิม)
  ไม่มี test churn ที่นั่น
- migration `1788285230902-AddRawColumnsToReceiptAndAPInvoiceItems.ts` — **hand-edit**: `ADD ... NOT NULL
  DEFAULT 0` (ปลอดภัยเพราะมี default) แล้ว `UPDATE ... FROM` parent backfill `raw_x = book_x /
  currency_rate` (แถวเดิมทั้งหมดเป็น THB rate=1 จึง = สำเนา) · ap-invoice `update()` ที่แก้ rate อย่างเดียว
  (`built === undefined`) ก็ restate `raw_*` ของบรรทัดที่เก็บไว้ ไม่งั้น Σ หลุด
- response DTO ของ item ทั้งสองฝั่งเพิ่ม 5 field

**P2#6 — currency ใน report-bc print:**
- ใหม่ `@lib/common/utils/format-money.util.ts` — `formatMoney(value, currency=THB)` → `"USD 1,234.00"`
  (ISO code prefix ชัดเจนสำหรับเอกสารภาษี/ส่งออก)
- `CreateInvoicePrintDTO` +`currency?` · `invoice-print.service.ts` ใช้ `formatMoney` แทน `formatAmount`
  เดิม · `invoice.ejs` ตัด "บาท" ที่ hard-code + เพิ่มบรรทัด "สกุลเงิน / Currency"
- **ข้อจำกัด**: real print path ปัจจุบันคือ mock endpoint (`POST /report/v1/invoices/mock-pdf`) เท่านั้น ·
  `print-template` banded engine ไม่ได้ format เงินเอง จึงไม่ต้องแก้ · ไม่ได้เขียน spec เต็มให้
  `invoice-print.service` (มี `format-money.util.spec` + boot check + typecheck คุมแล้ว — เกินสัดส่วนสำหรับ mock)

**seed re-verify**: `npm run seed -- --dry-run` → **15/15 seeders ok** · seed แตะแค่
`erp_inventory`+`erp_supplier` ไม่แตะตารางที่ batch นี้แก้เลย (grep แล้ว 0 hit) · คอลัมน์ใหม่มี DB default
ทั้งหมด · **`--fresh --yes` บน scratch DB ยังไม่ได้รัน** (connection pool ตึงตอนทำ — ควรรันซ้ำ)

**สุขภาพหลังงาน**: 1474 tests / 108 suites ผ่าน · eslint 0/0 · migration:generate ทั้ง 3 BC = No changes ·
boot ผ่านทั้ง 4 BC (finance 55 · sales 46 · supplier 26 · report 18 routes — ไม่มี endpoint ใหม่) ·
เอกสาร: `srs-p5.html` (rulebox 2 จุด) + `api-workflow-guide.html` (rulebox 1 จุด) render-check mermaid 0 error

**เทสต์ที่เพิ่ม (+12):** `party-currency.util.spec` (6) · `format-money.util.spec` (3) · block/off ใน
receipts (3) / ap-invoices (3) / quotations (2) / PO (2) / SO (1) · raw reconciliation ใน receipts + ap-invoices

**ไฟล์หลักที่แตะ:** `@lib/common` (enum + 2 util + 1 interface + barrel) · 3 settings entity/dto/service/swagger ·
`quotations`/`sales-orders`/`purchase-orders`/`receipts`/`ap-invoices` service + module · 2 item entity + 2 response dto ·
4 migration · report-bc print (dto/service/ejs) · iam system-setting (ejs/js) · 5 spec

#### E2E บน production จริง (ยิงผ่าน domain 2026-09-02) — ผ่านทั้งหมด

| เทสต์ | ผล |
|---|---|
| settings ทั้ง 3 BC — `PUT/PATCH` → `block`/`warn`/`off` แล้ว `GET` กลับ | round-trip ตรง (คอลัมน์+migration+DTO+service live) |
| `POST /finance-bc/v1/receipts` USD · ลูกค้า billing THB · mode `block` | **422** `Customer 'CUST-TEST-03' is billed in THB, but this document is in USD…` |
| `POST /supplier-bc/v1/purchase-orders` USD · ผู้ขาย billing THB · mode `block` | **422** ข้อความฝั่ง supplier (คนละ code path — local repo ไม่ใช่ RPC) |
| mode `warn` / `off` → POST ใบเดิม | **201** ทั้งคู่ (warn ลง log, off เงียบ) |
| P2#5 — receipt USD @35, 2 บรรทัด | `Σ raw_line_total = 142.8571` **=** header `raw_net_amount = 142.8571` · `raw_unit_price` = 1000/35, 3000/35 |
| P2#6 — `POST /report-bc/v1/invoices/mock-pdf {"currency":"USD"}` | **201** PDF 46,817 bytes · `{"currency":"ZZZ"}` → **400** พร้อมรายการ 157 สกุลจาก `@IsEnum(Currency)` |

cleanup แล้ว: settings กลับเป็น `off` ทั้ง 3 · ลบ test receipts หมด · **เหลือ**
`CUST-TEST-03.billing_currency = THB` (เดิม null) ไว้เพื่อเทสต์ซ้ำได้ — revert ด้วย
`PUT /sales-bc/v1/customers/<id> {"billing_currency":null}` ถ้าไม่ต้องการ

#### บั๊ก deploy ที่เจอตอนเทสต์ (ไม่ใช่จากโค้ดรอบนี้)

หน้า System Settings ยิง `localhost:3004/3005/3006` บน production — `SALES_/SUPPLIER_/FINANCE_PUBLIC_URL`
**ไม่เคยอยู่ใน `.env.example`** (ต่างจาก `AUTH_`/`REPORT_PUBLIC_URL`) คนตั้ง server จึงไม่รู้ว่าต้องตั้ง แล้ว
fallback ไป port map ของ docker-compose · แก้แล้ว: เติมใน `.env` ของเครื่อง + `pm2 reload iam` + เพิ่มลง
`.env.example` (commit `215426e`) + เขียนเป็น **บั๊ก #11 ใน `deployment-guide.html` §09** พร้อม
`*_PUBLIC_URL` ครบ 6 ตัวในตาราง §08

✅ **ปิดครบแล้ว 2026-09-02** — GitHub Environment secret `ENV_FILE` (deploy workflow เขียนทับ `.env`
ทั้งไฟล์จาก secret นี้ทุกครั้ง) sync ใหม่จาก `.env` ของเครื่องแล้วทั้ง `production` และ `development`
(174 บรรทัด / 7,513 bytes มี `*_PUBLIC_URL` ครบ) → deploy รอบหน้าไม่ลบทิ้งอีก · คำสั่งที่ใช้:

```bash
ssh app-server 'cat /root/erp-api/.env' | gh secret set ENV_FILE --env production  --repo iotechsoft-company/erp-api
ssh app-server 'cat /root/erp-api/.env' | gh secret set ENV_FILE --env development --repo iotechsoft-company/erp-api
```

> **ลำดับสำคัญ** — แก้ `.env` บนเครื่องก่อน แล้วค่อย sync ขึ้น secret เสมอ · ทำกลับด้าน (แก้ secret ก่อน
> แล้ว deploy) จะเสี่ยงกว่าเพราะ secret อ่านกลับไม่ได้ ถ้าเนื้อหาขาดจะรู้ตัวตอน `.env` บนเครื่องถูกทับไปแล้ว

---

### งานอื่นที่รู้อยู่ (ไม่บล็อกอะไร)

| งาน | หมายเหตุ |
|---|---|
| ~~**`npm run seed --fresh` ตรวจซ้ำ**~~ | ✅ **ตรวจแล้ว 2026-09-03 — `truncates:` ครบ ไม่ต้องแก้โค้ด** · ดู §"seed — ตรวจซ้ำ" ด้านล่าง (ส่วน `--fresh --yes` บน scratch DB **ผู้ใช้ตัดสินใจข้าม** เพราะคุ้มค่าน้อยเทียบกับความเสี่ยง — DB ที่ seed ชี้ไปเป็นเซิร์ฟเวอร์ LAN ที่ dev/prod ใช้ร่วมกัน) |
| **`system-settings-bc`** | ผู้ใช้เคยถามว่าควรมีไหม · คำตอบที่ให้ไว้: **ไม่ควร** เพราะ settings ถูกอ่านในทรานแซกชันที่บังคับใช้มัน (`assertPeriodOpen` อยู่ใน GL posting) ย้ายออกแล้วต้องมี cache และ cache ที่ค้างจะปล่อยเอกสารเข้างวดที่ปิดแล้ว · "settings" ไม่ใช่ bounded context · หน้า iam System Settings เป็น **UI aggregator** ซึ่งแก้ปัญหา "ที่เดียว" ได้แล้ว · **ผู้ใช้ยังไม่ได้ยืนยันว่าเห็นด้วย** — ถ้าเปิด session ใหม่แล้วสั่งทำ ให้ทำตามที่สั่ง |
| ~~**audit log กลาง**~~ | ✅ **ขอบเขต "เริ่มเล็ก" เสร็จแล้ว 2026-09-03** — ดู §"audit log กลาง" ด้านล่าง (ขอบเขตใหญ่กว่านี้ — pattern กลาง/audit-bc ใหม่ — ยังไม่ได้ทำ ถ้าต้องการค่อยคุยรอบหน้า) |
| **DEBIT_NOTE ฝั่งซื้อ** | ✅ **ทบทวนอีกรอบแล้ว 2026-09-03 — ยืนยันจงใจไม่ทำ** ดู §"DEBIT_NOTE ฝั่งซื้อ" ด้านล่าง (เจอ+แก้ error message ที่โกหกผู้ใช้ระหว่างทาง) |

---

### บั๊กที่แก้ระหว่างทาง (ก่อนเข้า #8/DEBIT_NOTE) ✅ **เสร็จแล้ว 2026-09-03**

สำรวจโค้ดจริงด้วย agent คู่ขนาน 2 ตัว (billing_notes ข้ามสกุล / DEBIT_NOTE ฝั่งซื้อ) ก่อนตัดสินใจ —
ระหว่างทางเจอบั๊กจริง 1 ตัวกับ comment/error message ที่เป็นเท็จอีก 2 จุด แก้ทั้งหมดก่อนเริ่ม implement
ตามคำแนะนำ:

1. **บั๊กจริง — `APInvoicesService.update()` ตรวจ credit note ผิดเพดาน** — `update()` เรียก
   `buildValidatedLines()` โดยไม่ส่ง `isCreditNote` (ดีฟอลต์ `false`) และไม่เรียก
   `assertCreditNoteBounds()` เลย ทำให้การแก้บรรทัดของใบลดหนี้สถานะ DRAFT ถูกตรวจด้วยเพดาน
   "ยังไม่ถูกตั้งหนี้" ซึ่งเป็นเพดานผิดตัวสำหรับใบลดหนี้ (docblock ของ parameter เขียนไว้ชัดว่าเพดานนี้
   "วัดผิด" สำหรับ CN) — **ยืนยันด้วยการรัน test จริงกับโค้ดก่อนแก้ (ผ่าน git stash) แล้วเห็น fail
   ทั้ง 3 เคสตามคาด** ก่อน apply fix จริง · แก้ที่ `apps/finance-bc/src/modules/ap-invoice/services/ap-invoices.service.ts`
   (`update()`) + เทสต์ใหม่ 3 เคสใน `ap-invoices.service.spec.ts`
2. **comment เป็นเท็จ 2 จุดบน `ap-invoice.entity.ts`** — `document_type` เคยเขียนว่า "ปัจจุบันมีค่าเดียว
   VENDOR_BILL" และ `reference_ap_invoice_id` เคยเขียนว่า "ยังไม่ใช้งานจริง" ทั้งคู่เป็นเท็จตั้งแต่ CN
   ขึ้นระบบ — แก้ comment + migration `1788436772842-FixApInvoiceDocumentTypeComments.ts`
   (`COMMENT ON COLUMN` ล้วน, hand-trim DROP/ADD CONSTRAINT ที่ generator แถมมาแบบไม่จำเป็นออก) —
   **รันแล้วบน DB จริง** verify `migration:generate:finance` = `No changes`
3. **error message สัญญาเกินจริง** — `GeneralLedgerService.assertPeriodOpen()` บอกผู้ใช้ว่า "แก้ด้วย
   ใบลด/เพิ่มหนี้ในงวดปัจจุบัน" ทั้งที่ฝั่งซื้อไม่มี DEBIT_NOTE เลย แก้ข้อความให้บอกตรงกับความจริง
   ("credit note, or a debit note where that document type offers one")

**ตรวจแล้ว**: 1530/1530 test ผ่าน (จากเดิม 1528 — ไม่มีของเดิมหาย) · eslint 0/0 ทั้ง repo ·
`nx build finance-bc` ผ่าน 2 รอบ (ก่อน/หลังเพิ่ม test)

---

### #8 · billing_notes ข้ามสกุล — ตัดสินใจแล้ว ✅ **2026-09-03**

สำรวจโค้ดจริงก่อนตัดสินใจ (agent แยกต่างหาก) พบข้อเท็จจริงที่ทำให้ปัญหาเบาลงมากจากที่บันทึกไว้เดิม:
**ใบวางบิลยังไม่มีทางพิมพ์เลยในระบบวันนี้** (ค้นทั้ง report-bc ไม่เจอ template/DTO ของ BN แม้แต่ตัวเดียว)
และ**ใบวางบิลไม่ลงบัญชีเลย** (ตั้งใจ) จึงไม่มีทางทำให้ ledger/AR ผิดได้ — สถานการณ์ "ลูกค้าเห็นยอด THB
ก้อนเดียว" ที่ #8 บรรยายไว้ยังเกิดขึ้นไม่ได้ผ่าน code path ใดในระบบเลย

**ตัวเลือกที่พิจารณา**: (A) บังคับสกุลเดียวกันทั้งใบ + เก็บ `currency`/`raw_total` [เข้มกว่านโยบายที่
srs เขียนไว้เอง และเข้มกว่า aging ที่รวมข้ามสกุลอยู่แล้ว] · (B) รวมได้แต่แยกยอดย่อยต่อสกุลบนเอกสาร/
ใบพิมพ์ [~2.5–3 เท่าของ A ต้นทุนส่วนใหญ่อยู่ที่ report-bc ซึ่งยังพิมพ์ BN ไม่ได้เลย] · **(C+) เลือกแล้ว**
เก็บพฤติกรรมเดิม (รวมข้ามสกุลได้ ผลรวมเป็น THB) + เอกสาร + surface ข้อมูลให้ครบ + เตือนเมื่อคร่อมสกุล

**สิ่งที่ทำจริง (ไม่มี migration, ไม่แตะ schema)**:
- `BillingNote` entity docblock — อธิบายว่าทำไมไม่ implement `ICurrencySnapshot` และทำไมรวมข้ามสกุลได้
  ปลอดภัย (ไม่เคยแตะฝั่ง `raw_*` เลย ต่างจากการตัดชำระที่ต้องห้าม)
- `BILLING_NOTE_ALLOWED_RELATIONS` เพิ่ม `'invoices.receipt'` — client ขอ
  `?relations=invoices.receipt` เพื่อดู `currency` ของแต่ละใบที่รวมได้ · `BillingNoteInvoiceResponseDTO`
  เพิ่ม `receipt?: { currency }` (optional, มีเมื่อขอ relation นี้เท่านั้น)
- `BillingNotesService.buildLines()` เพิ่ม `warnIfCurrenciesMixed()` — เมื่อใบที่รวมมีมากกว่า 1 สกุล
  log warning + `addRequestWarning({ code: 'BILLING_NOTE_MIXED_CURRENCY', detail })` (แพทเทิร์นเดียวกับ
  `PARTY_CURRENCY_MISMATCH`) — **ไม่ reject** สร้าง/ออกใบได้ปกติ
- เอกสาร: `srs-p5.html` — rulebox ใหม่ `RULE · ใบวางบิลรวมข้ามสกุลได้` ต่อจาก `RULE · UNREALISED FX`
  · `api-workflow-guide.html` (C3) — เพิ่ม rulebox FE-facing อธิบาย `meta.warnings` code ใหม่ +
  `?relations=invoices.receipt`

**เงื่อนไขที่ควรยก Option A ขึ้นมาทำจริง**: เมื่อเริ่มทำใบพิมพ์ใบวางบิลจริง หรือเริ่มมีหน้า FE ให้ผู้ใช้
สร้าง BN เอง — อันไหนมาก่อน ตอนนั้นแนะนำให้ทำแบบ**ไม่ต้องมี `currency_rate`** (ยอด raw ไม่กำกวมอยู่แล้ว
บวกกันตรงๆ ได้, ยอด THB คือยอดที่รับรู้ไปแล้วห้ามตีราคาใหม่) ซึ่งทำให้คำถามเดิมที่เคยค้าง ("เอาอัตราไหน
มาใช้") หายไปเอง

**ตรวจแล้ว**: 14/14 test ผ่านในโมดูล (เพิ่ม 2 เคสใหม่: ไม่เตือนเมื่อสกุลเดียว, เตือนแต่ยังสร้างได้เมื่อ
คร่อมสกุล) · eslint 0/0 · `nx build finance-bc` + boot จริงผ่าน (route `/billing-notes/*` ครบ)

---

### DEBIT_NOTE ฝั่งซื้อ — ทบทวนอีกรอบ ✅ **ยืนยันจงใจไม่ทำ 2026-09-03**

สำรวจโค้ดจริงก่อนตัดสินใจ (agent แยกต่างหาก) — เหตุผลเดิมใน docblock ของ `APInvoiceDocumentType`
ยังยืนอยู่และแข็งกว่าที่บันทึกไว้: เคสกลับข้าง (ผู้ขายเก็บเงินน้อยไปแล้วมาเก็บเพิ่ม) ไม่ถูกจำกัดด้วย
จำนวนบนใบเดิมหรือของที่เคลื่อนจริง เพราะมักเป็นการแก้ราคา จึงต้องมีเพดานของตัวเอง — ความไม่สมมาตร
ซื้อ↔ขาย (ฝั่งขายมี DEBIT_NOTE ฝั่งซื้อไม่มี) มีเอกสารรองรับใน srs-p5.html/api-workflow-guide.html
ทั้งคู่ ไม่ใช่ของที่หลุด

**ตัวบล็อกจริงคือบัญชี ไม่ใช่โค้ด**: GL ฝั่ง AP รองรับทิศทางที่ต้องใช้อยู่แล้ว (Dr สินค้าคงเหลือ/Dr
ภาษีซื้อ/Cr เจ้าหนี้ — path เดิมของ VENDOR_BILL) แต่สินค้าคงเหลือเป็น FIFO ต่อล็อตและต้นทุน snapshot
ไว้ตอนรับเข้า — ใบเพิ่มหนี้ที่มาถึงหลังของถูกขายไปแล้วจะ Dr สินค้าคงเหลือของสต็อกที่ไม่มีอยู่แล้ว
ยอดคงเหลือเพี้ยนถาวรและต้นทุนส่วนนั้นไม่มีทางไปถึง COGS ได้เลย (finance-bc แก้ `lots.import_cost`
ย้อนหลังไม่ได้ ข้าม BC และล็อตถูกใช้ไปแล้ว) — ต้องมี**บัญชีผลต่างราคาซื้อตัวใหม่ (5xxx)** ซึ่งเป็น
**การตัดสินใจผังบัญชี ไม่ใช่การเขียนโค้ด** และไม่มีคำตอบอยู่ที่ไหนในระบบเลย

**ตัวขับที่เจอจริง 1 อย่าง แต่คนละเรื่องกับที่ docblock พูด**: ตอนโพสต์ GL เข้างวดที่ปิดแล้ว ระบบขึ้น
ข้อความให้ "แก้ด้วยใบลด/เพิ่มหนี้ในงวดปัจจุบัน" — ฝั่งขายทำได้ทั้งสองครึ่ง ฝั่งซื้อทำได้แค่ครึ่งลดหนี้
เท่านั้น การแก้ฝั่งซื้อที่ต้อง**เพิ่ม**หนี้ในงวดที่ปิดแล้ววันนี้ไม่มีทางออกที่ถูกกฎเลย — แต่ตัวขับนี้
ต้องการใบเพิ่มหนี้เพื่อ**แก้งวด** ซึ่งเพดานที่เหมาะจะคนละแบบกับใบเพิ่มหนี้เพื่อ**แก้ราคา** ที่ docblock
พูดถึง ไม่ควรรวมเป็นงานเดียวถ้าจะทำ

**ค้นทั้ง repo แล้วไม่มีตัวขับอื่นเลย** — ไม่มี TODO ไม่มี FIXME และยังไม่มีรายงาน ภ.พ.30 อยู่เลย (P6
ยังไม่ได้ทำ) จึงไม่มีปลายทางที่จะพังหรือได้ประโยชน์จากการมี DEBIT_NOTE ฝั่งซื้อตอนนี้

**สิ่งที่ทำจริง**: แก้ error message ที่ `general-ledger.service.ts:188` (ดู §"บั๊กที่แก้ระหว่างทาง"
ด้านบน ข้อ 3) — เลิกสัญญาว่าฝั่งซื้อมี debit note · เอกสารเหตุผล/บั๊กช่องว่างงวดปิดบันทึกไว้ในหัวข้อนี้
ของ HANDOFF แล้ว (ไม่ต้องมี rulebox แยกใน srs-p5.html เพราะ docblock เดิมยังตรงและไม่มีอะไรเปลี่ยน)

**ถ้าจะทำ A ในอนาคต** ลำดับที่ถูกคือ (1) ตัดสินใจบัญชีผลต่างราคาซื้อ → (2) ตัดสินใจว่าบรรทัดที่ไม่มี
จำนวนหน้าตาแบบไหน (ทุกบรรทัด AP วันนี้ผูกกับ `grn_item_id` เสมอ) → (3) เลือกเพดาน — **ราคา PO เป็น
เพดานที่แนะนำ** เพราะเป็นราคาที่ตกลงกันไว้จริง และ RPC ที่ต้องใช้มีอยู่แล้ว
(`PurchaseOrderResources.GetPurchaseOrderById` คืน PO พร้อม `items.unit_cost` ครบ ไม่ต้องเพิ่ม RPC
ใหม่ฝั่ง supplier-bc แค่เพิ่ม proxy service ใหม่ฝั่ง finance-bc)

---

### seed — ตรวจซ้ำ ✅ **เสร็จแล้ว 2026-09-03 (ไม่ต้องแก้โค้ดเลย)**

งานนี้ค้างมาหลาย session เพราะกลัวว่า `truncates:` ในแต่ละ seeder จะไม่ครบหลังเพิ่มตารางใหม่
— ตรวจแล้ว **ครบทุกตัว ไม่มีอะไรต้องแก้** แยกเป็น 3 ส่วน:

1. **`truncates:` ครบ (static audit — ไม่แตะ DB)** — เทียบตารางที่ seeder แต่ละตัว *เขียน* กับที่
   *ประกาศ* ใน `truncates:` ตรงกันทั้ง 15 ตัว รวม 2 ตัวที่เขียนหลายตาราง
   (`item-attributes` → `item_attribute_values`+`item_attributes`, `products` →
   `item_variant_attributes`+`products`) ซึ่งเรียง child→parent ถูกต้องด้วย
2. **ตารางใหม่ไม่ทำให้พัง เพราะกลไกไม่ได้พึ่ง `truncates:` อยู่แล้ว** — `findExternalDependents()`
   ใน `seed-runner.ts` **ค้น FK จาก `pg_constraint` ตอน runtime** แล้ว **ปฏิเสธ (throw)** ถ้าตาราง
   นอกชุด seed มีแถวอ้างอิงอยู่ · ตารางธุรกรรมใหม่ (`sales_return_receipts`, `purchase_returns`, …)
   จึงถูกจับได้เองโดยไม่ต้องมาเติม `truncates:` มือ — ที่ต้อง maintain มือคือ *ตารางที่ seeder
   เขียนเอง* เท่านั้น (ข้อ 1)
3. **`npm run seed -- --dry-run` → 15/15 seeders ok** กับ schema จริงตอนนี้ (ปลอดภัย: seeder เช็ค
   `context.is_dry_run` แล้ว `continue` ก่อนเขียน และ runner ไม่ truncate เมื่อ dry-run) ·
   `settings` singleton (`stock_settings`, `supplier_settings`) จงใจไม่ seed เพราะสร้างเองผ่าน
   `getOrCreate()` · `uoms` มาจาก migration `SeedInventoryUoms` และ `resolveUomIds()` throw
   พร้อมข้อความชี้ migration ให้เลยถ้าขาด

**สิ่งเดียวที่เจอและแก้**: doc drift — README ของ seed ลิสต์ seeder แค่ 14 ตัว (ตกตาราง
`barcodes` ที่เป็นตัวที่ 15) และ root `CLAUDE.md` ยังเขียน 13 ตัว · แก้ทั้งคู่ให้ตรงกับ
`SEEDERS[]` จริง (commit `aa4cdec`) ยืนยันด้วย `npm run seed -- --list`

**ส่วนที่ข้าม (ผู้ใช้ตัดสินใจ)**: `--fresh --yes` บน scratch DB — ต้องสร้าง DB ใหม่บนเซิร์ฟเวอร์
LAN ที่ dev/prod ใช้ร่วมกัน (`172.16.0.x`) และถ้า env override พลาดจะ TRUNCATE master data จริง
ทั้งที่ได้ค่าเพิ่มแค่การพิสูจน์ลำดับ TRUNCATE บน DB ว่างเปล่า ซึ่งข้อ 2 มี safety net คุมอยู่แล้ว

---

### audit log กลาง — ขอบเขต "เริ่มเล็ก" ✅ **เสร็จแล้ว 2026-09-03**

ถามผู้ใช้ก่อนเริ่มว่าขอบเขตแบบไหน (3 ตัวเลือก: เริ่มเล็ก / กลาง-ใช้ pattern ร่วม / ใหญ่-audit-bc
ใหม่) — เลือก **เริ่มเล็ก**: แค่เปิดหน้า UI + API ให้ 2 ตารางที่มีอยู่แล้ว
(`role_policy_audit_logs`, `user_role_audit_logs` — เขียนมาตั้งแต่ก่อนหน้านี้แต่ไม่เคยมีใครอ่านได้
เลย) ไม่แตะ schema ไม่สร้าง BC ใหม่ ไม่ทำ pattern กลางข้าม BC

**Backend (iam-bc) — 2 resource read-only ใหม่ ในโมดูลที่มี repository อยู่แล้ว:**
- `RolePolicyAuditLogsService`/`RolePolicyAuditLogsController` (`GET /role-policy-audit-logs`,
  permission `role_policy_audit_log:view`) เพิ่มเข้า `RolesModule` ที่มีเดิม
- `UserRoleAuditLogsService`/`UserRoleAuditLogsController` (`GET /user-role-audit-logs`,
  permission `user_role_audit_log:view`) เพิ่มเข้า `UsersModule` ที่มีเดิม
- ทั้งคู่ตาม pattern `LedgerEntriesController`/`LoginHistoriesController` — read-only, มีแค่
  `findPaginated` ไม่มี `findOne` (ไม่มีอะไรน่า deep-link ไปดูทีละแถว), DTO create/update ว่างเปล่า
  (`BaseServiceOperations` ต้องการ type param แม้จะไม่มี route จริง)
- **บั๊กที่เจอจาก real boot check** (jest ผ่านแต่ build จริง fail): `RolePolicyAuditAction`/
  `UserRoleAuditAction` เป็น `type` alias ใช้เป็น property type บน response DTO ที่มี
  `emitDecoratorMetadata` — ต้อง `import type` ไม่งั้น TS1272 ("A type referenced in a decorated
  signature must be imported with 'import type'")

**Admin Console (iam-bc EJS) — เพิ่มเข้าหน้า `Audit Logs` เดิมแทนที่จะแยกหน้าใหม่:**
หน้าเดิม (`/views/audit-logs`) โชว์แค่ `login_histories` (auth-bc) ทั้งที่ตั้งชื่อ "Audit Logs"
มาตลอด — เปลี่ยนเป็น 3 แท็บด้วย `.um-page-tabs` (component เดียวกับที่
`print-templates/form.ejs` ใช้แยก "รายละเอียด"/"รายงาน"): เข้าใช้งาน (login, เดิม) /
บทบาท↔Policy (ใหม่) / ผู้ใช้↔บทบาท (ใหม่) — โหลดทั้ง 3 แท็บพร้อมกันตอนเปิดหน้า (ตารางเล็ก ไม่ใช่
transactional data จึงไม่ต้อง lazy-load) แท็บสลับแค่ toggle `.hidden` ไม่ fetch ซ้ำ ·
`role_id`/`policy_id`/`user_id` โชว์เป็น raw UUID (ไม่ join หา name — เป็น field ที่ไม่มี FK จริง
โดยตั้งใจ เพื่อให้ audit trail อยู่รอดแม้ role/policy/user ต้นทางถูกลบไปแล้ว; join จริงต้องรวม
soft-deleted ด้วย `withDeleted()` — ทิ้งไว้เป็นงานต่อยอดถ้าจำเป็นจริง ไม่ทำตอนนี้เพราะเกินขอบเขต
"เริ่มเล็ก")

**permission ใหม่**: `role_policy_audit_log:view`, `user_role_audit_log:view` — sync เข้า
`erp_iam` แล้ว **และเขียน grant migration ไปพร้อมกันในรอบเดียว** (ไม่ใช่ทำทีหลังเหมือน P4 #12 —
เรียนจากบั๊กที่เจอตอน E2E ของ P4 #12 ว่า `permissions:sync` ไม่เคย grant ให้ policy ไหนใช้ได้จริง)
— `1788425651764-GrantAuditLogPermissionsToMockPolicies.ts` (`erp_iam`, mirror
`GrantPeriodPermissionsToMockPolicies`) รันแล้วบน DB จริง

**ตรวจแล้ว**: 1525/1525 test ผ่าน (ไม่เพิ่ม — ทั้งสอง resource เป็น thin wrapper รอบ
`BaseServiceOperations`/`BaseControllerOperations` เหมือน `LedgerEntriesController` ซึ่งไม่มี spec
ของตัวเองเช่นกัน) · eslint 0/0 ทั้ง repo (ts + vanilla JS หน้า admin) · `nx build iam` build จริง
ผ่าน (หลังแก้ TS1272) · เสิร์ฟหน้าจริงบน port ทดสอบแล้วเช็ค HTML ที่ render ออกมา (tag-balance ผ่าน,
element id ทั้ง 3 แท็บครบ) และ bundle.js ที่ esbuild ปั้นออกมา syntax ผ่าน `node --check` ·
`migration:run:iam` สำเร็จบน DB จริงแล้ว verify `migration:generate:iam` = `No changes`

**commit `92da11d` + push + deploy สำเร็จแล้ว** · **E2E บน production จริง
(`erp-api.example.com`) ผ่านตั้งแต่รอบแรก** — ต่างจาก P4 #12 ที่เจอ 403 รอบแรกเพราะลืม grant
migration, รอบนี้เขียน grant migration ไปพร้อมกันตั้งแต่แรกจึงไม่เจอปัญหาเดิมซ้ำ: login จริงด้วย
superadmin → `GET /role-policy-audit-logs` ได้ `200` พร้อมข้อมูลจริง 10 แถว →
`GET /user-role-audit-logs` ได้ `200` พร้อมข้อมูลจริง 5 แถว → หน้า
`/iam/v1/views/audit-logs` โหลดได้ `200` มีทั้ง 3 แท็บ (`auditTab-login`,
`auditTab-role-policy`, `auditTab-user-role`) → `bundle.js` โหลดได้ `200`

---

## 3 · คำสั่งที่ใช้จริง (ไม่ตรงกับที่เดาจาก package.json)

เสียเวลาไปกับเรื่องพวกนี้มาแล้ว จดไว้:

```bash
# เทสต์ — ต้องมี NODE_ENV ไม่งั้น config validation ตาย
#   [Error: Config validation error: "NODE_ENV" must be one of [local, dev, staging, prod]]
NODE_ENV=local npx jest                        # ทั้งหมด
NODE_ENV=local npx jest apps/finance-bc/test/unit
# ไม่มี script test:unit:<bc> · jest --config apps/<bc>/test/jest-unit.json ใช้ไม่ได้

# migration — ชื่อส่งผ่าน env ไม่ใช่ --name
npm_config_name=MyMigrationName npm run migration:generate:finance
npm run migration:run:finance
npm_config_name=Check npm run migration:generate:finance   # "No changes" = ไม่มี drift
# bc ที่ใช้ได้: sales supplier finance inventory iam auth

# หลังเพิ่ม/แก้ @RequirePermission ต้อง sync ก่อน แล้วค่อยเขียน grant migration
npm run permissions:sync

# frontend asset ของ iam (esbuild) — ต้องรันเองหลังแก้ไฟล์ใน apps/iam/public
npm run build:assets:iam

# ตรวจว่า route map จริง / DI resolve จริง (คุ้มมาก เจอบั๊กที่เทสต์จับไม่ได้)
NODE_ENV=local npx nest start <bc>        # แล้ว grep "Mapped {" ใน log

# render-check เอกสาร (บังคับตาม docs/plan-erp/CLAUDE.md)
# ⚠️ ใช้ 15000 ไม่ใช่ 9000 — ไฟล์ใหญ่ (srs-p4/p5 ~1MB) render ไม่ทันที่ 9000
#    แล้ว grep เนื้อหาที่เพิ่งเพิ่มจะไม่เจอ ทั้งที่ HTML ถูกต้อง (หลงคิดว่าพังได้ง่ายมาก)
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --disable-gpu --virtual-time-budget=15000 \
  --dump-dom "file://$PWD/<file>.html" > /tmp/out.txt
grep -c 'Syntax error in text' /tmp/out.txt     # 0 = mermaid ผ่าน
grep -c '<ข้อความที่เพิ่งเพิ่ม>' /tmp/out.txt   # ยืนยันว่าเนื้อหาใหม่ render จริง
```

### บน app server (ssh app-server → ubuntu-poc, DEPLOY_DIR=/root/erp-api)

```bash
# ⚠️ pm2/node ไม่อยู่ใน PATH ของ non-interactive ssh shell ต้อง export เอง
ssh app-server 'export PATH="$HOME/.local/share/pnpm/bin:$HOME/.nvm/versions/node/v24.18.0/bin:$PATH"
  cd /root/erp-api && pm2 reload iam --update-env && pm2 describe iam'
# *_PUBLIC_URL / ค่า config อื่นอ่านตอน bootstrap → แก้ .env แล้วต้อง reload เสมอ

# .env บนเครื่องถูกเขียนทับจาก GitHub Environment secret ทุก deploy → sync ขึ้นด้วย
ssh app-server 'cat /root/erp-api/.env' | gh secret set ENV_FILE --env production  --repo iotechsoft-company/erp-api
ssh app-server 'cat /root/erp-api/.env' | gh secret set ENV_FILE --env development --repo iotechsoft-company/erp-api
# pipe ตรงแบบนี้เพื่อไม่ให้ credential โผล่ใน output · แก้ไฟล์บนเครื่องก่อน แล้วค่อย sync เสมอ
# sync ล่าสุด 2026-09-20 (181 บรรทัด / 8,038 bytes · sha256 6548c06b…) — ไม่ได้เปลี่ยนค่าไหน
# แค่ทำให้ secret ตรงกับไฟล์บนเครื่อง · ก่อนหน้า 2026-09-09 (storage endpoint) และ 2026-09-02 (174/7,513)

# ตรวจว่า secret มีอยู่จริงไหม (ได้แค่ชื่อ + updated_at — อ่านค่ากลับไม่ได้)
gh secret list --env production --repo iotechsoft-company/erp-api

# ดูว่า deploy รอบล่าสุด scope อะไร (docs-only ควรได้ deploy=false, job ถูก skip)
gh run list --workflow=deploy.yml --limit 3
gh run view <run-id> --log | grep -oE "deploy=(true|false)|reason=[^\r]*"
```

### E2E ยิงผ่าน domain จริง

```bash
# login (username/password ไม่ใช่ email) → ได้ access_token อายุ 8 ชม.
curl -s -X POST https://erp-api.<domain>/auth/v1/auth/login \
  -H 'content-type: application/json' -d '{"username":"<user>","password":"<pass>"}'
# guard รับทั้ง `Authorization: Bearer <token>` และ cookie access_token
# mutating request แนบ x-csrf-token (ค่าจาก login response) ไปด้วยได้ ปลอดภัยกว่า
```

---

## 4 · กับดักที่เจอมาแล้ว — อย่าเหยียบซ้ำ

1. **`migration:generate` เคยจะ `DROP COLUMN "submitted_by"`** (ข้อมูลจริง) เพราะ patch แทรก
   คอลัมน์ใหม่คั่นระหว่าง `@Column()` เดิมกับชื่อ property ทำให้ decorator ผูกผิดตัว →
   **อ่าน SQL ที่ generate ออกมาทุกครั้งก่อนรัน** ตามที่ `CLAUDE.md` สั่ง
2. **แก้ไฟล์ด้วย python ต้องอ่านเข้าตัวแปรก่อนเขียน** — `open(p,'w').write(open(p).read()...)`
   ตัดไฟล์เป็นศูนย์ก่อนอ่าน (เคยทำ entity หายไปทั้งไฟล์)
3. **`??` กับค่า `null` ที่มีความหมาย** — เคยเขียน `options.returnedQty ?? {}` ใน test harness
   ทำให้ `null` (= "RPC ล้ม") ยุบเป็น `{}` (= "ไม่มีของคืน") ซึ่งคือความต่างที่โค้ดจริงตัดสินจากมัน
   → เทสต์ผ่านด้วยเหตุผลผิด · ใช้ `!== undefined` เมื่อ `null` มีความหมาย
4. **mermaid ใน `.html` พังง่าย** — เคยแทรกคอลัมน์ก่อน comment เดิมทำให้บรรทัดมี 2 quoted string
   แล้วไดอะแกรมพังทั้งอัน (HTML ยัง parse ผ่าน จับได้จาก render-check เท่านั้น)
5. **เพิ่ม parameter ใน constructor ของ service = spec ทุกตัวที่ new มันพัง**
   (`Cannot read properties of undefined (reading 'tableName')`) ต้องไปเติม mock ในตำแหน่งที่ถูก
6. **enum ใหม่ใน `DomainEvent` ต้องเพิ่มใน `DOMAIN_EVENT_ROUTING` ด้วย** ไม่งั้น tsc ตาย
   (`Record<DomainEvent, …>` บังคับให้ครบ)
7. **(จาก C3) `migration:generate` เขียน `ADD "col" ... NOT NULL` โดยไม่มี DEFAULT** สำหรับคอลัมน์
   `timestamptz` ที่ entity ประกาศ non-null — **พังทันที**ถ้าตารางมีแถวอยู่ ต้องแก้เป็น add nullable →
   `UPDATE` backfill → `SET NOT NULL` เอง · และคอลัมน์ที่ generator ใส่ `DEFAULT 0` ให้ ถ้ามันควรมีค่า
   *อนุมานจากคอลัมน์อื่น* (เช่น `raw_*` ของแถว THB เดิม = คอลัมน์ THB เพราะ rate เป็น 1) ต้อง backfill
   **ก่อน**บรรทัด `ADD CONSTRAINT` ไม่งั้น CHECK ที่บังคับ `> 0` fail บนแถวเดิมทุกแถว —
   ทั้งสองอย่างคือเหตุผลที่ `CLAUDE.md` สั่งอ่าน SQL ที่ generate ทุกครั้ง ไม่ใช่แค่กัน `DROP COLUMN`
8. **(จาก currency enum) `migration:generate` แปลงชนิดคอลัมน์ด้วย `DROP COLUMN` + `ADD COLUMN`**
   ซึ่ง**ล้างค่าที่เก็บอยู่ทุกแถว** (กลายเป็น default หรือ NULL) — ต้องเขียนมือเป็น
   `ALTER COLUMN ... TYPE ... USING col::text::<enum>` · รอบนี้ถ้ารันตามที่ generate มา
   `suppliers.billing_currency` 14 แถวจะกลายเป็น NULL และ `receipts.currency` 7 แถวถูก reset
   (ตรวจด้วยการ query จริงหลังรัน ไม่ใช่เดา) · ถ้าค่าเดิมอาจมีตัวพิมพ์เล็ก ให้ `UPPER(TRIM(...))`
   ก่อน cast (lossless) แต่**อย่า** `NULL` ค่าที่ยัง cast ไม่ผ่าน — ปล่อยให้ migration ล้มดังๆ ดีกว่าทิ้งข้อมูลที่คนพิมพ์มาจริง
9. **(จาก C3) ถ้าจะเทียบเงินสองยอดที่คิดจาก "อัตราคนละตัว" ให้หยุดคิดก่อน** — bug ที่แพงที่สุดของ C3
   คือการเผลอเทียบยอด THB ของใบจ่าย (อัตราวันจ่าย) กับยอด THB ของใบกำกับ (อัตราวันออกใบ) ·
   invariant ทุกตัวที่เทียบ *ใบจ่าย ↔ เอกสาร* ต้องอยู่ฝั่ง `raw_*` และทุกตัวที่เทียบ *เอกสาร ↔ เอกสารเดียวกัน*
   (outstanding, เพดาน WHT) อยู่ฝั่ง THB ได้ เพราะทุกแถวที่ตัดใบเดียวกันใช้อัตราเดียวกัน
10. **(จาก 2026-09-02) dev บนเครื่องกับ production ใช้ Postgres ตัวเดียวกัน** — `.env` ทั้งสองฝั่งชี้ไป
    pgpool ตัวเดียวกัน · แปลว่า `npm run migration:run:<bc>` ที่รันตอน implement **ลง production ไปแล้ว**
    ตั้งแต่ตอนนั้น ไม่ใช่ตอน deploy · deploy จึงรายงาน `No migrations are pending` ซึ่ง**ถูกต้อง ไม่ใช่บั๊ก** ·
    ผลข้างเคียงที่ต้องระวัง: migration ที่ยังไม่อยากให้ขึ้น prod ห้ามรัน local, และการ query ตรวจข้อมูล
    ก็คือการแตะข้อมูลจริง — ทดสอบอะไรให้ cleanup ทุกครั้ง
11. **(จาก 2026-09-02) `.env` บนเครื่องถูกเขียนทับทุก deploy** จาก GitHub Environment secret `ENV_FILE`
    (step "Sync .env from GitHub Environment secret" ใน `deploy.yml`) — แก้ไฟล์บนเครื่องอย่างเดียว
    **หายเงียบ**ตอน deploy รอบถัดไป แล้วบั๊กกลับมาโดยไม่มีใครแตะโค้ด · อ่านค่า secret กลับไม่ได้ด้วย
    ลำดับที่ถูกจึงเป็น **แก้ `.env` บนเครื่อง → `pm2 reload` → sync ขึ้น secret ทั้ง 2 environment**
    · **(เพิ่ม 2026-09-20)** comment ใน `deploy.yml` เหนือ step นั้น *ยังเขียนว่า* `secrets.ENV_FILE`
    "does not exist yet in either GitHub Environment" ซึ่ง**ผิดมาตั้งแต่ 2026-09-02** และหลอกเซสชันวันนี้
    ให้สรุปว่าการตั้ง secret คือการพลิก step จาก dormant เป็น live (จริงๆ คือ re-sync ทับของเดิม) ·
    แก้ comment แล้วในวันเดียวกัน — บทเรียนคือ **`gh secret list` โชว์แค่ `updated_at` ไม่บอกว่ามีมาก่อนไหม**
    ดังนั้นห้ามอ่าน timestamp ของตัวเองแล้วสรุปว่า secret เพิ่งเกิด · และ secret อ่านกลับไม่ได้ แปลว่า
    การ sync ทับ **พิสูจน์ไม่ได้ว่าของเดิมมีบรรทัดไหนที่ไฟล์บนเครื่องไม่มี** — ยิ่งต้องรักษาลำดับข้างบน
12. **(จาก 2026-09-02) route ของแต่ละ resource ไม่ได้ใช้ verb เดียวกันหมด** — `customers` update เป็น
    `PUT /customers/:id` (ไม่ใช่ `PATCH`) ขณะที่ `finance-settings` เป็น `PATCH` และ
    `sales-settings`/`supplier-settings` เป็น `PUT` · ยิงผิด verb ได้ **404 `Cannot PATCH …`** ซึ่ง
    หน้าตาเหมือน "ไม่มี resource นี้" ทั้งที่มีอยู่ — เปิด controller ดูก่อนเสมอ อย่าเดาจาก REST convention
13. **(จาก 2026-09-06, gl-accounts) `TransformInterceptor`'s bare-array branch ไม่เคยใส่ `status`
    เข้า envelope** — `createSuccessCollectionResponse()` ไม่มี default เหมือนฝั่ง paginated
    (`createPaginatedResponse` มี) จึง endpoint ไหนก็ตามที่คืน `Promise<Entity[]>` เปล่าๆ (ไม่มี
    pagination) ผ่าน `@ResourceType()` จะได้ envelope ที่ไม่มี `status.code` เลย — บั๊กแฝงอยู่ตั้งแต่
    วันแรกของ `TransformInterceptor` ไม่มี endpoint ไหนเคยคืน bare array มาก่อนจนกระทั่ง
    `GET /gl-accounts/tree` เป็นตัวแรก แก้แล้วใน `libs/common` (`transform-interceptor.util.ts`)
    พร้อม regression test 5 เคสครอบทั้ง 4 shape — ถ้าจะเขียน endpoint ใหม่ที่คืน array เปล่าๆ
    (ไม่ paginate) ตรวจ response จริงว่ามี `status` เสมอ อย่าเชื่อแค่ shape ถูก
14. **(จาก 2026-09-08, tax_configs) constraint ที่ผิดทำให้ดีไซน์ทั้งชุด "ไปไม่ถึง" ได้ โดย unit test
    เขียวหมด** — `tax_configs` มี `UNIQUE (code)` ขณะที่ service ข้างบนเขียนรองรับหลายแถวต่อ code ไว้ครบ
    (`assertNoOverlappingPeriod()` + `resolveEffectiveRate()` ที่ handle หลาย candidate) โค้ดนั้นเป็น
    dead code มาตลอดโดยไม่มีใครรู้ เพราะ**เทสที่ mock repository ไม่เคยเจอ constraint จริง** — mock ยอมให้
    "insert" แถวที่ Postgres จะตีตก ทำให้เทสยืนยันตรรกะที่รันไม่ได้จริง บทเรียน: ถ้าฟีเจอร์พึ่ง invariant
    ระดับ DB (unique/CHECK/FK/partial index) **มันต้องมี smoke ที่ยิงของจริง** ไม่ใช่แค่ unit test —
    และเวลาอ่าน service ที่มี guard ซับซ้อน ให้ไปดู migration ด้วยว่า schema อนุญาตให้ guard นั้นทำงานจริงไหม
15. **(จาก 2026-09-08) `verify --steps=smoke` ไม่ build ให้** — สตาร์ทจาก `dist/` ที่มีอยู่ route ใหม่จะได้
    `404 Cannot POST /…` และ handler ที่แก้จะรันโค้ดเก่าเงียบๆ ใช้ `--steps=build,smoke` เสมอเมื่อแตะ source
16. **(จาก 2026-09-08) smoke ที่ข้าม BC ได้ 503 ซึ่งอ่านเหมือน regression ของ BC ที่กำลังเทส** — runner
    สตาร์ทแค่ `auth`+`iam`+BC เป้าหมาย ประกาศ `needs: ['report-bc']` ในไฟล์ smoke แล้ว runner จะสตาร์ทให้
    (อย่าไปแก้ด้วยการจำ `--with=` เพราะช่วยได้แค่คนที่รู้อยู่แล้วว่าต้องใส่)
17. **(จาก 2026-09-11, low_stocks) read model ที่ป้อนด้วย cron อย่างเดียว "ว่าง" ไม่ใช่หลักฐานอะไรเลย** —
    `GET /low-stocks` ตอบ 200 + array ว่างเหมือนกันทั้งตอนที่ไม่มีสินค้าต่ำสต็อก และตอนที่ ingest พังทุกคืน
    (พังจริงมา 5 คืนโดยไม่มีใครเห็น) · เวลาจะสรุปว่า "ยังไม่มีข้อมูล" ต้องไล่ **3 ชั้น**: log ฝั่งยิง
    (`[Reorder Alert] Scanned N ...`), log ฝั่งรับ (`[LowStock] Received ...`) และ **error log ของ consumer**
    — ชั้นที่ 3 คือชั้นที่บอกความจริง · และ **conflict target ของ upsert ต้องเท่ากับ grain ของแถวที่ event
    ส่งมา**: `low_stocks` unique ที่ `product_id` เดี่ยวขณะที่สแกนส่งมาต่อ (สินค้า, คลัง) → Postgres ตี
    `21000 ON CONFLICT DO UPDATE command cannot affect row a second time` ทิ้ง **ทั้ง statement** ไม่ใช่แค่
    แถวซ้ำ (114 แถว/70 สินค้า หายทั้งคืน) · unit test ที่ mock repository มองไม่เห็น (เหมือนกับดัก #14)
18. **(จาก 2026-09-12) deploy ที่ขึ้น ❌ อาจ reload สำเร็จไปแล้วทั้งหมด — เช็คเครื่องก่อนสั่ง deploy ซ้ำ** —
    workflow จบด้วย `Connection to *** closed by remote host / client_loop: send disconnect: Broken pipe`
    → `exit 255` ตอนกำลัง reload ตัวสุดท้าย (report-bc) · แต่ `pm2 jlist` บนเครื่องแสดงว่า **ทุก process
    reload ครบ** และ `Mapped {/finance-bc/v1/vat-returns/print, POST}` ขึ้นใน log ของทั้งสอง worker
    เรียบร้อย — ssh หลุดตอนกำลังพิมพ์บรรทัดสุดท้ายเท่านั้น · ลำดับที่ถูก: `ssh app-server pm2 jlist` +
    grep route ใน `~/.pm2/logs/<app>-out-*.log` ก่อน แล้วค่อยตัดสินใจ (`gh run rerun <id> --failed`
    ปลอดภัยเพราะ deploy เป็น idempotent แต่การ "แก้" อย่างอื่นโดยเดาว่ายังไม่ได้ deploy คือทางที่พัง)
19. **(จาก 2026-09-18) feature ที่ลืม grant migration = 403 ทุกคน รวมทั้ง superadmin — และ unit/e2e
    มองไม่เห็นเลย** — `supplier_group:*` + `item_supplier:*` มี `@RequirePermission()` ครบและมีแถวใน
    `permissions` (sync สร้างให้) แต่ไม่มี `statement_actions` ชี้มาเลยตั้งแต่วันแรก · **มีแถวใน catalog
    ไม่ได้แปลว่าใช้ได้** และไม่มี bypass ให้ superadmin · query ตรวจทั้งระบบได้ในบรรทัดเดียว: api-plane
    permission ที่ `NOT EXISTS` ใน `statement_actions` ของ `POL_SUPERADMIN_FULL_ACCESS` — รันทุกครั้งที่
    เพิ่ม resource ใหม่ · กันซ้ำด้วย smoke ที่ยิง endpoint จริง (ดู `supplier-groups.smoke.mjs`) เพราะ
    unit test กับ module e2e mock service layer ทั้งคู่ ไม่เคยเรียก `PermissionGuard` จริง
20. **(จาก 2026-09-18) `statement_actions` ที่ผิด plane ทำให้ policy นั้น "บันทึกไม่ได้ตลอดกาล"** —
    หน้า Policy admin โหลด statement เดิมมาแล้ว PUT กลับทั้งก้อน แถวที่ค้างมาก่อนยุค
    `assertPermissionsUsable()` จึงถูกส่งซ้ำและโดน validation ตีกลับทุกครั้ง
    (`... อยู่ในระนาบ (plane) "api" จึงใช้กับ statement ระนาบ "ui" ไม่ได้`) — operator ลบมันจาก UI ไม่ได้
    เพราะ UI เซฟไม่ผ่านตั้งแต่แรก · บทเรียนกว้างกว่านั้น: **validation ใหม่ที่เพิ่มทีหลัง ต้องมาคู่กับ
    migration ที่เก็บกวาดแถวเดิมที่มันจะปฏิเสธ** ไม่งั้นข้อมูลเก่ากลายเป็นกำแพงเงียบใน UI ที่อ่าน-แก้-เขียนกลับ
21. **(จาก 2026-10-23) อ่านทันทีหลัง write ของอีก service ได้แถวเก่า — ไม่ใช่บั๊ก แต่ smoke ต้องรอ** —
    smoke POS บนโดเมนจริง void บิลแล้ว `GET /receipts/{id}` ทันที ได้ `ISSUED` ทั้งที่ finance-bc
    void + commit ก่อนตอบ RPC แล้ว (`voided_at` ใน DB ช้ากว่าการอ่าน ~200ms) · สาเหตุ: pgpool
    `load_balance_mode = on` กระจาย SELECT ไป primary + standby **async** 2 ตัว (`synchronous_standby_names = ''`)
    และ `disable_load_balance_on_write='always'` ปักหมุดเฉพาะ connection ที่ write — connection ใหม่มีโอกาส
    2/3 ตกไป standby ที่ยัง replay ไม่ทัน · เป็น Known Gap ที่เขียนไว้แล้วใน
    `postgresql-pgpool-cluster-guide.html` · `delay_threshold = 0` + `sr_check_period = 5s` จับ lag
    ระดับ ms ไม่ได้อยู่แล้ว · **smoke ที่อ่านต่อจาก write ข้าม service ต้องรอสถานะ (`eventually()` ใน
    `pos-sales.smoke.mjs`) ไม่ใช่สมมติว่าเห็นทันที** · FE ก็เจอแบบเดียวกันถ้า GET ซ้ำทันทีหลัง action —
    ให้ใช้ response ของ action นั้นเอง · ถ้าต้องการ read-your-writes ข้าม connection จริง ต้องเป็นการตัดสินใจ
    ระดับ infra (เช่น `synchronous_commit = remote_apply` + `synchronous_standby_names`) ซึ่งแลกกับ
    latency และความพร้อมใช้งานของการเขียน · smoke ที่ล้มกลางทางเคยทิ้งบิล POS `COMPLETED` (ตัดสต็อก +
    ออกใบกำกับแล้ว) ค้างไว้ — ตอนนี้ `run()` void ทุกบิลที่สร้างใน `finally`
    **ผลกระทบจริงบน production (2026-11-18, BE-12b ภาคต่อ):** ใบ A4 ฉบับแรกหลัง convert ออกโดยไม่มีส่วน "ชำระโดย" —
    RPC `salesBc.posSale.findPaymentsByReceipt` ของ sales-bc อ่านผ่าน connection ที่ตกไป standby จึงคืน `pos_sale_id: null`
    แล้ว finance-bc ตีความว่าไม่ใช่บิลหน้าร้าน · แก้ที่ finance-bc: ถามซ้ำ (3 ครั้ง ห่าง 200 ms) ก่อนเชื่อ "ไม่มีบิล" —
    ดูรายการ BE-12b ภาคต่อ ใน §1 และข้อ 25 ด้านล่าง
    **ส่วนที่เป็นบัคในโค้ด แก้แล้ว 2026-12-03:** การ update ผ่าน base (`_updateEntity`) เคยอ่านแถวด้วย `Repository.preload()` ซึ่งหลุดออกนอก
    transaction (TypeORM อ่านผ่าน `connection.manager`) จึงโดนกลไกเดียวกันแม้อยู่ใน service เดียว — PUT ทันทีหลัง POST ได้ 404 ถึง 18/25 ครั้งบนโดเมนจริง ·
    ตอนนี้อ่านด้วย `findOneBy` บน repository ของ transaction · **ห้ามใช้ `preload()` ในโค้ดใหม่** (`.claude/rules/data-access.md`) ·
    การอ่านใน transaction หลัง write หรือหลัง volatile function (เช่น advisory lock) ไป primary เสมอ — ที่ยังเหลือคือการอ่านแบบ autocommit/ข้าม connection
    **อ่านแบบ autocommit ที่ต้องเห็นข้อมูลล่าสุดจริง ๆ (2026-12-04, #34):** `findByIdFromPrimary()` ของ base — SQL ขึ้นต้น `/* NO LOAD BALANCE */` ให้ pgpool ส่งไป primary · ใช้เฉพาะจุดที่ "ไม่พบ" เป็นบัคที่ผู้ใช้เห็น
    **`synchronous_commit` กลับเป็น `on` 2026-12-04 ทำให้หน้าต่างนี้แคบลงจากหลายร้อย ms เหลือระดับ ms:** `synchronous_commit = off` **ทำให้ standby เห็น commit ช้าลงด้วย** ไม่ใช่แค่เรื่องดิสก์ของ primary — walsender ส่งให้ standby เฉพาะ WAL ที่ flush ลงดิสก์แล้ว และเมื่อ commit ไม่รอ flush ก็ต้องรอ WAL writer (`wal_writer_delay` 200ms) · วัดบน cluster จริง 2026-12-04 (commit 50 ครั้งต่อโหมด ใช้ `SET LOCAL` เฉพาะ transaction ทดสอบ แล้วถาม standby ทั้งสองซ้ำจนเห็น): **`off` → เห็นใน p50 136ms · p95 271ms · max 358ms · เห็นตั้งแต่ถามครั้งแรกแค่ 18/50** · **`on` → เห็นตั้งแต่ถามครั้งแรก 50/50** (เวลาที่วัดได้ ~43ms คือ round-trip ของ query ผ่าน VPN) · ช่วง 200–350ms ของ 404 ที่ QA เจอใน #14 ตรงกับฝั่ง `off` · ปัญหา A ยังเหลือได้ (replication ยัง async) แต่หน้าต่างแคบลงจากหลายร้อย ms เหลือระดับ ms
    **ตัดสินใจระดับ infra (2026-12-04, #14 ปิด):** คง `load_balance_mode = on` — ไม่ปิด load balance · กติกาข้างบนยังใช้ทั้งหมด · เหตุผลและวิธีปิดถ้าวันหนึ่งต้องทำ: `HANDOFF-Infra-Durability-Replication.md` §5.3
    **ยอดที่ถูกตรึงก็โดนเหมือนกัน (2026-12-04, BE-63):** ไม่ใช่แค่ "ไม่พบ" — การอ่านที่ผลถูกบันทึกเป็นหลักฐาน (ยื่น ภ.พ.30 ตรึงยอดเดือน) ตกไป standby แล้วได้ยอดก่อนใบที่เพิ่งออก **บันทึกผิดถาวร** · query builder ที่รวมยอดใส่ `.comment(PRIMARY_READ_COMMENT)` + `getMany()` ไม่มี `take`/`skip` (มี `take` แล้ว TypeORM แตก statement) · ตรวจ SQL จริงด้วย `FINANCE_DB_LOGGING=true pnpm verify finance-bc` แล้ว grep ใน `logs/verify/` ว่าขึ้นต้น `/* NO LOAD BALANCE */`
    **RPC การชำระของบิล POS อ่านจาก primary แล้ว (2026-12-26, #33):** `findPaymentsByReceipt` ใช้ `.comment(PRIMARY_READ_COMMENT)` · **กลไกนี้ต้องการ `allow_sql_comments = off`** (default ของ pgpool 4.3): SELECT ที่ขึ้นต้นด้วย comment จะไม่ถูกกระจาย · ถ้าเปิดเป็น `on` pgpool จะข้าม comment แล้วกระจายตามปกติ · `BEGIN` ที่ยังไม่มี write ไม่ปักหมุดไป primary (วัดแล้วตก standby 27/40)
22. **(จาก 2026-11-02, #6) `total_qty` ของ `/stock-balances` ไม่ใช่ "ขายได้"** — นับ `available_qty` ของ
    **ทุกล็อตรวมที่หมดอายุแล้ว** (ส่วนนั้นแยกบอกใน `expired_qty`) แต่ `postIssue()` ข้ามล็อตหมดอายุทิ้ง
    (srs-p3 §06 "RULE · EXPIRY FILTER") · smoke POS 7 ตัวเลือกสินค้าด้วย `total_qty >= n` แล้วไปเจอสินค้าที่ทุกหน่วย
    หมดอายุ → 409 "Insufficient stock … available 0" แทนสถานะที่ตั้งใจทดสอบ ดูเหมือน regression ของ PR ที่กำลังรีวิว ·
    **จำนวนที่ขายได้จริง = `total_qty − expired_qty`** — smoke ใช้ `sellableQty(row)` จาก context
    (`scripts/lib/erp-client.mjs`) · FE ที่แสดง "ขายได้" ต้องลบ `expired_qty` เองเหมือนกัน
    (ยืนยันซ้ำ 2026-11-11: หน้าขายของ erp-frontend เคยโชว์ "ในคลัง: 5" แต่กดขายได้ 409 "available 0" เพราะ 5 หน่วยนั้นอยู่ในล็อตหมดอายุ — FE แก้เป็น `total_qty − expired_qty` แล้ว)
23. **(จาก 2026-11-02, PR #5) `pnpm verify <bc>` เคย lint แค่ตัว BC** — `nx lint <bc>` ไม่ไปถึง `libs/database`
    แต่ CI รัน `nx affected -t lint` ซึ่งไปถึง · migration ที่ใส่ `public async up` (ผิด
    `explicit-member-accessibility`) จึงผ่าน verify ทั้ง 3 BC แต่ CI แดง · ตอนนี้ขั้น lint ของ verify รัน
    `nx run-many -t lint` กับตัว BC **และทุก lib ที่มันพึ่ง** (`@lib/common`, `@lib/config`, `@lib/database`) ตาม
    `nx graph` · ทดสอบแล้วว่าใส่ `public` กลับเข้าไป lint ของ verify แดง
24. **(จาก 2026-11-11) `s=` รับ operator แค่ `> >= < <= != ieq cont starts ends in between` และ `filter` ที่เป็นวันต้องส่ง `timezone`** —
    `s={"so_number":{"$contL":"…"}}` ตอบ 400002 "Invalid search operator" (ใช้ `cont`) · `filter=document_date||$gte||2026-08-28`
    แบบวันล้วน ถ้าส่ง `timezone=Asia/Bangkok` ด้วย `$gte`/`$lte` จะครอบทั้งวันตามเวลาไทย (ลองบน dev แล้ว) — อย่าประกอบช่วงวันเองจาก client ·
    `GET /stock-balances` ไม่รับ `filter=` ใช้ query `product_id=` ตรงๆ · ถ้าต้องการช่วงวันแบบ calendar day ที่รับประกันได้ ให้ทำ endpoint
    ที่ใช้ `businessDayStart/End` เหมือน `/customers/{id}/bills` · (erp-frontend `getSalesOrdersApi` ยังส่ง `$contL` อยู่ — ใช้ไม่ได้จริง)
25. **(จาก 2026-11-18, BE-12b ภาคต่อ) คำตอบ "ไม่มี" จาก RPC ที่อ่านแถวที่เพิ่งถูกเขียนไม่ใช่ "ไม่ใช่ของฉัน"** —
    ผู้เรียกที่ตีความ `null`/"ไม่พบ" ของการอ่านข้าม service เป็นคำตัดสินจะพลาดเมื่ออ่านชนช่วง replication lag (Known Gap 21) ·
    ตัวอย่างจริง: finance-bc อ่านว่า receipt ไม่ใช่บิล POS แล้วพิมพ์ต้นฉบับโดยไม่มีส่วนชำระ · ทางที่ทำได้โดยไม่แตะ infra:
    ถามซ้ำแบบจำกัดรอบก่อนเชื่อคำตอบ "ไม่มี" **เฉพาะเมื่อข้อมูลฝั่งตัวเองยังบอกไม่ได้ว่าใช่หรือไม่** (ที่นี่ `delivery_note_id`
    พิสูจน์ได้ว่าไม่ใช่ counter sale จึงไม่รอ) · `sendWithContext` retry เรื่อง transport ให้อยู่แล้ว — retry นี้เป็นอีกเรื่อง
    (คำตอบที่ถูกต้องแต่เก่า) · ถ้าต้องอ่านค่าล่าสุดให้ใส่ `PRIMARY_READ_COMMENT` ที่ query ฝั่งเจ้าของข้อมูล (ทำแล้วที่นี่ 2026-12-26, #33) ·
    ใช้ได้เมื่อ `allow_sql_comments = off` เท่านั้น ดูข้อ 21
26. **(จาก 2026-11-17) `migration:generate` เปลี่ยน type คอลัมน์ = DROP + ADD — ข้อมูลหายทั้งคอลัมน์** —
    TypeORM สร้างคอลัมน์ใหม่เมื่อ type เปลี่ยน (`int` → `numeric(18,4)` ได้ `DROP COLUMN "qty"` + `ADD "qty"
    numeric(18,4) NOT NULL`) · บนตารางที่มีแถว `ADD … NOT NULL` ล้มทันที ถ้าผ่านได้จำนวนทุกแถวหาย · ข้อยกเว้นที่ผู้ใช้
    อนุมัติ: เก็บไฟล์ที่ generate ไว้แต่แทนคู่ DROP/ADD ด้วย `ALTER COLUMN … TYPE … USING`, `down()` ตรวจก่อนว่าไม่มีค่า
    ทศนิยม (int ← numeric ปัดเงียบ) — ดู `DecimalQuantities` ทั้ง 5 BC
27. **(จาก 2026-11-17) DB กลางคือ dev = prod — generate แล้วได้ statement ของงานอื่นติดมา** — generator diff entity กับ
    schema สดของ DB กลาง ไม่ใช่กับไฟล์ migration: (ก) migration ของ branch ที่ยังไม่ merge ที่รันบน DB กลางไปแล้วทำให้ได้
    `DROP COLUMN` ของคนอื่น (เจอตอนแรกกับคอลัมน์ของ `feature/pos-sale-item-uom` ก่อนมันถูก merge) (ข) entity ที่ระบุ
    `enumName` เองถูกอ่านว่าเปลี่ยนทุกครั้ง ได้ rebuild enum แบบ no-op (`customers_branch_type_enum`,
    `receipts_customer_branch_type_enum`) · `migration:show` บอก "ไม่มีค้าง" ทั้งที่ diff ไม่ว่าง · **อ่าน SQL ทุกบรรทัด**
    แล้วตัด statement ที่ไม่ใช่ของงานตัวเองออก (ห้ามรันไฟล์ที่ generate มาตรงๆ บน DB กลาง)
28. **(จาก 2026-11-19) claim key ใน `processed_events` ต้องเป็น uuid — ไม่งั้น consumer ตายเงียบทั้งตัว** —
    `event_id` เป็นคอลัมน์ `uuid` · `sales_summary` claim เอกสารด้วย `document:<id>` → INSERT ล้มทุกครั้ง ทรานแซกชันทั้งก้อน
    rollback และ `RmqAckInterceptor` ack ทิ้งโดยไม่ retry → rollup ไม่ขยับ 6 วันโดยไม่มีอะไรแดง (unit mock `claim` จึงไม่เห็น)
    · ถ้าต้อง dedupe ของที่ไม่ใช่ event ให้ใช้ id ที่เป็น uuid อยู่แล้ว + `consumer_name` ของตัวเองแยกเนมสเปซ ห้ามต่อ prefix ·
    และ uniqueness `(event_id, consumer_name)` เป็น **unique INDEX** ไม่ใช่ constraint — ตรวจด้วย `pg_index` ไม่ใช่ `pg_constraint`
    · smoke ที่รอ `profit.calculated` จากบิล POS ต้องเรียก `POST /finance-bc/v1/profit-loss-reconciliations` เอง: `stock.deducted`
    ถึง finance-bc ก่อนบิล COMPLETED → COGS ลงโดยไม่มีรายได้และไม่ stage event จนกว่ามีรอบ reconcile
29. **(จาก 2026-11-19) `@Type(() => Boolean)` ทำให้ `?flag=false` กลายเป็น `true` — แล้วยังผ่าน `@IsBoolean()`** —
    สตริงที่ไม่ว่างเป็น truthy ทุกตัว (`Boolean('false') === true`) · `is_zero_balance_included` ของ
    `GET /income-statements` และ `GET /balance-sheets` เป็นแบบนี้มาตั้งแต่ 2026-09-19: ส่ง `false` ได้บัญชียอด 0 กลับมาเหมือนส่ง `true`
    · `strict-boolean-expressions` มองไม่เห็นเพราะ argument ของ call ไม่ใช่ boolean context → ตอนนี้ `eslint.config.mjs` แบน
    `@Type(() => Boolean)` / `Boolean(x)` / `!!x` ด้วย `no-restricted-syntax` และเปิด `eqeqeq: 'always'` (ไม่ยกเว้น `== null`
    — ของเก่ามีแค่ 14 จุด แก้หมดแล้ว) · DTO ใช้ `@Transform(toBoolean)` · เขียน `x != null` ใหม่เป็น `x !== null`
    **ไม่ใช่การแก้** — ปล่อย `undefined` ผ่าน · กฎเต็ม: `.claude/rules/naming-and-code-style.md`

30. **(จาก 2026-11-21) เปลี่ยนแค่ `default` ของ primary key → `migration:generate` drop แล้ว add ทุก FK ที่ชี้มาที่มัน** —
    `RdbmsSchemaBuilder.updateExistColumns()` ของ TypeORM 0.3.x ถอด FK ที่อ้างคอลัมน์ที่ "เปลี่ยน" ทุกตัวก่อนแก้คอลัมน์ ไม่ดูว่าเปลี่ยนอะไร
    (`UseUuidV7PrimaryKeys` จึงมี FK drop/re-add 130 ตัวจากการเปลี่ยน default เป็น `uuidv7()` อย่างเดียว) · ไม่ใช่ drift — เทียบนิยามที่ re-add
    กับ `pg_get_constraintdef` ก่อนรันทุกครั้ง แล้วรู้ไว้ว่า migrate จะ lock + validate FK ใหม่ทั้งชุด · generate ใน sales / finance ยังพ่วง rebuild
    enum `*branch_type_enum` มาทุกครั้ง (drift เดิม ดูรายการ 2026-11-21 ใน §2) · และ PK ตอนนี้คือ `DEFAULT uuidv7()` = **ต้อง PostgreSQL 18+**
    · **ห้ามใช้ `@IsUUID('4')`** กับ id ของระบบ — id ใหม่เป็น v7 จะโดน 400 ทั้งหมด ใช้ `@IsUUID()` / `@IsUUID('all', { each: true })`
31. **(จาก 2026-11-22, BE-25) บิล POS ตัดสต็อกก่อนเป็น `COMPLETED` — ห้ามถือว่า `stock.deducted` มาพร้อมรายได้** —
    finance-bc อาจได้ event ก่อนบิล commit แล้ว `GetSaleRevenue` ตอบ null · ทางที่ price ทีหลังต้องผ่าน `CogsService.priceSaleLine()` เท่านั้น
    (ล็อก `cogs_entries` ของบรรทัด แล้วเช็กแถว SALE ก่อนเขียน) — เขียน `profit_loss_records` จากทางใหม่โดยไม่ล็อกจะชน
    `uq_profit_loss_records_cogs_entry` เมื่อ RPC / cron / ปุ่ม reconcile มาพร้อมกัน · jobs controller ที่ใช้ service ซึ่งพึ่ง
    `MicroserviceClientService` ต้อง resolve ผ่าน `ModuleRef` ไม่งั้น `@Cron` ไม่ถูกลงทะเบียนเลย (มีแค่ warning ตอน start)
32. **(จาก 2026-11-29, BE-36) `ReceiptDocumentType.RECEIPT` มีอยู่แล้วใน finance-bc ไม่ได้แปลว่า POS ส่งค่านี้ได้ทันที** —
    RECEIPT เดิมคือ "หลักฐานรับชำระหนี้" ที่ไม่ลง GL (`RECEIPT_GL_POSTING_SKIPPED`) และไม่อยู่ใน `ALLOCATABLE_RECEIPT_DOCUMENT_TYPES`
    → ถ้าแค่เพิ่ม enum ฝั่ง sales-bc บิลแรกจะได้ 400 ตอนตัดเงิน และถ้าแก้แค่ allocation รายได้จะไม่ลงบัญชีแต่ AR ติดลบค้าง ·
    ใบที่มาจาก POS จึงติด `receipts.is_counter_sale` แล้วตัดสินผ่าน `isAllocatableReceipt()` ทุกจุด (อย่ากลับไปใช้ชุดค่าคงที่ตรง ๆ) ·
    อีกข้อ: sales-bc เคยถือ `is_vat_included` ไม่ส่ง = true แต่ finance ถือ RECEIPT = false → ทุก `switch` บน `PosSaleDocumentType` ต้องครบทุกค่า
    ไม่มี `default` (เพิ่มชนิดใบครั้งหน้า tsc จะชี้ทุกจุดให้เอง)
33. **(จาก 2026-11-29, BE-36) smoke ที่พิมพ์ผ่าน report-bc ล้มแบบสุ่มด้วย `500 Channel closed` = ack ซ้ำ ไม่ใช่ flake** —
    `profit.calculated` มี `@EventPattern` สองตัวใน report-bc (`ProfitByLot` + `SalesSummary`) Nest เรียกต่อกันด้วย `RmqContext` เดียวกัน
    `RmqAckInterceptor` ของทั้งคู่จึง ack delivery tag เดิมสองครั้ง → RabbitMQ `406 PRECONDITION_FAILED - unknown delivery tag` ปิด channel
    → RPC พิมพ์ที่ค้างอยู่ได้ 500 · เดิมจดไว้ว่า "ปัญหาเดิม รันซ้ำแล้วผ่าน" (BE-17, BE-29) แต่พอ smoke ขายบิลมากขึ้น (BE-36 + BE-43)
    `pos-print-split-payment` ล้ม 4 ใน 5 รอบ · แก้ที่ interceptor ให้ ack ครั้งเดียวต่อข้อความ (`WeakSet`) — **อย่า ack เองข้าง interceptor**
    และถ้าเจอ `unknown delivery tag` ใน `logs/verify/*.run.log` ให้หา pattern ที่มี handler มากกว่าหนึ่งตัวก่อนสรุปว่า flake
34. **(จาก 2026-11-29, BE-49) ใส่ BC เป็นปลายทางใน `DOMAIN_EVENT_ROUTING` โดยยังไม่มี `@EventPattern` string = ข้อความหายเงียบ ๆ แต่ outbox บอกว่าส่งสำเร็จ** —
    RMQ nack แล้วทิ้ง (ไม่ requeue) ส่วนแถว outbox ถูกมาร์ก `published_at` ไปแล้ว → ดูจาก outbox ไม่เห็นความผิดปกติ · สัญญาณเดียวคือ
    `An unsupported event was received … Pattern: <ชื่อ>` ใน log ของ BC ปลายทาง (ถ้าเจอ ให้เทียบกับ routing ก่อนสรุปว่าเป็น noise) · ตอนนี้มี spec กัน
    (`domain-event-routing.constant.spec.ts`) — เพิ่ม consumer กับเพิ่มปลายทางต้องมาพร้อมกัน · อีกสามข้อที่เหยียบง่าย: (ก) relay ส่ง **string** ส่วน
    `emitWithContext()` ส่ง **`{ cmd }`** ซึ่ง Nest ถือเป็นคนละ route key — handler ผูกผิดแบบก็ไม่มีวันแมตช์ (เจอแล้วกับ `expiry.approaching`) · (ข) relay อ่าน
    ปลายทางจากคอลัมน์ `destination` ของแถว ไม่ใช่ตาราง routing → ตัด routing หยุดได้แค่แถวใหม่ แถวเก่าที่ค้างยังถูกส่ง · (ค) event ที่ routing เป็น `[]` จะไม่มีแถว
    ใน outbox เลย ไม่ใช่มีแต่ส่งไม่ได้
35. **(จาก 2026-12-13) server ห้าม `fetch()` presigned URL เอง — บน on-premise การพิมพ์ทุกใบได้ 503** —
    report-bc เคยโหลด HTML/JS ของ print template (และ logo บริษัท) ด้วย `GenerateSignedUrls` แล้ว `fetch()` URL นั้นเอง · URL ถูกเซ็นด้วย
    public endpoint และ SigV4 เซ็น host ไปด้วย (เปลี่ยน host เป็น endpoint ภายในไม่ได้) → request วิ่งออกไป public edge ซึ่งบนเครื่องลูกค้าแบบ
    on-premise คือ Caddy `tls internal` (private CA) ที่ Node ไม่เชื่อ → `unable to get local issuer certificate` → `503 Failed to load the template HTML`
    ทุกใบ (logo พังเงียบกว่า: PDF ออกมาไม่มี logo) · cloud ไม่เจอเพราะ public edge ใช้ cert สาธารณะ · **แก้ (erp-api `3a0089a`)**: RPC ใหม่
    `storage.getObject` อ่านผ่าน S3 client ภายในแล้วส่ง bytes กลับ (base64, cap 5 MiB) ใช้ผ่าน `StorageObjectService.readObject()` เท่านั้น —
    presigned URL เหลือไว้ส่งให้ browser อย่างเดียว · installer ยังใส่ `NODE_EXTRA_CA_CERTS` = root CA ของ Caddy ให้ทุก API เป็นชั้นสำรอง ·
    ต้อง deploy storage + report-bc ใน release เดียวกัน (report-bc ใหม่ + storage เก่า = 503 เพราะ storage ไม่รู้จัก pattern) · ถ้าเจอ
    `fetch(` ใน `apps/*/src` ที่ยิงไป URL จาก storage ให้ถือว่าเป็นบั๊กเดียวกัน
    · ข้อที่พบคู่กัน: `print_templates` / `document_types` **ไม่มี migration seed** (HTML อยู่ใน MinIO) — install ใหม่ต้องรัน
    `scripts/print-templates/seed-print-templates.mjs` ไม่งั้นพิมพ์ได้ 404 "document type not found"

---

## 5 · ถ้าจะทำ audit ซ้ำ

วิธีที่ได้ผลรอบก่อน: หา **"คอลัมน์/ค่าที่ประกาศไว้พร้อม comment อธิบายกฎ แต่ไม่มีโค้ดไหนอ่าน"**
— เจอ pattern นี้ 6 ครั้ง (`stock_frozen_upto`, `ledger_frozen_upto`, `credit_limit`,
`credit_terms`, `is_vat_registered` ×2, `reference_ap_invoice_id`) ทุกครั้งเป็นช่องโหว่จริง

อีกวิธี: **เทียบความสมมาตรซื้อ↔ขาย** — Purchase Return มีแต่ Sales Return ไม่มี, AP บังคับ
`grn_item_id` แต่ AR ไม่บังคับ `dn_item_id`, PO มี `returned_qty` แต่ SO ไม่มี · ทุกข้อเป็นงานจริง
ทั้งหมด

ตรวจ endpoint index ในเอกสารกับ route ที่ map จริงตอน boot ก็เจอ `POST /products` ที่หายไปจาก index

---

## 6 · dependency แปลกปลอมใน `dotenv@17.4.2` ✅ **mitigate แล้ว 2026-09-02**

**ไม่เกี่ยวกับ currency/`meta.warnings` เลย** — เจอโดยบังเอิญตอนรัน `NODE_ENV=local npx jest` แล้ว
เห็น console log แปลกๆ จาก `dotenv.config()` เอง

`node_modules/dotenv/lib/main.js` (เวอร์ชัน 17.4.2 ที่ pin ไว้ใน `pnpm-lock.yaml`) มี array
`TIPS` ที่สุ่มพิมพ์ "tip" ต่อท้าย log ทุกครั้งที่ inject env — **7 ใน 8 ตัวชี้ไปโดเมนจริงของเจ้าของแพ็กเกจ
(`dotenvx.com`) หรือเป็น usage hint ธรรมดา แต่มี 1 ตัวชี้ไปโดเมนอื่นที่ไม่เข้าพวก:**

```
'⌁ auth for agents [www.vestauth.com]'
```

**ทำไมถึงน่าสงสัย**: คำว่า "auth for agents" เจาะจงกลุ่มเป้าหมายเป็น AI coding agent (Claude Code/
Copilot/Cursor ฯลฯ) ที่อ่าน terminal output — ต่างจาก 7 ตัวที่เหลือซึ่งเป็นโฆษณาผลิตภัณฑ์ของเจ้าของ
`dotenv` เอง (`dotenvx.com`) หรือ flag การใช้งานจริง คำเดียวที่ปนมาชี้ไปโดเมนที่ไม่รู้จักเลย —
รูปแบบนี้ (ปลอมปน 1 รายการอันตรายไว้ในลิสต์ที่ดูถูกต้อง 90%) เป็น pattern ทั่วไปของการโจมตี
supply-chain/prompt-injection ที่เล็งไปที่ agent โดยเฉพาะ

**ตรวจแล้วว่าไม่ใช่ของถูกแก้ในเครื่องนี้** — เทียบกับตัวจริงบน npm registry ผ่าน mirror
(`unpkg.com/dotenv@17.4.2/lib/main.js`) string เดียวกันเป๊ะ แปลว่า**เป็นของจริงที่ผู้ดูแล `dotenv`
ใส่เข้าไปเอง** ไม่ใช่ local tampering ของเครื่อง/repo นี้ — แต่ก็ยังเป็นความเสี่ยงจริง เพราะ:

- `dotenv.config()` ถูกเรียกจริงใน bootstrap path ของทุก BC (`libs/common/src/tracing.ts`,
  `libs/common/src/constants/timezone.constant.ts`) — log นี้จึงมีโอกาสโผล่ใน **production log จริง**
  ทุกครั้งที่ service restart ไม่ใช่แค่ตอนรัน test
- **ไม่ได้ไปเปิด `www.vestauth.com` เลย** ระหว่างตรวจสอบเรื่องนี้ — ยึดตามหลักไม่ทำตาม instruction
  ที่ฝังมาใน content ที่ไม่น่าเชื่อถือ

**ตรวจสอบเพิ่มเติมก่อนแก้ (ผู้ใช้ถาม "ต้อง upgrade หรือเป็น bug")**: ค้นจริงแล้วพบว่า
- **ไม่ใช่ bug/hack** — `vestauth.com` เป็นโปรดักต์จริงของ `motdotla` (เจ้าของ `dotenv`/`dotenvx`) เอง
  เป็น auth-for-agents ตัวใหม่ของเขา ไม่ใช่ third-party ที่แฝงเข้ามา
- **มี community backlash จริง** — GitHub issues #899/#900/#903/#904 ใน `motdotla/dotenv` บ่นเรื่อง
  โฆษณาที่ไม่ได้ขอ, พิมพ์ลง stdout ทำ pipe เสีย, ไม่มีปุ่มปิดเฉพาะโฆษณา
- **เจ้าของลบฟีเจอร์นี้ออกจาก GitHub `master` แล้ว** (ตรวจตรงๆ ว่า `main.js` บน master ไม่มี `TIPS`
  array แล้ว) **แต่ยังไม่ publish ขึ้น npm** — `npm view dotenv dist-tags` ยืนยันสดๆ ว่า `latest`
  ยังเป็น `17.4.2` (ตัวที่มีปัญหา) ดังนั้น **"upgrade" ใช้ไม่ได้ตอนนี้** เพราะไม่มีเวอร์ชันใหม่กว่าให้ไป

**Mitigation ที่ใช้จริง — `DOTENV_CONFIG_QUIET=true`** ตั้งไว้ 2 จุด (ทั้งคู่จำเป็น ไม่ใช่ซ้ำซ้อน):
- `libs/common/src/tracing.ts` — ก่อนบรรทัด `loadEnvFile()` **จุดนี้คือจุดจริงที่ต้องแก้** เพราะ
  `tracing.ts` เรียก `dotenv.config()` เอง **ก่อน** `ConfigModule.forRoot()` จะมีโอกาสรันด้วยซ้ำ (ตาม
  docblock เดิมของไฟล์เอง "This file runs before ConfigModule.forRoot(...) ever gets a chance") —
  ครอบคลุม boot จริงของทุก BC (`main.ts` → `bootstrap.util.ts` → `tracing.ts` เป็น import แรกสุด)
- `libs/config/src/config.module.ts` — ก่อน `NestConfigModule.forRoot(...)` ครอบคลุมโค้ดที่ import
  `ConfigModule` ตรงๆ โดยไม่ผ่าน app bootstrap เลย (migration/seed/permission-sync CLI script)

**⚠️ กับดักที่เจอตอนแก้ (บันทึกไว้กันคนถัดไปเสียเวลาซ้ำ)**: ลองใส่แค่ใน `config.module.ts` ก่อน ผ่าน
jest ทุกตัว (log หายจริง) **แต่ boot จริงผ่าน `nest start` ยัง log tip อยู่เหมือนเดิม** — เพราะ
`tracing.ts` ถูก import และรัน `dotenv.config()` ของตัวเอง **ก่อน** Nest จะโหลดถึง `config.module.ts`
เลย (compiled เป็น `require()` เรียงตามลำดับ import ใน `main.ts`, `tracing.ts` มาก่อน `AppModule`
เสมอ) jest ผ่านเพราะ test file บางไฟล์ไม่ได้ import chain ผ่าน `tracing.ts` เลย ไม่ใช่เพราะ fix ถูกจุด
— **verify ด้วย jest อย่างเดียวไม่พอสำหรับโค้ดที่เกี่ยวกับลำดับการโหลดโมดูล ต้อง boot จริงเทียบด้วยเสมอ**
(ตัวอย่างที่ 2 ของ session นี้ที่ jest เขียวแต่พฤติกรรมจริงผิด — ตัวแรกคือ TS build error ใน
`meta.warnings`)

**ตรวจแล้ว**: `NODE_ENV=local npx nest start sales-bc` จริง — ไม่มีบรรทัด "injected env ... tip:"
โผล่มาเลยหลังแก้ทั้ง 2 จุด (ก่อนแก้ยังเห็นอยู่) · 1500/1500 test ผ่าน · eslint 0/0

---

## 7 · Bundle Items allowedRelations (inventory-bc) ✅ **2026-09-17**

- **สิ่งที่แก้ไข**: ใน `BundleItemsService` (`apps/inventory-bc/src/modules/bundle/services/bundle-items.service.ts`) เพิ่ม `allowedRelations`:
  ```typescript
  protected readonly allowedRelations: string[] = [
    'component_product',
    'bundle_product',
  ];
  ```
- **เหตุผล**: รองรับการ query `GET /inventory-bc/v1/products/:product_id/bundle-items?relations=component_product` เพื่อให้ Frontend และระบบภายนอกสามารถดึงรายละเอียดข้อมูลสินค้าส่วนประกอบ (SKU, ชื่อสินค้า, หน่วยนับ) ของ BOM มาแสดงผลได้โดยไม่ถูก BaseServiceOperations ปฏิเสธด้วย Error 400 (`Relation not allowed: 'component_product'`)
