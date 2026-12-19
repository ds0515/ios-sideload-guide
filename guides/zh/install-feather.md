# 怎么用自己的证书在 iPhone 上安装 Feather

[English](../install-feather.md) · [Español](../es/install-feather.md)

**简短回答：** Feather 本身也是一个 IPA，要先签好名才能装上，之后才能用它签别的应用。先从它的 [releases 页面](https://github.com/claration/feather/releases)下载 `Feather.ipa`，再用你已经信任的任意一种签名工具，拿你的 `.p12` 和 `.mobileprovision` 签一次：可以是另一个设备端签名工具、电脑上的 `zsign`，或者网页签名。装好签名后的副本，iOS 提示时打开开发者模式，然后打开 Feather，在 **Settings > Certificates** 里导入同一套证书。

> 测试状态：步骤整理自 Feather 的 README、Wiki 和 zsign 的 README（下方链接固定到具体版本）。本次修订未在真机上重新测试，不同版本的菜单名称可能不同。

## 遇到的问题

你已经有一套包含本机 UDID 的证书（P12 + mobileprovision + 密码），想装 Feather 在 iPhone 上签应用。但 Feather 不在 App Store 里，没签名的 `Feather.ipa` 装不上。

## 适用条件

- `certificate.p12`、P12 密码和配套的 `profile.mobileprovision`，来自同一次交付。
- 描述文件里包含这台设备的 UDID。不确定的话，参考[描述文件里有什么？](whats-inside-a-provisioning-profile.md)查看。
- 从 <https://github.com/claration/feather/releases> 下载最新的 `Feather.ipa`。只从这里下载：被改过的副本，可以对你之后导入的证书做任何事。

## 选一种方式给 Feather 签名

| 方式 | 需要什么 | P12 会不会外泄 |
|-----|-------|-------------------------|
| A. 用另一个设备端签名工具（ESign、KSign 等） | 手机上已经装好这个工具 | 不会，一直留在手机上 |
| B. 电脑上用 `zsign` | Mac、Linux 或 Windows；数据线，或 Mac 上的 Apple Configurator | 不会，一直留在你的电脑上 |
| C. 网页签名 | iPhone 上的浏览器 | **会**，要把 P12 和密码上传给对方 |
| D. 先用 AltStore 或 SideStore 安装 | 免费 Apple 账号；每 7 天续签一次 | 不会，但 Feather 本身用的是你的 Apple 账号签名，不是你的证书 |

### A. 用另一个设备端签名工具

1. 把 `Feather.ipa` 存到「文件」App。
2. 在你已经装好的签名工具里导入这个 IPA，用你的证书签名并安装，和签其他应用的做法一样。
3. 接着看[装好之后](#装好之后)。

### B. 电脑上用 zsign

[zsign](https://github.com/zhlynn/zsign) 是开源的命令行签名工具。

```sh
zsign -k certificate.p12 -p 'YOUR_P12_PASSWORD' -m profile.mobileprovision -o Feather-signed.ipa Feather.ipa
```

- `-k` 指定 P12，`-p` 指定 P12 密码，`-m` 指定描述文件，`-o` 指定输出文件。
- 用数据线安装 `Feather-signed.ipa`，例如 Mac 上的 Apple Configurator，或 libimobiledevice 里的 `ideviceinstaller`。zsign 的 `-i` 参数可以通过 `ideviceinstaller` 一步完成签名和安装。
- 密码要加引号，防止命令行改动 `$`、`!` 这类字符。

### C. 用网页签名

Feather 自己的 Wiki 介绍了一个网页签名站：上传 `.p12`、`.mobileprovision`、密码和 IPA，在对方服务器上签名并安装。这条路能走通，但运营那台服务器的人会拿到你的私钥和密码，可以用你的证书签任何东西。优先用 A 或 B。如果一定要用网页签名，请用给你发证书的那家公司自己提供的（有些服务商在订单页就有），不要用来路不明的网站。

### D. 先用 AltStore 或 SideStore 安装

Feather 发布了一个 AltStore 源（README 里有链接）。在 AltStore Classic 或 SideStore 里添加这个源，就能装上用你的免费 Apple 账号签名的 Feather，所以 Feather 本身仍要每 7 天续签。在 Feather 里你照样可以导入自己的证书，用它签其他应用。参考 [AltStore、SideStore、Sideloadly 对比](altstore-vs-sidestore-vs-sideloadly.md)。

## 装好之后

1. iOS 16 及以上，如果提示需要开发者模式，打开 **设置 > 隐私与安全性 > 开发者模式**，开启后按提示重启。用的是注册到你 UDID 的证书，不需要去「VPN 与设备管理」里信任开发者。
2. 打开 Feather，进入 **Settings > Certificates**，点 **+**，导入同一套 `.p12`、`.mobileprovision` 和密码。完整步骤见[怎么把证书导入 Feather](import-certificate-feather.md)。
3. 在 **Library** 里签名并安装第一个应用。

## 装不上或打不开时

- **提示「无法安装」或「无法验证其完整性」**：描述文件里没有这台设备的 UDID，P12 和描述文件不是同一次交付的，或者证书已被吊销。参考 [iOS 签名与安装报错速查](signing-errors-quick-lookup.md)。
- **Feather 装上了但一打开就闪退**：通常是没开开发者模式，或者证书已被吊销。参考[证书被吊销了怎么办？](certificate-revoked.md)
- **在 Feather 里签好的应用一直停在 "Ready"**：这是 Feather 的安装服务问题，和证书无关。Feather 的 Wiki 在 [Troubleshooting](https://github.com/claration/feather/wiki/Troubleshooting) 里有说明。

## 限制与风险

- Feather 是否可信，取决于你装的那个 IPA。请使用官方 releases。
- 证书到期或被吊销后，Feather 本身也会打不开。用新证书按同样的方法重新签一次 `Feather.ipa`。
- 不要公开你的 P12、P12 密码和完整 UDID。

## 资料来源

- Feather：[README 与下载链接](https://github.com/claration/feather)、[releases](https://github.com/claration/feather/releases)
- Feather Wiki（固定版本）：[Using an Apple Developer Account](https://github.com/claration/feather/wiki/Using-an-Apple-Developer-Account/2ecb8e822fd47e5dc942f82df381c0dcd7517077)、[Troubleshooting](https://github.com/claration/feather/wiki/Troubleshooting/2ecb8e822fd47e5dc942f82df381c0dcd7517077)
- zsign（固定版本）：[README 用法](https://github.com/zhlynn/zsign/blob/9299685bab7ef99827e06e5dfda93af747386590/README.md#usage)
- Apple：[Enabling Developer Mode on a device](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device)

## 相关帮助

- [怎么把证书导入 Feather](import-certificate-feather.md)
- [P12 和 mobileprovision 是什么？](p12-and-mobileprovision.md)
- IPAFuse 帮助：[Feather 证书：Feather 需要什么、从哪里获取？](https://ipafuse.com/zh/help/feather-certificate)

_最后更新：2026-12-19_
