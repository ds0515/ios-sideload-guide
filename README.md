# iOS Sideload Guide

Plain, vendor-neutral answers to the questions people ask most when they sign and install IPA files on an iPhone or iPad. Free routes come first; paid options are described only where they solve something the free routes cannot.

> Maintained by the IPAFuse support team. IPAFuse is a commercial service that sells one-device iOS signing certificates; links to ipafuse.com go to that service's help center. These guides are free under CC BY 4.0, and you do not need to buy anything to use them.
> Last reviewed: 2026-12-19. Steps are compiled from official documentation; guides say so when a step was not re-tested on a device.

## Free ways to install

- [AltStore Classic](https://faq.altstore.io/altstore-pal-v.-altstore-classic): installs any IPA with your own Apple Account; refreshes through AltServer on your Mac or PC.
- [SideStore](https://docs.sidestore.io/docs/installation/prerequisites): needs a computer once, then signs and refreshes on the iPhone over Wi-Fi.
- [Sideloadly](https://sideloadly.io/): installs from macOS or Windows with your Apple Account and can auto-refresh.

With a free Apple Account, Apple limits you to 3 apps per device and the apps expire after 7 days unless refreshed ([Apple](https://developer.apple.com/support/compare-memberships/)). If that does not fit, see [how to install without weekly refresh](guides/install-ipa-without-weekly-refresh.md) for the paid options and their trade-offs.

## Guides

| Question | Short answer | Other languages |
|----------|--------------|------|
| [How do I install IPA files on iPhone?](guides/install-ipa-on-iphone.md) | Sign it for your device first: free with AltStore, SideStore or Sideloadly (7 days), or with a certificate. | [中文](guides/zh/install-ipa-on-iphone.md) · [Español](guides/es/install-ipa-on-iphone.md) |
| [How do I sign an unsigned IPA?](guides/sign-unsigned-ipa.md) | Let a free tool sign it with your Apple Account, or use a P12 + profile in Feather or zsign. Encrypted IPAs cannot be re-signed. | [中文](guides/zh/sign-unsigned-ipa.md) · [Español](guides/es/sign-unsigned-ipa.md) |
| [How do I install an IPA without a computer?](guides/install-ipa-without-computer.md) | SideStore needs a computer once; fully computer-free needs a certificate and an on-device signer. | [中文](guides/zh/install-ipa-without-computer.md) · [Español](guides/es/install-ipa-without-computer.md) |
| [How do I import a P12 certificate?](guides/import-p12-certificate.md) | Import the P12, its password and the matching profile inside a signing app, not in Settings. | [中文](guides/zh/import-p12-certificate.md) · [Español](guides/es/import-p12-certificate.md) |
| [How do I import a certificate into Feather?](guides/import-certificate-feather.md) | Settings > Certificates > +, pick both files, enter the password, Save. | [中文](guides/zh/import-certificate-feather.md) · [Español](guides/es/import-certificate-feather.md) |
| [How do I install Feather itself?](guides/install-feather.md) | Sign `Feather.ipa` once with your P12 + profile (another signer, zsign, or a web signer you trust), install it, then import the same certificate. | [中文](guides/zh/install-feather.md) · [Español](guides/es/install-feather.md) |
| [AltStore vs SideStore vs Sideloadly](guides/altstore-vs-sidestore-vs-sideloadly.md) | All free with a 7-day limit; they differ in how much they need a computer. | [中文](guides/zh/altstore-vs-sidestore-vs-sideloadly.md) · [Español](guides/es/altstore-vs-sidestore-vs-sideloadly.md) |
| [How do I install an IPA without weekly refresh?](guides/install-ipa-without-weekly-refresh.md) | Use a longer-lasting signature: your own developer account, a certificate for your UDID, or AltStore PAL where available. | [中文](guides/zh/install-ipa-without-weekly-refresh.md) · [Español](guides/es/install-ipa-without-weekly-refresh.md) |
| [How do I update a sideloaded app?](guides/update-sideloaded-app.md) | Sign the new IPA the same way and install over the old app without deleting it; keep the bundle ID. | [中文](guides/zh/update-sideloaded-app.md) · [Español](guides/es/update-sideloaded-app.md) |
| [How do I fix "Unable to Verify App"?](guides/unable-to-verify-app.md) | Check internet and clock, then revocation, then whether the profile includes your UDID. | [中文](guides/zh/unable-to-verify-app.md) · [Español](guides/es/unable-to-verify-app.md) |
| [How do I choose an iOS signing certificate?](guides/choose-ios-signing-certificate.md) | Free first; then your own developer account or a one-device certificate; avoid shared enterprise certificates. | [中文](guides/zh/choose-ios-signing-certificate.md) · [Español](guides/es/choose-ios-signing-certificate.md) |
| [How do I find my iPhone UDID?](guides/find-iphone-udid.md) | Not in Settings. Use a UDID capture profile in Safari, or Finder on a Mac. | [中文](guides/zh/find-iphone-udid.md) · [Español](guides/es/find-iphone-udid.md) |
| [What are P12 and mobileprovision files?](guides/p12-and-mobileprovision.md) | P12 = certificate + private key; mobileprovision = which certificate, app and devices are allowed. | [中文](guides/zh/p12-and-mobileprovision.md) · [Español](guides/es/p12-and-mobileprovision.md) |
| [My certificate was revoked. What now?](guides/certificate-revoked.md) | Revocation cannot be undone; get a new certificate and re-sign from the original IPA. | [中文](guides/zh/certificate-revoked.md) · [Español](guides/es/certificate-revoked.md) |
| [How do I check when my signing certificate expires?](guides/check-certificate-expiry.md) | Two dates decide: the certificate's and the profile's; apps stop at the earlier one. Read them in your signing app, on the order page, or from the files. | [中文](guides/zh/check-certificate-expiry.md) · [Español](guides/es/check-certificate-expiry.md) |
| [What's inside a provisioning profile?](guides/whats-inside-a-provisioning-profile.md) | A signed plist: which certificate, which App ID, which UDIDs, which entitlements, until when. A text editor or `security cms -D` shows it. | [中文](guides/zh/whats-inside-a-provisioning-profile.md) · [Español](guides/es/whats-inside-a-provisioning-profile.md) |
| [iOS signing and install errors: quick lookup](guides/signing-errors-quick-lookup.md) | Message → most likely cause → what to do first, for the 14 most common signing and install errors. | [中文](guides/zh/signing-errors-quick-lookup.md) · [Español](guides/es/signing-errors-quick-lookup.md) |

## Ground rules

- Sign only apps you own or are authorized to test.
- Never share your P12, its password or your full UDID publicly.
- A certificate registered to your own UDID needs no "trust" step in VPN & Device Management; that step is for enterprise certificates. On iOS 16 and later, iOS may ask for Developer Mode instead.
- No signing service can stop Apple from revoking a certificate; compare warranty terms instead of promises.

## Contributing

Corrections are welcome. Open an issue or pull request with the iOS version and signing app version you tested.

## Further reading

- Apple: [Choosing a membership](https://developer.apple.com/support/compare-memberships/)
- Apple: [Locating device identifiers](https://developer.apple.com/documentation/xcode/locating-device-identifiers)
- Apple: [Inside code signing: provisioning profiles](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)
- [IPAFuse help center (English and Chinese)](https://ipafuse.com/en/help)
- IPAFuse free tools: [Certificate Expiry Checker](https://ipafuse.com/en/tools/certificate-expiry-checker) · [Provisioning Profile Viewer](https://ipafuse.com/en/tools/provisioning-profile-viewer) · [Signing Error Lookup](https://ipafuse.com/en/tools/signing-errors)
