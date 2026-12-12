<div align="center">

<img src="docs/images/icon.png" width="120" alt="TVHub">

# TVHub

**用手机管理你的 Apple TV：遥控、看电视画面、装应用。**
免费 Apple ID、不需要电脑，**第三方应用装多少个都行**，不受免费账号「最多 3 个」的限制。

[![最新版本](https://img.shields.io/github/v/release/jackherex/TVHub?include_prereleases&label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&logo=github&logoColor=white&labelColor=2E3136&color=3A6EA5)](https://github.com/jackherex/TVHub/releases)
[![下载量](https://img.shields.io/github/downloads/jackherex/TVHub/total?label=%E4%B8%8B%E8%BD%BD%E9%87%8F&logo=icloud&logoColor=white&labelColor=2E3136&color=2D8A68)](https://github.com/jackherex/TVHub/releases)
![Android](https://img.shields.io/badge/Android-arm64-525D73?logo=android&logoColor=white&labelColor=2E3136)
![iPhone](https://img.shields.io/badge/iPhone-iOS%2015%2B-525D73?logo=apple&logoColor=white&labelColor=2E3136)
![电视](https://img.shields.io/badge/Apple%20TV-tvOS%2017%2B-525D73?logo=apple&logoColor=white&labelColor=2E3136)

[下载](https://github.com/jackherex/TVHub/releases/latest) · [教程](TUTORIAL.md) · [不限数量安装](#不限数量安装第三方应用) · [能做什么](#能做什么) · [开始使用](#开始使用) · [你的数据](#你的数据) · [常见问题](#常见问题) · [许可证](#许可证与致谢)

</div>

> [!TIP]
> 第一次用？看 **[完整使用教程](TUTORIAL.md)**，从安装到装好第一个应用，大约 10 分钟。

> [!NOTE]
> 本仓库只发布安装包和说明，手机端源码暂不公开；电视端「TVHub 容器」的源码按 AGPL-3.0 公开在 [jackherex/TVHub-Container](https://github.com/jackherex/TVHub-Container)。遇到问题欢迎在 [Issues](https://github.com/jackherex/TVHub/issues) 反馈。

<p align="center">
  <img src="docs/images/01-remote.jpg" width="24%" alt="遥控">
  <img src="docs/images/02-siri-remote.jpg" width="24%" alt="仿真遥控">
  <img src="docs/images/03-store.jpg" width="24%" alt="应用商城">
  <img src="docs/images/04-detail.jpg" width="24%" alt="应用详情">
</p>

<p align="center">
  <img src="docs/images/05-apps.jpg" width="24%" alt="容器管理">
  <img src="docs/images/06-tv-apps.jpg" width="24%" alt="电视上的应用">
  <img src="docs/images/07-settings.jpg" width="24%" alt="设置">
</p>

<p align="center">
  <img src="docs/images/08-fullscreen.jpg" width="49%" alt="全屏电视画面">
  <img src="docs/images/09-tv-home.jpg" width="49%" alt="电视端 TVHub 容器">
</p>

<sub>截图用演示数据生成；电视端那张是按容器实际布局画的示意图。</sub>

---

## 不限数量安装第三方应用

用免费 Apple ID 直接签名安装，苹果限制**同一时间最多 3 个应用**，每 7 天最多注册 10 个 App ID。

TVHub 的做法是在电视上装一个「TVHub 容器」，其他应用都装进容器里运行：

- 只有容器本身占 1 个名额，**容器里的应用不占名额，想装几个装几个**，只受电视存储空间限制。
- 在手机上点「获取」，下载完自动传到电视、装进容器，不需要电脑和 Xcode。
- 每 7 天只需要续签容器这一个，不用逐个应用续签。
- 在电视上用遥控器直接从容器里打开，也可以在手机上点「打开」。

> [!NOTE]
> 少数依赖系统扩展、后台服务或特殊权限的应用在容器里可能运行不正常，这类应用可以用「直接安装 IPA（不进容器）」安装，但会占免费账号的名额。

## 能做什么

**遥控**
- 按键、触控板、仿真遥控三种模式，音量、静音、开关机。
- 手机键盘直接往电视输入文字。
- 一台手机可以添加多台 Apple TV，随时切换。

**电视画面**
- 在手机上看电视当前画面，画面本身就是触控板。
- 横屏全屏，旁边带方向键和常用按键。

**应用商城**
- 收录开源和第三方 tvOS 应用，每个都标明许可证、来源和源码地址。
- 安装包从作者的 GitHub Releases 直接下载，下载完和 GitHub 记录的 SHA-256 核对。
- 也可以自己添加 GitHub 项目，跟踪它的新版本。

**签名安装**
- 用免费 Apple ID 签名，把应用装进电视上的「TVHub 容器」，或者直接安装 IPA。
- 证书在手机上加密保存、重复使用，不会每次重新申请。
- 显示到期时间，到期前在手机上续签。

**电视端 · TVHub 容器**
- 装进容器的应用在电视上一行排开，像系统主屏一样用遥控器选。
- 也能在手机上点「打开」，直接在电视上启动。

## 开始使用

详细图文步骤见 **[使用教程](TUTORIAL.md)**，简单说就是：

1. 在 [Releases](https://github.com/jackherex/TVHub/releases/latest) 下载：Android 装 `TVHub-*-android-arm64.apk`；iPhone 下载 `TVHub-*-ios-unsigned.ipa`，用 SideStore / AltStore / 爱思助手 / TrollStore 等工具签名安装。
2. 手机和 Apple TV 连同一个 Wi‑Fi。打开 TVHub，在「设置 › 添加 Apple TV」里选择电视，输入电视上显示的配对码。
3. 在「设置」登录 Apple ID（免费账号即可），然后在「应用」页点「安装容器」：先配对安装通道，再把 TVHub 容器装到电视上。
4. 在电视上打开容器，回手机点「连接容器」，再「把证书发到电视」。
5. 去「商城」挑应用，点「获取」就会下载并装进容器。

## 你的数据

- **Apple ID 密码**：只用于登录时发给 Apple，不保存、不写日志、不经过第三方服务器。
- **证书私钥、配对凭据**：加密存在手机本地。
- **遥控、容器、安装**：都在局域网里直接连电视。

用到的外部服务，以及会发送什么：

| 用途 | 地址 | 发送的内容 |
|---|---|---|
| 登录辅助（设备证明） | ani.stikstore.app（备用 ani.sidestore.io、mac-ani.jkcoxson.com） | 随机设备编号和登录所需的设备证明数据；**不发送 Apple ID 和密码** |
| 商城目录与检查更新 | raw.githubusercontent.com、api.github.com、github.com | 不带任何账号信息 |
| 下载加速（仅「自动」线路、直连失败时） | ghfast.top、gh-proxy.com、gh-proxy.org | 安装包地址和你的 IP；下载完核对 SHA-256 |
| 电视截图 | GitHub 上的开发者映像（doronz88/DeveloperDiskImage）、gs.apple.com | 电视的芯片编号（ECID）和型号，不含账号 |
| 应用图标 | itunes.apple.com、mzstatic.com | 只有应用的 bundleId 和地区 |

App 里「设置 › 外部服务说明」也能看到这份说明。

## 常见问题

<details>
<summary><b>免费 Apple ID 签的应用能用多久？</b></summary>

苹果规定免费账号签名 7 天有效。「应用」页会显示剩余天数，到期前点「续签」即可。
</details>

<details>
<summary><b>真的能装很多个应用吗？</b></summary>

能。免费账号的 3 个应用名额只算直接装到电视上的应用；装进 TVHub 容器的应用都在容器里运行，不另外占名额。数量只受电视存储空间限制。
</details>

<details>
<summary><b>商城里的应用安全吗？</b></summary>

TVHub 只做来源索引：安装包直接从作者的 GitHub 下载，不经我们修改，也不保证安全，请自行判断。每个应用都标明了是否开源、许可证和源码地址。破解或重新打包的收费应用不收录。
</details>

<details>
<summary><b>有 iPhone 版吗？</b></summary>

有，支持 iOS 15 及以上。苹果不允许直接安装 IPA，需要用 SideStore、AltStore、爱思助手、TrollStore 等工具签名后安装，具体见[教程](TUTORIAL.md#iphone-安装方法)。TVHub 无法上架 App Store：给电视装应用这个核心功能不符合苹果审核规则。
</details>

<details>
<summary><b>连不上电视？</b></summary>

确认手机和电视在同一个 Wi‑Fi，电视没有休眠；装应用、打开容器里的应用时，电视上的「TVHub 容器」要在运行。
</details>

## 许可证与致谢

- **电视端「TVHub 容器」**：基于 [TVContainer](https://github.com/hubzzzgr/TVContainer) / [LiveContainer](https://github.com/LiveContainer/LiveContainer)，按 **AGPL-3.0** 发布，源码：[jackherex/TVHub-Container](https://github.com/jackherex/TVHub-Container)。
- **签名安装内核**：基于 sideloadATV，PolyForm Noncommercial 1.0.0。
  Required Notice: Copyright (c) 2026 darkshadow
- **遥控协议**：基于 [ratv](https://github.com/henrikwidlund/ratv)（MIT / Apache-2.0）。

TVHub 是免费、非商业项目。

## 免责声明

TVHub 与 Apple Inc. 没有任何关联。Apple、Apple TV、tvOS 是 Apple Inc. 的商标。请只安装你有权使用的应用，并遵守当地法律和各应用的许可证。
