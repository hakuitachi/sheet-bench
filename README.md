[English](README.md) | [简体中文](README.zh-CN.md)

# Sheet Bench

**View Excel `.xlsx` and `.xlsm` workbooks inside IntelliJ-based IDEs.** The free core is the viewer, with frozen headers, formats, and search. Pro adds editing, verified save, and workbook comparison.

[![Release](https://img.shields.io/github/v/release/hakuitachi/sheet-bench?label=release&color=2E7D57)](https://github.com/hakuitachi/sheet-bench/releases/latest)
[![IDEs](https://img.shields.io/badge/IntelliJ%20IDEA%20%C2%B7%20PyCharm-2024.2%2B-1F4A36)](https://jetbrains-workbench.vercel.app/sheet-bench/)
[![Pro](https://img.shields.io/badge/Pro-%2439%20one--time-F0C14A)](https://www.creem.io/payment/prod_570n34Bmhz1EHXQwPZteRT)

![Sheet Bench demo: opening an xlsx with a frozen header, searching and filtering rows, editing a cell, verified save, and a side-by-side workbook diff](assets/demo.gif)

<p align="center">
  <a href="https://github.com/hakuitachi/sheet-bench/releases/download/v0.2.1/sheetbench-0.2.1.zip"><b>⬇ Download Free Core (v0.2.1 ZIP)</b></a>
  &nbsp;·&nbsp;
  <a href="https://www.creem.io/payment/prod_570n34Bmhz1EHXQwPZteRT"><b>★ Upgrade to Pro — $39 one-time</b></a>
  &nbsp;·&nbsp;
  <a href="https://jetbrains-workbench.vercel.app/"><b>🌐 Official Website</b></a>
</p>

Sheet Bench works in IntelliJ IDEA, PyCharm, and other IntelliJ-based IDEs, version 2024.2 and newer. CSV and TSV files keep the editors they already use. Legacy `.xls` files are not supported.

The demo is an illustration of the workflow. Viewing, frozen headers, and search and filter are in the free core. Inline editing, save, and workbook comparison are Pro features.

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

1. Download [`sheetbench-0.2.1.zip`](https://github.com/hakuitachi/sheet-bench/releases/download/v0.2.1/sheetbench-0.2.1.zip) from the [v0.2.1 release](https://github.com/hakuitachi/sheet-bench/releases/tag/v0.2.1). Do not unpack the zip.
2. Open **Settings** (on macOS, **Preferences**) and go to **Plugins**.
3. Click the gear icon, choose **Install Plugin from Disk…**, and select the zip.
4. Restart the IDE when prompted.

Path: Settings → Plugins → Gear → Install Plugin from Disk.

Activate Pro under **Settings → Tools → Sheet Bench**. Compare is also on **Tools → Compare Excel Workbooks…** when Pro is active.

## Install from the custom plugin repository

If you want the IDE to offer installs and updates, add the custom plugin repository yourself:

1. Open **Settings** (on macOS, **Preferences**) and go to **Plugins**.
2. Click the gear icon and choose **Manage Plugin Repositories…**.
3. Click **+**, add `https://jetbrains-workbench.vercel.app/updatePlugins.xml`, and confirm.
4. On the **Marketplace** tab, search for Sheet Bench and install or update it. Restart the IDE when prompted.

Path: Settings → Plugins → Gear → Manage Plugin Repositories. The plugin does not add this repository for you.

## Preview

![Sheet Bench showing an Excel worksheet with sheet tabs, formatted cells, and a frozen header row](assets/01-overview.png)

![Sheet Bench editing a worksheet and comparing it with another workbook](assets/02-edit-and-compare.png)

Editing and comparison in this preview are Pro features.

Workbook files stay in the IDE. There is no telemetry. The plugin itself makes network calls only for Pro license activation, validation, and deactivation against `https://api.creem.io/v1/client/licenses/`. The license key is stored in the IntelliJ PasswordSafe. The plugin does not check for updates and does not change IDE plugin-repository settings. If you add the custom plugin repository yourself, the IDE, not the plugin, requests `https://jetbrains-workbench.vercel.app/updatePlugins.xml` and may download the plugin zip from GitHub Releases. See the [privacy page](https://jetbrains-workbench.vercel.app/privacy/).

## Also

- [Worktree Workbench](https://github.com/hakuitachi/worktree-workbench) — git worktrees in one tool window. [Product page](https://jetbrains-workbench.vercel.app/worktree-workbench/).
- [Official Website](https://jetbrains-workbench.vercel.app/)
- [LabBench Index](https://labbench-index.vercel.app)
- [Draft & Ledger](https://draftledger.store)
