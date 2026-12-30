# EarWig: handoff

Written 31 December 2026. Covers everything decided in chat before the move to VS Code.

**Read alongside:** Paul's detailed spec doc in this repo. If the two disagree, the spec doc wins.

**Code references** were checked by reading upstream fooyin `master` at commit `86c9fb8` (30 Dec 2026, after v0.16.2). Nothing was built or run. Paul's fork may be at a different commit, so check paths against it first.

---

## 1. What EarWig is

A desktop music player for DJ prep. Load a folder of new tunes, skip through each one on its waveform, fix the tags, bin the duds, file the keepers.

- **Name:** EarWig (working name). "Earwigging" is having a sneaky listen, and "wigging out" is Aussie for going for it on the dancefloor. It shouldn't take itself too seriously.
- **Audience:** Paul first, then anyone who wants it. It will be released publicly as free, open source software and never monetised.
- **Main principle:** few features, done well. fooyin and Mp3tag are both drowning in features Paul never touches. If it isn't in this doc or the spec, leave it out.

## 2. Decisions made

| Topic | Decision |
|---|---|
| Base | Fork of [fooyin](https://github.com/fooyin/fooyin) (C++/Qt 6). An earlier plan to build in Rust was dropped. |
| Platforms | Linux (Fedora) first, then Windows and Mac. No mobile. |
| Windows release | A plain `.exe` is fine |
| Mac release | Paul has an Apple Developer account for signing and notarising |
| Files | MP3 is the focus |
| Delete | Sends to the system trash, never a hard delete |
| Comment | One comment field only. Comment 2 was dropped. |
| Default filename | `{nn} - artist - title` |
| Traktor | Out of scope: no warnings or library syncing when files move. Traktor users already run a consistency check after big changes. |
| Release | Public, free and open source. No plans to ever monetise. |
| Licence | GPL v3 or later, inherited from fooyin (section 10) |
| Process | Waterfall: features locked, then UI locked, then build |

## 3. Features

### Part 1: Main player
- Waveform of the whole track; click anywhere to jump there
- One fixed layout: waveform on top, track list underneath
- Editable in place, Traktor style (click the field and type): **title, artist, album, comment**
- Play a track by dragging it into the player or clicking a small play triangle

### Part 2: Explorer window (attached to the player)
- Folder tree like Windows Explorer
- Drag a track, including the one playing, into a better folder to move it
- Delete by icon or the Delete key
- More editable tag fields than the main player
- Double-click a track to open all its tag fields

### Part 3: Bulk actions (probably a tab in the explorer)
Three features only, taken from how Paul uses Mp3tag:
1. **Bulk tag edit:** select many files, set the same artist, album and so on
2. **Tags from filename:** pattern with wildcards, e.g. `%track% - %artist% - %title%`
3. **Filename from tags:** select files, click, renamed to `{nn} - artist - title`

## 4. What fooyin already has

**This changes the size of the job.** Most of EarWig's features already exist in current fooyin. The work is mostly simplifying, redesigning and filling gaps.

Paul found no working tag editing in his installed copy. A likely reason: inline editing arrived in v0.10.4 and is **off by default**, while the Fedora package found was v0.10.3. Check with `rpm -q fooyin`.

| EarWig feature | Already in fooyin | Still to do |
|---|---|---|
| Waveform, click to seek | Yes: `src/plugins/wavebar/` | Styling |
| Waveform-on-top layout | Yes: registered in `wavebarplugin.cpp` | Lock it as the only layout |
| Inline tag editing | Yes: `src/gui/playlist/`; setting `PlaylistWidget/InlineTagEditing` | Turn on; edit starts only on an already-selected row after a 600 ms delay (`InlineEditDelayMs`), so tune the feel |
| Comment column | Not a default column | Add to `playlistcolumnregistry.cpp` with `writeField` set to `comment` |
| All-fields editor | Yes: `src/plugins/tageditor/` | Trim fields; open on double-click |
| Bulk tag edit | Inline bulk editor and Tag Editor both exist | One simple screen |
| Tags from filename | Yes: "Automatically fill values", `tagfillpattern.cpp`, `tagfilldialog.cpp`, with preview | Simplify; fix partial matches (section 5) |
| Filename from tags | Yes: `src/plugins/fileops/`, Rename, with preview | Set default pattern; one-click action |
| Move files | Yes, through a dialog | Drag and drop (below) |
| Trash | Yes: `Utils::File::moveToTrash` | Icon and Delete key; remove the permanent-delete options |
| Folder tree | Yes: `src/gui/dirbrowser/` | **Can only drag out** (`DragOnly` in `dirtree.cpp`). Dropping onto folders must be built. |
| Undo for tags, moves, renames, trash | Not found; undo exists for playlist changes | Build |

Useful patterns to try in stock fooyin:
- **Tags from filename:** `%track% - %artist% - %title%` (`%%` skips a chunk)
- **Filename from tags:** `[$num(%track%,2) - ]%artist% - %title%`. The square brackets should drop the number when a track has none; confirm this.

## 5. Traps found in the code

1. **Tags from filename accepts partial matches.** With the pattern above, `Artist - Title.mp3` would put the artist in the track number and the title in the artist. EarWig should skip and flag files that don't fully match.
2. **Extra ` - ` in names.** Matching splits at the first separator it finds, so an artist containing ` - ` lands in the wrong fields. Always show the preview.
3. **The Delete key already means "remove from playlist"**, not trash the file. It needs remapping.
4. **Windows file locks.** Tag writes pause playback through `FileAccessCoordinator`, but the `fileops` plugin doesn't use it. Trashing, moving or renaming the playing track may fail on Windows. Test early.
5. **Rename clashes.** Existing files aren't overwritten; the rename fails instead. The preview should catch clashes before Apply.
6. **Trash can fall back to permanent delete.** If trashing fails, fooyin offers to delete permanently, and there's a setting to bypass trash. Both break the "never hard delete" rule, so remove them.
7. **Mac.** Upstream says official macOS support is still coming, and its Mac build script targets macOS 14. Most 2017 Intel Macs stop at macOS 13, so Paul's may not run it.

## 6. Suggested behaviour (Claude's suggestions, not yet confirmed)

- Inline edits save on Enter or click-away; Esc cancels
- After trashing the playing track, jump to the next one
- Bulk actions always show before and after, then Apply, with undo
- In bulk edit, mixed values show `<multiple values>` and only touched fields change
- If a file has several comments, show the main one and leave the rest alone
- No confirmation box on trash, provided undo works

## 7. Tech

- **Language:** C++23, Qt 6.4+ (6.8+ on Windows), CMake 3.18+, Ninja
- **Main libraries:** TagLib 1.12+ (tags), FFmpeg 4.4+ (audio), ICU, zlib, libarchive
- **Audio output on Fedora:** PipeWire, PulseAudio or ALSA
- **Full dependency list:** `BUILD.md`, including the Fedora `dnf` command

Build and test (from upstream docs):

```bash
cmake --preset debug
cmake --build --preset debug
ctest --preset debug
```

**Where to build**
- Build and run on the Yoga's Fedora partition. Code from the Mac using VS Code's Remote - SSH extension, with the repo cloned on the Yoga.
- Don't build natively on the 2017 Mac. Homebrew no longer makes ready-built Intel packages, and fooyin's Mac script targets macOS 14. The Mac version waits for the Mac mini.
- fooyin's GitHub Actions can build and test on Fedora after a push, once Actions is enabled on the repo.
- Paul's music is on a shared NTFS partition (`/mnt/shared`), where trash may behave differently. Test trash, move and rename there as well as in the home folder.

**Code map**

| Path | What's there |
|---|---|
| `src/core/` | Tracks, library, playback engine, tag reading and writing (`engine/input/taglibparser.cpp`) |
| `src/gui/` | Main window, playlist, folder browser, layouts |
| `src/plugins/` | Waveform, tag editor, file operations, audio outputs and the rest |
| `tests/plugins/` | Existing tests for `fileops` and `tageditor` |

**Stripping it down:** features are plugins, chosen at build time with `-DPLUGIN_SELECTION`. Start there instead of deleting code. Likely to go: `cdda`, `discord`, `jellyfin`, `subsonic`, `radiobrowser`, `scrobbler`, `lyrics`, `projectm`, `spectrum`, `spectrogram`, `oscilloscope`, `vumeter`, `gme`, `openmpt`. Must stay: `wavebar`, `tageditor`, `fileops`, `mpg123` and an audio output.

**Working with upstream**
- fooyin moves fast, with releases every few weeks. Keep it as an `upstream` remote and pin to a release tag instead of tracking `master`.
- Put EarWig code in its own plugin or folder where possible, so merges stay manageable.
- **fooyin doesn't accept contributions made with AI at any stage.** Don't send Claude-assisted work back upstream as pull requests.
- Keep the existing copyright and licence notices when rebranding.

**Rebranding touches:** `CMakeLists.txt`, `src/app/main.cpp`, `dist/`, `data/icons/`. Change the app name early so EarWig's settings don't mix with an installed fooyin's.

## 8. Open questions

1. Folder or library? fooyin is built around a scanned library and playlists; EarWig wants "open a folder and go". Warning sign: `FileOpsWorker` only updates its records for *library* tracks after a move or rename, so tracks opened straight from a folder may go stale in the list. **Answer this first; it affects everything.**
2. Is the explorer a docked panel, a separate window, or both?
3. Which extra fields go in the explorer? Genre, BPM, key and year are likely.
4. Should other formats (FLAC, WAV, AIFF) play and tag too, or stay hidden?
5. Overall look: dark, light or both? Paul found fooyin "a bit drab", so what should EarWig feel like?

## 9. Plan

**Waterfall, not agile.** Each stage is locked before the next begins, so nothing major gets added or changed mid-build.

| Epic | Goal | Locked when |
|---|---|---|
| 0. Feature set | Finish the spec doc; answer section 8; accept or reject section 6; do the reality check below | Every feature is marked in or out, and Paul signs off |
| 1. UI and UX | Clickable HTML prototype, built on the Mac, through as many rounds as it takes | Every screen, the look and feel and the colour scheme are signed off |
| 2. Build setup | Build the fork on the Yoga's Fedora | It runs, and the existing tests pass |
| 3. Strip and rebrand | Cut plugins, one layout, EarWig name and icon | It launches as EarWig with only what's needed |
| 4. Main player | Waveform, four editable fields, play triangle | Matches the prototype |
| 5. Safe file actions | Trash, move, rename and undo in one shared layer | Every action can be undone |
| 6. Explorer | Folder tree, drag to move, delete, extra fields | Matches the prototype |
| 7. Bulk tab | The three bulk actions with preview | It replaces Mp3tag for Paul |
| 8. Public release | Section 10 checklist; Fedora package, then Windows `.exe`, then signed Mac build | Anyone can download and use it |

Epics 2 onwards are a draft, to be detailed once Epic 1 is locked.

**Reality check before locking Epic 0 (no building needed):** on the Yoga, install a current fooyin release and open a loose folder of copied MP3s. Turn on inline editing, then edit, rename and trash a few, including on `/mnt/shared`. A locked spec shouldn't rest on features nobody has tried.

**After a lock:** new ideas go in a "Version 2" list in the spec doc, not into the build. Reopen a locked stage only if something turns out to be impossible or unsafe for people's files.

### Epic 1: screens to cover
1. **Main player:** waveform, track list, a field being edited, nothing loaded yet
2. **Explorer:** folder tree, file list, a track being dragged onto a folder, extra fields
3. **All-fields editor:** what a double-click opens
4. **Bulk tab:** the three actions, each with its before-and-after preview, plus files that don't match or clash
5. **After an action:** how "moved to trash, undo" appears
6. **Switching:** clicking between the explorer and the MP3 tag tab
7. **Look and feel:** colour scheme, type, spacing and icons, recorded as exact values to copy into Qt

The prototype is a reference for the real app, not code to reuse: fooyin's interface is Qt Widgets, not HTML. Stick to layouts and controls Qt handles comfortably (panels, tables, trees, tabs), and avoid effects that only come easily in a browser.

## 10. Public release and licensing

General information, not legal advice.

EarWig is based on fooyin, which is GPL v3 or later. For a free, open source release that's a good fit. It means:

- **EarWig must be GPL too**, as a whole. It can't switch to MIT or go closed source while it contains fooyin code.
- **Anyone may use, change and share it**, and even sell copies, but they must pass on the same freedoms and the source.
- **Every download needs its matching source.** A public repo with a tag for each release covers this.

**Release checklist**
- [ ] Keep `COPYING` and all existing copyright headers
- [ ] Say in the README that EarWig is a modified version of fooyin by Luke Taylor and contributors, with a link and the date changes began
- [ ] Add Paul's copyright line to new and substantially changed files
- [ ] Use EarWig's own name, logo and app ID, so nobody mistakes it for fooyin or sends fooyin its bug reports
- [ ] Show the licence, credits and source link in the About box
- [ ] Keep third-party licence files, such as `3rdparty/pffft/src/LICENSE.txt` and, if the equaliser stays, `supereq/LGPL.txt`
- [ ] Check the licences of libraries bundled into the Windows and Mac downloads
- [ ] Check that any new fonts, icons or code are GPL-compatible
- [ ] Mac: offer a signed download from the website or GitHub. Avoid the Mac App Store, whose terms are widely seen as conflicting with the GPL.