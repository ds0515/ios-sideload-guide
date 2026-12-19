# 怎么在 iPhone 上安装 IPA 文件

[English](../install-ipa-on-iphone.md) · [Español](../es/install-ipa-on-iphone.md)

**简短回答：** iOS 只安装带有对本设备有效签名的 `.ipa`。在“文件”App 里点 IPA 本身不会有任何反应，你需要一个能签名（或安装已签好副本）的工具。免费路线是用自己的 Apple 账户配合 AltStore Classic、SideStore 或 Sideloadly，代价是每 7 天重签一次。注册了你设备 UDID 的证书可以免去每周重签，但要花钱，而且 Apple 可以撤销。

> 测试状态：下列步骤整理自各工具的官方文档，本次修订未在真机上重新测试。不同版本菜单名可能不同，以你手上的版本为准。

## 遇到的问题

你有一个 `.ipa`（iOS 应用安装包），想装到 iPhone 或 iPad 上，但找不到“打开”或“安装”，或者 iOS 提示“无法安装”。

## 适用条件

- IPA 必须是**已解密**的。直接从 App Store 取出的 IPA 是针对购买账户加密的，无法重签到别的设备。
- 应用要支持你的 iOS 版本和设备类型。
- 只安装你拥有或获授权测试的应用。
- 在欧盟、日本、巴西，通过替代应用市场（例如 AltStore PAL）分发的应用走的是另一条经过公证的路线；本文讲的是侧载普通 IPA 文件。

## 选一条路线

| 你有 | 路线 | 费用 | 重签 |
|------|------|------|------|
| Mac 或 PC、Wi-Fi | AltStore Classic 或 Sideloadly + 你的 Apple 账户 | 免费 | 每 7 天 |
| 只能用一次电脑，之后有 Wi-Fi | SideStore + 你的 Apple 账户 | 免费 | 每 7 天，在手机上完成 |
| 自己的付费 Apple Developer Program 会员 | Xcode、Sideloadly 或设备端签名工具 | Apple 年费 | 描述文件到期时（最长一年） |
| 包含你 UDID 的 P12 + mobileprovision | 在 iPhone 上用 Feather 或 ESign | 付费证书 | 证书到期或被撤销时 |

## 步骤：用电脑的免费路线（Sideloadly）

1. 从 [sideloadly.io](https://sideloadly.io/) 在 macOS 或 Windows 上安装 Sideloadly。Windows 上需要网页版（非微软商店版）的 iTunes 和 iCloud。
2. 用数据线连接 iPhone，解锁，只有电脑是你自己的才点“信任”。
3. 把 IPA 拖进 Sideloadly，输入 Apple 账户邮箱。不想用主账户的话可以用一个备用 Apple 账户。
4. 开始安装，等出现 “Done”。
5. iOS 16 及以上如果提示，打开“设置 > 隐私与安全性 > 开发者模式”并重启。
6. 7 天内重签。电脑开着、手机能连上时，Sideloadly 可以自动刷新。

AltStore Classic 流程类似，只是先通过电脑上的 AltServer 把 AltStore 装到手机上，再在 AltStore 里打开 IPA。见 [AltStore、SideStore、Sideloadly 对比](altstore-vs-sidestore-vs-sideloadly.md)。

## 步骤：在 iPhone 上用证书

1. 准备好包含你设备 [UDID](find-iphone-udid.md) 的 P12、P12 密码和 mobileprovision。
2. 导入设备端签名工具：[Feather](import-certificate-feather.md) 或其他工具（[P12 通用导入方法](import-p12-certificate.md)）。
3. 从“文件”导入 IPA，用这张证书签名，然后点安装。
4. iOS 16 及以上可能要求开启开发者模式。注册了你 UDID 的证书签出的应用，**不需要**去“设置 > 通用 > VPN 与设备管理”点信任，那是企业证书才有的步骤。

## 什么时候适合付费

如果你没法每周用上电脑、需要超过 3 个侧载应用，或者希望应用能用几个月而不是几天，付费路线才有意义。付费分两种：自己的 Apple Developer Program 会员（账户由你掌控），或从服务商购买的单设备证书（账户属于对方，你的 UDID 登记在上面）。见[怎么选择 iOS 签名证书](choose-ios-signing-certificate.md)。

## 限制与风险

- 免费 Apple 账户：描述文件签发 7 天后过期；每台设备 3 个应用；10 个 App ID（[Apple](https://developer.apple.com/support/compare-memberships/)）。
- 任何证书都可能被 Apple 随时撤销，用它签的应用会一起打不开。
- 来路不明的改版 IPA 里可能有任何东西，签名不会让应用变安全。
- 这些工具会把 Apple 账户密码发给 Apple，但你仍然是在信任你运行的工具。

## 常见错误

- 下载 App Store 的 IPA 想重签（加密 IPA 会失败）。
- 用个人证书却去“VPN 与设备管理”找开发者点信任（没有可信任的项目，提示时开启开发者模式即可）。
- 出门在外错过了 7 天的重签窗口。
- 把一次交付的 P12 和另一次交付的描述文件混用。

## 资料来源

- Apple：[选择会员资格（免费与付费的限制）](https://developer.apple.com/support/compare-memberships/)
- Apple：[在设备上启用开发者模式](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device)
- Apple：[把应用分发到开发设备](https://developer.apple.com/documentation/xcode/distributing-apps-to-your-development-devices)
- AltStore：[AltStore PAL 与 AltStore Classic 的区别](https://faq.altstore.io/altstore-pal-v.-altstore-classic)
- SideStore：[安装前提](https://docs.sidestore.io/docs/installation/prerequisites)
- Sideloadly：[官网与常见问题](https://sideloadly.io/)

## 相关帮助

- [怎么给未签名的 IPA 签名](sign-unsigned-ipa.md)
- [不用电脑怎么安装 IPA](install-ipa-without-computer.md)
- [“无法验证 App”怎么解决](unable-to-verify-app.md)
- IPAFuse 帮助中心：[2026 年 iPhone 侧载指南](https://ipafuse.com/zh/help/sideloading-iphone-2026)

_最后更新：2026-12-14_
