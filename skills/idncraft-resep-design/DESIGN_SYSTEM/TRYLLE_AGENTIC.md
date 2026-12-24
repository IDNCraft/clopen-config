# Design System: TRYLLE_AGENTIC

> **Tagline**: The Git platform where agents ship like engineers. | Trylle
> **Classification**: Engineering-Grade Autonomous Developer Platform
> **Source Inspiration**: Trylle (Agentic Git & Developer Automation)

---

## 1. Visual Theme & Atmosphere

### AI Analysis: Core Philosophy & Emotional Tone

- **Design Philosophy**: High-fidelity engineering minimalism. Rooted in the ergonomics of developer infrastructure and modern tooling (Vercel, Linear, macOS Pro utilities, Git internals). Avoids distracting consumer fluff in favor of mathematical precision, sub-pixel borders, tactile contrast, and dense operational telemetry.
- **Emotional Tone**: Calm, authoritative, surgical, mission-critical. It communicates unwavering reliability—an environment where autonomous AI agents ship code with the rigor and safety of senior staff engineers.
- **Core Visual Metaphors**:
- **The Obsidian Forge**: Deep charcoal-black canvas (`oklab(0.1507 0.00091143 -0.00317164)`) evoking high-focus IDEs and clean terminal sessions.
- **The Git Ledger**: Information structured as trees, branches, diffs, and commits. Every block of data has clear lineage and deterministic state.
- **Machined Glass & Inset Metal**: Surfaces are not floating blurry cards, but milled components with sub-pixel specular edge highlights (`inset 0 1px 0 rgba(255, 255, 255, 0.05)`), simulating anodized titanium catching overhead directional light.

---

## 2. Color Palette & Roles

### Primary Surfaces

- **Canvas Background**: `oklab(0.1507 0.00091143 -0.00317164)` *(Deep obsidian base / true dark mode foundation)*
- **Secondary Surface**: `oklch(0.141 0.005 285.823)` *(Subtle cool-tinted dark panel for cards, tables, and sidebars)*
- **Card Fill / Translucent Layer**: `rgba(255, 255, 255, 0.02)` to `rgba(255, 255, 255, 0.04)`

### Accent & Interactive

- **Primary Accent**: `#0071e3` *(Precision Apple / macOS engineering blue for primary links, active tab underlines, and focus rings)*
- **Ship / Deploy Green**: `oklch(0.627 0.194 149.214)` *(Terminal emerald green for successful CI/CD runs, merge buttons, and live agent status)*
- **Subtle Surface Highlight**: `rgba(214, 246, 226, 0.5)` *(Used for specular top-edge insets on success/deploy containers)*

### Text & Neutrals

- **Text Tier 1 (Display & Headings)**: `oklch(0.985 0 0)` *(Near pure white, 98.5% lightness, high legibility)*
- **Text Tier 2 (Body & Descriptions)**: `oklch(0.705 0.015 286.067)` *(Cool lavender-gray, comfortable for reading)*
- **Text Tier 3 (High-Contrast Elements)**: `#ffffff` *(Pure white for high-priority CTA text and active icons)*
- **Text Tier 4 (Muted Labels & Metadata)**: `oklch(0.705 0 0)` *(Neutral balanced gray for timestamps, breadcrumbs, and tags)*

---

## 3. Typography Rules

### Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing |
| --- | --- | --- | --- | --- | --- |
| Hero Display (h1) | 'Inter Variable', -apple-system, sans-serif | 64px | 600 | 70.4px (1.1x) | `-0.035em` |
| Hero Subhead (h2) | 'Inter Variable', -apple-system, sans-serif | 40px | 400 | 46.0px (1.15x) | `-0.025em` |
| Hero Feature Title (h2) | 'Inter Variable', -apple-system, sans-serif | 40px | 600 | 46.0px (1.15x) | `-0.025em` |
| Card Title (p / h3) | 'Inter Variable', -apple-system, sans-serif | 26px | 600 | 31.2px (1.2x) | `-0.015em` |
| Lead Body (p) | 'Inter Variable', -apple-system, sans-serif | 19px | 450 | 26.6px (1.4x) | `-0.01em` |
| Section Sub-heading (h2) | 'Inter Variable', -apple-system, sans-serif | 19px | 600 | 26.6px (1.4x) | `-0.01em` |
| Standard Body (p) | 'Inter Variable', -apple-system, sans-serif | 16px | 500 | 24.8px (1.55x) | `-0.005em` |
| Compact Body (p) | 'Inter Variable', -apple-system, sans-serif | 15px | 450 | 28.0px (1.86x) | `0` |
| Navigation Link (a) | 'Inter Variable', -apple-system, sans-serif | 14px | 500 | 20.3px (1.45x) | `0` |
| Secondary Body (p) | 'Inter Variable', -apple-system, sans-serif | 14px | 450 | 20.3px (1.45x) | `0` |
| Dense Label (p) | 'Inter Variable', -apple-system, sans-serif | 14px | 500 | 17.5px (1.25x) | `0` |
| Small Header (h3) | 'Inter Variable', -apple-system, sans-serif | 14px | 500 | 20.3px (1.45x) | `0` |
| Secondary Link (a) | 'Inter Variable', -apple-system, sans-serif | 14px | 450 | 20.3px (1.45x) | `0` |
| Micro Link (a) | 'Inter Variable', -apple-system, sans-serif | 13px | 450 | 19.5px (1.5x) | `+0.01em` |
| Micro Badge / Action (a) | 'Inter Variable', -apple-system, sans-serif | 13px | 500 | 19.5px (1.5x) | `+0.01em` |
| Code / Hash / Telemetry | 'JetBrains Mono', 'Fira Code', monospace | 13px - 14px | 400 / 500 | 1.4x | `+0.02em` |

### AI Analysis: Font Scale, Letter Spacing & Casing

- **Scale Dynamics**: Uses a tight geometric scale (~1.25x to 1.33x) with fine-grained steps between 13px and 19px for dense UI telemetry, leaping to 26px, 40px, and 64px for display impact.
- **Letter Spacing Mechanics**: Progressively tightens as font size increases (negative tracking on headers down to `-0.035em`), maintaining visual cohesion and weight. Smaller utility text and tags employ neutral or slight positive tracking (`+0.01em` to `+0.02em`).
- **Casing Protocol**:
  - Headings & Body: Strict Sentence case. Avoid title capitalization or all-caps headings.
  - Badges, Status Pills, Protocol Indicators: UPPERCASE with tracking (`tracking-wider`, `text-[11px] font-semibold`).

---

## 4. Component Stylings

### Buttons

- **Variant 1 (Translucent Glass Button)**
  - Background: `oklab(0.999994 0.0000455678 0.0000200868 / 0.15)`
  - Text: `#ffffff`
  - Border: `1px solid rgba(255, 255, 255, 0.12)`
  - Shadow: `inset 0 1px 0 0 rgba(255, 255, 255, 0.15)`
  - Radius: `8px`
  - Usage: Secondary hero actions, floating toolbar controls, inspect buttons.

- **Variant 2 (Dark Neutral Surface Button)**
  - Background: `oklch(0.28 0 0)`
  - Text: `oklch(0.985 0 0)`
  - Border: `1px solid rgba(255, 255, 255, 0.08)`
  - Radius: `8px`
  - Usage: Standard utility buttons, dropdown triggers, filters.

- **Variant 3 (Subtle Inset Button)**
  - Background: `oklch(0.217 0 0)`
  - Text: `oklch(0.985 0 0)`
  - Border: `1px solid rgba(255, 255, 255, 0.05)`
  - Radius: `8px`
  - Usage: Low-emphasis controls, pagination, sidebar nav items.

- **Variant 4 (The "Ship / Deploy" Primary Button)**
  - Background: `oklch(0.627 0.194 149.214)` *(Vibrant Git green)*
  - Text: `#ffffff`
  - Border: `1px solid rgba(255, 255, 255, 0.2)`
  - Shadow: `inset 0 1px 0 0 rgba(255, 255, 255, 0.4), 0 2px 8px rgba(0, 0, 0, 0.3)`
  - Radius: `8px`
  - Usage: Main conversion CTA ("Ship Code", "Deploy Agent", "Create Pull Request").

### Shape & Border Radius Scale

- `7px`: Micro badges, small tags, tooltips.
- `8px`: Buttons, input fields, interactive pills.
- `10px`: Modals, dropdown popovers, nested sub-cards.
- `14px` - `15px`: Primary content cards, feature containers, terminal frames.
- `1.67772e+07px` (Full Pill): Status indicators, environment tags, live telemetry pills.

### AI Analysis: Cards and Container Craft

- **Fills**: Layered subtle fills (`rgba(255, 255, 255, 0.02)` or `oklch(0.141 0.005 285.823)`). Never solid heavy grays.
- **Borders & Inset Bevels**:
  - Outer border: 1px hairline `rgba(255, 255, 255, 0.08)` (or subtle gradient border with opacity fading toward bottom).
  - Specular top highlight: `inset 0 1px 0 0 rgba(255, 255, 255, 0.06)` giving an authentic machined bevel feel.
- **Padding**:
  - Compact Cards: `p-4` to `p-5` (16px - 20px).
  - Standard Cards: `p-6` to `p-8` (24px - 32px).
  - Section Spacing: `py-20` to `py-28` desktop, `py-12` mobile.

---

## 5. Layout Principles

### AI Analysis: Containers, Grids & Whitespace

- **Max-Width Containers**:
  - Global Page Container: `max-w-7xl` (1280px) with `px-4 sm:px-6 lg:px-8`.
  - Focused Content / Article / Form: `max-w-4xl` (896px) or `max-w-3xl` (768px).
- **Column Grid Patterns**:
  - 12-column responsive layout with 16px (mobile) / 24px (desktop) gutters.
  - Asymmetric Bento Grid: Primary feature card spanning 8 columns paired with secondary telemetry widget spanning 4 columns.
  - 3-Column Metric Matrix: 4-4-4 split across large viewports.
- **Whitespace Philosophy**:
  - **Macro-Airy, Micro-Dense**: Sections have ample breathing room (`gap-20` to `gap-28`), while inside cards and components data is packed with high efficiency (8px base unit: 8px, 16px, 24px, 32px), creating a command-center feel without sensory overload.

---

## 6. Depth & Elevation

| Level | Treatment | Suggested Use |
| --- | --- | --- |
| Level 0 | Flat canvas (`oklab(0.1507 0.00091143 -0.00317164)`) | Base page background |
| Level 1 | `rgba(0, 0, 0, 0) 0px 0px 0px 1px` (hairline neutral ring) | Inactive containers, subtle outline cards |
| Level 2 | Flat background + `1px solid rgba(255, 255, 255, 0.08)` | Standard static surface, data tables |
| Level 3 | `inset 0 1px 0 0 rgba(214, 246, 226, 0.5), inset 0 5px 10px -4px rgba(255, 255, 255, 0.04), inset 0 1px 0 0 rgba(255, 255, 255, 0.05), inset 0 0 0 1px rgba(255, 255, 255, 0.02), 0 2px 6px rgba(0, 0, 0, 0.4), 0 8px 20px rgba(0, 0, 0, 0.35)` | Active popovers, floating command bars, interactive modals |
| Level 4 | `inset 0 1px 0 0 rgba(255, 255, 255, 0.02), inset 0 0 0 1px rgba(255, 255, 255, 0.02), 0 1px 1px -0.5px rgba(0, 0, 0, 0.18)` | Hovered card state, dropdown menu lists |

### AI Analysis: Elevation Strategy

- The design system deliberately **avoids large, blurry drop shadows**.
- Elevation is established through **Physical Bevel Insets & Contrast Physics**:
  - Top edge specular light (`inset 0 1px 0 rgba(...)`) catches light as if elevated above the canvas plane.
  - Multi-layered micro-shadows (`0 2px 6px` + `0 8px 20px`) provide tight contact occlusion rather than foggy ambiance.

---

## 7. Do's and Don'ts

### AI Analysis: Rigid Design Constraints

1. **DO** use sub-pixel specular highlights (`inset 0 1px 0 rgba(255, 255, 255, 0.05)`) on all elevated card surfaces.
2. **DO** use clean monospace typography (`JetBrains Mono` / `Fira Code`) for Git hashes, terminal commands, execution logs, and timestamps.
3. **DO** maintain strict sentence casing across all headlines and button labels.
4. **DON'T** use multi-color rainbow gradients, glowing neon borders, or saturated background washes. Accents are strictly functional (#0071e3 blue or Git green).
5. **DON'T** use pill radius (`9999px`) on cards or containers; cards strictly use `10px` or `14px` radius. Pill radius is reserved only for micro-tags and badges.
6. **DON'T** use large, blurry drop shadows that wash out dark canvas contrast.

---

## 8. Responsive Behavior

### AI Analysis: Breakpoint Strategy & Touch Targets

- **Breakpoints**:
  - Mobile: `< 640px` (`sm`)
  - Tablet: `640px` - `1024px` (`md` / `lg`)
  - Desktop: `> 1024px` (`xl` / `2xl`)
- **Collapsing Rules**:
  - Bento multi-column grids collapse into a single stacked column on `< 768px`.
  - Hero display font scales dynamically: `64px` on desktop, `44px` on tablet, `36px` on mobile (`clamp(2.25rem, 5vw, 4rem)`).
  - Telemetry code previews and terminals keep horizontal scrolling (`overflow-x-auto`) to preserve syntax structure on mobile.
- **Touch Target Sizing**:
  - Minimum touch target `44px` x `44px` on mobile devices (`min-h-[44px]`).
  - Desktop retains dense 36px/40px button ergonomics for mouse interaction.

---

## 9. Agent Prompt Guide

### Reference Tokens Quick Reference

- **Primary CTA**: `#0071e3`
- **Ship Accent**: `oklch(0.627 0.194 149.214)`
- **Canvas Background**: `oklab(0.1507 0.00091143 -0.00317164)`
- **Secondary Surface**: `oklch(0.141 0.005 285.823)`
- **Text Primary**: `oklch(0.985 0 0)`
- **Text Muted**: `oklch(0.705 0.015 286.067)`

### AI Analysis: 3 Complete LLM Generation Prompts

#### Prompt 1: Hero Section with Live Agent Terminal

```text
Build a hero section for an autonomous AI developer platform using the TRYLLE_AGENTIC design system.
The canvas background must be `oklab(0.1507 0.00091143 -0.00317164)` with text color `oklch(0.985 0 0)`.
Layout:
- Left column (or top on mobile): An environment status pill 'GIT AGENT ENGINE v2.4 • ONLINE' with a live green indicator `oklch(0.627 0.194 149.214)`.
- Main headline (64px, weight 600, line-height 1.1x, tracking -0.035em): 'Where agents ship like senior engineers.'
- Secondary body (19px, weight 450, color `oklch(0.705 0.015 286.067)`): 'Autonomous pull requests, automated unit tests, and production deployments on branch triggers.'
- CTA group: Primary Variant 4 button 'Ship with Agents' with background `oklch(0.627 0.194 149.214)` and inset specular highlight; Secondary Variant 1 glass button 'Inspect Architecture' with background `rgba(255,255,255,0.15)`.
- Right column: A machined terminal window (surface `oklch(0.141 0.005 285.823)`, radius 14px, 1px border `rgba(255,255,255,0.08)`, top specular highlight `inset 0 1px 0 rgba(255,255,255,0.06)`). Inside, show a simulated Git commit and agent trace with monospace font and green status ticks.
```

#### Prompt 2: Agent Pull Request Review Card

```text
Create a Pull Request review card component following TRYLLE_AGENTIC specifications.
- Surface: `oklch(0.141 0.005 285.823)` with radius 14px, padding 24px, hairline border `rgba(255,255,255,0.08)`, and specular highlight `inset 0 1px 0 rgba(255,255,255,0.05)`.
- Header: Displays branch badge 'feat/auto-indexing-v3' in monospace font with background `rgba(255,255,255,0.05)` and radius 7px, alongside commit hash '#8f92a1'.
- Body: 2-column diff summary showing '+418 / -24 lines across 6 files' with green and muted badges.
- Agent signature: Avatar with bot glyph, label 'Agent Marwa (Autonomous Worker)', and time elapsed '32s ago'.
- Actions: Variant 4 button 'Approve & Merge' (`oklch(0.627 0.194 149.214)`) and Variant 2 neutral button 'Review Diff' (`oklch(0.28 0 0)`).
```

#### Prompt 3: Global Engineering Navigation Bar

```text
Create a global header bar matching the TRYLLE_AGENTIC design system.
- Background: `rgba(26, 26, 28, 0.85)` with backdrop blur (12px), fixed at top, border-bottom 1px solid `rgba(255,255,255,0.08)`.
- Left: Brand mark with mono logo text 'TRYLLE' and small pill badge 'CORE' (`text-[11px] font-semibold tracking-wider text-neutral-400`).
- Center: Navigation links ('Repositories', 'Agent Swarms', 'CI/CD Pipelines', 'Audit Logs') styled with font 14px weight 500, color `oklch(0.705 0.015 286.067)` with hover transition to `#ffffff` and active blue underline `#0071e3`.
- Right: Live agent status dot (pulsing emerald green) with label '4 Agents Idle', followed by Variant 1 glass button 'New Task'.
```
