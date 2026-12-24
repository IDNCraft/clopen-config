---
name: idncraft-website-mockup-prompt
description: Use when creating a standalone, copy-ready AI design prompt for a website mockup from a business or product brief, including single-page/multi-page and simple/complex scope.
argument-hint: "<business-or-product> [single-page|multi-page] [simple|complex]"
---

# Website Mockup Prompt

Create one polished, standalone prompt for an AI image/design platform to render a website mockup. The deliverable is a visual design artifact, not a request to build a functional website or application. This skill is platform- and project-independent: do not assume a repository, framework, or existing brand system unless the user provides one.

## Arguments

Syntax: `<business-or-product> [single-page|multi-page] [simple|complex]`

- `<business-or-product>` (required): business, product, service, or website concept.
- `single-page` (optional): one complete page with section-anchor navigation.
- `multi-page` (optional): multiple distinct pages with shared, fully linked navigation.
- `simple` (optional): focused MVP scope.
- `complex` (optional): broader domain-appropriate product scope beyond MVP.

Architecture and scope arguments are independent and may be combined in either order. Examples: `nail salon multi-page simple`, `project management SaaS complex multi-page`, `portfolio single-page`. If omitted, use `single-page simple` for generic requests; infer multi-page only when the request clearly needs distinct journeys.

## Parse the Request

Identify the product/business, audience, desired visual direction, language, and any supplied brand name. If no brand name is given, invent a fitting one. Respect explicit user constraints. Do not ask follow-up questions for ordinary gaps; make sensible, clearly scoped assumptions.

Recognize these optional arguments wherever they appear:
- `single-page` / `multi-page`: determines site architecture.
- `simple` / `complex`: determines product scope and depth.

If omitted, default to `single-page simple` for a generic request. For requests clearly describing a full business or product website, choose `multi-page` when distinct user journeys need dedicated pages; state the chosen scope briefly inside the generated prompt.

## Page Architecture

### Single-page
Produce one complete, navigable page with a clear section hierarchy, relevant anchor navigation, and complete MVP content for the stated purpose. Do not turn navigation into fake routes.

### Multi-page
Define a coherent set of actual pages and routes, not one long page pretending to be multi-page. Include a shared site shell and complete navigation linking every page. Specify each page's purpose, content sections, key actions, and relationships to other pages. Include responsive mobile navigation, active-page state, and working-looking links between pages. Keep page count appropriate to scope; avoid empty placeholder pages.

## Scope

### Simple
Design a focused MVP mockup. Show the essential visual content: navigation, primary content, calls to action, contact details when relevant, and footer. Use realistic sample copy and data. Avoid advanced product features, dashboards, and speculative integrations. Do not specify backend behavior or loading/empty/error states unless the user explicitly asks to visualize those states.

### Complex
Go beyond a basic MVP mockup, but do not interpret "complex" as unlimited scope. Infer the domain and audience, then show a purposeful, internally consistent page inventory and core user journeys through designed screens. Include only relevant surfaces such as onboarding, search/results, detail views, forms, settings, or management screens. Show additional states only when they clarify the requested visual concept. Distinguish core scope from optional future ideas; avoid unrelated features and backend implementation requirements.

## Prompt Requirements

The generated prompt must:
- Be standalone and directly copyable, with no explanation before or after it.
- Explicitly request a high-fidelity visual website mockup/render, not code, a working website, or implementation instructions. Describe what should be visible in the composition; keep behavior and technical implementation out unless requested.
- Be written in English unless the user requests another prompt language; explicitly require all visible interface copy to use the requested language. If unspecified, require natural Indonesian UI copy.
- Name the brand (invent one if needed), describe the business/product and audience, and state page architecture and scope.
- Specify a desktop canvas (1440 × 1000 px by default), crisp high-resolution output, clean browser presentation, and no device frame unless requested.
- Set a deliberate, domain-appropriate visual direction: palette, typography, layout, and realistic relevant imagery. Avoid generic placeholder copy and unsupported business claims.
- Describe all required pages/sections, navigation, calls to action, contact details where appropriate, and footer.
- Explain responsive behavior, especially mobile navigation, content stacking, readable text, and non-overlapping controls.
- For multi-page concepts, request a coherent set of visual page mockups with a shared design system and consistent navigation; do not require working links or interactions.
- Avoid clutter, illegible text, gratuitous gradients, generic decorative elements, and unrequested features.

## Output Format

Return only one fenced `text` block containing the finished prompt. Do not mention this skill, any repository, or the prompt-generation process.
