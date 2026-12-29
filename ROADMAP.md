# Roadmap

The framework's own discipline applies to its roadmap: shipped is shipped,
planned is planned, and gaps are named. Dates are intentions, not commitments.

## Shipped (live-validated or test-covered)

**Core lifecycle**
- Nine-phase engagement lifecycle with advance preconditions and an append-only
  audit trail.
- Findings lifecycle: durable fingerprints, append-only history, candidate →
  confirmed promotion gated by per-probe confidence floors.
- Oracle layer: differential / state-change / out-of-band-callback verification;
  confidence bands.
- Retest / closure loop with evidence-hash provenance and no auto-close.
- Four-way graded coverage (tested / blocked / untested / surfaced).

**Web (WSTG)**
- Full WSTG matrix coverage — every control reaches a terminal state via an
  automated assessor, an existing tool, or audited manual attestation.
- SQL injection (native + sqlmap, stateful two-request variant), reflected/stored
  XSS (native + dalfox), auth/authz, IDOR, CORS, open redirect, JWT, SSRF
  (response-diff + OAST callback), and nine structural WAF-bypass classes.
- WAF honesty: full/partial/no-block all reported distinctly; block taxonomy
  (signature / rate-limit / temporal-ban) so a throttle is never recorded as "the
  WAF held."

**AI / LLM (OWASP LLM Top 10)**
- System-prompt leak, prompt injection, unbounded consumption, excessive agency,
  misinformation/sycophancy, model supply-chain and poisoning posture, chat-API
  shape discovery — pinned corpora, RoE-gated aggressive probes, EU AI Act Art. 15
  crosswalk.

**Intelligence & standards**
- KEV/EPSS enrichment and prioritisation; software-composition analysis (JS → OSV
  → KEV/EPSS); OpenCRE crosswalk (ASVS / CWE / NIST 800-53); ASVS Level 2 claims.

**Exploitation**
- Live Metasploit-backed exploitation and Linux post-exploitation enumeration;
  gated data extraction.

**Productisation**
- Service-tier / capability model (scope + impact ceiling), phase consent ramp,
  KYC gating for high-risk probes, AI aggressiveness ramp, per-package impact
  disclosure.

## In progress

- Tier yaml refinement and customer-facing impact copy.
- Functional/behaviour test pass on the tier-gating UI.

## Planned

- **RCE probe suite** — command injection, SSTI, LFI/RFI. The current assessment
  set is injection/access-control/SSRF; these close the remaining high-impact web
  classes.
- **Compliance-report tier** — a compliance deliverable on top of the extended
  web scope.
- **Cloud and mobile** domains — schema supports the asset kinds; probes are not
  yet built.
- **Supply-chain R-exploited** — proving a vulnerable dependency is reachable and
  exploitable (not just present), via an out-of-band callback.
- **Engagement reproducibility bundle** — a portable, re-runnable engagement
  record.

## Not planned (and why)

- **Runtime guardrails / SIEM integration** — out of scope; this is an assessment
  tool, not a monitoring product.
- **Windows post-exploitation** — deferred until there is a sustained need; the
  post-exploitation phase is Linux-only by design today.
- **Automated regulator reporting** — reports are evidence supplements, not
  attestations filed on anyone's behalf.
- **Model-generated attack payloads** — deliberately refused; corpora are pinned
  so findings stay auditable and reproducible.
