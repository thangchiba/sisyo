# g6-style tokens

Every colour, gradient and surface class of the style, light and dark. Type these values into the project's global
CSS (Tailwind v4: after `@import "tailwindcss";`) or its own token file. Keyframes and easings are in `motion.md`.

Names used here (`--c-*`, `surface-*`, `ink-*`, `gold`, `.g6-card`, `.led-line`, …) are the names the other files
refer to. A project may rename them (or map them onto its existing tone names), but then everywhere.

## 1. How the layers fit

```
variables     --c-gold-ink: #8a6211 (light) / #f6d58e (dark)       one set per theme, under :root
Tailwind      @theme inline { --color-ink-gold: var(--c-gold-ink) } a utility reads the variable where it is used
markup        text-ink-gold  bg-gold/12  ring-gold/40  bg-(image:--c-skylight)
tone scope    .tone-gold { --tone: #f2c76e; --tone-ink: var(--c-gold-ink) }  →  bg-tone/12 ring-tone/40 text-tone-ink
```

- **Light is the default; dark follows the device** unless the page sets `data-theme`. `[data-theme='light']` opts a
  subtree (or the whole page) out of dark, `[data-theme='dark']` forces dark.
- **`@theme inline`** (not plain `@theme`) for every colour that reads a `--c-*` variable: the utility then
  resolves the variable on the element it is used on, so a `data-theme` subtree re-themes everything inside it.
- **Tone fills, rings and glows are the same in both themes**; coloured TEXT and thin lines use the `ink-*` stop,
  which is deep gold on ivory (5.2–6.3:1) and the light itself on black.

The dark block is a custom variant used once, inside `:root`:

```css
@custom-variant theme-dark {
  @media (prefers-color-scheme: dark) { &:not([data-theme='light']) { @slot; } }
  &[data-theme='dark'], & [data-theme='dark'] { @slot; }
}
:root, [data-theme='light'] { color-scheme: light; /* light values of §2–§5 */ }
:root { @variant theme-dark { color-scheme: dark; /* dark values of §2–§5 */ } }
```

Do not use `theme-dark:` as a class on elements: it does not follow a theme picked with a toggle (`data-theme` on
`<html>`). Put per-theme values in `--c-*` variables instead and read them.

## 2. Surfaces and lines

| Variable | Tailwind colour | Light | Dark | Use |
|---|---|---|---|---|
| `--c-void` | `surface-void` | `#f7f3ec` | `#0b0906` | Page (`body` background) |
| `--c-base` | `surface-base` | `#fbf8f2` | `#100d09` | Header glass (at 75 % + blur) |
| `--c-surface` | `surface` | `#fffdf8` | `#17130d` | Cards, chips, bands (`bg-surface/55`) |
| `--c-raised` | `surface-2` | `#f4eee4` | `#1e1912` | Wells, hover, tile stages (`/70`) |
| `--c-shade` | `surface-3` | `#ebe3d5` | `#272017` | Tracks, the switch groove |
| `--c-line` | `line` | `#e6dccb` | `#31291d` | Hairlines |
| `--c-line-strong` | `line-strong` | `#d2c4a8` | `#463a28` | Outline buttons, hover borders |
| `--c-field` | `field` | `#fffdf8` | `#1e1912` | Inputs |

## 3. Ink (text)

| Variable | Tailwind colour | Light | Dark | Use |
|---|---|---|---|---|
| `--c-title` | `ink-title` | `#1c1710` | `#fbf3e2` | Headings, values |
| `--c-body` | `ink-body` | `#3b3327` | `#e3d8c3` | Body text (`body` colour) |
| `--c-soft` | `ink-soft` | `#5b5142` | `#bfb197` | Leads, notes |
| `--c-muted` | `muted` | `#6e6352` | `#9c8f76` | Secondary text; the floor for readable text |
| `--c-faint` | `faint` | `#b6aa95` | `#5a4f3c` | Decoration and disabled only, never text to read |
| `--c-primary` | `primary` | `#1c1710` | `#f6ecd6` | Strong neutral: selected tab, filled number |
| `--c-primary-hover` | — | `#3a3125` | `#e3d8c3` | Its hover |
| `--c-on-primary` | `on-primary` | `#fffaf0` | `#1c1710` | Text on `primary` |

## 4. Tones and their inks

Fills, rings and glows (the same in both themes, `@theme inline` literals). The first four make the look; the
others are the app's status colours and appear small (a badge, an icon, a warning line), never as a surface:

| Tone | Tailwind colour | Value | Meaning (one meaning each, everywhere) |
|---|---|---|---|
| gold | `gold` | `#f2c76e` | Create, done, primary action, selected, progress (the CTA key, success ticks) |
| champagne | `champagne` | `#ecd6a6` | Links, contact channels, sharing, NFC / QR, keyboard focus |
| bronze | `bronze` | `#e2a47c` | Profile and identity (profiles, account, editing) |
| rose | `rose` | `#f2b8a8` | New, themes, templates (rare highlight) |
| amber | `amber` | `#ffb23e` | In progress, orders, shipping, warnings |
| coin | `coin` | `#ffd65a` | Paid: plans, payments, receipts, rewards |
| coral | `coral` | `#ff5c7a` | Danger, delete, errors, reports |
| info | `info` | `#5aa8ff` | Neutral information (rare) |
| on-gold | `on-gold` | `#1a1307` | Text on any gold / coin / amber fill (white on gold fails) |

A game layer may add `ember` `#ff6a2b` (streaks; ink `#c2410c` / `#ff6a2b`). Semantic aliases the app's components
use: `accent` = `var(--c-champagne-ink)` (links, eyebrows), `success` = `var(--c-gold-ink)`, `warning` =
`var(--c-amber-ink)`, `danger` = `var(--c-coral-ink)`.

Ink stops (coloured text and thin lines; Tailwind `ink-<tone>` = `var(--c-<tone>-ink)`):

| Variable | Light (on ivory) | Dark (on black) |
|---|---|---|
| `--c-gold-ink` | `#8a6211` | `#f6d58e` |
| `--c-champagne-ink` | `#6e5526` | `#efdcb2` |
| `--c-bronze-ink` | `#97502d` | `#f0b994` |
| `--c-rose-ink` | `#a3413a` | `#f6c2b4` |
| `--c-amber-ink` | `#965400` | `#ffb23e` |
| `--c-coin-ink` | `#8a6200` | `#ffd65a` |
| `--c-coral-ink` | `#cc1a40` | `#ff5c7a` |
| `--c-info-ink` | `#005ec7` | `#5aa8ff` |
| `--c-sheen-ink` | `#b8862c` | `#fff1c9` |

`--c-sheen-ink` is the bright band of metallic gold text (large text only, 3.2:1 on ivory); it has no Tailwind
colour of its own, only `bg-gold-ink` (§6) reads it. The three dots of a drawn browser bar use `#ff5c7a`, `#ffb23e`
and `#f2c76e` at 70 %.

Tone scopes pass a tone to a component without building class names (`tone-${tone}` on its root, styles written once
against `--tone` / `--tone-ink`; keep these classes outside any `@layer`, the name is built at runtime). Map
`--color-tone: var(--tone, #f2c76e)` and `--color-tone-ink: var(--tone-ink, var(--c-gold-ink))` in `@theme inline`,
then:

| Class | `--tone` | `--tone-ink` | `--icon-glow` |
|---|---|---|---|
| `.tone-gold` | `#f2c76e` | `var(--c-gold-ink)` | `rgb(242 199 110 / .6)` |
| `.tone-champagne` | `#ecd6a6` | `var(--c-champagne-ink)` | `rgb(236 214 166 / .6)` |
| `.tone-bronze` | `#e2a47c` | `var(--c-bronze-ink)` | `rgb(226 164 124 / .6)` |
| `.tone-rose` | `#f2b8a8` | `var(--c-rose-ink)` | `rgb(242 184 168 / .6)` |
| `.tone-amber` | `#ffb23e` | `var(--c-amber-ink)` | `rgb(255 178 62 / .6)` |
| `.tone-coin` | `#ffd65a` | `var(--c-coin-ink)` | `rgb(255 214 90 / .6)` |
| `.tone-coral` | `#ff5c7a` | `var(--c-coral-ink)` | `rgb(255 92 122 / .6)` |
| `.tone-mono` | `var(--c-soft)` | `var(--c-body)` | — |

Inside a scope: icon tile `bg-tone/12 ring-1 ring-tone/40 ring-inset` (chips use `/15`), text `text-tone-ink`, the
active nav pill `bg-tone/12 ring-1 ring-tone/55 ring-inset`. Glow marks only the active, current or selected thing,
and every state also has a non-colour cue (icon, text, ring, shape).

## 5. Depth, scrim and light

| Variable | Light | Dark |
|---|---|---|
| `--c-shadow-edge` (Tailwind `shadow-edge`) | `inset 0 1px 0 rgb(255 255 255 / .9), 0 1px 2px rgb(60 42 12 / .06), 0 12px 32px rgb(60 42 12 / .08)` | `inset 0 1px 0 rgb(255 240 210 / .06), 0 24px 60px rgb(0 0 0 / .4)` |
| `--c-shadow-float` (`shadow-float`) | `0 1px 2px rgb(60 42 12 / .06), 0 18px 48px rgb(60 42 12 / .14)` | `inset 0 1px 0 rgb(255 240 210 / .07), 0 24px 60px rgb(0 0 0 / .6)` |
| `--c-keycap-depth` | `#dccfb5` (a light key sits on a sand base) | `rgb(0 0 0 / .5)` |
| `--c-scrim` | `rgb(28 23 16 / .45)` | `rgb(11 9 6 / .72)` |
| `--c-lattice` | `rgb(184 134 44 / .16)` | `rgb(242 199 110 / .13)` |
| `--c-way-line` | `rgb(184 134 44 / .6)` | `rgb(242 199 110 / .45)` |
| `--c-way-light` | `#b07a1c` | `#fff3d1` |
| `--c-way-glow` | `rgb(184 134 44 / .7)` | `rgb(242 199 110 / .9)` |

`--c-way-*` are the lines of light that travel (tiles meeting at one card, `motion.md` §4). On ivory the moving light
must be DEEP gold with a glow: the pale cream that looks like an LED on black disappears on the light page.

Page backdrop `--c-backdrop` (three radial gradients, the page's only "lighting"):

| Layer | Light | Dark |
|---|---|---|
| Top glow | `radial-gradient(ellipse 80% 55% at 50% -8%, rgb(242 199 110 / .2), transparent 70%)` | same shape, `/ .14` |
| Top right | `radial-gradient(600px 380px at 92% 6%, rgb(236 214 166 / .22), transparent 70%)` | `at 92% 12%`, `/ .08` |
| Side | `radial-gradient(520px 360px at 4% 30%, rgb(226 164 124 / .08), transparent 70%)` | `at 6% 88%`, `/ .07` |

Hero skylight `--c-skylight` (read with `bg-(image:--c-skylight)`):
light `radial-gradient(55% 60% at 50% 0%, rgb(255 236 190 / .45), rgb(242 199 110 / .12) 45%, transparent 75%)`,
dark `radial-gradient(55% 60% at 50% 0%, rgb(242 199 110 / .24), rgb(242 199 110 / .06) 45%, transparent 75%)`.

## 6. Other theme values and gradient utilities

`@theme` (not inline): `--radius-control: 1rem`, `--radius-card: 1.5rem`, `--radius-sheet: 1.75rem`,
`--text-2xs: 0.625rem` with line height `0.875rem`, and the glows:

| Token | Value |
|---|---|
| `--shadow-glow-sm` | `0 0 10px rgb(242 199 110 / .25)` |
| `--shadow-glow` | `0 0 18px rgb(242 199 110 / .4)` |
| `--shadow-glow-lg` | `0 0 28px 2px rgb(242 199 110 / .4), 0 8px 30px rgb(242 199 110 / .25)` |
| `--shadow-glow-champagne` | `0 0 18px rgb(236 214 166 / .4)` |
| `--shadow-glow-bronze` | `0 0 18px rgb(226 164 124 / .45)` |
| `--shadow-glow-rose` | `0 0 18px rgb(242 184 168 / .4)` |
| `--shadow-glow-coin` | `0 0 18px rgb(255 214 90 / .45)` |
| `--shadow-glow-coral` | `0 0 18px rgb(255 92 122 / .45)` |

Glow is a signal: the selected, current or primary thing only.

Fonts (`@theme inline`, families from the framework's font loader as variables on `<html>`):
`--font-sans: var(--font-inter), var(--font-noto-jp), -apple-system, BlinkMacSystemFont, 'Hiragino Kaku Gothic ProN',
'Yu Gothic', Meiryo, sans-serif`; `--font-display: var(--font-chakra), var(--font-inter), var(--font-noto-jp),
system-ui, sans-serif` (Chakra Petch for Latin and digits only: prices, numbers, the wordmark, STEP labels, eyebrows;
Japanese falls back to the text font). A page with a strict speed budget (a public profile) uses system fonts only,
Latin system fonts first (`-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Hiragino Sans', …`): Hiragino has
no Vietnamese glyphs and stacks the tone marks wrongly, and naming a webfont family there downloads it again.

Tailwind's `slate-*` can be re-pointed at a warm ramp that flips with the theme (light `#fbf8f2 #f4eee4 #e6dccb
#d2c4a8 #a89a80 #6e6352 #5b5142 #453c30 #3b3327 #241e16 #1c1710` for 50…950, dark `#100d09 #1e1912 #31291d #463a28
#6f634d #9c8f76 #bfb197 #d3c7b0 #e3d8c3 #f2e9d6 #fbf3e2`), so leftover slate utilities (placeholders use
`slate-400`) stay readable in dark. Prefer the named tokens in new code.

Gradients as `@utility` classes:

| Utility | Value | Use |
|---|---|---|
| `bg-cta` | `linear-gradient(150deg, #fff3d1 0%, #f2c76e 38%, #e2b45c 62%, #fff0c4 80%, #d4a24a 100%)` | The metallic gold key. With `bg-[length:200%_200%] animate-flow` light travels over it; only the one hero CTA of a page gets that. |
| `bg-foil` | `linear-gradient(120deg, #f6d58e 0%, #fff4d6 28%, #e2b45c 52%, #fff1c9 74%, #e2a47c 100%)` | Gold foil: brand marks, plan name and CTA on the dark plan card, highlight text on dark photos |
| `bg-gold-ink` | `linear-gradient(120deg, var(--c-gold-ink) 0%, var(--c-sheen-ink) 34%, var(--c-gold-ink) 58%, var(--c-sheen-ink) 80%, var(--c-bronze-ink) 100%)` | Metallic gold TEXT readable in both themes (with `text-gradient`) |
| `text-gradient` | `-webkit-background-clip: text; background-clip: text; color: transparent` | Turns a gradient background into text colour |
| `bg-sheen` | `linear-gradient(118deg, transparent 30%, rgb(255 255 255 / .35) 50%, transparent 70%)` | A light band over a surface |
| `bg-gold-face` | `linear-gradient(160deg, #fff3d1, #f2c76e 55%, #c9973f)` | A small solid gold keycap: a done step, a filled number |
| `bg-coin-face` | `linear-gradient(160deg, #fff2b0, #ffd65a 50%, #e0a21f)` | The same for paid things (a reward, a receipt mark) |
| `hex` | `clip-path: polygon(50% 0, 100% 25%, 100% 75%, 50% 100%, 0 75%, 0 25%)` | Identity medals; glow it with `drop-shadow` on a wrapper (clip-path cuts box-shadow) |
| `scrollbar-none` | `scrollbar-width: none` + `&::-webkit-scrollbar { display: none }` | Only the screen of a phone mockup (a PC scrollbar inside a drawn phone breaks it); never a normal page |

Base layer:

```css
html { -webkit-tap-highlight-color: transparent; text-size-adjust: 100%; scroll-padding-top: 4.5rem; }  /* under the sticky header */
body { background-color: var(--c-void); color: var(--c-body); font-family: var(--font-sans); }
:focus-visible { outline: 2px solid var(--c-champagne-ink); outline-offset: 2px; }   /* one focus colour: gold means "selected" */
::selection { background: rgb(242 199 110 / .35); color: var(--c-title); }
* { scrollbar-width: thin; scrollbar-color: var(--c-line-strong) transparent; }
```

The `<head>`: `color-scheme: light dark` and a `theme-color` meta per scheme (`#f7f3ec` / `#0b0906`); with a saved
choice both metas take that theme's colour. A light / dark switch puts `data-theme` on `<html>`, saves it in
localStorage, and an inline script in the document head applies it before the first paint (no flash); picking what the
device already uses clears the saved choice, so the page follows the device again.

## 7. Surface classes

**`.g6-backdrop`**: one fixed layer behind the page, rendered once, static. `pointer-events: none; position: fixed;
inset: 0; z-index: -10; background: var(--c-backdrop)`. Its `::after` draws the triangle lattice of light that fades
downwards:

```css
.g6-backdrop::after {
  content: ''; position: absolute; inset: 0; opacity: .9;
  background-image:
    repeating-linear-gradient(0deg,   var(--c-lattice) 0 1px, transparent 1px 41.57px),
    repeating-linear-gradient(60deg,  var(--c-lattice) 0 1px, transparent 1px 41.57px),
    repeating-linear-gradient(120deg, var(--c-lattice) 0 1px, transparent 1px 41.57px);
  mask-image: linear-gradient(#000, transparent 60%);   /* + -webkit-mask-image */
}
```

**`.led-line`**: a strip of gold light, the same in both themes. Section band edges, above and below a marquee,
eyebrow dashes (`w-8`). `height: 1px; background: linear-gradient(90deg, transparent, rgb(242 199 110 / .85) 18%,
#fff3d1 50%, rgb(242 199 110 / .85) 82%, transparent); box-shadow: 0 0 10px rgb(242 199 110 / .5), 0 0 2px
rgb(255 243 209 / .8)`.

**`.g6-card`**: `position: relative; border-radius: var(--radius-card); border: 1px solid var(--c-line);
background-color: var(--c-surface); box-shadow: var(--c-shadow-edge)`.

**`.g6-glow`** (needs a `.tone-*` scope): a tinted top-right corner, `background-image: radial-gradient(240px 150px
at 100% 0%, color-mix(in srgb, var(--tone, #f2c76e) 14%, transparent), transparent 70%)`.

**`.g6-sweep`**: a ring of light turning around the one element a section points at; one per screen. The element
gets `position: relative; isolation: isolate` and the radius of its child; the ring is a masked conic gradient on
`::before` turned by an animated custom property:

```css
@property --g6-angle { syntax: '<angle>'; inherits: false; initial-value: 0deg; }
.g6-sweep::before {
  content: ''; position: absolute; inset: -3px; padding: 3px; border-radius: inherit; pointer-events: none;
  background: conic-gradient(from var(--g6-angle), #f2c76e, #ecd6a6, #e2a47c, rgb(242 199 110 / .15) 70%, #f2c76e);
  mask: linear-gradient(#000 0 0) content-box exclude, linear-gradient(#000 0 0);
  -webkit-mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0); -webkit-mask-composite: xor;
  animation: g6-spin 6s linear infinite;
}
@keyframes g6-spin { to { --g6-angle: 360deg; } }
```

Wrap the card (`<div class="g6-sweep rounded-[1.75rem]"><div class="g6-card …">`), do not put the class on the card
itself: the card's own `overflow-hidden` would clip the ring.

**`.icon-glow`** (an icon's halo, the active / current thing only): `overflow: visible; filter: drop-shadow(0 0 6px
var(--icon-glow, color-mix(in srgb, currentColor 60%, transparent)))`; the tone scopes set `--icon-glow` (§4), and an
icon outside a scope sets it from its own `data-tone`.

**Tables** (admin, receipts, comparisons): wrap every table in `.table-scroll` (`overflow-x: auto; border: 1px solid
var(--c-line); border-radius: 12px; background: var(--c-surface)`); `table { border-collapse: collapse; width: 100%;
min-width: 520px; font-size: 14px }`, cells `border-bottom: 1px solid var(--c-line); padding: 10px 12px; text-align:
left; vertical-align: top`, `th[scope='row']` `white-space: nowrap; color: var(--c-muted); font-weight: 600;
background: var(--c-base)`, `thead th` `background: var(--c-raised); font-weight: 700`. The min width scrolls
sideways inside its frame on a phone instead of squeezing columns.

**`.post-body`** (rendered article HTML: p, h2, h3, ul, ol, blockquote, hr, figure > img, a): `> * + * { margin-top:
.75em }`; h2 `margin-top: 1.4em; font-size: 1.05rem; font-weight: 700; line-height: 1.4; color: ink-title`; h3
`margin-top: 1.2em; font-size: .95rem; font-weight: 700`; lists `padding-left: 1.3em` with disc / decimal, `li + li
{ margin-top: .25em }`; blockquote `border-left: 3px solid color-mix(in srgb, var(--color-ink-gold) 60%,
transparent); padding-left: .85em; color: ink-soft`; hr a 1 px `line` top border; links `ink-champagne`, underlined
(offset 2px), `word-break: break-all`; images block, full width, `border-radius: .75rem`. Element styles under one
class in the page's tokens, so a themed page recolours them too.

**A user's own brand colour** (a public profile page): set `--brand` inline on the page root and derive the text
stop with `.profile-brand { --brand-ink: color-mix(in oklab, var(--brand), white var(--c-brand-lift)) }`, where
`--c-brand-lift` is `0%` in light and `45%` in dark, so a dark brand stays readable on black. The user's colour leads
on their page; the site's gold stays for the site's own controls.
