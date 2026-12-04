# Deckcember redesign ("Control Room")

Everything needed to restyle `index.html`. The current app's behaviour stays; this changes the look, the layout of Build and Export, the shell and the logo.

## Read in this order

1. **`DESIGN-SPEC.md`**: the spec. Principles, tokens, every component with sizes, each screen and state, small screens, and a list of what changes from today. Where the spec and a mockup disagree, the spec wins.
2. **`tokens.css`**: replaces the Midnight Vault `:root` block at the top of `index.html`. Use these variables; don't hard-code colours.
3. **`logo/`**: the mark (card outline with the record dot), favicon, app icons and lockup. Use `mark-small.svg` inline in the sidebar.
4. **`mockups/`**: the HTML source of every board, for exact styles and structure (see `mockups/README.md`). They don't run outside the canvas; see the canvas for the rendered boards: https://claude.ai/artifact/C58h4V2RQm7oKY8n6yx1VG

Keep the rules in `../DEVELOPMENT.md` (data model, the `loadAll`/`touch` rule, "audio is never destroyed", accessibility) and leave the exported Short frames (`drawFrame`) exactly as they are.

## Suggested stages

Do one stage at a time and check it in the browser before moving on (`python3 -m http.server`, see DEVELOPMENT.md › Testing locally).

1. **Tokens, fonts and shell.** Swap in `tokens.css` and the fonts. Build the new sidebar (logo, year selector + All/Mine, day rows, footer), the inset panel, and the shared header with the stage switch. Remove the top bar, the host chips, the brew-header art and the status pill. (Spec §2–4.)
2. **Shared components.** Buttons, fields, segmented controls, switches, keycaps, popover, modal, side sheet, toasts, `say()` messages and `askConfirm`. (Spec §5.)
3. **Build.** Sticky ⌘K search with the destination menu and results, the beat cards and their hover controls, inline-editable category names, dotted add slots, the right rail, the read-only state, and the Art / Find card / conflict dialogs. (Spec §6.)
4. **Record.** Visual changes only: header, text-size toolbar, teleprompter colours, waveform, transport states, stage edge and the popovers. (Spec §7.)
5. **Export.** The three steps, the Advanced rail, and the Background sheet, Frames modal, frame viewer, Voice-over popover and Review timing. (Spec §8.)
6. **Admin, Settings, Welcome.** (Spec §9.)
7. **Small screens and the favicon.** Tablet, phone and phone recording, plus the favicon and touch icon in `<head>`. (Spec §10 and §3.)

## Decisions to confirm while building

- **Commanders:** design allows 3 commanders; the code caps it at 2 (`addCard`). Raise the limit only if that's wanted.
- **Host toggle:** the Admin host toggle (Keltson / Spencer) assumes two hosts.
- **Placeholder numbers:** numbers in the mockups (beat lengths, cue times) are placeholders. See spec §13.
