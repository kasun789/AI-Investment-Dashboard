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

---

## 4. Excel workbook format

The dashboard reads worksheets **by name**. Names are not case-sensitive. Any other worksheets in your workbook are ignored, so you can keep your own extra sheets.

| Worksheet | Required? |
|---|---|
| `Portfolio` | **Required** |
| `Investment Income Table` | **Required** |
| `Dividend Tracker` | Optional (needed only for the Dividend Tracker tab). `Divident Tracker` also works, because any sheet name containing "divid" is accepted. |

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