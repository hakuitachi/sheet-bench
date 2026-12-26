# Sheet Bench

View Excel `.xlsx` and `.xlsm` workbooks inside IntelliJ-based IDEs. The free core is the viewer. Pro adds editing, save, and workbook comparison.

![Sheet Bench showing an Excel worksheet with sheet tabs, formatted cells, and a frozen header row](assets/01-overview.png)

Sheet Bench works in IntelliJ IDEA, PyCharm, and other IntelliJ-based IDEs, version 2024.2 and newer. CSV and TSV files keep the editors they already use. Legacy `.xls` files are not supported.

## Free core and Pro

| Feature | Free core | Pro · $39 one-time |
|---|---|---|
| Open .xlsx and .xlsm, one tab per worksheet | Included | Included |
| Paged tables for large sheets | Included | Included |
| Merged cells, date and number formats, frozen header row | Included | Included |
| Search a sheet and filter matching rows | Included | Included |
| Edit values and formulas | — | Included |
| Insert or delete rows and columns | — | Included |
| Copy, paste, and fill down, including TSV ranges | — | Included |
| Save on a background thread | — | Included |
| Compare the open workbook with another workbook, cell by cell | — | Included |

Pro is a one-time license, not a subscription. [Buy Sheet Bench Pro](https://www.creem.io/payment/prod_570n34Bmhz1EHXQwPZteRT).

Saving keeps styles, formulas, charts, and other workbook parts when Apache POI can round-trip them. The original file is replaced only after the new file has been fully written and opened successfully.

Product page: [https://jetbrains-workbench.vercel.app/sheet-bench/](https://jetbrains-workbench.vercel.app/sheet-bench/)

## Install Plugin from Disk

1. Download `sheetbench-0.2.0.zip` from the [latest release](https://github.com/hakuitachi/sheet-bench/releases/latest). Do not unpack the zip.
2. Open **Settings** (on macOS, **Preferences**) and go to **Plugins**.
3. Click the gear icon, choose **Install Plugin from Disk…**, and select the zip.
4. Restart the IDE when prompted.

Path: Settings → Plugins → Gear → Install Plugin from Disk.

Activate Pro under **Settings → Tools → Sheet Bench**. Compare is also on **Tools → Compare Excel Workbooks…** when Pro is active.

## Preview

![Sheet Bench editing a worksheet and comparing it with another workbook](assets/02-edit-and-compare.png)

Editing and comparison in this preview are Pro features.

Workbook files stay in the IDE. There is no telemetry. In 0.2.0, the only network calls are Pro license activation, validation, and deactivation against `https://api.creem.io/v1/client/licenses/`. The license key is stored in the IntelliJ PasswordSafe. See the [privacy page](https://jetbrains-workbench.vercel.app/privacy/).

## Also

- [Worktree Workbench](https://jetbrains-workbench.vercel.app/worktree-workbench/) — git worktrees in one tool window.
- [LabBench Index](https://labbench-index.vercel.app)
- [Draft & Ledger](https://draftledger.store)
