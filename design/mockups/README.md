# Mockup sources

The HTML source of every board on the design canvas (https://claude.ai/artifact/C58h4V2RQm7oKY8n6yx1VG). Each file is a "Design Component": ordinary HTML with inline styles inside `<x-dc>`, plus a small `renderVals()` script that supplies the sample data. `{{name}}` holes, `<sc-for>` loops and `<sc-if>` blocks are template syntax, and `<dc-import name="X">` mounts `X.dc.html`.

They won't run on their own (they need the canvas runtime and its uploaded images, the `/_blob/...` URLs). Read them for exact styles and structure, and open the canvas to see them rendered.

Several boards share one file with a state switch (a prop on the root component):

- `Main.dc.html` takes `state`: `normal | search | addto | hover | archive`. The Build* boards are thin wrappers around it.
- `Record.dc.html` takes `mode`: `read | armed | count | rec`, and `pop`: `none | mic | sound | keys`. The Record* boards are wrappers.
- `MonthMark.dc.html` is the logo component; `variant="dot"` is the final mark.

| Canvas page | Files |
|---|---|
| Screens | `Main` (Build), `Record`, `Export`; `Session`, `Console` (directions B and C, not chosen) |
| Components | `Components` |
| Export overlays | `ExportBackground`, `ExportFrames`, `ExportFrameViewer`, `ExportReview`, `ExportVoice` |
| Record states | `RecordArmed`, `RecordCount`, `RecordLive`, `RecordMic`, `RecordSound`, `RecordKeys` |
| Build states | `BuildSearch`, `BuildAddTo`, `BuildHover`, `BuildArchive`, `BuildArt`, `BuildFind`, `BuildConflict` |
| Settings & Admin | `Admin`, `AdminFill`, `Settings`, `Welcome` |
| Tablet & phone | `TabletBuild`, `PhoneBuild`, `PhoneDays`, `PhoneRecord`, `PhoneRecordLive` |
| Logo | `Logo` (final), `MonthMark` (component); `LogoMonth`, `LogoMark` (explorations, not chosen) |

`canvas.json` is the canvas index (board positions and pages).
