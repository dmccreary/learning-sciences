# TODO

<!-- p5js-v2-audit-2026-09-05 -->
## p5.js 2.x Upgrade: MicroSim Fixes Needed (2026-09-05)

A static scan of this repo's `docs/sims/` MicroSims found **1 sim(s)** using p5.js v1-only APIs that will break if upgraded to p5.js 2.x (the microsim-generator skill's templates now default to p5@2.3.2). Fix these before bumping this repo's MicroSims past p5@1.x.

- [ ] **bloom-poses-gallery** (`docs/sims/bloom-poses-gallery/`)
    - `bloom-poses-gallery.js` uses `preload()`, which p5.js v2 removed entirely — move the loading calls into `async function setup()` and `await` each `load*()` call before `createCanvas()`.

Reference: [p5.js Teachers' Guide to v2 transition](https://p5js.org/tutorials/v2_transition/)

## Vygotsky Story: Open Items (2026-12-04)

File: `docs/stories/vygotsky/index.md`

- [ ] **Regenerate the Panel 1 image** (`panel-01.png`) — the painted sign still reads "Orsha Public Library" in Russian. Use the updated Panel 1 image prompt, which says Gomel.
- [ ] **Soften "most durable findings"** (Epilogue, first paragraph) — the social origin of thought is better described as one of the most influential *ideas*; it is a theory that is hard to test directly.
- [ ] **Verify "died before finishing his masterwork"** (Prologue, and the "Died before finishing his major works" row in the Epilogue table) — *Thought and Language* was published in 1934, and it is not yet confirmed whether the book was complete at his death.
- [ ] **Fix reference 3** — the "Wikipedia: Thought and Language" link redirects to the Lev Vygotsky biography, not an article about the book. Replace or remove it.
