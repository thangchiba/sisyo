# g6-style components

The base kit every screen is built from: what each piece looks like, its exact classes, and the behaviour that makes
it feel finished. Write them once in the project (`components/ui/`), then build screens only from them
(`app-screens.md`). Class names use the tokens of `tokens.md`.

## 1. Buttons: keycaps

A button is a key with a visible 4 px depth that the face travels 3 px into when pressed. Shared classes:

```
relative inline-flex max-w-full items-center justify-center gap-2 text-center no-underline select-none
transition-[transform,box-shadow,background-color,color] duration-200 ease-glide active:duration-100
disabled:pointer-events-none disabled:opacity-40 disabled:saturate-0   (+ the same for aria-disabled)
```

| Variant | Face | Depth / hover / press |
|---|---|---|
| `primary` (gold key) | `bg-cta font-bold text-on-gold` | `shadow-[inset_0_1px_0_rgb(255_255_255/.6),0_4px_0_#9a6f22,0_0_22px_rgb(242_199_110/.35)]`; hover `-translate-y-px` + depth 5 px + glow 30 px at .5; active `translate-y-[3px]` + depth 1 px + glow 16 px |
| `secondary` (champagne key) | `bg-champagne/15 font-bold text-ink-champagne ring-1 ring-ink-champagne/60 ring-inset` | `shadow-[0_4px_0_var(--c-keycap-depth)]`; hover `bg-champagne/25` + `0_0_18px_rgb(236_214_166/.3)`; for the action next to the primary that must still stand out (プレビュー beside 保存) |
| `outline` (neutral key) | `bg-surface font-bold text-ink-title ring-1 ring-line-strong ring-inset` | same depth; hover `ring-gold/70` + `0_0_18px_rgb(242_199_110/.18)` |
| `ghost` | `font-bold text-ink-title hover:bg-ink-title/[.06] active:bg-ink-title/10` | no depth |
| `danger` | `bg-coral/10 font-bold text-ink-coral ring-1 ring-coral/50 ring-inset hover:bg-coral/15 active:translate-y-px` | no depth: danger never looks inviting |
| `accent` | `bg-(--card-accent) text-(--card-on-accent)`, depth `color-mix(in_srgb,var(--card-accent)_55%,black)` | only inside a user-themed card, in place of primary |

Sizes: `sm` `h-9 rounded-xl px-3 text-sm` · `md` `h-11 rounded-control px-4 text-[15px]` · `lg` `h-12 rounded-control
px-5 text-base` · `xl` `min-h-14 rounded-control px-6 py-2 text-base` (grows for a two-line label). `fullWidth` adds
`w-full`; `flow` (primary only, the one hero CTA of a page) adds `animate-flow bg-[length:200%_200%]`.

- **One primary per view**; the rest `secondary`, `outline` or `ghost`.
- **`max-w-full` on every button**: a long English or Vietnamese label wraps inside instead of sticking out of its
  frame. A `className` cannot override a larger padding of the same utility (Tailwind sorts by value), so keep the base
  paddings small and let pages widen them.
- Export the class builder (`buttonClasses({ variant, size })`) so links look the same: a framework `<Link>` for app
  routes, a plain `<a>` for pages served outside the app (a public profile served by the API: a framework link would
  prefetch a route file that does not exist).
- An icon in a button: 16–20 px, `tone="mono"`, `shrink-0`; the label in `<span class="min-w-0">`.

## 2. Card, badge, chip

- **Card**: `.g6-card` + padding `p-4 sm:p-5` (md) or `p-5 sm:p-7` (lg) or none (lists that draw their own
  dividers); `tone` adds `.g6-glow .tone-{tone}`: only for the card that matters on the screen.
- **Badge**: `inline-flex items-center gap-1 rounded-full px-2.5 py-0.5 text-xs font-bold ring-1 ring-inset` + ink
  text on a tint of its own tone: neutral `bg-surface-2 text-ink-soft ring-line`, accent `bg-champagne/12
  text-ink-champagne ring-champagne/40`, success `bg-gold/15 text-ink-gold ring-gold/50`, warning `bg-amber/15
  text-ink-amber ring-amber/45`, danger `bg-coral/12 text-ink-coral ring-coral/40`, bronze / rose `/12` + `/40`,
  paid `bg-coin/20 text-ink-coin ring-coin/55`. Order states, 「プラン特典」, 「デモ」, 「未確定」.
- **Chip** (a tag or a filter): `inline-flex items-center gap-1 rounded-full px-3 py-1 text-sm leading-5 ring-1
  ring-inset`; idle `bg-surface text-ink-title ring-line`, selected `bg-gold font-bold text-on-gold shadow-glow-sm
  ring-gold`. With `onClick` it is a `<button aria-pressed>` with `hover:ring-gold/70`.

## 3. Fields

Control classes (input, select, textarea):

```
block w-full rounded-control border bg-field px-3.5 text-base text-ink-title placeholder:text-slate-400
transition-[border-color,box-shadow] duration-200 ease-glide focus:outline-none focus:ring-4
disabled:cursor-not-allowed disabled:bg-surface-2 disabled:text-muted
valid:   border-line-strong hover:border-slate-400 focus:border-accent focus:ring-champagne/25
invalid: border-danger focus:border-danger focus:ring-coral/20
```

- Input and select `h-12` (`text-base`, 16 px: smaller text makes iOS zoom in on focus); textarea `py-2.5
  leading-relaxed`, 4 rows; select `appearance-none pr-10` with a 20 px chevron `pointer-events-none absolute top-1/2
  right-3 -translate-y-1/2 text-muted`.
- Field shell: `flex flex-col gap-1.5`: label `text-sm font-bold text-ink-title` (required: a `text-danger` `*`,
  `aria-hidden`), the control, then ONE line under it: the error `text-xs text-danger` or else the hint `text-xs
  text-muted`, with `id="{id}-msg"`; the control gets `aria-invalid` and `aria-describedby` pointing at it.
- **Password field**: the input look with `pr-12` and a show / hide button at its right end (a real `type="button"`
  with `aria-pressed`, `aria-controls`, an eye / eye-off icon, a label per language); a tap keeps the focus and the
  caret in the field; it turns back into a password field when the form is sent; no auto-capitals or spell check
  while shown. Every password field of the app uses it.

## 4. Switch

A label row `flex items-start justify-between gap-4` (bold label + optional `mt-1 text-xs leading-relaxed
text-muted` line, in a `min-w-0` span) and a `<button role="switch" aria-checked>` track `relative mt-0.5 inline-flex
h-7 w-12 shrink-0 items-center rounded-full`: on `bg-cta shadow-glow-sm` (the gold key), off `bg-surface-3 ring-1
ring-line-strong ring-inset`. The white knob `absolute top-1 left-1 size-5 rounded-full bg-white
shadow-[0_1px_3px_rgb(0_0_0/.25)] transition-transform duration-200 ease-pop` slides with `translate-x-5`. Disabled
row `cursor-not-allowed opacity-60`. The whole label is the hit area.

## 5. Stepper

For a multi-step flow (a setup wizard, an order's status). `<ol class="flex w-full items-start">`, each step `relative
flex flex-1 flex-col items-center gap-1.5 text-center`, `aria-current="step"` on the current one.

| State | Disc (`relative z-10 flex size-8 items-center justify-center rounded-full font-display text-sm font-bold tabular-nums`) | Label (`px-1 text-xs leading-tight text-balance`) |
|---|---|---|
| done | `bg-gold-face text-on-gold shadow-[inset_0_1px_0_rgb(255_255_255/.6),0_2px_0_#9a6f22]` + a check that pops in (`animate-pop-in`) | `font-bold text-ink-title` + sr-only 「（完了）」 |
| current | `bg-surface text-ink-gold shadow-glow ring-2 ring-gold` | `font-bold text-ink-title` |
| upcoming | `bg-surface-2 text-muted ring-1 ring-line` | `text-muted` |
| incomplete (passed, not finished) | `border-2 border-dashed border-line-strong bg-surface text-muted` | `text-muted` + sr-only 「（未完了）」 |

Connector before each step: `absolute top-4 right-[calc(50%+1.25rem)] left-[calc(-50%+1.25rem)] h-1 -translate-y-1/2
rounded-full`, passed `bg-[linear-gradient(90deg,var(--c-gold-ink),var(--c-champagne-ink))]
shadow-[0_0_10px_rgb(242_199_110/.45)]`, ahead `bg-[repeating-linear-gradient(90deg,var(--c-line-strong)_0_6px,transparent_6px_11px)]`
(dashed). When steps can be opened freely, each step is a `group` button and the disc lifts `-translate-y-px
shadow-glow-sm` on hover. A flow walked in any order passes the list of finished steps rather than "everything
before current".

## 6. InfoTip: explanations on demand

A circled i beside a title for "how this works" text longer than a line, so the screen stays short.

- Button: a 20 px info glyph in a 40 px round hit area whose negative margin keeps the title's line height (`-m-2.5
  inline-flex size-10 items-center justify-center rounded-full`), `text-muted hover:text-ink-title`,
  `text-ink-champagne` while open. Give the title row `gap-1.5`; keep other buttons 10 px away. `aria-label`
  「説明」 / About unless a label names the topic, `aria-expanded`, `aria-describedby` to the popover.
- Popover, portalled to `<body>`: `fixed z-[60] w-max rounded-2xl bg-surface text-left text-sm leading-relaxed
  text-ink-body shadow-float ring-1 ring-line`, body `px-3.5 py-3 [&>p+p]:mt-2`, a `size-3 rotate-45` arrow with two
  borders pointing at the button; `role="tooltip"`, kept in the DOM while closed (`hidden`).
- Opens on hover and on focus with a mouse or keyboard, on tap with touch (a tap must not open on focus and close
  on the click that follows: remember the last `pointerType`); a click pins it; a tap or click outside, Esc and
  leaving the button close it.
- Placement (a pure function, unit-tested): centred under the button, kept 8 px inside the viewport, at most 288 px
  wide and never wider than the viewport minus 16 px; above when the room below is short; when neither side fits,
  on the larger side with its body scrolling; follows scroll and resize. `z-[60]` sits over a sheet (`z-50`).
- Plain text or short paragraphs only, no links (it takes no focus); never inside a `<label>` or another button.
- **What stays on screen instead**: warnings and consequences (public, irreversible, billing, a limit), lock and
  price lines, empty states, errors, legal and consent text, and one short line where a section's purpose would be
  unclear.

## 7. Sheet (dialog)

One component for every modal: it slides up from the bottom on phones and centres as a dialog from `sm`.

- Root `fixed inset-0 z-50 flex items-end justify-center sm:items-center`; scrim `absolute inset-0
  bg-[var(--c-scrim)] backdrop-blur-sm` (click closes); panel `role="dialog" aria-modal aria-labelledby tabIndex=-1`
  `relative flex w-full flex-col bg-surface shadow-float ring-1 ring-line outline-none max-h-[92dvh] rounded-t-sheet
  sm:rounded-sheet sm:max-w-md`.
- Header `flex items-center justify-between gap-3 border-b border-line px-5 py-3`: title `text-base font-bold
  text-ink-title`, close button `-mr-2 flex size-11 items-center justify-center rounded-full text-muted
  hover:bg-surface-2 hover:text-ink-title` with a 20 px close icon. Body `overflow-y-auto overscroll-contain p-5`.
- Behaviour: Esc closes; `document.body.style.overflow = 'hidden'` while open (restore the old value); focus moves
  into the panel on open (unless a control inside already took it) and back to the opener on close; no focus trap
  (Tab may leave). Keep the focus effect separate from the Esc effect: an `onClose` that is a new function on every
  render must not move the focus.
- Wide variant for label / value rows or two columns: `sm:w-[calc(100%-2rem)] sm:max-w-2xl lg:max-w-4xl` (pass width
  classes as a string, so a page with a JS budget never ships classes it does not use). Full variant for a preview
  with its own layout on phones: `h-dvh`, no radius, a body `flex min-h-0 flex-1 flex-col` its child fills.
- A video or a celebration may use the native `<dialog>` with `showModal()` instead (`sections.md`, video dialog;
  `app-screens.md`, the publish dialog).

## 8. App shell

- Wrapper `flex min-h-dvh flex-col`; one `.g6-backdrop` (`aria-hidden`); `<main class="flex-1">` with the page's own
  container width (`max-w-md` for a phone-first app page, `max-w-6xl` for a landing or a console).
- Header `group/header sticky top-0 z-30 border-b border-line/80 bg-surface-base/75 backdrop-blur-xl`, inner `mx-auto
  flex h-14 max-w-6xl items-center justify-between gap-3 px-4`: the logo (links home), then nav, language picker,
  theme switch.
- Nav pills: `items-center gap-1.5 rounded-full px-2.5 py-1.5 sm:px-3 whitespace-nowrap text-[13px] sm:text-sm`;
  active `tone-{tone} bg-tone/12 font-bold text-ink-title ring-1 ring-tone/55 ring-inset` with its 16 px icon in its
  tone and glowing; idle `text-ink-soft hover:bg-ink-title/[.05] hover:text-ink-title` with a mono icon.
  `aria-current="page"` on the active one.
- Phones: the logo drops its wordmark below ~420–480 px (depending on how many items show); items drop their icons
  in that range, and below 360 px show the icon only with the label kept for screen readers. Items that depend on
  the account appear only once the account is known (no flicker from "Log in" to "My page"). Items for wide screens
  only use `hidden md:flex` / `hidden lg:flex`; never add a second row under the header on phones (it eats the
  screen): those pages are reached from the footer, the landing and the account menu.
- **Header slot**: the shell exposes an element in the header (`contents lg:hidden`) through context; a page portals
  its own phone menu there with `data-header-menu`, and the site nav hides itself under `lg` with
  `max-lg:group-has-[[data-header-menu]]/header:hidden`.
- Theme switch: `flex size-8 shrink-0 items-center justify-center rounded-full text-ink-soft hover:bg-ink-title/[.05]`
  (sun / moon). Language picker: a popover `absolute top-full right-0 z-40 mt-2 w-48 rounded-2xl bg-surface p-1.5
  shadow-float ring-1 ring-line` with flags. A language gate (`html[data-i18n-pending] .i18n-gate { visibility:
  hidden }` with a 1.5 s CSS fallback) keeps the chrome hidden until a non-default language has replaced the static
  text, so it never flashes first.
- Footer: `border-t border-line/80 bg-surface-base/60 backdrop-blur`, `mx-auto max-w-6xl px-4 py-10`, grid
  `grid-cols-2 gap-x-6 gap-y-8 lg:grid-cols-[2fr_1fr_1fr_1.3fr]`: brand + one line (full width on phones), link
  columns with headings `text-xs font-bold tracking-[.12em] text-ink-title`, links `inline-flex min-h-11 items-center
  text-sm text-muted hover:text-ink-title` (44 px targets), the operator line under a `border-t` at the bottom.

## 9. Headings inside the app

App sections (`py-8`, header `mb-5`): eyebrow `mb-1.5 font-display text-xs font-semibold tracking-[.16em]
text-ink-champagne uppercase`, h2 `text-xl leading-snug font-bold text-ink-title sm:text-2xl`, subtitle `mt-1.5
text-sm leading-relaxed text-muted sm:text-base`. The landing's larger heading with the LED dash is in `sections.md`.

## 10. Logo

The mark on a white rounded tile in both themes (`rounded-[22%] bg-white ring-1 ring-black/10`, 28 px in the header)
+ the wordmark `bg-gold-ink text-gradient font-display text-xl leading-none font-bold tracking-tight`. One script
makes the favicon, app icon, apple icon and in-page mark from one master.

## 11. Icons: duotone

Lucide shapes re-layered on a 24 grid, stroke 1.75, painted with a per-tone gradient whose stops are CSS variables
per theme (`--ic-{tone}-0/1/2`: light tint → the tone → its neighbour; deep stops on ivory, light stops on black):

| Layer | Paint |
|---|---|
| `main` (silhouette) | tone stroke + the same paint as an 18 % fill |
| `detail` (inner lines, glyphs) | stroke |
| `fine` (sparks) | stroke 1.5 |
| `solid` (pips) | fill |
| `glint` | white stroke at 60 %, 1.25; dropped in mono |

Light stops: gold `#b58a2a #8a6211 #6e5526`, champagne `#8c6d33 #6e5526 #97502d`, bronze `#b0653c #97502d #a3413a`,
rose `#b8544c #a3413a #97502d`, amber `#b06a00 #955800 #c2410c`, coin `#9c7000 #8a6200 #9a4f00`, coral `#e0355a
#cc1a40 #a8124f`. Dark: gold `#fff0c4 #f2c76e #ecd6a6`, champagne `#fff6dd #ecd6a6 #e2a47c`, bronze `#ffd9c2 #e2a47c
#f2b8a8`, rose `#ffe1d8 #f2b8a8 #e2a47c`, amber `#ffe7b0 #ffb23e #ff7f3d`, coin `#fff2b0 #ffd65a #e0a21f`, coral
`#ffc2cd #ff5c7a #f0407e`.

- Generate the registry from recipes (Lucide name + which nodes go in which layer) with a script, pin the Lucide
  version, keep its licence file; each icon has a default tone.
- Use: own tone in rows, tabs and tiles (20–24 px); `mono` (currentColor) inside buttons, on fills and when inactive
  (16–20 px; 13–15 in chips); `glow` only for the active / current thing; `title` when the icon alone carries meaning,
  otherwise `aria-hidden`. Brand marks of other services (LINE, X, Instagram…) are never tone-painted or glowing.
- A gradient id per instance (`useId`), so two icons never share one `<linearGradient>`.

## 12. QR codes with the mark

Every QR the product draws comes from one module: inline SVG for pages, a canvas for PNG files and backgrounds, an
SVG file. The mark sits on a white rounded tile in the middle: the largest odd number of modules within 22 % of the
code's width, aligned to whole modules, the modules under it left out, the mark filling the tile less 3 % per side;
error correction H with the mark (M without); `shape-rendering="crispEdges"`; quiet zone kept. The QR library loads
with `import()` when a code is made, never with the page. A test reads every encoded URL back (jsQR) at each size
the product shows it. Wallet passes stay plain (Apple and Google draw those codes).

## 13. Phones

Two different things:

- **Live preview** (an editor showing the real page): a 375 × 812 screen laid out at full size and scaled with
  `transform: scale(s)` from the top left, the outer box sized `(375 + 24) × s` by `(812 + 24) × s` so the layout
  shrinks with it. Bezel `relative origin-top-left rounded-[3.25rem] bg-[#0b0e17]` with 12 px padding and
  `shadow-[0_0_0_1px_rgb(255_255_255/.08),0_30px_80px_rgb(16_24_40/.28),0_0_56px_rgb(236_214_166/.16)]`; screen
  `relative h-full w-full overflow-hidden rounded-[2.5rem] bg-surface-base`; an island `absolute top-2 left-1/2 z-20
  h-7 w-28 -translate-x-1/2 rounded-full bg-[#0b0e17]`; the scroller `scrollbar-none h-full w-full overflow-y-auto
  overscroll-contain`. Every phone preview in the app is this component.
- **Screen capture in a phone** (marketing): `sections.md`, phone frame. Put the percentage bezel padding on an
  inner wrapper (`p-[2.2%]`): a percentage padding reads the parent's width, and a small phone in a wide column
  otherwise gets a thick bezel.

## 14. Reveal

```tsx
<motion.div initial={{ opacity: 0, y: 16 }} whileInView={{ opacity: 1, y: 0 }} viewport={{ once: true, margin: '-40px' }}
  transition={reduce ? { duration: 0 } : { duration: 0.5, ease: [0.22, 1, 0.36, 1], delay }} />
```

Render the same element on the server and the client: an early return to a plain div for reduced motion leaves the
server's inline `opacity: 0` after hydration and the block stays invisible.
