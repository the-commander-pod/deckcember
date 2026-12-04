# Deckcember redesign: "Control Room"

The spec for restyling `index.html`. **Built in December 2026; see "Changes since the spec" in `README.md` for where the app now differs from this document.** It replaces the Midnight Vault theme (brass, parchment, Fraunces) with a warm-neutral, audio-studio look, and reorganises Build, Export and the shell. Record's behaviour stays as it is.

- **Visual source of truth:** the design canvas, https://claude.ai/artifact/C58h4V2RQm7oKY8n6yx1VG (pages: Screens, Components, Export overlays, Record states, Build states, Settings & Admin, Tablet & phone, Logo).
- **In this folder:** `tokens.css` (drop-in `:root`), `logo/` (SVG and PNG), `mockups/` (the HTML source of every board, see `mockups/README.md`).
- **Out of scope:** the exported Short frames (`drawFrame`, 1080×1920 PNGs, Helvetica title). Keep them exactly as they are.
- **Keep:** all behaviour, data, keyboard shortcuts and accessibility rules in DEVELOPMENT.md, unless a section below changes them. This is mostly a visual and layout change.

## 1. Principles

1. **One red, with one meaning.** `--red` marks today, armed/recording, the next or missing step, and destructive actions. Nothing else is red. The main action on a screen is light (`--text` fill, ink text), never red. Arm, Record and Pause are the only red-filled buttons.
2. **Warm neutrals, no brass, no parchment.** Text is a neutral off-white (`#ecebe8`); there is no accent colour beyond red and the status colours.
3. **One shell everywhere.** Sidebar, inset panel and the same header on Build, Record and Export. The Build / Record / Export switch sits in the same spot on every screen.
4. **Show progress, not labels.** The stage switch carries the status (✓ when a stage is done, a red ring on the next one). The old status pill and tab underline are gone.
5. **Hide what doesn't apply** (unchanged from today). Controls appear on hover or focus where they'd otherwise clutter (category controls), and disappear in read-only states.
6. **Recessed fields, raised surfaces.** Inputs sit in darker wells; cards, popovers and modals are lighter layers.

## 2. Tokens

Use `tokens.css`. The summary:

| Role | Value | Use |
|---|---|---|
| Ink | `#0d0c0b` | App background behind sidebar and panel |
| Panel | `#161513` | Inset main panel |
| Card | `#1b1917` | Beat cards, rail sections, modals, sheets |
| Raised | `#1f1d1b` | Secondary buttons, popovers |
| Selected | `#2a2724` | Selected segment / day / stage |
| Well | `#0f0e0d` | Text fields and areas |
| Text / dim / faint | `#ecebe8` / `#a19d97` / `#8a857e` | Primary / secondary / numbers and hints |
| Red / red fill / red text | `#ff5a4e` / `#e0453b` / `#ff8a80` | See principle 1 |
| Green / amber | `#5fb381` / `#e0a35a` | Done & saved / warning |
| Status | idea `#3a3632`, drafting `#e0a35a`, ready `#7fb0cf`, recorded `#5fb381`, published `#a48fd6` | Day list dots |

- **Fonts:** Geist (UI), Geist Mono (labels, numbers, times, keycaps), Atkinson Hyperlegible (teleprompter only). Drop Fraunces, Inter and JetBrains Mono from the Google Fonts link.
- **Type sizes:** 26/600 page title · 17/600 section and modal titles · 15/600 beat and card titles · 14 body and fields · 13 small · 12 mono labels · 11 keycaps. Mono eyebrows are uppercase with `letter-spacing: .02em`.
- **Radius:** 5 keycap · 6 small controls · 8 fields and buttons · 10 bars (search, stage switch, waveform) · 12 cards and popovers · 14 panel · 16 modals.
- **Control heights:** 28 · 32 · 36 (default buttons) · 40 (transport) · 42 (search bar).
- **Spacing:** 4 · 8 · 12 · 16 · 20 · 24 · 28. Panel padding is 28 horizontally.
- **Motion:** as today (120 ms presses, 160–180 ms overlays, off under reduced motion).

## 3. Logo

The mark is a card outline with the record dot in the centre. Files in `logo/`.

- Geometry (viewBox `0 0 64 88`): card `rect x=4 y=4 w=56 h=80`, radius 7, dot `circle 32,44 r=12`.
- Outline weight: 4.5 at large sizes, 7–8 at 32px and below, so it never draws thinner than about 1.5px.
- Colours: outline `#ecebe8` on dark, `#161513` on light; dot `#ff5a4e`. For one-colour use, the dot takes the outline colour (`mark-mono-*.svg`).
- **In the sidebar:** 13×18px next to "Deckcember" in Geist 18/600, `letter-spacing: -0.02em`, gap 10px. Use `mark-small.svg` inline.
- Favicon: `favicon.svg` (with `favicon-32.png` / `favicon-16.png` as fallbacks); touch icon `apple-touch-icon.png`.
- The lockup SVG uses live Geist text; outline it before using it outside the app.

## 4. Shell

### Sidebar (264px max, 220 min; padding 14 12 12; gap 14)
1. **Logo row:** the mark and wordmark, 10px inset (the same left inset as the day rows).
2. **Controls row:** two equal halves, 6px gap, both 32px tall, `--well-deep` background, 1px `--line` border, radius 8.
   - **Year selector:** ‹ 2026 ›, with the arrows at the far ends and the year in Geist Mono 13. A disabled arrow uses `#4a4642`.
   - **All / Mine:** a segmented control with each half taking 50%; the selected half is `--selected`. Mine shows only the current user's days. This replaces the host filter chips.
3. **Day list:** rows 34px, radius 7, padding 0 10, grid `16px 22px 1fr 6px`, gap 10.
   - **Number:** Geist Mono 12, left-aligned. Your own days use `--text`, other hosts' days use `--faint`, and today is `--red`.
   - **Avatar:** 22px circle of the commander art; an empty day shows a 1px dashed `--line-dashed` circle.
   - **Text:** the prompt in 13/500, then the commander in `--faint` 400 after two spaces, ellipsised.
   - **Status dot:** 6px, coloured by status, with the status name as its tooltip.
   - **Selected day:** `--hover` background with `inset 0 0 0 1px --line-strong`, prompt in weight 600.
   - The host initial badges are gone.
4. **Footer:** top rule `--line-soft`. The Saved indicator (6px green dot plus "Saved") sits on the left; the quiet Admin and ⚙ Settings buttons sit on the right.

### Main panel
Inset by 8px (no left margin next to the sidebar), `--panel` background, 1px `--line-panel` border, radius 14, `overflow: clip` so the sticky search bar works. It's fluid, with no centred fixed-width column.

### Header (on all three stages)
Padding 20 28 18, bottom rule `--line-panel`.
- **Left:** a 44px rounded (10) thumbnail of the background card's art, then:
  - an eyebrow in Geist Mono 12 `--dim`: `DAY 04 · SPENCER · EDITED 3:41 PM`, with the host in `--text`. No year.
  - the prompt as h1, 26/600, `-0.02em`.
- **Right:** the **stage switch**, pushed right with `margin-left: auto`, 28px from the edge on every stage.
  - Track `--bar`, 1px `--line`, radius 10, padding 3. Items are 7px 14px 7px 11px, radius 7, 13/500.
  - The current stage is `--selected` with `--text`; the others are `--text-soft`.
  - Done stages show a green ✓ (14px). The next stage that needs work shows an 8px red ring.
  - No durations or counts. Export appears only for owners, as today.

The brew header's blurred art backdrop and the old status/count/edited row are gone.

## 5. Components (Components page)

**Buttons**
- **Primary:** 36px, `--text` fill, `--ink` text, 600. One per view.
- **Secondary:** `--raised` fill, 1px `--line-control` border, 500.
- **Quiet:** no border or fill, `--dim` text.
- **Destructive:** outlined, `rgba(255,90,78,.45)` border, `--red-text` text, never filled.
- **Icon buttons:** 32px square, radius 7, `--dim`, `--hover` on hover, with an `aria-label`.

**Fields**
- Height 36, `--well` background, 1px `--line-field` border, radius 8, padding 0 12; the border turns `--focus` on focus.
- Text areas grow with their content: `resize: none`, same padding, line-height 1.6.

**Inline-editable names** (category names): they look like a 15/600 heading with no box. A 1px `--line-control` border appears on hover, and `--focus` border plus `--well` background while editing. Use `field-sizing: content` with a minimum width of 80px.

**Segmented controls:** a 32px track in `--well-deep` with 2px padding; segments split the width evenly and the selected one is `--selected`. Use them instead of a `<select>` for 2–4 options: All/Mine, Polish style, loudness, backdrop, save location, host.

**Switches:** 30×18 track (green when on, `--line-control` when off) with a 14px knob.

**Keycap:** 22px tall, padding 0 6, Geist Mono 11 `--dim`, 1px `--line-control`, radius 5, 3px gap between keys (⌘ K). Shortcut lists use a 2px bottom border.

**Popover:** `--raised`, 1px `--line-strong`, radius 12, padding 6, `--shadow-pop`. Rows are 34–36px, radius 7, `--selected` on hover; separators are 1px `--line-strong` across the full width. It opens from its button (which shows `--selected` while open) and closes on Esc or an outside click.

**Modal:** `--card`, 1px `--line-strong`, radius 16, `--shadow-modal`, over a `--scrim`.
- Header: padding 16 16 14 24, title 17/600, optional context in 13 `--dim`, an optional header action, then a close button.
- Footer: right-aligned Cancel (secondary) and the action (primary).
- Focus stays inside the modal. Esc closes it.

**Side sheet:** 520px wide, anchored to the right edge inside the panel, `--card`, a left border, and the right corners rounded to match the panel. There's **no scrim**, so the screen behind stays live and updates. Header, scrolling body, and a footer with "Reset to default" (quiet) and Done (primary).

**Confirm dialogs (`askConfirm`)**
- 17/600 title, 14 `--dim` body, Cancel plus the action. A destructive action is outlined red with a faint red fill.
- The typed version adds a mono input; the action stays disabled until the text matches.

**Toasts:** top centre.
- `--hover` background, 1px `--line-strong`, radius 10, a 6px level dot (dim / green / amber / red), 13px text.
- An optional action button: 26px, `--line-strong` fill, 600.
- Timings as today.

**Inline messages (`say`):** 13px with a 16px icon: `·` for info, a green ✓ for success, an amber `!` disc for warnings, a red `✕` disc with red-text for errors.

## 6. Build

The layout is two columns: the script on the left (flex), and the right rail (280–340px) on the right. The rail stacks under the script on narrow widths.

### Card search: one search for all cards
- **Bar:** 42px, `--bar`, 1px `--line`, radius 10; the border is `--focus` while active. It's **sticky**: `position: sticky; top: 8px; z-index: 3`, with `box-shadow: 0 0 0 10px --panel` so beats slide under it cleanly.
- **Contents, left to right:**
  - the search icon
  - an input with the placeholder "Search Scryfall"
  - "add to" in 12 `--dim`
  - the **destination chip**: the category name, 28px, `--raised`, radius 6
  - the ⌘K keycap
- **⌘K** focuses the bar from anywhere on Build.
- **Destination:** defaults to the category last worked in (last clicked into, typed in or added to). Clicking the chip, or pressing Tab, opens the **"Add cards to" menu**: each category with its card count, the current one ticked, a divider, then "New category…".
- **Results dropdown** opens below the bar, full width:
  - Each row: a 32×44 thumbnail, the name (14/500), the type line and cost (12 `--dim`), and a right-aligned tag (e.g. `IN FLICKER` if the card is already in the brew; repeat-usage tags as today).
  - A footer hint row: `↑↓ choose · ↵ add to <category> · ⇧↵ add and close · Tab change category · Esc close`.
- **After ↵:** the card is added at the end of that category. The search clears but stays open.
- **Adding to an off-screen category:** don't scroll. Show a toast "Added X to Y · Show", and briefly highlight the category when it's next scrolled into view.
- **Kept as today:** typo tolerance, dragging cards and links from scryfall.com onto any row, and dragging between categories.

### Beats
Title, Commander, then one per category. Each beat is a card: `--card`, 1px `--line`, radius 12, padding 14 16 16.

- **Header row** (28px minimum, so nothing jumps when hover controls appear):
  - the index in Geist Mono 12 `--faint` (01, 02…)
  - the name: Title and Commander are fixed headings (15/600); category names are inline-editable (§5)
  - for categories only, **hover controls** at the right: move up, move down, a divider, then delete (trash icon). They show on hover or `:focus-within`. Move up is disabled on the first category, move down on the last.
  - No card counts and no time estimates.
- **Body:** a row of cards (fixed 344px column, wraps) and the script text area beside it (flex `1 1 280px`). The Title beat has no cards.
- **Card tiles:** 104×145, radius 6, `0 6px 16px -8px rgba(0,0,0,.9)`, lifting 2px on hover.
  - **Repeat badge** under the card: Geist Mono 11 `--dim`, e.g. `Used 2024 D20`. The amber "was a commander" variant is unchanged.
  - **On hover:** a 2px `--text` outline, a bottom gradient, and two small dark buttons: **Art** and **✕**, plus **Flip** for double-faced cards. Drag to reorder as today.
- **Dotted add slot:** a 104×145 dashed `--line-dashed` box, radius 6, with + and a label. Clicking it focuses the search with that row as the destination.
  - Categories show one slot at the end only while the brew has fewer than 10 key cards. An empty category shows just the slot.
  - Commander shows one slot ("Add partner", then "Add") until it holds its maximum. Design intent is 3; the current code caps commanders at 2, so raise `addCard`'s limit if 3 is wanted.
  - Never more than one empty slot per row.
- **Add category:** a full-width 44px dashed button below the beats.

### Right rail
1. **"Ready to publish" checklist** (card).
   - Header: the title plus `4 / 5` in mono.
   - A 5-segment bar (4px tall, 3px gaps; green done, `--line-control` not done).
   - Rows: Commander (name), Key cards (`10/10`), Script (`6/6`), Voice-over (duration), Description (`missing`). Each row has a 16px circle, filled green with a ✓ when done or a 1.5px `#4a4540` ring when not.
2. **Description** (card): label, a 12 `--dim` hint "For the Discord post. A sentence or two about the brew.", and a text area.
3. **Notes** (card): label and a text area. It's always open, no `<details>`.

### Read-only (past years)
- Below the header, a strip (`--card`, bottom rule): a lock icon, "**Deckcember 2025 archive.** Past years are read-only so nothing changes by accident.", and **Edit anyway** (secondary) on the right, for owners only.
- Scripts render as plain text (`--text-body`, pre-line), not text areas.
- The search bar, category controls, add slots and Add category are hidden. Category names render as plain headings.

### Dialogs
- **Art picker** (modal, 900px):
  - Header: "Choose art", "<card> · N printings".
  - A horizontally scrolling row of 150×209 printings, each with the set name and set code · number. The current printing has a 2px `--text` outline.
  - Footer: a hint, Cancel, "Use this art".
- **Find card** (520px): "“<name>” didn't match a card. Search for the one you meant." A search input with matches below it (one row selected). The footer shows the context (`2024 · Day 17 · Key cards`), Cancel and Replace.
- **Changed somewhere else** (alertdialog, 720px):
  - Explains who saved and when.
  - For each differing field, a mono label (`05 · FLICKER · SCRIPT`) above two read-only boxes, theirs and yours, with the differing words highlighted (blue tint theirs, amber tint yours).
  - A line counting the other fields that differ.
  - Buttons: "Copy mine first" (quiet, left), "Use <name>'s" (secondary), "Keep mine" (primary).

## 7. Record

The behaviour is unchanged: modes, take handling, Polish, cues, shortcuts. Visual changes:

- **Shell:** the sidebar hides as today, but the panel and **the same header** remain. A 34px "Show days" icon button sits at the header's left; the stage switch is at the right.
- **Text-size toolbar:** floats at the top-right of the teleprompter: `~41 s read` (mono), then A− and A+. It's no longer in the header.
- **Teleprompter:** Atkinson Hyperlegible 34px, line-height 1.35, max 30ch.
  - Beat labels are Geist Mono 12 caps; the current beat's label is `--red`, others are `--dim`.
  - Card names are underlined in `--red` (2px, offset 6).
  - The reading line is 4×46px, `--text`; it turns `--red` while counting in or recording.
- **Cards column:** 340px wide with the current card at 220px, captioned "On screen · Commander" in mono.
- **Waveform** (keep the current renderer's look): a mirrored, sample-dense line drawing around a centre line in `--line-dashed`.
  - Played audio is `--dim`, unplayed `#5a554e`.
  - Dotted beat boundaries with a 2×7px red tick at the bottom, and the current beat tinted `rgba(236,235,232,.04)`.
  - Beat names along the top in mono 11, the current one in `--text`.
  - The playhead is 2px `--text` (red while recording). Trim brackets are neutral `#c9c5bf` (no brass).
- **Transport row:** three columns.
  - **Left: the status slot.** It's empty while reading and holds only temporary messages (`role=status`) and, when armed or recording, the level meter. The "READ" label and the take summary are removed.
  - **Centre** (by state):
    - **Read:** a round Play button (40px), then **Arm** (outlined red, ring icon, ↵ keycap).
    - **Armed:** Disarm (quiet, Esc), then a solid red button that says exactly what Enter will do ("Record" / "Continue from 0:17" / "Punch in at beat 2 · 0:08").
    - **Count-in:** Pause shown at 50% opacity.
    - **Recording:** only a solid red **Pause ↵**.
  - **Right:** the time (Geist Mono 15; red while recording, without the total), then the Microphone icon, **Sound**, **⋯** (recording options, a plain icon button with a "Recording options" tooltip) and **?**. These tools hide while counting in or recording.
- **Stage edge:**
  - Armed: `inset 0 2px 0 --red`.
  - Recording: `inset 0 0 0 2px --red, inset 0 0 70px rgba(255,90,78,.12)`.
  - While counting in or recording, the header, Show days and text-size controls drop to 35% opacity and are inert.
- **Count-in chip:** a 48px red-filled circle on the reading line with a 7px soft red ring, showing 3, 2, 1.
- **Level meter:** 120×8, track `#22382b / #3d3220 / #42221f` (70/90% stops), fill green, then amber, then red, a peak tick, the dB value in mono, and in Armed the hint "Mic open. Check your level, then press Enter."
- **Popovers** (anchored above the transport tools):
  - **Microphone:** a radio list of inputs, a live meter and the −12 to −6 dB guidance.
  - **Sound:** the Polish switch and description, Style and Loudness as segmented controls, then the Reduce breaths and Remove key clicks switches with one-line explanations.
  - **Shortcuts:** keycaps for Space/↓, ↑, ↵, Esc, P, `,` `.`, I O, Home and ⌘Z.
  - **⋯:** Clear trim, Upload a recording instead…, a divider, then Remove recording… (red text).

## 8. Export

The layout is the steps on the left (flex) and a rail of 280–340px on the right.

**Steps:** a 32px gutter column with a 26px step marker and a 2px connector line to the next step.
- **Done:** a green filled circle with a dark ✓.
- **Next:** a 2px red ring with the number, a `NEXT` mono tag in red, and a faint red card border (`#3a2b28`).
- **Later:** a grey ring.

1. **Final Short.**
   - A 150×266 preview (blurred art, title, play badge) opens Review timing.
   - "Final Short" with `56.5 s / 60` in mono.
   - A length bar: intro / voice (`--text`) / outro, plus dashed spare time up to 60 s.
   - A breakdown line: `Intro 3.9 s · Voice 42.6 s · Outro 10.1 s · 6.3 s of pauses cut`.
   - The timing-check message box (✓ "All 13 frames land on their words" plus Details, or the warning variant).
   - Actions: **Download Short (.mp4)** (primary), **Review timing…** (secondary), and the **Tighten pauses** switch on the right.
2. **Upload to YouTube.**
   - One line of guidance: "Use the Commander frame as the thumbnail, then paste the Short's link here."
   - The YouTube link field and a **Thumbnail (.jpg)** button (the Commander frame as a JPG under 2 MB).
3. **Post to Discord.**
   - "Template in Admin" on the right.
   - The rendered post in a well, bold labels as `<b>`. Missing values become links in `--red-text` with a dashed underline that jump to fix them (the YouTube field; Build for the description).
   - **Copy post**, then "N things still to add: …".

**Rail:** a single card, **Advanced**, with chevron rows Background, Frames (13) and Voice-over, each with a one-line summary. These replace the three collapsed `details.xsec` sections. There's no progress card on Export.

**Overlays**
- **Background → side sheet** (§5).
  - A 190×338 9:16 preview you drag to position ("Drag to position" badge).
  - An **Art** grid (4 columns, square art crops from every card in the brew, the current one outlined).
  - Zoom, Blur and Opacity sliders (`accent-color: --text`, value in mono on the right), and Backdrop Black/White as a segmented control.
  - Footer: Reset to default and Done. Changes apply live.
- **Frames → modal** (1040px).
  - Header: "Frames", `13`, "1080×1920, in script order. Click one to see it full size.", **Download .zip**, close.
  - A 7-column grid of 126×224 thumbnails labelled `NN name`. Category frames stack exactly as `drawFrame` does.
  - Clicking a thumbnail opens the frame viewer.
- **Frame viewer** (820px modal).
  - Left: the frame at 405×720.
  - Right:
    - "← All frames" and close
    - `FRAME 03 OF 13 · COMMANDER`, the card name, and on-screen time
    - ← → buttons (the arrow keys work too)
    - **Download JPG** (primary, with the note about YouTube's 2 MB limit) and **Download PNG · lossless**
- **Voice-over → popover** next to the rail row.
  - Duration, recorded-by and when.
  - Chips: Polish style, LUFS, Trimmed.
  - Rows: Open in Record, Download WAVs (polished + raw), Replace with a file…
  - The history note.
- **Review timing → large modal** (inset 40px from the window edges).
  - **Header:** a ✓ summary (`13 frames on their words · 1 moved by you · 6.3 s of pauses cut`), then ⋯ (Re-detect cues, Reset moved frames) and Done.
  - **Left column (300px):** the 9:16 preview, play and time, and the current frame's name.
  - **Right column:**
    - The waveform (150px), in the Record style, over the tightened timeline.
    - Numbered 20px markers in up to 3 rows with stems: the current marker is filled `--text`, a moved one has a dashed outline.
    - Shortened pauses hatched (`repeating-linear-gradient(135deg, rgba(161,157,151,.16) 0 3px, transparent 3px 7px)`).
    - The playhead.
    - Below it, a table: `# · Frame · Heard as · Cut at` (an editable mono time field) · ↺ for moved frames. Flagged rows use the red treatment as today.
  - **Footer:** the Tighten pauses switch, a legend for the hatching, and the interaction hint.

## 9. Admin, Settings, Welcome

- **Admin page:**
  - Same panel; the header has "← Brews" (secondary), an `OWNERS ONLY` eyebrow, "Admin · Deckcember 2026" and Saved on the right.
  - A sticky section nav on the left (Schedule, Short clips, Discord post, Data, New year) replaces the top `admnav`.
  - Content maximum width is 920px, in cards:
    - **Schedule:** a table (Day mono · Prompt as an inline-editable input · Host), with "Fill from a list…" in the card header. Host is a Keltson / Spencer segmented control. This assumes two hosts; keep the datalist input if hosts can vary.
    - **Short intro & outro:** one row per clip: thumbnail, kind, file details, Polish as voice switch, Preview, Replace…, delete icon. The hint line below.
    - **Discord post:** a mono text area, "Reset to standard" (quiet), and Insert token keycaps.
    - **Data:** Import files… and Download backup.
    - **Start Deckcember 2027:** a card with a red-tinted border and an outlined-red "Start 2027…" that opens the typed confirm.
- **Fill from a list** (modal): Paste prompts with Fill prompts on the left; Alternate hosts (odd and even) with Fill hosts on the right.
- **Settings** (modal, 560px):
  - Your name.
  - Save brews to: GitHub repo · shared / This browser only (segmented).
  - Brews repo and Branch (mono).
  - Access token (password, mono) with the "stays in this browser" note.
  - A connection status message (`Connected · write access · you're an owner…`).
  - Cancel and Save & connect.
- **Welcome:** a centred card: the 56px mark, "Welcome to Deckcember", one line of copy, Set up (primary), "Try it in this browser" (secondary), and a small requirements note.

## 10. Small screens

- **Below 1024px:** the sidebar becomes a drawer (as today).
  - The header gets a 36px ☰ button.
  - The drawer is 300px over a 55% scrim, with the same logo row, year/Mine row and day list (rows 40px).
- **Tablet (about 834px):** the header holds ☰, the title block and the full stage switch on one line. The search bar is full width. Each beat stacks its cards above the script (cards 96×134). The rail stacks below.
- **Phone (below 600px):**
  - The header has ☰, the title (19px) and a Saved dot.
  - A sub-bar holds the stage switch as a full-width 3-column segmented control, with the search below it ("→ Flicker" short form).
  - Cards are 72×100 in a horizontally scrolling row; the script box is 15px.
- **Phone Record (recording is supported):**
  - Teleprompter at 24px.
  - A 52px waveform, then time and ↑ ↓ beat buttons (40px).
  - **Play** and **Arm** side by side, 48px, rounded.
  - **While recording:**
    - the whole screen gets the red edge and glow
    - the reading line and playhead turn red
    - a **REC** tag replaces A−/A+ in the header
    - a row with the time and a level meter
    - **Next beat ↓** (secondary) beside a solid red **Pause** (both 52px)
    - tapping the script also marks the next beat (as today)

## 11. Accessibility (unchanged requirements, applied to the new pieces)

- Muted text is at least 4.5:1 against its surface (the `--faint` numbers on the sidebar pass).
- Use real `<button>`, `<a>`, `<input>` and `<label>` elements. Segmented controls are buttons with `aria-pressed` (or a `radiogroup`). Icon buttons carry `aria-label`.
- The status slot and toasts are `role=status`. Modals trap focus. The conflict dialog is an `alertdialog`.
- Keep `:focus-visible` outlines (2px `--text`, offset 2).
- Day status keeps a text label (tooltip and `aria-label`), so colour isn't the only signal.

## 12. Summary of changes from today

- Midnight Vault → Control Room tokens. Brass, parchment and Fraunces are removed.
- The top header bar is removed. The logo, year selector and All/Mine moved into the sidebar; Saved, Admin and Settings moved to the sidebar footer.
- Host filter chips → All/Mine. Host initial badges are removed; your own days have brighter numbers.
- The centred 1160px column → a fluid inset panel with a right rail.
- Status pill and tabs → the stage switch with ✓ and next-step ring, fixed at the header's right.
- Build:
  - one sticky ⌘K search with a destination, instead of a search slot in every row
  - no per-beat counts or times
  - inline-editable category names
  - hover controls (with a trash icon)
  - the Description and Notes move to the rail
  - the checklist is new
- Record:
  - same shell and header
  - the text-size toolbar moves into the stage
  - no READ label or take summary
  - Arm in Read, and the specific Enter label in Armed
  - "⋯ Take" → a "⋯" icon
  - neutral trim brackets
  - the red reading line while live
- Export:
  - reordered into Final Short → Upload to YouTube → Post to Discord steps
  - Background, Frames and Voice-over move to an Advanced rail and open as a side sheet, a modal and a popover
- Admin: a left section nav, host segmented controls, and cards.
- New logo: the card and record dot.

## 13. Placeholders in the mockups

These are not data to copy:
- Beat durations, cue times and "on screen" times.
- Art-picker printings (`[Set name]`, `[SET] · #000`).
- Search results without images.
- The 2025 archive board, which reuses Clockwork's content.
- The Conflict dialog's alternative script text.
- Microphone device names.
