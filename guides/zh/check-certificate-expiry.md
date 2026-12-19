# 怎么查看 iOS 签名证书什么时候过期

[English](../check-certificate-expiry.md) · [Español](../es/check-certificate-expiry.md)

**简短回答：** 决定签名应用什么时候打不开的有两个日期：P12 里证书自身的有效期，以及 mobileprovision 描述文件里的 `ExpirationDate`。应用在两者中**较早**的那个日期失效；此外 Apple 也可能在日期到来之前就把证书撤销。这两个日期可以在签名工具里看、在服务商的订单页里看，也可以直接从文件里读——在 Mac 上用“钥匙串访问”或 `security` 命令。

> 本文由 IPAFuse 维护。IPAFuse 是一项销售 iOS 单设备签名证书的付费服务；使用本文不需要购买任何东西，文中所有查看办法在免费签名路线上同样适用。

> 测试状态：查看步骤整理自 Apple 的 TN3125 技术说明和下方链接的 IPAFuse 帮助文章。Mac 命令本次修订未重新运行，设备上的步骤未在真机上重新测试。

## 两个日期，不是一个

签名用的是一对文件，各有各的到期日：

| 文件 | 日期在哪里 | 限制什么 |
|------|------------|----------|
| certificate.p12 | 其中签名证书的 X.509 有效期（Not Before / Not After） | 证书还能不能签名 |
| profile.mobileprovision | 属性列表（plist）里的 `ExpirationDate` 字段 | iOS 还接不接受用它签的应用 |

iOS 启动应用时两者都必须有效，所以要关注的是两者中较早的那个日期。描述文件不会超过它所属证书的期限，而且实际上描述文件往往先到期，所以通常是描述文件的日期决定应用什么时候失效。这也是 [IPAFuse 证书有效期帮助文章](https://ipafuse.com/zh/help/how-long-ios-certificate-lasts)的口径。

一个提醒：文件里印的日期永远不会变。被 Apple 撤销的证书仍然显示一个未来的到期日，所以日期没到不代表证书还有效。离到期日还早应用就打不开，多半是掉签而不是过期——见[证书掉签了怎么办](certificate-revoked.md)。

## 在 iPhone 上查看

不用电脑也能得到有用的答案：

1. **[打开订单页](https://ipafuse.com/zh/order-lookup)。** 上面显示证书当前有效还是已掉签，以及保障截止日期。
2. **在签名工具里看。** 在 ESign 或 Feather 里打开已导入的证书：大多数签名工具会在旁边显示证书到期日，描述文件自己的到期日也会单独显示。
3. **把两者中较早的日期记进日历**，提前一周左右设个提醒。

如果应用在签名工具显示的日期之前就打不开，先按可能的掉签处理，去订单页确认状态。

**免费路线：** 用免费 Apple 账户签发的描述文件在签发 7 天后过期，每台设备最多 3 个应用（[Apple](https://developer.apple.com/support/compare-memberships/)）。如果你用的是 AltStore、SideStore 或 Sideloadly，具体日期不那么重要，因为每周重签本来就是流程的一部分。

## 在 Mac 上查看

**从描述文件读**（`.mobileprovision` 和 Apple macOS 的 `.provisionprofile` 都适用）。下面这条命令来自 Apple 的 [TN3125 技术说明](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)，作用是去掉 CMS 包装、把属性列表写出来：

```console
% security cms -D -i profile.mobileprovision -o profile.plist
```

用任意文本编辑器打开 `profile.plist`，搜索 `ExpirationDate`（顺带看 `CreationDate`）。

**从证书读。** 双击 `.cer` 文件，“钥匙串访问”会在证书摘要里显示 Not Before（生效）和 Expires（到期）日期。P12（证书加私钥）可以用 OpenSSL 手册里的 `pkcs12` 和 `x509` 命令打印日期：

```console
% openssl pkcs12 -in certificate.p12 -nokeys -out cert.pem
% openssl x509 -in cert.pem -noout -dates
```

命令会提示输入 P12 密码；OpenSSL 只在本地打开文件时使用它。不要把 P12 或它的密码粘贴进你不信任的网站。

## 免费的在线检查器

不想敲命令的话，IPAFuse 提供一个免费的[证书有效期检查器](https://ipafuse.com/zh/tools/certificate-expiry-checker)，在浏览器里直接读 `.cer`、`.pem`、`.der`、`.mobileprovision` 和 `.p12` 文件。文件不会离开你的设备，P12 密码只在内存中使用——不会保存、不会发送。页面显示主体、签发者、有效期、剩余天数和 SHA-256 指纹。它是静态查看器：只读日期，不会联网核查掉签或 Apple 证书链，所以它能告诉你文件什么时候到期，不能告诉你证书是否已被撤销。

## 资料来源

- Apple：[TN3125：代码签名内幕——描述文件](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)
- Apple：[证书概览](https://developer.apple.com/help/account/certificates/certificates-overview)
- Apple：[选择会员资格（免费账户限制）](https://developer.apple.com/support/compare-memberships/)
- Apple：[钥匙串访问使用手册](https://support.apple.com/guide/keychain-access/mac)
- OpenSSL：[pkcs12](https://docs.openssl.org/3.0/man1/openssl-pkcs12/) 与 [x509](https://docs.openssl.org/3.0/man1/openssl-x509/) 命令手册

## 相关帮助

- [P12 和 mobileprovision 是什么](p12-and-mobileprovision.md)
- [证书掉签了怎么办](certificate-revoked.md)
- [怎么选择 iOS 签名证书](choose-ios-signing-certificate.md)
- [描述文件（.mobileprovision）里面有什么](whats-inside-a-provisioning-profile.md)
- IPAFuse 帮助中心（图文版）：[iOS 签名证书能用多久](https://ipafuse.com/zh/help/how-long-ios-certificate-lasts)

_最后更新：2026-12-16_
