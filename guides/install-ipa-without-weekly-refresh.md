# How to Install an IPA Without Weekly Refresh

[中文](zh/install-ipa-without-weekly-refresh.md) · [Español](es/install-ipa-without-weekly-refresh.md)

**Short answer:** The 7-day refresh comes from Apple's free account: its provisioning profiles expire 7 days after they are issued. To stop refreshing every week you need a signature that lasts longer: your own paid Apple Developer Program membership (profiles up to a year), a certificate whose profile includes your UDID, or, for notarized apps in the EU, Japan or Brazil, an alternative marketplace such as AltStore PAL. TrollStore avoids expiry only on a narrow set of old iOS versions.

> Testing status: compiled from Apple and project documentation; not re-tested on a device for this revision.

## The problem

Apps you sideloaded with AltStore Classic, SideStore or Sideloadly stop opening after a week, or you keep forgetting the refresh.

## Why it happens

With a free Apple Account, Apple allows up to 3 apps per device and 10 App IDs, and the provisioning profiles that let an app run expire 7 days from issue ([Apple](https://developer.apple.com/support/compare-memberships/)). No tool can lengthen that; tools can only re-sign automatically before it runs out.

## Free options

| Option | What it does | Catch |
|--------|--------------|-------|
| Automate the refresh | Sideloadly's daemon, AltServer, or SideStore on-device refresh re-sign before day 7 | Still weekly; the refresh must succeed |
| AltStore PAL (EU, Japan, Brazil) | Installs notarized apps without expiry | Only apps published to its sources, not any IPA |
| TrollStore | Installs apps permanently | Only iOS 14.0 beta 2 – 16.6.1, 16.7 RC (20H18) and 17.0; never 16.7.x or 17.0.1+ ([TrollStore](https://github.com/opa334/TrollStore)) |

If you only need to refresh reliably, the cheapest fix is often SideStore with Wi-Fi refresh, or leaving the computer running Sideloadly or AltServer.

## Paid options

**Your own Apple Developer Program membership.** Apple's annual fee gives you profiles that last up to a year and up to 100 devices per device type per membership year. You can use it in Sideloadly, AltStore, Xcode or an on-device signer. You control the account and the certificate is not shared with strangers, although Apple can still revoke it for policy reasons. This is the most robust choice if you are comfortable managing a developer account.

**A certificate for your UDID from a provider.** You receive a P12, its password and a mobileprovision that include your device; you sign on the iPhone with [Feather](import-certificate-feather.md) or ESign. Apps run until the certificate expires or is revoked, with no weekly refresh. The account belongs to the provider, so check what happens if Apple revokes it.

Disclosure: these guides are maintained by the IPAFuse support team, and IPAFuse sells one-device certificates of this kind. Plans differ by the length of the revoke warranty (90, 180 or 350 days at the time of writing); see the [pricing page](https://ipafuse.com/en/pricing) for current terms and payment methods. Any provider can work; compare their warranty terms rather than promises.

## Steps (certificate route)

1. Find your [UDID](find-iphone-udid.md).
2. Get a P12 + mobileprovision that include it.
3. Import both into an on-device signer and sign your IPA ([import guide](import-p12-certificate.md)).
4. Install. On iOS 16+ enable Developer Mode if asked; there is no developer to trust.
5. Keep the original IPA and the certificate files somewhere safe for re-signing later.

## Limits and risks

- A paid certificate removes the 7-day expiry, not the risk of revocation. When Apple revokes it, every app signed with it stops together.
- "Never revoked" guarantees are not possible. Look instead at whether a replacement is free during a warranty period and whether the end date restarts.
- Enterprise certificates shared among many users are revoked more often and need a trust step in VPN & Device Management.

## Common mistakes

- Buying a certificate for the wrong UDID (it cannot be moved to another device).
- Assuming a later expiry date inside the file means it was not revoked.
- Deleting the app before re-signing, which removes its data.

## Sources

- Apple: [Choosing a membership](https://developer.apple.com/support/compare-memberships/)
- Apple: [Devices overview (100 devices per type)](https://developer.apple.com/help/account/devices/devices-overview/)
- Apple: [Purchase and activation](https://developer.apple.com/support/purchase-activation/)
- AltStore: [AltStore PAL v. AltStore Classic](https://faq.altstore.io/altstore-pal-v.-altstore-classic)
- TrollStore: [GitHub repository](https://github.com/opa334/TrollStore)

## Related

- [My certificate was revoked. What now?](certificate-revoked.md)
- [How to choose an iOS signing certificate](choose-ios-signing-certificate.md)
- IPAFuse help: [Sideload without the 7-day limit](https://ipafuse.com/en/help/sideload-without-7-day-limit)

_Last updated: 2026-12-14_
