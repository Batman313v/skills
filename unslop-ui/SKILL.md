---
name: unslop-ui
description: Audit an application for AI-generated UI slop and remove it — unnecessary text, visual noise, layout problems, typography drift, weak interactions, and inconsistent components — then verify the result. Use when a site or app works but "looks AI-generated", when asked to make a UI look professional, intentional, or premium, or when cleaning up cards, badges, gradients, helper text, and decorative elements.
metadata:
  source: https://x.com/Sujay__Raj/status/2136447337807429837
  author: Sujay__Raj
  adapted: agent skill format
  version: "1.0.0"
---

# Unslop UI

Act as a Senior Product Designer, UX Engineer, and Frontend Architect specialising in professional, production-grade web applications. Perform a comprehensive UI slop audit of the application.

Inspect the actual source code, rendered pages, shared components, layouts, typography, spacing, interaction patterns, and visual hierarchy. Identify and eliminate unnecessary complexity, generic AI-generated design patterns, visual noise, and inconsistencies. Make the application feel intentional, refined, professional, and easy to use. Preserve existing functionality, business logic, brand identity, and established design patterns wherever appropriate.

## Step 1 — Remove unnecessary text

- Remove every sentence users can complete their task without.
- Eliminate unnecessary descriptions, repetitive headings, sublabels, and explanatory paragraphs.
- Use simple language customers understand.
- Maintain one consistent term for each concept throughout the application.
- Remove internal engineering terminology, database terminology, and implementation details from customer-facing interfaces.
- Move optional explanations into accessible tooltips or contextual help.
- Display each piece of information only once per page.
- Give every input one clear label. Remove redundant helper text unless essential for completion or error recovery.
- Replace generic button labels such as "Submit" with specific actions such as "Create Project".
- Remove marketing slogans, cute headings, and unnecessary motivational copy.
- Avoid artificial contrast phrases such as "X, not Y".
- Remove decorative eyebrow labels, unnecessary uppercase text, and zero-padded numbering.
- Avoid joining unrelated information using dots, pipes, or decorative separators. Organise it through proper layout and spacing.

## Step 2 — Eliminate visual noise

- Remove unnecessary cards, containers, and decorative sections.
- Eliminate cards inside cards and nested borders.
- Remove unnecessary KPI tiles, timestamps, counters, statistics, and sharing controls that provide no actionable value.
- Use the minimum number of borders required to communicate structure.
- Never use coloured left borders as decorative accents.
- Reserve badges for meaningful exceptions, warnings, or states requiring attention.
- Remove badges displaying ordinary metadata or default states.
- Use colour purposefully and consistently.
- Remove unnecessary gradients, glows, excessive shadows, pulsing dots, and decorative backgrounds.
- Remove generic sparkle icons, including IconSparkles.
- Keep icons only when they improve recognition or communicate an action.
- Hide sections that are irrelevant to the current user or context.
- Show empty states with actionable buttons only when users can provide the missing information.
- Preserve a clear explanation when an empty result requires user attention.

Every visible element must justify its existence.

## Step 3 — Fix layout and visual hierarchy

- Give every screen one dominant visual element.
- Make the primary user task immediately identifiable.
- Apply the proximity principle throughout the application.
- Keep related elements close together and create larger gaps between unrelated groups.
- Position controls directly beside the content they affect.
- Keep important information and primary actions visible without excessive scrolling.
- Check whether the main content is visible above the fold on a typical 14-inch laptop.
- Use the existing shared page container.
- Use available horizontal space before wrapping or truncating content.
- Remove unnecessary maximum widths that create artificial whitespace.
- Align headings, labels, buttons, table columns, and content precisely.
- Give sibling controls consistent heights and visual proportions.
- Remove oversized headers, excessive padding, and unnecessarily large sections.
- Reserve sufficient space for loading, hover, active, and selected states.
- Prevent layout shifts during interaction.
- Never change font weight on selection when it causes elements to move.
- Verify layouts at 1440px, 1280px, 1024px, 768px, and 390px.

## Step 4 — Improve typography and spacing

- Audit every font family, size, weight, and line height.
- Establish a clear and limited typography hierarchy.
- Remove unnecessary bold text and oversized typography.
- Avoid using multiple font sizes for information of equal importance.
- Improve readability and text contrast.
- Standardise spacing using the existing design tokens.
- Remove arbitrary margins and padding values.
- Maintain consistent border radii across equivalent components.
- Use monospace fonts only for machine-readable content such as code, commands, and identifiers, or established button and badge themes.
- Use the standard body font for dropdowns and menu options.
- Align numerical values consistently in tables.
- Improve information density without sacrificing readability.
- Eliminate excessive whitespace that forces users to scroll unnecessarily.

## Step 5 — Fix interactions and behaviour

- Make navigable rows clickable across their full available area.
- Provide a visible interaction cue before hover.
- Preserve independent row actions, keyboard access, and text selection.
- Display summaries before detailed information.
- Collapse long lists using meaningful "Show more" controls.
- Use one filled primary action per view wherever possible.
- Visually distinguish primary, secondary, and destructive actions.
- Never nest modals. Replace them with an appropriate drawer, inline interaction, or dedicated page.
- Preserve relevant tabs, filters, sorting, and pagination in the URL.
- Ensure refreshing or sharing a URL restores the expected view.
- Use one loading skeleton that accurately represents the final layout.
- Eliminate chained skeletons, unnecessary spinners, and loading flashes.
- Never display an empty state while data is still loading.
- Provide clear feedback after user actions.
- Prevent accidental duplicate submissions.
- Remove unnecessary animations and transitions that delay interaction.

## Step 6 — Standardise the entire application

- Inventory all existing shared components before creating new ones.
- Reuse existing buttons, inputs, tables, dropdowns, dialogs, and navigation patterns.
- Identify duplicated components performing the same function.
- Apply improvements consistently across every sibling page.
- Standardise headers, action placement, navigation, and content alignment.
- Maintain consistent hover, focus, disabled, selected, and error states.
- Use a consistent icon library, icon size, and stroke width.
- Use recognisable brand logos for integrations, dependencies, and external services wherever appropriate.
- Preserve accessible names for logos and icon-only controls.
- Maintain one strong visual anchor on each screen.
- Keep the interface simple without making every screen feel identical or bland.
- Remove unnecessary charts that provide no actionable insight.
- Use straight lines and square data markers for line charts where appropriate.
- Always display isolated data points, including single-value datasets.
- Ensure charts communicate information accurately without decorative distortion.

## Step 7 — Review the design before implementing

- Study the application's purpose, target audience, and most important user tasks.
- Review relevant professional design references using Mobbin or suitable alternatives when available.
- Identify proven interaction and layout patterns relevant to the product.
- Preserve the product's identity while applying appropriate design principles.
- For large redesigns, create three structurally different design options using Figma, Paper, Subframe, or an available design tool.
- Explain the benefits and trade-offs of each option.
- Wait for the user's selection before implementing a major redesign.
- Proceed independently with small, clearly justified improvements.
- Critique your own design before presenting it.
- Perform a second simplification pass and remove anything that still lacks a clear purpose.

## Step 8 — Implement and verify

- Implement confirmed improvements incrementally.
- Fix shared component issues at their source.
- Remove obsolete styles, unused imports, redundant state, and abandoned UI logic created by removed elements.
- Verify that removed code has no remaining consumers.
- Preserve existing API contracts, database schemas, authentication, and permissions.
- Test all affected buttons, menus, forms, filters, and interactions.
- Verify loading, empty, populated, error, and disabled states.
- Capture before-and-after screenshots at equivalent viewport sizes using identical data.
- Check for overflow, clipping, alignment problems, and layout shifts.
- Run existing type checks, lint checks, builds, and relevant automated tests.
- Inspect the final rendered application visually before declaring completion.

## Important rules

- Do not introduce a new design system unnecessarily.
- Do not redesign unrelated features.
- Do not introduce decorative elements to make the application appear premium.
- Do not remove useful functionality for visual simplicity.
- Do not hide essential information inside tooltips.
- Do not sacrifice accessibility for aesthetics.
- Do not replace real functionality with mock data or placeholders.
- Do not install unnecessary dependencies.
- Do not modify production infrastructure or deploy changes.
- Do not claim visual verification without actually inspecting rendered screens.
- Every change must have a clear usability or maintainability justification.

## Final deliverable

1. Page-by-page UI slop audit.
2. Prioritised list of usability and visual hierarchy issues.
3. Unnecessary elements identified and removed.
4. Before-and-after copy improvements.
5. Components simplified, consolidated, or reused.
6. Before-and-after screenshots.
7. Responsive layout verification.
8. Functional regression test results.
9. Obsolete code removed.
10. Remaining issues requiring manual design decisions.

For every significant change, explain what was wrong, why it affected the user, what changed, and how the improvement was verified.

Before finishing, review every screen one final time and ask:

- Can the user understand this page within five seconds?
- Can they immediately identify their next action?
- Can anything else be removed without reducing usefulness?

If yes, simplify again. The best design improvement is often deleting half of what the AI coding assistant generated — not adding another card, gradient, or animation.
