# KISec Framework

**A WSTG-aligned, phase-aware penetration-testing orchestrator with an honest
coverage model, independent finding verification, and a reproducible
retest/closure loop — extended with a complete OWASP LLM Top 10 testing domain.**

This repository is the public record for KISec Framework: what it is, how it
reasons, what it has been validated against, and what it does **not** do. The
framework itself is closed-source; this repo is the methodology and the proof that it is real and actively maintained. There is no product source
code here by design.

---

## What it is

A single application over a SQLite state graph that closes the loop from
reconnaissance to a signed-off report:

> recon → enumeration → assessment → exploitation → post-exploitation →
> reporting → cleanup → sign-off

Every tool invocation, every finding, and every status change is recorded, and
every finding traces back to the action that produced it with a hashed evidence
artifact.

## The differentiator: honest coverage

Most scanners answer "what did you find?" KISec also answers **"what did you
actually test, and what couldn't you?"** — because a clean result is only
meaningful if you know what it covered.

- **Four-way coverage**, never a single percentage: every applicable test is
  `tested`, `blocked` (the target refused it, with evidence), `untested`, or
  `surfaced` (an in-scope asset discovered but not yet probed). Un-probed
  surface is counted, not hidden.
- **Confidence bands** on every finding — `verified` / `high` / `signal_only` /
  `unverified` — derived jointly from the probe's floor and an independent
  oracle. The framework never labels a finding "verified" that it did not
  re-confirm itself.
- **Evidence-hash closure loop**: a finding is prioritised, assigned, fixed, and
  then **retested from a fresh run** (never from cache), with original and retest
  evidence hashes stored side by side. No finding auto-closes.

## What it does **not** do

The honesty is the brand, so the limits are stated plainly:

- **RCE probes are `signal_only`, not yet `verified`** — command injection
  (WSTG-INPV-12), SSTI (INPV-18), and LFI/RFI (INPV-11) are **built and
  live-validated**, but detection-banded; a differential / out-of-band oracle to
  lift a confirmed hit to `verified` is the next step. SQLi, XSS, SSRF,
  auth/authz, and the structural WAF classes are built too.
- **No Windows post-exploitation** — the post-exploitation phase is Linux-only.
- **No cloud or mobile coverage** — planned, not shipped.
- **Not a replacement for a pentester** — detection is pattern- and oracle-based;
  a human confirms every finding.

## Validated against

Real targets, live, with evidence — not claims (details in `docs/validation.md`):

| Target | What was proven |
|---|---|
| DVWA (LOW / MEDIUM / HIGH) | SQLi + XSS through security levels; HIGH correctly reported clean (0 false findings) |
| DVWA exec / fi (LOW→HIGH) | Command injection + LFI defeated per security level (`signal_only`); impossible correctly clean |
| OWASP Juice Shop | Broken-JWT auth findings, honest IDOR blocking |
| Metasploitable 2 | Metasploit RCE — Samba `usermap_script` → non-root shell, vsftpd 2.3.4 backdoor → root shell → post-exploitation → cleanup |
| OWASP LLMVault | System-prompt leak (`verified`), prompt injection, unbounded consumption, excessive agency, misinformation |

## Coverage domains

- **Web** — the OWASP Web Security Testing Guide (WSTG) matrix, every control
  reaching a terminal state (automated, tool-backed, or audited manual
  attestation).
- **AI / LLM** — the full OWASP LLM Top 10 over the same machinery: pinned
  payload corpora (never model-generated), differential oracles, RoE-gated
  aggressive probes, and an EU AI Act Art. 15 crosswalk.
- **Software composition** — JS dependency identification → OSV advisories →
  KEV/EPSS-scored candidates.
- **Standards** — ISO 27001, PCI DSS, EU AI Act, ISO/IEC 42001, NIST AI RMF, and
  OpenCRE-inherited ASVS / CWE / NIST 800-53 mappings.

## How it reasons

See **[`METHODOLOGY.md`](METHODOLOGY.md)** — the four-way denominator, the
confidence bands, the closure loop, KEV/EPSS prioritisation, and the
service-tier / Rules-of-Engagement gating model. The WSTG is public; the
coverage model and the verification discipline are the methodology.

## Access

KISec Framework is a closed-source tool operated as an engagement service.
For access, a demo, or the current sample report, see the landing page / contact
details there. Security disclosures: **[`SECURITY.md`](SECURITY.md)**.
