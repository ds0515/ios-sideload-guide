# 怎么把证书导入 Feather

[English](../import-certificate-feather.md) · [Español](../es/import-certificate-feather.md)

**简短回答：** 在 Feather 里打开 **Settings > Certificates**，点 **+**，用 **Import Certificate File** 选 `.p12`，用 **Import Provisioning File** 选 `.mobileprovision`，输入 P12 密码后点 **Save**。然后在 **Library** 导入 IPA，选择 **Sign**，确认所选证书，点 **Start Signing**，再安装出现在 **Signed** 下的副本。

> 测试状态：按钮名取自 Feather 开源代码（下方链接固定到具体提交）和公开界面。本次修订未在真机上重新测试，不同版本菜单位置可能不同。

## 遇到的问题

你已经装好 Feather，也有证书（P12 + mobileprovision + 密码），想不用电脑直接在 iPhone 上签名并安装 IPA。

## 关于 Feather

Feather 是免费、开源（GPL-3.0）的设备端应用管理和安装工具，使用 Apple Developer Program 体系的证书签名。它不自带证书，而且它本身也是一个 IPA，需要先用有效签名装上。请从它的 [GitHub 仓库](https://github.com/claration/feather)获取；还没装上的话，参考[怎么用自己的证书安装 Feather](install-feather.md)。

## 适用条件

- Feather 已安装并能打开。
- `certificate.p12`、P12 密码和配套的 `profile.mobileprovision` 来自同一次交付，已在“文件”里解压。
- 一个你拥有或获授权测试的已解密 IPA，并保留原始副本。

## 步骤

### 1. 添加证书

1. 打开 **Settings**，进入 **Certificates**。点 **+**（列表为空时可能显示 **Import**）。
2. 在 **New Certificate** 页面点 **Import Certificate File**，选择 `.p12`。
3. 点 **Import Provisioning File**，选择 `.mobileprovision`。
4. 在 **Password** 输入 P12 密码。只有这个 P12 确实没有密码时才留空。
5. 需要的话填一个备注名，然后点 **Save**。两个文件都选好之前 Save 是灰的。

### 2. 检查证书

打开这条证书的 **Get Info**。能看到的话，查看 **Expires**、**Revoked** 和 **Provisioned Devices**，确认里面有你的设备。到期日还没到，不代表没有被撤销。

### 3. 签名并安装 IPA

1. 打开 **Library**，点 **+**，选择 **Import from Files**，选中 IPA。
2. 在 **Imported** 下找到这个应用，从操作里选择 **Sign**。
3. 在 **Signing** 中确认选中的证书（保存了多张时选目标那张）。
4. 点 **Start Signing**，等结果出来。
5. 在 **Signed** 下找到输出的应用并安装。签名和安装是两个独立步骤。
6. iOS 16 及以上可能要求开启开发者模式。注册了你 UDID 的证书没有需要信任的开发者。

## 导入失败时

- **提示密码错误**：从证书附带的文本文件里复制密码，不要手打，并检查末尾有没有空格、有没有长得像的字符。密码只对这个 P12 有效，别的交付里的密码用不了。
- **Save 一直是灰的**：两个文件里有一个没选上，或者文件还在 ZIP 里。先在「文件」App 里解压。
- **导入成功，但签好的应用装不上**：P12 和描述文件不是同一次交付的，或者描述文件里没有这台设备的 UDID。在 **Get Info** 里看 **Provisioned Devices**。

## 免费替代方案

Feather 需要 Apple Developer Program 体系的证书。没有证书又不想花钱，请改用免费 Apple 账户工具（SideStore、AltStore Classic 或 Sideloadly），接受 7 天重签。见 [AltStore、SideStore、Sideloadly 对比](altstore-vs-sidestore-vs-sideloadly.md)。

## 什么时候适合付费

只要你有包含自己 UDID 的 P12 和描述文件，无论来自自己的开发者会员还是服务商，Feather 都适用。见[怎么选择 iOS 签名证书](choose-ios-signing-certificate.md)。

## 限制与风险

- Feather 会把 P12 存在设备上。给手机设锁屏，不要分享包含它的备份。
- 签名时改 Bundle ID 或删除扩展，会变成另一个应用或导致功能异常；不清楚原因就保持默认。
- Feather 无法阻止 Apple 撤销证书。

## 常见错误

- P12 和描述文件来自两次不同的交付。
- 点 **Imported** 里的应用以为能直接安装（只有 **Signed** 里的副本能装）。
- 失败后拿已经改过的副本重签，而不是用原始 IPA。

## 资料来源

- Feather：[GitHub 仓库](https://github.com/claration/feather)
- Feather 源代码（固定提交）：[CertificatesAddView.swift](https://github.com/claration/feather/blob/31ab6de455f2a6108f6830e343dee826310c03be/Feather/Views/Settings/Certificates/CertificatesAddView.swift)、[CertificatesInfoView.swift](https://github.com/claration/feather/blob/31ab6de455f2a6108f6830e343dee826310c03be/Feather/Views/Settings/Certificates/Info/CertificatesInfoView.swift)
- Apple：[在设备上启用开发者模式](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device)

## 相关帮助

- [怎么导入 P12 证书](import-p12-certificate.md)
- [侧载应用怎么更新](update-sideloaded-app.md)
- IPAFuse 帮助中心：[把证书导入 Feather](https://ipafuse.com/zh/help/import-certificate-feather)

_最后更新：2026-12-19_
