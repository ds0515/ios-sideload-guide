# P12 和 mobileprovision 是什么

[English](../p12-and-mobileprovision.md) · [Español](../es/p12-and-mobileprovision.md)

**简短回答：** `.p12` 文件里是签名证书和它的私钥，用 P12 密码解锁。`.mobileprovision` 描述文件列出允许使用的证书、应用身份、能力（权限）和设备 UDID。ESign、Feather 这类签名工具两个都要，而且必须来自同一次交付。

| 文件 | 内容 | 密码 | 有效期 |
|------|------|------|--------|
| certificate.p12 | 签名证书 + 私钥 | 有，是 P12 密码，不是 Apple 账户密码 | 证书自身的日期 |
| profile.mobileprovision | 允许的证书、App ID、能力、已登记的 UDID | 无 | 描述文件单独的日期 |

## 常见问题

- **密码错误：** 密码只属于某一个 P12。下载损坏也会报同样的错，请重新下载原始包。
- **不匹配：** 描述文件必须允许 P12 里的那张证书。改文件名解决不了，请使用一起交付的那一对。
- **到期日还没到，应用却打不开：** 证书可能已被 Apple 撤销。撤销后文件里的日期不会变。

## 一定需要它们吗？

免费路线不需要。AltStore Classic、SideStore 和 Sideloadly 会用你自己的 Apple 账户自动生成 7 天有效的证书和描述文件。只有用自己开发者账户导出的证书、或服务商提供的证书签名时，才用得到 P12 和 mobileprovision。见[怎么导入 P12 证书](import-p12-certificate.md)。

## 妥善保管

任何拿到 P12 和密码的人都能用你的证书签名应用。把密码存在密码管理器里，和文件分开保存，两者都不要公开。

## 资料来源

- Apple：[TN3125：代码签名内幕——描述文件](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)
- Apple：[证书概览](https://developer.apple.com/help/account/certificates/certificates-overview)

## 相关帮助

- [怎么导入 P12 证书](import-p12-certificate.md)
- [怎么把证书导入 Feather](import-certificate-feather.md)
- IPAFuse 帮助中心（图文版）：[P12 和描述文件说明](https://ipafuse.com/zh/help/p12-mobileprovision-explained)

_最后更新：2026-12-14_
