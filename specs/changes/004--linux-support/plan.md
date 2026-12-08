# Plan: Add Linux support (per-platform formula specs)

Status: implemented
Depends on: 001--initial-implementation (complete), 002--readme-table-automation-and-upgrade-section (complete), 003--add-missing-apps (complete)

## Goal

Let the tap's 17 CLI formulas install on Linux (x86_64) — needed for the
jobrunner VM images (Ubuntu 24.04) that install the CLIs via Homebrew on
Linux. The old `depends_on :macos` constraint blocked that. Upstream releases
already ship `linux-x86_64.tar.gz` assets for every tracked app, so the tap
just needs per-platform specs in the generated formulas.

This is a constitution amendment (§1 mechanism): §5/§6 previously declared
Linux assets out of scope. Approved by the tap owner.

## Upstream verification (fail-closed gates, 2026-12-08)

- Linux assets are named **`<app>-<version>-linux-x86_64.tar.gz`** — note the
  missing `-cli` infix (macOS is `<app>-cli-<version>-macos-universal.zip`).
  An early draft of this change assumed `<app>-cli-…-linux…`; that URL 404s.
- Tarball layout (spot-checked wordcraft 0.20.2, craft-anything 0.6.1): a
  single top-level directory `<app>-<version>-linux-x86_64/` containing only
  `bin/<app>-cli`. No README, no license texts. Homebrew's tar unpack strategy
  strips the top-level directory, so `bin.install "<app>-cli"` works unchanged.
- sha256 verification against each release's `SHA256SUMS.txt`:
  - wordcraft 0.20.2 → `90052c33…39a` (computed == declared) ✓
  - craft-anything 0.6.1 → `83ec0730…704` (computed == declared) ✓
- All 17 `linux-x86_64` URLs verified to exist (generator fail-closed gate +
  HTTP 200 spot-checks).

## 1. Generator (`script/update.py`)

- New `LINUX_ASSET_TMPL` (`{app}-{version}-linux-x86_64.tar.gz`); `fetch_release`
  additionally fail-closes if the Linux asset for the macOS-derived version is
  missing, and extracts both checksums from the release's `SHA256SUMS.txt`
  (checksums are still never computed locally, constitution §3).
- Template changes: `depends_on :macos` dropped; a platform-conditional stable
  spec selects the macOS zip (macOS branch) or the Linux tarball (else branch);
  docs/license installs are wrapped in `if OS.mac?` because the Linux tarball
  ships the binary only (macOS keg contents unchanged, byte-for-byte).
- The explicit `version` line was dropped: Homebrew infers the version from the
  asset URL on both platforms, and `brew audit --strict` flags a declared
  version as redundant. `Version.detect` was verified to infer the identical,
  correct version from both asset naming schemes for all 17 apps, so
  constitution §3's "version derived from the asset filename" holds per
  platform.
- **DSL note:** the initially-planned `on_macos do url/sha256 end` /
  `on_linux do url/sha256 end` shape is rejected by current Homebrew's
  `brew audit --strict` ("`on_macos` cannot include `url`"; `license` must
  precede `on_*` blocks; install methods must use `if OS.mac?`). The generator
  therefore emits the classic class-body `if OS.mac? … else … end` spec, which
  is the audited equivalent and keeps the same semantics (one stable spec per
  platform, macOS asset stays the version source of truth).

## 2. Constitution amendments

- §3: version lockstep now also requires the Linux tarball to carry the same
  version as the macOS asset.
- §5: tracking rule reworded to "ships the tracked release assets for every
  supported platform (macOS + Linux x86_64)".
- §6: Linux no longer out of scope; docs/license texts come from the macOS
  asset (Linux tarball ships the binary only).

## 3. README

Install header and prose now mention Linux (x86_64); "How it works" documents
the Linux asset naming and that docs/licenses come from the macOS asset. The
generated table region is unchanged by this change (versions only move via
upstream releases).

## Validation (all passing)

- `python3 script/update.py --check` → 17 × OK (idempotent; CI drift gate).
- `ruby -c` on all 17 formulas → clean; no `depends_on :macos` remains; every
  formula has exactly one Linux branch.
- `brew audit --strict --formula` on all 17 → exit 0.
- macOS smoke test: `brew upgrade 01joseph-hwang10/artcraft/wordcraft-cli`
  0.18.1 → 0.20.2 with the new formula; `wordcraft-cli --version` → 0.20.2;
  keg contains bin + README + LICENSE-APACHE/NOTICE + OFL font licenses
  (macOS behavior unchanged).
- Linux smoke test: Homebrew 4.6.20 docker image (linux/amd64, Homebrew on
  Linux): `brew install 01joseph-hwang10/artcraft/wordcraft-cli` → resolves the
  `linux-x86_64.tar.gz` spec, installs, formula test block passes, and
  `wordcraft-cli --version` prints 0.20.2 on Ubuntu-based Homebrew.

Non-goals: linux-aarch64/AppImage/deb/rpm assets (jobrunner VMs are x86_64;
aarch64 can be added later following the same generator pattern), Windows
assets, GUI apps.
