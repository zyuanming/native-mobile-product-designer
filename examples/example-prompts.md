# Example prompts

## New iOS home screen

```text
Use mobile-product-designer to design a new home screen for this iOS project.
Inspect the repository and PROJECT_DESIGN_CONTEXT.md first.
Keep Apple-owned UI native and use official Apple resources where available.
Create a distinctive product-owned content layer with a clear visual direction.
Avoid generic card-based AI UI.
```

## Redesign an existing screen

```text
Audit this screen with mobile-product-designer, then redesign it.
Preserve native iOS behavior and existing product identity.
Explain which parts are platform-owned and which parts are product-owned before changing the visual direction.
```

## Figma + SwiftUI

```text
Use mobile-product-designer and the official Figma SwiftUI workflow to align this SwiftUI screen with our Figma design system.
Do not redraw system controls as custom primitives.
Keep semantic colors, SF Symbols, navigation behavior, safe areas, and Dynamic Type intact.
```

## Design-system creation

```text
Use mobile-product-designer to define the visual direction, then use the official Figma design-system workflow to create the required tokens and reusable components.
Do not create components before understanding the existing code and Figma conventions.
```
