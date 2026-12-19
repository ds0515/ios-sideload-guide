# How to Update a Sideloaded App

[中文](zh/update-sideloaded-app.md) · [Español](es/update-sideloaded-app.md)

**Short answer:** Sign the new IPA with the same method and install it over the existing app **without deleting it first**. iOS keeps the app's data when the new copy has the same bundle identifier. If the bundle identifier changes (some tools change it on purpose), iOS installs a second, separate app and the old data does not move. Back up anything important before you update.

> Testing status: compiled from Apple documentation and the tools' documentation. Data retention across certificate changes was **not** tested for this guide and can depend on the app.

## The problem

A new version of an app you sideloaded is out, and you want to update without losing your settings, logins or files.

## Before you start

- Get the new IPA from the same trusted source as before.
- Note which tool and which Apple Account or certificate you used last time.
- Back up the app's data if it offers an export, or back up the device.

## Steps

### Same tool, same account or certificate (safest)

1. **Sideloadly:** load the new IPA and install with the same Apple Account; keep any bundle ID setting the same as last time.
2. **AltStore Classic / SideStore:** use the app's update action if its source offers updates, or open the new IPA in the same store.
3. **Feather or another on-device signer:** import the new IPA, sign it with the same certificate, keep the bundle identifier unchanged and install the **Signed** copy over the existing app.
4. Open the app and check your data is still there.

### Switching tool, account or certificate

- From a **free Apple Account** to a certificate (or between accounts): free-account tools often rewrite the bundle identifier to fit your team. The certificate-signed copy may therefore be a different app. Export data first.
- Between two **certificates** with the same bundle identifier: the install usually replaces the old app, but data stored in the keychain may not be readable by a copy signed by a different team. Expect to log in again.

## Free route note

With a free Apple Account, each update counts against the same 3-app and 10-App-ID limits, and the new install gets a fresh 7-day profile. Refreshing an existing app is not an update; it only re-signs the same version.

## When a paid option fits

If frequent updates keep pushing you into App ID limits or weekly re-signs, a paid Apple Developer Program account or a certificate for your UDID removes those limits. See [How to install an IPA without weekly refresh](install-ipa-without-weekly-refresh.md).

## Limits and risks

- Deleting the app before installing the update deletes its data.
- An update that requires a newer iOS than you have will fail with "Unable to Install".
- If your certificate was revoked, updating with the same files will not help; get new files first ([certificate revoked](certificate-revoked.md)).

## Common mistakes

| Symptom | Cause |
|---------|-------|
| Two copies of the app on the home screen | Bundle identifier changed during signing |
| Update installs but settings are gone | Different bundle identifier, deleted before install, or keychain data from another team |
| "Unable to Install" | New version needs a newer iOS, or the profile does not include this device |
| App ID limit reached (free account) | Each distinct bundle identifier uses an App ID for 7 days |

## Sources

- Apple: [Choosing a membership (App ID and app limits)](https://developer.apple.com/support/compare-memberships/)
- Apple: [TN3125: Inside code signing: provisioning profiles](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)
- AltStore: [App IDs](https://faq.altstore.io/altstore-classic/app-ids)
- Feather: [GitHub repository](https://github.com/claration/feather)

## Related

- [How to sign an unsigned IPA](sign-unsigned-ipa.md)
- [How to import certificates into Feather](import-certificate-feather.md)
- IPAFuse help: [Sideloaded app crashes on launch](https://ipafuse.com/en/help/sideloaded-app-crashes-on-launch)

_Last updated: 2026-12-14_
