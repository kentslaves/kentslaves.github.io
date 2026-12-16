---
title: "How I Discovered a Sensitive Data Leak in Firefox Focus Worth $X,XXX"
description: "A mobile application security finding reported to Mozilla."
date: "Mar 22 2024"
---

> This writeup discusses a publicly available, resolved Mozilla security report.

## Affected environment

- **Application:** Firefox Focus for Android
- **Tested version:** 115.2.0
- **Build:** 371912203
- **Platform:** Android
- **Observed component:** `GeckoViewAutoFill`

The version above is the version used during my testing and should not be interpreted as a complete list of affected releases. Refer to Mozilla's Bugzilla record for the vendor's release and tracking details.

## What I observed

While monitoring Android Logcat during autofill-related browser activity, I noticed log output associated with `GeckoViewAutoFill` that included sensitive information.

The concern was not simply that the application generated diagnostic messages. It was that sensitive values appeared in those messages, where they could be retained or exposed through diagnostic-log access and handling.

Mozilla's subsequent engineering investigation discussed differences between Firefox Focus and Firefox/Fenix logging configuration. In particular, the investigation examined GeckoView's runtime logging level and console output settings.


## Reproduction summary

The following is a high-level reproduction outline based on the original finding. Use a dedicated test account and a device that you own or are explicitly authorized to assess.

1. Install the tested Firefox Focus for Android build.
2. Open the browser and navigate to a test website that uses an authentication form and browser autofill.
3. Perform the relevant autofill or authentication interaction using non-production test credentials.
4. Observe Android Logcat while the interaction takes place.
5. Filter or inspect entries associated with `GeckoViewAutoFill`.
6. Check whether sensitive values are included in the resulting diagnostic output.

**Expected behavior:** Sensitive authentication or autofill-related values should not be written to production diagnostic logs.

**Observed behavior:** Sensitive information associated with autofill activity appeared in `GeckoViewAutoFill` logging output.

## Root cause and vendor investigation

Mozilla's engineering discussion identified differences between Firefox Focus and Firefox/Fenix runtime logging configurations.

The investigation examined settings including:

- `geckoview.logging`
- `consoleservice.logcat`
- `devtools.console.stdout.chrome`

Mozilla noted that Firefox Focus did not explicitly configure the GeckoView runtime logging level in the same way as Firefox/Fenix. The default GeckoView logging level was `Debug`, contributing to verbose logging behavior.

## Security impact and limitations

Writing sensitive information to diagnostic logs can create a confidentiality risk. Depending on the data recorded and the device's security state, possible consequences include:

- Exposure of authentication-related or autofill information in diagnostic output.
- Unintended retention of sensitive values in logs.
- Disclosure when diagnostic logs are collected or shared for troubleshooting.
- Increased impact if logs are accessible to someone with access to the device or its debugging environment.

**Important limitation:** Mozilla's investigation clarified that accessing the relevant logs required physical possession of an unlocked device. This finding should therefore not be described as a remotely exploitable vulnerability or as unrestricted access by an ordinary remote website.

The practical impact depends on the exact values logged, the device's configuration, and who can obtain the logs. The vendor's own security classification and Bugzilla discussion should be used as the authoritative reference for the final assessment.

## Fix and security recommendations

Mozilla changed GeckoView's default logging level from `Debug` to `Warn`, except for debug builds. Refer to the Bugzilla record for the full engineering discussion and release tracking.

For developers and mobile application security teams, this issue highlights several defensive practices:

1. **Do not log secrets.** Avoid writing passwords, session tokens, authentication codes, personal information, or other sensitive values to logs.
2. **Use conservative production logging.** Keep verbose diagnostic output disabled in production builds unless there is a well-justified and controlled need.
3. **Set framework configuration explicitly.** Review third-party SDK and embedded-browser defaults instead of relying on implicit defaults.
4. **Review console forwarding.** Check whether application or framework console output is forwarded to platform logging facilities.
5. **Sanitize diagnostic output.** Redact sensitive values before logs are stored, exported, or shared.
6. **Include logs in security testing.** Review Logcat and other diagnostic channels during mobile application assessments.

## Disclosure timeline

The public Bugzilla record is the source of truth for the report's detailed history. The high-level sequence was:

1. **Discovery:** The logging behavior was identified during Firefox Focus for Android testing.
2. **Report:** The issue was submitted to Mozilla through Bugzilla.
3. **Investigation:** Mozilla engineers examined the behavior and GeckoView logging configuration.
4. **Resolution:** Mozilla implemented a change to the default logging level.
5. **Acknowledgment:** Mozilla's report records the security classification and bounty outcome.

For exact dates, comments, affected-release tracking, and resolution details, see [Mozilla Bug 1844025](https://bugzilla.mozilla.org/show_bug.cgi?id=1844025).

## Conclusion

Security issues do not always originate in network endpoints, authentication workflows, or user-facing application features. Diagnostic logging can also expose information that should remain confidential.

> Mozilla typically reserves CVE identifiers for vulnerabilities fixed in official Mozilla Foundation Security Advisories (MFSA) for core Firefox/Thunderbird releases—and often patches standalone mobile app issues like Firefox Focus silently—this report earned him a spot in the Mozilla Security Bug Bounty Hall of Fame without an associated CVE.

## References
- [Mozilla Bugzilla - Bug 1844025](https://bugzilla.mozilla.org/show_bug.cgi?id=1844025)
- [Mozilla Hall of Fame - 4th Quarter 2023](https://www.mozilla.org/en-US/security/bug-bounty/hall-of-fame/)
- [Mozilla Searchfox - GeckoViewAutoFill source reference](https://searchfox.org/mozilla-central/rev/4537bb2abc8eb49506bbad27b89ab364ac3062d3/mobile/android/actors/GeckoViewAutoFillChild.sys.mjs#352)

---

_Research and original report by Kent Bayron._