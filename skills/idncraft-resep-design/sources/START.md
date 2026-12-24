# RESEP Source Catalog

Load order: `START.md` -> Selected Design System (`DESIGN_SYSTEM/*.md`) -> Selected Platform Hero Pattern (`sources/PLATFORMS/{TYPE}/HERO/*.md`) -> PRD Product Truth -> Racik Deliverable.

Design System reference must record: `name`, `visual_theme`, `color_palette`, `typography`, `component_stylings`, `depth_elevation`, and `constraints`.
Platform reference must record: `platform_type`, `hero_pattern`, `layout_structure`, and `responsive_behavior`.

Never invent product data, proof, routes, assets, or features. Use PRD as source of truth.

## Design Systems Directory

- `DESIGN_SYSTEM/TRYLLE_AGENTIC.md` — The Git platform where agents ship like engineers (Obsidian dark, precision engineering)
- `DESIGN_SYSTEM/SUBTAPE_STUDIO.md` — Creative studio for connecting equipment (Warm terracotta, tactile minimalism)
- `DESIGN_SYSTEM/BLUME_SIDECAR.md` — Monitor and improve coding agents (Warm cream editorial, serif+sans typography)

## Platforms Directory

### Landing Page Hero Patterns

- `sources/PLATFORMS/LANDING/HERO/` — Landing page hero patterns:
  - `COMMAND_CENTER` — Operational telemetry dashboard with 3-column metrics
  - `SPLIT_PRODUCT` — 50/50 split with diff preview
  - `TERMINAL_INTRO` — Code-first CLI with copy command
  - `KINETIC_WORDMARK` — Bold typography with kinetic ticker
  - `PROOF_STACK` — Stacked metrics with social proof logos
  - `AGENT_ORCHESTRATION` — DAG pipeline with node graph
  - `MINIMAL_STATEMENT` — Clean value prop with email capture
  - `INTERACTIVE_PLAYGROUND` — Live code sandbox with tabs
  - `FULL_BLEED_SHOWCASE` — Immersive canvas with floating nav
  - `CYBER_PULSE` — Cyberpunk grid with pulsing energy nodes

### Landing Page Navbar Patterns

- `sources/PLATFORMS/LANDING/NAVBAR/` — Navbar patterns:
  - `FLOATING_GLASS` — Glassmorphism pill with scroll state
  - `NEON_UNDERLINE` — Minimal dark with blue underline
  - `MINIMAL_PILL` — Ultra-minimal floating pill
  - `SPLIT_LEVEL` — Two-row layout with status indicator
  - `CENTERED_LOGO` — Logo centered with split nav links
  - `GRADIENT_BORDER` — Gradient border with blue-green accent
  - `MEGA_MENU` — Full-width mega dropdown with icons
  - `FLOATING_TABS` — Compact pill with dropdown menus
  - `SIDEBAR_HYBRID` — Sidebar navigation for dashboard contexts

### CSS Background Assets

- `sources/PLATFORMS/LANDING/HERO/ASSETS/CSS/` — Reusable CSS backgrounds:
  - `octa-starfield.css` — Deep space with stars and grid
  - `aurora-veil.css` — Northern lights with flowing colors
  - `neon-grid.css` — Cyberpunk grid with glowing nodes
  - `cosmic-dust.css` — Deep space with nebula clouds
  - `liquid-chrome.css` — Metallic liquid surface
  - `plasma-orb.css` — Energy orb with pulse
  - `matrix-rain.css` — Digital rain effect
  - `holographic-wave.css` — Flowing iridescent waves
  - `cyber-pulse.css` — Cyberpunk grid with pulsing nodes

### Image Assets

- `sources/PLATFORMS/LANDING/HERO/ASSETS/IMAGE/constellation.webp` — Starfield background image
