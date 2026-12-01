# Zensical Migration TODO

Notes from the MkDocs → Zensical migration (fleet rollout). Nothing below was
introduced by the migration; these are pre-existing gaps, documented here
rather than fabricated or silently fixed. This file is auto-excluded from the
build by the `exclude_docs` glob `**/TODO.md`.

## Graphic novel stories: 8 of 9 are unillustrated

Of the 9 `docs/stories/<name>/index.md` graphic-novel pages, only
`stories/papert/` has its actual cover + panel images on disk. The other 8
(`alan-kay`, `ebbinghaus`, `escalante`, `freire`, `montessori`, `skinner`,
`sofia`, `vygotsky`) have full prose and `image:`/panel-image markdown already
written, but the PNG files were never generated.

- This is why `mkdocs build --strict` currently aborts with 83 warnings (all
  "target ... is not found among documentation files", one per missing
  cover/panel). `zensical build -s` passes with "No issues found" — Zensical
  does not flag missing inline-image targets the way MkDocs' strict mode
  does, so build parity between the two tools does not mean this gap is
  closed.
- `escalante/index.md` was also missing the `image:` frontmatter key
  entirely (it only had `og:image:`/`twitter:image:`, which nothing actually
  reads) — fixed to add `image: stories/escalante/cover.png` for consistency
  with the other 8 stories' frontmatter shape, since the override template
  keys off `image:` specifically. The file itself still does not exist on
  disk; this is the same underlying content gap as the other 7, not a new
  one.
- Not fixed, not fabricated: generating the actual cover/panel art for these
  8 stories is real authoring work outside the scope of this migration.

## `glightbox` plugin: silently dropped under Zensical

`plugins: - glightbox` (image zoom-on-click) is configured in `mkdocs.yml`.
Zensical ignores third-party MkDocs plugins entirely, so its JS/CSS bundle
(`assets/javascripts/glightbox.min.js`, `assets/stylesheets/glightbox.min.css`)
is never emitted in the Zensical build, even though Zensical's own renderer
still wraps page images in the plugin's expected
`<a class="glightbox" data-type="image" ...>` markup. Net effect: clicking an
image on the live (Zensical-built) site opens the raw image file directly
instead of a zoom overlay — a real but cosmetic feature loss, not a broken
link or 404.

Per the author's standing call on this plugin-drop class (see
`conversion-plan.md` / `fleet-rollout-status.md` in `zensical-test`), this is
**not a blocker** — flagged here for awareness, not fixed.

## Local-preview-only duplicate `og:image` tag (cosmetic)

Running `mkdocs build`/`mkdocs serve` locally (not the live site) still
double-emits `og:image`/`twitter:image` tags on every page with `image:`
frontmatter, even with `social: {cards: false}` set — a known
`mkdocs-material` 9.5.43 bug where the `social` plugin only checks a global
on/off switch, not the per-page override. The live site is unaffected: it
always builds via `zensical build --clean` in CI, which correctly honors the
per-page override and emits a single clean `og:image`/`twitter:image` pair.
Confirmed empirically on the Zensical build output for the cover, a
MicroSim, and a story page. Not worth chasing a local-only cosmetic fix.
