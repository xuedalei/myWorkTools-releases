# myWorkTools-releases

AppHotkeys（AutoHotkey v2 托盘小工具）的**发布与更新源**仓库。仅存放更新清单 `version.json` 与 exe Release 附件；脚本源码与设计文档在私有仓库 `xuedalei/myWorkTools`。

## 下载最新版

- Releases 页面：https://github.com/xuedalei/myWorkTools-releases/releases/latest
- 更新源（AppHotkeys「检查更新…」默认读取）：https://raw.githubusercontent.com/xuedalei/myWorkTools-releases/main/version.json

## version.json 字段

| 字段 | 说明 |
| --- | --- |
| `version` | 最新版本号，必须与发布 exe 的 FileVersion 一致 |
| `ahk_version` | 打包所用的 AutoHotkey 运行时版本 |
| `published_at` | 发布日期（`YYYY-MM-DD`） |
| `notes` | 更新摘要（纯文本） |
| `exe_url` | 新版 exe 的下载直链（Release 附件地址） |
| `page_url` | 发布页 / 变更说明地址 |

## 说明

- 需匿名可读：本仓库必须保持 public，否则 AppHotkeys 的「检查更新…」会取不到清单。
- 更新流程：仅在用户手动点击「检查更新…」时联网 → 版本对比 → 弹窗确认 → 下载到同目录 `AppHotkeys.new.exe` → 校验版本 → 用户手动替换重启（不自动覆盖）。
- exe 未做数字签名，首次运行可能触发 Windows SmartScreen 提示。
- 许可：程序基于 AutoHotkey v2（GPLv2）编译；本仓库只分发发布物，源码在私有仓库，需要源码请联系维护者。
