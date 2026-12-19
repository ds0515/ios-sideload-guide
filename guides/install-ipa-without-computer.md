# How to Install an IPA Without a Computer

[中文](zh/install-ipa-without-computer.md) · [Español](es/install-ipa-without-computer.md)

**Short answer:** There is no fully free way to sideload an arbitrary IPA without ever touching a computer. The closest free option is SideStore: it needs a computer once for setup, then signs and refreshes apps on the iPhone over Wi-Fi every 7 days. In the EU, Japan and Brazil, notarized apps can be installed from alternative marketplaces such as AltStore PAL with no computer. The no-computer route for any IPA is an on-device signer (Feather, ESign) plus a certificate that includes your UDID, which is paid.

> Testing status: compiled from official documentation; not re-tested on a device for this revision.

## The problem

You only have an iPhone or iPad, no Mac or PC, and want to install an `.ipa`.

## Who this applies to

| Your situation | Realistic option |
|----------------|------------------|
| You can borrow a computer once | SideStore (free) |
| You live in the EU, Japan or Brazil and the app is offered on a marketplace | AltStore PAL or another alternative marketplace (free or the app's price) |
| The developer offers TestFlight | TestFlight from the App Store (free) |
| No computer at all, any IPA | Certificate + on-device signer (paid) |

## Free option: SideStore (computer once)

According to SideStore's documentation you need: iOS/iPadOS 15.0 or later with a passcode, an Apple Account, a **Wi-Fi** connection (cellular is not enough), the LocalDevVPN app from the App Store, and a computer only for the first install.

1. Install LocalDevVPN and connect it; allow the VPN configuration.
2. On a computer, follow SideStore's [install guide](https://docs.sidestore.io/docs/installation/install) to put SideStore on the phone.
3. From then on, open IPAs in SideStore on the phone. Keep LocalDevVPN on whenever you install, update or refresh.
4. Refresh within 7 days. The free Apple Account limits (3 apps, 10 App IDs) still apply.

## Free option: alternative marketplaces (EU, Japan, Brazil)

AltStore PAL is an official alternative app marketplace. It installs **notarized** apps that developers publish there, without a computer and without 7-day expiry. It does not install arbitrary IPA files you downloaded. See [AltStore PAL v. AltStore Classic](https://faq.altstore.io/altstore-pal-v.-altstore-classic) and Apple's [EU app distribution page](https://developer.apple.com/support/dma-and-apps-in-the-eu/).

## Paid option: certificate + on-device signer

1. Find your [UDID](find-iphone-udid.md) in Safari, no computer needed.
2. Obtain a P12, its password and a mobileprovision that include that UDID.
3. Install an on-device signer. This is the step people get stuck on: the signer itself is an IPA that must be installed with a valid signature. Use the method its developer documents or an install link your certificate provider offers. Avoid unknown mirrors, because the signer will see your P12 and password.
4. Import the certificate ([Feather guide](import-certificate-feather.md)), sign the IPA and install it.
5. On iOS 16 and later, enable Developer Mode if asked. No "trust" step is needed for a certificate registered to your UDID.

**When this fits:** you have no regular computer access, need apps to keep working beyond 7 days, or need more than 3 apps. Compare options in [How to choose an iOS signing certificate](choose-ios-signing-certificate.md).

## Limits and risks

- "No computer" signing services that give you an enterprise certificate shared by many people are revoked often, and require trusting the developer in VPN & Device Management. Prefer a certificate tied to your own UDID.
- Any certificate can be revoked by Apple at any time.
- Web pages that promise "install any IPA with one tap, no certificate" are either using a shared certificate or are not what they claim.

## Common mistakes

- Expecting SideStore to refresh over cellular data (it needs Wi-Fi and LocalDevVPN).
- Installing a signer from a random mirror and then importing your P12 into it.
- Trusting an enterprise developer profile you do not recognize.

## Sources

- SideStore: [Prerequisites](https://docs.sidestore.io/docs/installation/prerequisites), [Install](https://docs.sidestore.io/docs/installation/install)
- AltStore: [AltStore PAL v. AltStore Classic](https://faq.altstore.io/altstore-pal-v.-altstore-classic)
- Apple Developer: [Apps in the EU](https://developer.apple.com/support/dma-and-apps-in-the-eu/)
- Apple: [Install custom enterprise apps on iPhone](https://support.apple.com/en-us/118254)
- Feather: [GitHub repository](https://github.com/claration/feather)

## Related

- [AltStore vs SideStore vs Sideloadly](altstore-vs-sidestore-vs-sideloadly.md)
- [How to import P12 certificates](import-p12-certificate.md)
- IPAFuse help: [Sign an IPA on iPhone without a computer](https://ipafuse.com/en/help/sign-ipa-without-computer)

_Last updated: 2026-12-14_
