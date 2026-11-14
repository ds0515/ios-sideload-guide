# iOS Sideload Guide

Plain, vendor-neutral answers to the questions people ask most when they sign and install IPA files on an iPhone or iPad with a device-bound certificate.

> Maintained by the IPAFuse support team. Text is licensed under CC BY 4.0 — reuse it with attribution.
> Last reviewed: 2026-11-14.

## Guides

| Question | Short answer |
|----------|--------------|
| [How do I find my iPhone UDID?](guides/find-iphone-udid.md) | Not in Settings. Use a UDID capture profile in Safari, or Finder on a Mac. |
| [What are P12 and mobileprovision files?](guides/p12-and-mobileprovision.md) | P12 = certificate + private key; mobileprovision = which certificate, app and devices are allowed. |
| [My certificate was revoked. What now?](guides/certificate-revoked.md) | Revocation cannot be undone; get a new certificate and re-sign from the original IPA. |
| [How do I fix "Unable to Verify App"?](guides/unable-to-verify-app.md) | Check internet and clock, then revocation, then whether the profile includes your UDID. |

## Ground rules

- Sign only apps you own or are authorized to test.
- Never share your P12, its password or your full UDID publicly.
- No signing service can stop Apple from revoking a certificate; compare warranty terms instead of promises.

## Contributing

Corrections are welcome. Open an issue or pull request with the iOS version and signing app version you tested.

## Further reading

- Apple: [Locating device identifiers](https://developer.apple.com/documentation/xcode/locating-device-identifiers)
- Apple: [Inside code signing: provisioning profiles](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)
- [IPAFuse help center (English and Chinese)](https://ipafuse.com/en/help?utm_source=github&utm_medium=geo&utm_campaign=geo_offsite)
