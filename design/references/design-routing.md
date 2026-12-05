# Design Routing Guide

When to use each design skill in this library.

## Skill Overview

| Skill | Purpose | Key Files |
|-------|---------|-----------|
| design | All-in-one: brand identity, logo, CIP, slides, banners, icons, social photos | SKILL.md + 16 references + logo/CIP/icon scripts |
| tailwind-design-system | Design tokens, component libraries, Tailwind v4 | SKILL.md |
| ui-styling | Component implementation with shadcn/ui + Tailwind | SKILL.md + 7 references |
| ui-ux-pro-max | Searchable UI/UX intelligence: styles, palettes, fonts, UX guidelines, icons, charts, stacks | SKILL.md + data/ + scripts/search.py |
| banner-design | Banners for social, ads, web, print (22 styles) | SKILL.md + 1 reference |

## Routing by Task Type

### Brand Identity Tasks
**→ design (built-in brand guidance)**

- Define brand colors and typography
- Create logo usage guidelines
- Establish brand voice and tone
- Create messaging frameworks
- Audit brand consistency

### Token System Tasks
**→ tailwind-design-system**

- Create design tokens (Tailwind v4 CSS-first)
- Generate CSS variables
- Define component specifications
- Map tokens to Tailwind config
- Validate token usage in code
- Document state and variants

### Implementation Tasks
**→ ui-styling**

- Add shadcn/ui components
- Style with Tailwind classes
- Implement dark mode
- Create responsive layouts
- Build accessible components

### Logo Design Tasks
**→ design (built-in logo action)**

- Create logos with AI (Gemini Nano Banana, Atlas, MuAPI)
- Search logo styles, color palettes, industry guidelines
- Generate design briefs
- Explore 55+ styles (minimalist, vintage, luxury, geometric, etc.)

### Corporate Identity Program Tasks
**→ design (built-in CIP action)**

- Generate CIP deliverables (business cards, letterheads, signage, vehicles, apparel)
- Create CIP briefs with industry/style analysis
- Generate mockups with/without logo (Gemini Flash/Pro)
- Render HTML presentations from CIP mockups

### Presentation Tasks
**→ design (built-in slides action)**

- Create strategic HTML presentations
- Data visualization with Chart.js
- Apply copywriting formulas to slide content
- Use layout patterns and design tokens

### Banner Design Tasks
**→ banner-design** (or design's built-in banner action)

- Design banners for social media (Facebook, Twitter, LinkedIn, YouTube, Instagram)
- Create ad banners (Google Ads, Meta Ads)
- Website hero banners and headers
- Print banners and covers
- 22 art direction styles (minimalist, bold typography, gradient, glassmorphism, etc.)

### Icon Design Tasks
**→ design (built-in icon action)**

- Generate SVG icons with AI (Gemini 3.1 Pro Preview)
- Batch icon variations in multiple styles
- Multi-size export (16px, 24px, 32px, 48px)
- 15 styles: outlined, filled, duotone, rounded, sharp, gradient, etc.

## Routing by Question Type

| Question | Skill |
|----------|-------|
| "What color should this be?" | design, or ui-ux-pro-max for palette search |
| "How do I create a token for X?" | tailwind-design-system |
| "How do I build a button component?" | ui-styling |
| "Is this on-brand?" | design |
| "Should I use a CSS variable here?" | tailwind-design-system |
| "How do I add dark mode?" | ui-styling |
| "Create a logo for my brand" | design |
| "Generate business card mockups" | design |
| "Create a pitch deck" | design |
| "Design brand identity package" | design |
| "What logo style fits my industry?" | design |
| "Design a Facebook cover" | banner-design |
| "Create ad banners for Google" | banner-design |
| "Make a website hero banner" | banner-design |
| "Generate a settings icon" | design |
| "Create SVG icons for my app" | design |
| "Design an icon set" | design |
| "Which font pairing fits this?" | ui-ux-pro-max |
| "What UX pattern fits this flow?" | ui-ux-pro-max |

## Multi-Skill Workflows

### New Project Setup

```
1. design (brand) → Define identity
   - Colors, typography, voice

2. tailwind-design-system → Create tokens
   - Primitive, semantic, component

3. ui-styling → Implement
   - Configure Tailwind, add components
```

### Design System Migration

```
1. design (brand) → Audit existing
   - Extract brand colors, fonts

2. tailwind-design-system → Formalize tokens

3. ui-styling → Update code
   - Replace hardcoded values
```

### Component Creation

```
1. tailwind-design-system → Reference specs
   - Button states, sizes, variants

2. ui-styling → Implement
   - Build with shadcn/ui + Tailwind
```

### Full Brand Package

```
1. design (logo + CIP) → Identity and mockups

2. design (slides) → Pitch deck

3. banner-design → Social presence
```

## Skill Dependencies

```
design (brand, logo, CIP)
    ↓ (colors, typography)
tailwind-design-system
    ↓ (tokens, specs)
ui-styling
    ↓ (components)
Application Code
```

## Quick Commands

**Design intelligence search (ui-ux-pro-max's own search script):**
```bash
python <ui-ux-pro-max skill dir>/scripts/search.py "palette fintech dark"
```

**Components:**
```bash
npx shadcn@latest add button card input
```

## When to Use Multiple Skills

Use **design + tailwind-design-system + ui-styling** when:
- Design system setup and implementation

Use **design (logo + CIP + slides)** when:
- Brand pitch: generate logo, create CIP mockups, build pitch deck

Use **banner-design + design** when:
- Social media presence: branded banners across all platforms

Use **design + ui-ux-pro-max** when:
- UI work needing palette, style, typography, or UX-pattern intelligence

Use **design + tailwind-design-system** when:
- Defining design language without implementation
- Building a component library
