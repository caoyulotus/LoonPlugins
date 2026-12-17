# LoonPlugins

个人 Loon 插件仓库，集中存放转换 / 优化好的 Loon 插件（`.lpx`）。

## 插件列表

### 1. KocoWidgets_Loon.lpx

将 QX（QuantumultX）复写脚本转换为 Loon 插件，并优化了插件元信息。

**原版来源**：`xiaomaoJT/QxScript` 的 `rewrite/boxJS/XiaoMaoKocoWidgets.js`（脚本 `source/koco.js`）。

**优化内容**：

| 项目 | 优化说明 |
| --- | --- |
| 插件格式 | `.lpx` 为纯文本配置（非 zip），头部使用 `#!name` / `#!desc` 等元信息 |
| 拦截规则 | 改用 Loon 插件官方的 `[Script]` 语法：`response if ${url} ~= /正则/ then script("...") with tag=..., requires_body=true` |
| 图标 | 使用原版仓库作者 logo（`rewrite/boxJS/icon/xiaomao.png`） |
| 元信息 | 补充 `#!homepage`、`#!system`、`#!loon_version` 等字段 |
| 域名 | `[Mitm]` 段声明 `hostname = api.revenuecat.com, api.rc-backup.com` |
| 脚本逻辑 | 脚本本体未改动（`Env()` 自动识别 Loon 环境），仅做格式转换与优化 |

**原理**：拦截 RevenueCat 订阅接口，伪造 Pocket Widgets（`com.niko.PocketWidgetsApp.lifetime`）的终身订阅权益，使 App 认为已购买成功。

**使用方法**：

1. 在 Loon 中导入本 `.lpx` 插件（配置 → 插件）。
2. 开启 HTTPS 解密（MITM）并安装证书。
3. 打开 App 点击「恢复购买」，出现解锁成功通知后即可关闭脚本。
4. 若无效：先彻底关闭 App 进程，再打开插件/脚本，最后进 App 解锁。

---

### 2. BaiduNetdiskSVIP_Loon.lpx

将 QX（QuantumultX）复写脚本转换为 Loon 插件。

**原版来源**：`chxm1023/Rewrite` 的 `bdcloud.js`。

**优化内容**：

| 项目 | 优化说明 |
| --- | --- |
| 插件格式 | `.lpx` 为纯文本配置，非 zip，头部使用 `#!name` / `#!desc` 等元信息 |
| 拦截规则 | 改用 Loon 插件官方的 `[Script]` 语法：`response if ${url} ~= /正则/ then script("...") with tag=..., requires_body=true` |
| 域名 | `[Mitm]` 段声明 `hostname = pan.baidu.com` |
| 脚本逻辑 | 脚本本体未改动（`$request` / `$response` / `$done` 兼容 Loon），仅做格式转换 |

**原理**：拦截 `pan.baidu.com` 相关接口，伪造百度网盘 SVIP10 会员权益（极速下载、视频倍速、在线解压、30T 空间等）。

**使用方法**：

1. 在 Loon 中导入本 `.lpx` 插件（配置 → 插件）。
2. 开启 HTTPS 解密（MITM）并安装证书。
3. 打开百度网盘 App，VIP 相关页面即显示 SVIP10 权益。

> ⚠️ 本仓库内容为学习参考，请于下载后 24 小时内删除，自行承担使用风险。
