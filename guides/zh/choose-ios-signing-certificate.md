# 怎么选择 iOS 签名证书

[English](../choose-ios-signing-certificate.md) · [Español](../es/choose-ios-signing-certificate.md)

**简短回答：** 先考虑免费方案：如果能接受每 7 天重签、最多 3 个应用，就用自己的 Apple 账户配合 AltStore Classic、SideStore 或 Sideloadly。不能接受的话，最稳的付费方案是自己的 Apple Developer Program 会员；不想自己管开发者账户的人，可以选服务商的单设备证书。个人侧载不要用共享企业证书：它掉签频繁，而且本来是给机构内部应用用的。

> 测试状态：依据 Apple 公开条款和各服务商 2026-12-14 的公开页面对比，本文没有实测任何证书。

## 遇到的问题

你到处看到“个人签”“开发者”“企业签”“稳定版”“保障”等说法，分不清自己需要哪种，甚至不确定是否需要证书。

## 可选方案

| 方案 | 账户归谁 | 安装能用多久 | 设备 | 信任步骤 | 费用 |
|------|----------|--------------|------|----------|------|
| 免费 Apple 账户 | 你 | 7 天 | 最多 3 台，每台 3 个应用 | 无（iOS 16+ 需开发者模式） | 免费 |
| Apple Developer Program | 你 | 描述文件最长 1 年 | 每个会员年每类设备最多 100 台 | 无（iOS 16+ 需开发者模式） | Apple 年费 |
| 服务商的单设备证书 | 服务商 | 到期或被撤销为止 | 你登记的那一个 UDID | 无（iOS 16+ 需开发者模式） | 服务商定价 |
| 企业证书（共享） | 某家公司 | 被撤销为止，常常很早 | 不限 | 需在“VPN 与设备管理”中信任 | 不一 |

Apple 企业计划是给机构向自己员工分发专有应用用的，不允许公开分发（[Apple](https://developer.apple.com/programs/enterprise/)）。

## 怎么决定

1. 每周能用上电脑或 Wi-Fi 刷新，应用不超过 3 个？用**免费**路线（[对比](altstore-vs-sidestore-vs-sideloadly.md)）。
2. 愿意注册和管理开发者账户，或者有多台设备？选 **Apple Developer Program**。
3. 只有一台设备、没有电脑、不想要开发者账户？选服务商的**单设备证书**。
4. 别人给你一张便宜证书，却要信任某个企业开发者？那是共享企业证书，做好掉签的准备。

## 付钱给服务商之前要确认

- 证书登记的是**你自己**的 UDID，交付物是 P12、P12 密码和配套的 mobileprovision。
- Apple 撤销后怎么办：补发是否免费、保障多久、到期日是否重新计算。
- 退款条款，以及退款后证书会怎样。
- 没有人承诺“永不掉签”。谁也做不到。

## 付费方案示例（利益声明）

本系列教程由 IPAFuse 客服团队维护。IPAFuse 是出售单设备证书的商业服务：每个订单登记一个 UDID，交付 P12、P12 密码和配套的 mobileprovision。各套餐的区别在于掉签保障时长（撰写时为 90、180、350 天）；保障期内补发沿用原到期日。退款后证书会被停用。价格和付款方式会变化，请以[定价页](https://ipafuse.com/zh/pricing)为准，不要以本文为准。使用这些教程不需要购买任何东西。

## 限制与风险

- 所有类型的证书都可能被 Apple 撤销。
- 服务商的证书在你无法掌控的账户里。
- 证书不能转到另一台设备，每台设备都要单独登记。
- 任何拿到你 P12 和密码的人都能用它签名。

## 常见错误

- 免费的 7 天路线就够用，却花钱买了证书。
- 登记错 UDID（要复制粘贴，不要手打）。
- 凭“稳定”宣传选择，而不是看书面的保障条款。
- 为个人使用去信任企业开发者来安装应用。

## 资料来源

- Apple：[选择会员资格](https://developer.apple.com/support/compare-memberships/)
- Apple：[Apple Developer Enterprise Program](https://developer.apple.com/programs/enterprise/)
- Apple：[设备概览](https://developer.apple.com/help/account/devices/devices-overview/)
- Apple：[购买与激活](https://developer.apple.com/support/purchase-activation/)
- Apple：[在 iPhone 上安装自定企业应用](https://support.apple.com/en-us/118254)

## 相关帮助

- [不想每周重签怎么装 IPA](install-ipa-without-weekly-refresh.md)
- [证书掉签了怎么办](certificate-revoked.md)
- IPAFuse 帮助中心：[买 iOS 证书安全吗](https://ipafuse.com/zh/help/is-it-safe-to-buy-ios-certificate)、[掉签保障说明](https://ipafuse.com/zh/help/revoke-warranty-explained)、[企业证书与开发者证书](https://ipafuse.com/zh/help/enterprise-vs-developer-certificate)

_最后更新：2026-12-14_
