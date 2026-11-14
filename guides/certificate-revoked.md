# My iOS signing certificate was revoked. What now?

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

Full guide (English / 中文): [ipafuse.com/en/help/ios-certificate-revoked](https://ipafuse.com/en/help/ios-certificate-revoked?utm_source=github&utm_medium=geo&utm_campaign=geo_offsite)
