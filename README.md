<div align="center">
  <img src="docs/media/cashbook.svg" width="64" height="64" alt="">
  <h1>CashBook</h1>
  <p>A local-first desktop ledger for bank accounts, statements, and everyday transactions.</p>
  <p>
    <a href="https://github.com/Shubh-27/cashbook/releases/latest">Download CashBook</a> ·
    <a href="#demo">Watch the demo</a> ·
    <a href="#run-from-source">Run from source</a>
  </p>
  <p>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-0f766e" alt="MIT license"></a>
    <a href="https://github.com/Shubh-27/cashbook/releases/latest"><img src="https://img.shields.io/github/v/release/Shubh-27/cashbook?color=0f766e" alt="Latest GitHub release"></a>
  </p>
</div>

![CashBook dashboard with a demo checking account and recent transactions](docs/media/dashboard.webp)

CashBook brings bank statements and manual entries into one desktop ledger. Import a statement, review the rows before saving, then use the ledger to search, edit, and export your records. CashBook processes statements locally and stores ledger data in SQLite on your device.

## Demo

[![Play the 1 minute 18 second CashBook walkthrough](docs/media/demo-poster.jpg)][demo-player]

**[Play the narrated walkthrough (1:18)][demo-player]** · [MP4 file](docs/media/cashbook-demo.mp4)

| Time | What you’ll see |
| --- | --- |
| 0:00 | The desktop app and its local architecture |
| 0:12 | Selecting a CSV, an account, and a saved import profile |
| 0:22 | Mapping bank memo to notes and refreshing the preview |
| 0:37 | Excluding a row, then saving the three selected transactions |
| 0:55 | Adding a manual debit with an existing description |
| 1:05 | Downloading the Excel workbook and tracing the export through SQLite and ClosedXML |

The demo uses fictional transactions. Music by Sascha Ende, *Happy Beats / Business Moves Vol. 12*, trimmed and faded. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Artist](https://ende.app/en)

[demo-player]: https://cdn.jsdelivr.net/gh/Shubh-27/cashbook@main/docs/media/cashbook-demo.mp4

## Screenshots

| Review a statement | Browse the ledger |
| :---: | :---: |
| [![Import review showing three rows selected and one excluded](docs/media/statement-review.webp)](docs/media/statement-review.webp) | [![Ledger showing three imported transactions and a manually added debit](docs/media/transaction-ledger.webp)](docs/media/transaction-ledger.webp) |
| Map bank columns, check debits and credits, and choose what to import. | View accounts, descriptions, debit and credit amounts, and notes together. |

## Features

- **Statement import.** Load CSV, XLS, or XLSX statements, reuse versioned mappings, review duplicate flags, and save the rows you select.
- **Accounts and transactions.** Track multiple accounts, add debits and credits, reuse descriptions, and search or filter the ledger.
- **Excel export.** Download a workbook from the ledger. CashBook builds it locally with ClosedXML.
- **Local data.** Back up or restore the SQLite database from the app.

## Install

Get the installer for **Windows x64** or **macOS Apple Silicon** from [GitHub Releases](https://github.com/Shubh-27/cashbook/releases/latest). Packaged builds use GitHub Releases for app updates.

## Run from source

Install **Git**, **Node.js 20+** with npm, and the **.NET 10 SDK**. CashBook uses Git submodules for the frontend, backend, and Electron shell.

```sh
git clone --recurse-submodules https://github.com/Shubh-27/cashbook.git
cd cashbook
npm run install:all
npm run dev
```

For an existing clone, run `git submodule update --init --recursive` before installing dependencies. The dev command starts Vite on port 5173 and the ASP.NET Core API on port 5050, then opens Electron once both are ready.

## How it works

| Component | Responsibility |
| --- | --- |
| [Electron](electron) | Hosts the desktop window and starts the bundled API in packaged builds. |
| [React frontend](frontend) | Provides the dashboard, statement import, transaction ledger, and export controls. |
| [ASP.NET Core backend](backend) | Parses statements, validates import batches, and builds Excel workbooks. |
| SQLite | Stores accounts, profiles, import batches, and transactions on the device. |

Statement analysis applies the saved column mapping and checks for duplicates. Saving commits the selected rows and their import batch. Excel export reads from the ledger, so it includes imported entries and manually added transactions.

## Development

Run these checks from the repository root.

```sh
dotnet test backend/backend.slnx
npm --prefix frontend run typecheck
npm --prefix frontend run lint
npm --prefix frontend test
```

| Command | Purpose |
| --- | --- |
| `npm run dev:backend` | Run the API by itself. |
| `npm run dev:frontend` | Run Vite by itself. |
| `npm run dev:electron` | Launch Electron after the API and frontend are running. |
| `npm run build-windows` | Build the Windows package on Windows with PowerShell. |
| `npm run build-mac` | Build the macOS package on macOS. |

Desktop packages are written to `electron/dist/`. Tagged releases are built by the [release workflow](.github/workflows/release.yml).

## Contributing

Open an [issue](https://github.com/Shubh-27/cashbook/issues) to report a bug or discuss a change. For import bugs, include the statement format, the steps to reproduce the issue, and a sample with fictional data.

## License

CashBook is distributed under the [MIT License](LICENSE).
