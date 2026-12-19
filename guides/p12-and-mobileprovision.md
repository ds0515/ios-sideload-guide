# What are P12 and mobileprovision files?

[中文](zh/p12-and-mobileprovision.md) · [Español](es/p12-and-mobileprovision.md)

**Short answer:** A `.p12` file holds a signing certificate and its private key, unlocked with the P12 password. A `.mobileprovision` profile lists which certificate, app identity, capabilities and device UDIDs are allowed. Signing apps such as ESign or Feather need both, and they must come from the same delivery.

| File | Contains | Password | Expiry |
|------|----------|----------|--------|
| certificate.p12 | Signing certificate + private key | Yes — the P12 password, not your Apple Account password | The certificate's own date |
| profile.mobileprovision | Allowed certificate, app ID, capabilities, registered UDIDs | No | A separate profile date |

## Common problems

- **Wrong password:** the password belongs to one specific P12. A damaged download gives the same error, so download the original package again.
- **Mismatch:** the profile must permit the certificate inside the P12. Renaming files does not fix this; use the pair delivered together.
- **Future expiry date but apps fail:** Apple may have revoked the certificate. Dates inside the files do not change after revocation.

## Do you need them at all?

Not for the free route. AltStore Classic, SideStore and Sideloadly create a 7-day certificate and profile from your own Apple Account automatically. P12 and mobileprovision files matter when you sign with your own developer account's exported certificate or one from a provider. See [How to import P12 certificates](import-p12-certificate.md).

## Keep them private

Anyone with the P12 and its password can sign apps with your certificate. Store the password in a password manager, separately from the file, and never post either publicly.

## Sources

- Apple: [TN3125: Inside code signing: provisioning profiles](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)
- Apple: [Certificates overview](https://developer.apple.com/help/account/certificates/certificates-overview)

## Related

- [How to import P12 certificates](import-p12-certificate.md)
- [How to import certificates into Feather](import-certificate-feather.md)
- IPAFuse help (illustrated, English / 中文): [p12-mobileprovision-explained](https://ipafuse.com/en/help/p12-mobileprovision-explained)

_Last updated: 2026-12-14_
