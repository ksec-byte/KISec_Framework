# Changelog

Release notes for KISec Framework. Versioning is milestone-based while pre-1.0;
each entry is a dated, self-contained capability milestone. The framework is
closed-source, so this changelog is the public record of active maintenance.

The format follows the project's honesty discipline: an entry appears only when
the capability is live-validated or test-covered, and limits are noted inline.

## 2027-01-01

- **WSTG probe trio** — stored XSS (WSTG-INPV-02), CSRF (WSTG-SESS-05), and XXE
  (WSTG-INPV-07), native and OPERATOR_ONLY / KYC-gated. Forgery-resistant oracles
  (store->view nonce for stored XSS; mismatched-password safe replay + DOM-token
  reuse chain for CSRF; a benign XML-sink control before the intrusive payload for
  XXE). Live-validated against DVWA and a dedicated XXE lab.
- **Honest-outcome reporting** — a `not_applicable` outcome distinct from `blocked`
  and from clean: an inapplicable probe is skipped at preflight on positive Tier-0
  counter-evidence (declared request content-types), never run intrusively, and
  excluded from the coverage denominator rather than counted as a pass. `n/a` is
  shown lowercase.
- **WAF bypass — XSS (CRS 941) held.** Native XSS evasion (~18 payloads) blocked on
  both engines at PL1 (libinjection `@detectXSS` + event-handler rules) — the XSS
  analogue of the SQLi hold; supersedes the earlier "XSS/941 pending" note.

## 2026-12-30

- **RCE probe suite** — command injection (WSTG-INPV-12), SSTI (INPV-18), and
  LFI/RFI (INPV-11), native and license-clean (no commix / GPL payloads). Per-level
  DVWA defeat (low/medium/high; impossible clean), forgery-resistant oracles
  (time-delay + output-nonce with a reflection guard; arithmetic-eval for SSTI;
  file-signature for LFI), DoS-safe circuit breakers. Banded `signal_only`;
  OPERATOR_ONLY / KYC-gated.
- **WAF bypass — command injection (CRS 932).** Keyword-splitting bypasses CRS
  4.x PL1 on both ModSecurity v3 and Coraza, audit-confirmed (no 932 rule fires);
  LFI held at PL1; XSS/941 pending — the campaign's first payload-layer signature
  bypass of patched CRS.

## 2026-12-29

- **Rebrand to KISec Framework** across the UI, report cover, and documentation.
- **Service-tier UI** — tiers grouped into families with a variant dropdown,
  bulleted impact disclosure, and a per-package make-default control; an active
  tier now governs the orchestration.
- **Action queue** — category→tool sub-grouping with per-tool scope markers
  (in-tier / out-of-tier / phase-not-reached) and an in-scope-only filter.
- **Matrix UI** — build/rebuild controls with success/failure feedback, drilldown
  folded by category and tool for large matrices, and a row-ID column.

## 2026-12-27

- **Service-tier / capability layer** — engagements scoped to a commercial tier
  (focused web, extended, AI/LLM, full web, KYC high-risk overlay, dev/all),
  enforced by three gates (phase consent ramp, tier scope, Rules of Engagement
  incl. an AI-aggressiveness ramp and KYC gating). Membership is curated and
  coverage-tested.

## 2026-12-24

- **SSRF testing** — a response-differential floor (unroutable control vs
  loopback) and an out-of-band callback ceiling that lifts a confirmed callback to
  the `verified` band; parameter-driven URLs.

## 2026-12-23

- **ASVS Level 2 claims** — a pinned ASVS 4.0.3 catalog gives an L2 claim a
  denominator; per-requirement verdicts derive from the crosswalk and the test
  matrix, with a linter gate that blocks sign-off on an unmet claimed requirement.

## 2026-12-22

- **WAF measurement** — native SQLi security-level defeat (incl. a stateful
  two-request variant), a blocked-state taxonomy (signature / rate-limit /
  temporal-ban), self-noise reporting, and a keyed WAF-bypass knowledge base.

## 2026-12-20

- **Structural WAF-bypass suite** — nine request-shape evasion classes plus
  direct-origin reachability, each with a reach-app guard; validated across Coraza
  and CRS 4.x/3.3.

## 2026-12-15

- **Software-composition (loaded)** and **out-of-band callback layer (OAST)** —
  dispatch-scoped CSPRNG tokens verified against the issued token for blind-class
  and `verified`-band exploitation.
- **Software context** — OpenAPI/Swagger ingestion to endpoint assets, HAR
  ingestion, and operator-declared DBMS for stack-aware tamper selection.

## 2026-12-14

- **Software-composition analysis** — JS dependency identification (pinned
  retire.js signatures) → OSV advisory lookup → KEV/EPSS-scored candidates, silent
  to the target; version-only matches honestly banded `unverified`.

## 2026-12-13

- **OpenCRE crosswalk** — WSTG findings inherit ASVS / CWE / NIST 800-53
  equivalents from OpenCRE's published links, marked distinctly from curated
  mappings.

## 2026-12 (earlier)

- **Graded coverage** — the four-way denominator (tested / blocked / untested /
  surfaced).

## Foundations (2026-10 → 2026-11)

- **AI / LLM domain (OWASP LLM Top 10)** — pinned corpora, differential oracles,
  RoE-gated aggressive probes, EU AI Act Art. 15 crosswalk.
- **Oracle layer** — independent finding verification and confidence bands.
- **Retest / closure loop** — fresh-run retests, evidence-hash pairs, no
  auto-close.
- **Remediation lifecycle** — ownership, effort, `fix_priority`, SLA derivation.
- **KEV/EPSS prioritisation** — live CISA KEV + FIRST EPSS enrichment.
- **Findings lifecycle** — durable fingerprints, append-only history, promotion
  gate.
- **Report linter + sign-off** — structural gate on the client-facing report.
- **Live exploitation + Linux post-exploitation** — Metasploit-backed, validated
  to a root shell on Metasploitable 2.
