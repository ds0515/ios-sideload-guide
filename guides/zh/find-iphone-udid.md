# 怎么查看 iPhone 的 UDID

[English](../find-iphone-udid.md) · [Español](../es/find-iphone-udid.md)

**简短回答：** iOS 的“设置”里不显示 UDID。在设备上用 Safari 打开 UDID 获取页面，下载描述文件并在“设置”中安装，页面随后就会显示 UDID。不想装描述文件的话，把设备连到 Mac，在“访达”里查看。

## UDID 和其他编号的区别

| 编号 | 样子 | 在哪里看 | 签名证书用不用 |
|------|------|----------|----------------|
| UDID | 新设备是 25 位、中间一个连字符；旧设备 40 位 | 获取 UDID 的描述文件，或 Mac 上的“访达” | 用 |
| 序列号 | 10–12 位字母和数字 | 设置 > 通用 > 关于本机 | 不用 |
| IMEI | 15 位数字 | 设置 > 通用 > 关于本机 | 不用 |
| EID | 32 位数字（eSIM） | 设置 > 通用 > 关于本机 | 不用 |

## 方法一：Safari 描述文件（不用电脑）

1. 在目标设备上用 **Safari** 打开获取页面，不要用其他 App 里的内置浏览器。
2. 只有认得这个网站时才允许下载描述文件。
3. 打开“设置 > 已下载描述文件”（或“通用 > VPN 与设备管理”）查看内容。它应该只请求 UDID，绝不需要你的 Apple 账户密码。
4. 安装后回到 Safari，复制完整的值，包括连字符。

下载后约 8 分钟内没有安装，iOS 会自动删除这个描述文件。找不到“已下载描述文件”时，从头再来一次。

> 注意：这里装的是用来读取 UDID 的描述文件，和签名证书无关。用注册了你 UDID 的个人证书签的应用，不需要去“VPN 与设备管理”点信任。

## 方法二：Mac 上的“访达”

1. 连接设备，只有电脑是你自己的才点“信任”。
2. 在“访达”中选中设备，打开 **通用**，点设备名下方那行文字，直到显示 UDID。
3. 按住 Control 点按，选择 **拷贝 UDID**。

## 购买绑定设备的证书之前

复制粘贴，不要手打；在你要用的那台设备上核对；不要公开。注册到一个 UDID 的证书不能转到另一部手机。

## 资料来源

- Apple：[查找设备标识符](https://developer.apple.com/documentation/xcode/locating-device-identifiers)
- Apple：[查找 iPhone 的序列号或 IMEI](https://support.apple.com/en-us/108037)

## 相关帮助

- [怎么在 iPhone 上安装 IPA 文件](install-ipa-on-iphone.md)
- [怎么选择 iOS 签名证书](choose-ios-signing-certificate.md)
- IPAFuse 帮助中心（图文版）：[获取 iPhone 或 iPad 的 UDID](https://ipafuse.com/zh/help/get-udid-iphone)

_最后更新：2026-12-14_
