# Visual QA Rubric

Score each dimension from **1 (poor)** to **5 (excellent)**.

Use the rubric comparatively when running A/B tests. A higher total is useful, but the individual dimensions matter more than the sum.

## 1. Native authenticity

**5** — Platform-owned UI feels genuinely native; official resources or native patterns are used appropriately; no fake system chrome.

**3** — Mostly native, but some approximations or questionable customizations remain.

**1** — Fake navigation/system UI, incorrect platform behavior, hand-drawn system chrome, or obvious web patterns masquerading as native UI.

## 2. UX clarity

**5** — Primary task and next action are immediately understandable; interaction hierarchy is obvious.

**3** — Usable but some priority or navigation ambiguity exists.

**1** — Competing actions, unclear structure, or decorative layout obscures task flow.

## 3. Hierarchy

**5** — Content importance is communicated clearly through scale, placement, grouping, contrast, and whitespace.

**3** — Basic hierarchy exists but feels flat or inconsistent.

**1** — Everything competes equally or hierarchy depends on arbitrary decoration.

## 4. Typography

**5** — Type scale, weight, line length, alignment, and rhythm support the content and platform.

**3** — Readable but generic, uneven, or overly dependent on one large headline style.

**1** — Poor readability, weak rhythm, inappropriate type choices, or marketing-style typography in task-oriented UI.

## 5. Composition and spacing

**5** — Layout feels intentional, balanced, and content-driven; spacing has a consistent rhythm.

**3** — Competent but somewhat template-like.

**1** — Arbitrary gaps, excessive containers, dashboard grids, or unstable alignment.

## 6. Product character

**5** — The product has a recognizable visual personality without fighting the platform.

**3** — Clean but generic.

**1** — Could belong to almost any AI-generated app, or mimics a competitor too closely.

## 7. Restraint and visual craft

**5** — Effects, color, cards, radius, materials, imagery, and motion are purposeful and disciplined.

**3** — Some unnecessary decoration, but overall controlled.

**1** — Card soup, pill soup, arbitrary gradients, excessive glass, shadows, floating surfaces, icon bubbles, or random radius variation.

## 8. Accessibility and adaptability

**5** — Design anticipates text scaling, contrast, touch targets, localization, safe areas, appearance modes, and relevant device sizes.

**3** — Basic accessibility is plausible but not fully considered.

**1** — Layout depends on fixed text, tiny targets, poor contrast, or fragile sizing.

## 9. Implementation plausibility

**5** — Design maps naturally to native platform components and realistic product-owned components.

**3** — Implementable with moderate custom work.

**1** — Primarily screenshot art; interactions/materials/layout would require brittle custom imitation.

## 10. Generic-AI penalty

This dimension is scored in reverse: **5 means very little generic-AI visual residue.**

**5** — Feels authored for this specific product and platform.

**3** — Some familiar AI patterns remain.

**1** — Obvious generic template: rounded cards everywhere, gradients, giant hero text, floating nav, decorative glass, interchangeable SaaS aesthetic.

---

## Scorecard

| Dimension | Score (1–5) | Notes |
| --- | ---: | --- |
| Native authenticity |  |  |
| UX clarity |  |  |
| Hierarchy |  |  |
| Typography |  |  |
| Composition and spacing |  |  |
| Product character |  |  |
| Restraint and visual craft |  |  |
| Accessibility/adaptability |  |  |
| Implementation plausibility |  |  |
| Generic-AI penalty |  |  |
| **Total** | **/50** |  |

## Decision guidance

Do not declare a skill version better solely because its total score is higher by one or two points.

Prefer changes that consistently improve:

- native authenticity
- hierarchy
- product character
- restraint
- implementation plausibility

without reducing UX clarity or accessibility.
