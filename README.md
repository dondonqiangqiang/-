# 一起来稿事

一个给插画师 / 接稿画师用的本地委托管理工具：委托看板、委托人、平台账本、收款与退款、截稿日历都放在一个窗口里。数据只保存在本机，不需要登录。

## 2.7.2 更新

- **已完成订单改按实际完成日期显示**：订单确认归档后，进入完成当天的日历格和「当日已完成订单」，不再按截稿日归位。
- 没有设置截稿日的订单，完成后也会出现在完成当天，不会因为没填截稿日而在日历里看不到。
- 截稿日在明天、以后，或已经逾期、昨天到期的订单，只要今天完成，就显示在今天的绿色「完成 N」和「当日已完成订单」里，不会再出现在明天的日期格。
- 「本月完成 N 笔」与每天完成数使用同一口径：每天完成数相加正好等于当月完成总数。
- 手机端同步生效：绿色方块点标记和当日已完成列表都按实际完成日期显示。
- 包含 2.7.1 的全部功能：已完成订单视图、手机端完成标记、Windows 更新器改用系统证书与代理设置。

## 下载

- 最新发布页：<https://github.com/dondonqiangqiang/-/releases/latest>
- Windows 完整包：[yiqilaigaoshi-Windows-2.7.2.zip](https://github.com/dondonqiangqiang/-/releases/download/v2.7.2/yiqilaigaoshi-Windows-2.7.2.zip)
- Android APK：[app-android-2.7.2.apk](https://github.com/dondonqiangqiang/-/releases/download/v2.7.2/app-android-2.7.2.apk)

Windows 版解压后双击 `ArtistDesk.exe` 即可。Android 版支持 Android 8.1 及以上，覆盖安装会保留应用数据。

## 应用内更新

- **Windows**：设置 → 更新 → 检查更新 → 下载并更新。程序读取 `latest.json`，下载并校验 `app.asar`，备份旧文件后替换并自动重启；不会改动 `data` 文件夹。2.7.1 起更新器使用系统证书与代理设置，2.7.1 用户可直接检查到 2.7.2。
- 如果仍在使用旧的 2.7.0 且检查更新提示证书错误，请先手动安装一次 2.7.2 完整包（保留 `data`），或先升级到 2.7.1；从 2.7.1 起可直接应用内更新。
- **Android**：设置 → 更新 → 检查更新 → 下载并更新。程序会校验 APK 的 SHA-256，然后打开系统安装确认；按提示覆盖安装即可，数据保留。
- 版本清单：<https://github.com/dondonqiangqiang/-/releases/latest/download/latest.json>

## 数据与隐私

委托数据保存在本机。Windows 版位于程序目录下的 `data` 文件夹，Android 版位于应用私有目录。仓库和 Release 不包含任何真实委托数据、备份或签名密钥。

## 联系与反馈

- 小红书：东东锵锵 · <https://xhslink.com/o/866Kg4MBdpj>
- 改进反馈 QQ：2742190897

当前处于内测阶段，欢迎帮忙试用和反馈。
