# 怎么给未签名的 IPA 签名

[English](../sign-unsigned-ipa.md) · [Español](../es/sign-unsigned-ipa.md)

**简短回答：** 未签名（或“假签名 fakesigned”）的 IPA 必须用包含你设备的证书和描述文件签名后才能安装。免费：让 AltStore Classic、SideStore 或 Sideloadly 用你的 Apple 账户签名（有效 7 天）。有 P12 + mobileprovision：在 iPhone 上用 Feather 或 ESign 签，或在电脑上用 zsign 这类开源工具签。签名救不了加密的 App Store IPA。

> 测试状态：整理自各工具官方文档，本次修订未在真机上重新测试。

## 遇到的问题

你自己编译了应用、从某个项目的 GitHub Releases 下载了 IPA，或者拿到一个标着 “unsigned” 的 IPA。安装失败，或者安装工具提示签名缺失或无效。

## 适用条件

- **先确认 IPA 已解密。** 开发者发布的 IPA 和你自己编译的一般没问题；从 App Store 取出的 IPA 是加密的，重签后会打不开。
- 用证书签名时，要知道设备的 [UDID](find-iphone-udid.md)。
- 原始 IPA 保持不动，每次都签一份副本。
- 只签你拥有或获授权测试的应用。

## 签名做了什么

签名会用证书里的私钥给应用写入新的代码签名，并嵌入一份描述文件，说明哪些设备可以运行它。iOS 在安装和打开时都会检查这两样。见 [P12 和 mobileprovision 是什么](p12-and-mobileprovision.md)。

## 免费步骤（Apple 账户）

1. 选工具：Sideloadly（电脑）、AltStore Classic（电脑 + AltServer）或 SideStore（只需用一次电脑）。见[对比](altstore-vs-sidestore-vs-sideloadly.md)。
2. 在工具里打开未签名的 IPA。工具会用你的 Apple 账户向 Apple 申请免费开发证书和描述文件，签名后安装。
3. 免费账户可能会改掉应用的 Bundle ID 以适配你的账户，这是正常的。
4. 7 天内重签。

## 有 P12 + mobileprovision 时的步骤

在 iPhone 上（不用电脑）：

1. 安装一个你信任的设备端签名工具，例如 [Feather](import-certificate-feather.md)（开源，GPL-3.0）。
2. 导入 P12、P12 密码和配套的 mobileprovision。
3. 从“文件”导入 IPA，选择 **Sign**，确认选中的证书，开始签名。
4. 安装签好的副本。

在电脑上（进阶）：[zsign](https://github.com/zhlynn/zsign) 是开源命令行签名工具。常见用法是传入 P12（`-k`）、密码（`-p`）、描述文件（`-m`）和输出文件（`-o`）。运行前先看它 README 里的当前参数。

## 什么时候适合付费

当应用需要不连电脑就用超过一周，或者需要超过 3 个侧载应用时，才考虑用证书代替免费 Apple 账户。自己的 Apple Developer Program 会员掌控力最强；不想管开发者账户的话，服务商的单设备证书是另一种选择。对比见[怎么选择 iOS 签名证书](choose-ios-signing-certificate.md)。

## 限制与风险

- 带扩展、推送、iCloud 或 App Groups 的应用需要相应权限（entitlements），你的描述文件不一定有，免费账户限制更多。
- 改 Bundle ID 会变成另一个应用，原来的数据不会带过去。
- 任何拿到你 P12 和密码的人都能用你的证书签名。

## 常见错误

| 现象 | 可能原因 |
|------|----------|
| 签名成功，打开就闪退 | IPA 是加密的，或缺少权限 |
| “无法安装” | 描述文件不含这台设备的 UDID，或 IPA 不支持当前 iOS 版本 |
| “无法验证完整性” | 签名和描述文件不匹配，从原始 IPA 重签 |
| 密码错误 | P12 密码不对或 P12 下载损坏 |

## 资料来源

- Apple：[TN3125：代码签名内幕——描述文件](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)
- Apple：[选择会员资格](https://developer.apple.com/support/compare-memberships/)
- Feather：[GitHub 仓库](https://github.com/claration/feather)
- zsign：[GitHub 仓库](https://github.com/zhlynn/zsign)
- Sideloadly：[官网与常见问题](https://sideloadly.io/)

## 相关帮助

- [怎么在 iPhone 上安装 IPA 文件](install-ipa-on-iphone.md)
- [怎么导入 P12 证书](import-p12-certificate.md)
- IPAFuse 帮助中心：[不用电脑在 iPhone 上签名 IPA](https://ipafuse.com/zh/help/sign-ipa-without-computer)

_最后更新：2026-12-14_
