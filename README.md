# myWorkTools-releases

AppHotkeys（AutoHotkey v2 托盘小工具）的**发布与更新源**仓库。仅存放更新清单 `version.json` 与 exe 的 Release 附件；脚本源码与设计文档在私有仓库 `xuedalei/myWorkTools`。

## 下载最新版

- Releases 页面：https://github.com/xuedalei/myWorkTools-releases/releases/latest
- 更新清单（AppHotkeys「检查更新…」默认读取，经 jsDelivr 镜像）：https://cdn.jsdelivr.net/gh/xuedalei/myWorkTools-releases@main/version.json
- 等价 GitHub raw 地址（需网络可直连 GitHub）：https://raw.githubusercontent.com/xuedalei/myWorkTools-releases/main/version.json

## version.json 字段

| 字段 | 说明 |
| --- | --- |
| `version` | 最新版本号，必须与发布 exe 的 FileVersion 一致 |
| `ahk_version` | 打包所用的 AutoHotkey 运行时版本 |
| `published_at` | 发布日期（`YYYY-MM-DD`） |
| `notes` | 更新摘要（纯文本） |
| `exe_url` | 新版 exe 的下载直链（Release 附件地址） |
| `page_url` | 发布页 / 变更说明地址 |

## 维护约定

- 需匿名可读：本仓库必须保持 public，否则 AppHotkeys 的「检查更新…」会取不到清单。
- 发布顺序：**先**创建 Release 并上传 `AppHotkeys.exe`（exe 的 FileVersion 必须等于 `version`），**再**更新并推送 `version.json`。
- 更新 `version.json` 后刷新 jsDelivr 缓存：`curl https://purge.jsdelivr.net/gh/xuedalei/myWorkTools-releases@main/version.json`（镜像按分支缓存，未刷新可能最多延迟数小时）。
- exe 不放 jsDelivr：该 CDN 对 `.exe` 返回 403；exe 以下载 Release 附件为准。

## 说明

- 更新流程：仅在用户手动点击「检查更新…」时联网 → 版本对比 → 弹窗确认 → 下载到同目录 `AppHotkeys.new.exe` → 校验版本 → 用户手动替换重启（不自动覆盖）。
- exe 未做数字签名，首次运行可能触发 Windows SmartScreen 提示。
- **许可与公开分发**：本仓库的发布物按 **GNU GPL v2** 许可**公开分发**（全文见 [LICENSE](LICENSE)），任何人都可以自由使用、复制、再分发（包括随附其他软件分发），无需另行申请；再分发时请保留本许可与版权声明。程序基于 AutoHotkey v2（GPLv2）编译。
- 对应脚本源码可向维护者索取。
