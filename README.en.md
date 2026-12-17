# IRCC Response Inspector

> Version 4.3.4 (source update, not yet released): Applicant milestone counts, separate read/response-retention indicators, and clearer History comparisons and raw Security records.

> Published version 4.3.3: Raw exports preserve captured content with optional encryption and explicit capture-loss and completeness information. See [installation and authorization](MAIL-SETUP.en.md).

[English](README.en.md) · [简体中文](README.md)

![Extension icon](icons/icon-128.png)

**Unofficial Chrome extension · Local processing · MIT licensed**

View IRCC Tracker progress, per-applicant History, raw Security status codes and changes since your last successful check in one interface. You do not need to inspect network requests or search through JSON yourself. You sign in yourself. Manual code entry remains available; mailbox assistance and automatic verification are separate opt-in features.

This independent tool is not affiliated with IRCC or the Government of Canada. It does not predict decisions or interpret undocumented status codes.

## Features

- Useful links groups PR Portal, IRCC Portal, New version, GCKey, IRCC / CBSA / CSIS ATIP, status guidance, processing times and the web form. External destinations open in a new tab.

- Store separate application profiles and assist with filling the official form.
- View each applicant's biometrics, medical exam, eligibility, background check, pending actions and History records retrieved in this check.
- Preserve History entries and display Security status codes as returned.
- Compare complete successful checks within the same profile. Failed checks do not replace the baseline.
- Chinese by default, with English support. The Chinese UI retains official field names such as Surname / Last name and Given name.
- Import/export profiles with mandatory password encryption. Export the latest raw query responses separately as JSON or optionally password-encrypted files. Mailbox configuration and verification-assistance data are not added; captured raw responses are not redacted.

## Feature previews

These illustrations show the Chinese UI in version 4.3.1; the extension also supports English. Names, identifiers, birth details, email addresses and exact times are hidden. Images include generative editing and layout changes and illustrate features rather than serve as original query evidence. A missing Security record does not establish that security screening has not started.

<table>
<tr>
<td width="50%"><strong>Applicant progress and History</strong><br><img src="docs/images/progress-redacted.png" alt="Redacted applicant progress, History update dates and raw Security status illustration" width="380"></td>
<td width="50%"><strong>Separate application profiles</strong><br><img src="docs/images/profiles-redacted.png" alt="Profile management illustration with identity details and birth information hidden" width="380"></td>
</tr>
<tr>
<td width="50%"><strong>Optional mail assistance and countdown</strong><br><img src="docs/images/mail-assistance-redacted.png" alt="Optional verification assistance with mailbox address and timestamps hidden" width="380"></td>
<td width="50%"><strong>Separate profile and raw-data exports</strong><br><img src="docs/images/data-export-redacted.png" alt="Mandatory encrypted profile export and optional raw-query encryption illustration" width="380"></td>
</tr>
</table>

## Background check and raw Security examples

These are **privacy-edited illustrations of the version 4.3.3 Chinese UI**. Names are replaced with Applicant A–D; exact dates and times are hidden. Generative editing was used, so these are interface examples rather than original query evidence. The source version 4.3.4 overview and revised notices are not shown in these older screenshots.

### Different applicants can show different statuses

<img src="docs/images/background-statuses-redacted-v4.3.3.png" alt="Privacy-edited table: two applicants show Background check Completed with raw Security value 33; two show In Progress without a returned Security entry" width="900">

| Returned display | What it shows | What it does not establish |
| --- | --- | --- |
| Background check: Completed | The stage status returned in this query | Approval of the whole application or an imminent decision |
| Background check: In Progress | The returned stage is still in progress | The internal processing step or a completion date |
| Security: 33 | The raw code returned in this query | This tool does not translate the code into a definitive screening or approval outcome |
| Security: no record | No matching entry in the History retrieved in this query | That screening has not begun or has ended |

### Changes since the previous query

<img src="docs/images/background-change-redacted-v4.3.3.png" alt="Privacy-edited change summary showing Background check status changes, raw Security value changes and History differences" width="1000">

The displayed `17 → 33` is a change in raw values, not an interpretation of their meaning. The older screenshot's removed/rewritten wording describes differences between retrieved records, not proof that IRCC deleted records. Source version 4.3.4 instead says previous records were not matched in this query and groups changes by applicant.

Applicants can have different displayed statuses. Rely on the official IRCC account and formal notices for application status, document requests, deadlines and decisions.

## Install

1. Download the named installation ZIP from [Releases](https://github.com/Will4096/ircc-response-inspector/releases). Do not choose GitHub's automatic Source code archive.
2. Extract it and open **chrome://extensions** in Chrome.
3. Enable **Developer mode**, then choose **Load unpacked**.
4. Select the extracted folder containing **manifest.json**. Optionally pin the extension.

This is a GitHub-distributed unpacked extension, not Chrome Web Store approval. When updating, reload the extension and refresh Tracker. The [downloads](downloads) directory provides a package mirror.

## Use

1. Open Tracker and sign in yourself.
2. Save information through **Manage applications**, verify the selected profile and fill the form.
3. Review the filled form; submit immediately or cancel its five-second countdown. Enter the code manually or connect a mailbox in Settings. Automatic code verification requires separate opt-in.
4. View progress, expand each applicant's History and create an encrypted backup when needed.

Switch language in the popup header or **Extension options → Settings**. The local preference synchronizes across open extension pages.

## Privacy and permissions

No developer-operated backend, advertising, telemetry or external AI. Profiles, preferences and comparison baselines use local Chrome storage; query caches use session storage. Chrome Sync is not used. Required query information is still submitted through the official IRCC page.

The debugger permission supports reliable form input and response inspection in the selected Tracker tab. Chrome may show a debugging banner. The extension detaches on completion, failure, timeout or navigation away. Do not open DevTools on that tab during a check.

Profiles, History and exports may contain sensitive personal information. Local storage is not encrypted storage. Deleting a profile removes its caches and baseline; **Clear local data** removes all extension data. Downloaded exports must be deleted separately.

Read the [privacy policy](PRIVACY.md), [security notes](SECURITY.md) and [publishing guide](PUBLISHING.md).

## Development and verification

Current source version: 4.3.4 (not yet released); the published GitHub version is 4.3.3. No third-party runtime dependencies. Use Node.js 22 or later:

~~~sh
node tests.mjs
node comparison-tests.mjs
node i18n-tests.mjs
node privacy-tests.mjs
node scripts/build-release.mjs
~~~

The build uses an explicit runtime-file allowlist and produces a ZIP with a SHA-256 checksum. Automated tests use synthetic data and contain no real account or verification code. The official site may change; the authenticated flow still needs live testing by the user.

## Feedback

Use [Issues](https://github.com/Will4096/ircc-response-inspector/issues) and include extension/browser versions and reproduction steps. Do not post names, UCI or application numbers, birth dates, verification codes, cookies, tokens, real screenshots or unredacted exports.

## License

[MIT License](LICENSE). Copyright (c) 2026 Will4096. Use, modification and redistribution are permitted under the license terms; retain the copyright and license notices.

## Usage limits

Displayed information may be delayed, incomplete or incorrectly parsed. Verify status, document requests, deadlines and decisions in the official IRCC account and formal notices. Latest History record time is not internal case activity time. Security values do not establish screening conclusions. This tool provides no immigration/legal advice or expedited processing and does not limit non-excludable rights. Gmail production eligibility and service terms need separate verification; see [release gates](PUBLISHING.md). Use available private reporting for sensitive issues.
