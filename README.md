# 一起来稿事

一个给插画师 / 接稿画师用的本地委托管理工具：委托看板、委托人档案、橱窗、平台账本、收款与退款、截稿日历都放在一个窗口里。数据只保存在本机，不需要登录。

## 2.9.0 正式版

- **全新企业简约风 UI**：干净留白、细边框、统一圆角和高对比文字；默认 **糖果蓝白**，可在设置 → 外观切换 **糖果绿白 / 糖果粉白 / 黑白**。
- 侧边栏使用当前主题色，支持四种主题即时切换；原有**自定义背景图、遮罩与自定义颜色继续保留**。
- **橱窗卡片改版**：电脑端一排 4 个、手机端一排 2 个，全部为正方形；色块为纯色平涂，不放单字或圆圈装饰；卡片只显示名称、价格、制作天数、已售份数、成交额。
- 销售额最高的橱窗左上角显示放大的 **MVP** 标志。
- 包含 2.8.x 的全部功能：橱窗分类与销量统计、橱窗制作时长自动算截稿日、排单中/开始肝稿、熟客/新客双模式、OC 从历史订单导入及修改、账本按平台/橱窗分类、委托人档案与 OC 设定图、手机端自适应等。

## 下载

- 最新发布页：<https://github.com/dondonqiangqiang/-/releases/latest>
- Windows 完整包：[yiqilaigaoshi-Windows-2.9.0.zip](https://github.com/dondonqiangqiang/-/releases/download/v2.9.0/yiqilaigaoshi-Windows-2.9.0.zip)
- Android APK：[app-android-2.9.0.apk](https://github.com/dondonqiangqiang/-/releases/download/v2.9.0/app-android-2.9.0.apk)

Windows 版解压后双击 `ArtistDesk.exe`。Android 版支持 Android 8.1 及以上，覆盖安装保留数据。

## 应用内更新

- **Windows**：设置 → 更新 → 检查更新 → 下载并更新。会读取 `latest.json`，校验并备份 `app.asar` 后替换、自动重启，不会改动 `data`。2.7.1 起已使用系统证书与代理设置，2.7.1～2.8.8 可直接更新到 2.9.0；旧 2.7.0 若提示证书错误，请用完整包手动升级一次。
- **Android**：设置 → 更新 → 检查更新 → 下载并更新，校验 APK 的 SHA-256 后打开系统安装确认。
- 版本清单：<https://github.com/dondonqiangqiang/-/releases/latest/download/latest.json>

## 数据与隐私

委托数据只保存在本机。Windows 位于程序目录下的 `data` 文件夹，Android 位于应用私有目录。仓库和 Release 不包含真实委托数据或备份。

## 联系与反馈

- 小红书：东东锵锵 · <https://xhslink.com/o/866Kg4MBdpj>
- 改进反馈 QQ：2742190897
