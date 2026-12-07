# HP Modern Studio AltStore source (draft, not published)

`apps.json` is a draft of an AltStore source with identifier `com.hpmodernstudio.source`.

**Not published.** AltStore downloads sources anonymously, so the IPAs must live in a public place. This draft points HP AppPort at `https://github.com/HenryParker37-VIP/hpmodernstudio-source/releases/download/v0.2.0-alpha.5/HPAppPort.ipa`, a repo that does not exist yet. Publishing it would also publish the AGPL-3.0 runtime, so the source zip must be published alongside it. The main HP AppPort repo stays private.

Before publishing: create the public repo, upload `HPAppPort.ipa` and `HPAppPort-runtime-source.zip` as release assets, add `icon.png` and `icons/appport.png`, then push `apps.json` to `main`. Each new release adds one entry to `versions` (newest first). Recheck `size` and `downloadURL`.
