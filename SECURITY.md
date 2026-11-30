# Security Policy

## Reporting a vulnerability

If you discover a security vulnerability in any repository under [`thenayanhazra`](https://github.com/thenayanhazra), please **do not** open a public issue or pull request.

Instead, report it privately through one of the following routes:

1. **GitHub Private Vulnerability Reporting (preferred):** open the affected repository's **Security** tab, choose **Advisories**, and click **Report a vulnerability**.
2. **Direct contact:** if private vulnerability reporting is not enabled on a specific repository, reach out via the contact details listed on [thenayanhazra.com](https://thenayanhazra.com).

## What to include

To help triage and fix the issue quickly, please include:

- The repository name and affected version, commit SHA, or file path
- A clear description of the vulnerability and its potential impact
- Minimal steps to reproduce or a proof of concept
- Any suggested remediation, if you have one

## What to expect

- **Acknowledgement:** within 5 business days of your report.
- **Triage and updates:** once confirmed, I will share an expected fix timeline and coordinate disclosure with you.
- **Credit:** if you would like credit in the advisory or release notes, let me know how you prefer to be listed.

## Supported versions

Security fixes are applied to the `main` branch (and the latest tagged release where releases are published). Please check whether an issue reproduces on `main` before reporting if practical.

## Scope and authorised testing

Several repositories in this account are security assessment and red-teaming tools (such as adversarial harnesses and prompt-injection fuzzers). Please run offensive or probing tools only against systems, endpoints and servers you own or have explicit written permission to test.
