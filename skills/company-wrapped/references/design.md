# Design

Contents: Brand intake, What every Wrapped needs, Color, Presets, Type, Writing on a card, Check before showing.

## Brand intake

Ask for these, in order: a brand or design-system skill, a brand guide, the website, a logo, colors and fonts. Use the first one you get.

- A brand skill: load it, and follow it wherever it differs from this file.
- A guide or a website: write down the palette, the fonts and how much each color is used, and confirm them with the requester.
- Nothing: use a preset below and say which one.

## What every Wrapped needs

The format stays the same whatever the brand. The look is yours to design.

- **A story of cards.** 12 to 16 cards, one idea each (`card-catalog.md`). Each card: a small caps label, a big number or a title of five words or fewer, one line of about twelve words, at most three short snippets, and one visual.
- **Phone-shaped everywhere.** About 420 by 860 pixels with rounded corners, centered on a plain stage and scaled down to fit a short window, so it stays a card on a laptop. Under about 480 pixels wide it fills the screen, inside the phone's safe areas.
- **Moves like a story.** Progress bars across the top, one per card. Previous and next buttons; tap the right part of a card for next and the left for back; swipe; arrow keys, Home and End. `page.html#5` opens card 5.
- **Alive, but calm.** Big numbers count up when their card opens. Drawings move gently, and only on the open card. Respect reduced-motion settings, and add a no-motion switch (`page.html?still`) for screenshots.
- **Visuals drawn from the data.** Simple line drawings in the brand's style: bars per month, a year calendar with the busiest day lit, a ring for a share, bubbles or emoji sized by count (size by area, not width), a clock with a dot per late message, a podium, rosettes for awards, a from-and-to list.
- **One file.** Inline styles and scripts, no external scripts or network calls (fonts aside), so it works wherever it's opened or hosted.
- **Accessible.** Real text, labels on drawings, a working keyboard, WCAG AA contrast.

## Color

- Give each card one background ("ground") and rotate through a few: the brand's dark, its light, its signature color, a second brand color, a soft tint and, at most once, a loud accent. Avoid two neighbouring cards on the same ground.
- For each ground, pick a text color, a label color and a secondary text color. For highlights and drawings, the label or text color works on every ground.
- Use only the brand's colors. A color the brand doesn't have looks wrong to the team, even when it looks fine to you.
- Follow the brand's proportions: the colors that lead the brand should lead the deck.
- Check every text and ground pair: 4.5:1 for text, and 3:1 for text from 24px and for drawings. The ratio is (L1 + 0.05) / (L2 + 0.05), where L1 and L2 are the WCAG relative luminance of the lighter and the darker color. If the brand lists approved pairs, use only those.

## Presets

For a team with no brand to follow. Every pair below passes WCAG AA.

**Pop:** bold and playful. Bricolage Grotesque for titles and numbers, DM Sans for text.

| Ground | Background | Text | Label | Secondary |
|---|---|---|---|---|
| Dark | #141414 | #FFF8EC | #FFD84D | #B8B1A5 |
| Light | #FFF8EC | #141414 | #B3360F | #5C5650 |
| Signature | #FFD84D | #141414 | #141414 | #544718 |
| Second | #9CCBFF | #141414 | #0B3A75 | #21405F |
| Soft | #CFF5E3 | #141414 | #0E5C40 | #2E5446 |
| Loud | #FF5A36 | #141414 | #141414 | #3D1208 |

**Mono:** black, white and one blue. Space Grotesk and IBM Plex Sans.

| Ground | Background | Text | Label | Secondary |
|---|---|---|---|---|
| Dark | #0A0A0A | #FFFFFF | #7C9CFF | #A3A3A3 |
| Light | #FFFFFF | #0A0A0A | #2F5BEA | #555555 |
| Signature | #EDEDED | #0A0A0A | #2F5BEA | #4D4D4D |
| Second | #1F1F1F | #FFFFFF | #7C9CFF | #B0B0B0 |
| Soft | #F5F5F5 | #0A0A0A | #2F5BEA | #525252 |
| Loud | #2F5BEA | #FFFFFF | #FFFFFF | #EEF2FF |

**Soft:** pastels with a serif. Fraunces and Nunito Sans.

| Ground | Background | Text | Label | Secondary |
|---|---|---|---|---|
| Dark | #2B2A33 | #FFFDF8 | #F9C9B6 | #C9C4D6 |
| Light | #FFFDF8 | #2B2A33 | #9C3D63 | #5E5A6B |
| Signature | #CDEBD8 | #2B2A33 | #1D5E3F | #3F5A4C |
| Second | #F9D7C9 | #2B2A33 | #8A3A1E | #5E4A44 |
| Soft | #EFE9FF | #2B2A33 | #5A3FA6 | #57506E |
| Loud | #F48FB1 | #2B2A33 | #2B2A33 | #3D2A33 |

## Type

- A display font for titles and big numbers, a text font for everything else: the brand's, or the preset's.
- Titles in Title Case, five words or fewer. Labels in small caps with wide tracking.
- Big numbers are the heroes: 64px and up.
- Load fonts from Google Fonts, or inline them.

## Writing on a card

- A caps label, then a big number or a short title, then one line.
- One idea per card. If it needs a paragraph, it's the wrong card.
- Numbers as digits, with thousands separators.
- No source lines or footnotes.

## Check before showing

Screenshot every card at phone size with motion off, and one desktop-sized view. With Chrome:

```
chrome --headless=new --hide-scrollbars --window-size=1280,800 --screenshot=desktop.png "file:///path/to/page.html?still#1"
```

Chrome may not open windows narrower than about 500 pixels. For phone size, make a small page with one 390 by 800 iframe per card (`page.html?still#N`) and screenshot that instead. Look at every card for overflowing text, crowded snippets, a drawing covering text and low contrast.
