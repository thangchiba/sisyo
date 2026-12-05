# g6-style section blueprints

Each blueprint: what the section is for, its layout, its motion, and the measurements that make it look right. The
reference stack is React + Tailwind v4 + framer-motion (`next/image` for pictures); class names below use the tokens
of `tokens.md` and the animations of `motion.md`. Write the components in the project's own structure, with its
i18n, icon set (duotone Lucide shapes work), logo and button helpers.

Two patterns every section follows:
- **One media map.** Every image and video of the page, with its alt text per language, in one file
  (`visuals.ts`): sections read from it, nobody hard-codes a path.
- **Copy per component** in every language the site has. Prices, limits and plan facts come from the product
  catalogue or shared constants, never typed into the copy (a missing catalogue id should fail the build rather
  than show a wrong price).

## Page order (a product homepage)

1. Hero (headline + lead + CTA + video button, 3D phone stack) → 2. Strip (marquee) → 3. "N ways" animated tiles
meeting at one card → 4. "More than X" (product visual + benefit grid) → 4b. "The old way, plus one thing" (when the
product adds to something people already use, e.g. a paper card with a QR) → 5. Product tour on the real screens
(click to play) → 6. Plans (free featured + premium black-and-gold; optional: the owner may keep prices off the
homepage and show the plan card only in the app's billing screen) → 7. Products row → 7a. For teams (one big card) →
7b. Latest posts → 8. FAQ → 9. Closing CTA on a photo. Bands (`bg-surface/55` + a `.led-line` on the top edge)
alternate with plain sections so the page has rhythm. A second page type, the business (B2B) landing, is at the end
of this file.

### Phones: scroll decks

A section of several tall items (the "N ways" tiles below `sm`, the tour below `md`) becomes a **deck** on phones:
the items start stacked, showing only their titles; each opens when its title scrolls into the upper two thirds of
the screen (IntersectionObserver, `rootMargin: '0px 0px -35% 0px'`; also when its top is already above the screen,
for a fast flick) and **stays open** (closing one above the screen would pull the page under the thumb); a tap on a
title opens or closes it, and an item the visitor closed never reopens by scrolling. Reduced motion: all open.
Positions come from CSS variables set inline per item and read only below the breakpoint:

- open: `--deck-mt: 12px` (first item 0); closed right after an open one: the top layer of the stack; each further
  closed one tucks under the one above: `--deck-mt: -14px`, `--deck-scale: 1 - depth × .035`, `--deck-o: 1 - depth ×
  .16` (depth capped at 3), `--deck-z: count - index`;
- item classes `relative transition-[margin,scale,opacity] duration-500 ease-glide max-sm:z-(--deck-z)
  max-sm:mt-(--deck-mt) max-sm:origin-top max-sm:scale-(--deck-scale) max-sm:opacity-(--deck-o)`;
- keep one DOM for both layouts where you can (the collapsing wrappers `display: contents` from `sm`); the tour may
  need its own phone list where each step has its own screen and a ▶ that plays that clip only.

## Section shell

`<section id aria-labelledby="{id}-title" class="relative overflow-x-clip py-16 md:py-24">` (+ `bg-surface/55` and an
absolute `.led-line inset-x-0 top-0` when it is a band), content `mx-auto max-w-6xl px-4`. `overflow-x-clip` (not
hidden) so glows never widen the page and sticky still works.

Heading block (in a Reveal, `max-w-2xl`, `mx-auto text-center` when centred; centred is the default):
- Eyebrow: Latin word, `flex items-center gap-3 font-display text-xs font-semibold tracking-[.22em] uppercase
  text-ink-gold`, a `.led-line w-8` dash before it and, when centred, after it.
- h2 `id="{id}-title"`: `mt-2 text-2xl leading-snug font-bold text-ink-title sm:text-3xl lg:text-4xl lg:leading-tight`.
- Lead: `mt-3 text-base leading-relaxed text-ink-soft`.
- Section content starts at `mt-10`.

Japanese headings and leads: split the text after each 、 / 。 and wrap every phrase in an `inline-block` span, so a
line never breaks inside a word (「プロフィー / ル。」). For body text in narrow columns use `[word-break:auto-phrase]`
+ `text-pretty` instead (inline-block phrases leave ragged lines in a 250 px column).

## Phone frame (shared)

A phone around a real screen capture (captures 900×1948: a 390 pt iPhone screen). Width from its column, height from
the screen's ratio, so it scales:
- Phone: `rounded-[14%/6.5%] bg-[#15110b]` with `shadow-[0_0_0_1px_rgb(255_255_255/.1),inset_0_0_0_1px_rgb(255_255_255/.06),0_28px_70px_rgb(16_24_40/.3)]`;
  black in both themes. A featured phone adds a gold halo, e.g. `0_40px_90px_rgb(16_24_40/.36),0_0_70px_rgb(236_214_166/.22)`.
- Bezel: an inner wrapper `p-[2.2%]`. A percentage padding reads the PARENT's width, so on the phone itself it would
  follow the column (a small phone in a wide column got a 9–18 px bezel); on the inner wrapper it follows the phone.
- Screen: `data-theme="light"` (a screen stays light like a real one), `relative aspect-[900/1948] overflow-hidden
  rounded-[12.3%/5.6%] bg-white`, the capture as `fill` + `object-cover object-top` with real `sizes`. Files can be
  600×1298 (the same ratio): enough for a 300 px phone at 2x.
- A whole page scrolling slowly inside the phone (a tall capture): the screen holds `absolute inset-0
  [container-type:size]` and the image `block h-auto w-full animate-page-scroll will-change-transform` (`motion.md`);
  reduced motion shows the top.
- The capture that can be the page's largest paint loads with `priority` and its phone has no entrance animation.

## 1. Hero

- `<section class="relative overflow-hidden">`; a skylight div at the top (`pointer-events-none absolute inset-x-0
  top-0 -z-10 h-[70%] bg-(image:--c-skylight)`).
- Grid `mx-auto grid max-w-6xl grid-cols-1 items-center px-4 pt-10 pb-12`, from `lg` two columns
  `[minmax(0,1fr)_minmax(0,1.05fr)]`, `gap-10 pt-14 pb-16`.
- Order on phones (below `lg`): headline → the phone stack → lead → buttons, so the product is seen before the
  reading. The text column is `max-lg:contents` and its parts carry `max-lg:order-3` / `max-lg:order-4`; the visual
  `max-lg:order-2 max-lg:mt-6 max-lg:mb-12` (the stack sinks up to 56 px while scrolling and its toast must not cover
  the lead). PC keeps text left, phones right.
- h1: `text-[34px] leading-[1.22] font-extrabold tracking-tight text-ink-title sm:text-5xl sm:leading-[1.16]
  lg:text-[3.6rem]`, two lines as blocks. The copy is an array of parts per line; each part an `inline-block` so the
  line wraps only between parts (Japanese runs parts together, other languages put a space between them, and
  between the two lines). Second line: `bg-gold-ink text-gradient animate-flow bg-[length:200%_200%]` on each part.
- Lead `mt-5 max-w-lg text-lg leading-relaxed text-ink-soft` (Japanese in phrase blocks); buttons **one under the
  other at every width**: `mt-8 flex flex-col gap-3 sm:max-w-lg`, full width on phones (`max-sm:min-h-12`,
  `max-[359px]:px-3`), as wide as the lead from `sm`, one-line labels in every language (two buttons side by side
  forced two-line labels that broke at random places). An optional reassurance line under them `mt-6 text-sm
  font-bold text-ink-soft` with a check icon, only if the owner wants it.
- Every text block rises with CSS on first paint: `animate-rise` + `animationDelay` `0.08 + 0.09 × step` s (steps
  0–4: line 1, line 2, lead, buttons, note). Never hide hero text behind JavaScript (it is the LCP candidate).
- Buttons: the gold hero CTA (the only one with `flow`) + an outline button that opens the intro video in a dialog
  (label with its length, "Watch the intro (45s)") and a play glyph. No video yet: the second button scrolls to the
  tour (`#how`).
- **Visual** (`relative mx-auto h-[430px] w-full max-w-[560px] [perspective:1400px] sm:h-[540px] lg:h-[600px]`):
  - Aurora behind (`absolute inset-0 -z-10 sm:-inset-12`): three `animate-aurora` round divs, `closest-side` radial
    gradients: 62 % at top 4 % / left 6 % champagne `.34`; 58 % at right 2 % / bottom 6 % bronze `.28`, delay -6 s;
    46 % at top 26 % / right 18 % gold `.32`, delay -11 s.
  - A `preserve-3d` layer carrying the tilt and the sink. Two phones behind (`w-[35%] sm:w-[34%]`, top 13 % left
    1 % / top 10 % right 1 %, `sm:` 3 %), rotated -8° / +8°, opacity .95, entering at 0.35 s / 0.5 s, drifting with
    phases -2 s / -4 s. The front phone `top-[3%] left-1/2 w-[44%] sm:w-[42%] -translate-x-1/2
    [transform:translateZ(60px)]`.
  - Tilt (mouse only): pointer position in the box mapped -0.5…0.5 → `rotateY` -10…10°, `rotateX` 8…-8°, through
    `useSpring({ stiffness: 110, damping: 18, mass: 0.6 })`; back to 0 on pointer leave.
  - Scroll (`useScroll({ target, offset: ['start start', 'end start'] })`): back phones spread `x` 0 → -48 / +48 px,
    the stack sinks `y` 0 → 56 px. Reduced motion: no tilt, no spread.
  - A looping tap on a real button of the front screen: a span at the measured spot (percent of the capture, e.g.
    43 % across / 62.7 % down), `size-[22%]`, holding an `animate-tap` circle `bg-white/70 ring-2 ring-white`.
  - The toast that answers it (`animate-toast`, same 5 s clock) at the bottom centre: `rounded-2xl bg-[#15110b]/90
    py-2 pr-4 pl-2 text-white shadow-float ring-1 ring-white/10 backdrop-blur`, a gold icon tile (`bg-gold/20
    ring-gold/50`) + a bold line + a `text-2xs text-white/70` line.
  - Chips at the edges (URL, "QR too", "no app"): `flex items-center gap-2 rounded-2xl bg-surface/90 py-1.5 pr-3
    pl-1.5 shadow-float ring-1 ring-line backdrop-blur` with a tone icon tile (`size-8 sm:size-9 rounded-xl bg-tone/15
    ring-1 ring-tone/40 ring-inset`). Each in three wrappers: position + `[transform:translateZ(90px)]` →
    `animate-rise` (delays 0.7 / 0.85 / 1 s) → `animate-drift` (phases -1 / -3 / -4.5 s). On phones only the URL
    chip, tucked in the corner; the others from `sm`.
  - Floating things sit at `translateZ(90px)`, above the front phone's 60 px, or the phone hides them.

## 2. Strip (marquee)

`aria-hidden` (every item is said again on the page), `data-scroll-x`, `relative overflow-hidden py-3`, a
`.led-line` at the top and the bottom. Inside, `animate-marquee flex w-max` with
`[mask-image:linear-gradient(90deg,transparent,#000_8%,#000_92%,transparent)]` and
`hover:[animation-play-state:paused]`, holding the same `<ul>` twice (`flex shrink-0 gap-3 pr-3`) so the loop is
seamless. Items: `rounded-full bg-surface/80 px-4 py-2 text-sm font-bold whitespace-nowrap text-ink-title shadow-edge
ring-1 ring-line` with an 18 px icon; short benefits (free, no app, share by URL, QR, save contact, update anytime,
the languages).

## 3. "N ways" tiles meeting at one card

The strongest section of the style: each way to use the product is a tile whose top is a small looping story that
SHOWS how it works, then a number, a title and two lines that SAY it. A band section; grid `grid-cols-1 gap-4
sm:grid-cols-2 lg:grid-cols-4`.

- Tile: `.g6-card .g6-glow .tone-gold group flex h-full flex-col p-3 sm:p-4` with the card hover (motion.md §1),
  revealed with `index × 0.08` s. Under the stage: `mt-4` row with the icon tile (`size-9 rounded-xl bg-tone/12
  ring-1 ring-tone/40 ring-inset`, scales on hover) and the number `01`–`04` (`font-display text-xs font-semibold
  tracking-[.16em] text-muted`); title `mt-2 text-lg font-bold`; body `mt-1 text-sm leading-relaxed text-pretty
  text-muted [word-break:auto-phrase]`. Keep labels like "subscription" off these tiles: they explain, they do not
  sell, and none of the stage pretends to be a button.
- Stage (decorative, `aria-hidden`): `relative h-40 overflow-hidden rounded-2xl bg-surface-2/70 ring-1 ring-line` +
  an inner `bg-[radial-gradient(70%_60%_at_50%_0%,rgb(242_199_110/.18),transparent_70%)]`.
- Mini phone (CSS): `rounded-[14px] bg-[#15110b] p-[3px]` with `shadow-[0_10px_30px_rgb(20_14_4/.35),0_0_0_1px_rgb(255_255_255/.08)]`,
  screen `data-theme="light" rounded-[11px] bg-[#fffdf8]` and a notch `h-1.5 w-6 rounded-full` at the top. A mini
  profile inside: 30 % cover in `linear-gradient(135deg,#f6d58e,#e2a47c)`, a round avatar (30 %) overlapping it,
  bars for name and rows.
- **QR**: a real QR of the site's home page, generated client-side (`qrcode`, SVG, margin 0, level M, dark
  `#15110b`, transparent light) when the tile comes near, so scanning it opens the site, never a 404. A 104 px white
  card (`p-2.5 rounded-xl shadow-edge`, `data-theme="light"`), camera corner brackets (four `size-4` spans with
  2 px borders in `ink-gold`, `-2` outside each corner, rounded on the outer corner), a scan line (`animate-scan h-0.5
  bg-ink-gold shadow-glow [--scan-travel:5.9rem]`) and an `animate-toast` pill at the bottom ("open page",
  `bg-[#15110b] text-white text-xs`).
- **NFC**: a mini phone (68 × 136 px) and a dark card (`h-10 w-16`, `linear-gradient(135deg,#2a2116,#120e09)`,
  `ring-1 ring-[#f2c76e]/70`, a gold chip and a tiny "NFC" in `#f6d58e`) that slides to the back of the phone
  (`.nfc-card`), two rings at the contact point (`.nfc-ring`, border `ink-gold`), a notification dropping in on the
  screen (`.nfc-banner`: white, "NFC tag" + "Open {host}") and the profile fading in (`.nfc-page`).
- **Wallet**: a mini phone (74 × 144 px) with "Wallet", two passes in the stack (`#e9dcc2→#cdb98f`,
  `#d9a27c→#a8653f`) and the brand pass (`linear-gradient(160deg,#2a2116,#120e09)`, `ring-[#f2c76e]/60`, logo + name
  in tracked `#f6d58e`, a white QR square) that rises (`.wallet-pass`, `[--stack-y:58%]`) and shows its QR
  (`.wallet-qr`) after a tap (`.wallet-tap`).
- **URL**: a browser card (`inset-3 rounded-xl bg-surface shadow-edge ring-1 ring-line`), three dots (coral, amber,
  gold), an address field with a lock in `ink-gold` where `{host}/{name}` types itself (motion.md §7), a `bg-cta`
  progress line, then the mini page.
- Under the row: on `lg` the SVG of lines of light (motion.md §4); on phones an arrow chip instead (`animate-drift
  size-10 rounded-full bg-surface text-ink-gold shadow-glow-sm ring-1 ring-gold/50`). Then "your page" in
  `.g6-sweep rounded-[1.75rem]` around a `.g6-card .g6-glow .tone-gold` (`p-5 sm:p-6`, `max-w-xl`): the logo (64 px)
  over an `animate-glow-pulse` halo, an eyebrow, `{host}/{name}` (`font-display text-lg sm:text-xl`, truncating) and
  pills of what the page holds. Then one closing line `text-xl sm:text-2xl font-bold` in `bg-gold-ink text-gradient`.

## 4. "More than X"

Grid `items-center gap-10`, from `lg` `[minmax(0,0.9fr)_minmax(0,1.1fr)] gap-14`.
- Left (`max-w-[420px] py-6`): an aurora pool (gold `.3` → bronze `.12`) behind a phone at 56 % width with the real
  screen, and three glass chips (`rounded-2xl bg-surface/90 shadow-float ring-1 ring-line backdrop-blur`) floating
  with `animate-drift` on phases 0 / -2 / -4 s, one per thing the product does: a post (top left, 42 % wide, an image
  block + bars), a contact just added (right, at 44 %), a card being read under a scan line (bottom left, 44 % wide,
  a white `aspect-[91/55]` card with `animate-scan [--scan-travel:2.6rem]`).
- Right: `grid gap-3 sm:grid-cols-2` of benefit cards: `.g6-card .tone-{tone} p-4 sm:p-5` with the smaller hover,
  icon tile `size-10`, title `mt-3 font-bold`, body `text-sm text-muted [word-break:auto-phrase]`, an optional caveat
  `text-xs text-muted/80`. The tone follows the meaning (bronze = identity, gold = done/connect, champagne = sharing).
  A paid feature gets a small badge like 「プラン特典」 rather than the plan's name.
- Under it, one line about how it goes with the old way (e.g. paper cards), centred, `text-sm font-bold text-ink-soft`.

## 4b. The old way, plus one thing

When people already use something the product joins (a paper business card), show both instead of replacing it: the
old thing is kept, one small addition (a printed QR) carries what it cannot. A band section.

- Top, "old vs page", grid `mt-10 grid items-center gap-6 lg:grid-cols-[minmax(0,1.1fr)_auto_minmax(0,1fr)] lg:gap-8`:
  the old thing as a real-looking picture of a made-up person per language (`max-w-[520px] -rotate-1 overflow-hidden
  rounded-[2.2%/3.6%] bg-white shadow-[0_24px_50px_rgb(60_42_12/.22),0_2px_6px_rgb(60_42_12/.12)] ring-1
  ring-black/5`) → a middle pill "scan the QR" (`rounded-full bg-surface py-1.5 pr-3.5 pl-1.5 text-sm font-bold
  shadow-float ring-1 ring-line` with a champagne icon disc) and an arrow in `text-coin` (down on phones, right on
  `lg`) → that same person's whole page scrolling slowly in a phone (`w-[min(56vw,220px)]`, §Phone frame) with pills
  of what the page adds (`tone-gold rounded-full bg-surface py-1 pr-3 pl-1 text-sm font-bold ring-1 ring-tone/35`, a
  `size-6` icon disc): beside the phone on `sm`–`md`, under it on `lg`. Small Latin labels over each column
  (`mb-3 text-center font-display text-xs font-semibold tracking-[.18em] text-muted uppercase`).
- Below, grid `mt-14 lg:grid-cols-[minmax(0,1.05fr)_minmax(0,0.95fr)] lg:gap-14`: a photo of the two together on a
  desk (`rounded-3xl shadow-[0_30px_70px_rgb(60_42_12/.25)] ring-1 ring-line`) beside four benefit cards (`.g6-card
  .tone-{tone} h-full p-4 sm:p-5`, 2-column Reveal stagger) and a "how" line with an icon.

## 5. Product tour

A phone that shows the real app step by step (short silent screen recordings, ~5 s each, 540 px wide, `-an`), the
list of steps beside it. Grid `items-center gap-8 md:grid-cols-2 lg:gap-14`; the phone `md:order-2`, `w-[66%]
max-w-[300px] md:w-[72%]`, an aurora pool behind it, a `1 / 6` counter under it (`font-display tabular-nums`).

- All steps' media stacked in the phone: a poster (still) per step and, over it, its clip (`muted playsInline
  preload="none"`); the active one at opacity 100, the others 0 (`transition-opacity duration-500`). The last step can
  be a still that stays 4.5 s.
- **Nothing plays or loads until the visitor presses ▶ or a step.** Until then a play overlay over the phone
  (`bg-[#15110b]/10`, a 56 px play glyph over an `animate-glow-pulse` halo, a "Play the screens" pill). Once started:
  play the active clip from 0, pause every other one, advance on `ended`, play only while `useInView(…, { amount:
  0.4 })`; after the last step, rest on the first step, not started. A pause button (`size-10 rounded-full
  bg-[#15110b]/75 backdrop-blur`, two bars) at the bottom right while it runs.
- Steps (`<ol class="space-y-2">`): each a button (`rounded-2xl px-4 py-3 text-left`, `aria-current="step"` on the
  active one) with a number disc (`size-8`: active `bg-cta text-on-gold shadow-glow-sm`, done `bg-gold/20
  text-ink-gold` with a check, upcoming `bg-surface-2 text-muted ring-1 ring-line`), a label (`text-2xs font-bold
  tracking-[.14em] uppercase text-ink-champagne`) and a title. Active: `bg-surface shadow-edge ring-1 ring-gold/70`,
  its description opening with a grid-rows `0fr → 1fr` transition (500 ms) and a `bg-cta` progress bar (`h-0.5`,
  `scaleX` = clip time / duration) on its bottom edge. Others `opacity-70`, full on hover.
- A note under the list when the screens show made-up data ("demo sample, a made-up person").

## 6. Plans

Grid `mx-auto max-w-5xl items-stretch gap-5 md:grid-cols-2`, the second card revealed 0.1 s later.
- **Free first and featured**: `.g6-card .g6-glow .tone-gold border-gold shadow-glow p-6 sm:p-8`, name `text-2xl
  font-bold` with a "Start here" badge, a tagline, ¥0 (`font-display text-5xl font-bold tracking-tight tabular-nums`)
  + "monthly", its benefits listed with gold check icons (show that free is enough), the gold CTA full width at the
  bottom (`mt-auto pt-8`).
- **The paid plan as a black-and-gold card in both themes**: a `.g6-sweep rounded-card` wrapper around a `.g6-card`
  with `data-theme="dark"` (the dark tokens apply inside) and `bg-[linear-gradient(160deg,#1e1912,#0b0906)]`; the
  plan name in `bg-foil text-gradient`; monthly and yearly prices (`text-4xl`, a tax note) in a `<dl>`, both read from
  the product catalogue; the yearly saving COMPUTED from them (`round(12 − yearly / monthly)` months), never typed in
  the copy, shown as a badge and as a gift line (`tone-gold rounded-2xl bg-tone/12 p-3 text-sm font-bold
  text-tone-ink ring-1 ring-tone/40 ring-inset`) only when it is above 0; its CTA a 48 px `bg-foil` key with
  `shadow-[0_4px_0_#9a6f22,0_0_22px_rgb(242_199_110/.35)]`, pressed `active:translate-y-[3px]
  active:shadow-[0_1px_0_#9a6f22]`.
- Renewal terms and secondary products stay off the homepage. If the project tracks it, send a "pricing viewed"
  event once per visit when the section's top enters the upper 60 % of the screen (IntersectionObserver with
  `rootMargin: '0px 0px -40% 0px'`).

## 7. Products row

A band section. On phones the cards stand one under the other (a sideways row on a phone hid the second product);
from `sm` a row that scrolls sideways: `<ul data-scroll-x class="flex flex-col items-center gap-5 pt-2 pb-4 sm:mx-auto
sm:w-fit sm:max-w-full sm:snap-x sm:snap-mandatory sm:flex-row sm:items-stretch sm:overflow-x-auto sm:px-1
sm:[scrollbar-width:thin]">`, items `w-full max-w-[340px] shrink-0 sm:w-[340px] sm:snap-start`. Centred while it
fits; prev / next arrows (`grid size-11 place-items-center rounded-full bg-surface text-ink-title shadow-edge ring-1
ring-line hover:ring-gold/70 disabled:opacity-30`, disabled at each end, scroll by 340 px smoothly) only once it
overflows: watch `scrollLeft` / `scrollWidth` on scroll and with a ResizeObserver (4 px slack).

Each card: `.g6-card .g6-glow .tone-gold group flex h-full flex-col overflow-hidden p-5 sm:p-6` with the card hover
(`hover:-translate-y-1 hover:shadow-float`, 300 ms); the product image at 72 % width, tilted ±3°, `drop-shadow-xl`,
scaling to 104 % on hover, on a `h-48 -mx-5 -mt-5 sm:-mx-6 sm:-mt-6`
`radial-gradient(80%_70%_at_50%_40%,rgb(242_199_110/.22),transparent_70%)` that bleeds to the card edges; name
`mt-5 text-lg font-bold break-keep`, one line of description `text-sm text-muted`, the price big (`font-display
text-4xl font-bold tracking-tight tabular-nums`) + `text-sm text-muted` tax / shipping note in one baseline row, an
optional promo line (a live discount code the API names), three ticks (18 px gold check icons, `space-y-2 text-sm`).
**No button per card**: one outline button under the row ("See the shop →"), and a gold line about volume discounts
(`text-sm font-bold text-ink-gold`) above it when there are any. The shop page is where each product gets its own
button (`app-screens.md`, shop). Adding a product = one entry in the catalogue. A line under the row when the product
is optional ("you can use it free without a card").

## 7a. For teams

One card that sells the team product, in a `.g6-sweep rounded-[1.75rem]` wrapper: `.g6-card .g6-glow .tone-gold
relative grid gap-8 overflow-hidden rounded-[1.75rem] p-5 sm:p-8 lg:grid-cols-[1.5fr_1fr] lg:gap-10 lg:p-10`, a top
light `pointer-events-none absolute inset-x-0 top-0 h-40
bg-[radial-gradient(60%_100%_at_30%_0%,rgb(242_199_110/.2),transparent_70%)]`.
- Left: six points `relative grid gap-x-6 gap-y-5 sm:grid-cols-2`, each `flex gap-3`: a `size-10 rounded-xl bg-tone/12
  ring-1 ring-tone/40 ring-inset` icon tile, a bold title, `mt-0.5 text-sm leading-relaxed text-ink-soft`, an
  optional `text-sm font-bold text-ink-champagne` link (e.g. to the comparison).
- Right: a panel `relative flex flex-col items-center justify-center gap-5 rounded-2xl bg-surface-2/60 p-6
  text-center ring-1 ring-line`: the operator's emblem (the owner's own image, never generated, transparent with no
  white halo; a short claim set in HTML over it, measured to sit inside the wreath), small Latin tags (`rounded-full
  bg-surface px-2.5 py-0.5 font-display text-xs font-bold text-ink-soft ring-1 ring-line`: NFC, QR, OCR…), one
  `text-xs font-bold text-ink-soft` line with an icon (where it runs), and the gold CTA full width to the business
  page.
- Claims about infrastructure per market: say what is true for that reader (a data region in the home market, "fast
  worldwide via a CDN" elsewhere).

## 7b. Latest posts

The newest three posts of the site's blog, none dated after the build day (a static page picks future posts up at
the first deploy on or after their date). No post, no section. Phones: a row per post (`flex gap-4 p-3`, picture
`size-20 sm:size-28 rounded-xl`); from `md` cards with the cover on top (`md:flex-col md:gap-0 md:overflow-hidden
md:p-0`, cover `md:aspect-[16/9] md:w-full md:rounded-none`, body `md:p-5`). Card `.g6-card group flex h-full
transition-[transform,box-shadow] duration-300 ease-glide hover:-translate-y-1 hover:shadow-glow-sm`, cover scales to
104 % on hover over 500 ms; a post without a picture shows the logo mark on a gold radial light. Category + date,
title `line-clamp-2 font-bold break-words md:text-lg`, lead `line-clamp-2 text-sm text-ink-soft md:line-clamp-3`. Under
them "See all posts →" as a `min-h-11` champagne link.

## 8. FAQ

The project's accordion in the section shell; answers short, facts true today.

## 9. Closing CTA

A Reveal block `relative isolate mx-auto max-w-5xl overflow-hidden rounded-[2rem] bg-[#0d0a06] px-6 py-16
text-center shadow-float ring-1 ring-white/10 sm:px-12 sm:py-20` over a photo (an atrium in warm gold light works:
generated, see imagery.md): the photo `fill -z-20 scale-105 object-cover object-[50%_45%] opacity-80`, an overlay
`bg-[radial-gradient(90%_80%_at_50%_100%,rgb(5_6_10/.92),rgb(5_6_10/.55)_60%,rgb(5_6_10/.35))]`, an aurora pool
rising from the bottom. Dark in both themes, so the text is always white: eyebrow `tracking-[.18em] text-[#ecd6a6]`,
headline `text-2xl font-extrabold text-white min-[400px]:text-3xl sm:text-4xl lg:text-5xl` with the second part in
`bg-foil animate-flow text-gradient bg-[length:200%_200%]`, lead `text-white/80`, the gold CTA (no travelling light:
that is the hero's), "photo for illustration" in `text-2xs text-white/50` in the bottom right corner.

## Buttons

The keycaps (gold, champagne, outline, ghost, danger) are in `components.md` §1; the hero's CTA is the gold key with
`flow`, the video button the outline key.

- **Play glyph** (video buttons, the tour): a gold disc `#f2c76e` with a dark triangle `#0d0a06` (24-unit viewBox:
  circle r 12; triangle from about (9.6, 7.6) to (17.3, 12) to (9.6, 16.4) with rounded joins), the same in both
  themes, `aria-hidden`.

## Video dialog

A button that opens a native modal `<dialog>` (focus, Esc and the top layer come from the browser): `showModal()`
then `play()` (the press is the user's gesture, so sound is allowed); closing pauses. Click on the backdrop closes
(`event.target === dialog`). Dialog `m-auto max-h-none max-w-none overflow-visible bg-transparent p-0
backdrop:bg-[rgb(5_6_10/.84)] backdrop:backdrop-blur-sm open:animate-pop-in`, `aria-label` = the video's title. The
video `controls playsInline preload="none"` with a poster, `aspect-[9/16] w-auto rounded-card bg-black
shadow-float`, `height: min(86dvh, calc((100vw - 2rem) * 16 / 9))` (`w-auto`: the width attribute would otherwise
beat aspect-ratio and letterbox it). A round close button (`size-11`) at `-top-3 -right-3`.

The switch, fields, sheets and the rest of the kit are in `components.md`; a form the app fills (OCR) is in
`app-screens.md`.

## The business (B2B) landing

A second page type, for the team / company product. Same shell, heading and motion as the homepage; it sells with
numbers and proof instead of a phone story. Every number, comparison cell and security claim has a written source (a
sources file the page's tests read), and copy says only what is true today.

Order: 1. Hero → 2. Numbers → 3. "N ways" (the homepage's section, reused) + use cases → 4. Old way + one thing →
5. Features (six short tiles) → 6. Dashboard and AI analyst (two large tiles) → 7. Diagrams → 8. Security → 9. Price
+ comparison → 10. FAQ → 11. Inquiry form.

- **Hero**: one strong line (h1 in two phrases, the second in `bg-gold-ink text-gradient animate-flow
  bg-[length:200%_200%]`), one sub line, the skylight, `animate-rise` stagger (`0.08 + 0.09 × step` s), two keys:
  "create a team" (gold) and "contact us" (outline, to the form).
- **Numbers**: cards `.g6-card .g6-glow .tone-coin group p-5 sm:p-7` in Reveals (`(i % 3) × 0.06` s); big figures
  `bg-gold-ink text-gradient font-display text-3xl lg:text-5xl tabular-nums`; a first card across the row comparing
  the old way's costs with ours (theirs on `bg-surface-2/70`, ours `bg-gold/12 ring-1 ring-gold/45`), in the
  visitor's currency where the price is billed in another ("about US$3 · billed in yen"); each figure carries a source
  pill (`inline-flex items-center gap-2 rounded-full bg-surface-2/80 py-0.5 pr-1.5 pl-2.5 text-xs font-bold
  text-ink-soft ring-1 ring-line`: 相場 / 実測 / 試算) with an
  InfoTip naming the source. Layout on `lg`: 6 columns, the comparison card 6, then 2 + 2 + 2 and 3 + 3.
- **Illustrations** (use cases, features, insights): flat pictures from one style anchor (`imagery.md`) on a cream
  paper panel that stays light in both themes: `data-theme="light" rounded-2xl bg-[#fbf6ea] ring-1 ring-line`, scaling
  to 104 % on the card's hover (`group-hover:scale-[1.04] duration-500 ease-glide`). No words inside the pictures.
- **Diagrams** (how it flows, the architecture, who can do what): inline SVG drawn with token utilities so they follow
  the theme (`fill-surface stroke-line-strong`, boxes `rx=14`, arrows `stroke-ink-gold`, numbered `fill-gold/20`
  circles, text `text-[14px]` / `text-[12.5px]`), 360 units wide, `max-w-[440px]`, each a `<figure class="g6-card p-4
  sm:p-6">` with a caption, in a `grid gap-5 lg:grid-cols-2`. Words come from the page's copy in the visitor's
  language; layouts are pure functions (testable); Japanese wraps at marked breaks, then between characters with 禁則,
  counting a CJK character as ~1.8 Latin units.
- **Security**: one statement across the top (who designs and runs it), then six facts of one line each, a link to
  the privacy policy. Region claims per market (§7a).
- **Price**: a `.g6-sweep` wrapper around `.g6-card .g6-glow .tone-coin rounded-[1.75rem] p-6 sm:p-10` with a radial
  gold wash; the price per member per month `bg-gold-ink text-gradient font-display text-6xl sm:text-7xl`, from the
  catalogue; the yearly saving computed; three medallion badges (`imagery.md`) with the facts in HTML under them.
- **Comparison**: services in columns, ours first, the others anonymous (A社 / B社 / C社: naming competitors on a
  product page invites legal trouble and is rare in Japanese B2B), rows of ✓ / text / 「非公開」, a line 「各社公開情報
  をもとに当社作成（YYYY年M月時点）」. `.g6-card overflow-x-auto p-0` around `min-w-[300px] table-fixed
  border-separate`, our column `bg-gold/12`.
- **Inquiry form**: the kit's fields, a consent line on screen, a success state that says when they will hear back.
