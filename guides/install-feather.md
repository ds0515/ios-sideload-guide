# How to Install Feather on iPhone with Your Own Certificate

[中文](zh/install-feather.md) · [Español](es/install-feather.md)

**Short answer:** Feather is itself an IPA, so it has to be signed before it can sign anything else. Download `Feather.ipa` from its [releases page](https://github.com/claration/feather/releases), then sign it once with your `.p12` and `.mobileprovision` using any signer you already trust: another on-device signer, `zsign` on a computer, or a web signer. Install the signed copy, turn on Developer Mode if iOS asks, open Feather and import the same certificate in **Settings > Certificates**.

> Testing status: steps are compiled from Feather's README and wiki and zsign's README (pinned links below). Not re-tested on a device for this revision; menu names can differ between releases.

## The problem

You have a certificate (P12 + mobileprovision + password) that includes your device's UDID, and you want Feather so you can sign apps on the iPhone. But Feather is not in the App Store, and an unsigned `Feather.ipa` will not install.

## Before you start

- `certificate.p12`, its password and the matching `profile.mobileprovision`, from the same delivery.
- The profile lists your device's UDID. Check it with [What's inside a provisioning profile?](whats-inside-a-provisioning-profile.md) if unsure.
- The latest `Feather.ipa` from <https://github.com/claration/feather/releases>. Download it only from there; a modified copy can do anything with the certificate you later import.

## Pick one way to sign Feather

| Way | Needs | Keeps your P12 private? |
|-----|-------|-------------------------|
| A. Another on-device signer (ESign, KSign, etc.) | That signer already installed | Yes, stays on the phone |
| B. `zsign` on a computer | Mac, Linux or Windows; a USB cable or Apple Configurator to install | Yes, stays on your computer |
| C. A web signer | A browser on the iPhone | **No**, you upload the P12 and its password |
| D. AltStore or SideStore first | Free Apple Account; 7-day refresh | Yes, but Feather is then signed with your Apple Account, not your certificate |

### A. With another on-device signer

1. Save `Feather.ipa` to Files.
2. In the signer you already have, import the IPA, sign it with your certificate and install it, the same way you would sign any other app.
3. Go to [After installing](#after-installing).

### B. With zsign on a computer

[zsign](https://github.com/zhlynn/zsign) is an open-source command-line signer.

```sh
zsign -k certificate.p12 -p 'YOUR_P12_PASSWORD' -m profile.mobileprovision -o Feather-signed.ipa Feather.ipa
```

- `-k` the P12, `-p` its password, `-m` the provisioning profile, `-o` the output file.
- Install `Feather-signed.ipa` over USB, for example with Apple Configurator on a Mac or with `ideviceinstaller` from libimobiledevice. zsign's `-i` option signs and installs in one step through `ideviceinstaller`.
- Quote the password so the shell does not change characters such as `$` or `!`.

### C. With a web signer

Feather's own wiki shows a web signer that takes the `.p12`, `.mobileprovision`, password and IPA, signs on its server and installs. It works, but whoever runs that server receives your private key and password and could sign anything with your certificate. Prefer A or B. If you use a web signer anyway, use one run by the company that issued your certificate (some providers include one on the order page), not an unknown site.

### D. With AltStore or SideStore first

Feather publishes an AltStore source (linked from its README). Adding it in AltStore Classic or SideStore installs Feather signed with your free Apple Account, so Feather itself still needs the 7-day refresh. Inside it you can still import your certificate and sign other apps with it. See [AltStore vs SideStore vs Sideloadly](altstore-vs-sidestore-vs-sideloadly.md).

## After installing

1. On iOS 16 and later, if iOS says Developer Mode is required, open **Settings > Privacy & Security > Developer Mode**, turn it on and restart. There is no developer to trust in VPN & Device Management for a certificate registered to your UDID.
2. Open Feather, go to **Settings > Certificates**, tap **+** and import the same `.p12`, `.mobileprovision` and password. Full steps: [How to import certificates into Feather](import-certificate-feather.md).
3. Sign and install your first app from **Library**.

## When it does not work

- **"Unable to Install" or "integrity could not be verified"**: the profile does not include this device's UDID, the P12 and profile are from different deliveries, or the certificate was revoked. See [iOS signing and install errors: quick lookup](signing-errors-quick-lookup.md).
- **Feather installs but closes immediately**: usually Developer Mode is off, or the certificate has been revoked. See [My certificate was revoked. What now?](certificate-revoked.md)
- **Apps signed inside Feather stay on "Ready"**: this is Feather's installation server, not your certificate. Feather's wiki covers it under [Troubleshooting](https://github.com/claration/feather/wiki/Troubleshooting).

## Limits and risks

- Feather is only as trustworthy as the IPA you installed. Use the official releases.
- When the certificate expires or is revoked, Feather stops opening too. Re-sign `Feather.ipa` with the new certificate the same way.
- Do not share your P12, its password or your full UDID publicly.

## Sources

- Feather: [README and download links](https://github.com/claration/feather), [releases](https://github.com/claration/feather/releases)
- Feather wiki (pinned): [Using an Apple Developer Account](https://github.com/claration/feather/wiki/Using-an-Apple-Developer-Account/2ecb8e822fd47e5dc942f82df381c0dcd7517077), [Troubleshooting](https://github.com/claration/feather/wiki/Troubleshooting/2ecb8e822fd47e5dc942f82df381c0dcd7517077)
- zsign (pinned): [README, usage](https://github.com/zhlynn/zsign/blob/9299685bab7ef99827e06e5dfda93af747386590/README.md#usage)
- Apple: [Enabling Developer Mode on a device](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device)

## Related

- [How to import certificates into Feather](import-certificate-feather.md)
- [What are P12 and mobileprovision files?](p12-and-mobileprovision.md)
- IPAFuse help: [Feather certificate: what it is and how to get one](https://ipafuse.com/en/help/feather-certificate)

_Last updated: 2026-12-19_
