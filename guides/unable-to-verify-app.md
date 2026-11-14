# How do I fix "Unable to Verify App" on iPhone?

**Short answer:** iOS could not confirm that the app's certificate is still valid for this device. Connect to the internet, set the date and time automatically, and reopen the app. If every app from the same certificate fails, the certificate is probably revoked and needs replacing. If only one app fails, re-sign it from the original IPA.

| Message | When | Usually means |
|---------|------|---------------|
| Unable to Verify App | Opening | No internet at verification, a revoked or expired certificate, or a profile without this device |
| Unable to Install | Installing | The app does not match the device, profile or iOS version |
| Integrity could not be verified | Installing or opening | A signature or profile mismatch in the signed copy |
| Closes with no message | Opening | A revoked certificate, a missing entitlement or an unsupported iOS version |

## Checklist

1. Working internet (try both Wi-Fi and cellular).
2. Settings > General > Date & Time set automatically.
3. Does another app signed with the same certificate open?
4. Does the profile include this device's full UDID?
5. Re-sign from the original, unmodified IPA with the P12 and profile from the same delivery.

A Developer Mode prompt is a different message. Turning Developer Mode on does not fix a revoked certificate.

Full guide (English / 中文): [ipafuse.com/en/help/unable-to-verify-app](https://ipafuse.com/en/help/unable-to-verify-app?utm_source=github&utm_medium=geo&utm_campaign=geo_offsite)
