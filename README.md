# Frag16 other assets

Third-party files that [Frag16](https://github.com/TautvydasDerzinskas/Frag16)'s builds need and that no longer have a
dependable public download, or might lose it. Each set is a release of this repository. The
build that fetches them pins each archive by its SHA-256, so a changed file fails the build rather than slip in.

Maps are in a repository of their own, [frag16-maps](https://github.com/TautvydasDerzinskas/frag16-maps).

## Releases

### `zombie-plague-5.0.8`

Zombie Plague 5.0.8 by MeRcyLeZZ and the ZP Dev Team ([plugin thread](https://forums.alliedmods.net/showthread.php?p=636755)),
as published on the [AMXX.pl mirror](https://amxx.pl/topic/91656-zombie-mod-plague-50/), which now asks for a login to
download it. Frag16 Server's build (`apps/server/native/zombie.py`) fetches both archives.

| Asset | What | SHA-256 |
|---|---|---|
| `zp508.zip` | The 5.0.8 release: scripts, configs and language files | `2483b6eb9ac73c3a4e6a7cca6aa02c4530d5091d4a0ca269ffb1516b75fee842` |
| `zp_resources.zip` | Its media pack: models, sounds and sprites | `0a57efaf9159eacca03da3cef17e0cf41dcbceeaf0200cfcf44495f284cd29cf` |

Zombie Plague is free software under the GNU General Public License, version 3 or later, with an exception for linking
with the Half-Life engine and Valve's game libraries. The full terms are in `ZP_ReadMe.txt` inside `zp508.zip`.

### `plugin-sources-2026-12-22`

The source code Frag16 Server builds AMX Mod X, Metamod-P and War3FT from, unchanged, at the revisions Frag16's
`apps/server/native/sources.json` pins with each archive's SHA-256. Unlike the original archives above, Frag16's
`npm run pin:sources` made these from the projects' Git repositories. The release's notes list each archive's origin and
the folders it keeps. Each project keeps its authors' copyright and licence notices.

Never delete a release here: Frag16's builds, older ones too, download from them.
