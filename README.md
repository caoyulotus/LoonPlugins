# LoonPlugins

个人 Loon 插件仓库，集中存放转换 / 修改好的 Loon 插件（`.lpx`）。

## 插件列表

### 1. KocoWidgets_Loon.lpx

将 QX（QuantumultX）复写脚本转换为 Loon 插件格式。

**原版来源**：`xiaomaoJT/QxScript` 的 `rewrite/boxJS` 中的 XiaoMaoKocoWidgets（对应脚本 `source/koco.js`）。

**修改内容**：

| 项目 | 修改说明 |
| --- | --- |
| 插件格式 | 将 QX 的 `[mitm]` / `[rewrite_local]` 改写为 Loon 的 `[MITM]` / `[rewrite]`，并打包为 `.lpx`（zip）插件格式 |
| 拦截规则 | 拦截 `api.revenuecat.com` / `api.rc-backup.com` 的 `/v1/subscribers` 与 `/v1/receipts` 接口 |
| 脚本类型 | 使用 `script-response-body` 与 `script-response-header` 替换响应 |
| 正则写法 | 规则改为 `^https?:\/\/...` 开头锚定，兼容 http/https |
| 脚本逻辑 | 脚本本体未改动（`Env()` 已自动识别 Loon 环境），仅做格式转换 |

**原理**：拦截 RevenueCat 订阅接口，伪造 Pocket Widgets（`com.niko.PocketWidgetsApp.lifetime`）的终身订阅权益，使 App 认为已购买成功。

**使用方法**：

1. 在 Loon 中导入本 `.lpx` 插件。
2. 开启 HTTPS 解密（MITM）并安装证书。
3. 打开 App 点击「恢复购买」，出现解锁成功通知后即可关闭脚本。

> ⚠️ 本仓库内容为学习参考，请于下载后 24 小时内删除，自行承担使用风险。
