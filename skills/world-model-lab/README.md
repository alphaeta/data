# world-model-lab

A reusable model-led research skill for testing four foundation models against a collection of source materials and maintaining a versioned issue/model-change pipeline.

## Install / use

Copy the `world-model-lab` directory into the skills directory used by your agent runtime. The runtime should discover `SKILL.md` as the skill entrypoint. Keep the `references/`, `templates/`, and `examples/` directories alongside it.

When invoking the skill, provide:

1. The source collection (files, URLs, links, or a named journal/period).
2. The research question or the instruction to map the whole collection.
3. The four foundation model files or their canonical URLs.
4. Existing issue register and current model versions, if maintained.

## Foundation source files

- 人类 V1: https://raw.githubusercontent.com/alphaeta/data/refs/heads/main/release%20copy/%E4%BA%BA%E7%B1%BB_V1.md
- 经济 V1: https://raw.githubusercontent.com/alphaeta/data/refs/heads/main/release%20copy/%E7%BB%8F%E6%B5%8E_V1.md
- 国际政治经济 V2.0: https://raw.githubusercontent.com/alphaeta/data/refs/heads/main/release%20copy/%E5%9B%BD%E9%99%85%E6%94%BF%E6%B2%BB%E7%BB%8F%E6%B5%8E%E8%BF%90%E8%A1%8C%E5%88%86%E6%9E%90%E6%A1%86%E6%9E%B6_V2.0.md
- 好的政治经济制度 V2.1: https://raw.githubusercontent.com/alphaeta/data/refs/heads/main/release%20copy/Good_political_and_economic_system_V2.1.md

The four base files are external sources of truth. This package summarizes their scope for routing but does not embed or replace them. Always read the canonical files supplied by the user or fetch the exact URLs before a full model review.

## Main workflow

`Sources → Source Register → Claim/Event Ledger → Actor & Mechanism Map → Model Review → Issue Register → Patch Proposal → Versioned Integration`

## Important safeguard

A source analysis may create or update issue records. It must not silently alter any foundation model. Model integration requires an explicit patch, validation, approval, and changelog.
