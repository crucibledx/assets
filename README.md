# @crucibledx/assets

Centralized visual assets for all Crucible products. Single source of truth — edit here, reference everywhere.

## Structure

```
<category>/
  <asset-type>/
    source-file.drawio          ← editable source
    source-file.tape            ← editable source
    fixtures/                   ← test data (for demos)
    light/
      output-file.svg           ← light-theme output (primary)
      output-file.gif           ← light-theme output
    dark/
      output-file.svg           ← dark-theme output (generated)
      output-file.gif           ← dark-theme output
```

### Categories

| Category         | Description                                                                         |
| ---------------- | ----------------------------------------------------------------------------------- |
| `forge/`         | Forge CLI — resource sync for coding harnesses                                      |
| `platform/`      | Forge Skills Starter — resource development and testing                             |
| `ember/`         | Ember — OpenTelemetry for coding agents                                             |
| `crucible/`      | Crucible-wide assets (ecosystem, product phases, etc.)                              |
| `factory-loop/`  | Crucible delivery loop ([factory-loop](https://github.com/crucibledx/factory-loop)) |
| `slack-bridge/`  | Tundish Slack bridge assets                                                         |
| `branding/`      | Logos, wordmarks, icons, color references                                           |

### Asset Types

| Type        | Sources   | Outputs        | Description                                                         |
|-------------|-----------|----------------|---------------------------------------------------------------------|
| `diagrams/` | `.drawio` | `.svg`, `.png` | Architecture, flow, and system diagrams                             |
| `demos/`    | `.tape`   | `.gif`         | Terminal recordings via [VHS](https://github.com/charmbracelet/vhs) |

### Theme Folders

All diagram and demo outputs live in `light/` and `dark/` subfolders. Light variants are the primary source — dark SVGs are **generated** from them (see below).

## Referencing Assets

From other repos, use raw GitHub URLs:

```markdown
![diagram](https://github.com/crucibledx/assets/raw/main/platform/diagrams/light/platform-flow.svg)
```

For dark/light theme switching in GitHub READMEs, use `<picture>`:

```html

<picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/crucibledx/assets/raw/main/platform/diagrams/dark/platform-flow.svg">
    <img alt="Platform Flow" src="https://github.com/crucibledx/assets/raw/main/platform/diagrams/light/platform-flow.svg">
</picture>
```

For diagram SVGs on sites with built-in CSS inversion (like the Crucible website), reference `light/` only — the site handles their dark mode via CSS `filter: invert(1) hue-rotate(180deg)`.

For immutable references, use a tag:

```markdown
![diagram](https://github.com/crucibledx/assets/raw/v1/platform/diagrams/platform-flow.svg)
```

### Linking a diagram from an unmerged assets PR

A `main` URL returns 404 until the assets PR that adds the file merges, so a docs PR in another repo that links it
fails its link check. Until then, pin the URL to the assets PR's head commit, using the full 40-character SHA:

```markdown
![diagram](https://github.com/crucibledx/assets/raw/<sha>/platform/diagrams/light/platform-flow.svg)
```

Get the SHA with `gh pr view <n> --repo crucibledx/assets --json headRefOid -q .headRefOid`. If the assets PR gets
new commits, update the SHA, or the other repo shows the older version.

| Assets PR | Link with | Why |
|-----------|-----------|-----|
| Open | `raw/<sha>/...` | `main` returns 404 until it merges |
| Merged | `raw/main/...` | Follows later fixes to the diagram |
| Merged, and the page must not change | `raw/<sha>/...` or `raw/<tag>/...` | Pinned to that version |

A pinned SHA keeps working after the assets PR merges and its branch is deleted, because GitHub keeps the PR's
commits. It never picks up later fixes, though, so switch it to `main` in a follow-up once the assets PR merges,
unless that page should stay pinned.

Use the `github.com/crucibledx/assets/raw/...` form, not `raw.githubusercontent.com`, for both. For files in Git LFS
(GIF, PNG, JPG, JPEG, WebP, MP4), `raw.githubusercontent.com` returns the LFS pointer text instead of the file.

## Versioning

Simple incrementing tags (`v1`, `v2`, `v3`, ...) — no semver, no changelog. Git log is the changelog.

```bash
git tag v1
git push origin main --tags
```

Tags exist primarily for **immutable reference URLs** in other repos.

## Exporting Assets

All generation scripts work from the main clone or any Git worktree, including checkouts under `.worktrees/` or another hidden parent directory. They skip hidden directories inside the checkout, such as `.git/` and `.github/`. Run `scripts/test-worktrees.sh` to exercise discovery and `--changed` selection in a temporary repository without external tools.

### Demos (terminal recordings)

Use the generation script — it handles `{{THEME}}`/`{{VARIANT}}` placeholders and places GIFs into theme subfolders automatically:

```bash
scripts/generate-demos.sh                                      # all tapes, both themes
scripts/generate-demos.sh forge                                 # forge category only
scripts/generate-demos.sh --dark forge/demos/01-set-and-forget.tape  # single tape, dark only
scripts/generate-demos.sh --changed                             # only changed .tape files
```

### Diagrams

**Step 1 — Export light SVGs from draw.io:**

Use the script for batch export:

```bash
scripts/export-diagrams.sh                                      # all diagrams
scripts/export-diagrams.sh platform                             # platform category only
scripts/export-diagrams.sh platform/diagrams/flow.drawio        # single file
scripts/export-diagrams.sh --format png --scale 2               # PNG at 2x
```

Or export manually through draw.io desktop:

1. Open the `.drawio` file in draw.io desktop
2. **File → Export As → SVG**
3. Settings:
    - **Zoom**: 300% (for sharper output)
    - **Appearance**: `Light` — **always export light only**
    - **Include a copy of my diagram**: ❌ uncheck (keeps the file clean)
    - **Embed Images**: ❌ uncheck
    - **Embed Fonts**: ❌ uncheck (smaller output size)
4. Save to the `light/` folder (e.g., `platform/diagrams/light/flow.svg`)

**Step 2 — Optimize light SVGs:**

```bash
scripts/optimize-svgs.sh --changed
```

**Step 3 — Generate dark variants:**

Dark SVGs are generated programmatically from light SVGs by injecting `filter: invert(1) hue-rotate(180deg)` — the same transform used by the Crucible website CSS. Never export dark theme from draw.io (it looks ugly).

```bash
scripts/generate-dark-svgs.sh                                   # all light SVGs → dark/
scripts/generate-dark-svgs.sh platform                          # platform category only
scripts/generate-dark-svgs.sh platform/diagrams/light/flow.svg  # single file
```

### SVG Optimization

Use **SVGO 4.1.0** with `scripts/svgo.config.mjs`, matching assetkit's multipass configuration (`minifyStyles` disabled and `removeScripts` enabled). The shared wrapper preserves meaningful whitespace around inline HTML in `foreignObject` during both optimization and dark generation. To avoid corrupting private-use glyphs, inputs containing U+F0000–U+F0003 or equivalent numeric character references are rejected before any output is written. The recommended pipeline is **optimize light → generate dark → optimize all**; dark generation also accepts hexadecimal, RGB, presentation-attribute, and inline-style white backgrounds, so either optimization order produces the same result. Finish with:

```bash
scripts/optimize-svgs.sh                                        # all SVGs
scripts/optimize-svgs.sh forge                                  # forge category only
scripts/optimize-svgs.sh forge/diagrams/dark/flow.svg           # single file
scripts/optimize-svgs.sh --dry-run                              # preview savings
scripts/optimize-svgs.sh --changed                              # only changed .svg files
```

Run `scripts/test-svg-pipeline.sh` to verify repeat-pass idempotence, inline HTML whitespace preservation, root-background scoping, and identical output from both dark-generation orders.

## Adding Assets

**Convention over configuration** — just drop your source file in the right place:

1. Pick the category (`forge/`, `platform/`, `ember/`, `crucible/`, `factory-loop/`, `slack-bridge/`, `branding/`)
2. Pick the asset type (`diagrams/`, `demos/`)
3. Drop the source file (`.drawio`, `.tape`)
4. Export/generate light outputs (script or manual, see above)
5. Optimize light SVGs
6. Generate dark SVG variants
7. Optimize all SVGs: `scripts/optimize-svgs.sh --changed`
8. Commit both source and outputs

## Git LFS

Heavy binary outputs (`.gif`, `.png`, `.jpg`, `.jpeg`, `.webp`, `.mp4`) are tracked via Git LFS. This is configured in `.gitattributes` and works transparently — just commit as usual.

## Prerequisites

- [draw.io desktop](https://github.com/jgraph/drawio-desktop/releases) — for diagram exports
- [VHS](https://github.com/charmbracelet/vhs) — for demo GIF generation (`brew install charmbracelet/tap/vhs`)
- [SVGO](https://github.com/svg/svgo) 4.1.0 — for SVG optimization (used via `bunx svgo@4.1.0`; no global install needed)
- [Git LFS](https://git-lfs.github.com/) — for large file storage (`brew install git-lfs`)

## License

[MIT](LICENSE)
