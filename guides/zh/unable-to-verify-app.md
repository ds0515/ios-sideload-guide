# iPhone 提示“无法验证 App”怎么解决

[English](../unable-to-verify-app.md) · [Español](../es/unable-to-verify-app.md)

**简短回答：** iOS 无法确认这个应用的证书对本设备仍然有效。先联网、把日期与时间设为自动，再重新打开应用。如果同一张证书签的应用全都打不开，证书很可能已被撤销或过期，需要更换；如果只有一个应用打不开，用原始 IPA 重新签名。开启开发者模式或信任开发者都修复不了已撤销的证书。

> 测试状态：检查清单依据 Apple 公开说明和常见客服案例整理，本次修订未在真机上重新测试。

## 遇到的问题

点开侧载的应用，iOS 提示 **“无法验证 App”**（有时附带“需要互联网连接来验证……”），应用打不开。

## 你看到的是哪种提示？

| 提示 | 出现时机 | 通常意味着 |
|------|----------|------------|
| 无法验证 App | 打开时 | 校验时没网、证书已撤销或过期，或描述文件不含这台设备 |
| 无法安装 | 安装时 | 应用与设备、描述文件或 iOS 版本不匹配 |
| 无法验证完整性 | 安装或打开时 | 签好的副本里签名与描述文件不匹配 |
| 未受信任的企业级开发者 | 打开时 | **企业证书**尚未在本机信任 |
| 需要开发者模式 | 打开时（iOS 16+） | 开发签名的应用，开启开发者模式即可 |
| 无提示直接闪退 | 打开时 | 证书已撤销、缺少权限或不支持当前 iOS 版本 |

## 按顺序检查

1. 网络正常（Wi-Fi 和蜂窝数据都试一下；关掉可能拦截 Apple 服务器的 VPN 或 DNS 过滤）。
2. “设置 > 通用 > 日期与时间”设为自动。
3. 同一张证书签的其他应用能打开吗？一个都打不开就跳到第 6 步。
4. 描述文件里有这台设备的完整 UDID 吗？（[获取 UDID](find-iphone-udid.md)）
5. 用原始、未改动的 IPA，以及同一次交付的 P12 和描述文件重新签名。
6. 所有应用都打不开：向证书签发方确认证书状态。如果是免费 Apple 账户，多半是 7 天描述文件过期了，在 AltStore、SideStore 或 Sideloadly 里刷新即可。

### 个人证书与企业证书

注册了你设备 UDID 的证书（来自你自己的开发者账户、免费 Apple 账户或服务商），在“设置 > 通用 > VPN 与设备管理”里**没有需要信任的项目**；iOS 16 及以上会改为要求开启开发者模式。只有企业证书签的应用才会在那里出现需要信任的开发者，而且点“验证 App”同样需要联网（[Apple](https://support.apple.com/en-us/118254)）。

## 免费解决办法

- 免费 Apple 账户签的应用：在第 7 天前刷新，或用同一个工具重新签名。不必删除应用，删了会丢数据。
- 网络和时间的问题不花钱就能解决，临时性的情况都属于这类。

## 什么时候适合付费

证书被撤销后，用同一套文件重签没有用，需要新证书。如果证书来自服务商，再次购买前先看是否在对方的保障范围内可以免费补发。如果是免费账户每周过期反复造成的，见[不想每周重签怎么装 IPA](install-ipa-without-weekly-refresh.md)。

## 限制与风险

- 已撤销的证书谁也恢复不了，服务商也不行。
- 证书被撤销后，P12 和描述文件里的日期不会变，看日期无法确认证书仍然有效。
- 把系统时间往前调不是解决办法，还会弄坏其他应用。

## 常见错误

- 想靠开启开发者模式修复已撤销的证书（没用）。
- 为了让应用能打开，去信任一个不认识的企业开发者。
- 先把应用全删了；刷新或重签可以保留数据。

## 资料来源

- Apple：[在 iPhone 上安装自定企业应用](https://support.apple.com/en-us/118254)
- Apple：[在设备上启用开发者模式](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device)
- Apple：[选择会员资格（7 天描述文件）](https://developer.apple.com/support/compare-memberships/)
- Apple：[TN3125：代码签名内幕——描述文件](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)

## 相关帮助

- [证书掉签了怎么办](certificate-revoked.md)
- [怎么导入 P12 证书](import-p12-certificate.md)
- IPAFuse 帮助中心：[无法验证 App](https://ipafuse.com/zh/help/unable-to-verify-app)、[无法验证完整性](https://ipafuse.com/zh/help/integrity-could-not-be-verified)

_最后更新：2026-12-14_
