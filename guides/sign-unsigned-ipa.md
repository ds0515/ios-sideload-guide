# How to Sign an Unsigned IPA

[中文](zh/sign-unsigned-ipa.md) · [Español](es/sign-unsigned-ipa.md)

**Short answer:** An unsigned (or "fakesigned") IPA cannot be installed until it is signed with a certificate and a provisioning profile that include your device. Free: let AltStore Classic, SideStore or Sideloadly sign it with your Apple Account (valid 7 days). With a P12 + mobileprovision: sign it on the iPhone with Feather or ESign, or on a computer with an open-source tool such as zsign. Signing cannot fix an encrypted App Store IPA.

> Testing status: compiled from the tools' official documentation; not re-tested on a device for this revision.

## The problem

You built an app yourself, downloaded an IPA from a project's GitHub releases, or received an IPA marked "unsigned". Installing it fails, or your installer says the signature is missing or invalid.

## Before you start

- **Check that the IPA is decrypted.** Developers' release IPAs and your own builds usually are. IPAs pulled from the App Store are encrypted and fail after re-signing.
- Know your device's [UDID](find-iphone-udid.md) if you will use a certificate.
- Keep the original IPA untouched; always sign a copy.
- Sign only apps you own or are authorized to test.

## What signing does

Signing writes a new code signature into the app using the private key in your certificate, and embeds a provisioning profile that says which devices may run it. iOS checks both when it installs and opens the app. See [P12 and mobileprovision files](p12-and-mobileprovision.md).

## Free steps (Apple Account)

1. Choose a tool: Sideloadly (computer), AltStore Classic (computer + AltServer) or SideStore (computer once). See the [comparison](altstore-vs-sidestore-vs-sideloadly.md).
2. Open the unsigned IPA in the tool. The tool requests a free development certificate and profile from Apple for your device, signs the app and installs it.
3. Free accounts may change the app's bundle identifier so it fits your account; that is expected.
4. Re-sign within 7 days.

## Steps with a P12 + mobileprovision

On the iPhone (no computer):

1. Install an on-device signer you trust, such as [Feather](import-certificate-feather.md) (open source, GPL-3.0).
2. Import the P12, its password and the matching mobileprovision.
3. Import the IPA from Files, choose **Sign**, check the selected certificate and start signing.
4. Install the signed copy.

On a computer (advanced): [zsign](https://github.com/zhlynn/zsign) is an open-source command-line signer. A typical call passes the P12 (`-k`), its password (`-p`), the profile (`-m`) and an output file (`-o`). Check its README for the current options before you run it.

## When a paid option fits

Use a certificate instead of a free Apple Account when the app needs to keep working for more than a week without a computer, or when you need more than 3 sideloaded apps. Your own Apple Developer Program membership gives you full control; a one-device certificate from a provider is an alternative if you do not want a developer account. Compare them in [How to choose an iOS signing certificate](choose-ios-signing-certificate.md).

## Limits and risks

- Apps with extensions, push notifications, iCloud or App Groups need entitlements that your profile may not include. Free accounts are more limited here.
- Changing the bundle identifier creates a separate app; its data does not carry over.
- Anyone who has your P12 and password can sign with your certificate.

## Common mistakes

| Symptom | Likely cause |
|---------|--------------|
| Signing succeeds, app closes on launch | Encrypted IPA, or a missing entitlement |
| "Unable to Install" | Profile does not include this UDID, or the IPA does not support this iOS version |
| "Integrity could not be verified" | Signature and profile do not match; re-sign from the original IPA |
| Password rejected | Wrong P12 password or damaged P12 download |

## Sources

- Apple: [TN3125: Inside code signing: provisioning profiles](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)
- Apple: [Choosing a membership](https://developer.apple.com/support/compare-memberships/)
- Feather: [GitHub repository](https://github.com/claration/feather)
- zsign: [GitHub repository](https://github.com/zhlynn/zsign)
- Sideloadly: [Official site and FAQ](https://sideloadly.io/)

## Related

- [How to install IPA files on iPhone](install-ipa-on-iphone.md)
- [How to import P12 certificates](import-p12-certificate.md)
- IPAFuse help: [Sign an IPA on iPhone without a computer](https://ipafuse.com/en/help/sign-ipa-without-computer)

_Last updated: 2026-12-14_
