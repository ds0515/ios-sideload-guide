# 描述文件（.mobileprovision）里面有什么

[English](../whats-inside-a-provisioning-profile.md) · [Español](../es/whats-inside-a-provisioning-profile.md)

**简短回答：** `.mobileprovision` 是一个包在 CMS 签名里的属性列表（plist）。它把五件事绑在一起：谁可以签名（证书）、什么应用（App ID）、在哪台设备上能跑（设备 UDID）、到什么时候（`ExpirationDate`）、允许哪些能力（entitlements）。iOS 在安装和启动时会把这五项都检查一遍，所以描述文件的问题可能在其中任何一环暴露出来。

> 本文由 IPAFuse 维护。IPAFuse 是一项销售 iOS 单设备签名证书的付费服务；使用本文不需要购买任何东西，文中所有查看描述文件的办法都是免费的。

> 测试状态：字段说明依据 Apple 的 TN3125 技术说明。文本编辑器和终端步骤本次修订未重新测试；不同工具生成的描述文件可能有细微差别。

## 文件格式

[Apple 的 TN3125 技术说明](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)是这样描述的：描述文件是一个**包在 CMS（Cryptographic Message Syntax）签名里的属性列表**。它由 Apple 签名，设备会先验证这个签名，然后才检查应用是否满足里面的条件。应用把描述文件内嵌在 `Payload/*.app/embedded.mobileprovision`，这就是签名工具要求描述文件和 IPA 一起提供的原因。

## 逐个字段看

| 字段 | 说明 | 对安装的影响 |
|------|------|--------------|
| `Name` | 描述文件的显示名 | 签名工具的描述文件列表里显示的就是它 |
| `UUID` | 描述文件的唯一标识 | 工具用它区分不同描述文件 |
| `TeamName` / `TeamIdentifier` | 拥有该描述文件的开发者团队 | 必须与签发你证书的一方一致 |
| `AppIDName` 与 `Entitlements["application-identifier"]` | App ID：ID 前缀加 Bundle ID，也可能是通配符 | 应用的 Bundle ID 必须落在范围内，否则签名时报 Bundle ID 不匹配 |
| `ProvisionedDevices` | 允许安装的 UDID 列表 | 你设备的 UDID 必须在列表里，否则第一次安装就失败 |
| `ProvisionsAllDevices` | 企业标志：对所有设备有效 | 企业签名的应用为什么要在设置里“信任” |
| `DeveloperCertificates` | 允许用这个描述文件签名的证书 | 必须与你 P12 里的证书匹配 |
| `CreationDate` / `ExpirationDate` | 有效期窗口 | 应用在 `ExpirationDate` 之后失效；通常不超过一年 |

对大家最关心的几个字段的补充说明：

- **App ID。** `application-identifier` 由前缀和 Bundle ID 组成，例如 `TEAMID.com.example.app`。通配符 App ID（如 `TEAMID.com.example.*`）覆盖所有以该前缀开头的 Bundle ID；固定 App ID 只覆盖一个应用。Bundle ID 落在范围外会在签名时报错；改过 ID 的应用也可能在安装阶段报“无法验证其完整性”。
- **ProvisionedDevices。** 这是“哪台设备能装”的字段。开发类描述文件列出确切的 UDID；App Store 分发描述文件没有设备列表；企业（In-House）描述文件则带 `ProvisionsAllDevices`，对所有设备有效。如果只有一台设备装不上、其他设备正常，先把这台设备的 [UDID](find-iphone-udid.md) 和这份列表逐字比对。
- **Entitlements。** 描述文件里的 entitlements 是一份允许清单：应用声称的每个 entitlement 都必须在清单里，反过来不成立——清单可以比应用用到的更多。`get-task-allow` 表示可调试构建；`aps-environment` 表示推送。应用声称了清单之外的能力会报 entitlements 不匹配，应用扩展（插件）也需要自己的覆盖。
- **ExpirationDate。** 限制描述文件的有效期，通常不超过一年；它和证书自身的有效期是两个独立的日期——见[怎么查看证书什么时候过期](check-certificate-expiry.md)。

## 免费查看办法

1. **任意文本编辑器。** CMS 包装里的属性列表以 XML 形式存放，所以用纯文本编辑器（VS Code、记事本、纯文本模式的 TextEdit）打开 `.mobileprovision`，能在二进制内容中间看到一段可读的 `<plist>`。直接搜索 `<key>ExpirationDate</key>`、`<key>ProvisionedDevices</key>` 等字段。
2. **macOS 终端。** Apple 在 TN3125 里用的 `security` 命令可以把干净的 plist 写出来：
   ```console
   % security cms -D -i profile.mobileprovision -o profile.plist
   ```
3. **在 iPhone 上。** ESign、Feather 这类签名工具会在证书旁边显示已导入描述文件的 App ID、允许的设备和到期日，通常足够发现不匹配。

描述文件里有你的团队信息和设备 UDID，公开粘贴之前想一下。单独的描述文件签不了任何东西（私钥在 P12 里），但会暴露团队 ID、设备 UDID 和能力清单。

## 免费的在线查看器

IPAFuse 提供一个免费的[描述文件查看器](https://ipafuse.com/zh/tools/provisioning-profile-viewer)，在浏览器里直接读 `.mobileprovision`、macOS 的 `.provisionprofile`，或 IPA 里内嵌的描述文件——不做任何上传。它会显示名称、UUID、团队、App ID、日期、entitlements、里面的证书，以及已登记设备的**数量**（不会显示 UDID 本身）。和上面的检查器一样，它是静态查看器：只读文件，不会联网验证 Apple 的签名。

## 资料来源

- Apple：[TN3125：代码签名内幕——描述文件](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)
- Apple：[Entitlements 文档](https://developer.apple.com/documentation/bundleresources/entitlements)

## 相关帮助

- [P12 和 mobileprovision 是什么](p12-and-mobileprovision.md)
- [怎么查 iPhone 的 UDID](find-iphone-udid.md)
- [怎么查看证书什么时候过期](check-certificate-expiry.md)
- [“无法验证 App”怎么办](unable-to-verify-app.md)
- IPAFuse 帮助中心（图文版）：[P12 和描述文件说明](https://ipafuse.com/zh/help/p12-mobileprovision-explained)

_最后更新：2026-12-16_
