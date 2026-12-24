# OKTACLOUD-EDITORIAL

## Variant Name

OktaCloud Editorial — Premium Cloudscape Infrastructure

## Application Overview

OktaCloud is a unified cloud infrastructure platform providing compute and storage capabilities in a single ecosystem. Target: developer/startup technical founders and enterprise DevOps teams seeking simplified infrastructure management without multi-vendor complexity.

## Brand Identity

**Brand Name**: OktaCloud
**Positioning**: "All in one cloud" — unified infrastructure platform
**Brand Personality**: Professional, reliable, sophisticated, trustworthy
**Visual Metaphor**: Unified ecosystem — everything connected, everything simplified

## Design System

**Selected**: BLUME_SIDECAR
**Source**: `~/.agents/skills/idncraft-resep-design/DESIGN_SYSTEM/BLUME_SIDECAR.md`

**Rationale**: Preserve BLUME's editorial display typography and pill interaction language, but adapt the surface to OktaCloud's technical subject. The supplied reference establishes the premium grammar: full-bleed visual subject, high-contrast display type, centered hierarchy, layered purple CTA pill, and restrained glass navigation. It is a style reference, not copied brand assets or copy.

## Core Concept

**Thesis**: Infrastructure should be unified, not fragmented. OktaCloud brings compute and storage into one coherent platform, eliminating the complexity of managing multiple providers.

**Visual Expression**: Editorial clarity meets infrastructure credibility. A full-bleed ocean-and-cloudscape asset gives cloud infrastructure a concrete visual subject; a cobalt overlay protects white type; restrained purple pill controls provide the premium action language.

## Selected Components

**Hero Pattern**: MINIMAL_STATEMENT
**Source**: `~/.agents/skills/idncraft-resep-design/sources/PLATFORMS/LANDING/HERO/MINIMAL_STATEMENT.md`

**Rationale**: Clean value proposition focus, ultra-clean negative space, centered hierarchy. Perfect for "all in one cloud" thesis statement without feature overload. Technical audience needs clarity, not complexity.

**Navbar Pattern**: CENTERED_LOGO
**Source**: `~/.agents/skills/idncraft-resep-design/sources/PLATFORMS/LANDING/NAVBAR/CENTERED_LOGO.md`

**Rationale**: Absolute-centered logo creates perfect bilateral symmetry. Editorial/fashion-house layout communicates premium positioning. Balanced navigation for technical audience that values clarity and structure.

**CSS Background**: Full-bleed ocean-cloudscape treatment with restrained cobalt/purple overlay
**Source**: `.drafts/RESEP/SOFTWARE_ENGINEER/DESIGN_RESULTS/LANDING/oktacloud/OKTACLOUD-EDITORIAL/ocean-cloudscape.png`

**Rationale**: The supplied ocean/cloud image is the approved visual subject. It is used full-bleed with a cobalt contrast overlay and subtle purple light bloom, keeping the hero legible without replacing the image with a generic gradient.

**Image Assets**: ocean-cloudscape.png (supplied ocean, beach, and cloudscape hero image)
**Source**: `.drafts/RESEP/SOFTWARE_ENGINEER/DESIGN_RESULTS/LANDING/oktacloud/OKTACLOUD-EDITORIAL/ocean-cloudscape.png`

## LANDING Experience

**Page Type**: Landing page for cloud infrastructure platform
**Goal**: Convert visitor to view pricing / compare plans
**Journey**: Hero thesis → capabilities overview → benefits → trust building → pricing CTA

## Project Fit

**Why This Works for OktaCloud**:

- Editorial sophistication matches technical audience expectations
- Deep cobalt atmosphere differentiates OktaCloud from flat corporate cloud pages
- MINIMAL_STATEMENT hero focuses on unified positioning without feature overload
- CENTERED_LOGO navbar creates premium, balanced navigation
- Full-bleed ocean-cloudscape subject adds scale and movement, suggesting dynamic infrastructure

**Trade-offs**:

- Less aggressive than cyber/tech aesthetics — may not appeal to "move fast" startup crowd
- Editorial approach requires strong copy to maintain engagement
- Warm palette may feel less "technical" to some enterprise buyers

## Visual Direction

**Atmosphere**: Expansive, intelligent, refined, trustworthy
**Emotional Tone**: Sophisticated clarity with a sense of scale — complex infrastructure made readable and actionable

**Core Metaphors**:

- Cloudscape canvas: deep cobalt visual field with a concrete image subject
- Floating control plane: abstract product evidence sits low in the hero
- Light precision: white serif display type with sans-serif utility copy

**Signature Element**: Premium cloudscape hero — full-bleed ocean, sky, and clouds; white editorial headline; layered purple pill CTA with a light-catching inset edge.

## User Goals

**Primary**: Understand OktaCloud value proposition quickly
**Secondary**: Evaluate platform capabilities (high-level)
**Tertiary**: Navigate to pricing for comparison

## Content Inputs

**Available from PRD**:

- Product name: OktaCloud
- Positioning: "all in one cloud"
- Core capabilities: compute + storage (high-level)
- Target audience: developer/enterprise
- Conversion goal: view pricing

**Visual Direction Inputs**:

- Full-bleed `ocean-cloudscape.png` subject with cobalt overlay
- White editorial headline and sans-serif support copy
- Gradient purple pill CTA with inset highlight
- Slow image drift and restrained light bloom

**Data Not Available / Do Not Invent**:

- Specific pricing numbers
- Customer logos/testimonials
- Uptime metrics/SLA
- Region count
- Specific feature specs
- Integration partners
- Security certifications

## Hard Constraints

- No specific pricing/metrics/features invention
- Landing focuses on high-level positioning, not detail
- CTA destination URL not available — show honest state
- All copy must be PRD-backed
- No stock image placeholders — use approved constellation asset and semantic CSS product visual

## Brief Scope Lock

**Approved**:

- High-level "all in one cloud" positioning
- Unified platform value proposition
- Compute + storage capabilities (generic)
- Target: developer/enterprise
- Conversion: view pricing

**Do Not Invent**:

- Specific pricing
- Customer proof
- Uptime/regions
- Feature details
- Integrations
- Certifications

## Page Scope

**Sections**:

1. Hero: thesis statement + CTA
2. Capabilities: unified compute + storage (high-level)
3. Benefits: unified management, scalability, reliability
4. Trust: platform credibility (no specific proof)
5. Final CTA: view pricing

## Experience Intensity

**Level**: Moderate — editorial sophistication with clear hierarchy
**Motion**: Slow full-bleed image drift, restrained light bloom, smooth scroll transitions
**Density**: Airy editorial whitespace, not information-dense

## Hero Showpiece Direction

**Pattern**: MINIMAL_STATEMENT
**Composition**:

- Centered headline: "All in one cloud"
- Supporting copy: unified infrastructure value proposition
- Primary CTA: "View Pricing"
- Full-bleed `ocean-cloudscape.png` with cobalt overlay and purple light bloom

**Signature Element**: Premium cloudscape hero with white display type and layered purple pill CTA.

## Hero Alive Mechanism

**Animation**: Slow full-bleed image drift (18s ease-in-out, alternate) with restrained light bloom
**Effect**: The cloudscape breathes subtly, suggesting scale and continuity
**Performance**: CSS-only animation, minimal performance impact
**Reduced Motion**: Respect `prefers-reduced-motion` — disable animation

## Owner / Stakeholder Showcase Check

**Not Applicable**: PRD does not include founder/team information. Do not invent.

## Navigation / Header

**Pattern**: MEGA_MENU with left brand
**Source**: `~/.agents/skills/idncraft-resep-design/sources/PLATFORMS/LANDING/NAVBAR/MEGA_MENU.md`
**Structure**:

- Left: OKTACLOUD logo
- Center: Products ▾ | Solutions ▾
- Right: [Login]

**Behavior**:

- Fixed top, full-width
- Scroll state: background becomes more opaque + shadow
- Desktop: Products and Solutions open categorized full-width mega panels
- Mobile: hamburger menu flattens Products/Solutions into direct links

## Navigation Strategy

**Primary Nav**: Products mega menu, Solutions mega menu
**CTA**: "Login" (gradient purple pill button)
**Mobile**: Hamburger menu with flat Products, Solutions, Login links stacked vertically

**Products Groups**: Compute, Storage, Platform
**Solutions Groups**: By team, By outcome

## Navigation Map

```text
Hero → Capabilities → Benefits → Trust → Pricing CTA
  ↓           ↓            ↓         ↓          ↓
[View Pricing] [Learn More] [See Benefits] [Trust Signals] [Compare Plans]
```

## Summary / Overview Strategy

**Hero**: Thesis statement "All in one cloud" with supporting copy
**Capabilities**: High-level compute + storage overview (no specs)
**Benefits**: Unified management, scalability, reliability
**Trust**: Platform credibility (no specific metrics)
**CTA**: View pricing / compare plans

## Data Display Strategy

**Approach**: Premium cloudscape hero followed by translucent white and lavender editorial surfaces
**Pattern**: 3-column benefit cards with serif headings, sans body
**Interaction**: Hover elevation (Level 2 → Level 4)
**Mobile**: Stack vertically, full-width cards

## Section Plan

1. **Hero Section**: MINIMAL_STATEMENT with full-bleed constellation treatment
   - Headline: "All in one cloud"
   - Subhead: Unified infrastructure for compute and storage
   - CTA: "View Pricing"
   - Background: full-bleed `ocean-cloudscape.png` + cobalt overlay + purple light bloom

2. **Capabilities Section**: 2-column layout
   - Left: Compute infrastructure (high-level)
   - Right: Storage infrastructure (high-level)
   - Editorial cards with serif headings

3. **Benefits Section**: 3-column grid
   - Unified management
   - Scalability
   - Reliability
   - Translucent white cards on lavender surface with tinted shadow

4. **Trust Section**: Single-column editorial layout
   - Platform credibility statement
   - No specific metrics (Do Not Invent)

5. **Final CTA Section**: Centered
   - Headline: "Ready to simplify your infrastructure?"
   - CTA: "View Pricing"

## Component Direction

**Cards**: Translucent white fill, 12px radius, 24px padding, tinted shadow
**Buttons**:

- Primary: linear-gradient(#a78bfa → #7c3aed → #6d28d9), white text, full-pill radius, inset highlight
- Secondary: translucent white outline pill, white text on hero
**Inputs**: Off-white background, subtle border, 8px radius, focus ring #7c3aed

## Layout System

**Container**: max-w-6xl (1152px) with px-4 sm:px-6 lg:px-8
**Grid**: 12-column responsive, 16px mobile / 24px desktop gutters
**Spacing**: 8px base unit (8, 16, 24, 32, 48, 64)
**Section Padding**: py-16 to py-24 desktop, py-10 mobile

## Palette

**Canvas**: #071a4f (deep cobalt hero)
**Surface**: #f7f4ee (warm off-white content)
**Accent**: #7c3aed (purple action layer)
**Text Primary**: #1a1a1a (near-black)
**Text Secondary**: #8a8270 (warm gray-brown)
**Border**: rgba(26, 20, 13, 0.08)

## Colors — Light Mode

**Background**: #f7f4ee
**Card Fill**: rgba(255,255,255,0.76)
**Accent**: #7c3aed
**Text**: #1a1a1a
**Muted**: #746e80

## Colors — Dark Mode

**Not Applicable**: BLUME_SIDECAR is light-mode only. Do not invent dark mode.

## Typography

**Display**: Gelica (serif), 54-76px, weight 500, tracking -0.02em
**Headings**: Gelica (serif), 22-32px, weight 600-700
**Body**: SN Pro Variable (sans), 15-19px, weight 400, line-height 1.5
**Labels**: SN Pro Variable, 13-15px, weight 500, uppercase, tracking +0.01em

## Spacing & Layout

**Base Unit**: 8px
**Scale**: 8, 16, 24, 32, 48, 64, 96
**Section Gap**: 64-96px desktop, 40-64px mobile
**Card Padding**: 24-32px
**Container Max**: 1152px (6xl)

## Radius

**Micro**: 3px (small buttons)
**Small**: 4-6px (inputs, small cards)
**Medium**: 8px (buttons, standard cards)
**Large**: 12-14px (content cards, modals)
**Pill**: 9999px (tags, status indicators)

## Shadow / Elevation

**Level 0**: Flat canvas (#fffcf2)
**Level 1**: `rgba(26, 20, 13, 0.08) 0px 4px 16px` — popovers, floating cards
**Level 2**: `rgba(255, 255, 255, 0.6) inset, rgba(0, 0, 0, 0.08) 0px 1px 2px` — standard cards
**Level 3**: `rgba(8, 28, 57, 0.24) 0px 10px 32px` — modals, elevated panels
**Level 4**: `rgba(28, 25, 23, 0.06) 0px 8px 24px` — hover states

## Component Tokens

**Button Primary**: radial-gradient(#bd7aff → #884cf0 → #420df2 → #2108c4), text rgb(61,23,184), radius 9999px, minimum 190px × 44px, 1px lavender border, subtle inset highlight/shadow, dynamic inline endcap
**Button Secondary**: translucent white, white text, radius 9999px, padding 14px 28px
**Card**: bg rgba(255,255,255,0.76), radius 12px, padding 24px, tinted shadow
**Input**: bg #f7f4ee, border 1px rgba(124,58,237,0.12), radius 8px, focus ring #7c3aed

## Material / Surface

**Primary Surface**: Deep cobalt (#071a4f) — hero canvas
**Secondary Surface**: Warm off-white (#f7f4ee) — content surface
**Accent Surface**: Purple (#7c3aed) — interactive highlights
**Texture**: Full-bleed ocean-cloudscape subject for depth

## Effects

**Hero Drift**: 18s ease-in-out alternate, slow full-bleed image movement
**Hover Elevation**: Level 2 → Level 4 shadow transition
**Focus Ring**: 2px solid #7c3aed, offset 2px
**Scroll Transition**: Navbar background opacity increase

## 3D / Spatial

**Not Applicable**: BLUME_SIDECAR is 2D editorial. No 3D elements.

## Particle / Ambient

**Ambient**: restrained purple light bloom
**Particle**: ocean-cloudscape.png full-bleed subject
**Performance**: CSS-only, minimal impact

## Background System

**Base**: #f7f4ee (warm off-white content)
**Hero**: ocean-cloudscape.png + cobalt overlay + purple light bloom
**Sections**: #f7f4ee and #eee7ff for contrast

## Overlay System

**Hero Overlay**: ocean-cloudscape.png with cobalt/purple contrast treatment
**Card Overlay**: None — flat cream fill
**Modal Overlay**: rgba(26, 20, 13, 0.4) backdrop blur

## Decoration System

**Dividers**: 1px solid rgba(26, 20, 13, 0.08)
**Accents**: Purple (#7c3aed) for interactive elements
**Icons**: Minimal line icons, 1.5px stroke, #1a1a1a

## Interaction System

**Hover**: Elevation increase (Level 2 → 4), color shift
**Focus**: 2px solid #7c3aed ring, offset 2px
**Active**: Slight scale down (0.98), darker accent
**Disabled**: 50% opacity, no pointer events

## Interaction Rules

**Buttons**: Hover → Level 4 shadow, focus → ring, active → scale 0.98
**Cards**: Hover → Level 4 shadow, smooth transition 200ms
**Links**: Hover → color shift #1a1a1a → #7c3aed, underline
**Inputs**: Focus → ring #7c3aed, border color shift

## Image Management Plan

**Strategy**: Use CSS/HTML product visuals, no stock images
**Hero**: full-bleed ocean-cloudscape.png + cobalt overlay + purple light bloom
**Capabilities**: CSS gradient cards (no images)
**Fallback**: Semantic CSS patterns if assets unavailable

## Imagery / Media Direction

**Style**: Premium editorial cloudscape, deep blue atmosphere, white type, purple action layer
**Hero**: slow constellation drift + restrained purple bloom
**Sections**: CSS gradients, no photographic images
**Icons**: Minimal line icons, consistent stroke weight

## Motion / Media Fallback

**Reduced Motion**: Disable image drift, keep static full-bleed subject
**Fallback**: Static constellation image with deep blue overlay
**Performance**: CSS-only, no JavaScript animation

## Mobile Behavior

**Breakpoints**: <640px mobile, 640-1024px tablet, >1024px desktop
**Collapse**:

- Hero: stack input + CTA vertically
- Cards: single column, full-width
- Navbar: hamburger menu, logo centered
**Touch Targets**: Minimum 44px x 44px
**Font Scale**: Hero 75px → 56px → 40px (desktop → tablet → mobile)

## Accessibility

**Semantic HTML**: One H1, proper heading hierarchy
**Keyboard Navigation**: Visible focus states, logical tab order
**Contrast**: WCAG AA minimum (4.5:1 for body, 3:1 for large text)
**Screen Readers**: ARIA labels for interactive elements
**Reduced Motion**: Respect prefers-reduced-motion

## Language & Tone

**Tone**: Professional, technical, trust-focused
**Voice**: Sophisticated clarity, not aggressive sales
**Copy Style**: Editorial, concise, benefit-focused
**Avoid**: Jargon without context, feature overload, false urgency

## Technical Requirements

**Standalone HTML**: file:// ready, no build step
**CSS**: Custom properties for tokens, inline styles
**JavaScript**: Minimal — navbar scroll, mega-menu toggle/outside-click/Escape, mobile menu, smooth scroll
**Responsive**: Mobile-first, touch targets 44px
**Accessibility**: Semantic HTML, ARIA labels, keyboard navigation
**Performance**: CSS-only animations, minimal JS

## Expected Output

**Files**:

- `.drafts/RESEP/SOFTWARE_ENGINEER/DESIGN_RESULTS/LANDING/oktacloud/OKTACLOUD-EDITORIAL/OKTACLOUD-EDITORIAL.md`
- `.drafts/RESEP/SOFTWARE_ENGINEER/DESIGN_RESULTS/LANDING/oktacloud/OKTACLOUD-EDITORIAL/OKTACLOUD-EDITORIAL.html`

**Quality**: Reference-grade landing page matching benchmark quality
**Validation**: Desktop + mobile browser check, mega-menu open/close and keyboard behavior, CTA behavior, responsive navigation

## Project API Fit

**Not Applicable**: Landing page is static, no API integration required.

## Data State Handling

**Empty State**: No data to display — use editorial copy, not empty placeholders
**Loading State**: Not applicable — static page
**Error State**: CTA destination unavailable — show honest message

## Data Used

**From PRD**:

- Product name: OktaCloud
- Positioning: "all in one cloud"
- Core capabilities: compute + storage (high-level)
- Target audience: developer/enterprise
- Conversion goal: view pricing

## Data Not Available / Do Not Invent

- Specific pricing numbers
- Customer logos/testimonials
- Uptime metrics/SLA
- Region count/availability zones
- Specific feature specs (server types, k8s version, storage limits)
- Integration partners list
- Security certifications
- Performance benchmarks
- Case studies
- Team/founder information
- Company history

## Implementation Notes

**HTML Structure**:

- Semantic HTML5 (header, main, section, footer)
- One H1 in hero, proper heading hierarchy
- Accessible labels, visible focus states
- Keyboard navigation support
- prefers-reduced-motion support

**CSS Architecture**:

- Custom properties for all tokens
- Full-bleed constellation treatment inline
- Responsive breakpoints (mobile-first)
- Touch targets 44px minimum

**JavaScript**:

- Navbar scroll behavior
- Mobile menu toggle
- Smooth scroll for anchor links
- No external dependencies

**CTA Behavior**:

- "View Pricing" button → destination URL not available
- Show honest state: "Pricing page coming soon" or link to #pricing anchor
- Do not pretend to submit successfully

**Asset Strategy**:

- Keep ocean-cloudscape.png in the draft folder
- Embed hero overlay and drift CSS inline
- No external image imports

## Why It Works

**Editorial Sophistication**: BLUME_SIDECAR display typography and premium pill controls give OktaCloud a distinctive visual language without copying the supplied reference.

**Unified Positioning**: MINIMAL_STATEMENT hero focuses on "all in one cloud" thesis without feature overload. Perfect for unified infrastructure platform.

**Premium Navigation**: CENTERED_LOGO navbar creates bilateral symmetry, communicating premium positioning and editorial balance.

**Ambient Depth**: The full-bleed ocean-cloudscape subject adds scale; slow drift and purple light bloom add movement without dashboard noise.

**Conversion Focus**: Clear CTA path from hero to pricing. No feature overload diluting conversion goal.

## Avoid

- Uncontrolled neon gradients; keep purple restrained and tied to action controls
- Sharp corners on cards (minimum 8px, prefer 12px)
- Harsh drop shadows (use soft, warm-toned, multi-layered)
- Feature overload (keep high-level, no specs)
- False urgency or aggressive sales copy
- Stock image placeholders
- Inventing pricing/metrics/proof

## Review Gate

**Design System Self-Review**: ✅ Pass

**Checklist**:

- ✅ Deep cobalt hero + warm off-white content + lavender contrast section
- ✅ Mixed typography (Gelica serif + SN Pro Variable sans)
- ✅ Editorial whitespace (generous padding, breathing room)
- ✅ Purple gradient pill CTA with inset highlight
- ✅ Soft, warm-toned shadows (no harsh drop shadows)
- ✅ Full-pill interactive controls; 12px content cards
- ✅ Touch targets 44px minimum
- ✅ prefers-reduced-motion support
- ✅ Semantic HTML, accessible labels
- ✅ No invented data/proof
- ✅ CTA honest state (destination unavailable)

**Quality Bar**:

- ✅ Memorability: Editorial sophistication differentiates from corporate cloud
- ✅ Selling clarity: "All in one cloud" thesis clear from hero
- ✅ Product evidence: High-level capabilities without feature overload
- ✅ Visual signature: Full-bleed cloudscape + white serif type + purple pill CTA
- ✅ Content depth: Complete argument chain (problem → solution → benefits → CTA)
- ✅ Conversion path: Clear CTA from hero to pricing

**Status**: Ready for HTML implementation
