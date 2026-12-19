# AltStore、SideStore、Sideloadly 怎么选

[English](../altstore-vs-sidestore-vs-sideloadly.md) · [Español](../es/altstore-vs-sidestore-vs-sideloadly.md)

**简短回答：** 三者都免费，都用你自己的 Apple 账户签名，所以用免费账户时每个应用 7 天过期，同时最多 3 个。**Sideloadly** 在 Mac 或 PC 上安装；**AltStore Classic** 装在 iPhone 上，但要靠电脑上的 AltServer 刷新；**SideStore** 只在首次安装时需要电脑，之后在 iPhone 上通过 Wi-Fi 和 LocalDevVPN 刷新。AltStore PAL 是另一回事：面向欧盟、日本、巴西的官方替代应用市场，只装经过公证的应用。

> 测试状态：整理自各项目 2026-12-14 的官网和文档，本次修订未在真机上重新测试。各版本功能会变化。

## 遇到的问题

你想走免费侧载路线，但分不清哪个工具适合自己的使用习惯。

## 横向对比

| | Sideloadly | AltStore Classic | SideStore |
|---|---|---|---|
| 在哪签名 | 电脑上 | iPhone 上，配合电脑上的 AltServer | iPhone 上 |
| 是否需要电脑 | 安装和刷新都要 | 首次安装和刷新 | 只有首次安装 |
| 刷新 | 免费账户每 7 天；电脑端后台自动刷新 | 每 7 天，通过同一网络下的 AltServer | 每 7 天，在设备上，需 LocalDevVPN 和 Wi-Fi |
| 电脑系统 | macOS、Windows | macOS、Windows | macOS、Windows、Linux、Chromebook（仅安装） |
| 最低 iOS | iOS 7 及以上（据其官网） | 见 AltStore 文档 | iOS 15.0 |
| 源代码 | 闭源 | 开源 | 开源 |
| 也支持付费开发者账户 | 是 | 是 | 是 |

7 天和 3 个应用的限制来自 Apple 免费账户，不是工具本身（[Apple](https://developer.apple.com/support/compare-memberships/)）。

## 怎么选

1. **平时就在自己电脑旁边：** Sideloadly 最简单，电脑开着就能自动刷新。
2. **想在手机上有类似应用商店的体验，家里电脑常开：** AltStore Classic。
3. **只能用一次电脑：** SideStore。保留 LocalDevVPN，刷新时连 Wi-Fi。
4. **在欧盟、日本或巴西，且应用在那里上架：** AltStore PAL，没有 7 天限制，但只能装其来源里经过公证的应用。

## 步骤（概要）

- Sideloadly：电脑上安装，连接 iPhone，拖入 IPA，输入 Apple 账户，安装。[sideloadly.io](https://sideloadly.io/)
- AltStore Classic：安装 AltServer，用它把 AltStore 装到手机上，再在 AltStore 里打开 IPA。[Windows 安装](https://faq.altstore.io/altstore-classic/how-to-install-altstore-windows)、[macOS 安装](https://faq.altstore.io/altstore-classic/how-to-install-altstore-macos)
- SideStore：安装 LocalDevVPN，用电脑按安装指南操作一次，之后在手机上使用。[SideStore 文档](https://docs.sidestore.io/docs/installation/prerequisites)

iOS 16 及以上，这样签的应用可能需要开启开发者模式。

## 什么时候适合付费

这三个工具都去不掉免费账户的 7 天过期。如果每周重签不适合你，或者需要超过 3 个应用，可以在同样的工具里用付费 Apple Developer Program 账户（描述文件最长一年），或者用证书配合设备端签名工具。见[不想每周重签怎么装 IPA](install-ipa-without-weekly-refresh.md)。

## 限制与风险

- 你要把 Apple 账户凭据交给工具，让它和 Apple 通信。很多人会用一个备用 Apple 账户。
- 错过刷新后应用打不开，重新签名即可；刷新而不是删除，数据一般还在。
- 免费账户用不了很多能力（例如部分扩展和推送通知）。

## 常见错误

- 同一个 Apple 账户同时在两个工具里用，撞上 10 个 App ID 的上限。
- 以为 SideStore 能用蜂窝数据刷新。
- 把 AltStore PAL（应用市场）和 AltStore Classic（侧载 IPA）混为一谈。

## 资料来源

- Apple：[选择会员资格](https://developer.apple.com/support/compare-memberships/)
- AltStore：[AltStore PAL 与 AltStore Classic 的区别](https://faq.altstore.io/altstore-pal-v.-altstore-classic)、[GitHub](https://github.com/altstoreio/AltStore)
- SideStore：[安装前提](https://docs.sidestore.io/docs/installation/prerequisites)、[GitHub](https://github.com/SideStore/SideStore)
- Sideloadly：[官网与常见问题](https://sideloadly.io/)

## 相关帮助

- [怎么在 iPhone 上安装 IPA 文件](install-ipa-on-iphone.md)
- [不用电脑怎么安装 IPA](install-ipa-without-computer.md)
- IPAFuse 帮助中心：[ESign、Feather、Sideloadly、AltStore 怎么选](https://ipafuse.com/zh/help/esign-vs-feather-vs-sideloadly-vs-altstore)

_最后更新：2026-12-14_
