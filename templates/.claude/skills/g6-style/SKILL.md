---
name: g6-style
description: >-
  The "G6" style of the Hokidon web app: champagne / metallic gold "light LED" on warm ivory (light) and warm black
  (dark), after a lit Ginza atrium, for a whole product. Guidance only, no source files: exact tokens (tones with one
  meaning each), keycap buttons, fields, sheet, InfoTip, app shell, duotone icons, QR with a logo; app screens
  (editor beside a live phone preview, settings, billing, locked paid features, chat, OCR card scan, team console
  with KPI tiles and charts, tables, shop and cart, public profile in the user's colour, always-light admin, A4
  print); the homepage with motion (3D phone hero, animated how-it-works tiles, scroll decks, click-to-play tour) and
  a B2B landing; image prompts, checks. Use whenever the user wants a homepage, landing page, web app, dashboard or
  admin that looks premium, gold, "sang trọng", "pro, animation hơn", "giao diện giống
  Hokidon", like Ginza Six / G6, or asks to restyle a site or app into gold light-and-dark, even if they only say
  "make it look more professional".
license: MIT
metadata:
  author: HoangThang
  version: '2.0.0'
---

# g6-style

A premium product: quiet ivory (or warm black) surfaces, gold used like light rather than like paint, and motion that
explains the product instead of decorating it. It was built for Hokidon, a digital business card service (Next.js
static export, Tailwind CSS v4, framer-motion): the homepage, the signed-in app (profile editor, settings, billing,
card scan, chat), the team console, the shop, the public profile pages, the admin and the printed letters all share
one token set and one component kit. It reads well for any product with a phone UI to show.

This skill is **guidance only**. It contains no source files: the project writes its own tokens, components and
scripts from the values, anatomy and methods in the reference files. The numbers there are the system (contrast was
checked on exactly these values); use them as written, do not approximate them.

What makes it look expensive, so keep these when adapting:
- **Few colours, one meaning each.** Gold = action / selected / done, champagne = links and focus, bronze = identity,
  rose = new / themes; in the app, small status colours: amber = in progress / orders, coin = paid, coral = danger.
  Everything else is warm neutrals. Glow marks only the one thing that matters on screen.
- **Calm app screens.** One gold key per view; settings as cards of rows; explanations behind a circled i (InfoTip)
  instead of paragraphs, while warnings, prices and limits stay visible; the user's live page always in view beside
  the editor; every state (empty, loading, locked, error, saved) designed, not left to chance.
- **Light, not paint.** Gold appears as LED strips (`.led-line`), a lattice of light behind the page, a skylight at
  the top of the hero, a ring of light turning around the one card a section points at (`.g6-sweep`), metallic
  gradients with a light band travelling through them (the hero CTA, the headline's second line).
- **Real product, real photos.** Real screen captures in phones; generated photos only for mood and the human
  moment, in the same warm gold light; tiny CSS scenes for "how it works".
- **Motion tells the story** (a card taps a phone, a pass rises, an address types itself, lines of light meet at
  "your page") and every loop ends on a readable picture.

## Reference files: load only what the task needs

| File | Read it when |
|---|---|
| `references/tokens.md` | Always: colour tokens (light + dark), tones and their meanings, the theme mechanism, the Tailwind v4 mapping, glows, fonts, gradients, base layer, backdrop, LED line, card, sweep, tone scopes, tables, article text, a user's brand colour. |
| `references/components.md` | Building any UI: keycap buttons, card / badge / chip, fields and password field, switch, stepper, InfoTip, sheet, app shell (header, nav pills, header slot, footer), app headings, logo, duotone icons, QR with a logo, phone frames, Reveal. |
| `references/app-screens.md` | Any screen of the product behind the homepage: page shells, editor + live preview, save bar, settings rows, empty / loading / error / locked states, plan and billing card, publish dialog, wallet buttons, chat, photo upload + OCR fill, team console (KPI tiles, charts, members, tables vs cards), shop and cart, public profile, admin, print. |
| `references/motion.md` | Any animation: easings, the animation tokens, every keyframe (entrance, ambient loops, the story loops of the tiles, page scroll, form fill), reduced motion, JavaScript loops. |
| `references/sections.md` | Planning or building a marketing page: page order, scroll decks on phones, section shell, hero, strip, animated tiles, "more than X", old way + one thing, product tour, plans, products row, for teams, latest posts, closing CTA, phone frame, video dialog, the business (B2B) landing. |
| `references/imagery.md` | Making pictures: codex exec photo prompts, flat illustrations from one style anchor, medallion badges, cutting out a logo, fitting a real screen into a generated photo, video encoding and click-to-play, QR codes in images, image sizes. |
| `references/checks.md` | Before shipping: screenshots, app states, sheets and focus, JS and LCP budgets, print, reduced motion, horizontal scroll, the button-overflow audit, languages, network. |

## Workflow

1. **Read the project first.** Stack (Tailwind v4? v3? plain CSS?), its design tokens, i18n, image pipeline, how it
   builds and deploys, its checks. Keep its conventions (file layout, copy rules, analytics hooks, test ids); this
   skill brings the look and the motion, not a new architecture. If the project already has a palette with tone
   names, map the G6 values onto those names (the Hokidon site did: lime → gold, aqua → champagne, iris → bronze,
   flare → rose, its paid "gold" → coin; `neon-card` → `.g6-card`, `on-neon` → `on-gold`) instead of renaming every
   class.
2. **Write the tokens.** Put the values of `references/tokens.md` and the keyframes of `references/motion.md` into the
   global CSS (after `@import "tailwindcss";` on Tailwind v4, or into the project's own variables), render one
   fixed `.g6-backdrop` (`aria-hidden`) in the page shell, and give the header a translucent ivory / black glass
   (`bg-surface-base/75 backdrop-blur-xl`).
3. **Build the kit before the screens** (`references/components.md`): buttons, fields, switch, sheet, InfoTip, shell,
   icons. A design gallery page (dev only) that shows every token, component and icon in light and dark side by side
   pays for itself: every later screen is checked against it.
4. **Plan with the user's content.** Marketing pages: the order in `references/sections.md`, keeping only the
   sections the product needs. App screens: the patterns in `references/app-screens.md`. Facts in the copy must be
   true today (no feature that is not live, prices and limits from the product catalogue, never typed twice). Ask
   the user for anything that is a business decision (prices on the page or not, which video goes where, what a free
   account may do).
5. **Build top-down**, one section or screen at a time, from its anatomy. After each, screenshot it at 390 px and
   1440 px in light AND dark (headless Chrome with `prefers-color-scheme` emulated), app screens also in their empty
   and locked states, and look at the pictures; fix before moving on.
6. **Media.** Real screens first (capture the actual app), generated photos where a human moment helps
   (`references/imagery.md`). Encode videos small; every video waits for a click.
7. **Verify** (`references/checks.md`), then ship through the project's normal gate (PR, CI).

## Motion rules (why the page feels smooth and stays fast)

- **Entrance on first paint is CSS** (`animate-rise` with a stagger), never framer-motion `initial` on the hero:
  server-rendered `opacity: 0` would wait for JavaScript and delay the largest paint.
- **Below the fold**, `whileInView` reveals once (16 px rise, 0.5 s, glide ease, ≤ 0.1 s stagger).
- **Ambient loops are CSS keyframes** on transform / opacity only (aurora, drift, marquee, scan, tap, toast, the
  story loops). No `filter: blur()` on big layers: use radial gradients for soft light.
- **JavaScript loops run only while visible** (`useInView`), e.g. the typing address, the tour.
- **Story loops end on the meaning**: give each animated element a static style equal to its end state (card on the
  phone, page open, pass up). With `prefers-reduced-motion` the global rule plays one 1 ms pass with no fill, so the
  static state is what stays, still explaining the step.
- **One transform per element.** Tailwind v4's `translate-*` / `rotate-*` use the separate `translate` / `rotate`
  properties, so they combine with a keyframe on `transform`; framer-motion `style={{ x, rotateX }}` writes
  `transform`, so nest: motion wrapper → CSS-animated wrapper → rotated wrapper → content.
- **Pointer tilt only for a mouse** (`pointerType === 'mouse'`), springy (stiffness ~110, damping ~18), off with
  reduced motion.
- **Videos never autoplay.** A dialog with `preload="none"` for intros; a tour that starts on ▶ or a step and runs one
  pass. Autoplay costs every visitor data and battery for something most do not watch.
- **App screens barely move.** No framer-motion there: `animate-pop-in` for a panel or a success mark, `animate-rise`
  for a chat bubble, spinners and skeletons while waiting, nothing that loops for decoration. Even the celebratory
  publish dialog is a still picture (the owner found the animated one too heavy).

## Colour rules that are easy to get wrong

- **Light effects must be redesigned for the light page.** A pale cream LED line or travelling light that glows on
  black is invisible on ivory: give each light its own per-theme variables (`--c-way-light` is `#b07a1c` deep gold
  with a glow on ivory, `#fff3d1` on black) and use the `ink-*` tones for rings and scan lines that must read in both.
- **Coloured text uses `ink-*`, never the raw tone** (raw gold on ivory is ~1.5:1). Text on a gold fill is `on-gold`
  (near black), never white.
- **Per-theme values live in `--c-*` variables**, read with `bg-(image:--c-…)` or `var()`. The `theme-dark` custom
  variant is for `:root` only; on an element it misses a theme picked with a toggle.
- **A dark card inside the light page** (the premium plan): `data-theme="dark"` on it so the dark tokens apply inside.
  Likewise `data-theme="light"` on a drawn phone screen and on the cream panel behind flat illustrations, which stay
  light in both themes. An admin is always light.
- **Data is not gold.** Charts use their own blue / orange palette per theme (`app-screens.md` §13): gold already
  means "action, selected".
- **Print has no theme.** Print CSS uses fixed hex colours and `print-color-adjust: exact` where the gold must stay;
  documents meant to be read (a manual) print black on white.

## Layout rules

- Sections `overflow-x-clip`; anything wider than the screen on purpose (marquee, sideways rows) carries
  `data-scroll-x` and clips or scrolls itself.
- Buttons `max-w-full`; tiles in narrow columns get `min-w-0` and a truncating label.
- Columns that depend on the room a component has (an editor between a menu and a preview) use container queries
  (`@container` + `@md:grid-cols-5`), not screen breakpoints: the screen can be wide while the column is narrow.
- Japanese text: headings in phrase blocks (each part up to 、/。 an inline-block); body text in narrow columns with
  `[word-break:auto-phrase]` + `text-pretty`.
- Phones 320–414 px: no horizontal scroll, chips that would cover the phone move under it, nothing between the header
  and the page (a second row under the header eats the screen).
- Everything fixed to the bottom pads for the safe area: `pb-[max(0.75rem,env(safe-area-inset-bottom))]`.
- One z-index scale for the whole app (`app-screens.md` §20), and sticky offsets tied to the 56 px header (`top-14`,
  asides `top-20`).

## Pitfalls met while building it

- Headless Chrome's user agent says "HeadlessChrome": APIs that block bots refuse it. Set a phone user agent when
  testing a flow that calls such an API.
- Running `next build` while `next dev` serves the same checkout breaks the dev server (both write `.next`): stop dev
  first, or build in another worktree.
- A JSON 404 from an API behind a CDN with custom error pages may come back as the site's HTML 404 page: check the
  status, not only the body.
- Generated images: ask for blank screens and blank cards, then put the real product on them; never ship generated
  text or logos.
- A chat box that sends on Enter breaks Japanese input (the Enter that confirms a conversion sends the message):
  Enter = new line, Ctrl / ⌘ + Enter = send.
- A shared component used by the root layout or the not-found page drags its libraries into every page: a public page
  with a JS budget grew by the landing's framer-motion this way. Keep heavy imports out of shared shells and measure
  the budget from the build output.
- A new input added by a tap must be focused inside the same tap (render it synchronously, then focus), or a phone
  will not open its keyboard.
