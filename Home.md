# Welcome to the MPDantic wiki!

**Pedantic about your library, so MPD does not choke on it.**

MPDantic is a Volumio 4 plugin that walks your music the way MPD would, finds what would break the Albums view or a playlist load, and repairs it — with a preview, one Write, and an undo for every change.

```
   library on disk          MPDantic                 MPD / Volumio
   ───────────────          ────────                 ─────────────
   .cue with wrong FILE  →  audit → repair card  →  tracks that stay
   tags MPD cannot read  →  findings → editor    →  one album, not fifty
   playlist from Windows →  rebase → import      →  Playlists that play
   NAS junk folders      →  .mpdignore lines     →  update that finishes
```

## The product story in one picture

```mermaid
flowchart LR
  subgraph Library["Your library"]
    A[Folders · CUE · tags · playlists]
  end
  subgraph Core["MPDantic core (Rust)"]
    B[Scan]
    C[Findings]
    D[Preview]
    E[Write + journal]
  end
  subgraph Player["Player"]
    F[MPD update]
    G[Volumio Albums / Playlists]
  end
  A --> B --> C --> D --> E --> F --> G
  E -.->|Undo| A
```

Audit first. Repair only what you tick. Tell MPD once. Undo if you change your mind.

## Start here

| Page | What you get |
| --- | --- |
| [What MPDantic is](What-MPDantic-Is) | Why it exists, what it fixes, what it deliberately does not |
| [How it works](How-It-Works) | Scan → findings → repair → update library → dismissals |
| [Install and use](Install-and-Use) | From the plugin store or a release zip to the pages on port 6218 |
| [Architecture](Architecture) | Rust core + Node shell, mounts, journal, security shape |
| [Findings and codes](Findings-and-Codes) | C01–C14, T01–T12, P01–P09 — what each means |

## What it touches

- **Output buffer** — sizes MPD's reply buffer to the player's memory so large album lists do not empty the view
- **`.mpdignore`** — suggestions drawn from what is on the share, written with a preview
- **CUE sheets** — checked as MPD reads them; repaired in place where the text allows
- **Tags** — what MPD actually maps into the Albums view; editor, MusicBrainz, organise, rename
- **Playlists** — rebased to the player's paths; imported as Volumio's own lists
- **Written** — every write undoable from one tab

Latest release: [v0.1.8](https://github.com/foonerd/mpdantic/releases/tag/v0.1.8) · Source: [foonerd/mpdantic](https://github.com/foonerd/mpdantic) · Issues welcome with the player report from the System tab.
