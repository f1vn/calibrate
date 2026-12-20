# Conflicts between the sources

Where Apple's HIG, Google's Material Design and Impeccable give incompatible advice for the same situation, and what the graded research says. IDs point into `apple-hig/`, `material/`, `impeccable/` and `evidence/`.

How to read the **Resolve** column: research grade A or B wins over every guideline. Where research is silent, the platform you ship on wins over Impeccable, because users and app review expect it. Impeccable wins only on web pages where it is not contradicted, and its taste rules are style choices, not findings.

"Differs" (a platform convention that just differs, such as 44 pt vs 48 dp) is listed separately from a true conflict.

## 1. Apple HIG vs Impeccable

| # | Topic | Apple says | Impeccable says | Research | Resolve |
|---|---|---|---|---|---|
| 1 | Dark mode | Respect the systemwide setting; no app-only appearance switch; permanently dark only for rare cases such as media (HIG-dark-mode-01, -02, -05) | Never default to light or dark; let a one-sentence "physical scene" decide (IMP-new-work-38, IMP-floor-39). Its own design system: "do not add a dark theme" (IMP-design-16, -01) | RT-15 (A): dark text on light reads better, especially small text; ship both, follow the system; some low-vision users need dark | Apple + research. Impeccable's rule applies to a single-theme marketing page at most |
| 2 | Springs and bounce | Springs and Bounce are standard system motion; only reduce bounce under Reduce Motion (HIG-accessibility-45, HIG-sf-symbols-22) | Detector flags bounce, elastic and any animation named "spring"; use exponential ease-out (IMP-detect-10) | No study. PF-22: the ban is D (taste), the platform facts are C | Apple on iOS. On web it is taste |
| 3 | Negative letter spacing | SF's own tracking table is negative at body sizes (HIG-typography-20, -36) | Tolerates down to -0.07em, -0.09em on display (IMP-detect-30); floor -0.04em (IMP-floor-11) | RT-06 (B) on custom faces: avoid negative tracking on body text | System font: use Apple's table. Custom font: no negative tracking on body |
| 4 | Line height | Body style 17/22 pt, about 1.29; tight leading allowed in height-constrained rows (HIG-typography-17) | Floor 1.3, recommend 1.5 to 1.7 (IMP-detect-43) | RT-05: 1.3 to 1.5, floor about 1.15 | Apple's Body passes research and fails Impeccable's detector. Do not "fix" system text styles |
| 5 | Touch target | 44x44 pt is the *default* control size, 28x28 pt the *minimum* (HIG-accessibility-27); 12/24 pt spacing (HIG-accessibility-28) | 44x44 pt is the *minimum* (IMP-ios-10); no spacing values; detector never measures targets | TT-01/02 (B): error rates fall up to about 9 to 10 mm; TT-03 | Build 44 pt minimum for primary controls. Impeccable is closer to the research than Apple's 28 pt |
| 6 | Brand colour | Apply accent colour sparingly, reserved for primary actions and status (HIG-branding-03) | Commit colour at page scale; give an Operate shell a committed palette (IMP-new-work-37, IMP-mode-operate-04) | None | Native app: Apple. Web: taste |
| 7 | Custom components | Express brand through familiar components; keep their size, place and behaviour (HIG-branding-07, -09) | "Commit every atom"; a stock component is a lapse (IMP-new-work-62); narrowed by its own Operate/Read rules | Jakob's law is D; NG entries on platform conventions are C | Native app: Apple |
| 8 | Brand fonts | Custom fonts allowed for any text if legible and they support Dynamic Type and Bold Text (HIG-typography-21, -22) | Brand face only in display moments; body stays on SF (IMP-ios-12). Also refuses "platform sans" as a display voice (IMP-floor-35) and lists Roboto, Helvetica, Arial as overused (IMP-detect-03) | RT-12: font choice within normal text faces has small effects; SF and Roboto are safe | Either is acceptable; Impeccable's overused-font list is an AI-tell rule, not legibility |
| 9 | Hard-coded sizes and colours | Text must scale; system styles not required (HIG-typography-22). Custom colours fine with light, dark and increased-contrast variants (HIG-color-04) | No hard-coded point sizes (IMP-ios-11); raw hex "breaks" (IMP-ios-14) | AX-08/AX-22 on scaling | Impeccable overstates Apple. Requirement is scaling and variants, not system tokens |
| 10 | Edge-swipe Back | Games and immersive experiences may defer a system gesture (HIG-gestures-15) | Never disable edge-swipe back (IMP-ios-08) | NG-09/NG-10 (C) | Apple, with the exception kept narrow |
| 11 | Icons | Interface icons and custom symbols are acceptable (HIG-image-views-02, HIG-sf-symbols-41) | SF Symbols only on iOS (IMP-ios-19) | None | Apple |
| 12 | Badges | Tab-bar badges only for critical information (HIG-tab-bars-08) | Badge new or unused features to onboard (IMP-onboard-23) | NG-17: teach at point of use | Apple for tab bars |
| 13 | Tab count | Only number: "five or fewer" for an iPadOS customisable default (HIG-tab-bars-03, -15) | 2 to 5 tabs (IMP-ios-06), reason "working memory" (IMP-rubric-18) | NG-03 (C): 3 to 5, the limit is width and target size, not memory | Use 3 to 5. Impeccable's reason is wrong |
| 14 | Contrast, large text | 3:1 allowed at 18 pt any weight, or bold at any size; sub-minimum defaults OK if an Increase Contrast variant exists (HIG-accessibility-11, -12) | WCAG cut-offs: 24 px, or 18.67 px bold (IMP-detect-39, IMP-colorize-20) | AX-01 (C, WCAG) | Ship to WCAG AA; Apple's table is looser |
| 15 | Muted text | Never below 4.5:1, strive for 7:1 for custom colours (HIG-dark-mode-08) | Muted text at 3.5:1 (IMP-palette-12) | AX-01: 4.5:1 for normal text | Apple + WCAG. 3.5:1 fails AA |
| 16 | Placeholder as label | A separate label is optional (HIG-text-fields-02) | Placeholder is never enough as the only label (IMP-browser-10) | FI-01 (B): placeholders as labels hurt recall and accessibility | Impeccable + research |
| 17 | Text sizes | Minimum 11 pt (HIG-accessibility-09) | Body 12 px or more, ideally 16; UI text 11 px; small print 10 px; "especially on high-DPI" (IMP-detect-49, -50) | RT-01: 11 pt iOS; 12 CSS px web; px is density-independent, so the high-DPI reason is wrong | Sizes roughly agree; drop the high-DPI reason |
| 18 | Hierarchy | Build hierarchy from weight, size and colour (HIG-typography-05) | Detector fires on size steps alone (IMP-detect-04) | RT-19 | Apple; check weight too |
| 19 | Blur animation | Under Reduce Motion, avoid animating into and out of blurs (HIG-accessibility-45) | Reach for blur, backdrop-filter and mask when they run smoothly (IMP-floor-16) | AX-13: evidence split | Honour Reduce Motion |
| 20 | Reading direction | Mirror the interface for right-to-left scripts (HIG-right-to-left-01) | "Natural reading flow: left-to-right, top-to-bottom" (IMP-rubric-41) | RT-10 (B, LTR only) | Apple. Impeccable's own RTL audit rules agree with Apple |
| 21 | Frame budget | 30 to 60 fps for games (HIG-motion-09); ProMotion 120 Hz | 16 ms / 60 fps target (IMP-optimize-22, IMP-overdrive-34) | PF-03: 120 Hz gives 8.3 ms per frame | Budget to the display refresh rate |
| 22 | Materials | Liquid Glass in the control layer, standard materials in content (HIG-materials-02) | Does not separate the two (IMP-ios-17) | None | Apple |
| 23 | Accessibility text test | Test at the Larger Accessibility Text Sizes (HIG-typography-25) | "a large Dynamic Type size" (IMP-ios-25) | AX-08 | Apple: test the largest accessibility size |

**Where they agree** (for contrast): 7:1 as the aim for body text (IMP-audit-05, IMP-palette-10 = HIG-dark-mode-08); one or two prominent buttons per view (IMP-rubric-17 = HIG-buttons-03); as few typefaces as possible (IMP-operate-05 = HIG-typography-07); modals are not the first choice (IMP-operate-27 = HIG-modality-01); empty states should teach (IMP-operate-16 = HIG-writing-19); a shorter animation is not reduced motion (IMP-agent-motion-13 adds this test to HIG-accessibility-44/45).

**Pattern:** most conflicts come from Impeccable being written for distinctive web pages and then carried into native apps. On a native iOS app, Apple's conventions should win almost every time; on a marketing web page, most of Impeccable's taste rules are harmless. The three places where research or a standard beats Apple, and Impeccable sides with the research, are the touch-target minimum (5), the large-text contrast cut-off (14) and placeholder labels (16). On muted text (15) Apple is stricter than Impeccable and is right.

## 2. Three-way hot spots

The topics where all three sources pull in different directions.

| Topic | Apple | Material | Impeccable | Research | Resolve |
|---|---|---|---|---|---|
| Dark mode | Follow the system; no in-app appearance switch (HIG-dark-mode-01, -02) | Support dark, follow the system, but in-app theme controls are "a good idea" (MDA-themes-02, -03). Reasons given: eye strain, battery | Let a "physical scene" pick one; its own system bans dark (IMP-new-work-38, IMP-design-16) | RT-15 (A): light reads better, ship both, follow the system; no measured eye-strain difference. RT-16: battery saving is small at typical brightness | Ship both themes and follow the system. An in-app override is fine on Android and against Apple's advice on iOS. Never use Google's eye-strain or battery reasons |
| Springs and bounce | Standard system motion (HIG-accessibility-45) | Expressive scheme overshoots and bounces by default (MD-motion-physics-02), yet common transitions must not use "bouncy springs" (MD-motion-transitions-18); predictive Back has a subtle overshoot (MDA-predictive-back-06) | Bans bounce and elastic; flags "spring" (IMP-detect-10) | None (PF-22: the ban is taste) | Use each platform's own springs; reduce bounce under Reduce Motion / remove animations. Impeccable's ban is a web style choice |
| Text contrast | 4.5:1 for text to 17 pt; 3:1 at 18 pt or bold; "never below 4.5:1" for custom colours (HIG-accessibility-11, HIG-dark-mode-08) | Colour pairs give an "accessible minimum of 3:1" (MD-color-roles-02); 3:1 for chip labels, button labels, search hints (MD-chips-34, MD-buttons-32, MD-app-bars-13); medium-contrast floor 3:1 (MD-color-system-13) | WCAG AA 4.5:1 (IMP-detect-39), but muted text at 3.5:1 (IMP-palette-12) | AX-01: 4.5:1 for normal text, 3:1 for large text and UI parts | 4.5:1 for any text under large size, whatever Material's tokens claim. Material's own small-text rules (MD-color-advanced-07, MD-typography-21) say the same |
| Line length | No number; readable width (HIG-layout-19) | 40 to 60 characters ideal (MD-breakpoints-11, MD-lists-25, MD-snackbar-19) | 65 to 75ch (IMP-detect-40, IMP-floor-09) | RT-04 (B): no fixed optimum; cap very long lines; keep at least about 30 on a phone | No fixed target. Avoid very long lines on tablets; do not cramp phones |
| Touch target | 44 pt default, 28 pt minimum (HIG-accessibility-27) | 48 dp, 7 to 10 mm (foundations; MD-button-groups-03) | 44 pt / 48 dp (IMP-ios-10, IMP-android-10) | TT-01/02 (B): errors fall up to about 9 to 10 mm | 44 pt iOS, 48 dp Android are both inside the research band. Treat Apple's 28 pt as a floor for secondary controls only |
| Body size and leading | Body 17/22 pt (about 1.29) | Body large 16/24 sp, body medium 14/20 (tokens.md); "about 1.5x" body leading (MD-typography-19); treats 14 as the most-used body size (MD-typography-10) | Leading floor 1.3, aim 1.5 to 1.7 (IMP-detect-43) | RT-01: 16 sp Android body; RT-05: 1.3 to 1.5, floor about 1.15 | Use each platform's body style; do not let Impeccable's detector "fix" Apple's 1.29 |
| Dark-mode text weight | No rule | Lighter text grade in dark mode, thinner light-on-dark icons (MD-typography-28, MD-icons-18) | Add weight on dark (IMP-typeset-20) | RT-15 (A): make small dark-mode text larger and heavier | Impeccable + research. Do not thin text in dark mode |

## 3. Material vs Apple

True conflicts: the same situation, incompatible advice. Platform differences are in section 7.

| # | Topic | Material | Apple | Research | Resolve |
|---|---|---|---|---|---|
| 1 | Search placement | Top of the screen or content (MD-search-09) | Bottom of iPhone when there is room, for reach (HIG-search-fields-15) | TT-11: one-handed reach is real, but NG has no bottom vs top study | Follow the platform |
| 2 | Navigation bar on scroll | May hide on scroll, never while a screen reader is on (MD-nav-bar-23) | Keep the tab bar visible except under a modal (HIG-tab-bars-02) | None | Follow the platform; on Android never hide it for screen-reader users |
| 3 | Secondary pages | Swap the navigation bar for a toolbar (MD-toolbars-07) | Tab bar stays (HIG-tab-bars-02) | None | Follow the platform |
| 4 | Overflow actions | Avoid an app-bar overflow menu; move actions to a toolbar (MD-app-bars-06) | Put extras in a More menu (HIG-toolbars-23) | None | Follow the platform |
| 5 | Confirm button label | Never "Done"; use the verb (Create, Send) (MD-dialogs-25) | "Done" is the standard sheet confirm (HIG-sheets-03) | RT-20: specific verb labels | Verb on both where the action creates or sends something; "Done" only for finishing an edit on iOS |
| 6 | Date picker on phones | Full-screen modal (MD-date-pickers-12); not for distant dates such as birthdays (MD-date-pickers-07) | Show in context, do not switch views (HIG-pickers-04) | FI-16 (C) follows Apple | Follow the platform; on both, use typed entry for birth dates |
| 7 | Time presets | Use a button group, menu or combo box (MD-time-pickers-12) | Keep the picker, set a minute interval (HIG-pickers-05) | None | Follow the platform |
| 8 | Unavailable menu items | Show them disabled (MD-menus-12) | Hide them in context menus (HIG-context-menus-06) | None | Follow the platform |
| 9 | Selected row | No persistent selected state on navigation items (MD-lists-31) | Keep the selected row highlighted in list-detail (HIG-lists-and-tables-03) | None | Highlight in list-detail on both; it shows where you are |
| 10 | Field labels | Never wrap or truncate (MD-text-fields-13) | Labels take as many lines as needed (HIG-typography-29) | AX-06: must survive 200% text | Apple. Allow wrapping |
| 11 | Icons and text size | Icon-only components do not grow with text (MD-writing-14); nav labels stay at 1x, enlarged only in a touch-and-hold tooltip (MD-writing-19) | Enlarge meaningful icons as text grows (HIG-typography-26) | AX-06, AX-08 | Apple. Scale what carries meaning |
| 12 | Ellipsis on menu items | Omit (MD-styleguide-15) | Add when the action needs more input (HIG-menus-05) | None | Follow the platform |
| 13 | RTL progress | Linear and media progress stay left-to-right in Hebrew; circular need not mirror (MD-rtl-07, -08, MD-progress-indicators-20) | Flip progress indicators (HIG-right-to-left-09) | None | Follow the platform |
| 14 | In-app theme switch | "A good idea" (MDA-themes-03) | Do not offer one (HIG-dark-mode-02) | RT-15: follow the system | Follow the platform |
| 15 | Portrait lock | Never lock to portrait (MDA-adapt-layout-03, MDA-postures-01) | Single-orientation apps accepted (HIG-layout-11) | None | Android: support rotation and foldables. iOS: rotation optional |
| 16 | Permission priming | A dismissed priming screen may skip the system dialog (MDA-notifications-17) | Pre-alert screen has one button and always leads to the system alert (HIG-privacy-13, -14) | None | Apple's is the stricter, safer pattern; use it on both |
| 17 | Snackbar timeout | Info-only snackbars auto-dismiss after 4 to 10 s (MD-snackbar-22) | Minimise time-boxed views, prefer explicit dismissal (HIG-accessibility-39) | AX-12: timing must be adjustable | Never put anything the user must act on in a self-dismissing snackbar |
| 18 | Account settings | Keep account management out of settings (MDA-settings-03) | Account options belong in the app's settings (HIG-settings-06) | None | Follow the platform |
| 19 | Unlabelled nav icons | Allowed in some cases (MD-icons-24), yet "must" have labels elsewhere (MD-icons-29) | Include tab labels (HIG-tab-bars-06) | NG-07 (B): labels help | Always label navigation |

## 4. Material vs Impeccable

| # | Topic | Material | Impeccable | Research | Resolve |
|---|---|---|---|---|---|
| 1 | Bounce | See section 2 | | | |
| 2 | Surface colour | Light surface is a tinted tone 98 (MD-color-system-04) | Pure white, zero chroma (IMP-palette-05) | None | Taste; Material on Android |
| 3 | Nested containers | Nest containers, told apart by surface roles (MD-color-roles-12) | Never nest cards (IMP-detect-08, IMP-floor-24) | None | Taste |
| 4 | Drawer | M3 Expressive drops the drawer for the expanded rail (MD-nav-drawer-01) | Still recommends a drawer on tablets (IMP-android-06, IMP-adapt-27) | NG-01: hidden navigation costs discovery | Material; Impeccable is out of date |
| 5 | Rail size | 3 to 7 destinations (MD-nav-rail-01) | Five or fewer, "working memory" (IMP-rubric-18) | NG-03: the limit is space, not memory | Material on wide screens |
| 6 | Focus order | From the bars straight to the FAB, skipping content (MD-fab-24, MD-extended-fab-19) | Focus order matches visual order (IMP-layout-13) | WCAG 2.4.3 (AX) | Test with TalkBack; Material's order is deliberate on Android |
| 7 | Icon-only buttons | Normal for common actions (MD-icon-buttons-01) | Label icons (IMP-rubric-65) | AX-04: accessible names; NG-07: labels help for uncommon icons | Icon-only for universal actions with an accessible name |
| 8 | Easing tokens | The old standard easing system is no longer maintained (MD-motion-easing-01) | Asks for "standard easing and durations" (IMP-android-21) | None | Material; Impeccable is out of date |
| 9 | Crossfade | Fade out fully before fading in (MD-motion-transitions-17) | Fails crossfades whose opacities sum below 0.95 (IMP-agent-motion-06) | None | Platform |
| 10 | Breakpoints | 600 / 840 / 1200 / 1600 dp (MD-breakpoints-01) | 768 / 1024 px or content-driven (IMP-adapt-38, -74) | None | Material on Android, content-driven on web |
| 11 | Translation space | Translations average 1.5x English (MD-globalwriting-03) | Budget 30 to 40% (IMP-harden-11) | None (both unsourced) | Test with real strings |
| 12 | Truncation | An ellipsis with no way to see the full text is inaccessible (MD-writing-10) | Offers plain CSS ellipsis and line clamps (IMP-harden-05) | AX-06 | Material |
| 13 | Spinners | Centre the loading indicator (MD-loading-indicator-10) | Skeletons, not spinners (IMP-operate-15) | PF-10 (D): skeletons "feel faster" is unproven | Either; no spinner under about 1 s (PF-08) |
| 14 | Toasts | Toasts allowed for confirmation (MDA-onboarding-19) | Snackbars, never toasts (IMP-android-20) | None | Either for passive confirmation |
| 15 | Body floor | 12 sp body floor (MDA-accessibility-03) | 16 for ordinary body (IMP-typeset-18) | RT-01: 16 sp default, 12 sp floor | Default 16, never under 12 |
| 16 | Base grid | 8 dp (MD-spacing-01) | 4-unit base (IMP-layout-20) | None | Taste |

## 5. Material vs the graded research

| Material | Research | Note |
|---|---|---|
| Dark theme reduces eye strain and saves battery (MDA-themes-02, MDA-widgets-style-05) | RT-15 (A), RT-16 | No measured eye-strain difference; battery saving is small at typical brightness |
| Lighter text and thinner icons in dark mode (MD-typography-28, MD-icons-18) | RT-15 (A) | Make small dark text larger and heavier, not lighter |
| 3:1 called accessible for text (MD-color-roles-02, MD-chips-34, MD-buttons-32, MD-app-bars-13) | AX-01 | 4.5:1 for normal-size text |
| Floating label inside the field required (MD-text-fields-12) | FI-04 (D), FI-02 | Static label above the field is the evidence default |
| Mark only required or only optional (MD-text-fields-14) | FI-18 (B) | Mark both |
| Hide all navigation behind a menu with over five destinations / modal drawer on phones (MD-nav-bar-07, MD-nav-drawer-07) | NG-01 | Hidden navigation is used less |
| Show a loading indicator from 200 ms (MD-loading-indicator-05) | PF-08 | No spinner for waits under about 1 s |
| Determinate progress must be accurate (MD-progress-indicators-09) | PF-09 | Speeding up toward the end is perceived as faster |
| Skeletons reduce perceived latency (MD-motion-transitions-10) | PF-10 (D) | Unproven |
| 500 to 750 ms emphasized and spring durations for full-screen transitions (MD-motion-easing-02, -07, MD-motion-physics-07) | PF-13 (C) | About 400 ms ceiling on phones |
| Never use capitals, "not accessible" (MD-styleguide-21) | RT-14 | Capitals are fine for short labels |
| Fixed ergonomic zone map (MD-breakpoints-19) | TT-10 (F) | Thumb-zone maps are unmeasured |
| Selection by surface colour alone (MD-selection-01) | AX-05 | Two signals, not colour alone |
| Close control only on full-screen bottom sheets (MD-bottom-sheets-12) | NG-18 | Visible close on every sheet |
| A menu saves space over radio buttons (MD-menus-06) | FI-15 | Show very short option lists |
| Double tap and long press as swipe alternatives (MD-lists-40) | NG-08 | Those are hidden too; the visible more icon is the real alternative |

## 6. Google's research claims

Google cites research more often than Apple, which cites none, but it never names or links a study.
- **M3 Expressive:** eye tracking and focus groups found people spotted key elements "up to 4x faster" (MD-usability-16). No sample, comparison designs or method given.
- **Carousel:** two Material Research Team studies, over 200 participants, five designs (MD-carousel-03 to -06). Not named or linked.
- **Notification writing:** "experiments show" face and hand emoji perform better; "about 20% of users" miss a same-day notification (MD-notifwriting-09, -10, -12).
- **Nielsen Norman Group:** named for the five aspects of usability (MD-usability-02).
- **Disability figure:** WHO and World Bank 2011 for the 15% figure (MDA-accessibility-01); Google's "one in six" gloss is closer to one in seven.

**Grade:** every one of these stays at C at best. An unpublished company study with no method cannot be checked, so it is not graded B.

## 7. Material contradicts itself

- Bouncy springs by default (MD-motion-physics-02), but not in common transitions (MD-motion-transitions-18).
- Navigation labels optional (MD-icons-24), but required (MD-icons-29); drawer labels may truncate, bar and rail labels never.
- 3:1 called accessible (MD-color-roles-02), yet small text needs 4.5:1 (MD-color-advanced-07, MD-typography-21).
- Navigation rail vs bar in medium windows; the rail page shows rails on portrait phones while requiring a bar in compact windows.
- Basic dialogs disable the confirm button until a choice is made; full-screen dialogs never disable it.
- Radio groups: always pre-select one, and a group may start with none selected.
- Alt text limit: 140 characters on one page, 125 on another. Target size: 48 dp, and "48x48 CSS pixels".
- Button labels never wrap, but must fit two lines at 200% text.
- The checkbox keyboard table is a copy of the chips table; the text-field contrast is written "4:5:1".

## 8. Platform differences (not conflicts)

Follow the platform you ship on; do not mix:
- **Targets:** 44 pt vs 48 dp.
- **Back:** iOS has edge-swipe and a Back button in the navigation bar, with no system Back; Android has system Back with predictive animation, plus Up in the app bar.
- **Navigation:** tab bar vs navigation bar / rail.
- **Primary action:** no FAB on iOS vs FAB.
- **Feedback:** no snackbar on iOS vs snackbar.
- **Type:** SF and Dynamic Type vs Roboto / Google Sans and sp scaling; 17 pt vs 16 sp body.
- **Colour:** system and adaptive colours vs dynamic colour from the wallpaper.
- **Dialogs:** up to three alert buttons vs two dialog actions; Cancel/Done text buttons vs verb buttons.
- **Sign-in and review prompts:** each platform's own APIs.
- **Notifications and widgets:** each platform's own anatomy and padding.
