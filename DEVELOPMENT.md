# Deckcember: developer notes

A handoff for anyone (human or AI) picking up the code. The user guide is in `README.md`.

## Shape of the project
- **`the-commander-pod/deckcember`** (public): this repo. The whole app is **`index.html`**: one file of vanilla HTML, CSS and JS, with no build step and no dependencies apart from Google Fonts. It's served by GitHub Pages from `main`, about a minute after each push.
- **`the-commander-pod/deckcember-data`** (private): everything users create.
  - `schedule/<year>.json`: the prompt and host for each of the 31 days.
  - `brews/<year>/Dnn.json`: one brew per day.
  - `audio/<year>/Dnn/voiceover.wav`: the in-app recording. Uploads are stored as `voiceover-upload.<ext>`.
  - `research/polish/`: the audio-processing research (report, chain, tools).
- **Users** connect with a fine-grained GitHub token scoped to `deckcember-data` (Contents: read/write). Repo **admins** (org owners) get Admin, Export, and editing of past years. Everyone else gets Build and Record for the current year, and a read-only archive.

## Code map (sections of `index.html`, in order)
1. **CSS tokens:** the "Midnight Vault" theme: ink/surface/raised, parchment text, brass accent, red on-air. Fonts are Fraunces, Inter, JetBrains Mono, and Atkinson Hyperlegible for the teleprompter.
2. **Helpers:** `h()` builds DOM elements, plus `icon()`, `img()`, `toast()`.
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
   - sidebar days (`renderDays`)
   - brew header plus Build (`buildView`, `zone`, `tile`, `addSlot`)
   - Admin (`adminView`)
   - Export (`exportView`, `bgPanel`)
   - Record (`recordView`)
7. **Frames:** `framePlan()` lists the frames in script order. `drawFrame(canvas, brew, frame, scale)` draws 1080×1920 frames: a blurred art background, the title, and card stacks. Each card shows 180 px of the one before it, the stack is centered, and each card appears where it'll end up. `zip()` is a store-only ZIP writer.
8. **Audio:**
   - `micOpen()`: an AudioWorklet captures raw PCM, with echo cancellation, noise suppression and auto-gain all off.
   - `encodeWav()` writes 16-bit mono WAV.
   - `cleanClicks()` silences logged key presses. A third element `1` in a click entry marks the stop press, silenced exactly to the end of the take.
   - `processTake()` is the single path for **everything you hear and export**: mono → trim → key-click cleanup → Polish. It's cached by key.
   - `voiceoverFiles()` builds the export: the polished WAV, the raw WAV (or the original upload), and `beats.txt`.
9. **Polish 2:**
   - `polishAudio(input, rate, {preset, targetLufs, ceilingDbTP})`. `PRESETS` holds natural / broadcast / clear.
   - Defaults: Broadcast at −16 LUFS, −1 dBTP. These are per-user settings in localStorage (`dk:polishstyle`, `dk:loudness2`).
   - Measurements and rationale are in `deckcember-data/research/polish/REPORT.md`.
10. **Record stage** (`recordView`):
    - Modes: `read → armed → count → rec → (read) / play`.
    - The transport is rebuilt **only when its signature changes** (`centerSig`). Rebuilding every frame swallowed mouse clicks.
    - `stage.busy()` stops the shell from re-rendering mid-take, and `stage.leave()` releases the mic and listeners.
    - A brew's `audio` object holds: `path`, `rate`, `duration`, `markers` [{beat, t}], `clicks` [[down, up, atEnd?]], `cleanClicks`, `polish`, `trim` {start, end|null}, `by`, `at`.

## Principles that have held up
- **Audio is never destroyed.** Trim, key-click cleanup and Polish are applied on playback and export only. Re-records keep history in git, and Undo covers one level in-session.
- **Read is calm, recording is deliberate.** Arming opens the mic and nothing records until Enter. Arm is disabled while a take is loading, so a new take can't overwrite one that hasn't loaded.
- **Hide what doesn't apply instead of disabling it.** Set-once settings live in popovers.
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
- **Polish in Node:** extract the `polish 2` block from `index.html` and run `new Function(src + 'return {polishAudio}')()`. See `research/polish/tools`.
- **Gotchas:**
  - `[hidden]` needs `display:none !important`, because the button styles override it.
  - Some automation sends `e.key === ''` for Shift+/; real keyboards send `?`.
  - Bump the `?v=` query to defeat caching after edits.

## Open ideas
- **Record, Phase 2:** a 2–3 s lead-in before re-records, retaking a single beat while keeping the rest, moving a beat marker to the nearest pause, and key-click cleanup that leaves speech untouched.
- **Final-Short export (proposed):**
  - find when the prompt and each card name are spoken, using in-browser speech recognition with word timestamps matched to the known script
  - let the user adjust those cues on the waveform
  - render the MP4 in the browser (WebCodecs plus an MP4 muxer), with an intro and outro managed in Settings
