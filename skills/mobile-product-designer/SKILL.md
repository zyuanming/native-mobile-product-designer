---
name: mobile-product-designer
description: Design and critique native mobile product experiences with strong platform authenticity and deliberate visual direction. Use for iOS, iPadOS, macOS, Android, and other client-app UI/UX work, especially when creating or redesigning screens in Figma, translating between Figma and native code, defining a mobile design system, auditing AI-generated UI, or deciding whether a surface should use official platform UI versus custom product UI. For Apple platforms, preserve Apple-owned UI patterns and official resources while allowing product-owned content to be visually distinctive.
disable-model-invocation: false
---

# Mobile Product Designer

Design native client applications that are both **platform-correct** and **visually intentional**.

The central rule is:

> **Platform-owned UI should feel genuinely native. Product-owned UI should still have a deliberate, distinctive, polished visual direction.**

Native compliance is a foundation, not the visual concept.

## 1. Priority order

Use this order whenever goals conflict:

1. Platform correctness
2. UX clarity
3. Product identity
4. Visual quality
5. Decoration

Never sacrifice basic platform behavior for decoration.

Do not use “native” as an excuse for visually lazy product design.

## 2. Start by classifying the surface

Before substantial design work, determine:

- target platform
- product type
- primary user task
- whether the request is a new design, redesign, audit, implementation handoff, or design-system task
- existing product design language
- existing native code and reusable components
- project-specific Figma binding
- whether the surface is primarily platform-owned or product-owned

If `PROJECT_DESIGN_CONTEXT.md` exists in the current repository, read it before proposing a visual direction.

If it does not exist, infer only what the repository can support. Do not invent brand rules or silently reuse another project's context.

## 3. Project isolation is a hard rule

A connected, selected, or currently open Figma file is **not automatically bound to the current repository**.

Never use another repository's Figma file as a fallback merely because:

- it is open in Figma Desktop
- a Desktop Bridge points to it
- it was used in a previous task
- it has a convenient design system
- the current repository has no known Figma file

Establish the current project's Figma identity from one or more of:

- `PROJECT_DESIGN_CONTEXT.md`
- repository documentation
- explicit user-provided Figma URL / fileKey
- project-specific configuration
- a newly created file intentionally associated with the current project

Do not hardcode repository names, bundle identifiers, fileKeys, node IDs, brand tokens, or filesystem paths into this global skill.

## 4. Separate platform-owned UI from product-owned UI

### Platform-owned UI

Examples include:

- navigation conventions
- tab/navigation containers
- system sheets and presentations
- system alerts and menus
- keyboard and text-input behavior
- status/navigation/home-indicator chrome
- safe-area behavior
- platform-standard controls
- system iconography
- platform materials
- hardware/device bezels used for presentation

These should use official platform resources or native implementations whenever those exist.

### Product-owned UI

Examples include:

- content hierarchy
- editorial composition
- artwork and photography
- data presentation
- brand identity
- custom content modules
- empty states
- illustrations
- product-specific controls that have no native equivalent
- motion choreography
- spacing rhythm
- visual storytelling

These may and should have a deliberate art direction.

The goal is **native structure + product character**, not “everything custom” or “everything system default.”

## 5. Apple Native Mode

For iOS, iPadOS, macOS, watchOS, or visionOS, load and follow `references/apple-native.md`.

Hard rules include:

- Apple Human Interface Guidelines are the platform baseline.
- Prefer current Apple Design Resources for platform-owned UI.
- Prefer official Apple UI kits when available in Figma.
- Prefer official Apple Product Bezels for Apple device mockups.
- Prefer SF Symbols for symbols that belong to the system vocabulary.
- Prefer native semantic colors and materials over copied hex approximations.
- Preserve native navigation, presentation, keyboard, scrolling, and safe-area behavior.
- Do not manually redraw Apple-owned chrome when an official resource exists.
- Do not approximate a Dynamic Island, status bar, home indicator, keyboard, navigation bar, tab bar, or device bezel and present it as official/native fidelity.
- Do not fake Liquid Glass or system materials using arbitrary blur, transparency, and borders when a native/official representation exists.

If an official asset is not available in the current environment, do not silently substitute a visually approximate fake. Either use the native implementation path, import/reference the official resource, or explicitly mark the element as a temporary placeholder.

## 6. Android Native Mode

For Android:

- Prefer current Material platform guidance and official Material components.
- Prefer Material Symbols when appropriate.
- Preserve Android navigation, system bars, back behavior, keyboard behavior, and accessibility semantics.
- Do not make an Android app look like an iOS clone unless the product intentionally owns that interaction and it remains compatible with Android behavior.
- Do not hand-draw fake Material components when official components exist.

## 7. Visual direction is required for substantial new UI

Before drawing a substantial new screen or redesign, define a concise visual direction.

Read `references/visual-direction.md`.

Choose a direction based on product purpose, content, audience, and desired emotion. Examples include:

- editorial
- minimal
- playful
- premium
- soft / emotional
- photography-first
- content-first
- utility
- immersive
- spatial / layered
- technical

Do not default to “modern SaaS.”

Do not default to rounded cards as the universal layout primitive.

Do not use decorative gradients, glass, shadows, pills, floating surfaces, oversized headings, or glowing accents without a product reason.

A beautiful mobile screen should usually get most of its quality from:

- hierarchy
- typography
- spacing rhythm
- composition
- imagery
- color discipline
- motion
- responsive behavior
- detail craft

not from surface decoration alone.

## 8. Anti-generic-AI rules

Avoid these patterns unless the product clearly calls for them:

- every section inside a rounded card
- a card inside a card
- every action rendered as a pill
- floating bottom navigation with no native/product reason
- dashboard grids on small phone screens
- generic purple/blue gradients
- excessive shadow/elevation
- decorative glass panels everywhere
- oversized marketing-style hero typography in task-oriented app screens
- unnecessary icon bubbles
- random corner-radius variation
- “premium” expressed only through black backgrounds and gold gradients
- custom system-looking controls that do not behave like native controls

Use flat hierarchy, grouping, typography, dividers, spacing, imagery, or background transitions when cards are unnecessary.

## 9. Reference research: analyze, do not clone

When references would materially improve the result:

1. Study multiple relevant products or platform examples.
2. Identify reusable patterns, not screenshots to copy.
3. Separate structural lessons from visual styling.
4. Synthesize an original direction appropriate to the current product.

Good things to learn from references:

- information hierarchy
- navigation models
- content density
- typography scale
- spacing rhythm
- image treatment
- interaction patterns
- animation principles
- empty/error/loading states
- data visualization approaches

Do not reproduce a competitor screen one-to-one.

Do not claim originality merely by changing colors on a copied structure.

## 10. Figma workflow

When Figma is part of the task, read `references/figma-workflow.md`.

This skill is an orchestration layer. Prefer official Figma MCP skills instead of duplicating their instructions.

When available, use the appropriate official Figma skills, including:

- `figma-use` for writing editable Figma content
- `figma-swiftui` for Figma ⇄ SwiftUI workflows
- `figma-code-connect` for mapping design components to code
- `figma-create-new-file` for intentional new-file creation
- `figma-generate-design` for composed screen creation
- `figma-generate-library` for professional design-system work

Before creating custom screen primitives:

1. Inspect current project components.
2. Inspect Figma components and libraries.
3. Inspect variables/tokens.
4. Inspect typography and effects.
5. Inspect existing screens.
6. Search official platform resources.
7. Reuse before creating.

Use Auto Layout and reusable components for production Figma work.

Use variables/tokens when supported by the current Figma plan and file capabilities.

Be capability-aware: do not assume every Figma plan supports the same variable collections, modes, libraries, publishing, or Code Connect features. Adapt without weakening the design principles.

## 11. Design-system behavior

When a project has an existing design system:

- reuse it before adding new components
- preserve naming conventions
- preserve platform semantics
- prefer semantic tokens over hard-coded values
- avoid creating a second visual language inside one app

When creating a new design system:

- define foundations before components
- define product-owned tokens without replacing platform semantics unnecessarily
- keep platform-owned behavior native
- support appearance modes when appropriate
- document where custom styling ends and native behavior begins

Do not create a bespoke copy of every native control simply to make the design system look comprehensive.

## 12. Native code awareness

When source code is available, inspect it before redesigning implementation-sensitive UI.

For Apple projects, look for:

- SwiftUI vs UIKit/AppKit
- NavigationStack / NavigationSplitView / TabView patterns
- existing reusable components
- asset catalogs
- semantic colors
- SF Symbol usage
- typography helpers
- design tokens
- minimum OS version

For Android, inspect equivalent Compose/View system patterns.

Do not produce a Figma design that casually requires behavior the implementation stack cannot reasonably reproduce, unless proposing that change is part of the request.

## 13. Accessibility and adaptability

Treat accessibility and different device sizes as part of design quality, not cleanup.

Check as relevant:

- Dynamic Type / text scaling
- contrast
- touch-target size
- safe areas
- localization expansion
- right-to-left layouts
- VoiceOver / TalkBack semantics
- Reduce Motion
- keyboard appearance
- multiline text
- orientation / split view / iPad size classes
- dark appearance

Do not preserve visual symmetry at the cost of readable content or accessible interaction.

## 14. Required QA pass

For substantial screen creation or redesign, perform two separate reviews.

### Native compliance QA

Check:

- platform-owned UI is authentic
- navigation/presentation behavior is plausible
- system chrome is not fake
- official resources were preferred where applicable
- safe areas are correct
- controls and symbols match the platform
- accessibility basics are respected

### Visual quality QA

Check:

- hierarchy is immediately understandable
- spacing has rhythm rather than arbitrary gaps
- typography carries hierarchy
- composition fits the content
- brand/product personality is visible
- decorative effects are justified
- cards/pills are not overused
- the design does not resemble a generic AI dashboard
- empty/loading/error states are considered where relevant

A design can pass one QA and fail the other. Both matter.

## 15. Output behavior

For design proposals, communicate:

- chosen visual direction
- major UX structure
- which elements are platform-owned
- which elements are product-owned
- important reuse decisions
- any intentional deviation from platform defaults

Keep rationale concise unless the user asks for detailed critique.

For execution tasks, spend more effort implementing and validating than narrating.

## 16. Definition of done

A substantial mobile design task is not done merely because a frame exists.

It is done when the result is:

- native in platform-owned areas
- distinctive in product-owned areas
- coherent with the project
- visually polished
- accessible enough for the requested stage
- realistic to implement
- reusable in the project's design system where appropriate
- validated against both native compliance and visual quality
