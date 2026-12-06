---
name: awesome-design-md
description: Ready-made DESIGN.md design systems (colors, typography, spacing, radii, elevation, component and responsive rules) analyzed from 130+ real websites such as Stripe, Linear, Vercel, Airbnb, Apple, Notion, Figma, Supabase, Spotify and Tesla. Use when the user wants a page, component or app that looks like, feels like or is inspired by a named website or brand, asks for a DESIGN.md, wants to pick a visual direction from real-world references, or wants UI that stays consistent with an existing design language.
---

# Awesome DESIGN.md

A library of `DESIGN.md` files: plain-markdown design systems an agent reads to
generate UI that stays consistent with one visual language. Every file lives at
`design-md/<site>/DESIGN.md` inside this skill's directory.

## Workflow

1. **Find the reference.** List the available sites:

   ```bash
   ls <this-skill-dir>/design-md/
   ```

   Directory names are lowercase site names, sometimes with the TLD
   (`linear.app`, `mistral.ai`, `x.ai`, `together.ai`, `opencode.ai`) or a year
   (`dell-1996`, `nintendo-2001`). Match the user's request loosely:
   "Linear" → `linear.app`, "Square" → `squareup`, "BMW M" → `bmw-m`.

2. **No exact match?** Pick the closest one or two by product category and
   tell the user which you chose and why. To compare candidates, read only the
   YAML frontmatter `description` of each `DESIGN.md` (the first ~5 lines); it
   summarizes the whole system in one paragraph. Files without frontmatter
   start with "## 1. Visual Theme & Atmosphere"; read that section instead.
   - Developer tools / infra: `vercel`, `linear.app`, `supabase`, `raycast`, `warp`, `resend`, `planetscale`, `sentry`, `posthog`
   - Fintech: `stripe`, `mercury`, `ramp`, `wise`, `revolut`, `coinbase`, `kraken`
   - AI products: `claude`, `anthropic`, `openai`, `perplexity`, `cursor`, `mistral.ai`, `elevenlabs`, `runwayml`
   - Consumer / marketplace: `airbnb`, `spotify`, `uber`, `pinterest`, `nike`, `starbucks`
   - Productivity / docs: `notion`, `figma`, `miro`, `todoist`, `mintlify`, `gitbook`
   - Luxury / automotive: `ferrari`, `lamborghini`, `bugatti`, `tesla`, `ysl`, `bmw`

3. **Read the whole file.** Most files have two parts:
   - YAML frontmatter with machine-readable tokens: `colors`, `typography`,
     `rounded`, `spacing`, `components` and so on. Component entries refer to
     tokens as `{colors.primary}`, `{rounded.full}` etc.
   - Prose sections: Overview, Colors, Typography, Layout, Elevation,
     Components, Responsive Behavior, and do/don't guidance. The prose holds
     the rules the tokens alone do not express; follow it.

   A few older files (e.g. `spotify`, `tesla`, `kraken`) have no frontmatter
   and use nine numbered sections instead, from "1. Visual Theme &
   Atmosphere" to "9. Agent Prompt Guide". Take the tokens from "2. Color
   Palette & Roles" and "3. Typography Rules", and use the ready-made
   prompts in section 9.

4. **Turn tokens into code** for the user's stack before writing components:
   CSS custom properties, a Tailwind `theme.extend`, a TS theme object, or the
   project's existing token file. Keep the token names from `DESIGN.md` so the
   mapping stays traceable.

5. **Build with the system.** Use only the defined colors, type scale, radii
   and spacing; reproduce the component patterns (buttons, cards, nav,
   forms) as described, including hover/active/disabled states and the
   responsive collapse rules.

6. **Optionally drop the file into the project.** If the user wants the design
   language to persist, copy the chosen file to the project root as
   `DESIGN.md` (next to `AGENTS.md`/`CLAUDE.md`) so later sessions keep using it.

## Rules

- These are analyses written to inspire UI, not official brand kits. Recreate
  the *design language* (palette, type rhythm, spacing, component shapes); do
  not copy logos, wordmarks, trademarked illustrations, product photography or
  marketing copy, and do not build pages that impersonate the real company.
- Proprietary fonts (e.g. Airbnb Cereal, Söhne, SF Pro) usually cannot be
  bundled. Use the fallback stack or the substitute the file's Typography
  section names, and say so.
- When mixing references (e.g. "Stripe's colors with Linear's layout"), take
  one file as the base system and override only the parts the user named.
- If a site the user wants is not in the list, say so and offer the closest
  match, or a DESIGN.md built from scratch in the same format.
