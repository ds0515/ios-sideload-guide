# How to Import Certificates into Feather

[中文](zh/import-certificate-feather.md) · [Español](es/import-certificate-feather.md)

**Short answer:** In Feather, open **Settings > Certificates**, tap **+**, choose **Import Certificate File** for the `.p12` and **Import Provisioning File** for the `.mobileprovision`, enter the P12 password and tap **Save**. Then import an IPA under **Library**, choose **Sign**, check the selected certificate, tap **Start Signing** and install the copy that appears under **Signed**.

> Testing status: button names are taken from Feather's open-source code (pinned commit linked below) and its public interface. Not re-tested on a device for this revision; menu placement can differ between releases.

## The problem

You have Feather installed and a certificate (P12 + mobileprovision + password), and you want to sign and install IPAs on the iPhone without a computer.

## About Feather

Feather is a free, open-source (GPL-3.0) on-device app manager and installer that signs apps with certificates from the Apple Developer Program. It does not include a certificate, and it is itself an IPA that must be installed with a valid signature first. Get it from its [GitHub repository](https://github.com/claration/feather); if it is not installed yet, see [How to install Feather with your own certificate](install-feather.md).

## Before you start

- Feather already installed and opening.
- `certificate.p12`, its password and the matching `profile.mobileprovision`, from the same delivery, unzipped in Files.
- A decrypted IPA you own or are authorized to test. Keep the original copy.

## Steps

### 1. Add the certificate

1. Open **Settings**, then **Certificates**. Tap **+** (an empty list may show **Import** instead).
2. On **New Certificate**, tap **Import Certificate File** and pick the `.p12`.
3. Tap **Import Provisioning File** and pick the `.mobileprovision`.
4. Enter the P12 password in **Password**. Leave it empty only if the P12 truly has no password.
5. Optionally add a nickname, then tap **Save**. Save stays disabled until both files are chosen.

### 2. Check it

Open the certificate's **Get Info**. Where available, look at **Expires**, **Revoked** and **Provisioned Devices**, and make sure your device is listed. A future expiry date does not prove the certificate has not been revoked.

### 3. Sign and install an IPA

1. Open **Library**, tap **+**, choose **Import from Files** and pick the IPA.
2. Under **Imported**, choose **Sign** from the app's actions.
3. In **Signing**, confirm the right certificate is selected if you saved more than one.
4. Tap **Start Signing** and wait for the result.
5. Find the output under **Signed** and install it. Signing and installing are separate steps.
6. On iOS 16 and later, iOS may ask you to enable Developer Mode. There is no developer to trust for a certificate registered to your UDID.

## If the import fails

- **Password error**: copy the password from the text file that came with the certificate instead of typing it, and check for a trailing space or a lookalike character. The password belongs to this P12 only; a password from another delivery will not work.
- **Save stays disabled**: one of the two files was not picked, or the file is still inside the ZIP. Unzip it in Files first.
- **Import succeeds but signed apps will not install**: the P12 and profile are from different deliveries, or the profile does not include this device's UDID. Check **Provisioned Devices** in **Get Info**.

## Free alternative

Feather needs a certificate from the Apple Developer Program. If you have none and want to pay nothing, use a free Apple Account tool instead (SideStore, AltStore Classic or Sideloadly), accepting the 7-day refresh. See [AltStore vs SideStore vs Sideloadly](altstore-vs-sidestore-vs-sideloadly.md).

## When a paid option fits

Feather is the right tool once you have a P12 and profile that include your UDID, whether from your own developer membership or a provider. See [How to choose an iOS signing certificate](choose-ios-signing-certificate.md).

## Limits and risks

- Feather stores your P12 on the device. Lock your phone and do not share backups containing it.
- Changing the bundle identifier or removing extensions during signing creates a different app or may break features; keep defaults unless you know why.
- Feather cannot prevent Apple from revoking a certificate.

## Common mistakes

- Importing the P12 and profile from two different deliveries.
- Tapping the app under **Imported** and expecting it to install (only the **Signed** copy installs).
- Re-signing an already-modified copy after a failure instead of the original IPA.

## Sources

- Feather: [GitHub repository](https://github.com/claration/feather)
- Feather source (pinned): [CertificatesAddView.swift](https://github.com/claration/feather/blob/31ab6de455f2a6108f6830e343dee826310c03be/Feather/Views/Settings/Certificates/CertificatesAddView.swift), [CertificatesInfoView.swift](https://github.com/claration/feather/blob/31ab6de455f2a6108f6830e343dee826310c03be/Feather/Views/Settings/Certificates/Info/CertificatesInfoView.swift)
- Apple: [Enabling Developer Mode on a device](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device)

## Related

- [How to import P12 certificates](import-p12-certificate.md)
- [How to update a sideloaded app](update-sideloaded-app.md)
- IPAFuse help: [Import a certificate into Feather](https://ipafuse.com/en/help/import-certificate-feather)

_Last updated: 2026-12-19_
