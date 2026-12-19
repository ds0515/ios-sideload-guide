# How do I find my iPhone UDID?

[中文](zh/find-iphone-udid.md) · [Español](es/find-iphone-udid.md)

**Short answer:** iOS does not show the UDID in Settings. On the device itself, open a UDID capture page in Safari, download the configuration profile and install it from Settings; the page then shows the UDID. Without a profile, connect the device to a Mac and read it in Finder.

## UDID vs other identifiers

| Identifier | Looks like | Where to find it | Used by signing certificates? |
|------------|-----------|------------------|-------------------------------|
| UDID | 25 characters with one hyphen (current devices); 40 characters (older) | Capture profile, or Finder on a Mac | Yes |
| Serial number | 10–12 letters and digits | Settings > General > About | No |
| IMEI | 15 digits | Settings > General > About | No |
| EID | 32 digits (eSIM) | Settings > General > About | No |

## Option 1: Safari profile (no computer)

1. Open the capture page in **Safari** on the target device, not in an in-app browser.
2. Allow the profile download only if you recognize the site.
3. Open **Settings > Profile Downloaded** (or General > VPN & Device Management) and review it. It should only request the UDID; it never needs your Apple Account password.
4. Install it, return to Safari and copy the full value, including the hyphen.

iOS removes a downloaded profile that is not installed within about eight minutes. If "Profile Downloaded" is missing, start again.

## Option 2: Finder on a Mac

1. Connect the device and trust the computer only if it is yours.
2. Select the device in Finder, open **General** and click the line under the device name until the UDID appears.
3. Control-click and choose **Copy UDID**.

## Before you buy a device-bound certificate

Copy and paste rather than retyping, check the value on the device you will use, and keep it private. A certificate registered to one UDID cannot be moved to another phone.

## Sources

- Apple: [Locating device identifiers](https://developer.apple.com/documentation/xcode/locating-device-identifiers)
- Apple: [Find the serial number or IMEI on your iPhone](https://support.apple.com/en-us/108037)

## Related

- [How to install IPA files on iPhone](install-ipa-on-iphone.md)
- [How to choose an iOS signing certificate](choose-ios-signing-certificate.md)
- IPAFuse help (illustrated, English / 中文): [get-udid-iphone](https://ipafuse.com/en/help/get-udid-iphone)

_Last updated: 2026-12-14_
