# OktaCloud — Product Requirements Document

## Product Overview

**Product Name**: OktaCloud
**Product Type**: Cloud Infrastructure Platform
**Positioning**: "All in one cloud" — unified platform for compute and storage infrastructure
**Tagline**: All in one cloud

## Core Value Proposition

OktaCloud menyediakan unified cloud infrastructure platform yang mengintegrasikan compute dan storage capabilities dalam satu ecosystem. Target: simplify infrastructure management untuk technical teams yang butuh flexibility tanpa complexity multi-vendor setup.

## Target Audience

**Primary**:

- Developer / Startup: technical founder, individual developer, startup CTO
- Enterprise / DevOps: enterprise IT, DevOps team, infrastructure manager

**Audience Characteristics**:

- Technical literacy: high
- Decision criteria: reliability, scalability, cost-efficiency, unified management
- Pain point: fragmented infrastructure across multiple providers
- Desired outcome: single platform untuk semua infrastructure needs

## Core Capabilities (High-Level)

OktaCloud menyediakan unified platform untuk:

- Compute infrastructure (server, orchestration)
- Storage infrastructure (object storage, block storage)

**Note**: Landing page fokus pada high-level positioning "all in one cloud", bukan detail fitur spesifik. Feature detail akan di-develop seiring product evolution.

## Conversion Goal

**Primary CTA**: View Pricing / Compare Plans
**Secondary CTA**: Get Started / Start Free Trial (jika tersedia)

**Conversion Path**:

1. Visitor landing → understand value proposition
2. Explore capabilities (high-level) → trust building
3. View pricing → compare plans
4. Signup / contact sales

## Design System

**Selected**: BLUME_SIDECAR
**Rationale**: Premium full-bleed cloudscape treatment, serif+sans typography, and tactile purple pill controls. Cocok untuk technical audience yang butuh scale, trust, and premium positioning tanpa dashboard overload.

**Visual Direction**:

- Deep cobalt hero field with approved ocean-and-cloudscape visual subject
- White serif display headings + sans body for editorial sophistication
- Purple gradient pill CTA with inset highlight and restrained glow
- Clean whitespace, floating product evidence, subtle motion

## Platform Pattern

**Page Type**: LANDING
**Hero Pattern**: MINIMAL_STATEMENT
**Navbar Pattern**: CENTERED_LOGO
**CSS Background**: full-bleed ocean-cloudscape treatment with restrained cobalt/purple overlay
**Image Assets**: ocean-cloudscape.png (supplied ocean, beach, and cloudscape hero image)

**Hero Rationale**: MINIMAL_STATEMENT = clean value proposition focus, editorial sophistication, high-level positioning tanpa feature overload. Cocok untuk "all in one cloud" thesis statement.

**Navbar Rationale**: CENTERED_LOGO = elegant symmetry, editorial balance, premium positioning. Balanced navigation untuk technical audience.

**Background Rationale**: The supplied ocean/cloud image provides the concrete visual subject. Cobalt overlay protects white type; purple light bloom connects the scene to the CTA without replacing the image with a generic gradient.

## Scope Lock

**Approved Scope**:

- High-level positioning "all in one cloud"
- Unified platform value proposition
- Compute + storage capabilities (generic, bukan detail)
- Target audience: developer/enterprise
- Conversion: view pricing

**Do Not Invent**:

- Specific pricing numbers
- Customer logos/testimonials
- Uptime metrics/SLA
- Region count/availability zones
- Specific feature details (server specs, k8s version, storage limits)
- Integration partners list
- Security certifications
- Performance benchmarks
- Case studies

## Content Strategy

**Tone**: Professional, technical, trust-focused
**Copy Approach**:

- Headline: thesis statement "all in one cloud"
- Supporting copy: unified platform benefits
- CTA: view pricing / compare plans
- Avoid: feature overload, technical jargon tanpa context

**Content Hierarchy**:

1. Hero: value proposition + CTA
2. Capabilities: high-level compute + storage (generic)
3. Benefits: unified management, scalability, reliability
4. Trust: platform credibility (tanpa specific proof)
5. CTA: view pricing

## Data Available

- Product name: OktaCloud
- Positioning: "all in one cloud"
- Core capabilities: compute + storage (high-level)
- Target audience: developer/enterprise
- Conversion goal: view pricing
- Design system: BLUME_SIDECAR

## Data Not Available / Do Not Invent

- Specific pricing
- Customer count/logos
- Uptime percentage
- Region count
- Specific feature specs
- Integration partners
- Security certifications
- Performance metrics
- Case studies/testimonials
- Team/founder info
- Company history

## Implementation Notes

- Landing page harus self-contained, standalone HTML
- Pakai BLUME_SIDECAR tokens (color, typography, spacing)
- Hero: MINIMAL_STATEMENT pattern dengan aurora-veil background
- Navbar: CENTERED_LOGO pattern
- Responsive: mobile-first, touch targets 44px minimum
- Accessibility: semantic HTML, keyboard navigation, reduced motion
- CTA: view pricing (destination URL = Data Not Available, tampilkan honest state)
- Jangan invent data/proof yang tidak ada
- Copy harus source-backed (PRD only)

## Technical Requirements

- Standalone HTML (file:// ready)
- CSS custom properties untuk tokens
- Semantic HTML, one H1
- Accessible labels, visible focus
- Responsive mobile layout
- prefers-reduced-motion support
- No external dependencies (inline CSS/JS)

## Expected Output

- PRD file: `.drafts/RESEP/SOFTWARE_ENGINEER/BRIEF/LANDING/OktaCloud/PRD.md`
- Variant files: `.drafts/RESEP/SOFTWARE_ENGINEER/DESIGN_RESULTS/LANDING/oktacloud/[VARIANT_CODE]/[VARIANT_CODE].md`
- HTML file: `.drafts/RESEP/SOFTWARE_ENGINEER/DESIGN_RESULTS/LANDING/oktacloud/[VARIANT_CODE]/[VARIANT_CODE].html`
