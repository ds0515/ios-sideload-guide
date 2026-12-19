# 不用电脑怎么安装 IPA

[English](../install-ipa-without-computer.md) · [Español](../es/install-ipa-without-computer.md)

**简短回答：** 想完全不碰电脑、又完全免费地侧载任意 IPA，目前没有这样的办法。最接近的免费方案是 SideStore：只在首次安装时需要电脑，之后在 iPhone 上通过 Wi-Fi 每 7 天签名和刷新。在欧盟、日本、巴西，可以不用电脑从 AltStore PAL 等替代应用市场安装经过公证的应用。不用电脑安装任意 IPA 的路线是设备端签名工具（Feather、ESign）加上包含你 UDID 的证书，这是付费的。

> 测试状态：整理自官方文档，本次修订未在真机上重新测试。

## 遇到的问题

你手上只有 iPhone 或 iPad，没有 Mac 或 PC，想安装一个 `.ipa`。

## 适用条件

| 你的情况 | 现实可行的方案 |
|----------|----------------|
| 能借用一次电脑 | SideStore（免费） |
| 在欧盟、日本或巴西，且应用在应用市场上架 | AltStore PAL 或其他替代应用市场（免费或按应用定价） |
| 开发者提供 TestFlight | 从 App Store 装 TestFlight（免费） |
| 完全没有电脑，任意 IPA | 证书 + 设备端签名工具（付费） |

## 免费方案：SideStore（只用一次电脑）

按 SideStore 文档，你需要：iOS/iPadOS 15.0 及以上并设置了锁屏密码、一个 Apple 账户、**Wi-Fi** 网络（蜂窝数据不行）、App Store 上的 LocalDevVPN，以及仅首次安装时用的电脑。

1. 安装并连接 LocalDevVPN，允许添加 VPN 配置。
2. 在电脑上按 SideStore 的[安装指南](https://docs.sidestore.io/docs/installation/install)把 SideStore 装到手机。
3. 之后在手机上用 SideStore 打开 IPA。安装、更新、刷新时都要保持 LocalDevVPN 开启。
4. 7 天内刷新。免费 Apple 账户的限制（3 个应用、10 个 App ID）依然存在。

## 免费方案：替代应用市场（欧盟、日本、巴西）

AltStore PAL 是官方认可的替代应用市场，可以不用电脑、没有 7 天过期地安装开发者发布在上面的**经过公证**的应用。它不能安装你自己下载的任意 IPA。见 [AltStore PAL 与 AltStore Classic 的区别](https://faq.altstore.io/altstore-pal-v.-altstore-classic) 和 Apple 的[欧盟应用分发说明](https://developer.apple.com/support/dma-and-apps-in-the-eu/)。

## 付费方案：证书 + 设备端签名工具

1. 用 Safari [获取 UDID](find-iphone-udid.md)，不需要电脑。
2. 获取包含这个 UDID 的 P12、P12 密码和 mobileprovision。
3. 安装设备端签名工具。很多人卡在这一步：签名工具本身也是一个 IPA，必须带有效签名才能装上。请使用工具开发者说明的方式，或证书服务商提供的安装链接。不要用来路不明的镜像，因为签名工具能看到你的 P12 和密码。
4. 导入证书（[Feather 教程](import-certificate-feather.md)），签名 IPA 并安装。
5. iOS 16 及以上提示时开启开发者模式。注册了你 UDID 的证书不需要“信任”步骤。

**适用情况：** 平时用不上电脑、需要应用用超过 7 天，或需要超过 3 个应用。对比见[怎么选择 iOS 签名证书](choose-ios-signing-certificate.md)。

## 限制与风险

- 号称“免电脑”、实际给你一张多人共用企业证书的服务，掉签频繁，而且需要去“VPN 与设备管理”信任开发者。优先选绑定你自己 UDID 的证书。
- 任何证书都可能被 Apple 随时撤销。
- 宣称“不要证书、一键安装任意 IPA”的网页，要么用的是共享证书，要么名不副实。

## 常见错误

- 以为 SideStore 能用蜂窝数据刷新（需要 Wi-Fi 和 LocalDevVPN）。
- 从随便哪个镜像装签名工具，然后把 P12 导进去。
- 信任了一个你不认识的企业开发者描述文件。

## 资料来源

- SideStore：[安装前提](https://docs.sidestore.io/docs/installation/prerequisites)、[安装](https://docs.sidestore.io/docs/installation/install)
- AltStore：[AltStore PAL 与 AltStore Classic 的区别](https://faq.altstore.io/altstore-pal-v.-altstore-classic)
- Apple Developer：[欧盟应用分发](https://developer.apple.com/support/dma-and-apps-in-the-eu/)
- Apple：[在 iPhone 上安装自定企业应用](https://support.apple.com/en-us/118254)
- Feather：[GitHub 仓库](https://github.com/claration/feather)

## 相关帮助

- [AltStore、SideStore、Sideloadly 对比](altstore-vs-sidestore-vs-sideloadly.md)
- [怎么导入 P12 证书](import-p12-certificate.md)
- IPAFuse 帮助中心：[不用电脑在 iPhone 上签名 IPA](https://ipafuse.com/zh/help/sign-ipa-without-computer)

_最后更新：2026-12-14_
