# Deckcember redesign ("Control Room")

Everything needed to restyle `index.html`. The current app's behaviour stays; this changes the look, the layout of Build and Export, the shell and the logo.

**Status:** built and live (December 2026). The app follows this spec except where **Changes since the spec** below says otherwise; that list wins over the spec and the mockups.

## Read in this order

1. **`DESIGN-SPEC.md`**: the spec. Principles, tokens, every component with sizes, each screen and state, small screens, and a list of what changes from today. Where the spec and a mockup disagree, the spec wins.
2. **`tokens.css`**: replaces the Midnight Vault `:root` block at the top of `index.html`. Use these variables; don't hard-code colours.
3. **`logo/`**: the mark (card outline with the record dot), favicon, app icons and lockup. Use `mark-small.svg` inline in the sidebar.
4. **`mockups/`**: the HTML source of every board, for exact styles and structure (see `mockups/README.md`). They don't run outside the canvas; see the canvas for the rendered boards: https://claude.ai/artifact/C58h4V2RQm7oKY8n6yx1VG

Keep the rules in `../DEVELOPMENT.md` (data model, the `loadAll`/`touch` rule, "audio is never destroyed", accessibility) and leave the exported Short frames (`drawFrame`) exactly as they are.

## Suggested stages (done)

These were the build order. Do one stage at a time and check it in the browser before moving on (`python3 -m http.server`, see DEVELOPMENT.md › Testing locally).

1. **Tokens, fonts and shell.** Swap in `tokens.css` and the fonts. Build the new sidebar (logo, year selector + All/Mine, day rows, footer), the inset panel, and the shared header with the stage switch. Remove the top bar, the host chips, the brew-header art and the status pill. (Spec §2–4.)
2. **Shared components.** Buttons, fields, segmented controls, switches, keycaps, popover, modal, side sheet, toasts, `say()` messages and `askConfirm`. (Spec §5.)
3. **Build.** Sticky ⌘K search with the destination menu and results, the beat cards and their hover controls, inline-editable category names, dotted add slots, the right rail, the read-only state, and the Art / Find card / conflict dialogs. (Spec §6.)
4. **Record.** Visual changes only: header, text-size toolbar, teleprompter colours, waveform, transport states, stage edge and the popovers. (Spec §7.)
5. **Export.** The three steps, the Advanced rail, and the Background sheet, Frames modal, frame viewer, Voice-over popover and Review timing. (Spec §8.)
6. **Admin, Settings, Welcome.** (Spec §9.)
7. **Small screens and the favicon.** Tablet, phone and phone recording, plus the favicon and touch icon in `<head>`. (Spec §10 and §3.)

## Decisions made while building

- **Commanders:** up to 3 (`MAX_CMD`). The slot always says "Add commander".
- **Hosts:** always two for now, so Admin uses the Keltson / Spencer switch. If the schedule ever has other hosts, it falls back to a typed name.
- **Card search:** names from Scryfall's autocomplete (same matching as before), then the top 8 cards' details in one `/cards/collection` request. Tab opens the "Add cards to" menu only while results are open.
- **Microphone level:** shown only once armed. Read never opens the mic.
- **Record's ⋯ menu** also holds Retry save, Undo last recording and Back to the start.
- **Conflict dialog:** the full field-by-field comparison was built.
- **Placeholder numbers:** numbers in the mockups (beat lengths, cue times) are placeholders. See spec §13.

## Changes since the spec

Made after using the built app. Where these differ from `DESIGN-SPEC.md` or a mockup, these win.

- **Day status** (§4 sidebar): four states instead of five: Not started (an empty ring), Started (a dim dot), Ready to publish (a full dot: Build's checklist complete), Published (green). A small legend sits under the day list. The brew's header doesn't show the status; the stage switch carries each stage's progress.
- **Header** (§4): the same size on Build, Record and Export (Record no longer uses a compact one). Switching stages fades the new content in; the sidebar slides out for Record.
- **No 60 s limit** (§8): the Final Short card shows the length without "/ 60" and without spare time in the length bar; Record has no 60-second line or long-read warning.
- **Player** (§7, §8 Review timing): Record and Review timing share one player, a round Play/Stop button followed by the time. On Record it sits at the left of the row under the waveform, leaving the centre for Arm and Record. In Review timing it sits under the waveform. P plays and stops in both.
- **Record tools** (§7): Sound is a waveform icon, not text. Each popover opens just above its own button; a second click on the button closes it.
- **Polish default:** Natural (was Broadcast).
- **Admin header** (§9): full-size title; the ‹ year › selector sits on the right next to Saved (the sidebar, and its year selector, is hidden on Admin).
- **Background side sheet** (§5, §8): also closes on a click outside it (its own rail row toggles it).
- **Export steps** (§8): step 1 counts as done once the Short was downloaded in this visit or there's a YouTube link; step 3 once the post was copied in this visit. Neither is saved with the brew.
