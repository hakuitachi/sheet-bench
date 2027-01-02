[English](README.md) | [简体中文](README.zh-CN.md)

# Sheet Bench

**在 IntelliJ IDEA、PyCharm 和其他 IntelliJ 平台 IDE（2024.2+）里查看、编辑和比较 Excel `.xlsx` 和 `.xlsm` 工作簿。** 先用免费查看器，需要编辑或比较时再升级。

1. **免费安装：** [下载 v0.2.1 ZIP](https://github.com/hakuitachi/sheet-bench/releases/download/v0.2.1/sheetbench-0.2.1.zip)，打开 **Settings → Plugins → 齿轮图标 → Install Plugin from Disk…**，选中 zip（不要解压），按提示重启 IDE，然后在 IDE 中打开 Excel 文件。[通过自定义插件仓库安装 →](#通过自定义插件仓库安装)
2. **升级 Pro：** [购买 Sheet Bench Pro，一次性 $39](https://www.creem.io/payment/prod_570n34Bmhz1EHXQwPZteRT)，即可编辑值和公式、保存修改，以及逐单元格比较两个工作簿。不是订阅。在 **Settings → Tools → Sheet Bench** 激活许可证。

[产品页](https://jetbrains-workbench.vercel.app/sheet-bench/) · [免费核心和 Pro 对比](#免费核心和-pro)

[![Release](https://img.shields.io/github/v/release/hakuitachi/sheet-bench?label=release&color=2E7D57)](https://github.com/hakuitachi/sheet-bench/releases/latest)

披露：本插件由作者发布。

![Sheet Bench 流程示意：打开 xlsx、搜索筛选、编辑单元格、保存和比较工作簿](assets/demo.gif)

适用于 IntelliJ IDEA、PyCharm 和其他 IntelliJ 平台 IDE，2024.2 及以上。CSV 和 TSV 仍使用原来的编辑器。不支持旧版 `.xls`。当前版本 **0.2.1**。尚未上架 JetBrains Marketplace。

上面的演示是流程示意，不是实时 IDE 录屏。查看、冻结表头、搜索和筛选属于免费核心。编辑、保存和比较属于 Pro。

## 免费核心和 Pro

| 功能 | 免费核心 | Pro · 一次性 $39 |
|---|---|---|
| 打开 .xlsx 和 .xlsm，每个工作表一个标签页 | 包含 | 包含 |
| 大表分页显示 | 包含 | 包含 |
| 合并单元格、日期和数字格式、可选冻结表头 | 包含 | 包含 |
| 搜索工作表并筛选匹配行 | 包含 | 包含 |
| 编辑值和公式 | — | 包含 |
| 插入或删除行和列 | — | 包含 |
| 复制、粘贴和向下填充 | — | 包含 |
| 保存 | — | 包含 |
| 与另一个工作簿逐单元格比较 | — | 包含 |

Pro 是一次性许可证，不是订阅。[购买 Sheet Bench Pro](https://www.creem.io/payment/prod_570n34Bmhz1EHXQwPZteRT)。

产品页：[https://jetbrains-workbench.vercel.app/sheet-bench/](https://jetbrains-workbench.vercel.app/sheet-bench/)

## 通过自定义插件仓库安装

1. 打开 **Settings**（macOS 上是 **Preferences**），进入 **Plugins**。
2. 点击齿轮图标，选择 **Manage Plugin Repositories…**。
3. 点击 **+**，添加 `https://jetbrains-workbench.vercel.app/updatePlugins.xml` 并确认。
4. 在 **Marketplace** 标签页搜索 Sheet Bench，安装或更新。按提示重启 IDE。

插件不会自动添加这个仓库。

## 从磁盘安装

1. 从 [v0.2.1 release](https://github.com/hakuitachi/sheet-bench/releases/tag/v0.2.1) 下载 [`sheetbench-0.2.1.zip`](https://github.com/hakuitachi/sheet-bench/releases/download/v0.2.1/sheetbench-0.2.1.zip)。不要解压。
2. 打开 **Settings**（macOS 上是 **Preferences**），进入 **Plugins**。
3. 点击齿轮图标，选择 **Install Plugin from Disk…**，选中这个 zip。
4. 按提示重启 IDE。

Pro 在 **Settings → Tools → Sheet Bench** 激活。Pro 启用后，也可以从 **Tools → Compare Excel Workbooks…** 比较工作簿。

## 预览

![Sheet Bench 示意：工作表、格式和冻结的表头行](assets/01-overview.png)

![Sheet Bench 示意：编辑工作表并与另一个工作簿比较](assets/02-edit-and-compare.png)

预览中的编辑和比较是 Pro 功能。

## 隐私

工作簿留在 IDE 内。没有遥测。插件自身只在 Pro 许可证激活、校验和停用时访问网络。详见[隐私页](https://jetbrains-workbench.vercel.app/privacy/)。
