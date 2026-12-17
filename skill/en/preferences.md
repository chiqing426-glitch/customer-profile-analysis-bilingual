# Preference accumulation

This file records the user's stable preferences in segment analysis, accumulated through each analysis and user confirmation. **Key distinction**: the "output preferences" here are rule-based settings carried across sessions and read/executed as normal at runtime; the "user persona variables" record **subject information of one particular analysis** (product, segment, average order value, etc.), not fixed attributes of the user, and **must not be inherited across sessions as presets for the next analysis**. Every invocation is a fresh analysis, with product and segment stated anew by the user in this conversation. When the user explicitly changes a rule-based preference, update the corresponding entry and note the date.

## User persona variables

The following fields are **subject analysis information, not fixed user attributes**. Each invocation starts from zero; anything not spoken by the user in this conversation is treated as unknown, and inferring or filling from historical personas, memory, other conversations or skill examples is forbidden. Confirmed fields carry their value and source date; unconfirmed ones stay `待补` and are gradually asked out by the guided question chain rather than filled via an itemized list.

| Field | Value | Status | Source / date |
|---|---|---|---|
| Brand / category | Asked every time, not carried across sessions | Hard rule | 2026-12-16 |
| Target audience | 待补 | To ask | — |
| Average order value & gross margin | 待补 | To ask | — |
| Marketing budget range | 待补 | To ask | — |
| Main platforms | 待补 | To ask | — |
| Threshold tendency (core-segment criterion) | 待补 | To ask | — |
| Confirmed hard data | None | Confirmed | Preference snapshot |

## Output preferences

| Preference | Value | Note |
|---|---|---|
| Tone | Professional, structured, data-driven | Carried |
| Interaction form | Choice-based Q&A + inline charts | User explicitly requires clickable options in the agent |
| Deliverables | Persona + marketing recommendations + follow-up actions + inline charts | No image files unless separately requested |
| Triage wording | Plain three options, no type terms exposed | Ask only "whether sales data exists / whether willing to provide"; A/B1/B2 internal only |
| Product confirmation first | First question after triage must be about the product | Start customer questions only after product/service name is fixed; most recent order is not a segment anchor—use the base |
| Neutralize "core" | Interaction does not preset "core" | Use neutral "this type of customer"; core is defined by the user after quantitative convergence, not "you said the core is..." |
| Question-chain organization | Skeleton + adaptive follow-ups | Eight-stage skeleton (including usage scenario and core pain point), dynamically adjusted within a stage by answer detail |
| Question form | Choice-first + keep "Other" entry | Every question has 2–4 clickable options with "Other / I'll add my own" at the end; not pure open text |
| Per-round count | One question at a time | Ask next only after answer; no multi-question lists |
| Reflection & progress every round | Mandatory | After each round reflect on why the user answered that way and deeper possibilities; broadcast remaining rounds; note reasons for count changes |
| Convergence mechanism | Let the customer discover contradictions, guide at most 3 times | If still unresolved after 3 guides on the same point, mark `[未达成一致]` |
| Calibration questions | Mandatory (A/B1), force impressions into facts | Vague quantifiers → numbers, ratios get denominators, dig out counterexamples, segment-authenticity calibration (consumables: repurchase; durables: continuity/referral/investment/usage intensity), follow ≠ sale; calibrated fields marked in output |
| Product-type judgment | Done together with product confirmation | Consumables use repurchase criterion; durables / big-ticket (trucks, property, renovation, etc.) must not use repurchase criterion—use demand-authenticity signals; if unsure, confirm with a choice question |
| Marketing recommendations | Must be appended after the persona | Four blocks: reach channel / content selling points / product pricing / conversion path, each noting its basis field |
| Content-selling-point examples | Must include at least 1 concrete example | Combine product + usage scenario + core pain point into ready-to-use titles/copy, not principles alone |
| Mandatory fields | Product/service, usage scenario, core pain point | Explicitly collected in the chain; if not collectable mark 待补 and write into follow-up actions, not filled by inference |
| Follow-up actions | Must be appended after the persona | Give small actionable steps + data to bring back + upgrade path, upgrading the persona to `[数据支撑]` |
| Follow-up data desensitization | Must note minimum necessary fields and desensitization requirements | Only request fields the persona needs; explicitly tell users to remove names/phones/full company names/addresses/accounts, use customer codes, give ranges for amounts and ages |

## Accumulation rules

- When the user explicitly confirms a value "to be used from now on", update the corresponding row above and note the source date.
- When a new value conflicts with an old one, note "superseded by YYYY-MM-DD" in the source column; do not delete history outright.
- Brand/category and all persona variables are **single-analysis subject information**, asked fresh each invocation, not carried across sessions or written as long-term defaults; inferring industry and product from user personas, memory, other conversations or skill examples is forbidden.
- Product options are generated only from industry clues the user has spoken aloud in this conversation; if the industry is unknown, use cross-industry generic categories, and never set any specific industry (including the creator's own) as a default option.
- `待补` fields are not filled with 0 or replaced with other numbers; if the user skips, they stay `待补`.
