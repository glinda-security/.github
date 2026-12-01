![Banner of the Glinda family: the marks of Toto, Dorothy and Glinda](https://raw.githubusercontent.com/glinda-security/.github/main/profile/banner.png)

# Glinda

**Web application security for people who build with AI and don't want to become security experts.**

Glinda helps teams without a dedicated security specialist understand and track the security of the web apps they own. You run its open source tools from your terminal against an app you are authorized to test and send the results to your Glinda account. It tells you, in plain language, what was found, why it matters, what to fix first, and whether the fix worked.

> ⚠️ **Early concept.** Nothing here is usable yet. There is no released code, and the idea has not been validated with real users. These repositories describe the direction, not existing features.

## Projects

| Project | What it is | Status |
|---|---|---|
| **glinda** | The platform, a hosted web service: app management, scope and authorization, scan history, AI review, reports and integrations (not open source) | concept |
| [**toto**](https://github.com/glinda-security/toto) | Discovery engine: maps the routes and observable surface of an app | concept |
| [**dorothy**](https://github.com/glinda-security/dorothy) | Checks engine: a command-line tool that runs web security checks and keeps the evidence | concept |
| [**scarecrow**](https://github.com/glinda-security/scarecrow) | Recon engine: subdomain intelligence and technology fingerprinting | concept |
| [**tinman**](https://github.com/glinda-security/tinman) | Posture engine: HTTP headers, TLS and configuration grading | concept |
| [**lion**](https://github.com/glinda-security/lion) | Known-vulnerability engine: template-driven CVE scanning | concept |
| [**oz**](https://github.com/glinda-security/oz) | API security engine: schema-aware auth and authorization testing | concept |
| [**ruby-slippers**](https://github.com/glinda-security/ruby-slippers) | Secrets-exposure engine: finds exposed credentials, never uses them | concept |
| [**emerald-city**](https://github.com/glinda-security/emerald-city) | Cloud and container security engine: misconfiguration checks | concept |
| [**flying-monkeys**](https://github.com/glinda-security/flying-monkeys) | Authorized brute-force and resilience-testing engine (not a DDoS tool) | concept |
| [**yellow-brick-road**](https://github.com/glinda-security/yellow-brick-road) | Shared Go module behind every engine above: evidence schema, HTTP client, Device Auth Flow client (internal, not an independent project) | concept |

## Principles

- **Authorized use only.** Ownership or explicit permission, and an explicit scope, before any scan.
- **Conservative by default.** Global request limits, no destructive tests, and no attempts to evade protections. Engines that touch riskier ground - brute-force/load testing, social engineering assessments - require explicit authorization before they run at all.
- **Honest results.** Observations, suspicions and confirmed issues are kept apart, with evidence and a confidence level. An engine reports evidence; only you confirm a finding.
- **Plain language.** Written for people who are not security specialists.

Automated checks do not replace a professional security audit and cannot guarantee that an application is free of vulnerabilities.

## Technology

The engines are written in Go, sharing conventions and a common module ([yellow-brick-road](https://github.com/glinda-security/yellow-brick-road)). The Glinda platform's stack is not public.

## Open source

The engines above (**toto** through **flying-monkeys**) are built as open source under the [GNU AGPL v3.0](https://www.gnu.org/licenses/agpl-3.0.html). The Glinda platform and some extended modules are proprietary. These repositories are currently private while the concept is still being validated; they will open together once ready. We are not accepting code contributions yet, but issues and discussion are welcome once a repository is public.

## Links

🌐 [glinda.dev](https://glinda.dev) · 💬 Discussions on each engine's repository · 🔒 [Security policy](https://github.com/glinda-security/.github/blob/main/SECURITY.md) · ✉️ [contato@glinda.dev](mailto:contato@glinda.dev)
