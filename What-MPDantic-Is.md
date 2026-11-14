# What MPDantic is

MPDantic is pedantic so you do not have to be.

Volumio's Albums view asks MPD for every song with every tag in one reply. A CUE sheet with a Windows path, a FLAC tagged `ALBUM ARTIST` with a space, a playlist saved on another machine — each of those is quiet failure: tracks purge after update, compilations shatter into one album per artist, playlists load with holes and no message. MPDantic makes those failures visible, then offers a repair you can see before it lands.

## In one sentence

A Volumio 4 plugin that **audits and repairs a music library for MPD**, one folder at a time or the whole tree from a root — work done from its own pages, heavy lifting in a Rust core, lifecycle in a thin Node shell.

## The problem it was built for

```
  Without MPDantic                         With MPDantic
  ─────────────────                        ─────────────
  Empty Albums (buffer too small)   →      Buffer sized to the player
  CUE tracks appear then vanish     →      C02 / C04 found and repaired
  "Various" becomes 12 albums       →      T02 / T06 repaired in one write
  Playlist from the PC does nothing →      P01 / P02 rebased, then Import
  Update walks NAS junk forever     →      .mpdignore lines suggested
```

It is not a general tagger-for-tagging's-sake. It mirrors **MPD's rules** (decoders, CUE parser, tag name maps, playlist `load`) and Volumio's habits (Albums grouping, JSON playlists), then stays out of the way for everything else.

## What it is not

- Not a replacement for Volumio's browser or Glass
- Not a cloud library or ripper
- Not a cure for Volumio's album query itself — the buffer change is a **mitigation**; the cure is a lighter query upstream
- Not a lock on your files: every write is previewed, journaled, and undoable from the Written tab

## Who it is for

Anyone running Volumio 4 with a real library on NAS, USB or INTERNAL — especially large collections where one bad sheet or a missing album artist costs an evening of head-scratching. Driven on an x86 player and a Raspberry Pi 5; shipped for `arm`, `armv7`, `armv8` and `x64`.

## Family

Part of the evo framework on the player (alongside plugins such as Glass and Outcast). The pages are open on the LAN by design, as Volumio's own pages are: a home player on its own network, not a public edge.

## Next

→ [How it works](How-It-Works) · [Install and use](Install-and-Use) · [Architecture](Architecture)
