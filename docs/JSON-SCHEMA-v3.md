# JociTube library JSON schema (v3)

A file you can share between phones. It carries playlists, projects (a project groups several playlists), and an optional snapshot of the SD card file tree. It does not embed audio. Hex and visual tokens are not part of this file.

**version** is the string `"3"`. Importers must read it and reject or warn on an unknown version.

## Shape

| Field | Type | Required | Notes |
|---|---|---|---|
| `version` | string | yes | `"3"` |
| `exportedAt` | string | no | ISO-8601 timestamp |
| `playlists` | array | yes | May be empty |
| `projects` | array | yes | May be empty |
| `sdCardSnapshot` | object or null | no | A point-in-time tree; not a live mount |

### playlist

| Field | Type | Notes |
|---|---|---|
| `id` | string | Stable on the exporting device |
| `name` | string | |
| `numbered` | boolean | Optional prefix on export / card names |
| `scheme` | string | `"dash"` (`01-`), `"under"` (`01_`), or `"space"` (`01 `) |
| `tracks` | array | Ordered. Each item: `id`, `title`, `file` (basename only) |

### project

| Field | Type | Notes |
|---|---|---|
| `id` | string | |
| `name` | string | |
| `playlistIds` | string array | IDs of playlists in this project, in display order |

### sdCardSnapshot

| Field | Type | Notes |
|---|---|---|
| `filesystem` | string | e.g. `"FAT32"` |
| `totalBytes` | number | Capacity |
| `freeBytes` | number | Free space at export time |
| `tree` | array | `{ "path": "/JociTube/StarGurus/", "files": ["01-….mp3"] }` |

## Conflicts and missing files

- **Merge:** keep lists that only exist on this phone. If a playlist `id` or `name` already exists, show the clash (for example different track counts) and let the user keep, replace that list, or skip it. Do not overwrite silently.
- **Replace:** this phone’s playlists and projects are replaced by the file. Downloads already on the phone are not deleted.
- **Missing files:** if a track’s `file` is not in My files, list it in the import preview. Do not try to download it as part of import.

## Example

```json
{
  "version": "3",
  "exportedAt": "2026-11-27T13:15:00-05:00",
  "playlists": [
    {
      "id": "sg",
      "name": "StarGurus",
      "numbered": true,
      "scheme": "dash",
      "tracks": [
        { "id": "jazz", "title": "Example: Late Night Jazz Mix", "file": "Late Night Jazz Mix.mp3" },
        { "id": "rain", "title": "Example: Rain sounds for sleep", "file": "Rain sounds for sleep.mp3" }
      ]
    }
  ],
  "projects": [
    { "id": "cairo", "name": "Cairo study kit", "playlistIds": ["sg", "qm"] }
  ],
  "sdCardSnapshot": {
    "filesystem": "FAT32",
    "totalBytes": 16000000000,
    "freeBytes": 5400000000,
    "tree": [
      {
        "path": "/JociTube/StarGurus/",
        "files": ["01-Late-Night-Jazz-Mix.mp3", "02-Rain-sounds-for-sleep.mp3"]
      }
    ]
  }
}
```
