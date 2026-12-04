# Deckcember: developer notes

A handoff for anyone (human or AI) picking up the code. The user guide is in `README.md`.

**Design:** the app uses the "Control Room" design in [`design/`](design/README.md): `design/DESIGN-SPEC.md` is the spec, `design/tokens.css` the tokens (copied into the `:root` block of `index.html`), `design/logo/` the mark and favicons, and `design/mockups/` the source of every board. Change the look there first, then here.

## Shape of the project
- **`the-commander-pod/deckcember`** (public): this repo. The whole app is **`index.html`**: one file of vanilla HTML, CSS and JS, with no build step and no dependencies apart from Google Fonts, plus transformers.js (speech recognition for the Final Short), which is loaded from jsDelivr only when it's first needed. It's served by GitHub Pages from `main`, about a minute after each push.
- **`the-commander-pod/deckcember-data`** (private): everything users create.
  - `schedule/<year>.json`: the prompt and host for each of the 31 days.
  - `brews/<year>/Dnn.json`: one brew per day.
  - `audio/<year>/Dnn/voiceover.wav`: the in-app recording. Uploads are stored as `voiceover-upload.<ext>`.
  - `shorts/<year>/intro.<ext>`, `shorts/<year>/outro.<ext>`: the Final Short's standard clips (uploaded in Admin). Their metadata lives in `schedule/<year>.json` under `short: {intro, outro}` ({path, name, type, size, duration, w, h, by, at, polish?}). `post` holds the Discord post template when an owner has changed it (see `POST_DEFAULT`).
  - `research/polish/`: the audio-processing research (report, chain, tools).
- **Users** connect with a fine-grained GitHub token scoped to `deckcember-data` (Contents: read/write). Repo **admins** (org owners) get Admin, Export, and editing of past years. Everyone else gets Build and Record for the current year, and a read-only archive.

## Code map (sections of `index.html`, in order)
1. **CSS tokens:** the "Control Room" theme from `design/tokens.css`: warm-neutral surfaces (ink → panel → card → raised → selected), recessed wells for fields, one red (today, armed/recording, what's missing or next, destructive), green for done, amber for warnings. Fonts are Geist, Geist Mono, and Atkinson Hyperlegible for the teleprompter. Beyond `design/tokens.css`, `:root` adds `--shadow-card` and `--tile` (the card tile width, smaller on tablets and phones).
2. **Helpers:** `h()` builds DOM elements, plus `icon()`, `svgIcon()`, `img()`, `toast()`, `modal()` (focus stays inside; Esc closes the top one; focus returns afterwards) and `sideSheet()` (no scrim, anchored to the panel's right edge).
3. **Scryfall:** `sf()` is rate-limited to about 10 requests/s. `toCard()`. `cardFromText()` parses dragged image URLs, card page URLs and ids.
4. **Storage:**
   - `LocalStore`: browser-only mode, using localStorage for JSON and IndexedDB for audio.
   - `GitHubStore`: loads by tree listing plus a blob cache keyed by sha. JSON saves go through the Contents API (409/422 means a conflict). **Audio goes through the Git data API** (blob → tree → commit → ref, retried on non-fast-forward) so multi-MB files work.
5. **State:**
   - `st.brews` (path → brew), `st.sched` (year → schedule), `st.shas`.
   - `touch(path)` marks a doc dirty and autosaves after 1.8 s.
   - `loadAll(quiet)` re-checks GitHub on window focus.
   - **Rule:** `loadAll` must only replace a doc whose sha actually changed, and never with an older `updated`. As a safety net, `touch()` re-binds `st.viewDocs[path]`, the object the open view is editing. A past bug lost typing when objects were swapped under the view; don't reintroduce it.
6. **Views:**
   - the sidebar (`renderYear` ‹ year ›, `renderFilters` All/Mine by `isMine()` against Settings › Your name, `renderDays`, `renderSync` for Saved)
   - the shared header (`brewHeader`: art thumbnail, eyebrow, prompt, and the stage switch whose ✓ and red "next" ring come from `stageMarks()`), and `archiveStrip` for past years
   - Build (`buildView`, `cardSearch`, `zone`, `tile`, `addSlot`, `buildRail`, `checklist`). The card search adds to a destination (`destOf`/`setDest`: `'cmd'` or a group id, the row last worked in); names come from `/cards/autocomplete`, details for the top 8 from one `/cards/collection` request (`cardNames`, `cardDetails`, cached in `cardInfo`). Adding to an off-screen category toasts with Show and flashes it when seen (`afterAdd`, `flashWhenSeen`). `MAX_CMD` is 3.
   - Admin (`adminView`, `fillModal`)
   - Export (`exportView`, `bgPanel`, `framesModal`, `frameViewer`, `voPopover`)
   - Record (`recordView`, inside `.recshell` under the same header). Record and Review timing share `player()`: a round Play/Stop and the time, P plays in both; its icon only changes when playing starts or stops (rebuilding it every frame swallowed clicks).
   - Dialogs: `printingsModal` (Art), `findCardModal`, `conflictModal` (field-by-field comparison: `docFields`, `wordDiff`), `settingsModal`, `welcomeView`
7. **Frames:** `framePlan()` lists the frames in script order. Each frame has `beatIdx` (its beat in `beats(b)`) and a stable `key` (`bg`, `title`, `c:<oracle_id>`, `g:<group id>:<oracle_id>`) that saved Short cues refer to. `drawFrame(canvas, brew, frame, scale)` draws 1080×1920 frames: a blurred art background, the title, and card stacks. Each card shows 180 px of the one before it, the stack is centered, and each card appears where it'll end up. `zip()` is a store-only ZIP writer.
8. **Audio:**
   - `micOpen()`: an AudioWorklet captures raw PCM, with echo cancellation, noise suppression and auto-gain all off.
   - `encodeWav()` writes 16-bit mono WAV.
   - `cleanClicks()` silences logged key presses. A third element `1` in a click entry marks the stop press, silenced exactly to the end of the take.
   - `processTake()` is the single path for **everything you hear and export**: mono → trim → key-click cleanup → Polish. It's cached by key.
   - `voiceoverFiles()` builds the export: the polished WAV, the raw WAV (or the original upload), and `beats.txt`.
9. **Polish 2:**
   - `polishAudio(input, rate, {preset, targetLufs, ceilingDbTP})`. `PRESETS` holds natural / broadcast / clear.
   - Defaults: Natural at −16 LUFS, −1 dBTP. These are per-user settings in localStorage (`dk:polishstyle`, `dk:loudness2`, and `dk:breaths` = '0' to turn breath softening off).
   - Breaths (stage 2b, `softenBreaths`/`findBreaths`, constants in `BREATH`): 10 ms frames of level and brightness; speech = median of the loudest frames, room = 5th percentile, skipped if they're under 25 dB apart. Speech frames are loud ones, plus bright runs of 30 ms+ (s/f/sh) and any bright burst within 0.2 s of a loud frame (a final t/k/p release); a lone bright click later in a pause is breath turbulence and doesn't split it. In pauses ≥ 0.25 s, the last word's decay is skipped until it's within 6 dB of the breath threshold or the level rises 6 dB and stays (max 300 ms), and 60 ms before the next onset is kept clear; stretches 7+ dB over the room (pieces up to 60 ms apart joined), 14+ dB under speech, 0.12–1.2 s long and unpitched (`voicing()` < 0.6) are turned down 12 dB with 30 ms raised-cosine ramps. `report.breaths.at` lists them (seconds in the trimmed take); `voiceTrack()` passes them to `tighten()`, which treats them as pause. Tuned on Spencer's D02: 10 breaths, each now starting where the inhale starts (the first version missed its first 0.1–0.4 s), all unpitched at 0.23–0.41; words within 0.3 dB, −16.0 LUFS either way. D01 finds 7, D03 4.
   - Measurements and rationale are in `deckcember-data/research/polish/REPORT.md`.
10. **Record stage** (`recordView`):
    - Modes: `read → armed → count → rec → (read) / play`.
    - The transport is rebuilt **only when its signature changes** (`centerSig`). Rebuilding every frame swallowed mouse clicks.
    - `stage.busy()` stops the shell from re-rendering mid-take, and `stage.leave()` releases the mic and listeners.
    - A brew also has `description` (Build tab; for the Discord post) and `youtube` (Export tab; the Short's link).
    - A brew's `audio` object holds: `path`, `rate`, `duration`, `markers` [{beat, t}], `clicks` [[down, up, atEnd?]], `cleanClicks`, `polish`, `trim` {start, end|null}, `by`, `at`, and for the Final Short `words` {at, model, list: [[word, start, end]]} (heard words; valid only while `words.at === audio.at`) and `cues` {frameKey: t} (the owner's adjustments only), and `tighten` (false turns off pause tightening for the Short). All times are on the take's own clock, like `markers`, so trim can change freely.
11. **Short cues** (`findCues`, pure, no DOM):
    - Script tokens (`toks`: normalized, numbers spelled out) are aligned to the heard words with Needleman–Wunsch (`alignWords`; fuzzy `wsim` = edit distance plus a consonant-skeleton match for names like "Bolas"/"Bullis"; a word far outside its beat-marker window is penalized).
    - Each frame's cue is where its name (`nameVariants`: full, face, before-comma, first word) sits in its beat's script, at the aligned word's start minus `CUE_LEAD`. A name not in the script is searched for among the heard words (`searchHeard`, joined words so "stinger quilt" ≈ "stingerquill"). The title cue is the prompt after the word "prompt".
    - Without words (or for a beat that wasn't heard) the time is estimated from syllable position inside the beat's voiced span (`speechEnv`/`voicedSpan`). Anything still unplaced is spread between its neighbours (`how: 'guess'`).
    - `resolveCues()` applies the saved adjustments, keeps cues in order (≥ `CUE_GAP` apart) and inside the trim.
12. **Speech recognition** (`hearWords`): transformers.js (`ASR.lib`, pinned, loaded with `import()` only when needed) running `onnx-community/whisper-base.en_timestamped` (q8, WebAssembly, in a worker via `wasm.proxy`), word timestamps. Input is the whole take with key clicks silenced, resampled to 16 kHz. About 20 s for a 50 s take; the model (~77 MB) is cached by the browser.
13. **Final Short** (`renderShort`, `shortModal`, `mp4Mux`):
    - `shortParts()`: intro clip, voice (`voiceTrack()` = the same `processTake()` path as playback/export, then `tighten()`) + `SHORT.tail`, outro clip.
    - `tighten(vt, on)` (Short only, `audio.tighten !== false`): finds silences with `speechEnv` on the processed voice (voiced frames widened by `TIGHT.pad`), shortens gaps over `TIGHT.maxGap` to `TIGHT.keepGap` (split either side of the cut), trims to `TIGHT.lead` (0.4 s) before the first word, or pads digital silence up to it when the take starts sooner, and `TIGHT.tail` after the last, and joins with 10 ms crossfades. It returns `map`/`inv` between voice-over time and tightened time. Cues stay on the take's clock everywhere; `renderShort` maps them, and the review window plays the tightened audio and maps the playhead back with `inv`.
    - `levelClip(clip)`: the intro/outro sound gets gain to `loudnessTarget()` (measured on the downmix, like the mono voice), then `tpLimit` at the Polish ceiling, with up to two make-up passes. No other processing, unless the clip's metadata has `polish: true` (Admin › Polish as voice): then its mono downmix goes through `polishAudio` with the voice-over's style and target. Cached per clip, target and mode. `shortParts` copies `polish` from the current schedule metadata because `loadClip` is cached by file.
    - Video: each distinct still is drawn once (`frameStills()` → `drawFrame`); per output frame, `paintStill()` picks the still for that moment (`stillAt`, with the title fading in over `SHORT.fade`). Intro/outro frames come from a `<video>` element seeked frame by frame and drawn cover-fit. `VideoEncoder` H.264 (`pickConfigs()` tries High/Main/Baseline 4.0, then 5.0), keyframes at every cut and every 2 s.
    - Audio: an `OfflineAudioContext` mixes the clips' sound (`decodeAudioData` on the clip file, then `levelClip`) and the tightened voice at 48 kHz stereo; `AudioEncoder` AAC 192 kbps (Opus if AAC isn't available).
    - `mp4Mux()` is a small in-file muxer: ftyp + moov (first, for fast start) + mdat, one chunk per track, ctts/edit list only if the encoder reorders frames.
    - Timing check: `findCues` gives heard cues a `score` (each script word's `wsim` to what it was aligned with, averaged over the name, or `searchHeard`'s similarity). `resolveCues` sets `check` on a cue that's a guess/estimate, scores under `CHECK.score` (0.6; right-but-misheard names score ~0.75), was pushed > 0.3 s to keep the order, or is on screen under `CHECK.brief`; never on a moved cue. `checkSummary()` feeds the Export panel and the review status.
    - Owners only (Export tab): **Download Short (.mp4)** in the side panel renders straight away (hearing the words first if needed); **Review timing…** opens `shortModal()`.

14. **Export layout and extras:** `exportView` builds three steps (Final Short, Upload to YouTube, Post to Discord) with markers from `markSteps()`: step 1 is done once the Short was downloaded this visit (`madeShort`) or there's a YouTube link, step 2 with the link, step 3 once the post was copied this visit (`copiedPost`). The Short card (`drawShort`) is re-drawn after a render or a Tighten change. Step 2's **Thumbnail (.jpg)** is `thumbFrame(plan)` (the Commander frame with every commander) through `jpgUnder`. The post is rendered as DOM, missing parts as links that fix them. The Advanced rail opens Background in a side sheet, Frames in a modal (with the .zip) and Voice-over in a popover. The review window (`shortModal`) fills the window minus 40px: header summary, preview column, waveform with numbered markers in up to three rows, a table (`heardAs` shows the words a cue was heard as), and Re-detect cues / Reset moved frames in its ⋯ menu.
    Extras: `frameViewer()` draws one frame at full size with `drawFrame` (thumbnails are drawn at 0.3); JPG steps quality down from 0.92 until it's under `THUMB_MAX` (2 MB). `discordPost(b)` fills `postTemplate(year)` (latest year with `schedule.post`, else `POST_DEFAULT`) with `{prompt} {day} {link} {Commander} {commander} {description} {cards}`; an empty value becomes `[label]` and is listed in `missing`.

15. **Messages and confirms:** four levels (info, success, warn, error) in three places.
    - Next to the thing: `say(el, text, level)` gives an element the shared `.msg` look, a 16px icon before the text (`·` dim; green ✓; amber ! disc; red ✕ disc). Use it for anything tied to a control (form errors, the Short's timing check, the Discord post note, clip uploads, Settings).
    - Status lines hold state that belongs to a place: the Record stage's status slot, `setStatus(text, level)` (empty while reading; info and success give way after 4 s; warnings stay until the next message; errors stay as one line with Details), and Saved in the sidebar footer.
    - `toast(msg, {level, ms, action: {label, run}})`: top centre, for confirmations and background events. Info and success last 3 s, warnings 5 s, errors until dismissed; with an action, 6 s. Hovering pauses it.
    - No native `confirm()`. Reversible actions happen at once with an Undo toast (delete a category, reset cues, reset the Discord post, remove a clip, fill prompts). Hard-to-undo ones use `askConfirm({title, body, ok, danger, typed})`, an in-app dialog that keeps keys from reaching the Record stage behind it (replace or remove a recording, record over an upload, start a new year with a typed year).

16. **Design tokens** (top of the CSS, from `design/tokens.css`): type 26 page title · 17 section and modal titles · 15 beat and card titles · 14 body · 13 small · 12 mono labels · 11 keycaps; radii 5 keycap · 6 controls · 8 fields and buttons · 10 bars · 12 cards and popovers · 14 panel · 16 modals; control heights 28/32/36/40/42; spacing 4–28. Buttons: `button` and `label.btnlike` are secondary, `.primary` is the one light main action, `.ghost` quiet, `.dangerbtn` outlined red, `.icon` a 32px square. Every checkbox is drawn as a switch. Segmented controls are `.segs` with `aria-pressed` buttons. The uppercase mono `.eyebrow` is for page kickers ("DAY 04 · SPENCER · EDITED 3:41 PM"). Motion: 120 ms for presses and toggles, 160–180 ms for windows, popovers and toasts opening; all off under reduced motion.

17. **Status and archives:** a day's status is worked out by `statusOf(b)` from what it holds: published with a YouTube link (or an old manual "published"); ready to publish when Build's checklist is complete (commander, 10 cards, every beat scripted, a voice-over and a description); started once anything is in, ignoring the stock "Today is Day N…" title line; else not started. It shows as the day's dot in the sidebar (an empty ring, a dim dot, a full dot, green; legend under the list); the stage switch shows each stage (`stageMarks`: Build ✓ when ready, Record ✓ with a voice-over, Export ✓ when published; the first stage not done gets the red ring, and a published brew gets none). Build's checklist and the stage switch refresh as you type (`progressSoon`). `readOnly(b)` makes an archived year read-only for owners too until they press Edit anyway in the archive strip (`st.editArchive`, per visit). The sidebar marks today in December and scrolls to it once.

18. **Small screens and accessibility:** below 1024 px the day list (`#sidebar`; style it by id, the rails are `<aside>` too) is a drawer (`setDrawer`; ☰ opens it, picking a day, the scrim or Esc closes it, focus goes to the selected day), and Record uses the same drawer at any width (Show days). Below 1024 px each beat stacks its cards (96×134, a scrolling row) above the script; below 600 px cards are 72×100, the header shows a Saved dot, the stage switch is a full-width row, the search's destination reads "→ Flicker", and Record gets ↑ ↓ beat buttons, big Play / Arm, a REC tag, and Next beat ↓ beside Pause while recording. Touch screens show card and category controls without hover. Section titles are `h2` under the brew's `h1`; Build's script fields, category names, Notes and card search have names for screen readers; ↑ ↓ move through the day list.

## Principles that have held up
- **Audio is never destroyed.** Trim, key-click cleanup and Polish are applied on playback and export only. Re-records keep history in git, and Undo covers one level in-session.
- **Read is calm, recording is deliberate.** Arming opens the mic and nothing records until Enter. Arm is disabled while a take is loading, so a new take can't overwrite one that hasn't loaded.
- **Hide what doesn't apply instead of disabling it.** Set-once settings live in popovers.
- **One red, with one meaning:** today, armed/recording, what's missing or next, and destructive actions. The main action on a screen is light, never red; Arm, Record and Pause are the only red-filled buttons.
- **Accessibility:** muted text is at least 4.5:1, visible `:focus-visible` outlines, icon-only buttons get an `aria-label` from their `title` (done in `h()`), and sidebar days work from the keyboard.

## Testing locally
- **Serve it:** run `python3 -m http.server 8733` from a folder that contains both repos, then open `http://localhost:8733/deckcember-app/index.html?v=N`. Bump `v` after edits; the browser caches aggressively.
- **Browser-only mode with real data:**

  ```js
  localStorage.setItem('dk:cfg', JSON.stringify({mode:'local', me:'Keltson'}));
  const all = {};
  for (const y of [2024,2025,2026]) {
    const r = await fetch(`/deckcember-data/schedule/${y}.json`); if (r.ok) all[`schedule/${y}.json`] = await r.json();
    for (let d=1; d<=31; d++) { const p=`brews/${y}/D${String(d).padStart(2,'0')}.json`; const r2=await fetch('/deckcember-data/'+p); if (r2.ok) all[p]=await r2.json(); }
  }
  localStorage.setItem('dk:local', JSON.stringify(all)); location.reload();
  ```

- **Simulated mic** (no microphone in automation). Run this after each page load. Audio only starts after a *real* click or key press.

  ```js
  navigator.mediaDevices.getUserMedia = async () => { const c = actx(), o = c.createOscillator(), g = c.createGain(), d = c.createMediaStreamDestination();
    o.frequency.value = 220; g.gain.value = 0.3; o.connect(g).connect(d); o.start(); return d.stream; };
  ```

- **GitHub mode without a token:** replace `window.fetch` for `https://api.github.com` with an in-memory fake. It needs to handle trees, blobs, contents GET/PUT with sha checks, git data blob/tree/commit/ref, and `permissions.admin`. Never put a real token into automation.
- **Final Short testing:**
  - In browser-only mode, put the real takes into IndexedDB after the data recipe above: `await idbPut('audio/2026/D01/voiceover.wav', new Uint8Array(await (await fetch('/deckcember-data/audio/2026/D01/voiceover.wav')).arrayBuffer()))` (same for `audio/2026/D03/voiceover-upload.m4a`).
  - Intro/outro without real clips: render a short test MP4 in the page with `pickConfigs()` + `VideoEncoder`/`AudioEncoder` + `mp4Mux()`, then `uploadClip(2026, 'intro', new File([blob], 'intro.mp4', {type: 'video/mp4'}), console.log)`.
  - Cue logic in Node: extract `beats`, the frame plan and the `short cues` block from `index.html` and call `findCues(brew, {words, env: null, dur})`. On D01 every card lands on its spoken word; without words the estimate is within ~0.3 s on average.
  - Check a rendered file: replace `save` to keep the blob, then load it in a `<video>` and compare frames at each cue ± 0.12 s with `frameStills()`; on disk, `afinfo` shows the AAC track and AVFoundation (`AVURLAsset`) the H.264 track. D01 (56 s with test clips) renders in ~10 s.
  - Tightening and levels: decode the rendered file with `decodeAudioData`, cross-correlate snippets of `tp.data` at heard word times against it (each should sit at `I + tp.map(t)`, plus the constant ~44 ms AAC priming), check that each join is quiet with no sample jumps, and measure `lufs()` of the intro, voice and outro sections (D01: −16.0 / −16.0 / −16.1, with 2.9 s of pauses cut).
- **Polish in Node:** extract the `polish 2` block from `index.html` and run `new Function(src + 'return {polishAudio}')()`. See `research/polish/tools`.
- **Gotchas:**
  - `[hidden]` needs `display:none !important`, because the button styles override it.
  - Some automation sends `e.key === ''` for Shift+/; real keyboards send `?`.
  - Bump the `?v=` query to defeat caching after edits.

## Open ideas
- **Record, Phase 2:** a 2–3 s lead-in before re-records, retaking a single beat while keeping the rest, moving a beat marker to the nearest pause, and key-click cleanup that leaves speech untouched.
- **Final Short, next steps:** preview the intro/outro inside the review window; WebGPU for faster recognition where available.
- **Known limits of the Final Short:** clips must be in a format the browser can play (H.264 MP4 is safest; ProRes MOV won't decode in Chrome). Clip frames are taken by seeking a `<video>` element, which is exact for normal H.264 but slower than a WebCodecs decoder. AAC priming (~44 ms) isn't trimmed with an edit list.
