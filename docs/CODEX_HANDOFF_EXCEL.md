# Codex handoff — Canteen Shopper / Excel-first kitchen workflow

## Current direction

We are pivoting the MVP away from forcing old kitchen users into a new web UI.

The working model is now:

```
Excel .xlsm = familiar UI
VBA + ADO  = read/write operational data
Power Query = optional reporting / history queries
Access .accdb = local source of truth
```

Target environment:
- one user
- one Windows personal computer
- no concurrency requirement
- no server / API / PostgreSQL needed for MVP
- Vietnamese UI
- Excel should remain familiar to an older kitchen worker
- DB must keep history so the Excel workbook does NOT grow by appending thousands of daily report blocks

## Critical reference workbook

The original workbook used to derive the requirements is:

`chi ăn quân báo trinh sát toàn quân 2023(1).xlsx`

This workbook is the **report template and UI reference**. Do not redesign the final daily `chi ăn` working sheet without inspecting this file.

Important observed structure:
- sheet `chi ăn` contains repeated daily report blocks
- each daily report contains SKU opening / receipt / issue / closing quantities and values
- it also contains `DOANH THU TRONG NGÀY`, totals and signature/report formatting
- sheet `rau` contains supplier `PHIẾU XUẤT KHO` documents
- historical sample covers 2023-10-30 through 2023-11-10
- existing workbook links next-day opening balances to previous-day closing cells, which is fragile and causes the workbook to grow continuously

The new design should preserve the visual/mental model of this workbook while changing storage underneath.

## Main UI concept

The `CHI_AN` worksheet becomes a **single-day form**, not an append-only archive.

Top selectors:

```
Sổ / Đợt: [Chi ăn thường xuyên / Sự kiện ...]
Ngày:      [dd/mm/yyyy]
```

The form below stays visually close to the original report:

```
TT | Tên LT,TP | ĐVT | Tồn đầu | Nhập | Xuất | Tồn cuối
...
DOANH THU TRONG NGÀY
...
TỔNG THU
TỔNG CHI
THU LỚN HƠN CHI
...
signature area
```

Changing `Sổ + Ngày` reloads that record set into the same form.

Do NOT append another formatted report block for a new day.

## Ledger / event requirement

Normal operations and large events may need separate accounting books.

Use a `ledger` / `event` concept, not separate duplicated databases.

Example:

```
DAILY-2026     Chi ăn thường xuyên
EXPO-2026      Army Expo 2026
TRAINING-09    Đợt huấn luyện tháng 9
```

Every operational transaction belongs to a ledger.

A physical SKU may still be shared across ledgers; ledger is the accounting/reporting dimension.

Suggested ledger fields:
- ledger_id
- code
- name
- ledger_type: DAILY | EVENT
- start_date
- end_date
- status: DRAFT | ACTIVE | CLOSED | ARCHIVED
- note

## Meal planning context

The earlier web prototype implemented this domain and should remain useful as a reference:

Headcount grain:

```
date
+ organizational unit
+ meal (Sáng / Trưa / Chiều)
+ meal rate (e.g. 72K / 128K)
+ quantity
```

Menus are independent by:

```
date + meal + meal_rate
```

A dish may be reused and may be newly typed without being blocked by master data.

Dish ingredient norms are expandable inline.

Norm input MUST support arithmetic expressions such as:

```
0.5/6
1/4
2/3
0.5*2
1+0.2
```

Store both:
- norm_expression = "0.5/6"
- norm_value = evaluated numeric value

Never require the user to manually convert `0.5/6` into a decimal.

## Core business flow

```
BÁO ĂN / HEADCOUNT
        ↓
THỰC ĐƠN
        ↓
DISH + SKU INGREDIENT NORM
        ↓
INGREDIENT REQUIREMENT
        ↓
SHOPPING PLAN
        ↓
RECEIPT / ISSUE
        ↓
DAILY SKU BALANCE
        ↓
CHI ĂN DAILY REPORT
```

The final `chi ăn` report is therefore an output/working form over normalized operational data, not the historical storage format itself.

## Recommended Access schema

Keep it reasonably normalized.

### master
- canteen
- organization_unit
- meal_type
- meal_rate
- sku
- dish
- dish_recipe_line
- supplier

### planning
- ledger
- meal_order
- menu_plan
- menu_item
- ingredient_requirement
- shopping_plan
- shopping_plan_line

### stock / accounting
- stock_document
- stock_document_line
- daily_sku_balance

Key relationships:

```
ledger
  ├─ meal_order
  ├─ menu_plan
  ├─ shopping_plan
  └─ stock_document

dish
  └─ dish_recipe_line
        └─ sku

stock_document
  └─ stock_document_line
        └─ sku
```

For MVP, do NOT create separate Ingredient and SKU masters. Ingredients used in recipes are SKU records.

## Stock model

New operational data should be transaction/document based:

```
stock_document
  document_type = RECEIPT | ISSUE | ADJUSTMENT

stock_document_line
  sku
  quantity
  unit_price
  amount
```

Daily balance:

```
closing =
opening
+ receipt
- issue
+ adjustment
```

Next-day opening should be derived from previous closing, not a hard-coded Excel cell reference.

The old workbook's daily snapshot can be imported for history / reconciliation, but new writes should come from stock documents.

## Excel integration

For this single-user local application:

### VBA + ADO
Use for:
- load selected day / ledger
- save selected day
- insert/update/delete stock documents
- save headcount / menu / purchase adjustments
- create/close event ledgers

Prefer explicit transactions around Save operations.

### Power Query
Use mainly for:
- history views
- longer analytical/report queries
- lookup/reference extracts where convenient

Do not rely on Power Query for writes.

The main working sheet may use VBA for both read and write because that gives immediate event-driven reloads when date/ledger changes.

## UX principles

User is an older Vietnamese kitchen worker.

Must:
- Vietnamese labels
- familiar Excel layout
- large editable cells
- minimal navigation
- calculator-like arithmetic where useful
- manual override allowed
- no huge dropdown lists
- dish/SKU autocomplete or search rather than scrolling
- new dish/SKU entry should not be blocked

Avoid:
- ERP-like forms
- many modal dialogs
- requiring master-data maintenance before daily work
- appending daily report blocks
- storing years of formatted reports in workbook

## Important implementation goal

Build a proof of concept where:

1. Excel opens a single-day `CHI_AN` report.
2. User selects `ledger + date`.
3. VBA loads the report from an Access database.
4. User edits receipt/issue/revenue values in familiar cells.
5. User clicks `Lưu ngày`.
6. VBA writes normalized rows/documents to Access inside a transaction.
7. Reload shows the saved values.
8. Selecting another day loads that day into the same form.
9. A normal ledger and an event ledger remain logically separate.
10. The workbook does not grow one report block per day.

## Current repo note

The existing Next.js web implementation can be retained as reference code/domain exploration, but the immediate work should focus on an Excel + Access POC rather than extending the web UI.

## First Codex task

Create a new `excel-poc/` area without deleting the existing web application.

Suggested contents:

```
excel-poc/
  README.md
  db/
    schema.sql
    seed.sql
  vba/
    DbConnection.bas
    ChiAnRepository.bas
    LedgerRepository.bas
    ReportController.bas
  docs/
    workbook-mapping.md
    setup.md
```

Design the Access-compatible schema first, then document exactly which regions/cells of the reference workbook become input, calculated, and display-only fields.

Do not invent a new report layout before inspecting the sample workbook.
