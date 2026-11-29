![Banner of the Glinda family: the marks of Toto, Dorothy and Glinda](https://raw.githubusercontent.com/glinda-security/.github/main/profile/banner.png)

# Glinda

**Web application security for people who build with AI and don't want to become security experts.**

Glinda helps teams without a dedicated security specialist understand and track the security of the web apps they own. You run its open source tools from your terminal against an app you are authorized to test and send the results to your Glinda account. It tells you, in plain language, what was found, why it matters, what to fix first, and whether the fix worked.

> ⚠️ **Early concept.** Nothing here is usable yet. There is no released code, and the idea has not been validated with real users. These repositories describe the direction, not existing features.

## Projects

| Project | What it is | Status |
|---|---|---|
| **glinda** | The platform, a hosted web service: app management, scope and authorization, scan history, AI review, reports and integrations (not open source) | concept |
| [**dorothy**](https://github.com/glinda-security/dorothy) | Checks engine: a command-line tool that runs web security checks and keeps the evidence | concept |
| [**toto**](https://github.com/glinda-security/toto) | Discovery engine: maps the routes and observable surface of an app | concept |

## Principles

- **Authorized use only.** Ownership or explicit permission, and an explicit scope, before any scan.
- **Conservative by default.** Global request limits, no destructive tests, and no attempts to evade protections.
- **Honest results.** Observations, suspicions and confirmed issues are kept apart, with evidence and a confidence level.
- **Plain language.** Written for people who are not security specialists.

Automated checks do not replace a professional security audit and cannot guarantee that an application is free of vulnerabilities.

## Technology

The implementation language and tooling have not been chosen yet.

## Open source

The engines, **Dorothy** and **Toto**, are open source under the [GNU AGPL v3.0](https://www.gnu.org/licenses/agpl-3.0.html). The Glinda platform and some extended modules are proprietary. We are not accepting code contributions yet, but issues and discussion are welcome.

## Links

🌐 [glinda.dev](https://glinda.dev) · 💬 Discussions on [dorothy](https://github.com/glinda-security/dorothy/discussions) and [toto](https://github.com/glinda-security/toto/discussions) · 🔒 [Security policy](https://github.com/glinda-security/.github/blob/main/SECURITY.md) · ✉️ [contato@glinda.dev](mailto:contato@glinda.dev)
