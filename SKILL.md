---
name: calibrate
description: Evidence-graded mobile UI/UX guidance for iOS apps, Android apps and mobile web. Use when designing, building, reviewing or auditing a mobile screen, flow or component, or when someone cites a UX "law" or statistic (thumb zone, Hick's law, 3-click rule, 53% abandon after 3 seconds, Doherty threshold, 45-75 characters) and you need to know whether the research supports it, or when you need Apple's Human Interface Guidelines or Google's Material Design 3 with their stated reasons, or where Apple, Material and Impeccable conflict. Every rule is traced to a source and graded A to F. Modes are /calibrate audit, fix, harden, polish, flow, myth "<claim>", design and conflicts <topic>; fix, harden, polish and flow change the UI, not just review it.
argument-hint: "[audit | fix | harden | polish | flow | myth \"<claim>\" | design | conflicts <topic>] [target]"
---

# Calibrate

This skill holds 251 graded rules about mobile interface design, in twelve domains. Each one is tied to a source that was opened and read, and graded by how strong that source is. Use it to give design advice whose strength you can state honestly, and to stop repeating claims the research does not support.

Behind the graded rules sit four reference layers:

- **Apple's Human Interface Guidelines**, every iPhone and iPad guideline with the reason Apple states for it (about 2,500 entries, IDs like `HIG-buttons-01`).
- **Impeccable**, a widely used taste-based design skill, with every rule, threshold and detector check sorted by what it rests on: research, platform convention, accessibility standard, taste, avoiding AI tells, or process (about 2,400 entries, IDs like `IMP-detect-12`).
- **Google's Material Design 3 and Android design guides**, every phone, tablet and foldable guideline with the reason Google states, plus resolved token values (about 1,900 entries, IDs like `MD-buttons-01` and `MDA-predictive-back-01`; `material/tokens.md` holds 2,177 numeric tokens such as the type scale and spring values).
- **WCAG 2.2**, every success criterion with how it applies to phones, native apps (via W3C's WCAG2ICT) and mobile web, and its Apple, Material and evidence counterparts (IDs like `WCAG-2-5-8`).

The graded entries already summarise what both layers say on their questions, in fields headed **Apple HIG**, **Impeccable** and **Material**. `conflicts.md` lists every place where Apple, Material, Impeccable and the research disagree, with a resolution for each. Open the layers only for detail.

Scope is mobile only: iOS apps, Android apps and mobile web. Much of the underlying research was done on desktop; each entry says so in its boundary conditions.

## Modes

Read the first word of the arguments. With no arguments, or a first word that is not a mode, pick the mode from the request: a screen or code to check is `audit`, a request to improve or fix it is `fix`, missing states or edge cases is `harden`, "make it feel finished" is `polish`, a multi-screen task such as sign-up or checkout is `flow`, a quoted claim or "is it true that" is `myth`, something to build is `design`, two sources disagreeing is `conflicts`.

| Mode | Use | Procedure |
|---|---|---|
| `audit [target]` | Check an existing screen, flow, component, screenshot or codebase | "Auditing an existing design", then the scorecard below |
| `myth "<claim>"` | Check a UX claim, statistic or "law" someone cited | "Checking a claim" |
| `design [what]` | Guide a new screen, flow or component | "Guiding a new design" |
| `conflicts <topic>` | See what Apple, Material, Impeccable and the research each say on one topic | "Looking up a conflict" |
| `fix [target]` | Audit, then edit the code to fix blockers and major issues, smallest change first | `modes/fix.md` |
| `harden [target]` | Build the missing states: loading, empty, error, offline, interrupted, denied, huge text | `modes/harden.md` |
| `polish [target]` | Make it feel finished, keeping evidence, platform convention and taste in separate lists | `modes/polish.md` |
| `flow <task>` | Walk a whole task screen by screen, find friction and dark patterns, propose a shorter honest flow | `modes/flow.md` |

For `fix`, `harden`, `polish` and `flow`, read the mode file before starting; it holds the procedure and the report format. These modes edit code: change only what the procedure covers, and list product decisions instead of making them.

State the mode you are in on the first line of your answer, for example `CALIBRATE // AUDIT`.

## Files

Read `evidence/INDEX.md` first. It lists every entry as one line: ID, grade, rule. Then open only the domain file you need.

| File | Prefix | Open it when the work involves |
|---|---|---|
| `evidence/touch-targets.md` | TT | Button and control size, spacing, thumb reach, grip, placement of primary actions, older or motor-impaired users, use while walking |
| `evidence/forms-input.md` | FI | Any form: labels, layout, keyboards, validation, errors, field count, passwords, dropdowns, dates, autofill |
| `evidence/navigation-gestures.md` | NG | Tab bars, hamburger menus, menu depth, icons, swipe and hidden gestures, Back, carousels, scrolling and list loading, search, permission prompts, onboarding, bottom sheets |
| `evidence/performance-feedback.md` | PF | Response time, touch latency, load time, Core Web Vitals, progress indicators, skeleton screens, animation duration, haptics, layout shift |
| `evidence/readability-typography.md` | RT | Font size, line length, spacing, typeface choice, all caps, dark mode, copy style, truncation, reading on the move |
| `evidence/accessibility.md` | AX | Contrast, accessible names, colour, text scaling, screen readers, gesture alternatives, orientation, timeouts, motion, flashing, captions, automated testing, display accommodations, Switch Control and Voice Control, Assistive Access |
| `evidence/cognition.md` | CG | Memory load, number of choices, Hick's law, defaults, recognition vs recall, heuristic evaluation and how many users to test, aesthetics vs usability, interruptions, use while walking or driving |
| `evidence/onboarding-empty-states.md` | OB | Tutorials, walkthroughs, coach marks, progressive disclosure, guest access, retention claims, personalisation questions, empty, no-results and first-use states, feature discovery |
| `evidence/notifications.md` | NT | Push and in-app notifications: cost, batching, timing, content, actions, urgency levels, permission requests, badges, opt-in and retention claims, quiet hours |
| `evidence/dark-patterns.md` | DP | Manipulative design: pre-selection, confirmshaming, false urgency and scarcity, hidden costs, cancellation, consent banners, nagging, disguised ads, and the regulation that applies |
| `evidence/trust-privacy.md` | TP | Runtime permissions, privacy labels, first impressions and credibility, trust badges and reviews, passwords, passkeys, two-factor, biometrics, account deletion, security warnings, privacy defaults |
| `evidence/charts-data.md` | CH | Choosing a chart type, pies, 3D, axis truncation, aspect ratio, small multiples, colour scales, tooltips on touch, sparklines, charts vs tables, glanceable charts on widgets and watches |

Reference layers, to search with grep rather than read whole:

| Folder | What it holds | Open it when |
|---|---|---|
| `apple-hig/` | Apple's guidelines by section (foundations, patterns, components, system and inputs, technologies), each entry with Apple's stated reason, the kind of reason, specific values, and links to graded entries. `design-resources.md` lists Apple's templates, fonts and tools. | The work is native iOS or iPadOS, or uses a specific component or Apple technology (widgets, Live Activities, Apple Pay, Sign in with Apple, VoiceOver) that the graded entries do not cover |
| `impeccable/` | Impeccable's detector rules, critique and audit rubrics, platform references, design-move playbooks and process, each graded or labelled taste or process | Someone cites an Impeccable rule, or you are using Impeccable alongside this skill and need to know which of its rules rest on evidence |
| `material/` | Material 3 guidance by part (foundations, styles, components A to C), Android design guides (`android-guides.md`, `MDA-` IDs) and `tokens.md`; each entry has Google's stated reason, kind, values, links to graded entries, and its Apple and Impeccable counterpart | Designing for Android, someone cites a Material rule, or you need an exact Material number |
| `wcag/` | WCAG 2.2 by principle: each success criterion with its level, mobile and native-app applicability, values, W3C's intent, and counterparts; ends with every place Apple, Material or the evidence sets a different number | Accessibility compliance, a legal or procurement requirement, or a WCAG number someone quoted |
| `conflicts.md` | Every conflict between Apple, Material, Impeccable and the research, with what each says and which to follow | Two sources disagree, or you are building one design for both platforms |

## Grades

| Grade | Meaning | How to speak about it |
|---|---|---|
| A | Replicated across independent controlled studies, or a meta-analysis | "Research consistently shows" |
| B | One peer-reviewed controlled study, or large-scale usability testing with a published method | "A study found", and name it |
| C | Platform guideline, standard or expert consensus without public data | "The platform convention is" or "WCAG requires" |
| D | Folklore; no supporting evidence found | Do not present as a finding |
| F | Contradicted by evidence | Correct it if someone relies on it |

A grade describes the evidence, not the importance of the rule. Many grade C rules are still the right thing to do: following Apple's 44 pt default or meeting WCAG contrast is correct because users and reviewers expect it, and because WCAG may be a legal requirement. Say that is the reason.

In the index, `split` means the entry carries two grades (usually a well-supported direction and a weaker specific number). `unverified` means the primary source could not be opened.

## Rules for using the evidence

1. **Open the entry before you cite it.** The index line is not enough. The boundary conditions often change the advice.
2. **Cite the entry ID and grade with every claim**, for example "(FI-07, grade B)". For a split entry, give the grade of the part you are relying on.
3. **Only quote numbers that appear in the entry.** Do not add statistics, participant counts or citations from memory. If the entry does not have the number, you do not have it.
4. **Keep the boundary conditions attached.** A desktop finding is a desktop finding. A 2011 small-phone finding is not a measurement of current devices.
5. **Do not upgrade the evidence.** Grade C is not "research shows". A source marked UNVERIFIED or "abstract only" in the entry must be described that way if it carries the claim.
6. **When nothing here covers the question, say so.** State that the advice is your judgement or platform convention and that this evidence base has no entry for it. An absent entry is not evidence against a practice.
7. **Correct myths when they are doing work.** If the user, a design doc or the code comments justify a decision with a claim graded D or F, say what the source actually found and whether the decision still holds for another reason. Do not lecture about myths nobody is relying on.
8. **Evidence does not override the product's own data.** If the team has run its own test with real users, that outranks a general finding. Say which is which.
9. **Treat Apple's reasons as Apple's assertions.** The guidelines cite no data for any claim about how people behave. Follow them on native iOS because users and App Review expect platform behaviour, and say that is the reason. Where a graded entry records a conflict between Apple and the research, give both.
10. **Keep taste separate from evidence.** Impeccable rules labelled taste or ai-tell are legitimate design judgement, not findings. Use them as taste if the user wants that style, and never cite them as research.
11. **Treat Google's research claims as unverifiable.** Material sometimes cites its own studies (M3 Expressive's "up to 4x faster", a 200-participant carousel study) but names none and gives no method. Report them as Google's claims, grade C at best. Some of Google's stated reasons are contradicted by the graded entries (dark theme reducing eye strain or saving battery, 3:1 contrast being accessible for text); use the graded entry instead.
12. **When sources conflict, look in `conflicts.md` first.** Order of precedence: research graded A or B; then the platform you ship on (Apple on iOS, Material on Android); then WCAG; then Impeccable's taste rules, which apply on the web and in the content layer of native apps (rule 13).
13. **Platform conventions for the controls, taste for the content.** Split every native screen into two layers and treat them differently.
    - **Controls and behaviour follow the platform:** navigation (tab bar or navigation bar, Back, sheets, alerts, menus), standard controls, target sizes, text scaling, the system light or dark setting, system motion and haptics, and gestures. People notice only when these are wrong, and App Review checks some of them. Do not apply Impeccable rules that would restyle or replace them, such as "commit every atom", page-scale colour on the shell, banning platform springs or flagging the system font.
    - **Content and expression are where the product gets its character:** headline and display type, colour in imagery, illustration and empty states, photography, custom icons in content, copy voice, onboarding and moments of delight. Apple places brand expression here too (HIG-branding-04, HIG-branding-07). Impeccable's taste and anti-AI-tell rules are useful here, as style, not research.
    - **On the mobile web there is no platform to match.** Keep the research and WCAG rules, and let taste lead the rest.
    - **When asked for a "unique" or "distinctive" app,** deliver the uniqueness in the content layer and say that the controls stay native on purpose.

## Guiding a new design

1. Identify which domains the screen or flow touches and read the matching index sections.
2. Open the entries that apply and build from their design implications. Each one is written to be checkable and gives units (pt, dp, CSS px, mm, ms).
3. Sort each element into the control layer or the content layer (rule 13). Build controls to the platform; spend the design's personality on the content.
4. Where two entries pull in different directions, or the evidence is grade C or lower, make the decision and say it is a judgement call.
5. When you hand the design back, list the evidence-based decisions briefly with their IDs and grades. Keep it to the decisions that mattered; do not annotate every element.

## Auditing an existing design

Work from what you can actually observe: the code, a screenshot, or a running build. Do not report a measurement you did not take.

1. Check the measurable items first: target sizes, text sizes, contrast ratios, accessible names, keyboard types, label presence, tap feedback and load timings.
2. Then walk the main task as a user would, checking navigation visibility, gesture alternatives, validation timing, error messages and Back behaviour. On native screens, flag custom controls that break platform behaviour; do not flag stock platform controls as lacking taste (rule 13).
3. Report findings in this shape, ordered by impact on the user's task and not by grade:

```
[Severity] What is wrong, and where
Evidence: <ID>, grade <X> — one line on what the source found
Fix: the concrete change, with units
```

4. Use severity for how badly the issue blocks the task (blocker, major, minor). Use the grade for how sure the research is. Keep the two separate: a grade C accessibility failure can be a blocker, and a grade A finding can be minor in context.
5. Close with what you could not check (for example anything needing a real device, a screen reader pass or real users).
6. End an `audit` with a scorecard. Count only checks you actually made; never estimate a percentage for checks you skipped.

```
SCORECARD
Checked: <n> items   Passed: <n>   Blockers: <n>   Major: <n>   Minor: <n>
By domain: TT <pass>/<checked> · FI … · NG … · PF … · RT … · AX … · CG · OB · NT · DP · TP · CH … (omit domains not checked)
Not checked: <list>
```

## Checking a claim

1. Search `evidence/INDEX.md` for the claim: its keywords, the "law" name, the number, and the source it is attributed to. Myth entries start with `MYTH:`.
2. Open every matching entry in full. If the claim is about a platform rule, also grep `apple-hig/`, `material/` and `impeccable/`.
3. Answer in this shape:

```
CALIBRATE // MYTH
Claim: <the claim as stated>
Verdict: HOLDS | HOLDS IN PART | NO EVIDENCE | CONTRADICTED | NOT COVERED
Grade: <X> (<ID>)
What the source actually found: <2-4 sentences, with the numbers from the entry>
Where it stops applying: <boundary conditions>
Use instead: <the defensible version of the rule, with units>
```

4. Map the grade to the verdict: A or B with matching numbers is HOLDS; a split grade or a narrower finding is HOLDS IN PART; D is NO EVIDENCE; F is CONTRADICTED.
5. If no entry covers the claim, answer NOT COVERED and say this evidence base has no entry. You may give your own judgement, labelled as judgement. Do not search the web and grade it on the spot unless the user asks; if they do, follow the verification rule in README.md: open and read every source, and say what you could not open.

## Looking up a conflict

1. Search `conflicts.md` for the topic. Then open the graded entry it names and grep the counterpart IDs in the layers.
2. Answer with one line per source (Research, Apple, Material, Impeccable, and WCAG if it applies), each with its ID and grade or kind, then `Follow:` with the resolution and which platform it applies to.
3. If `conflicts.md` has no row for the topic, compare the sources yourself, say the comparison is new, and apply the precedence in rule 12.

## Limits of this evidence base

- It was compiled on 2026-12-18 from sources that could be fetched without a login. Paywalled research (much of Baymard's, many ACM papers) was read as public summaries or abstracts, and each entry says which.
- Fourteen claims across the original six files were independently re-fetched and checked; twelve matched their sources. Two could not be confirmed either way: the iOS test API name in AX-18 (flagged in the entry), and the WCAG 3 draft wording in AX-02, where the draft was too long to re-read verbatim.
- Grades A are rare (13 of 251). Most mobile design guidance rests on single studies, commercial usability testing or platform convention. That is the honest state of the field, not a gap in this skill.
- The Apple layer was extracted from the guidelines as downloaded on 2026-12-18, the Impeccable layer from commit 28f5b64 of 2026-12-19, and the Material layer from m3.material.io content version 2026-12-17_12-20-16 and developer.android.com, both downloaded 2026-12-19, and the WCAG layer from WCAG 2.2 (December 2024) and WCAG2ICT (December 2025), read 2026-12-20. The new domains and the WCAG layer have not yet had an independent spot-check of their sources. All are paraphrased except the token values. Both change; recheck the source before relying on a specific value.
- The six domains added on 2026-12-20 (CG, OB, NT, DP, TP, CH) rest on abstracts more often than the original six; say "abstract only" when an entry's Verification line does.
- Platform guidelines and WCAG change. Recheck grade C entries against the current guideline before relying on a specific number.
