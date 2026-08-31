# Figma Workflow

This skill should cooperate with Figma's official MCP integration instead of duplicating it.

Official Figma MCP skill documentation:

https://help.figma.com/hc/en-us/articles/39166810751895-Figma-skills-for-MCP

## 1. Delegation

Use official Figma skills when available:

- `figma-use`: editable canvas work, frames, components, variables, layout
- `figma-swiftui`: Figma ⇄ SwiftUI translation
- `figma-code-connect`: component-to-code mapping
- `figma-create-new-file`: intentional new-file creation
- `figma-generate-design`: composed screens/views
- `figma-generate-library`: professional design systems

Do not fork their implementation instructions into this skill.

## 2. Project binding first

Before mutating Figma, confirm that the target file belongs to the current project.

A Desktop Bridge target or current Figma selection is only connection context, not proof of project ownership.

Preferred sources of truth:

- project Figma URL in `PROJECT_DESIGN_CONTEXT.md`
- explicit user-provided URL
- repo-local documented fileKey
- intentional new Figma file created for the project

Never silently fall back to a different app's file.

## 3. Inspect before create

Before creating new primitives, inspect:

- existing screens
- components/component sets
- local and published libraries
- variables/tokens
- typography
- effects
- icons
- Code Connect mappings when relevant

For platform-owned UI, also inspect official platform libraries/resources.

## 4. Reuse hierarchy

Prefer, in order:

1. Official platform component/resource for platform-owned UI
2. Current project's published component
3. Current project's existing local component
4. Existing native code mapped through Code Connect
5. New reusable product component
6. New primitive only when it does not deserve a reusable component

## 5. Production-quality Figma

For final/high-fidelity work:

- use Auto Layout
- use components and variants appropriately
- use semantic variables/tokens when supported
- avoid unexplained hard-coded magic values
- support intended appearance modes
- name important nodes meaningfully
- preserve resize behavior
- validate with screenshots/metadata where tools allow

## 6. Capability-aware behavior

Figma plans and seat types may differ in support for variable modes, publishing, team libraries, Code Connect, write access, and organization libraries.

Detect capabilities instead of assuming them.

If a limitation prevents ideal structure, keep the design semantics intact and use the best supported representation. Do not pretend an unsupported feature exists.

## 7. Apple resource behavior

For Apple-platform designs:

- prefer the current official Apple UI kit when available
- prefer official Product Bezels for presentation mockups
- preserve native component semantics
- do not redraw system chrome just because it is faster

If the Apple kit is missing, prefer importing/adding the official resource or omitting nonessential chrome until it is available.

## 8. Visual QA on canvas

After creating or updating a substantial screen:

- inspect the actual rendered result
- check spacing and alignment
- check native chrome authenticity
- check hierarchy
- check excessive cards/pills/effects
- check text wrapping
- check dark-mode assumptions
- compare against nearby existing screens for product consistency

Do not consider successful API/tool execution equivalent to successful design.
