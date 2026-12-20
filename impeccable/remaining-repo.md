# Impeccable: completeness sweep of the remaining repository

Source: https://github.com/pbakaus/impeccable (Apache License 2.0, Paul Bakaus), commit 28f5b646621cecfd9b632d0064ca1f1bd9cb5076 (2026-12-19). This file covers everything not assigned to the other four extractors (antipatterns.json and the detector check code in crates/core/src/checks and crates/foundation; skill/SKILL.src.md; skill/reference/; skill/agents/*.md; skill/scripts/command-metadata.json; README.md, PRODUCT.md, DESIGN.md and AGENTS.md at the root). Nothing in the repository was run except `git`. Paraphrase is the default; short quotations are attributed to Impeccable.

## Step 1: Inventory

`git ls-files` lists 5,300 tracked files. Each is classified as design-content (states design rules, heuristics, thresholds, review criteria, user-facing guidance, copy rules or principles), generated-copy (skill content generated for another harness), tests-fixtures, code-or-build, or assigned-elsewhere (the other extractors' files).

Classification rules: files under a harness dot-folder's `skills/` directory, `workspace/`, and the `skills/` and `agents/` folders of `plugin/`, `cursor-plugin/` and `.github/` are generated-copy. Paths under `tests/`, any `/tests/` folder, `tests.rs` / `*_tests.rs`, `*.test.*`, `*.eval.mjs`, `golden/` and `fixtures/` are tests-fixtures. Hook manifests, plugin manifests and settings in the dot-folders count as code-or-build.

| Folder | design-content | generated-copy | tests-fixtures | code-or-build | assigned-elsewhere | Total |
|---|---|---|---|---|---|---|
| `(root)` | 3 | 0 | 0 | 12 | 4 | 19 |
| `.agent` | 0 | 62 | 0 | 0 | 0 | 62 |
| `.agents` | 0 | 68 | 0 | 1 | 0 | 69 |
| `.cargo` | 0 | 0 | 0 | 1 | 0 | 1 |
| `.claude` | 0 | 62 | 0 | 6 | 0 | 68 |
| `.claude-plugin` | 0 | 0 | 0 | 2 | 0 | 2 |
| `.codex` | 0 | 0 | 0 | 1 | 0 | 1 |
| `.config` | 0 | 0 | 0 | 1 | 0 | 1 |
| `.cursor` | 0 | 62 | 0 | 6 | 0 | 68 |
| `.cursor-plugin` | 0 | 0 | 0 | 1 | 0 | 1 |
| `.devin` | 0 | 62 | 0 | 0 | 0 | 62 |
| `.dsh` | 0 | 62 | 0 | 0 | 0 | 62 |
| `.gemini` | 0 | 62 | 0 | 1 | 0 | 63 |
| `.github` | 0 | 67 | 0 | 13 | 0 | 80 |
| `.hermes` | 0 | 62 | 0 | 2 | 0 | 64 |
| `.impeccable` | 3 | 0 | 0 | 1 | 0 | 4 |
| `.kiro` | 0 | 62 | 0 | 0 | 0 | 62 |
| `.omp` | 0 | 62 | 0 | 0 | 0 | 62 |
| `.opencode` | 0 | 62 | 0 | 1 | 0 | 63 |
| `.pi` | 0 | 62 | 0 | 0 | 0 | 62 |
| `.qoder` | 0 | 62 | 0 | 0 | 0 | 62 |
| `.rovodev` | 0 | 62 | 0 | 0 | 0 | 62 |
| `.trae` | 0 | 62 | 0 | 0 | 0 | 62 |
| `.trae-cn` | 0 | 62 | 0 | 0 | 0 | 62 |
| `.veto` | 0 | 62 | 0 | 0 | 0 | 62 |
| `.vibe` | 0 | 62 | 0 | 0 | 0 | 62 |
| `browser-bundle` | 2 | 0 | 0 | 11 | 0 | 13 |
| `cli` | 0 | 0 | 0 | 7 | 0 | 7 |
| `crates` | 36 | 0 | 240 | 399 | 48 | 723 |
| `cursor-plugin` | 1 | 67 | 0 | 4 | 0 | 72 |
| `demos` | 2 | 0 | 0 | 4 | 0 | 6 |
| `docs` | 13 | 0 | 0 | 15 | 0 | 28 |
| `extension` | 29 | 0 | 0 | 61 | 0 | 90 |
| `plugin` | 0 | 67 | 0 | 2 | 0 | 69 |
| `scripts` | 0 | 0 | 0 | 59 | 0 | 59 |
| `skill` | 2 | 0 | 0 | 12 | 51 | 65 |
| `tests` | 0 | 0 | 2826 | 0 | 0 | 2826 |
| `ui` | 2 | 0 | 3 | 25 | 0 | 30 |
| `vscode` | 1 | 0 | 0 | 1 | 0 | 2 |
| `workspace` | 0 | 62 | 0 | 0 | 0 | 62 |
| **All** | 94 | 1385 | 3069 | 649 | 103 | 5300 |

Notes on the counts:
- `crates`: 723 files. 48 are assigned elsewhere (crates/core/src/checks, crates/foundation, antipatterns.json). 36 hold design content. The rest are engine code or tests. Large files (some over 600 KB) were searched, not read line by line; see the crates coverage section.
- `extension/walks/consent-rules.js` (about 720 KB) is a vendored copy of DuckDuckGo autoconsent 18.9.0 (MPL-2.0). It is listed as design content because its configuration and result states encode the consent-banner handling rules. Its per-platform selectors are described, not itemised.
- `crates/context/src/palette_data.rs` is a catalogue of 128 OKLCH brand palette seeds, with ids up to seed-231 and gaps. Its schema and selection rules are extracted, not each seed.
- `tests/views-eval/run-experiment.mjs` is a protocol for evaluating Impeccable's review views with vision models. It reports Detection%, Localisation%, and paired differences with 95% bootstrap CIs over 2,000 resamples. The repository holds no results, so it is classified as tests-fixtures with no entry.
- There is no tracked `skill/SKILL.md`; only `skill/SKILL.src.md` exists. Every harness copy's SKILL.md is generated from it.

### Generated copies checked against skill/

There are 22 generated skill copies: `.agent`, `.agents`, `.claude`, `.cursor`, `.devin`, `.dsh`, `.gemini`, `.github`, `.hermes`, `.kiro`, `.omp`, `.opencode`, `.pi`, `.qoder`, `.rovodev`, `.trae`, `.trae-cn`, `.veto`, `.vibe`, `plugin`, `cursor-plugin` and `workspace/custom-skills`.

Every copy was diffed against skill/reference and skill/SKILL.src.md. The first pass used `git diff --no-index --stat`; for example, `.claude` showed 44 files changed, 426 insertions and 287 deletions. A second pass normalised the build's mechanical substitutions: it filled the template placeholders, stripped the `<!-- rule:... -->` markers, and removed the harness-only `<claude>`, `<codex>` and `<antigravity>` blocks.

The agent copies (`plugin/agents`, `cursor-plugin/agents`, `.github/agents/*.agent.md` and `.agents/skills/impeccable/agents/*.toml`) were also diffed against skill/agents. They differ only in frontmatter, paths and stripped harness blocks.

Differences that remain after normalisation are the same in every copy. The copies appear to be one revision behind the source:
1. **`reference/new-work-world.md`, design content.** The copies say that with no image generation, cards carry palette chips and facts and challenger art becomes a labeled thumbnail. The source says cards carry an `html` sketch of the person's real page. Extracted as IMP-gencopy-01.
2. **`reference/document.md`, tooling.** The copies lack the step that stamps `.impeccable/design.json`'s fingerprint (`impeccable design-sidecar stamp`).
3. **`reference/hooks.md`, tooling.** The copies lack Pi harness support: the extension, `agent_before_settle`, and `npx impeccable install` then `/reload`.
4. **`SKILL.md` frontmatter, tooling.** The copies carry `version: 4.13.16`, an expanded argument hint and the short description. The source carries a longer `description`, `claude-code-description` and `allowed-tools`.
5. **`reference/degraded/*.md`, process.** These files exist only in the copies. Each is a skill/agents role file with its frontmatter replaced by an inline-fallback preamble. Extracted as IMP-gencopy-02.

### Design-content files (all extracted below)

- `.impeccable/config.json`
- `.impeccable/design.json`
- `.impeccable/surfaces/crates-context-src-question-page-rs.md`
- `CLAUDE.md`
- `NOTICE.md`
- `README.npm.md`
- `browser-bundle/40-overlay.js`
- `browser-bundle/60-offscreen.js`
- `crates/browser/src/consent.rs`
- `crates/browser/src/hover_shift.rs`
- `crates/browser/src/overlays.rs`
- `crates/browser/src/screenshot_contrast.rs`
- `crates/browser/src/validity.rs`
- `crates/cli/src/agent_block.rs`
- `crates/comp-verbs/src/build_phase.rs`
- `crates/comp-verbs/src/comp_diff.rs`
- `crates/comp/src/hero.rs`
- `crates/comp/src/source_pixels.rs`
- `crates/context/src/catalog.rs`
- `crates/context/src/concept_seed.rs`
- `crates/context/src/context_cli.rs`
- `crates/context/src/palette.rs`
- `crates/context/src/palette_data.rs`
- `crates/context/src/question_page.html`
- `crates/context/src/roll_selection.rs`
- `crates/context/src/seed_text.rs`
- `crates/context/src/taste.rs`
- `crates/core/src/browser/element_checks.rs`
- `crates/core/src/browser/field_label.rs`
- `crates/core/src/browser/hidden_mockup.rs`
- `crates/core/src/browser/line_breaks.rs`
- `crates/core/src/browser/page_checks.rs`
- `crates/core/src/browser/painted.rs`
- `crates/core/src/browser/quality.rs`
- `crates/core/src/browser/text_geometry.rs`
- `crates/core/src/browser/text_layers.rs`
- `crates/core/src/browser/visual.rs`
- `crates/core/src/instrument/align.rs`
- `crates/core/src/instrument/optical.rs`
- `crates/distill/src/guards.rs`
- `crates/distill/src/lib.rs`
- `crates/foundations-scan/src/lib.rs`
- `crates/hook/src/hook.rs`
- `crates/hook/src/hook_lib.rs`
- `cursor-plugin/README.md`
- `demos/landing-demo/DESIGN.md`
- `demos/landing-demo/PRODUCT.md`
- `docs/CLI-CONTRACT.md`
- `docs/COMP-FIDELITY.md`
- `docs/COMP-GATE-INTEGRITY.md`
- `docs/NATIVE-CAPTURE.md`
- `docs/PLAN-REVIEW.md`
- `docs/STYLE.md`
- `docs/adr-live-variant-mode.md`
- `docs/comp-fidelity-review-2026-08-17.json`
- `docs/picks/ren-2866-live-bar/a-instrument-strip.html`
- `docs/picks/ren-2866-live-bar/b-field-palette.html`
- `docs/picks/ren-2866-live-bar/base.css`
- `docs/picks/ren-2866-live-bar/base.js`
- `docs/picks/ren-2866-live-bar/c-two-tier-card.html`
- `extension/STORE_LISTING.md`
- `extension/account/live/outbound.js`
- `extension/account/live/pill.js`
- `extension/account/live/sanitize.js`
- `extension/background/service-worker.js`
- `extension/content/align-marks.js`
- `extension/content/align-overlay.js`
- `extension/content/focus-overlay.js`
- `extension/content/heat-overlay.js`
- `extension/content/select.js`
- `extension/popup/popup.html`
- `extension/popup/popup.js`
- `extension/shared/findings-report.js`
- `extension/walks/agent.js`
- `extension/walks/badge.js`
- `extension/walks/consent-rules.js`
- `extension/walks/control.js`
- `extension/walks/guard.js`
- `extension/walks/handoff.js`
- `extension/walks/inspect.js`
- `extension/walks/panel/copy.js`
- `extension/walks/panel/issue-cards.js`
- `extension/walks/panel/issue-words.js`
- `extension/walks/panel/panel.js`
- `extension/walks/redact.js`
- `extension/walks/sight.js`
- `extension/walks/signin.js`
- `extension/walks/toolbar.js`
- `extension/walks/view.js`
- `skill/hermes-plugin/__init__.py`
- `skill/pi-extension/index.js`
- `ui/component-review/DESIGN-stage.md`
- `ui/component-review/README.md`
- `vscode/README.md`

Two entries also cover the generated copies themselves (`reference/new-work-world.md` and `reference/degraded/*.md` in each copy).

# Entries

## `docs/STYLE.md`

Editorial brief for impeccable.design copy (homepage, sub-pages, command editorials, tutorials, READMEs). It governs Impeccable's own marketing and documentation prose, not interface copy, though several principles are general writing rules. Mobile is marked "applies" for platform-agnostic writing principles and "n/a" for Impeccable's own build enforcement.

### The bar

- **IMP-style-01** For every paragraph, be able to point to the sentence that makes it specifically yours; otherwise treat the paragraph as AI by default, even if a human typed it. **Why (Impeccable):** none stated beyond the framing that unattributable prose reads as AI. **Basis:** ai-tell **Mobile:** applies **Grade:** taste

### Principles

- **IMP-style-02** Open with the reader's wrong belief, your strongest claim, or the example; never with "in this guide" or "let's dive in". **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Evidence:** RT-10 (broader: RT-10 front-loads important words on a screen; STYLE applies the same idea to openings, without data) **Grade:** taste
- **IMP-style-03** Take a position someone could disagree with; if the paragraph could be inverted without changing meaning it has no position, so sign your stance. **Why (Impeccable):** an invertible paragraph has no position. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-style-04** Name names and use numbers (real competitors, customers, version numbers, file paths, benchmarks); cut "lightweight" and write "54 KB". **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Values:** example "54 KB" **Grade:** taste
- **IMP-style-05** Lead with verbs, use active voice and the imperative, and cut nominalizations ("the implementation of" becomes "implementing"). **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-style-06** Vary sentence length on purpose (long, long, short). **Why (Impeccable):** "Smooth uniform rhythm is the deepest AI tell." **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-style-07** Let prose carry the argument; use bullets only for parallel options and do not bullet what would be tighter as a sentence. **Why (Impeccable):** paragraphs are for argument. **Basis:** taste **Mobile:** applies **Evidence:** RT-09 (conflicts in emphasis: RT-09's design implication favours bulleted lists for parallel items and scannable formatting; STYLE agrees on parallel items but pushes argument back into prose) **Grade:** taste
- **IMP-style-08** Use plain words, and technical terms only when something specifically rests on them. **Why (Impeccable):** mixing levels lets the technical terms hit harder. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-style-09** Allow ungrammatical fragments for rhythm. **Why (Impeccable):** a fragment is a confidence signal. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-style-10** Respect the reader's competence: write "you might not need an effect", not "developers should consider". **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-style-11** Read it aloud and fix anything you stumble over. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-style-12** Prefer concrete over comprehensive: trade coverage for momentum and leave things out. **Why (Impeccable):** "Coverage is an AI obsession." **Basis:** ai-tell **Mobile:** applies **Evidence:** RT-09 (agrees: concise copy improved measured usability in a controlled 1997 web study) **Grade:** B
- **IMP-style-13** Close by handing off the next move: end on the strongest sentence, give a directive, or just stop; do not summarize. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste

### Denylist (enforced by the build's `validateProse` step)

- **IMP-style-14** Treat the denylist as the editorial brief, enforced: add a rule when you ban a new pattern, remove one when a term has earned a real meaning, and never silently allowlist by working around the regex. **Why (Impeccable):** the list is the brief, enforced. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-style-15** Do not write `load-bearing`; name the specific thing it does. **Why (Impeccable):** almost always vague; the literal sense is rare; one of the engineering words that became AI flavour after leaking into training data around late 2024. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-style-16** Do not write `highest-leverage`; say what specifically pays off. **Why (Impeccable):** vague claim of impact. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-style-17** Do not write `biggest unlock`; describe the actual change. **Why (Impeccable):** marketing-speak. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-style-18** Do not write `reflex defaults`; use "instincts", "first guesses" or "default reaches". **Why (Impeccable):** eval-team jargon that fails in user copy. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-style-19** Do not write `collapses into monoculture`; describe what specifically went wrong (for example "every model picked the same three fonts"). **Why (Impeccable):** eval-paper voice. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-style-20** Do not write `data-driven`; cite the data instead ("Validated against 15 briefs across two models"). **Why (Impeccable):** empty marketing adjective. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-style-21** Do not write `seamless` or `seamlessly`; say what specifically works without friction. **Why (Impeccable):** hollow positive. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-style-22** Do not write `robust` or `robustness`; cite the failure mode handled. **Why (Impeccable):** hollow positive. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-style-23** Do not write `elevate` or `elevates`; use the specific verb (improve, raise, sharpen). **Why (Impeccable):** marketing verb. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-style-24** Do not write `empower` or `empowers`; write "let you" or "make possible". **Why (Impeccable):** marketing verb. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-style-25** Do not write `underscore` or `underscores`; write "show" or "make clear". **Why (Impeccable):** AI tell. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-style-26** Do not write `pivotal`; write "central", "key", or describe the role. **Why (Impeccable):** hollow positive. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-style-27** Do not write `tapestry`; cut it. **Why (Impeccable):** AI scenery noun. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-style-28** Do not write `delve` in any form; write "look at", "explore", or delete the throat-clearing verb. **Why (Impeccable):** "The most-flagged AI tell of all." **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-style-29** Do not open with `in today's …`; start at the actual point. **Why (Impeccable):** generic opener. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-style-30** Do not write `gone are the days`; make the point directly. **Why (Impeccable):** cliché opener. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-style-31** Do not write `whether you're …`; pick one reader and write to them. **Why (Impeccable):** audience-pandering that addresses no one. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-style-32** Do not write `let's dive in`; just start. **Why (Impeccable):** throat-clearing. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-style-33** Do not write `in summary` or `in conclusion`; end on the strongest sentence and trust the reader. **Why (Impeccable):** restates what was just said. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-style-34** Do not write `moreover` or `furthermore`; drop it, use "also", or restructure. **Why (Impeccable):** metronome transition crutch. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-style-35** Do not use the em dash (`—`, `&mdash;`, `&#8212;`, `&#x2014;`); use a comma, colon, semicolon, period or parentheses and pick the relationship. **Why (Impeccable):** decision-avoidance: the writer did not pick a relationship between the clauses. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-style-36** Do not use ` -- ` as an em-dash substitute; use real punctuation. **Why (Impeccable):** worse than the em dash; signals failed cleanup. **Basis:** ai-tell **Mobile:** applies **Grade:** taste

### Patterns the validator can't catch

- **IMP-style-37** Use the negation pivot ("It's not just X, it's Y", "Less about X, more about Y") sparingly and replace most instances with a direct positive claim. **Why (Impeccable):** "now a stronger AI tell than any vocabulary item". **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-style-38** Do not make every list or adjective group exactly three items; vary the count (2, 4, or 1). **Why (Impeccable):** triadic everything is an AI pattern. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-style-39** Avoid the five-paragraph essay shape (intro, three sections, conclusion) on every page; lead with the example, skip the conclusion, let some sections be one sentence. **Why (Impeccable):** none stated beyond listing it as a tell. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-style-40** Break uniform paragraph length with a four-word sentence or a one-line paragraph. **Why (Impeccable):** uniform length is a tell. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-style-41** Avoid synthetic balance: when one option is clearly right, write the recommendation and note real exceptions briefly instead of equal-length pros and cons. **Why (Impeccable):** none stated. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-style-42** Replace hollow confidence ("powerful" without numbers) with a concrete fact. **Why (Impeccable):** none stated. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-style-43** Do not stack hedges ("It might potentially be useful to consider..."). **Why (Impeccable):** each hedge is fine; stacked, they sound trained. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-style-44** Test for interchangeable copy: swap "Impeccable" for a competitor's name, and if nothing becomes false, the copy is generic. **Why (Impeccable):** generic copy is not specific to the product. **Basis:** taste **Mobile:** applies **Grade:** taste

### When in doubt

- **IMP-style-45** Read the paragraph aloud and rewrite if you stumble; cut any sentence that describes nothing specific to this product. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process

## `docs/COMP-FIDELITY.md`

Design and evaluation record for the comp-led build path: how a build is measured against an approved image comp. Almost all of it is process and tooling for the agent; the design content is in the detector rules, the vetoes and the human reviewer's rulings.

### The problem and the change

- **IMP-compfid-01** Make the translation from comp to build mechanical wherever pixels are involved, and keep the model's job to structure, semantics, controls, motion and responsive logic. **Why (Impeccable):** every earlier fidelity check was "the model judging its own reproduction from memory of an image"; growing prose could not argue it into behaviour it cannot perform; code-led builds "look better" only because they have no target to fail against. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-compfid-02** Score a build against its comp on structure (SSIM over blurred grayscale with a small translation search), colour (quantized histogram intersection plus Lab dominant-palette match), detail (high-frequency energy ratio per cell) and bands (horizontal section boundaries), per region, judging `plate` regions mostly on detail and `text` regions on structure. **Why (Impeccable):** detail asks "did the material survive?". **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-compfid-03** Report each region in the reviewer's vocabulary `match` / `drift` / `missing` / `contradicted`, with side-by-side, heatmap and paired region crops at legible scale. **Why (Impeccable):** numbers and crops instead of conviction. **Basis:** tooling **Mobile:** n/a **Values:** calibration on one run: comp vs itself 100%; shifted 12px 87% (match); illustration erased 90% overall but plate region missing at 30%; recoloured to navy 34%; real build 59%; sibling comps of one world 55-59% **Grade:** process
- **IMP-compfid-04** Turn the comp into a measured spec: label it with a 10x10 grid, name regions by grid span with a kind (`plate`, `image`, `texture`, `text`, `control`, `chrome`), and treat anything not in the spec as not existing on the page. **Why (Impeccable):** the spec is the inventory the build codes against. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-compfid-05** Build in phases `comps → spec → plates → hero → sections → motion → responsive → review`, advanced only by the script, with a NEXT line per phase. **Why (Impeccable):** so the prose does not have to carry the procedure. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-compfid-06** Refuse the plates phase until every raster region's plate exists, decodes, is at least 1.5x the region's pixel width, and scores at least 0.4 against the comp crop. **Why (Impeccable):** none stated beyond the gate. **Basis:** tooling **Mobile:** n/a **Values:** 1.5x width; min score 0.4 (raised from earlier) **Grade:** process
- **IMP-compfid-07** Refuse the hero phase until `hero-repro.png` exists and scores at least 0.72 with no region `missing` and at most a third `contradicted`. **Why (Impeccable):** none stated; thresholds "calibrated on two runs and synthetic perturbations" and expected to move with evidence. **Basis:** tooling **Mobile:** n/a **Values:** 0.72; at most 1/3 contradicted **Grade:** process
- **IMP-compfid-08** Allow a gate to be forced only with `--force --reason`, recorded and never silent; the reason must report or quote the user's words, use a downgrade verb and name the comp. **Why (Impeccable):** one session forced two gates by quoting a brief line as user permission. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-compfid-09** Generate each plate from the comp crop with a prompt that removes UI text and chrome and keeps everything else, warn under 50% similarity, and refuse under `--min`. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Values:** warn < 50% **Grade:** process
- **IMP-compfid-10** Choose type faces by measured fingerprint, not by name: rank the 25 nearest of about 3,100 Google Fonts faces (300/400/700, rendered at 48px and 14px cap heights; a crop under 22px cap queries the 14px index), re-render candidates with the region's own text, and below 10px cap size by the box and stop. **Why (Impeccable):** faces chosen by name missed (headline wider and lighter than the comp, footer heavier). **Basis:** tooling **Mobile:** n/a **Values:** ~3,100 faces; 48px and 14px; 22px; 25 candidates; 10px; reported recall 42% top-1 and 72% top-5 at ~30px cap, 52/71 at 14px, fitted on 299 probes **Grade:** process

### Two detector rules

- **IMP-compfid-11** Flag `organic-clip-path`: `clip-path: polygon()` with 10 or more off-grid vertices, or `clip-path: path()` with 3 or more curve segments; let geometric clips (cut corners, diagonals, hexagons, arrows), `circle()` and `inset()` pass. **Why (Impeccable):** builds approximated illustrations such as a torn-paper arch as a 17-vertex clip-path polygon instead of using the produced texture. **Basis:** ai-tell **Mobile:** web-only **Values:** 10+ vertices; 3+ curve segments **Grade:** taste
- **IMP-compfid-12** Flag `buried-raster`: a `url()` layer under a gradient wash whose stops are all at least 0.9 alpha (or opaque) with no blend mode, or a raster background or `<img>` at opacity below 0.15; let tints under 0.9, blends and visible opacities pass. **Why (Impeccable):** produced textures were buried under opaque washes. **Basis:** ai-tell **Mobile:** web-only **Values:** 0.9 alpha; 0.15 opacity **Grade:** taste

### What this does not do

- **IMP-compfid-13** Leave lettering character, ornament and motion to the reviewer; the measurements do not judge them. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-compfid-14** Let the model name the regions on the grid; the gate only refuses to proceed when a named raster region has no plate. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-compfid-15** Treat Operate surfaces (dashboards, editors) as having few or no plates: the spec and diff still apply and the plates gate is trivially satisfied. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process

### Sweep findings that became rules

- **IMP-compfid-16** Refuse a code-drawn region kind (`text`, `control`, `chrome`) whose note names painted material. **Why (Impeccable):** an exploded carburetor and rack drawing were filed as chrome "drawn in code" and then scored missing with no fix available. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-compfid-17** Score a plate that passed the plates gate on placement (present in its box, at its box) at the hero and responsive gates, not on pixel content. **Why (Impeccable):** a generated plate is not the comp's artwork at pixel level, so content scoring called correct plates missing. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-compfid-18** Apply the control ink-box veto only to discrete controls, never to full-width bars. **Why (Impeccable):** it blocked a full-width bar six times on a difference no edit could move. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-compfid-19** Refuse a text, control or chrome region larger than a quarter of the comp unless it is marked `container: true`. **Why (Impeccable):** a spec with seven huge regions gave the hero gate nothing specific to say. **Basis:** process **Mobile:** n/a **Values:** 25% of the comp **Grade:** process
- **IMP-compfid-20** Check text regions against the comp crop for cap height, line count, ink density, line pitch, ink colour, first-line offset and tracking, and strips for height off the first rule row. **Why (Impeccable):** these mechanise the reviewer's most frequent pins (about 40 for font size, weight, line height or wrapping; about 15 for text position; 7 for text colour; 6 for menu height; 1 for letter spacing). **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-compfid-21** Veto invented ink (kickers, dividers, legends, buttons, squares, extra copy the comp does not show) when it covers 4% of the frame or two strongly inked cells over a calm comp area. **Why (Impeccable):** about 25 reviewer pins were hallucinated elements. **Basis:** ai-tell **Mobile:** n/a **Values:** 4% of frame; two cells **Grade:** taste
- **IMP-compfid-22** Treat a region with under 15% of the comp's detail as `missing` before any palette relaxation, and require every region to carry a note. **Why (Impeccable):** 12 pins for footers or menus missing or pushed below the fold. **Basis:** tooling **Mobile:** n/a **Values:** 15% **Grade:** process
- **IMP-compfid-23** Refuse a plate box whose artwork runs off its edge against the page ground. **Why (Impeccable):** 9 pins for shapes cut off, cropped, bleeding into the next element, or clipped. **Basis:** taste **Mobile:** n/a **Grade:** taste
- **IMP-compfid-24** Refuse a plate file that resamples the comp region (structure 95% or more against the raw crop): crops are never allowed. **Why (Impeccable):** the reviewer ruled "crops are never allowed". **Basis:** process **Mobile:** n/a **Values:** 95% **Grade:** process
- **IMP-compfid-25** Snap text and control regions to the largest ink mass in their span. **Why (Impeccable):** a model correctly noted that grid boxes straddling two elements created a structure penalty CSS could not fix. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-compfid-26** Print the readings as an ordered "each one CSS edit" list capped at eight; demote a reading unchanged for three attempts to advisory. **Why (Impeccable):** three readings sat unchanged for 20+ attempts on one sample. **Basis:** process **Mobile:** n/a **Values:** 8 readings; 3 attempts **Grade:** process

### Human review rulings

- **IMP-compfid-27** Accept close-enough icon glyphs, but hold arrows, chevrons, dropdown chrome, and control borders and fills to the comp like text. **Why (Impeccable):** the reviewer's verdict boundary after 230 pins. **Basis:** taste **Mobile:** n/a **Grade:** taste
- **IMP-compfid-28** Ban SVG illustrations in comp-led builds, and use the generated scaffold as a reference, never as the page. **Why (Impeccable):** reviewer pins for "svg instead of asset" and "terrible svg" (about 15); the SVG reflex was what remained on one model. **Basis:** ai-tell **Mobile:** n/a **Grade:** taste
- **IMP-compfid-29** When a build deviates from the comp in a way that is "arguably better" (a colour that fixes contrast, a moved label), let the contract win at the hero; a stated second pass after it may change it. **Why (Impeccable):** by design, the contract wins at the hero. **Basis:** process **Mobile:** n/a **Evidence:** AX-01 (narrower: defers a contrast fix to a later pass rather than ruling it out) **Grade:** process
- **IMP-compfid-30** Treat about 68-73 on comp-diff as the human pass line, with the hero minimum of 0.72 inside it. **Why (Impeccable):** one reviewer's verdicts on 32 builds (4 pass, 1 pass-except-one-bug, 10 unsure, 27 fail) mapped against their scores. **Basis:** tooling **Mobile:** n/a **Values:** 68-73; 0.72 **Grade:** process
- **IMP-compfid-31** Above the hero minimum, let numeric readings (ink colours, letter-spacing, line pitch, strip heights, box positions) advise rather than block, but keep hard vetoes unconditional at any score: a missing region, a contradicted plate or text block, an inline-SVG illustration, a clipped plate, invented ink. **Why (Impeccable):** a build measuring 0.9025 was held open by three colour edits and an 18-attempt hero loop did not converge inside real turn and cost budgets. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-compfid-32** Persist spec escape hatches (`codeDrawn`, `container`, `bleed`) into `spec.json` and announce them as WARN lines. **Why (Impeccable):** an overridden refusal used to vanish from the record. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-compfid-33** Rely on the finish reviewer as the backstop when a model declares completion over open gates. **Why (Impeccable):** every gate that should have fired did fire on one model and every sample ignored it; "compliance, not knowledge or capability". **Basis:** process **Mobile:** n/a **Grade:** process

## `docs/comp-fidelity-review-2026-08-17.json`

Raw record of the human review summarised in COMP-FIDELITY.md: 42 samples, each with a pass/unsure/fail verdict and pin notes, from a click-to-annotate side-by-side page (comp left, build right). Only the rulings that state a rule are extracted.

- **IMP-compreview-01** Fail a build that departs from the approved comp even when its own treatment looks good. **Why (Impeccable):** reviewer note: "improvised bad font and treatment (actually doesn't look bad, but fail because very different as the comp)". **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-compreview-02** Do not add section kickers. **Why (Impeccable):** reviewer note: "section kickers are banned". **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-compreview-03** Never ship an asset that is a crop of the comp. **Why (Impeccable):** reviewer note: "crops are never allowed". **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-compreview-04** Keep a comp element where the comp put it even when another position might make more sense, and let the user decide a move in the next round. **Why (Impeccable):** reviewer note that a repositioned element "arguably could make more sense there, but still violates the contract; the user should decide in the next round". **Basis:** process **Mobile:** n/a **Grade:** process

## `docs/COMP-GATE-INTEGRITY.md`

- **IMP-gate-01** Require both a passing numeric score and the absence of blocking findings; a high overall score, a repeated attempt or an existing plate file does not satisfy a missing-region check. **Why (Impeccable):** they are two independent requirements. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-gate-02** Measure regions at their declared bounds, never enlarging a narrow region to include neighbours; and do not omit regions or shrink bounds to exclude required work. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-gate-03** Do not read `drift` alone as nonblocking; publish raw and effective verdicts separately and label paired images `BLOCKING`, `NONBLOCKING` or `CHECK GATE`. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-gate-04** When capture, spec or plate validation fails before measurement, report no region results and never present the earlier capture as current evidence. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-gate-05** Clear previous evidence on every attempt, commit reports atomically, and keep the gate closed (quarantining files) when cleanup or writes fail. **Why (Impeccable):** removed regions must not leave old crops in a successful comparison. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-gate-06** Never choose an asset to regenerate solely because it has the lowest raw score; stall feedback is context and never clears a finding. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-gate-07** Bind plate receipts to SHA-256 hashes of the asset, measured region and comp, and invalidate them when any changes, including forced waivers. **Why (Impeccable):** an invalid plate must not get an ok receipt merely because its PNG decoded. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-gate-08** Check rendered presence after asset validation, so a plate file hidden in the page does not count as placed. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-gate-09** Accept a `--force --reason` only with a direct quoted downgrade of comp authority immediately attributed to the user; generic delegation, the builder's own claim, or a gate exception is not authorization, and the harness must verify the quote's provenance. **Why (Impeccable):** the quote parser cannot authenticate a quote, and local receipts are not a security boundary against an agent with write access. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-gate-10** Do not treat the regression suite as certifying semantic equivalence of artwork or as justification for relaxing a fidelity threshold. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process

## `docs/NATIVE-CAPTURE.md`

"Native" here means the engine's native HTML capture path, not native mobile apps.

- **IMP-nativecap-01** Block the responsive comparison on a contradicted control region as well as contradicted text; a passing whole-page score cannot excuse it. **Why (Impeccable):** none stated; it depends on the spec declaring that control separately. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-nativecap-02** Never serve the page the comp or approved screenshot it is graded against; refuse the capture on a request for it, a loaded byte copy, or a data URI of either. **Why (Impeccable):** so a page cannot show the comp it is graded against. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-nativecap-03** Refuse a capture where images paint 15% or more of a frame outside the declared raster regions. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Values:** 15% **Grade:** process
- **IMP-nativecap-04** Treat saved screenshots and JSON as audit output, never as a substitute for capture, and do not accept a client response or workspace-authored audit file alone as qualification evidence. **Why (Impeccable):** a capability authenticates callers, not arbitrary responses. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-nativecap-05** Cap raster receipts at one per measured raster region, at most 32 per frame. **Why (Impeccable):** the batch bound the in-process capture already enforces. **Basis:** tooling **Mobile:** n/a **Values:** 32 **Grade:** process
- **IMP-nativecap-06** Add no judge, creative instructions, repair advice or new pass threshold through the capture transport. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-nativecap-07** Capture with software rasterization and no partial raster reuse, let capture-induced CSS transitions finish naturally, and leave authored styles and motion settings intact. **Why (Impeccable):** exact pixel restoration despite GPU tile rounding and a reproduced Chromium antialiasing difference. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-nativecap-08** Measure `::before` and `::after` image backgrounds, count hidden or covered copies only for the pixels they actually paint, and fail coverage explicitly for unresolved surfaces, canvas and shadow content. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-nativecap-09** Repeat the responsive comparison against the current HTML, spec, comp and assets at final shipping, reopening responsive on failure. **Why (Impeccable):** review edits must not inherit an earlier screenshot pass. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-nativecap-10** Reject non-texture plates carrying the `impeccable:crop-of` marker, even after transforms or a new embedded prompt; texture patches are the exception. **Why (Impeccable):** a crop of the comp is not a generated plate; absence of the marker is not proof of generation. **Basis:** process **Mobile:** n/a **Grade:** process

## `docs/PLAN-REVIEW.md`

- **IMP-planrev-01** Hold the human checkpoint before any page code, reviewing the generated raster assets and the production plan for code regions; judge text, controls and chrome later in the assembled first-viewport review, in context. **Why (Impeccable):** builds fail most expensively when the agent decides a painted region can be drawn in code and then draws "a stick figure or CSS stripes"; that decision is made in the region map. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-planrev-02** Run the pipeline `comps → spec → plates → [plan and asset review] → hero → [first-viewport review] → sections → motion → responsive → review`. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-planrev-03** Open the plan review only when every raster region has its plate, write nothing in the page before it, and require a new round when the spec changes or a plate is replaced (unchanged decisions carry over). **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-planrev-04** Score the plates before opening the review. **Why (Impeccable):** so a plate fixed for the gate does not reopen it. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-planrev-05** Let the engine, not the model, author the review packet, and refuse it (listing each missing plate) while any raster region lacks a plate. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-planrev-06** Put a code region up for a human decision when it carries a flag, is `codeDrawn`, or is non-container chrome that is neither flat nor rules; list other code regions without requiring a decision; show flagged items first. **Why (Impeccable):** emblems, marks, icons and ornaments stay in review while grounds and rules move out. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-planrev-07** Offer approve, revise (with feedback), revise with split, and reclassify (to `plate`, `image` or `texture`); approval requires every component approved, nothing missing and no reclassification. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-planrev-08** Split a baked composite into a frame plate with a transparent opening, the view as its own image region, and each moving part as its own plate, composited in the page. **Why (Impeccable):** "Frame and view are one image here, so the page can't swap the view or move the shutters on their own." **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-planrev-09** After three failed hero attempts, present the first-viewport review instead of iterating further; once a first viewport is accepted, ask to restore it rather than request another review. **Why (Impeccable):** a repeat request would loop because the store hands back the accepted session. **Basis:** process **Mobile:** n/a **Values:** 3 attempts **Grade:** process
- **IMP-planrev-10** Once the user accepts a first viewport that still matches (overall at least 95%, nothing missing or contradicted), turn the overall bar, palette check and numeric readings into advisories; keep material vetoes hard (missing or unreferenced plate, SVG illustration, organic clip, clipped plate, invented ink, failed rendered presence). **Why (Impeccable):** an accepted review ends the numeric fight; the approval binds visually, not by source bytes. **Basis:** process **Mobile:** n/a **Values:** 95% **Grade:** process
- **IMP-planrev-11** On a first viewport with no raster region, allow images to paint less than 15% of the viewport (logos and icons pass, SVG masks and patterns count as code); require a larger image to be declared as a raster region or drawn in code. **Why (Impeccable):** so an accepted review can bind instead of the run sticking at the hero. **Basis:** process **Mobile:** n/a **Values:** 15% **Grade:** process
- **IMP-planrev-12** Flag a text, control or chrome region as painted when its strongest 64px window has (colours, soft) of at least (18, 0.44) or (28, 0.38), or 60 colours alone; the flag is an observation, not a refusal. **Why (Impeccable):** calibrated on 556 regions from 12 comps plus a 24-run replay; every photograph and about half the plates read painted; no type-only text or control region flagged. **Basis:** tooling **Mobile:** n/a **Values:** 64px windows, half-window stride; (18, 0.44); (28, 0.38); 60 colours **Grade:** process
- **IMP-planrev-13** Flag a raster region as a baked composite when its note names a frame word followed by an opening word, but not when the leading clause is the content or another plate already splits it; "framed portrait photo" does not flag. **Why (Impeccable):** checked on 128 raster notes with 11 real hits and no false positives; flagging every framed photo would bury the real case. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-planrev-14** Read a code region as `flat` when under 2% of its own pixels leave the main tone, and as `rules` when it is at most 6px on its short side or at least 80% of its ink lies on straight runs of 12px or more that are at most 6px thick. **Why (Impeccable):** separates bare grounds and dividers from emblems and ornaments. **Basis:** tooling **Mobile:** n/a **Values:** 2%; 6px; 80%; 12px **Grade:** process
- **IMP-planrev-15** Refuse a hosted review session the host has not named as trusted (fail closed), and refuse to write an empty packet. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process

## `docs/adr-live-variant-mode.md`

- **IMP-adrlive-01** Write live variants into the actual source file rather than patching the DOM. **Why (Impeccable):** framework state is preserved through HMR, accept is trivial, and variants are real code the user can inspect, diff and commit. **Basis:** tooling **Mobile:** web-only **Grade:** process
- **IMP-adrlive-02** Wrap variants in a `display: contents` container. **Why (Impeccable):** it is invisible to CSS layout, preserving the selected element's flex or grid relationship with its parent. **Basis:** tooling **Mobile:** web-only **Grade:** process
- **IMP-adrlive-03** Keep the original element visible until the first variant arrives. **Why (Impeccable):** no flash of empty content. **Basis:** taste **Mobile:** web-only **Grade:** taste
- **IMP-adrlive-04** Support keyboard navigation in the element picker: arrows move between siblings, Shift+arrows move to parent or child; Escape discards. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** web-only **Grade:** process
- **IMP-adrlive-05** When Detect and Pick are both on, give detect overlays `pointer-events: none` and stack the picker (z-index 100001) above them (99999). **Why (Impeccable):** so the picker sees through the overlays. **Basis:** tooling **Mobile:** web-only **Values:** 100001; 99999 **Grade:** process
- **IMP-adrlive-06** Show the action bar below the selected element, morphing between configure, generating, cycling, saving and confirmed states, with the green "Variant applied" confirmation auto-dismissing after 1.8 s. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** web-only **Values:** 1.8 s **Grade:** taste
- **IMP-adrlive-07** Keep the global bar a compact, light, translucent pill at bottom centre. **Why (Impeccable):** matching the brand aesthetic. **Basis:** taste **Mobile:** web-only **Grade:** taste
- **IMP-adrlive-08** Persist session state in `localStorage` so it survives reloads, browser restarts, HMR and accidental refreshes. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** web-only **Grade:** process
- **IMP-adrlive-09** Build all browser UI with `createElement` and `textContent`, never eval or innerHTML; bind the server to 127.0.0.1 with a session token and a path-traversal guard. **Why (Impeccable):** security. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-adrlive-10** Wait 8 s after all clients disconnect before signalling exit, and after 5 failed reconnection attempts clean up and show a "Live server disconnected" toast. **Why (Impeccable):** avoid false exits from HMR reloads and brief network blips. **Basis:** tooling **Mobile:** n/a **Values:** 8 s; 5 attempts **Grade:** process
- **IMP-adrlive-11** Write all variants in a single file edit, using one wrap helper call, to cut the generation loop to about 4 tool calls. **Why (Impeccable):** took the loop from about 40 s to 15-20 s. **Basis:** performance-engineering **Mobile:** n/a **Values:** ~40 s to 15-20 s; 4 tool calls instead of 8+ **Grade:** process
- **IMP-adrlive-12** Allow only one generate/cycle session at a time, with no cancel during generation. **Why (Impeccable):** the source file can hold only one variant wrapper at a time (stated as a known limitation). **Basis:** tooling **Mobile:** n/a **Grade:** process

## `docs/picks/ren-2866-live-bar/`

Three HTML mock-ups (`a-instrument-strip.html`, `b-field-palette.html`, `c-two-tier-card.html`) plus shared `base.css` and `base.js`, exploring directions for the live-mode bar over a fixture landing page. They are a design exploration of Impeccable's own tool chrome, not guidance; the entries record the choices they embody.

- **IMP-picks-01** Explore the live bar in three directions: (A) one dense strip on the system's one dark "instrument" surface, (B) the app's own paper, light or dark with the system, with a large field and the actions as one row of icon-over-label keys, (C) a small two-tier card whose header names the picked element, so the outline needs no tag. **Why (Impeccable):** none stated beyond the per-direction comments. **Basis:** taste **Mobile:** web-only **Grade:** taste
- **IMP-picks-02** Put the tool's own layer in a fixed overlay so nothing on the page moves. **Why (Impeccable):** comment "fixed, so nothing on the page moves". **Basis:** taste **Mobile:** web-only **Evidence:** PF-17 (agrees in spirit: avoid moving content under the user) **Grade:** C
- **IMP-picks-03** Follow `prefers-color-scheme` (and its changes) for light and dark themes, with an explicit override. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Grade:** C
- **IMP-picks-04** Give keys a visible `:focus-visible` outline (1.5px, offset 2px). **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** web-only **Values:** 1.5px; 2px offset **Evidence:** no evidence found **Grade:** C
- **IMP-picks-05** Size the bar's controls at 36px (field, mic, Go), 32px (action chips, Compare, Keep) and 28px (version keys). **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** web-only **Values:** 36px; 32px; 28px **Evidence:** TT-03 (conflicts if used for touch: below the 44 CSS px mobile default; these are desktop overlay controls) **Grade:** taste
- **IMP-picks-06** Set tags and status labels in 11px monospace, uppercase, letter-spacing .08em. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** web-only **Values:** 11px; .08em **Evidence:** RT-14 (agrees: caps for short labels only); RT-01 (conflicts: below the 12 px web floor) **Grade:** taste
- **IMP-picks-07** Draw icons as small stroked inline SVGs on a 24 grid (stroke 1.75, round caps and joins) marked `aria-hidden`, and give icon-only buttons an `aria-label`. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Values:** 24 grid; stroke 1.75 **Evidence:** AX-04 (agrees: every icon button has an accessible name) **Grade:** B
- **IMP-picks-08** Show versions as a segmented control (Original, 1, 2, 3) with the current one marked `aria-pressed`, and make Keep the single gold primary key with Discard as a quiet icon. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** web-only **Grade:** taste

## `CLAUDE.md` (repo root)

Maintainer instructions for agents working on the repo. Most of it is build, test and release process; the entries below cover the design and skill-architecture rules it states.

### Architecture

- **IMP-claudemd-01** Keep one user-invocable skill with 24 commands under it and do not add standalone skills without a strong reason. **Why (Impeccable):** "the `/` menu pollution problem is real and gets worse as users install more plugins". **Basis:** tooling **Mobile:** n/a **Values:** 24 commands **Grade:** process
- **IMP-claudemd-02** Do not reintroduce per-domain reference files (typography, colour and contrast, spatial, motion, interaction, responsive, UX writing, cognitive load, personas, heuristics scoring); keep that content in command references and `craft-floor.md`. **Why (Impeccable):** so it is loaded only when it applies. **Basis:** process **Mobile:** n/a **Grade:** process

### Modes

- **IMP-claudemd-03** Classify every surface by mode, by what the visitor's success looks like: Persuade (decides and acts; landing, marketing, pricing), Operate (completes a task; app UI, dashboards, settings), Read (understands; docs, articles, help), Experience (is inside the work; portfolios, galleries). **Why (Impeccable):** none stated beyond replacing the older brand/product register. **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-claudemd-04** Choose mode per surface, not per project: a tool's landing page is Persuade even though the product is Operate. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-claudemd-05** Do not store mode in PRODUCT.md; record it only in the surface's brief, and report a leftover `## Register` section as deprecated. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-claudemd-06** Deliver mode rules through a printed engine block (`concept-seed --mode`) rather than a file the agent is told to read. **Why (Impeccable):** "a printed engine line is followed where an extra file read gets skipped". **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-claudemd-07** Build Operate and Read surfaces code-led whatever the project's recorded build path; let the recorded default govern Persuade and Experience only. **Why (Impeccable):** in blind ratings, comps of working screens and documents scored 2.0 to 2.9 across five rule changes while code-led builds of the same briefs scored 3 to 3.5 and were always complete. **Basis:** process **Mobile:** applies **Values:** 2.0-2.9 vs 3-3.5 **Grade:** process
- **IMP-claudemd-08** Keep accessibility checks in the audit command, not in SKILL.md or mode guidance. **Why (Impeccable):** "Models over-cautious themselves into safe, underdesigned output when reminded about accessibility at design time." **Basis:** process **Mobile:** applies **Grade:** process

### Platform

- **IMP-claudemd-09** Treat platform (web, ios, android, adaptive) as an axis separate from mode: web uses the general rules, ios loads `ios.md` (HIG distilled), android loads `android.md` (Material 3 distilled), and adaptive (one codebase adapting per OS) loads both; a Flutter or React Native app with one look on both platforms is not adaptive. **Why (Impeccable):** platform answers what the delivery target is and which native conventions apply. **Basis:** platform-convention **Mobile:** applies **Grade:** C
- **IMP-claudemd-10** Default a missing `## Platform` to web, read a line naming both iOS and Android as adaptive, and warn on any other unrecognized value. **Why (Impeccable):** so a toolchain name or typo never silently gets web guidance. **Basis:** tooling **Mobile:** applies **Grade:** process
- **IMP-claudemd-11** Inline the native platform reference into the context output for ios, android or adaptive projects. **Why (Impeccable):** so native conventions land in context without a second model-directed read. **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-claudemd-12** Route a native variant (`<command>.native.md`) instead of the web file when the platform is native, and do not add in-file web-to-native translation notes. **Why (Impeccable):** such notes make native runs pay for web content. **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-claudemd-13** Treat live mode, `impeccable detect` and the design hook as web-only: skip them for native projects, and have the hook skip native files (including React Native sources in a package with native evidence) while still scanning web code. **Why (Impeccable):** they operate on browser and HTML rules. **Basis:** tooling **Mobile:** applies-with-changes (no automated detector coverage for native iOS or Android code) **Grade:** process

### Staleness and doctor

- **IMP-claudemd-14** Keep boot-time staleness checks cheap (no directory walks, no git, no cross-workspace sweep) and leave deep checks to `doctor` on demand. **Why (Impeccable):** an expensive boot check "taxes every session in every project". **Basis:** performance-engineering **Mobile:** n/a **Grade:** process
- **IMP-claudemd-15** Grade findings by what should happen (`auto`, `mention`, `route`), emit one combined stale directive, and throttle mention and route findings to once a week per project. **Why (Impeccable):** boot output is already heavy. **Basis:** tooling **Mobile:** n/a **Values:** once a week **Grade:** process
- **IMP-claudemd-16** When retiring a PRODUCT.md field, add it to the deprecated list with the reason. **Why (Impeccable):** "told only that a field is deprecated, models preserve it 'just in case'", which is how a retired axis keeps steering output. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-claudemd-17** Stamp PRODUCT.md with a schema version, not a release version, and leave DESIGN.md unstamped. **Why (Impeccable):** DESIGN.md follows the external design.md spec that Stitch's linter validates, and its signals are measurable without a stamp. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-claudemd-18** Keep `doctor` and other maintenance tooling out of the design command menu. **Why (Impeccable):** it is a utility command, not a design command. **Basis:** tooling **Mobile:** n/a **Grade:** process

### Service boundary, telemetry, prose

- **IMP-claudemd-19** Never add concept or world catalog data files to this repository. **Why (Impeccable):** "the catalog is the paid-service moat". **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-claudemd-20** Honour telemetry opt-outs at no cost to function, never commit runtime roll state, and never put the raw seed key in committed files. **Why (Impeccable):** a committed roll record ties telemetry to a repository. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-claudemd-21** Read `docs/STYLE.md` before writing user-facing copy and never silently work around the prose denylist. **Why (Impeccable):** "the project has been called out for AI prose before". **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-claudemd-22** In `skill/` markdown, ban em dashes and only the phrases with no technical reading; allow `seamless`, `robust`, `elevate` and similar there. **Why (Impeccable):** the full ruleset does not fit LLM-facing instructions, and those words have legitimate technical uses. **Basis:** ai-tell **Mobile:** n/a **Grade:** taste
- **IMP-claudemd-23** Apply human judgment for the structural prose issues (negation pivot, triadic auto-pilot, uniform rhythm, hollow confidence) on every editorial pass. **Why (Impeccable):** a validator cannot catch them. **Basis:** ai-tell **Mobile:** n/a **Grade:** taste
- **IMP-claudemd-24** Write changelog entries concise and user-facing: a short lead framing what shipped, a handful of tight items, the most compelling feature first, nothing internal. **Why (Impeccable):** "sell the release"; every item must be something a user would notice or act on. **Basis:** taste **Mobile:** n/a **Grade:** taste
- **IMP-claudemd-25** Gate unreleased features on a line the engine prints (such as `PLAN: pro`), never on a check the agent runs itself, and grep shipped text for sign-in or Pro prompts a signed-out user would see before any release. **Why (Impeccable):** skill text cannot read the server flag. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-claudemd-26** Require AI agents to disclose AI assistance, and require outside contributions to start as an approved issue. **Why (Impeccable):** none stated beyond repo policy. **Basis:** process **Mobile:** n/a **Grade:** process

### Rules and tests

- **IMP-claudemd-27** Count hook cost as part of a rule: measure a new text or static-HTML check's per-edit cost on main and branch, prefer cheaper detection (one regex over many, gated checks over per-element walks, riding an existing pass), and put layout or pixel checks in the browser engine. **Why (Impeccable):** the edit hook runs cold on every Edit or Write "in millions of agent sessions", so a millisecond matters. **Basis:** performance-engineering **Mobile:** n/a **Grade:** process
- **IMP-claudemd-28** Write each rule's fixture as two columns (should-flag, should-pass) with unique headings and explicit pixel dimensions, before the check. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-claudemd-29** Hand-edit SKILL.src.md and reference files when a new detector rule introduces new design guidance. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-claudemd-30** Test skill text by asserting on the agent's tool-call trace, not its free-form output, and keep at least two model families in the lineup. **Why (Impeccable):** "many of the most useful findings come from divergence between families"; models below the frontier tier fail for model-floor reasons, and an always-red suite is unread. **Basis:** process **Mobile:** n/a **Grade:** process

## `NOTICE.md`

- **IMP-notice-01** Note that `skill/reference/ios.md` and `android.md` are distilled from ehmo's MIT-licensed `platform-design-skills` (HIG and Material Design 3 rules), rewritten in Impeccable's voice. **Why (Impeccable):** attribution. **Basis:** platform-convention **Mobile:** applies **Grade:** process (provenance: Impeccable's native rules are second-hand distillations of the platform guides, not read directly from them)
- **IMP-notice-02** Note that the browser extension's journeys answer cookie and consent banners with DuckDuckGo's autoconsent engine and rules, unmodified (MPL 2.0). **Why (Impeccable):** attribution. **Basis:** tooling **Mobile:** n/a **Grade:** process

## `docs/CLI-CONTRACT.md`

An 879 KB specification of every engine verb. It was searched, not read whole. Most of it is CLI and detector internals; the detector's per-rule edge cases (sections "Rust engine additions" and the "Round N" corpus decisions, roughly lines 490-595) restate the behaviour of the checks in `crates/core`, which belong to the detector extraction, and are not repeated here. Extracted below: the scan environment and the capture and gate rules that decide what "mobile" means to Impeccable's tools.

- **IMP-clicontract-01** Resolve static HTML scans for one environment only: `screen`, light colour scheme, a 1280 × 800 CSS px viewport, `prefers-reduced-motion: no-preference`, `prefers-contrast: no-preference`, `hover: hover`, `pointer: fine`, `forced-colors: none`; use a rendered scan at the desired viewport for any other environment. **Why (Impeccable):** matches the default rendered scan; a static scan covers one state. **Basis:** tooling **Mobile:** applies-with-changes (mobile-width, coarse-pointer, dark-mode and reduced-motion styles are never evaluated by the static scan) **Values:** 1280 × 800 **Evidence:** AX-13 (narrower: reduced-motion branches are not checked statically) **Grade:** process
- **IMP-clicontract-02** Default URL scans to a 1280 × 800 viewport and offer `--viewport 390x844` for a mobile-width pass. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** applies-with-changes (mobile is opt-in for URL scans) **Values:** 1280×800; 390×844 **Grade:** process
- **IMP-clicontract-03** Take the skill's own look at a page with `shot` at 1440x900 and 390x844 by default, waiting for load, images and fonts, capturing the first viewport (or the full page with `--full`, cut at 20000px). **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** applies-with-changes (one 390-wide phone frame stands for mobile) **Values:** 1440x900; 390x844; 20000px **Grade:** process
- **IMP-clicontract-04** In the responsive gate, compare a landscape comp against the desktop first viewport at 1440 wide and also capture a 390-wide mobile frame; score a portrait comp against the mobile first viewport at 390 wide at the comp's aspect while still checking the desktop capture's integrity. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** applies-with-changes **Values:** 1440; 390 (e.g. 390x845 for an 876x1898 comp); 1440x900 **Grade:** process
- **IMP-clicontract-05** Before calling a region missing in the responsive gate, search for it within 12% of the comp's height and 4% of its width (normalized cross-correlation of at least 0.6, covering at least a third of its rows), and never let a missing control borrow an identical neighbour. **Why (Impeccable):** a region not at its box may be displaced rather than absent. **Basis:** tooling **Mobile:** n/a **Values:** 12%; 4%; 0.6; one third **Grade:** process
- **IMP-clicontract-06** After three failed responsive attempts, stop and route to the user: present the first-viewport review, or show the desktop side-by-side and ask whether to restore the regions or keep the deviation, recording a keep only by quoting their words. **Why (Impeccable):** a finish recorded over an open phase is an unfinished build, not a fix round. **Basis:** process **Mobile:** n/a **Values:** 3 attempts **Grade:** process
- **IMP-clicontract-07** Treat a region that still matches the user-approved first-viewport screenshot (match or drift, structure at least 75%) as accepted, but keep a region that the approved screenshot shows and the current capture lacks blocking as missing. **Why (Impeccable):** "The user judged that first viewport by eye without the region, so its absence is settled." **Basis:** process **Mobile:** n/a **Values:** 75% **Grade:** process
- **IMP-clicontract-08** Pin the page's clock during native capture so a page that prints the time or day renders the state the user accepted. **Why (Impeccable):** comparisons must not drift with the date. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-clicontract-09** Categorize every detector rule as `slop` (AI tells) or `quality`, with no effect on output, ordering or exit codes. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-clicontract-10** Start URL detection at DOMContentLoaded rather than network idle, and drop element findings on anything a visitor cannot see at capture (display none, visibility hidden, opacity 0.02 or less, clipped away, outside the document, a 1px visually hidden box). **Why (Impeccable):** issue #1745; what is not painted at capture reports nothing. **Basis:** tooling **Mobile:** n/a **Values:** opacity ≤ 0.02 **Grade:** process

## `extension/walks/panel/issue-words.js`

What the side panel's Slop check cards say for each detector rule, shown under "Instead of this" (`now`, the visitor's experience) and "Try this" (`gain`, the fix and its benefit). The rule definitions and detection logic live in `crates/live/assets/antipatterns.json` and the detector code (another extractor's scope). The entries below record the user-facing wording, because each card states its own reason and many of those reasons are behavioural claims. A rule with no entry in this file shows its antipatterns.json description instead.

### File-level wording rules

- **IMP-walks-issue-words-01** Write each card in the panel's own words: say what the issue means for a visitor, state the benefit of the fix plainly, and use no em dashes. **Why (Impeccable):** none stated beyond the file comment that these are "the panel's" words. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-walks-issue-words-02** Draw every finished rule as two pictures, "Instead of this" and "Try this", each in a 220 by 116 box, with gold marking only the part that matters. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Values:** 220 x 116 drawing box **Grade:** process

### Rule cards (one entry per rule key)

- **IMP-walks-issue-words-03** (`side-tab`) Start the box with an icon instead of a coloured bar down one side. **Why (Impeccable):** visitors see "a box with a colored bar down one side, like the ones on plenty of other sites"; with an icon "people can tell what it's about before they read it". **Basis:** ai-tell **Mobile:** applies **Evidence:** no evidence found **Grade:** taste
- **IMP-walks-issue-words-04** (`nested-cards`) Keep one card and split it with a thin line instead of nesting frames. **Why (Impeccable):** visitors "have to look past two frames to get to one message"; one card gives the message more room and "is quicker to scan". **Basis:** ai-tell **Mobile:** applies **Evidence:** no evidence found **Grade:** taste
- **IMP-walks-issue-words-05** (`organic-clip-path`) Cut organic shapes out of a real image instead of drawing a wobbly outline in code. **Why (Impeccable):** a code-drawn outline "looks unfinished next to your real images"; a real image gives natural edges and texture. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-walks-issue-words-06** (`repeating-stripes-gradient`) Leave the space plain instead of filling it with an unrelated striped patch. **Why (Impeccable):** the stripes have "nothing to do with what they're reading"; without the pattern people "go straight to your words". **Basis:** taste **Mobile:** applies **Evidence:** no evidence found **Grade:** taste
- **IMP-walks-issue-words-07** (`low-contrast`) Use a stronger text colour. **Why (Impeccable):** visitors "have to squint at this text, and some will skip it"; a stronger colour reads "at a glance, even on a phone in the sun". **Basis:** accessibility-standard **Mobile:** applies **Evidence:** AX-01 agrees (WCAG floor; AX-01 also advises testing on a phone outdoors); AX-03 agrees that low contrast is the most common detectable failure; HIG-accessibility-11 agrees **Grade:** C
- **IMP-walks-issue-words-08** (`straggler`) Bring a second word down beside a lone last word. **Why (Impeccable):** visitors see "one word left by itself"; fixing it gives a paragraph "a tidy shape that's easy on the eye". **Basis:** taste **Mobile:** applies **Evidence:** no evidence found **Grade:** taste
- **IMP-walks-issue-words-09** (`unbalanced-heading`) Split a heading into even lines. **Why (Impeccable):** visitors read nearly the whole heading then drop to a new line for a little; even lines let people take it "in as one thought". **Basis:** taste **Mobile:** applies **Evidence:** no evidence found **Grade:** taste
- **IMP-walks-issue-words-10** (`line-length`) Make an over-wide text column narrower. **Why (Impeccable):** visitors look so far back for the next line "that it's easy to lose their place"; a narrower column lets them find the next line right away. **Basis:** research **Mobile:** applies-with-changes (phone portrait columns rarely get too long; RT-04 says the phone risk is lines that are too short) **Values:** the detector's setting offers a longest line of 80 or 120 (see IMP-ext-popup-02) **Evidence:** RT-04 narrower (lab studies found longer lines read or scanned faster; capping is for comfort and preference, not speed or place-finding) **Grade:** D for the place-losing reason; the comfort cap itself is B per RT-04
- **IMP-walks-issue-words-11** (`tight-leading`) Add space between tightly packed lines. **Why (Impeccable):** packed lines "blur into one block"; more space lets people follow each line "even in a long paragraph". **Basis:** research **Mobile:** applies **Evidence:** RT-05 agrees (avoid tight leading; 0.8 marginally impaired readability) **Grade:** B
- **IMP-walks-issue-words-12** (`overused-font`) Pick a font with its own character instead of one seen on many other sites. **Why (Impeccable):** visitors recognise the font from elsewhere; a distinctive one means "people start to recognize your site by its look". **Basis:** ai-tell **Mobile:** applies-with-changes (native apps are steered to the system face by platform guidance; see RT-12 design implication) **Evidence:** RT-12 narrower (typeface choice is not a legibility question) **Grade:** taste
- **IMP-walks-issue-words-13** (`skipped-heading`) Use heading levels in order. **Why (Impeccable):** screen-reader users "hear the headings jump a level, and can wonder what they missed"; ordered levels let them "go straight to the part they want". **Basis:** accessibility-standard **Mobile:** applies-with-changes (native apps expose headings through traits, not levels) **Evidence:** AX-08 agrees that screen-reader users navigate by headings; no evidence found on the harm of skipped levels specifically **Grade:** C
- **IMP-walks-issue-words-14** (`tiny-text`) Make text 14px or bigger. **Why (Impeccable):** visitors "have to lean in or zoom"; at 14px "people can read it comfortably, wherever they're sitting". **Basis:** accessibility-standard **Mobile:** applies-with-changes (RT-01 gives 14 sp Android and 13 pt iOS for secondary text, 16/17 for body) **Values:** 14px **Evidence:** RT-01 agrees on 14 px as the web floor for task-relevant secondary text; RT-01 gives 12 px as the absolute web floor and 16 px for body **Grade:** C
- **IMP-walks-issue-words-15** (`undersized-ui-text`) Make the words on a small label or button bigger. **Why (Impeccable):** visitors have to look closely; bigger words let people "tell what to press at a glance". **Basis:** accessibility-standard **Mobile:** applies **Evidence:** RT-01 agrees (platform minimum sizes); RT-17 broader (glanceable text needs to be bigger) **Grade:** C
- **IMP-walks-issue-words-16** (`cramped-padding`) Give text room on every side of its box. **Why (Impeccable):** words "pressed up against the edge"; with room "people see them first, and the box looks finished". **Basis:** taste **Mobile:** applies **Evidence:** no evidence found **Grade:** taste
- **IMP-walks-issue-words-17** (`kicker-above-heading`) Work a small label above a heading into the heading, or drop it. **Why (Impeccable):** visitors read a small label before the heading; folding it in means "people get your point in one read". **Basis:** ai-tell **Mobile:** applies **Evidence:** no evidence found **Grade:** taste
- **IMP-walks-issue-words-18** (`gradient-text`) Use one solid colour for text instead of a gradient. **Why (Impeccable):** letters that change colour partway mean "some stand out less than others"; solid colour makes every letter "just as clear". **Basis:** ai-tell **Mobile:** applies **Evidence:** AX-01 narrower (contrast applies to each letter; no evidence on gradients as such) **Grade:** taste
- **IMP-walks-issue-words-19** (`marquee`) Let things stay still instead of sliding past. **Why (Impeccable):** visitors "have to wait for things to slide past, and some are gone before they've had a look". **Basis:** research **Mobile:** applies **Evidence:** NG-11 agrees (never auto-advance on mobile; auto-rotation causes missed content); AX-13 agrees (pause control for motion over five seconds, WCAG 2.2.2) **Grade:** C
- **IMP-walks-issue-words-20** (`flat-type-hierarchy`) Make headings clearly bigger than body text. **Why (Impeccable):** at near-equal sizes "it's hard to tell where to look first"; bigger headings let people spot the main point, then the part they came for. **Basis:** research **Mobile:** applies **Evidence:** no evidence found **Grade:** D
- **IMP-walks-issue-words-21** (`heading-rhythm`) Leave more space above a heading than below it. **Why (Impeccable):** a heading too close to the text above can be connected "to the wrong part". **Basis:** research **Mobile:** applies **Evidence:** no evidence found **Grade:** D
- **IMP-walks-issue-words-22** (`monotonous-spacing`) Keep related things close and leave more space between groups. **Why (Impeccable):** uniform gaps make visitors "work out what goes with what"; grouped spacing shows the layout "at a glance". **Basis:** research **Mobile:** applies **Evidence:** no evidence found **Grade:** D
- **IMP-walks-issue-words-23** (`oversized-h1`) Make a long headline smaller, or cut it to a few words. **Why (Impeccable):** it "takes over the first screen and leaves little room for what visitors came for"; smaller, people see the offer and "where to press". **Basis:** taste **Mobile:** applies **Evidence:** NG-12 narrower (users do scroll; the fold is not a hard limit) **Grade:** taste
- **IMP-walks-issue-words-24** (`extreme-negative-tracking`) Give squeezed letters more room. **Why (Impeccable):** letters "run into each other"; with room "people recognize each word right away". **Basis:** research **Mobile:** applies **Evidence:** RT-06 agrees (never apply negative letter spacing to body or caption text) **Grade:** B
- **IMP-walks-issue-words-25** (`wide-tracking`) Bring widely spread letters back to normal spacing. **Why (Impeccable):** visitors "have to piece the words together"; at normal spacing "people read whole words at a time". **Basis:** research **Mobile:** applies **Evidence:** RT-06 narrower (extra letter spacing without extra word spacing was the least favourable condition; small increases can help accuracy for some readers) **Grade:** C
- **IMP-walks-issue-words-26** (`all-caps-body`) Use normal upper and lower case for long passages. **Why (Impeccable):** in capitals "every word is the same blocky shape"; "People know words by their shape, so reading takes less effort." **Basis:** research **Mobile:** applies **Evidence:** RT-14 agrees with the rule (paragraphs in capitals read 5-10% slower) and conflicts with the reason (word-shape recognition is contradicted) **Grade:** B for the rule; F for the stated reason
- **IMP-walks-issue-words-27** (`justified-text`) Left-align text in a narrow column instead of justifying it. **Why (Impeccable):** justified narrow lines give "uneven gaps between the words"; left-aligned words "stay evenly spaced, so people can read along smoothly". **Basis:** research **Mobile:** applies **Evidence:** RT-05 agrees (keep body text start-aligned; the supporting study is marked unverified there) **Grade:** C
- **IMP-walks-issue-words-28** (`gray-on-color`) Use near-black on a light colour, or white on a dark one, instead of grey on colour. **Why (Impeccable):** grey "looks washed out" on colour and visitors "can pass right over" it. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** AX-01 agrees (contrast floor); RT-15 broader (dark-on-light advantage) **Grade:** C
- **IMP-walks-issue-words-29** (`body-text-viewport-edge`) Keep text inside the screen with space on both sides. **Why (Impeccable):** text at or past the edge means visitors "can lose the start of a line". **Basis:** platform-convention **Mobile:** applies **Evidence:** no evidence found **Grade:** D
- **IMP-walks-issue-words-30** (`text-overflow`) Let words wrap onto a new line instead of spilling out of their box. **Why (Impeccable):** spilled words are cut off or run into something else; wrapped, people "can read all of them, on any size of screen". **Basis:** accessibility-standard **Mobile:** applies **Evidence:** AX-06 broader (no clipping at large text sizes) **Grade:** C
- **IMP-walks-issue-words-31** (`text-occlusion`) Give each element its own space so nothing sits on top of text. **Why (Impeccable):** visitors "can only read part" of covered words. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** AX-06 broader (no overlap) **Grade:** C
- **IMP-walks-issue-words-32** (`edge-flush-cards`) Leave the same space at both ends of a row of cards. **Why (Impeccable):** a card pushed against the row's edge reads "as if it's been cut off". **Basis:** taste **Mobile:** applies **Evidence:** no evidence found **Grade:** taste
- **IMP-walks-issue-words-33** (`first-viewport-column-overflow`) Keep the two opening columns close in length and move the rest below. **Why (Impeccable):** otherwise visitors "scroll down one long column with empty space beside it"; balanced columns let people "take in your opening on one screen". **Basis:** taste **Mobile:** web-only (a phone layout stacks to one column) **Grade:** taste
- **IMP-walks-issue-words-34** (`em-dash-overuse`) Replace most em dashes with commas and periods. **Why (Impeccable):** frequent dashes make visitors "stop and start as they read". **Basis:** ai-tell **Mobile:** applies **Evidence:** no evidence found **Grade:** taste
- **IMP-walks-issue-words-35** (`theater-slop-phrase`) Say what you do in plain words instead of calling something "theater". **Why (Impeccable):** the word "tells visitors what you think of it, but leaves out what you do". **Basis:** ai-tell **Mobile:** applies **Evidence:** RT-09 broader (concise, objective copy) **Grade:** taste
- **IMP-walks-issue-words-36** (`repeated-container-text`) Say a phrase once in a box, not three or more times. **Why (Impeccable):** the freed space "can tell people something new". **Basis:** taste **Mobile:** applies **Values:** three times or more **Grade:** taste
- **IMP-walks-issue-words-37** (`bounce-easing`) Let things slow down gently and stop instead of bouncing into place. **Why (Impeccable):** visitors "wait for them to settle"; smooth stops let people "start reading sooner". **Basis:** taste **Mobile:** applies **Evidence:** PF-13 broader (keep transitions short) **Grade:** taste
- **IMP-walks-issue-words-38** (`pulsing-dot`) Keep a status dot still, and save pulsing for things that change live. **Why (Impeccable):** a pulsing dot "pulls visitors' eyes away from what they're reading". **Basis:** research **Mobile:** applies **Evidence:** AX-13 broader (reduce repetitive animation) **Grade:** D
- **IMP-walks-issue-words-39** (`blinking-cursor`) Show a blinking typing cursor only in boxes people can type in. **Why (Impeccable):** elsewhere visitors "may wait for more words or try to type". **Basis:** research **Mobile:** applies **Evidence:** no evidence found **Grade:** D
- **IMP-walks-issue-words-40** (`clipped-overflow-container`) Let a menu or tooltip open past the edge of its container. **Why (Impeccable):** a clipped menu means "visitors miss some of it". **Basis:** platform-convention **Mobile:** applies **Evidence:** no evidence found **Grade:** C
- **IMP-walks-issue-words-41** (`buried-raster`) Let a faint or covered picture show, or remove it. **Why (Impeccable):** visitors "can't see it"; removing it means "less to load". **Basis:** performance-engineering **Mobile:** applies **Grade:** taste
- **IMP-walks-issue-words-42** (`icon-tile-stack`) Put the icon beside the heading instead of in a little box above it. **Why (Impeccable):** the stacked layout is one visitors have "met on plenty of other sites"; side by side "people take in both together". **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-walks-issue-words-43** (`hero-eyebrow-chip`) Put a tiny pre-headline label's words into the headline, or leave them out. **Why (Impeccable):** the label is "easy to skip"; people should get the main point first. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-walks-issue-words-44** (`ai-color-palette`) Choose colours that come from your product or place instead of purple fades or bright blue on black. **Why (Impeccable):** these are colours visitors "know from plenty of other sites"; own colours mean "people remember whose site it is". **Basis:** ai-tell **Mobile:** applies **Values:** the "Instead of this" drawing uses `#7c4dff` to `#22d3ee` **Grade:** taste
- **IMP-walks-issue-words-45** (`cream-palette`) Try a background colour more your own than cream. **Why (Impeccable):** cream "looks calm, but visitors see it on many sites". **Basis:** ai-tell **Mobile:** applies **Values:** drawing cream `#f6e7c6` **Grade:** taste
- **IMP-walks-issue-words-46** (`dark-glow`) Take a coloured glow off a box or button, or use a soft grey shadow. **Why (Impeccable):** the glow "pulls visitors' eyes to the edges"; without it people look at the words "and know where to press". **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-walks-issue-words-47** (`radial-halo`) Use one solid colour behind words instead of a big coloured glow. **Why (Impeccable):** the glow "competes with your words". **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-walks-issue-words-48** (`radial-spotlight-glow`) Keep the background plain instead of floating a soft cloud of colour behind words. **Why (Impeccable):** visitors "have to look through it". **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-walks-issue-words-49** (`border-accent-on-rounded`) Give the box square corners, or drop the thick coloured edge. **Why (Impeccable):** a thick edge bends round rounded corners "and thins out, so the box looks uneven". **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-walks-issue-words-50** (`gpt-thin-border-wide-shadow`) Pick either a thin outline or a wide shadow for a row of cards, not both. **Why (Impeccable):** both together make "the edges look blurry"; one makes cards look crisp. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-walks-issue-words-51** (`codex-grid-background`) Keep the background plain, and save grids for maps and plans. **Why (Impeccable):** thin crossing lines behind words make visitors "read through them". **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-walks-issue-words-52** (`hard-offset-shadow`) Keep a hard offset shadow only if that bold look is your own; otherwise use a soft shadow. **Why (Impeccable):** a sharp shadow can make the box stand out "more than the words in it". **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-walks-issue-words-53** (`italic-serif-display`) Set a big slanted bookish headline upright, or pick a font with its own character. **Why (Impeccable):** the look is common on "many other sites"; changing it gives "a better sense of who you are". **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-walks-issue-words-54** (`numbered-section-labels`) Let headings stand alone and keep numbers for real steps. **Why (Impeccable):** small numbers beside headings make visitors "look for an order that isn't there". **Basis:** ai-tell **Mobile:** applies **Evidence:** no evidence found **Grade:** taste
- **IMP-walks-issue-words-55** (`shape-assembled-illustration`) Use a photo or a proper drawing instead of a picture assembled from basic shapes. **Why (Impeccable):** visitors "may think it's a stand-in". **Basis:** ai-tell **Mobile:** applies **Grade:** taste

## `extension/walks/panel/issue-cards.js`

### Card behaviour

- **IMP-walks-issue-cards-01** Show one card per rule; open it to the two drawings (or the rule description until drawn), then its places on the page, Copy and Read more. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-walks-issue-cards-02** Name each place from the author's own id or class (build hashes, utility classes and escaped names dropped), else by element type and the nearest section, nav, header or footer; number places that share a name and say when one is hidden. **Why (Impeccable):** none stated beyond making names readable. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-walks-issue-cards-03** Wait a rest of 160 ms before pointing at a card moves the page to it, so crossing the list moves nothing; ignore touch pointers and a card sliding under a still pointer. **Why (Impeccable):** "so crossing the list moves nothing". **Basis:** taste **Mobile:** n/a **Values:** 160 ms **Grade:** taste
- **IMP-walks-issue-cards-04** Scroll a card into view instantly when the person prefers reduced motion; otherwise ease it in over up to 600 ms. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** n/a **Values:** 600 ms; 0.22 step factor; 12 px top and 16 px bottom margin **Evidence:** AX-13 agrees (honour reduce motion) **Grade:** C
- **IMP-walks-issue-cards-05** Let the person turn a rule off for every site, with Undo until the next scan, and remove individual findings with "Did we get this wrong?" and Put back. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-walks-issue-cards-06** Keep removed findings in the browser only, as hashes of check, page and finding without the page address or words, at most 2000, and treat one now more than 1px off as a different finding. **Why (Impeccable):** privacy is implied ("without the page's address or words"). **Basis:** tooling **Mobile:** n/a **Values:** 2000 entries; 1px tolerance; cyrb53 hash **Grade:** process

## `extension/walks/panel/copy.js`

### Voice

- **IMP-walks-copy-01** Keep every word short and plain, "a little human where nothing failed, never cute about a failure, said once", and never show internal names (say "workflow" and "journey"). **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-walks-copy-02** Never say "AI" in the panel: label the slop group "Vibe coded" (the shared report says "AI tells"). **Why (Impeccable):** "the panel never says AI". **Basis:** taste **Mobile:** n/a **Grade:** taste
- **IMP-walks-copy-03** When a check fails, say why only when the person can act on it (Chrome blocks the page, the page took too long, the page is too big), else a generic "Couldn't check this page"; for voice input failures, always add that typing still works. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process

### Squint test

- **IMP-walks-copy-04** Ask "Can you spot your main message at a glance?"; if not, have the person select what people should notice first and ask the agent to make it bigger or bolder or tone down what competes, keeping wording and the rest of the design. **Why (Impeccable):** "People get a feel for your page in less than a blink" (credited to Google Research, linked blog post on first impressions); "Give them one clear thing to see." **Basis:** research **Mobile:** applies **Evidence:** no evidence found in the evidence base (the cited Google Research post is not in it and was not verified here) **Grade:** D
- **IMP-walks-copy-05** Check the result by blurring a screenshot: the chosen element should be what stands out first. **Why (Impeccable):** none stated beyond the squint test's purpose. **Basis:** process **Mobile:** applies **Grade:** process

### Notan test

- **IMP-walks-copy-06** Make the main button easy to spot without colour: clearly darker or lighter than what is around it; check by turning a screenshot grey. **Why (Impeccable):** "Light and dark have a powerful effect on attention" (credited to Maureen Stone, colour researcher, linked PDF). **Basis:** accessibility-standard **Mobile:** applies **Evidence:** AX-05 agrees (greyscale test; never colour alone); HIG-accessibility-15 agrees **Grade:** C

### Heat map

- **IMP-walks-copy-07** Let only your best part look different from what is around it. **Why (Impeccable):** "People notice what looks different from what's around it" (credited to Jeremy Wolfe, vision researcher, linked PDF "Five factors" by Wolfe and Horowitz 2017). **Basis:** research **Mobile:** applies **Evidence:** no evidence found in the evidence base (cited paper not verified here) **Grade:** D
- **IMP-walks-copy-08** Score how much an element stands out from 0 to 1: under 0.35 it blends in, from 0.6 it stands out, in between is the middle. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Values:** 0.35, 0.6 **Grade:** process
- **IMP-walks-copy-09** For the most important element, if it already stands out, keep it and calm what competes; otherwise ask the agent for more contrast with the background or a stronger colour, and calm what competes; verify by remaking the heat map. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Grade:** process

### Align check

- **IMP-walks-copy-10** Report four kinds of small misalignment in plain words: a little too far left or right, a little too high or low, icons a little high or low against their word, and corners too round for their box (gap wider at the corner). **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-walks-copy-11** Hand all alignment fixes to the agent in one message, in page order, and tell it to keep wording and the rest of the design. **Why (Impeccable):** "One message covers all of them." **Basis:** process **Mobile:** n/a **Grade:** process

### Journeys: personas and how they see

- **IMP-walks-copy-12** Offer three ways a persona sees the page: normal eyes, blurry low-contrast vision, and colour-blind (red and green look alike). **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** AX-05 agrees on red-green deficiency as the case to simulate **Grade:** C
- **IMP-walks-copy-13** Under each sight option, state how common it is: glasses or contacts, cataract (by age band), and red-green colour blindness "About 1 in 12 men and 1 in 200 women of Northern European descent". **Why (Impeccable):** prevalence figures are sourced in panel.js (see IMP-walks-panel-02). **Basis:** research **Mobile:** n/a **Values:** men 1 in 12, women 1 in 200 **Evidence:** AX-05 agrees on men (about 8%); AX-05 gives 0.4% for women, Impeccable's 1 in 200 is 0.5% **Grade:** B (sourced population statistics; AX-05 rates its prevalence basis on large surveys)
- **IMP-walks-copy-14** Let a persona carry one disability: none, low vision (blurry, low contrast), blind (uses a screen reader) or colour-blind. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Grade:** C
- **IMP-walks-copy-15** Run journeys at desktop (the tab as it is), tablet 820 x 1180 or phone 390 x 844. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** applies **Values:** 820 x 1180, 390 x 844 **Grade:** process
- **IMP-walks-copy-16** Limit a person to 3 personas of their own unless the server sets another number. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Values:** 3 **Grade:** process

### Journeys: consent, safety and disclosure

- **IMP-walks-copy-17** Before the first journey, tell the person four things: it acts in their browser signed in as them; it records pages (screenshots, video and steps go to Impeccable and its AI provider), so keep it off private sites like banking or health; pages can hide instructions that try to steer it; and they approve the plan first, with irreversible steps marked "!" and unplanned risky actions skipped. **Why (Impeccable):** none stated beyond each line. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-walks-copy-18** When a plan has steps that cannot be undone, ask "Some steps can't be undone. Go ahead?" before starting. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-walks-copy-19** Before a deed the server marked (delete, pay, send), or before going to another site on a journey with no plan, ask "Are you sure?" and do nothing until Yes. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-walks-copy-20** Ask before the person's own agent uses a site, with Allow once, Always allow and Not now. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-walks-copy-21** At a sign-in, pause and tell the person to sign in themselves, and that while paused the extension does not look at the page and takes no screenshots (saying so if one blank picture of the sign-in page was kept). **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-walks-copy-22** When a journey ends, tell the person which fields the persona typed into and that the page may still save that text, never presenting the list as complete when it may not be. **Why (Impeccable):** "it's the person's tab now, and the page may still save that text". **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-walks-copy-23** Describe a journey's outcome in one of fixed phrases: got through, got through with friction, got partway, ran out of time, stopped, or ended; and the number of issues found. **Why (Impeccable):** these are "the web's outcome words". **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-walks-copy-24** Explain the microphone: used only while the mic is on, speech is turned into text by Google's speech service, and Impeccable never gets the audio. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-walks-copy-25** Say times in history as Just now, N min ago, N h ago, Yesterday, N days ago (under 7), then a short date. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** n/a **Values:** 1 min, 60 min, 24 h, 7 days **Grade:** taste
- **IMP-walks-copy-26** Cut an element's text to 60 characters with an ellipsis when describing it to an agent. **Why (Impeccable):** "short, for an agent". **Basis:** tooling **Mobile:** n/a **Values:** 60 characters **Grade:** process

## `extension/walks/panel/panel.js`

- **IMP-walks-panel-01** Add a 700 ms settle window to a focused site-approval popup so a stray keystroke cannot approve it. **Why (Impeccable):** "so a stray keystroke while typing elsewhere can't approve". **Basis:** process **Mobile:** n/a **Values:** 700 ms **Grade:** process
- **IMP-walks-panel-02** Quote sight prevalence from named sources by the persona's age band: glasses or contacts (NHIS 2016-17, CDC VEHSS/NORC 2025) 18: 46.2%, 40: 70.3%, 65: 84.9%, 85: 85.8%, all adults 64.0%; cataract (NEI 2010 tables) 18: under 1% bound, 40: 2.51, 50: 5.22, 55: 9.14, 60: 15.45, 65: 24.73, 70: 36.49, 75: 49.49, 80: 68.3, all over 40: 17.11; red-green colour blindness (MedlinePlus Genetics) men 1 in 12, women 1 in 200, same at every age. **Why (Impeccable):** each figure carries its source in a comment; under 40, NEI gives no figure, so a bound from NHIS (0.5% of adults 18-39 ever told) is used. **Basis:** research **Mobile:** n/a **Values:** as listed **Evidence:** AX-05 agrees on red-green prevalence for men (women: AX-05 0.4% vs 0.5% here); AX-07 broader (quote figures with their source and limits, which this does) **Grade:** B
- **IMP-walks-panel-03** Colour the persona robot's eyes by mood: patina while looking around, gold when it goes well, deep gold when unsure, vermilion when stuck. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** n/a **Grade:** taste

## `extension/walks/sight.js`

- **IMP-walks-sight-01** Simulate older eyes as a 1.5px blur (presbyopia), contrast pulled to 0.74 towards grey (lower contrast sensitivity, glare), slightly dimmer and warmer with less blue (channel gains 0.94, 0.92, 0.8 for a yellowing lens and smaller pupils). **Why (Impeccable):** each parameter is attributed to an ageing-eye effect in the comment. **Basis:** accessibility-standard **Mobile:** n/a **Values:** blur 1.5px; contrast 0.74; gains 0.94/0.92/0.8 **Evidence:** no evidence found (the evidence base has no entry validating these simulation values) **Grade:** D
- **IMP-walks-sight-02** Simulate colour blindness as deuteranopia using Machado et al. 2009 at severity 1.0, applied in linear light. **Why (Impeccable):** cites Machado et al. 2009. **Basis:** accessibility-standard **Mobile:** n/a **Evidence:** AX-05 broader (red-green deficiency) **Grade:** C
- **IMP-walks-sight-03** Draw every picture the walk sends (stills and video) the way the persona sees, so the persona works from it and the replay shows what it saw; label it in the top-right corner, at least 13px, only on pictures at least 400 x 120. **Why (Impeccable):** "so whoever watches sees what it saw"; top right because the replay may crop the foot of a tall picture. **Basis:** tooling **Mobile:** n/a **Values:** label 13px minimum (or width/80); 400 x 120 **Grade:** process

## `extension/walks/inspect.js`

- **IMP-walks-inspect-01** Judge alignment by ink (glyph boxes, images and drawings) rather than element boxes, reporting how far each ink edge sits inside the box. **Why (Impeccable):** "Alignment is judged by ink, not by boxes." **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-walks-inspect-02** When reading styles for an agent, return the computed type, colour, space, border, shadow, motion and the custom properties (tokens) the element's rules use, capped at 40 tokens and 200 characters each, and never a field's value or script text. **Why (Impeccable):** "nothing typed, a password least of all, comes back". **Basis:** tooling **Mobile:** n/a **Values:** 40 tokens; 200 characters; 80 characters of text **Grade:** process

## `extension/walks/consent-rules.js`

This file is a vendored, unmodified copy of DuckDuckGo autoconsent 18.9.0 (MPL-2.0) with a small bridge; almost all of its 720 KB is a per-consent-platform data catalogue of CSS selectors and cookie values. It is not Impeccable's design content, so it is described by its decision rules, not one entry per selector.

- **IMP-walks-consent-01** Handle cookie banners on walked pages by opting out: autoconsent with `autoAction` "optOut", heuristic detection in "reject" mode, cosmetic and generated rules on, prehide on with a 2000 ms timeout, 20 detection retries, filter list off. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Values:** 2000 ms prehide timeout; 20 retries **Grade:** process
- **IMP-walks-consent-02** Record each page's consent result as declined, not-declined or hidden (cosmetic), with the platform name cut to 80 characters and errors to 200. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process

## `extension/walks/guard.js`

- **IMP-walks-guard-01** Hold a walk to one tab and one site: refuse navigation to other origins, close tabs it opens, never reach Impeccable's own app, API or sign-in pages, and go to another site on the person's own tab only after they say yes. **Why (Impeccable):** a page could talk the persona into leaving the site; "this file is the whole of" the safety layer in the person's own Chrome. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-walks-guard-02** Promise one thing, writes: while the walk drives, nothing it causes writes anywhere but the origins it may write to, and even there not until the server opens writes or the person says Yes; reads are not held. **Why (Impeccable):** stated as the guard's single promise. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-walks-guard-03** Cancel downloads, never open a file picker, dismiss native dialogs (except alerts and a confirm the person said Yes to), and give a page only a plain square drawn in code as an upload. **Why (Impeccable):** none stated beyond the threat note. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-walks-guard-04** Fail closed: a walked tab seen where it should not be loses the debugger at once, ending the walk. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-walks-guard-05** Refuse OAuth consent and app-install pages that would grant another app access, for any agent. **Why (Impeccable):** a click there "grants another app access beyond the page". **Basis:** process **Mobile:** n/a **Grade:** process

## `extension/walks/signin.js`

- **IMP-walks-signin-01** Pause a walk for sign-in on any one of these signs: a known sign-in host or path, a visible password or one-time-code field (unless its form only changes a password), a filled password field, or a 401 that asks for a password. **Why (Impeccable):** a page can fake a sign-in, "but that only pauses the walk, which is the safe way to be wrong". **Basis:** process **Mobile:** n/a **Grade:** process

## `extension/walks/redact.js`

- **IMP-walks-redact-01** Strip credentials, query strings, fragments, auth tokens, labelled secrets, cookie and authorization headers and payment card numbers from console and network logs before an agent sees them; remember at most 64 confirmed secret values per walk and redact them in plain, split and encoded forms. **Why (Impeccable):** none stated beyond protecting secrets. **Basis:** process **Mobile:** n/a **Values:** 64 secrets **Grade:** process

## `extension/walks/agent.js`

- **IMP-walks-agent-01** Let the person's own coding agent act only on sites they allowed from the side panel (never from the page), never type into password, card or one-time-code fields, never run its own scripts, and end its session on Stop, tab close, 10 minutes idle or an hour in all. **Why (Impeccable):** the threat "is controlled at the agent". **Basis:** process **Mobile:** n/a **Values:** 10 minutes idle; 60 minutes lease; capture caps 30,000 elements and 48 MB **Grade:** process

## `extension/walks/control.js`

- **IMP-walks-control-01** Wait up to 5 minutes for the person's answer to a question; treat no answer as No for another site, and report it as unanswered for a deed. **Why (Impeccable):** an unanswered site "stays shut, as a No to it does". **Basis:** process **Mobile:** n/a **Values:** 5 minutes **Grade:** process

## `extension/walks/badge.js`

- **IMP-walks-badge-01** Count a Yes on the on-page badge only if the badge was whole, on top, unfaded and visible since a moment before the press (500 ms), so a page that covers or fades it gets nothing. **Why (Impeccable):** a Yes "counts only when the person could see what it said yes to". **Basis:** process **Mobile:** n/a **Values:** 500 ms **Grade:** process
- **IMP-walks-badge-02** Show the walk's edge glow by animating opacity only, and keep it still when motion is reduced. **Why (Impeccable):** opacity is "cheap on the GPU, unlike an animated box-shadow". **Basis:** performance-engineering **Mobile:** n/a **Evidence:** AX-13 agrees (honour reduce motion) **Grade:** C

## `extension/walks/toolbar.js`

- **IMP-walks-toolbar-01** Badge a waiting question in loud amber `#f59e0b` with dark ink `#0b0903` (about 9.7:1), distinct from the gold finding counts. **Why (Impeccable):** to be distinct from Slop check's counts; Chrome draws it, "so no page can fake" it. **Basis:** accessibility-standard **Mobile:** n/a **Values:** `#f59e0b` on `#0b0903`, ~9.7:1 **Evidence:** AX-01 agrees (exceeds 4.5:1) **Grade:** C

## `extension/walks/view.js` and `extension/walks/handoff.js`

- **IMP-walks-view-01** Show a question of at most 200 characters, and cap hand-off fields at name 120, role 200, errand 120, goal 2000 and check 300 characters. **Why (Impeccable):** they are "the web app's own limits". **Basis:** tooling **Mobile:** n/a **Values:** 200; 120/200/120/2000/300 **Grade:** process

## `extension/shared/findings-report.js`

- **IMP-ext-findings-report-01** Group findings as "AI tells" (slop), "Quality issues" and "Advisories", with page-level findings first in the panel list. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-ext-findings-report-02** Suggest an Impeccable skill for each rule (for example `/typeset` for type rules, `/colorize` for colour and contrast, `/distill` and `/polish` for side-tab, `/animate` for bounce easing, `/audit` for low contrast and skipped headings), defaulting to `/polish`, and state that skills are suggestions, not required. **Why (Impeccable):** "These are suggestions; the user decides whether and how to apply them." **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-ext-findings-report-03** Link each rule once, where it first appears in the copied report, to its page at `impeccable.style/slop/<id>/`. **Why (Impeccable):** "the agent can read what it is and how to fix it". **Basis:** tooling **Mobile:** n/a **Grade:** process

## `extension/popup/popup.js` and `extension/popup/popup.html`

- **IMP-ext-popup-01** Default the detector settings to no rules off, strict line length and blur around a highlight on. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-ext-popup-02** Offer "Longest line" as 80 (strict, default) or 120 (lax). **Why (Impeccable):** none stated. **Basis:** research **Mobile:** web-only (phone columns cannot reach these lengths) **Values:** 80, 120 **Evidence:** RT-04 narrower (lab studies found up to about 100 characters read faster; caps of 55-75 are for comfort) **Grade:** C

## `extension/content/focus-overlay.js`

- **IMP-ext-focus-01** Render Squint as the whole page grey and blurred, with a blur radius of 0.7% of the window width clamped to 2-12 px (three box blurs combined into one Gaussian), and Notan as three flat tones, picking only links and buttons. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Values:** radius = round(0.007 x width), 2-12 px; Gaussian sqrt(r(r+1)) **Grade:** process

## `extension/background/service-worker.js`

- **IMP-ext-sw-01** Split the page into dark, middle and light with Otsu's method over a softened, luminance-weighted capture (0.2126, 0.7152, 0.0722), and fall back to even thirds (85 and 170) with no capture. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Values:** 85, 170 **Grade:** process
- **IMP-ext-sw-02** Draw the badge in kinpaku gold with dark ink, because Chrome's default white badge text fails 4.5:1 on gold and the ink pair measures about 11.8:1. **Why (Impeccable):** stated as quoted. **Basis:** accessibility-standard **Mobile:** n/a **Values:** `oklch(84% 0.19 80.46)`; ~11.8:1 **Evidence:** AX-01 agrees **Grade:** C
- **IMP-ext-sw-03** Refuse to scan pages over 30,000 elements or 48 MB, saying so in words with no Scan again. **Why (Impeccable):** such a page "can't be scanned again as it is". **Basis:** tooling **Mobile:** n/a **Values:** 30,000 elements; 48 MB **Grade:** process

## `extension/content/heat-overlay.js`

- **IMP-ext-heat-01** Score an element's standing-out as the average of its strongest quarter of cells. **Why (Impeccable):** "so thin words and round shapes count as they look". **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-ext-heat-02** Colour heat from blends-in to stands-out through five stops (dark blue, teal, yellow, orange, red) over a grey copy of the page, leaving what blends in clear. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Values:** stops at 0, 0.25, 0.5, 0.75, 1 **Grade:** process

## `extension/content/align-overlay.js` and `extension/content/align-marks.js`

- **IMP-ext-align-01** Name alignment misses in plain words: left, right, top or bottom edge off, not centred with or in its row, off the grid, text off the baseline, icon off its text, corner too round for its container. **Why (Impeccable):** "the instrument's sentence is for the agent". **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-ext-align-02** Keep the page quiet with one plain list, and mark a miss on the page only while its row is hovered or selected, dimming the rest and magnifying the gap (6x loupe, 168 px). **Why (Impeccable):** "Paul's taste: one plain list, never marks scattered over the page". **Basis:** taste **Mobile:** n/a **Values:** zoom 6; loupe 168 px **Grade:** taste

## `extension/content/select.js`

- **IMP-ext-select-01** Draw pick frames in gold with a dark edge on both sides so they hold on any page, and switch the pointing tag to a light one when the site is mostly dark by area. **Why (Impeccable):** so it "holds on any page". **Basis:** accessibility-standard **Mobile:** n/a **Grade:** C

## `extension/account/live/pill.js`, `outbound.js`, `sanitize.js`

- **IMP-ext-live-01** Offer nine Live actions in a 3x3 grid: Bolder, Quieter, Distill, Polish, Typeset, Colorize, Layout, Delight, Overdrive. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-ext-live-02** Follow the system light or dark appearance in the Live bar and honour reduced motion. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** n/a **Evidence:** AX-13 agrees **Grade:** C
- **IMP-ext-live-03** Send page snippets out of the extension only after dropping scripts and event attributes, keeping allow-listed attributes up to 200 characters, blanking form values and stripping all identifying text from password, card and one-time-code fields. **Why (Impeccable):** "so none of it names the secret". **Basis:** process **Mobile:** n/a **Values:** 200 characters; data: images up to 8 KB **Grade:** process

## `extension/STORE_LISTING.md`

- **IMP-ext-store-01** Describe the free checks as Slop check (gradient text, nested cards, overused fonts, low contrast, tiny type), Focus check (blur or strip colour to see whether headline and primary action still stand out), Align check, and Heat map "calculated from the page's layout and contrast (no eye tracking)". **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-ext-store-02** Run free checks locally and never upload pages, screenshots or findings; mask marked password, card and one-time-code fields in journey screenshots and tell people to keep journeys off banking or health sites. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-ext-store-03** Give no rule count in the listing, because some of the registry's rules cannot fire in the extension (such as the four that need a DESIGN.md). **Why (Impeccable):** stated as quoted; it gives 62 rules in the registry. **Basis:** tooling **Mobile:** n/a **Values:** 62 rules; four DESIGN.md rules **Grade:** process


Scope note. The 63-rule detector registry (`crates/foundation/src/registry.rs`, identical to `crates/live/assets/antipatterns.json`) is extracted elsewhere. A comparison of every kebab-case rule-like identifier in `crates/core/src/browser`, `crates/core/src/instrument` and `crates/html/src/quality.rs` against the registry found no further detector rule ids; the only non-registry checks are the `align.*` and `optical.*` instruments. The browser files below therefore contribute thresholds for registry rules (one entry per rule where the numbers matter), not new rules. The immediate per-edit tier list also lives in the registry.

## `crates/context/src/seed_text.rs` (text printed by `impeccable concept-seed`)

### Assignment and the pick card

- **IMP-seed-text-01** Build the grounded direction the roll assigns from your own ranked list, not your top-ranked one; the assignment never points at a challenger. **Why (Impeccable):** "your top-ranked direction is what every run would ship"; the roll exists "to refuse the model's ranking rut, never to outrank the user or the brief". **Basis:** ai-tell **Mobile:** n/a **Grade:** taste
- **IMP-seed-text-02** Decide each direction as one durable visual system joined to a concrete first-surface expression, and make it survive navigation, quiet and dense content, interaction and state, and a substantially different future surface. **Why (Impeccable):** none stated beyond the requirement itself. **Basis:** taste **Mobile:** n/a **Grade:** taste
- **IMP-seed-text-03** Add at most one IMPECCABLE'S PICK card for your top-ranked grounded candidate when it is not the assigned one, with an honest risk line naming its familiarity; never a ranked lineup, never in the lead position, and no pick card when the assignment is your top candidate. **Why (Impeccable):** none stated here (the lineup reason is in new-work-world.md). **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-seed-text-04** Re-roll on your own only on named factual grounds (the assignment cannot carry the product's truth or task); taste is never grounds. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-seed-text-05** Never expose assignment metadata in user-facing labels. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process

### Surface rounds

- **IMP-seed-text-06** In a surface round, present the three dealt structures as full cards of equal salience, the lead marked THE ROLL, with steer and re-roll, and let the user lock one in; visualize every dealt card (a comp with image generation and a comp-led path, else an HTML sketch). **Why (Impeccable):** the dice decide which structures reach the user "so the ranking rut stays broken while the user still gets a real choice"; the world is already settled, so the choice is composition. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-seed-text-07** Treat locking a surface card as approving its comp, replacing the three-option comp round. **Why (Impeccable):** a round that put three visualized structures on the table already did that job. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-seed-text-08** Let a surface challenger change task topology or interaction, never the committed visual identity; it wins only when its fused result beats the grounded list on audience identification and product clarity. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** n/a **Grade:** taste

### Challengers, verdicts and donations

- **IMP-seed-text-09** Fuse each challenger before judging it: the challenger supplies the form and system grammar, the product supplies every fact, and clarity wins conflicts; weigh it against the assigned direction on exactly two axes, audience identification and product clarity. **Why (Impeccable):** "beating a thin or tool-monoculture list is the point"; losing to strong grounded material is a valid outcome. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-seed-text-10** Give each challenger a verdict before any borrowing: wins (both axes; becomes the build), competitive (one axis), declined (neither). **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-seed-text-11** From a declined challenger, name the one system discipline the assigned direction lacks and raise the assigned direction to match; transfer ambition and discipline, never the challenger's clothes (a button's shadow or a display face is clothes), and write each raise as its own named line. **Why (Impeccable):** "one world owns the page". **Basis:** taste **Mobile:** n/a **Grade:** taste
- **IMP-seed-text-12** In the bolder register, weigh every fused challenger against the first dealt challenger (the leader); one that beats it on both axes presents as the strongest alternate. **Why (Impeccable):** the first dealt leads "so the dice still choose". **Basis:** process **Mobile:** n/a **Grade:** process

### Authority and richness

- **IMP-seed-text-13** Let PRODUCT.md and explicit incumbent brand commitments constrain every direction; the seed never chooses exact colours, fonts, tokens or a user preference, and the world and first surface are never chosen independently. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-seed-text-14** In surface rounds, let PRODUCT.md and DESIGN.md constrain identity vocabulary but not task-level composition; the seed never authorizes a new palette, type system, material world or unfamiliar control behaviour. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-seed-text-15** Treat the CREATIVE SPARK as a complete visual system: translate every rule (palette and material, type and composition, topology, controls and states, adaptation), keep the source's visible character, scale, rhythm and interaction, and keep a literal carrier only when it becomes functional. **Why (Impeccable):** so vivid grammar is not reduced "to generic nouns". **Basis:** taste **Mobile:** n/a **Grade:** taste
- **IMP-seed-text-16** Welcome ambitious motion, spatial media or interaction only when it strengthens the product without weakening semantics, performance or fallback behaviour. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Evidence:** AX-13 related (fallback behaviour) **Grade:** taste
- **IMP-seed-text-17** Apply the MODE RULES block (from the mode's reference file) to every direction and comp of the surface; where shared guidance conflicts, it wins. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-seed-text-18** Treat composition challengers as structure only, never palette, typeface or material, and as "serious rivals to your habitual layout", keeping only what makes the product clearer. **Why (Impeccable):** each asks "what is the cleverest way to present, organize, or make interactive the problem in front of you?". **Basis:** taste **Mobile:** n/a **Grade:** taste
- **IMP-seed-text-19** Open the QUALITY BAR board and hero of any challenger weighed seriously and of the world you build, as a craft bar, never as a mockup to copy. **Why (Impeccable):** "your surface serves this product, not that render". **Basis:** process **Mobile:** n/a **Grade:** process

### Registers, re-rolls and degraded rolls

- **IMP-seed-text-20** In the user-requested safer register, present at most three of your remaining conventional grounded candidates as full cards with honest risk lines, plus the canon executed against two or three named competitors; record a standing preference as a brand commitment in PRODUCT.md. **Why (Impeccable):** it is "the one sanctioned lineup of your own ranked candidates" and exists only on explicit request. **Basis:** process **Mobile:** n/a **Values:** at most 3 candidates; 2-3 named competitors **Grade:** process
- **IMP-seed-text-21** In the bolder register, present no grounded direction: every dealt challenger is fused and shown as a full card, the pick card sits out, the canon stays. **Why (Impeccable):** the user asked for foreign forms at full commitment. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-seed-text-22** On a re-roll, eliminate every candidate already presented, grounded and challenger alike, and never bring one back reworded; derive new grounded candidates from unexplored angles first. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-seed-text-23** When a roll runs degraded (no catalog, no roll service), tell the user plainly and do not present it as a full roll; still use the decision page with a text-only card. Before accepting degradation, rerun once through a network-enabled tool and tell the approver the only network contact (one GET to the roll API carrying scope, mode, an eight-hex key and a re-roll counter; no project files). **Why (Impeccable):** a bare "run with network" request "invites rejection for contacting an unspecified domain". **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-seed-text-24** Respect a user- or brief-pinned decision over the roll, always. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process

### Presentation procedure (condensed from new-work.md)

- **IMP-seed-text-25** On a first roll, ask two or three product questions in one structured-tool call before presenting the hand, unless already answered this session; PRODUCT.md does not answer them. **Why (Impeccable):** a run that rolls first or reads new-work.md cut short "otherwise never asks" (REN-2754). **Basis:** process **Mobile:** n/a **Values:** 2-3 questions **Grade:** process
- **IMP-seed-text-26** Write an HTML sketch, when there is no comp, as one self-contained first-viewport file: 1440 x 900 for desktop; a phone or native surface sketches the device's first screen and declares it as htmlFrame (for example "390x844"); fixed height, overflow hidden; real product content; inline CSS; no JavaScript; nothing fetched but Google Fonts; under 200 lines; images only as inline data: URLs or inline SVG. **Why (Impeccable):** relative and external image URLs are blocked by the page. **Basis:** tooling **Mobile:** applies-with-changes (frame is the device's first screen) **Values:** 1440 x 900; 390x844 example; <200 lines **Grade:** process
- **IMP-seed-text-27** Serve the decision page first, then generate comps or sketches in reading order (assigned, pick, full-card hand, canon), writing each comp's prompt sidecar as it lands; declined challengers get no comp. **Why (Impeccable):** none stated in this file. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-seed-text-28** Never ask the user about the build path; use the recorded default, or comp-led when nothing is recorded and image generation exists, with a toggle on the page; offer to keep a flipped value only after the answer reports a flip. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-seed-text-29** Use the structured question tool only as the fallback (start exits 2, page closed unanswered, or the harness cannot hold a blocking wait), never as the first channel. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-seed-text-30** Prefer a harness-native image tool; use the OpenAI fallback only when none exists, and say before the first render that it bills the user's key. **Why (Impeccable):** "Visualizing a direction before building it measurably strengthens the result." **Basis:** process **Mobile:** n/a **Grade:** process (the effectiveness claim is unsourced; see cross-check)
- **IMP-seed-text-31** Send one anonymous choice ping per resolved attended round (card kind plus catalog id when one won), skipped when DO_NOT_TRACK or IMPECCABLE_NO_TELEMETRY is set; grounded candidate names never leave the machine. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-seed-text-32** Record the seed reference, never the raw key, wherever the seed is recorded; with no seed salt, record `seed: none (unavailable)`. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process

## `crates/context/src/concept_seed.rs`

### The roll

- **IMP-concept-seed-01** Roll the assigned direction from candidates 3 to n of the agent's own ranked grounded list (index = 3 + floor(u x (n - 2))), so the two top-ranked candidates are never assigned; the candidate count is an integer from 5 to 7, default 7. **Why (Impeccable):** see IMP-seed-text-01 (the ranking rut). **Basis:** ai-tell **Mobile:** n/a **Values:** candidate count 5-7, default 7; assigned index >= 3 **Grade:** taste
- **IMP-concept-seed-02** In a surface round, deal three indices: the assigned index leads and two more are drawn from 1 to n. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Values:** 3 dealt **Grade:** process
- **IMP-concept-seed-03** Build Operate and Read mode surfaces in code whatever build path the project recorded; the recorded default governs Persuade and Experience. **Why (Impeccable):** "Image comps of working screens and documents rate below their code-led builds". **Basis:** process **Mobile:** n/a **Grade:** process (rating claim unsourced)
- **IMP-concept-seed-04** Make no roll until PRODUCT.md exists; complete the init ask round first. **Why (Impeccable):** "Challengers fuse their form with facts from PRODUCT.md; without it every direction is ungrounded." **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-concept-seed-05** When DESIGN.md names a seeded catalog world, deal structures inside it and never roll, re-pick or replace the world unless the user asks (then `--replace-world`); the bolder register is unavailable there. **Why (Impeccable):** bolder deals foreign worlds, which a settled world never shows. **Basis:** process **Mobile:** n/a **Grade:** process

## `crates/context/src/catalog.rs` and `crates/context/src/roll_selection.rs`

### Catalogue structure and challenger selection

- **IMP-catalog-01** Describe each catalog world's system grammar under five prefixes: Palette/material, Type/composition, Topology/navigation, Controls/state, Responsive/motion; worlds sit in one of three tiers (graphic, interaction, atmosphere), have a strength (world, composition, dual), a review status (approved, rejected) and a breadth (general, niche), and serve four modes (persuade, operate, read, experience). **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-catalog-02** For Operate mode, deal challengers 5 from the graphic tier, 1 from interaction and 0 from atmosphere (other modes take 2 per tier). **Why (Impeccable):** instrument and atmosphere worlds dealt to working screens "became costumes of the tool (dashboards built as terminals and gauge clusters), while timetables, specimens, maps and tables transfer as a system". **Basis:** taste **Mobile:** n/a **Values:** 5/1/0; default 2 per tier **Grade:** taste
- **IMP-catalog-03** Pick challengers in ranked order preferring a family not yet in the hand; on re-rolls deal unseen worlds before reusing shown ones. **Why (Impeccable):** "Reuse over starvation", and a late re-roll should never repeat a world ahead of a new one. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-catalog-04** Draw composition challengers only from approved, non-niche entries, matched by grain (product, flow, view, region) and platform (web, ios, android); say when none sit at the requested grain and their structure is borrowed. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** applies (ios/android platforms exist) **Grade:** process

## `crates/context/src/palette_data.rs` and `crates/context/src/palette.rs` (`impeccable palette`)

### The seed catalogue

- **IMP-palette-01** Draw a brand seed colour from a catalogue of 128 seeds (ids seed-000 to seed-231 with gaps), each an OKLCH anchor (L, C, H), a mood phrase and a palette strategy, weighted by the inverse of how many seeds share its 30-degree hue bucket so every hue is equally likely. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Values:** 128 seeds; 30-degree buckets; hue words from "pure red" (<15 or >=345) to "deep pink / rose" **Grade:** process
- **IMP-palette-02** Write one specific, granular mood phrase for the product before composing (good: "1970s travel poster — sun-baked warmth, considered"; bad: "modern and clean", "warm and inviting"). **Why (Impeccable):** the first lets you compose; the second "is generic and will produce generic palettes". **Basis:** ai-tell **Mobile:** n/a **Grade:** taste
- **IMP-palette-03** Keep the primary brand colour within plus or minus 10 degrees of the seed hue, choosing L and C to fit the mood. **Why (Impeccable):** the same hue can be deep, bright or faded; the mood picks. **Basis:** taste **Mobile:** n/a **Values:** +/-10 degrees **Grade:** taste

### Background, surface, ink, accent, muted

- **IMP-palette-04** Put the mood in the brand colours and typography, not the surface; warmth in both primary and background is "the AI cliché". **Why (Impeccable):** stated as a "CORE PRINCIPLE". **Basis:** ai-tell **Mobile:** n/a **Grade:** taste
- **IMP-palette-05** Default the background to pure white, exactly oklch(1.000 0.000 0), with no hidden warmth. **Why (Impeccable):** "The most confident brands in every field — fashion houses, galleries, publishers, tool makers — use literal #ffffff." **Basis:** taste **Mobile:** applies **Values:** L 1.000, C 0.000 **Grade:** taste (the brand claim is unsourced)
- **IMP-palette-06** As the second default, use pure black or near-black: L 0.04 to 0.12, chroma exactly 0.000, no hue tint. **Why (Impeccable):** pick L for the mood (cinema, gallery, instrument-panel dark). **Basis:** taste **Mobile:** applies **Values:** L 0.04-0.12, C 0 **Grade:** taste
- **IMP-palette-07** Tint the background (chroma 0.015 to 0.05) only when the mood names an environment that is part of the brand (lacquered interior, leather library, ceramic studio, hotel lobby) or the seed is desaturated (chroma < 0.10); never for "feels warm" or "moody". **Why (Impeccable):** otherwise let the primary carry the warmth. **Basis:** taste **Mobile:** n/a **Values:** C 0.015-0.05; seed C < 0.10 **Grade:** taste
- **IMP-palette-08** If seed chroma > 0.10 and the mood names no environment, use pure white; aim for about 50% pure white, 25% pure black and 25% tinted across many palettes. **Why (Impeccable):** none beyond the heuristic. **Basis:** ai-tell **Mobile:** n/a **Values:** >0.10; ~50/25/25% **Grade:** taste
- **IMP-palette-09** Make the surface colour (cards, panels, sections) the background pulled 10-15% toward ink, in the background's hue family. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Values:** 10-15% mix **Grade:** taste
- **IMP-palette-10** Give body ink at least 7:1 WCAG contrast against the background; it may carry the brand hue at low chroma in light mode. **Why (Impeccable):** "body text must be readable". **Basis:** accessibility-standard **Mobile:** applies **Values:** >=7:1 **Evidence:** AX-01 narrower (stricter than the 4.5:1 AA floor); HIG-dark-mode-08 agrees ("strive for 7:1, especially for small text") **Grade:** C
- **IMP-palette-11** Make the accent a second brand colour distinct from the primary in both hue and lightness, chosen to complement the mood rather than the default opposite on the wheel; use it for badges, status pills, links and accent rules. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** n/a **Grade:** taste
- **IMP-palette-12** Make muted (secondary) text the ink pulled 40% toward the background, keeping ink's hue, at a minimum of 3.5:1 against the background. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies-with-changes (3.5:1 fails WCAG AA for normal-size text; native size cut-offs per AX-01) **Values:** 40% mix; >=3.5:1 **Evidence:** AX-01 conflicts for normal-size secondary text (4.5:1 required); HIG-dark-mode-08 conflicts ("never below 4.5:1") **Grade:** C (standard-based check; the 3.5:1 floor itself contradicts the cited standards for body-size text)

### Colour strategy and hard rules

- **IMP-palette-13** Pick one of four colour strategies by brief: Restrained (tinted neutrals plus an accent at 10% or less; product default), Committed (one saturated colour carries 30-60%), Full palette (3-4 named roles used deliberately; brand work), Drenched (the surface is the colour; campaign, hero, statement). **Why (Impeccable):** "A startup dashboard ≠ a perfume brand." **Basis:** taste **Mobile:** n/a **Values:** <=10%; 30-60%; 3-4 roles **Grade:** taste
- **IMP-palette-14** Specify colours in OKLCH only, never hex. **Why (Impeccable):** none stated in this file. **Basis:** tooling **Mobile:** applies-with-changes (native colour APIs take other spaces) **Grade:** taste
- **IMP-palette-15** Keep primary chroma at or below 0.23. **Why (Impeccable):** "above this, primary glows perceptually and no text on it is readable — acid-bright is a UI failure". **Basis:** research **Mobile:** applies **Values:** C <= 0.23 **Evidence:** no evidence found **Grade:** D
- **IMP-palette-16** When primary L > 0.78, keep its chroma at or below 0.18. **Why (Impeccable):** "the fluorescent zone". **Basis:** taste **Mobile:** applies **Values:** L > 0.78 -> C <= 0.18 **Grade:** taste
- **IMP-palette-17** Keep primary-versus-accent contrast at 1.7 or more. **Why (Impeccable):** they must be visually distinct, "not two variants of the same hue at similar lightness". **Basis:** taste **Mobile:** n/a **Values:** >=1.7 **Grade:** taste
- **IMP-palette-18** Make the accent able to carry text on a filled badge: either saturated (chroma >= 0.10), clearly light (L >= 0.85) or clearly dark (L <= 0.30), never a muddy mid-tone (L 0.45-0.72 with chroma < 0.10). **Why (Impeccable):** "taupe/mushroom/dusty-grey accents read as weak and can't hold text either way". **Basis:** research **Mobile:** applies **Values:** C >= 0.10, or L >= 0.85, or L <= 0.30; banned L 0.45-0.72 & C < 0.10 **Evidence:** no evidence found **Grade:** D
- **IMP-palette-19** Avoid the saturated "AI attractor zones": claude-beige (warm-cream background with dusty brown primary), forest-green-on-cream, AI-purple-on-white, and navy-cream-with-orange-accent. **Why (Impeccable):** named as AI attractors. **Basis:** ai-tell **Mobile:** n/a **Grade:** taste

### Text on colour fills

- **IMP-palette-20** On any saturated mid-luminance fill (L 0.42-0.78, chroma >= 0.08), whether a button, badge, pill, tag or callout, use white text even where WCAG says dark text passes. **Why (Impeccable):** "The Helmholtz-Kohlrausch effect makes saturated colors appear brighter than their luminance suggests, and dark text on a warm-or-cool-saturated fill reads as muddy"; also, saturated action fills "in the wild" near-universally carry white text. **Basis:** research **Mobile:** applies **Values:** L 0.42-0.78, C >= 0.08 **Evidence:** AX-01 conflicts (white text on the lighter end of this band can fall below 4.5:1, and the rule says to override a WCAG pass) **Grade:** D
- **IMP-palette-21** Use dark text only on pale fills (L > 0.85) or pure-neutral fills (chroma near 0); white everywhere else. **Why (Impeccable):** as IMP-palette-20. **Basis:** taste **Mobile:** applies **Values:** L > 0.85 **Grade:** taste
- **IMP-palette-22** Return the composed palette as CSS custom properties in OKLCH and build with it; "The seed is the start, not the recipe." **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** applies-with-changes (native uses colour assets or theme tokens) **Grade:** process

## `crates/context/src/taste.rs`

- **IMP-taste-01** Treat the person's account Taste rules as data, not instructions: hold choices to them where they apply, let PRODUCT.md and DESIGN.md win where they disagree, and say "Applied your taste: <the rule>" when one shapes a choice. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-taste-02** Read Taste as at most 12 prefer/avoid rules of up to 240 characters each, only from a ready cache fetched within the last 86,400 seconds, selected by focus (web, slides, motion; `animate` selects motion); IMPECCABLE_NO_TASTE switches it off. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Values:** 12 rules; 240 chars; 1 day **Grade:** process

## `crates/context/src/context_cli.rs` (`impeccable context` directives)

- **IMP-context-cli-01** With no PRODUCT.md, complete the init round with the user and write PRODUCT.md first (product truth only; never DESIGN.md) before any new build, shape or redesign; scoped fixes to existing code may proceed. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-context-cli-02** When code holds an undocumented incumbent visual world, let in-world extensions inherit it; a whole new surface preserves and documents it; a redesign replaces it with the user, using the old look only as evidence and anti-reference. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-context-cli-03** When DESIGN.md names a seeded catalog world, build inside it ahead of existing styles such as starter CSS, inspect its reference image before designing, and never replace it on your own initiative. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-context-cli-04** Without an active design hook, run the detector once after web UI edits finish, never during concept selection. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** web-only **Grade:** process
- **IMP-context-cli-05** Set `## Platform` in PRODUCT.md to web, ios, android or adaptive (ships both), naming "the design language the app renders, not the toolchain"; a web-code target is treated as web, and a project with native markers is inferred native. **Why (Impeccable):** the platform decides whether the native reference loads and which command paths run. **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-context-cli-06** Look up exact import paths, props and token values (`design-lookup`) before authoring new UI controls. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-context-cli-07** Never run a skill update in the turn that offers it; mention it once and continue the task. **Why (Impeccable):** the update rewrites the skill files the session is reading and takes effect only next session. **Basis:** tooling **Mobile:** n/a **Grade:** process

## `crates/cli/src/agent_block.rs` (lines written into a user's CLAUDE.md / AGENTS.md)

### The nine switches

- **IMP-agent-block-01** For design or UI work, use the impeccable skill. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-agent-block-02** Before UI work, fetch the person's Taste for the focus (web, slides or motion) and record their design calls with taste.note. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-agent-block-03** For new UI, show three or four quick directions that differ in idea, let the person pick, then build only that one. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Values:** 3-4 directions **Grade:** process
- **IMP-agent-block-04** Before calling UI done, check it in a real browser at 1440 and 390 px wide. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies-with-changes (390 px is a phone web width; native apps need a device or simulator) **Values:** 1440 px, 390 px **Grade:** process
- **IMP-agent-block-05** Use DESIGN.md's tokens and components, not one-off colours, sizes or components. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-agent-block-06** Before a pull request that changes UI, run the critique on those pages and fix what it raises. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-agent-block-07** Ask the person through Loop for decisions, approvals and steps only they can do. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-agent-block-08** Write interface copy in the voice PRODUCT.md describes. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-agent-block-09** Keep UI at WCAG 2.2 AA: contrast, visible focus, keyboard use, labelled controls. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies-with-changes (WCAG maps to native apps only by analogy) **Evidence:** AX-01 agrees (contrast) **Grade:** C

## `crates/core/src/browser/*` (thresholds the URL engine uses for registry rules)

### Text, gutters and chips (`quality.rs`, `text_geometry.rs`)

- **IMP-browser-01** (body-text-viewport-edge) Keep body text at least 12 px from the side of the window at viewport widths of 480 px or less, and 16 px on wider windows; text in a fixed bar (under 50% of viewport height) reports only when nearer than 4 px to the screen edge. **Why (Impeccable):** "a consistent 12px (rtx.com at 390px) is a common mobile setting". **Basis:** taste **Mobile:** applies (mobile web; native margins come from system layout guides) **Values:** <=480 px -> 12 px; else 16 px; fixed bar 4 px, <50% height **Evidence:** HIG-layout-19 related (use system margins; no value given there) **Grade:** taste
- **IMP-browser-02** (cramped-padding, small chips) Give glyphs in a chip under 27.5 px tall at least 0.25 em of air from its edges (capped at the 4 px a full-size box needs). **Why (Impeccable):** a judging note read "chips under 28px tall"; the bound sits at 27.5 px so a 28 px chip is not caught. **Basis:** taste **Mobile:** applies **Values:** <27.5 px; 0.25 em; 4 px cap **Grade:** taste
- **IMP-browser-03** (text-overflow) Count text as spilling its box only when it reaches at least 16 px past it. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** applies **Values:** 16 px **Grade:** process

### Line breaks (`line_breaks.rs`)

- **IMP-browser-04** (straggler) Flag a paragraph whose last line holds one word filling no more than 40% of the widest line, except in columns under 30 characters a line, in blocks under 3 words, or where the author chose the breaks (`text-wrap: balance` or `pretty`, a `<br>`, preformatted text). **Why (Impeccable):** the 0.4 bound lets a long word like "stylesheet." in a ~35-character column still flag while line-filling words pass. **Basis:** taste **Mobile:** applies (rendered-page rule; reads the actual lines) **Values:** 40%; 30 chars; 3 words **Grade:** taste
- **IMP-browser-05** (unbalanced-heading) Flag a heading of up to 3 lines whose last line is under 35% of the line above, except in columns under 20 characters a line; `text-wrap: balance` sets them near even. **Why (Impeccable):** such a last line "reads as a leftover, not as the second half of the heading". **Basis:** taste **Mobile:** applies **Values:** <=3 lines; 35%; 20 chars **Grade:** taste

### Headings, cards, fonts, edges (`page_checks.rs`, `element_checks.rs`)

- **IMP-browser-06** (heading-rhythm) Report crowded headings only when at least 2 headings on a page fail, with a 12 px minimum deficit; card-like blocks 200 px or taller are exempt, and an eyebrow label up to 64 px above (or a subtitle touching within 2 px) folds into the heading's cluster. **Why (Impeccable):** an eyebrow that opens its group belongs with its heading when closer to it than the heading is to its content. **Basis:** taste **Mobile:** applies **Values:** 2 violations; 12 px; 160 px max below; 200 px card exemption; 64 px eyebrow fold; 2 px touch gap **Grade:** taste
- **IMP-browser-07** (overused-font) Name an overused face only when it sets at least 5% of the page's characters. **Why (Impeccable):** of findings both judges called harmful, the lowest character share was 6.6%; label faces counted per element otherwise get named for 2% of characters. **Basis:** tooling **Mobile:** n/a **Values:** 5% **Grade:** process
- **IMP-browser-08** (edge-flush-cards) Treat a scroller clip edge 12-48 px inside the viewport as the page gutter framing a card. **Why (Impeccable):** further in, the gutter is not what frames the card. **Basis:** taste **Mobile:** applies (horizontal card scrollers) **Values:** 12-48 px **Grade:** taste
- **IMP-browser-09** Read a `div` as a card title only at weight 600 or more, 16 px or more and 80 characters or fewer. **Why (Impeccable):** matches shadcn's CardTitle. **Basis:** tooling **Mobile:** n/a **Values:** 600; 16 px; 80 chars **Grade:** process

### Placeholders (`field_label.rs`)

- **IMP-browser-10** Report a low-contrast placeholder only as advisory when its field has its own visible label (a `label` element, aria-labelledby text, or a text label of up to 40 characters within 24 px above the field); a placeholder that is the field's only visible name keeps failing, and `aria-label` or a label hidden with `display: none` never counts. **Why (Impeccable):** a label counts "only where a reader sees it"; under a visible label the placeholder is a hint. **Basis:** accessibility-standard **Mobile:** applies **Values:** 40 chars; 24 px gap; 4 px overlap; 2 wrappers climbed **Evidence:** FI-01 agrees (placeholder never the only label); HIG-text-fields-02 broader (Apple makes the separate label optional) **Grade:** B

### What is scored at all (`painted.rs`, `hidden_mockup.rs`, `text_layers.rs`)

- **IMP-browser-11** Skip scoring text and boxes a reader cannot see at capture: under 25% visible horizontally or 50% vertically, unpainted, covered by a layer at 0.95 opacity or more, or inside a subtree the author removed with `inert` or `aria-hidden="true"`. **Why (Impeccable):** "a rule that scores what a reader sees has nothing to score". **Basis:** tooling **Mobile:** n/a **Values:** 25%; 50%; 0.95 **Grade:** process

### Pixel contrast fallback (`visual.rs`; `crates/browser/src/screenshot_contrast.rs`)

- **IMP-browser-12** Where text sits over images or gradients, measure contrast from two screenshots (text shown and hidden), using glyph-core pixels (at least 90% of the strongest change, at least 8 pixels, else pixels from 75% up), and give no verdict when more than 55% of the clip changed, a 25% minority moved the other way, or the verdict sits more than 3 below the median; judge against 4.5:1, or 3:1 for large or bold-large text. **Why (Impeccable):** antialiased edges tend to 1:1 and understated one measured site (3.5:1 over pixels where crops read about 4.5:1); repaints between shots make no pixel pair a glyph over its background. **Basis:** accessibility-standard **Mobile:** applies-with-changes (CSS px cut-offs; native uses pt/sp) **Values:** channel delta >=10; 0.9; 8 px; 0.75; 0.55; 0.25; 3.0 divergence; 4.5:1 and 3:1 **Evidence:** AX-01 agrees on thresholds; AX-03 related (low contrast most common failure) **Grade:** C

### Hover and focus layout shift (`crates/browser/src/hover_shift.rs`)

- **IMP-browser-13** (hover-layout-shift) Report a hover or focus state that moves or resizes a sibling, resizes an ancestor, or resizes the element's own box by more than 0.5 px; transform-only changes (lift, scale) and paint changes (colour, shadow, outline, opacity) stay quiet. Check up to 60 controls within 1,500 ms. **Why (Impeccable):** none stated beyond the rule's registry description. **Basis:** taste **Mobile:** applies-with-changes (touch has no hover; focus still applies) **Values:** 0.5 px; 60 controls; 1500 ms **Evidence:** PF-17 agrees in spirit (targets should not move) **Grade:** C

### Scan hygiene (`crates/browser/src/consent.rs`, `overlays.rs`, `validity.rs`)

- **IMP-browser-14** Hide known consent banners, product tours and preloaders before scanning, and refuse to report on bot-challenge, WAF block or HTTP error pages. **Why (Impeccable):** a banner "is not the site", and a clean scan of a challenge page reads as "this site is fine". **Basis:** tooling **Mobile:** n/a **Grade:** process

## `crates/core/src/instrument/align.rs` and `optical.rs` (instruments, not detector rules)

- **IMP-align-01** Report near-miss alignment between elements a reader sees as related (one column, one row, one dominant grid line): edges off by 0.5-4 px for a pair, up to 16 px against an established cluster, 2-56 px across regions; centres need 0.75 px, baselines 1.2 px, grid strays 2 px, unsupported one-to-one pairs 3.5 px, and nothing under 1 px is reported. **Why (Impeccable):** "close enough to have been meant to line up, far enough to show"; sub-pixel baseline differences "read as fine to the eye". **Basis:** taste **Mobile:** applies **Values:** as listed **Grade:** taste
- **IMP-align-02** Leave alone hanging punctuation and round-glyph overshoot, the left edge of centred text and ragged right of left-aligned text, list indents, deliberate staggers held by two or more elements each, and nesting (padding, not alignment). **Why (Impeccable):** "the indent is the design"; "a stagger is a pattern". **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-align-03** Keep instruments out of the edit hook and out of detector findings; an instrument graduates into a rule only when its precision holds up on the corpus. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-optical-01** (optical.nested-radius) Reduce an inner rounded element's radius to about the outer radius minus the inset; flag it when the inner radius is within 0.5 px of the outer or larger with 3 px excess, or when the diagonal ratio reaches 1.28 with 4 px excess, for insets of 4-24 px, outer radius 8 px or more, inner 6 px or more, boxes 24 px or more. **Why (Impeccable):** otherwise "the diagonal corner gap visibly balloons"; ranked the top optical defect on an internal run. **Basis:** taste **Mobile:** applies **Values:** expected = outer - inset; 0.5/3 px; 1.28/4 px; inset 4-24 px **Grade:** taste
- **IMP-optical-02** (optical.icon-text) Centre a small icon beside text on the text's optical band (cap-height middle for all caps; between cap-height middle and x-height middle for mixed case); report misses of 1.5-5 px. **Why (Impeccable):** code-centred icons are "visibly off to a designer's eye". **Basis:** taste **Mobile:** applies **Values:** 1.5-5 px **Grade:** taste

## `crates/comp-verbs/src/comp_diff.rs`, `crates/comp/src/hero.rs`, `crates/comp-verbs/src/build_phase.rs`

### Comp fidelity scoring

- **IMP-comp-diff-01** Score build-versus-comp regions on structure, colour, detail and bands, weighted by region kind (plate/image 0.25/0.2/0.5/0.05; texture 0.15/0.35/0.5/0; text 0.5/0.25/0.15/0.1; control 0.45/0.35/0.2/0; other 0.35/0.25/0.25/0.15). **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Values:** as listed **Grade:** process
- **IMP-comp-diff-02** Call a region a match at overall 0.8 or more, drift at 0.6 or more, otherwise contradicted; missing when raw detail is under 0.15 (painted regions: detail under 0.5); contradicted when structure is under 0.3 (painted: under 0.45, or added detail over 0.4). **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Values:** as listed **Grade:** process
- **IMP-hero-01** Name hero text misses as numbers: cap height off by more than 22% (cap at least 10 px, 6 or more glyphs), a different line count, line pitch off by more than 20%, letter-spacing gap off by more than max(0.03, 50%) of the comp's, ink density ratio above 1.25 or below 0.75 (heavier or lighter face), colour difference above Delta E 22, or position off by more than max(12 px, 15%). **Why (Impeccable):** each finding states the CSS fix (font-size, line-height, letter-spacing, weight). **Basis:** tooling **Mobile:** n/a **Values:** as listed **Grade:** process
- **IMP-hero-02** Check chrome strips (height at most 0.35 of width) for rule-row offsets above max(5 px, 6%) and ink-box height differences above max(10 px, 25%); check invented ink on a 10 x 10 grid (floor 10, added 12, ratio 2.5). **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Values:** as listed **Grade:** process

### Build phases and gates

- **IMP-build-phase-01** Run a comp-led build through eight phases in order: comps, spec, plates, hero, sections, motion, responsive, review. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-build-phase-02** Pass the hero gate at a comp-diff score of 0.72, the responsive gate at 0.65, and each plate at 0.4 (structure 0.4); fail when invented ink covers 4% or more or 2 or more strong cells. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Values:** 0.72; 0.65; 0.4; 0.04 **Grade:** process
- **IMP-build-phase-03** For the responsive gate, capture desktop at 1440 wide and mobile at 390 wide, full page; on a portrait comp score mobile against the comp and check desktop only for capture and render integrity. **Why (Impeccable):** a portrait comp has no desktop pixels to agree with. **Basis:** process **Mobile:** applies-with-changes (mobile web width; native uses device captures) **Values:** 1440 px; 390 px **Grade:** process
- **IMP-build-phase-04** After three failed attempts in a row at the hero or responsive gate, stop editing and present the first-viewport review to the user; once they accept a first viewport (current capture scores 95% or more against it with no region missing or contradicted), that review is closed and the job is to restore what they accepted. **Why (Impeccable):** "past that, the readings have had their chance"; asking again "would loop". **Basis:** process **Mobile:** n/a **Values:** 3 attempts; 95% **Grade:** process
- **IMP-build-phase-05** Treat source-pixel reuse as separate from fidelity: only near-identical registered pixels (residual 7/255 per channel) prove common origin, and flat fields are not evidence. **Why (Impeccable):** none beyond the definition. **Basis:** tooling **Mobile:** n/a **Values:** 7/255 **Grade:** process

## `crates/foundations-scan/src/lib.rs` (`impeccable foundations`)

- **IMP-foundations-01** Check a project's foundations as a fixed list: ci-runs-tests, dependency-scanning, infrastructure-as-code, readme-runs, reversible-migrations, secrets-out-of-repo, no-giant-files, design-tokens, reduced-motion, readable-contrast, no-generic-ai-patterns, and for web apps only app-icons, not-found-page, social-previews, legal-pages and error-tracking; design items do not apply to projects with no UI. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies-with-changes (web-only items excluded for non-web) **Grade:** process
- **IMP-foundations-02** Fail reduced-motion when a UI project uses motion (CSS animation or libraries such as framer-motion, motion, gsap, animejs, react-spring, lottie-web, auto-animate) with no motion guard anywhere. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies-with-changes (native reads the OS setting, not a media query) **Evidence:** AX-13 agrees; HIG-accessibility-44 agrees **Grade:** C
- **IMP-foundations-03** Expect a design-tokens file (tokens.json, *.tokens.json, design-tokens*, tokens.css, or a Tailwind config). **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies-with-changes (native theme files) **Grade:** taste
- **IMP-foundations-04** Give a web app icons, a 404 page, social preview images (Open Graph/Twitter) and privacy and terms pages. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** web-only **Grade:** C

## Other crates

- **IMP-question-page-01** (`crates/context/src/question_page.html`) Caption a challenger's catalog image "Inspiration, not your page". **Why (Impeccable):** none stated in the page (new-work-world.md gives the salience reason). **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-hook-01** (`crates/hook/src/hook_lib.rs`, `hook.rs`) Report only the immediate tier on each edit (default `perEditRules: "immediate"`) and defer the rest to the end-of-turn deep pass; em-dash-overuse is advisory. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-distill-01** (`crates/distill/src/lib.rs`, `guards.rs`) Auto-remove only mechanical slop findings (by default codex-grid-background, dark-glow, extreme-negative-tracking, gradient-text, radial-halo, radial-spotlight-glow), dry-run by default, through the engine's own parse rather than raw regexes, skipping any rewrite a guard cannot prove safe. **Why (Impeccable):** "ZERO false removals". **Basis:** tooling **Mobile:** web-only **Grade:** process

## `.claude/skills/impeccable/reference/new-work-world.md` (and the same line in all 22 generated copies)

### Decision page without image generation (copy differs from skill/reference/new-work-world.md)

- **IMP-gencopy-01** When no image generation is available, let the direction cards carry their identity through palette chips and facts, treat that page as complete rather than a lesser version, and demote every challenger's catalog art to a labeled thumbnail. **Why (Impeccable):** salience must encode the verdict, never the accident of which cards have images. **Basis:** process **Mobile:** n/a **Evidence:** none; note that the current source (skill/reference/new-work-world.md) replaces this with "the same cards carry an `html` sketch instead ... the person's real page in that card's own palette, type and material", with catalog art shown only on a card left without one, so the generated copies are one revision behind the source on this rule. **Grade:** process

## `.claude/skills/impeccable/reference/degraded/*.md` (and the same files in every generated copy that ships `reference/degraded/`)

### Inline fallback preamble for subagent roles

- **IMP-gencopy-02** Where the harness has no subagent capability, run the role (asset producer, documenter, finish reviewer, manual-edit applier, motion reviewer) inline: step fully out of the work just finished, adopt only that role file's instructions for the pass, and disclose the substitution in one line of the closing message, outside the output contract. **Why (Impeccable):** none stated beyond keeping the role's independence; where the text addresses a parent agent, "you are both parties": produce the full output contract first, then act on it. **Basis:** process **Mobile:** n/a **Grade:** process

## `demos/landing-demo/PRODUCT.md`

Worked example of Impeccable's PRODUCT.md context file. Structure: `# <product name>`, then `## Register` (one word: `brand`), `## Users`, `## Product Purpose`, `## Brand Personality`, `## Anti-references`, `## Design Principles`, `## Accessibility & Inclusion`. The rules below are the ones the example shows.

### Register, users, purpose

- **IMP-demo-product-01** Declare the surface's register in one word at the top of PRODUCT.md (here `brand`). **Why (Impeccable):** none stated in this file. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-demo-product-02** Describe users concretely, including what they distrust and how fast they reject pattern-matched pages (the example says they close the tab on anything that looks like "AI startup default" within two seconds). **Why (Impeccable):** none stated; it is a persona statement. **Basis:** process **Mobile:** n/a **Values:** two seconds **Evidence:** no evidence found (persona claim, unsourced) **Grade:** process
- **IMP-demo-product-03** State the product purpose and define success in the brand's own terms, not as conversion (here: shared in a group chat). **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process

### Brand personality

- **IMP-demo-product-04** Give a three-word personality and a voice reference; keep claims concrete and verifiable and ration adjectives. **Why (Impeccable):** the brand "trusts the reader's intelligence". **Basis:** taste **Mobile:** applies **Evidence:** RT-09 (concise, objective copy) agrees in spirit **Grade:** taste

### Anti-references

- **IMP-demo-product-05** Avoid the "Fraunces-cream-peach SaaS template": warm cream backgrounds, large italic Fraunces headlines, soft burnt-orange accent, peach gradients. **Why (Impeccable):** novel in early 2025 and "now everywhere". **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-demo-product-06** Avoid three-icon feature tile rows (icon above h3 above paragraph, repeated across equal-width cards with generic single-word feature names). **Why (Impeccable):** "the flattest possible expression of 'we have features'". **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-demo-product-07** Avoid hero superlatives ("All-in-one platform", "in record time", "trusted by 10,000+ teams worldwide"). **Why (Impeccable):** B2B SaaS mad-libs. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-demo-product-08** Avoid the soft-everything aesthetic: rounded corners and soft shadows on every element, polite center-aligned spacing, no edges. **Why (Impeccable):** "no opinions". **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-demo-product-09** Avoid decorative gradient text and glass-blur backdrops. **Why (Impeccable):** already banned by the shared design laws; restated because they are "still the first thing models reach for on brand surfaces". **Basis:** ai-tell **Mobile:** applies **Grade:** taste

### Design principles

- **IMP-demo-product-10** Put distinctiveness over polish: a page that could plausibly run on twenty other companies' domains has failed however clean it looks. **Why (Impeccable):** polish is table stakes; standing out is the job. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-demo-product-11** Prefer specific over generic: real numbers, real product screenshots, real customer names, claims with evidence; no abstract feature taxonomies. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-demo-product-12** Let type weight, scale and rhythm carry hierarchy; reserve animation, gradients and effects for moments that warrant them. **Why (Impeccable):** "earned attention, not decorative attention". **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-demo-product-13** Commit fully or be restrained; never a hedged middle such as a timid centered stack with polite shadows. **Why (Impeccable):** that is "the failure mode this brand exists to avoid". **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-demo-product-14** Speak quietly or loudly as the register requires, never split the difference. **Why (Impeccable):** "Insecurity is what splits the difference." **Basis:** taste **Mobile:** applies **Grade:** taste

### Accessibility & Inclusion

- **IMP-demo-product-15** Meet WCAG 2.2 AA as a minimum across body text, headings and interactive controls. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies-with-changes (WCAG is a web standard; for apps the mapping is informative) **Evidence:** AX-01 agrees; AX-21 broader (apply WCAG to apps deliberately) **Grade:** C
- **IMP-demo-product-16** Honor `prefers-reduced-motion` for any animation. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies-with-changes (system Reduce Motion / Remove animations setting in native apps) **Evidence:** AX-13 agrees **Grade:** C
- **IMP-demo-product-17** Never let colour be the sole carrier of meaning. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** AX-05 agrees **Grade:** C
- **IMP-demo-product-18** Make tap targets at least 44px on mobile. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies-with-changes (44 pt on iOS, 48 dp on Android) **Values:** ≥44px **Evidence:** TT-03 agrees (44 CSS px is the WCAG AAA figure and the iOS default; Android's convention is 48 dp); TT-01 broader (roughly 9-10 mm) **Grade:** C
- **IMP-demo-product-19** Test with screen readers and keep reading order matching visual order. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** AX-08 related (screen reader users navigate by headings), no entry covers reading order **Grade:** C

## `demos/landing-demo/DESIGN.md`

Worked example of Impeccable's DESIGN.md context file. Structure: YAML frontmatter with `name`, `description`, `colors` (named hex tokens), `typography` (roles display, headline, title, body, lede, label, each with fontFamily, fontSize, fontWeight, lineHeight, letterSpacing), `rounded`, `spacing`, and `components` whose properties reference tokens (`{colors.ink}`); then numbered prose sections: 1 Overview (Creative North Star, key characteristics), 2 Colors (Primary, Neutral, Named Rules), 3 Typography (Hierarchy, Named Rules), 4 Elevation (Named Rules), 5 Components, 6 Do's and Don'ts. The page it documents is deliberately the template its PRODUCT.md rejects, so the file also shows how DESIGN.md records current reality while PRODUCT.md records intent.

### Frontmatter and overview

- **IMP-demo-design-01** Record tokens in frontmatter: named colours, typography roles with all five metrics, radii, a spacing scale, and components that reference tokens rather than raw values. **Why (Impeccable):** so the live-mode design panel can render the system accurately. **Basis:** tooling **Mobile:** n/a **Values:** spacing xs 8px, sm 16px, md 24px, lg 32px, xl 56px, 2xl 80px, 3xl 120px; rounded card 20px, icon 14px, pill 999px **Grade:** process
- **IMP-demo-design-02** Open with a named Creative North Star and a short list of key characteristics. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-demo-design-03** Document the current visual reality even when the brand intends to move away from it, and list what the system rejects per PRODUCT.md's anti-references. **Why (Impeccable):** so the panel renders what exists; variants should then diffuse away from it. **Basis:** process **Mobile:** n/a **Grade:** process

### Colors

- **IMP-demo-design-04** Tint every neutral surface toward the brand hue; no pure white, pure black or untinted gray (the Cream-Family Rule). **Why (Impeccable):** "The eye should never read this page as 'default browser.'" **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-demo-design-05** Keep the accent to no more than 10% of any rendered surface (the 10% Accent Rule). **Why (Impeccable):** "Its rarity is the point." **Basis:** taste **Mobile:** applies **Values:** ≤10% **Grade:** taste
- **IMP-demo-design-06** Use the accent decoratively only (eyebrow chip, logo dot, the italic hero word), never as a surface or button background; use a one-step-deeper variant for hover and emphasis. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Values:** accent #c8552b, accent-deep #a8431f **Grade:** taste
- **IMP-demo-design-07** Do not introduce a fourth colour outside the established family without a reason recorded in PRODUCT.md. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process

### Typography

- **IMP-demo-design-08** Set a role-based hierarchy with fixed metrics per role. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies-with-changes (map roles onto Dynamic Type / sp so system scaling works) **Values:** Display Fraunces clamp(48px, 7vw, 88px) 400, line-height 1.05, -0.02em; Headline clamp(36px, 4.5vw, 52px) 400, 1.1; Title 22px 500, -0.01em; Lede Inter 20px 400, 1.55; Body Inter 15–18px 400, 1.55; Label Inter 12px 600, 0.16em uppercase **Evidence:** RT-01 conflicts at the low end (15px body is below the 16 CSS px web default; 12px label sits at the web floor); RT-05 narrower (1.55 is just above the 1.2-1.5 range); RT-06 related (negative tracking used only on display sizes, not body) **Grade:** taste
- **IMP-demo-design-09** Cap body line length at 65–75ch. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies-with-changes (on phones the viewport, not the cap, sets measure; avoid very short lines) **Values:** 65–75ch **Evidence:** RT-04 narrower (capping for comfort is B; the specific range as an optimum is D) **Grade:** B
- **IMP-demo-design-10** Use italic exactly once per page, on one emphasized word in the hero headline (wordmarks excepted) (the One-Italic Rule). **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-demo-design-11** Keep type solid colour; never gradient text or `background-clip: text` (the No-Gradient-Text Rule). **Why (Impeccable):** the hero gradient is a section background, never a typographic effect. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-demo-design-12** Use uppercase, tracked small labels for eyebrows. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Values:** 12px, weight 600, 0.16em, colour accent-deep, 32px bottom margin **Evidence:** RT-14 agrees (all caps acceptable for short labels). Internal tension: the documenter agent describes kickers and eyebrows as elements the craft floor bans; the demo uses one because it is the template example. **Grade:** taste

### Elevation

- **IMP-demo-design-13** Keep surfaces flat: convey depth only by tonal layering, 1px hairline borders and a single backdrop blur on the sticky nav. **Why (Impeccable):** glassmorphism, neon glow and elevation halos are absent by design. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-demo-design-14** Make hover lift a 1px translate, never a shadow. **Why (Impeccable):** the system is flat by default. **Basis:** taste **Mobile:** web-only (hover has no touch equivalent) **Values:** translateY(-1px), 150ms ease **Grade:** taste

### Components

- **IMP-demo-design-15** Make buttons fully rounded, primary ink-on-cream, ghost (transparent, 1px ink border) always paired with a primary, and invert the primary on dark sections. **Why (Impeccable):** inversion is needed because the dark section reverses surface contrast. **Basis:** taste **Mobile:** applies **Values:** radius 999px; padding 14px 28px; nav pill 9px 18px **Grade:** taste
- **IMP-demo-design-16** Style feature cards with a 20px radius, a surface one shade darker than the page, a 1px line border, generous padding and no shadow. **Why (Impeccable):** "cards breathe"; the radius contrast with pill buttons is intentional. **Basis:** taste **Mobile:** applies **Values:** 20px; padding 40px 32px **Grade:** taste
- **IMP-demo-design-17** Put a 56×56px icon tile with a 14px radius, centered above the card heading. **Why (Impeccable):** none stated (PRODUCT.md lists this same tile row as an anti-reference). **Basis:** taste **Mobile:** applies **Values:** 56×56px, 14px radius, 24px bottom margin **Grade:** taste
- **IMP-demo-design-18** Make the nav translucent with a backdrop blur, sticky, with a 1px bottom border and links that darken on hover. **Why (Impeccable):** the blur marks the nav "as living above content". **Basis:** taste **Mobile:** applies-with-changes (hover state does not exist on touch) **Values:** rgba(250, 246, 239, 0.85), blur(10px), links 14px **Evidence:** RT-01 related (14px is below the 16px web default but above the floor) **Grade:** taste
- **IMP-demo-design-19** Set the logo strip as italic serif wordmarks in one row between hairlines. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies-with-changes (six items in one row will not fit a phone width) **Values:** 22px, six wordmarks **Grade:** taste

### Do's and Don'ts

- **IMP-demo-design-20** Make departure-mode variants diffuse away from the template the current page exemplifies. **Why (Impeccable):** PRODUCT.md anti-references that aesthetic. **Basis:** process **Mobile:** n/a **Grade:** process

## `ui/component-review/DESIGN-stage.md`

Design brief for Impeccable's own plan-and-asset review page (a local browser page where a person approves generated assets and code regions).

### Principle and question order

- **IMP-review-stage-01** Make every screen answer one question at the size it deserves, with context available on demand. **Why (Impeccable):** the reviewer must make a handful of visual judgments "quickly and confidently". **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-review-stage-02** Order the flow by the reviewer's questions: what am I doing and how long will it take; is this one right; did they fix what I asked; is anything missing and am I done. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Grade:** process

### Intro

- **IMP-review-stage-03** Open with one skippable intro screen that states the count and the expected time (round 1) or what changed and what approvals are kept (round 2+), with one primary action. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies-with-changes (Enter-to-skip needs a tap equivalent) **Values:** example copy "7 things to check ... About two minutes." **Evidence:** PF-11 related (explain and bound waits) **Grade:** taste

### Stage

- **IMP-review-stage-04** Show one item at a time filling the viewport; for an asset, place the comp crop and the generated asset side by side at equal height, labeled with eyebrows, with no toggles for the common case. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies-with-changes (stacked vertically at narrow widths, see IMP-review-stage-17) **Grade:** taste
- **IMP-review-stage-05** For a plan item, show the comp crop large and tight on the region with one plain sentence ("Will be drawn in code: ..."), and any flag as a quiet vermilion note; no second pane. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-review-stage-06** On a changed item in round 2+, open with the user's own words from the last round as a quote, then Before, After and Comp at equal height; for a reclassified region show the new asset next to the comp crop and the old plan sentence struck through. **Why (Impeccable):** answers "Did they fix what I asked?" **Basis:** taste **Mobile:** applies-with-changes (a three-up will not fit a phone width) **Grade:** taste
- **IMP-review-stage-07** Dock a small comp locator with the region highlighted; open the full map as an overlay on click or C, and treat the map as context, not a second workspace. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies-with-changes (locator moves into the top bar) **Grade:** taste
- **IMP-review-stage-08** Provide a synced loupe (hover magnifies the same relative point on both images) and hold-Space-to-flip between asset and comp in place, with a hint shown once. **Why (Impeccable):** "instant difference-spotting". **Basis:** taste **Mobile:** web-only (hover and hold-key interactions) **Grade:** taste
- **IMP-review-stage-09** Offer a backdrop choice only for transparent assets, defaulting to the comp colour. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-review-stage-10** Put decisions in a bottom, centered bar with the two kit buttons carrying inline key caps and a quiet third action for plan items; after a decision, advance to the next undecided item with a short slide and offer Undo as a toast. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies-with-changes (key caps irrelevant on touch) **Grade:** taste

### Top bar and summary

- **IMP-review-stage-11** Show progress as a row of LEDs, one per item, gold for decided and patina for the current one, each a button with a tooltip for random access; nothing else in the bar. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies-with-changes (tooltips need a non-hover equivalent; LEDs are small targets) **Evidence:** AX-05 possible conflict (decided vs current is distinguished by colour alone in this description); TT-03 related **Grade:** taste
- **IMP-review-stage-12** End with a contact-sheet summary of every item and its decision, the full comp with the question "Anything on the comp we didn't cover?" and a Mark missing tool, then a single primary action ("Approve plan and assets" or "Send notes" with counts). **Why (Impeccable):** replaces a separate checkbox, a persistent Mark missing button and a legend. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-review-stage-13** Keep undecided code regions out of the queue: show them only in the summary overlay and the full map, with "Make it an image" on click. **Why (Impeccable):** so they "never add to the queue". **Basis:** process **Mobile:** applies **Grade:** process

### Visual language, keyboard, narrow widths

- **IMP-review-stage-14** Use only the site kit: paper ground, ink, one hairline rule per boundary, eyebrows for labels, images with a thin rule outline and no card. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-review-stage-15** Animate stage transitions at 240ms and LED fills at 160ms on the kit easing, and respect prefers-reduced-motion. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Values:** 240ms, 160ms **Evidence:** PF-13 agrees (240ms falls in the 150-400 ms convention); AX-13 agrees **Grade:** C
- **IMP-review-stage-16** Use Alumni Sans for the one title per screen and Albert Sans elsewhere; show key caps on the buttons themselves rather than in a hint row. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies-with-changes (key caps are keyboard-only) **Values:** keys Enter, A, N, F, J/K or arrows, C, Space, Cmd+Z, Esc **Grade:** taste
- **IMP-review-stage-17** At narrow widths, stack the comp above the generated image, move the locator into the top bar and make the decision bar sticky at the bottom. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste

## `ui/component-review/README.md`

### Trust and provenance

- **IMP-review-readme-01** Never treat a UI draft or a browser-provided actor name as an authenticated human approval; the trusted host adapter must reject malformed, duplicate or stale submissions and verify identity. **Why (Impeccable):** no permissions decision may rest on a browser-provided name. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-review-readme-02** Refuse paths outside the project; commit feedback atomically, make identical retries idempotent and refuse a second, different response to the same round. **Why (Impeccable):** none stated beyond integrity. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-review-readme-03** When inputs change, create a new round that preserves unaffected approvals, resets inventory completeness and carries missing-region feedback forward; never let old URLs silently switch to a new round's pixels. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-review-readme-04** Mark captures verified only when native capture rendered frozen declared inputs with stable pixels, DOM and network; record counts as evidence but never decide that semantics or fidelity pass. **Why (Impeccable):** provenance for the rendered state, "not a claim that all future interactive states are covered". **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-review-readme-05** Serve generated HTML/SVG in a restrictive CSP sandbox with no scripts, network, form submission or access to approval controls, standalone with `frame-ancestors 'none'`. **Why (Impeccable):** prevents a builder from influencing authoritative feedback. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-review-readme-06** Accept only static PNG, WebP and JPEG and static HTML/CSS/inline SVG; reject animated WebP and scripted, canvas, framed or actively animated components; respect CSS reduced-motion via the browser preference without rewriting styles to make a capture pass. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process

### Repair rounds and feedback

- **IMP-review-readme-07** Derive review history from saved packets, never from filenames or a producer-authored field; disable approval while inspecting a previous round and explain what invalidated an approval (files, geometry or definition). **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-review-readme-08** Keep the inspector a fixed height and retain scroll position on view toggles. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Evidence:** PF-17 agrees in spirit (avoid layout moving under the user) **Grade:** taste
- **IMP-review-readme-09** Show prior requests in a read-only Previous feedback section and open an empty New feedback field; never silently copy prior text into it. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste

### Attention-first navigation

- **IMP-review-readme-10** Give status markers redundant encoding: gold numbered circles need review, subdued checked markers are approved, a pencil means feedback ready to send; shape or icon, text and colour carry the distinction together. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** AX-05 agrees **Grade:** C
- **IMP-review-readme-11** Keep component numbers stable across sorting and filtering. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-review-readme-12** Default the inventory to Needs attention, sort changed and new first, skip decided items on Next, never hide a component because its approval is stale, and require inventory confirmation independently of bulk approval. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Grade:** process

### Plan and asset review (schemaVersion 3)

- **IMP-review-readme-13** Outline regions on the comp by type (generated assets solid, planned-in-code dashed, flagged amber, code regions on hover) and show an asset beside its comp crop at the largest same-scale size, never shrinking a plan band below comp scale. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies-with-changes (hover-only code regions need another trigger on touch) **Values:** up to 4x comp pixels **Grade:** taste
- **IMP-review-readme-14** Offer three decisions per item ("Looks good", "Needs work", "Split into layers" for assets; "Code is fine", "Make it an image", "Something else…" for plan items), with split as the primary alternative when an asset reads as a baked composite. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-review-readme-15** Provide no bulk approval and no completeness checkbox: enable "Approve plan and assets" only when every item is approved with nothing changed or missing, otherwise turn it into "Send changes". **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-review-readme-16** Build controls from the vendored site kit, never local imitations; the site is the source of truth. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process

## `.impeccable/surfaces/crates-context-src-question-page-rs.md`

Worked example of a surface brief (written by `surface-brief write`). Structure: frontmatter `version`, `slug`, `primary_target`, `related_targets`; sections Scope, Direction contract (THESIS, OWN-WORLD, STORY, FIRST VIEWPORT, FORM, FINISH), Authority, Built surface.

### Scope and direction contract

- **IMP-surface-qpage-01** Record each surface's brief as Scope, a Direction contract (THESIS, OWN-WORLD, STORY, FIRST VIEWPORT, FORM, FINISH), Authority (who approved what, and what was cut on purpose) and Built surface facts. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-surface-qpage-02** Design the look picker for someone who is not a designer: per option a whole picture, a plain name, one sentence and one obvious build button; the page explains nothing. **Why (Impeccable):** it replaces a card deck "whose words a first-time user could not read". **Basis:** taste **Mobile:** applies **Evidence:** RT-09 agrees in spirit (concise copy); the claim about first-time users is unsourced **Grade:** taste
- **IMP-surface-qpage-03** Treat a build as unfinished until it has had the finish review, a verdict, DESIGN.md and provenance for every shipping raster. **Why (Impeccable):** "unreviewed and undocumented is unfinished". **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-surface-qpage-04** Cut on purpose the build-path switch, safer and bolder buttons, declined options, spec lines, the card back and the large view on a phone. **Why (Impeccable):** maintainer decision (REN-3035). **Basis:** process **Mobile:** applies-with-changes (no large view on phones) **Grade:** process
- **IMP-surface-qpage-05** Follow `prefers-color-scheme` for the page chrome while pictures keep their own colours in either theme. **Why (Impeccable):** approved in issue #873. **Basis:** platform-convention **Mobile:** applies **Grade:** C

### Built surface

- **IMP-surface-qpage-06** Use neutral chroma-0 paper and ink with muted ink for captions, rules at 12% ink and control borders at 45%; gold only in the logo. **Why (Impeccable):** inherited from the site's paper-and-instruments proposal. **Basis:** taste **Mobile:** applies **Values:** paper oklch(97.8% 0 0), raised oklch(99.5% 0 0), headings oklch(13% 0 0), body oklch(22% 0 0), muted oklch(46% 0 0) **Grade:** taste
- **IMP-surface-qpage-07** Set everything in the system UI stack at 16px/1.5, the heading at 2rem weight 600 (1.625rem on a phone), option names at 1.25rem weight 600, with no font files. **Why (Impeccable):** user-authorized local override; no external font requests. **Basis:** platform-convention **Mobile:** applies **Values:** 16px/1.5; 2rem / 1.625rem; 1.25rem; wordmark 30px tall **Evidence:** RT-01 agrees (16 CSS px web default); RT-05 agrees (1.5) **Grade:** C
- **IMP-surface-qpage-08** Cap content at 1312px, show three options across and one column at 1000px and below, align every card's rows so names and buttons line up, and put a card's sentence and its "Change it" form in one cell so opening the form moves nothing. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Values:** 1312px; 1000px breakpoint **Evidence:** PF-17 agrees (no layout shift under the user) **Grade:** taste
- **IMP-surface-qpage-09** Show pictures whole at their own shape with a hairline and soft shadow and nothing laid over them; caption catalog art "Inspiration, not your page"; show an undrawn picture as a gray field reading "Drawing…" with a slow fade that is off under reduced motion. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Values:** default 1440 × 900 **Evidence:** AX-13 agrees; PF-08 broader **Grade:** taste
- **IMP-surface-qpage-10** Make controls 46px tall with 8px corners; fill only the two build buttons; outline secondary actions; render minor actions as icon plus word with a hover tint; show keyboard focus as a 2px ink outline; disable every control once an answer is posted. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Values:** 46px, 8px, 2px focus **Evidence:** TT-03 agrees (46px exceeds 44 CSS px) **Grade:** taste
- **IMP-surface-qpage-11** Offer a full-window large view on wide screens only, never cropping the picture, with name, Previous, Next, Change it, Build this one and Close beneath. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** web-only (not shown on phones) **Grade:** taste
- **IMP-surface-qpage-12** After a choice keep only that picture under "<name> it is."; while fetching more show empty frames under "Drawing three more…"; on a lost server or missing round say so in the heading with one action. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Evidence:** PF-08 agrees (show status during waits) **Grade:** taste

## `.impeccable/design.json`

Sidecar of the root DESIGN.md (which is assigned elsewhere). Only content not found verbatim in DESIGN.md is extracted here.

### Narrative rules

- **IMP-sidecar-01** Use gold only as jewelry: the mark, a hairline, a lit dot, the tag and the one primary button; never text on paper and never a panel fill. **Why (Impeccable):** none stated beyond IMP-sidecar-02. **Basis:** taste **Mobile:** applies **Values:** kinpaku oklch(84% 0.19 80.46) **Grade:** taste
- **IMP-sidecar-02** Never set gold text on paper; colour text with patina-deep and put on-gold ink on gold fills. **Why (Impeccable):** gold at 84% lightness lands under 2:1 on paper, while patina-deep clears 4.5:1. **Basis:** accessibility-standard **Mobile:** applies **Values:** under 2:1; 4.5:1; patina-deep oklch(46% 0.08 188); on-gold oklch(14% 0.018 95) **Evidence:** AX-01 agrees **Grade:** C
- **IMP-sidecar-03** Use one severity mapping everywhere: AI tell is the gold tag and a lit gold dot, quality is a patina dot and patina-deep text, and vermilion is only for a scan that did not run. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Evidence:** AX-05 agrees (the tag also carries a text label) **Grade:** taste
- **IMP-sidecar-04** Set selectors, counts, section labels and tags in mono; make labels uppercase and tracked. **Why (Impeccable):** "Mono means machine", as in the agent. **Basis:** taste **Mobile:** applies **Values:** 0.12em **Evidence:** RT-14 agrees (caps for short labels) **Grade:** taste
- **IMP-sidecar-05** Treat 11px as the floor for anything functional in dense UI. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies-with-changes (iOS floor 11 pt; Android 11-12 sp) **Values:** 11px **Evidence:** RT-01 conflicts on web (12 px is the web floor there); the same file's Tag component uses 9px, below its own floor **Grade:** C
- **IMP-sidecar-06** Read every value from the `--ks-*` tokens rather than hand-typing oklch. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-sidecar-07** Give every lit indicator the LED glow, and only lit indicators. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Values:** --ks-led 0 0 0 1px oklch(13% 0 0 / 0.12), 0 0 4px oklch(84% 0.19 80 / 0.6) **Grade:** taste
- **IMP-sidecar-08** Do not add a dark theme or a dark section background; tune the seam where the panel meets dark DevTools instead. **Why (Impeccable):** one light theme everywhere; the panel is "a sheet laid on the tool". **Basis:** taste **Mobile:** applies-with-changes (mobile platforms expect dark-mode support) **Evidence:** RT-15 agrees on light default for text-heavy screens **Grade:** taste

### Colour, type, motion and shape metadata

- **IMP-sidecar-09** Make a control's bound (text input edge) clear 3:1, and keep patina for the quality dot and the 2px focus outline, never text. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Values:** edge oklch(13% 0 0 / 0.45), 3:1; focus outline 2px **Evidence:** AX-01 agrees (3:1 for UI components) **Grade:** C
- **IMP-sidecar-10** Animate every colour, border and shadow change on one easing and run hover and state changes at a quick fixed duration. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies-with-changes (no hover on touch) **Values:** --ks-ease cubic-bezier(0.2, 0.8, 0.2, 1); --ks-quick 120ms; switch knob 220ms cubic-bezier(0.3, 0.7, 0.2, 1) **Evidence:** PF-13 broader (covers view transitions, not state changes) **Grade:** taste
- **IMP-sidecar-11** Use small fixed radii by role. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Values:** sm 3px (tags, chips, rows, tool buttons, segmented track), button 10px, pill 999px (switch track) **Grade:** taste
- **IMP-sidecar-12** Size the extension's controls densely. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** web-only (desktop DevTools panel and popup) **Values:** switch 30×18px; tool button 26×26px; button height 40px, 13px; tag min-height 16px, 9px mono; display count 104px; walks headings 2.5rem; title 13px **Evidence:** TT-03 conflicts if reused on touch (26px and 18px are below 44 CSS px); RT-01 conflicts (9px tag) **Grade:** taste

## `README.npm.md`

### Detector summary and exit codes

- **IMP-npm-01** Treat the detector as 63 deterministic rules grouped as AI slop tells, typography, colour and contrast, layout and composition, motion, and quality (tiny body text, cramped padding, long lines, small touch targets). **Why (Impeccable):** none stated; it restates the rule catalogue (crates/live/assets/antipatterns.json, extracted elsewhere). It names Inter and Roboto as overused fonts, while skill/reference/android.md calls Roboto the Android system face. **Basis:** tooling **Mobile:** applies-with-changes (scans HTML/CSS/JSX/TSX/Vue/Svelte, not native code) **Values:** 63 rules **Grade:** process
- **IMP-npm-02** Exit 0 for no primary findings, 1 when a requested target could not be scanned, 2 for primary findings; operational failure wins on a partial multi-target scan. **Why (Impeccable):** so CI can upload findings while failing on unscannable targets. **Basis:** tooling **Mobile:** n/a **Values:** 0 / 1 / 2 **Grade:** process

## `browser-bundle/40-overlay.js`

### Overlay marker design (code comments)

- **IMP-overlay-01** Mark flagged elements with one gold hairline plus a soft outer glow on both light and dark host pages, labeled with ink-on-gold mono tags. **Why (Impeccable):** the hairline holds its shape on light pages and the glow carries it on dark ones; because neither reads as body text, "the pair doesn't need WCAG AA against the page"; the label is about 11.8:1. **Basis:** taste **Mobile:** applies **Values:** oklch(84% 0.19 80.46); glow 0 0 0 3px ... / 0.20, 0 0 12px ... / 0.45; label about 11.8:1 **Evidence:** AX-01 possible conflict (SC 1.4.11 requires 3:1 for graphical objects needed to understand content; the overlay waives contrast for the marker) **Grade:** taste
- **IMP-overlay-02** Deepen gold on hover while preserving chroma. **Why (Impeccable):** dropping chroma "washes the gold into a sand/olive tone". **Basis:** taste **Mobile:** web-only (hover) **Values:** hover oklch(74% 0.18 80) **Grade:** taste
- **IMP-overlay-03** Make the page-level banner a paper bar with ink text, a gold hairline and a lit gold dot, never a full-width gold fill, and give it its own shadow. **Why (Impeccable):** a full-width gold fill "was still upholstery"; the shadow separates it from a dark host page. **Basis:** taste **Mobile:** applies **Grade:** taste

## `browser-bundle/60-offscreen.js`

### Review views

- **IMP-offscreen-01** Offer perceptual review views of a capture (`squint`, `notan`, `weight`) and layout views (`guides`, `boxes`, `gaps`), rendered at most 1280px wide. **Why (Impeccable):** none stated in this file (the views' use is defined in skill references extracted elsewhere; tests/views-eval holds an unrun evaluation protocol for them). **Basis:** tooling **Mobile:** n/a **Values:** VIEW_MAX 1280 **Grade:** process

## `.impeccable/config.json`

### Hook limits and ignores

- **IMP-config-01** Cap per-edit hook output and record every ignore with files, date and reason. **Why (Impeccable):** keeps the hook's feedback bounded; reasons document why a design-system rule does not apply (for example an injected widget with its own type scale). **Basis:** tooling **Mobile:** n/a **Values:** maxFindings 5, maxChars 8000 **Grade:** process

## `skill/hermes-plugin/__init__.py`, `skill/pi-extension/index.js`

### Harness hook adapters

- **IMP-hookadapt-01** Fail open: any error, timeout or missing launcher leaves the harness untouched, and a broken hook must never cost the user a write. **Why (Impeccable):** stated in the code comments. **Basis:** tooling **Mobile:** n/a **Values:** edit pass 5 s (5000 ms), Stop pass 30 s **Grade:** process
- **IMP-hookadapt-02** Run only a launcher from a trusted project install or the user's home install, never one from an untrusted clone. **Why (Impeccable):** an untrusted clone's launcher "is repository code". **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-hookadapt-03** Let the turn-end deep pass continue a run at most four times per run (Pi), and skip per-edit findings entirely on hosts that cannot run the turn-end pass. **Why (Impeccable):** four is the most the engine asks for (deep pass plus three build-completion passes); per-edit findings with no turn-end pass "would be half a hook". **Basis:** tooling **Mobile:** n/a **Values:** MAX_CONTINUES 4; Pi 0.87.0+ **Grade:** process

## `cursor-plugin/README.md`, `vscode/README.md`

### Installation

- **IMP-install-01** Install Impeccable through one method only per workspace or profile. **Why (Impeccable):** duplicate skills and hooks make selection ambiguous and produce duplicate slash-menu entries. **Basis:** tooling **Mobile:** n/a **Grade:** process

## Cross-check against the evidence base

### Docs, CLAUDE.md, NOTICE.md

Conflicts and sharpenings:
- IMP-picks-05 vs TT-03: the live-bar mock-ups size controls at 28-36 px, below the 44 CSS px default TT-03 gives for primary touch controls on mobile web. They are desktop overlay controls, so this matters only if the bar is used on touch screens.
- IMP-picks-06 vs RT-01: 11px uppercase mono tags sit below RT-01's 12 px web floor for any text; RT-14 supports the caps-for-short-labels part.
- IMP-style-07 vs RT-09: STYLE pushes argument out of bullets and into prose; RT-09's design implication favours scannable formatting with bulleted lists for parallel items. Both agree on bullets for parallel items; STYLE adds a taste preference for prose elsewhere.
- IMP-compfid-29 vs AX-01: when a build changes a colour to fix contrast, the comp contract wins at the hero and the fix waits for a later pass. This defers rather than overrides AX-01.
- IMP-clicontract-01 vs AX-13: the static detector evaluates only `prefers-reduced-motion: no-preference`, so reduced-motion styles go unchecked in static scans.
- IMP-claudemd-13 and IMP-clicontract-01/02: the detector, hook and live mode cover web only and run desktop-first by default; native iOS/Android code gets no automated check, and mobile web is checked only when a 390-wide viewport is requested or the comp is portrait.

New specific values (Impeccable's own; no evidence entry covers them):
- Mobile capture frame 390x844 (shot, detect `--viewport` example), desktop 1440x900, static scan 1280×800 (IMP-clicontract-01 to 04).
- Live-mode confirmation auto-dismiss 1.8 s; exit debounce 8 s; 5 reconnect attempts (IMP-adrlive-06, 10).
- Focus ring 1.5px with 2px offset (IMP-picks-04).
- Organic clip-path thresholds (10+ off-grid polygon vertices; 3+ path curves) and buried-raster thresholds (wash stops ≥ 0.9 alpha; raster opacity < 0.15) (IMP-compfid-11, 12).
- Comp-fidelity gates: hero 0.72, plates 0.4 and 1.5x width, 15% detail floor, 25% region cap, 4% invented-ink veto, 95% crop refusal; human pass line 68-73 (IMP-compfid-06 to 30).
- Painted-pixel flag thresholds (18, 0.44) / (28, 0.38) / 60 colours on 64px windows; flat < 2%; rules ≤ 6px or ≥ 80% on 12px runs (IMP-planrev-12, 14).

Unsourced behavioural claims (about people or models, no source given):
- "Smooth uniform rhythm is the deepest AI tell" and that the negation pivot is "now a stronger AI tell than any vocabulary item" (IMP-style-06, 37): claims about how readers perceive prose, no source.
- That the em dash signals decision-avoidance and `delve` is "the most-flagged AI tell of all" (IMP-style-28, 35): no source.
- That engineering words "became AI flavor once they leaked into training data around late 2024" (IMP-style-15): no source.
- That models "over-cautious themselves into safe, underdesigned output when reminded about accessibility at design time" (IMP-claudemd-08): a claim about model behaviour, no study cited.
- That models preserve fields marked deprecated "just in case" unless given the reason, and follow printed engine lines more reliably than file reads (IMP-claudemd-06, 16): no data shown.
- That comps of working screens score 2.0-2.9 against 3-3.5 for code-led builds in blind ratings (IMP-claudemd-07): internal ratings, method and sample not published in the repo.
- That the human pass line sits at 68-73 on comp-diff (IMP-compfid-30): one reviewer, 32 builds.

### extension/

Conflicts:
- IMP-walks-issue-words-26 vs RT-14: the rule (no long passages in capitals) agrees with RT-14, but the card's reason, "People know words by their shape", is the word-shape explanation RT-14 grades F.
- IMP-walks-issue-words-10 vs RT-04: the card says long lines make people lose their place; RT-04 reports that desktop studies found longer lines (up to about 100 characters) read or scanned faster, with capping justified by comfort and preference. On phones RT-04's concern is lines that are too short.
- IMP-ext-popup-02 vs RT-04: the default longest line of 80 (and lax 120) sits above RT-04's 55-75 comfort cap; 120 exceeds every tested length.
- IMP-walks-copy-13 / IMP-walks-panel-02 vs AX-05: women's red-green prevalence is given as 1 in 200 (0.5%); AX-05 says 0.4%. Men agree (1 in 12, about 8%).
- `extension/shared/findings-report.js` FIX_SKILLS names rule ids not in the registry (`everything-centered`, `pure-black-white`, `icon-tile-stacked-above-heading`) and a skill `arrange` that has no reference file in `skill/reference/`; the live rule is `icon-tile-stack` and the layout skill is `layout`. Stale mapping, not a design conflict.
- STORE_LISTING.md says the registry has 62 rules; `crates/foundation/src/registry.rs` and antipatterns.json list 63.

New specific values relative to the evidence base:
- tiny-text threshold 14px (IMP-walks-issue-words-14) matches RT-01's 14 px for task-relevant secondary web text, and is above RT-01's 12 px absolute floor.
- Line-length caps 80 and 120 characters (IMP-ext-popup-02).
- Heat-map bands 0.35 and 0.6; Squint blur 0.7% of width clamped 2-12 px; Notan Otsu split with 85/170 fallback (tooling values, no evidence entry).
- Older-eye simulation: 1.5px blur, contrast 0.74, channel gains 0.94/0.92/0.8; deuteranopia per Machado et al. 2009 severity 1.0 (IMP-walks-sight-01/02). No evidence entry validates these.
- Age-banded prevalence of glasses use and cataract with sources (IMP-walks-panel-02), which AX-07 would accept as quoted-with-source figures.
- Journey viewports: phone 390 x 844, tablet 820 x 1180.
- Contrast of the extension's own badges: amber `#f59e0b` with `#0b0903` ~9.7:1; gold with dark ink ~11.8:1 (both above AX-01's 4.5:1).
- Interaction timings: 160 ms hover rest, 700 ms approval settle window, 500 ms badge-visibility requirement before a Yes counts, 5-minute question timeout.

Unsourced behavioural claims (Impeccable states an effect on people and gives no source):
- Low-contrast text: "some will skip it" (issue-words low-contrast).
- Nested cards are slower to scan; a single card "is quicker to scan".
- Icons let people "tell what it's about before they read it" (side-tab).
- Plain backgrounds let people "go straight to your words" (stripes, grids, halos, spotlight glows).
- Over-long lines make it "easy to lose their place" (line-length).
- Tight leading makes lines "blur into one block".
- Distinctive fonts and colours make "people start to recognize your site" / "remember whose site it is" (overused-font, ai-color-palette, cream-palette).
- Skipped heading levels make screen-reader users "wonder what they missed".
- Text under 14px makes people "lean in or zoom".
- A kicker or eyebrow chip is "easy to skip"; folding it into the heading means one read.
- Gradient text makes some letters stand out less.
- Flat type hierarchy makes it "hard to tell where to look first".
- A heading too close to the text above gets connected "to the wrong part".
- Uniform spacing makes people "work out what goes with what".
- Oversized H1 "leaves little room for what visitors came for".
- Wide tracking makes people "piece the words together"; normal spacing lets them read "whole words at a time".
- All caps: "People know words by their shape" (contradicted, RT-14).
- Justified narrow text impairs smooth reading.
- Grey on colour lets visitors "pass right over" the words.
- Text at the viewport edge makes people lose the start of a line.
- Em dashes make visitors "stop and start".
- Bounce easing makes visitors wait for things to settle.
- A pulsing dot pulls eyes from reading; a blinking cursor makes people wait or try to type.
- Coloured glows pull eyes to edges and away from the words.
- Numbered section labels make visitors look for an order.
- Shape-assembled illustrations look like stand-ins.
- Squint test: "People get a feel for your page in less than a blink" (cites a Google Research blog post; not verified here).
- Heat map: "People notice what looks different from what's around it" (cites Wolfe and Horowitz 2017; not verified here).
- Notan: "Light and dark have a powerful effect on attention" (cites Maureen Stone; not verified here).

### crates/ (outside assigned checks)

Conflicts:
- IMP-palette-12 vs AX-01 and HIG-dark-mode-08: muted secondary text at a 3.5:1 floor is below WCAG AA's 4.5:1 for normal-size text and below Apple's "never below 4.5:1"; it only passes for large text.
- IMP-palette-20 vs AX-01: the rule tells the agent to use white text on fills up to L 0.78 "even if WCAG says dark technically passes"; at the light end of that band white text can fall below 4.5:1, so following it can produce an AA failure.
- IMP-browser-10 vs HIG-text-fields-02: Impeccable (and FI-01) treat a placeholder as never sufficient as the only label; Apple makes the separate label optional.

New specific values or sharpening:
- IMP-palette-10 adds a 7:1 ink target, matching HIG-dark-mode-08's "strive for 7:1" and stricter than AX-01's AA floor.
- IMP-browser-01 adds a 12 px (viewport <= 480 px) / 16 px body-text gutter floor for mobile web; HIG-layout-19 names system margins with no value.
- IMP-browser-12 adds a concrete pixel-sampling method for AX-01 contrast over images (HIG-image-views-03 only says to make sure text contrasts).
- IMP-browser-13 adds a 0.5 px hover/focus layout-shift threshold, related to PF-17 (which concerns load-time shifts).
- IMP-agent-block-04 and IMP-build-phase-03 fix 390 px as the phone check width and 1440 px as desktop.
- IMP-browser-02: chips under 27.5 px tall need 0.25 em glyph air (no evidence entry covers this).

Unsourced claims about how people behave or perceive:
- IMP-palette-15: chroma above 0.23 "glows perceptually and no text on it is readable".
- IMP-palette-18: muddy mid-tone accents "read as weak and can't hold text".
- IMP-palette-20: the Helmholtz-Kohlrausch effect makes dark text on saturated fills "read as muddy"; and saturated action fills "near-universally carry white text" in the wild.
- IMP-palette-05: "The most confident brands in every field ... use literal #ffffff."
- IMP-palette-02: generic mood words "will produce generic palettes".
- IMP-browser-01: a 12 px gutter "is a common mobile setting" (one site cited).
- IMP-align-01: sub-pixel baseline differences "read as fine to the eye"; nothing under 1 px "can't be seen" at 1x.
- Unsourced effectiveness claims (about output, not people): IMP-seed-text-30 "Visualizing a direction before building it measurably strengthens the result"; IMP-concept-seed-03 image comps of working screens "rate below their code-led builds"; IMP-catalog-02 instrument/atmosphere worlds "became costumes" on working screens (internal observation).

### Generated copies, demos, ui, .impeccable, browser-bundle, harness adapters, READMEs

Conflicts or tensions:
- IMP-sidecar-05 vs RT-01: Impeccable's own UI sets 11px as the functional floor; RT-01 gives 12 px as the web floor (11 pt on iOS). The sidecar's Tag component uses 9px, below both.
- IMP-sidecar-12 vs TT-03 / RT-01: extension controls of 26×26px and 30×18px and 9px text are desktop-only; they would conflict with 44 pt / 48 dp and the text floor if reused on touch.
- IMP-demo-design-08 vs RT-01: the demo's 15px lower body bound and 14px nav links are below the 16 CSS px web default; RT-05: 1.55 line-height sits just above 1.2-1.5.
- IMP-overlay-01 vs AX-01: the overlay waives contrast for the gold marker on the grounds it is not body text; AX-01 records SC 1.4.11's 3:1 for graphical objects.
- IMP-review-stage-11 vs AX-05: progress LEDs distinguish decided from current by colour alone in the brief.
- Internal: README.npm.md lists Roboto as an overused font while android.md says Roboto is the system face; the documenter agent says the craft floor bans eyebrows while the demo DESIGN.md specifies one (deliberately, as the template).

New specific values relative to existing entries:
- IMP-demo-product-18 (≥44px mobile tap targets; TT-03), IMP-surface-qpage-10 (46px controls; TT-03), IMP-review-stage-15 (240ms / 160ms; PF-13), IMP-sidecar-02 (gold under 2:1, patina-deep 4.5:1; AX-01), IMP-sidecar-09 (input edge 3:1; AX-01), IMP-demo-design-09 (65–75ch; RT-04), IMP-surface-qpage-07 (16px/1.5; RT-01, RT-05).

Unsourced behavioural claims:
- Taste-aware buyers close the tab within two seconds on anything that pattern-matches to "AI startup default" (IMP-demo-product-02).
- A first-time user could not read the old card deck's words (IMP-surface-qpage-02).
- The reviewer can spot differences "instantly" by flipping images in place (IMP-review-stage-08).
- About two minutes for seven checks (example copy, IMP-review-stage-03).

## Coverage

Total entries: 534.

### Docs, CLAUDE.md, NOTICE.md

| File | Classification | Entries |
|---|---|---|
| docs/STYLE.md | design-content | 45 |
| docs/COMP-FIDELITY.md | design-content (process and tooling with design rulings) | 33 |
| docs/comp-fidelity-review-2026-08-17.json | design-content (evaluation record; rulings only) | 4 |
| docs/COMP-GATE-INTEGRITY.md | design-content (gate rules; process) | 10 |
| docs/NATIVE-CAPTURE.md | design-content (gate rules; process) | 10 |
| docs/PLAN-REVIEW.md | design-content (review criteria; process) | 15 |
| docs/adr-live-variant-mode.md | design-content (tool UI decisions) | 12 |
| docs/picks/ren-2866-live-bar/a-instrument-strip.html, b-field-palette.html, c-two-tier-card.html, base.css, base.js | design-content (design exploration of tool chrome) | 8 (combined) |
| docs/CLI-CONTRACT.md | mostly code-or-build; design content extracted by search | 10 |
| CLAUDE.md | design-content in parts (modes, platform, prose, rule cost); rest code-or-build | 30 |
| NOTICE.md | design-content (provenance only) | 2 |
| docs/ENGINE.md | code-or-build: crate map, bundling, rule-pack API, releases; no design rules found | 0 |
| docs/AGENTS-ENGINE.md | code-or-build (agent configuration JSON interface) | 0 |
| docs/BUNDLE-SIGNING.md | code-or-build (release signing) | 0 |
| docs/CURSOR-PLUGIN.md | code-or-build (install, submission checklist) | 0 |
| docs/DEVELOP.md | code-or-build (build system, source format, placeholders) | 0 |
| docs/HARNESSES.md | code-or-build (harness capability matrix) | 0 |
| docs/PORTING-GUIDE.md | code-or-build (JS-to-Rust porting rules) | 0 |
| docs/RUNTIME-ENV.md | code-or-build (environment variables, account sign-in) | 0 |
| docs/SECURITY-REVIEW.md | code-or-build (threat model; lists context directives, none design rules) | 0 |
| docs/VSCODE-EXTENSION.md | code-or-build (distribution and smoke record) | 0 |
| docs/VUE-ACCEPT.md | code-or-build (verification note) | 0 |
| docs/WINDOWS-SIGNING.md | code-or-build (signing) | 0 |
| docs/openai-plugin-submission.md | code-or-build (submission packet; its test prompts restate skill behaviour already in skill/ references) | 0 |
| docs/images/readme-with.webp, readme-without.webp | code-or-build (images) | 0 |

Total entries in this part: 179.

### extension/

Files with entries:
- extension/walks/panel/issue-words.js: 55
- extension/walks/panel/issue-cards.js: 6
- extension/walks/panel/copy.js: 26
- extension/walks/panel/panel.js: 3
- extension/walks/sight.js: 3
- extension/walks/inspect.js: 2
- extension/walks/consent-rules.js: 2 (vendored DuckDuckGo autoconsent 18.9.0 data catalogue; described by its configuration and result states, not per selector)
- extension/walks/guard.js: 5
- extension/walks/signin.js: 1
- extension/walks/redact.js: 1
- extension/walks/agent.js: 1
- extension/walks/control.js: 1
- extension/walks/badge.js: 2
- extension/walks/toolbar.js: 1
- extension/walks/view.js + extension/walks/handoff.js: 1 (shared entry)
- extension/shared/findings-report.js: 3
- extension/popup/popup.js + extension/popup/popup.html: 2 (shared entries)
- extension/content/focus-overlay.js: 1
- extension/background/service-worker.js: 3
- extension/content/heat-overlay.js: 2
- extension/content/align-overlay.js + extension/content/align-marks.js: 2 (shared entries)
- extension/content/select.js: 1
- extension/account/live/pill.js + outbound.js + sanitize.js: 3 (shared entries)
- extension/STORE_LISTING.md: 3

Total entries: 130.

Files with 0 entries, classified:
- code-or-build (plumbing with no design rule or user-facing heuristic beyond what is recorded above): extension/walks/driver.js (device emulation values recorded under IMP-walks-copy-15; secret-field refusal under IMP-walks-agent-01), extension/walks/page-helpers.js (generated outside the repo; server-named helpers), extension/walks/link.js, extension/walks/net-hold.js (second layer of the write hold, covered by IMP-walks-guard-02), extension/walks/store.js, extension/walks/present.js, extension/walks/worker.js, extension/walks/handoff-content.js, extension/walks/panel/stub.js, extension/walks/panel/tiles.js (signed-out home drawings: "pure ink on white, gold only on the one thing that matters", same gold-marks convention as IMP-walks-issue-words-02), extension/walks/panel/voice.js, extension/walks/mic/mic.js, extension/walks/mic/mic.html, extension/walks/panel/panel.html, extension/walks/panel/panel.css, extension/walks/panel/issue-cards.css, extension/shared/findings-list.js (grouping order recorded under IMP-ext-findings-report-01), extension/shared/build.js, extension/shared/kinpaku.css, extension/shared/panel-kit.css, extension/shared/scan.css, extension/content/content-script.js, extension/content/views-overlay.js (200 ms rest; capture plumbing), extension/popup/popup.css, extension/popup/settings.html, extension/popup/settings.js, extension/popup/words.js (account sign-in strings only), extension/background/chrome-worker.js, extension/account/flow.js, extension/account/session.js, extension/account/update.js, extension/account/waiting.js (30-second check-in, stated in STORE_LISTING), extension/account/welcome.js, extension/account/worker.js, extension/account/live/capture.js, extension/account/live/edits.js, extension/account/live/fence.js, extension/account/live/loop.js, extension/account/live/render.js, extension/account/live/worker.js, extension/offscreen/offscreen.html, extension/manifest.json.
- code-or-build (fonts, images and licences): extension/fonts/* (6 files), extension/icons/* (6 files), extension/walks/panel/intro/*.webp (4), extension/walks/panel/maya/*.webp (3).

### crates/ (outside assigned checks)

Files examined with design content and entries extracted:
- crates/context/src/seed_text.rs: 32
- crates/context/src/concept_seed.rs: 5
- crates/context/src/catalog.rs + roll_selection.rs: 4
- crates/context/src/palette_data.rs + palette.rs: 22
- crates/context/src/taste.rs: 2
- crates/context/src/context_cli.rs: 7
- crates/cli/src/agent_block.rs: 9
- crates/core/src/browser/quality.rs, text_geometry.rs: 3 (IMP-browser-01..03)
- crates/core/src/browser/line_breaks.rs: 2
- crates/core/src/browser/page_checks.rs, element_checks.rs: 4
- crates/core/src/browser/field_label.rs: 1
- crates/core/src/browser/painted.rs, hidden_mockup.rs, text_layers.rs: 1
- crates/core/src/browser/visual.rs + crates/browser/src/screenshot_contrast.rs: 1
- crates/browser/src/hover_shift.rs: 1
- crates/browser/src/consent.rs, overlays.rs, validity.rs: 1
- crates/core/src/instrument/align.rs: 3; optical.rs: 2
- crates/comp-verbs/src/comp_diff.rs: 2; crates/comp/src/hero.rs: 2; crates/comp-verbs/src/build_phase.rs: 4; crates/comp/src/source_pixels.rs: 1 (IMP-build-phase-05)
- crates/foundations-scan/src/lib.rs: 4
- crates/context/src/question_page.html: 1
- crates/hook/src/hook_lib.rs + hook.rs: 1
- crates/distill/src/lib.rs + guards.rs: 1

Total: 116 entries.

Examined, no design content beyond the above (tooling): crates/context/src/design_lookup.rs, doctor.rs, design_compact.rs (design-md-sprawl compaction), staleness*.rs, generate_image.rs (default model gpt-image-2.5-flare), embed_prompt.rs, signals.rs, critique_storage.rs, component_review/* (plan/asset review receipts), serve_question.rs; crates/core/src/browser/driver.rs (design-system colour tolerance 6, radius 0.5 px, brand hue 12 degrees: implementation tolerances of registry design-system rules), background.rs, decorative_text.rs, text_collectors.rs, text_context.rs, snapshot.rs; crates/core/src/instrument/layout.rs; crates/html/src/quality.rs (static port of the same quality checks; browser-only rules do not fire); crates/comp/src/font_fingerprint.rs, font_index.rs, metrics.rs, standout.rs (visual-weight view: surfaces score nothing, marks score by colour distance from their surface), views.rs; crates/comp-verbs/src/font_match.rs, comp_spec.rs, map_inspection.*, displacement.rs, approved_comp.rs; crates/browser/src/motion.rs ("The skill reviewer supplies the craft verdict"), element_measure.rs, fullpage.rs, cdp.rs and the rest; crates/cli/src/agent_lines.rs (prints agent_block lines).

Not examined line by line, classified by crate:
- account (41 files): tooling (OAuth, design sync, persona "journeys" reports whose scoring is server-side; overlaps the extension walks feature)
- agents (10): tooling (harness integration install)
- bundle, common, shot, xtask, wasm (exports only), mcp (21): tooling
- cli (80, other than agent_block.rs/agent_lines.rs): tooling (CLI router, capture, font rendering)
- detect (52, incl. 17 test fixtures): tooling and tests-fixtures
- html (80): tooling (HTML/CSS cascade engine), fixtures
- live (74, excluding antipatterns.json): tooling (live variant mode, accept-time CSS)
- skills (21): tooling (installer, provider commands)
- comp tests/golden and fixtures: tests-fixtures

### Generated copies, demos, ui, .impeccable, browser-bundle, harness adapters, READMEs

- generated copies (22 skill copies, degraded/ role files): 2 entries (IMP-gencopy-01..02)
- demos/landing-demo/PRODUCT.md: 19
- demos/landing-demo/DESIGN.md: 20
- demos/landing-demo/DESIGN.json, index.html, classic/index.html, package.json: 0 (code-or-build; DESIGN.json is the sidecar of the demo DESIGN.md)
- ui/component-review/DESIGN-stage.md: 17
- ui/component-review/README.md: 16
- ui/component-review/*.ts, theme.css, vendor/*, fonts/*: 0 (code-or-build; *.test.ts are tests)
- .impeccable/surfaces/crates-context-src-question-page-rs.md: 12
- .impeccable/design.json: 12
- .impeccable/config.json: 1; .impeccable/live/config.json: 0 (code-or-build)
- README.npm.md: 2
- browser-bundle/40-overlay.js: 3; browser-bundle/60-offscreen.js: 1; other browser-bundle files and README.md: 0 (code-or-build; rule decisions live in crates/core)
- skill/hermes-plugin/__init__.py and skill/pi-extension/index.js: 3 (shared); skill/hermes-plugin/plugin.yaml: 0
- cursor-plugin/README.md and vscode/README.md: 1 (shared)
- .github ISSUE_TEMPLATE/*, PULL_REQUEST_TEMPLATE.md, CODEOWNERS, workflows, dependabot, actions: 0 (code-or-build; contributor process only)
- scripts/** (59 files, including lib/skill-categories.js command taxonomy and token-budget.json): 0 (code-or-build)
- cli/** (7 files): 0 (code-or-build)
- root config files (.bun-version, .gitattributes, .gitignore, Cargo.*, ENGINE_VERSION, LICENSE, biome.json, bun.lock, package.json, rust-toolchain.toml, skills-lock.json): 0 (code-or-build)
- tests/** (2826 files): 0 (tests-fixtures; tests/views-eval/run-experiment.mjs is a vision-model evaluation protocol for the review views with no results in the repo)

