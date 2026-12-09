# 岚图汽车每日签到（BoxJS 订阅 + 改进版 Surge 模块）

由原 Surge 签到模块（`voyah-checkin.sgmodule` v7.2.1）转换并新增按需抓包改进版（`voyah-checkin-v2.sgmodule` v8.0.0），支持在 BoxJS 中查看/编辑 Cookie、控制抓包模式、管理多账号会话、查看最近签到结果与调试日志，以及手动触发执行签到。

## 订阅与模块链接

- **BoxJS 订阅地址**：
  ```
  https://raw.githubusercontent.com/xfoxtbat/voyah-checkin-boxjs/main/voyah.boxjs.json
  ```
- **改进版 Surge 模块（推荐，按需抓包，不重复获取 Cookie）**：
  ```
  https://raw.githubusercontent.com/xfoxtbat/voyah-checkin-boxjs/main/voyah-checkin-v2.sgmodule
  ```
- **原版 Surge 模块（保持未修改）**：
  ```
  https://raw.githubusercontent.com/xfoxtbat/voyah-checkin-boxjs/main/voyah-checkin.sgmodule
  ```

> 注意：在 Surge 中启用 `voyah-checkin-v2.sgmodule` 时，请先关闭原版模块，避免两个模块同时触发抓包脚本。

## 改进版 v2 优化说明

解决原版每次打开 App/微信小程序都会重新获取 Cookie 并弹窗的问题：

1. **智能按需模式（`smart`，默认）**：
   - 本地已有有效 Cookie 且未失效时，打开 App/小程序直接静默跳过，不覆盖 Cookie、不弹窗；
   - 仅当本地无 Cookie，或定时签到返回 Cookie 失效（如 `code=-11000`）自动解锁后，才在下次打开小程序时抓取并自动重新锁定。
2. **单次更新模式（`once`）**：
   - 在 BoxJS 中切换为「单次更新」并保存，打开一次岚图微信小程序抓取新 Cookie 后，自动切回「智能按需」模式（适合换号或主动刷新）。
3. **完全关闭模式（`off`）**：
   - 完全禁止通过抓包覆盖 Cookie，仅使用 BoxJS 中手动保存的 Cookie。

## 持久化存储键说明

| Key | 说明 |
| --- | --- |
| `voyah_mp_cookie` | 岚图微信小程序 Cookie（需包含 `usersig=`） |
| `voyah_mp_capture_mode` | 抓包模式：`smart`（默认）/ `once` / `off`（v2 改进版） |
| `voyah_mp_cookie_expired` | Cookie 失效待刷新标记：`true` / `false`（v2 改进版） |
| `voyah_mp_last_time` | 最近一次签到时间（ISO 8601） |
| `voyah_mp_last_result` | 最近一次签到接口解析结果 JSON |
| `voyah_mp_last_debug` | 最近一次签到请求的原始响应/调试日志 |
