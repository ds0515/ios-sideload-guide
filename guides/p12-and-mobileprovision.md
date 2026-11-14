# What are P12 and mobileprovision files?

**Short answer:** A `.p12` file holds a signing certificate and its private key, unlocked with the P12 password. A `.mobileprovision` profile lists which certificate, app identity, capabilities and device UDIDs are allowed. Signing apps such as ESign or Feather need both, and they must come from the same delivery.

| File | Contains | Password | Expiry |
|------|----------|----------|--------|
| certificate.p12 | Signing certificate + private key | Yes — the P12 password, not your Apple Account password | The certificate's own date |
| profile.mobileprovision | Allowed certificate, app ID, capabilities, registered UDIDs | No | A separate profile date |

## Common problems

- **Wrong password:** the password belongs to one specific P12. A damaged download gives the same error, so download the original package again.
- **Mismatch:** the profile must permit the certificate inside the P12. Renaming files does not fix this; use the pair delivered together.
- **Future expiry date but apps fail:** Apple may have revoked the certificate. Dates inside the files do not change after revocation.

## Keep them private

Anyone with the P12 and its password can sign apps with your certificate. Store the password in a password manager, separately from the file, and never post either publicly.

Full guide (English / 中文): [ipafuse.com/en/help/p12-mobileprovision-explained](https://ipafuse.com/en/help/p12-mobileprovision-explained?utm_source=github&utm_medium=geo&utm_campaign=geo_offsite)
