# UI Kit App

Runnable restaurant interface kit for the Concrètement c'est un restaurant design system.

## Structure

| Path | Role |
| --- | --- |
| `index.html` | Browser entry. Loads React, Babel, `../../colors_and_type.css`, component files, then renders `App`. |
| `components/App.jsx` | Composes the full product surface. |
| `components/Sidebar.jsx` | Brand rail and navigation. |
| `components/MenuRail.jsx` | Category controls for menu browsing. |
| `components/GalleryGrid.jsx` | Source-backed dish and interior gallery. |
| `components/ReservationPanel.jsx` | Reservation form module. |

## Usage Workflow

1. Open `ui_kits/app/index.html` in the Open Design preview.
2. Inspect layout, controls and image treatment.
3. Copy components into a prototype only after loading `../../colors_and_type.css`.
4. Keep all visible copy in French unless the user asks for another language.
5. Replace image paths only with preserved or newly approved restaurant assets.

## Design Notes

- The kit uses the six registered palette colors only.
- The food and venue mood comes from preserved images in `assets/`.
- Navigation stays short and reservation remains the only primary action.
- Form labels are visible and placed above fields.
- Components expose browser globals because the entry loads direct JSX files.

## Source Basis

The kit is based on:

- The product brief in `context/source-context.md`.
- The canonical rules in `DESIGN.md`.
- Preserved photography under `assets/`.
- Extractor tokens and reference artifacts under `system/`.

No source app repository or component snapshot was supplied, so this is an applied design-system kit rather than a copied source implementation.
