# What's Inside a Provisioning Profile (.mobileprovision)?

[中文](zh/whats-inside-a-provisioning-profile.md) · [Español](es/whats-inside-a-provisioning-profile.md)

**Short answer:** A `.mobileprovision` file is a signed property list wrapped in a CMS signature. It ties together five things: who may sign (certificates), what app (App ID), where it may run (device UDIDs), until when (`ExpirationDate`), and which capabilities are allowed (entitlements). iOS checks all five when an app is installed or launched, which is why a profile mismatch can fail at any of these points.

> This guide is maintained by IPAFuse, a commercial service that sells one-device iOS signing certificates. You do not need to buy anything to use it; every way of reading a profile described here is free.

> Testing status: the field descriptions follow Apple's TN3125 technote. The text-editor and Terminal steps were not re-tested for this revision; profiles produced by different tools can differ in small ways.

## The file format

[Apple's TN3125 technote](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles) describes the format: a provisioning profile is a **property list wrapped within a Cryptographic Message Syntax (CMS) signature**. Apple signs it, and the device checks that signature first; only then does it check that the app meets the criteria inside. Apps carry the profile embedded at `Payload/*.app/embedded.mobileprovision`, which is why signing tools ask for the profile and the IPA together.

## The fields, one by one

| Field | What it says | Why it matters for installs |
|-------|--------------|------------------------------|
| `Name` | The profile's display name | What your signing tool lists in its profile picker |
| `UUID` | The profile's unique identifier | Tools use it to tell profiles apart |
| `TeamName` / `TeamIdentifier` | The developer team that owns the profile | Must belong to whoever issued your certificate |
| `AppIDName` and `Entitlements["application-identifier"]` | The App ID: an ID prefix plus a bundle ID, sometimes a wildcard | The app's bundle ID must fall inside it, or signing fails with a bundle-ID mismatch |
| `ProvisionedDevices` | The UDIDs allowed to install | Your device's UDID must be in this list, or the first install fails |
| `ProvisionsAllDevices` | The enterprise flag: applies to all devices | Why enterprise-signed apps ask to be "trusted" in Settings |
| `DeveloperCertificates` | The certificates that may sign with this profile | Must match the certificate inside your P12 |
| `CreationDate` / `ExpirationDate` | The validity window | Apps stop after `ExpirationDate`; typically not more than a year |

Notes on the fields people ask about most:

- **App ID.** The `application-identifier` is a prefix and a bundle ID, for example `TEAMID.com.example.app`. A wildcard App ID such as `TEAMID.com.example.*` covers any bundle ID starting with that prefix; a fixed App ID covers exactly one app. A bundle ID outside this range fails at signing time, and a changed ID can also surface at install time as an integrity error.
- **ProvisionedDevices.** This is the "which device can install" field. Development-style profiles list exact UDIDs; App Store distribution profiles have no device list; enterprise (In-House) profiles instead carry `ProvisionsAllDevices`, meaning every device. If only one device fails to install while others work, compare that device's [UDID](find-iphone-udid.md) with this list first.
- **Entitlements.** The entitlements in the profile are an allowlist: every entitlement the app claims must be in the profile, but the reverse is not true — the profile may allow more than the app uses. `get-task-allow` marks a debuggable build; `aps-environment` enables push. An app that claims a capability outside the allowlist fails with an entitlements mismatch, and app extensions need their own coverage.
- **ExpirationDate.** It limits how long the profile stays valid, typically no more than a year, and it is a separate date from the certificate's own validity — see [how to check when a certificate expires](check-certificate-expiry.md).

## How to look inside for free

1. **Any text editor.** The property list inside the CMS wrapper is stored as XML, so opening a `.mobileprovision` in a plain-text editor (VS Code, Notepad, TextEdit in plain-text mode) shows a readable `<plist>` block among the binary parts. Search for `<key>ExpirationDate</key>`, `<key>ProvisionedDevices</key>` and the rest.
2. **macOS Terminal.** The `security` command Apple uses in TN3125 writes out the clean plist:
   ```console
   % security cms -D -i profile.mobileprovision -o profile.plist
   ```
3. **On the iPhone.** Signing tools such as ESign or Feather show the imported profile's App ID, allowed devices and expiry next to the certificate, which is usually enough to spot a mismatch.

A profile lists your team and your devices' UDIDs, so think before posting one publicly. The file alone cannot sign anything (the private key lives in the P12), but it does reveal your team ID, device UDIDs and capabilities.

## A free viewer, no upload

IPAFuse hosts a free [Provisioning Profile Viewer](https://ipafuse.com/en/tools/provisioning-profile-viewer) that reads a `.mobileprovision`, a macOS `.provisionprofile`, or the embedded profile inside an `.ipa` directly in the browser — nothing is uploaded. It shows the name, UUID, team, App ID, dates, entitlements, the certificates inside, and the registered-device **count** (the UDIDs themselves are never displayed). Like the checker above it is a static viewer: it reads the file, it does not verify Apple's signature online.

## Sources

- Apple: [TN3125: Inside code signing: provisioning profiles](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)
- Apple: [Entitlements documentation](https://developer.apple.com/documentation/bundleresources/entitlements)

## Related

- [What are P12 and mobileprovision files?](p12-and-mobileprovision.md)
- [How do I find my iPhone UDID?](find-iphone-udid.md)
- [How to check when an iOS signing certificate expires](check-certificate-expiry.md)
- [How do I fix "Unable to Verify App"?](unable-to-verify-app.md)
- IPAFuse help (illustrated, English / 中文): [P12 and mobileprovision files explained](https://ipafuse.com/en/help/p12-mobileprovision-explained)

_Last updated: 2026-12-16_
