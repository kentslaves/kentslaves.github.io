---
layout: post
title: "Sensitive Autofill Data Exposed Through Android Logcat in Firefox Focus"
date: 2026-12-06 12:00:00 +0800
author: Kent Bayron
categories:
  - security-research
tags:
  - mobile-security
  - android
  - firefox-focus
  - geckoview
  - information-disclosure
  - responsible-disclosure
description: "A security research writeup on sensitive autofill-related information appearing in GeckoViewAutoFill Logcat output in Firefox Focus for Android, reported to Mozilla as Bug 1844025."
excerpt: "A look at an information-disclosure issue involving GeckoView logging in Firefox Focus for Android, Mozilla's investigation, and the resulting logging change."
---

# Sensitive Autofill Data Exposed Through Android Logcat in Firefox Focus
_A mobile application security finding reported to Mozilla._

> **Disclosure note:** This writeup discusses a publicly available, resolved Mozilla security report. It intentionally omits credential-bearing log lines and other sensitive values. Reproduction should be performed only with test accounts, on devices you own or are authorized to assess.

## Overview
During security testing of Firefox Focus for Android, I observed sensitive information associated with autofill activity appearing in Android's system logging output. The entries were associated with the `GeckoViewAutoFill` component.

I reported the behavior to Mozilla through Bugzilla. Mozilla investigated the report, identified differences in the GeckoView logging configuration used by Firefox Focus, and changed the default logging level. The report was ultimately resolved as **FIXED** and classified by Mozilla as **`sec-moderate`**.

This finding is a reminder that diagnostic logging is part of an application's security boundary. Information that should remain within an application can become exposed when verbose logging is enabled in a production environment.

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

For responsible disclosure, this article does not reproduce the original sensitive log content. Any evidence published alongside this post should be redacted so that passwords, usernames, tokens, personal data, and other identifying values are not visible.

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

> **Evidence handling:** Do not publish raw logs containing credentials or personal information. Replace sensitive values with labels such as `[REDACTED]`, and verify that screenshots do not expose notifications, account identifiers, device identifiers, or unrelated personal data.

## Root cause and vendor investigation

Mozilla's engineering discussion identified differences between Firefox Focus and Firefox/Fenix runtime logging configurations.

The investigation examined settings including:

- `geckoview.logging`
- `consoleservice.logcat`
- `devtools.console.stdout.chrome`

Mozilla noted that Firefox Focus did not explicitly configure the GeckoView runtime logging level in the same way as Firefox/Fenix. The default GeckoView logging level was `Debug`, contributing to verbose logging behavior.

The vendor's investigation and resolution are documented in [Mozilla Bug 1844025](https://bugzilla.mozilla.org/show_bug.cgi?id=1844025). The configuration details above are included to explain the engineering context; they should not be interpreted as a claim that each setting independently exposed every sensitive value.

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

This Firefox Focus finding demonstrates why production logging deserves attention during mobile application security reviews—especially when applications embed third-party frameworks with their own logging defaults.

Developers should treat logs as potentially sensitive output, configure production behavior explicitly, and ensure that diagnostic messages never contain secrets.

## References

- [Mozilla Bugzilla — Bug 1844025](https://bugzilla.mozilla.org/show_bug.cgi?id=1844025)
- [Mozilla Searchfox — GeckoViewAutoFill source reference](https://searchfox.org/mozilla-central/rev/4537bb2abc8eb49506bbad27b89ab364ac3062d3/mobile/android/actors/GeckoViewAutoFillChild.sys.mjs#352)

---

_Research and original report by Kent Bayron._
