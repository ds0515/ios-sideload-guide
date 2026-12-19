# 不想每周重签怎么装 IPA

[English](../install-ipa-without-weekly-refresh.md) · [Español](../es/install-ipa-without-weekly-refresh.md)

**简短回答：** 7 天重签来自 Apple 免费账户：它的描述文件签发 7 天后过期。想不再每周重签，就需要更长效的签名：自己的付费 Apple Developer Program 会员（描述文件最长一年）、描述文件包含你 UDID 的证书，或者（仅限欧盟、日本、巴西的已公证应用）AltStore PAL 这类替代应用市场。TrollStore 只在很窄的一批旧 iOS 版本上能免过期。

> 测试状态：整理自 Apple 和各项目文档，本次修订未在真机上重新测试。

## 遇到的问题

用 AltStore Classic、SideStore 或 Sideloadly 侧载的应用一周后打不开，或者你总是忘记刷新。

## 原因

用免费 Apple 账户时，Apple 规定每台设备最多 3 个应用、10 个 App ID，让应用能运行的描述文件签发 7 天后过期（[Apple](https://developer.apple.com/support/compare-memberships/)）。任何工具都延长不了这个期限，只能在到期前自动重签。

## 免费方案

| 方案 | 作用 | 代价 |
|------|------|------|
| 自动刷新 | Sideloadly 后台程序、AltServer 或 SideStore 在第 7 天前自动重签 | 仍然每周一次，而且刷新必须成功 |
| AltStore PAL（欧盟、日本、巴西） | 安装经过公证的应用，不会过期 | 只能装其来源里发布的应用，不能装任意 IPA |
| TrollStore | 永久安装应用 | 仅支持 iOS 14.0 beta 2 – 16.6.1、16.7 RC (20H18) 和 17.0；16.7.x 与 17.0.1 及以后永远不支持（[TrollStore](https://github.com/opa334/TrollStore)） |

如果你只是需要刷新稳定，最省钱的办法往往是 SideStore 的 Wi-Fi 刷新，或者让电脑一直开着 Sideloadly / AltServer。

## 付费方案

**自己的 Apple Developer Program 会员。** 交 Apple 年费后，描述文件最长一年，每个会员年每类设备最多 100 台。可以在 Sideloadly、AltStore、Xcode 或设备端签名工具里使用。账户由你掌控，证书不和陌生人共用，不过 Apple 仍可能因违反政策而撤销。如果你愿意管理开发者账户，这是最稳的选择。

**服务商提供的单设备证书。** 你会拿到 P12、P12 密码和包含你设备的 mobileprovision，在 iPhone 上用 [Feather](import-certificate-feather.md) 或 ESign 签名。应用能用到证书到期或被撤销，不用每周重签。账户属于服务商，所以要看清 Apple 撤销后怎么处理。

声明：本系列教程由 IPAFuse 客服团队维护，IPAFuse 出售这类单设备证书。各套餐的区别在于掉签保障时长（撰写时为 90、180、350 天）；当前条款与付款方式请以[定价页](https://ipafuse.com/zh/pricing)为准。任何服务商都可以选，请比较书面的保障条款，而不是口头承诺。

## 步骤（证书路线）

1. 获取你的 [UDID](find-iphone-udid.md)。
2. 获取包含这个 UDID 的 P12 + mobileprovision。
3. 两个文件一起导入设备端签名工具并签名 IPA（[导入教程](import-p12-certificate.md)）。
4. 安装。iOS 16 及以上提示时开启开发者模式；没有需要信任的开发者。
5. 把原始 IPA 和证书文件妥善保存，以后重签要用。

## 限制与风险

- 付费证书去掉的是 7 天过期，不是撤销风险。Apple 撤销时，用它签的应用会一起打不开。
- “永不掉签”的保证不可能存在。请看保障期内补发是否免费、到期日是否重新计算。
- 多人共用的企业证书掉签更频繁，还需要在“VPN 与设备管理”里信任开发者。

## 常见错误

- 买证书时填错 UDID（证书不能转到另一台设备）。
- 以为文件里的到期日还没到就说明没掉签。
- 重签前先删掉应用，导致数据丢失。

## 资料来源

- Apple：[选择会员资格](https://developer.apple.com/support/compare-memberships/)
- Apple：[设备概览（每类设备 100 台）](https://developer.apple.com/help/account/devices/devices-overview/)
- Apple：[购买与激活](https://developer.apple.com/support/purchase-activation/)
- AltStore：[AltStore PAL 与 AltStore Classic 的区别](https://faq.altstore.io/altstore-pal-v.-altstore-classic)
- TrollStore：[GitHub 仓库](https://github.com/opa334/TrollStore)

## 相关帮助

- [证书掉签了怎么办](certificate-revoked.md)
- [怎么选择 iOS 签名证书](choose-ios-signing-certificate.md)
- IPAFuse 帮助中心：[侧载应用怎么摆脱 7 天重签限制](https://ipafuse.com/zh/help/sideload-without-7-day-limit)

_最后更新：2026-12-14_
