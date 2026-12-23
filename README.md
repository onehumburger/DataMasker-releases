# 法律科技兵脱敏工具 · 发布通道

本仓库仅用于**试用版下载**与**版本清单**分发，不含源代码。

## 当前版本

v2.8.0（2026-12-23）。本版修复v2.6.0／v2.7.0打包版在特定中文文档上可能必现闪退的问题（请尽快升级），新增PDF页直接拖入JPG／PNG等图片脱敏、导出docx可选清除文档属性、扫描件OCR整页方向判定修漏行、文本脱敏项点击就地连改、首次打开15步新手引导、PDF导出统一为黑色选项及随包完整性校验。应用内「版本与更新」面板点「立即检查」即可提示下载，国内网络环境下若提示「暂时取不到版本清单」，请直接从本页Releases下载；仍装着旧名DataMasker.app的macOS用户请手动删除旧应用。

## 下载

前往 [Releases](../../releases/latest) 获取最新试用版：

| 平台 | 文件 |
|---|---|
| macOS (Apple Silicon) | `DataMasker-Trial-macOS-AppleSilicon-*.dmg` |
| macOS (Intel) | `DataMasker-Trial-macOS-Intel-*.dmg` |
| Windows | `DataMasker-Trial-Windows-Setup-*.exe` |

首次打开 macOS 版需在「系统设置 → 隐私与安全性」中允许运行。

## latest.json

`latest.json` 是应用内更新检查读取的版本清单，经 ed25519 签名。
应用只读取版本号，**不上传任何数据**；签名校验失败一律视为没有更新。

## 正式版

正式版不在本公开通道分发，请联系获取。
