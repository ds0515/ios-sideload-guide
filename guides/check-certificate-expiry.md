# How to Check When an iOS Signing Certificate Expires

[中文](zh/check-certificate-expiry.md) · [Español](es/check-certificate-expiry.md)

**Short answer:** Two dates decide when a signed app stops opening: the validity period of the certificate inside the P12, and the `ExpirationDate` inside the mobileprovision profile. Apps stop at the **earlier** of the two, and Apple can also revoke a certificate before either date arrives. You can read both dates in your signing app, on your provider's order page, or directly from the files — on a Mac with Keychain Access or the `security` command.

> This guide is maintained by IPAFuse, a commercial service that sells one-device iOS signing certificates. You do not need to buy anything to use it; every check described here also works on the free signing routes.

> Testing status: the viewing steps follow Apple's TN3125 technote and the IPAFuse help article linked below. The Mac commands were not re-run for this revision, and the on-device steps were not re-tested on a device.

## Two dates, not one

A signing setup is a pair of files, and each carries its own end date:

| File | Where the date lives | What it limits |
|------|----------------------|----------------|
| certificate.p12 | The X.509 validity period (Not Before / Not After) of the signing certificate inside it | Whether the certificate can still sign |
| profile.mobileprovision | The `ExpirationDate` field in its property list | Whether iOS still accepts apps signed with it |

Both must still be valid when iOS launches the app, so the earlier of the two dates is the one to watch. A profile never outlasts the certificate it was made for, and in practice the profile often expires first, so the profile date is often the one that decides when apps stop. This is also how the [IPAFuse help article on certificate validity](https://ipafuse.com/en/help/how-long-ios-certificate-lasts) puts it.

One caveat: the dates printed inside the files never change. A certificate that Apple has revoked still shows a future expiry date, so a future date does not prove the certificate still works. Apps that stop long before the end date are usually a revocation, not an expiry — see [My certificate was revoked](certificate-revoked.md).

## Check on the iPhone

You do not need a computer to get a useful answer:

1. **Open your order page** ([order lookup](https://ipafuse.com/en/order-lookup)). It shows whether the certificate is active or revoked and the date the coverage runs until.
2. **Look in the signing app.** In ESign or Feather, open the imported certificate: most signing apps show the expiry date next to it, and the profile's own expiry separately.
3. **Note the earlier of the two dates** in your calendar, with a reminder about a week before.

If apps stop before the date your signing app shows, treat it as a possible revocation and check the order status first.

**Free route:** profiles issued with a free Apple Account expire 7 days after they are issued, with a limit of 3 apps per device ([Apple](https://developer.apple.com/support/compare-memberships/)). If you sign with AltStore, SideStore or Sideloadly, the exact date matters less because re-signing every week is already part of the routine.

## Check on a Mac

**From the profile file** (works for `.mobileprovision` and Apple's macOS `.provisionprofile`). The command below is the one Apple's [TN3125 technote](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles) uses to strip the CMS wrapper and write out the property list:

```console
% security cms -D -i profile.mobileprovision -o profile.plist
```

Open `profile.plist` in any text editor and search for `ExpirationDate` (and `CreationDate`).

**From the certificate.** Double-click a `.cer` file and Keychain Access shows its Not Before and Expires dates in the certificate summary. For a P12 (certificate plus private key), the OpenSSL manual's `pkcs12` and `x509` commands print the dates:

```console
% openssl pkcs12 -in certificate.p12 -nokeys -out cert.pem
% openssl x509 -in cert.pem -noout -dates
```

You are prompted for the P12 password; OpenSSL uses it only to open the file locally. Never paste a P12 or its password into a website you do not trust.

## A free checker, no upload

If you would rather not run commands, IPAFuse hosts a free [Certificate Expiry Checker](https://ipafuse.com/en/tools/certificate-expiry-checker) that reads `.cer`, `.pem`, `.der`, `.mobileprovision` and `.p12` files in the browser. The file never leaves your device, and a P12 password is used in memory only — it is never saved or sent. The page shows the subject, issuer, validity dates, days remaining and the SHA-256 fingerprint. It is a static viewer: it reads the dates but does not check revocation or Apple's certificate chain online, so it can tell you when the files end, not whether they have been revoked.

## Sources

- Apple: [TN3125: Inside code signing: provisioning profiles](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)
- Apple: [Certificates overview](https://developer.apple.com/help/account/certificates/certificates-overview)
- Apple: [Choosing a membership (free-account limits)](https://developer.apple.com/support/compare-memberships/)
- Apple: [Keychain Access User Guide](https://support.apple.com/guide/keychain-access/mac)
- OpenSSL: [pkcs12](https://docs.openssl.org/3.0/man1/openssl-pkcs12/) and [x509](https://docs.openssl.org/3.0/man1/openssl-x509/) command manuals

## Related

- [What are P12 and mobileprovision files?](p12-and-mobileprovision.md)
- [My certificate was revoked. What now?](certificate-revoked.md)
- [How do I choose an iOS signing certificate?](choose-ios-signing-certificate.md)
- [What's inside a provisioning profile?](whats-inside-a-provisioning-profile.md)
- IPAFuse help (illustrated, English / 中文): [How long does an iOS signing certificate last?](https://ipafuse.com/en/help/how-long-ios-certificate-lasts)

_Last updated: 2026-12-16_
