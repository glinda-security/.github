# Glinda

**Web application security for people who build with AI and don't want to become security experts.**

Glinda helps teams without a dedicated security specialist understand and track the security of the web apps they own. Point it at an app you are authorized to test, and it tells you, in plain language, what was found, why it matters, what to fix first, and whether the fix worked.

> ⚠️ **Early concept.** Nothing here is usable yet. There is no released code, and the idea has not been validated with real users. These repositories describe the direction, not existing features.

## Projects

| Project | What it is | Status |
|---|---|---|
| [**glinda**](https://github.com/glinda-security/glinda) | The platform: app management, scope and authorization, scan history, reports and integrations | concept |
| [**dorothy**](https://github.com/glinda-security/dorothy) | Analysis engine: web security checks and findings | concept |
| [**toto**](https://github.com/glinda-security/toto) | Discovery engine: maps the routes and observable surface of an app | concept |

## Principles

- **Authorized use only.** Ownership or explicit permission, and an explicit scope, before any scan.
- **Conservative by default.** Global request limits, no destructive tests, and no attempts to evade protections.
- **Honest results.** Observations, suspicions and confirmed issues are kept apart, with evidence and a confidence level.
- **Plain language.** Written for people who are not security specialists.

Automated checks do not replace a professional security audit and cannot guarantee that an application is free of vulnerabilities.

## Open source

The public projects are licensed under the [GNU AGPL v3.0](https://www.gnu.org/licenses/agpl-3.0.html). We are not accepting code contributions yet, but issues and discussion are welcome.

## Links

🌐 [glinda.dev](https://glinda.dev) (coming soon) · ✉️ [contato@glinda.dev](mailto:contato@glinda.dev)

🇧🇷 Em português: veja o [README do projeto principal](https://github.com/glinda-security/glinda/blob/main/README.pt-BR.md).
