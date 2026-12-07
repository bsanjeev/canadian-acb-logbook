# Canadian Non-Registered Adjusted Cost Base (ACB) Logbook

A lightweight, offline, single-file HTML logbook for tracking ACB and realized capital gains/losses for **Canadian non-registered investment accounts** using the CRA weighted-average cost method.

## Key Features

- **CRA Weighted-Average Cost Calculation:** Automatically tracks running units, Total ACB, and weighted-average ACB per unit across five transaction types:
  - **DRIP (Dividend Reinvestment):** Adds reinvested units, cost, and any applicable fees to your Total ACB.
  - **Manual Purchase:** Adds purchased shares, cost, and trading commissions to your Total ACB.
  - **Return of Capital (ROC):** Reduces Total ACB (per-unit factor or lump-sum from T3 Box 42) without altering unit count. If cumulative ROC reduces ACB below `$0.00`, the excess is automatically recorded as a deemed capital gain per **ITA s. 40(3)**.
  - **Phantom Distribution (Non-Cash):** Increases Total ACB (per-unit factor or lump-sum) with zero change in unit count so reinvested T3 capital gains are not double-taxed.
  - **Sell / Disposition:** Deducts the ACB of sold units (`Units Sold × Current ACB/Unit`) while preserving per-unit ACB for remaining shares, deducts sell commissions from proceeds, and calculates Realized Capital Gain/Loss and the 50% taxable inclusion amount.
- **Trading Commission Accounting:** Dedicated **Commission ($ CAD)** field (defaulting to `$0.00`) that automatically adds buy commissions to cost base and deducts sell commissions from disposition proceeds.
- **Compact Position Chips & Breakdown Pop-Up:** Displays each tracked ticker and its current `ACB/u` as a compact chip at the top of the workspace; click any ticker chip to open a detailed breakdown modal (Total Units, Total ACB, annual ROC/Phantom adjustments, and annual Realized Gain/Loss).
- **Multi-Year Tabs with Automatic Carry-Forward:** Organize transactions by tax year (`2026`, `2027`, etc.). Running unit balances and Total ACB carry forward sequentially across year tabs while keeping annual realized gains/losses and distributions separated per year.
- **Full Ledger Management:** Edit (`✎`) or delete (`✕`) existing transactions with chronological validation to ensure dispositions never exceed held units.
- **Self-Saving Single-File Architecture (Zero Backend Required):**
  - **In-Place File Saving (Chrome / Edge):** Overwrites your existing `.html` file directly on disk via the File System Access API with your updated data embedded inside.
  - **Universal Download Fallback (Safari / Firefox / Mobile):** Downloads an updated, self-contained `.html` copy with all positions and transactions baked in.
  - **Session Auto-Save:** Temporarily caches edits in browser `localStorage` to prevent accidental loss on page refresh.
- **Tax-Ready Exports:**
  - **Export CSV:** Downloads a formatted Schedule 3 ledger spreadsheet including per-transaction commissions and ACB adjustments.
  - **Save / Print Year PDF:** Clean landscape print stylesheet formatted to fit all ledger columns across a single page width.

## How to Use

1. Download `index.html` (or open the live hosted page) and double-click it to open in any modern web browser.
2. Click **+ Add New Position** to add your non-registered stocks or ETFs.
3. Log your purchases, DRIP reinvestments, annual T3 Return of Capital (ROC) adjustments, and sales.
4. Click **💾 Save Logbook File** before closing your browser to permanently embed your updated records into your local `.html` file.

## Important Notes & Disclaimer

- **Non-Registered Accounts Only:** Tax-sheltered accounts (TFSA, RRSP, FHSA, RESP) do not require ACB tracking.
- **Identical Properties:** Per CRA rules, pool identical securities held across multiple non-registered brokerage accounts into the same ticker entry.
- **Informational Use Only:** This tool is provided for personal record keeping and educational purposes only and does not constitute tax or financial advice. Always verify figures against official T3/T5 slips and CRA Schedule 3 guidelines before filing.
