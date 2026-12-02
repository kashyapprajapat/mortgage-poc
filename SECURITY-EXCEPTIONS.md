# Security exceptions and compensating controls

This file is the audit record for every deliberate gap between what the
security tooling *could* enforce and what it *does* enforce on this
repository. An undocumented gap looks like an oversight; a documented one is
a decision. Everything below is reviewed in the weekly QA session.

---

## 1. Compensating control: automated dependency updates are disabled

**Decision.** Dependabot runs in alerts-only mode. Security updates, version
updates and grouped updates are all switched off, and there is no
`dependabot.yml`. Dependabot opens no pull requests.

**Why.** Automated dependency pull requests produced a large volume of
workflow runs and pull requests that nobody was triaging, which buried real
signal rather than surfacing it. The team chose manual, reviewed dependency
management instead.

**What still happens automatically.** Dependabot *alerts* remain enabled, so
every newly published advisory affecting a declared dependency still appears
under **Security and quality → Dependabot → Vulnerabilities**, with no action
needed from anyone. Trivy independently rescans the dependency tree on every
push. Detection is therefore unchanged; only automated *remediation* is off.

**Compensating control.**

| | |
|---|---|
| **Control** | Weekly manual review of the Dependabot alert list |
| **Owner** | QA |
| **Cadence** | Weekly, at the start of the week |
| **Output** | One ticket per affected package, raised to the BA queue |
| **Escalation** | Any Critical finding is raised same-day, not held for the weekly review |

**Covers test scenario.** SEC-010.

**Review date.** Reassess by **2027-06-30**, or sooner if the alert backlog
stops being cleared weekly.

---

## 2. Accepted vulnerabilities

Entries here must correspond one-to-one with
`.github/security/trivy-baseline.yaml`. The YAML file is what the tool
enforces; this table is what a human reads.

| Advisory | Package | Severity | Reason accepted | Approved by | Expires |
|---|---|---|---|---|---|
| _none yet_ | | | | | |

**How to add one.**

1. Confirm the finding cannot simply be fixed. An available upgrade is not an
   exception candidate.
2. Add the entry to `.github/security/trivy-baseline.yaml` with a `statement`
   and an `expired_at` date.
3. Add the matching row above, naming the approver.
4. Raise a ticket for the underlying fix, due before the expiry date.

**An exception is never open-ended.** If the expiry arrives and the finding is
still present, the gate fails and the exception has to be re-approved
deliberately rather than renewed by inertia.

---

## 3. Known gaps not yet closed

Recorded so they are not mistaken for working controls.

| Gap | Scenario | Why it is open | Blocked on |
|---|---|---|---|
| Trivy gate is report-only | SEC-001, 002, 003, 006 | The baseline of existing findings is not yet committed, so enforcing would fail `main` immediately | Populating `trivy-baseline.yaml` from a pipeline run |
| SonarQube quality gate is not enforced | SEC-011 | The project has no unit tests, so new-code coverage is 0%. Enforcing the default gate would fail every build that touches code | Unit tests existing, or the new-code coverage condition being relaxed |
| No automated test coverage | — | No `.spec.ts` files exist in the project | Development |

---

## 4. Underlying risk this document does not remove

The application runs Angular 18.2.x, which carries known high-severity
advisories, principally cross-site scripting and cache-poisoning issues in
`@angular/core`, `@angular/common`, `@angular/compiler` and `@angular/router`.
Fixed versions exist from 19.2.x onward.

Accepting these findings in the gate stops them breaking the build. It does
not make the application safe. The upgrade remains outstanding work and should
be planned as such.
