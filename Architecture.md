# Architecture

Two parts in one zip. Nothing of the player's own toolchain is required at runtime: the core is a static musl binary; the shell is ordinary Volumio plugin Node.

## Parts

```mermaid
flowchart TB
  subgraph Zip["Release zip"]
    Shell["Node shell<br/>plugin/"]
    CoreA["mpdantic core<br/>arm · armv7 · armv8 · x64"]
  end
  subgraph Player["On the player"]
    Vol["Volumio plugin manager"]
    Unit["systemd: mpdantic.service"]
    Pages["HTTP pages :6218"]
    Data["/data/INTERNAL/mpdantic<br/>prefs · findings · undo journal"]
    Helper["/usr/local/libexec/mpdantic-mount"]
  end
  Vol --> Shell
  Shell --> Unit
  Unit --> CoreA
  CoreA --> Pages
  CoreA --> Data
  CoreA --> Helper
  Helper --> Mounts["/run/mpdantic/mounts<br/>RW mount for one write"]
```

| Part | Role |
| --- | --- |
| **Shell** (`plugin/`) | Volumio lifecycle, settings page, starts/stops the unit, announces the pages, passes language |
| **Core** (`bins/mpdantic`) | Serves pages + API, walks the library, prepares/applies/undos writes, talks to MPD |

## What the install puts outside the plugin tree

| Path | Why |
| --- | --- |
| `mpdantic.service` | Runs as `volumio` with `CAP_DAC_OVERRIDE`, `CAP_CHOWN`, `CAP_FOWNER` so library files can be rewritten whoever owns them; `ProtectSystem` keeps `/usr`, `/etc`, `/boot` read-only |
| `/data/INTERNAL/mpdantic` | Preferences, findings store, undo journal |
| `/etc/sudoers.d/volumio-user-mpdantic` | Only the unit, the mount helper, and Avahi announcement `tee`/`rm` |
| `/usr/local/libexec/mpdantic-mount` | Root-owned helper; mount lives in the core's mount namespace and is released after the write |
| Avahi service file | "MPDantic on \<player\>" |

NAS shares Volumio mounts read-only get a **scoped** CIFS/NFS remount for the write only. Volumio's mounts and MPD's view are not rewritten by that helper.

## Write model (one path for every change)

```
  prepare  →  preview card (before / after)
      ↓
  Write    →  freshness check → write whole → journal under undo/
      ↓
  (optional) Update library → MPD update of waiting folders
      ↓
  Undo     →  restore bytes when nothing else changed them
```

Tag writes go through lofty with an audio integrity check (length + first/last 64 KiB of audio between tags). DSF/DFF are read, not written.

## Output buffer

A separate concern from library repair: the shell (via Volumio's MPD configuration hook) appends `max_output_buffer_size` after the template so the later value wins. Sized as the smallest of heap, RAM, and quadratic-read time bounds — never below Volumio's 80 MiB, never above 1 GiB. On 32-bit Pi userland the plugin often appends nothing and says why.

## Workshop (developers)

| Script | Job |
| --- | --- |
| `scripts/check.sh` | Format, lints, tests, docs, shell and page checks |
| `scripts/ship.sh` | Cross builds |
| `scripts/package.sh` | Release zip + signatures |

Workstation: `mpdantic --run /tmp/mpdantic --music /path/to/music --mpd 127.0.0.1:6600`

Releases are built in GitHub Actions from a tag; `MANIFEST` and `SHA256SUMS` are Ed25519-signed with the evo release key (`keys/release-signing.pub`).

## Next

→ [How it works](How-It-Works) · [Findings and codes](Findings-and-Codes) · [What MPDantic is](What-MPDantic-Is)
