---
name: idncraft-website-mockup-to-prompt
description: Use when translating a supplied website mockup into a detailed, standalone implementation prompt for an AI coding platform without project-specific assumptions.
argument-hint: "<MOCKUP_OR_REFERENCE> [single-page|multi-page] [simple|complex]"
---

# Mockup to Prompt

Turn a supplied website mockup into one detailed, portable implementation prompt for another AI coding platform. The default goal is a working, standalone website built in the recipient's current workspace, not another visual mockup. Keep it independent of Bookwae, any named repository, or a particular framework unless the user explicitly supplies that context.

## Arguments

Syntax: `<MOCKUP_OR_REFERENCE> [single-page|multi-page] [simple|complex]`

- `MOCKUP_OR_REFERENCE` (required): attached image, inspectable design reference, source project, or accessible URL.
- Implementation prompt is the default. If the user explicitly asks only for a visual mockup/design prompt, produce a design-only prompt instead.
- `single-page` / `multi-page`: infer from mockup and user intent when omitted. Do not invent extra pages.
- `simple` / `complex`: infer appropriate scope when omitted; do not bloat beyond visible evidence and stated intent.

## Workflow

1. Inspect the provided mockup/reference directly. Extract only observable or user-provided facts; distinguish measured details from estimates and assumptions.
2. Identify brand, business/product, audience, language, page count, page/section order, navigation, visible copy, layout, proportions, colors, typography, imagery, crops, components, spacing, responsive behavior, and visible interaction states.
3. Identify functional behavior implied by the mockup and classify each as explicit, inferred, or unresolved. For unspecified integrations, direct the coding agent to use lightweight local behavior, a clearly labeled placeholder, or an appropriate contact action; do not invent backend services, API contracts, authentication, or data sources.
4. Produce a standalone prompt that carries the extracted information inline. The destination platform may not receive this mockup, attachment, URL, local file, or conversation. Never rely on phrases such as "match the attached image" as a substitute for describing it.
5. Ask a focused question only if the mockup cannot be inspected or a critical ambiguity prevents a useful prompt. Otherwise make conservative assumptions and label them.

## Self-Contained Visual Specification

The prompt must describe the mockup so a platform with no access to the original can recreate it. Include:

- Brand, purpose, audience, language for all visible interface copy, and requested scope.
- Desktop viewport, browser presentation, and device-frame preference when relevant.
- Page inventory and, for every page, ordered sections and their content hierarchy.
- Header/navigation, hero layout, columns/proportions, alignment, section backgrounds, spacing rhythm, cards, buttons, forms, and footer.
- Visible text verbatim when legible; mark uncertain or unreadable text rather than fabricating it.
- Color palette with sampled values when available, otherwise clearly identified estimates.
- Typography character, hierarchy, weights, and font names only when identifiable; otherwise describe visual qualities.
- Image subject, placement, aspect/crop, lighting, and role. Do not claim assets are available when they are not supplied.
- Responsive transformations for mobile/tablet, including navigation, stacking, overflow, and touch/readability considerations.
- Visible interaction states and controls. In design mode, request appearance only; do not require working behavior.

## Implementation Mode

The standard output is a standalone implementation prompt. It should be detailed enough for a coding agent in an unrelated workspace to start building immediately, without access to the original mockup or prior chat:

- Start with a clear instruction to build the named product/site as a working, responsive website in the current workspace. Do not say the workspace is missing a different repository or require access to one.
- Include a `VISUAL SPECIFICATION` with brand/audience, page architecture, section order, copy, layout, palette, typography, image subjects/crops, and desktop/mobile behavior.
- Include an `IMAGERY AND ASSETS` section specifying suitable real assets, local assets if available, fallbacks, alt text, and any source/licensing notes. Do not rely on the original image being attached to the recipient prompt.
- Include a `COMPONENTS AND TOKENS` section proposing reusable local component names (explicitly suggestions) and centralized theme/CSS variables for colors, typography, spacing, radii, and motion.
- Include an `INTERACTIONS AND RESPONSIVENESS` section covering navigation, CTAs, forms or booking/contact actions, mobile behavior, keyboard/focus, contrast, touch targets, and reduced motion as relevant.
- Include `ACCEPTANCE CHECKS` listing visible content completeness, working controls, responsive layout, image/fallback behavior, accessibility basics, and relevant lint/typecheck/build checks available in the recipient's current project.
- Keep the prompt framework-agnostic unless the user names a stack. If the recipient workspace already contains a project, ask the coding agent to inspect and follow that project's conventions. Do not name or refer to this Bookwae repository unless the user explicitly asks for Bookwae integration.
- Use practical behavior for unbacked features: local mock data, static illustrative map, mail/phone links, or lightweight client-side interactions. Clearly mark placeholders; never claim real backend integration.

## Output Requirements

- Write the prompt in English by default unless the user requests another prompt language. Explicitly specify the language of all visible website copy; default to natural Indonesian when unspecified.
- Make it thorough and implementation-ready, similar to a focused product build brief; do not compress away section details or leave the coding agent to infer the page from a reference it may not receive.
- Keep all requirements grounded in supplied visual evidence or clearly labeled assumptions.
- Do not include unrelated platform-specific requirements, speculative integrations, generic filler, or unsupported business claims.
- Never claim an image, font, API, route, or asset was inspected or verified unless it was.

## Response Format

Return only one fenced `text` block containing the finished prompt. No preamble or explanation outside the block.
