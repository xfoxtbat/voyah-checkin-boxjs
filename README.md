# 岚图汽车每日签到（BoxJS 订阅）

由原 Surge 签到模块（`voyah-checkin.sgmodule` v7.2.1）转换整理的 BoxJS 订阅仓库，支持在 BoxJS 中查看/编辑 Cookie、管理多账号会话、查看最近签到结果与调试日志，以及手动触发执行签到。

## 订阅链接

- **BoxJS 订阅地址**：
  ```
  https://raw.githubusercontent.com/xfoxtbat/voyah-checkin-boxjs/main/voyah.boxjs.json
  ```
- **配套 Surge 模块地址**（与原模块共用相同持久化键，安装任一即可）：
  ```
  https://raw.githubusercontent.com/xfoxtbat/voyah-checkin-boxjs/main/voyah-checkin.sgmodule
  ```

## 使用方法

1. 打开 BoxJS → **订阅** → 点击右上角 `+` → 粘贴上方的 **BoxJS 订阅地址** 并保存。
2. 在 Surge 中安装配套的 `voyah-checkin.sgmodule` 模块（或继续使用原模块），确保已开启 MITM（包含 `*.voyah.com.cn`）。
3. 打开「岚图汽车」微信小程序触发抓包，自动写入 `voyah_mp_cookie`；也可以在 BoxJS 对应应用页面手动填入包含 `usersig=` 的 Cookie。
4. 每天 `08:00` 自动签到，或在 BoxJS 应用页面直接点击「执行」测试。

## 持久化存储键说明

| Key | 说明 |
| --- | --- |
| `voyah_mp_cookie` | 岚图微信小程序 Cookie（需包含 `usersig=`） |
| `voyah_mp_last_time` | 最近一次签到时间（ISO 8601） |
| `voyah_mp_last_result` | 最近一次签到接口解析结果 JSON |
| `voyah_mp_last_debug` | 最近一次签到请求的原始响应/调试日志 |
