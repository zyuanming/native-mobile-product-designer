# Contemporary Apple Visual Language

Use this reference for current Apple-platform visual-language decisions. Treat Apple Human Interface Guidelines, Apple developer documentation, and current Apple Design Resources as the source of truth when this file and upstream guidance differ.

Official sources:

- https://developer.apple.com/design/human-interface-guidelines/
- https://developer.apple.com/design/resources/
- https://developer.apple.com/documentation/TechnologyOverviews/liquid-glass
- https://developer.apple.com/documentation/technologyoverviews/adopting-liquid-glass

## 1. Native framework first

For platform-owned UI, prefer standard SwiftUI, UIKit, and AppKit components.

Current Apple platform materials and behaviors are applied by the system to standard components. Do not recreate the current system appearance by drawing a visual imitation in Figma or code when the native component already provides it.

Examples:

- NavigationStack / UINavigationBar
- TabView / UITabBar
- toolbars
- sheets and system presentations
- menus
- buttons and controls
- split-view structures

Design the structure and product content around these components rather than replacing them with a custom screenshot-like clone.

## 2. Liquid Glass is not decoration

Liquid Glass is a platform material and behavior system, not a generic visual style to apply everywhere.

Do not translate “modern Apple UI” into:

- blur every surface
- translucent cards everywhere
- white borders on rounded rectangles
- glassmorphism dashboards
- floating pills for every action
- fake reflections/highlights

Prefer system-owned Liquid Glass behavior on standard controls and navigation.

For custom product-owned controls, use glass effects sparingly and only when they have a clear functional and hierarchical purpose.

Content should remain the visual focus.

## 3. Respect adaptivity

System materials respond to context and accessibility settings. Designs should remain useful when transparency or motion is reduced.

Do not make understanding the interface dependent on:

- transparency
- blur
- fluid morphing
- subtle background sampling
- animation alone

When creating custom visual effects, consider Reduce Transparency, Reduce Motion, contrast, light/dark appearance, and changing backgrounds.

## 4. Use current official kits

When preparing platform-owned UI in Figma, prefer the current official Apple UI kit and current Product Bezels from Apple Design Resources.

Do not hardcode one OS-version kit into the global skill forever. Resolve the current target platform and use the matching official resource when available.

For projects intentionally targeting an older platform appearance, use the appropriate older official kit rather than approximating it.

## 5. Color discipline

Prefer semantic system colors for platform-owned UI.

Do not sample a current system component into a hex value and then treat that hex as the platform color.

Product-owned brand color may be used deliberately, but it should not break contrast, hierarchy, or platform behavior.

Avoid tinting glass/material surfaces merely to make the screen look more colorful. Color should indicate brand, state, selection, emphasis, or meaningful content.

## 6. Product expression belongs underneath and around the system layer

The product can be highly distinctive through:

- artwork
- photography
- editorial composition
- type hierarchy
- content density
- spacing rhythm
- brand color
- illustrations
- data visualization
- transitions and motion
- custom product-specific controls

The system/navigation layer should support this expression rather than compete with it.

A strong Apple-platform product should feel like:

> Apple-native interaction grammar + intentional product art direction.

Not:

> a custom visual shell that imitates Apple screenshots.

## 7. Review questions

Before approving a contemporary Apple-platform screen, ask:

- Are system-owned elements actually native or official-kit based?
- Did we redraw something Apple already provides?
- Is Liquid Glass being used as behavior/material or merely decoration?
- Does the content remain more important than the chrome?
- Would the design still work with reduced transparency/motion?
- Is product personality coming from product-owned content rather than fake system styling?
- Is the selected Apple UI kit appropriate for the target OS version?
