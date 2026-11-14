# Findings and codes

Every check speaks in **codes**: short, stable, language-independent. The page translates the sentence; the code stays so issues and exports stay greppable.

```
  check walk ──► findings store (jsonl) ──► Work through view
                         │
                         ├── filter by code
                         ├── dismiss (survives re-check)
                         └── re-check one folder after write / undo
```

## CUE sheets — `C01` … `C14`

Checked as MPD reads sheets (six commands, FILE types, index rules).

| Code | Meaning | Typical repair |
| --- | --- | --- |
| **C01** | FILE type MPD does not take | Rewrite type (`WAVE` / `FLAC` / `MP3` / `AIFF`) |
| **C02** | FILE not beside the sheet | Rewrite name to the file that is there (case / suffix) |
| **C03** | FILE there but no decoder claims it | Said; the file is the matter |
| **C04** | FILE is a foreign path | Rewrite to the file beside the sheet |
| **C05** | FILE name not quoted | Quotes |
| **C06** | Byte-order mark | Remove mark |
| **C07** | Not UTF-8 | Re-encode to UTF-8 |
| **C08** | An INDEX MPD cannot use | By hand |
| **C09** | No track, or a track with no file | By hand |
| **C10** | Several FILE entries | Note (Volumio browse shows the first file's tracks) |
| **C11** | Two sheets name the same FILE | Offer to remove a sheet |
| **C12** | A sheet beside split tracks | User chooses which form to keep |
| **C13** | Sheet too large to read | Said |
| **C14** | An INDEX beyond the file's length | Said |

## Tags — `T01` … `T12`

What MPD would get for the fields the Albums view depends on.

| Code | Meaning | Why it hurts |
| --- | --- | --- |
| **T01** | No title, artist or album as MPD reads them | Lands under unknowns |
| **T02** | Album artist where MPD does not read it | Compilations split per track artist |
| **T03** | Date where MPD does not read it, or not a year first | No year on the album |
| **T04** | Track number missing or not a number | Order falls to the file name |
| **T05** | Disc number missing where the folder looks like a disc | Discs merge or split |
| **T06** | A folder that shows as several albums | The big one — agreement repair |
| **T07** | UTF-8 read as Latin-1 | Mangled names |
| **T08** | ID3v1 only | Thirty bytes of Latin-1 |
| **T09** | A tag given twice | Ambiguous client display |
| **T10** | Placeholder, empty value, or value with a line break | Noise in the views |
| **T11** | Embedded cue sheet beside an external one | Album indexed twice |
| **T12** | Not read | Said, not guessed |

## Playlists — `P01` … `P09`

m3u / m3u8 / pls / xspf as MPD's `load` resolves them.

| Code | Meaning | Typical repair |
| --- | --- | --- |
| **P01** | Entry not found where MPD looks | Rebase by longest path tail under the folder |
| **P02** | Foreign path | Rebase |
| **P03** | Entry no decoder claims | Said |
| **P04** | Byte-order mark | Remove |
| **P05** | Not UTF-8 | Re-encode |
| **P06** | A PLS MPD rejects | Write `[playlist]` + `NumberOfEntries` |
| **P07** | m3u8 or xspf (Volumio never plays) | Write a sibling `.m3u` |
| **P08** | No entry | Said |
| **P09** | Not read | Said |

Streams (`http://`, `https://`) are noted, not findings.

## Working the list

```mermaid
flowchart TD
  A[Teaser: open counts by code] --> B{Work through}
  B --> C[Folders paged]
  B --> D[Code chip → table of findings]
  D --> E[Open folder / Repair]
  D --> F[Dismiss one · page · all of code]
  E --> G[Preview → Write]
  G --> H[Folder re-checked · store follows]
  F --> I[(dismissed.json survives scans)]
```

Export is plain text in the page language, one finding per line. Only Close or the browser's back leaves the view (with a confirm while a preview is open).

## Next

→ [How it works](How-It-Works) · [Install and use](Install-and-Use)
