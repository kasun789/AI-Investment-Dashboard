# AI Investment Dashboard

A single-page, browser-based dashboard for analysing your investment portfolio, investment income and dividends. Upload an Excel workbook and every tab is built automatically.

- **No installation and no server.** Just open `ai_investment_dashboard.html` in a browser.
- **Private.** All calculations run locally in your browser. Your data is never uploaded anywhere.
- **Internet is needed only to load libraries** (Tailwind CSS, Chart.js, SheetJS, FontAwesome, jsPDF) from their CDNs when the page opens.

---

## 1. Files in this package

| File | Purpose |
|---|---|
| `ai_investment_dashboard.html` | The dashboard (the whole application) |
| `example_investment_workbook.xlsx` | A sample workbook showing the exact format the dashboard expects |
| `README.md` | This guide |

`example_investment_workbook.xlsx` now includes the loan worksheets (`Loan Process`, `Loan Process - Vehicle`, `Loan Details`, `Loan Repayments`).

---

## 2. Quick start

1. Open `ai_investment_dashboard.html` in Chrome, Edge, Firefox or Safari.
2. Click **Upload Excel Workbook (.xlsx, .xls)** and choose your workbook (or try `example_investment_workbook.xlsx` first).
3. The dashboard opens on **Executive Overview**. Use the tabs to move between sections.
4. To load updated data later, click **Upload New** in the header. To start over, click **Reset**.

---

## 3. Features

### Header controls
| Control | What it does |
|---|---|
| **Upload New** | Load a new or updated workbook |
| **Download PDF** | Export a summary report |
| **Reset** | Clear all data and return to the upload screen |
| **Period filter** (All Time / YTD / MTD / WTD / Custom) | Limits the income figures to the chosen period |

### Tabs
| Tab | What it shows |
|---|---|
| **Executive Overview** | Portfolio and income KPIs, allocation chart, monthly income trend |
| **Portfolio Analysis** | Holdings table (searchable and sortable), allocation by type and sector, top holdings |
| **Investment Income Analysis** | Income transactions table with search, type and year filters, and charts |
| **Investment-Level Analysis** | Drill-down into one investment, with its holding and income history |
| **Dividend Tracker** *(new)* | Expected, announced and paid dividends for each stock |
| **Loan Management** *(new)* | Loan overview, details, repayment progress, repayment recording and history |
| **AI Insights** | Automatically generated observations about your portfolio and income |
| **Data Quality** | Checks your workbook for problems such as unmatched names |

### Dividend Tracker tab (new)

Shows every dividend from your **Dividend Tracker** worksheet in one table.

**Columns**

| Column | Meaning |
|---|---|
| Stock Name | Company name |
| Expected Date | When you expect the dividend to be announced |
| Announced Date | When the company announced it |
| Payment Date | When the dividend is (or was) paid |
| DPS (LKR) | Dividend per share |
| Status | Received, Announced or Not yet Announced |

**Status colours**

| Status | Badge |
|---|---|
| Received | Green |
| Announced | Amber |
| Not yet Announced | Grey |

**Summary cards** at the top show Total, Received, Announced and Not Yet Announced counts. They update when you filter. The Received card also shows the total DPS received.

**Filtering**
- **Stock dropdown:** pick one stock to see only its records.
- **Search box:** type part of a name (for example `bank`) to match several stocks.
- **Clear:** resets both filters.
- The record count in the table header shows "x of y records".

**Sorting:** click any column heading. Click again to reverse the order. The default is Expected Date, earliest first, and empty dates always go last.

### Loan Management tab (new)

Tracks how far your loan repayment has progressed. It appears when the workbook contains a loan worksheet; older workbooks without one keep working exactly as before, and the tab shows a short "no loan data" message.

| Section | What it shows |
|---|---|
| **Loan Overview** | Total Loan Amount, Total Amount Paid, Outstanding Balance, Repayment Progress, Active Loans (all loans, not affected by filters) |
| **Loan Details** | One row per loan: original amount, interest rate, term, monthly installment, total repayment, paid, outstanding, final due date, status. Name, Type, Institution and Reference columns appear only if you supply them in `Loan Details`. |
| **Loan Progress Tracking** | A progress bar per loan, plus original amount, total repayment, paid, remaining balance, principal repaid and outstanding, remaining period, next installment (date and amount), and a warning if installments are past their due date but not recorded as paid |
| **Record Repayment & History** | Form to record a payment, a "mark as paid" catch-up, the payment history, and export |
| **Filters** | Search by loan name, type, institution or reference, and a status filter (All, Active, Completed) |

Each figure is tagged **Excel** (read directly from your workbook) or **Calc** (calculated by the dashboard).

The **Executive Overview** also shows a compact *Loan Summary* (outstanding balance, monthly repayment commitment, repayment progress, upcoming installment) whenever loan data exists.

---

## 4. Excel workbook format

The dashboard reads worksheets **by name**. Names are not case-sensitive. Any other worksheets in your workbook are ignored, so you can keep your own extra sheets.

| Worksheet | Required? |
|---|---|
| `Portfolio` | **Required** |
| `Investment Income Table` | **Required** |
| `Dividend Tracker` | Optional (needed only for the Dividend Tracker tab). `Divident Tracker` also works, because any sheet name containing "divid" is accepted. |
| `Loan Process` (or `Loan Process - ...`) | Optional. One amortization schedule per loan. Powers the Loan Management tab. |
| `Loan Details` | Optional. Name, type, institution and reference for each loan sheet. |
| `Loan Repayments` | Optional. Payment history. |

If a required worksheet is missing, the dashboard tells you which one.

### 4.1 `Portfolio` worksheet

Headers go in row 1.

| Column | Example | Notes |
|---|---|---|
| Investment Type | Stock | Used for the allocation-by-type chart |
| Company / Fund | Commercial Bank (COMB.N) | Must match the name used in the other sheets |
| Quantity | 100 | |
| Avg Buy Price | 200.00 | |
| Total Invested | 20000 | Optional. Calculated from Quantity x Avg Buy Price if blank |
| Current Price | 210.50 | |
| Current Value | 21050 | Optional. Calculated from Quantity x Current Price if blank |
| Unrealized P/L | 1050 | Optional. Calculated if blank |
| Sector | Finance | Used for the allocation-by-sector chart |

Return % is calculated by the dashboard, so you don't need a percentage column.
Rows with no value and no invested amount are ignored.

### 4.2 `Investment Income Table` worksheet

One row per income transaction. Headers go in row 1.

| Column | Example | Notes |
|---|---|---|
| Year | 2026 | |
| Income Type | Dividend | Examples: Dividend, Capital Gains, Unit Trust, Fixed Deposit Interest, Cultivation. Any text works. |
| Investment | John Keells (JKH.N) | Should match `Company / Fund` in Portfolio |
| Income | 50.00 | Enter losses as negative numbers. Rows with 0 are ignored. |
| Date Received | 02-Dec-26 | Used by the period filters (YTD / MTD / WTD / Custom) |
| Notes | Interim dividend | Optional |

### 4.3 `Dividend Tracker` worksheet

One row per expected or announced dividend. Headers go in row 1. A blank row above the header is also fine.

| Column | Example | Notes |
|---|---|---|
| Stock / Dividend | John Keells (JKH.N) | Required. Rows without a name are skipped. |
| Expected Date | 04-Nov-26 | |
| Announced Date | 20-Nov-26 | Leave empty until announced |
| Payment Date | 02-Dec-26 | Leave empty until announced |
| DPS | 0.10 | Dividend per share. Leave empty until announced |
| Status | Received | `Received`, `Announced` or `Not yet Announced` |

If **Status** is left blank, the dashboard sets it to *Announced* when there is an Announced Date, and to *Not yet Announced* otherwise.

**Example**

| Stock / Dividend | Expected Date | Announced Date | Payment Date | DPS | Status |
|---|---|---|---|---|---|
| John Keells (JKH.N) | 04-Nov-26 | 20-Nov-26 | 02-Dec-26 | 0.10 | Received |
| Distilleries Company (DIST.N) | 24-Nov-26 | 26-Nov-26 | 18-Dec-26 | 1.00 | Announced |
| Commercial Bank (COMB.N) | 26-Feb-27 | | | | Not yet Announced |

### 4.4 `Loan Process` worksheet

Each worksheet whose name starts with `Loan Process` is read as **one loan**, so you can add `Loan Process - Car`, and so on. Headers go in row 1. This is the amortization schedule layout from your workbook:

| Column | Example | Notes |
|---|---|---|
| Months | 1 | Installment number (1, 2, 3, ...) |
| Reduction Principal | 33,766.44 | Principal part of that installment |
| Monthly Interest | 17,500.00 | Interest part of that installment |
| Monthly Installment | 51,266.44 | Amount due for that installment |
| Principal Amount | 1,466,233.56 | Principal balance **after** that installment |
| Column 1 | 25-Apr-26 | Installment due date. The header can be any text containing "date" or "due", or the default "Column 1". Dates may be blank for some rows. |

Other cells on the sheet are ignored. The first installment row must have `Months`, an installment amount greater than zero, and a balance.

### 4.5 `Loan Details` worksheet (optional)

| Loan Sheet | Loan Name | Loan Type | Financial Institution | Loan Reference |
|---|---|---|---|---|
| Loan Process | Personal Loan | Personal | Sample Bank PLC | PL-001 |

`Loan Sheet` must match the loan worksheet name. Without this sheet the loan is named after its worksheet.

### 4.6 `Loan Repayments` worksheet (optional)

| Loan | Installment No | Payment Date | Amount | Notes |
|---|---|---|---|---|
| Personal Loan | 1 | 25-Jan-26 | 54,000.00 | Paid on schedule |

`Loan` matches the loan name (or its worksheet name). `Installment No` and `Payment Date` may be blank. Rows with a missing loan, an amount of zero or less, an unknown installment or an invalid date are skipped and listed in the "Data notices" box.

---

## 5. Tips

- **Use consistent names.** Write each company exactly the same way in all three sheets, for example `Commercial Bank (COMB.N)`. Otherwise Investment-Level Analysis can't link the records, and Data Quality will flag them.
- **Use real Excel dates**, not text, so the dates sort and display correctly (the dashboard shows them as `dd-Mon-yy`).
- **Save the workbook in Excel before uploading** if it contains formulas, so the calculated values are stored. The dashboard reads the saved results, not the formulas.
- **Updating the tracker:** edit your workbook (for example, change a status to *Received* and add the payment date), save it, and click **Upload New**.
- **Currency:** amounts are shown in LKR.

---

## 6. Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| "Worksheets Missing" message | Check that sheets named `Portfolio` and `Investment Income Table` exist |
| Dividend Tracker tab says "No dividend data found" | The worksheet is missing, its name doesn't contain "divid", or it has no stock names under the header |
| A stock is missing from the Dividend Tracker | Its name cell is empty, or a filter is active. Click **Clear** |
| Dates show as "-" | The cell is empty, or contains text that is not a valid date |
| Charts or styling don't appear | The page couldn't load its libraries. Check your internet connection and reload |
| Income totals look different from Excel | A period filter (YTD, MTD, WTD or Custom) is active. Select **All Time** |

---

## 7. Technical notes

- Single self-contained HTML file using Tailwind CSS, Chart.js, SheetJS (xlsx), jsPDF and html2canvas, all loaded from CDNs.
- The dividend tracker adds one optional worksheet reader and one view. The other sheets and tabs work as before.
- Loan Management adds optional worksheet readers, one view and a compact Overview summary. Its code is grouped in one `Loan Management` block (parsing, pure calculations, repayment storage, rendering, export); every Excel-sourced text value is HTML-escaped before display.

---

## 8. Loan Management: how it works

### Importing loans
On upload, every `Loan Process...` worksheet becomes one loan. The dashboard reads the loan details only from the columns above. Nothing else is assumed.

### What is calculated
| Value | How |
|---|---|
| Original loan amount | First installment's balance + first installment's principal (the workbook has no explicit loan amount) |
| Interest rate | Monthly interest ÷ opening balance x 12, **only shown when it is consistent on every row** (a reducing-balance schedule). Your sample schedule gives 14.00% p.a. If the rows don't fit, no rate is shown. |
| Total repayment | Sum of all scheduled installments (principal + interest) |
| Total paid | Sum of recorded repayments, never more than the scheduled amount of each installment |
| **Outstanding balance** | Total repayment − total paid (never below zero) |
| **Repayment progress %** | Total paid ÷ total repayment x 100 |
| Principal repaid / outstanding | From the schedule's principal column, **counting fully paid installments only**. Installment totals are never used as principal. |
| Remaining period | Number of installments not fully paid (to the final due date, if dates exist) |
| Next installment | First installment not fully paid, with its due date and the amount still due |
| Status | *Completed* when every installment is fully paid, otherwise *Active* |

All money is calculated in whole cents to avoid rounding drift. An installment counts as fully paid when at most 1 cent is outstanding.

### Recording repayments
The workbook has no payment history, so the dashboard records it:

1. Open **Loan Management**, then **Record Repayment & History**.
2. Choose the loan and installment (the next unpaid one is pre-selected), then enter the payment date and amount (pre-filled with the amount still due) and click **Record Payment**.
3. **Already paid before tracking?** Enter an installment number and click **Mark as paid**. All unpaid installments up to that number are recorded at their scheduled amounts. The payment date is the installment's due date when it is known and not in the future, otherwise blank.

Validation: the amount must be greater than zero; the date must be valid and not in the future; the installment must exist and not already be fully paid; the amount cannot exceed what is still due on that installment; an identical payment (same loan, installment, date and amount) is rejected. Part-payments are allowed and count toward the total paid, but principal is only counted once the installment is fully paid.

### Where repayment history is stored
- **Workbook records:** rows in a `Loan Repayments` worksheet (read-only in the dashboard, labelled *Workbook*).
- **Browser records:** payments you record are saved in this browser's local storage (labelled *This browser*) and can be deleted with the trash icon.
- Both sets are merged on every upload, and exact duplicates are ignored.
- Browser records are linked to a loan by its worksheet name, original amount and number of installments. If you upload a different loan, they are not applied.

### Exporting to keep your data
Browser storage is local to one browser and can be cleared, so **export regularly**: click **Export Repayments (.xlsx)**. This downloads `Loan_Repayments.xlsx` containing a `Loan Repayments` sheet with all records (workbook and browser). In Excel, right-click that sheet's tab, choose **Move or Copy**, and copy it into your main workbook (replace the old `Loan Repayments` sheet if there is one). The next upload then reads the records from the workbook.

The dashboard does not rewrite your whole workbook, because the browser library cannot preserve its formatting, tables and formulas.

### Limitations and assumptions
- Repayments are matched to the schedule. Extra payments toward principal (prepayments) or changed schedules are not modelled; edit the schedule in Excel and upload again.
- Excess payments in a workbook (more than the scheduled amount) are not counted, and a note is shown.
- If installment due dates are missing, "next installment" shows the number and amount only, and overdue warnings cover only installments that have dates.
- A schedule may differ from the original amount by a few cents of rounding (your sample's principal column is 3 cents short). Completed loans show principal fully repaid.
- Clearing browser data or switching browser/computer loses unexported browser records.