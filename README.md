# HP Modern Studio AltStore source

Add this source in AltStore (Sources tab, +) with:

https://raw.githubusercontent.com/HenryParker37-VIP/hpmodernstudio-source/main/apps.json

| App | Version | Build | Notes |
|---|---|---|---|
| HP AppPort | 0.2.0 | 12 | Hosted runtime for imported guest apps. Prerelease, simulator-validated. New app icon; keep-running fix (build 11) confirmed on iPhone. |
| HPOJI | 0.1.2 | 3 | Hosted from [hpoji-altstore](https://github.com/HenryParker37-VIP/hpoji-altstore/releases). |

## Source archive

HP AppPort is AGPL-3.0. The corresponding source for each HP AppPort IPA is attached to its release as `HPAppPort-runtime-source.zip`. Checksums are in `SHA256SUMS.txt`.

## Updating

Each new app release adds one entry to `versions` in `apps.json` (newest first), with the release's `downloadURL`, `size` and `buildVersion`.
