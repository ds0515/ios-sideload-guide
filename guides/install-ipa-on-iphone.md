# How to Install IPA Files on iPhone

[中文](zh/install-ipa-on-iphone.md) · [Español](es/install-ipa-on-iphone.md)

**Short answer:** iOS only installs an `.ipa` file that carries a valid signature for your device. Tapping an IPA in the Files app does nothing on its own. You need a tool that signs the file (or installs an already-signed copy): the free route is AltStore Classic, SideStore or Sideloadly with your own Apple Account, which means re-signing every 7 days. A certificate registered to your device's UDID removes the weekly refresh but costs money and can be revoked by Apple.

> Testing status: the steps below summarize each tool's official documentation. They were not re-tested on a device for this revision. Menu names change between versions; follow the labels in your copy of the tool.

## The problem

You have an `.ipa` file (an iOS app package) and want it on your iPhone or iPad, but there is no "Open" or "Install" option, or iOS says the app "could not be installed".

## Before you start

- The IPA must be **decrypted**. IPAs taken straight from the App Store are encrypted for the account that bought them and cannot be re-signed for another device.
- The app must support your iOS version and device type.
- Install only apps you own or are authorized to test.
- In the EU, Japan and Brazil, apps distributed through an alternative app marketplace (for example AltStore PAL) are a different, notarized route; this guide covers sideloading a plain IPA file.

## Pick a route

| You have | Route | Cost | Refresh |
|----------|-------|------|---------|
| A Mac or PC, Wi-Fi | AltStore Classic or Sideloadly with your Apple Account | Free | Every 7 days |
| A computer once, then Wi-Fi | SideStore with your Apple Account | Free | Every 7 days, on the device |
| Your own paid Apple Developer Program membership | Xcode, Sideloadly or an on-device signer | Apple's annual fee | When the profile expires (up to a year) |
| A P12 + mobileprovision that include your UDID | Feather or ESign on the iPhone | Paid certificate | Until the certificate expires or is revoked |

## Steps: free route with a computer (Sideloadly)

1. Install Sideloadly on macOS or Windows from [sideloadly.io](https://sideloadly.io/). On Windows, Sideloadly asks for the web (non-Microsoft Store) versions of iTunes and iCloud.
2. Connect the iPhone by USB, unlock it and tap **Trust** only if the computer is yours.
3. Drag the IPA into Sideloadly and enter your Apple Account email. Use a secondary Apple Account if you prefer not to use your main one.
4. Start the install and wait for "Done".
5. On iOS 16 and later, turn on **Settings > Privacy & Security > Developer Mode** if iOS asks, then restart.
6. Re-sign before 7 days pass. Sideloadly can refresh automatically while the computer is on and the phone is reachable.

AltStore Classic works the same way, except you first install AltStore on the phone through AltServer and then open IPAs from inside AltStore. See [AltStore vs SideStore vs Sideloadly](altstore-vs-sidestore-vs-sideloadly.md).

## Steps: certificate route on the iPhone

1. Get a P12, its password and a mobileprovision that include your device's [UDID](find-iphone-udid.md).
2. Import them into an on-device signer: [Feather](import-certificate-feather.md) or another signer ([general P12 import](import-p12-certificate.md)).
3. Import the IPA from Files, sign it with that certificate and tap install.
4. On iOS 16 and later, iOS may ask for Developer Mode. Apps signed with a certificate registered to your UDID do **not** need "trust" under VPN & Device Management; that step is only for enterprise certificates.

## When a paid option fits

A paid route makes sense if you cannot reach a computer every week, need more than 3 sideloaded apps, or want installs to last months instead of days. There are two kinds: your own Apple Developer Program membership (you control the account) or a one-device certificate bought from a provider (someone else's account, your UDID registered on it). See [How to choose an iOS signing certificate](choose-ios-signing-certificate.md).

## Limits and risks

- Free Apple Accounts: profiles expire 7 days after issue; 3 apps per device; 10 App IDs ([Apple](https://developer.apple.com/support/compare-memberships/)).
- Any certificate can be revoked by Apple at any time; every app signed with it then stops opening together.
- A modified IPA from an unknown source can contain anything. Signing does not make an app safe.
- Your Apple Account password is sent to Apple by these tools, but you are still trusting the tool you run.

## Common mistakes

- Downloading an App Store IPA and expecting to re-sign it (encrypted IPAs fail).
- Trusting a developer under VPN & Device Management for a personal certificate (there is nothing to trust; enable Developer Mode instead if asked).
- Letting the 7-day window lapse while travelling.
- Mixing a P12 from one delivery with a profile from another.

## Sources

- Apple: [Choosing a membership (free vs paid limits)](https://developer.apple.com/support/compare-memberships/)
- Apple: [Enabling Developer Mode on a device](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device)
- Apple: [Distributing apps to your development devices](https://developer.apple.com/documentation/xcode/distributing-apps-to-your-development-devices)
- AltStore: [AltStore PAL v. AltStore Classic](https://faq.altstore.io/altstore-pal-v.-altstore-classic)
- SideStore: [Prerequisites](https://docs.sidestore.io/docs/installation/prerequisites)
- Sideloadly: [Official site and FAQ](https://sideloadly.io/)

## Related

- [How to sign an unsigned IPA](sign-unsigned-ipa.md)
- [How to install an IPA without a computer](install-ipa-without-computer.md)
- [How to fix "Unable to Verify App"](unable-to-verify-app.md)
- IPAFuse help: [Sideloading on iPhone in 2026](https://ipafuse.com/en/help/sideloading-iphone-2026)

_Last updated: 2026-12-14_
