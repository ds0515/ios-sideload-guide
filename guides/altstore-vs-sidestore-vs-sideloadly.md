# AltStore vs SideStore vs Sideloadly

[中文](zh/altstore-vs-sidestore-vs-sideloadly.md) · [Español](es/altstore-vs-sidestore-vs-sideloadly.md)

**Short answer:** All three are free and sign apps with your own Apple Account, so with a free account every app expires after 7 days and you can run 3 at a time. **Sideloadly** installs from a Mac or PC. **AltStore Classic** lives on the iPhone but refreshes through AltServer on your computer. **SideStore** needs a computer only for setup, then refreshes on the iPhone over Wi-Fi with LocalDevVPN. AltStore PAL is a different product: an official marketplace for notarized apps in the EU, Japan and Brazil.

> Testing status: compiled from each project's official site and documentation as of 2026-12-14. Not re-tested on a device for this revision. Features change between releases.

## The problem

You want the free way to sideload and cannot tell which tool fits how you use your phone.

## Side by side

| | Sideloadly | AltStore Classic | SideStore |
|---|---|---|---|
| Where it signs | On the computer | On the iPhone, with AltServer on a computer | On the iPhone |
| Computer needed | To install and refresh | For setup and refreshes | First install only |
| Refresh | Every 7 days (free account); auto-refresh daemon on the computer | Every 7 days, via AltServer on the same network | Every 7 days, on the device with LocalDevVPN and Wi-Fi |
| Computer OS | macOS, Windows | macOS, Windows | macOS, Windows, Linux, Chromebook (setup) |
| Minimum iOS | iOS 7 and later (per its site) | See AltStore docs | iOS 15.0 |
| Source code | Closed | Open source | Open source |
| Also works with a paid developer account | Yes | Yes | Yes |

The 7-day and 3-app limits come from Apple's free account, not from the tools ([Apple](https://developer.apple.com/support/compare-memberships/)).

## How to choose

1. **You are usually near your own computer:** Sideloadly is the simplest; it can auto-refresh while the computer is on.
2. **You want an app store-like experience on the phone and your computer stays on at home:** AltStore Classic.
3. **You can use a computer only once:** SideStore. Keep LocalDevVPN installed and stay on Wi-Fi when refreshing.
4. **You are in the EU, Japan or Brazil and the app is published there:** AltStore PAL, no 7-day limit, but only for notarized apps from its sources.

## Steps (overview)

- Sideloadly: install on the computer, connect the iPhone, drag in the IPA, enter your Apple Account, install. [sideloadly.io](https://sideloadly.io/)
- AltStore Classic: install AltServer, use it to install AltStore on the phone, then open IPAs in AltStore. [Install on Windows](https://faq.altstore.io/altstore-classic/how-to-install-altstore-windows), [Install on macOS](https://faq.altstore.io/altstore-classic/how-to-install-altstore-macos)
- SideStore: install LocalDevVPN, follow the install guide on a computer once, then use SideStore on the phone. [SideStore docs](https://docs.sidestore.io/docs/installation/prerequisites)

On iOS 16 and later, apps signed this way may require Developer Mode.

## When a paid option fits

None of these tools can remove the 7-day expiry on a free account. If the weekly refresh does not fit your life, or you need more than 3 apps, use a paid Apple Developer Program account in the same tools (profiles last up to a year) or a certificate with an on-device signer. See [How to install an IPA without weekly refresh](install-ipa-without-weekly-refresh.md).

## Limits and risks

- You give the tool your Apple Account credentials so it can talk to Apple. Many people use a secondary Apple Account.
- A missed refresh makes apps stop opening until you sign them again; app data usually stays if you refresh rather than delete.
- Free accounts cannot use many capabilities (for example some extensions and push notifications).

## Common mistakes

- Running two of these tools with the same Apple Account and hitting the 10 App ID limit.
- Expecting SideStore to refresh on cellular data.
- Confusing AltStore PAL (marketplace) with AltStore Classic (sideloading IPAs).

## Sources

- Apple: [Choosing a membership](https://developer.apple.com/support/compare-memberships/)
- AltStore: [AltStore PAL v. AltStore Classic](https://faq.altstore.io/altstore-pal-v.-altstore-classic), [GitHub](https://github.com/altstoreio/AltStore)
- SideStore: [Prerequisites](https://docs.sidestore.io/docs/installation/prerequisites), [GitHub](https://github.com/SideStore/SideStore)
- Sideloadly: [Official site and FAQ](https://sideloadly.io/)

## Related

- [How to install IPA files on iPhone](install-ipa-on-iphone.md)
- [How to install an IPA without a computer](install-ipa-without-computer.md)
- IPAFuse help: [ESign vs Feather vs Sideloadly vs AltStore](https://ipafuse.com/en/help/esign-vs-feather-vs-sideloadly-vs-altstore)

_Last updated: 2026-12-14_
