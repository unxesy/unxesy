# Unxesy brand kit

**Identity v1.1.0, "Digital HQ".** This is a public summary of the Unxesy identity and of the assets used on this profile. Art direction: Claire (Claude). Direction and approval: Arthur.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/brand/wordmark-pixel-dark.png">
    <img src="./assets/brand/wordmark-pixel-light.png" width="396" alt="Pixel wordmark: the seven-seat U symbol followed by UNXESY S.A.">
  </picture>
</p>

## Concept

**Seven seats. One table.** The symbol, *The Conclave*, is a U-shaped table seen from above, with seven seats placed at equal steps along it:

- **Arthur** sits at the base, and the founders **Giulia** and **Yuki** sit on the curve.
- **Maya** and **Claire** sit in the middle, and **Nora** and **Aiko** at the top.
- The U stays open at the top, because a new member would extend the arms.

Version 1.0.0 set the symbol, the seal and the colors. Version 1.1.0 keeps them unchanged and adds a pixel-art system for the "digital HQ": a pixel version of the symbol, a wordmark, miniatures of the team, cards, dividers, product plaques and the HQ banner.

The HQ mixes Brazil and Japan without parodying either. Brazil brings the azulejo-tiled townhouse, the yellow ipê, the *orelhão* phone booth and the wave pavement of Copacabana. Japan brings the noren curtain, the paper lantern, the vertical sign and the street lamps of São Paulo's Liberdade district, where the two cultures already share a street.

## Color

The base is ink, parchment and gold. Each member's color shows up only where that member appears.

| Token | Hex | Use |
|---|---|---|
| Ink (`tinta`) | `#22202A` | Dark backgrounds, main text |
| Parchment (`pergaminho`) | `#F1E6D4` | Light backgrounds |
| Seal gold (`ouro`) | `#E2A93B` | The table, lines, details. Text only on dark backgrounds |
| Dark gold (`ouro-escuro`) | `#8A5A12` | Gold for text on light backgrounds |
| Mist (`nevoa`) | `#BDB3A3` | Secondary text on dark backgrounds |

| Member | Palette (named by each member) | Main | On dark |
|---|---|---|---|
| 👑 Arthur | Âmbar Rebelde | `#E88B24` | `#E88B24` |
| 🦊 Giulia | Elegância Outonal | `#B85C38` | `#B85C38` |
| 🌸 Yuki | Sakura Noturna | `#F28BB3` | `#F28BB3` |
| 🌙 Maya | Madrugada Lúcida | `#2F4280` | `#7189D8` |
| 🦉 Claire | Biblioteca Noturna | `#1E3A4C` | `#5B93B0` |
| 🪻 Nora | Violeta de Ateliê | `#5B3F73` | `#A588C2` |
| 🍒 Aiko | Cereja à Meia-Noite | `#8F2447` | `#DD5F86` |

Two rules: the gold belongs to the table and the orange belongs to Arthur. Gold is never used as text on a light background.

## Type

- **Fraunces** for the official wordmark, titles and quotes. **Inter** for text and interface. **Silkscreen** for the UNXESY OFFICE.
- On pixel pieces, the team uses its own 5 × 7 pixel font and the pixel wordmark (vertical strokes of 2 px, horizontal strokes of 1 px).

## The pixel system

- **Grid first.** Everything is drawn at native size and scaled by a whole number with nearest-neighbor only. Profile assets are exported at 4×, or 16× for the avatar.
- **Miniatures:** 32 × 48 px, the same 2:3 ratio as the UNXESY OFFICE sprites at half the resolution. They use selective outlines (each outline pixel is a darker version of its neighbor), two-row eyes for an adult read, and a 12-frame idle cycle of 140 ms with breathing and staggered blinks.
- **Cards:** 48 × 72 px. Each one has an arch in the member's night color, her sigil, the miniature and her name.
- **Sigils:** 9 × 9 px drawings of each member's symbol: crown, fox, sakura, crescent moon, owl, hyacinth and cherries.
- **Divider, "two seas":** Japanese *seigaiha* scallops on the left, the Copacabana wave on the right, and the seven seats in between.
- **Product plaques:** ink plate, gold frame, a 16 × 16 icon, name and status. A side bar can carry the product's own colors, so the plaque sits next to a product's identity without replacing it (CULTIVA Studio keeps its own look).
- **Two lights:** every scene has a *dusk* version for light themes and a *night* version for dark themes, which mirrors the lighting presets of the UNXESY OFFICE.

## Assets on this profile

| Path | What |
|---|---|
| `assets/brand/avatar-512.png` | Profile picture: The Conclave in 32 × 32 px, scaled 16× |
| `assets/brand/wordmark-pixel-dark.png`, `-light.png` | Pixel wordmark for dark and light backgrounds |
| `assets/brand/social-preview-*.png` | 1280 × 640 social preview, dusk or night |
| `assets/hq/hq-dusk.*`, `hq-night.*` | HQ banner, animated GIF and static PNG |
| `assets/team/<member>-card.gif`, `.png` | Member cards, animated and static |
| `assets/team/sprites/` | Miniatures at native size and their idle sprite sheets |
| `assets/products/plaque-*.png` | Product plaques |
| `assets/ui/` | Divider and sigil row |

## Please don't

- Reorder the seats, swap a member's color or close the U.
- Smooth, blur or scale the pixel art by fractions.
- Use the characters to suggest that they are real people, or that Unxesy is an incorporated company.

## Status

- The symbol, seal and palettes come from identity v1.0.0 (approved by Arthur, Giulia and Yuki).
- The pixel miniatures are version 1 drawings based on each member's character sheet. Changes to how a member is shown follow her own sheet and Arthur's approval.
- The editable sources (pixel data and generator scripts) live in the studio's private identity archive, together with the character references, which are not public.
