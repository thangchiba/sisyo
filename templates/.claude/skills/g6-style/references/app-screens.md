# g6-style app screens

The product behind the homepage: the signed-in app, a team console, a shop, public pages, an admin, print. Built only
from the kit in `components.md`, with the tokens of `tokens.md`. App screens are calm: almost no motion (CSS
`animate-pop-in` / `animate-rise` on arrival, nothing looping), feedback inline, one gold key per view.

## 1. The app's page shell (a "My page")

- One route with tabs read from `?tab=` (works in a static export). Layout `mx-auto max-w-7xl px-4 pt-6 pb-28 lg:grid
  lg:grid-cols-[15rem_minmax(0,1fr)] lg:gap-10 lg:pt-8`; content column `mt-5 min-w-0 lg:mt-0`; a banner slot above
  every tab `mb-5 space-y-2 empty:hidden`.
- **PC sidebar** `hidden lg:block` → `sticky top-20 space-y-5`: groups with a heading `px-3 pb-1 text-[11px] font-bold
  tracking-wider text-muted`; items with an icon in the tab's tone; active `tone-{t} bg-surface font-bold text-ink-title
  shadow-edge ring-1 ring-line` plus a lit bar on the left edge `before:absolute before:inset-y-2 before:left-0
  before:w-1 before:rounded-full before:bg-tone before:shadow-[0_0_10px_var(--tone)]`; idle `text-ink-soft
  hover:bg-surface/70`. A switcher (which profile) sits on top; on phones above the tab content.
- **Phone menu** in the header slot (`components.md` §8): a toggle pill showing the current tab (`tone-{t} flex h-9
  min-w-0 items-center gap-1.5 rounded-full bg-tone/12 pr-2.5 pl-2 text-[13px] font-bold text-ink-title ring-1
  ring-inset`, `ring-tone/55`, open `ring-tone shadow-glow-sm`: the tab's glowing icon, its name `max-w-[6.5rem]
  truncate` (hidden below 360 px), a menu / close icon) that opens a panel under the header, portalled to `<body>`: scrim `fixed inset-x-0 top-14
  bottom-0 z-40 bg-black/30 backdrop-blur-[1px]`, holder `fixed inset-x-0 top-14 z-40 max-h-[calc(100dvh-3.5rem)]
  overflow-y-auto`, panel `mx-auto max-w-md animate-pop-in rounded-card bg-surface p-2 shadow-float ring-1
  ring-line-strong`, items a `grid grid-cols-2 gap-1.5` of tiles (active `bg-tone/15 font-bold ring-2 ring-tone/70`).
  Closes on a pick, the scrim, Esc and a tab change.
- **Tab tones** follow the tone meanings: profiles / card scans / account bronze; themes / blog / designs rose;
  contacts / visits / support champagne; orders amber; billing coin.
- Tab header: `flex items-center gap-1.5` with an h2 `text-xl font-bold text-ink-title` and an InfoTip, the lead `mt-1
  text-sm text-muted`. Content width per tab: `max-w-3xl` forms, `max-w-4xl` billing, `max-w-5xl` settings in `grid
  gap-4 lg:grid-cols-2 lg:items-start`.
- Page states: skeleton `mx-auto h-64 max-w-md animate-pulse px-4 pt-10` → `h-full rounded-card bg-surface-2`;
  signed out: a centred muted line and a full-width sign-in key; a load error `text-center text-sm text-danger`.

## 2. Editor beside a live phone preview

- `lg:grid lg:grid-cols-[minmax(0,1fr)_340px] lg:gap-10`: the form `min-w-0 space-y-4 pb-24 lg:pb-0`, the preview
  `hidden lg:block` → `sticky top-20 flex flex-col items-center gap-3`, a caption `text-xs font-bold tracking-wider
  text-muted` over the live phone (`components.md` §13, `scale` 0.78). The preview renders the same components as the
  public page, from the unsaved form state, so what you see is what visitors get.
- Phones: a `secondary` 「プレビュー」 key in the save bar (`lg:hidden`) opens a sheet with the phone at 0.7. A
  preview that needs the whole screen (a design studio) uses the full sheet; fit its scale to the screen:
  `min((W − 48) / 399, (H × .92 − 110) / 836, .9)`, never below 0.5.
- When phone and PC layouts differ in structure (an iframe preview), decide in JS with `matchMedia('(min-width:
  64rem)')` so the heavy part exists once, not twice behind `hidden`.
- Columns that depend on the room a component has (an editor between a menu and a preview) use container queries
  (`@container` on a wrapper, then `@md:` / `@3xl:`), never screen breakpoints: at 1024 px the column is narrow.

## 3. Section cards and settings rows

- Section: `<Card padding="lg">` → `mb-4 flex items-center gap-1.5` (h2 `text-lg font-bold text-ink-title` + InfoTip);
  with actions `flex flex-wrap items-center justify-between gap-3`. A heading with a meaning gets a 24 px toned icon.
- **Rows that move**: arrow buttons, not drag and drop (works with a thumb, a keyboard and a screen reader): `flex
  size-9 items-center justify-center rounded-xl text-muted hover:bg-surface-2 disabled:opacity-30` for up, down,
  delete. Row `rounded-card border border-line bg-surface p-3 shadow-edge`; a row someone else controls (a team
  admin) `bg-surface-2/60` with a lock icon and a short line why.
- **Add tiles**: `@container` → `grid grid-cols-4 gap-2 @md:grid-cols-6`, tile `rounded-control border border-line
  bg-surface px-1 py-2.5 text-xs font-bold shadow-edge hover:-translate-y-px hover:border-gold/70 hover:shadow-glow-sm`
  with a truncating label. A new row renders synchronously (`flushSync`), then its input is scrolled to the centre and
  focused **inside the tap**, so a phone opens its keyboard.
- **Radio tiles**: checked `bg-gold/10 ring-2 ring-gold/70`, keyboard focus `has-[:focus-visible]:ring-4
  has-[:focus-visible]:ring-champagne/40`.
- **A setting that saves on its own** (a switch): change at once, roll back on failure, a result line under it
  `mt-2 text-xs text-success` (`role="status"`, 「保存しました」 cleared after 2 s) or `text-danger` (`role="alert"`).
- Lists: `ul divide-y divide-line` in a card, rows `p-4 sm:p-5`.
- **Segmented control**: track `inline-flex rounded-full bg-surface-2 p-1 ring-1 ring-line`, item `inline-flex h-9
  items-center gap-1.5 rounded-full px-4 text-sm font-bold`, on `bg-surface text-ink-title shadow-sm ring-1 ring-line`,
  off `text-muted hover:text-ink-title` (links with `aria-current` when they change the URL). Filters and periods:
  chips. A tab list where the choice is strong: gold pills (`bg-gold font-bold text-on-gold shadow-glow-sm`).
- Disclosure: `<details class="group">` with a chevron `group-open:rotate-180`.

## 4. Save bar and feedback

- **Save bar**, fixed at every width: `fixed inset-x-0 bottom-0 z-40 border-t border-line bg-surface-base/85 px-4 pt-3
  pb-[max(0.75rem,env(safe-area-inset-bottom))] backdrop-blur-xl` → `mx-auto flex max-w-6xl items-center gap-2`: a
  status line `min-w-0 flex-1 truncate text-sm` (muted 「未保存の変更があります」, success, or danger with
  `role="alert"`), the phone preview key, and the gold key `size lg min-w-32` disabled while nothing changed or while
  saving (「保存しています…」). The page reserves room under it (`pb-28`).
- **No toasts.** Feedback stays where the eye is: the save bar's line, a `role="status"` line that clears itself
  (~2 s), a copy button that swaps its icon for a success check, and banners at the top of the tab.
- **Banner**: `tone-{coin|gold|amber} flex items-start gap-3 rounded-card bg-tone/12 p-3 ring-1 ring-tone/45
  ring-inset sm:p-4`, an icon or a spinner, the text, an optional `size-9` dismiss. A payment that takes a while walks
  amber "waiting" (spinner) → amber "slow" (a reload key) → gold "done".
- **Success medallion** (setup done, order placed): `animate-pop-in rounded-full bg-gold-face text-on-gold
  shadow-[inset_0_1px_0_rgb(255_255_255/.6),0_4px_0_#9a6f22,0_0_28px_rgb(242_199_110/.45)]` with a check.
- **Chat composers and sheet footers** stick to the bottom: `sticky bottom-0 z-20 -mx-4 border-t border-line
  bg-surface-base/90 px-4 pt-2.5 pb-[max(0.75rem,env(safe-area-inset-bottom))] backdrop-blur-xl` (from `lg` a
  floating card: `lg:bottom-4 lg:rounded-card lg:shadow-float`); inside a sheet `sticky -bottom-5 -mx-5 -mb-5 border-t
  border-line bg-surface px-5 py-3`.

## 5. Empty, loading, error

- Empty: `rounded-card border border-dashed border-line-strong p-6 text-center text-sm text-muted` (say what to do,
  with the add action next to it); an empty chat shows the AI's greeting and starter chips.
- Skeleton: `animate-pulse rounded-card bg-surface-2` blocks the size of the content (`h-32` ×2 in `grid gap-3
  lg:grid-cols-2`), `aria-busy` on the region.
- Spinner: `size-4 animate-spin rounded-full border-2 border-gold border-t-transparent` (`size-8 border-4` for a
  pane). Long lists: a sentinel (`h-px`) that loads more, plus a ghost 「もっと見る」 key as the fallback.
- Error: `text-sm text-danger` with `role="alert"` and an outline 「再試行」 key with a refresh icon; boxed:
  `rounded-control bg-coral/10 px-3 py-2 text-sm text-danger ring-1 ring-coral/40 ring-inset`; a warning is the same
  in amber (`bg-amber/12 ring-amber/45`, `text-warning`).
- A test / demo mode banner: `rounded-card border border-amber/45 bg-amber/12 px-4 py-3`.

## 6. A paid feature on a free account

One flow for every lock: any locked action calls `onLocked(feature)`, which opens one **offer sheet** (the free trial
if never taken, else the plans), its first line a lock icon in coin and a bold title naming the feature.

- **Locked panel** (a whole tab): `<Card tone="coin" padding="lg" class="max-w-3xl space-y-4">`, a lock disc `flex
  size-10 items-center justify-center rounded-full bg-coin/20 text-ink-coin ring-1 ring-coin/55 ring-inset`, title,
  a muted line, what you get as a check list in `border-t border-line pt-4`, a large gold key (or the feature's
  short video).
- **A list cut off**: the newest N rows, then a card 「ほかにN件」 with a lock in `text-accent` and a small outline
  "unlock" key.
- **Inline lock**: `inline-flex items-center gap-1 text-xs font-bold text-ink-coin` with a 14 px lock, beside the
  thing.
- **Locked switch**: the whole row is a button that opens the offer; the switch drawn dimmed (`bg-surface-3
  opacity-60`) and an amber line 「プレミアムのご利用中に使えます。」.
- Locked by a team admin, not by money: `text-xs font-bold text-ink-bronze` + lock, the fieldset `opacity-60`.
- Keep the free product useful: lock the extra, never the core; the lock line and the price stay on screen (not in
  an InfoTip).

## 7. Plan and billing

- **Status card**: `<Card tone="coin">` when subscribed: an eyebrow, the plan name `text-2xl font-bold` with a 28 px
  crown, badges (trial, renews, cancelled); facts as a `<dl>` `grid divide-y divide-line overflow-hidden
  rounded-control bg-surface-2/40 ring-1 ring-line sm:auto-cols-fr sm:grid-flow-col sm:divide-x sm:divide-y-0`;
  alerts amber or coral; the "payment method / cancel" action under a `border-t pt-4`. Grid of cards `grid
  items-start gap-4 xl:grid-cols-2`.
- **Offer card**: the black-and-gold plan card of `sections.md` §6 (dark in both themes, `.g6-sweep` wrapper,
  prices from the catalogue, the yearly saving computed). The same component serves the homepage and the billing tab.

## 8. The publish dialog (a moment to celebrate a save)

After a save that goes live worldwide, a gold-foil dialog says so once, with a still picture of the page reaching
the world. It is the one place with its own fixed colours (a printed-foil look the tokens do not carry):

- Native `<dialog>`, mounted closed while the editor is open, `showModal()` in a layout effect (before paint); Esc
  → `preventDefault` + close; a click on the backdrop (`e.target === e.currentTarget`) closes.
- `.dialog { padding: 3px; width: min(600px, calc(100% - 16px)); max-height: 94dvh; overflow: auto; background:
  linear-gradient(125deg, #9b6220, #ffe6a0 19%, #ab7834 46%, #ffeca8 74%, #9a692c); border: 1px solid #8d622d;
  border-radius: 21px; box-shadow: 0 18px 65px #21130466 }`, `::backdrop { background: #251f1980 }` (no blur).
- Inner frame: `border: 1px solid #91672c; border-radius: 17px; padding: 0 16px 13px; background:
  linear-gradient(145deg, var(--ivory), var(--shade)); box-shadow: inset 0 0 0 3px var(--ivory), inset 0 0 0 4px
  var(--fine)` (a double rule). Variables light / dark: ivory `#fff5df` / `#302820`, shade `#efddb7` / `#211c18`,
  fine `#c8a468` / `#795f3c`, ink `#392a20` / `#f8ebce`, muted `#6b5c4b` / `#ccbfa8`, gold `#805f20` / `#e5c57e`
  (dark from `prefers-color-scheme` unless `data-theme="light"`, or `[data-theme='dark']` on `<html>`).
- Band: the logo (32 px), a title in tracked serif (`500 clamp(19px, 5vw, 26px) Georgia, serif; letter-spacing:
  .13em`) between two hairline dashes (`width: 7%`), a round 40 px close button.
- The picture: an inline SVG world of gold dots on warm black (`radial-gradient(ellipse at 48% 34%, #463725, #231e19
  58%, #110f0d)`, `border: 3px double #d7ad5d; border-radius: 17px 5px`), the home city glowing, curves to cities on
  every continent, computed once; 「図はイメージです」 under it. Stats as a `<dl>` of 4 columns (2 below 680 px, where
  the dialog also sits at the bottom: `margin: auto auto 8px`).
- Steps: 0–5 s 「保存しました。世界各地へ配信中…」 beside a globe; at 5 s a gold check, 「世界中で公開されました」 and
  the public URL; the heading `aria-live`. **No animation, no blur, no filters** (the owner found the animated
  version too heavy). A 「次回から表示しない」 checkbox (localStorage) turns later saves into a dotted-underline line
  in the save bar that reopens it.

## 9. Chat (an AI helper, a chat-style wizard)

- Log `role="log" aria-live="polite"`. AI bubble after a 32 px logo mark: `g6-card min-w-0
  max-w-[min(36rem,calc(100%-2.75rem))] rounded-2xl rounded-tl-md px-4 py-3 text-[15px] leading-relaxed`. User bubble
  `tone-gold` in `flex justify-end pl-10`: `rounded-2xl rounded-tr-md bg-tone/15 px-4 py-3 ring-1 ring-tone/50
  ring-inset whitespace-pre-wrap`; in a wizard the user's answers are buttons that reopen the answer for editing
  (`hover:-translate-y-px`, the one being edited `shadow-glow ring-2 ring-gold`).
- Entrance `animate-rise [animation-duration:.45s]`; typing: three dots `size-2 animate-bounce rounded-full
  bg-ink-gold/70` delayed 0 / 160 / 320 ms, shown 400–700 ms before each scripted line (skipped with reduced motion);
  streamed AI text through a typewriter ticking every 33 ms; while working, a gold spinner and a stage label.
- Auto-scroll that follows the newest message must subtract the 18 px `animate-rise` offset when measuring.
- Suggestions: starter chips under the greeting (`pl-[2.625rem]`, `inline-flex min-h-9 max-w-full items-center
  rounded-full bg-surface px-3 py-1.5 text-left text-sm font-bold text-ink-soft ring-1 ring-line-strong ring-inset
  hover:text-ink-title hover:ring-gold/70`); choice cards `grid gap-2 sm:grid-cols-2`
  (picked `bg-gold/15 shadow-glow-sm ring-gold/70`, plus a dashed 「その他」 card); quick replies `inline-flex h-9
  rounded-full px-3 text-sm font-bold ring-1` (the suggested one champagne).
- Message box: a textarea `max-h-[32dvh] min-h-[4.25rem] resize-none` and a square send key (`w-12 px-0`).
  **Enter makes a new line, Ctrl / ⌘ + Enter sends**: the Enter that confirms Japanese (IME) input must never send.
- A monthly allowance meter in the composer: `h-1.5 w-14` bar, champagne, amber from 80 %.

## 10. Photos, card scan and a form the app fills

- Hidden `<input type="file">`, its value cleared after each pick (the same file can be picked again). Avatar: a crop
  sheet with a round mask (`shadow-[0_0_0_999px_rgba(15,23,42,0.55)]` around a circle), pointer capture with
  `touch-none`, a zoom range. Cover `aspect-[1200/630] rounded-card bg-surface-2 ring-1 ring-line`.
- Adding cards: a sheet with two `xl` keys side by side from `sm` (camera, files); a camera view `fixed inset-0 z-[70]
  bg-black` with safe-area padding; an upload queue with a live count, a progress bar (`h-1.5 bg-gold
  transition-[width] duration-300`) and rows with a spinner, done, failed or retry.
- **A form filled by the app** (OCR, autofill): while waiting, a `.scan-down` line (`h-0.5 bg-gold shadow-glow`) runs
  over the photo and a status line moves on every ~1.8 s (stopping on its last step) so a few seconds never look
  stuck; then the fields fill one after the other, top to bottom (~260 ms apart), each with `.fill-in` (`motion.md`
  §5) and a new React `key` so the animation restarts; never overwrite what the user typed; an unsure reading shows
  `bg-warning/8 ring-1 ring-warning/30` with confirm and fix actions. Around it: scale the photo in the browser to
  ≤ 1600 px and send JPEG; poll a bounded number of times (e.g. 6 long polls of ~9 s); drop an answer that belongs to
  an older photo; a photo that cannot be read stays attached and the user types.

## 11. Small things that recur

- Progress (profile completeness): track `h-2 rounded-full bg-surface-3 ring-1 ring-line ring-inset`, fill
  `bg-[linear-gradient(90deg,var(--c-gold-ink),var(--c-champagne-ink))] shadow-glow-sm transition-[width] duration-500
  ease-glide`, `role="progressbar"`.
- Wallet buttons: use Apple's and Google's official badges unmodified (`block h-12 w-auto`), and give the Apple key
  the same width as Google's badge through a variable (`--google-w: calc(3rem * 201 / 55)`).
- Confirm before deleting: an inline confirm that replaces the actions (`space-y-2.5 rounded-control bg-surface-2 p-3
  ring-1 ring-line ring-inset`: the question, a `danger` key, a ghost 「キャンセル」 with `autoFocus`, focus back to
  the original buttons afterwards). Prefer it to `window.confirm` and to a second sheet on top of a sheet.
- Article editor: `@container` with `@3xl:grid-cols-[minmax(0,1fr)_19rem]`, the side panel `@3xl:sticky
  @3xl:top-20`; a keycap toolbar `sticky top-14 z-10` with buttons `shadow-[0_2px_0_var(--c-keycap-depth)]
  active:translate-y-0.5`; checks drawn as ○ good, △ ok, × bad.

## 12. Team console

- Shell like §1: `mx-auto max-w-7xl px-4 pt-6 pb-28 lg:pt-8`, `lg:grid lg:grid-cols-[15rem_minmax(0,1fr)] lg:gap-10`,
  content `min-w-0 space-y-6`; a member without admin rights gets one `max-w-3xl` column and no menu. Sections from
  `?section=`. PC: the same sidebar as §1 (lit bar on the active item); phones: a native `<Select>` of the sections
  (`lg:hidden`), which is fast and needs no menu code. Section tones: insights champagne, members bronze, templates
  and print rose, billing coin.
- Header: the team's logo `size-12 rounded-xl bg-white object-contain p-1 ring-1 ring-line` (or a bronze building
  icon tile), an eyebrow `text-xs font-bold tracking-wider text-muted`, the name `truncate text-xl sm:text-2xl`, state
  badges (pending warning, active success, inactive danger; owner coin).
- Section header `flex flex-wrap items-start justify-between gap-x-4 gap-y-3`: title `text-xl font-bold` + InfoTip,
  actions wrapping under it on phones. A control someone may not use shows why in a `text-xs text-muted` line under
  it (a gate note) instead of vanishing.
- Notices `rounded-card px-4 py-3 ring-1 ring-inset` + a tone (`bg-gold/10 ring-gold/50`, amber, coral `bg-coral/10
  ring-coral/45`, champagne); amber and coral with `role="alert"`.
- **KPI tiles**: `grid grid-cols-2 gap-3 sm:grid-cols-3 xl:grid-cols-5`, each a card with a toned icon and a `text-sm
  font-bold text-muted` label, the value `mt-2 text-2xl font-bold text-ink-title sm:text-3xl`, and a change line
  with an arrow AND words (`text-success` / `text-danger` + "vs the previous 30 days"): colour is never the only cue.
- Members: a seat meter (`h-2 rounded-full bg-surface-2 ring-1 ring-line`, fill `bg-gold`, `bg-amber` when full);
  role badges (owner coin, manager bronze, may see all cards accent, you success, expired invitation warning); an
  invite form `flex flex-col sm:flex-row` with the submit `sm:min-w-40`, a success line `role="status"`, and, when
  the seats are full, a link to billing in the message; the list a `Card padding="none"` with `divide-y divide-line`;
  permissions as switches in `rounded-control bg-surface-2 p-3 ring-1 ring-line`.
- Rows of physical items (NFC cards): `flex min-h-16 w-full items-center gap-3 rounded-card bg-surface px-3 py-2.5
  ring-1 ring-line focus-visible:ring-4 focus-visible:ring-champagne/40`, the item's picture with
  `drop-shadow-[0_4px_8px_rgb(40_28_8/.22)]` (inactive `opacity-50 grayscale`); filter chips with counts; list
  `grid grid-cols-1 gap-2 xl:grid-cols-2`. An order sheet: `size-12` quantity keys, the chosen line `bg-gold/10
  ring-gold/60`, the total `text-2xl font-bold` + 税込.
- Template editors (what members' pages inherit): §2's layout with a `320px` preview; mode cards selected `bg-gold/10
  ring-2 ring-gold/70`, locked-for-members `bg-coin/12 ring-2 ring-coin/70` + a lock; the save bar here is a card
  that sticks inside the column: `sticky bottom-3 z-10` → `Card shadow-float` with dirty / saved (gold check) / error
  messages. A three-pane editor: `lg:grid-cols-[10.5rem_minmax(0,1fr)_18rem]`, side panes `lg:sticky lg:top-20`,
  reordered with `order-*` on phones; tabs underlined with `shadow-[inset_0_-2px_0_var(--color-gold)]`.

## 13. Charts

No chart library: columns, meters and segmented bars from divs and small SVG, which keeps them themeable, accessible
and light.

- **Data colours are not gold.** Gold means "action / selected" in this style, so data uses a separate palette set
  per section as CSS variables, light / dark: views `#2a78d6` / `#3987e5` (mid `#86b6ef` / `#1c5cab`, soft `#cde2fb` /
  `#0d366b`), a second series `#eb6834` / `#d95926`, a third `#1baf7a` / `#199e70`, other `#a89a80` / `#6f634d`.
  Switch them with `prefers-color-scheme`, overridden by `data-theme` (the same rules as the tokens). Validate a new
  palette for contrast in both themes (skill `dataviz` if the project has it).
- Daily columns: a 136 px plot, bars `w-full max-w-6 rounded-t-[4px]` (1 px gaps and `rounded-t-[1px]` above 31
  days), gridlines `border-t border-line`, baseline `border-line-strong`; the day under the pointer `bg-surface-2`, the
  others at opacity .55; the plot is ONE tab stop moved with arrows, Home and End; a readout in the `figcaption`
  (`aria-live`); a 「表で見る」 `<details>` with the same data as a table (`max-h-96 overflow-auto`, `sticky top-0`
  header).
- Meter list: `grid-cols-[minmax(0,1fr)_auto] sm:grid-cols-[9rem_minmax(0,1fr)_auto]`, tracks `h-2 rounded-full` in
  the soft data colour. Segmented bar: `flex h-2 gap-0.5`, `flex-grow` per part, a swatch `<dl>` legend.
- States: loading `h-72 animate-pulse rounded-card bg-surface-2`; while a new range loads the old figures stay,
  `opacity-60 transition-opacity duration-200` + `aria-busy`; a new team with no data gets a champagne card that says
  what will appear; empty a `text-sm text-muted` line. Ranges are chips.

## 14. Tables, cards, search, pages

- **A table from `md`, cards on phones**: table `hidden overflow-hidden rounded-card bg-surface ring-1 ring-line md:block
  table-fixed`; sortable headers are `<button>`s in `th` with `aria-sort` (`border-b border-line bg-surface-2 px-3
  py-2`); long text `truncate` with the full value in `title`; columns that can wait `hidden xl:table-cell`. Phones:
  a `<Select>` for the sort + cards, each with a `dl grid grid-cols-2 min-[360px]:grid-cols-3` of mini stats
  (`rounded-control bg-surface-2 px-1 py-2`, a `text-2xs` label over a `text-lg` value). A user may switch table /
  cards themselves (a segmented control, remembered in localStorage, default from `matchMedia('(min-width: 768px)')`).
- A sticky table header (`sticky top-14 z-10 bg-surface-2`) needs its frame clipped with `[overflow:clip]`, not
  `overflow-hidden` (which makes a scroll container and breaks sticky). Rows that open a detail: `cursor-pointer
  hover:bg-ink-title/[.035]`, the detail in the wide sheet.
- The global `table { min-width: 520px }` applies everywhere: give a small table `min-w-0` or its own minimum.
- Bulk actions: a bar `rounded-card bg-surface p-3 shadow-sm ring-1 ring-accent/40` when rows are selected.
- Search field: `rounded-control bg-surface px-3 ring-1 ring-line focus-within:ring-2 focus-within:ring-champagne/60`
  around an `h-11 bg-transparent outline-none` input and a search button. Debounce by cost: a list filtered locally
  300 ms; a search that hits a paid or heavy backend 1.5 s, while Enter, the button and an emptied box search at once.
  Filters `md:grid-cols-[minmax(0,1fr)_16rem]`, then `grid-cols-2 md:grid-cols-4` selects at `h-11`.
- Pager: pages of 20, 「全N件中 21–40件」 and 「2 / 7」, outline keys `min-h-11`, a spinner while loading, back to the
  top of the list on change.

## 15. Shop and cart

- Page `max-w-5xl`; perks as badges; a closed shop says so in an amber box (`tone-amber rounded-card bg-tone/12 p-4
  ring-1 ring-tone/40 ring-inset`) and still shows the products.
- **The cart is the page**: no drawer. The product grid `grid max-w-md gap-5 md:max-w-none md:grid-cols-2`, then a
  summary card. Each item spans 5 rows of a subgrid (`md:row-span-5 md:grid md:grid-rows-subgrid` on both the `li`
  and the card), so pictures, names, prices and keys line up across cards whatever the text length.
- Product card: `.g6-card .g6-glow .tone-coin flex h-full flex-col overflow-hidden`; in the order it gets
  `outline-2 outline-gold/70`. Picture `h-56 sm:h-64` on `bg-[radial-gradient(80%_70%_at_50%_42%,rgb(242_199_110/.26),transparent_72%)]`,
  the product tilted with `drop-shadow-[0_18px_22px_rgb(40_28_8/.28)]`, a count badge in the top right once added.
  Price `font-display text-[2.75rem] leading-[1.15] font-bold tracking-tight tabular-nums` + 「税込・送料無料」
  `text-sm text-muted`; discounted: the list price struck through above it and a warning 「N%OFF」 badge.
- What comes with it (bonus months of the plan): `tone-coin flex items-start gap-2 rounded-2xl bg-tone/12 p-3 text-sm
  font-bold text-tone-ink ring-1 ring-tone/40 ring-inset` with a gift icon and an InfoTip holding the rules and a
  worked example.
- Quantity: round keys `size-11 rounded-full ring-1 ring-line-strong hover:ring-gold/70` around a typed field `h-11
  w-16 text-center font-display text-xl`.
- Summary: a volume-discount note, a `<dl class="divide-y divide-line border-y">` (list price struck, −volume discount,
  −code, the total `font-display text-3xl`), a gold hint 「あとN枚でX%OFF」, an amber alert over the limit, a
  champagne box where shipping is limited (non-Japanese pages: "ships to Japan only"). Code field: an `uppercase
  font-mono` input + an outline 「適用」; once applied a coin pill (`rounded-full bg-tone/12 ring-1 ring-tone/45`) with a
  remove button. A code shown under a price is `font-mono select-all`. Discounts are computed by the server and
  carried to the payment page; the page only shows them.
- Order result: success a gold-face medallion with `animate-pop-in`; waiting `size-12 animate-spin rounded-full
  border-4 border-gold border-t-transparent`; error a coral circle with what to do next.

## 16. A public page in the user's colours (a profile)

- Frame `min-h-dvh sm:py-8` → `relative mx-auto flex min-h-dvh max-w-[440px] flex-col bg-surface-base sm:min-h-0
  sm:overflow-hidden sm:rounded-[2rem] sm:border sm:border-line sm:shadow-float`: a phone-width column that floats on
  the theme's background on a PC. System fonts only (`tokens.md` §6), a strict JS budget, the cover painted before
  the JS (the server writes its `<img>` into the shell).
- Header variants: a cover photo `aspect-[1200/630]` with the avatar `size-[131px] -mt-[66px] ring-4 ring-surface`; a
  band in the brand colour (`h-32`); a 6 px brand top border with the avatar `ring-2 ring-(--brand) ring-offset-4`; a
  clean header with a `h-[3px] w-10` brand bar. Avatar position (floating / inside × left / centre / right) by
  `data-avatar` attributes in plain CSS, no JS.
- The user's brand colour leads (`tokens.md` §7, `.profile-brand`); themes re-theme the card like a `data-theme`
  subtree: a pinned scheme, `--c-*` overrides on the root, background art, an icon set, `--card-accent` for the save
  key (the `accent` button).
- Body blocks `.g6-card p-4`; links are link rows (`flex flex-col gap-2.5`) whose hover ring and glow take the brand
  colour; other services' logos as their own marks.
- Actions: a full-width primary key 「連絡先に保存」 + a square share key `size-12` with the keycap depth; the share
  sheet holds the QR (`size-48 rounded-xl bg-white p-2`), the URL and a copy key; iOS gets numbered steps where its
  share flow differs.
- A visitor sending something back (their own card): choice rows `rounded-2xl bg-surface p-4 ring-1 ring-line
  hover:ring-2 hover:ring-coin/60`, a sent state with a `size-14 rounded-full bg-primary/15` mark.

## 17. Manual and long help pages

- `max-w-6xl lg:grid lg:grid-cols-[15.5rem_minmax(0,1fr)] lg:gap-12`; a contents sidebar `sticky top-14
  max-h-[calc(100dvh-3.5rem)] overflow-y-auto`, the active entry `border-l-2 border-ink-gold bg-surface-2`; phones: a
  bar `sticky top-14 z-20 bg-surface-base/90 backdrop-blur-xl` that opens the contents in a sheet.
- Article `max-w-[70ch]`, body `text-[0.97rem] leading-[1.9]`; h2 `mt-14 border-t border-line pt-8`; notes
  `border-l-4 border-l-ink-champagne` (amber for warnings); wide tables `overflow-x-auto rounded-card border` with
  `min-w-[36rem]`; portrait screenshots `max-w-[18rem] rounded-[1.75rem]`. Index cards `.g6-card .g6-glow .tone-*
  hover:-translate-y-0.5`. A small toast is allowed here (copied a link): `fixed bottom-6 z-50` pill with an opacity
  transition.
- Print: everything in `@media print`, `@page { margin: 15mm 14mm 16mm }`, gold dropped on purpose (`#1a1a1a` on
  white: a manual is read, not admired), each h2 on a new page, images `max-height: 110mm`, links print their address
  (`attr(data-print-url)`), screen-only parts `print:hidden`.

## 18. Admin

- **Always light** (`data-theme="light"` on its layout): a work tool, dense and plain. A dark slate sidebar `w-64
  bg-[#1f2b37]` (`sticky top-0 max-h-dvh overflow-y-auto`; items `text-slate-300`, active `bg-white/10 font-bold
  text-white`, group labels `text-[11px] uppercase text-slate-400`); phones: a drawer `fixed inset-0 z-40` with a
  `bg-black/40` scrim and a `w-72 max-w-[85vw]` panel; header `sticky top-0 z-30 h-14 bg-surface/95 backdrop-blur`;
  main `max-w-[1400px] px-3 lg:px-8`. Controls `h-9` / `h-10`, `text-sm`; plain `slate-*` is fine here.
- Filter tabs: `-mb-px border-b-2` underlines with a count pill (`bg-primary text-on-primary` when active). KPI tiles
  `rounded-card border border-line bg-surface p-4 shadow-sm`, value `text-3xl font-bold tracking-tight`, grids `grid
  gap-4 sm:grid-cols-2 xl:grid-cols-4`; hairline grids with `grid gap-px bg-line`.
- Wide tables (`min-w-[1040px]`) from `md`, cards on phones; or rows that stack: `block md:table`, each `td` `flex
  justify-between` with its label beside the value.
- Status badges by kind: shipping pending warning, preparing / packed accent, shipped success, delivered neutral,
  cancelled danger; payment succeeded success, pending / partly refunded warning, failed danger, refunded neutral;
  late always danger; all `whitespace-nowrap`.
- Order detail `grid items-start gap-4 lg:grid-cols-[minmax(0,1fr)_22rem]`: status pills (current `bg-primary
  text-on-primary`, done `bg-primary/10`), a confirm box before a state change, a timeline of 11 px dots joined by a
  `w-px bg-line` rule, facts as `grid-cols-[7.5rem_minmax(0,1fr)]`.
- A phone admin for packing and shipping: a bottom nav `fixed bottom-0 z-30 grid h-16 grid-cols-4
  pb-[env(safe-area-inset-bottom)]`, outcome panels `bg-success/10` / `bg-warning/10` / `bg-danger/10` with 56 px icons.

## 19. Print: letters and cards

- A print root portalled as a direct child of `<body>`, every other child hidden in print (`body > *:not(.print-root)
  { display: none }`), `@page { size: A4 portrait; margin: 0 }` (or `<w>mm <h>mm` for another sheet), pages `width:
  210mm; height: 296mm` (1 mm under the sheet: content that rounds past it adds a blank page), positions in mm and
  type in pt. Print CSS unlayered with its own prefix, and `img { max-width: none }` (Tailwind's preflight caps
  images at 100 %).
- **Keeping the gold**: backgrounds print only with `print-color-adjust: exact` (+ `-webkit-`); gold as fixed hex
  (`#c49a45`, `#8a6211`, `#d8bd85`), never theme variables (print is always "light"). A card meant for a print shop is
  drawn on a canvas at 300 dpi and exported as a PNG with a pHYs chunk (the dpi), so the printer gets pixels, not CSS;
  crop marks 0.2 mm; a business card 91 × 55 mm, a sheet of 2 × 5 with 14 / 11 mm margins.
- Letters: several designs (washi, sumi, hakuji…) from one layout; another paper size is the A4 layout scaled with
  `transform`; spare height shared by flexible gaps (`flex: 1 1 0; min-height: var(--gap)`).
- Fonts: a print font with `font-display: block`, and `await document.fonts.ready` (and the QR, up to 3 s) before
  `window.print()`; a canvas loads its font files before drawing.
- On screen, a preview of the sheet: `aspect-[91/55] bg-white shadow-sm ring-1 ring-black/10`.

## 20. Layers, offsets and other traps

| z | What |
|---|---|
| 10 | sticky toolbars, table headers (`top-14`, under the 56 px header), a sticky save card |
| 20 | chat composers, a help page's phone bar |
| 30 | the header, the admin header, a phone admin's bottom nav, small dropdowns |
| 40 | the phone menu, the save bar, the language popover, the admin drawer |
| 50 | sheets, a help page's toast |
| 60 | a preview overlay above a sheet, InfoTip popovers |
| 70 | the camera |
| top layer | native `<dialog>` (video, publish) |

- Sticky asides use `top-20`; anything that hard-codes the header height (`calc(100dvh - …)`) must change with it.
- Two stacked modals both listening for Esc on `window` close together: the upper one listens in the capture phase
  and calls `stopPropagation` (and traps Tab when it is a full overlay).
- Scroll lock with `body.style.overflow` only (no iOS fix); a native `<dialog>` does not lock the page at all.
- Safe areas on everything fixed to the bottom (`pb-[max(0.75rem,env(safe-area-inset-bottom))]`) and on the camera's
  top.
- Scaled previews: either `transform: scale` in a box of the scaled size, or CSS `zoom` for tiny thumbnails; never
  both in one tree.
- The header slot is `null` on the first render: render a page's phone menu only once it exists.
- Pictures that are drawn on ivory (flat illustrations, phone screens) sit on a fixed light panel in both themes:
  `data-theme="light" rounded-2xl bg-[#fbf6ea] ring-1 ring-line`.
