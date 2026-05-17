# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **landing page for Barbearia Santorini**, a barbershop client of Nexus. Like all Nexus projects it is a pure HTML + embedded CSS single file with no build system or external dependencies.

## Running / Previewing

Open the `.html` file directly in a browser — no server, build step, or package manager required.

## Architecture

A **self-contained single HTML file** following the standard Nexus structure:

**Section order:** nav → hero → services → about/differentials → gallery or testimonials → CTA → footer + floating WhatsApp button (`.whatsapp-float`)

**CSS custom properties** define the entire color palette at `:root`. Retheme by editing only those variables — do not hunt individual rules.

### Theme

Barbershop aesthetic: dark background with warm gold/copper or olive-green accents.

```css
/* expected palette shape */
--bg, --card, --accent (gold/copper), --text, --muted, --border
```

Suggested fonts (Google Fonts): a bold display face (e.g. **Bebas Neue** or **Oswald**) for headings + a clean sans-serif (e.g. **Jost** or **Figtree**) for body copy.

## Conventions

- All content in **Brazilian Portuguese** (`lang="pt-BR"`).
- Layout: CSS Grid + Flexbox; fluid typography via `clamp()` — no hardcoded `px` font sizes.
- Animations: CSS keyframes only — no JS animation libraries.
- WhatsApp CTA button uses `https://wa.me/55...` — preserve the country code.
- The hero should be full-viewport (`100vh`) with a strong headline and a primary CTA.
- Every section gets a semantic `id` so anchor links work.
