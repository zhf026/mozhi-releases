<div align="center">

# 墨知 Mozhi

**本地优先的 PDF 阅读与知识工作台**

读文献、记笔记、建知识库、问 AI —— 在一个窗口里完成，核心能力离线可用。

[![最新版本](https://img.shields.io/github/v/release/zhf026/mozhi-releases?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&color=2563eb)](https://github.com/zhf026/mozhi-releases/releases/latest)
![平台](https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows%2010%2F11%20x64-4b5563)
![安装包](https://img.shields.io/badge/%E5%AE%89%E8%A3%85%E5%8C%85-184.5%20MB-4b5563)

[![下载最新版](https://img.shields.io/badge/%E2%AC%87%20%E4%B8%8B%E8%BD%BD%E6%9C%80%E6%96%B0%E7%89%88-Windows%20x64-2563eb?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/zhf026/mozhi-releases/releases/latest)

<img src="docs/images/ai-assistant.png" alt="墨知 AI 助手：结合知识库检索回答，右侧为引用来源与检索设置" width="100%">

</div>

## 核心能力

| 能力 | 说明 |
| --- | --- |
| **阅读与批注，写回 PDF** | 基于 PDFium 的原生渲染与文字层。高亮、涂写、批注直接写回 PDF 原生批注，原文件就是唯一数据源；缩放、旋转不改变批注锚点。 |
| **PDF 打开密码** | 可为 PDF 设置、修改或移除打开密码（AES-128），也能直接输入密码打开加密文档。应用不保存密码，每次打开需手动输入。 |
| **笔记与原文双向互链** | 所见即所得 Markdown（Milkdown），支持公式、表格、代码高亮与图片。笔记中的摘录可一键跳回 PDF 对应页码，PDF 批注也能反向关联笔记。 |
| **可溯源的知识库** | 本地 BGE-M3 向量 + 关键词混合检索（RRF 融合）。AI 回答带引用编号，点开即定位到 PDF 页码或笔记段落。 |
| **AI 助手，本地在线都行** | 内置 llama.cpp（CPU / Vulkan 加速），本地 GGUF 模型离线对话；也支持 DeepSeek、Qwen 等 OpenAI 兼容在线模型，上下文超限时自动压缩更早历史。 |
| **扫描件也能读** | 基于 MinerU 的逐页 OCR 回填文本层，支持 150 / 200 / 300 dpi，可取消后续跑。识别后的选词、高亮、检索与 AI 引用与普通文档一致。 |
| **数据完全在本地** | 文档、笔记、索引、聊天记录都存本机，数据目录可整体迁移，支持自动备份与加密备份恢复。卸载与升级都不会删除数据。 |

## 界面预览

### 阅读器：高亮、批注与关联笔记

<img src="docs/images/reader-notes.png" alt="墨知阅读器：PDF 高亮、批注与右侧关联笔记面板" width="100%">

PDF 页面上的高亮与右侧批注面板同步；可以新建文档笔记，查看引用当前页的所有笔记，并在原文与笔记之间来回跳转。

### 模型与服务：本地与在线模型自由切换

<img src="docs/images/model-settings.png" alt="墨知设置页：在线模型配置" width="100%">

在线模型支持 DeepSeek、Qwen 等 OpenAI 兼容服务；本地模型支持 CPU、Vulkan 全部层或部分层加速。API Key 只保存在 Windows 系统凭据库。

## 下载

| 项目 | 说明 |
| --- | --- |
| 最新版本 | **1.0.0**（2026-12-28） |
| 安装包 | `mozhi-1.0.0-setup.exe` · 184.5 MB |
| 系统要求 | Windows 10 / 11 x64 |
| 安装后占用 | 约 684 MB（含 llama.cpp 与 MinerU 运行时） |

### ➡ [前往 GitHub Releases 下载最新版](https://github.com/zhf026/mozhi-releases/releases/latest)

> 本仓库只存放安装包与自动更新元数据（`latest.yml`，请勿删除），源码不在本仓库。

## 安装

1. 下载并双击 `mozhi-1.0.0-setup.exe`，可自选安装目录；按当前用户安装，**不需要管理员权限**。
2. 安装包目前**未做代码签名**，首次运行 Windows SmartScreen 会提示「未知发布者」：点 **更多信息 → 仍要运行**。
3. 安装完成后启动即可使用 PDF 阅读、批注、笔记、全文检索等基础能力。
4. 模型权重不随安装包分发，在应用内 **设置 → 模型与服务** 按需下载：
   - 向量模型 BGE-M3 —— 语义检索
   - 本地聊天模型 GGUF —— 本地对话，可选 Vulkan 显卡加速
   - MinerU 运行时与权重 —— 结构化解析与扫描件 OCR

## 数据与隐私

- **本地优先**：PDF、笔记、知识库切片、向量索引、AI 对话记录全部保存在本机数据目录。除你主动配置的在线模型请求外，应用不会上传任何文档内容。
- **数据目录**：默认在「文档\mozhi」（`%USERPROFILE%\Documents\mozhi`），可在「设置 → 数据与备份」整体迁移到其它盘；实际位置记录在 `%APPDATA%\mozhi-bootstrap\mozhi-data-directory.json`，没改过时沿用默认值。Electron 的缓存与配置单独放在 `%APPDATA%\mozhi`，不随数据目录迁移。
- **密钥安全**：在线模型 API Key、本地模型配置保存在 Windows 系统凭据库，不写入数据库，也不进入备份；PDF 打开密码不会被应用保存。
- **备份与恢复**：设置里提供手动备份、加密备份、自动备份与恢复。迁移数据目录时会完整复制当前数据目录，旧目录和原始文件会保留。
- **卸载与升级**：都不会删除业务数据。

## 常见问题

<details>
<summary><b>SmartScreen 提示未知发布者，怎么办？</b></summary>

安装包暂未购买代码签名证书，这是正常提示。点击「更多信息」→「仍要运行」即可。请只从本仓库 Releases 页面下载安装包。
</details>

<details>
<summary><b>完全离线能用吗？</b></summary>

可以。PDF 阅读与批注、笔记、全文检索、本地聊天模型与本地翻译都可以离线使用。只有使用在线模型时需要联网，并且由你自备 API Key、自行承担服务商费用（产品不内置在线额度）。
</details>

<details>
<summary><b>不下载模型能用吗？</b></summary>

可以。阅读、批注、笔记、全文检索不受影响；语义检索需要 BGE-M3 向量模型，本地对话需要 GGUF 聊天模型。
</details>

<details>
<summary><b>如何更新？</b></summary>

应用内「设置 → 关于与更新」可以检查并安装更新（读取本仓库的 `latest.yml`）；也可以直接在本页面下载新版安装包覆盖安装，原有数据不受影响。安装包未签名，安装新版时同样会触发 SmartScreen 提示。
</details>

<details>
<summary><b>支持 macOS / Linux / ARM 吗？</b></summary>

目前仅提供 Windows 10 / 11 x64 版本。
</details>

<details>
<summary><b>第三方开源许可在哪里看？</b></summary>

应用内「设置 → 关于与更新 → 开源许可」可以查看完整的第三方开源组件声明。
</details>

## 仓库说明

| 仓库 | 内容 |
| --- | --- |
| `zhf026/mozhi-releases`（本仓库） | Windows 安装包、差分更新文件（blockmap）与 `latest.yml` |
| 源码仓库 | 私有，不公开 |

<div align="center">
<sub>墨知 Mozhi · 本地优先的 PDF 阅读与知识工作台</sub>
</div>