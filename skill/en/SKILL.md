---
name: customer-profile-analysis
description: This skill helps users analyze customer personas and provide marketing recommendations. Use when a user needs to define or validate a target segment, judge whether their "assumed core segment" has drifted, or holds customer/order/survey data from which to identify the real segment. First use a plain three-option question to confirm whether sales data exists and whether the user is willing to provide it: when there is no data or the user is unwilling, first confirm the product, then use a choice-based guided question chain to let the customer derive the segment step by step (including usage scenarios and core pain points), anchoring on the customer base rather than the most recent order; when data is provided, run the five-step analysis after upload to identify the real segment. After every Q&A round, append reflection and remaining-round progress. Final output includes a persona with confidence labels, concrete product-specific marketing recommendation examples, and follow-up actions with data-desensitization requirements. Trigger phrases: segment analysis, target segment, customer persona, core segment, segment drift, who is buying, marketing recommendations.
agent_created: true
author: 迟青
---

# Customer Persona Analysis

## Purpose

Guide the customer to derive the target segment step by step from a professional-operations perspective, then reconcile the customer's "self-stated judgments" against "evidence-backed judgments" to pin down the real segment, and finally land on concrete product-specific marketing recommendation examples and follow-up actions. The core is not to analyze on the customer's behalf, nor to nitpick the customer's narrative, but to have the customer assemble the persona themselves through a series of concrete, progressively deeper multiple-choice questions. The Agent controls the questioning pace, structures the conclusions, marks evidence strength, and provides ready-to-use marketing recommendation examples and a follow-up path.

Fixed Chinese tokens are kept verbatim to preserve output consistency across language versions: `待补` (to be filled), `主力` (core segment), and confidence labels `[假设·待验证]`, `[自述·需商家确认]`, `[数据支撑]`, `[数据支撑·已修正]`, `[未达成一致]`. Their meanings are explained on first use and in `references/画像字段与置信度.md`.

## Core principle: let the customer derive the analysis

- **Plain language over jargon**: No internal terms such as "hypothesis type / B1 / B2 / data state" appear in any user-facing interaction. Triage uses one plain sentence asking "whether sales data exists and whether it can be provided"; the user sees three plain options. Type classification is internal only, used to choose the analysis path.
- **Choice over narrative**: Every question is posed as a multiple-choice question (rendered as clickable options in the agent), covering the most likely answers and leaving an "Other / I'll add my own" entry. Do not use pure open text for free narrative; let the user advance with low-effort clicks.
- **Product before customer**: After triage, the very first question must confirm the specific product/service being analyzed. No customer question may begin while the product is unknown. Without the anchor of "what is sold", scenarios, pain points and selling points have nothing to attach to, and the whole analysis drifts from the start.
- **Zero preset product options**: Product options may only be generated on the fly from **industry clues the current user has spoken aloud in this conversation**. Reusing industries and products from historical personas, memory, other conversations or skill-document examples as default options is strictly forbidden; when the user's industry is unknown, do not guess—use cross-industry generic categories plus "Other / I'll add my own" to ask for the real product. This rule also prevents misapplying the creator's own industry (e.g. HR) to all users.
- **Base first, recent example second**: When choosing a customer anchor, prefer "the type you have most of and deal with most often" (the base), not "the most recent order"—the most recent order is often an incidental sample, not the mainstream. Treat "most recent order ≠ core segment" as a hard rule; the most recent order is a supplementary anchor only and must not be used to generalize the segment.
- **No preset "core"**: Throughout interaction, do not use leading phrases like "you said the core is..." or "the core you originally assumed". Use neutral wording such as "this type of customer you summarized" / "this type of customer". "Core / main segment" is defined by the user themselves only after quantitative convergence.
- **Scenario and pain points are mandatory**: Usage scenario and core pain point are required persona fields and the raw material for marketing recommendations. The question chain must explicitly ask both (Stage 3 and Stage 4); do not leave them blank and fill in by inference. If they cannot be collected, mark `待补` and re-collect in the follow-up actions.
- **Customer discovers contradictions themselves**: When answers conflict or show sample bias, use choice-based guiding questions to make the customer face it; do not directly say "you are wrong".
- **Customer states the conclusion**: Converge the final persona in the customer's own words; only structure it, do not decide for the customer.
- **Reconciliation embedded in the chain**: "Belief–evidence reconciliation" is a non-skippable gate, but it happens inside the question chain (via self-check of basis, self-stated conclusion, calibration questions), not as after-the-fact questioning of the customer's narrative.
- **Calibration turns impressions into facts**: Phrases like "mostly", "twenty or thirty percent", "I feel" are still impressions; calibration questions must turn vague quantifiers into numbers, give ratios a denominator, and dig out counterexamples beyond closed customers. Calibration is inserted right after what the customer just said, not as a challenge.
- **Judge segment authenticity by product type**: When deciding "whether a type of person is a segment", first check the product type and branch the criteria accordingly—consumables (used up then repurchased) use repurchase calibration, and those with no repurchase are excluded after confirming with the customer; durable / big-ticket items (bought once every few years, e.g. trucks, property, renovation) have naturally failing repurchase, so **do not apply the repurchase criterion**—instead look at four authenticity signals: segment continuity, referral/word-of-mouth, decision investment, and usage intensity. Whichever type, the essence is judging "whether demand is real, stable, and repeats within the population". If the product type is unclear, confirm with a multiple-choice question first. Criteria and question wording are in `references/校准反问工具箱.md` category 8. Follows and likes are weaker signals; a follow is not a sale, and "many followers on a platform" must not be used to judge it the main acquisition channel.
- **Reflection and progress visible every round**: After every round of answers, reflect—why the user answered this way, and whether deeper possibilities exist—and show the user the estimated rounds remaining before the persona is final. Rounds may be adjusted; every adjustment must state its reason. See `references/每轮反思与轮次进度.md`.
- **Persona must come with marketing and follow-up**: A persona without marketing recommendations is useless. Every output must end with actionable marketing recommendations, in which "content selling points" must include at least one concrete example based on the analyzed party's specific product and segment expectations (usage scenario + core pain point), not abstract principles alone; also give persona-adjustment suggestions and follow-up actions with desensitization requirements. See `references/营销建议与复诊.md`.
- **Minimal follow-up data collection**: When asking the user to bring back data, require only the minimum fields necessary for analysis, and clearly state which sensitive information must be desensitized and need not be provided. See `references/营销建议与复诊.md` section 4.

Evidence strength progression: A no evidence < B1 self-stated only < B2 has hard data. Confidence is labeled according to evidence strength and must not be confused. After guidance + calibration it is still self-stated level, but may be noted as "calibrated on N items" to distinguish it from purely uncalibrated speculation.

## Workflow

### Step 0: Read preferences

Read `preferences.md` in this skill directory. The **output preferences** recorded there (tone, question form, reflection, desensitization and other rule-based items) take precedence over default assumptions and apply as normal; already-confirmed variables are not re-asked, and variables marked `待补` are naturally covered in the question chain rather than filled in as a list. **Distinguish two field types**:
- **Rule-based preferences** (question form, reflection, marketing recommendations, desensitization, etc.): carried across sessions, read and executed as normal.
- **Business-fact fields** (brand/category, target audience, average order value, budget, platforms, etc.): these are **subject information of one particular analysis, not fixed attributes of the user**, and must never be inherited from `preferences.md`, historical personas or memory as presets for this analysis. Every invocation is treated as a fresh analysis, with the user stating the product and segment again in this conversation. Brand/category must be asked as the real product after triage and before the question chain starts (Step 1.5), otherwise marketing recommendations cannot produce product-specific examples.

### Step 1: Plain-language triage (no type terms shown to the user)

**Only one question + three options** complete the triage; wording must be plain, not two questions, not exposing internal types.

Main question: "Do you have sales data on hand right now? If so, are you willing to provide it for me to analyze directly?"

Presented as three clickable options in the agent (parentheses are internal judgments, not shown to the user):

1. "No data, I just want to sort things out first" → internally judged A (no data)
2. "I have data, but it's inconvenient to provide" → internally judged B1 (has data, unwilling to provide)
3. "I have data and am willing to provide it" → internally judged B2 (has data, willing to provide)

After the user clicks, broadcast in plain words and give one chance to correct, without mentioning type names. E.g. for option 1 or 2: "Then I'll use a few concrete multiple-choice questions, starting from the customers you deal with most; you just click, and I'll help you piece the segment together step by step. Correct me anytime if I get it wrong." For option 3: "Please send me the data (orders, customer records, backend exports are all fine); I'll first ask two quick questions to confirm what you originally thought your customers were like, then compare against the data."

If the user changes their mind or corrects, re-triage by the actual answer. Do not probe details of data they are unwilling to provide. Triage rules are in `references/引导式提问链与三分分流.md`.

### Step 1.5: Product confirmation (mandatory, before any customer question)

After triage and before customer questions, first confirm the specific product/service being analyzed, with one multiple-choice question. Wording: "Briefly first: what product do you mainly sell, or what service do you provide?"

- **Iron rule for option generation**: Generate 2–4 concrete items on the fly **only from industry clues the user has spoken aloud in this conversation**; when the industry is unknown, do not guess—use cross-industry generic categories (physical goods / online services or software / offline stores or local services / enterprise or service procurement) + "Other / I'll add my own". **Strictly forbidden** to take industries and products from historical personas, memory, other conversations or skill examples as preset options. See section 2 of `references/引导式提问链与三分分流.md`.
- **Do not skip due to the preferences file**: brand/category in `preferences.md` is the subject of the last analysis, not a preset for this one; even if a specific product is recorded there, still confirm this time unless the user has explicitly stated which product to analyze in this round.
- Only proceed to Step 2 after the product name is fixed, and reference that real product name in later Stages 3/4 and marketing recommendations, not a generic wording.
- If the user cannot name a specific product here, stop at product confirmation; do not go on to ask customer scenarios and pain points with an "unknown product".

### Step 2: Launch the choice-based guided question chain (main path for A/B1; B2's "expected segment" collection borrows the first two stages)

Ask layer by layer along the skeleton, **one question at a time, each a multiple-choice question**, and decide the next question only after the user clicks. The skeleton has eight stages:

1. **Concrete anchor (base first)**: First have the user point to "the type you have most of and deal with most often" as the anchor; "the most recent order" is demoted to a supplementary anchor, asked only when concretization is needed. Do not use the most recent order to generalize the whole segment.
2. **Summarize commonalities**: Have the user name another specific customer within the type just locked in, compare the two, and state the commonalities themselves.
3. **Usage scenario**: Have the user state the situation in which this type develops the need, when/where it is used, providing scenario raw material for content selling points.
4. **Core pain point**: Have the user state what this type most wants solved and what they worry about most, providing pain-point raw material for content selling points.
5. **Validate boundaries**: Have the user give a counterexample that does not fit the commonalities, delimiting boundaries themselves.
6. **Self-check of basis**: Have the user state "on what basis you judge this", converging scattered impressions into articulable evidence.
7. **Quantitative convergence**: Have the user give scale, proportion and ranking, judging themselves which type is largest and contributes most ("core" is thus defined by the user at this step).
8. **Customer's self-stated conclusion**: Restate in the user's own words and ask for confirmation, then structure it.

The main question wording, 2–4 option designs, follow-up directions and adaptive rules for each stage are in `references/引导式提问链与三分分流.md`. Iron rules: ask one question at a time; **every question has options**, covering the stage's most likely answers, with "Other / I'll add my own" at the end; if the user's answer already covers later stages, skip; if insufficient, ask 1–2 more specific multiple-choice questions within that stage.

**Calibration throughout**: Whenever the user's answer shows vague quantifiers (mostly, a lot), ratios without denominators (twenty-thirty percent, half), only closed customers, single sources, impression-based judgments or self-contradictions, immediately insert a calibration multiple-choice question to force the impression into a concrete number or case. For "whether a type of person is a segment" judgments, branch by product type first then run segment-authenticity calibration (consumables: repurchase; durables: continuity/referral/investment/usage intensity); for "many followers on a platform", run funnel calibration (follow ≠ sale). Trigger signals and wording for the eight calibration categories are in `references/校准反问工具箱.md`. Calibration questions are likewise one at a time and option-based; calibration results are written back into the persona, marking which fields were calibrated.

**Reflection and progress every round**: After each user click/answer and before the next question, perform reflection and progress broadcast—(1) reflect on why the user answered this way and whether deeper possibilities exist; (2) tell them the estimated rounds remaining before the persona is final; (3) if this round changed the round count, state the reason. Rules are in `references/每轮反思与轮次进度.md`. This step must not be skipped.

### Step 3: Run the main analysis by type (internal; do not report type names to the user)

- **A (no data)**: Run the full eight stages of the choice-based guided question chain, letting the user derive the segment themselves; do not fabricate data.
- **B1 (has data, unwilling to provide)**: Run the question chain, but anchors come from the user's remembered customers; conclusions are labeled `[自述·需商家确认]` (self-stated, merchant confirmation needed). Do not refuse output for lack of data, but state that confidence is lower than data-driven analysis.
- **B2 (has data, willing to provide)**: First use the first two stages of the chain to collect "expected segment" as a baseline, then after receiving uploaded data run the fixed five-step analysis to derive the "actual core segment". The five steps: data overview → segment layering → core identification → comparison with expectation → drift attribution, see `references/B2五步分析.md`. If B2 needs marketing recommendations, it must fill in product, usage scenario and core pain point; if not collectable, mark `待补`.

### Step 4: Calibration review and convergence (mandatory)

After the eight stages and a preliminary persona, do one calibration review: look back over the user's answers, and for any field still at impression level ("mostly", "roughly", "I feel", ratios without denominators, only positive descriptions), ask supplementary calibration multiple-choice questions per `references/校准反问工具箱.md`, making concrete what can be concretized. Mandatory for A/B1; for B2, real data prevails and calibration is used only on fields data does not cover.

Even in review, do not challenge the user's answers reconcilingly; instead guide the user to complete the check themselves:

- At Stage 6 (self-check of basis) let the user state the strength of their basis; at Stage 8 (self-stated conclusion) let the user confirm whether their judgment is self-consistent.
- When an internal conflict is found, use a choice-based question to make the user face it, e.g. put "you said buyers are mostly male" and "this platform's users are mostly female" side by side as options and ask whether they are the same group; the user judges.
- For B2, after step 4 "comparison with expectation", display "your expected core segment" and "the core segment from the data" side by side, let the user see the difference and attribute it; attribution is stated by the user, recorded and structured by the Agent.
- **Convergence rule**: Guide at most 3 follow-ups on the same disagreement; if the user accepts the evidence or self-corrects, converge; if still insistent after 3, respect their judgment, mark `[未达成一致]` and keep the disagreement, do not force unity.

### Step 5: Deviation attribution and hypothesis revision

- A/B1: Structurally record the thought or perception deviations the user discovered themselves in the chain, and revise hypotheses per the user-confirmed conclusion.
- B2: When drift occurs, enter the dedicated attribution branch and guide the user through the five-dimension framework (channel mismatch, content mismatch, price mismatch, scenario mismatch, sample bias), output the most likely cause, then revise hypotheses accordingly. Framework is in `references/画像字段与置信度.md`.
- Skipping attribution and directly defining the segment by the original assumption is forbidden.

### Step 6: Output (persona + marketing recommendations + follow-up actions)

1. First restate in one sentence the conclusion the user themselves stated and ask for confirmation, then produce structured output.
2. Give the conclusion, confidence labels and inline charts per the "Output specification".
3. **Marketing recommendations and follow-up actions must be appended**: Based on the persona, give actionable marketing recommendations, in which "content selling points" must include at least one concrete example combining the analyzed party's specific product and segment expectations (usage scenario + core pain point) (content angle / title / selling-point copy), not abstract principles alone; also list persona-adjustment suggestions and which actions the user should complete before returning for follow-up. Every follow-up action must give both the minimum necessary fields and the desensitization requirement. See `references/营销建议与复诊.md`.

## Output specification

### Conclusion structure

1. One-sentence conclusion: who the pinned-down core segment is (the largest or highest-contributing type, in the user's own words), and the evidence strength.
2. Persona body: organized per the persona field template (demographic attributes, psychographic attributes, behavioral attributes, usage scenario, core pain point, decision chain; discriminating variables listed separately when present); field definitions are in `references/画像字段与置信度.md`. Usage scenario and core pain point must appear even if `待补`, and must not be omitted.
3. Basis and deviations: list the basis the user stated, deviations found, attribution conclusions; note which fields were calibration-questioned and how they changed before/after calibration.
4. Confidence label: marked at the start of the conclusion per type; A/B1 after calibration may add "calibrated on N items".
5. **Marketing recommendations**: Give actionable recommendations in four blocks—"reach channel / content selling points / product pricing / conversion path", each noting which persona field it is based on. Content selling points must include at least one example combining the specific product and segment expectations; if the product is unknown, ask the user for it first, do not fabricate a product.
6. **Persona-adjustment suggestions and follow-up actions**: List fields to verify and how, what concrete actions the user should complete and what data to bring back for follow-up, and which confidence label can be upgraded to after follow-up. Every follow-up action must note the "minimum necessary fields" and "information that must be desensitized / need not be provided", and must not request personal sensitive information unrelated to the persona.

### Confidence labels (must be marked)

| Type | Label | Meaning |
|---|---|---|
| A no data | `[假设·待验证]` | No data support, derived only by the user; recommend later data validation |
| B1 has data, unwilling to provide | `[自述·需商家确认]` | From user's self-stated basis, needs merchant confirmation |
| B2 willing to provide (no drift) | `[数据支撑]` | Expectation matches reality, backed by uploaded data |
| B2 willing to provide (drift attributed) | `[数据支撑·已修正]` | Expectation mismatches reality, hypothesis revised per attribution |
| Disagreement unresolved | `[未达成一致]` | Disagreement kept, left to the user's judgment |

Labels are used only in output conclusions, **not reported as type names in interaction**. Every conclusion must be labeled, none omitted. Skipped persona variables are marked `待补`, not filled with 0 or replaced with other numbers.

### Inline charts

Render charts as inline visualization components in the conversation (do not generate image files unless separately requested):

- Common to all three types: belief vs evidence comparison chart, showing the difference between "the segment you thought" and "the segment evidence supports".
- Calibrated fields: draw the discriminating chain as a comparison chart—consumables e.g. "tea-drinking habit → repurchase → segment holds"; durables e.g. "steady buyers over time + existing customers bring orders → segment holds"; or "many followers but no conversion → exposure traffic".
- B2 type: add "expected segment vs actual segment" comparison chart and segment-layering proportion chart.
- Charts use semantic colors and established theme variables, no hardcoded theme-dependent colors; numeric definitions match the body text.

## Boundaries

- Do not fabricate data; for data not provided or unwilling to be provided, only do guided derivation and mark confidence, never invent numbers.
- No internal type terminology or A/B1/B2 wording shown to the user.
- Do not require the user to fill a variable checklist all at once, no itemized form; persona variables are naturally covered in guided conversation.
- Every question is option-based with an "Other / I'll add my own" entry; do not ask only with pure open text.
- Do not start customer questions before the product is confirmed; the most recent order must not be used as the anchor to generalize the segment.
- Do not preset "core" in interaction; "core / main segment" is defined by the user after quantitative convergence, the skill does not pre-characterize it.
- Usage scenario and core pain point must be explicitly asked, not filled by inference; if not collectable, mark `待补` and re-collect in follow-up actions.
- Do not challenge the user's narrative reconcilingly; let contradictions be discovered by the user through guiding questions.
- Ask one question at a time; after every round reflect and broadcast remaining rounds; every round-count change must state its reason.
- Keep skipped persona variables as `待补`, not 0 or replaced with other numbers.
- Every output must include marketing recommendations and follow-up actions; content selling points must give examples combining the specific product and segment expectations, not principles alone; follow-up actions must note minimum necessary fields and desensitization requirements.
- This skill focuses on customer persona analysis and marketing recommendations, not social-media data review.
- Do not call paid connectors; actual analysis is based on data uploaded by the user.

## Resources

- `references/引导式提问链与三分分流.md`: Plain three-option triage, product confirmation, eight-stage multiple-choice question design (including usage scenario and core pain point), base-anchor rule, per-stage option design, adaptive and convergence rules.
- `references/校准反问工具箱.md`: Trigger signals, wording and execution rules for eight calibration categories, turning impressions into facts.
- `references/每轮反思与轮次进度.md`: Three reflection questions per round, remaining-round estimation and broadcast format, round-count change rules and notation.
- `references/B2五步分析.md`: Input, actions, output and caveats for each of the five analysis steps.
- `references/画像字段与置信度.md`: Persona field template, deviation-attribution framework, confidence-label details, chart-type suggestions.
- `references/营销建议与复诊.md`: Four-block marketing recommendation structure, content-selling-point example formula and samples, persona-adjustment suggestions, follow-up action checklist, data desensitization and minimum-necessary-field rules, upgrade path.
- `preferences.md`: User persona variables and output preferences, accumulated across sessions, read first at runtime.
- `商用说明.md`: Commercial license and attribution requirements—commercial use and secondary modification allowed, attribution must be retained.
