# Constitution — artcraft-cli-homebrew-tap

Governing principles for every change in this repository. Amendments require a
new entry in `specs/changes/`.

## 1. Spec-driven workflow

- No implementation starts without a plan under `specs/changes/<NNN>--<slug>/plan.md`.
- Each change gets its own numbered directory; completed changes are never edited
  retroactively — corrections go into a new change directory.
- This constitution lives in `specs/constitution.md` and outranks any plan.

## 2. Generated, not hand-edited

- `Formula/*.rb` files are build artifacts produced by `script/update.py` from
  `apps.json` + a template. Never edit a formula by hand; fix the generator,
  then regenerate.
- The `## Available CLIs` table in `README.md`, between the
  `generated:available-clis:start` / `:end` markers, is likewise a generated
  artifact of `script/update.py`. Never hand-edit inside the markers; fix the
  generator (or `apps.json` `readme` metadata), then regenerate. Prose outside
  the markers stays hand-edited.
- The update script must be idempotent: re-running it on unchanged upstream
  releases produces zero diffs.

## 3. Version lockstep (fail closed)

- A formula's `version` must equal the app release version embedded in the
  release asset filename (`<app>-cli-<ver>-macos-universal.zip`), which is the
  single source of truth; the Linux tarball (`<app>-<ver>-linux-x86_64.tar.gz`,
  no `-cli` infix) must carry the same version. The git tag (`v<ver>`) is
  advisory.
- If tag and asset version disagree, if the expected asset is missing, or if the
  sha256 cannot be obtained from the release's `SHA256SUMS.txt`, the script
  fails loudly for that app and leaves the existing formula untouched. It must
  never guess, fall back to partial data, or publish a broken formula.
- Checksums come only from the upstream `SHA256SUMS.txt`; the script does not
  compute checksums itself.

## 4. Integrity gates

- A change is done only when `brew audit --strict --formula Formula/<changed>.rb`
  passes and an install smoke test (`brew install ./Formula/<changed>.rb` +
  `<bin> --version`) succeeds.
- CI must reproduce the generation step and fail if committed formulas — or the
  README's generated region — drift from what the generator would produce.

## 5. Upstream respect

- Only apps that ship the tracked release assets for every supported platform
  (macOS + Linux x86_64) are tracked. New apps are added by appending to
  `apps.json` — never by special-casing in the generator.
- Apps that stop publishing the expected asset are reported, not silently
  dropped: their last-known-good formula stays pinned until a human decides.

## 6. Scope discipline

- This tap installs CLIs only. App GUIs (DMGs) and other platforms are out of
  scope.
- Keep formulas minimal: binary into `bin`, docs into `doc`, and **every license
  text the upstream NOTICE requires** (LICENSE-MIT, LICENSE-APACHE, NOTICE, and
  embedded-font license texts) into `doc/licenses`. No patches, no compilation,
  no bottle logic beyond the default. Docs and license texts come from the macOS
  asset; Linux tarballs carry them under `share/doc/<app>/` when present, and
  the Linux install mirrors that payload into the same `doc/` layout.
- The `license` DSL must reflect the NOTICE shipped inside the release asset
  (currently "MIT or Apache-2.0, at your option" → `license any_of:`). If a
  future NOTICE changes terms, that is a human-reviewed formula/template change,
  never an automated one.

## 7. Automation safety

- CI automation may commit and push only mechanical generator output (formula
  regeneration and the regenerated README `## Available CLIs` table). Any
  behavioral change to the generator, template, `apps.json` (including its
  `readme` metadata), or the markers/row shape requires a reviewed pull request.
- The README generation must fail closed: markers missing or malformed → no
  write; any app failing → no README rewrite, so the table can never advertise
  a version without a matching formula.
