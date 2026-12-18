# VIMC design system

The visual identity of the Vaccine Impact Modelling Consortium (VIMC), for its web tools.

The specification was mostly written by Claude, based on VIMC assets (the Dropbox folder containing logos, fonts favicons, brand colours).

The demo.html was generated based on the specification, by Gemini 4 Carbon.

## Name

- Write the name in full as **Vaccine Impact Modelling Consortium**, with British spelling ("Modelling", not "Modeling"). Shorten to **VIMC** after first use or where space is tight.
- The Packit instance is called **Reporting Portal**.

## Logo

- Alt text: "VIMC logo".
- Use `assets/Logos/vimc-logo-landscape.png` (the drop of circles beside the two-line wordmark) when the full name fits.
- Use `assets/Logos/vimc-mark.png` (the drop alone) only where the lockup cannot fit: avatars, square tiles, app icons. Never pair it with re-typed wordmark text.
- Another logo option is supplied `assets/Logos/vimc-logo-portrait.png` as the portrait option, which has the drop of circles with VIMC's full name underneath. Use it when a logo with the full name is called for, and vertical space is ample but horizontal is constrained.
- Place the logo on `white` / `surface` only. No reversed (white-out) version is supplied, so do not put it on `vimc-navy`, `vimc-blue` or photographs, and do not recolour it.
- Never stretch, add effects to, or re-arrange the circles of either file.
- Favicon variations are stored in `assets/favicons`.

## Colour

- The official palette is four colours: `vimc-blue` (#0077C2), `vimc-navy` (#203380), `white` and `black`. These come from the authoritative Vaccine Impact Brand Board pdf. Build interfaces from these.
- The logo artwork itself uses four slightly different blues — `logo-navy`, `logo-blue`, `logo-cyan`, `logo-sky`. Do not substitute them for the official colours in UI. These can be used for illustration and charts: any place that needs a larger colour palette.
- In use of colour always consider color contrast ratios and keep them compliant with WCAG AA.
- Pages are `surface` (white) with `ink` (black) body text and `heading` (navy) headings.
- `accent` (`vimc-blue`) marks the one primary action, links and selected states, with `on-accent` (white) text on it.
- `surface-tint` (`logo-sky`) is for callouts and highlighted rows; put `ink` or `heading` text on it, never `vimc-blue` body text (3.3:1).
- For chart series use the logo blues in order of lightness — `logo-navy`, `logo-blue`, `logo-cyan`, `logo-sky` — so neighbours differ in lightness, not just hue; label series directly rather than relying on colour.
- The brand files define no greys, status colours (success, warning, error) or dark theme. This is a clear avenue for further development of the design system. Designs should use success, warning, error, and grey colours self-consistently, and congruently with the existing palette.

## Type

- Set everything in Montserrat (`fonts/`, a variable font covering weights 100–900, with italics; SIL Open Font License, `fonts/OFL.txt`).
- Avoid using all weights since this requires more loading time. Stick to 2-4 weights in designs.
- Headings: `display`, `h1`, `h2`, `h3` in `heading` colour, weight 600–700.
- Body: `body` for running text, `body-small` for tables, metadata and captions.
- `label` is set in capitals with 0.08em tracking, echoing the uppercase wordmark; use it for eyebrows and column headers only, never for sentences.

## Spacing and shape

- Space on the 4px steps `space-1` (4), `space-2` (8), `space-4` (16), `space-8` (32).
- Corners: `radius-sm` on inputs and tags, `radius-md` on cards and dialogs, `radius-full` for pills and circular avatars — the logo is made of circles, so round shapes sit naturally beside it.

## Focus and accessibility

- Show keyboard focus with a 2px solid `focus-ring` (navy) ring offset by 2px of `surface`.
- Body text pairs: `ink` or `heading` on `surface` / `surface-tint`; `on-accent` on `accent`. All meet 4.5:1.

## Files in this export

| Path | What |
| --- | --- |
| `tokens.json` | All tokens with usage notes (colour, type, spacing, radius). |
| `tokens.css` | The same tokens as CSS custom properties, `@font-face` rules and a class per text style (`.display`, `.h1` … `.label`). Link it, keeping `fonts/` beside it. |
| `fonts/` | Montserrat variable font (roman and italic, weights 100–900) as WOFF2, with its SIL Open Font License. |
| `assets/` | Landscape and portrait logos and the drop mark, transparent PNG, favicons, with usage notes. |
| `demo.html` | Interactive sample page demonstrating all tokens, typography, logos, charts, and Reporting Portal components. |
