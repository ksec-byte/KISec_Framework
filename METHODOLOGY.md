# Methodology

How KISec Framework reasons about coverage, confidence, and closure. The OWASP
Web Security Testing Guide (WSTG) is public; what follows is the framework's own
discipline layered on top of it. This document describes **what** the framework
does, not **how** it is implemented.

## 1. Four-way coverage — the honest denominator

A single "coverage %" hides the most important question: of the tests that
*should* run, which ones actually did? Every applicable (control × asset) pair
resolves to exactly one of four states:

| State | Meaning |
|---|---|
| **tested** | The probe ran and reached a verdict (passed or failed). |
| **blocked** | The target refused the test — a WAF block, an auth wall, a rate limit — recorded with evidence. A blocked test is *finished*, not a gap, and never silently counted as clean. |
| **untested** | Applicable, but not yet run. |
| **surfaced** | An in-scope asset was discovered but has not been probed. Host:port-scoped, so a finding on one port never hides an un-probed sibling. |

Completion counts `tested` + `blocked` (both are decisions with evidence);
`untested` and `surfaced` are reported separately so un-probed attack surface is
visible, never folded away.

An **inapplicable** (control × asset) pair — one the target structurally cannot
present, shown by positive passively-acquirable evidence (e.g. an endpoint that
declares it accepts no XML body, so XXE has no sink) — is excluded from this
denominator entirely: not a pass, not a gap. Absence of such evidence means the
probe runs; applicability is never decided by an intrusive probe.

## 2. Confidence bands — findings earn their certainty

No finding is presented at a confidence the framework cannot defend. Each carries
a band derived jointly from the probe's declared floor and an independent oracle:

| Band | What it means |
|---|---|
| **verified** | An independent oracle re-confirmed the finding (e.g. a differential re-parse of the same evidence, a state-change re-execution, or an out-of-band callback). |
| **high** | Strong signal from a probe with a trustworthy floor, oracle not applicable or not passed to the verified bar. |
| **signal_only** | A single indicator; worth triage, not a confirmed vulnerability. |
| **unverified** | Known-affected by inference (e.g. a vulnerable dependency version present) without proven reachability or exploitation. |

Oracle failure clamps a finding back to `signal_only` and blocks auto-promotion.
The framework never fabricates the evidence an oracle needs — a callback token is
operator-supplied or absent, never synthesised into a false "verified."

## 3. The closure loop — evidence-hashed and reproducible

Detection is the start, not the deliverable. The loop is:

> finding → prioritise → assign → fix → **retest** → attest

- Every finding stores the action that produced it and a **hashed evidence
  artifact**.
- A retest dispatches a **fresh run** of that action — the scan cache is bypassed,
  so a retest can never return a stale "clean."
- Re-detection uses a monotonic signal, not a timestamp, so "is this the same
  finding next quarter?" has a provable answer via a durable fingerprint.
- **No auto-close.** A clean retest becomes `pending operator confirmation`; a
  human closes it. Original and retest evidence hashes are reported as a pair.

## 4. Prioritisation — demonstrated exploitability first

Exploit candidates are enriched against the live CISA KEV catalog and FIRST EPSS,
then scored on a weighted vector where known-exploited and ransomware-associated
CVEs dominate. The client-facing priority (`fix_priority`) favours **demonstrated
exploitability over raw severity**, and SLA due dates derive from the KEV catalog
when a CVE is actively exploited. Missing inputs produce an honest NULL, never a
fabricated default.

## 5. Rules-of-Engagement gating — scope, consent, and intensity

Three independent gates govern what may run, enforced identically at proposal time
and at dispatch:

- **Scope (service tier).** An engagement is scoped to a commercial tier that
  defines which probes are in scope and the impact ceiling — from focused web
  detection, through AI/LLM, to a full-suite developer mode. Membership is
  curated and coverage-tested: every probe is placed in a tier or a named
  carve-out.
- **Consent ramp (phase).** A probe runs only once the engagement has reached the
  phase the probe belongs to — a reached-or-later ramp that keeps intrusive work
  from firing during reconnaissance, independent of what the tier permits.
- **Rules of Engagement.** Per-probe safety class (passive → destructive),
  explicit authorisation for data extraction and destructive actions, and — for
  the AI domain — an ordinal **aggressiveness** grant (`none < low < standard <
  high`), each audit-logged. High-risk exploitation/extraction probes are gated
  behind a verified-engagement check.

Nothing runs because a classifier felt confident; it runs because scope, consent,
and authorisation all permit it, and the report discloses which gated probes ran
under what authorisation.

## 6. Pinned corpora — auditable, never generated

Payloads live in pinned, SHA-verified corpora (web and LLM). They are never
model-generated: a finding must be reproducible from a payload set that existed
before the test, so a result can be audited rather than trusted.
