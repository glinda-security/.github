# Security Policy

Glinda is a security project, so we take reports about its own security seriously.

> **Status: early concept.** There are no released versions yet, so there is nothing to patch today. This policy tells you how to reach us now and what to expect as the code appears.

## Reporting a vulnerability

**Please do not open a public issue for a security problem.**

You can report in either of two ways:

1. **Privately on GitHub (preferred).** Open the **Security** tab of the affected repository and choose **Report a vulnerability**: [dorothy](https://github.com/glinda-security/dorothy/security/advisories/new), [toto](https://github.com/glinda-security/toto/security/advisories/new) or [website](https://github.com/glinda-security/website/security/advisories/new). Only the maintainers can see the report.
2. **By email**, for everything else, including the private `glinda` repository: write to **[contato@glinda.dev](mailto:contato@glinda.dev)** with the subject starting with `[security]`.

Either way, include, as far as you can:

- which project is affected (`glinda`, `dorothy`, `toto`, or the website);
- a description of the problem and its potential impact;
- steps to reproduce, or a proof of concept;
- the version or commit you tested.

We are a very small team, so we answer on a best-effort basis. We will read every report, tell you whether we consider it valid, and keep you informed until it is resolved. We prefer **coordinated disclosure**: please give us a reasonable time to fix the problem before you publish details.

## What is in scope

- The code in the public repositories of this organization.
- Once it exists, the hosted service and the website at `glinda.dev`.

## What is not in scope

- Vulnerabilities in third-party applications that you found using Glinda. Report those to their owners.
- Missing hardening that has no demonstrable impact, and results from automated scanners without a working proof.
- Social engineering, physical attacks and denial-of-service testing against any infrastructure.

## Reporting misuse

Glinda is meant for assessing applications you own or are authorized to test. If you believe it is being used against a system without authorization, write to the same address and tell us what you observed.

## Good-faith research

Please act in good faith: do not access or modify other people's data, do not degrade any service, and stop and report as soon as you confirm an issue. We do not currently run a bug bounty program.
