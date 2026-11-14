# Install and use

## Install

MPDantic is in the Volumio plugin store as a beta; 0.1.8 is the first store release. There are two ways in: the store, or a release zip over SSH. Volumio's plugin page has no install-from-file option.

### From the plugin store (beta)

Volumio's store offers beta versions only to a player in plugin test mode.

1. Open `http://<player>/dev` and, under **Plugins Test Mode**, press **TRUE**.
2. In Volumio: **Plugins > Search Plugins**, find **MPDantic**, open it and press its **Install v... (beta)** button.
3. Switch it on under **Plugins > Installed Plugins**.

Test mode stays on until **FALSE** is pressed on the same page. While it is on, the store offers beta versions of every plugin, not only this one; while it is off, newer MPDantic betas are not offered either.

### From a release zip

For a release that is not in the store yet. It needs SSH.

1. Open `http://<player>/dev` and, under **SSH**, press **ENABLE**.
2. Log in from a terminal on your computer (Windows 10 and 11 have `ssh` in PowerShell): `ssh volumio@<player>`, password `volumio`.
3. Set `V` to the version you want from [Releases](https://github.com/foonerd/mpdantic/releases), then run the lines one at a time:

```
V=0.1.8
cd ~
mkdir mpdantic-$V
wget https://github.com/foonerd/mpdantic/releases/download/v$V/mpdantic-$V.zip
cd mpdantic-$V
miniunzip ../mpdantic-$V.zip
volumio plugin install
```

4. Volumio warns that the plugin is not verified by Volumio and asks whether to install it anyway: answer `y`.
5. Type `exit` to leave SSH, and switch MPDantic on under **Plugins > Installed Plugins**.

Keep the zip outside the folder it is unzipped into, as above: `volumio plugin install` packs that folder and moves every `.zip` in it, so a second zip there breaks the install. The release is signed: `SHA256SUMS` and its signature sit beside the zip on the release page, `MANIFEST` and its signature inside it.

### Moving to a newer version

Volumio does not install over a plugin that is already there. To move from one zip to the next, or from a zip install to the store, uninstall first (**Plugins > Installed Plugins > MPDantic > Uninstall**), then install the new version either way. The data folder `/data/INTERNAL/mpdantic`, with the undo journal, stays (see [Uninstall](#uninstall)).

### What the installer does

The installer checks that the core binary for the player's architecture runs, then lays down the systemd unit, data folder, sudoers entry, and mount helper (see [Architecture](Architecture)).

Architectures in the zip: `arm`, `armv7`, `armv8`, `x64`. The store lists it for `armhf` and `amd64` players.

> Every write is undoable from the Written tab — still, try first on a library you can afford to experiment with.

## Open the pages

- From the plugin **settings** page: open inside Volumio (back arrow) or in a new tab (Close button).
- Directly on the LAN: `http://<player>:6218/` (port configurable on the settings page).
- Bonjour / Avahi: announced as **MPDantic on \<player\>**.

The page is the library as MPD sees it: roots `NAS`, `USB`, `INTERNAL`, one directory at a time. Eight tabs under the folder in hand: **Ignore · CUE sheets · Tags · Playlists · Volumio · Written · System · About**.

```mermaid
flowchart TB
  subgraph roots["Library roots"]
    direction LR
    NAS["NAS"]
    USB["USB"]
    INT["INTERNAL"]
  end

  roots --> folder["One folder in hand"]

  subgraph tabs["Eight tabs on that folder"]
    direction LR
    Ignore
    CUE["CUE sheets"]
    Tags
    Playlists
    Volumio
    Written
    System
    About
  end

  folder --> tabs

  tabs --> check["Check this folder · read-only"]
  check --> findings["Findings"]
  findings --> repair["Repair"]
  repair --> preview["Preview"]

  preview --> write["Write"]
  preview --> cancel["Cancel"]

  write --> done["Library changed · only Write commits"]
  cancel --> check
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
