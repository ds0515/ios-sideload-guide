# How to Fix "Unable to Verify App" on iPhone

[中文](zh/unable-to-verify-app.md) · [Español](es/unable-to-verify-app.md)

**Short answer:** iOS could not confirm that the app's certificate is still valid for this device. Connect to the internet, set the date and time automatically, and reopen the app. If every app from the same certificate fails, the certificate is probably revoked or expired and needs replacing. If only one app fails, re-sign it from the original IPA. Turning on Developer Mode or trusting a developer does not fix a revoked certificate.

> Testing status: the checklist reflects Apple's documented behavior and common support cases. Not re-tested on a device for this revision.

## The problem

You tap a sideloaded app and iOS shows **"Unable to Verify App"** (sometimes with "An internet connection is required to verify…"), and the app does not open.

## Which message do you have?

| Message | When | Usually means |
|---------|------|---------------|
| Unable to Verify App | Opening | No internet at verification, a revoked or expired certificate, or a profile without this device |
| Unable to Install | Installing | The app does not match the device, profile or iOS version |
| Integrity could not be verified | Installing or opening | A signature or profile mismatch in the signed copy |
| Untrusted Enterprise Developer | Opening | An **enterprise** certificate not yet trusted on this device |
| Developer Mode required | Opening (iOS 16+) | A development-signed app; turn on Developer Mode |
| Closes with no message | Opening | A revoked certificate, a missing entitlement or an unsupported iOS version |

## Checklist, in order

1. Working internet (try both Wi-Fi and cellular; turn off any VPN or DNS filter that blocks Apple's servers).
2. **Settings > General > Date & Time** set automatically.
3. Does another app signed with the same certificate open? If none do, go to step 6.
4. Does the profile include this device's full UDID? ([Find your UDID](find-iphone-udid.md))
5. Re-sign from the original, unmodified IPA with the P12 and profile from the same delivery.
6. If every app fails: check the certificate status with whoever issued it. For a free Apple Account, the 7-day profile has probably expired; refresh it in AltStore, SideStore or Sideloadly.

### Personal vs enterprise certificates

A certificate registered to your device's UDID (from your own developer account, a free Apple Account or a provider) has **nothing to trust** in **Settings > General > VPN & Device Management**. On iOS 16 and later, iOS asks for Developer Mode instead. Only enterprise-certificate apps show a developer to trust there, and tapping **Verify App** for them also needs an internet connection ([Apple](https://support.apple.com/en-us/118254)).

## Free fixes

- Free Apple Account apps: refresh before day 7, or re-sign the app in the same tool. Deleting the app is not necessary and loses data.
- Network and clock fixes cost nothing and solve the temporary cases.

## When a paid option fits

If the certificate was revoked, re-signing with the same files will not work. You need a new certificate. If it came from a provider, check whether a replacement is covered by their warranty before buying again. If the weekly expiry of a free account is the cause and keeps recurring, see [How to install an IPA without weekly refresh](install-ipa-without-weekly-refresh.md).

## Limits and risks

- A revoked certificate cannot be restored by anyone, including the provider.
- Dates inside the P12 and profile do not change after revocation, so they cannot confirm the certificate is still valid.
- Changing the device clock to an earlier date is not a fix and breaks other apps.

## Common mistakes

- Turning on Developer Mode to fix a revoked certificate (it does not).
- Trusting an enterprise developer you do not recognize just to make an app open.
- Deleting all apps first; refresh or re-sign keeps data.

## Sources

- Apple: [Install custom enterprise apps on iPhone](https://support.apple.com/en-us/118254)
- Apple: [Enabling Developer Mode on a device](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device)
- Apple: [Choosing a membership (7-day profiles)](https://developer.apple.com/support/compare-memberships/)
- Apple: [TN3125: Inside code signing: provisioning profiles](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)

## Related

- [My certificate was revoked. What now?](certificate-revoked.md)
- [How to import P12 certificates](import-p12-certificate.md)
- IPAFuse help: [Unable to Verify App](https://ipafuse.com/en/help/unable-to-verify-app), [Integrity could not be verified](https://ipafuse.com/en/help/integrity-could-not-be-verified)

_Last updated: 2026-12-14_
