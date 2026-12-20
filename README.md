# OpenRateVC

OpenRateVC 是一个面向创业者的离线优先投资人筛选与尽调助手，帮助创始人在有限时间内从公开可核验信息中筛选潜在匹配的 VC、基金与投资人。

## 项目理念

- **方便创业者快速筛选**：覆盖 4,500 位投资人与 1,452 家机构（6 大区 / 17 细分地区，24,061 条公开来源），提供 Focus 轮盘 / Grid / List 三视图、原生前缀检索、13 章投资人档案与本地收藏备注。
- **公开可查数据**：仅基于公网可查资料、官方披露与可核验线索整理，不使用私密数据或非公开来源；全部档案随包离线内置，零联网即可浏览与检索。
- **BYOK 离线隐私声明**：本应用不含任何遥测、分析 SDK 或云端中转服务。BP Fit 匹配采用 **BYOK（Bring Your Own Key）** 模式：由你的设备直接请求你自行配置的 OpenAI 兼容模型接口，API Key 仅使用系统 Android Keystore 在本机加密保存，应用本身不收集、不上传任何 BP 或密钥。
- **先筛选，再尽调**：OpenRateVC 不是投资建议，也不替代创业者自己的判断。

## Android v0.3.0

最新正式版已发布在 GitHub Release [`v0.3.0`](https://github.com/weiyangzen/OpenRateVC/releases/tag/v0.3.0)（Android 8.0+ / API 26+，`arm64-v8a` & `armeabi-v7a`）：

- 安装包：`OpenRateVC-v0.3.0-android.apk`
- SHA-256：`41f08b66b7688da442d78ccc280261931debe1a1f2a43fea36597522c67c44f8`（同时提供 `OpenRateVC-v0.3.0-android.apk.sha256` 校验文件）
- **覆盖升级说明**：`v0.3.0` 沿用包名 `com.vcpe.ratevc` 与 `v0.2.1` 一致的签名证书，支持从 `v0.2.1` 直接覆盖安装；首次启动会自动清理旧版 `fitlevel:*` 缓存并将旧版明文 API Key 迁移至 Android Keystore 加密保存。历史版本 `v0.2.1` / `v0.2` / `v0.1` 均保留在 Releases 中。

本仓库仅保留项目简介 `README.md`；Android 安装包通过 GitHub Releases 附件发布。

## 联系方式

微信：`16722544`

## License

**MIT + No Claude (`MITNC-1.0`, `LicenseRef-MITNC-1.0`)** — see [`LICENSE`](LICENSE). Excludes Anthropic, PBC, Claude, Claude Code, and associated crawlers/proxies.
