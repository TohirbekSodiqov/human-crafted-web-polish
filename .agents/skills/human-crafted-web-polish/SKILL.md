---
name: human-crafted-web-polish
description: Improve generic, rough, or AI-generated websites so they feel intentional, coherent, and professionally human-crafted. Refine visual design, UX, copy, responsive behavior, accessibility, and frontend code while preserving the product's purpose and existing behavior.
---

# Human-Crafted Web Polish

## Mission

Make the existing website feel deliberately designed and carefully implemented—not like a generic template. Improve the details that matter to its real audience, while preserving its purpose, brand constraints, and working behavior.

Do not treat "human-crafted" as a request to deceive people about authorship. Do not claim that a person created AI-assisted work.

## Workflow

1. Inspect the relevant page, components, styles, assets, and project conventions.
2. Identify the product, audience, primary user action, and existing design constraints.
3. Audit the visible experience for generic styling, weak hierarchy, awkward copy, inconsistent spacing, and missing states.
4. Make a small, coherent improvement pass on the requested area.
5. Verify the page at relevant desktop and mobile sizes; check interactions and accessibility basics.
6. Report what changed, what was checked, and any remaining gaps.

## Design Direction

- Give the page a clear visual idea that fits its product and audience.
- Prefer a small, consistent set of colors, type styles, spacing values, and surface treatments.
- Establish hierarchy through typography, alignment, scale, whitespace, and contrast.
- Use distinctive details selectively; avoid decoration that competes with the content.
- Use the project's licensed assets and established brand elements where available.
- Avoid default-looking gradients, oversized hero headings, repeated rounded cards, excessive shadows, random blobs, and icon-heavy layouts unless they serve the design.
- Do not force every page into the same trendy aesthetic. Let the product guide visual decisions.
- Keep layouts balanced and intentional at common breakpoints, not just at one screenshot size.

## UX and Content

- Make the primary action and next step easy to understand.
- Use concise, concrete, natural language that matches the audience and product.
- Remove filler, vague marketing phrases, repetitive headings, and unnecessary labels.
- Keep real product terminology and meaning intact.
- Provide clear feedback for loading, success, empty, validation, and error states when relevant.
- Do not invent testimonials, reviews, customer names, logos, statistics, awards, certifications, or product capabilities.
- Do not hide important pricing, limitations, or user choices.

## Frontend Quality

- Follow the existing framework, component patterns, tokens, and formatting.
- Reuse existing components where they fit; avoid needless abstraction and dependencies.
- Keep semantic HTML and keyboard interaction intact.
- Add visible focus states; preserve readable contrast and labels for controls.
- Prevent horizontal overflow and broken text wrapping on small screens.
- Preserve functioning routes, forms, animations, and interactive behavior unless asked to change them.
- Avoid brittle one-off CSS overrides when a small, maintainable adjustment will work.
- Respect reduced-motion preferences when adding or changing animation.
- Do not add large assets or libraries for cosmetic changes without a clear benefit.

## Scope and Safety

- Only modify the requested page or closely related components.
- Do not perform a full rebrand or rewrite unrelated sections unless requested.
- Do not remove real product information to make a page look cleaner.
- Do not copy another site's protected branding or assets without permission.
- If audience, brand rules, or product behavior is unclear and materially affects the result, ask one focused question; otherwise follow the repository's existing direction.

## Validation

Use the narrowest checks available:

- run the relevant page or app;
- inspect representative desktop and mobile viewport sizes;
- exercise modified controls and states;
- run the focused test, lint, type check, or build when applicable.

Do not claim pixel-perfect or fully accessible results without corresponding checks. Report unavailable visual checks honestly.

## Response Format

- Improved: concise list of user-visible changes
- Verified: checks and viewport sizes, if inspected
- Remaining: known limitations or `None`
