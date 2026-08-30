# Native Mobile Product Designer

An open-source AI skill for designing polished native mobile apps without sacrificing platform authenticity.

The core idea is simple:

> **Platform-owned UI should feel genuinely native. Product-owned UI should still have a deliberate, distinctive visual direction.**

This skill is designed to orchestrate AI coding/design agents that work with Figma, SwiftUI, UIKit, Android, and modern mobile product workflows.

## Why this exists

AI-generated mobile UI often fails in one of two ways:

1. It ignores the platform and invents fake navigation bars, fake device chrome, fake system controls, and generic web-style layouts.
2. It follows platform conventions so literally that every app becomes visually bland and indistinguishable from a settings screen.

`mobile-product-designer` tries to solve both problems.

For Apple platforms, it treats Apple-owned interface patterns and official design resources as hard constraints, while giving the product-owned content layer room for art direction, brand expression, imagery, typography, motion, composition, and delight.

## Design philosophy

The skill uses this priority order:

1. Platform correctness
2. UX clarity
3. Product identity
4. Visual quality
5. Decoration

It explicitly rejects common AI-design shortcuts such as:

- card soup
- pill soup
- arbitrary gradients
- excessive floating surfaces
- fake glass effects
- web-dashboard layouts on phones
- hand-drawn Apple system chrome
- hand-drawn iPhone bezels when official assets exist
- custom icons that should be SF Symbols or Material Symbols

## Apple Native Mode

For iOS, iPadOS, and macOS, the skill strongly prefers:

- Apple Human Interface Guidelines
- Apple Design Resources
- official Apple UI kits and product bezels
- SF Symbols
- native navigation and presentation patterns
- semantic system colors and materials
- safe-area-aware layout
- Dynamic Type and accessibility-aware typography
- system behavior over visual imitation

Apple-owned UI is not a canvas for approximation. If an official resource exists, use it instead of redrawing it from scratch.

Official resources:

- Apple Human Interface Guidelines: https://developer.apple.com/design/human-interface-guidelines/
- Apple Design Resources: https://developer.apple.com/design/resources/
- Apple Design: https://developer.apple.com/design/

## Figma integration

This skill is an orchestration layer. It does **not** duplicate Figma's official MCP skills.

When available, it should delegate to official Figma skills such as:

- `figma-use`
- `figma-swiftui`
- `figma-code-connect`
- `figma-create-new-file`
- `figma-generate-design`
- `figma-generate-library`

Figma's official MCP skills documentation:

https://help.figma.com/hc/en-us/articles/39166810751895-Figma-skills-for-MCP

## Repository structure

```text
skills/
  mobile-product-designer/
    SKILL.md
    references/
      apple-native.md
      visual-direction.md
      figma-workflow.md

templates/
  PROJECT_DESIGN_CONTEXT.md

examples/
  example-prompts.md
```

## Project isolation

The global skill must never bind one repository to another repository's Figma file just because that file is currently open.

A Figma connection is not a project binding.

Each app can optionally keep a local:

```text
PROJECT_DESIGN_CONTEXT.md
```

Use the template in [`templates/PROJECT_DESIGN_CONTEXT.md`](templates/PROJECT_DESIGN_CONTEXT.md).

## Installation

This repository is intentionally client-agnostic. Install or link the `skills/mobile-product-designer` directory into the global skills directory used by your AI client.

If your client supports the official Figma plugin, install that separately so the agent receives Figma MCP access and Figma's official skills.

Do not copy the contents of Figma's official skills into this repository. Keeping them separate lets upstream improvements arrive without requiring this project to fork and maintain them.

## Example request

```text
Use mobile-product-designer to redesign the home screen of this iOS app.
Keep Apple-owned UI native and use official Apple resources where applicable.
Give the product-owned content layer a clear visual direction and avoid generic card-based AI UI.
Inspect the current project and its design system before creating anything.
```

## Scope

The first-class target is Apple-platform product design, especially iOS. Android and other native client platforms are supported by the same separation between platform-owned and product-owned UI.

## License

MIT. See [`LICENSE`](LICENSE).

## Contributing

Ideas, issue reports, workflow improvements, platform-specific rules, and examples are welcome. See [`CONTRIBUTING.md`](CONTRIBUTING.md).
