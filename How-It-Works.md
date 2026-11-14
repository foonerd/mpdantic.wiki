# How it works

The same rhythm on every tab: **read without changing**, **preview a write**, **confirm once**, **journal for undo**, then **update the library** when you ask.

## The loop

```mermaid
sequenceDiagram
  participant You
  participant Pages as Pages (browser)
  participant Core as Rust core
  participant Disk as Library / share
  participant MPD

  You->>Pages: Open folder · start check
  Pages->>Core: job (ignore / cue / tags / playlists)
  Core->>Disk: walk one directory at a time
  Core-->>Pages: findings + codes
  You->>Pages: Repair · tick changes · Preview
  Pages->>Core: prepare write
  Core-->>Pages: before / after card
  You->>Pages: Write
  Core->>Disk: mount RW if needed · write · journal
  Note over Core,MPD: Folders wait until Update library
  You->>Pages: Update library
  Core->>MPD: update (batched folders)
  You->>Pages: Undo on Written (optional)
  Core->>Disk: restore bytes
```

## Scan

Checks walk the folder in hand (or a root) the way MPD would: `.mpdignore` lines in force are respected, audio suffixes come from the **running** MPD's decoder list, and the walk is one directory at a time so a 70 000-file NAS does not have to live in memory.

| Tab | What the scan answers |
| --- | --- |
| Ignore | What MPD would meet by class, and which lines would keep the junk out |
| CUE sheets | What MPD's own CUE rules make of each sheet |
| Tags | What MPD would miss or mis-group for the Albums view |
| Playlists | What `load` would skip, reject, or never receive from Volumio |
| Volumio | Favourites, playlists, radios and the live queue against the library |

Findings for CUE, tags and playlists are kept whole under `/data/INTERNAL/mpdantic` so you can work the list after a restart without scanning again.

## Tags, organise, rename

On the Tags tab (and in a findings card):

- **Repairs** — album artist / date under keys MPD reads, Latin-1/UTF-8 fixes, duplicates, ID3v1→v2, folder agreement on Album / AlbumArtist / Date
- **Editor grid** — cells for the fields MPD maps; Preview then Write; audio bytes measured before and after so a bad write stops the batch
- **File names ↔ tags** — one pattern both ways (`{track} {title}` …); sheets and playlists in the folder follow renames
- **MusicBrainz** — search ladder, then the same Preview / Write path
- **Organise** — move selected albums out of a dump into Artist/Album folders
- **Folder rename** — leaf (or Artist/Album layout) from tags, with soft hints on DOS 8.3 junk names

## Update library

Writes land on disk **without** forcing MPD every time. **Update library** tells MPD once for every folder written since the last press — ten albums, one rebuild of Volumio's album list, not ten. Leaving the pages with folders still waiting asks: update now, leave without updating, or stay.

```
  Write album A ──┐
  Write album B ──┼──► waiting set ──► [Update library] ──► one MPD update pass
  Write album C ──┘
```

## Dismissals

Not every finding is a mistake you want fixed. A dismiss (one row, a page, or every open row of a code) is stored by kind, code and path and **survives later checks**. Restored in place when you change your mind; the export marks dismissed rows. The teaser counts use open findings only — Work through appears when something is still open.

## Button language (every tab)

| Control | Meaning |
| --- | --- |
| Right-hand job button | Read-only check — changes nothing |
| Left-hand openers | Cards / grids — still read-only until Write |
| **Green Write** | The only thing that writes (Cancel beside it) |
| **Amber Undo** | Restore from the journal |

## Next

→ [Findings and codes](Findings-and-Codes) · [Install and use](Install-and-Use) · [Architecture](Architecture)
