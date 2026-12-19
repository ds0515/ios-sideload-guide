# 怎么导入 P12 证书

[English](../import-p12-certificate.md) · [Español](../es/import-p12-certificate.md)

**简短回答：** P12 要和配套的 `.mobileprovision`、P12 密码一起导入**签名工具**（Feather、ESign 等），而不是像描述文件那样在 iPhone“设置”里安装。在“文件”App 里解压交付的 ZIP，在签名工具的证书页面分别选中同一次交付的 `.p12` 和 `.mobileprovision`，输入密码后保存，再确认描述文件里有你的设备。

> 测试状态：整理自 Feather 源代码和公开资料；ESign 的按钮名随版本变化。本次修订未在真机上重新测试。

## 遇到的问题

你拿到了 `certificate.p12`、`profile.mobileprovision` 和一个密码（通常打包在 ZIP 里），不知道该放到哪里，或者导入时提示密码错误、证书不匹配。

## 适用条件

- 两个文件必须来自**同一次交付**。P12 只能配合允许这张证书的描述文件使用。
- 密码只属于这一个 P12，不是你的 Apple 账户密码。
- 先装好签名工具。购买或拿到证书并不会自动装上签名工具。
- 如果文件是 ZIP，在“文件”App 里点一下即可解压。

## 步骤（任意设备端签名工具）

1. 打开签名工具的证书页面（Feather：**Settings > Certificates**，再点 **+**）。
2. 选择 `.p12` 文件。
3. 选择 `.mobileprovision` 文件。
4. 输入 P12 密码并保存。
5. 打开已保存证书的详情，查看到期日；能看到设备列表的话，确认里面有你的设备。

Feather 有单独的分步教程：[怎么把证书导入 Feather](import-certificate-feather.md)。

### 不要在“设置”里安装 P12

在“文件”里直接打开 P12，iOS 可能会提示把它作为描述文件安装到“设置”。那只是把身份放进系统钥匙串，签名工具用不了。侧载时请在签名工具里导入。

## 免费替代方案

如果你根本没有 P12，免费路线也不需要它：AltStore Classic、SideStore 和 Sideloadly 会用你自己的 Apple 账户自动生成 7 天有效的开发证书。见 [AltStore、SideStore、Sideloadly 对比](altstore-vs-sidestore-vs-sideloadly.md)。

## 什么时候适合付费

P12 + mobileprovision 有两个来源：自己的 Apple Developer Program 会员（在 Mac 的“钥匙串访问”里导出 P12，在开发者账户里下载描述文件），或者替你登记 UDID 的服务商。见[怎么选择 iOS 签名证书](choose-ios-signing-certificate.md)。

## 限制与风险

- 任何拿到 P12 和密码的人都能用它签名。文件和密码分开保存，例如文件放“文件”App，密码放密码管理器。
- 导入成功只说明文件能打开，不能说明证书没有被撤销。
- 证书被撤销后，文件里的日期不会变。

## 常见错误

| 报错或现象 | 原因 | 解决 |
|------------|------|------|
| 密码错误 | 用了别的 P12 的密码、输错，或下载损坏 | 从同一次交付里复制密码，重新下载整个包 |
| 证书和描述文件不匹配 | 两个文件来自不同交付 | 使用同一次交付的一对文件 |
| 保存按钮点不了 | 只选了一个文件 | 两个文件都选上 |
| 导入成功但应用提示“无法安装” | 描述文件不含这台设备的 UDID | 核对订单或描述文件里的 UDID |
| 导入成功但所有应用都“无法验证” | 证书已被撤销 | 见[证书掉签怎么办](certificate-revoked.md) |

## 资料来源

- Apple：[TN3125：代码签名内幕——描述文件](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)
- Apple：[证书概览](https://developer.apple.com/help/account/certificates/certificates-overview)
- Feather：[证书导入界面（源代码）](https://github.com/claration/feather/blob/31ab6de455f2a6108f6830e343dee826310c03be/Feather/Views/Settings/Certificates/CertificatesAddView.swift)

## 相关帮助

- [P12 和 mobileprovision 是什么](p12-and-mobileprovision.md)
- IPAFuse 帮助中心：[P12 密码错误](https://ipafuse.com/zh/help/p12-password-incorrect)、[把证书导入 ESign](https://ipafuse.com/zh/help/import-certificate-esign)

_最后更新：2026-12-14_
