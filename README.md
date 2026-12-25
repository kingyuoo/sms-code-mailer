# 验证码转发 (SMS Code Mailer)

Android Xposed/LSPosed 模块：检测到验证码短信后，自动通过 SMTP 转发到指定邮箱。

- 包名：`com.zhao.smscodemailer`
- 版本：1.0
- 作用域：`com.android.phone`
- 权限：INTERNET、ACCESS_NETWORK_STATE

## 功能
- Hook 电话进程，识别验证码短信（关键词：验证码、校验码、动态码、验证代码、一次性密码、verification code、OTP 等，可自定义）
- 通过 SMTP 发送到收件邮箱，支持发送测试邮件验证配置
- 发送失败自动重试
- 配置通过 LSPosed 远程配置同步，模块未连接时先保存本地、连接后自动同步

## 安装
1. 安装 `sms-code-mailer.apk`
2. 在 LSPosed 中启用模块，勾选作用域 `com.android.phone`
3. 重启手机后生效
4. 打开模块界面填写发件邮箱、SMTP 授权码、收件邮箱，先发测试邮件确认配置正确

## 说明
- 需要 root + LSPosed（Xposed API 101）
- 邮箱授权码只保存在本机配置中，不随 APK 分发
- 仅供个人备份与自用，请勿用于转发他人短信
