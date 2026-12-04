# Deckcember

A small app for building Deckcember microbrews (commander + 10 key cards), writing the script, recording from it, and exporting the finished Short: a 1080×1920 MP4 with the intro, the frames timed to your voice-over, and the outro. No video editor needed.

**Open it:** https://the-commander-pod.github.io/deckcember/

Brews are saved to the private repo [`the-commander-pod/deckcember-data`](https://github.com/the-commander-pod/deckcember-data). Each autosave is a commit.

## First-time setup (each person, once)

### 1. Make sure you can write to the brews repo
You need to be a member of **the-commander-pod** with **Write** access to `deckcember-data`. Accept the org invite from your GitHub notifications/email if you haven't yet.

### 2. Make a token
github.com → your avatar → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**

- **Token name:** `Deckcember`
- **Resource owner:** `the-commander-pod` (not your personal account)
- **Expiration:** custom, e.g. February 1
- **Repository access:** *Only select repositories* → `deckcember-data`
- **Permissions → Repository permissions → Contents:** *Read and write*

Click **Generate token** and copy it (`github_pat_…`). It's only shown once. If the org requires approval, an owner has to approve the token under the org's **Settings → Personal access tokens → Pending requests** before it works.

### 3. Connect the app
Open the app → **Set up** (later: ⚙ at the bottom of the day list):

- **Your name:** how you want to show up (e.g. `Spencer`)
- **Save brews to:** GitHub repo
- **Brews repo:** `the-commander-pod/deckcember-data`
- **Branch:** `main`
- **Access token:** paste the token

Click **Save & connect**. The token stays in your browser and is only ever sent to `api.github.com`. Do this once per browser/computer.

## Using it

- **The day list** (left) has the year (‹ 2026 ›), **All / Mine** (Mine is the days whose host matches your name in Settings), and a row per day: your own days have bright numbers, today's number is red, and the dot on the right is the day's status. **Saved**, **Admin** and ⚙ Settings sit at the bottom.
- **On a tablet or phone** the day list slides in from ☰ in the header. Recording works on a phone too: big Play / Arm buttons, ↑ ↓ for beats, and **Next beat ↓** beside **Pause** while recording.
- **Status** is automatic, shown as the dot beside each day (with a legend under the list): **Not started** (empty ring), **Started** (dim dot), **Ready to publish** (bright dot: commander, 10 cards, every beat scripted, a voice-over and a description) and **Published** (green: has its YouTube link). The **Build / Record / Export** switch at the top right shows each stage's progress: a green ✓ on a finished stage and a red ring on the next one. Past years open read-only, with a strip saying so; owners can press **Edit anyway**.
- **Build:** one search bar for every card, pinned to the top (**⌘K** focuses it). It adds to the category shown on the right ("add to Ramp"), which follows the row you last worked in; click it, or press **Tab** while results are open, to pick another. **↵** adds and keeps the search open for the next card, **⇧↵** adds and closes. Typos are forgiven, and you can paste a Scryfall link. Clicking a dotted **+** slot points the search at that row. You can still drag card images or links straight from scryfall.com onto any row, and drag cards between rows. Hover a card for **Art** (pick a printing), **Flip** (double-faced cards) and **✕**; hover a category for ↑ ↓ and 🗑. A brew can have up to 3 commanders.
- **The Build rail** (right): **Ready to publish** (commander, 10 key cards, every beat scripted, voice-over, description), **Description** (a sentence or two for the Discord post; whoever hosts the day writes it) and **Notes**.
- **Repeat badges** on a card show the last time it was used (hover for the full list). Amber means it was a *commander* before. They're informational only.
- **Record:** your script in large print, beat by beat, with card names underlined in red. Use ↑/↓ or click to move through it, and A−/A+ (top right of the script) to change the text size. **Show days** at the top left opens the day list.
- **Admin (owners only, from the bottom of the day list):** the year's schedule (prompt, and a Keltson / Spencer switch for each day), **Fill from a list…** (paste a column of prompts, or alternate the hosts on odd/even days, each with Undo), **Short intro & outro** (the standard clips every Short starts and ends with), **Discord post** (the wording), **Data** (Import / Download backup) and **Start Deckcember <next year>**. The section list on the left jumps between them. Prompts and hosts are edited only here, and each brew shows them as plain text.
- **Who can do what:** org owners (repo admins) see Admin and Export, and can edit any year. Everyone else can build and record in the current year; past years are a read-only archive for them. This prevents accidents, but isn't a hard lock: anyone with write access to the repo could still change files directly.
- **Recording a voice-over (Record tab):** one continuous take per brew, saved to the repo as a WAV (48 kHz, 16-bit mono, about 6 MB per minute). The stage is calm by default; recording is something you switch on.
  - **Read:** rehearse and review. Space / arrows move the teleprompter. With a take, **Play** (P) plays from the cursor and the teleprompter follows.
  - **Arm** (Enter): opens the mic so you can check your level on the meter (it latches red if you clip and warns if you're too quiet). A thin red line marks the top of the panel. The red button tells you exactly what Enter will do: *Record*, *Continue from 0:17*, or *Punch in at beat 3 · 0:08*. **Disarm** (Esc) closes the mic.
  - **Recording** (Enter again, after a 3-2-1 on the reading line): the panel edge glows red, the header steps back, and only **Pause** remains. Space marks each beat. Tapping the script on a trackpad also advances, silently.
  - **Pause** (Enter) saves to the repo and closes the mic. **⌘Z** (or ⋯ → Undo last recording) reverts the last recording; if a save fails, ⋯ gets a red dot and **Retry save**.
  - **Waveform:** click to place the cursor (snaps to beat markers; hold ⌥ to place freely), drag to scrub, hover for the time and beat. Beat names run along the top. **, .** nudge the cursor by 1 s (⇧ for 0.1 s). **Home** goes to the start.
  - The tools by the time: **🎙 Microphone** (choose your input; the level shows here once armed), **Sound** (Polish audio with its style, loudness, Reduce breaths, and Remove key clicks), **⋯ Recording options** (Undo, Back to the start, Clear trim, Upload a recording instead…, Remove recording) and **?** (every shortcut).
  - **Polish audio** (on by default) is a full voice-over finishing chain. It covers rumble and hum removal, popped-p taming, softer breaths, adaptive EQ, de-essing, leveling and compression, quieter pauses, and loudness with a true-peak limit.
    - **Styles:** **Natural** (default), **Broadcast** or **Clear & Punchy**.
    - **Loudness:** default −16 LUFS at −1 dBTP; −14 / −16 / −18 / −20 are available in Sound.
    - **Reduce breaths** (on by default, in Sound): inhales in the pauses between lines are turned down by 12 dB, not cut out, before leveling would bring them back up. Pitched sounds, "s"/"f" sounds and word endings are left alone. The status line says how many were softened, and the Short's pause tightening treats them as pauses.
    - The research behind it is in the private repo at `research/polish/`.
  - **Trim:** drag the brackets at either end of the waveform, or press **I** / **O** to set the start / end at the cursor. Trim is non-destructive: playback and export use only the kept part, and beat times in the export shift to match. **⋯ → Clear trim** restores the whole take. It's non-destructive: applied on playback and export only. With Polish on, Export includes `Dxx_voiceover.wav` (polished) plus `Dxx_voiceover_raw.wav` (or `_original.<ext>` for uploads).
- **Export frames (owners only):** **Advanced → Background** opens a panel on the right (drag the preview to position, pick the art from any card, zoom, blur, opacity, black/white backdrop) and the page behind updates as you go. **Advanced → Frames** shows every frame; **Download .zip** there saves 1080×1920 PNGs numbered in script order, plus a `cards/` folder of transparent card PNGs.
  - Each category becomes a stack: 180px of each card shows, the whole stack is centered, and each card appears where it'll end up so nothing jumps. Groups of 4+ tighten to keep clear of the Shorts UI. Partners stack the same way.
  - The title uses Helvetica Neue Bold at 150px, from the fonts on the computer doing the export.
- **Final Short (Export, owners only):** once a brew has a voice-over, **Download Short (.mp4)** makes the finished video: intro clip → blurred background → the title fades in as you say the prompt → the commander → each card as you name it (stacking within its category) → outro clip. 1080×1920, 30 fps, H.264 + AAC, ready for YouTube Shorts. The audio is the polished voice-over (the Record tab's Polish settings) between the clips' own sound, which is brought to the same loudness as the voice-over. For a spoken clip, turn on **Polish as voice** next to it in Admin so it also goes through the voice-over's Polish style and sounds like it; leave it off for music (level only). The uploaded clips are never changed.
  - **How the timing is found:** the first time, the app listens to the take with speech recognition that runs in your browser (Whisper; a one-time ~77 MB download, then cached; nothing is uploaded anywhere) and matches what it heard to your script and card names, using your Space-bar beat marks to keep words in the right beat. Names said differently from the script (or not in it at all) are still found. If recognition can't run, times are estimated from the script. The heard words are saved with the brew, so this happens once per take.
  - **Review timing…** opens a large window that plays the voice-over with the frames cutting along, a waveform with a numbered marker per frame, and a table of every cut with what was heard. Drag a marker (or type a time in the table) to move a cut; double-click a moved marker, or its ↺ button, to put it back. Your adjustments are saved with the brew; the recording itself is never changed. **Space** plays and stops; **Done** closes it.
  - **Tighten pauses** (on by default, per brew): pauses longer than 0.6 s are shortened to 0.35 s, and the silence before the first word and after the last is trimmed, leaving about 0.4 s after the intro (added if your trim left less). The cards still cut in on their words. It only affects the Short; your recording and the Record tab are unchanged. The review window shows the shortened pauses hatched and skips them when playing, and the summary says how much was cut. It only finds silence, so a spoken "um" stays.
  - **Timing check:** Export says whether every frame was placed where its name was heard. If not, it names the frames to look at (not heard, a weak match, pushed out of order, or on screen under half a second) and suggests **Review timing…** before downloading; those markers and rows are red there. Frames you've moved yourself are never flagged.
  - **Intro & outro:** upload them once in **Admin → Short intro & outro** (video clips with sound; vertical 1080×1920 H.264 MP4 works best, other shapes are cropped to fill). A year without its own uses the previous year's. Without them, the Short is just the voice-over part.
  - Needs a browser with WebCodecs (recent Chrome, Edge or Safari). A 1-minute Short renders in about 10–15 seconds. The total length is shown on the Final Short card.
- **The Export tab** is three steps, each marked ✓ when done and the next one with a red ring: **1 · Final Short** (a preview you can click to review timing, the length against 60 s, the timing check, Download Short, Review timing and Tighten pauses), **2 · Upload to YouTube** (**Thumbnail (.jpg)** saves the Commander frame under 2 MB; then paste the Short's link) and **3 · Post to Discord**. The **Advanced** rail on the right has **Background**, **Frames** and **Voice-over** (when and how it was recorded, Open in Record, Download WAVs, Replace with a file…).
- **Full-size frames:** in Advanced › Frames, click any frame to see it at 1080×1920. **Download JPG** saves it under 2 MB (YouTube's limit for custom thumbnails); **PNG** is lossless. ← and → step through the frames.
- **Discord post (Export step 3):** the day's post, ready to copy: the prompt, day, commander and cards come from the brew (card names spelled as on the card), the description from the Build tab, and the YouTube link from step 2. **Copy post** puts it on the clipboard with Discord's **bold** markers. Anything still missing is a red link that takes you to fill it in. The wording is a template you can edit in **Admin → Discord post** (per year; a new year keeps the last one).
- **Saving** is automatic, about 2 seconds after you stop typing (see **Saved** at the bottom of the day list; click it to fetch the latest). If two people edit the same day at once, the app shows both versions side by side with the changed words highlighted, and you keep one; **Copy mine first** copies your text so you can paste it back after taking theirs. Other people's changes appear when you come back to the tab.

## Notes on the imported archive

2024–2025 cards were matched to Scryfall by name, and typos were corrected automatically. These weren't real card names, so they show as grey text tiles. Hover a tile and press **Find** to replace one:

- 2024 Day 17: *Zodiac Creatures*
- 2024 Day 21: *Gates*, *Bouncelands*, *Shocks*

Past brews have all 10 cards in one "Key cards" group, and 2025 brews include their scripts.

## For developers

See **DEVELOPMENT.md** for the code map, data model, testing recipes and open ideas.

## Updating the app

The whole app is `index.html`. Replace it in this repo and GitHub Pages republishes in about a minute.
