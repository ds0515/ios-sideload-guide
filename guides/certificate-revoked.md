# My iOS signing certificate was revoked. What now?

[中文](zh/certificate-revoked.md) · [Español](es/certificate-revoked.md)

**Short answer:** A revoked certificate cannot be restored. Apple has stopped trusting it, so every app signed with it fails. Keep your original IPA files, confirm the revocation with your provider, get a new certificate (many providers replace it free within a warranty period) and re-sign your apps with the new pair.

## Revoked, expired or not covering your device?

| Case | When apps stop | What is affected | Typical fix |
|------|----------------|------------------|-------------|
| Revoked | Early, whenever Apple decides | Every app signed with that certificate | New certificate; check the provider's warranty |
| Expired | On the planned end date | Every app signed with that certificate | Renew |
| UDID not in profile | From the first install | Only the unregistered device | Register the correct UDID |

## What to do, in order

1. Keep the original IPA files.
2. Confirm the certificate status with your provider.
3. Get the replacement and import the **new** P12 and profile together; remove the old one from your signing app.
4. Re-sign from the original IPA and install over the existing app to keep its data where possible.

## A note on promises

No service can prevent Apple from revoking a certificate. Compare warranty terms, such as the length and whether the end date restarts after a replacement, rather than claims that a certificate cannot be revoked.

## Free route note

Apps signed with a free Apple Account are not "revoked" after 7 days; their profile simply expires. Refresh or re-sign them in AltStore, SideStore or Sideloadly. See [AltStore vs SideStore vs Sideloadly](altstore-vs-sidestore-vs-sideloadly.md).

## Sources

- Apple: [Certificates overview](https://developer.apple.com/help/account/certificates/certificates-overview)
- Apple: [TN3125: Inside code signing: provisioning profiles](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)

## Related

- [How to fix "Unable to Verify App"](unable-to-verify-app.md)
- [How to update a sideloaded app](update-sideloaded-app.md)
- [How to choose an iOS signing certificate](choose-ios-signing-certificate.md)
- IPAFuse help (illustrated, English / 中文): [ios-certificate-revoked](https://ipafuse.com/en/help/ios-certificate-revoked)

_Last updated: 2026-12-14_
