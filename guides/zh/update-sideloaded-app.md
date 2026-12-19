# 侧载应用怎么更新

[English](../update-sideloaded-app.md) · [Español](../es/update-sideloaded-app.md)

**简短回答：** 用和上次相同的方式签名新版 IPA，**不要先删除**旧应用，直接覆盖安装。新副本的 Bundle ID 相同时，iOS 会保留应用数据。如果 Bundle ID 变了（有些工具会故意改），iOS 会装出第二个独立的应用，旧数据不会转过去。更新前先备份重要数据。

> 测试状态：整理自 Apple 和各工具文档。更换证书后数据能否保留**未经本文测试**，且可能因应用而异。

## 遇到的问题

你侧载的某个应用出了新版本，想更新又不想丢掉设置、登录状态或文件。

## 适用条件

- 新版 IPA 从和以前一样可信的来源获取。
- 记下上次用的是哪个工具、哪个 Apple 账户或哪张证书。
- 应用有导出功能就先导出数据，或者备份整台设备。

## 步骤

### 同一工具、同一账户或证书（最稳妥）

1. **Sideloadly：** 载入新版 IPA，用同一个 Apple 账户安装；Bundle ID 相关设置保持和上次一样。
2. **AltStore Classic / SideStore：** 来源提供更新时用应用内的更新功能，否则在同一个商店里打开新版 IPA。
3. **Feather 或其他设备端签名工具：** 导入新版 IPA，用同一张证书签名，Bundle ID 不改，把 **Signed** 里的副本覆盖安装到旧应用上。
4. 打开应用，确认数据还在。

### 换了工具、账户或证书

- **从免费 Apple 账户换成证书**（或换账户）：免费账户工具常会改写 Bundle ID 来适配你的团队，所以证书签出来的可能是另一个应用。请先导出数据。
- **两张证书之间切换、Bundle ID 相同**：一般会覆盖旧应用，但存在钥匙串里的数据，换了团队签名的副本可能读不到，做好重新登录的准备。

## 免费路线说明

用免费 Apple 账户时，每次更新同样受 3 个应用、10 个 App ID 的限制，新安装会拿到新的 7 天描述文件。刷新不等于更新：刷新只是把同一个版本重新签一次。

## 什么时候适合付费

如果频繁更新总是撞上 App ID 上限或每周重签，付费 Apple Developer Program 账户或包含你 UDID 的证书可以去掉这些限制。见[不想每周重签怎么装 IPA](install-ipa-without-weekly-refresh.md)。

## 限制与风险

- 先删应用再装更新，数据会被一起删掉。
- 新版本要求的 iOS 比你的高，会提示“无法安装”。
- 证书已被撤销时，用同一套文件更新没用，要先换新文件（[证书掉签怎么办](certificate-revoked.md)）。

## 常见错误

| 现象 | 原因 |
|------|------|
| 主屏幕上出现两个同样的应用 | 签名时 Bundle ID 被改了 |
| 更新装上了但设置没了 | Bundle ID 不同、装之前删了应用，或钥匙串数据属于另一个团队 |
| “无法安装” | 新版本需要更高的 iOS，或描述文件不含这台设备 |
| 达到 App ID 上限（免费账户） | 每个不同的 Bundle ID 都会占用一个 App ID 7 天 |

## 资料来源

- Apple：[选择会员资格（App ID 与应用数量限制）](https://developer.apple.com/support/compare-memberships/)
- Apple：[TN3125：代码签名内幕——描述文件](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)
- AltStore：[App IDs](https://faq.altstore.io/altstore-classic/app-ids)
- Feather：[GitHub 仓库](https://github.com/claration/feather)

## 相关帮助

- [怎么给未签名的 IPA 签名](sign-unsigned-ipa.md)
- [怎么把证书导入 Feather](import-certificate-feather.md)
- IPAFuse 帮助中心：[侧载应用一打开就闪退](https://ipafuse.com/zh/help/sideloaded-app-crashes-on-launch)

_最后更新：2026-12-14_
