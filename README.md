# 报销鸭 SlipDuck — 发布与反馈中心

Windows / macOS 纯本地电子发票整理桌面工具：**断网可用、免登录、0 云端上传**。

> 本仓库仅用于发布官方编译的桌面安装包、更新日志与问题反馈（Issues），不含商业版源代码。

## 立即下载最新版

- **官方产品主页**：[https://mark-shuai.github.io/slipduck/](https://mark-shuai.github.io/slipduck/)
- **独立开发者**：榆木（[@Mark-shuai](https://github.com/Mark-shuai)）
- **Pro 买断版离线激活码（面包多 · 付款即自动发码）**：[https://mbd.pub/o/bread/YZaZl5pxZw==](https://mbd.pub/o/bread/YZaZl5pxZw==)
- **爱发电官方主页（赞助支持 / 备用）**：[https://ifdian.net/a/slipduck](https://ifdian.net/a/slipduck)
- **安装包直链**：前往右侧 **[Releases 发布页](https://github.com/Mark-shuai/slipduck/releases/latest)** 下载对应系统安装包：
- **国内高速网盘备用（免登录不限速，含 Win / Mac 全版本）**：请前往 **[官网下载弹窗](https://mark-shuai.github.io/slipduck/)** 一键获取（自动复制提取码，防止网盘外链被批量扫刷）

- **macOS（Apple Silicon M1–M4）**：`SlipDuck_*_aarch64.dmg`（约 7.7 MB）
- **macOS（Intel 芯片）**：`SlipDuck_*_x64.dmg`（约 7.8 MB）
- **Windows 10 / 11（64 位）**：`SlipDuck_*_x64-setup.exe`（约 4.5 MB）或 `*_x64_zh-CN.msi`（约 5.5 MB）

## 核心功能

- **主流票据离线直读**：支持国税数电票（PDF / OFD / XML）、传统增值税专票/普票、12306 铁路电子客票、航空电子客票行程单、滴滴/高德网约车发票与行程单、高速 ETC 通行费及汽车客运票；Windows / macOS 扫描件与拍照小票优先调用系统原生离线 OCR。
- **防重拦截、行程单配对与抬头体检**：20 位票号查重 + 跨月历史已报销台账防重；滴滴发票与行程单自动配对不重算金额；自动核对购买方抬头（揪出“个人”或错抬头）。
- **积木命名预设与一键撤回**：内置 4 套财务/报销命名预设并支持保存自定义预设；原地批量改名支持 `⌘Z / Ctrl+Z` 及重启后原子撤回。
- **财务 Excel、A4 报销封面单与一键打包交财务**：导出含购买方抬头、`=SUM` 公式与人民币大写的 3 页 Excel；A4 `2合1 / 4合1` 自动附带首页标准财务《费用报销封面单》（含类目汇总、大写金额与四栏签字表）；一键打包交财务 ZIP。

## 首次打开系统提示处理

- **macOS**：将应用拖入「应用程序」后，首次右键点击图标选择「打开」；若仍提示已损坏，可在终端执行：
  ```bash
  xattr -cr "/Applications/报销鸭 SlipDuck.app"
  ```
- **Windows**：若出现 Windows Defender SmartScreen 提示框，点击左侧「更多信息」→「仍要运行」即可。

## 问题反馈与新票种适配

如遇到特定发票未能准确识别，请在 [Issues](https://github.com/Mark-shuai/slipduck/issues) 提交说明（提交前请注意打码隐去个人与公司敏感信息）。
