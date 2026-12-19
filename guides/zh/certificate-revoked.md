# iOS 签名证书被撤销（掉签）了怎么办

[English](../certificate-revoked.md) · [Español](../es/certificate-revoked.md)

**简短回答：** 被撤销的证书无法恢复。Apple 已经不再信任它，所以用它签的所有应用都会失效。保留原始 IPA，向证书提供方确认是否已撤销，换一张新证书（很多服务商在保障期内免费补发），再用新的一对文件重新签名。

## 是撤销、过期，还是没包含你的设备？

| 情况 | 应用什么时候失效 | 影响范围 | 常见解决办法 |
|------|------------------|----------|--------------|
| 被撤销 | 提前，由 Apple 决定 | 这张证书签的所有应用 | 换新证书；看服务商的保障条款 |
| 过期 | 到预定的结束日 | 这张证书签的所有应用 | 续期 |
| 描述文件不含 UDID | 第一次安装就失败 | 只有未登记的那台设备 | 登记正确的 UDID |

## 按顺序处理

1. 保留原始 IPA 文件。
2. 向提供方确认证书状态。
3. 拿到替换证书后，把**新的** P12 和描述文件一起导入，并从签名工具里删掉旧的。
4. 用原始 IPA 重新签名，尽量覆盖安装到现有应用上以保留数据。

## 免费路线说明

用免费 Apple 账户签的应用 7 天后打不开，不是被撤销，而是描述文件到期了。在 AltStore、SideStore 或 Sideloadly 里刷新或重签即可。见 [AltStore、SideStore、Sideloadly 对比](altstore-vs-sidestore-vs-sideloadly.md)。

## 关于承诺

没有任何服务能阻止 Apple 撤销证书。请比较保障条款，例如保障多久、补发后到期日是否重新计算，而不是相信“永不掉签”的说法。

## 资料来源

- Apple：[证书概览](https://developer.apple.com/help/account/certificates/certificates-overview)
- Apple：[TN3125：代码签名内幕——描述文件](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)

## 相关帮助

- [“无法验证 App”怎么解决](unable-to-verify-app.md)
- [侧载应用怎么更新](update-sideloaded-app.md)
- [怎么选择 iOS 签名证书](choose-ios-signing-certificate.md)
- IPAFuse 帮助中心（图文版）：[证书掉签了怎么办](https://ipafuse.com/zh/help/ios-certificate-revoked)

_最后更新：2026-12-14_
