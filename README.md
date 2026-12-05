<div align="center">
  <img src="assets/lunasoft-erp-banner.svg" width="100%" alt="LUNASOFT ERP: sales, POS, inventory, accounting and HR for businesses in Azerbaijan" />
  <p><strong>Business management for shops, restaurants, distributors and manufacturers in Azerbaijan: fiscal POS, inventory, purchasing, accounting, tax and HR in one system.</strong></p>

  <p>
    <a href="https://github.com/lunasoft-llc/luna-erp/releases/latest"><img src="https://img.shields.io/github/v/release/lunasoft-llc/luna-erp?style=for-the-badge&label=release&color=5266cc" alt="Latest release" /></a>
    <a href="https://github.com/lunasoft-llc/luna-erp/releases/latest"><img src="https://img.shields.io/github/downloads/lunasoft-llc/luna-erp/total?style=for-the-badge&label=downloads&color=555" alt="Downloads" /></a>
    <img src="https://img.shields.io/badge/platform-Windows%20x64-555?style=for-the-badge" alt="Windows x64" />
    <img src="https://img.shields.io/badge/interface-Azərbaycan%20dili-555?style=for-the-badge" alt="Interface in Azerbaijani" />
  </p>

  <p>
    <a href="https://github.com/lunasoft-llc/luna-erp/releases/latest"><strong>Download</strong></a> ·
    <a href="https://lunasoft.az/en/products/lunasoft-erp">Product page</a> ·
    <a href="#features">Features</a> ·
    <a href="https://github.com/lunasoft-llc/luna-erp/releases">Release notes</a> ·
    <a href="https://lunasoft.az/en">LUNASOFT</a>
  </p>
</div>

---

## Why LUNASOFT ERP

- **Built for Azerbaijan.** Fiscal cash registers, e-qaimə, VÖEN, VAT reports and bank statement import work out of the box, and the whole interface is in Azerbaijani.
- **The till keeps selling.** When the server or the network is down, the POS continues; offline sales are completed and fiscalised when the connection returns, and a sale is never fiscalised twice.
- **One system instead of five.** Sales, purchasing, stock, accounting, debts, HR and CRM share one database, so a sale updates the stock, the ledger and the customer's debt at once.
- **Runs on your own computer.** One PC for a single shop, or a server with POS clients on the local network. Your data stays on your premises.

<img src="assets/lunasoft-erp-architecture.svg" width="100%" alt="LUNASOFT ERP deployment: one server runs the API, web app, database and background jobs; POS client computers open the server in a browser over HTTPS on the local network; fiscal cash registers, receipt printers and scales connect to the POS" />

## Features

### Point of sale and restaurants

- Terminals with their own warehouse, payment account, printer and fiscal device; a new terminal joins only after an administrator approves it.
- Retail, wholesale and dealer price levels, permission-based price changes and manager approval for large discounts.
- Quick buttons for best sellers, returns by scanning the receipt, cash drawer and end-of-day count with Z report.
- Restaurant mode: tables, a floor plan editor, shared open bills and orders routed to kitchen and bar printers.

### Fiscal devices and printing

- Fiscal cash registers: **AzSmart**, **Caspos**, **WizardPOS** and **Omni**. Company, VÖEN, unit and tax regime go onto the receipt automatically.
- Receipts with fiscal ID and verification QR code, printed from the browser or through the print agent.
- Label scales (CAS PLU, Rongta) and weighted barcodes.

### Inventory and purchasing

- Stock movements, adjustments, two-step transfers between warehouses and goods receipt.
- Low-stock lists with supplier orders over WhatsApp, expiry date warnings and automatic shelf labels when prices change.
- Requisitions, purchase orders, supplier invoices with three-way matching, and import of several e-qaimə files at once.

### Accounting, tax and debts

- General ledger, period closing, bank reconciliation, cash flow and financial statements; POS and payment postings go to the ledger automatically.
- E-qaimə, bank statement and simplified tax integration, unclaimed input VAT report and VAT deposit account import.
- Customer and supplier debts with opening balances from CSV, a daily credit list and printable statements.

### CRM, HR and production

- Sales funnel, leads, a Kanban board of opportunities, quotes, campaigns and a 360° customer profile with loyalty points.
- Employees, configurable pay rates, payroll and signed leave orders.
- Bills of materials, routings, material consumption, lot tracking and production orders.

### AILA assistant

- A daily briefing with alerts and ready suggestions across sales, stock, purchasing, debts, bank, VAT, HR and production.
- Reads invoices, receipts and bank statements and prepares draft documents for one-tap approval in Telegram or by email.

### Security and operations

- Roles and permissions down to every menu item and page, two-step sign-in (MFA) and separation of data by branch.
- Runs as a Windows service; daily backups and a backup before every update. The data folder is closed to ordinary Windows users.

## Install

1. Download the installer (`LUNASOFT_ERP_Setup_v<version>.exe`) from the [latest release](https://github.com/lunasoft-llc/luna-erp/releases/latest) and run it as an administrator.
2. Choose the mode:
   - **Standalone**: everything on one computer.
   - **Server**: the system and the database, served to the local network over HTTPS.
   - **Client**: a POS or office computer that opens the server in the browser.
3. On the server or standalone computer, choose the database: **SQLite** (default) or **PostgreSQL**.
4. Activate your license. Licenses can also be activated offline with a license file.

| | Location |
|---|---|
| Application | `C:\Program Files\LUNASOFT.AZ\ERP` |
| Database, configuration, backups and uploads | `%ProgramData%\LUNASOFT.AZ\ERP` |

The application is self-contained: .NET does not need to be installed. Updates keep the database and the configuration.

### Verify your download

Every release includes a `.sha256` file next to the installer. In PowerShell:

```powershell
Get-FileHash .\LUNASOFT_ERP_Setup_v*.exe -Algorithm SHA256
```

Compare the hash with the one in the `.sha256` file or in the release notes before installing.

## Licensing

LUNASOFT ERP is commercial software. A license is bound to the computer and decides which modules, POS modes and how many POS devices are available; modules outside the license are hidden. If the license server cannot be reached, the system keeps working for 30 days from the last confirmation. Licenses are sold on the [product page](https://lunasoft.az/en/products/lunasoft-erp).

## About this repository

This is the official binary distribution channel for LUNASOFT ERP: installers, checksums and release notes. The application source code is maintained privately, and source contributions are not accepted here.

- Bug reports and feature requests: [Issues](https://github.com/lunasoft-llc/luna-erp/issues).
- Security problems: report them privately, see [SECURITY.md](SECURITY.md).

## Publisher

LUNASOFT ERP is an official product of [LUNASOFT](https://lunasoft.az/en), Baku, Azerbaijan.

Copyright © 2026 LUNASOFT. All rights reserved.
