# 一起来稿事

一个给插画师 / 接稿画师用的本地委托管理工具：委托看板、委托人、平台账本、收款与退款、截稿日历都放在一个窗口里。数据只保存在本机，不需要登录。

## 2.7.1 更新

- **日历可查看已完成订单**：订单确认归档后，仍保留在它的截稿日，以绿色「完成 N」显示，不再混入待截止的「截止 N」。
- 点开任意日期，右侧新增「当日已完成订单」列表，可查看订单、委托人、平台、完成时间和报价；点开仍是完整详情。
- 日历月份标题旁新增「本月完成 N 笔」，按确认归档日期统计每月完成数量；跨月完成的订单计入实际完成的月份。
- 手机端日历同步支持：日期格下方以绿色方块点标记当天截稿且已有完成的订单，月份标题显示本月完成数量。
- Windows 应用内更新改用系统证书与代理设置，修复部分网络环境下检查更新提示证书校验失败的问题。

## 下载

- 最新发布页：<https://github.com/dondonqiangqiang/-/releases/latest>
- Windows 完整包：[yiqilaigaoshi-Windows-2.7.1.zip](https://github.com/dondonqiangqiang/-/releases/download/v2.7.1/yiqilaigaoshi-Windows-2.7.1.zip)
- Android APK：[app-android-2.7.1.apk](https://github.com/dondonqiangqiang/-/releases/download/v2.7.1/app-android-2.7.1.apk)

Windows 版解压后双击 `ArtistDesk.exe` 即可。Android 版支持 Android 8.1 及以上，覆盖安装会保留应用数据。

## 应用内更新

- **Windows**：设置 → 更新 → 检查更新 → 下载并更新。程序会读取 `latest.json`，下载并校验 `app.asar`，备份旧文件后替换并自动重启；不会改动 `data` 文件夹。2.7.1 起更新器使用系统证书与代理设置；如果 2.7.0 检查更新时提示证书错误，请先用 2.7.1 完整包手动覆盖一次程序文件（保留 `data`），之后即可使用应用内更新。
- **Android**：设置 → 更新 → 检查更新 → 下载并更新。程序会校验 APK 的 SHA-256，然后打开系统安装确认；按提示覆盖安装即可，数据保留。
- 版本清单：<https://github.com/dondonqiangqiang/-/releases/latest/download/latest.json>

## 数据与隐私

委托数据保存在本机。Windows 版位于程序目录下的 `data` 文件夹，Android 版位于应用私有目录。仓库和 Release 不包含任何真实委托数据、备份或签名密钥。

## 联系与反馈

- 小红书：东东锵锵 · <https://xhslink.com/o/866Kg4MBdpj>
- 改进反馈 QQ：2742190897

当前处于内测阶段，欢迎帮忙试用和反馈。
