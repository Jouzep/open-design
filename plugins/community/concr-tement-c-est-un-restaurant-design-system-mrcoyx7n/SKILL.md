---
name: "Concrètement c'est un restaurant"
category: "Brands"
surface: "web"
source: "designmd://concr-tement-c-est-un-restaurant"
colors:
  background: "#ffffff"
  foreground: "#111111"
  accent: "#1677ff"
  surface: "#f7f8fa"
  muted: "#6b7280"
  border: "#d9dee7"
typography:
  display: "Inter, system-ui, -apple-system, Segoe UI, Helvetica Neue, Arial, sans-serif"
  body: "Inter, system-ui, -apple-system, Segoe UI, Helvetica Neue, Arial, sans-serif"
---

# Concrètement c'est un restaurant Design System

## Product Context

Concrètement c'est un restaurant is a high-end sushi buffet and sushi lab. The source brief describes a gastronomic sushi offer, an all-you-can-eat format, and a chic laboratory posture. The local asset evidence adds two strong visual signals: isolated sushi pieces photographed on black surfaces, and an interior with glossy black materials, illuminated circular partitions, and the visible "SUSHI LAB" mark.

Primary surfaces:

- Public website for discovery, menu browsing, reservation and practical information.
- Menu and buffet modules for sushi signatures, hot dishes, salads and plated items.
- Editorial restaurant cards for photography-led promotions, email, poster and newsletter formats.
- Reviewable component kit for buttons, forms, navigation, cards and image-led menu modules.

Source evidence:

- `context/source-context.md` lists no linked GitHub repository and no linked local code folder.
- `brand.json` and `context/input-DESIGN.md` provide the seed palette, typography and voice.
- `assets/黑底图系列/` provides isolated black-background sushi photography.
- `assets/热菜_沙拉/` provides plated hot dishes and salad photography.
- `assets/图片_20260708114017_24_1823.jpg` and `assets/图片_20260708114019_25_1823.jpg` provide interior evidence.
- `system/` contains generated token and artifact provenance from the original extractor.

No logo, runtime app icon, source repository component code, or font file was supplied.

## Visual Foundations

The system should feel precise, restrained and restaurant-grade. Use product photography as the premium material layer. Keep UI chrome quiet: white or near-black surfaces, 1px rules, Inter typography, 8px radii, and the registered blue accent only for actions, focus and high-signal emphasis.

The black and gold mood appears through real photos and venue imagery, not through extra CSS colors. Do not introduce gold, beige, warm brown, purple gradients, or generic luxury tones as interface tokens.

Design posture:

- Product-first: food imagery carries atmosphere; UI supports scanning and booking.
- Laboratory: aligned grids, clipped image crops, precise labels, compact specs.
- Buffet: clear category navigation and dense but readable item modules.
- Premium restraint: one accent action per view, minimal flourish, no decorative icons.

## Color

| Token | Hex | Usage |
| --- | --- | --- |
| `--ccr-bg` | `#ffffff` | Main light canvas, form backgrounds |
| `--ccr-fg` | `#111111` | Headings, body text, dark surfaces |
| `--ccr-accent` | `#1677ff` | Primary actions, focus rings, selected states |
| `--ccr-surface` | `#f7f8fa` | Cards, preview backgrounds, subdued panels |
| `--ccr-muted` | `#6b7280` | Secondary text, captions, metadata |
| `--ccr-border` | `#d9dee7` | Dividers, input borders, card outlines |

Usage rules:

- Use only the six registered palette colors in authored CSS.
- Prefer variables from `colors_and_type.css`; do not hand-author one-off colors.
- Use `--ccr-accent` sparingly: one primary action, selected navigation, or focus ring.
- Let photography provide dark, gold, food and interior warmth.
- For dark review surfaces, invert the existing palette: foreground becomes canvas, background becomes text.

## Typography

Display and body both use Inter because that is the supplied system. Use weight, scale and spacing to create hierarchy instead of adding a second family.

Stacks:

- Display: `Inter, system-ui, -apple-system, Segoe UI, Helvetica Neue, Arial, sans-serif`
- Body: `Inter, system-ui, -apple-system, Segoe UI, Helvetica Neue, Arial, sans-serif`
- Mono: `SFMono-Regular, Consolas, Liberation Mono, Menlo, Courier, monospace`

Recommended scale:

- Hero title: 48-72px on desktop, 36-44px on mobile.
- Section title: 28-40px.
- Card title: 18-24px.
- Body: 16px.
- Metadata: 12-14px, never below 12px.

Keep body copy short and concrete. Use French by default for artifacts in this workspace.

## Spacing

The baseline grid is 8px. Use it mechanically:

- `4px` for hairline adjacency and tight icon gaps.
- `8px` for compact text and control gaps.
- `16px` for card padding and form groups.
- `24px` for card clusters and dense sections.
- `32px` for section rhythm.
- `48px` and `64px` for major page bands.

Avoid oversized hero padding. Restaurant pages should show content and imagery immediately.

## Layout

Use a calm 12-column desktop grid and collapse to one column on mobile. Menu modules can use 2-4 columns when image density matters. Reservation or contact layouts should use a two-column composition on desktop and a single form-first flow on mobile.

Layout rules:

- Radius is 8px for cards, forms and image masks.
- Border weight is 1px.
- Cards are for real grouped content only: dish cards, reservation panels, preview modules.
- Do not nest cards inside cards.
- Keep navigation under 80px high on desktop.
- Image grids should mix food close-ups with interior context.
- Use real images from `assets/`; do not redraw sushi, logos, or venue elements.

## Components

### Navigation

Desktop navigation is a single-line bar with brand name, menu links and one reservation action. Mobile navigation collapses to stacked links or a compact rail. Use selected state with `--ccr-accent`.

### Buttons

Primary buttons use accent fill and white text. Secondary buttons use white background, foreground text and a border. Disabled buttons use surface and muted text. Minimum hit target is 44px.

### Cards

Cards use surface background, 1px border, 8px radius and restrained shadow. Food cards need a real image, dish name, category, and a short note. Do not invent prices or fake ratings unless provided.

### Forms

Labels sit above inputs. Placeholders never replace labels. Focus state uses the accent outline. Use direct labels such as "Date", "Heure", "Nombre de personnes", "Nom" and "Téléphone".

### Menu Gallery

Menu galleries prioritize image evidence. Use square or 4:3 images for dish modules and taller interior crops for venue context. Captions should describe category or service role, not fake culinary claims.

### Status And Tags

Use tags for real categories: "Sushi signature", "Buffet chaud", "Salle", "Réservation". Avoid decorative status dots and fake limited-availability counters.

## Motion

Motion should be light and functional:

- 120-180ms hover and focus transitions.
- Buttons move by 1px on active press.
- Image cards may lift slightly on hover.
- Respect `prefers-reduced-motion`.
- No scroll hijacks, marquees, decorative cursor effects, or continuous loops by default.

## Voice

Use clear French restaurant language. The tone is precise, chic and direct.

Use:

- "Sushi lab"
- "Buffet à volonté"
- "Sushis gastronomiques"
- "Réserver"
- "Découvrir la carte"
- "Pièces signature"
- "Cuisine chaude"
- "Salle"

Avoid:

- Generic luxury copy with no proof.
- Invented awards, fake ratings or unsourced metrics.
- Emoji feature labels.
- Overexplaining the concept in every section.
- English marketing filler in French artifacts.

## Imagery

Image rules:

- Use preserved assets from `assets/` before generated imagery.
- Isolated black-background sushi photos are the premium product layer.
- Interior photos support venue atmosphere and the sushi lab identity.
- Keep crops generous enough to show plating and texture.
- Do not overlay decorative pills on images.
- Do not recolor source photography.

Representative assets:

- `assets/黑底图系列/n33.png`: shrimp sushi on black surface.
- `assets/黑底图系列/x63.png`: composed sushi bite on black surface.
- `assets/热菜_沙拉/401_摆盘_.png`: plated hot dish on white plate.
- `assets/图片_20260708114017_24_1823.jpg`: exterior/interior sushi lab signage.
- `assets/图片_20260708114019_25_1823.jpg`: glossy restaurant interior.

## Anti-Patterns

- Do not add colors outside the registered palette.
- Do not turn the brand into generic black-and-gold CSS luxury.
- Do not use purple gradients or glowing AI backgrounds.
- Do not use emoji as feature icons.
- Do not invent a logo. No logo was supplied.
- Do not create fake app screenshots with rectangles.
- Do not invent prices, ratings, awards or capacity numbers.
- Do not use placeholder names like "Plat 1" in final artifacts.
- Do not ship forms with placeholder-as-label.
- Do not use decorative scroll cues or version labels.

## Package Map

- `README.md`: reusable package guide and preview manifest.
- `SKILL.md`: agent-usable skill entry.
- `colors_and_type.css`: reusable tokens and shared component primitives.
- `preview/`: focused review cards for colors, type, spacing, components and assets.
- `ui_kits/app/`: runnable applied interface kit.
- `assets/`: preserved source photography.
- `system/`: extractor provenance and generated reference artifacts.
- `PROVENANCE.md`: evidence inventory and limitations.

## Provenance

Formalized by Open Design from candidate a1cecd49-729b-44d5-a8bd-5575db65dc89.
