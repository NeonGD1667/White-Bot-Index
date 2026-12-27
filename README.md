# White Bot Index

A community macro directory and project hub for [White Bot](https://github.com/NeonGD1667/White-Bot).

**Website:** https://neongd1667.github.io/White-Bot-Index/

## Features

- Browse, search and filter community macros.
- Open the original macro file on GitHub or download it.
- Read user documentation for recording, saving, loading, playback, formats, Macro Index and Macro Swapper.
- View the White Bot source repository and useful source locations.
- Read the live project changelog.
- Browse GitHub releases, prereleases and downloadable assets.
- View repository activity and links to issues.

## Macro formats

The index schema advertises the formats supported by White Bot V4:

| ID | Format | Extension | Direction |
|---|---|---|---|
| `gdr` | GDR1 MessagePack | `.gdr` | Export |
| `json` | GDR1 JSON | `.gdr.json` | Export |
| `gdr2` | GDR2 | `.gdr2` | Export |
| `slc2` | SLC2 | `.slc2` | Export |
| `slc3` | SLC3 | `.slc3` | Export |
| `wbr` | White Bot Replay | `.wbr` | Export |
| `hydro` | Hydro | `.hydro` | Export |
| `oxy` | Oxy | `.oxy` | Export |
| `txt` | Plaintext | `.txt` | Import-only / conditional compatibility |
| `xd` | XD | `.xd` | Import only |

Toasty TTR is intentionally not listed: it is not shipped by White Bot.

## Add a macro

1. Put the actual macro file in the folder matching its format under `macros/`.
2. Use the extension listed above. For GDR JSON, use `.gdr.json`.
3. Optionally add metadata to `macros/meta.json`, keyed by the generated ID `<filename-without-extension>-<format-id>`.
4. Push to `main`. GitHub Actions regenerates `index.json`.

Supported optional metadata:

```json
{
  "my-macro-wbr": {
    "author": "YourName",
    "description": "Short description",
    "level_name": "Example Level",
    "level_id": 123456,
    "difficulty": "Extreme Demon",
    "uploader": "YourName"
  }
}
```

Only publish macro files that you have permission to share. Temporary/demo files should not be committed into the format folders.

## Index schema

`index.json` uses schema version 2:

- `project`: repository metadata.
- `supported_formats`: format IDs, names, extensions and import/export direction.
- `count`: number of published macro entries.
- `macros`: published macro metadata and relative file paths.

## Repositories

- [White Bot source](https://github.com/NeonGD1667/White-Bot)
- [White Bot releases](https://github.com/NeonGD1667/White-Bot/releases)
- [White Bot changelog](https://github.com/NeonGD1667/White-Bot/blob/v4/changelog.md)

## License

See [LICENSE](LICENSE).
