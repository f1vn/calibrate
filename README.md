# CALIBRATE

> Calibrating scan ... 100%

An agent skill that calibrates mobile UI/UX work against the evidence. Every rule is traced to a source and graded by how strong that source is. Behind the rules sit Apple's Human Interface Guidelines, Google's Material Design 3, WCAG 2.2 and the Impeccable design skill, cross-checked against each other and against the research.

## Install

```
npx skills add f1vn/calibrate
```

Then run `/calibrate` in Claude Code. Add `-g` to install it for every project.

## Modes

| Command | What it does |
|---|---|
| `/calibrate audit [screen, file or screenshot]` | Reviews an existing design against the evidence and ends with a scorecard of the checks it actually made |
| `/calibrate myth "<claim>"` | Checks a UX claim or statistic: holds, holds in part, no evidence, contradicted or not covered |
| `/calibrate design [what]` | Guides a new screen or flow, citing the evidence behind each decision |
| `/calibrate conflicts <topic>` | Shows what the research, Apple, Material, WCAG and Impeccable each say, and which to follow |
| `/calibrate fix [screen]` | Audits, then fixes the code: blockers first, smallest change, with a before and after |
| `/calibrate harden [screen]` | Adds the states screens usually miss: loading, empty, error, offline, denied, huge text |
| `/calibrate polish [screen]` | Makes it feel finished, and says which changes are evidence and which are taste |
| `/calibrate flow <task>` | Walks a whole task like sign-up or checkout, finds friction and dark patterns, proposes a shorter flow |

Without a mode, the skill picks one from the request.

Most design guidance given by coding agents is a mix of taste, platform convention and half-remembered "UX laws". Some of it is well supported, some is folklore, and some has been contradicted by the research it claims to come from. This skill separates the three.

Scope: mobile only (iOS apps, Android apps, mobile web).

## How it works

- `evidence/` holds the evidence base: one file per domain, one entry per rule.
- Each entry states the claim, the source, what the source actually found, where it stops applying, and a concrete design implication.
- Each entry carries a grade, so an agent can tell a replicated finding from a platform convention.
- Claims that are popular but unsupported are kept as `MYTH` entries, so the agent stops repeating them.
- `SKILL.md` tells the agent how to use the evidence base to guide new designs and audit existing ones, citing the entry ID and grade for each finding.

## Evidence grades

| Grade | Meaning |
|---|---|
| A | Replicated across multiple independent controlled studies, or a meta-analysis |
| B | One peer-reviewed controlled study, or large-scale systematic usability testing with a published method |
| C | Platform guideline, standard or expert consensus without public supporting data |
| D | Folklore; no supporting evidence found |
| F | Contradicted by evidence |

A grade describes the evidence, not the importance of the rule. A grade C rule from a platform guideline can still be the right thing to follow; the grade says why you are following it.

## Verification rule

Every source in an entry must have been opened and read by whoever wrote the entry. The entry records what was read: full text, abstract only, or not accessible. Entries whose primary source could not be opened are marked `UNVERIFIED` and must not be presented as established.

## Status

Graded evidence compiled 2026-12-18, revised 2026-12-19 against the reference layers, and extended 2026-12-20 with six new domains. 251 entries: 13 at grade A, 113 at B, 75 at C, 24 at D, 26 at F. 50 are myth entries. `evidence/INDEX.md` lists them all.

| Domain | File | Entries |
|---|---|---|
| Touch targets, reach and ergonomics | `evidence/touch-targets.md` | 18 |
| Forms and text input | `evidence/forms-input.md` | 21 |
| Navigation and gestures | `evidence/navigation-gestures.md` | 22 |
| Perceived performance, feedback and motion | `evidence/performance-feedback.md` | 23 |
| Readability, typography and content | `evidence/readability-typography.md` | 21 |
| Accessibility | `evidence/accessibility.md` | 27 |
| Cognition and decision-making | `evidence/cognition.md` | 18 |
| Onboarding, first use and empty states | `evidence/onboarding-empty-states.md` | 19 |
| Notifications and interruptions | `evidence/notifications.md` | 21 |
| Dark patterns and ethical design | `evidence/dark-patterns.md` | 22 |
| Trust, privacy and security | `evidence/trust-privacy.md` | 20 |
| Charts and data display | `evidence/charts-data.md` | 19 |

Fourteen claims were independently re-fetched after the entries were written. Twelve matched their sources; two could not be confirmed either way (the iOS test API name in AX-18 and the WCAG 3 draft wording in AX-02).

## Reference layers

- `apple-hig/`: Apple's Human Interface Guidelines for iPhone and iPad, downloaded 2026-12-18. Every guideline is paraphrased with the reason Apple states, the kind of reason (usability, expectation, accessibility, system behaviour, aesthetic, privacy and trust, business or policy) and any specific values. Apple cites no data for its claims about behaviour; the files list those claims. `design-resources.md` catalogues Apple's design resources page. Those files are Apple's and are not redistributed here.
- `impeccable/`: [Impeccable](https://github.com/pbakaus/impeccable) by Paul Bakaus, Apache License 2.0, extracted at commit 28f5b64 (2026-12-19). Every rule, threshold, detector check, rubric item and process step is paraphrased with its stated reason and labelled by basis (research, platform convention, accessibility standard, performance engineering, taste, AI tell, process, tooling), mobile applicability and grade.

- `material/`: Google's [Material Design 3](https://m3.material.io) guidance (content version 2026-12-17_12-20-16) and the [Android mobile design guides](https://developer.android.com/design/ui/mobile), both downloaded 2026-12-19. About 1,900 entries, each paraphrased with Google's stated reason, kind, values, and its Apple and Impeccable counterpart. Google's research claims are flagged: it names no study. `tokens.md` holds 2,177 numeric token values (type scale, sizes, springs, elevation) resolved from Google's token tables. Material content is Google's; Android design-guide text is licensed CC BY 4.0 per developer.android.com's Content License.
- `wcag/`: [WCAG 2.2](https://www.w3.org/TR/WCAG22/) for mobile. Every success criterion paraphrased with how it applies to phones, native apps (per [WCAG2ICT](https://www.w3.org/TR/wcag2ict-22/)) and mobile web, its values, W3C's stated intent, and its Apple, Material and evidence counterparts. W3C documents are used under the W3C Document License.
- `conflicts.md`: every conflict between Apple, Material, Impeccable and the graded research, with which to follow.

Each file in the three layers ends with a cross-check against the graded evidence. The graded entries carry the result in their **Apple HIG**, **Impeccable** and **Material** fields (added to the original 132 entries; Material: 106 of them). The six domains added on 2026-12-20 carry **Apple HIG** and **Material** fields where they apply.

## Known gaps

- Many papers were readable only as abstracts because publishers blocked full text. Each entry's Verification line says what was read.
- Paywalled Baymard research is represented by its public articles.
- No controlled evidence was found for several common questions, including bottom versus top navigation placement, optimistic UI, long press and pull to refresh. The entries record the absence.
- The six domains added on 2026-12-20 lean more on abstracts than the original six (cognition: 9 of 18 entries rest on abstracts only). Each entry's Verification line says so.
- Mobile-specific evidence is thin for dark patterns, cognition and charts; much of it comes from desktop or online-panel studies, flagged in each entry's Boundary conditions.
- Many Material component measurements live in images; `tokens.md` recovers most numbers but not the motion duration tokens.
