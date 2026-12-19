# How to Choose an iOS Signing Certificate

[中文](zh/choose-ios-signing-certificate.md) · [Español](es/choose-ios-signing-certificate.md)

**Short answer:** Start with the free option: your own Apple Account through AltStore Classic, SideStore or Sideloadly, if you can live with re-signing every 7 days and 3 apps. If not, the most robust paid option is your own Apple Developer Program membership. A one-device certificate from a provider suits people who do not want to run a developer account. Avoid shared enterprise certificates for personal sideloading: they are revoked often and are meant for an organization's internal apps.

> Testing status: comparison based on Apple's published terms and providers' public pages as of 2026-12-14; no certificate was tested for this guide.

## The problem

You keep seeing "personal", "developer", "enterprise", "stable" and "warranty" certificates and cannot tell which one you need, or whether you need one at all.

## The options

| Option | Who owns the account | How long installs last | Devices | Trust step | Cost |
|--------|---------------------|------------------------|---------|------------|------|
| Free Apple Account | You | 7 days | Up to 3, 3 apps each | None (Developer Mode on iOS 16+) | Free |
| Apple Developer Program | You | Profiles up to 1 year | Up to 100 per device type per membership year | None (Developer Mode on iOS 16+) | Apple's annual fee |
| One-device certificate from a provider | The provider | Until expiry or revocation | The one UDID you register | None (Developer Mode on iOS 16+) | Provider's price |
| Enterprise certificate (shared) | A company | Until revoked, often early | Unlimited | Trust in VPN & Device Management | Varies |

Apple's Enterprise Program is for organizations distributing proprietary apps to their own employees; it does not permit public distribution ([Apple](https://developer.apple.com/programs/enterprise/)).

## How to decide

1. Can you reach a computer or Wi-Fi refresh weekly, and need 3 apps or fewer? Use the **free** route ([comparison](altstore-vs-sidestore-vs-sideloadly.md)).
2. Comfortable creating and managing a developer account, or need several devices? **Apple Developer Program**.
3. One device, no computer, no developer account? A **one-device certificate** from a provider.
4. Being offered a cheap certificate that requires trusting an enterprise developer? That is a shared enterprise certificate. Expect revocations.

## What to check before paying a provider

- The certificate is registered to **your** UDID, and the delivery is a P12, its password and a matching mobileprovision.
- What happens when Apple revokes it: is a replacement free, for how long, and does the end date restart?
- Refund terms, and what happens to the certificate after a refund.
- That nobody promises it "can never be revoked". No one can.

## Paid option example (disclosure)

These guides are maintained by the IPAFuse support team. IPAFuse is a commercial service that sells one-device certificates: each order registers one UDID and delivers a P12, its password and a matching mobileprovision. Plans differ by the length of the revoke warranty (90, 180 or 350 days at the time of writing); a replacement during coverage keeps the original end date. After a refund the certificate is disabled. Prices and payment methods change, so check the [pricing page](https://ipafuse.com/en/pricing) rather than this guide. You do not need to buy anything to use these guides.

## Limits and risks

- Every certificate type can be revoked by Apple.
- A provider's certificate lives in an account you do not control.
- A certificate cannot be moved to another device; each device needs its own registration.
- Anyone with your P12 and password can sign with it.

## Common mistakes

- Paying for a certificate when the free 7-day route would have been enough.
- Registering the wrong UDID (copy it, do not retype it).
- Choosing on "stability" claims instead of written warranty terms.
- Trusting an enterprise developer to install apps for personal use.

## Sources

- Apple: [Choosing a membership](https://developer.apple.com/support/compare-memberships/)
- Apple: [Apple Developer Enterprise Program](https://developer.apple.com/programs/enterprise/)
- Apple: [Devices overview](https://developer.apple.com/help/account/devices/devices-overview/)
- Apple: [Purchase and activation](https://developer.apple.com/support/purchase-activation/)
- Apple: [Install custom enterprise apps on iPhone](https://support.apple.com/en-us/118254)

## Related

- [How to install an IPA without weekly refresh](install-ipa-without-weekly-refresh.md)
- [My certificate was revoked. What now?](certificate-revoked.md)
- IPAFuse help: [Is it safe to buy an iOS certificate?](https://ipafuse.com/en/help/is-it-safe-to-buy-ios-certificate), [Revoke warranty explained](https://ipafuse.com/en/help/revoke-warranty-explained), [Enterprise vs developer certificate](https://ipafuse.com/en/help/enterprise-vs-developer-certificate)

_Last updated: 2026-12-14_
