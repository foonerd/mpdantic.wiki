# Install and use

## Install

1. Take the latest release zip from [Releases](https://github.com/foonerd/mpdantic/releases) (signed; `SHA256SUMS` and signatures beside the zip).
2. In Volumio: **Plugins → Install from file** (or the equivalent on your image) and choose the zip.
3. The installer checks that the core binary for the player's architecture runs, then lays down the systemd unit, data folder, sudoers entry, and mount helper (see [Architecture](Architecture)).

Architectures in the zip: `arm`, `armv7`, `armv8`, `x64`.

> Every write is undoable from the Written tab — still, try first on a library you can afford to experiment with.

## Open the pages

- From the plugin **settings** page: open inside Volumio (back arrow) or in a new tab (Close button).
- Directly on the LAN: `http://<player>:6218/` (port configurable on the settings page).
- Bonjour / Avahi: announced as **MPDantic on \<player\>**.

The page is the library as MPD sees it: roots `NAS`, `USB`, `INTERNAL`, one directory at a time. Eight tabs under the folder in hand: **Ignore · CUE sheets · Tags · Playlists · Volumio · Written · System · About**.

```
  ┌─────────────────────────────────────────────────────────┐
  │  NAS / Jazz / Kind of Blue                              │
  ├──────────┬──────┬──────┬──────────┬────────┬────────────┤
  │ Ignore   │ CUE  │ Tags │ Playlists│ …      │ About      │
  ├──────────┴──────┴──────┴──────────┴────────┴────────────┤
  │  [ Check this folder ]                    (read-only)   │
  │                                                         │
  │  findings…  →  Repair  →  Preview  →  [ Write ] [Cancel]│
  └─────────────────────────────────────────────────────────┘
```

## A first session that teaches the product

1. Open a folder you know is messy (or a small test album).
2. Run **Ignore** — accept a few suggested lines for NAS junk if they make sense; Preview → Write.
3. Run **CUE sheets** or **Tags** — open **Work through** if the teaser shows open codes.
4. On one finding, open Repair, leave the ticks you want, Preview, Write.
5. Press **Update library** once when you are ready for MPD (and Volumio's album rebuild) to catch up.
6. On **Written**, confirm the batch is listed; Undo once if you want to see the journal reverse it.

## Languages

Eleven languages on the management pages (English, German, Spanish, French, Italian, Japanese, Dutch, Polish, Portuguese, Russian, Chinese). The shell passes Volumio's language to the core; `?lang=de` forces one for a look. The System tab's player report stays English on purpose for issue pastes. Finding **codes** stay as codes in every language.

## Reporting issues

Use the GitHub issues form with the block from the **System** tab (player, memory, Volumio / MPD versions, library size, shares by type, buffer bounds, optional album-query measure). No share paths or credentials leave the player in that block.

## Uninstall

The uninstaller removes the unit, sudoers entry, mount helper and announcement. The data folder `/data/INTERNAL/mpdantic` stays so undos remain possible if you reinstall.

## Next

→ [How it works](How-It-Works) · [Architecture](Architecture) · [Findings and codes](Findings-and-Codes)
