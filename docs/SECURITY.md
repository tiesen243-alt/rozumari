# Security Policy

## Supported Versions

Rozumari is currently in its **0.3.x stable release line**. Security fixes are provided for the latest available patch release in this line.

| Version | Supported |
| --- | --- |
| 0.3.x (latest patch) | Yes |
| Versions earlier than 0.3.0 | No |
| Development builds and unreleased commits | Best effort only |

Please upgrade to the latest 0.3.x patch release before reporting an issue, where possible. Vulnerabilities affecting older releases are still welcome.

## Reporting an Issue

For general bugs, unexpected behavior, and non-security problems, please open a GitHub issue in the **original Rozumari repository**:

[https://github.com/yuurei-labs/rozumari/issues](https://github.com/yuurei-labs/rozumari/issues)

When filing an issue, include:

- A clear description of the problem and its expected behavior.
- Steps to reproduce the problem.
- The affected component (backend API, web application, mobile application, or firmware).
- The version, commit, and relevant environment details.
- Relevant logs, screenshots, or other diagnostic information. Remove passwords, tokens, personal information, and other secrets before posting.

## Reporting a Security Vulnerability

Please **do not** disclose security vulnerabilities in public GitHub issues, discussions, or pull requests. Public exploit details could put users and their devices at risk.

Report vulnerabilities privately through GitHub's private vulnerability reporting for the original repository, if it is enabled. Open the repository's **Security** tab and select **Report a vulnerability**:

[https://github.com/yuurei-labs/rozumari/security](https://github.com/yuurei-labs/rozumari/security)

If private vulnerability reporting is unavailable, contact the repository maintainers privately through GitHub and request a secure reporting channel. Do not post exploit details publicly.

Please include as much of the following information as possible:

- A description of the vulnerability and its potential impact.
- The affected component and version or commit.
- Steps to reproduce the issue or a minimal proof of concept.
- Relevant logs or evidence, with secrets and personal information removed.
- Any suggested mitigation, if known.

## What to Expect

The maintainers aim to:

1. Acknowledge a security report within **5 business days**.
2. Assess its validity, severity, and affected versions.
3. Provide an initial assessment within **14 calendar days**, where possible.
4. Keep the reporter informed as the investigation progresses.
5. Prepare and publish a fix or mitigation when appropriate.
6. Coordinate public disclosure after users have had a reasonable opportunity to apply the fix.

These are response targets, not guaranteed remediation deadlines. Timelines may vary depending on severity, complexity, and maintainer availability.

## Scope

This policy covers security issues in Rozumari and its officially maintained components, including the backend API, web application, mobile application, device firmware, and related infrastructure.

Examples include authentication or authorization bypasses, exposure of sensitive data, injection vulnerabilities, insecure device communication, and issues that could compromise user accounts or device operation.

Rozumari is not a substitute for medical supervision. Medication dosage, clinical suitability, and general product-safety concerns that are not security vulnerabilities should be reported through the [GitHub issue tracker](https://github.com/yuurei-labs/rozumari/issues).

Thank you for helping keep Rozumari and its users safe.
