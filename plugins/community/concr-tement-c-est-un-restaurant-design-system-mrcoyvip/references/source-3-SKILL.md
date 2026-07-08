---
name: concretement-c-est-un-restaurant-design-system
description: Use the Concrètement c'est un restaurant design system to create French web artifacts for a high-end sushi buffet and sushi lab.
user-invocable: true
---

# Concrètement c'est un restaurant Design System Skill

## What Is Inside

This package contains a reusable Open Design system:

- `README.md` for package overview, source context and preview manifest.
- `DESIGN.md` for canonical visual rules, components, motion, voice and anti-patterns.
- `colors_and_type.css` for reusable tokens and shared component primitives.
- `preview/` for focused review cards.
- `assets/` for preserved food and interior photography.
- `system/` for extractor provenance and generated reference artifacts.
- `PROVENANCE.md` for evidence limits.
- `source_examples/` for source-code evidence notes.
- `ui_kits/app/` for a runnable applied restaurant interface kit.

No `build/` or `fonts/` directory is part of the package unless future evidence adds runtime assets or font files.

## Source Context

The source brief defines a high-end sushi restaurant, buffet à volonté and sushi lab. Local assets provide real evidence for black-background sushi photography, hot dish photography and glossy interior atmosphere. No linked repository, local code folder, logo, runtime icon or font file was supplied.

Read these before generating artifacts:

1. `README.md`
2. `DESIGN.md`
3. `colors_and_type.css`
4. `PROVENANCE.md`
5. Relevant files in `preview/`
6. Relevant imagery in `assets/`
7. `ui_kits/app/README.md` and `ui_kits/app/index.html`

## When To Use This Skill

Use this skill for:

- Restaurant landing pages.
- Menu browsing prototypes.
- Reservation forms.
- Sushi lab or buffet promotional pages.
- Posters, newsletters, emails and deck visuals for this brand.
- Component previews that must respect this system.

Do not use this skill for unrelated restaurant brands, generic Japanese food templates, or designs that require unapproved palettes.

## How To Use

1. Load `colors_and_type.css`.
2. Use the six registered color tokens only.
3. Use Inter with the declared fallback stacks.
4. Pull imagery from `assets/` before adding new imagery.
5. Compose UI from the patterns in `ui_kits/app/components/` when building web prototypes.
6. Check `preview/brand-assets.html` for image treatment and `preview/components-*.html` for controls.
7. Keep visible copy in French unless the user asks otherwise.
8. Run a final pass against the anti-patterns in `DESIGN.md`.

## Design System Highlights

- Palette: white canvas, near-black foreground, blue accent, pale surface, muted gray and border gray.
- Typography: Inter for display and body.
- Layout: 8px baseline grid, 8px radius, 1px borders.
- Imagery: real sushi and venue assets carry premium black/gold atmosphere.
- Components: navigation, buttons, cards, forms and menu gallery modules.
- Motion: short hover and focus transitions, no decorative scroll effects by default.
- Voice: precise French restaurant copy, direct reservation and menu language.
