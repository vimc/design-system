# VIMC design system

The visual identity of the Vaccine Impact Modelling Consortium (VIMC), for its web tools.

The specification was mostly written by Claude, based on VIMC assets (the Dropbox folders containing logos, fonts favicons, brand colours).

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

## Headers with the landscape logo

`assets/Logos/vimc-logo-landscape.png` (`5609 × 1762 px`) has two geometric traits that headers must accommodate: the drop of circles spans the full height while the two-line wordmark occupies only `47%` of that height, and the wordmark sits below the vertical midpoint (`39.3%` to `86.3%` from the top edge, centred at `62.8%`) because the narrow tip of the drop rises above the text.

- **Keep the logo row on `surface` (`white`) with equal top and bottom padding.** Use symmetric vertical padding (for example `var(--space-4)`, `16px`, top and bottom) so the full drop mark sits evenly framed inside the bar. If a `vimc-navy` navigation or context bar is needed, place it as a separate horizontal band beneath the white logo bar rather than putting the logo on navy.
- **Give the logo enough height (`72–80px` in site headers, `56–64px` in compact bars or footers).** At typical icon heights (`32–44px`), the two-line wordmark becomes too small to read comfortably. Always set `width: auto` so the aspect ratio is preserved.
- **Align immediately adjacent dividers and titles to the wordmark's `62.8%` axis, not `50%`.** Plain `align-items: center` centres immediate neighbours against the full PNG height, leaving separators and tool names floating above "VACCINE IMPACT / MODELLING CONSORTIUM".
- **Match vertical separators to the wordmark span (`47%` of logo height).** A full-height divider emphasises the empty space beside the tip of the drop; sizing the rule to `0.47 × --logo-h` aligns its top and bottom edges directly with the cap height and baseline of the two-line wordmark.
- **Vertically centre right-hand header controls (`50%`) when horizontally separated.** Secondary metadata, user avatars or action buttons pushed to the far end of the header (`justify-content: space-between` with at least `var(--space-8)` horizontal gap) sit best vertically centred in the bar, provided there is enough horizontal space between them and the wordmark-aligned title that the two axes do not clash.

Reference CSS pattern (see `demo.html`):

```css
.header-inner {
  --logo-h: 72px; /* 72–80px primary header; 56–64px compact bar */
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--space-8); /* keeps centred right-hand items clear of the lockup */
  padding: var(--space-4) 0;
}

.brand-lockup {
  display: flex;
  align-items: center;
  gap: 20px;
}

.brand-lockup img {
  height: var(--logo-h);
  width: auto;
  display: block;
}

/* Top and bottom align with the two-line wordmark (39.3%..86.3% of --logo-h) */
.brand-divider {
  width: 1.5px;
  height: calc(var(--logo-h) * 0.47);
  margin-top: calc(var(--logo-h) * 0.256);
  background: var(--border-subtle, #c8d1e6);
}

/* Shifts adjacent lockup text (up to ~74% of --logo-h tall) onto the 62.8% wordmark centreline */
.brand-wordmark-aligned {
  margin-top: calc(var(--logo-h) * 0.256);
}

/* Distant right-hand controls omit the offset and stay vertically centred (50%) */
.header-meta {
  display: flex;
  align-items: center;
  gap: var(--space-4);
}
```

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
