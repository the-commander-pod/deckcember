# Deckcember

A small app for building Deckcember microbrews (commander + 10 key cards), writing the script, recording from it, and exporting finished 1080×1920 frames for the Short.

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
Open the app → **Settings**:

- **Your name:** how you want to show up (e.g. `Spencer`)
- **Save brews to:** GitHub repo
- **Brews repo:** `the-commander-pod/deckcember-data`
- **Branch:** `main`
- **Access token:** paste the token

Click **Save & connect**. The token stays in your browser and is only ever sent to `api.github.com`. Do this once per browser/computer.

## Using it

- **Build:** search for cards (typos are forgiven), or drag card images or links straight from scryfall.com into any box. Drag cards between boxes to regroup or reorder. Hover a card for **Art** (pick a printing), **Flip** (double-faced cards) and **✕**. Each category has its own script line.
- **Repeat badges** on a card show the last time it was used (hover for the full list). Amber means it was a *commander* before. They're informational only.
- **Record:** your script in large print, beat by beat, with card names highlighted. Use ↑/↓ or click to move through it, and A−/A+ to change the text size.
- **Admin (owners only):** the year's schedule (prompt and host for each day), **Quick fill** (paste a column of prompts, alternate hosts on odd/even days), **Start Deckcember <next year>**, and **Import / Download backup**. Prompts and hosts are edited only here, and each brew shows them as plain text.
- **Who can do what:** org owners (repo admins) see Admin and Export frames, and can edit any year. Everyone else can build and record in the current year; past years are a read-only archive for them. This prevents accidents, but isn't a hard lock: anyone with write access to the repo could still change files directly.
- **Recording a voice-over (Record tab):** one continuous take per brew, saved to the repo as a WAV (48 kHz, 16-bit mono, about 6 MB per minute).
  - **Enter** counts down 3-2-1 and starts recording. **Space** marks the start of each beat as you read. **Enter** again pauses and saves; press it once more to continue from the end.
  - **P** plays back from the cursor, and the teleprompter follows along. Click the waveform, or use ↑/↓ to jump to a beat, to move the cursor.
  - **Re-record from…** keeps everything before the cursor and records from there.
  - **Mic:** pick your microphone from the list. The browser's noise suppression and auto-gain are switched off, since they hurt voice-over quality.
  - **Key clicks:** "Remove key clicks" silences the moment of each key press. The saved file is never altered; the cleanup applies on playback and export. Press keys in the pauses between beats. A presentation clicker or page-turner pedal (Page Down / arrow keys) avoids the noise entirely.
  - **Upload…** stores a recording made elsewhere (WAV, MP3, M4A…, up to 95 MB) as-is. It's also available on the Export tab.
- **Export frames (owners only):** previews every frame and has background controls (art, drag to position, zoom, blur, opacity, black/white backdrop). **Download frames (.zip)** saves 1080×1920 PNGs numbered in script order, plus a `cards/` folder of transparent card PNGs.
  - Each category becomes a stack: 180px of each card shows, the whole stack is centered, and each card appears where it'll end up so nothing jumps. Groups of 4+ tighten to keep clear of the Shorts UI. Partners stack the same way.
  - The title uses Helvetica Neue Bold at 150px, from the fonts on the computer doing the export.
- **Saving** is automatic, about 2 seconds after you stop typing (see the pill in the top right). If two people edit the same day at once, the app asks whose version to keep. Other people's changes appear when you come back to the tab or press **Refresh**.

## Notes on the imported archive

2024–2025 cards were matched to Scryfall by name, and typos were corrected automatically. These weren't real card names, so they show as grey text tiles. Hover a tile and press **Find** to replace one:

- 2024 Day 17: *Zodiac Creatures*
- 2024 Day 21: *Gates*, *Bouncelands*, *Shocks*

Past brews have all 10 cards in one "Key cards" group, and 2025 brews include their scripts.

## Updating the app

The whole app is `index.html`. Replace it in this repo and GitHub Pages republishes in about a minute.
