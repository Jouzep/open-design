# Concrètement c'est un restaurant Design System

Reusable Open Design package for a high-end sushi buffet and sushi lab concept.

## Product Overview

Concrètement c'est un restaurant est positionné comme un restaurant de sushis gastronomiques avec buffet à volonté. Le brief source parle d'un "sushi lab" et la photo de salle préservée montre une installation SUSHI LAB visible. La preuve de design la plus forte est photographique : sushis isolés sur fond noir, plats chauds dressés et images d'intérieur brillant.

Source product: high-end sushi buffet and sushi lab. Primary surfaces: restaurant website, menu gallery, reservation flow and marketing artifacts. Core capabilities: present the venue, browse preserved menu imagery, start a reservation and reuse navigation, button, card, form and image-led menu components.

The product offers a restaurant web experience designed around menu discovery, visual proof, reservation intent and reusable brand components.

### Primary UI Surfaces

- Site restaurant pour découverte de la carte, réservation et narration du lieu.
- Modules de galerie menu pour sushis signature, plats chauds et salades.
- Artefacts marketing de référence : poster, email, newsletter et deck dans `system/artifacts/`.
- Kit UI appliqué dans `ui_kits/app/` pour futurs prototypes web restaurant.

### Core Capabilities

- Présenter le concept sushi lab avec de vraies images du lieu.
- Parcourir les catégories de carte avec photos préservées de sushis et plats chauds.
- Démarrer un flux de réservation avec contrôles accessibles et labels visibles.
- Réutiliser un système compact pour navigation, boutons, cartes, formulaires et modules menu image-led.

### Source References

- `context/source-context.md`: synthèse d'intake. Aucun dépôt GitHub ni dossier de code local lié.
- `brand.json`: seed de marque extrait.
- `DESIGN.md`: règles canoniques du système.
- `assets/`: photos préservées de plats et d'intérieur.
- `system/`: provenance de l'extracteur, tokens et artefacts de référence.
- `PROVENANCE.md`: inventaire des preuves et limites.

## Package Contents

| Path | Purpose |
| --- | --- |
| `DESIGN.md` | Canonical product context, visual rules, components, motion, voice and anti-patterns. |
| `colors_and_type.css` | Reusable CSS tokens and core component primitives. |
| `README.md` | Package guide and preview manifest. |
| `SKILL.md` | Agent-usable skill entry for future Open Design work. |
| `PROVENANCE.md` | Evidence notes, source limitations and asset inventory. |
| `index.html` | Review launcher for previews and the applied UI kit. |
| `preview/` | Focused review cards for colors, type, spacing, components and assets. |
| `ui_kits/app/` | Runnable React/Babel interface kit using this design system. |
| `source_examples/README.md` | Source-code evidence note. No app source snapshots were supplied. |
| `assets/` | Preserved source photography. |
| `system/` | Original extractor output and generated reference artifacts. |

`build/` and `fonts/` are intentionally absent. The evidence did not include runtime icons, wordmarks, installer assets, tray icons, app icons, or font binaries.

## Preview Manifest

| Preview card | What to inspect | Demonstrates |
| --- | --- | --- |
| `preview/colors-primary.html` | Six canonical palette tokens and usage guidance. | Registered color roles from `brand.json` and `DESIGN.md`. |
| `preview/colors-theme-light.html` | Light theme shell with navigation, cards and actions. | Default web surface using `colors_and_type.css`. |
| `preview/colors-theme-dark.html` | Dark review surface using only registered palette colors. | Venue-night treatment without adding new CSS colors. |
| `preview/typography-specimens.html` | Inter display/body hierarchy and French copy rhythm. | Type scale, body measure and metadata style. |
| `preview/spacing-tokens.html` | 8px spacing grid and section rhythm. | Spacing tokens from `DESIGN.md` and CSS variables. |
| `preview/spacing-radius.html` | Radius and border rules on cards, images and inputs. | 8px radius, 1px border and image masking. |
| `preview/spacing-shadows.html` | Restrained elevation model. | Border-first depth with token-based shadow. |
| `preview/components-buttons.html` | Primary, secondary, disabled and focus-ready button states. | Action patterns and accent budget. |
| `preview/components-inputs.html` | Reservation form controls with labels above inputs. | Form pattern, focus behavior and accessible labels. |
| `preview/components-navigation.html` | Desktop navigation and selected state. | Restaurant IA and single-line nav posture. |
| `preview/brand-assets.html` | Real preserved photography from `assets/`. | Sushi lab interior, black-background sushi and plated dishes. |

Keep this manifest synchronized with the actual files in `preview/`.

## Reuse Workflow

1. Read `DESIGN.md` for context, rules and anti-patterns.
2. Load `colors_and_type.css` before authoring previews, prototypes or UI kits.
3. Inspect the relevant cards in `preview/` to confirm color, type, spacing and component treatment.
4. Use `assets/` for food and interior imagery before generating or sourcing new images.
5. Start from `ui_kits/app/index.html` when building restaurant website or reservation surfaces.
6. Consult `PROVENANCE.md` before claiming support for logos, fonts, runtime icons or source components.

## Implementation Notes

- Use French copy by default.
- Use only registered palette colors in authored CSS.
- Do not invent prices, ratings, logos, awards or availability numbers.
- Preserve the lab/gastronomic mood through photography and layout, not extra token colors.
- Keep interactive controls at least 44px high.
- Use one primary action per screen.
