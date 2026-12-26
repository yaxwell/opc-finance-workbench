<h1 align="center">技赏 OPC 记账工作台</h1>

<p align="center">
  <b>为一人公司而生的本地财务工作台（非开源 · 试用版需联系获取授权）。</b><br>
  票据导入、凭证过账、报表与申报底稿全部在本机完成；数据不出本机。
</p>

<p align="center">
  <a href="https://jishangtech.com"><img src="https://img.shields.io/badge/网站-jishangtech.com-176b75?style=flat-square" alt="jishangtech.com"></a>
  <img src="https://img.shields.io/badge/公众号-技赏科技JsTech-07c160?style=flat-square" alt="公众号 技赏科技JsTech">
  <img src="https://img.shields.io/badge/授权-商业专有%20·%20非开源-d97706?style=flat-square" alt="商业专有 · 非开源">
  <img src="https://img.shields.io/badge/版本-v1.5.1-176b75?style=flat-square" alt="v1.5.1">
  <img src="https://img.shields.io/badge/平台-Windows%2064%20位%20%7C%20macOS%2013.5%2B-176b75?style=flat-square" alt="Windows 64 位 | macOS 13.5+">
  <a href="https://github.com/yaxwell/opc-finance-workbench/releases/latest"><img src="https://img.shields.io/badge/下载-GitHub%20Releases-d97706?style=flat-square&logo=github" alt="GitHub Releases"></a>
</p>

<p align="center">
  <a href="#重要声明非开源软件">重要声明</a> ·
  <a href="#下载">下载</a> ·
  <a href="#快速上手">快速上手</a> ·
  <a href="#授权与试用">授权与试用</a> ·
  <a href="#功能与边界">功能与边界</a> ·
  <a href="#数据与隐私">数据与隐私</a> ·
  <a href="#联系我们">联系我们</a>
</p>

<br>

## 重要声明：非开源软件

> **本软件是技赏科技（[jishangtech.com](https://jishangtech.com)）的闭源商业软件，不是开源项目。**
>
> - 本仓库**不包含软件源代码**，仅用于发布产品说明、使用条款、版本说明与安装包下载入口（GitHub Releases）。
> - **授权方式**：免费试用 3 天（按机器计，功能完整）；正式使用需通过微信 **JiShangTech** 或微信公众号「**技赏科技JsTech**」联系我们获取激活码（`OPC-` 开头的 20 位码，一码绑定一台电脑）。
> - 除随包《授权条款》明确允许的用途外，禁止反编译、逆向工程、修改绕过授权、复制分发、转售出租或共享激活码。
> - 商业使用与批量采购（代账机构、企业 3 个授权以上、嵌入其他产品、二次开发、私有化部署、教学培训等）须事先取得我们的书面授权。
> - 安装包内置的第三方组件（React、Tesseract.js、PDF.js、Node.js 等）仍适用其各自许可，详见 [`THIRD-PARTY-NOTICES.txt`](THIRD-PARTY-NOTICES.txt)。

完整条款见 [`LICENSE`](LICENSE)（仓库与分发声明）及随包授权条款 [`docs/EULA-Windows.txt`](docs/EULA-Windows.txt) / [`docs/EULA-macOS.txt`](docs/EULA-macOS.txt)。

## 下载

安装包发布在 [GitHub Releases](https://github.com/yaxwell/opc-finance-workbench/releases/latest)，**不提交进 Git 历史**（包内含预编译运行时，体积较大）。

| 平台 | 发布文件 | 大小 | 系统要求 |
| --- | --- | --- | --- |
| Windows 64 位 | `OPCFinanceAgent_Portable_1.5.1_Windows-x64.zip` | 43.5 MB | Windows 64 位（x64），包内自带 Node.js 运行时，无需安装其他依赖 |
| macOS 通用 | `OPCFinanceAgent_1.5.1_macOS-universal.zip` | 87.2 MB | macOS 13.5 及以上，同时支持 Apple 芯片（arm64）与 Intel 64 位（x64） |

> Release 附件名使用 ASCII；解压后的顶层目录分别为 `TransparentFinanceAgent/`（Windows，内含 `启动记账工作台.bat`）与 `技赏 OPC 记账工作台/`（macOS，内含 `启动记账工作台.command`）。

**下载后请校验 SHA-256**（与 Release 附件 `SHA256SUMS.txt` 及仓库内 [`SHA256SUMS.txt`](SHA256SUMS.txt) 一致）：

```text
ffd4f7138688920594f26c397e0e9604f04317cc9afb7200501bf6ee3183f2dd  OPCFinanceAgent_Portable_1.5.1_Windows-x64.zip
0e8dca112e0c2dd591b94e4ab413effc880df95013b940daa78883464bcaf800  OPCFinanceAgent_1.5.1_macOS-universal.zip
```

```bash
# macOS / Linux：把两个 zip 与 SHA256SUMS.txt 放在同一目录后
shasum -a 256 -c SHA256SUMS.txt

# Windows PowerShell
Get-FileHash .\OPCFinanceAgent_Portable_1.5.1_Windows-x64.zip -Algorithm SHA256
```

> macOS 包由终端启动，未做 Apple 开发者签名与公证：若系统拦截，请先核实文件来源与校验值，再按 Apple 官方说明前往「系统设置 → 隐私与安全性」处理本次打开；如出现恶意软件或文件损坏警告，请停止运行并重新核对文件，不要关闭系统安全保护。

## 快速上手

**Windows 64 位**

1. 将 ZIP 完整解压到本机可写目录（不要在压缩包里直接双击运行）。
2. 双击 `启动记账工作台.bat`；通过授权检查后自动打开 `http://127.0.0.1:3000`。
3. 使用期间保留启动窗口；确认页面右下角显示「已保存」后再关闭。

详细说明：[`docs/QUICKSTART-Windows.txt`](docs/QUICKSTART-Windows.txt)

**macOS（通用便携版）**

1. 将 ZIP 原样传到 Mac，用访达双击解压，保留整个文件夹。
2. 双击 `启动记账工作台.command`（首次打开若被拦截，见上方提示处理）。
3. 终端显示就绪后自动打开默认浏览器；保持终端窗口，按 `Control + C` 退出。

详细说明：[`docs/QUICKSTART-macOS.txt`](docs/QUICKSTART-macOS.txt)。数据目录为 `~/Library/Application Support/JiShangOPC/data`，授权目录为 `~/Library/Application Support/JiShangOPC/license`。

**首次使用**：到「申报助手」填写主体档案（公司全称、税号），再到「自动记账」建立期初，然后在「智能票据」导入第一张票据。导入仅支持一份 PDF / PNG / JPEG / BMP / WebP，单份不超过 32 MB。

## 授权与试用

| 项目 | 说明 |
| --- | --- |
| 试用 | 新机器首次登记免费试用 **3 天**，功能完整；按机器计，重装不会重置 |
| 正式授权 | `OPC-` 开头的 20 位激活码（`OPC-XXXX-XXXX-XXXX-XXXX-XXXX`，共 5 组），由技赏科技客服统一签发，一码绑定一台电脑 |
| 激活流程 | 双击 `查看机器码.bat` / `查看机器码.command` → 把机器码发给微信 **JiShangTech** → 获取激活码 → 双击 `激活工作台` 输入 |
| 在线校验 | 激活与运行期间每 60 秒与授权服务器心跳；吊销 / 续期即时生效 |
| 断网宽限 | 连续 14 天未联网校验才要求重新联网（7 天起提示，联网后自动恢复） |
| 离线激活 | 无法联网的电脑可联系客服获取「许可证文件」离线激活 |
| 换机换绑 | 换电脑或重装系统后机器码变化，联系微信 JiShangTech 办理换绑 |
| macOS 机器码 | 由 Mac 平台 UUID 在本机计算生成，原始 UUID 不会发送给授权服务器 |

授权相关说明（机器码、试用、宽限期、常见问题）见 [`docs/ACTIVATION.md`](docs/ACTIVATION.md)。

> 请勿对外发送已激活目录、`data` 目录、`tools/license/license.json` 或 Mac 的授权目录。Windows 上已绑定的授权不会自动转移到 Mac，两台电脑也不会自动同步账套。

## 功能与边界

- **智能票据**：PDF 读取文字层，图片用本地 OCR（简体中文 + 英文）；原件本地归档，同一原件与重复票号拦截，已入账票据可从票面或账簿下载原件。
- **自动记账**：导入票据确认后自动生成凭证；序时账 / 分类账双视图；期初建账、内部资金划转等。
- **经营分析**：驾驶舱、经营看板，报表由账簿实时生成，不预置任何演示或合成数据。
- **申报助手**：按季度生成申报底稿、简算与核对提示，可导出 CSV。
- **合规体检**：8 类检查并附法规依据，可导出底稿 CSV。
- **备份与恢复**：手动完整备份（含账套及关联原件）、每日自动快照、恢复前快照；并发写入冲突检查。

**边界说明**：本工具只生成核对底稿，**不代办申报、不连接税务系统、不自动提交**。票号、购销方向、金额、日期与科目需人工复核；简算针对小规模按季申报等特定情形，不能替代对纳税人资格、专票、减免、合同、实际预缴款和税务调整的人工判断。真实业务请由财务人员复核。

## 数据与隐私

- 票据、账套、报表全部保存在本机，**不上传任何服务器**；便携包已内置运行环境、OCR 语言文件与 PDF 解析器，记账与识别无需配置大模型 API。
- 联网仅用于：首次试用登记、激活、授权状态心跳（仅传输机器码、产品版本与授权相关信息）。
- 数据未加密：请保护好电脑与备份介质，定期把备份复制到其他磁盘。

| | Windows | macOS |
| --- | --- | --- |
| 账套 | 解压目录下 `data/ledger-state.json` | `~/Library/Application Support/JiShangOPC/data/ledger-state.json` |
| 原件 | 解压目录下 `data/originals` | `~/Library/Application Support/JiShangOPC/data/originals` |
| 备份 | 解压目录下 `data/backups` | `~/Library/Application Support/JiShangOPC/data/backups` |
| 授权状态 | 解压目录下 `tools/license/license.json` | `~/Library/Application Support/JiShangOPC/license/license.json` |

从 Windows 迁移到 Mac：先在 Windows 工作台「备份与恢复」创建完整手动备份，把 `data/backups` 下整个 `手动-时间戳` 文件夹复制到 Mac 的 `.../JiShangOPC/data/backups`，再从 Mac 工作台选择该备份恢复；**不要**迁移 `license.json` 或机器码。

## 版本说明

当前版本 **v1.5.1（2026-12-26）**，完整历史见 [`docs/RELEASE_NOTES.txt`](docs/RELEASE_NOTES.txt)。要点：

- 预编译版本，页面与账套共用本机 `3000` 端口，关闭窗口即退出。
- 原件本地归档、凭证下载、同一原件及重复票号拦截、待确认票据移除。
- 保存状态提示、并发写入冲突检查、自动快照与手动完整备份。
- 修复零税额过账、已过账分录回显、期初更新、营业外收入重复计入、投资收益分类、冲减发生额、内部资金划转和征期截止日提前跳转等问题。
- 申报简算条件提示、费用核对提示、买卖合同金额手动核对、底稿与账簿利润口径统一。
- Windows 与 macOS「关于」页说明统一为「申报底稿 + 人工填报」：只生成本机核对底稿，不连接税务系统、不自动提交；两平台授权条款中的数据范围表述同步修正，macOS 包内补充 `版本说明.txt`。
- macOS 13.5 及以上通用便携版：内置 Apple 芯片（arm64）与 Intel 64 位（x64）运行时；授权状态与数据落盘到 `~/Library/Application Support/JiShangOPC`。

> 从 v1.5.0 升级：先关闭旧工作台并复制备份旧目录，将旧目录的 `data` 整个复制到尚未录入数据的新目录，不要覆盖有账目的目录；首次运行核对余额和凭证数量。旧版只留文件名的票据不能凭空还原原件，请保留旧发票。

## 仓库内容

| 路径 | 说明 |
| --- | --- |
| [`README.md`](README.md) | 本文件：产品与下载说明 |
| [`LICENSE`](LICENSE) | 专有软件许可与分发声明（非开源） |
| [`SHA256SUMS.txt`](SHA256SUMS.txt) | 发布包 SHA-256 校验值 |
| [`THIRD-PARTY-NOTICES.txt`](THIRD-PARTY-NOTICES.txt) | 第三方组件许可（React、Tesseract.js、PDF.js、Node.js 等） |
| [`docs/ACTIVATION.md`](docs/ACTIVATION.md) | 机器码、试用、激活、换绑说明 |
| [`docs/QUICKSTART-Windows.txt`](docs/QUICKSTART-Windows.txt) / [`docs/QUICKSTART-macOS.txt`](docs/QUICKSTART-macOS.txt) | 随包使用说明 |
| [`docs/EULA-Windows.txt`](docs/EULA-Windows.txt) / [`docs/EULA-macOS.txt`](docs/EULA-macOS.txt) | 随包软件许可与使用条款 |
| [`docs/RELEASE_NOTES.txt`](docs/RELEASE_NOTES.txt) | 版本说明 |
| [`SECURITY.md`](SECURITY.md) | 安全问题报告方式 |

发布前已做的核验：两个 ZIP 均通过完整性测试（`unzip -t`）；macOS 包在 Apple 芯片 Mac 上以模拟授权服务完成机器码生成、3 天试用登记、工作台启动、页面渲染、「关于」页文案核对与主体档案保存落盘冒烟测试，x64 运行时已确认可在 Rosetta 下启动；Windows 包为交叉核对包结构、编码（批处理 GBK 与文档 UTF-8 BOM）、运行时脚本与静态资源，未在 Windows 实机重新验收。

## 联系我们

- 官网：[https://www.jishangtech.com](https://jishangtech.com)
- 微信公众号：**技赏科技JsTech**（关注后留言）
- 客服微信：**JiShangTech**（添加时请备注「OPC记账」）
- GitHub Issue：仅用于反馈下载、文档与可复现问题；**激活码签发、换绑、续期、批量采购**请通过以上方式联系我们。

## English Summary

**OPC Finance Workbench** by JishangTech ([jishangtech.com](https://jishangtech.com)) is a **proprietary, closed-source** local finance workbench for one-person companies. This repository hosts documentation, license terms, checksums and download links (GitHub Releases) only — it does **not** contain the application source code and is **not** open source. A 3-day per-machine trial is available; a licensed activation code (`OPC-` + 20 characters, one code per machine) is issued by our team after you contact us on WeChat (`JiShangTech`, note "OPC记账") or via the WeChat public account 「技赏科技JsTech」. Commercial use, bulk licensing, redistribution and reverse engineering require prior written authorization. Third-party components bundled in the portable packages remain under their respective licenses (see `THIRD-PARTY-NOTICES.txt`).
