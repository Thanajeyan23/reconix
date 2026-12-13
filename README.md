# Reconix

**Reconix** is a zero-backend, single-file browser application for reconciling any two Excel (`.xlsx`, `.xls`) or CSV (`.csv`) spreadsheets side by side — with automated key normalization, multi-column sum comparison, root-cause mismatch diagnosis, and styled Excel & Pivot exports.

All file parsing, matching, and report generation run **100% client-side** in your browser. Your data never leaves your device.

---

## Features

- **100% Client-Side & Privacy-First**: Runs directly from `index.html` with no server, database, or file uploads.
- **Multi-Format & Multi-Sheet Support**: Upload `.xlsx`, `.xls`, or `.csv` files and choose any specific sheet/tab per workbook.
- **Flexible Key & Schema Mapping**:
  - Map **1 required + 1 optional** comparison key field per file (combined as a composite key `"Field1 | Field2"`).
  - Column names do **not** need to match between File 1 and File 2.
  - Keys are automatically normalized (trimmed, whitespace-collapsed, uppercased).
- **Multi-Column Value Reconciliation (1–10 Fields)**:
  - Compare up to **10 numeric value fields** simultaneously.
  - Auto-detects likely numeric columns by sampling the first 20 rows.
- **Accounting-Aware Parsing & Tolerance**:
  - Strips currency symbols (`₹`) and commas (`,`), and parses accounting negatives like `(1,234.50)` as `-1234.50`.
  - Formats values in `en-IN` INR (`₹`) and reconciles within a `±1` tolerance threshold.
- **Interactive Summary Dashboard**:
  - **5 clickable status metric cards** (`Total Records`, `Matched`, `Mismatch`, `File 1 Only`, `File 2 Only`) with record counts and percentages.
  - **Value Totals & Overall Differences** cards comparing grand totals across each value field.
  - **Live search** by comparison key, **status dropdown filter**, and natural key sorting (`0–9` before `A–Z`).
- **Click-to-Inspect Drill-Down & Root-Cause Diagnosis**:
  - Click any row in the results table to inspect a detailed **Breakdown** panel:
    - Per-field variance analysis (`File 1 − File 2`), direction, and root-cause explanation.
    - Transaction count comparison across both files to help spot missing or duplicate rows.
    - Side-by-side raw transaction tables from both source sheets.
- **Styled Excel Exports** (via `xlsx-js-style`):
  - **Export as Table (`Reconciliation_Table.xlsx`)**: Styled reconciliation table with formatted numbers, borders, auto-fitted column widths, status, and mismatch diagnosis.
  - **Export as Pivot Table (`Reconciliation_Pivot.xlsx`)**: Multi-sheet workbook containing a formatted **Pivot Table** summary (with accounting-style **Grand Total** row) and a **Pivot Source Data** sheet ready for Excel's PivotTable wizard.

---

## How It Works

1. **Upload Two Files**: Select File 1 and File 2 (`.xlsx`, `.xls`, or `.csv`) and choose the target sheet/tab for each.
2. **Map Fields**:
   - Choose **Comparison Field 1** (and optionally **Comparison Field 2**) for each file.
   - Choose the **Number of Value Fields** (`1–10`) and select the corresponding numeric columns to sum.
3. **Generate Report**: Click **Generate Reconciliation Report** to aggregate sums by normalized key and classify every record.
4. **Filter, Diagnose & Export**:
   - Click any metric card or use the search/filter bar to isolate discrepancies.
   - Click any row to inspect its root-cause breakdown and underlying transactions.
   - Click **Export as Table** or **Export as Pivot Table** to download formatted `.xlsx` reports.

---

## Tech Stack

- **HTML5 / CSS3 / Vanilla JavaScript** — single self-contained `index.html` file
- **[xlsx-js-style](https://www.npmjs.com/package/xlsx-js-style) (`v1.2.0`)** — client-side spreadsheet reading and styled `.xlsx` export via jsDelivr CDN

---

## Quick Start

### Option 1: Open Locally
Just download or clone the repository and open `index.html` in any modern web browser.

### Option 2: Serve with a Local Static Server
```bash
git clone https://github.com/<your-username>/reconix.git
cd reconix
npx serve .
```

### Option 3: Host on GitHub Pages
1. Push this repository to GitHub as `reconix`.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.
4. Your app will be live at `https://<your-username>.github.io/reconix/`.

---

## License

This project is licensed under the [MIT License](LICENSE).
