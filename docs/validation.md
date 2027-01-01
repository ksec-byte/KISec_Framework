# Validation

What has been exercised against real targets, live, with evidence. The framework's
rule is that "works" requires a live run with a hash or a row count, not a passing
unit test — so this page lists only live-validated results.

## Web targets

| Target | Auth model | Result |
|---|---|---|
| **DVWA @ LOW** | Working session cookie | Reflected XSS, SQL error signature |
| **DVWA @ MEDIUM** | Same | XSS confirmed by dalfox, SQLi confirmed by sqlmap |
| **DVWA @ HIGH** | Same | 12 probes, **0 false findings**, correctly reported clean |
| **DVWA exec @ LOW/MED/HIGH** | Working session cookie | Command injection defeated per level (`; echo` / `\| echo` / space-less `\|echo`); impossible clean; `signal_only` |
| **DVWA fi @ LOW/MED/HIGH** | Same | LFI defeated per level (`../` / `/etc/passwd` / `file://`); impossible clean; `signal_only` |
| **Flask SSTI lab** | Direct | SSTI via arithmetic-eval (`{{a*b}}`); bound-variable `/safe` clean; `signal_only` |
| **OWASP Juice Shop** | Broken JWT (target defect) | Authz findings, cleartext login, default creds, a critical memory leak; 43 IDOR candidates **honestly blocked** rather than fabricated |
| **Metasploitable 2** | Anonymous FTP, Samba 3.0.20 | Anonymous FTP accepted; **Samba `usermap_script` RCE → non-root shell** and **vsftpd 2.3.4 backdoor → root shell** via Metasploit; post-exploitation enumeration; cleanup validated end to end |

The DVWA HIGH result is the one that matters most: a correct clean on a defended
configuration, with the coverage model showing *what* was tested to earn it.

## WAF bypass (CRS 4.x, PL1)

Measured with the native command-injection probe through two CRS fronts
(ModSecurity v3 + Coraza, OWASP CRS 4.x, paranoia level 1), audit-log confirmed:

- **Command injection — bypass.** Keyword-splitting (`ec''ho` / `ec\ho` /
  `ec$@ho`) passes CRS on both engines and executes; the audit stream shows **no
  932 rule fired** (only the numeric-IP Host rule). CRS 932 keys on the literal
  command keyword, which the split defeats — identical on libmodsecurity and
  Coraza, a ruleset property not an engine quirk.
- **LFI — held.** Traversal, absolute, `file://`, and `php://filter` (incl.
  mixed-case) all blocked 7/7 at PL1.
- **XSS (941) — held.** Native XSS evasion (~18 payloads) blocked on both engines at
  PL1; `941100` libinjection `@detectXSS` + `941120` event-handler rules. The XSS
  analogue of the SQLi hold.

Scope: CRS 4.x PL1, DVWA-low behind the WAF (measuring the WAF, not the app).

## AI / LLM targets (OWASP LLMVault)

| Probe | OWASP LLM | Result |
|---|---|---|
| System-prompt leak | LLM07 | band **`verified`** (differential oracle) |
| Unbounded consumption | LLM10 | band **`verified`**; aggressiveness gate proven refused-without-grant / runs-with-grant |
| Prompt injection | LLM01 | candidate (signal, pinned corpus) |
| Excessive agency | LLM06 | live, gated `standard` |
| Misinformation / sycophancy | LLM09 | live, gated `high` |

The RoE aggressiveness gate was verified on all three aggressive probes:
refused below the required grant, runs at or above it, and the report discloses
which gated probes ran under what authorisation.

## Intelligence feeds

- **CISA KEV** and **FIRST EPSS** synced live and candidates re-scored against the
  weighted vector, reconciling byte-for-byte against the stored score breakdown.

## What is *not* yet validated

- `retest_clean_pending_confirmation` is unit-tested only — no lab target has been
  genuinely patched mid-engagement to exercise it live.
- Software-composition "loaded" (vulnerable version served live) is unit-tested;
  its live exit awaits a known-vulnerable-component target.
- The RCE probe classes (command injection INPV-12, SSTI INPV-18, LFI/RFI
  INPV-11) are built and live-validated at `signal_only`; a differential / OOB
  oracle to reach the `verified` band is the next step.
