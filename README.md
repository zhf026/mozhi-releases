# 墨知 Mozhi · 安装包发布

本地优先的 PDF 阅读与知识工作台（Windows x64）。本仓库只存放安装包，源码不在此仓库。

## 下载

最新版本见 [Releases](https://github.com/zhf026/mozhi-releases/releases/latest)。

当前版本 **0.2.0**：

| 文件 | 说明 |
| --- | --- |
| `mozhi-0.2.0-setup.exe` | 安装包，181.9 MB |
| `mozhi-0.2.0-setup.exe.blockmap` | 差分更新用，无需手动下载 |

## 安装

1. 双击安装包，可自选安装目录；按当前用户安装，不需要管理员权限。
2. 未做代码签名，首次运行会触发 SmartScreen：点「更多信息」→「仍要运行」。
3. 安装后约 669 MB，已内置 llama.cpp（CPU / Vulkan）与 MinerU OCR 运行时，可在离线环境使用。

## 数据位置

业务数据（笔记、知识库、向量库、模型）默认在 `%APPDATA%\mozhi`，可在应用设置里迁到其它盘；实际位置由 `%APPDATA%\mozhi-bootstrap\mozhi-data-directory.json` 记录，没改过才退回默认值。

卸载与升级都不会动这些数据。备份时只拷数据目录即可，不必备份 `%APPDATA%\mozhi`——那里还混着 Electron 的 `Cache`、`GPUCache`，不随数据目录迁移。

模型权重（BGE-M3、GGUF、MinerU 模型）不随包分发，在应用设置页下载，落在数据目录的 `models` 下。

## 系统要求

Windows 10/11 x64。