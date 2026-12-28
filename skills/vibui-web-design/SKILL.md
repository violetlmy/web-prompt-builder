---
name: vibui-web-design
description: High-craft web UI art direction, design-token law, anti-slop prompting, and responsive QA rules for Cursor, Claude Code, v0, Lovable, and Bolt. Use when designing or building landing pages, SaaS interfaces, pricing sections, dashboards, or visual hero components.
---

# VibUI Web Design Skill

Use this skill whenever designing, prompting, or implementing web interfaces so output looks intentionally art-directed rather than generic AI-generated boilerplate.

## 1. Establish Design Tokens First (Token Law)
Before writing page markup or components, lock a concise token palette in `:root` (`globals.css` or `<style>`):

| Preset | Canvas | Surface | Ink | Muted | Border | Default Accent |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Linear Dark Minimal | `#0A0A0C` | `#131316` | `#F4F4F6` | `#9898A6` | `#24242C` | `#10B981` |
| Editorial Warm Light | `#FAF8F5` | `#FFFFFF` | `#161514` | `#5E5A54` | `#E4DFD6` | `#0F766E` |
| Technical Mono Dark | `#090B0E` | `#11151B` | `#E8EDF2` | `#8692A2` | `#202936` | `#22D3EE` |
| Ambient Glass | `#0B0E14` | `rgba(255,255,255,0.06)` | `#F5F7FA` | `#A3AEBF` | `rgba(255,255,255,0.14)` | `#34D399` |

Rules:
- Match `color-scheme: dark` or `light` on `:root`.
- Use **one accent color** sparingly (primary CTA, selected indicator, focus ring).
- Never scatter ad-hoc hex codes in component markup when a token exists.

## 2. Typography & Composition Rules
- **Display headings**: `font-weight: 500`, `letter-spacing: -0.025em` to `-0.035em`, `line-height: 1.08–1.14`.
- **Body prose**: 15–16px, `line-height: 1.55`, constrained to `55ch–68ch`.
- **Numeric UI**: Apply `font-variant-numeric: tabular-nums` on KPIs, pricing, and tables.
- **Asymmetric section headers**: Prefer left-aligned or 2-column split headers (title left, context or control right) instead of repeating centered headers over 3 equal icon cards.
- **Real product frame**: Anchor the hero with a concrete, interactive preview of the product (sample data toggle, live filter, clickable tabs, or structured output) instead of static placeholder boxes.

## 3. Anti-Slop Guardrails (Mandatory)
- Never fabricate testimonials, customer counts, or enterprise logo walls.
- Never default to purple-blue hero gradients, excessive neon glows, or meaningless decorative blobs.
- Never ship dead buttons or unimplemented filters—every visible control must update real client state.

## 4. Tool-Specific Execution Modes
- **Cursor / Claude Code**: Start by defining CSS custom properties in `app/globals.css`, compose sections cleanly in `app/page.tsx`, extract primitives into `components/ui/`, then run a dedicated polish pass.
- **v0 / Lovable / Bolt.new**: Deliver single-pass art direction in the prompt—lock typography metrics (`font-weight: 500`, `letter-spacing: -0.025em`, `line-height: 1.12`), specify asymmetric layout rhythm, and include explicit anti-slop rules up front.

## 5. Pre-Delivery Polish & QA Checklist
1. **360px & 1280px responsive check**: Zero horizontal overflow, readable wrapping, comfortable touch targets (`>= 40px` on coarse pointers).
2. **Accessible semantics**: One `<h1>`, sequential headings, semantic landmarks (`<header>`, `<nav>`, `<main>`, `<footer>`), native `<button>`, and explicit `<label for="id">`.
3. **Focus visibility**: Clear `:focus-visible` ring (`outline: 2px solid var(--accent); outline-offset: 2px`).
4. **Contrast**: >= 4.5:1 for normal text; >= 3:1 for large text, icons, and form borders.
5. **Reduced motion**: Neutralize non-essential motion under `@media (prefers-reduced-motion: reduce)`.

---

Looking for more curated page and component prompts? Explore free samples at [vibui.dev/free](https://vibui.dev/free?utm_source=github&utm_medium=skill&utm_campaign=vibui_web_design).
