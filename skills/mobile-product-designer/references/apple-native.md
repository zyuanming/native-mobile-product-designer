# Apple Native Mode

Use this reference for iOS, iPadOS, macOS, watchOS, and visionOS design work.

Official sources are authoritative when they conflict with this document:

- Human Interface Guidelines: https://developer.apple.com/design/human-interface-guidelines/
- Apple Design Resources: https://developer.apple.com/design/resources/
- Apple Design: https://developer.apple.com/design/

## 1. Native skeleton, expressive content

Treat Apple-owned interface structure as the skeleton of the experience.

Examples:

- navigation
- presentation
- system controls
- system bars and chrome
- keyboard behavior
- safe areas
- platform iconography
- system materials

The product-owned content layer can be highly expressive through:

- typography
- imagery
- illustration
- content composition
- data visualization
- motion
- brand color
- editorial hierarchy

Do not confuse “native” with “visually default.”

## 2. Official resource first

Before drawing any Apple-owned UI or device representation:

1. Check Apple Design Resources.
2. Check available Apple Figma libraries/UI kits.
3. Check project design-system components.
4. Check existing native implementation.
5. Create a custom representation only if it is genuinely product-owned or no official/native path exists.

## 3. Never approximate official Apple chrome as final design

Do not manually fake:

- iPhone/iPad/Mac device bezels
- Dynamic Island
- status bar
- home indicator
- Apple keyboard
- standard navigation bars
- standard tab bars
- system alerts
- standard menus
- system sheets

when official resources/native implementations are available.

A temporary structural placeholder is acceptable during early ideation only if it is clearly treated as a placeholder and not as a final fidelity claim.

## 4. Navigation

Prefer platform navigation patterns before inventing custom containers.

Ask:

- Is this hierarchical navigation?
- Is it peer-level tab navigation?
- Is it a modal task?
- Is it transient action UI?
- Is it contextual navigation?

Use native behavior even when product-owned visual content is custom.

Do not add a floating web-style navbar merely to make the design look fashionable.

## 5. System controls

Prefer native controls for interactions users already understand as system controls.

Examples:

- toggles
- sliders
- pickers
- text fields
- search
- menus
- segmented controls
- date/time selection

Custom controls need a product or interaction reason, not only a visual reason.

## 6. Symbols

Prefer SF Symbols for actions and concepts that fit Apple's symbol vocabulary.

Use custom icons for brand/product concepts that SF Symbols does not represent well.

Do not trace or redraw an SF Symbol just to make it “custom.”

## 7. Color and material

Prefer semantic/native colors for platform-owned UI.

Use brand colors for product identity without destroying system state/readability semantics.

Treat Liquid Glass and other system materials as platform behavior, not a decorative blur recipe.

Avoid building fake system glass from arbitrary transparency + border + shadow combinations.

## 8. Typography

Preserve text scalability and readable hierarchy.

Default to native text roles/semantics for platform-owned text.

Product-owned editorial typography may be more expressive, but it must still survive:

- Dynamic Type
- localization
- compact widths
- multiline text
- accessibility settings

## 9. Layout

Respect safe areas and device adaptability.

Do not position product content relative to a manually drawn status bar or home indicator.

Design for content changes, not just one screenshot.

For iPad, consider whether the experience should adapt through split views, sidebars, inspectors, toolbars, or multi-column structure rather than simply scaling an iPhone canvas.

## 10. Interaction and motion

Prefer native gesture expectations and transition semantics.

Custom motion should reinforce product meaning, hierarchy, or delight.

Avoid animation that fights system navigation or accessibility preferences.

## 11. Visual-quality test

After native compliance is satisfied, ask:

- Does this product have an identity?
- Is the content composed intentionally?
- Is the screen relying on default components for everything?
- Could imagery, typography, spacing, or motion better express the product?

Native is the floor, not the ceiling.
