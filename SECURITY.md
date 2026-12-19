# Security Policy

## Supported Versions

Rozumari is currently in its **0.3.x stable release line**. Security fixes are provided for the latest available patch release in this line.

| Version | Supported |
| --- | --- |
| 0.3.x (latest patch) | Yes |
| Versions earlier than 0.3.0 | No |
| Development builds and unreleased commits | Best effort only |

Users should upgrade to the latest 0.3.x release before reporting an issue, where possible. A vulnerability that also affects an older release should be reported even if that release is no longer supported.

## Reporting a Vulnerability

Please do not report security vulnerabilities through public GitHub issues, discussions, or pull requests. Public disclosure before a fix is available could put users and their devices at risk.

Instead, report the issue privately through **GitHub's private vulnerability reporting** for this repository, if enabled. Open the repository's **Security** tab and choose **Report a vulnerability**.

If private vulnerability reporting is unavailable, contact the repository maintainers privately through GitHub and ask for a secure channel. Do not include exploit details in a public message.

Please include as much of the following information as you can:

- A clear description of the vulnerability and its potential impact.
- The affected component (backend, web application, mobile application, firmware, or infrastructure).
- The affected version, commit, or deployment configuration.
- Steps to reproduce the issue or a minimal proof of concept.
- Any relevant logs, screenshots, or suggested mitigation.

## What to Expect

The maintainers aim to:

1. Acknowledge a report within **5 business days**.
2. Assess its validity, severity, and affected versions.
3. Keep the reporter informed as the investigation progresses, with a target of providing an initial assessment within **14 calendar days**.
4. Prepare and publish a fix or mitigation when appropriate.
5. Coordinate public disclosure with the reporter after users have had a reasonable opportunity to apply the fix.

Response and remediation times may vary depending on severity, complexity, and maintainer availability. Please allow time for investigation and avoid sharing vulnerability details publicly while a report is being handled.

## Scope and Security Notes

This policy covers security issues in the Rozumari source code and its officially maintained components, including the backend API, web application, mobile application, and device firmware.

Please report issues such as authentication or authorization bypasses, exposure of sensitive data, injection vulnerabilities, insecure device communication, and vulnerabilities that could compromise user accounts or device operation.

This project is not a substitute for medical supervision. Reports about medication dosage, clinical suitability, or general product safety that do not involve a security vulnerability should be submitted through the project's normal issue-tracking process rather than this policy.

Thank you for helping keep Rozumari and its users safe.
