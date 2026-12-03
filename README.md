# fjut-helper-ohos

富丽宫助手 · HarmonyOS 鸿蒙 发布仓库（安装包与更新清单）。

## 内容

- **Releases**：安装包（HAP）
- **latest-ohos.json / latest-ohos-debug.json**：应用内检查更新读取的清单
  - `latest-*.json`：正式渠道
  - `latest-*-debug.json`：测试渠道（debug 自更新链，与正式渠道完全隔离）

安装包同时同步到 Cloudflare R2（国内加速）；清单另有 jsDelivr / raw 镜像兜底。
任一源可达即可完成应用内更新。

> 历史版本见旧仓库 [fjut-helper-public](https://github.com/cfengli007/fjut-helper-public)。
> 源码（私有）：cfengli007/fjut-helper。
