# Foundation Model Map

## 1. Canonical models and responsibilities

| ID | Canonical file | Layer | Primary questions | Must not be used as |
|---|---|---|---|---|
| `HUM-V1` | `人类_V1.md` | Human/social interaction | Who acts; what they want, give, receive, control and risk; how cooperation, exchange, competition, coercion, organization, bargaining, power, narratives, fulfillment and exit shape continuity | A claim that all behavior is reducible to money or that every relationship is coercive |
| `ECO-V1` | `经济_V1.md` | Macroeconomic operation | What is produced; how value is distributed; where demand capacity comes from and how demand is realized; how debt, finance, utilization, profitability, investment, exit and adjustment interact | A GDP-only scorecard or an assumption that all capacity should exit whenever `K>D` |
| `IPE-V2.0` | `国际政治经济运行分析框架_V2.0.md` | International system | How national capabilities create cross-border dependencies; who controls rules and nodes; how leverage, counter-moves, financial networks, debt and costs shape international order | A repetition of the human and macro models, or a deterministic claim that dependency equals control |
| `GPES-V2.1` | `Good_political_and_economic_system_V2.1.md` | Institutional diagnosis/design | Whether wealth creation, effective demand, broad sharing, buffer preservation, loss recognition, orderly exit, oversight and correction are supported by workable institutions | A description of what an existing state necessarily does, or a universally proven institutional blueprint |

- 人类 V1: https://raw.githubusercontent.com/alphaeta/data/refs/heads/main/release%20copy/%E4%BA%BA%E7%B1%BB_V1.md
- 经济 V1: https://raw.githubusercontent.com/alphaeta/data/refs/heads/main/release%20copy/%E7%BB%8F%E6%B5%8E_V1.md
- 国际政治经济 V2.0: https://raw.githubusercontent.com/alphaeta/data/refs/heads/main/release%20copy/%E5%9B%BD%E9%99%85%E6%94%BF%E6%B2%BB%E7%BB%8F%E6%B5%8E%E8%BF%90%E8%A1%8C%E5%88%86%E6%9E%90%E6%A1%86%E6%9E%B6_V2.0.md
- 好的政治经济制度 V2.1: https://raw.githubusercontent.com/alphaeta/data/refs/heads/main/release%20copy/Good_political_and_economic_system_V2.1.md

## 2. Interfaces between models

```text
HUM-V1: actors, incentives, organization, exchange, power, participation and exit
    ↓ micro-behavior and organizational relationships
ECO-V1: production, distribution, demand, debt, returns and macro adjustment
    ↓ domestic imbalances and resource constraints
IPE-V2.0: national capability, dependencies, nodes, rules and international cost allocation
    ↕ institutional constraints, information, enforcement and correction
GPES-V2.1: diagnostic tests for the system's capacity to create, distribute, buffer, recognize losses and correct errors
```

The arrows are interfaces, not a claim that the models are one-way or exhaustive. `GPES-V2.1` can diagnose any of the other layers; it is not merely the last chronological stage.

## 3. Shared analytical vocabulary

Use these shared questions across layers:

- Actors: who can make choices and who is affected?
- Resources: what is scarce, controlled, financed, or transferable?
- Rules: which formal or informal rules allocate rights, costs, and access?
- Information: who observes, measures, withholds, or verifies facts?
- Time: what are the relevant delays, maturities, electoral cycles, investment horizons, and cash runways?
- Feedback: what amplifies or dampens the initial change?
- Distribution: who gains, who pays, who carries the liability, and who can leave?
- Correction: how are errors detected, challenged, acknowledged, and remedied?

## 4. Key distinctions to preserve

### Human model

- Self-interest can produce cooperation; do not assume it only produces conflict.
- Cooperation, exchange, competition, and coercion are distinct interaction modes and can coexist.
- Bargaining power is not the same as allocation authority.
- Formal organizational survival is not proof that participation remains substantively beneficial.
- Track the relationship among benefit recipients, cost bearers, decision-makers, liability holders, and exit-capable actors.

### Macroeconomic model

- Productive capacity `K`, potential output `Y*`, actual realized output/income `Y`, and demand `D` are different concepts.
- Demand capacity is not the same as demand realization.
- Investment supports current demand and can increase future capacity; compare future demand with future capacity.
- `ROIC > WACC` and `ROIC < WACC` have different investment implications, but public benefits and transition costs may complicate a purely firm-level exit decision.
- Debt rollover can change the timing and allocation of adjustment without automatically repairing the underlying return.
- Net exports can absorb some domestic capacity pressure, but the world aggregate cannot all run a net-export surplus simultaneously.
- Do not infer that every overcapacity segment should exit; identify function, externalities, and transition constraints.

### International model

- Dependency creates potential leverage only when the node is important, hard to replace, enforceable, and costly to bypass.
- Ownership is not identical to operational control; account for jurisdiction, governance, technology location, and supply-chain position.
- Value creation and value redistribution can occur together.
- Allies have their own incentives and constraints; coordination is conditional, not automatic.
- Domestic imbalances can shape external strategies and trade friction.

### Institutional model

- The model distinguishes descriptive mechanisms, normative principles, operational procedures, measures, and testable propositions.
- Preconditions and implementation capacity matter; where they are absent, narrow the scope of conclusions.
- A warning signal should trigger verification, not automatic punishment.
- Decision, data production, oversight, and final accountability should not be monopolized by the same actor.
- Correction mechanisms must themselves be constrained and reviewable.
- Treat buffers as observable and finite, not as an unlimited resource for delaying loss recognition.

## 5. Model version policy

Keep these canonical versions as the starting baseline unless the user supplies newer documents:

- `HUM-V1`
- `ECO-V1`
- `IPE-V2.0`
- `GPES-V2.1`

If a newer model version appears, compare it against the current baseline before use. Record the effective date, canonical URL, file hash if available, and change summary. Do not silently mix versions inside one analysis.
