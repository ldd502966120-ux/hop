![Hop浏览器 · Mac 版](images/banner.jpg)

简体中文 · [English](README.en.md)

# Hop浏览器

记住常用资料，让 AI 帮你操作网页，在一个窗口里打理内容和店铺。

<a href="https://github.com/ldd502966120-ux/hop/releases/latest"><img src="images/download.png" width="230" alt="下载最新版 Mac 安装包"></a>

**Mac**（macOS 26 或更新，Apple 芯片和 Intel 通用）· **Windows 10 / 11** · **Android 8.0 或更新**。国内用户可从[官网下载](https://hop.800liangshan.com/download.html)。

iPhone 版 · App Store 审核中 · [1.0.0 发布说明](release-notes-1.0.0.md)

## 日常上网

- **登录和填表。** 你可以让 Hop浏览器把网站密码保存在系统钥匙串里。常用的姓名、地址和发票抬头可以存成资料卡，下次填表时自己选用。
- **让你自己的 AI 来用。** 在 Mac 和 Windows 上，Claude、Codex 等 AI 通过 MCP 连接 Hop 后，可以用你已经登录的网站打开页面、点击和填表。每台电脑只需批准一次；默认不用逐步确认，也可以在设置里打开「敏感操作前先问我」。你随时可以点「停止 AI」。
- **创作者工作台。** 从新建一期内容开始，把选题、日历和已接入平台的粉丝走势放在一起看。
- **电商工作台。** 导入店铺报表，按天看成交额、订单和退款，再查看商品的贡献利润。
- **整页翻译。** 遇到外语网页，可以翻译当前页面，想核对措辞时再切回原文。
- **视频和投屏。** 给兼容的视频调播放速度、选字幕。YouTube、Netflix 等平台及受保护的视频使用网站自己的播放器。iPhone 上可以用 AirPlay 投到大屏；支持局域网设备发现的版本还可以连接兼容的 DLNA 电视。

## 功能截图

以下界面使用样例资料。点图可查看大图。

**创作者工作台** · 从「新建一期」开始记录内容，右边留给之后积累的粉丝走势。

[![创作者工作台，新建第一期内容](images/creator.jpg)](images/creator.jpg)

**电商工作台** · 在深色总览里看成交趋势，也可以按平台查看店铺表现。

[![电商工作台的深色总览](images/commerce.jpg)](images/commerce.jpg)

**商品利润** · 对照毛利、退款和广告花费，看成交额里有多少留下来了。

[![样例店铺的商品贡献利润](images/product.jpg)](images/product.jpg)

**AI 操作记录** · 回看助手打开了哪个网站、点了什么，以及你确认过哪一步。

<a href="images/actions.jpg"><img src="images/actions.jpg" width="440" alt="样例任务的逐步操作记录"></a>

**填表资料卡** · 只保存常用的几项就够了，暂时用不到的字段可以留空。

<a href="images/forms.jpg"><img src="images/forms.jpg" width="350" alt="填写工作资料卡的示例"></a>

## 安装

打开[最新版 Releases](https://github.com/ldd502966120-ux/hop/releases/latest)，在 **Assets** 里下载：

- **Mac：** `Hop-Mac.zip`，双击解压得到 **Hop.app**，拖到「应用程序」。
- **Windows：** `Hop-Windows-x64-setup.exe`，双击安装。首次运行若出现「Windows 已保护你的电脑」，点「更多信息 → 仍要运行」。高通芯片笔记本用 arm64 版。
- **Android：** `Hop-Android.apk`，安装时按提示允许「安装未知应用」。安卓版是普通浏览器，没有 AI 控制和工作台。

## 常见问题

**怎么知道这台 Mac 能不能装？** 在苹果菜单中选「关于本机」。系统版本需为 macOS 26 或更新版本，Apple 芯片和 Intel 机型都使用上面的安装包。

**要付费或注册吗？** Hop浏览器免费，没有广告，也不需要注册 Hop 账号。你访问的网站仍按各自的规则登录。

**AI 能看到我的密码吗？** AI 无法读取或填写密码、验证码和支付卡字段，也看不到无痕窗口。需要登录时由你自己操作。

**iPhone 怎么安装？** iPhone 版已提交 App Store 审核。上架后可从页首的 App Store 入口安装。

## 隐私与反馈

Hop浏览器不收集用户数据。你主动访问的网站和接入的第三方 AI 助手按各自的隐私政策处理信息。[阅读隐私说明](https://hop.800liangshan.com/privacy.html)

遇到问题，可以到 [GitHub Issues](https://github.com/ldd502966120-ux/hop/issues) 留下系统版本和复现步骤。附图前请遮住个人信息。

## 版权与致谢

© 八百里水泊梁山，保留所有权利。Hop浏览器是闭源软件，本页用于分发安装包和介绍产品。

感谢麦当 mdldm 的[麦田组件](https://github.com/CzzzzzzJ/mdldm-maitian)（MIT）和[发布组件](https://github.com/CzzzzzzJ/mdldm-maitian-publisher)（Apache 2.0），以及用于视频播放的 VLC / VLCKit 和为官网下载版提供更新功能的 Sparkle。各第三方组件保留各自的版权和许可。
