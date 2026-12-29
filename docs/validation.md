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
| **OWASP Juice Shop** | Broken JWT (target defect) | Authz findings, cleartext login, default creds, a critical memory leak; 43 IDOR candidates **honestly blocked** rather than fabricated |
| **Metasploitable 2** | Anonymous FTP, Samba 3.0.20 | Anonymous FTP accepted; **Samba `usermap_script` RCE → root shell via Metasploit**; post-exploitation enumeration; cleanup validated end to end |

The DVWA HIGH result is the one that matters most: a correct clean on a defended
configuration, with the coverage model showing *what* was tested to earn it.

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
- The RCE probe classes (command injection, SSTI, LFI/RFI) are **not built**, so
  there is nothing to validate there yet.
