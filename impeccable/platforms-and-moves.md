# Impeccable extraction: platform references and design-move playbooks

Source: Impeccable by Paul Bakaus (https://github.com/pbakaus/impeccable), Apache License 2.0, clone at commit 28f5b646621cecfd9b632d0064ca1f1bd9cb5076 (2026-12-19). Rules are paraphrased; short quotations are attributed to Impeccable. Per Impeccable's NOTICE.md, `ios.md` and `android.md` are distilled from ehmo's platform-design-skills (MIT) and rewritten.

Method: every rule, threshold, check and step in the assigned files was extracted. Evidence IDs (TT-, FI-, NG-, PF-, RT-, AX-) were opened in `evidence/` before citing; HIG IDs were checked in `apple-hig/`. For each `ios.md` rule the Evidence field states whether Apple's current guidance (as extracted) agrees and flags any value that differs. "No evidence found" means no related entry exists in the evidence base or HIG extraction. Grades follow the evidence base scale; "taste" and "process" mark rules that are not empirical claims. For engineering and convention rules with no evidence entry, C means expert or platform consensus without public data.

---

## `skill/reference/ios.md`

### Scope and mode
- **IMP-ios-01** Apply this reference to native iOS and iPadOS apps built in SwiftUI, UIKit, React Native, Expo or Flutter. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-ios-02** On native, let HIG conformance govern structure, navigation and interaction in every visitor mode, and express brand only through the layer the platform leaves open (tint, type, motion, content). **Why (Impeccable):** the visitor mode "narrows what expression may override" on native. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-color-18 agrees (brand colour as accent); HIG-typography-21 and -22 broader (Apple permits custom fonts generally, provided they are legible and support Dynamic Type) **Grade:** C

### The iOS slop test
- **IMP-ios-03** Judge the app by whether a fluent iPhone user would trust it or pause at off-spec controls; treat "ported from a website" (reinvented navigation bars, custom back gestures, web-shaped buttons, hover-dependent affordances) as the tell. **Why (Impeccable):** these are the marks of a web port. **Basis:** ai-tell **Mobile:** applies **Evidence:** HIG-gestures-05 agrees (do not invent a gesture for a standard action) **Grade:** taste
- **IMP-ios-04** Default to the platform's components and depart only for a reason the user would thank you for. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-motion-01 and HIG-toolbars-07 agree (rely on system components) **Grade:** C

### Layout and structure
- **IMP-ios-05** Lay out inside the safe-area insets; place no controls under the notch, Dynamic Island, home indicator or rounded corners. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-layout-20 agrees (Apple's reason: system UI and hardware such as the Dynamic Island must not obstruct content and controls) **Grade:** C
- **IMP-ios-06** Use a tab bar for 2-5 top-level sections, never for actions. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Values:** 2-5 tabs **Evidence:** HIG-tab-bars-01 agrees (sections, not actions). VALUE DIFFERS: Apple gives no tab count for iPhone ("generally easier to navigate among fewer tabs", HIG-tab-bars-03); its only number is "five or fewer" for a customisable iPadOS tab bar's default list (HIG-tab-bars-15). NG-03 agrees on five as an upper bound (Android's 3-5); the lower bound of 2 has no source **Grade:** C
- **IMP-ios-07** Use a navigation stack for hierarchy and a sheet for self-contained tasks; build no custom global navigation and mix no metaphors. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-gestures-14 agrees (Back button in a top toolbar for hierarchies); HIG-sheets-01 agrees (sheet for a scoped task) **Grade:** C
- **IMP-ios-08** Never disable or overlay the left-edge back gesture. **Why (Impeccable):** it is "muscle memory". **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-gestures-14 agrees (Apple treats the swipe as an accelerator for a visible Back button); HIG-gestures-15 broader (Apple lets a game or immersive experience defer a system gesture in specific circumstances; Impeccable says never); NG-08 agrees (gesture backed by visible control) **Grade:** C
- **IMP-ios-09** Use large titles on top-level screens, collapsing to inline on scroll, and keep deep detail screens inline. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-toolbars-24 agrees on the large title collapsing on scroll; no Apple statement that detail screens must stay inline was found in the extraction **Grade:** C

### Touch targets
- **IMP-ios-10** Make every tappable control at least 44x44 pt, with breathing room between adjacent targets. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Values:** 44x44 pt minimum **Evidence:** VALUE DIFFERS: HIG-accessibility-27 lists 44x44 pt as the "default control size" and 28x28 pt as the "minimum control size"; HIG-accessibility-28 gives about 12 pt padding (bezelled) and about 24 pt (unbezelled) where Impeccable says only "breathing room". TT-03 agrees (convention, records the same default/minimum distinction); TT-01 consistent (9-10 mm research); TT-05 conflicts in part (spacing evidence weak; enlarge hit area first) **Grade:** C

### Typography
- **IMP-ios-11** Use the system text styles (Large Title through Caption) so text follows the user's reading size; hard-code no point sizes. **Why (Impeccable):** text then follows the user's reading size. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** HIG-typography-14 and -24 agree; HIG-typography-22 broader (Apple allows custom fonts and styles if they support Dynamic Type, so a fixed base size that scales is not excluded); AX-06 agrees (honour text scaling) **Grade:** C
- **IMP-ios-12** Keep body, labels and controls on SF Pro / SF Compact and allow a brand face only in display moments. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-typography-33 agrees (SF Pro is the system font); HIG-typography-21 and -22 conflict in part (Apple permits custom fonts for any text if legible and Dynamic Type-aware); HIG-typography-09 broader (New York serif is also a system family, not mentioned); HIG-typography-07 agrees in direction (fewest typefaces) **Grade:** C
- **IMP-ios-13** Set no text below 11 pt; Body is 17 pt. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Values:** 11 pt floor; 17 pt Body **Evidence:** HIG-accessibility-09 and HIG-typography-35 agree (17 pt default, 11 pt minimum; Caption 2 is 11/13 at Large); RT-01 agrees **Grade:** C

### Colour and materials
- **IMP-ios-14** Use semantic system colours (label, secondaryLabel, systemBackground, separator, tint), not raw hex. **Why (Impeccable):** they adapt to Dark Mode and increased contrast automatically; raw hex "breaks there". **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-color-02, -13, -14, HIG-dark-mode-07 and HIG-accessibility-14 agree; HIG-color-04 broader (custom colours are acceptable if each has light, dark and increased-contrast variants) **Grade:** C
- **IMP-ios-15** Treat Dark Mode as a first-class appearance; design and test both. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-dark-mode-03, HIG-color-05 and HIG-accessibility-13 agree; RT-15 agrees (ship both themes, follow system) **Grade:** C
- **IMP-ios-16** Let one tint colour drive interactive elements and do not spend it on decoration. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-color-03 agrees (do not use the interactive colour on noninteractive text); HIG-color-18 agrees (brand as accent); Apple does not say "one" and HIG-sidebars-10 allows sparingly used fixed colours **Grade:** C
- **IMP-ios-17** Use system materials for blur and translucency behind bars and sheets; hand-roll no glassmorphism. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-materials-01, -03 and -11 agree; HIG-materials-02 narrower (Apple now separates Liquid Glass for the control layer from standard materials in the content layer, a distinction Impeccable does not make) **Grade:** C

### Components and controls
- **IMP-ios-18** Use platform controls (switch, segmented control, stepper, system pickers, action sheets, alerts, context menus, swipe actions) rather than reinventing them for flavour. **Why (Impeccable):** reinvention is "the most common native slop". **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-toolbars-07 and HIG-motion-01 agree (prefer standard components) **Grade:** C
- **IMP-ios-19** Use SF Symbols for iconography and do not mix in a web icon set. **Why (Impeccable):** they are baseline-aligned, Dynamic Type-aware, with weight and scale variants. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-sf-symbols-01, -12, -13 and HIG-typography-26 agree on the stated benefits; HIG-image-views-02 and HIG-sf-symbols-41/-43 broader (Apple accepts interface icons and custom symbols) **Grade:** C
- **IMP-ios-20** Choose modality deliberately: a sheet for a focused dismissible sub-task, a full-screen cover for immersion, clear Cancel/Done, and swipe-to-dismiss honoured unless data loss requires a guard. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-sheets-01, -03, -04, -07, -13, -14 and HIG-modality-04, -06 agree; NG-18 agrees on a visible close control alongside the swipe **Grade:** C
- **IMP-ios-21** Use grouped/inset lists for settings-shaped content, not bespoke card stacks. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-lists-and-tables-07 agrees in part (grouped style communicates grouping); HIG-color-23 (grouped backgrounds); Apple does not prohibit cards **Grade:** C

### Motion
- **IMP-ios-22** Use system transitions: push slides, sheets rise, dismiss reverses the entrance. **Why (Impeccable):** custom transitions that fight the navigation model "disorient". **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-motion-01 and HIG-motion-04 agree (a view that slid down is not expected to dismiss sideways); PF-14 agrees (animated transitions help tracking, B) **Grade:** C
- **IMP-ios-23** Honour Reduce Motion by crossfading instead of parallax and large slides. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** HIG-accessibility-44 and -45 agree (replace x/y/z transitions with fades); AX-13 agrees **Grade:** C

### Verifying the build
- **IMP-ios-24** Take screenshots from the Simulator, never a browser, with `xcrun simctl io booted screenshot <path>` (using the UDID from `xcrun simctl list devices booted` when several run), covering every shipped device class (at least one iPhone and, for iPad targets, one iPad). **Why (Impeccable):** display names can collide; the UDID never does. **Basis:** process **Mobile:** applies **Evidence:** HIG-layout-13 agrees (preview on multiple devices) **Grade:** process
- **IMP-ios-25** Include Dark Mode (`xcrun simctl ui booted appearance dark`) and a large Dynamic Type size in the verification pass. **Why (Impeccable):** a large size "catches the truncation a fixed layout hides". **Basis:** process **Mobile:** applies **Evidence:** HIG-typography-25 narrower (Apple says verify with Larger Accessibility Text Sizes on); AX-06 (200%) **Grade:** process
- **IMP-ios-26** State whether evidence came from a simulator or hardware; posture, gestures and performance need hardware. **Why (Impeccable):** simulators give breadth only. **Basis:** process **Mobile:** applies **Evidence:** HIG-design-principles-28 agrees (test in real-world settings) **Grade:** process

## `skill/reference/android.md`

### Scope and mode
- **IMP-android-01** Apply this reference to native Android apps in Jetpack Compose, Android Views, React Native, Expo or Flutter. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-android-02** Let Material Design 3 govern structure, navigation and interaction in every mode; express brand through Material theming (colour roles, type scale, shape, motion). **Why (Impeccable):** native narrows what expression may override. **Basis:** platform-convention **Mobile:** applies **Grade:** C
- **IMP-android-03** If a Material-everywhere cross-platform app also ships to iPhone, still give iOS its safe-area insets, Reduce Motion and edge-swipe back. **Why (Impeccable):** it "still owes iOS its OS guarantees on that hardware". **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-layout-20, HIG-accessibility-44 and HIG-gestures-14 agree **Grade:** C

### The Android slop test
- **IMP-android-04** Judge whether a fluent Android user would trust the app; the most common tell is an iOS app in Android's skin (bottom-only navigation copied from iPhone, a back arrow ignoring system Back, Cupertino switches and dialogs). **Why (Impeccable):** stated as the most common tell. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-android-05** Follow Material 3 components and theme the brand through it. **Why (Impeccable):** "Material 3 is the rulebook". **Basis:** platform-convention **Mobile:** applies **Grade:** C

### Layout and structure
- **IMP-android-06** Use a bottom navigation bar with 3-5 destinations on compact width and a navigation rail or drawer on expanded width; never ship the phone bar untouched on a tablet. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Values:** 3-5 destinations **Evidence:** NG-03 agrees (Android docs: "Three to five destinations" for compact windows); NG-01 related (a drawer hides navigation) **Grade:** C
- **IMP-android-07** Make system Back always work, honouring the predictive Back gesture and the Back button; never trap the user or hijack the gesture. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** NG-09 agrees; NG-10 agrees (edge gestures conflict with system back) **Grade:** C
- **IMP-android-08** Draw edge-to-edge and apply status bar, navigation bar, display cutout and IME insets. **Why (Impeccable):** so content never hides behind system bars or the keyboard. **Basis:** platform-convention **Mobile:** applies **Grade:** C
- **IMP-android-09** Use a top app bar for screen context, paired with a FAB when the screen has a single primary action. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Grade:** C

### Touch targets
- **IMP-android-10** Make every touch target at least 48x48 dp with at least 8 dp between targets. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Values:** 48x48 dp; 8 dp gap **Evidence:** TT-03 agrees (Google: "at least 48x48dp, separated by 8dp of space or more"); TT-05 conflicts in part (spacing effect weak; prefer larger hit areas) **Grade:** C

### Typography
- **IMP-android-11** Map text to Material type-scale roles (Display, Headline, Title, Body, Label, each large/medium/small) and never hand-pick sizes per screen. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** RT-01 agrees (Material 3 scale: Body Large 16 sp ... Label Small 11 sp) **Grade:** C
- **IMP-android-12** Treat Roboto as the system face and theme a brand face in through the type scale, keeping body, labels and controls legible and consistent. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** RT-12 related (system fonts are safe defaults; no serif/sans legibility ranking) **Grade:** C
- **IMP-android-13** Size type in sp, never fixed px. **Why (Impeccable):** so type follows the system font-size setting. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** AX-06 agrees **Grade:** C

### Colour and theming
- **IMP-android-14** Use Material colour roles (primary, on-primary, surface, surface-variant, secondary-container, outline, error) rather than raw hex. **Why (Impeccable):** role tokens resolve light/dark and contrast variants automatically; raw hex breaks. **Basis:** platform-convention **Mobile:** applies **Grade:** C
- **IMP-android-15** Use Dynamic Color (Material You) where it fits, deriving the scheme from the wallpaper on Android 12+, with a static fallback. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Values:** Android 12+ **Grade:** C
- **IMP-android-16** Design and test the dark theme as a first-class scheme, never a quick invert. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** RT-15 agrees (ship both themes); HIG-dark-mode-06 is the iOS analogue (dark is not an inversion) **Grade:** C
- **IMP-android-17** Convey elevation through standard surface tonal levels (plus shadow where appropriate), not arbitrary drop shadows. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Grade:** C

### Components and motion
- **IMP-android-18** Use Material components (filled/tonal/outlined/text buttons, FAB, switches, chips, snackbars, bottom sheets, Material dialogs, navigation bar/rail/drawer); never port iOS controls or invent equivalents. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Grade:** C
- **IMP-android-19** Use one FAB for one primary action; never stack FABs or spend one on a secondary task. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Grade:** C
- **IMP-android-20** Use snackbars for transient feedback (actionable when useful, never a toast for that) and dialogs only for decisions that must interrupt. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** AX-12 narrower (do not auto-dismiss messages containing actions; use `getRecommendedTimeoutMillis()`); AX-15 related (show persistent mode changes rather than brief toasts) **Grade:** C
- **IMP-android-21** Use Material motion patterns (container transform, shared-axis, fade-through) with standard easing and durations, and honour the system Remove animations setting with a crossfade or instant cut. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** PF-13 agrees (use platform tokens); AX-13 agrees (check `ANIMATOR_DURATION_SCALE == 0`; cross-fade or no animation) **Grade:** C

### Verifying the build
- **IMP-android-22** Take screenshots from an emulator or connected device, never a browser, with `adb exec-out screencap -p > <path>` (`adb -s <serial>` when several are attached), covering every shipped device class (at least one phone, plus one tablet for tablet targets). **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-android-23** Include dark theme (`adb shell cmd uimode night yes`) and font scale (`adb shell settings put system font_scale 1.3`) in the pass, reading both settings first and restoring them after, with `-s <serial>` when several targets are attached. **Why (Impeccable):** font scale "catches the clipped labels a fixed layout hides". **Basis:** process **Mobile:** applies **Values:** font_scale 1.3 **Evidence:** AX-06 conflicts in part (AX-06 asks for 200% text scaling without clipping; a 1.3 check does not reach it) **Grade:** process
- **IMP-android-24** State whether evidence came from an emulator or hardware; gestures, refresh rates and performance need hardware. **Why (Impeccable):** emulators give breadth only. **Basis:** process **Mobile:** applies **Evidence:** PF-03 related (frame budgets differ at 60 and 120 Hz) **Grade:** process

## `skill/reference/adapt.md`

### Setup and framing
- **IMP-adapt-01** Before adapting, obtain the target platforms/devices and usage contexts. **Why (Impeccable):** listed as additional context needed. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-adapt-02** Treat adaptation as rethinking the experience for the new context, not scaling pixels. **Why (Impeccable):** "The trap is treating adaptation as scaling." **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-adapt-03** Use this file for web only (mobile web included) and route native projects (`ios`/`android`/`adaptive`) to adapt.native.md. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process

### Assess adaptation challenge
- **IMP-adapt-04** Identify the source context: what it was designed for, its assumptions (large screen, mouse, fast connection), and what works. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-adapt-05** Characterise the target context: device (mobile, tablet, desktop, TV, watch, print), input (touch, mouse, keyboard, voice, gamepad), screen constraints, connection (fast wifi, slow 3G, offline), usage (on-the-go vs desk, glance vs focused reading) and user expectations. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-adapt-06** List what will not fit, what will not work (hover on touch, tiny targets) and what is inappropriate (desktop patterns on mobile and the reverse). **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Grade:** process

### Mobile adaptation (desktop to mobile)
- **IMP-adapt-07** On mobile use a single column, vertical stacking and full-width components instead of multi-column, side-by-side and fixed widths. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** FI-05 agrees for forms (B, desktop data); RT-04 agrees (avoid multi-column text on phones) **Grade:** C
- **IMP-adapt-08** Use bottom navigation instead of top/side navigation on mobile. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** TT-15 (bottom placement is convention plus reach inference; "proven" is D); NG-03 agrees (persistent bar, C) **Grade:** C
- **IMP-adapt-09** Make touch targets at least 44x44px and not hover-dependent. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Values:** 44x44px **Evidence:** TT-03 agrees (44 CSS px, WCAG 2.5.5 AAA); TT-02 (24 CSS px is the AA floor) **Grade:** C
- **IMP-adapt-10** Use swipe gestures where appropriate (lists, carousels). **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** NG-08 narrower (a swipe must never be the only route); NG-11 narrower (carousels are low-visibility; no auto-advance) **Grade:** C
- **IMP-adapt-11** Use bottom sheets instead of dropdowns. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** NG-18 narrower (visible close, Back dismisses, no stacking); FI-15 broader (for very short or long lists prefer visible options or type-ahead over any picker) **Grade:** C
- **IMP-adapt-12** Design thumbs-first, keeping controls within thumb reach. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** TT-11 agrees (B); TT-09 broader (three grips, not one) **Grade:** B
- **IMP-adapt-13** Give mobile larger tap areas with more spacing. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** TT-01 agrees on size (A); TT-05 conflicts in part (spacing has weak evidence; spend space on hit area first) **Grade:** B
- **IMP-adapt-14** Use progressive disclosure rather than showing everything at once. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** no evidence found **Grade:** C
- **IMP-adapt-15** Prioritise primary content and put secondary content in tabs or accordions. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-adapt-16** Write shorter, more concise text for mobile. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** RT-09 agrees (B); RT-08 related (no comprehension penalty on phones, so do not cut needed content) **Grade:** B
- **IMP-adapt-17** Use larger text on mobile, 16px minimum. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Values:** 16px **Evidence:** RT-01 agrees for body text (16 CSS px is the browser default, convention C; "research-proven 16 px" is D; RT-01's floor for any text is 12 CSS px) **Grade:** C
- **IMP-adapt-18** Use a hamburger menu or bottom navigation on mobile. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** NG-01 conflicts (B: hiding all navigation behind a menu icon hurts use; show the top destinations); NG-02 (D: the "halves engagement" figure is a myth, but the direction stands) **Grade:** F (for the hamburger option as an equal alternative)
- **IMP-adapt-19** Reduce navigation complexity on mobile. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Evidence:** NG-04 related (do not justify cutting options by Hick's law); NG-05 related (no universal broad-vs-deep rule) **Grade:** taste
- **IMP-adapt-20** Use sticky headers for context. **Why (Impeccable):** for context. **Basis:** taste **Mobile:** applies **Evidence:** no evidence found **Grade:** taste
- **IMP-adapt-21** Keep a back button in the navigation flow. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** NG-09 agrees; HIG-gestures-14 agrees **Grade:** C

### Tablet adaptation
- **IMP-adapt-22** On tablets use two-column layouts (not single or three-column). **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-adapt-23** On tablets use side panels for secondary content and master-detail (list + detail) views. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-tab-bars-14 related (sidebar on iPad) **Grade:** C
- **IMP-adapt-24** Adapt tablet layouts to portrait and landscape. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** AX-11 agrees (support both orientations) **Grade:** C
- **IMP-adapt-25** On tablets support both touch and pointer. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Grade:** C
- **IMP-adapt-26** Keep 44x44px targets on tablets but allow denser layouts than on phones. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Values:** 44x44px **Evidence:** TT-03 agrees **Grade:** C
- **IMP-adapt-27** Use side navigation drawers on tablets. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** NG-01 conflicts in part (hidden navigation hurts; persistent side navigation is the supported form) **Grade:** C
- **IMP-adapt-28** Use multi-column forms on tablets where appropriate. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Evidence:** FI-05 conflicts (B: single-column forms; only tightly related short inputs share a row; desktop evidence) **Grade:** F

### Desktop adaptation
- **IMP-adapt-29** On desktop use multi-column layouts and several information panels at once. **Why (Impeccable):** use horizontal space. **Basis:** taste **Mobile:** web-only **Grade:** taste
- **IMP-adapt-30** On desktop keep side navigation always visible. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** web-only **Evidence:** NG-01 agrees (visible navigation, B) **Grade:** B
- **IMP-adapt-31** Use fixed widths with max-width constraints; do not stretch to 4K. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** web-only **Values:** 4K **Evidence:** RT-04 agrees (cap reading width for comfort on wide layouts) **Grade:** B
- **IMP-adapt-32** On desktop add hover states for extra information, keyboard shortcuts, right-click context menus, drag and drop where helpful, and multi-select with Shift/Cmd. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** web-only **Grade:** C
- **IMP-adapt-33** On desktop show more upfront (less progressive disclosure), data tables with many columns, richer visualisations and more detailed descriptions. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** web-only **Grade:** taste

### Print and email adaptation
- **IMP-adapt-34** For print, break pages at logical points, remove navigation, footer and interactive elements, use black and white or limited colour, and leave margins for binding. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** web-only **Grade:** C
- **IMP-adapt-35** For print, expand shortened content (full URLs, hidden sections), add page numbers, headers and footers, include metadata (print date, page title) and convert charts to print-friendly versions. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** web-only **Grade:** C
- **IMP-adapt-36** For email, use a 600px maximum width, a single column, inline CSS and table-based layouts. **Why (Impeccable):** email client compatibility. **Basis:** platform-convention **Mobile:** web-only **Values:** 600px max **Grade:** C
- **IMP-adapt-37** In email, use large obvious button CTAs rather than text links, no hover states, and deep links to the web app for complex interactions. **Why (Impeccable):** hover is "not reliable" in email. **Basis:** platform-convention **Mobile:** web-only **Grade:** C

### Implement adaptations
- **IMP-adapt-38** Choose breakpoints such as mobile 320px-767px, tablet 768px-1023px, desktop 1024px+, or content-driven ones. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Values:** 320-767px; 768-1023px; 1024px+ **Evidence:** no evidence found (see IMP-adapt-74 for a different set in the same file) **Grade:** C
- **IMP-adapt-39** Adapt layout with CSS Grid/Flexbox, container queries, `clamp()`, media queries and display properties. **Why (Impeccable):** reflow automatically; adapt to container, not viewport. **Basis:** platform-convention **Mobile:** applies **Grade:** C
- **IMP-adapt-40** Increase touch target sizes to at least 44x44px. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Values:** 44x44px **Evidence:** TT-03 agrees **Grade:** C
- **IMP-adapt-41** Add more spacing between interactive elements. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** TT-05 conflicts in part (size matters more than spacing; spacing values are convention) **Grade:** C
- **IMP-adapt-42** Remove hover-dependent interactions. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Grade:** C
- **IMP-adapt-43** Add touch feedback (ripples, highlights). **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** PF-04 agrees (pressed state within 100 ms, B) **Grade:** B
- **IMP-adapt-44** Consider thumb zones; bottom is easier to reach than top. **Why (Impeccable):** stated as the reach claim. **Basis:** research **Mobile:** applies **Evidence:** TT-11 agrees reach is limited and larger phones leave more out of reach (B); TT-10 conflicts with fixed thumb-zone maps (F; people re-grip and touch the centre and upper corners); TT-15 (bottom placement not proven, D) **Grade:** B
- **IMP-adapt-45** Use `display: none` sparingly. **Why (Impeccable):** hidden content still downloads. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-adapt-46** Use progressive enhancement: core content first, enhancements on larger screens. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-adapt-47** Lazy-load off-screen content. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-adapt-48** Use responsive images (`srcset`, `picture`). **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-adapt-49** Transform complex navigation into a hamburger/drawer on mobile. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** NG-01 conflicts (B; NG-01 allows a labelled menu only for items beyond the visible top 4-5) **Grade:** F (when it hides all top-level navigation)
- **IMP-adapt-50** Use a bottom navigation bar for mobile web. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** TT-15 (convention, not proven); NG-03 agrees **Grade:** C
- **IMP-adapt-51** Keep persistent side navigation on desktop. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** web-only **Evidence:** NG-01 agrees **Grade:** B
- **IMP-adapt-52** Use breadcrumbs on smaller screens for context. **Why (Impeccable):** for context. **Basis:** taste **Mobile:** applies **Evidence:** no evidence found **Grade:** taste
- **IMP-adapt-53** Test on real devices; DevTools emulation is a first pass that misses real touch, performance and browser chrome. **Why (Impeccable):** stated. **Basis:** process **Mobile:** applies **Grade:** process

### Avoid
- **IMP-adapt-54** Do not hide core functionality on mobile; if it matters, make it work. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-layout-17 agrees (keep functionality the same across size classes) **Grade:** C
- **IMP-adapt-55** Do not assume desktop means a powerful device. **Why (Impeccable):** consider accessibility and older machines. **Basis:** performance-engineering **Mobile:** web-only **Grade:** C
- **IMP-adapt-56** Do not use different information architecture across contexts. **Why (Impeccable):** it is "confusing". **Basis:** research **Mobile:** applies **Evidence:** HIG-layout-17 and HIG-toolbars-20 agree (consistency across sizes/platforms; no data) **Grade:** C
- **IMP-adapt-57** Do not break platform expectations; mobile users expect mobile patterns. **Why (Impeccable):** stated as user expectation. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-accessibility-02 agrees (familiar, consistent interactions) **Grade:** C
- **IMP-adapt-58** Do not forget landscape on mobile and tablet. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** AX-11 agrees **Grade:** C
- **IMP-adapt-59** Do not use generic breakpoints blindly; use content-driven breakpoints. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-adapt-60** Do not ignore touch on desktop. **Why (Impeccable):** "many desktop devices have touch". **Basis:** platform-convention **Mobile:** web-only **Grade:** C

### Verify adaptations
- **IMP-adapt-61** Test on actual phones, tablets and desktops. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-adapt-62** Test portrait and landscape. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Evidence:** AX-11 related **Grade:** process
- **IMP-adapt-63** Test in Safari, Chrome, Firefox and Edge. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-adapt-64** Test on iOS, Android, Windows and macOS. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-adapt-65** Test with touch, mouse and keyboard. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-adapt-66** Test very small (320px) and very large (4K) screens. **Why (Impeccable):** edge cases. **Basis:** process **Mobile:** applies **Values:** 320px; 4K **Grade:** process
- **IMP-adapt-67** Test on a throttled network. **Why (Impeccable):** slow connections. **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-adapt-68** Exercise every custom control in scope (sliders, drag surfaces, scrollable control strips) in the same batched round as the width checks. **Why (Impeccable):** a before/after slider "can pass every width check above and still refuse to drag on iOS". **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-adapt-69** Tap each custom control, then drag it with the target input method; the drag must complete, not just start. **Why (Impeccable):** none stated beyond the above. **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-adapt-70** Check that a swipe along the page's scroll axis across the control scrolls the page without activating it, and that a drag starting on the control along its axis moves the control; try both. **Why (Impeccable):** neither failure throws an error. **Basis:** process **Mobile:** applies **Evidence:** NG-10 related (gesture conflicts with system edges) **Grade:** process
- **IMP-adapt-71** Say what produced the evidence (emulated viewport, synthesised touch through a browser tool, which engine, or a physical device); screenshots verify layout, never a gesture; report untested items as gaps, not blockers. **Why (Impeccable):** "Chromium is not Safari". **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-adapt-72** Hand off to `impeccable polish` when the adaptation feels native to each context. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process

### Reference material: responsive design
- **IMP-adapt-73** Write mobile-first: base styles for mobile, `min-width` queries to add complexity. **Why (Impeccable):** desktop-first (`max-width`) "means mobile loads unnecessary styles first". **Basis:** performance-engineering **Mobile:** applies **Evidence:** no evidence found **Grade:** C
- **IMP-adapt-74** Let content set breakpoints (start narrow, stretch until the design breaks, add one there); three usually suffice (640, 768, 1024px); use `clamp()` for fluid values. **Why (Impeccable):** "Don't chase device sizes." **Basis:** taste **Mobile:** applies **Values:** 640, 768, 1024px **Evidence:** no evidence found **Grade:** taste
- **IMP-adapt-75** Detect input method with pointer and hover media queries, not screen size. **Why (Impeccable):** screen size does not reveal input (touchscreen laptop, tablet with keyboard). **Basis:** platform-convention **Mobile:** applies **Grade:** C
- **IMP-adapt-76** Pad buttons 8px 16px for fine pointers and 12px 20px for coarse pointers. **Why (Impeccable):** "Larger touch target" for coarse. **Basis:** platform-convention **Mobile:** applies **Values:** 8px 16px; 12px 20px **Evidence:** TT-03 related (the padding values do not themselves state a hit-area size; TT-03 gives 44 CSS px) **Grade:** C
- **IMP-adapt-77** Under `(hover: hover)`, lift a child (`.card-surface`, `translateY(-2px)`) so the card stays the hit area. **Why (Impeccable):** the card stays the hit area. **Basis:** taste **Mobile:** web-only **Values:** -2px **Grade:** taste
- **IMP-adapt-78** Under `(hover: none)`, use an active state instead of hover. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Grade:** C
- **IMP-adapt-79** Never rely on hover for functionality. **Why (Impeccable):** "Touch users can't hover." **Basis:** platform-convention **Mobile:** applies **Grade:** C
- **IMP-adapt-80** Pad with `env(safe-area-inset-*)` on all four sides, with fallbacks such as `max(1rem, env(safe-area-inset-bottom))`. **Why (Impeccable):** notches, rounded corners and home indicators. **Basis:** platform-convention **Mobile:** applies **Values:** 1rem fallback **Evidence:** HIG-layout-20 agrees (native analogue) **Grade:** C
- **IMP-adapt-81** Enable `viewport-fit=cover` in `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`. **Why (Impeccable):** needed for safe-area insets. **Basis:** platform-convention **Mobile:** applies **Evidence:** PF-16 agrees (device-width viewport; the tag omits `user-scalable=no`, as PF-16 requires) **Grade:** C
- **IMP-adapt-82** Use `srcset` width descriptors (400w, 800w, 1200w) with `sizes="(max-width: 768px) 100vw, 50vw"`. **Why (Impeccable):** the browser picks by viewport width and device pixel ratio. **Basis:** performance-engineering **Mobile:** applies **Values:** 400w/800w/1200w; 768px; 100vw/50vw **Grade:** C
- **IMP-adapt-83** Use `<picture>` for art direction (different crops), e.g. `min-width: 768px` wide crop, `max-width: 767px` tall crop, with an `<img>` fallback. **Why (Impeccable):** for different compositions, not just resolutions. **Basis:** performance-engineering **Mobile:** applies **Values:** 768px / 767px **Grade:** C
- **IMP-adapt-84** Adapt navigation in three stages: hamburger + drawer on mobile, horizontal compact on tablet, full with labels on desktop. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** NG-01 conflicts for the mobile stage (B); NG-07 agrees on labels **Grade:** F (mobile stage)
- **IMP-adapt-85** Transform tables into cards on mobile using `display: block` and `data-label` attributes. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-adapt-86** Use `<details>/<summary>` for content that can collapse on mobile. **Why (Impeccable):** progressive disclosure. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-adapt-87** Do not trust DevTools alone; it misses actual touch, real CPU/memory limits, network latency patterns, font rendering differences and browser chrome/keyboard appearance. **Why (Impeccable):** stated. **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-adapt-88** Test on at least one real iPhone, one real Android and a tablet if relevant. **Why (Impeccable):** "Cheap Android phones reveal performance issues you'll never see on simulators." **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-adapt-89** Avoid desktop-first design, device detection instead of feature detection, and separate mobile/desktop codebases. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-adapt-90** Do not ignore tablet and landscape, or assume all mobile devices are powerful. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Evidence:** AX-11 related (orientation) **Grade:** C

## `skill/reference/adapt.native.md`

### Setup and assessment
- **IMP-adapt-native-01** Before adapting, obtain target platforms/devices and usage contexts. **Why (Impeccable):** additional context needed. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-adapt-native-02** Adapt a native design by rethinking it within ios.md / android.md conventions, reading the target platform reference before planning. **Why (Impeccable):** the trap is treating adaptation as scaling. **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-adapt-native-03** Name the source context and its assumptions (phone-only, portrait-only, one platform's idioms, a website). **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-adapt-native-04** Name the target device class (phone, tablet, foldable), orientation, platform and posture (one-handed on the go vs two-handed at rest). **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Evidence:** TT-09 related (three grips, switching) **Grade:** process
- **IMP-adapt-native-05** List what breaks: navigation that does not fit, layouts that stretch instead of restructure, gestures or controls absent on the target. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Grade:** process

### Phone to tablet
- **IMP-adapt-native-06** Restructure rather than stretch, switching structure by size classes (iOS) / window size classes (Android). **Why (Impeccable):** a scaled-up phone UI "is the failure mode". **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-layout-15 agrees **Grade:** C
- **IMP-adapt-native-07** Change navigation shape: tab bar stays or becomes a sidebar on iPad; Android navigation bar becomes a rail or drawer on expanded width. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-tab-bars-13, -14 and HIG-layout-17 agree **Grade:** C
- **IMP-adapt-native-08** Use the width: split view / master-detail, multi-column grids, and popovers where phones used sheets. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-popovers-14 agrees (popovers in wide views, sheets in compact) **Grade:** C
- **IMP-adapt-native-09** Treat multitasking as a size: iPad Split View and Android multi-window can give a phone-width window on a tablet; size-class layout covers both. **Why (Impeccable):** handled "for free" by size classes. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-layout-15 and -16 agree **Grade:** C

### Orientation and foldables
- **IMP-adapt-native-10** Restructure for landscape (side-by-side panes, repositioned controls); never clip or letterbox. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-layout-10 and -14 agree **Grade:** C
- **IMP-adapt-native-11** Lock orientation only when the task truly demands it. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** AX-11 agrees (unless essential); HIG-layout-11 broader (Apple accepts locked apps but asks them to resize well) **Grade:** C
- **IMP-adapt-native-12** On Android foldables, react to posture and hinge via window size classes and test folded, unfolded and tabletop. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Grade:** C

### Platform to platform
- **IMP-adapt-native-13** Translate idioms between iOS and Android, never transplant them, using the mapping table. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Values:** tab bar -> navigation bar/rail/drawer; edge-swipe back, back chevron -> predictive Back; switch, segmented control, system pickers -> Material switch, chips, Material pickers; action sheet -> bottom sheet/Material dialog; SF Symbols, SF Pro, Dynamic Type -> Material Symbols, Roboto, sp; semantic colours, materials -> Material colour roles, tonal elevation; push/sheet transitions -> container transform, shared-axis, fade-through **Grade:** C
- **IMP-adapt-native-14** Rebuild navigation and controls in the target's vocabulary and carry over the brand's expressive layer (palette intent, type accent, motion personality) through the target's theming. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Grade:** C
- **IMP-adapt-native-15** When porting a website, reconform rather than reflow: platform navigation, platform controls, touch-first affordances, Dynamic Type / sp instead of px; the platform slop test is the acceptance bar. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** AX-06 agrees on scalable type **Grade:** C

### Implement and verify
- **IMP-adapt-native-16** Drive structure from size classes / window size classes, never device-model checks. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-layout-15 agrees **Grade:** C
- **IMP-adapt-native-17** Respect safe areas and window insets (notch, hinge, status bar, keyboard) in every new configuration. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-layout-20 agrees **Grade:** C
- **IMP-adapt-native-18** Test on simulators for breadth and real hardware for truth: at least one phone and one tablet per platform, both orientations, split-screen where supported. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Evidence:** HIG-layout-13 agrees **Grade:** process
- **IMP-adapt-native-19** Hand off to `impeccable polish` when the adaptation feels native. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process

### Avoid
- **IMP-adapt-native-20** Do not ship a stretched phone layout on a tablet. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Grade:** C
- **IMP-adapt-native-21** Do not port one platform's controls or navigation onto the other. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Grade:** C
- **IMP-adapt-native-22** Do not hide core functionality on smaller devices. **Why (Impeccable):** "if it matters, make it work". **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-layout-17 agrees **Grade:** C
- **IMP-adapt-native-23** Do not lock orientation to dodge a layout bug. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** AX-11 agrees **Grade:** C
- **IMP-adapt-native-24** Do not trust simulators alone. **Why (Impeccable):** posture, gestures and performance need hardware. **Basis:** process **Mobile:** applies **Grade:** process

## `skill/reference/typeset.md`

### Scope and visitor mode
- **IMP-typeset-01** Improve typography inside the established visual world; replace the identity only if asked. **Why (Impeccable):** typography carries information, hierarchy and voice. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-typeset-02** In Persuade + Experience mode, let display type carry the voice with decisive contrast and responsive scale. **Why (Impeccable):** when the composition benefits. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-typeset-03** In Operate + Read mode, put stability, scanability and measure first; a single well-tuned family and fixed role scale are often right. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Evidence:** HIG-typography-07 agrees (as few typefaces as possible) **Grade:** taste
- **IMP-typeset-04** For native, follow ios.md or android.md including platform scaling and accessibility behaviour. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Grade:** C
- **IMP-typeset-05** Route a typography change that would create a new identity through new-work.md and update DESIGN.md; otherwise preserve confirmed families. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process

### Two isolated assessments
- **IMP-typeset-06** Run the typographic assessment and mechanical scan independently (sub-agent where permitted, otherwise in order) and keep detector findings from anchoring the design assessment. **Why (Impeccable):** avoid anchoring. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-typeset-07** Answer, with a file, selector or computed value, which faces, weights and roles are established, whether they fit, and whether every family is necessary. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-typeset-08** Check that heading, body, label, metadata and data roles are distinguishable at a glance, and flag adjacent sizes or weights too close to carry different jobs. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Evidence:** HIG-typography-05 agrees (vary weight, size, colour for hierarchy) **Grade:** taste
- **IMP-typeset-09** Check for a deliberate role scale and identical repeated roles across screens and states. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-typeset-10** Check body copy stays within a comfortable 45-75 character measure, with line height, paragraph rhythm, contrast and tracking tuned to face, width, language and surface. **Why (Impeccable):** comfort. **Basis:** research **Mobile:** applies-with-changes (on phones the lower bound is what matters; RT-04 sets about 30 characters) **Values:** 45-75 characters **Evidence:** RT-04 agrees as a comfort cap on wide layouts (B) but grades 45-75 as an empirical optimum D; on-screen studies found longer lines read faster **Grade:** B
- **IMP-typeset-11** Stress-test long headings, localisation expansion, zoom, narrow containers, missing weights and font fallback. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-typeset-12** Check that only used font assets load and that fallback metrics, loading strategy and variable-font settings avoid invisible text and disruptive reflow. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Evidence:** PF-17 agrees (prevent layout shift) **Grade:** C
- **IMP-typeset-13** Run `impeccable detect --json --scope type`, inspect dynamic values the detector cannot interpret, and synthesise both passes; a clean scan is a floor, not proof. **Why (Impeccable):** stated. **Basis:** tooling **Mobile:** n/a **Grade:** process

### Set the system
- **IMP-typeset-14** Before editing, state the roles, intended contrast between them, reading measure and density, authoritative faces and weights, and performance/localisation/accessibility constraints. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-typeset-15** Use the fewest roles and families that make the hierarchy unmistakable. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Evidence:** HIG-typography-07 agrees **Grade:** taste
- **IMP-typeset-16** Combine size, weight, space and tone rather than asking size alone to carry hierarchy. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Evidence:** HIG-typography-05 agrees **Grade:** taste
- **IMP-typeset-17** Name roles and tokens by purpose, not value. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste

### Apply
- **IMP-typeset-18** Keep body copy readable and zoomable, with 1rem / 16px as the ordinary web body floor unless a dense role, platform convention or user setting justifies otherwise. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies-with-changes (native: 17 pt iOS / 16 sp Android) **Values:** 1rem / 16px **Evidence:** RT-01 agrees (16 CSS px is the browser default, C; not research-derived) **Grade:** C
- **IMP-typeset-19** Keep prose within 45-75ch and give wider lines more leading. **Why (Impeccable):** "wider lines generally need more leading". **Basis:** research **Mobile:** applies-with-changes (phone lines rarely reach 45ch at large text sizes; RT-04 floor about 30) **Values:** 45-75ch **Evidence:** RT-04 as in IMP-typeset-10; HIG-typography-16 agrees (loose leading for wide columns); RT-05 broader (the long-line leading benefit is untested) **Grade:** C
- **IMP-typeset-20** On dark surfaces give light text slightly more line height, a touch more tracking and, when needed, one step more weight. **Why (Impeccable):** compensates "on all three perceptual axes". **Basis:** research **Mobile:** applies **Evidence:** RT-15 agrees in direction for size and weight (light-on-dark is harder, especially small; A for the polarity effect); the tracking and leading compensations are not tested there; RT-06 no conflict (it forbids only negative tracking) **Grade:** C
- **IMP-typeset-21** Tune line height to face, width, language and contrast rather than a universal ratio. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** RT-05 agrees that no precise optimum is supported (B; avoid below about 1.15 and above about 1.8) **Grade:** B
- **IMP-typeset-22** Keep repeated roles consistent across screens and states. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Evidence:** HIG-typography-06 related **Grade:** taste
- **IMP-typeset-23** Use numeric, tabular, code and label font features when the content benefits. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-typeset-24** Load only used font assets and weights, provide metric-compatible fallbacks and avoid blocking text. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Evidence:** PF-17 related **Grade:** C
- **IMP-typeset-25** Let marketing display type respond to space; keep dense product and reading surfaces spatially predictable. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-typeset-26** Preserve browser zoom, user font settings, Dynamic Type and platform text scaling. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** AX-06 and HIG-typography-24 agree **Grade:** C
- **IMP-typeset-27** Mark paragraphs with spacing or first-line indent, not both. **Why (Impeccable):** combining both "usually double-marks the boundary". **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-typeset-28** Do not make type decorative at the expense of comprehension or add a second family without a role only it performs. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Evidence:** HIG-typography-07 agrees **Grade:** taste

### Line breaks
- **IMP-typeset-29** Set `text-wrap: balance` on headings and short centred blocks and `text-wrap: pretty` on body copy. **Why (Impeccable):** after Butterick's *Practical Typography* (paraphrased; Impeccable's numbers win where they differ); both are progressive enhancements. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-typeset-30** Expect `pretty` to pull a word down beside a lone last word, not to fill the last line; accept a two-word tail. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-typeset-31** In a column too narrow for either wrap mode to help, edit the copy or widen the column. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-typeset-32** Break a heading by hand only between phrases and check the break at every rendered width. **Why (Impeccable):** a hard break landing mid-line on a phone "is worse than the default wrap". **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-typeset-33** Make meaningful uneven breaks deliberate (hard break or element-level wrap), keep them rare, and say which detector `straggler` / `unbalanced-heading` findings are intended. **Why (Impeccable):** those findings are advisory for this reason. **Basis:** taste **Mobile:** applies **Grade:** taste

### Optical alignment
- **IMP-typeset-34** Put `text-box: trim-both cap alphabetic` on the label element (a `display: block` span), not the flex container. **Why (Impeccable):** on an inline-flex button the text is an anonymous flex item that the button's trim never reaches. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-typeset-35** For a trimmed label's fallback face, set `size-adjust` to the web font's cap height over the fallback's (per em). **Why (Impeccable):** ascent/descent/line-gap overrides change only what trim removes. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-typeset-36** Judge the rendered component at every size the control ships; a trimmed mixed-case label can still look low. **Why (Impeccable):** mixed-case text sits in the x-height, whose centre is below the cap centre. **Basis:** taste **Mobile:** applies **Grade:** taste

### Verify
- **IMP-typeset-37** Verify primary, secondary, body and metadata roles are recognisable without reading the copy. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-typeset-38** Verify long text stays comfortable across widths and languages. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-typeset-39** Verify the typography belongs to the product and its world. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-typeset-40** Verify loading causes no disruptive reflow or invisible text. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Evidence:** PF-17 related **Grade:** process
- **IMP-typeset-41** Verify zoom, text scaling, focus, contrast and reduced-viewport paths remain usable. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Evidence:** AX-06 related **Grade:** process
- **IMP-typeset-42** Answer each verification item with rendered or source evidence, rerun the scan, leave no unexplained findings, and never substitute a bare "yes". **Why (Impeccable):** stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-typeset-43** Hand off to `impeccable polish` when the hierarchy holds. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-typeset-44** In live mode declare a `scale` range parameter and author the type ramp against `var(--p-scale, 1)`, adding at most one pairing or weight parameter. **Why (Impeccable):** follows live.md's parameter contract. **Basis:** tooling **Mobile:** n/a **Values:** min 0.85, max 1.3, step 0.05, default 1 **Grade:** process

## `skill/reference/layout.md`

### Scope and visitor mode
- **IMP-layout-01** Diagnose the structural problem before moving boxes. **Why (Impeccable):** layout turns priority into reading order, grouping, rhythm and space. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-layout-02** In Persuade + Experience mode, allow asymmetric, fluid or disruptive composition when the world earns it. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-layout-03** In Operate + Read mode, treat predictable structure, stable density and navigable linearity as affordances. **Why (Impeccable):** stated as affordances. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-layout-04** For native, follow ios.md / android.md for navigation, insets, adaptation and touch targets. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Grade:** C
- **IMP-layout-05** Change structure inside the established world; send identity replacement to new-work.md. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process

### Two isolated assessments
- **IMP-layout-06** Run the layout assessment and mechanical scan independently (sub-agent where permitted), answering every question with rendered or source evidence. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-layout-07** Apply the squint test: with detail blurred, identify the primary element, secondary element and major groups in order. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-layout-08** Check related items are close and groups separated, and flag containers compensating for weak proximity. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-layout-09** Check tight and generous intervals form a deliberate cadence rather than one repeated spacing value. **Why (Impeccable):** repetition gives everything equal weight. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-layout-10** Check whether repeated cards, columns or sections are genuinely equivalent or merely a framework default. **Why (Impeccable):** none stated. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-layout-11** Check that density fits use frequency, decision complexity and visitor mode. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-layout-12** At narrow, intermediate, wide, zoomed and localised states, record what reorders, collapses, wraps, scrolls or stays fixed. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-layout-13** Check DOM and focus order still agree with the visual order. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** AX-08 related (screen reader users navigate by structure) **Grade:** C
- **IMP-layout-14** Probe extremes: long content, empty states, overlays, sticky elements, safe areas and small touch targets. **Why (Impeccable):** they expose structural failures. **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-layout-15** Run `impeccable detect --json --scope layout`, inspect spacing, overflow, stacking and container behaviour it cannot resolve, keep its output out of the first assessment, and synthesise; a clean scan cannot prove hierarchy or rhythm. **Why (Impeccable):** stated. **Basis:** tooling **Mobile:** n/a **Grade:** process

### Set the spatial thesis
- **IMP-layout-16** Before editing, name the primary path, what groups and separates, what leads and supports, intended density and rhythm, and how structure changes across containers, viewports, input modes and content extremes. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-layout-17** Choose the simplest structural model, use primitives for the relationships they control, and name spacing and container roles semantically. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste

### Apply
- **IMP-layout-18** Group by meaning, using proximity before containers or decoration. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-layout-19** Create rhythm through deliberate contrast between tight and generous intervals. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-layout-20** Use a documented spacing scale; a 4-unit base usually gives middle steps an 8-only scale misses. **Why (Impeccable):** the middle steps. **Basis:** taste **Mobile:** applies **Values:** 4-unit base; 8-only scale **Grade:** taste
- **IMP-layout-21** Let hierarchy follow product priority, not framework defaults. **Why (Impeccable):** none stated. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-layout-22** Keep distinct content visually distinct without turning every group into an isolated component. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-layout-23** Make responsive behaviour structural: reorder, collapse, reflow or reveal by importance. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Evidence:** HIG-layout-17 related (change visibility, not functionality) **Grade:** taste
- **IMP-layout-24** Prefer container-aware components when one component appears in several contexts. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-layout-25** Use `gap` for sibling rhythm where it expresses the relationship better than child margins. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-layout-26** Keep touch targets usable even when their visible marks are small. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** TT-03 agrees (24 dp icon inside 48 dp target); TT-06 agrees (extend hit area beyond the glyph, B) **Grade:** B
- **IMP-layout-27** Use depth only when it clarifies state or hierarchy. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-layout-28** Make optical corrections only after inspecting the rendered result. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-layout-29** Do not pursue variation for its own sake; break repetition only when content or priority changes. **Why (Impeccable):** repetition supports recognition. **Basis:** taste **Mobile:** applies **Grade:** taste

### Verify
- **IMP-layout-30** Verify the squint test still shows primary, secondary and major groups in order. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-layout-31** Verify the reading/task path at every supported size, natural grouping, intentional rhythm and density matched to use. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-layout-32** Verify long text, empty states, localisation, zoom and dynamic content do not break the structure. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-layout-33** Verify keyboard, touch and assistive-technology order agree with visual order. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Grade:** C
- **IMP-layout-34** Answer each item with evidence, rerun the scan, leave no unexplained findings, no bare "yes". **Why (Impeccable):** stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-layout-35** Hand off to `impeccable polish` when the structure holds. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-layout-36** In live mode declare a `density` range parameter, author spacing against `var(--p-density, 1)`, and add one structural parameter only when the topology branches. **Why (Impeccable):** live.md contract. **Basis:** tooling **Mobile:** n/a **Values:** min 0.6, max 1.4, step 0.05, default 1 **Grade:** process

## `skill/reference/colorize.md`

### Scope and visitor mode
- **IMP-colorize-01** Before colourising, obtain existing brand colours. **Why (Impeccable):** additional context needed. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-colorize-02** Introduce colour as hierarchy, meaning and atmosphere while preserving confirmed brand and semantic conventions. **Why (Impeccable):** do not replace a world "under the guise of colorizing it". **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-colorize-03** In Persuade + Experience mode, let colour carry the voice and own large regions when the world calls for it. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-colorize-04** In Operate + Read mode, use colour mainly for action, selection, status, wayfinding and reading hierarchy. **Why (Impeccable):** "Rarity gives an accent force." **Basis:** taste **Mobile:** applies **Evidence:** HIG-color-01 agrees (use colour judiciously) **Grade:** taste

### Audit and strategy
- **IMP-colorize-05** Audit DESIGN.md, tokens, assets, themes and states for brand commitments, current roles, grayscale hiding hierarchy, contrast failures, colour-only communication, light/dark or data-viz needs, and whether a new identity is being asked for. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-colorize-06** Route new identities to new-work.md and ask only when a binding brand decision cannot be inferred. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-colorize-07** Name emotional temperature, dominant relationship, contrast range and dosage before editing, following the brief rather than a fixed percentage rule. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-colorize-08** Build roles, not swatches: canvas and elevated surfaces; primary and secondary text; action, focus and selection; borders and separators; success, warning, error and information; data categories or scales. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-color-25 agrees (colours defined by purpose) **Grade:** C
- **IMP-colorize-09** Use the project's existing colour space; for a new web palette prefer OKLCH. **Why (Impeccable):** lightness and chroma adjust predictably. **Basis:** taste **Mobile:** applies-with-changes (native colours go through platform APIs, HIG-color-13) **Grade:** taste
- **IMP-colorize-10** Choose hue from product meaning and visual direction, never a default category association. **Why (Impeccable):** none stated. **Basis:** ai-tell **Mobile:** applies **Evidence:** HIG-color-12 related (colour meanings vary by culture) **Grade:** taste

### Apply at system scale
- **IMP-colorize-11** Let the strongest colour own a deliberate region or role rather than scattering tiny accents. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-colorize-12** Keep the primary action easy to find and do not spend its colour on decoration. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-color-03 and HIG-color-16 agree **Grade:** C
- **IMP-colorize-13** Tint neutrals only when the brand hue genuinely creates cohesion; neutral grey is valid. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-colorize-14** On coloured surfaces, derive secondary text from the foreground or surface hue, not washed-out generic grey. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Evidence:** AX-01 related (the result must still meet 4.5:1) **Grade:** taste
- **IMP-colorize-15** Keep semantic meanings consistent while respecting platform and domain conventions instead of assuming fixed hues. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-color-03 and HIG-color-12 agree **Grade:** C
- **IMP-colorize-16** In data, encode with lightness, chroma, shape, label or pattern so colour is not the only code. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** AX-05 agrees **Grade:** C
- **IMP-colorize-17** In dark mode, design surface elevation and contrast explicitly; do not invert the light theme mechanically. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-dark-mode-06 and -15 agree **Grade:** C
- **IMP-colorize-18** Define primitive values and semantic tokens where a token system exists; remap semantic roles for theme changes. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Evidence:** HIG-color-14 related (do not redefine semantic system colours) **Grade:** taste
- **IMP-colorize-19** Do not add decoration with no relationship to hierarchy, state, content or world. **Why (Impeccable):** it "is not a color strategy". **Basis:** taste **Mobile:** applies **Grade:** taste

### Contrast and perception
- **IMP-colorize-20** Verify computed pairs against WCAG AA: body text 4.5:1, large text 3:1, controls, icons and focus indicators 3:1. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Values:** 4.5:1; 3:1; 3:1 **Evidence:** AX-01 agrees (C; a derived threshold); HIG-accessibility-11 VALUE NOTE (Apple defines "large" as 18 pt or bold: 4.5:1 up to 17 pt, 3:1 at 18 pt or any bold); HIG-accessibility-12 broader (Apple accepts sub-minimum defaults if an Increase Contrast variant exists) **Grade:** C
- **IMP-colorize-21** Do not rely on eyesight: check interactive states, overlays, text on images, disabled content and both themes. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** AX-03 agrees (low contrast is the most common detectable failure, B); AX-01 agrees (both themes) **Grade:** C
- **IMP-colorize-22** Simulate common colour-vision deficiencies. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** AX-05 agrees (greyscale test) **Grade:** C
- **IMP-colorize-23** Back colour-coded information with text, shape, iconography or position. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** AX-05 and HIG-color-10 agree **Grade:** C
- **IMP-colorize-24** When deriving OKLCH ramps, vary lightness and reduce chroma near white and black. **Why (Impeccable):** do not keep high chroma at extremes "merely to make the math uniform". **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-colorize-25** Prefer explicit colours over chains of translucent overlays. **Why (Impeccable):** alpha makes contrast context-dependent. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** AX-01 related **Grade:** C

### Verify and live mode
- **IMP-colorize-26** Verify every colour has a stable role or atmospheric purpose and attention lands on the intended action, content or state. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-colorize-27** Verify the palette across quiet, dense, interactive, error and empty states, with light and dark each composed rather than inverted. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-colorize-28** Verify contrast and non-colour cues pass in all relevant states and the result is recognisably this product. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-colorize-29** Hand off to `impeccable polish` when the palette earns its place. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-colorize-30** In live mode declare a `color-amount` range parameter, author against `var(--p-color-amount, 0.5)`, and add at most two variant-specific parameters. **Why (Impeccable):** lets the user move from neutral to full strategy without regeneration. **Basis:** tooling **Mobile:** n/a **Values:** min 0, max 1, step 0.05, default 0.5 **Grade:** process

## `skill/reference/animate.md`

### Scope and visitor mode
- **IMP-animate-01** Before animating, obtain performance constraints. **Why (Impeccable):** additional context needed. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-animate-02** Use motion to explain state, relationship and hierarchy, or for one authored moment the surface has earned. **Why (Impeccable):** "Decoration without purpose is animation debt." **Basis:** taste **Mobile:** applies **Evidence:** HIG-motion-02 agrees (never for its own sake) **Grade:** taste
- **IMP-animate-03** In Persuade + Experience mode, prefer one rehearsed focal sequence to repeated section reveals. **Why (Impeccable):** none stated. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-animate-04** In Operate + Read mode, keep routine transitions fast and never make users wait through page-load choreography. **Why (Impeccable):** motion serves feedback, state and continuity. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-motion-07 agrees (do not make people wait for animation); PF-13 agrees **Grade:** C
- **IMP-animate-05** For native, follow ios.md / android.md Motion sections including Reduce Motion, and do not apply the web tooling. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Grade:** C

### Find the job and thesis
- **IMP-animate-06** Animate only where motion acknowledges an action, makes a state change or spatial relationship legible, preserves continuity, directs attention at a meaningful moment or embodies the world. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** PF-14 agrees (continuity aids tracking, B); PF-04 agrees (acknowledgement) **Grade:** B
- **IMP-animate-07** Ask only when a material constraint cannot be inferred, and do not animate a static area merely because it exists. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-animate-08** Write a short motion thesis first: focal moment, continuity, feedback, budget. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-animate-09** Draw the focal moment from this product; a generic fade-and-rise, hover lift, parallax layer or scroll reveal is not a thesis. **Why (Impeccable):** none stated. **Basis:** ai-tell **Mobile:** applies **Grade:** taste

### Choose material by meaning
- **IMP-animate-10** Pick properties by what the transition communicates: shared-element/FLIP/view transitions for continuity; bounded blur, filter, backdrop, light or shadow for focus and depth; masks, clip paths, cropping for reveal; colour, gradient, texture, distortion or shaders for material and energy; the smallest change for state and feedback. **Why (Impeccable):** transform and opacity "are reliable foundations, not the entire palette". **Basis:** taste **Mobile:** applies **Evidence:** HIG-accessibility-45 related (under Reduce Motion avoid animating into and out of blurs) **Grade:** taste
- **IMP-animate-11** Do not stack techniques for spectacle; carry one strong material idea. **Why (Impeccable):** usually enough. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-animate-12** Use sibling stagger only when a list appears as a list, cap the total delay, and never treat every scrolled section as a staggered list. **Why (Impeccable):** none stated. **Basis:** ai-tell **Mobile:** applies **Grade:** taste

### Timing and easing
- **IMP-animate-13** Time motion by distance and consequence: 100-150 ms immediate feedback; 150-300 ms routine state change; 300-500 ms layout, overlay or view transition; 500-800 ms deliberately authored focal entrance. **Why (Impeccable):** timing expresses distance and consequence. **Basis:** platform-convention **Mobile:** applies-with-changes (PF-13 caps full-screen transitions on phones at about 400 ms) **Values:** 100-150 / 150-300 / 300-500 / 500-800 ms **Evidence:** PF-13 agrees up to 300 ms (C); conflicts at the upper bands (Material M1: "Transitions that exceed 400ms may feel too slow"); PF-04 narrower (feedback must start within about 100 ms; that is onset latency, not duration); HIG-motion-05 agrees in direction (brief) **Grade:** C
- **IMP-animate-14** Make exits faster than entrances. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** PF-13 agrees (Material 195 ms exit vs 225 ms enter) **Grade:** C
- **IMP-animate-15** Use natural deceleration such as `cubic-bezier(0.16, 1, 0.3, 1)` for confident arrivals; do not use bounce or elastic curves by reflex. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Values:** cubic-bezier(0.16, 1, 0.3, 1) **Evidence:** HIG-accessibility-45 related (tighten springs to cut bounce under Reduce Motion) **Grade:** taste
- **IMP-animate-16** Keep feedback short. **Why (Impeccable):** "Long feedback feels like latency." **Basis:** research **Mobile:** applies **Evidence:** PF-04 agrees in direction (B); PF-01 (C bands) **Grade:** B

### Hover
- **IMP-animate-17** Never let hover motion move a neighbour or take its pointer target; keep the hovered element still and move a child (`.card:hover .card-surface { transform: translateY(-2px) }`). **Why (Impeccable):** an element that moves itself slides out from under a pointer near its edge and flickers. **Basis:** taste **Mobile:** web-only **Values:** -2px **Grade:** C
- **IMP-animate-18** Delay optional hover previews until the pointer settles, setting `transition-delay` on the hover state only. **Why (Impeccable):** so leaving is not delayed. **Basis:** taste **Mobile:** web-only **Grade:** C

### Implement to the runtime
- **IMP-animate-19** Use CSS transitions and keyframes for declarative state and bounded sequences. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-animate-20** Use the Web Animations API or the existing motion library for interruption, sequencing and dynamic values. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Evidence:** HIG-motion-07 related (motion must be cancellable) **Grade:** C
- **IMP-animate-21** Use View Transitions or shared-element techniques when continuity across states is the point. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** PF-14 agrees (B) **Grade:** B
- **IMP-animate-22** Use scroll-driven motion only when the scroll relationship carries meaning, with a robust fallback. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-animate-23** Add no dependency for an effect the stack can already express. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-animate-24** Keep content visible in the default state. **Why (Impeccable):** so failed scripts do not hide the page. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-animate-25** Avoid casually animating layout-driving properties (`width`, `height`, `top`, `left`, margins); use FLIP, transforms or grid techniques. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Evidence:** PF-17 related **Grade:** C
- **IMP-animate-26** Bound blur, filter, shadow, canvas and shader work to isolated regions. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-animate-27** Apply `will-change` only during known animation. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-animate-28** Measure on target viewports and devices rather than assuming transform means fast. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Grade:** process

### Accessibility and control
- **IMP-animate-29** Respect autoplay and sound preferences. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** HIG-accessibility-41 agrees **Grade:** C
- **IMP-animate-30** Stop any nonessential loop when offscreen or hidden. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Evidence:** AX-13 related (WCAG 2.2.2: pause control for motion over five seconds) **Grade:** C
- **IMP-animate-31** Give every web animation a `prefers-reduced-motion` path with an intentional alternative. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** AX-13 agrees **Grade:** C
- **IMP-animate-32** Under reduced motion, remove or reduce spatial movement but keep meaningful opacity, colour and state transitions and legible confirming feedback. **Why (Impeccable):** reduced motion "means fewer and gentler animations, not disabling all motion". **Basis:** accessibility-standard **Mobile:** applies **Evidence:** AX-13 agrees (cross-fade or none); HIG-accessibility-45 agrees (replace movement with fades) **Grade:** C

### Verify
- **IMP-animate-33** On the web, capture implemented motion with `impeccable motion-capture` once normally and once with `--reduced-motion`, same URL, interaction and region, before calling it smooth. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-animate-34** Use `--steps <json-file>` (click, hover, press, wait in ms) for keyboard or multi-step interactions, capture entrance and exit separately, and use `--setup` to reach the state an exit starts from. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-animate-35** Inspect frame PNGs (before, first animated, evenly spaced middle, last animated, settled), `filmstrip.png` and `report.json`; recapture blank, wrong-region, stale or missing evidence; treat report limitations as unmeasured; never judge motion from one element or one screenshot. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-animate-36** Spawn the shipped `impeccable-motion-reviewer` fresh with the request, motion thesis, capture directories, DESIGN.md motion rules and the craft-floor path; do not read its definition first; wait with one long timeout; verify a disposition-first return with `continuity`, `craft`, `reduced_motion`, `material_fixes` and `keep`; respawn once if incomplete; fall back to degraded/motion-reviewer.md only without subagents and disclose it. **Why (Impeccable):** the reviewer has no browser and reviews only provided evidence. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-animate-37** Act on the disposition (recapture, fix in one batch and re-review, or ship at the checked scope), with two rounds maximum, stopping if a round resolves nothing, and never turning a partial verdict into a claim of smoothness. **Why (Impeccable):** invalid evidence "binds no verdict". **Basis:** process **Mobile:** n/a **Values:** two rounds **Grade:** process
- **IMP-animate-38** Verify the focal motion is specific, each supporting animation explains something, interruption and repeated use behave, desktop/mobile/keyboard paths work, reduced motion keeps meaning, expensive effects are smooth on target, and removing an animation would lose meaning. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Evidence:** HIG-motion-07 agrees (interruptible) **Grade:** process
- **IMP-animate-39** Hand off to `impeccable polish` when motion earns its place. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process

## `skill/reference/optimize.md`

### Assess
- **IMP-optimize-01** Identify the actual bottleneck for this interface, fix it, then measure; do not optimise what is not slow. **Why (Impeccable):** "Performance is a feature." **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-optimize-02** Measure Core Web Vitals (LCP, INP, CLS), load time (TTI, FCP), bundle size (JS, CSS, images), runtime (frame rate, memory, CPU) and network (request count, payload sizes, waterfall). **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Evidence:** PF-07 related **Grade:** C
- **IMP-optimize-03** Identify what is slow, the cause, the severity (perceivable, annoying, blocking) and who is affected (all users, mobile only, slow connections). **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-optimize-04** Measure before and after. **Why (Impeccable):** optimising without measurement "spends effort on things that do not matter". **Basis:** process **Mobile:** n/a **Grade:** process

### Loading performance
- **IMP-optimize-05** Use modern image formats (WebP, AVIF). **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-optimize-06** Size images properly; do not load a 3000px image for a 300px display. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Values:** 3000px vs 300px **Grade:** C
- **IMP-optimize-07** Lazy-load below-fold images. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-optimize-08** Use responsive images, e.g. `hero-400.webp 400w, hero-800.webp 800w, hero-1200.webp 1200w` with `sizes="(max-width: 400px) 400px, (max-width: 800px) 800px, 1200px"`. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Values:** 400w/800w/1200w; 400px/800px breakpoints **Grade:** C
- **IMP-optimize-09** Compress images to 80-85% quality. **Why (Impeccable):** "usually imperceptible". **Basis:** research **Mobile:** applies **Values:** 80-85% **Evidence:** no evidence found **Grade:** D
- **IMP-optimize-10** Use a CDN for faster delivery. **Why (Impeccable):** faster delivery. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-optimize-11** Reduce JavaScript: code splitting (route, component), tree shaking, removing unused dependencies, lazy-loading non-critical code, dynamic imports (e.g. `lazy(() => import('./HeavyChart'))`). **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-optimize-12** Optimise CSS: remove unused CSS, inline critical CSS and load the rest async, minimise files, use CSS containment for independent regions. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-optimize-13** Optimise fonts: `font-display: swap` or `optional`, subsetting (e.g. `unicode-range: U+0020-007F`, Basic Latin), preloading critical fonts, system fonts when appropriate, limited weights, woff2. **Why (Impeccable):** swap shows the fallback immediately. **Basis:** performance-engineering **Mobile:** applies **Values:** U+0020-007F **Evidence:** PF-17 related (font swaps can shift layout) **Grade:** C
- **IMP-optimize-14** Load critical resources first (async/defer the rest), preload critical assets, prefetch likely next pages, use a service worker for offline/caching, and HTTP/2 or HTTP/3. **Why (Impeccable):** multiplexing. **Basis:** performance-engineering **Mobile:** applies **Grade:** C

### Rendering performance
- **IMP-optimize-15** Avoid layout thrashing by batching DOM reads, then writes. **Why (Impeccable):** alternating reads and writes forces reflows. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-optimize-16** Use CSS `contain`, flatter and smaller DOMs, `content-visibility: auto` for long lists, and virtual scrolling (react-window, TanStack Virtual) for very long lists. **Why (Impeccable):** "flatter is faster". **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-optimize-17** Use `transform` and `opacity` for reliable movement, but allow blur, filters, masks, clip paths, shadows and colour shifts when they add meaningful polish. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-optimize-18** Avoid casual animation of layout-driving properties (`width`, `height`, `top`, `left`, margins). **Why (Impeccable):** CPU-bound vs GPU-accelerated. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-optimize-19** Use `will-change` sparingly for known expensive operations. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-optimize-20** Bound expensive paint areas for blur/filter/shadow. **Why (Impeccable):** "smaller and isolated is faster". **Basis:** performance-engineering **Mobile:** applies **Grade:** C

### Animation performance
- **IMP-optimize-21** Animate GPU-accelerated `transform`/`opacity`, not `left`/`width`. **Why (Impeccable):** the latter is "CPU-bound (slow)". **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-optimize-22** Target 16ms per frame (60fps). **Why (Impeccable):** smooth 60fps. **Basis:** performance-engineering **Mobile:** applies-with-changes (120 Hz phones need about 8.3 ms per frame) **Values:** 16ms; 60fps **Evidence:** PF-03 narrower (16.7 ms at 60 Hz, 8.3 ms at 120 Hz); HIG-motion-09 broader (30-60 fps for games) **Grade:** C
- **IMP-optimize-23** Use `requestAnimationFrame` for JS animation, debounce/throttle scroll handlers, prefer CSS animations, avoid long-running JS during animations. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Evidence:** PF-03 narrower (no debouncing in a finger-tracking path) **Grade:** C
- **IMP-optimize-24** Use IntersectionObserver to detect viewport entry for lazy loading or animation. **Why (Impeccable):** efficient. **Basis:** performance-engineering **Mobile:** applies **Grade:** C

### Framework and network
- **IMP-optimize-25** In React, use `memo()`, `useMemo()`/`useCallback()` for expensive work, virtualise long lists, split routes, avoid inline functions in render, and profile with React DevTools. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-optimize-26** Framework-agnostic: minimise re-renders, debounce expensive operations, memoise computed values, lazy-load routes and components. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-optimize-27** Reduce requests: combine small files, SVG sprites for icons, inline small critical assets, remove unused third-party scripts. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-optimize-28** Optimise APIs: pagination, GraphQL for needed fields, gzip/brotli compression, HTTP caching headers, CDN for static assets. **Why (Impeccable):** "don't load everything". **Basis:** performance-engineering **Mobile:** applies **Evidence:** NG-13 related (Load more for long lists) **Grade:** C
- **IMP-optimize-29** For slow connections use adaptive loading (`navigator.connection`), request prioritisation and progressive enhancement. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-optimize-30** Use optimistic UI updates for slow connections. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** PF-12 agrees in practice but grades it D (no direct study; reserve for reversible, high-success actions) **Grade:** D

### Core Web Vitals
- **IMP-optimize-31** Keep LCP under 2.5s via optimised hero images, inlined critical CSS, preloaded key resources, CDN and server-side rendering. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Values:** LCP < 2.5s **Evidence:** PF-07 agrees on the value (C) and adds what Impeccable omits: measure at the 75th percentile of mobile field data; the research Google cites points to about 1 s **Grade:** C
- **IMP-optimize-32** Keep INP under 200ms by breaking up long tasks, deferring non-critical JS, using web workers and reducing JS execution. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Values:** INP < 200ms **Evidence:** PF-07 agrees (p75); PF-04 stricter (visual tap feedback within 100 ms) **Grade:** C
- **IMP-optimize-33** Keep CLS under 0.1: set image/video dimensions, never inject content above existing content, use `aspect-ratio` (e.g. 16 / 9), reserve space for ads/embeds, avoid layout-shifting animation. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Values:** CLS < 0.1; 16/9 **Evidence:** PF-07 and PF-17 agree **Grade:** C

### Monitoring
- **IMP-optimize-34** Use Chrome DevTools (Lighthouse, Performance panel), WebPageTest, Chrome UX Report, bundle analysers (webpack-bundle-analyzer) and monitoring (Sentry, DataDog, New Relic). **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-optimize-35** Track LCP, INP, CLS, TTI, FCP, TBT, bundle size and request count; INP replaced FID in March 2024. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Values:** March 2024 **Evidence:** PF-07 related **Grade:** C
- **IMP-optimize-36** Measure on real devices with real network conditions. **Why (Impeccable):** "Desktop Chrome on a fast connection isn't representative." **Basis:** process **Mobile:** applies **Evidence:** PF-07 agrees (mobile field data) **Grade:** process

### Avoid
- **IMP-optimize-37** Do not optimise without measuring, and fix the biggest bottleneck before micro-optimisations. **Why (Impeccable):** premature optimisation. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-optimize-38** Do not sacrifice accessibility or break functionality while optimising. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-optimize-39** Do not use `will-change` everywhere. **Why (Impeccable):** it creates new layers and uses memory. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-optimize-40** Do not lazy-load above-fold content. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Evidence:** PF-07 related (LCP) **Grade:** C
- **IMP-optimize-41** Do not forget mobile performance. **Why (Impeccable):** mobile often means slower devices and connections. **Basis:** performance-engineering **Mobile:** applies **Grade:** C

### Verify
- **IMP-optimize-42** Verify with before/after Lighthouse, real user monitoring, low-end Android (not just a flagship iPhone), 3G throttling, regression checks and whether it feels faster. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Evidence:** PF-10 and PF-11 related (perceived speed claims need testing) **Grade:** process
- **IMP-optimize-43** Hand off to `impeccable polish` when the user-facing numbers move. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process

## `skill/reference/onboard.md`

### Purpose and assessment
- **IMP-onboard-01** Before designing onboarding, obtain the intended "aha moment" and users' experience level. **Why (Impeccable):** additional context needed. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-onboard-02** Aim onboarding at first value as fast as possible, not at teaching the product or everything possible. **Why (Impeccable):** its job is reaching "the moment that proves the product is worth their time". **Basis:** research **Mobile:** applies **Evidence:** NG-17 agrees in direction (an upfront tutorial did not help, B) **Grade:** C
- **IMP-onboard-03** Identify what users are trying to do, what confuses them, where they drop off, and the aha moment. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-onboard-04** Understand experience level, motivation, time commitment (5 minutes? 30 minutes?) and known alternatives. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Values:** 5 / 30 minutes **Grade:** process
- **IMP-onboard-05** Define success: minimum learning, the key action (first project, first invite) and the measure (completion rate, time to value). **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process

### Principles
- **IMP-onboard-06** Demonstrate with working examples rather than descriptions. **Why (Impeccable):** "Show, Don't Tell". **Basis:** research **Mobile:** applies **Evidence:** NG-17 boundary (interactive walkthroughs untested); no evidence found **Grade:** C
- **IMP-onboard-07** Provide real functionality in onboarding, not a separate tutorial mode. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** NG-17 agrees in direction **Grade:** C
- **IMP-onboard-08** Teach one thing at a time with progressive disclosure. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** no evidence found **Grade:** C
- **IMP-onboard-09** Let experienced users skip; do not block the product; offer "Skip" or "I'll explore on my own". **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** NG-17 agrees (keep it skippable; do not gate first use) **Grade:** B
- **IMP-onboard-10** Get users to the aha moment as soon as possible and front-load the most important concepts. **Why (Impeccable):** time to value. **Basis:** research **Mobile:** applies **Evidence:** RT-10 related (front-load words) **Grade:** C
- **IMP-onboard-11** Teach the 20% that delivers 80% of value. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Values:** 20% / 80% **Evidence:** no evidence found **Grade:** D
- **IMP-onboard-12** Save advanced features for contextual discovery and teach features when users need them. **Why (Impeccable):** "Context Over Ceremony". **Basis:** research **Mobile:** applies **Evidence:** NG-17 agrees (deliver instruction at the point of use) **Grade:** B
- **IMP-onboard-13** Treat empty states as onboarding opportunities. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-writing-19 agrees **Grade:** C
- **IMP-onboard-14** Put tooltips and hints at the point of use. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** NG-17 agrees in direction (contextual tips were not tested) **Grade:** C
- **IMP-onboard-15** Do not patronise or over-explain; be concise and assume users can figure out standard patterns. **Why (Impeccable):** "Respect User Intelligence". **Basis:** research **Mobile:** applies **Evidence:** RT-09 agrees on concision (B) **Grade:** B

### Initial product onboarding
- **IMP-onboard-16** Give a welcome screen with a clear value proposition, what users will learn or accomplish, an honest time estimate and a skip option. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies-with-changes (on mobile web, NG-15 says no blocking screen before any content) **Evidence:** NG-17 agrees on skip; NG-15 conflicts in part for mobile web **Grade:** C
- **IMP-onboard-17** In account setup, ask for minimal information (collect more later), explain why each item is needed, use smart defaults, and offer social login when appropriate. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** FI-09 agrees (remove unneeded fields, B); NG-16 broader (reasons on permission requests) **Grade:** B
- **IMP-onboard-18** Introduce 1-3 core concepts in simple language with examples, interactively where possible, with progress indication ("step 1 of 3"). **Why (Impeccable):** not everything at once. **Basis:** research **Mobile:** applies **Values:** 1-3 concepts; step 1 of 3 **Evidence:** NG-17 narrower (a static first-launch card tutorial gave no benefit; interactive versions untested) **Grade:** C
- **IMP-onboard-19** Guide users to a first real success with pre-populated examples or templates, celebrate completion without overdoing it, and show clear next steps. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste

### Feature discovery and adoption
- **IMP-onboard-20** Fill empty states with what will appear (description plus screenshot/illustration), why it is valuable, a CTA to create the first item, and an example/template option, e.g. "No projects yet ... [Create your first project] or [Start from template]". **Why (Impeccable):** instead of blank space. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-writing-19 agrees; HIG-writing-21 narrower (no crucial information in an empty state); HIG-tab-bars-05 related **Grade:** C
- **IMP-onboard-21** Show contextual tooltips the first time a feature is seen, pointing at the element, with a brief explanation and benefit, dismissable with "Don't show again", and an optional "Learn more". **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Evidence:** NG-17 related **Grade:** C
- **IMP-onboard-22** Announce new features with what is new and why, let users try immediately, and make it dismissable. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-onboard-23** Onboard progressively: teach on encounter, mark new or unused features with badges or indicators, unlock complexity gradually. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies-with-changes (iOS reserves tab-bar badges for critical information) **Evidence:** HIG-tab-bars-08 conflicts in part **Grade:** C

### Guided tours and tutorials
- **IMP-onboard-24** Use guided tours for complex interfaces, significant product changes and domain-specific tools. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Evidence:** NG-17 boundary (tours untested) **Grade:** C
- **IMP-onboard-25** Design tours with spotlighted elements (dim the rest), 3-7 steps max, free click-through, a "Skip tour" option and replay from the help menu. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Values:** 3-7 steps **Evidence:** no evidence found for the step cap; NG-17 agrees on skip **Grade:** D
- **IMP-onboard-26** Make tours interactive (real buttons), workflow-focused ("Create a project", not "This is the project button") and backed by sample data. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** NG-17 agrees that passive tutorials did not help; interactive ones untested **Grade:** C
- **IMP-onboard-27** Use interactive tutorials when users need practice, concepts are complex or unfamiliar, or stakes are high. **Why (Impeccable):** better to practise in a safe environment. **Basis:** taste **Mobile:** applies **Grade:** C
- **IMP-onboard-28** Build tutorials with a sandbox and sample data, clear objectives ("Create a chart showing sales by region"), step-by-step guidance, validation and a graduation moment. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** C

### Documentation and help
- **IMP-onboard-29** Provide contextual help links, a keyboard shortcut reference, a searchable help centre and video tutorials for complex workflows. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies-with-changes (keyboard shortcuts are mostly desktop) **Grade:** C
- **IMP-onboard-30** Use a `?` icon near complex features, "Learn more" links in tooltips and shortcut hints (`⌘K` on search). **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies-with-changes (shortcut hints are desktop) **Evidence:** AX-04 related (icon buttons need accessible names) **Grade:** C

### Empty state design
- **IMP-onboard-31** Give a first-use empty state all five parts; give other types fewer (user-cleared stays light, no-results mostly needs a way out). **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** C
- **IMP-onboard-32** Say what will be here ("Your recent projects will appear here"). **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** C
- **IMP-onboard-33** Say why it matters ("Projects help you organize your work..."). **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** C
- **IMP-onboard-34** Show how to get started ([Create project] or [Import from template]). **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-writing-19 agrees **Grade:** C
- **IMP-onboard-35** Add visual interest with an illustration or icon, not just text. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Evidence:** HIG-writing-20 narrower (voice only if useful) **Grade:** taste
- **IMP-onboard-36** Offer contextual help ("Need help getting started? [Watch 2-min tutorial]"). **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Values:** 2-min **Grade:** C
- **IMP-onboard-37** Treat empty-state types differently: first use (value, template), user cleared (light touch, easy to recreate), no results (different query, clear filters), no permissions (why, how to get access), error (what happened, retry). **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Evidence:** HIG-tab-bars-05 related (explain why a section is empty) **Grade:** C

### Implementation
- **IMP-onboard-38** Use tooltip libraries (Floating UI, Tippy.js) and tour libraries (Driver.js, React Joyride, both MIT). **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** applies-with-changes (web libraries) **Grade:** process
- **IMP-onboard-39** Give onboarding modals a focus trap, backdrop and ESC to close. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies-with-changes (touch has no ESC; NG-18 asks for a visible close and Back) **Evidence:** NG-18 related **Grade:** C
- **IMP-onboard-40** Track "seen" states in localStorage and track completion and drop-off in analytics. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** applies-with-changes (native uses platform storage) **Grade:** process
- **IMP-onboard-41** Namespace storage keys by account id and onboarding version (`'onboarding-completed:v1:' + userId`, `'feature-tooltip-seen-reports:v1:' + userId`). **Why (Impeccable):** so a shared browser does not let one account's progress hide onboarding for another. **Basis:** tooling **Mobile:** applies **Values:** `:v1:` keys **Grade:** process
- **IMP-onboard-42** Show onboarding once: track completion and respect dismissals. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** C

### Avoid
- **IMP-onboard-43** Do not force long onboarding before users can use the product. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** NG-17 agrees **Grade:** B
- **IMP-onboard-44** Do not patronise with obvious explanations. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-onboard-45** Do not show the same tooltip repeatedly. **Why (Impeccable):** respect dismissals. **Basis:** taste **Mobile:** applies **Grade:** C
- **IMP-onboard-46** Do not block all UI during a tour. **Why (Impeccable):** let users explore. **Basis:** taste **Mobile:** applies **Grade:** C
- **IMP-onboard-47** Do not create a tutorial mode disconnected from the real product. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** C
- **IMP-onboard-48** Do not overwhelm with information upfront. **Why (Impeccable):** progressive disclosure. **Basis:** research **Mobile:** applies **Evidence:** NG-17 related **Grade:** C
- **IMP-onboard-49** Do not hide "Skip" or make it hard to find. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** NG-17 agrees **Grade:** B
- **IMP-onboard-50** Do not show initial onboarding again to returning users. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** C

### Verify
- **IMP-onboard-51** Test with real users for time to completion, comprehension, next action, skip rate (too many skips suggests too long or not valuable), completion rate (if low, simplify) and time to value. **Why (Impeccable):** stated per metric. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-onboard-52** Hand off to `impeccable polish` when users hit the aha moment fast and do not drop off. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process

## `skill/reference/clarify.md`

### Audit
- **IMP-clarify-01** Before rewriting, obtain audience knowledge and emotional state. **Why (Impeccable):** additional context needed. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-clarify-02** Rewrite unclear text so users know what happened, what matters and what to do next, preserving facts, terminology and voice. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-clarify-03** Read the entire interaction path, not isolated strings. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-clarify-04** Find ambiguous nouns, verbs and actions; jargon; vague labels and states; missing consequences, recovery or timing; inconsistent terms and capitalisation; redundant headings, intros, helper text and confirmations; text that breaks at realistic widths or in translation; tone that ignores stress, risk, success or urgency. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Evidence:** HIG-writing-05 related **Grade:** process
- **IMP-clarify-05** Infer audience from context and ask before changing factual claims, legal meaning or a possibly domain-specific term. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process

### Message hierarchy
- **IMP-clarify-06** For each state decide the one fact needed now, the next action, decision-changing context and the tone. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Evidence:** RT-10 agrees (front-load) **Grade:** process
- **IMP-clarify-07** Say each idea once; if the heading explains the state, the intro adds new information or goes. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** RT-09 agrees (B) **Grade:** B

### Actions and navigation
- **IMP-clarify-08** Use a specific verb and object when the outcome is not obvious. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-writing-10 agrees **Grade:** C
- **IMP-clarify-09** Make labels describe what will happen, not the gesture that triggers it. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** C
- **IMP-clarify-10** Keep the same noun and verb for the same concept throughout. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-writing-14 agrees (consistent wording) **Grade:** C
- **IMP-clarify-11** For destructive actions name the object and the consequence. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-alerts-08 agrees **Grade:** C
- **IMP-clarify-12** Prefer undo over confirmation when recovery is safe. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-alerts-03 agrees **Grade:** C
- **IMP-clarify-13** When confirmation is needed, name the action on both message and button rather than `Yes`, `No`, `OK` or `Submit`. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-alerts-13 and -14 agree (Apple still requires "Cancel" and allows "OK" in purely informational alerts) **Grade:** C

### Forms
- **IMP-clarify-14** Use persistent labels; placeholders are examples, not labels. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** FI-01 agrees (B) **Grade:** B
- **IMP-clarify-15** Put format and eligibility requirements before submission. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** FI-08 narrower (state format rules before input, not merely before submission) **Grade:** B
- **IMP-clarify-16** Explain why information is requested only when it is not obvious. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Evidence:** NG-16 related (always give a reason for permission requests) **Grade:** C
- **IMP-clarify-17** Keep required and optional treatment consistent. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** FI-18 narrower (mark both required and optional explicitly, B) **Grade:** C
- **IMP-clarify-18** Make validation say what needs attention and how to fix it, without blame. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** FI-08, HIG-writing-23 and -31 agree **Grade:** B
- **IMP-clarify-19** Keep related instructions near the field and announce errors accessibly. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** FI-08 agrees (error next to the field) **Grade:** B

### Errors and permissions
- **IMP-clarify-20** Make an error answer what failed, why (when known and useful) and how to recover or what alternative remains. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-alerts-08 and FI-08 agree **Grade:** C
- **IMP-clarify-21** Do not lead with internal error codes. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-alerts-08 agrees **Grade:** C
- **IMP-clarify-22** Do not promise a cause or resolution the system cannot know. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-clarify-23** Treat privacy, payment, deletion, access loss and blocked work seriously: warmth yes, jokes no. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-writing-03 and -24 agree **Grade:** C

### Loading, empty and success states
- **IMP-clarify-24** Make loading text name the real operation and set an honest expectation when the wait is meaningful. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** PF-11 agrees (C); PF-08 related **Grade:** C
- **IMP-clarify-25** Show determinate progress when available and never invent progress. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** PF-08 agrees (B); PF-09 conflicts in part (it endorses an accelerating mapping when progress must be estimated) **Grade:** B
- **IMP-clarify-26** Make empty states distinguish first use, no results, filters, permissions and failure, explain the state and give the next action. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-writing-19 agrees **Grade:** C
- **IMP-clarify-27** Confirm the completed outcome, mention a next consequence only when it changes what to do, and keep routine success brief. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste

### Help and instructional text
- **IMP-clarify-28** Make helper text answer an implicit question rather than restate the control. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-clarify-29** Use progressive disclosure for uncommon detail. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-clarify-30** Make link text meaningful out of context. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** HIG-writing-11 agrees **Grade:** C
- **IMP-clarify-31** Give icon-only controls accessible names. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** AX-04 agrees (B) **Grade:** B

### Voice, accessibility and localisation
- **IMP-clarify-32** Keep voice consistent and adapt tone to the moment. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-writing-03 agrees **Grade:** C
- **IMP-clarify-33** Use plain language without flattening terminology the audience genuinely knows. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-writing-05 agrees; RT-08 related **Grade:** C
- **IMP-clarify-34** Write complete translatable messages, not concatenated fragments. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Grade:** C
- **IMP-clarify-35** Keep variables and numbers structured so translators can reorder them. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Grade:** C
- **IMP-clarify-36** Allow text expansion instead of abbreviating prematurely. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-layout-09 related (text length) **Grade:** C
- **IMP-clarify-37** Make alt text convey the image's information and use empty alt for decoration. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** AX-04 related **Grade:** C
- **IMP-clarify-38** Align screen-reader names with visible labels and outcomes. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** HIG-accessibility-31 related **Grade:** C
- **IMP-clarify-39** Do not rely on punctuation, colour or iconography alone to carry the message. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** AX-05 agrees **Grade:** C
- **IMP-clarify-40** Keep a short terminology glossary when inconsistency spans the product, and do not vary words for literary effect. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process

### Verify
- **IMP-clarify-41** Test comprehension without hidden knowledge, actionability, accuracy and terminology, scanability at target widths and 200% zoom, long names, localisation expansion, pluralisation, dynamic values, accessible names and announced state changes, and tone. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Values:** 200% zoom **Evidence:** AX-06 agrees on 200% **Grade:** process
- **IMP-clarify-42** Make final copy as short as it can be without removing meaning or recovery. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** RT-09 agrees **Grade:** B
- **IMP-clarify-43** Hand off to `impeccable polish` when the language reads cleanly. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process

## `skill/reference/distill.md`

### Assess and plan
- **IMP-distill-01** Strip the design to its essence, removing redundant elements, repeated information, decorative noise and cosmetic complexity. **Why (Impeccable):** remove anything that "doesn't earn its place". **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-distill-02** Identify complexity sources: too many elements, excessive variation, information overload, visual noise, confusing hierarchy, feature creep. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-distill-03** Find the essence: the ONE primary user goal, necessary vs nice-to-have, what to remove, hide or combine, and the 20% that delivers 80% of value. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Values:** 20% / 80% **Evidence:** no evidence found for 20/80 **Grade:** process
- **IMP-distill-04** If these are unclear from the codebase, ask rather than guess. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-distill-05** Remove obstacles between users and goals, not features; every element must justify itself. **Why (Impeccable):** "Simplicity is not about removing features." **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-distill-06** Plan by core purpose, essential elements, what can be hidden, and consolidation opportunities; expect to say no to good ideas. **Why (Impeccable):** "to make room for great execution". **Basis:** process **Mobile:** n/a **Grade:** process

### Information architecture
- **IMP-distill-07** Reduce scope by removing secondary actions and redundant information. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-distill-08** Hide complexity behind clear entry points (accordions, modals, step-through flows). **Why (Impeccable):** progressive disclosure. **Basis:** taste **Mobile:** applies **Evidence:** HIG-modality-01 narrower (modal only with clear benefit) **Grade:** C
- **IMP-distill-09** Combine related actions: merge similar buttons, consolidate forms, group related content. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-distill-10** Keep ONE primary action, few secondary actions, and everything else tertiary or hidden. **Why (Impeccable):** clear hierarchy. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-color-16 agrees (colour only one control's background) **Grade:** C
- **IMP-distill-11** Do not repeat what is said elsewhere. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** RT-09 agrees **Grade:** B

### Visual simplification
- **IMP-distill-12** Keep 1-2 decorative or brand colours plus neutrals, not 5-7, and keep semantic colours (success, warning, error) each paired with a non-colour cue. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Values:** 1-2 vs 5-7 colours **Evidence:** AX-05 agrees on non-colour cues **Grade:** taste
- **IMP-distill-13** Limit typography to one family, 3-4 sizes maximum and 2-3 weights. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Values:** 1 family; 3-4 sizes; 2-3 weights **Evidence:** HIG-typography-07 agrees in direction (as few typefaces as possible; no counts) **Grade:** taste
- **IMP-distill-14** Remove borders, shadows and backgrounds that do not serve hierarchy or function. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-distill-15** Flatten structure and never nest cards inside cards. **Why (Impeccable):** none stated. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-distill-16** Do not use cards for basic layout; use spacing and alignment. **Why (Impeccable):** none stated. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-distill-17** Use one spacing scale and remove arbitrary gaps. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste

### Layout simplification
- **IMP-distill-18** Replace complex grids with simple vertical flow where possible. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-distill-19** Remove sidebars; move secondary content inline or hide it. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-distill-20** Use full width generously instead of complex multi-column layouts. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Evidence:** RT-04 narrower (cap reading lines on wide screens) **Grade:** taste
- **IMP-distill-21** Pick left or centre alignment and stick with it. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Evidence:** RT-05 related (start-aligned body text) **Grade:** taste
- **IMP-distill-22** Use generous white space. **Why (Impeccable):** let content breathe. **Basis:** taste **Mobile:** applies **Grade:** taste

### Interaction simplification
- **IMP-distill-23** Reduce choices: fewer buttons and options, a clearer path. **Why (Impeccable):** "paradox of choice is real". **Basis:** research **Mobile:** applies **Evidence:** NG-04 conflicts in part (Hick's law does not support "less is better", F); no choice-overload evidence in the base **Grade:** D
- **IMP-distill-24** Make common choices automatic with smart defaults and ask only when necessary. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Evidence:** FI-09 related **Grade:** C
- **IMP-distill-25** Replace modal flows with inline editing where possible. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-modality-01 agrees **Grade:** C
- **IMP-distill-26** Remove steps where the flow can lose one. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Evidence:** NG-06 narrower (do not cut steps merely to hit a tap count) **Grade:** C
- **IMP-distill-27** Offer ONE obvious next action, not five competing ones. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** C

### Content simplification
- **IMP-distill-28** Cut filler, not meaning. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** RT-09 agrees **Grade:** B
- **IMP-distill-29** Use active voice ("Save changes" not "Changes will be saved"). **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-writing-10 related (verb labels) **Grade:** C
- **IMP-distill-30** Remove jargon. **Why (Impeccable):** "Plain language always wins." **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-writing-05 agrees; RT-08 related **Grade:** C
- **IMP-distill-31** Structure for scanning: short paragraphs, bullets, clear headings. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** RT-09 agrees **Grade:** B
- **IMP-distill-32** Remove marketing fluff and hedging. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** RT-09 agrees (objective copy) **Grade:** B
- **IMP-distill-33** Do not let headers restate intros or repeat explanations. **Why (Impeccable):** say it once. **Basis:** research **Mobile:** applies **Evidence:** RT-09 agrees **Grade:** B

### Code simplification
- **IMP-distill-34** Remove dead CSS, unused components and orphaned files. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-distill-35** Flatten component trees. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-distill-36** Merge similar styles and use utilities consistently. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-distill-37** Reduce component variants (ask whether 3 can cover 90% of cases instead of 12). **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Values:** 12 vs 3; 90% **Grade:** taste

### Avoid
- **IMP-distill-38** Do not remove necessary functionality. **Why (Impeccable):** "simplicity ≠ feature-less". **Basis:** taste **Mobile:** applies **Evidence:** HIG-layout-17 related **Grade:** C
- **IMP-distill-39** Do not sacrifice accessibility; clear labels and ARIA are still required. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** AX-04 agrees **Grade:** C
- **IMP-distill-40** Do not make things so simple they become unclear. **Why (Impeccable):** "mystery ≠ minimalism". **Basis:** research **Mobile:** applies **Evidence:** NG-07 agrees (label icons, B) **Grade:** B
- **IMP-distill-41** Do not remove information users need for decisions. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** C
- **IMP-distill-42** Do not eliminate hierarchy completely. **Why (Impeccable):** some things should stand out. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-distill-43** Do not oversimplify complex domains; match complexity to task complexity. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** C

### Verify and document
- **IMP-distill-44** Verify faster task completion, reduced cognitive load, completeness, clearer hierarchy and better performance ("Does simpler design load faster?"). **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-distill-45** Document why features were removed, whether they need alternative access points, and which user feedback to monitor. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-distill-46** Hand off to `impeccable polish` when the cuts feel right (closing with Saint-Exupéry's "nothing left to take away"). **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process

## `skill/reference/quieter.md`

### Framing and visitor mode
- **IMP-quieter-01** Reduce visual intensity in loud or overstimulating designs without losing personality or becoming generic. **Why (Impeccable):** "Quiet design is harder than bold design. Subtlety needs precision." **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-quieter-02** In Persuade + Experience mode, quieter means a more restrained palette, more whitespace and typographic air, with drama reduced but the point of view intact. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-quieter-03** In Operate + Read mode, quieter means fewer background accents, flatter cards, less colour and less motion. **Why (Impeccable):** "The tool should disappear more completely into the task." **Basis:** taste **Mobile:** applies **Grade:** taste

### Assess and plan
- **IMP-quieter-04** Identify intensity sources: saturation, contrast extremes, visual weight, animation excess, complexity, scale without hierarchy. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-quieter-05** Understand purpose (marketing, tool, reading), audience ("Some contexts need energy"), what works and the core message. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-quieter-06** If these are unclear from the codebase, ask rather than guess. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-quieter-07** Avoid generic quiet: grey text on white, one sans at uniform weight, a grid of identical cards. **Why (Impeccable):** "restraint still needs a point of view". **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-quieter-08** Plan colour, hierarchy (very few elements stay bold), simplification and sophistication through restraint. **Why (Impeccable):** "Quiet without intent collapses to generic." **Basis:** process **Mobile:** n/a **Grade:** process

### Colour refinement
- **IMP-quieter-09** Reduce saturation from fully saturated to 70-85%. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Values:** 70-85% saturation **Grade:** taste
- **IMP-quieter-10** Replace bright colours with muted tones. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-quieter-11** Use fewer colours more thoughtfully. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-quieter-12** Let neutrals dominate and use colour as accent (10% rule). **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Values:** 10% **Grade:** taste
- **IMP-quieter-13** Use high contrast only where it matters most. **Why (Impeccable):** gentler contrasts. **Basis:** taste **Mobile:** applies **Evidence:** AX-01 narrower (text must still meet 4.5:1 and UI components 3:1) **Grade:** taste
- **IMP-quieter-14** Use warm or cool tinted greys instead of pure grey. **Why (Impeccable):** "Adds depth without loudness." **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-quieter-15** Never put grey text on colour; use a darker shade of that colour. **Why (Impeccable):** transparency "ties contrast to whatever sits behind the text". **Basis:** accessibility-standard **Mobile:** applies **Evidence:** AX-01 related **Grade:** C

### Visual weight
- **IMP-quieter-16** Reduce font weights (900 to 600, 700 to 500) and decrease sizes where appropriate. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Values:** 900->600; 700->500 **Evidence:** RT-01 and HIG-typography-04 narrower (do not go below Regular at small sizes or below platform minimum sizes) **Grade:** taste
- **IMP-quieter-17** Build hierarchy with weight, size and space rather than colour and boldness. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-quieter-18** Increase breathing room and reduce density. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-quieter-19** Thin, fade or remove borders and lines. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Evidence:** AX-01 narrower (input borders and component boundaries need 3:1) **Grade:** taste

### Simplification
- **IMP-quieter-20** Remove decorative gradients, shadows, patterns and textures that serve no purpose. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-quieter-21** Reduce border-radius extremes and simplify custom shapes. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-quieter-22** Flatten layering where possible. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-quieter-23** Reduce or remove blur, glows and multiple shadows. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste

### Motion reduction
- **IMP-quieter-24** Use shorter animation distances (10-20px instead of 40px) and gentler easing. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Values:** 10-20px vs 40px **Evidence:** AX-13 related **Grade:** taste
- **IMP-quieter-25** Remove decorative animations and keep functional motion. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-motion-02 agrees **Grade:** C
- **IMP-quieter-26** Replace dramatic effects with gentle micro-interaction feedback. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-quieter-27** Use ease-out-quart; never bounce or elastic. **Why (Impeccable):** "smooth, understated motion". **Basis:** taste **Mobile:** applies **Values:** ease-out-quart **Evidence:** HIG-accessibility-45 related **Grade:** taste
- **IMP-quieter-28** Remove animations entirely if they serve no clear purpose. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-motion-02 agrees **Grade:** C

### Composition
- **IMP-quieter-29** Reduce scale jumps between sizes. **Why (Impeccable):** smaller contrast "creates calmer feeling". **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-quieter-30** Bring rogue elements back into grid alignment. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-quieter-31** Replace extreme spacing variations with consistent rhythm. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste

### Avoid and verify
- **IMP-quieter-32** Do not make everything the same size/weight, remove all colour, eliminate personality, or make everything small and light. **Why (Impeccable):** hierarchy still matters; "quiet ≠ grayscale"; some anchors are needed. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-quieter-33** Do not sacrifice usability for aesthetics; functional elements need clear affordances. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** C
- **IMP-quieter-34** Verify it is still functional, still distinctive, better for extended reading, and restrained rather than absent. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-quieter-35** Hand off to `impeccable polish` when the result feels right. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process

## `skill/reference/bolder.md`

### Scope
- **IMP-bolder-01** Before amplifying, obtain the target section and what must stay untouched. **Why (Impeccable):** additional context needed. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-bolder-02** When "bolder" is said during an open direction round, treat it as the bolder register (a fresh deal of foreign forms, new-work.md), not this command; this command refines a shipped world. **Why (Impeccable):** the open round "owns the word first". **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-bolder-03** Treat "bolder" as amplification scoped to something that exists: raise one part to the conviction the rest implies, rebuilding nothing unnamed. **Why (Impeccable):** the surrounding page and system are the given. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-bolder-04** Reject the reflex of reaching for more effects first. **Why (Impeccable):** it "is the opposite of bold". **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-bolder-05** Read "Everything else stays" literally: touch only the target; restyle no neighbours; add no colours, fonts, radii, shadows or primitives the surface does not own. **Why (Impeccable):** "Scope is sovereign." **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-bolder-06** If the system cannot express the direction, do not expand it; ask, naming the exact addition and its job. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process

### Diagnosis and amplification
- **IMP-bolder-07** Diagnose flatness by what neighbours do that the target does not (display type at full strength, structural devices, signature motif, density and pacing). **Why (Impeccable):** a flat section "quietly opts out of the system's own strongest moves". **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-bolder-08** Bring the target up to its neighbours' expressive level in the system's own vocabulary. **Why (Impeccable):** the most reliable bolder pass. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-bolder-09** Amplify what the system owns, reusing its motif and type scale at full strength. **Why (Impeccable):** the result should look more like the same brand. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-bolder-10** Keep content true: preserve existing claims unless replacements are supplied, and ask for real evidence when essential. **Why (Impeccable):** claims are part of the scope. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-bolder-11** Make one decisive move completely, then quiet everything around it. **Why (Impeccable):** "Half-measures read as noise"; if every element got louder, the section got flatter. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-bolder-12** Give the target its own rhythm, a peak in density or pace. **Why (Impeccable):** not simply more of the same. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-bolder-13** Apply the skeleton test: with copy stripped, the structure must still say what the section is and why it matters. **Why (Impeccable):** otherwise "the boldness is in the text size, not the design". **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-bolder-14** Treat an image placeholder as a job (an anchor, a piece of evidence), not a cue for a decorative photo. **Why (Impeccable):** none stated. **Basis:** ai-tell **Mobile:** applies **Grade:** taste

### Before you finish
- **IMP-bolder-15** Confirm nothing outside the target changed, no unrequested colour/font/primitive appeared, action-driving conventions still work, and the section is the same brand, more sure of itself. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-bolder-16** Hand off to `impeccable polish` when the target holds without pulling the page apart. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process

## `skill/reference/delight.md`

### Framing and visitor mode
- **IMP-delight-01** Before adding delight, obtain the brand's emotional range. **Why (Impeccable):** additional context needed. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-delight-02** Add delight only at moments that earn it, as product character in a useful interaction, humane response or considered detail, not generic whimsy. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-delight-03** In Persuade + Experience mode, let personality run through voice, composition, motion and discovery while the artifact stays the focus. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-delight-04** In Operate + Read mode, concentrate delight at first use, completion, recovery or mastery. **Why (Impeccable):** "Reliability carries everything else." **Basis:** taste **Mobile:** applies **Grade:** taste

### Opportunity and thesis
- **IMP-delight-05** Inspect target, DESIGN.md, voice, repeat frequency and emotional context for effort worth acknowledging, waiting that can inform, empty/first-use states to orient, errors needing empathy, interactions that express the brand and capabilities worth discovering. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Evidence:** PF-11 related (fill waits) **Grade:** process
- **IMP-delight-06** Do not manufacture a celebration for an ordinary click; ask only when emotional range or stakes cannot be inferred. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Evidence:** HIG-motion-06 agrees (avoid motion on frequent interactions) **Grade:** taste
- **IMP-delight-07** State one sentence of what the user should feel and why it belongs to the product, then choose the smallest system (distinctive response, product language, recognisable material behaviour, illustration/sound/haptic/environment detail, utility-revealing discovery). **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-delight-08** Derive the treatment from product mechanism and visual world, not a stock catalogue. **Why (Impeccable):** none stated. **Basis:** ai-tell **Mobile:** applies **Grade:** taste

### Build for the emotional moment
- **IMP-delight-09** Match success responses to effort and consequence; milestones may expand, routine saves should simply feel certain. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Evidence:** HIG-motion-06 agrees **Grade:** taste
- **IMP-delight-10** During waits show truthful progress, useful context or product activity; never fake work or delay completion to stage a flourish. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** PF-08 agrees (B); HIG-motion-07 agrees (do not make people wait) **Grade:** B
- **IMP-delight-11** In empty and first-use states, make the next action clear before adding personality. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-writing-19 and -20 agree **Grade:** C
- **IMP-delight-12** In errors lead with the problem and recovery; jokes must not trivialise loss, money, privacy or blocked work. **Why (Impeccable):** "Warmth may reduce stress." **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-writing-03 and -24 agree **Grade:** C
- **IMP-delight-13** Keep repeated responses satisfying after the hundredth use; vary only if coherent and predictable. **Why (Impeccable):** predictable enough to trust. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-motion-06 agrees **Grade:** C
- **IMP-delight-14** Reward curiosity without hiding required functionality. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** NG-08 agrees (no hidden-only routes, B) **Grade:** B
- **IMP-delight-15** Write copy in the product's language. **Why (Impeccable):** "Generic whimsy is worse than neutral clarity." **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-writing-10 agrees (clarity ahead of cute) **Grade:** C

### Protect the experience
- **IMP-delight-16** Never let delight delay, block or obscure the primary task. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-motion-07 agrees **Grade:** C
- **IMP-delight-17** Never let delight override platform conventions or accessibility. **Why (Impeccable):** none stated. **Basis:** platform-convention **Mobile:** applies **Grade:** C
- **IMP-delight-18** Add no unrequested factual claims. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-delight-19** Play no sound without consent and never ignore mute settings. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** HIG-accessibility-41 related **Grade:** C
- **IMP-delight-20** Never make delight mandatory, unskippable or exhausting on repeat. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** C
- **IMP-delight-21** Add no dependency or asset cost disproportionate to the moment. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-delight-22** Load animate.md for authored motion. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-delight-23** Respect screen readers, keyboard use, touch, localisation and cultural context. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** HIG-color-12 related (culture) **Grade:** C
- **IMP-delight-24** Stop nonessential loops when hidden. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Evidence:** AX-13 related **Grade:** C
- **IMP-delight-25** Scale celebration intensity to frequency and consequence. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Evidence:** AX-14 narrower (celebratory flashes must not exceed three per second) **Grade:** taste

### Verify
- **IMP-delight-26** Verify the moment is specific enough that a neighbouring product could not use it unchanged. **Why (Impeccable):** none stated. **Basis:** ai-tell **Mobile:** applies **Grade:** taste
- **IMP-delight-27** Verify it improves comprehension, confidence, motivation or emotional recovery. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-delight-28** Verify the interface stays fast and obvious without the flourish. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-delight-29** Verify repetition does not turn charm into friction. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-delight-30** Verify muted, keyboard, touch and localised paths work. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-delight-31** Verify the result feels like the selected world, not a generic "delight" treatment. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-delight-32** Hand off to `impeccable polish` when the personality feels earned. **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process

## `skill/reference/overdrive.md`

### Framing and propose-before-build
- **IMP-overdrive-01** Start the response with the "⚡ OVERDRIVE" banner and "》》》 Entering overdrive mode...". **Why (Impeccable):** none stated. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-overdrive-02** Push an interface past conventional limits with the full power of the browser (a million-row table, a dialog morphing from its trigger, real-time streaming form validation, a cinematic page transition). **Why (Impeccable):** to make any part "feel extraordinary". **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-overdrive-03** Let context decide what "extraordinary" means: a particle system suits a portfolio and embarrasses a settings page, where instant optimistic saves and animated state transitions are extraordinary. **Why (Impeccable):** understand personality and goals first. **Basis:** taste **Mobile:** applies **Evidence:** PF-12 related (optimistic UI, D) **Grade:** taste
- **IMP-overdrive-04** Think through 2-3 directions (technique, ambition, aesthetic) and describe how each would look and feel. **Why (Impeccable):** this command "has the highest potential to misfire". **Basis:** process **Mobile:** n/a **Values:** 2-3 directions **Grade:** process
- **IMP-overdrive-05** Get the user's pick before writing code, carrying each direction's description and trade-offs (browser support, performance cost, complexity) inside the option. **Why (Impeccable):** a structured question blocks its message, so text written alongside stays invisible. **Basis:** tooling **Mobile:** n/a **Grade:** process
- **IMP-overdrive-06** Proceed only with the confirmed direction. **Why (Impeccable):** skipping risks "building something embarrassing that needs to be thrown away". **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-overdrive-07** Verify ambitious effects in the browser, aiming checks at timing, easing and smoothness, batching fixes between looks. **Why (Impeccable):** an effect that runs can still stutter, ease wrong or land on the wrong frame. **Basis:** process **Mobile:** n/a **Grade:** process

### Assess what extraordinary means
- **IMP-overdrive-08** Ask what would make a user of this specific interface say "wow, that's nice". **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-overdrive-09** For visual/marketing surfaces, seek sensory wow: scroll-driven reveals, shader backgrounds, cinematic transitions, cursor-responsive generative art. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies-with-changes (no cursor on touch) **Grade:** taste
- **IMP-overdrive-10** For functional UI, seek wow in feel: View Transitions dialog morphs, 100k rows at 60fps via virtual scrolling, streaming validation that feels instant, spring-physics drag and drop. **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Values:** 100k rows; 60fps **Evidence:** FI-07 conflicts with streaming (while-typing) validation (B: validate after the user leaves the field) **Grade:** F (for the validation example)
- **IMP-overdrive-11** For performance-critical UI, make the wow invisible: filter 50k items without a flicker, never block the main thread, near-real-time image processing. **Why (Impeccable):** "The interface just never hesitates." **Basis:** performance-engineering **Mobile:** applies **Values:** 50k items **Evidence:** PF-03 and PF-04 agree in direction **Grade:** C
- **IMP-overdrive-12** For data-heavy interfaces, use Canvas/WebGL for massive datasets, animated transitions between data states and settling force-directed layouts. **Why (Impeccable):** fluidity. **Basis:** performance-engineering **Mobile:** applies **Evidence:** PF-14 agrees on animated state transitions **Grade:** C
- **IMP-overdrive-13** Go beyond what users expect from a web interface, with the technique serving the experience. **Why (Impeccable):** the common thread. **Basis:** taste **Mobile:** applies **Grade:** taste

### The toolkit
- **IMP-overdrive-14** Use the View Transitions API (same-document: all browsers; cross-document: no Firefox) for shared-element morphing. **Why (Impeccable):** "the closest thing to native FLIP animations". **Basis:** performance-engineering **Mobile:** applies **Values:** support as stated **Evidence:** PF-14 agrees (continuity) **Grade:** C
- **IMP-overdrive-15** Use `@starting-style` (all browsers) to animate from `display: none` with CSS only. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-overdrive-16** Use spring physics (mass, tension, damping) instead of cubic-bezier, via motion (formerly Framer Motion), GSAP or a custom solver. **Why (Impeccable):** natural motion. **Basis:** taste **Mobile:** applies **Evidence:** HIG-accessibility-45 related (tighten springs under Reduce Motion) **Grade:** taste
- **IMP-overdrive-17** Use CSS scroll-driven animations (`animation-timeline: scroll()`) for parallax, progress bars and reveals, with a static fallback (Chrome/Edge/Safari; Firefox flag only). **Why (Impeccable):** CSS-only, no JS. **Basis:** performance-engineering **Mobile:** applies **Evidence:** AX-13 related (parallax is replaced under reduced motion) **Grade:** C
- **IMP-overdrive-18** Use WebGL (all browsers; Three.js, OGL, regl) only for effects CSS cannot express. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-overdrive-19** Use WebGPU (Chrome/Edge; Safari 26+; Firefox on Windows/macOS; flag only on Firefox Linux/Android) behind API detection plus a `navigator.gpu.requestAdapter()` null check, always falling back to WebGL2. **Why (Impeccable):** a blocklisted or headless GPU must still reach the fallback. **Basis:** performance-engineering **Mobile:** applies-with-changes (flag-only on Firefox Android) **Values:** Safari 26+ **Grade:** C
- **IMP-overdrive-20** Use Canvas 2D / OffscreenCanvas with Web Workers to move heavy rendering off the main thread. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-overdrive-21** Use SVG filter chains (displacement, turbulence, morphology) for organic distortion. **Why (Impeccable):** CSS-animatable. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-overdrive-22** Virtual-scroll tables/lists of tens of thousands of items (no library for simple cases; TanStack Virtual for complex). **Why (Impeccable):** render only visible rows. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-overdrive-23** Render datasets too large for SVG/DOM with Canvas or WebGL (deck.gl, regl-based renderers). **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-overdrive-24** Morph between chart states rather than replacing them (D3 `transition()` or View Transitions). **Why (Impeccable):** none stated. **Basis:** research **Mobile:** applies **Evidence:** PF-14 agrees (B) **Grade:** B
- **IMP-overdrive-25** Use `@property` (all browsers) to animate gradients, colours and complex values. **Why (Impeccable):** CSS cannot normally interpolate them. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-overdrive-26** Use the Web Animations API (all browsers) as the foundation for complex choreography. **Why (Impeccable):** "the performance of CSS"; composable, cancellable, reversible. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-overdrive-27** Move heavy computation to Web Workers. **Why (Impeccable):** anything that would cause jank. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-overdrive-28** Render in a Worker thread with OffscreenCanvas. **Why (Impeccable):** the main thread stays free. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-overdrive-29** Use WASM for computation-heavy features (image processing, physics, codecs). **Why (Impeccable):** near-native performance. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-overdrive-30** Use the Web Audio API for spatial audio, audio-reactive visuals and sonic feedback, started by a user gesture. **Why (Impeccable):** it requires a user gesture to start. **Basis:** platform-convention **Mobile:** applies **Evidence:** HIG-accessibility-24 related (pair audio with haptics) **Grade:** C
- **IMP-overdrive-31** Use device APIs (orientation, ambient light, geolocation) sparingly and always with permission. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** NG-16 agrees (reasons for permissions); AX-11 narrower (motion-triggered features need an on-screen alternative) **Grade:** C
- **IMP-overdrive-32** Enhance how an interface feels, not what the product does; collaboration, offline support and backend capabilities are product decisions. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process

### Implement with discipline
- **IMP-overdrive-33** Degrade every technique gracefully (`@supports`, WebGPU -> WebGL2 -> CSS-only fallback that "must still look good"). **Why (Impeccable):** "Progressive enhancement is non-negotiable." **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-overdrive-34** Target 60fps and simplify if it drops below 50. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies-with-changes (120 Hz phones) **Values:** 60fps; 50fps floor **Evidence:** PF-03 narrower (8.3 ms frames at 120 Hz); HIG-motion-09 broader (30-60 fps typical for games) **Grade:** C
- **IMP-overdrive-35** Lazy-initialise heavy resources (WebGL contexts, WASM modules) only near the viewport. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-overdrive-36** Pause off-screen rendering. **Why (Impeccable):** "Kill what you can't see." **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-overdrive-37** Test on real mid-range devices, not just the development machine. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-overdrive-38** Spend the last 20% on refinement (spring easing, stagger timing offsets, secondary motion) and ship the version that "feels inevitable". **Why (Impeccable):** the gap between cool and extraordinary. **Basis:** taste **Mobile:** applies **Values:** last 20% **Grade:** taste

### Never
- **IMP-overdrive-39** Never ship effects that jank on mid-range devices. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-overdrive-40** Never use bleeding-edge APIs without a functional fallback. **Why (Impeccable):** none stated. **Basis:** performance-engineering **Mobile:** applies **Grade:** C
- **IMP-overdrive-41** Never add sound without explicit user opt-in. **Why (Impeccable):** none stated. **Basis:** accessibility-standard **Mobile:** applies **Evidence:** HIG-accessibility-41 related **Grade:** C
- **IMP-overdrive-42** Never use technical ambition to mask weak fundamentals; fix those first. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste
- **IMP-overdrive-43** Never layer competing extraordinary moments. **Why (Impeccable):** "Focus creates impact, excess creates noise." **Basis:** taste **Mobile:** applies **Grade:** taste

### Verify the result
- **IMP-overdrive-44** Run the wow test: show someone who has not seen it and watch for a reaction. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-overdrive-45** Run the removal test: take it away and see whether anyone notices. **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-overdrive-46** Run the device test on a phone, a tablet and a Chromebook. **Why (Impeccable):** still smooth? **Basis:** process **Mobile:** applies **Grade:** process
- **IMP-overdrive-47** Run the context test: does it make sense for this brand and audience? **Why (Impeccable):** none stated. **Basis:** process **Mobile:** n/a **Grade:** process
- **IMP-overdrive-48** Define technical extraordinariness as making an interface do something users did not think a website could do, not as using the newest API. **Why (Impeccable):** none stated. **Basis:** taste **Mobile:** applies **Grade:** taste

---

## Cross-check against the evidence base

### Conflicts
- **IMP-ios-10 vs HIG-accessibility-27 / TT-03.** Impeccable calls 44x44 pt the iOS *minimum*; Apple's current table calls 44x44 pt the *default* control size and 28x28 pt the minimum. Apple's spacing values (about 12 pt bezelled, about 24 pt unbezelled, HIG-accessibility-28) are absent from Impeccable.
- **IMP-ios-06 vs HIG-tab-bars-03 / -15 / NG-03.** Impeccable's "2-5" tab count has no Apple source for iPhone; Apple's only number is "five or fewer" for a customisable iPadOS default. The lower bound of 2 is unsourced.
- **IMP-ios-12 vs HIG-typography-21 / -22.** Impeccable confines brand fonts to display moments; Apple allows custom fonts for any text if they are legible and support Dynamic Type and Bold Text. Impeccable also omits New York (HIG-typography-09).
- **IMP-ios-11 vs HIG-typography-22.** "No hard-coded point sizes" is stricter than Apple, which requires scaling, not system styles.
- **IMP-ios-14 vs HIG-color-04.** "Raw hex breaks" overstates Apple; custom colours are acceptable with light, dark and increased-contrast variants.
- **IMP-ios-08 vs HIG-gestures-15.** "Never" disable edge-swipe back; Apple lets games and immersive experiences defer a system gesture in specific cases.
- **IMP-ios-19 vs HIG-image-views-02 / HIG-sf-symbols-41.** Apple accepts interface icons and custom symbols; Impeccable bans other icon sets.
- **IMP-ios-17 vs HIG-materials-02.** Impeccable does not distinguish Apple's current split (Liquid Glass in the control layer, standard materials in the content layer).
- **IMP-ios-25 vs HIG-typography-25.** Impeccable asks for "a large Dynamic Type size"; Apple asks for the Larger Accessibility Text Sizes.
- **IMP-android-23 vs AX-06.** The Android check uses `font_scale 1.3`; AX-06 asks for 200% text scaling without clipping, which a 1.3 check does not cover.
- **IMP-android-20 vs AX-12.** Actionable snackbars, which auto-dismiss by default, conflict with AX-12's advice not to auto-dismiss messages containing actions.
- **IMP-android-10, IMP-ios-10, IMP-adapt-13, IMP-adapt-41 vs TT-05.** Impeccable stresses spacing between targets; TT-05 finds spacing evidence weak and advises spending space on hit area first.
- **IMP-adapt-18, IMP-adapt-49, IMP-adapt-84 vs NG-01.** Impeccable offers a hamburger/drawer as the mobile navigation; NG-01 (B) finds hiding all navigation behind a menu icon hurts and advises showing the top destinations.
- **IMP-adapt-44 vs TT-10 / TT-15.** "Bottom is easier to reach than top" via thumb zones conflicts with TT-10 (fixed thumb-zone maps are F) and TT-15 (bottom placement not proven, D); TT-11 supports only the general reach limit.
- **IMP-adapt-28 vs FI-05.** Multi-column forms on tablets conflict with FI-05 (single-column forms, B; only tightly related short inputs share a row).
- **IMP-typeset-10 / -19 vs RT-04.** 45-75 characters is presented as the comfortable measure; RT-04 grades it D as an optimum, finds longer lines read faster on screen, and says on phones the lower bound (about 30 characters) is what matters.
- **IMP-animate-13 vs PF-13.** The 300-500 ms and 500-800 ms bands exceed PF-13's phone ceiling (about 400 ms for full-screen transitions; Material M1: over 400 ms "may feel too slow").
- **IMP-optimize-22 / IMP-overdrive-34 vs PF-03.** The 16 ms / 60 fps target is too loose for 120 Hz phones (8.3 ms per frame); HIG-motion-09 gives 30-60 fps for games.
- **IMP-optimize-31 to -33 vs PF-07.** Thresholds match, but Impeccable omits the 75th-percentile, mobile-segmented field-data condition that PF-07 requires.
- **IMP-optimize-30 vs PF-12.** Optimistic UI is recommended generally; PF-12 grades it D (no direct study) and limits it to reversible, high-success actions.
- **IMP-overdrive-10 (and the intro's "validates in real-time with streaming feedback") vs FI-07.** Real-time validation while typing conflicts with FI-07 (B: validate after the user leaves the field).
- **IMP-onboard-23 vs HIG-tab-bars-08.** Badges on new or unused features conflict with Apple reserving tab-bar badges for critical information.
- **IMP-onboard-16 vs NG-15.** A welcome screen before the product conflicts on mobile web with NG-15 (no blocking screen before any content).
- **IMP-distill-23 vs NG-04.** "Paradox of choice is real" is used to justify fewer options; NG-04 (F) shows Hick's law does not support "less is better", and the base has no choice-overload evidence.
- **IMP-clarify-25 vs PF-09.** "Never invent progress" is in tension with PF-09's advice to use an accelerating mapping when progress must be estimated.
- **IMP-clarify-15 vs FI-08.** "Before submission" is weaker than FI-08's "before input".
- **IMP-clarify-17 vs FI-18.** "Consistent" required/optional treatment is weaker than FI-18's "mark both explicitly".
- **IMP-colorize-20 vs HIG-accessibility-11 / -12.** WCAG AA ratios match, but Apple defines large text as 18 pt or bold and accepts sub-minimum defaults when an Increase Contrast variant exists.
- **IMP-quieter-13 / -19 vs AX-01.** Gentler contrast and thinner, fainter borders must still meet 4.5:1 for text and 3:1 for component boundaries.
- **IMP-adapt-17 vs RT-01.** Impeccable's 16px "minimum" for mobile text matches RT-01's body default, but RT-01's floor for any text is 12 CSS px, and 16 px is convention, not research.

### New specific values Impeccable adds to existing entries
- PF-13: animate.md's four duration bands (100-150, 150-300, 300-500, 500-800 ms) and the easing `cubic-bezier(0.16, 1, 0.3, 1)`; quieter.md's 10-20px distances (vs 40px) and ease-out-quart.
- PF-03: overdrive.md's floor of 50 fps before simplifying.
- AX-06: android.md's `font_scale 1.3` test value (below AX-06's 200%).
- HIG-typography-07: distill.md's limits of one family, 3-4 sizes, 2-3 weights; 1-2 decorative/brand colours.
- NG-17: onboard.md's 1-3 core concepts and 3-7 steps per tour (both unsourced).
- RT-01 / RT-04: typeset.md's 16px web body floor and 45-75ch measure (both restate convention).
- TT-03: adapt.md's pointer-specific padding (8px 16px fine, 12px 20px coarse).
- PF-07: optimize.md's note that INP replaced FID in March 2024.
- Values with no matching entry: breakpoints 320-767 / 768-1023 / 1024+ and 640 / 768 / 1024px (the same file gives both sets); email width 600px; image quality 80-85%; saturation 70-85%; "10% rule"; 4-unit spacing base; 20/80 split (onboard, distill).

### Internal inconsistencies within Impeccable
- adapt.md gives two breakpoint sets (320-767 / 768-1023 / 1024+ and 640 / 768 / 1024px).
- colorize.md rejects "a fixed percentage rule"; quieter.md prescribes a "10% rule".
- colorize.md tints neutrals "only when the brand hue genuinely creates cohesion"; quieter.md recommends tinted greys over pure grey.
- layout.md wants deliberate contrast between tight and generous spacing; quieter.md says to replace extreme spacing variation with consistent rhythm.
- distill.md recommends hiding complexity behind modals, and in the same file replacing modal flows with inline editing.

### Behavioural claims made without a source
- ios.md: the edge-swipe back is "muscle memory"; reinvented controls are "the most common native slop"; custom transitions "disorient".
- android.md: an iOS app in Android skin is "the most common tell".
- adapt.md: different IA across contexts is "confusing"; "mobile users expect mobile patterns"; the bottom of the screen is easier to reach than the top; "many desktop devices have touch"; cheap Android phones reveal problems never seen on simulators.
- typeset.md: 45-75 characters is "comfortable"; light text on dark needs more leading, tracking and weight; paragraph spacing plus indent "double-marks" the boundary.
- layout.md: predictable structure and linearity are "affordances"; a 4-unit base gives "useful middle steps".
- colorize.md: "Rarity gives an accent force."
- animate.md: one rehearsed focal sequence beats repeated reveals; "Long feedback feels like latency"; deceleration curves read as "confident arrivals".
- optimize.md: 80-85% image quality is "usually imperceptible"; the user-perception check ("Does it feel faster?").
- onboard.md: show-don't-tell and interactive tours work better; teaching "20% that delivers 80% of value"; 3-7 tour steps; high skip rate means onboarding is too long or not valuable.
- clarify.md: warmth is welcome and jokes are not at high-stakes moments (direction matches HIG-writing-03, but no data).
- distill.md: "paradox of choice is real"; "Plain language always wins"; simpler designs load faster.
- quieter.md: quiet design "is harder than bold"; tinted greys add "depth without loudness"; reduced scale jumps create a "calmer feeling"; quieter text is "easier to read for extended periods".
- bolder.md: "Half-measures read as noise"; if every element got louder, the section got flatter.
- delight.md: "Warmth may reduce stress"; "Generic whimsy is worse than neutral clarity"; repetition turns charm into friction.
- overdrive.md: a particle system on a settings page is "embarrassing"; "Focus creates impact, excess creates noise"; the wow test detects quality.

## Coverage

| File | Entries |
|---|---|
| skill/reference/ios.md | 26 |
| skill/reference/android.md | 24 |
| skill/reference/adapt.md | 90 |
| skill/reference/adapt.native.md | 24 |
| skill/reference/typeset.md | 44 |
| skill/reference/layout.md | 36 |
| skill/reference/colorize.md | 30 |
| skill/reference/animate.md | 39 |
| skill/reference/optimize.md | 43 |
| skill/reference/onboard.md | 52 |
| skill/reference/clarify.md | 43 |
| skill/reference/distill.md | 46 |
| skill/reference/quieter.md | 35 |
| skill/reference/bolder.md | 16 |
| skill/reference/delight.md | 32 |
| skill/reference/overdrive.md | 48 |
| **Total** | **628** |
