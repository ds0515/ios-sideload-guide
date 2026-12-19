# How to Import P12 Certificates

[中文](zh/import-p12-certificate.md) · [Español](es/import-p12-certificate.md)

**Short answer:** A P12 is imported into a **signing app** (Feather, ESign and similar) together with its matching `.mobileprovision` and the P12 password. It is not installed through iPhone Settings like a configuration profile. Unzip the delivery in the Files app, choose the `.p12` and the `.mobileprovision` from the same delivery in the signer's certificate screen, enter the password and save. Then confirm that the profile lists your device.

> Testing status: compiled from Feather's source code and public documentation; ESign wording varies by build. Not re-tested on a device for this revision.

## The problem

You received `certificate.p12`, `profile.mobileprovision` and a password (often in a ZIP), and you do not know where they go, or the import fails with a password or mismatch error.

## Before you start

- Both files must come from the **same delivery**. A P12 only works with a profile that allows that certificate.
- The password belongs to that specific P12. It is not your Apple Account password.
- Install the signing app first. Buying or receiving a certificate does not install a signer.
- If the files arrive as a ZIP, tap it in the Files app to unzip.

## Steps (any on-device signer)

1. Open the signer's certificate screen (in Feather: **Settings > Certificates**, then **+**).
2. Choose the `.p12` file.
3. Choose the `.mobileprovision` file.
4. Enter the P12 password and save.
5. Open the saved certificate's details. Check the expiry date and, where shown, that your device is in the provisioned device list.

Feather has its own step-by-step page: [How to import certificates into Feather](import-certificate-feather.md).

### Do not install the P12 in Settings

Opening a P12 from Files may offer to install it as a profile in Settings. That puts an identity in the system keychain but does not give a signing app access to it. For sideloading, import it inside the signer.

## Free alternative

If you do not have a P12 at all, you do not need one for the free route: AltStore Classic, SideStore and Sideloadly create a 7-day development certificate from your own Apple Account automatically. See [AltStore vs SideStore vs Sideloadly](altstore-vs-sidestore-vs-sideloadly.md).

## When a paid option fits

A P12 + mobileprovision comes from either your own Apple Developer Program membership (you export the P12 from Keychain Access on a Mac and download the profile from your developer account) or a provider that registers your UDID for you. See [How to choose an iOS signing certificate](choose-ios-signing-certificate.md).

## Limits and risks

- Anyone with the P12 and the password can sign apps with it. Keep them in separate places, such as the file in Files and the password in a password manager.
- A successful import only proves the files open. It does not prove the certificate has not been revoked.
- Dates inside the files do not change after revocation.

## Common mistakes

| Error or symptom | Cause | Fix |
|------------------|-------|-----|
| Wrong password | Password for another P12, a typo, or a damaged download | Copy the password from the same delivery; download the package again |
| Certificate and profile do not match | Files from different deliveries | Use the pair delivered together |
| Save button disabled | Only one of the two files selected | Select both files |
| Imported but apps fail with "Unable to Install" | Profile does not include this device's UDID | Check the UDID on the order or profile |
| Imported but every app says "Unable to Verify" | Certificate revoked | See [certificate revoked](certificate-revoked.md) |

## Sources

- Apple: [TN3125: Inside code signing: provisioning profiles](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)
- Apple: [Certificates overview](https://developer.apple.com/help/account/certificates/certificates-overview)
- Feather: [certificate import screen (source)](https://github.com/claration/feather/blob/31ab6de455f2a6108f6830e343dee826310c03be/Feather/Views/Settings/Certificates/CertificatesAddView.swift)

## Related

- [What are P12 and mobileprovision files?](p12-and-mobileprovision.md)
- IPAFuse help: [P12 password incorrect](https://ipafuse.com/en/help/p12-password-incorrect), [Import a certificate into ESign](https://ipafuse.com/en/help/import-certificate-esign)

_Last updated: 2026-12-14_
