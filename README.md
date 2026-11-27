# 法律科技兵脱敏工具 · 发布通道

本仓库仅用于**试用版下载**与**版本清单**分发，不含源代码。

## 当前版本

v2.7.0（2026-11-27）。本版补齐docx里页眉页脚、文本框、脚注尾注、嵌套表格、内容控件与超链接文字的脱敏（此前版本导出件里这些位置的实体会原样带出，请尽快升级），新增交易工作组名单里的人名与知名投行／律所／会计师事务所简称的识别，并新增文本预览「版式」视图。应用内「版本与更新」面板点「立即检查」即可提示下载，国内网络环境下若提示「暂时取不到版本清单」，请直接从本页Releases下载；仍装着旧名DataMasker.app的macOS用户请手动删除旧应用。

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
