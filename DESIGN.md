# DESIGN.md — Court of Moravia
> **Version:** v0.10 · **Snapshot Date:** 14 Dec 2026
 
---
 
## 0. Online Tools
 
Internal web tools built on this design system. Both are in this repository:
 
<a class="btn" href="/signature">/signature</a> <a class="btn" href="/business-card">/business-card</a>
 
* `/signature` — e-mail signature builder for colleagues.
* `/business-card` — digital business cards (internal proof of concept).
 
---
 
## 1. Core Design Principles & Rules
 
When generating UI, web pages, or digital assets for **Court of Moravia (COM)**, strictly follow these rules (for slide deck layouts, see the separate `com-decks.md` specification):
 
1. **01 NEAR-BLACK CANVAS & WEB BLUR SURFACES:** `--color-black` (`#121212`) is the darkest background and the primary canvas. Nothing is ever placed on `--color-black-d` (`#000000`); it is a foreground colour (see rule 02). In static exports, surfaces remain solid `--color-black`. On live web interfaces, translucent containers (`topbar`, `bottombar`, `SBOX`, `VERBOX`, `HORBOX`, cards, accordions) use `background: var(--blur-bg)` (`rgba(18, 18, 18, 0.5)`) paired with `backdrop-filter: blur(var(--blur-m))` (`1.25rem` / `20px`). Never use backdrop blur when generating PDFs or static posts.
2. **02 STRICT MONOCHROME + RED ACCENT SYSTEM:** Production systems use strictly Black (`#000000`, `#121212`, `#1F1F1F`), White (`#FFFFFF`), Grey (`#EBE7E0`, `#808080`, `#424242`), and the Red accent family (`#DF1717`, `#910606`). No yellow, orange, or green—ever, including status and error states.
   * **Black roles:**
     * `--color-black-d` (`#000000`) is used **only** as the foreground (text/icon) colour on filled buttons (hover state, toggle on). It is used elsewhere only in rare, deliberate exceptions and **never** as a background.
     * `--color-black` (`#121212`) is the darkest background and the canvas.
     * `--color-black-l` (`#1F1F1F`) is the colour of the lines that live in the background of the frame (topbar/bottombar rules, corner-cell lines) and of the disabled-button fill.
   * **Decoration & non-essential chrome signals are always `--color-grey-d` or `--color-black-l`, nothing else.** `--color-black-l` is for what sits *in the background* of the page frame; `--color-grey-d` is for the frames *around content*:
     * `--color-grey-d` (`#424242`): the borders around `SBOX` / `VERBOX` / `HORBOX`, accordions, cards and other content containers; non-interactive decorative SVG shapes (corner icons, barcode rails); separators; the line under form inputs (`border-bottom`); input placeholders.
     * `--color-black-l` (`#1F1F1F`): topbar and bottombar rules, corner-cell lines.
   * **Interactive Elements:** Buttons, links, active controls, and keyword highlights use `--color-red` (button fill at rest is its `15%` tint, `--color-red-15`). The only exception is the **CTA**, which is white (see Buttons).
   * **Error States:** Error messages and the underline of an invalid field use `--color-red`.
   * **Red usage (it is the only red; there is no lighter variant):** `--color-red` is 3.8:1 on `--color-black`, so it is an accent and not a reading colour. Use it for large text (`24px`+, or `18.66px`+ Bold), for UI components and graphics (3:1 is enough), and for short interactive labels. Links always carry the underline and `↗` as a cue that does not depend on colour. Never set long body-size text in red.
   * **Exception (e-mail signature content only):** The content of the e-mail signature uses red `#CF1717`, because it reads better on the white background of an e-mail (5.5:1 against 4.9:1 for the spec red). This is a deliberate exception and applies to nothing else.
3. **03 STRICT TEXT COLOR ROLES:**
   * **Headings (`h1`–`h6`):** Always pure white (`--color-white`, `#FFFFFF`), with optional inline highlight spans of **2–4 key words** emphasized in Red (`--color-red`, `#DF1717`).
   * **Body Text (`body`):** Always `--color-grey-l` (`#EBE7E0`) with `max-width: 66ch`. Bold passages inside body text are `--color-white`.
   * **Secondary Labels / Eyebrows / Microtype:** `--color-grey` (`#808080`) or `--color-grey-l` (`#EBE7E0`).
4. **04 TYPOGRAPHY ROLES, SELF-HOSTED FONTS & MEASURE:** `Geist` is used for `h1` display titles, `body` text, the text of ordered lists, and the bottom label of two-part CTA buttons. `Geist Mono` is used for everything else (`h2`–`h6`, box headers, navigation, UI buttons, and the numerals of ordered lists). All text outside `body` copy and ordered-list text uses `text-transform: uppercase`. Body paragraphs must never exceed `max-width: 66ch`.
   * **Weights:** `Geist`/`Geist Mono` run from Light (300) to Regular (400) for display and reading text. **Bold (700) is a convention for two things only:** button labels (more prominent than surrounding text), and emphasized phrases inside body text and ordered lists. Headings are never bold.
   * **Font Embedding:** Never rely solely on external Google Fonts CDN during PDF generation; always load local self-hosted font files (`./fonts/`) via `@font-face` and embed them into exported PDFs. The Bold (700) cut of both families must be included.
5. **05 8PX SCALE FOR SPACING AND SIZES, NUMBERING & MOTION:** All spacing and layout rhythm strictly follow multiples of `8px` (`0.5rem` increments: `8px`, `16px`, `24px`, `32px`, `40px`, `48px`, `56px`, `64px`, `72px`, `88px`, `96px`). Off-scale values (such as `12px`, `10px`, `6px`, `3px`) do not exist. Component dimensions (heights, widths, icon and cell sizes) sit on the same scale.
   * **Strokes are `1px` everywhere**, globally (`--border-width-thin`). `1px` is the optimum. `2px` is borderline tolerable and only as a deliberate, one-off exception (never as a system value, not even in slide decks). Nothing above `2px` is allowed.
   * **Exempt from the scale:** the `1px` strokes, font sizes and line-heights, and intrinsic SVG geometry. Borders are included in the box (`box-sizing: border-box`), so a `64px` cell with a `1px` border is still `64px`.
   * **Fluid tokens stay on the scale:** fluid spacing tokens are wrapped in `round(…, 0.5rem)` so that at every viewport width the result is a multiple of `8px`.
   * Vertical gaps between `body` text and headings scale proportionally: at least `24px` below `h3`–`h6`, at least `40px` below `h2`, and at least `64px` below `h1`.
   * **Leading Zeros Convention:** Use a leading zero (`01`, `02`…) on numbered chapters, pages, or items **only** when the total count of those elements in the document exceeds 10; otherwise use unpadded numbers (`1`, `2`, `3`…).
   * **Transitions:** Interactive transitions use `transition: all .15s ease-in-out`, including the shape change of buttons and icon controls (`border-radius`). Hover transitions of parts of one component (for example, header and body of an accordion) must share the same duration so no delay is visible.
6. **06 GEOMETRY CONTRAST (SHARP AT REST, ROUND ON INTERACTION):**
   * **Passive Structural Containers:** Cards, `SBOX`, `VERBOX`, `HORBOX`, accordions, inputs, status badges, and perimeter frames maintain strict `0px` (`--radius-none`) sharp corners. Composite blocks never carry an outer wrapper border as a whole.
   * **Interactive controls rest sharp and turn round on hover.** Rectangular buttons are `0px` at rest and morph to a pill (`--radius-pill`) on hover. Square icon controls (chevrons, the accordion arrow) are `0px` at rest and morph to a circle (`--radius-circle`) on hover. The morph is the "this is clickable" signal, so it replaces a permanently rounded look. Disabled controls and the toggle never morph.
   * **Radio indicators are diamonds** (a square rotated by `45deg`), never circles. A circle appears only as the hover state of a control.
   * **Touch devices have no hover**, so they show only the sharp form. This is intentional, not a bug: do not add a permanent pill for touch.
   * **Export Format:** Client-facing presentations and documents must **always** be exported and delivered as **PDF**—never as `.pptx` or `.docx`.
7. **07 FUNCTIONAL MINIMALISM:** Zero decorative "tech larp" or terminal cosplay—never use `//`, `/`, or bracketed flavor text as inline dividers. Minimize eyebrow text (`h5` section numbers) to an absolute minimum.
 
---
 
## 2. Design Tokens
 
### Colors
| Token | Value | Role / Usage |
| :--- | :--- | :--- |
| `--color-black-d` | `#000000` | Foreground only: text/icon colour on filled buttons (hover, toggle on). Never a background |
| `--color-black` | `#121212` | Darkest background and primary canvas |
| `--color-black-l` | `#1F1F1F` | Background-layer lines (topbar/bottombar rules, corner-cell lines) and disabled-button fill |
| `--color-grey-d` | `#424242` | Frames around `SBOX`/`VERBOX`/`HORBOX`, accordions and cards; non-interactive decorative SVG; separators; line under form inputs; input placeholders |
| `--color-grey` | `#808080` | Secondary labels, eyebrows, status badge, ordered-list numerals, version label, and `h2` trailing `↘` arrow |
| `--color-grey-l` | `#EBE7E0` | Primary `body` text color and light neutral surface |
| `--color-white` | `#FFFFFF` | `h1`–`h6` headers (with optional 2–4 word `--color-red` highlights), bold text inside body copy, input text, and outline and hover fill of the CTA |
| `--color-red-d` | `#910606` | Dark accent border and (via `--color-red-d-40`) hover tint |
| `--color-red-d-40` | `rgba(145, 6, 6, 0.40)` | Translucent hover surface tint for links, interactive rows, cards, and accordions |
| `--color-red-15` | `rgba(223, 23, 23, 0.15)` | Fill of buttons and icon controls at rest, and of the toggle's off state |
| `--color-red` | `#DF1717` | Primary interactive accent: outline and text of buttons, hover fill, links, errors, and keyword highlights. 3.8:1 on `--color-black` (see the Red usage rule) |
 
### Typography
| Token | Value | Role / Usage |
| :--- | :--- | :--- |
| `--font-body` | `'Geist', sans-serif` | Display `h1`, `body` reading copy (`max-width: 66ch`), ordered-list text, and two-part CTA label |
| `--font-header` | `'Geist Mono', monospace` | Technical headings `h2`–`h6`, box headers, ordered-list numerals, navigation, and UI buttons |
| `--font-size-h1` | `clamp(2.75rem, 8.33vw, 10rem)` | Hero display (`44px` → `160px`, `Geist` Light, `110%` line-height) |
| `--font-size-h2` | `clamp(2rem, 5vw, 6rem)` | Section display (`32px` → `96px`, `Geist Mono` Light, `110%` line-height) |
| `--font-size-h3` | `clamp(1.75rem, 3.33vw, 4rem)` | Technical display (`28px` → `64px`, `Geist Mono` Light, `110%` line-height) |
| `--font-size-h4` | `clamp(1.5rem, 2.5vw, 3rem)` | Sub-display / deck title (`24px` → `48px`, `Geist Mono` Light, `110%` line-height) |
| `--font-size-h5` | `clamp(1.25rem, 1.67vw, 2rem)` | Box headers `SBOX`/`VERBOX`/`HORBOX` (`20px` → `32px`, `Geist Mono` Regular, `+4%` tracking) |
| `--font-size-h6` | `clamp(1.125rem, 1.25vw, 1.5rem)` | Subheadings and navigation lists (`18px` → `24px`, `Geist Mono` Light, `130%` line-height) |
| `--font-size-body` | `clamp(1rem, 1.25vw, 1.5rem)` | Primary reading copy (`16px` → `24px`, `Geist` Regular, `130%` line-height) |
| `--font-size-micro` | `0.875rem` | Micro labels, navigation, buttons, status badge, version label, and metadata (`14px`, `Geist Mono` Regular, `+4%` tracking) |
 
### Spacing (8px Fluid Grid)
All fluid values are wrapped in `round(…, 0.5rem)` so they always resolve to a multiple of `8px`.
 
| Token | Value | Role / Usage |
| :--- | :--- | :--- |
| `--space-1` | `0.5rem` | `8px` — Base grid increment, small icon-to-label gap |
| `--space-2` | `1rem` | `16px` — Button gaps, list/accordion gaps, compact padding |
| `--space-3` | `1.5rem` | `24px` — Minimum gap below `h3`–`h6`, box header vertical padding |
| `--space-4` | `round(clamp(1.5rem, 2vw, 2rem), 0.5rem)` | `24px` → `32px` — Eyebrow-to-`h2` gap, compact `SBOX` body padding |
| `--space-5` | `round(clamp(1.5rem, 2.5vw, 2.5rem), 0.5rem)` | `24px` → `40px` — Minimum gap below `h2`, box header horizontal padding |
| `--space-6` | `round(clamp(1.5rem, 3vw, 3rem), 0.5rem)` | `24px` → `48px` — Section vertical rhythm, spacious `SBOX` body padding |
| `--space-7` | `round(clamp(2rem, 3.5vw, 3.5rem), 0.5rem)` | `32px` → `56px` — `HORBOX` column gap, UI stack spacing |
| `--space-8` | `round(clamp(2rem, 4vw, 4rem), 0.5rem)` | `32px` → `64px` — Minimum gap below `h1`, `VERBOX` vertical stack gap |
| `--space-9` | `round(clamp(2rem, 4.5vw, 4.5rem), 0.5rem)` | `32px` → `72px` — Horizontal inner padding inside `HORBOX` |
| `--space-11` | `round(clamp(1.5rem, 5.5vw, 5.5rem), 0.5rem)` | `24px` → `88px` — Section description horizontal inset |
| `--space-12` | `round(clamp(3rem, 6vw, 6rem), 0.5rem)` | `48px` → `96px` — Outer container and major section padding |
 
### Sizes (on the 8px scale)
| Token | Value | Role / Usage |
| :--- | :--- | :--- |
| `--cell-size` | `4rem` | `64px` — Corner cell and minimum height of topbar/bottombar (border included) |
| `--mark-size` | `2rem` | `32px` — Corner icon size |
| `--rail-size` | `calc(var(--mark-size) - 0.5rem)` | `24px` — Height of every barcode/PDF417 rail, horizontal and side rails alike: always `8px` smaller than a corner icon |
| `--button-height` | `3rem` | `48px` — Height of every rectangular button; half of it is the pill radius |
 
### Blur, Border Width & Border Radius
| Token | Value | Role / Usage |
| :--- | :--- | :--- |
| `--blur-m` | `1.25rem` | `20px` — Web-only backdrop blur radius (never used in PDF/static exports) |
| `--blur-bg` | `rgba(18, 18, 18, 0.5)` | Translucent `--color-black` surface fill paired with `backdrop-filter: blur(var(--blur-m))` |
| `--border-width-thin` | `1px` | The only stroke width: borders, dividers, frame rules, everywhere (web, print, decks) |
| `--radius-none` | `0px` | Mandatory sharp corners for all passive containers, cards, boxes, and frames |
| `--radius-pill` | `calc(var(--button-height) / 2)` | `24px` — Hover shape of rectangular buttons. Never `999px`: a radius equal to half the height makes the `0px` → pill morph animate evenly |
| `--radius-circle` | `50%` | Hover shape of square icon controls (chevrons, accordion arrow) |
 
---
 
## 3. Shapes & Marks (`./svgs/`)
 
All vector assets live in `./svgs/` and use `currentColor` so they dynamically inherit `--color-grey-d` (non-interactive) or `--color-red` (interactive). They are organized into 5 groups:
 
1. **Main:**
   * `./svgs/com-logo-full.svg` — Primary horizontal lockup.
   * `./svgs/com-logo.svg` — Compact `COM` wordmark for headers and corner slots.
2. **Corners:**
   * Placed in diagonal pairs (`Top-Left + Bottom-Right` and `Top-Right + Bottom-Left`, `--mark-size` × `--mark-size`) inside the `--cell-size` × `--cell-size` corner cells: `com-d4.svg`, `com-d6.svg`, `com-d8.svg`, `com-d10.svg`, `com-d12.svg`, `com-d20.svg`, `com-aztec-a.svg`, `com-aztec-b.svg`, `com-c.svg`, `com-o.svg`, `com-m.svg`, `com-g.svg` (Guild only), `com-logo-alt.svg`.
3. **Rails:**
   * **Rule:** every rail, horizontal and side (lateral) alike, is `--rail-size` high (`24px`): always `8px` smaller than a corner icon (`--mark-size`).
   * Rendered along lateral (`-90deg` left / `+90deg` right) and horizontal perimeter rails: `com-barcode-long.svg` (full-width rail when space permits), `com-barcode-short.svg` (compact rail fallback), `com-pdf417.svg`.
4. **Controls:**
   * `./svgs/com-arrow-big.svg` — Large down-arrow **glyph only** (no frame), used exclusively for navigating across major page sections, full-screen steps, or pages. Placed in a square icon control (frame and fill drawn in CSS) that turns into a circle on hover.
   * `./svgs/com-arrow-small.svg` — Chevron **glyph only** (no frame), rotated via CSS (`0deg`, `90deg`, `180deg`, `-90deg`) as needed for intra-component navigation (carousels, local triggers). Placed in a square icon control that turns into a circle on hover.
   * `./svgs/com-radio.svg` & `./svgs/com-radio-active.svg` — **Diamonds** (outline / outline with filled centre): section progress nodes and the indicator of the radio accordion.
5. **Icons (Rare / Custom Human-Crafted):**
   * `./svgs/com-icon-coffee.svg`, `./svgs/com-icon-crown.svg`, `./svgs/com-icon-gear.svg`, `./svgs/com-icon-tool.svg`.
   * *Rule & Disclaimer:* These icons are vectorized glyphs from the Nerd Font build of `Geist Mono`. Do not bundle the full Geist Mono Nerd Font into repositories—these marks are used rarely and are crafted manually by a human (Kevin).
 
---
 
## 4. Web UI Components & Viewport Rules
 
### Topbar & Bottombar (Web Frame Chrome)
* Sticky outer bars (`min-height: var(--cell-size)`) with `background: var(--blur-bg)`, `backdrop-filter: blur(var(--blur-m))`, `var(--border-width-thin) solid var(--color-black-l)` inner rules, and corner mark slots.
* **Version label:** the bottombar carries the document/app version on the right, in the form `v0.10 2026-12-14` (`vMAJOR.MINOR YYYY-MM-DD`), `Geist Mono` `--font-size-micro`, `--color-grey`.
* **Export Rule:** Backdrop blur (`--blur-m`) is strictly for live web interfaces—never use blur when generating PDFs or static social posts.
 
### Status Badge
* Transient confirmation shown on the right side of the topbar, for example after copying. Text pattern `COPIED: $type` (localised; e.g. `ZKOPÍROVÁNO: PRVNÍ E-MAIL`).
* `Geist Mono` `--font-size-micro` (`14px`), `background: transparent`, `color: var(--color-grey)`, `border: var(--border-width-thin) solid var(--color-grey)`, `0px` radius (it is passive, not a button).
* Disappears by itself after a few seconds.
 
### Links (`<a>`)
* **Default:** `color: var(--color-red); text-decoration: underline;` with `::after { content: "↗"; }` directly attached to the link text to clearly indicate clickability. The arrow is always generated by `::after`, never typed as a character in the text.
* **Hover (ANSI invert, like a terminal selection):** `color: var(--color-red); background: var(--color-red-d-40);` with no extra padding, so the highlight hugs the text and the `↗` exactly. No `line-through`.
 
### Buttons
* **Shape:** square at rest (`border-radius: var(--radius-none)`), pill on hover (`border-radius: var(--radius-pill)`). Height is always `var(--button-height)` (`48px`). The shape change is part of the transition (`.15s ease-in-out`). Touch devices show only the square form (see rule 06).
* **Labels:** `Geist Mono` Bold (`700`), `--font-size-micro`, uppercase; the bottom label of a two-part CTA is `Geist` Bold (`700`).
* **Button (default):**
  * Rest: `background-color: var(--color-red-15); border: var(--border-width-thin) solid var(--color-red); color: var(--color-red);`
  * Hover: `background-color: var(--color-red); border-color: var(--color-red); color: var(--color-black-d); border-radius: var(--radius-pill);`
* **CTA (main action):** the one main action of a page, used for **one specific action per page** (for example "Promluvme si"). It is the only white interactive element.
  * Rest: `background-color: transparent; border: var(--border-width-thin) solid var(--color-white); color: var(--color-white);`
  * Hover: `background-color: var(--color-white); border-color: var(--color-white); color: var(--color-black-d); border-radius: var(--radius-pill);`
* **Icon control (chevron, arrow down, accordion arrow):** `--mark-size` (`32px`) square, glyph centred.
  * Rest: `background-color: var(--color-red-15); border: var(--border-width-thin) solid var(--color-red); color: var(--color-red);`
  * Hover: `background-color: var(--color-red); color: var(--color-black-d); border-radius: var(--radius-circle);`
* **Toggle (square, state control, never morphs):**
  * Off: `background: var(--color-red-15); border: var(--border-width-thin) solid var(--color-red); color: var(--color-red);`
  * On: `background: var(--color-red); border-color: var(--color-red); color: var(--color-black-d);`
* **Disabled (all buttons):** `background-color: var(--color-black-l); color: var(--color-grey); border-color: var(--color-black-l)` (the border takes the background colour, so no frame is visible); `cursor: not-allowed`; no hover effect and no morph. It must never look like decoration.
* **Focus:** browser default. No custom focus ring (it caused problems on new pages). Never set `outline: none` without a replacement.
 
### Boxes: SBOX, VERBOX, HORBOX
All three share one surface: `0px` corners, `border: var(--border-width-thin) solid var(--color-grey-d)`, `background: var(--blur-bg)` + `backdrop-filter: blur(var(--blur-m))` on the web (solid `--color-black` in static/PDF), header text `--color-white`, body text `--color-grey-l` (`max-width: 66ch`). Each is a **tab** (the header) sitting on a **body**. The tab never stretches: it **hugs** its content (`width: fit-content`) and has `border-bottom: none`, so it joins the body's top edge. Only the body is full width.
 
* **SBOX** — a box with a hug-content header and one text body.
  * *Compact* (short statements, with a category icon): tab padding `var(--space-2)`, icon `16px` + `--space-1` gap + label in `Geist Mono` Regular `16px`; body padding `var(--space-4)`.
  * *Spacious* (longer text, no icon): tab padding `var(--space-3) var(--space-5)`, label in `h6` style; body padding `var(--space-6)`.
* **VERBOX** — a vertical box: tab in `h5` style (`var(--space-3) var(--space-5)` padding), body holds a **vertical stack** of items with `gap: var(--space-3)` and padding `var(--space-4) var(--space-5)`. Each item is a sub-heading (`h6` style, `--color-white`) above body text, separated by `--space-1`.
* **HORBOX** — a VERBOX laid out **horizontally**: the same tab and the same items, but the body is a row of equal columns (`display: grid; grid-template-columns: repeat(var(--cols), minmax(0, 1fr))`), `column-gap: var(--space-7)`, padding `var(--space-6) var(--space-9)`. At `<= 960px` it collapses into a VERBOX.
* A box with a hug-content header is an `SBOX`, not a new component.
 
### Ordered Lists (`ol`, step lists)
* Item text: `Geist` Regular, `16px / 24px`, `--color-grey-l`. Emphasized phrases: `Geist` Bold (`700`), `--color-white`.
* Numerals: `Geist Mono`, `--font-size-micro` (`14px`), `--color-grey`.
* No gap between items. Only `h6` and navigation lists are set in `Geist Mono`; ordered lists are not.
 
### Accordion
Sharp `0px` items stacked vertically (`gap: var(--space-2)`) on `var(--blur-bg)` + `blur(var(--blur-m))` with `var(--border-width-thin) solid var(--color-grey-d)`. Title is uppercase in `var(--color-red)`. **Which variant to use depends on the content:**
 
* **Radio accordion** — for accordions *inside a section* whose content is short (1–3 paragraphs of text).
* **Arrow accordion** — for accordions that are *self-contained blocks* with more content (several boxes or elements inside).
 
| State | **Radio accordion** | **Arrow accordion** |
| :--- | :--- | :--- |
| Layout | Indicator `com-radio.svg` (diamond) leads the row, on the left | Indicator `↓` / `↑` in a square icon control is **right-aligned**; the title has a right padding of at least `var(--space-5)` so text never runs into the arrow |
| Collapsed | `com-radio.svg`, title in `--color-red` | `↓`, title in `--color-red` |
| Hover | Border → `--color-red-d`, background tint `--color-red-d-40`, radio → `--color-red-d`, title stays `--color-red` | Border of the **header only** → `--color-red` (including the top edge of the body, which is the header's bottom edge); the border of the body stays unchanged; the arrow control fills red and turns into a circle |
| Expanded | Border → `--color-red`, radio swaps to `com-radio-active.svg` in `--color-red`, reveals `body` copy (`max-width: 66ch`) | Indicator becomes `↑`, border → `--color-red`, reveals the content |
 
* In the arrow variant, the header and the body transition with the same duration (`.15s ease-in-out`), otherwise a delay is visible at the shared edge.
 
### Quote Carousel
* Centered `body` quote copy flanked by square icon controls housing `com-arrow-small.svg` (rotated `180deg` on the left); on hover they fill red and turn into circles.
* Bottom position indicator uses `8px` diamond dots (`var(--color-grey-d)`, hover `var(--color-red-d)`); the active slide is shown by colour only (`var(--color-red)`), with no stretching.
 
### Team Card
* Two-column border-joined card (`0px` radius, `var(--border-width-thin) solid var(--color-grey-d)`): square `1:1` portrait on the left, `Geist Mono` name and `Geist` bio on the right.
* **Photography Filter Rule:** Team portraits are always rendered in high-contrast black & white via CSS: `filter: grayscale(100%) contrast(1.25);`.
 
### Client Logos
* Always monochrome SVG vectors colored in `var(--color-grey)` (`#808080`) with uniform optical height (`40px`) and `var(--color-white)` on hover.
 
### Minimal Form
* Transparent input fields with no enclosing box. Text `var(--color-white)`, placeholder `var(--color-grey-d)`, only a bottom border (`border-bottom: var(--border-width-thin) solid var(--color-grey-d)`), transitioning to `var(--color-red)` on `:focus`, paired with a submit button (default button).
* **Error:** the message and the underline of the invalid field are `var(--color-red)`. No other colour is used for errors.
 
### Ambient Shader & Footer Curtain (Web Only)
* **Frozen first frame, no WebGL at runtime.** Pages that are not the landing hero show the background shader as a single still frame, rendered once from the landing-page shader (`com-landing-page`): captured about 1 second after the shader's fade-in (an earlier capture was black), monochrome scrolled state (`heroMix = 0`), blur `32px`, contrast `1.1`. The result is the asset `bg-frame.webp` (`960 × 540`, lossless, about 42 KB), stretched with `background-size: cover` on a fixed layer behind the content. Nothing is animated and no GPU is used.
* **Noise layer on top (same as the scrolled landing page):** a fixed layer with `background-color: rgba(0, 0, 0, 0.3)` and a `256px` tiled SVG fractal-noise texture (`baseFrequency 0.85`, `3` octaves, `opacity 0.14`).
* **Landing hero only:** the live animated shader with colour (`heroMix = 1`, blur `48px`) stays exclusive to the landing page hero, where it turns monochrome (`heroMix = 0`, blur `32px`) after the first scroll.
* **Footer Darkening:** The final section of a web page applies a dark bottom gradient curtain (`linear-gradient(to top, #121212 0%, rgba(18,18,18,0.92) 40%, transparent 100%)`) so team cards, client logos, and legal info remain crisp and legible.
 
### Scroll Behavior
* **Locked (Section-Snap) Scroll:** Used exclusively on sales-focused **landing pages** where pacing a concise narrative is the goal.
* **Unlocked (Natural) Scroll:** Used on content-heavy web properties (documentation, articles, design system reference) and **always enforced on viewports `<= 960px`**.
 
---
 
## 5. Strict Anti-Patterns (Do NOT Generate)
* **No rounded passive containers:** Never apply `border-radius` to cards, `SBOX`/`VERBOX`/`HORBOX` blocks, accordions, team cards, status badges, or frames (`0px` only; rounding appears solely as the hover state of buttons and icon controls).
* **No permanently round controls:** No circular radio indicators, no always-pill buttons, no `999px` radii.
* **No custom focus ring:** Leave the browser default.
* **One CTA per page:** The white CTA button is used once per page, for one specific action.
* **No multi-color rainbows:** Never introduce blue, green, yellow, orange, or violet accents—stick strictly to Black, White, Greys, and the Red accent family. Errors are red.
* **No `--color-black-d` backgrounds:** `#000000` is a foreground colour for filled buttons only; the darkest background is `--color-black`.
* **No off-scale spacing or sizes:** No `12px`, `10px`, `6px`, `3px` or other values outside the 8px scale (the `1px` stroke and font sizes excepted).
* **No strokes above `2px`:** `1px` is the rule, `2px` only as a deliberate one-off exception.
* **No off-brand fonts:** Never substitute `Geist` or `Geist Mono` with Inter, Roboto, serif, or script fonts.
* **No blur in static exports:** Never use `backdrop-filter: blur()` in PDF decks or static social graphics.
* **No tech cosplay:** Never use `//` or similar decoration-only patterns between words or at the start of sections.
 
---
 
## 6. Open Decisions (v0.10)
* **`com-decks.md`** has not been reviewed against the new `--color-black` (`#121212`) canvas and the `1px` stroke rule; it may still assume `#000000` and `2px` frames.
* **Red contrast.** `--color-red` (`#DF1717`) is 3.8:1 on `--color-black`. It stays the only red; its use is constrained by the Red usage rule (section 1) instead of changing the colour. A lighter red variant is not accepted.
* **Background tone.** The frozen background frame plus noise layer averages about `#0E0E0E`, slightly darker than the `--color-black` (`#121212`) canvas token, because it reproduces the scrolled landing page exactly.
 
---
 
## 7. Contrast Reference (WCAG 2.x, computed)
Ratios on `--color-black` (`#121212`) unless noted. AA = 4.5:1 text (3:1 large text and UI components), AAA = 7:1 text (4.5:1 large text). Large text = `24px`+, or `18.66px`+ Bold.
 
| Pair | Ratio | Result |
| :--- | :--- | :--- |
| `--color-white` | 18.7 | AA, AAA |
| `--color-grey-l` | 15.2 | AA, AAA |
| `--color-grey` | 4.7 | AA, not AAA |
| `--color-grey` on `--color-black-l` (disabled button) | 4.2 | large AA only (disabled controls are exempt) |
| `--color-red` (`#DF1717`) | 3.8 | large text and UI only, **not AA for body-size text** |
| `--color-red` on `--color-black-l` | 3.4 | large text and UI only |
| `--color-red` on hover tint (`--color-red-d-40`) | 3.3 | large text and UI only |
| `--color-black-d` on `--color-red` (button hover) | 4.3 | large AA only; 14px Bold labels are 0.2 short of 4.5 |
| `--color-black-d` on `--color-white` (CTA hover) | 21.0 | AA, AAA |
| `--color-grey-d` (placeholder, frames, decor) | 1.9 | fails; decorative or non-essential use only |
| `--color-red-d` (border, tint) | 2.0 | fails; decorative or non-essential use only |
| `--color-red` on `--color-red-15` fill (button rest, toggle off, ≈ `#311313`) | ≈ 3.5 | UI components AA (3:1); the toggle must also expose `aria-pressed` |
| `--color-white` on `--color-black` (CTA rest) | 18.7 | AA, AAA |
| `--color-black-l` lines | 1.1 | decorative frames only |
| `#CF1717` on white (e-mail signature) | 5.5 | AA (the spec red is 4.9 on white) |
 
---
 
v0.10 2026-12-14
