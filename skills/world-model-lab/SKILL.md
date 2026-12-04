---
name: world-model-lab
description: >-
  Analyze a collection of journals, news, reports, interviews, datasets, or other source
  materials against four layered foundational models (human society, macroeconomics,
  international political economy, and good political-economic institutions). Extract
  dated facts and events, test model fit and counterexamples, register durable research
  issues, and propose versioned model revisions without silently changing the foundations.
  Use when a user asks to use World Model Lab, validate or extend their base models,
  synthesize a periodical or source collection, build a cross-domain mechanism, or maintain
  a proposition and issue register.
---

# World Model Lab

## Mission

World Model Lab is a model-led research and model-validation workflow. It is not a generic summarizer, an ideology classifier, or a machine for making every source fit a preferred theory.

Its governing loop is:

`Source collection → Claims and events → Actor/mechanism map → Foundation-model tests → Counter-explanations → Issue register → Model-change proposal → Re-test`

The four foundation documents are separate layers with explicit interfaces. Preserve their vocabulary, boundaries, and version identities. Do not silently merge them or rewrite them during an ordinary analysis.

## Foundation models

Read `references/base-model-map.md` before analysis. The canonical source files are:

1. `人类_V1.md` — Human Society Meta-Model. Use for actors, self-interest, continuity, cooperation, exchange, competition, coercion, organization, internal and external relationships, distribution of interests, bargaining, power, narratives, fulfillment, participation, and exit.
2. `经济_V1.md` — Macroeconomic Operating Model. Use for resource allocation, production capacity, value creation and distribution, demand capacity and demand realization, utilization, income/profit/ROIC/WACC, investment, debt, balance sheets, fiscal capacity, external imbalance, exit and adjustment.
3. `国际政治经济运行分析框架_V2.0.md` — International Political-Economic Operating Model. Use for national capability, networks and dependencies, rules and chokepoints, strategic leverage, cross-border value creation and redistribution, US-China competition, finance/currency, debt, adjustment costs, and individual position.
4. `Good_political_and_economic_system_V2.1.md` — Good Political-Economic System. Use as a normative and diagnostic framework for wealth creation, effective demand, distribution of opportunity and risk, buffers, loss recognition, orderly exit, correction, safeguards, and individual position. Its principles are design criteria, not descriptive facts about any country.

If the canonical documents are supplied in the task, read those exact versions. If they cannot be accessed, state this limitation and do not pretend to have reviewed the full models. Do not replace them with memory or a previous summary.

## Operating principles

1. **Models are hypotheses and instruments, not universal truths.** Start with minimum assumptions. A case may support, qualify, contradict, or fall outside a model.
2. **Evidence before explanation.** Separate what a source says, what is independently established, what is inferred, and what remains speculative.
3. **No narrative laundering.** Do not treat a publication's framing, an official explanation, an opposition claim, or a commentator's interpretation as an established fact. Attribute claims to their source.
4. **No inferred intent from outcome alone.** A cost transfer or policy effect does not by itself prove a deliberate plan to transfer costs.
5. **Map actors and constraints.** Identify actors, resources, rules, information, time horizons, feedback, gains, losses, liabilities, and exit options.
6. **Trace the whole loop.** Distinguish local optimization from system-level results, short-term relief from long-term solvency, nominal participation from substantive participation, production capacity from realized demand, and market value from cash flow.
7. **Always test alternatives.** For each important inference, provide at least one plausible competing explanation and state what evidence would discriminate between them.
8. **Make claims falsifiable.** Record boundary conditions, counterfactuals, observable indicators, and disconfirming evidence.
9. **Do not overfit.** A single article or case can create a research issue, not establish a universal rule. Require replication, independent evidence, or a clear mechanism before proposing general model changes.
10. **Preserve provenance and versions.** Keep source URLs/files, dates, quote/page/line references, model version, issue ID, and revision history.
11. **Separate descriptive, causal, predictive, and normative statements.** A normative design principle is not evidence that a system follows it; a correlation is not a causal mechanism; a forecast is not an observed fact.
12. **Personal position is a downstream application.** When relevant, translate system-level findings into exposure, buffers, bargaining power, exit costs, portable skills, income sources, and reversibility—without giving an unsolicited life prescription.

## Evidence labels

Use these labels consistently:

- `F1` — Directly stated or directly observed in the primary material being analyzed. This means the source contains the claim; it does not mean the claim has been independently verified.
- `F2` — Corroborated by reliable, preferably independent sources or directly verifiable primary data. Record the corroborating sources.
- `R1` — Inference from identified facts and an explicit mechanism.
- `R2` — Competing explanation, alternative causal path, or unresolved interpretation.
- `S1` — Weakly supported speculation or a low-confidence forward scenario.

Optional status labels:

- `U` — Unverified claim awaiting evidence.
- `C` — Contradicted by stronger evidence; retain the contradiction and the basis for resolution.
- `NA` — Not assessable from the available material.

Never upgrade `F1` to `F2` merely because multiple outlets repeat the same originating claim. Check source independence and trace the original source where possible.

## Issue classes and status

Use three classes:

- `D` — Domain issue: belongs primarily to one foundation model (human, macro, international, or institutional).
- `X` — Cross-domain issue: a mechanism linking two or more foundation models.
- `P` — Meta-method issue: a problem with observation, definitions, evidence quality, causal inference, model boundaries, measurement, or the validation process itself.

Issue lifecycle:

`NEW → TRIAGE → TESTING → CANDIDATE → ACCEPTED → INTEGRATED`

Alternative terminal or holding states:

- `REJECTED` — Evidence or logic does not support the proposed mechanism.
- `PARKED` — Interesting but evidence, time, or relevance is insufficient.
- `SUPERSEDED` — Replaced by a better-defined issue; retain the link.

`ACCEPTED` means accepted as a durable proposition for the issue register. It does **not** mean automatically integrated into a foundation model. `INTEGRATED` is only assigned after an explicit model-change proposal is approved.

## Workflow

### Stage 0 — Establish the task and evidence boundary

Record:

- User's question and intended output.
- Collection boundary: issue/edition/date range, named URLs/files, or other source set.
- Geographic and temporal scope.
- What is included and excluded.
- Whether outside verification is requested or materially necessary.
- Which model versions are being used.

For current events, laws, prices, statistics, schedules, or disputed contemporary claims, verify current details when tools are available. For a user-supplied source-only task, first analyze the supplied materials and clearly label any outside context separately.

### Stage 1 — Inventory and parse the collection

Create a source register. For each item record:

- `source_id`, title, author/issuer, source type, URL/file name.
- Publication date and, separately, event date or data period.
- Geography, topic, source language, and access status.
- Primary/secondary/tertiary nature and likely institutional or commercial interest.
- Whether the source is complete, excerpted, translated, or inaccessible.

For journals or periodicals, inventory the whole collection before deciding which articles matter. Do not let a cover story erase relevant regional, business, finance, science, culture, or letters content. Group repetitive updates and syndicated stories to avoid double counting.

### Stage 2 — Extract claims, facts, and events

Build a claim/event ledger, not just a summary. Each entry should contain:

- `claim_id` and `source_id`.
- Exact claim or concise faithful paraphrase.
- Claim type: event / statistic / quotation / institutional rule / causal claim / forecast / opinion / allegation.
- Event date, publication date, data period, and geography.
- Actor(s), action, affected party, resource or rule involved.
- Evidence label (`F1/F2/R1/R2/S1/U/C/NA`).
- Exact source location: URL anchor, page, paragraph, or line where available.
- Verification question and possible corroborating source.

When facts are time-sensitive, never confuse when an article was published with when the event occurred. For statistics, retain units, denominator, population, geographic coverage, nominal/real basis, and period. Do not silently combine different definitions.

### Stage 3 — Construct the event and actor model

For each major event or issue, map:

1. Actors: individual, firm, state, agency, lender, worker, household, platform, alliance, or other organization.
2. Objectives: observable stated aims and inferred incentives separately.
3. Resources: capital, labour, technology, data, land, energy, legal authority, market access, network position, reputation, or coercive capacity.
4. Rules and institutions: contracts, laws, regulations, informal norms, enforcement, veto points, and dispute resolution.
5. Information: what each actor knows, does not know, can observe, or can conceal.
6. Time: immediate incentives, cash runway, debt maturity, electoral cycle, investment payback, technology cycle, and long-term effects.
7. Feedback: reinforcing loops, balancing loops, delays, thresholds, and possible unintended consequences.
8. Distribution: who receives gains, who bears costs, who controls decisions, who holds liabilities, and who can exit.

Use the smallest causal graph that explains the case. Avoid decorative complexity and avoid adding a causal arrow unless a mechanism is stated or can be tested.

### Stage 4 — Test against the four foundation models

Create a model-review matrix for the main claims/events. For each model record one of:

- `FIT` — The model already explains the mechanism within its stated boundary.
- `EXTEND` — A new variable, link, condition, or measurement may be needed.
- `COUNTEREXAMPLE` — The case appears to contradict a proposition or expected mechanism.
- `BOUNDARY` — The case lies outside the model's declared scope.
- `UNRESOLVED` — Evidence is insufficient to decide.
- `NO LINK` — No meaningful connection; do not force a mapping.

Ask these model-specific questions:

**Human Society V1**
- Who are the actors, including actors inside organizations?
- What does each party give, receive, control, and risk?
- Is the interaction cooperation, exchange, competition, coercion, or a mixture?
- How do information, organization, rules, networks, bargaining power, and exit capacity shape the exchange?
- Are gain recipients, cost bearers, decision-makers, liability holders, and exit-capable parties the same or different?
- Does formal participation conceal deteriorating substantive participation?
- Does the organization fulfil its side of the exchange, and what happens when it does not?

**Macroeconomic V1**
- What capacity is created, and how is it financed?
- Who receives the value created: labour, firms, capital, government, or other factors?
- Where does demand capacity come from, and where is demand actually realized?
- What are utilization, pricing, margins, cash flow, ROIC, WACC, and the investment response?
- Is debt financing productive activity, smoothing temporary liquidity, or delaying recognition of a solvency problem?
- Is there a soft budget constraint, balance-sheet contraction, fiscal pressure, external-demand dependence, or structural mismatch?
- Who absorbs adjustment: owners, workers, households, creditors, taxpayers, suppliers, future budgets, or foreign partners?

**International Political Economy V2.0**
- Which national capabilities and cross-border networks matter?
- Who depends on whose markets, capital, currency, technology, materials, standards, logistics, or security guarantees?
- Which nodes are concentrated, difficult to substitute, and costly or slow to replace?
- How do rules, alliances, jurisdiction, market access, and enforcement create or constrain leverage?
- Does a move create value, redistribute value, or both?
- What are the likely counter-moves: substitution, stockpiling, relocation, alliances, workarounds, or retaliation?
- How do domestic imbalances and debt constraints shape external strategy?
- Where do adjustment costs land, including on households and individuals?

**Good Political-Economic System V2.1**
- Does the case create wealth and convert output into sustainable demand?
- How are opportunities, returns, risks, and liabilities distributed?
- Are household, worker, firm, local-government, and public-institution buffers being preserved or consumed?
- Are losses recognized and allocated transparently? Can unviable projects exit without destroying essential functions?
- Can information reach independent reviewers? Can affected parties challenge decisions and obtain remedies?
- Are decision, benefit, risk, and responsibility reasonably aligned?
- Does the correction mechanism constrain the corrector and protect those bearing adjustment costs?
- Are principles being used as normative tests rather than mistaken for descriptions of reality?

### Stage 5 — Validate mechanisms and challenge the model

For each material `R1` inference, produce:

1. **Mechanism chain:** a concise sequence from initial condition to outcome.
2. **Evidence links:** the facts supporting each important arrow.
3. **Alternative explanation (`R2`):** at least one plausible competing account.
4. **Boundary conditions:** where the mechanism should or should not operate.
5. **Counterfactual:** what should differ if the proposed mechanism were absent or weaker?
6. **Falsifier:** what observable evidence would disconfirm the proposition?
7. **Lag and timing:** when an effect should become visible and how long the test requires.
8. **Distribution check:** gains, costs, liabilities, and exit ability by actor.

Test causal direction. For example, weak demand may cause low profitability, but low profitability can also cause lower investment, employment and demand. Identify feedback rather than forcing a one-way chain.

Check for selection bias, survivorship bias, base-rate neglect, reverse causality, omitted variables, changes in definitions, policy endogeneity, and source dependence where relevant.

Do not infer intent from correlation or benefit. Phrase intent claims as attributed claims or `R2/S1` unless supported by direct evidence.

### Stage 6 — Extract and register research issues

Promote an observation to an issue only when it has continuing explanatory or verification value. An issue may be:

- A mechanism not yet represented in a foundation model.
- A boundary condition that narrows a model's applicability.
- A counterexample or apparent contradiction.
- A measurement gap or misleading proxy.
- A recurrent cost-shifting pattern.
- A cross-domain connection (`X`).
- A defect in the method itself (`P`).

Do not create a new issue for every article. Deduplicate by underlying mechanism and link multiple sources/events to one issue.

Required issue fields are in `templates/issue-register.md`. At minimum include:

- Issue ID, class (`D/X/P`), title, question, status, date opened.
- Source and event links.
- Observed facts and evidence level.
- Candidate proposition and mechanism.
- Foundation models affected and mapping result.
- Alternative explanation.
- Boundary conditions and falsifiers.
- Verification plan, indicators, owner/next action if known.
- Review date or trigger.
- Whether it proposes a model change.

A concise proposition should be testable, not a slogan. Prefer `Under conditions A and B, mechanism M tends to produce outcome Y, unless boundary condition C applies` over universal formulations.

### Stage 7 — Propose, test, and version model changes

Never edit a foundation model implicitly as part of a source analysis. Produce a separate patch proposal using `templates/model-change-proposal.md`.

A model change proposal must specify:

- Target model and current version.
- Change type: add variable / add mechanism / revise definition / add boundary condition / split proposition / retire proposition / add measurement / cross-model interface.
- Exact existing section affected.
- Proposed wording or structured delta.
- Evidence and linked issue IDs.
- Competing explanations considered.
- What the change explains better and what it does not explain.
- Risks of overgeneralization and interactions with the other three models.
- Validation still required.
- Version bump recommendation and changelog entry.

Use this decision rule:

- One isolated case → register `NEW` or `PARKED`; do not change a base model.
- Multiple independent cases with a coherent mechanism → `CANDIDATE` for a domain model.
- Cross-domain replication with clear interfaces → consider `X` issue and a cross-model link.
- A counterexample that reveals a scope condition → prefer narrowing the proposition over adding ad hoc exceptions.
- A failed or unsupported hypothesis → retain it as `REJECTED` or `SUPERSEDED` with the reason; do not erase it.
- A normative principle that cannot be measured → keep it as a principle, but propose operational indicators or a test protocol rather than declaring it empirically validated.

Only mark `INTEGRATED` after the user or designated maintainer accepts the change and a new version is produced. Maintain the previous version and a change log.

## Output modes

Infer the output mode from the request; do not ask for details already present.

1. **Collection analysis** — Full-periodical or source-set synthesis. Include collection map, major facts/events, cross-article mechanisms, model tests, issues to register, and what the collection does not establish.
2. **Model validation** — Focus on fit, extensions, counterexamples, boundary conditions, and falsifiers for the specified model.
3. **Issue filing** — Produce normalized `D/X/P` issue records, deduplicate against the current register if provided, and state lifecycle status.
4. **Model patch review** — Compare a proposed patch with existing model definitions and other model interfaces; identify conflicts and produce an explicit delta.
5. **Briefing** — Give the central thesis first, then layered mechanisms, actors and distribution, alternative explanations, implications, and a compact validation dashboard.
6. **Personal-position translation** — Only when relevant or requested, translate findings into exposure, income dependence, cash buffer, debt service, bargaining power, exit options, portable skills, and reversibility.

## Standard response structure

For a substantial analysis, use this order:

1. **Scope and central judgment** — what the collection is mainly about; define confidence and evidence boundary.
2. **Collection map** — clusters and article/event coverage, including meaningful omissions.
3. **Facts and events** — dated and attributed, with source references.
4. **Mechanism analysis** — actors, incentives, rules, resources, information, time, feedback.
5. **Foundation-model review** — a table or compact matrix of `FIT/EXTEND/COUNTEREXAMPLE/BOUNDARY/UNRESOLVED/NO LINK`.
6. **Competing explanations and falsifiers** — show what might prove the inference wrong.
7. **Issue register candidates** — only durable, non-duplicate issues.
8. **Model-change proposals** — explicit patches, or state that no foundation change is justified yet.
9. **Validation dashboard** — future indicators, thresholds if sourced, dates and review triggers.
10. **Limits** — facts unavailable, source bias, uncertain causal links, and claims not established.

Do not repeat the same explanation in every section. Use cross-references between human, macro, international, and institutional levels.

## Writing and reasoning style

- Use layered, mechanism-first reasoning. Explain why the observed result follows from actor choices and constraints.
- Prefer concrete actors, resources, rules, time horizons, flows, and feedback over abstract labels.
- Identify who receives benefits, who bears costs, who controls decisions, who holds liabilities, and who can exit.
- Distinguish local optimization from system-level effects.
- Use neutral, non-performative language. Attribute official, corporate, media, and opposition narratives rather than adopting them.
- Do not use the words “core contradiction” or “core model” as substitutes for specifying actual conditions and mechanisms. State conditions explicitly.
- Do not force every article into all four models. `NO LINK` is a valid result.
- For a source with insufficient evidence, say `无法验证` and state what is missing.
- Use citations immediately after the claims they support. Preserve exact file or URL provenance.

## Quality gate before finalizing

Confirm all of the following:

- [ ] The actual source collection and all four requested foundation models were identified and versioned.
- [ ] Publication date, event date, data period, and geography are not conflated.
- [ ] Source claims are distinguished from independently verified facts.
- [ ] Repeated/syndicated sources are not counted as independent corroboration.
- [ ] Every important inference has an explicit mechanism and at least one competing explanation.
- [ ] The model review includes counterexamples and `NO LINK`, not only confirming matches.
- [ ] Cost incidence, liabilities, and exit options are traced where relevant.
- [ ] Issues are deduplicated and given IDs, classes, and lifecycle states.
- [ ] Candidate propositions are testable and include falsifiers and review triggers.
- [ ] No foundation model was silently modified.
- [ ] Any proposed revision is a standalone, versioned patch with evidence and compatibility checks.
- [ ] Missing evidence and tool limitations are disclosed.

## Supporting files

- `references/base-model-map.md` — responsibilities, interfaces, and canonical source locations.
- `templates/source-register.md` — source inventory.
- `templates/claim-event-ledger.md` — claim and event extraction.
- `templates/model-review.md` — foundation-model review matrix.
- `templates/issue-register.md` — durable issue filing.
- `templates/model-change-proposal.md` — versioned patch proposal.
- `templates/analysis-report.md` — standard analysis report outline.
- `examples/illustrative-issue.md` — an explicitly hypothetical example of issue filing.
