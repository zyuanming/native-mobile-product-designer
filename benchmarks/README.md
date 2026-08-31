# Benchmark Framework

This folder is used to test whether `mobile-product-designer` actually improves native mobile design quality.

The goal is not to prove that a skill can produce prettier screenshots in one cherry-picked example. The goal is to make improvements measurable and repeatable across different product categories.

## A/B protocol

For each benchmark case, generate two outputs from the same brief:

### A — Baseline
Use the same AI client and model without loading `mobile-product-designer`.

### B — Skill
Use the same AI client and model with `mobile-product-designer` loaded.

Keep these constant where possible:

- model
- source project
- screen brief
- available Figma libraries
- available official platform resources
- time/context budget
- target device

Do not improve the B prompt by adding design instructions that are absent from A. The skill itself should be responsible for the difference.

## Evaluation

Score both outputs with [`visual-qa-rubric.md`](visual-qa-rubric.md).

The evaluator should inspect both the static visual result and, where possible, the structure/behavior behind it.

Primary dimensions:

1. Native authenticity
2. UX clarity
3. Hierarchy
4. Typography
5. Composition and spacing
6. Product character
7. Restraint and visual craft
8. Accessibility/adaptability
9. Implementation plausibility
10. Generic-AI penalty

## Recommended first benchmark set

Start with several meaningfully different categories rather than many variations of one style:

- utility / productivity
- media / creative tool
- health / wellbeing
- social / communication
- commerce / discovery

For Apple-focused validation, use iPhone as the first target and include at least one iPad-adaptive case later.

## Result format

Each case should store:

```text
benchmarks/cases/<case-name>/
  brief.md
  baseline-notes.md
  skill-notes.md
  scorecard.md
  assets/              # optional screenshots, if licensing permits
```

Do not commit proprietary product assets unless you have permission.

## Interpretation

A successful skill version should not merely increase the total score. It should specifically reduce recurring failure modes such as:

- fake Apple system UI
- web-dashboard composition
- card soup
- pill soup
- arbitrary gradients/glass
- weak hierarchy
- visually generic layouts
- designs that are difficult to implement natively

When the skill output loses to baseline, document the failure rather than hiding it. Those failures are the most useful input for improving the skill.
