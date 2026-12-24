# Design System: SUBTAPE_STUDIO

> **Tagline**: Sebuah studio yang dapat Anda gunakan untuk menghubungkan peralatan | Subtape
> **Classification**: Creative Studio & Equipment Connection Platform
> **Source Inspiration**: Subtape (Creative Equipment Studio)

---

## 1. Visual Theme & Atmosphere

### AI Analysis: Core Philosophy & Emotional Tone

- **Design Philosophy**: Warm tactile minimalism meets creative studio ergonomics. Rooted in the aesthetics of analog equipment, music production spaces, and artisanal craft workshops. Avoids cold corporate tech in favor of organic warmth, textured surfaces, and human-centered interaction patterns.
- **Emotional Tone**: Intimate, grounded, creative, handcrafted. It communicates authenticity—an environment where creators connect their tools with intention and care, like a luthier's workshop or boutique recording studio.
- **Core Visual Metaphors**:
  - **The Terracotta Hearth**: Warm muted canvas (`color(srgb 0.195592 0.189443 0.290173)`) evoking fired clay, aged wood, and studio warmth. Not sterile black, but lived-in darkness.
  - **The Connection Patchbay**: Every interface element suggests connectivity—buttons as patch points, cards as modular equipment bays, layouts as signal flow diagrams.
  - **Matte & Brushed Finishes**: Surfaces avoid glossy plastic; instead they feel brushed metal, matte plastic, oiled wood—tactile materials that age gracefully.

---

## 2. Color Palette & Roles

### Primary Surfaces

- **Canvas Background**: `color(srgb 0.195592 0.189443 0.290173)` *(Warm charcoal-plum / muted studio darkness)*
- **Secondary Surface**: `color(srgb 0.101961 0.101961 0.180392 / 0.55)` *(Translucent deep panel for cards, sidebars, nested containers)*

### Accent & Interactive

- **Primary Accent**: `#e07a5f` *(Terracotta coral / warm CTA for primary actions, active states, connection points)*

### Text & Neutrals

- **Text Tier 1 (Display & Headings)**: `#f2e9e4` *(Warm cream / high legibility on dark canvas, like aged paper)*
- **Text Tier 2 (Body & Descriptions)**: `#222222` *(Deep charcoal / for high-contrast body text on light surfaces)*
- **Text Tier 3 (High-Contrast Elements)**: `#ffffff` *(Pure white for critical CTA text and active icons)*
- **Text Tier 4 (Muted Labels & Metadata)**: `#c9ada7` *(Dusty rose-gray / for timestamps, secondary labels, metadata)*

---

## 3. Typography Rules

### Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing |
| --- | --- | --- | --- | --- | --- |
| Link (a) | 'Instrument Sans', -apple-system, sans-serif | 16px | 400 | 24px (1.5x) | `0` |
| Link (a) | 'Instrument Sans', -apple-system, sans-serif | 12px | 400 | 16px (1.33x) | `0` |
| Link (a) | 'Instrument Sans', -apple-system, sans-serif | 12px | 700 | 18px (1.5x) | `+0.02em` |
| Micro Label (p) | 'JetBrains Mono', 'Fira Code', monospace | 11.52px | 400 | 17.28px (1.5x) | `+0.01em` |

### AI Analysis: Font Scale, Letter Spacing & Casing

- **Scale Dynamics**: Compact geometric scale focused on utility sizes (12px-16px) for interface elements, with monospace micro-labels for technical metadata. No display hierarchy provided—assume 24px-32px for headings if needed, maintaining Instrument Sans.
- **Letter Spacing Mechanics**: Neutral tracking for body text, slight positive tracking (`+0.02em`) on bold small text for legibility. Monospace labels use minimal tracking (`+0.01em`) to preserve code readability.
- **Casing Protocol**:
  - Links & Body: Sentence case. Avoid title capitalization.
  - Micro Labels & Technical Metadata: UPPERCASE with monospace font for equipment IDs, serial numbers, connection labels.

---

## 4. Component Stylings

### Buttons

- **Variant 1 (Canvas Surface Button)**
  - Background: `color(srgb 0.195592 0.189443 0.290173)`
  - Text: `#f2e9e4`
  - Radius: `999px` (Full pill)
  - Usage: Primary actions on canvas background, navigation items.

- **Variant 2 (Deep Dark Button)**
  - Background: `#121018`
  - Text: `#f2e9e4`
  - Radius: `999px` (Full pill)
  - Usage: Secondary actions, nested panel controls.

- **Variant 3 (Steel Blue Accent Button)**
  - Background: `#4a6fa5`
  - Text: `#ffffff`
  - Radius: `999px` (Full pill)
  - Usage: Tertiary actions, info buttons, connection prompts.

- **Variant 4 (Terracotta Primary CTA Button)**
  - Background: `color(srgb 0.900314 0.527843 0.414196)` *(Warm coral-terracotta)*
  - Text: `#ffffff`
  - Radius: `999px` (Full pill)
  - Usage: Main conversion CTA ("Connect Equipment", "Create Studio", "Link Device").

### Shape & Border Radius Scale

- `2px`: Micro badges, tiny tags, tooltips.
- `8px`: Input fields, small cards, nested containers.
- `10px`: Standard cards, content containers.
- `14px`: Large cards, feature panels, modals.
- `17.6px`: Rounded containers, equipment bays.
- `999px` (Full Pill): All buttons, status indicators, connection tags.

### AI Analysis: Cards and Container Craft

- **Fills**: Layered translucent fills (`color(srgb 0.101961 0.101961 0.180392 / 0.55)`) creating depth without heavy opacity. Cards feel like frosted glass over warm canvas.
- **Borders & Edge Treatment**:
  - Outer border: Subtle 1px hairline `rgba(255, 255, 255, 0.08)` or omitted entirely for flat layered look.
  - No specular highlights—matte finish preferred. Edges defined by color contrast, not light reflection.
- **Padding**:
  - Compact Cards: `p-4` to `p-5` (16px - 20px).
  - Standard Cards: `p-6` to `p-8` (24px - 32px).
  - Section Spacing: `py-16` to `py-24` desktop, `py-10` mobile.

---

## 5. Layout Principles

### AI Analysis: Containers, Grids & Whitespace

- **Max-Width Containers**:
  - Global Page Container: `max-w-6xl` (1152px) with `px-4 sm:px-6 lg:px-8`.
  - Focused Content / Equipment Detail: `max-w-4xl` (896px) or `max-w-3xl` (768px).
- **Column Grid Patterns**:
  - 12-column responsive layout with 16px (mobile) / 24px (desktop) gutters.
  - Equipment Grid: 3-column matrix on desktop (4-4-4 split), collapsing to 2-column on tablet, 1-column on mobile.
  - Connection Flow: Horizontal signal-flow layouts for patchbay interfaces, vertical stack for mobile.
- **Whitespace Philosophy**:
  - **Balanced Intimacy**: Moderate breathing room (`gap-12` to `gap-16`) between sections, with tighter internal card spacing (8px base unit: 8px, 16px, 24px). Creates a workshop feel—organized but not sterile, dense but not cluttered.

---

## 6. Depth & Elevation

| Level | Treatment | Suggested Use |
| --- | --- | --- |
| Level 0 | Flat canvas (`color(srgb 0.195592 0.189443 0.290173)`) | Base page background |
| Level 1 | `rgba(0, 0, 0, 0.3) 0px 4px 24px 0px, rgba(255, 255, 255, 0.06) 0px 1px 0px 0px inset` | Popovers, dropdowns, floating menus |
| Level 2 | `color(srgb 0.456784 0.248784 0.193725) 0px 2px 0px 0px, rgba(0, 0, 0, 0.3) 0px 6px 14px 0px` | Active cards, equipment bays, connection panels |
| Level 3 | `rgba(255, 255, 255, 0.5) 0px 1px 0px 0px inset, color(srgb 0.101961 0.101961 0.180392 / 0.65) 0px 2px 0px 0px` | Nested containers, inset panels, recessed controls |
| Level 4 | `rgba(0, 0, 0, 0.55) 0px 2px 6px 0px inset` | Pressed states, active slots, dropped zones |

### AI Analysis: Elevation Strategy

- The design system uses **Physical Depth & Contact Shadows** rather than ambient blur.
- Elevation is established through:
  - **Bottom-edge contact shadows** (`0px 2px 0px` solid terracotta or dark) simulating physical thickness.
  - **Inset specular highlights** (`inset 0 1px 0 rgba(255, 255, 255, 0.5)`) catching top light on raised surfaces.
  - **Inset press shadows** (`inset 0 2px 6px rgba(0, 0, 0, 0.55)`) for recessed/active states—buttons feel physically pressed into the panel.

---

## 7. Do's and Don'ts

### AI Analysis: Rigid Design Constraints

1. **DO** use pill radius (`999px`) for all buttons and interactive tags—no sharp corners on clickable elements.
2. **DO** use warm muted tones (terracotta `#e07a5f`, cream `#f2e9e4`, dusty rose `#c9ada7`) for accents and text—avoid cold blues or neon greens.
3. **DO** use monospace typography (`JetBrains Mono`) for equipment IDs, serial numbers, connection labels, and technical metadata.
4. **DON'T** use glossy gradients, glowing neon borders, or saturated color washes. Surfaces are matte and tactile.
5. **DON'T** use sharp corner radius on cards—minimum `8px`, prefer `10px` or `14px`. Only micro-badges use `2px`.
6. **DON'T** use large blurry drop shadows that float cards unnaturally. Shadows are tight, physical, and grounded.

---

## 8. Responsive Behavior

### AI Analysis: Breakpoint Strategy & Touch Targets

- **Breakpoints**:
  - Mobile: `< 640px` (`sm`)
  - Tablet: `640px` - `1024px` (`md` / `lg`)
  - Desktop: `> 1024px` (`xl` / `2xl`)
- **Collapsing Rules**:
  - Equipment grids (3-column desktop) collapse to 2-column on tablet, 1-column stacked on mobile.
  - Horizontal signal-flow patchbay layouts stack vertically on `< 768px`.
  - Hero display font scales dynamically: `32px` desktop, `28px` tablet, `24px` mobile.
  - Connection panels maintain horizontal scrolling (`overflow-x-auto`) for patchbay interfaces on mobile.
- **Touch Target Sizing**:
  - Minimum touch target `44px` x `44px` on mobile devices (`min-h-[44px]`).
  - Pill buttons naturally exceed minimum height due to padding, ensuring comfortable tap targets.

---

## 9. Agent Prompt Guide

### Reference Tokens

- **Primary CTA**: `#e07a5f`
- **Canvas**: `color(srgb 0.195592 0.189443 0.290173)`
- **Text**: `#f2e9e4`

### Example Prompts

1. **Equipment Connection Card**:
   ```
   Create a card component for displaying audio equipment. Use canvas background color(srgb 0.195592 0.189443 0.290173), card fill color(srgb 0.101961 0.101961 0.180392 / 0.55), border-radius 14px, padding 24px. Display equipment name in #f2e9e4 Instrument Sans 20px bold, serial number in #c9ada7 JetBrains Mono 11.52px uppercase. Add a terracotta (#e07a5f) pill button "Connect" with white text.
   ```

2. **Studio Dashboard Layout**:
   ```
   Design a 3-column equipment grid on max-w-6xl container. Each card uses Level 2 elevation: color(srgb 0.456784 0.248784 0.193725) 0px 2px 0px 0px bottom shadow + rgba(0, 0, 0, 0.3) 0px 6px 14px 0px ambient. Cards have 14px radius, 24px padding. Section gap 48px. Hero section with 32px Instrument Sans heading in #f2e9e4.
   ```

3. **Patchbay Connection Interface**:
   ```
   Create a horizontal signal-flow layout showing equipment connections. Use pill buttons (999px radius) for connection points: Variant 3 steel blue (#4a6fa5) for available ports, Variant 4 terracotta (#e07a5f) for active connections. Labels in JetBrains Mono 11.52px uppercase #c9ada7. Container uses Level 3 inset elevation for recessed panel feel.
   ```
