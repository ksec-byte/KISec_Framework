# Architecture (high level)

A deliberately high-level view: inputs, the phase pipeline, verification, evidence,
and the report. It describes the shape of the system, not its implementation.

## The spine: a state graph

Everything is a node or an edge in a persistent state graph: engagements, assets
(hosts, services, URLs, endpoints, LLM endpoints, models, dependency components,
CVE candidates…), actions, findings, and the finding/matrix history. Because state
is a graph rather than a log, every finding can be traced to the action that
produced it, and every action to the asset it targeted.

```
inputs ─▶ recon/enum ─▶ assessment ─▶ exploitation ─▶ post-ex ─▶ report ─▶ cleanup ─▶ sign-off
             │               │              │                          ▲
             ▼               ▼              ▼                          │
          assets        findings +      sessions /                 evidence
                         oracle         extraction                  (hashed)
```

## Inputs

Targets are seeded as assets with a Rules-of-Engagement envelope (scope, safety
ceiling, authorisations). Attack surface grows during the engagement: crawling,
OpenAPI/Swagger specs, and browser-exported HAR all materialise real routes as
endpoint assets, so probes test what exists rather than guesses.

## The phase pipeline

Work moves through nine phases with advance preconditions. Each probe is a plugin
that declares which asset kinds it consumes, the phases it belongs to, its safety
class, and any authorisation it requires. A dispatcher selects applicable probes,
checks the gates (scope, phase, Rules of Engagement), runs the probe, and records
the result — the same path whether invoked from the CLI or the UI.

## Verification (the oracle layer)

A probe's raw output is a claim. Before a finding is trusted, an independent oracle
re-confirms it — re-parsing the same evidence, re-executing the key step, or
checking an out-of-band callback against the token issued for that action. The
oracle's verdict, combined with the probe's declared floor, sets the finding's
confidence band. Failure clamps the finding down; it never silently promotes.

## Evidence

Every action writes a hashed evidence artifact, linked to the action and the
finding. This is what makes the closure loop reproducible: a retest produces its
own evidence, and the report presents original and retest hashes as a pair.

## Coverage and compliance

Applicable (control × asset) pairs form the WSTG matrix, each resolving to one of
the four coverage states. Findings and their controls inherit standards mappings
(ISO 27001, PCI DSS, EU AI Act, and OpenCRE-derived ASVS / CWE / NIST 800-53), so
the same evidence feeds both the technical matrix and the compliance view.

## Reporting

The report consolidates findings, coverage, prioritisation, and remediation into a
single deliverable, gated by a structural linter before sign-off. The report is an
evidence supplement — it shows what was tested, what was blocked, what was found,
and at what confidence — never a claim the evidence does not support.
