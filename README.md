# ArtCraft CLI Homebrew Tap

Homebrew tap for the command-line interfaces of the [ArtCraft](https://github.com/storytold) Crafting Apps.

Works on **macOS** (Apple Silicon & Intel) and **Linux** (x86_64, e.g. via
[Homebrew on Linux](https://docs.brew.sh/Homebrew-on-Linux)).

Every formula tracks the app's upstream GitHub release **one-to-one**: the installed
CLI version always matches the app release version (e.g. `deckcraft-cli` 0.11.1 comes
from `storytold/deckcraft` tag `v0.11.1`).

## Install

```sh
brew tap 01Joseph-Hwang10/artcraft
brew install 01Joseph-Hwang10/artcraft/deckcraft-cli
```

Or install directly (tap is added automatically):

```sh
brew install 01Joseph-Hwang10/artcraft/figcraft-cli
```

## Upgrade

```sh
brew update
brew upgrade
```

Or upgrade a single CLI:

```sh
brew upgrade 01Joseph-Hwang10/artcraft/deckcraft-cli
```

Because every formula is generated in lockstep with the upstream release (the
version comes from the release asset filename), `brew upgrade` always lands the
CLI on the exact version of the latest app release — never a stale or
mismatched build.

## Available CLIs

<!-- generated:available-clis:start -->
| Formula | App | Latest |
|---|---|---|
| `figcraft-cli` | [FigCraft](https://github.com/storytold/figcraft) — interface design & prototyping | 0.21.0 |
| `deckcraft-cli` | [DeckCraft](https://github.com/storytold/deckcraft) — presentations & slideshows | 0.20.0 |
| `photocraft-cli` | [PhotoCraft](https://github.com/storytold/photocraft) — photo editor | 0.24.6 |
| `pdfcraft-cli` | [PdfCraft](https://github.com/storytold/pdfcraft) — PDF reader & editor | 0.23.2 |
| `filmcraft-cli` | [FilmCraft](https://github.com/storytold/filmcraft) — nonlinear video editor | 0.21.1 |
| `vectorcraft-cli` | [VectorCraft](https://github.com/storytold/vectorcraft) — vector art tool | 0.27.0 |
| `lightcraft-cli` | [LightCraft](https://github.com/storytold/lightcraft) — non-destructive photo editor | 0.23.0 |
| `designcraft-cli` | [DesignCraft](https://github.com/storytold/designcraft) — page & layout design | 0.23.0 |
| `effectcraft-cli` | [EffectCraft](https://github.com/storytold/effectcraft) — motion graphics & compositing | 0.27.0 |
| `gridcraft-cli` | [GridCraft](https://github.com/storytold/gridcraft) — spreadsheet | 0.20.0 |
| `cadcraft-cli` | [CadCraft](https://github.com/storytold/cadcraft) — CAD & drafting | 0.22.1 |
| `soundcraft-cli` | [SoundCraft](https://github.com/storytold/soundcraft) — audio workstation | 0.21.0 |
| `wordcraft-cli` | [WordCraft](https://github.com/storytold/wordcraft) — word processor | 0.21.0 |
| `anicraft-cli` | [AniCraft](https://github.com/storytold/anicraft) — 2D vector animation | 0.3.0 |
| `texturecraft-cli` | [TextureCraft](https://github.com/storytold/texturecraft) — PBR texture painting | 0.7.4 |
| `materialcraft-cli` | [MaterialCraft](https://github.com/storytold/materialcraft) — PBR material design | 0.5.0 |
| `craft-anything-cli` | [Craft Anything](https://github.com/storytold/craft-anything) — understand & rebuild software | 0.7.0 |
<!-- generated:available-clis:end -->

Verify: `figcraft-cli --version` prints the installed version, matching the
latest upstream release.

## How it works

- `Formula/*.rb` are **generated artifacts** — produced by `script/update.py`
  from `apps.json` + the `storytold/*` GitHub releases. Never edit by hand.
- Versions are derived from the release **asset filename**
  (`<app>-cli-<version>-macos-universal.zip`), which is the source of truth;
  the script fails loudly if the git tag disagrees. Formulas carry a per-platform
  spec: `if OS.mac?` uses the macOS zip, the Linux branch uses
  `<app>-<version>-linux-x86_64.tar.gz` (no `-cli` infix), which must carry the
  same version.
- Checksums are taken from each release's `SHA256SUMS.txt`.
- License compliance: each release is dual-licensed *MIT or Apache-2.0* and
  embeds SIL OFL 1.1 fonts — the formulas redistribute all required license
  texts into `doc/licenses` from the macOS asset (the Linux tarball ships the
  binary only) (see `specs/constitution.md`).
- A scheduled GitHub Action regenerates formulas daily (`workflow_dispatch`
  also available); PRs are checked for drift from generator output.

## Licensing

- This tap's own content (formula generator, CI workflow, generated formula
  files) is dual-licensed **MIT OR Apache-2.0, at your option** — see
  [`LICENSE-MIT`](LICENSE-MIT) and [`LICENSE-APACHE`](LICENSE-APACHE), mirroring
  the licensing of the apps it packages.
- The CLI binaries installed by these formulas are not covered by this
  repository's license; they keep their own upstream terms (MIT or Apache-2.0,
  plus SIL OFL 1.1 for embedded fonts), and every license text is redistributed
  into `doc/licenses` on macOS (the Linux tarball ships the binary only). See
  [`NOTICE.md`](NOTICE.md).

## A note to the ArtCraft Team

> **Hi ArtCraft maintainers!** This tap is an unofficial, community-maintained
> effort to make your CLIs one-command installable on macOS and Linux:
>
> ```sh
> brew install 01Joseph-Hwang10/artcraft/deckcraft-cli
> ```
>
> Every formula is **generated** directly from your official GitHub releases
> (version, URL, and checksum all come from your own release assets), so it
> stays in lockstep with what you publish — no forks, no patches, no mirrors.
>
> **If you're interested, I'd be happy to transfer ownership of this repository
> to the ArtCraft project** (e.g. as `storytold/homebrew-artcraft`), so it can
> become an official upstream tap — see Homebrew's
> [upstream taps](https://docs.brew.sh/How-to-Create-and-Maintain-a-Tap#upstream-taps)
> doc for why that's the recommended arrangement. A GitHub repository transfer
> preserves the history, stars, and existing installs, and old tap URLs keep
> redirecting automatically. Alternatively, I'm glad to keep maintaining it
> independently — whichever serves your users better.
>
> To get in touch: [@01Joseph-Hwang10](https://github.com/01Joseph-Hwang10) —
> open an issue here, ping me on GitHub, or just say the word and I'll transfer
> the repository to the org of your choice.

## Local development

```sh
python3 script/update.py            # regenerate all formulas
python3 script/update.py --check    # CI drift check
brew audit --strict --formula <tap>/<formula>
```

Governance: see [`specs/constitution.md`](specs/constitution.md) and
[`specs/changes/001--initial-implementation/plan.md`](specs/changes/001--initial-implementation/plan.md).
