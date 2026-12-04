# Research Issue Register

## Naming convention

`{CLASS}-{DOMAIN}-{YEAR}-{NUMBER}`

Examples: `D-HUM-2026-001`, `D-ECO-2026-002`, `D-IPE-2026-003`, `D-GPES-2026-004`, `X-2026-001`, `P-2026-001`.

Use `D` for one domain, `X` for cross-domain, and `P` for meta-method. Do not encode a conclusion into the ID.

## Issue record

### {issue_id} — {short neutral title}

- **Class:** D / X / P
- **Status:** NEW / TRIAGE / TESTING / CANDIDATE / ACCEPTED / INTEGRATED / REJECTED / PARKED / SUPERSEDED
- **Opened:** YYYY-MM-DD
- **Last reviewed:** YYYY-MM-DD
- **Source IDs / claim IDs:**
- **Affected foundation models and versions:**
- **Related issue IDs:**

**Research question**

What recurring mechanism, boundary, counterexample, or measurement problem needs to be resolved?

**Observation (facts only)**

- [F1/F2] ...

**Candidate proposition**

> Under [conditions], [mechanism] tends to produce [outcome], unless [boundary condition].

**Mechanism chain (`R1`)**

1. 
2. 
3. 

**Alternative explanation (`R2`)**

- 

**What would falsify it?**

- 

**Boundary conditions**

- 

**Indicators / verification plan**

| indicator | operational definition | source | frequency | expected direction or threshold | caveat |
|---|---|---|---|---|---|
|  |  |  |  |  |  |

**Model mapping**

- Existing sections that already cover it:
- What is genuinely new:
- FIT / EXTEND / COUNTEREXAMPLE / BOUNDARY / UNRESOLVED:

**Decision and next review**

- Current decision:
- Reason:
- Next action:
- Review date or trigger:
- Model patch needed: yes / no / undecided

## Deduplication rule

Before opening a new issue, search existing issue titles, propositions, mechanisms, and related claim IDs. If the underlying mechanism is the same, append the new evidence to the existing issue and record whether it strengthens, narrows, or contradicts the proposition. Create a child issue only when it tests a genuinely distinct condition or mechanism.
