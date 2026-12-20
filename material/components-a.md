# Material Design guidance: components A (actions and navigation)

Paraphrased extraction of every mobile-relevant guideline, do/don't caption and design-relevant number, with Google's stated reason, from 16 Material Design 3 component pages (buttons, FABs, button groups, toolbars, app bars, navigation bar, rail and drawer, tabs and search), including each page's Accessibility tab in full (target sizes, focus order, keyboard keys, labels). Source text is m3.material.io content version 2026-12-17_12-20-16, downloaded 2026-12-19. Each entry is compared with the Apple HIG layer (`apple-hig/`), the Impeccable layer (`impeccable/`) and the graded evidence (`evidence/`). Two pages (segmented buttons, navigation drawer) and the baseline variants on several others describe components Google now marks as no longer recommended in M3 Expressive; their guidance is kept because baseline M3 products still use them, and the replacement is noted.

## All buttons (`components/all-buttons`)
Source: https://m3.material.io/components/all-buttons

### Choosing buttons
- **MD-all-buttons-01** Choose a button type by the level of emphasis the action needs: high emphasis (FAB, extended FAB, FAB menu, filled button, split button, standard button group) for the primary or most common action; medium emphasis (tonal, elevated, outlined) for important actions that should not distract from the main task; low emphasis (connected button group, text button, icon button) for optional or supplementary actions. **Why:** Each type gives a different level of prominence, and emphasis should match the action's importance. **Kind:** usability **Values:** 10 button types; 3 emphasis levels **vs Apple:** HIG-buttons-03 agrees (prominent style for the most likely action) **vs Impeccable:** IMP-distill-10 agrees (one primary, few secondary, the rest tertiary)
- **MD-all-buttons-02** Reserve the FAB and extended FAB for a page's primary action; Google notes the extended FAB works best on large screens and the FAB menu offers several options. **Why:** They are the largest and most visually prominent buttons. **Kind:** usability **vs Impeccable:** IMP-android-09 agrees (FAB for a single primary action)
- **MD-all-buttons-03** Use the filled button for final or unblocking actions in a flow (Save, Confirm, Done). **Why:** Its primary colour makes it the most prominent button after the FAB. **Kind:** usability
- **MD-all-buttons-04** Use the split button for key actions that have several options (Send, Add, Create). **Why:** Its primary colour and menu icon suit a key action with variants. **Kind:** usability
- **MD-all-buttons-05** Use the elevated button only when a button needs visual separation from a patterned background. **Why:** none stated beyond the separation purpose. **Kind:** aesthetic **vs Impeccable:** IMP-distill-14 agrees (remove shadows that serve no function)
- **MD-all-buttons-06** Use the outlined button for actions that need attention but are not primary (See all, Add to cart), and for giving people a way to change their mind or leave a flow. **Why:** none stated beyond its medium emphasis. **Kind:** usability **vs Impeccable:** IMP-rubric-44 agrees (cancel on forms and modals)
- **MD-all-buttons-07** Use the text button for actions not essential to the user journey, and icon buttons for optional supplementary actions such as Bookmark or Star. **Why:** They are the least prominent and most compact button types. **Kind:** usability

### Hierarchy
- **MD-all-buttons-08** Give each screen a single prominent, high-emphasis button for the primary action, and arrange other elements so that other buttons read as less important. **Why:** The high-emphasis button "commands the most attention". **Kind:** usability **Values:** one high-emphasis button per screen **vs Apple:** HIG-buttons-03 differs (Apple allows one or two prominent buttons per view) **vs Impeccable:** IMP-rubric-17 agrees (one primary button per action group); IMP-distill-10 agrees
- **MD-all-buttons-09** When several buttons share a layout, use different colour styles to show each one's importance. **Why:** Colour styles create visual hierarchy. **Kind:** usability **vs Apple:** HIG-buttons-04 agrees (distinguish the preferred choice by style)

### Placement
- **MD-all-buttons-10** For a pair of actions, give the more important one the higher-emphasis style: filled next to text, filled next to outlined, or outlined next to text (the do images put the lower-emphasis button on the left, the higher on the right). **Why:** none stated beyond focusing attention on the primary action while offering alternatives. **Kind:** usability **vs Apple:** HIG-toolbars-16 agrees (primary action on the trailing side)
- **MD-all-buttons-11** A filled button can stand alone for a single important action. **Why:** none stated. **Kind:** usability
- **MD-all-buttons-12** Do not stack one button above another when there is room to put them side by side. **Why:** none stated. **Kind:** aesthetic

## Buttons (`components/buttons`)
Source: https://m3.material.io/components/buttons

### Overview and M3 Expressive changes
- **MD-buttons-01** Keep button labels concise and in sentence case. **Why:** Sentence case keeps proper nouns distinguishable ("Book with Flights", not all capitals). **Kind:** usability **vs Apple:** HIG-buttons-08 differs (Apple uses title-style capitalisation for button labels) **Evidence:** RT-20 agrees (consistent capitalisation; neither style is graded better); RT-14 agrees (avoid all caps beyond short labels)
- **MD-buttons-02** Default M3 buttons are 40dp tall with fully rounded corners (M2 buttons were 36dp with slight rounding); leading and trailing icons are 20dp. **Why:** none stated. **Kind:** aesthetic **Values:** height 40dp (small, default); M2 36dp; icon 20dp
- **MD-buttons-03** Use 16dp horizontal padding on small buttons; the older 24dp padding is no longer recommended. **Why:** 16dp matches the padding of the new sizes. **Kind:** aesthetic **Values:** 16dp (recommended), 24dp (not recommended)
- **MD-buttons-04** Buttons come in five sizes (extra small, small, medium, large, extra large) and two shapes (round, square); square corner radii are 12dp (XS, S), 16dp (M), 28dp (L, XL), and the pressed shape uses 8dp (XS, S), 12dp (M), 16dp (L, XL); round and square buttons share the same pressed shape. **Why:** none stated. **Kind:** aesthetic **Values:** square radii 12/12/16/28/28dp; pressed radii 8/8/12/16/16dp **vs Impeccable:** IMP-floor-42 differs (Impeccable prefers pills for small controls; M3 offers both pill and square)
- **MD-buttons-05** The neutral text button is no longer recommended; icons and labels share the same colour. **Why:** none stated. **Kind:** aesthetic

### Colour
- **MD-buttons-06** Other colour roles may replace the defaults (for example tertiary and on-tertiary) as long as container and text keep a 3:1 contrast ratio. **Why:** The default roles were chosen for coherence and familiarity. **Kind:** accessibility **Values:** 3:1 container to text **Evidence:** AX-01 conflicts (3:1 between container and label text is below the 4.5:1 WCAG requires for normal-size text such as a 14sp label)

### States and shape morph
- **MD-buttons-07** The elevated button sits at elevation 1 by default and 0 when disabled. **Why:** none stated. **Kind:** aesthetic **Values:** elevation 1; disabled 0
- **MD-buttons-08** Buttons may morph toward a squarer shape when pressed; toggle buttons also change resting shape on selection (round to square, or square to round if the unselected shape is square). **Why:** none stated. **Kind:** aesthetic

### Target areas
- **MD-buttons-09** Give extra small and small buttons a target of at least 48x48dp. **Why:** So they are "accessible". **Kind:** accessibility **Values:** 48x48dp minimum target **Evidence:** TT-03 agrees (48dp Android default) **vs Apple:** HIG-buttons-01 differs (44x44 pt hit region) **vs Impeccable:** IMP-android-10 agrees (48x48dp)

### Usage
- **MD-buttons-10** Do not overuse buttons; consider putting extra actions in a navigation rail, chips, text links or icon buttons, and low-priority actions in overflow menus or icon buttons. **Why:** Too many buttons on a screen "can disrupt the visual hierarchy". **Kind:** usability **vs Impeccable:** IMP-distill-23 agrees (fewer buttons, clearer path)
- **MD-buttons-11** Use buttons for discrete actions. **Why:** none stated. **Kind:** usability
- **MD-buttons-12** Let a button's width fit its label, or stretch responsively to the layout grid, but never make it narrower than its label text. **Why:** none stated (the don't shows label text overflowing the container). **Kind:** usability **vs Impeccable:** IMP-detect-53 agrees (no content wider than its container)
- **MD-buttons-13** In a button group with primary and secondary actions, give the primary one more emphasis through size, colour or shape. **Why:** none stated. **Kind:** usability

### Toggle buttons
- **MD-buttons-14** Use toggle buttons for binary selections such as Save or Favorite; they may change colour, shape and label when pressed. **Why:** none stated. **Kind:** usability
- **MD-buttons-15** Show an outlined icon when a toggle button is unselected and the filled version when selected; if no filled version exists, increase the icon weight. **Why:** none stated. **Kind:** usability **Evidence:** AX-05 agrees (selection shown by shape/fill, not colour alone)
- **MD-buttons-16** If a toggle button's label changes between states, keep both labels a similar length. **Why:** A big label change "is disruptive to the user and the page layout". **Kind:** usability **Evidence:** PF-17 agrees (avoid layout shift)

### Label text, container and icon
- **MD-buttons-17** Treat the label as the most important element: describe the action in 1 to 3 words. **Why:** The label describes what will happen when someone taps. **Kind:** usability **Values:** 1-3 words **vs Apple:** HIG-buttons-08 agrees (a few words, ideally a verb) **Evidence:** RT-20 agrees (specific verb labels) **vs Impeccable:** IMP-clarify-13 agrees (name the action)
- **MD-buttons-18** Do not truncate or wrap button labels; keep them fully visible on one line. **Why:** "For maximum legibility". **Kind:** usability **Evidence:** AX-06 tension (a no-wrap rule cannot hold at 200% text; Google itself relaxes it to two lines in MD-buttons-33) **vs Apple:** HIG-apple-in-app-purchase-04 agrees (titles that neither truncate nor wrap)
- **MD-buttons-19** Be careful putting outlined or text buttons beside visually similar elements such as chips or large text; an outlined button next to chips may need to be filled or tonal instead. **Why:** These styles depend on colour to be recognisable, and the outlined button looks very like a chip. **Kind:** usability
- **MD-buttons-20** Do not set a fixed button width smaller than the label text. **Why:** none stated. **Kind:** usability
- **MD-buttons-21** Put the optional icon on the leading side, before the label (left in left-to-right languages, right in right-to-left), and use icons whose meaning is clear. **Why:** Icons communicate the action and help draw attention. **Kind:** expectation **vs Apple:** HIG-right-to-left-10 broader (flip directional controls in RTL)
- **MD-buttons-22** Do not stack the icon above the label inside a button, and do not put two icons in one button. **Why:** none stated. **Kind:** aesthetic

### Colour styles
- **MD-buttons-23** Use the elevated style only when absolutely necessary, such as separating a button from a visually prominent background; for high emphasis prefer filled. **Why:** To avoid overusing shadows; higher elevation increases emphasis, so it should be used sparingly. **Kind:** aesthetic **vs Impeccable:** IMP-distill-14 agrees; IMP-android-17 agrees (tonal levels rather than arbitrary shadow)
- **MD-buttons-24** Use the filled style for important final actions that complete a flow (Save, Join now, Confirm), sparingly, ideally for one action per page; it may use tertiary colours. **Why:** It has the most visual impact after the FAB. **Kind:** usability **Values:** ideally one per page **vs Apple:** HIG-buttons-03 differs (one or two)
- **MD-buttons-25** Use the tonal style where a lower-priority button needs a little more emphasis than an outline, such as Next in onboarding. **Why:** none stated. **Kind:** usability
- **MD-buttons-26** Use the outlined style for important but non-primary actions, paired with a filled button for alternatives; place it on simple backgrounds, not images or video; on images, give it a contrasting fill or use a filled button. **Why:** Legibility of the label over busy backgrounds. **Kind:** usability **Evidence:** AX-01 agrees (contrast over images)
- **MD-buttons-27** Use the text style for the lowest-priority actions, on simple backgrounds; do not underline it (use hyperlinked body text for links); make sure its label colour is always distinguishable from non-button text. **Why:** It has no visible container until interaction, so colour is what identifies it. **Kind:** usability **Evidence:** AX-05 tension (a text button relies on colour to be identified as a control)
- **MD-buttons-28** Use text buttons in dialogs, aligned to the trailing edge (right in LTR, left in RTL); text buttons also suit cards and snackbars. **Why:** With no container they do not distract from nearby content and they unify the action with the dialog text. **Kind:** expectation

### Adaptive design
- **MD-buttons-29** Choose button position by screen size (end-aligned below content in a compact window, start-aligned beside content in a large one), keep icon and label grouped and centred as width changes, and constrain button width or place buttons beside other elements in large windows rather than letting them stretch into long flat bars. **Why:** none stated. **Kind:** aesthetic
- **MD-buttons-30** Keep buttons and other items in the same order on large and small screens even when they move in the layout. **Why:** It gives a consistent experience for screen readers and keyboard navigation. **Kind:** accessibility **vs Impeccable:** IMP-layout-13 agrees (focus order matches visual order); IMP-audit-native-07 agrees

### Accessibility
- **MD-buttons-31** Support people using assistive technology to navigate to a button, activate it and perform its action. **Why:** none stated. **Kind:** accessibility
- **MD-buttons-32** Give enabled buttons 3:1 contrast with the background, measured from the container for elevated, filled and tonal styles and from the label text for outlined and text styles. **Why:** To meet accessibility best practice. **Kind:** accessibility **Values:** 3:1 **Evidence:** AX-01 agrees for containers (3:1 for UI components); AX-01 conflicts for outlined and text buttons (their label is text and needs 4.5:1 unless large)
- **MD-buttons-33** Choose concise strings; on Android, a label should fit within two lines at 200% text size, and if it still truncates, give a single-tap way to reach the full content. **Why:** To avoid excessive wrapping or truncation. **Kind:** accessibility **Values:** 200% text size; two lines maximum **Evidence:** AX-06 agrees (200% scaling without lost content) **vs Apple:** HIG-typography-27 agrees (minimise truncation at large sizes)
- **MD-buttons-34** On the web, use a modified motion curve where rapid repeated clicks or taps are expected. **Why:** It avoids resonant effects from overlapping animations and gives a smoother experience. **Kind:** system-behaviour
- **MD-buttons-35** Keyboard: Tab moves to a button; Space or Enter activates it. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-23 agrees (keyboard access)
- **MD-buttons-36** Make a button's accessibility label match its visible label (Done, Send, Reply), adding context only if necessary. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-04 broader (accessible names)

## Button groups (`components/button-groups`)
Source: https://m3.material.io/components/button-groups

### Overview and colour
- **MD-button-groups-01** Use the connected button group instead of the segmented button, which is no longer recommended. **Why:** none stated. **Kind:** system-behaviour
- **MD-button-groups-02** Fill button groups with filled, tonal, outlined or elevated buttons; avoid standard icon buttons or text buttons in a group. **Why:** Those have no container treatment. **Kind:** aesthetic

### Measurements
- **MD-button-groups-03** Standard groups pad between buttons by size so each keeps a 48dp target: 18dp (XS), 12dp (S), 8dp (M, L, XL). **Why:** To ensure a minimum accessible target size of 48dp. **Kind:** accessibility **Values:** 18/12/8/8/8dp; 48dp target **Evidence:** TT-03 agrees; TT-05 narrower (here spacing is what guarantees the target area, not a separate gap rule) **vs Impeccable:** IMP-android-10 conflicts in part (Impeccable asks 8dp between targets on top of 48dp; M3's XS and S padding exists to build the 48dp target itself)
- **MD-button-groups-04** Connected groups use 2dp padding at every size, with inner corners of 4dp (XS), 8dp (S, M), 16dp (L), 20dp (XL); XS and S connected groups keep 48dp targets and a 48dp minimum width. **Why:** 2dp gives visual consistency at scale. **Kind:** aesthetic **Values:** 2dp; inner radii 4/8/8/16/20dp; 48dp target and minimum width

### Usage
- **MD-button-groups-05** In a standard group, selection changes the selected button's shape and width (and colour for a toggle) and adjacent buttons briefly change width. **Why:** Adds expression and makes buttons respond to each other. **Kind:** aesthetic
- **MD-button-groups-06** Keep all buttons in a standard group the same size and shape by default; use multiple sizes only for hero moments, avoid mixing sizes often, and use a different shape only for selection or to add meaning or contrast. **Why:** none stated. **Kind:** aesthetic
- **MD-button-groups-07** Use a connected group to select options, switch views or sort elements, when the content is related and buttons can be selected (single or multi-select toggle patterns); avoid it when none of the buttons can be toggled. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-segmented-controls-02 agrees (closely related choices); HIG-segmented-controls-04 agrees (no action segments in a selection control)
- **MD-button-groups-08** Do not mix colour styles in a connected group. **Why:** It can make selection and emphasis unclear. **Kind:** usability

### Container
- **MD-button-groups-09** A standard group hugs its buttons with padding so they can animate without disturbing the layout; a connected group spans the width of its page or surface, with a maximum width in larger windows. **Why:** Animation without disrupting layout; avoiding a group that grows too wide. **Kind:** aesthetic

### Adaptive design
- **MD-button-groups-10** Keep a button group on a single line; never wrap it to a second line (stack separate groups instead; groups do not interact vertically). **Why:** none stated. **Kind:** usability
- **MD-button-groups-11** In compact windows use smaller, narrower buttons so all fit; in large windows use larger, wider ones; do not stretch icon buttons beyond the wide setting. **Why:** To fit or fill the space. **Kind:** aesthetic
- **MD-button-groups-12** Preserve each button's visual hierarchy across breakpoints: the primary action stays the largest, widest or most prominent. **Why:** none stated. **Kind:** usability
- **MD-button-groups-13** Trailing buttons may collapse into an overflow menu at small breakpoints and reappear at larger ones; put the overflow menu at the trailing end of the group. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-toolbars-01 agrees (define what moves to overflow as space narrows)

### Behaviour
- **MD-button-groups-14** A selected button changes shape from round to square or square to round. **Why:** none stated. **Kind:** aesthetic

### Accessibility
- **MD-button-groups-15** Support people using assistive technology to reach and use each button and to tell which buttons are selected. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-05 agrees (selection not by colour alone, here via shape change)
- **MD-button-groups-16** Give every button in a group a minimum 48x48dp target, and do not reduce the larger inner padding of XS and S groups. **Why:** That padding is what keeps those targets accessible. **Kind:** accessibility **Values:** 48x48dp **Evidence:** TT-03 agrees **vs Impeccable:** IMP-android-10 agrees on 48dp
- **MD-button-groups-17** Do not make the group container focusable; initial focus lands on the first button, then moves through each button. **Why:** none stated. **Kind:** accessibility **vs Impeccable:** IMP-audit-native-07 agrees (logical traversal)
- **MD-button-groups-18** Keyboard: Tab reaches the group, arrow keys move between buttons inside it, Space or Enter selects the focused button (the key table also lists Tab as moving between buttons, which is inconsistent with the prose). **Why:** none stated. **Kind:** accessibility **Evidence:** AX-23 agrees
- **MD-button-groups-19** Do not label the group container; label each button following the button and icon-button guidance. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-04 agrees

## FABs (`components/floating-action-button`)
Source: https://m3.material.io/components/floating-action-button

### Overview and variants
- **MD-fab-01** Use a FAB for the most common or important action on a screen, with a clear, understandable icon; it persists on screen while content scrolls. **Why:** none stated beyond the FAB being the screen's primary action. **Kind:** usability **vs Impeccable:** IMP-android-09 agrees; IMP-android-19 agrees (one FAB for one primary action) **vs Apple:** none (iOS has no FAB counterpart; Apple puts the primary action in a toolbar, HIG-toolbars-16)
- **MD-fab-02** Choose among three sizes by layout hierarchy: FAB (smallest, for compact windows where other actions are on screen), medium FAB (most recommended; compact and medium windows), large FAB (any breakpoint when the primary action must be prominent; best at expanded and larger). The small FAB is no longer recommended, nor are surface-colour FABs. **Why:** The medium FAB gives important actions presence "without taking up too much space"; the large FAB's size helps draw attention on big screens. **Kind:** usability
- **MD-fab-03** Any of six colour mappings (primary/secondary/tertiary, container or not) may be used; they give the same legibility, so the choice is purely stylistic. When using a non-default mapping, make the state layer colour match the icon colour. **Why:** none stated. **Kind:** aesthetic **Values:** hovered 8% state layer and elevation 4; focused and pressed 10% state layer

### Usage
- **MD-fab-04** Align the FAB left, centre or right, above the navigation bar or nested in it. **Why:** none stated. **Kind:** aesthetic
- **MD-fab-05** Not every screen needs a FAB, for example when images themselves are the primary actions. **Why:** none stated. **Kind:** usability
- **MD-fab-06** Do not show more than one FAB on a screen. **Why:** Several FABs make it hard to tell what the primary action is. **Kind:** usability **vs Impeccable:** IMP-android-19 agrees (never stack FABs)
- **MD-fab-07** Transform the FAB into an extended FAB on larger screens or when a label is needed, or into a FAB menu when several kinds of related action exist. **Why:** none stated. **Kind:** usability

### Actions
- **MD-fab-08** Use a FAB for primary, positive, constructive actions (create, favourite, share, start a process); it can act on the current screen or open a new one. **Why:** none stated. **Kind:** usability
- **MD-fab-09** Do not use a FAB for minor, overflow, unclear or destructive actions: archive or trash, alerts or errors, limited tasks such as cutting text, or controls better suited to a toolbar (volume, font colour). **Why:** none stated. **Kind:** usability **vs Apple:** HIG-buttons-10 agrees in spirit (no prominent primary role for destructive actions)

### Container and icon
- **MD-fab-10** Do not cover the FAB container with other elements such as badges, and give it enough colour contrast with the surface behind it. **Why:** The FAB container needs to stand out from its background. **Kind:** usability **Evidence:** AX-01 agrees (3:1 for UI components)
- **MD-fab-11** Use a clear, simple, filled (not outlined) icon such as add, message or edit; avoid confusing or open-ended icons for less common actions. On the web, show a tooltip with a text label on hover. **Why:** none stated. **Kind:** usability **Evidence:** NG-07 agrees (icon-only actions need labels; here only via tooltip) **vs Impeccable:** IMP-rubric-65 tension (icon-only primary control)
- **MD-fab-12** Do not put notifications in a FAB or duplicate actions found elsewhere on the screen. **Why:** none stated. **Kind:** usability

### Adaptive design
- **MD-fab-13** In compact and medium windows place the FAB in the lower right corner; in expanded windows consider the upper left, for example in the navigation rail. **Why:** Lower right is "easy to reach" and less likely to cover important content; upper left makes it one of the first interactive elements people see. **Kind:** usability **Evidence:** TT-11 agrees (reach rationale; Google cites no data); TT-10 caution (the thumb-zone map behind such advice is not measured) **vs Impeccable:** IMP-rubric-105 agrees (primary actions in the thumb zone)
- **MD-fab-14** Use a medium FAB in mobile layouts and a large FAB on tablets and large screens. **Why:** none stated. **Kind:** aesthetic
- **MD-fab-15** A FAB may sit inside a navigation component such as the rail, but individual components such as cards should never have their own FAB. **Why:** none stated (the don't shows a busy screen of cards each with a FAB). **Kind:** usability

### Behaviours
- **MD-fab-16** Animate the FAB onto screen by expanding from a central point; it moves separately from content because of its importance. **Why:** Its relative importance. **Kind:** aesthetic
- **MD-fab-17** During a screen transition that changes the layout, make the FAB disappear and reappear; bring it back only if it is relevant to the new screen, and in the same position if possible. **Why:** none stated. **Kind:** expectation
- **MD-fab-18** The FAB may expand into any shape with a container transform (a structural surface or a full-screen one), or into a FAB menu. **Why:** none stated. **Kind:** aesthetic **Evidence:** PF-14 agrees (transitions that show where things came from)
- **MD-fab-19** Keep FABs in place on scroll; an extended FAB may collapse into a FAB on scroll and expand on reaching the bottom of the view. **Why:** none stated. **Kind:** system-behaviour
- **MD-fab-20** When switching tabs, make the FAB briefly disappear and reappear as new content settles; do not slide it with the body content. **Why:** This shows the FAB is not attached to any particular tab. **Kind:** expectation

### Accessibility
- **MD-fab-21** Support people using assistive technology to reach and activate the FAB, perform its action, and expand and minimise an extended FAB. **Why:** none stated. **Kind:** accessibility
- **MD-fab-22** Never disable the FAB; if its action is unavailable, do not show the FAB. **Why:** none stated. **Kind:** accessibility **vs Apple:** HIG-tab-bars-05 differs (Apple warns against controls that come and go, for tab buttons; different component)
- **MD-fab-23** Give the FAB icon at least 3:1 contrast with its container. **Why:** none stated (do/don't). **Kind:** accessibility **Values:** 3:1 **Evidence:** AX-01 agrees (3:1 for graphical UI components)
- **MD-fab-24** Prioritise the FAB in focus order; on mobile, focus may go from the app bar to the navigation bar and then skip other content to land on the FAB. **Why:** It creates "an efficient experience" for assistive-technology users. **Kind:** accessibility **vs Impeccable:** IMP-layout-13 conflicts in part (Impeccable wants focus order to match visual order; Google deliberately jumps the FAB ahead of content)
- **MD-fab-25** Consider a tooltip with the FAB's label when it is focused (supported on web). **Why:** Surfaces the label of an icon-only control. **Kind:** accessibility
- **MD-fab-26** On expanded breakpoints consider placing the FAB in the upper left so screen-reader users reach it sooner, but test the placement with users across browser windows; in compact and medium windows the lower right is best. **Why:** Easier reach for screen-reader users; Google says testing with users is "critical". **Kind:** accessibility **Research claim:** none; Google asks teams to test rather than citing a study
- **MD-fab-27** On the web, do not let the FAB completely hide an actionable element and its focus indicator; partial overlap is acceptable if the focus indicator stays visible. **Why:** Accessibility for keyboard users. **Kind:** accessibility
- **MD-fab-28** Keyboard: Tab lands on the FAB; Space or Enter performs its default action. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-23 agrees
- **MD-fab-29** Write an accessibility label that describes the action, such as "Compose a new message". **Why:** none stated. **Kind:** accessibility **Evidence:** AX-04 agrees (icon buttons need accessible names) **vs Impeccable:** IMP-clarify-31 agrees

## Extended FABs (`components/extended-fab`)
Source: https://m3.material.io/components/extended-fab

### Overview and sizes
- **MD-extended-fab-01** Use an extended FAB instead of a FAB when a text label is needed to understand the action. **Why:** none stated beyond clarity. **Kind:** usability **Evidence:** NG-07 agrees (labels on icons)
- **MD-extended-fab-02** Extended FABs come in small (56dp), medium (80dp) and large (96dp) heights matching the FAB sizes; the baseline 56dp extended FAB and surface colour styles are no longer recommended; typography is larger (title medium on small). Keep 16dp margins around it. **Why:** Matching sizes make transitions between FAB and extended FAB easier. **Kind:** aesthetic **Values:** 56/80/96dp heights; 16dp margins; baseline: 56dp height, 80dp minimum width, 16dp radius, 24dp icon, 16dp padding

### Usage
- **MD-extended-fab-03** Use an extended FAB on long scrolling screens that need persistent access to an action (checkout, publish), and where a label clarifies or adds emphasis to the main action. **Why:** It keeps the main action visible at all times. **Kind:** usability
- **MD-extended-fab-04** Use the extended FAB where an icon alone would be ambiguous, keeping the relationship between icon and label clear. **Why:** It has room for both label and icon. **Kind:** usability **Evidence:** NG-07 agrees
- **MD-extended-fab-05** Use only one extended FAB per screen; put other high-level actions in buttons elsewhere. **Why:** Multiple FABs compete for attention and disrupt visual hierarchy. **Kind:** usability **vs Impeccable:** IMP-android-19 agrees
- **MD-extended-fab-06** Do not use an extended FAB as one option in a set of actions; use a filled button instead. **Why:** A filled button gives similar emphasis within a group. **Kind:** usability
- **MD-extended-fab-07** Choose the size for the emphasis needed: a large extended FAB can suit a compact window with one prominent action; use medium or large at larger breakpoints. **Why:** none stated. **Kind:** aesthetic

### Anatomy
- **MD-extended-fab-08** The container is a rounded rectangle that hugs its contents and grows with text length. **Why:** none stated. **Kind:** aesthetic
- **MD-extended-fab-09** An extended FAB may omit the icon but must never show an icon without a label. **Why:** none stated. **Kind:** usability
- **MD-extended-fab-10** Use a label of 1 to 2 words at most, allowing for localisation growth; shorten it as needed (an icon can add context) and do not wrap or truncate it. **Why:** Localisation can increase characters and width. **Kind:** usability **Values:** 1-2 words **Evidence:** RT-10 agrees (short, truncation-safe labels)

### Placement
- **MD-extended-fab-11** Place the extended FAB above the rest of the UI (for example above the navigation bar), not on top of toolbars, not in the upper half of a mobile screen, and not on cards or inside other containers such as dialogs. **Why:** Over a toolbar it disrupts the consistency of elevation and surface layers; in the upper half it "disrupts the reading of the UI". **Kind:** usability **Evidence:** TT-11 agrees (bottom placement)
- **MD-extended-fab-12** Avoid other floating components, such as the floating toolbar, on screen with an extended FAB (a floating toolbar may pair with a regular FAB). **Why:** none stated. **Kind:** aesthetic

### Responsive layout
- **MD-extended-fab-13** Let the FAB and extended FAB transform into each other with available space: a FAB in a collapsed navigation rail, an extended FAB when the rail is expanded. **Why:** none stated. **Kind:** system-behaviour
- **MD-extended-fab-14** Mirror the extended FAB's elements in right-to-left languages (icon right of the label). **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-right-to-left-10 agrees
- **MD-extended-fab-15** In compact and medium windows put the extended FAB at the bottom, centred or trailing-aligned; in expanded and larger windows put it at the bottom right in both LTR and RTL, or in the navigation rail. **Why:** none stated. **Kind:** expectation

### Behaviour
- **MD-extended-fab-16** Animate appearance with an enter/exit transition; it may expand into any shape with a container transform; it may shrink into a FAB when scrolling down and expand when scrolling up (shape changes, icon moves left, label fades in). **Why:** To take up less space temporarily. **Kind:** system-behaviour

### Accessibility
- **MD-extended-fab-17** Support people using assistive technology to reach and activate the extended FAB. **Why:** none stated. **Kind:** accessibility
- **MD-extended-fab-18** On large web screens consider placing the extended FAB in the upper left, as in an expanded navigation rail; in smaller windows use the lower right corner; place it where it is easy to reach and does not cover other actionable elements. **Why:** Easier for screen-reader users to reach; lower right avoids obstruction. **Kind:** accessibility **Evidence:** TT-11 agrees
- **MD-extended-fab-19** Prioritise the extended FAB in focus order (app bar, navigation bar, then the extended FAB), and treat its label and icon as one focusable element; it needs no tooltip because it has a visible label. **Why:** An efficient experience for assistive-technology users. **Kind:** accessibility **vs Impeccable:** IMP-layout-13 conflicts in part (focus deliberately departs from visual order)
- **MD-extended-fab-20** Keyboard: Tab moves focus to the extended FAB; Space or Enter activates it. **Why:** none stated. **Kind:** accessibility
- **MD-extended-fab-21** Use consistent icons and labels with one distinct purpose (Compose icon with Compose label), and start the accessibility label with the same first word as the visible label ("Create" becomes "Create a new invite"). **Why:** To ensure the action is clear. **Kind:** accessibility **Evidence:** AX-04 agrees **vs Apple:** none found

## FAB menu (`components/fab-menu`)
Source: https://m3.material.io/components/fab-menu

### Overview
- **MD-fab-menu-01** Use a FAB menu, opened from a FAB, to show 2 to 6 related actions; it replaces the M2 speed dial and any stack of small FABs, and is never used with an extended FAB. **Why:** Contrasting colour and large items focus attention. **Kind:** usability **Values:** 2-6 items **vs Impeccable:** IMP-android-19 agrees (no stacked FABs)

### Measurements
- **MD-fab-menu-02** FAB menu items use the medium button measurements; the close button is always 56dp; the FAB keeps 16dp margins, and the menu animates from the FAB's top trailing edge, with close button and FAB sharing that corner as anchor (larger FABs push the menu higher: 40dp bottom margin for the medium FAB, 56dp for the large). On web, a 4dp gap between FAB and menu is recommended. **Why:** To ensure a smooth animation and that the close button appears where the FAB was. **Kind:** aesthetic **Values:** close button 56dp; 16dp margins; 40dp / 56dp bottom margins; 4dp web gap

### Usage
- **MD-fab-menu-03** Always open the FAB menu from a FAB and show it in the same place as that FAB; never open it from an extended FAB or other component. **Why:** Actions become immediately accessible while the UI stays clean because actions are hidden when not needed. **Kind:** usability
- **MD-fab-menu-04** Align the FAB menu to the trailing edge of the window, which in RTL means the left edge with the element layout mirrored. **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-right-to-left-10 agrees
- **MD-fab-menu-05** Put only closely related actions under one action (such as Share) in a FAB menu; never group unrelated actions, and never use a FAB menu with one item. **Why:** none stated. **Kind:** usability **Values:** minimum 2 items **Evidence:** NG-20 agrees (do not use a menu for one item)
- **MD-fab-menu-06** Do not use a FAB menu when the FAB is paired with a floating toolbar or navigation rail (a plain FAB is fine there). **Why:** It prevents "cognitive overload and interface clutter". **Kind:** usability
- **MD-fab-menu-07** Match the FAB menu's colour set (primary, secondary, tertiary) to the FAB's colour style. **Why:** none stated. **Kind:** aesthetic

### Anatomy
- **MD-fab-menu-08** Always give FAB menu items label text; keep the icons too and remove them only if necessary. **Why:** Icons make each item easy to identify and differentiate. **Kind:** usability **Evidence:** NG-07 agrees (label plus icon)
- **MD-fab-menu-09** Let each item hug its content with consistent padding; do not truncate text, set fixed widths, expand containers to equal widths, or change the rounded shapes. **Why:** Items should look consistent. **Kind:** aesthetic

### Adaptive layout
- **MD-fab-menu-10** Open the FAB menu from a FAB sized for the window class (larger FABs in larger windows), keep it anchored to the same corner or edge at every size, and increase margins from 16dp to 24dp in large and extra-large windows; on web it uses the menu component. **Why:** On web, consistency with other desktop apps. **Kind:** aesthetic **Values:** 16dp to 24dp margins

### Behaviour
- **MD-fab-menu-11** Transform the FAB into the menu's close button and bring the items in with the enter/exit transition, originating from a trailing corner of the FAB, preferably the top one. **Why:** none stated. **Kind:** aesthetic
- **MD-fab-menu-12** On the web, do not let the FAB menu completely cover an actionable element and its focus indicator. **Why:** Keyboard accessibility. **Kind:** accessibility
- **MD-fab-menu-13** When window height is limited (such as a phone in landscape), let the items scroll, behind the close button. **Why:** none stated. **Kind:** usability **Evidence:** AX-11 agrees (works in landscape)
- **MD-fab-menu-14** Any FAB menu item may expand into another shape with a container transform (for example a full-screen dialog). **Why:** none stated. **Kind:** aesthetic

### Accessibility
- **MD-fab-menu-15** Support people using assistive technology to navigate and use the FAB menu with correct focus. **Why:** none stated. **Kind:** accessibility
- **MD-fab-menu-16** FAB menu elements meet a minimum 48dp target with sufficient spacing by default. **Why:** none stated. **Kind:** accessibility **Values:** 48x48dp minimum **Evidence:** TT-03 agrees **vs Impeccable:** IMP-android-10 agrees
- **MD-fab-menu-17** When the menu scrolls, keep the close button unobstructed and easy to reach, with items passing behind it. **Why:** The close button "should always be easy to access". **Kind:** accessibility **Evidence:** NG-18 agrees in spirit (a visible close control)
- **MD-fab-menu-18** When the menu opens, keep initial focus on the close button (in the FAB's place), then move focus through items from top to bottom. **Why:** none stated. **Kind:** accessibility
- **MD-fab-menu-19** Keyboard: Tab moves to the next interactive element; Space or Enter activates the focused button or item. **Why:** none stated. **Kind:** accessibility
- **MD-fab-menu-20** On Android, label the close button "Toggle menu" with role Button and an expanded or collapsed state; label each item with its visible text and role Button. **Why:** The state tells screen readers what will happen when the button is toggled. **Kind:** accessibility **Evidence:** AX-04 agrees
- **MD-fab-menu-21** On web, follow FAB and menu accessibility guidance, and label the FAB to describe the menu it opens. **Why:** On web the FAB menu is a FAB plus a menu component. **Kind:** accessibility

## Icon buttons (`components/icon-buttons`)
Source: https://m3.material.io/components/icon-buttons

### Overview
- **MD-icon-buttons-01** Use a system icon with a clear meaning in every icon button. **Why:** none stated beyond clarity. **Kind:** usability **Evidence:** NG-07 tension (icon-only controls are understood less reliably; Google relies on clear icons plus tooltips and accessibility labels) **vs Apple:** HIG-toolbars-14 agrees (simple recognisable symbols) **vs Impeccable:** IMP-rubric-65 conflicts (Impeccable says label icons and avoid icon-only navigation; for actions it is a tension rather than a direct conflict)
- **MD-icon-buttons-02** On the web, show a tooltip describing the action on hover. **Why:** none stated. **Kind:** usability
- **MD-icon-buttons-03** Icon buttons come in five sizes, extra small 32dp, small 40dp (default), medium 56dp, large 96dp, extra large 136dp, three widths (narrow, default, wide), two shapes and four colour styles; square corner radii are 12/12/16/28/28dp and pressed radii 8/8/12/16/16dp. **Why:** none stated. **Kind:** aesthetic **Values:** 32/40/56/96/136dp; radii as listed
- **MD-icon-buttons-04** Other colour roles may be used if container and icon keep 3:1 contrast. **Why:** Default roles were chosen for coherence and familiarity. **Kind:** accessibility **Values:** 3:1 **Evidence:** AX-01 agrees (3:1 for graphical objects)
- **MD-icon-buttons-05** State layers: hovered 8%, focused and pressed 10%, disabled 10%; the standard icon button's container is invisible until a state layer appears. **Why:** none stated. **Kind:** aesthetic **Values:** 8% / 10%

### Target sizes
- **MD-icon-buttons-06** Give extra small and small icon buttons a target of at least 48x48dp. **Why:** "To be accessible". **Kind:** accessibility **Values:** 48x48dp **Evidence:** TT-03 agrees **vs Apple:** HIG-buttons-01 differs (44x44 pt) **vs Impeccable:** IMP-android-10 agrees

### Usage and colour
- **MD-icon-buttons-07** Use icon buttons for common actions: default icon buttons can open other elements such as a menu or search; toggle icon buttons represent binary on/off actions such as favourite or bookmark. They can sit on the background or in containers such as cards, app bars and toolbars. **Why:** none stated. **Kind:** usability
- **MD-icon-buttons-08** Order of emphasis is filled, tonal, outlined, standard; use filled, tonal or outlined when the button needs separation from the background, and a background behind the icon so it is easy to see on any surface. **Why:** Visibility on any surface. **Kind:** usability
- **MD-icon-buttons-09** When mixing button variants, use colour styles to make the primary action clear. **Why:** none stated. **Kind:** usability
- **MD-icon-buttons-10** Use filled icon buttons for high-emphasis key actions (Google's examples include downloading or deleting) and sparingly. **Why:** For visual impact. **Kind:** usability
- **MD-icon-buttons-11** Use tonal as a middle ground for secondary actions paired with a high-emphasis one (Raise hand next to a filled End call); outlined for medium emphasis when the button is not the focus (browsing card sets); standard for low emphasis or on colourful surfaces. **Why:** To establish emphasis and direct people to important actions. **Kind:** usability

### Size and width
- **MD-icon-buttons-12** Use size and width to make the main action the most prominent (start/stop, play/pause); when buttons are of similar importance, make them the same size. **Why:** Visual hierarchy. **Kind:** usability **vs Apple:** HIG-buttons-04 differs (Apple distinguishes the preferred button by style, not size)

### Icon
- **MD-icon-buttons-13** Use filled icons in default icon buttons; in toggle buttons use the outlined icon when unselected and the filled version when selected. **Why:** none stated. **Kind:** usability
- **MD-icon-buttons-14** If no filled version of a selected toggle icon exists, raise the icon weight to semibold, or bold if semibold is not distinct enough. **Why:** So selection is communicated by at least two properties, not colour alone. **Kind:** accessibility **Evidence:** AX-05 agrees (colour never the only signal)
- **MD-icon-buttons-15** Use the container where the button needs more visual separation from the background or other elements, such as over images. **Why:** It provides increased contrast and hierarchy. **Kind:** usability

### Placement
- **MD-icon-buttons-16** Use icon buttons for common, easily understood actions, and only a few at once; in dense layouts, group popular actions in a toolbar or button group. **Why:** Those components draw attention or add interaction between buttons. **Kind:** usability

### Behaviour
- **MD-icon-buttons-17** On hover, show a tooltip that describes the action ("Add to favorites"), not the icon's name, in clear, concise text. **Why:** none stated. **Kind:** usability
- **MD-icon-buttons-18** Use toggle icon buttons only where the icon can be selected; never for actions without a selected state, such as an overflow-menu button; the icon becomes filled (or semibold) on selection. **Why:** none stated. **Kind:** usability

### Accessibility
- **MD-icon-buttons-19** Support people using assistive technology to understand the icon's meaning, reach and activate the button and, where applicable, get a tooltip describing its purpose. **Why:** none stated. **Kind:** accessibility
- **MD-icon-buttons-20** Give the icon at least 3:1 contrast with the surface or background. **Why:** none stated. **Kind:** accessibility **Values:** 3:1 **Evidence:** AX-01 agrees
- **MD-icon-buttons-21** Keyboard: Tab lands on a non-disabled icon button; Space or Enter activates it. **Why:** none stated. **Kind:** accessibility
- **MD-icon-buttons-22** Write an accessibility label that describes the action ("Add to favorites", "Bookmark", "Send message"). **Why:** none stated. **Kind:** accessibility **Evidence:** AX-04 agrees **vs Impeccable:** IMP-clarify-31 agrees
- **MD-icon-buttons-23** Keep each icon button's target at least 48dp, even when nested inside another component such as an app bar. **Why:** none stated. **Kind:** accessibility **Values:** 48dp **Evidence:** TT-03 agrees
- **MD-icon-buttons-24** Do not apply density to icon buttons by default; offer density as a user choice (a denser layout or theme), and keep density controls at 48x48 CSS px or more. **Why:** Default density pushes targets below the required 48x48 CSS px. **Kind:** accessibility **Values:** 48x48 CSS px **Evidence:** TT-02 broader (Google's 48 px exceeds the WCAG 24 px floor); TT-03 agrees
- **MD-icon-buttons-25** On web, show a tooltip carrying the accessibility label. **Why:** none stated. **Kind:** accessibility

## Segmented buttons (`components/segmented-buttons`)
Source: https://m3.material.io/components/segmented-buttons

Google marks the segmented button as no longer recommended in M3 Expressive; the connected button group (MD-button-groups-07) replaces it with mostly the same function. The guidance below still applies to baseline M3 products.

### Overview
- **MD-segmented-buttons-01** Use the connected button group instead of the segmented button in M3 Expressive. **Why:** It has "mostly the same functionality" with an updated visual design. **Kind:** system-behaviour
- **MD-segmented-buttons-02** Use segmented buttons for simple choices among 2 to 5 items; for more items or complex choices use chips. **Why:** Choices "should be scoped". **Kind:** usability **Values:** 2-5 segments **vs Apple:** HIG-segmented-controls-05 agrees (about five on iPhone) **Evidence:** FI-15 agrees (visible options for short lists)
- **MD-segmented-buttons-03** Segmented buttons are 40dp tall with fully rounded corners and sentence-case labels (M2 used all caps); width is dynamic, each segment gets an equal share; 1dp outline; centred labels; minimum 12dp side padding; 8dp between elements; 48dp target; each density step removes 4dp of height. **Why:** none stated. **Kind:** aesthetic **Values:** 40dp height; 1dp outline; 12dp min padding; 8dp gap; 48dp target; -4dp per density step **vs Apple:** HIG-segmented-controls-09 differs (title-style capitalisation)

### Usage and anatomy
- **MD-segmented-buttons-04** Use segmented buttons to select options, switch views or sort elements. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-segmented-controls-10 agrees (switch between closely related views)
- **MD-segmented-buttons-05** Do not use more than five segments; with more than five choices use another component such as chips. **Why:** Choices should be scoped. **Kind:** usability **Values:** maximum 5
- **MD-segmented-buttons-06** If a segment uses an icon without text, the icon must clearly communicate its option. **Why:** none stated. **Kind:** usability **Evidence:** NG-07 tension (icon-only options)
- **MD-segmented-buttons-07** Keep labels short, succinct and of consistent length; if a label will not fit, consider an icon alone; never let segments wrap onto a new line. **Why:** none stated. **Kind:** usability
- **MD-segmented-buttons-08** Use one label type for all segments; do not mix icon-only segments with text segments. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-segmented-controls-07 agrees (text or images, not a mix)
- **MD-segmented-buttons-09** Use single-select to choose one option from up to five (such as a beverage size); use multi-select when any number from none to all may be selected (such as price-range filters). **Why:** none stated. **Kind:** usability **vs Apple:** HIG-segmented-controls-01 differs (on iPhone and iPad the segmented control is single-choice only)

### Placement and behaviour
- **MD-segmented-buttons-10** Keep adequate margins from the viewport edge; on larger screens cap segment padding so the set does not span the full width of the screen or pane. **Why:** Full-width segments leave too much padding around labels, making the button "less usable". **Kind:** usability
- **MD-segmented-buttons-11** Segmented buttons may sit on other components such as bottom sheets or full-screen dialogs. **Why:** none stated. **Kind:** usability
- **MD-segmented-buttons-12** In segments with both icon and label, replace the icon with a checkmark when the segment is selected. **Why:** none stated (see accessibility: selection shown by more than colour). **Kind:** accessibility **Evidence:** AX-05 agrees

### Accessibility
- **MD-segmented-buttons-13** Support people using assistive technology to reach and activate segments and understand what each selection does. **Why:** none stated. **Kind:** accessibility
- **MD-segmented-buttons-14** Keyboard: Tab reaches the control, arrow keys move between segments; in single-select, Space or Enter selects or unselects the focused segment; in multi-select, Space or Enter selects an unselected segment, selects all, or unselects a selected one. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-23 agrees
- **MD-segmented-buttons-15** Give the outline at least 3:1 contrast with the background or surface. **Why:** Segmented buttons are clusters of similar components, and the outline helps distinguish each one. **Kind:** accessibility **Values:** 3:1 **Evidence:** AX-01 agrees
- **MD-segmented-buttons-16** Show selection with both a checkmark and a colour change; never by colour alone. **Why:** none stated beyond the colour-only rule. **Kind:** accessibility **Evidence:** AX-05 agrees
- **MD-segmented-buttons-17** Start focus on the first segment (leftmost in LTR, rightmost in RTL), whatever the selection state. **Why:** none stated. **Kind:** accessibility
- **MD-segmented-buttons-18** Take the accessibility label from the visible text (Relevance, Distance); for icon-only segments describe what the option expresses ("Inexpensive" for one currency symbol). Give single-select the radio-group role and multi-select the checkbox role. **Why:** Single-select behaves like radio buttons, multi-select like checkboxes. **Kind:** accessibility **Evidence:** AX-04 agrees

## Split buttons (`components/split-button`)
Source: https://m3.material.io/components/split-button

### Overview and specs
- **MD-split-button-01** Use a split button to show a main action with a menu of related actions. **Why:** It "reduces visual complexity by hiding extra options". **Kind:** usability **vs Apple:** HIG-pull-down-buttons-01 agrees in purpose (a menu of commands related to the button's action)
- **MD-split-button-02** Split buttons come in the button sizes XS to XL and the elevated, filled, tonal and outlined colour styles; their colour does not change when selected (only a state layer applies); the gap between the two parts is always 2dp with inner corners of 4dp (XS, S, M), 8dp (L), 12dp (XL); the menu icon is optically offset when unselected (-1, -1, -2, -3, -6dp). **Why:** Optical centring of asymmetric buttons. **Kind:** aesthetic **Values:** 2dp gap; inner radii 4/4/4/8/12dp; icon offsets -1/-1/-2/-3/-6dp

### Usage
- **MD-split-button-03** Split buttons work alone or alongside common buttons, icon buttons and button groups, and may be a different size from other buttons; scale them up at large breakpoints or for emphasis in hero moments on small screens. **Why:** none stated. **Kind:** aesthetic
- **MD-split-button-04** Open a menu from a split button (other components such as cards are possible) and do not modify the menu in unusual ways. **Why:** none stated. **Kind:** expectation

### Anatomy
- **MD-split-button-05** Keep the leading button brief, one or two words, with a matching icon; always use the expand/collapse menu icon on the trailing button and do not change it. **Why:** The trailing icon rotates when selected. **Kind:** usability **Values:** 1-2 words
- **MD-split-button-06** Mirror the split button's layout in right-to-left languages. **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-right-to-left-10 agrees

### Behaviour
- **MD-split-button-07** Rotate the menu button 180 degrees inward when opening and closing, using the standard (not expressive) motion scheme. **Why:** none stated. **Kind:** aesthetic **Values:** 180 degrees
- **MD-split-button-08** Align the menu with the trailing button where possible, otherwise with one side of the button, always aligned to one of its edges, 4dp from the split button. **Why:** none stated. **Kind:** aesthetic **Values:** 4dp

### Accessibility
- **MD-split-button-09** Support people using assistive technology to reach and use each part, reach whatever the trailing button opens, and understand its selection state. **Why:** none stated. **Kind:** accessibility
- **MD-split-button-10** Give each of the two buttons a minimum 48x48dp target; XS and S split buttons are shorter than 48dp, so their target areas must extend to at least 48dp tall. **Why:** none stated. **Kind:** accessibility **Values:** 48x48dp **Evidence:** TT-03 agrees; TT-05 agrees (enlarge the hit area beyond the visible shape)
- **MD-split-button-11** Move focus from the leading button to the trailing button (order may depend on OS settings and language direction); Tab moves between them and Space or Enter activates. **Why:** none stated. **Kind:** accessibility
- **MD-split-button-12** Label the leading button like a common button (visible text); label the trailing button to say more related options exist and give it an expanded/collapsed state ("More watch options" for "Watch later"); label the opened menu per menu guidance. **Why:** So people know there are more choices related to the main action and whether the menu is open. **Kind:** accessibility **Evidence:** AX-04 agrees

## Toolbars (`components/toolbars`)
Source: https://m3.material.io/components/toolbars

### Overview and variants
- **MD-toolbars-01** Replace the bottom app bar, now no longer recommended, with the docked toolbar (similar function, shorter, more flexible); use the floating toolbar for more versatility, more actions and more placement options. **Why:** Flexibility and versatility. **Kind:** system-behaviour
- **MD-toolbars-02** By default toolbars are 64dp high, centre-aligned, with equal padding between items and at least 16dp outside padding; M3 toolbars have no shadow (the M2 bottom app bar was at 8dp elevation). **Why:** none stated. **Kind:** aesthetic **Values:** 64dp height; 16dp minimum outer padding; M2 elevation 8dp
- **MD-toolbars-03** Treat a toolbar as a container of slots, each holding a different element; most commonly icon buttons, buttons and text fields. **Why:** none stated. **Kind:** none

### Usage
- **MD-toolbars-04** Use a toolbar for actions related to the current page; it can scale to show more actions in larger windows; when actions do not fit, add a menu. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-tab-bars-01 agrees (actions on the current view belong in a toolbar, not a tab bar); HIG-toolbars-23 agrees (overflow to a More menu)
- **MD-toolbars-05** Use the docked toolbar (full window width) for global actions that stay the same across pages, and the floating toolbar (above body content) for contextual actions relevant to the page. **Why:** none stated. **Kind:** usability
- **MD-toolbars-06** Use the standard colour scheme to keep attention on body content, and the vibrant scheme to draw attention to the controls or to signal a temporary change in page behaviour such as edit mode. **Why:** Standard is low emphasis; vibrant is high emphasis. **Kind:** usability **vs Apple:** HIG-toolbars-05 differs (Apple asks to minimise toolbar backgrounds and tinting)

### Toolbars and navigation bars
- **MD-toolbars-07** Do not show a toolbar and a navigation bar at the same time; show the navigation bar on primary pages and the toolbar on subsequent pages with actions. **Why:** Both sit at the bottom of the window. **Kind:** usability **vs Apple:** HIG-tab-bars-02 conflicts (Apple keeps the tab bar visible throughout the app's sections, hiding it only under a modal; Google swaps it for a toolbar on secondary pages) **Evidence:** NG-01 tension (primary navigation disappears on secondary pages)
- **MD-toolbars-08** A floating toolbar may act as tabs between related subsequent pages (local navigation), but keep it distinct from global navigation and never show a navigation bar together with a toolbar carrying navigation controls. **Why:** It groups similar pages and shows that selection affects the content beneath; redundant or confusing navigation combinations should be avoided. **Kind:** usability

### Container
- **MD-toolbars-09** Give the docked toolbar straight corners spanning the window width; do not round it. **Why:** Rounded corners can imply the container expands or changes on interaction. **Kind:** expectation
- **MD-toolbars-10** Arrange controls freely as long as there is at least 16dp leading and trailing padding (32dp between items is the default), and give every element a 48x48dp minimum target. **Why:** The target size is needed "to be accessible". **Kind:** accessibility **Values:** 16dp edge padding; 32dp default gap; 48x48dp target **Evidence:** TT-03 agrees **vs Impeccable:** IMP-android-10 agrees
- **MD-toolbars-11** Do not overload a toolbar with controls. **Why:** Too many can be overwhelming. **Kind:** usability **vs Apple:** HIG-toolbars-01 agrees (avoid overcrowding)
- **MD-toolbars-12** Keep the floating toolbar fully on screen, never past the edge of the window or pane; show the most essential actions and put the rest in an overflow menu. **Why:** none stated. **Kind:** usability
- **MD-toolbars-13** Floating toolbars have elevation by default; remove it if the content beneath is visually distinct. **Why:** none stated. **Kind:** aesthetic

### Emphasis and slots
- **MD-toolbars-14** Emphasise one action at a time (by a filled or tonal icon button, custom colour role, wide or narrow buttons, or pairing with a FAB); never emphasise several, such as a primary-coloured button and a FAB together. **Why:** A single emphasised action creates hierarchy and guides people to the controls they use most. **Kind:** usability **vs Apple:** HIG-toolbars-16 agrees (one primary action)
- **MD-toolbars-15** Do not mix too many different control designs in one toolbar. **Why:** A consistent control design keeps things clear. **Kind:** usability **vs Impeccable:** IMP-operate-17 agrees (consistent affordances)
- **MD-toolbars-16** Avoid square icon buttons in floating toolbars (they are fine in docked toolbars). **Why:** The square shape conflicts with the fully rounded floating container. **Kind:** aesthetic **vs Apple:** HIG-toolbars-07 agrees in spirit (concentric corner shapes inside bars)
- **MD-toolbars-17** A FAB may sit next to a floating toolbar for the highest-priority action or to complement the controls. **Why:** It presents one high-priority action beside a unified set of actions. **Kind:** usability

### Position and orientation
- **MD-toolbars-18** Place docked toolbars only at the bottom of the window, and do not use one alongside other bottom elements such as a navigation bar. **Why:** none stated. **Kind:** expectation **Evidence:** TT-11 agrees (bottom reach, not stated by Google)
- **MD-toolbars-19** Keep horizontal floating toolbars at least 16dp from the window edge; at larger breakpoints they may be vertical on either side with at least 24dp margin, using narrow or default (not wide) icon buttons. **Why:** Wide buttons unnecessarily widen vertical toolbars and hide other UI. **Kind:** aesthetic **Values:** 16dp; 24dp
- **MD-toolbars-20** Place a vertical toolbar on the edge opposite the navigation rail, and use the rail's centred configuration when both are visible. **Why:** It balances the screen and keeps actions easy to reach. **Kind:** usability

### Adaptive design
- **MD-toolbars-21** Make the docked toolbar span 100% of the width; space items evenly in compact windows; at medium and above centre them, or centre a key action and push others to the edges. **Why:** Edge-aligned controls are easier to reach on tablets and highlight a central primary action. **Kind:** usability **Evidence:** TT-11 agrees; TT-09 agrees (tablet grips)
- **MD-toolbars-22** On web and large screens the docked toolbar may be rounded and organised with dividers; shrink its height or use extra small buttons only when vertical space is limited. **Why:** none stated. **Kind:** aesthetic
- **MD-toolbars-23** Size the floating container only to its items before the 16dp margin; overflow extra items into a trailing menu and reveal them as the breakpoint grows; width may be capped; never pad it out. **Why:** none stated. **Kind:** aesthetic
- **MD-toolbars-24** Avoid vertical toolbars in compact windows except on simple screens with few controls. **Why:** They take a significant share of the screen, can feel visually overwhelming and can cover important content. **Kind:** usability
- **MD-toolbars-25** At larger breakpoints, multiple floating toolbars on opposite edges can group related actions (undo/redo in one, editing tools in another) with stylistic differences; never use multiple toolbars in compact windows. **Why:** Easy reach and clearer hierarchy on large screens; compact windows lack room. **Kind:** usability
- **MD-toolbars-26** Trailing actions may collapse into an overflow menu at smaller breakpoints and reappear at larger ones. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-toolbars-01 agrees
- **MD-toolbars-27** In RTL, mirror items that need it (icons, text direction) and flip the action order where order matters, so that Next stays on the trailing edge. **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-right-to-left-10 agrees

### Behaviour
- **MD-toolbars-28** On scroll, docked toolbars may stay or animate off screen; floating toolbars may stay, animate off, or collapse to a single high-emphasis action (on Compose, to a FAB or key action); never collapse and move off screen at once. **Why:** none stated. **Kind:** system-behaviour **vs Apple:** HIG-toolbars-08 agrees (toolbars may hide contextually if reliably restorable)

### Accessibility
- **MD-toolbars-29** Support people using assistive technology to reach and activate every toolbar action, pick a destination from a menu, activate a back button, and keep access to toolbar controls when content scrolls or the toolbar collapses. **Why:** none stated. **Kind:** accessibility **Evidence:** NG-08 agrees (hidden-on-scroll controls must stay reachable)
- **MD-toolbars-30** The toolbar container has no interaction of its own; tapping an icon button shows a ripple, hovering shows a hover state and clicking a ripple. **Why:** Visual feedback that an element is interactive or was activated. **Kind:** usability **Evidence:** PF-04 agrees (tap feedback; no timing given)
- **MD-toolbars-31** Start focus on the first interactive element; Tab or arrows move between elements; Space or Enter activates. **Why:** none stated. **Kind:** accessibility
- **MD-toolbars-32** On web give the container the toolbar role (on mobile a generic container is fine); every action follows its own component's accessibility guidance. **Why:** none stated. **Kind:** accessibility

## App bars (`components/app-bars`)
Source: https://m3.material.io/components/app-bars

### Overview and variants
- **MD-app-bars-01** Use the app bar (formerly top app bar) to describe the current page with labels and page navigation controls at the top, plus 1 to 2 essential actions; use a toolbar for page actions. **Why:** none stated. **Kind:** usability **Values:** 1-2 actions **vs Apple:** HIG-toolbars-09 agrees (useful title so people know where they are) **vs Impeccable:** IMP-android-09 agrees (top app bar for screen context)
- **MD-app-bars-02** Four variants: search app bar, small, medium flexible and large flexible; the baseline medium and large app bars are no longer recommended and the centre-aligned bar is merged into small. Flexible bars have a reduced height, larger title, optional subtitle, leading or centred text and two-line wrapping. **Why:** none stated beyond the listed improvements. **Kind:** system-behaviour
- **MD-app-bars-03** On scroll, separate the app bar from content with a colour fill (surface container) instead of the M2 drop shadow. **Why:** none stated. **Kind:** aesthetic **vs Apple:** HIG-toolbars-05 differs (Apple uses a scroll edge effect)
- **MD-app-bars-04** App bars may include an image or logo, a subtitle or one filled icon button, but do not customise headline or subtitle size or add too many actions. **Why:** none stated. **Kind:** aesthetic

### Usage
- **MD-app-bars-05** Keep app bar content contextual and specific to the page, though global controls such as search or notifications may also appear. **Why:** none stated. **Kind:** usability
- **MD-app-bars-06** Use one action in the app bar, two if necessary; the primary action should alter or exit the whole page (Send, Save, Edit); put many actions in a toolbar and avoid an overflow menu in the app bar where possible. **Why:** none stated. **Kind:** usability **Values:** 1, at most 2 **vs Apple:** HIG-toolbars-23 conflicts (Apple puts the remaining top-bar items in a More menu; Google moves them to a separate toolbar and avoids an app-bar overflow menu) **vs Impeccable:** IMP-rubric-17 agrees (one primary per action group)
- **MD-app-bars-07** To boost a primary action, style its icon button filled or tonal (optionally wide); never use more than one filled or tonal button in the bar. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-toolbars-16 agrees (one prominent primary action)
- **MD-app-bars-08** Choose the variant: search app bar on home pages where search is key; small in dense layouts or when scrolled; medium flexible for a larger headline (collapsing to small on scroll); large flexible to emphasise the headline. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-toolbars-24 agrees (large title that shrinks on scroll)

### Search app bar
- **MD-app-bars-09** Use a search app bar as an emphasised entry point that opens the search view; it replaces heading text with a search field. **Why:** none stated. **Kind:** usability **Evidence:** NG-14 agrees (open search field where search is a main route)
- **MD-app-bars-10** Always include the word "Search" in the hint text ("Search", "Search inbox", "Search Photos"), with capitalisation per product. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-search-fields-01 agrees (placeholder states what can be searched)
- **MD-app-bars-11** On mobile, use at most two trailing icon buttons plus an avatar, inside or outside the search bar, most-used on the left; put more actions in a toolbar; on larger screens up to four trailing icons. **Why:** none stated. **Kind:** usability **Values:** 2 icons + avatar (mobile); up to 4 (large screens)
- **MD-app-bars-12** The leading element may be a product logo, cosmetic or triggering home/refresh, but do not use the logo to open an expanded navigation rail. **Why:** none stated. **Kind:** expectation
- **MD-app-bars-13** By default the search container uses surface container; on darker backgrounds use a lighter role such as surface bright; any alternate colours must give search text and container at least 3:1. **Why:** "For readability". **Kind:** accessibility **Values:** 3:1 **Evidence:** AX-01 conflicts (search hint text is body-size text and WCAG asks 4.5:1)

### Container
- **MD-app-bars-14** Keep the container's position and shape: straight corners, never curved. **Why:** Curved shapes imply the container can expand on interaction. **Kind:** expectation
- **MD-app-bars-15** Always use the default height (never shorter) and span the full window width. **Why:** Default heights "were chosen to ensure readability". **Kind:** usability
- **MD-app-bars-16** Logos should be high quality, pertinent and not disrupt the bar's function; they can replace all text in small bars and sit above the text in others. **Why:** none stated beyond brand identity. **Kind:** brand

### Leading button and headline
- **MD-app-bars-17** Use the leading button for navigation: typically a menu icon that opens a modal expanded navigation rail, or a back arrow that returns to the previous screen. **Why:** none stated. **Kind:** expectation **Evidence:** NG-09 agrees (Back returns to the previous step); NG-01 tension (a menu icon hides navigation) **vs Apple:** HIG-gestures-14 agrees (Back in a top bar)
- **MD-app-bars-18** Let the headline describe the page, section or product, brief enough to fit; never truncate it; if long, use a medium or large flexible bar and wrap to two lines maximum; never wrap in a small bar. **Why:** none stated. **Kind:** usability **Values:** 2 lines maximum **vs Apple:** HIG-toolbars-11 agrees (concise title; Apple gives under 15 characters) **Evidence:** RT-10 agrees
- **MD-app-bars-19** Headlines can be leading-aligned or centred; type styles are body large (search), title large (small), headline medium (medium flexible), display small (large flexible); subtitles use label medium, label large and title medium respectively. **Why:** none stated. **Kind:** aesthetic

### Trailing icon buttons
- **MD-app-bars-20** Place up to two trailing icon buttons, most-used nearest the leading edge; do not use them to open a menu of more actions (use a toolbar); if one is filled or tonal, use only one icon button. **Why:** none stated. **Kind:** usability **Values:** 2 maximum
- **MD-app-bars-21** Prefer filled icons for visibility; outlined icons are acceptable, especially for unselected toggles. **Why:** "For the best visibility". **Kind:** usability

### Adaptive design
- **MD-app-bars-22** Make the app bar always span 100% of the window width; trailing actions may collapse into an overflow menu at smaller breakpoints and reappear at larger ones. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-toolbars-01 agrees
- **MD-app-bars-23** Let the search container fill 100% of the space between leading and trailing elements up to 312dp, then grow to fill only 50% of that space. **Why:** none stated. **Kind:** aesthetic **Values:** 312dp; 50%
- **MD-app-bars-24** The app bar mirrors automatically in RTL. **Why:** Layout aligns to leading and trailing edges. **Kind:** system-behaviour

### Behaviour
- **MD-app-bars-25** Start the app bar the same colour as the background and fill it with a contrasting colour on scroll; it can stay on screen always or hide and reappear on scroll. **Why:** Visual separation from content. **Kind:** aesthetic
- **MD-app-bars-26** To focus on content, the container can turn transparent on scroll so buttons float above content; then give icon buttons a container fill and consider narrow icon buttons for Back. **Why:** Filled containers keep floating buttons visible; narrow buttons save space. **Kind:** usability
- **MD-app-bars-27** Selecting the search bar opens the search view. **Why:** none stated. **Kind:** expectation
- **MD-app-bars-28** Medium and large flexible bars may compress into small bars when scrolled and stay small until the page returns to the top; never transform an app bar into a search app bar. **Why:** none stated. **Kind:** system-behaviour **vs Apple:** HIG-toolbars-24 agrees

### Accessibility
- **MD-app-bars-29** Support people using assistive technology to understand which page they are on, act or navigate to a new destination, and keep access to app bar actions while content scrolls. **Why:** none stated. **Kind:** accessibility
- **MD-app-bars-30** Show a ripple on tap and click and a hover state on hover; with keyboard or switch, show a focus indicator on each interactive element. **Why:** Feedback and a cue that action can be taken. **Kind:** accessibility **Evidence:** PF-04 agrees; AX-23 agrees
- **MD-app-bars-31** Land initial focus on the leading button, the first interactive element; Tab moves to the next element; Space or Enter activates. **Why:** It is the first interactive element. **Kind:** accessibility
- **MD-app-bars-32** Use the default search-bar colour roles (surface container, on surface variant) where possible; with other roles keep 3:1 between text and container. **Why:** Readability. **Kind:** accessibility **Values:** 3:1 **Evidence:** AX-01 conflicts (text under 4.5:1)
- **MD-app-bars-33** Make the title's accessibility label match its visible text, adding context if needed so people know which page or content they are on; screen readers read UI text then the role (Title). Label icon buttons by their action ("View on map"). **Why:** So users understand where they are. **Kind:** accessibility **Evidence:** AX-04 agrees; AX-08 agrees (screen-reader orientation)

## Navigation bar (`components/navigation-bar`)
Source: https://m3.material.io/components/navigation-bar

### Overview and variants
- **MD-nav-bar-01** Use a navigation bar in compact or medium windows for 3 to 5 destinations of equal importance, and keep those destinations the same on every screen. **Why:** none stated. **Kind:** usability **Values:** 3-5 destinations **Evidence:** NG-03 agrees (persistent bar, three to five labelled destinations) **vs Apple:** HIG-tab-bars-15 agrees (five or fewer) **vs Impeccable:** IMP-android-06 agrees
- **MD-nav-bar-02** Replace the baseline navigation bar (no longer recommended) with the shorter flexible navigation bar, which supports horizontal items in medium windows; M3 bars have no shadow and mark the active destination with a contrasting pill. **Why:** none stated. **Kind:** system-behaviour
- **MD-nav-bar-03** Use vertical items (label under icon) in compact windows and horizontal items (icon beside label inside the indicator) in medium windows; vertical items share the width equally, horizontal items are fixed width with extra space at the ends. **Why:** Horizontal items make better use of medium-window space. **Kind:** aesthetic
- **MD-nav-bar-04** State layers: hovered 8%, focused 10%, pressed 10%. **Why:** none stated. **Kind:** aesthetic **Values:** 8% / 10%

### Usage
- **MD-nav-bar-05** Place the navigation bar at the bottom of the window; represent each destination with an icon and label; keep one destination always active. **Why:** Bottom position gives "convenient access". **Kind:** usability **Evidence:** TT-11 agrees (reach); TT-15 caution (no research shows bottom beats top navigation; Google states convenience only)
- **MD-nav-bar-06** Use navigation bars only for three to five main pages, on mobile or tablet, and never for single tasks such as viewing one email. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-tab-bars-01 agrees (navigation between top-level sections)
- **MD-nav-bar-07** With more than five destinations, do not use a navigation bar; use tabs within a page, or hide navigation behind a menu icon with a modal expanded navigation rail. **Why:** Items may collide and there may not be room for translated text. **Kind:** usability **Values:** more than 5 **Evidence:** NG-01 conflicts (NG-01 says do not hide all main navigation behind a menu icon; Google offers exactly that for more than five destinations) **vs Apple:** HIG-tab-bars-04 differs (Apple overflows into a More tab) **vs Impeccable:** IMP-adapt-49 agrees (hamburger/drawer for complex navigation)
- **MD-nav-bar-08** Never remove the labels from navigation items. **Why:** none stated here (labels are "another way for people to understand an icon's meaning", MD-nav-bar-14). **Kind:** usability **Evidence:** NG-07 agrees **vs Apple:** HIG-tab-bars-06 agrees **vs Impeccable:** IMP-rubric-65 agrees
- **MD-nav-bar-09** Do not use a navigation bar for fewer than three destinations; use tabs instead. **Why:** none stated. **Kind:** usability **Values:** minimum 3 **vs Impeccable:** IMP-ios-06 differs (iOS tab bar for 2-5 sections) **vs Apple:** HIG-tab-bars-03 differs (Apple sets no minimum)
- **MD-nav-bar-10** Use the navigation bar for distinct pages and tabs for related content within a page. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-segmented-controls-10 agrees (related subviews vs separate sections)
- **MD-nav-bar-11** Keep destinations in fixed positions; never scroll them or change their positions. **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-tab-bars-05 agrees (stable tabs)

### Anatomy
- **MD-nav-bar-12** Keep the container at the bottom, spanning the full window width, with a colour fill and centred items. **Why:** The fill separates it from other content. **Kind:** aesthetic
- **MD-nav-bar-13** Use icons that symbolise each page's content; filled for the active destination and outlined for inactive ones (semibold weight if no filled version exists); active and inactive icons need at least 3:1 contrast with the container; avoid multiple or low-contrast colours. **Why:** Multiple or low-contrast colours make it harder to tell the active item and reach other destinations. **Kind:** accessibility **Values:** 3:1 **Evidence:** AX-01 agrees; AX-05 agrees (fill and indicator, not only colour) **vs Apple:** HIG-tab-bars-07 differs (Apple prefers filled icons in tab bars generally)
- **MD-nav-bar-14** Show the active indicator only on the current destination, never on more than one. **Why:** It shows which page is displayed. **Kind:** usability
- **MD-nav-bar-15** Give every item a label of 1 to 2 words that briefly and meaningfully describes the destination; do not wrap, truncate or shrink text to fit one line. **Why:** The label is another way to understand the icon; wrapped or truncated text is hard to understand. **Kind:** usability **Values:** 1-2 words **vs Apple:** HIG-tab-bars-06 agrees (single words where possible) **Evidence:** NG-07 agrees
- **MD-nav-bar-16** Badges may sit at the upper right of a destination icon, small for an update and large for a count. **Why:** To show dynamic information such as new messages. **Kind:** usability **vs Apple:** HIG-tab-bars-08 differs (Apple reserves tab badges for critical information)

### Placement
- **MD-nav-bar-17** Put the FAB above the navigation bar, right-aligned; never let it cover the bar. **Why:** none stated. **Kind:** usability
- **MD-nav-bar-18** The bar may be covered temporarily by dialogs, bottom sheets, drawers, the keyboard or other elements needed to finish a flow, but never permanently obstructed. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-tab-bars-02 agrees (hidden only under temporary modal views)

### Adaptive design
- **MD-nav-bar-19** Use the navigation bar only at compact and medium breakpoints: compact, nav bar or modal rail; medium, nav bar or rail depending on whether horizontal or vertical space matters more; expanded and extra-large, a rail; never on desktop (use a rail or tabs). The container spans 100% width; horizontal items stay centred with constant padding. **Why:** It is intended for smaller devices. **Kind:** usability **vs Impeccable:** IMP-android-06 agrees; IMP-adapt-native-07 agrees **vs Apple:** HIG-tab-bars-13 differs (iPad tab bar moves to the top)

### Behaviour
- **MD-nav-bar-20** On selecting another destination, navigate with the top-level transition and either preserve the destination's state (scroll position, tab, in-line search) or reset it, choosing by product need; apps with frequent section switching should preserve state. **Why:** Frequent switchers benefit from preserved state. **Kind:** usability **vs Apple:** HIG-tab-bars-01 differs (Apple's tab bar preserves each section's state by default)
- **MD-nav-bar-21** Re-selecting the active destination scrolls its page back to the top. **Why:** none stated. **Kind:** expectation
- **MD-nav-bar-22** Do not navigate between destinations by swiping across the screen; reserve swipes for related items (carousel cards) or actions (archiving a list item). **Why:** The navigation bar does not support swipe navigation. **Kind:** expectation **Evidence:** NG-08 agrees
- **MD-nav-bar-23** The bar may hide on scroll down and reappear on scroll up, but never hide it when a screen reader is active. **Why:** none stated. **Kind:** accessibility **vs Apple:** HIG-tab-bars-02 conflicts (Apple keeps the tab bar visible except under modals; it only minimises a bar with an accessory, HIG-tab-bars-11) **Evidence:** NG-03 tension (persistent bar)
- **MD-nav-bar-24** On selection the icon fills and the active indicator expands from the icon's centre along one axis only. **Why:** One-axis motion better represents "a flat, shared plane". **Kind:** aesthetic

### Accessibility
- **MD-nav-bar-25** Support people using assistive technology to move between destinations, select one, and get feedback suited to their input type. **Why:** none stated. **Kind:** accessibility
- **MD-nav-bar-26** On tap, show the active indicator in place with a ripple through it, switch the icon from outlined to filled and change its colour; on hover show a reduced indicator; on click ripple and fill. **Why:** Feedback that the item is selected or interactive. **Kind:** usability **Evidence:** PF-04 agrees
- **MD-nav-bar-27** When people enlarge text, let the bar grow vertically with default padding, allow labels to wrap, and keep the full label visible up to 2x text size; beyond that, text may truncate. **Why:** "To remain accessible". **Kind:** accessibility **Values:** full label to 200%; truncation allowed beyond **Evidence:** AX-06 agrees (200%)
- **MD-nav-bar-28** Land initial focus on the first navigation item; Tab moves between items; Space or Enter selects. **Why:** It is the component's first interactive element. **Kind:** accessibility
- **MD-nav-bar-29** Mark the selected destination with a filled icon and bold label, unselected ones with outlined icons and medium-weight labels (a heavier icon if no filled style); never an outlined icon on the selected item. **Why:** To differentiate the selected destination. **Kind:** accessibility **Evidence:** AX-05 agrees
- **MD-nav-bar-30** Use the destination name as the accessibility label, made more descriptive when the visible text is ambiguous ("Music library" for "Library"); note that Android Views (MDC-Android) cannot set a more descriptive label and do not announce the role. **Why:** To clarify the destination's intent. **Kind:** accessibility **Evidence:** AX-04 agrees

## Navigation drawer (`components/navigation-drawer`)
Source: https://m3.material.io/components/navigation-drawer

Google marks the navigation drawer as no longer recommended in M3 Expressive; the expanded navigation rail replaces it. The guidance below still applies to baseline M3 products.

### Overview
- **MD-nav-drawer-01** Use an expanded navigation rail instead of a navigation drawer in M3 Expressive. **Why:** The expanded rail has mostly the same function and "adapts better across breakpoints". **Kind:** system-behaviour **vs Impeccable:** IMP-android-06 conflicts (Impeccable still offers a drawer for expanded width; current M3 prefers the expanded rail); IMP-adapt-27 conflicts (side drawers on tablets)
- **MD-nav-drawer-02** Use standard drawers at expanded, large and extra-large breakpoints and modal drawers at compact and medium; drawers may be open or closed by default; put the most frequent destinations at the top and group related ones. **Why:** none stated. **Kind:** usability
- **MD-nav-drawer-03** Standard and modal drawers are 360dp wide and full height; icons 24dp; active indicator 56dp tall, 336dp wide, 28dp corner; 28dp side padding; 12dp indicator padding; standard drawer corners 0/16/16/0dp. **Why:** none stated. **Kind:** aesthetic **Values:** 360dp width; 56dp indicator height; 24dp icons; 28dp padding

### Usage
- **MD-nav-drawer-04** Use a drawer to reach destinations and app functions (such as switching accounts), either permanently on screen or opened by a menu icon; one destination is always active. Recommended for apps with 5 or more top-level destinations, 2 or more levels of hierarchy, quick movement between unrelated destinations, or replacing the rail or bar on large screens. **Why:** none stated. **Kind:** usability **Values:** 5+ destinations; 2+ levels **vs Apple:** HIG-sidebars-08 differs (Apple caps a sidebar at two levels)
- **MD-nav-drawer-05** Do not combine a drawer with another primary navigation component such as a navigation bar; choose one by breakpoint: bar for compact, rail for medium and expanded, standard drawer for expanded and larger. **Why:** none stated (caution image). **Kind:** usability **vs Impeccable:** IMP-adapt-native-07 agrees
- **MD-nav-drawer-06** Keep a standard drawer permanently visible when people switch destinations often, or let a menu icon open and close it to focus on content; at medium and compact breakpoints use a modal drawer. **Why:** Permanent suits frequent switching; dismissible suits content focus. **Kind:** usability **vs Apple:** HIG-sidebars-07 differs (Apple says do not hide the sidebar by default)
- **MD-nav-drawer-07** A modal drawer blocks the rest of the app with a scrim and does not change the layout grid; it is mainly for compact and medium sizes where space is limited. **Why:** Space is limited or prioritised for content. **Kind:** usability **Evidence:** NG-01 conflicts (on phones Google puts all primary navigation in a hidden modal drawer; NG-01 says keep main navigation visible) **vs Impeccable:** IMP-adapt-18 agrees; IMP-adapt-49 agrees (hamburger/drawer on mobile)
- **MD-nav-drawer-08** Always open a modal drawer from an action outside it, such as a menu icon; dismiss it by selecting an item, tapping the scrim, or swiping toward its anchoring edge. **Why:** none stated. **Kind:** expectation **Evidence:** NG-10 agrees (opened by a visible control, not an edge swipe); NG-08 agrees (swipe-to-dismiss is not the only route)

### Anatomy
- **MD-nav-drawer-09** Treat the drawer as a list inside a side sheet; headers, subheads and dividers can organise longer lists. **Why:** none stated. **Kind:** usability
- **MD-nav-drawer-10** Place side drawers on the start edge: left in LTR, right in RTL. **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-right-to-left-10 agrees
- **MD-nav-drawer-11** Use full-width dividers between groups of destinations, never between individual destinations; short subhead labels can group related destinations. **Why:** none stated. **Kind:** aesthetic
- **MD-nav-drawer-12** Each destination is an actionable list item with required label text and an optional icon; keep labels clear and short enough not to be cut off, truncate only if a label exceeds the width, and never wrap or shrink label text. **Why:** none stated. **Kind:** usability **Evidence:** NG-07 agrees (labels required) **vs Apple:** none
- **MD-nav-drawer-13** If icons are used, place them before text, use recognisable icons where conventions exist, have other components reference them, and use icons on all destinations or none. **Why:** none stated. **Kind:** usability
- **MD-nav-drawer-14** The modal drawer's scrim sits behind the sheet and dismisses the drawer when tapped. **Why:** It blocks interaction with the rest of the app. **Kind:** system-behaviour **Evidence:** NG-18 narrower (dismiss route for an overlay)

### Responsive layout
- **MD-nav-drawer-15** Change the navigation component to suit breakpoint and form factor, with a transition when swapping (for example, the rail transforming into a drawer on rotating to landscape). **Why:** none stated. **Kind:** usability **Evidence:** PF-14 agrees
- **MD-nav-drawer-16** In compact windows use a modal drawer or swap it for a navigation bar; on web below 320 CSS px, swap the drawer for a navigation bar. **Why:** "To ensure accessibility". **Kind:** accessibility **Values:** 320 CSS px
- **MD-nav-drawer-17** At medium and expanded breakpoints use a modal drawer alone or with a rail; the drawer may repeat rail destinations if it clearly separates the levels of hierarchy; a standard drawer suits single-pane expanded layouts; on laptops and desktops use a standard drawer or a rail that opens a modal drawer. **Why:** none stated. **Kind:** usability

### Behaviour
- **MD-nav-drawer-18** Let a long drawer scroll on its own while body content stays still. **Why:** none stated. **Kind:** system-behaviour
- **MD-nav-drawer-19** Use dismissible standard drawers for content-first layouts (photo gallery) or apps where people rarely switch destinations, with a visible menu icon to open and close them; permanent standard drawers cannot be closed and suit quick movement between unrelated destinations. **Why:** none stated. **Kind:** usability
- **MD-nav-drawer-20** Animate the drawer with the enter and exit transition pattern. **Why:** none stated. **Kind:** aesthetic

### Accessibility
- **MD-nav-drawer-21** Support people using assistive technology to move between destinations, select one and get feedback suited to their input. **Why:** none stated. **Kind:** accessibility
- **MD-nav-drawer-22** On tap or click show the active indicator in place with a ripple, switch the icon from outlined to filled and darken it (lighten in dark theme) to increase contrast; on hover show a hover indicator. **Why:** Feedback and higher contrast for the selected item. **Kind:** usability
- **MD-nav-drawer-23** Land initial focus on the first navigation item; arrow keys move between destinations; Space or Enter selects and moves focus to the opened section where applicable. **Why:** It is the first interactive element. **Kind:** accessibility
- **MD-nav-drawer-24** Let people close a modal drawer by selecting the scrim. **Why:** none stated. **Kind:** accessibility
- **MD-nav-drawer-25** Use a filled icon for the selected destination and outlined icons for others; never leave the selected icon outlined. **Why:** Icons give the dominant state cue; identical styles remove an important indicator of which destination is active. **Kind:** accessibility **Evidence:** AX-05 agrees
- **MD-nav-drawer-26** Use the destination name as the accessibility label (UI text then role, shown as Tab), more descriptive when the visible text is ambiguous ("Recent images" for "Recents"); Android Views cannot set a descriptive label or announce the role. **Why:** To clarify the destination's intent. **Kind:** accessibility **Evidence:** AX-04 agrees

## Navigation rail (`components/navigation-rail`)
Source: https://m3.material.io/components/navigation-rail

### Overview and variants
- **MD-nav-rail-01** Use a navigation rail in medium, expanded, large or extra-large windows, with 3 to 7 destinations plus an optional FAB, and keep it in the same place on every screen. **Why:** none stated. **Kind:** usability **Values:** 3-7 destinations **Evidence:** NG-03 broader (allows up to seven on larger windows) **vs Impeccable:** IMP-android-06 agrees (rail on expanded width); IMP-rubric-18 conflicts (five or fewer top-level items; the rail allows seven)
- **MD-nav-rail-02** Replace the baseline rail with the collapsed rail, and the navigation drawer with the expanded rail; the expanded rail can be non-modal or modal and can either collapse to the rail or hide entirely when collapsed. **Why:** The two match visually and transition into each other. **Kind:** system-behaviour
- **MD-nav-rail-03** Make each navigation item's target span the full width of the rail, even where the item container hugs its contents. **Why:** none stated. **Kind:** accessibility **Evidence:** TT-05 agrees (enlarge the hit area)

### Usage
- **MD-nav-rail-04** Place the collapsed rail along the leading edge with 3 to 7 items and never hide it; use it from medium to extra-large; in medium windows with few destinations consider a navigation bar; compact windows should always use a navigation bar. **Why:** none stated. **Kind:** usability **Evidence:** NG-01 agrees (visible navigation) **vs Apple:** HIG-sidebars-07 agrees (do not hide by default)
- **MD-nav-rail-05** Keep the rail the only visible navigation element. **Why:** none stated. **Kind:** usability
- **MD-nav-rail-06** Always open the expanded rail from a menu icon; it can reveal secondary destinations; use the standard configuration beside content in larger windows with space, and the modal configuration (over content) for information-dense layouts with limited space or products with many items. **Why:** none stated. **Kind:** usability
- **MD-nav-rail-07** In immersive experiences the expanded rail may be hidden entirely, appearing only from the menu icon; the collapsed rail should never be hidden. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-toolbars-08 agrees (hide for immersion with a reliable way back)

### Container and alignment
- **MD-nav-rail-08** Place the rail on the leading edge (left in LTR, right in RTL); if the container fill is turned off, keep all items at 3:1 contrast or more. **Why:** none stated. **Kind:** accessibility **Values:** 3:1 **Evidence:** AX-01 agrees
- **MD-nav-rail-09** Keep the rail vertical; for horizontal navigation use a navigation bar. **Why:** none stated. **Kind:** expectation
- **MD-nav-rail-10** Align rail items as a group to the top or centre; on tablets prefer centre alignment; keep the menu icon and FAB top-aligned. **Why:** Centre alignment makes items easier to reach on tablets. **Kind:** usability **Evidence:** TT-09 agrees; TT-11 agrees (reach; no data cited)

### Menu, FAB and logo
- **MD-nav-rail-11** Use the menu button to switch between collapsed and expanded rails, and change its icon when expanded to show it can collapse. **Why:** none stated. **Kind:** expectation
- **MD-nav-rail-12** Anchor the FAB at the top of the rail, above the destinations, never below them; nested in the rail its resting elevation is level 0. **Why:** It places the key action above navigation. **Kind:** usability **Values:** elevation 0
- **MD-nav-rail-13** A logo may sit at the top of the rail, but avoid logos that look like buttons and never use the logo as the menu button. **Why:** It might be confused with an action or destination. **Kind:** usability

### Active indicator, icons, labels, badges
- **MD-nav-rail-14** Show the active indicator only on the current page, never on more than one item; in the expanded rail it hugs the label (it may be overridden to fill the container, like the old drawer), and the target always spans the full width. **Why:** It shows which page is displayed. **Kind:** usability
- **MD-nav-rail-15** Use icons that symbolise each destination's content; on selection the icon fills, changes colour and gains the active indicator. **Why:** none stated. **Kind:** usability **Evidence:** AX-05 agrees
- **MD-nav-rail-16** Give every item a one-word label that clearly describes the destination; avoid wrapping (if necessary break between words or hyphenate); never truncate, show an ellipsis, or shrink the type to fit. **Why:** The label is "another way for users to understand an icon's meaning". **Kind:** usability **Values:** one word **Evidence:** NG-07 agrees **vs Apple:** HIG-tab-bars-06 agrees
- **MD-nav-rail-17** Badges communicate counts or status: on the icon's upper right in the collapsed rail, next to the label in the expanded rail. **Why:** none stated. **Kind:** usability
- **MD-nav-rail-18** An optional vertical divider on the content-side edge can separate the rail from content. **Why:** It makes the rail distinct. **Kind:** aesthetic

### Placement and adaptive design
- **MD-nav-rail-19** Place the rail outside any panes along the leading edge, never within body content; when it is hidden, content may fill the space as long as the menu icon stays accessible; tabs may add a further visible layer of navigation. **Why:** none stated. **Kind:** usability
- **MD-nav-rail-20** When moving to a small screen, let the rail transform into a navigation bar, and never show rail and bar together. **Why:** The bar gives the same quick access in a form easier to use on small displays. **Kind:** usability **vs Impeccable:** IMP-adapt-native-07 agrees
- **MD-nav-rail-21** Breakpoint choice: compact, never a standard rail (use a bar); medium, a rail, especially when persistent vertical navigation matters more than vertical content space; expanded to extra-large, a rail rather than a bar, choosing standard or modal by horizontal space and destination count; with more than five destinations consider a modal expanded rail. (The page also says rails can transition on phones in portrait, and that medium windows should not use a bar, which conflicts with the navigation-bar page.) **Why:** Space constraints in compact layouts. **Kind:** usability **Values:** more than 5 destinations
- **MD-nav-rail-22** When the rail expands, page content adjusts to fit and the rail's contents expand too (the FAB becomes an extended FAB); extra, lower-priority destinations can appear in the expanded rail. **Why:** none stated. **Kind:** usability

### Behaviour
- **MD-nav-rail-23** Keep rail destinations visible and fixed during vertical scrolling; with horizontal scrolling the rail may scroll off or stay, distinguished from content by a divider or elevation level 1. **Why:** To show content is scrolling underneath. **Kind:** usability **Values:** elevation 1
- **MD-nav-rail-24** On selection, use the top-level transition; the icon fills and the indicator expands from its centre. **Why:** none stated. **Kind:** aesthetic
- **MD-nav-rail-25** On Android, the modal expanded rail supports predictive back: swiping left or right previews the previous screen and dismisses the rail. **Why:** The preview signals the destination. **Kind:** system-behaviour **vs Impeccable:** IMP-android-07 agrees (honour predictive back) **Evidence:** NG-09 agrees (Back closes overlays)

### Accessibility
- **MD-nav-rail-26** Support people using assistive technology to move between destinations, select one and get input-appropriate feedback. **Why:** none stated. **Kind:** accessibility
- **MD-nav-rail-27** On tap show the active indicator with a ripple, switch the icon from outlined to filled and change icon and text colour; on hover show a hover state. **Why:** Feedback that the item is selected or interactive. **Kind:** usability **Evidence:** PF-04 agrees
- **MD-nav-rail-28** In the expanded rail, the target spans the full container width even though the indicator hugs content. **Why:** none stated. **Kind:** accessibility **Evidence:** TT-05 agrees
- **MD-nav-rail-29** Use a filled icon for the active destination and outlined for inactive (semibold if no filled style), give active and inactive icons enough contrast with the container, and do not use more than two colours or low-contrast colours for destinations. **Why:** Otherwise distinguishing the active item is difficult; icons are the dominant state cue. **Kind:** accessibility **Evidence:** AX-05 agrees; AX-01 agrees
- **MD-nav-rail-30** With larger text, let items grow vertically with default padding and allow wrapping; keep the full label visible up to 2x text size; beyond that text may truncate. **Why:** "To remain accessible". **Kind:** accessibility **Values:** 200% **Evidence:** AX-06 agrees
- **MD-nav-rail-31** Land initial focus on the first interactive item (menu, FAB or first destination); from the FAB or menu, Tab reaches the destinations, then Tab or arrows move between them; Space or Enter selects. **Why:** none stated. **Kind:** accessibility
- **MD-nav-rail-32** Use the adjacent label as the accessibility label, more descriptive when ambiguous ("Recent images" for "Recent"); Android Views cannot set a descriptive label or announce the role. **Why:** To clarify the destination's intent. **Kind:** accessibility **Evidence:** AX-04 agrees

## Tabs (`components/tabs`)
Source: https://m3.material.io/components/tabs

### Overview and measurements
- **MD-tabs-01** Use tabs to group content into helpful categories, placed side by side as peers; tabs can scroll horizontally so a UI can have as many as needed. **Why:** none stated. **Kind:** usability **Evidence:** NG-01 tension (scrolled-off tabs are hidden destinations) **vs Apple:** HIG-segmented-controls-10 differs (on iOS a segmented control switches related subviews)
- **MD-tabs-02** Tab containers are 47dp tall with text only and 63dp with icon and text; 24dp icons; 1dp divider inside the height; primary indicator 3dp tall, secondary 2dp, minimum 24dp long, inset 2dp on each side, rounded top corners; 8dp between inline icon and text; 4dp between text and badge; 6dp badge overlap on a stacked icon. **Why:** none stated. **Kind:** aesthetic **Values:** 47dp / 63dp height; 24dp indicator minimum; 3dp / 2dp indicator

### Usage
- **MD-tabs-03** Use tabs for groups of related content at the same level of hierarchy; primary tabs sit at the top of the content pane under app bars for the main content destinations; secondary tabs sit within a content area to separate related content further. **Why:** To establish hierarchy. **Kind:** usability
- **MD-tabs-04** Use tabs for related, not sequential, content; for content read in order (chapters) build hierarchy with typography and space instead. **Why:** none stated. **Kind:** usability

### Anatomy
- **MD-tabs-05** Make the tab container span the full window width with equal-size tabs and a divider on the bottom edge; content may scroll under it. **Why:** The divider separates tabs from content. **Kind:** aesthetic
- **MD-tabs-06** Use simple, recognisable icons; be cautious with icon-only tabs and use only globally recognised icons if so; never give icons and text to some tabs but not others. **Why:** Icons alone are not as effective as text labels at communicating complex content, and their meaning may be unclear. **Kind:** usability **Evidence:** NG-07 agrees (text labels beat icons alone)
- **MD-tabs-07** Write labels that clearly and succinctly describe the tab's content, with a clear relationship to the title above; labels sit in one row and may use a second line with truncation if needed, or use scrollable tabs for longer titles; do not truncate unless required. **Why:** Truncated text "can impede comprehension". **Kind:** usability **Evidence:** RT-10 agrees
- **MD-tabs-08** Offset the first scrollable tab 52dp from the leading edge (web and mobile); size each scrollable tab by its label with consistent padding. **Why:** The offset makes it clear more content is available. **Kind:** usability **Values:** 52dp
- **MD-tabs-09** Badges on tabs show notifications or updates for that tab, limited to four characters including "+"; update or remove the badge once the user has viewed the content. **Why:** none stated. **Kind:** usability **Values:** 4 characters maximum (e.g. "999+") **vs Apple:** HIG-tab-bars-08 differs (Apple reserves tab badges for critical information)
- **MD-tabs-10** Mark the active tab with an underline plus a colour change to its text and icon. **Why:** To differentiate active from inactive. **Kind:** accessibility **Evidence:** AX-05 agrees (underline, not colour alone)

### Choosing a variant and placement
- **MD-tabs-11** Use primary tabs when only one set is needed and secondary tabs when a screen needs a second level; always place secondary tabs below primary tabs; tabs control the region displayed below them and may join app bars or nest in cards and sheets. **Why:** none stated. **Kind:** usability
- **MD-tabs-12** Display tabs in a single row, each connected to its content and all unified by a shared topic. **Why:** none stated. **Kind:** usability

### Adaptive design
- **MD-tabs-13** In compact windows, size fixed tabs by the widest tab, use a fluid margin aligned centre or leading, and avoid more than four tabs at once. **Why:** At five or more the container becomes cramped. **Kind:** usability **Values:** maximum 4 fixed tabs (compact) **vs Apple:** HIG-segmented-controls-05 agrees in spirit (about five segments on iPhone)

### Behaviour
- **MD-tabs-14** Use fixed tabs to show the whole set at once for quick switching between related content (such as transport modes in a map); people navigate by tapping a tab or swiping left or right in the content area. **Why:** none stated. **Kind:** usability **Evidence:** NG-08 agrees (swipe backed by a visible tap target)
- **MD-tabs-15** Be cautious placing other swipeable content (interactive maps, swipeable list items) in a tabbed content area; use different gesture directions. **Why:** People may mistakenly swipe the wrong component. **Kind:** usability
- **MD-tabs-16** Use scrollable tabs when the set does not fit on screen; they allow longer labels and more tabs and suit touch browsing; keep padding constant. **Why:** none stated. **Kind:** usability
- **MD-tabs-17** On vertical scroll, tabs may stay fixed at the top or scroll off and return when scrolling up; never scroll tabs behind app bars; tabs attached to a component move with it as one unit. **Why:** none stated. **Kind:** system-behaviour

### Accessibility
- **MD-tabs-18** Support people using assistive technology to act or navigate to a destination, reach an off-screen tab, and keep access to primary actions while content is scrolled. **Why:** none stated. **Kind:** accessibility
- **MD-tabs-19** On tap show a ripple and move the indicator into position; on hover show a hover state; on click ripple and move the indicator. **Why:** Feedback. **Kind:** usability **Evidence:** PF-04 agrees
- **MD-tabs-20** Scrollable tabs: people swipe the set or use arrow/Tab to move, and tap or press Space/Enter to select; do not loop a tab set infinitely. **Why:** An infinite loop can trap people moving linearly with a screen reader. **Kind:** accessibility **Evidence:** AX-08 agrees
- **MD-tabs-21** Google states horizontally scrolling tabs meet accessibility requirements, because tabs must widen to fit their labels without affecting the layout and scrolling is needed to see them. **Why:** As stated. **Kind:** accessibility **Evidence:** AX-06 agrees (labels grow rather than clip)
- **MD-tabs-22** Keyboard and switch: focus shows a visible indicator; arrows or Tab move between tabs; Space or Enter activates the focused destination; never use Space or Enter to move between tabs. **Why:** Space and Enter are only for completing actions. **Kind:** accessibility **Evidence:** AX-23 agrees
- **MD-tabs-23** Do not apply density to tabs by default; let people opt into higher density, and keep the controls that change density at 48x48 CSS px so it can be reverted easily. **Why:** Default density lowers targets below the 48x48 CSS px best practice. **Kind:** accessibility **Values:** 48x48 CSS px **Evidence:** TT-03 agrees
- **MD-tabs-24** On arrow/Tab into a tab set, focus lands on the first interactive element and continues through the set. **Why:** none stated. **Kind:** accessibility
- **MD-tabs-25** Write more descriptive accessibility labels when visible text is ambiguous or absent ("Video format media content" for a video-camera icon tab). **Why:** To clarify the icon's intent. **Kind:** accessibility **Evidence:** AX-04 agrees

## Search (`components/search`)
Source: https://m3.material.io/components/search

### Overview and configurations
- **MD-search-01** Use search to navigate a product with queries; a search bar can have a leading search icon, hinted text and optional trailing icons, can suggest keywords as people type, and shows suggestions or results in a list; use the search app bar for an emphasised global entry point. **Why:** none stated. **Kind:** usability
- **MD-search-02** Use the contained style (filled container, expressive motion) rather than the divided baseline style, which is no longer recommended; suggestions and results open in a docked or full-screen layout. **Why:** The divided style lacks the latest visual style, motion and flexibility. **Kind:** system-behaviour
- **MD-search-03** The search bar is 56dp tall, 360dp to 720dp wide, start-aligned; margins shrink from 24dp unfocused to 12dp focused (the bar grows wider on focus); avatar 30dp; 4dp between icons and label measured from the tap target. The docked results container is 360-720dp wide and 240dp to two-thirds of screen height; the full-screen container fills the screen; focused bar padding 16dp. **Why:** none stated. **Kind:** aesthetic **Values:** 56dp height; 360-720dp width; 24dp to 12dp margins; 30dp avatar; docked 240dp min, 2/3 screen max

### Usage
- **MD-search-04** Use search in products with many items to manage, such as files or messages. **Why:** It helps people find information quickly. **Kind:** usability
- **MD-search-05** Make the search entry point easy to find, choosing by product need: a search bar to search a specific view ("Search your messages"); a search app bar when search is the primary, global function; a search icon button when search is secondary. **Why:** none stated. **Kind:** usability **Evidence:** NG-14 agrees (open field when search is a main route; an icon only when secondary) **vs Apple:** HIG-search-fields-10 differs (Apple's three entry points are a tab, a toolbar field or an inline field)
- **MD-search-06** Selecting the entry point opens focused search: suggestions may appear before typing, results while typing or after executing, and each element keeps its own interaction states. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-search-fields-02 agrees (search as people type); HIG-search-fields-03 agrees (suggestions)
- **MD-search-07** If search is the primary action, focused search can be a standalone destination reached from the navigation bar. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-search-fields-11 agrees (a search tab)
- **MD-search-08** Add variety and context to suggestions and results: leading icons, category labels (Recent, Contacts, Suggestions), avatars or other high-priority items, and filter chips to narrow results; use gaps to separate groups. **Why:** To help people find information quickly. **Kind:** usability **vs Apple:** HIG-search-fields-04 agrees (group results); HIG-search-fields-05 agrees (filter results)

### Placement
- **MD-search-09** Place the search bar at the top of the screen or content, as the page's primary focus or as a secondary action, depending on its role. **Why:** To remain "prominent and accessible". **Kind:** usability **vs Apple:** HIG-search-fields-15 conflicts (Apple places search at the bottom of the iPhone screen when there is room, for reach) **Evidence:** TT-11 tension (frequent one-handed actions within thumb reach)
- **MD-search-10** Use the docked layout (list below the bar, scrim over content) or full-screen layout for focused search. **Why:** none stated. **Kind:** usability

### Anatomy
- **MD-search-11** In the contained style keep the container shape the same unfocused and focused, with 24dp then 12dp margins; do not change container behaviour. **Why:** none stated. **Kind:** aesthetic
- **MD-search-12** Use the surface container high role for search bars on white or tonal backgrounds; never put it on a surface container background; keep container roles more than one step apart. **Why:** Too little contrast makes the bar blend in and hard to find, and "may affect accessibility". **Kind:** accessibility **Evidence:** AX-01 agrees (contrast for UI components; no ratio given here)
- **MD-search-13** Put either a navigational icon button (menu, arrow) or a non-functional search icon on the leading side. **Why:** none stated. **Kind:** expectation
- **MD-search-14** Use one or two trailing icons or icon buttons (voice search, a high-level action such as location or profile, an overflow menu, a decorative search icon); combine an avatar with at most one other; focused search may show a clear icon. **Why:** none stated. **Kind:** usability **Values:** maximum 2 trailing items **vs Impeccable:** IMP-rubric-46 agrees (easy way to clear search)
- **MD-search-15** Write hinted text as a short description of what can be searched ("Search replies"); typing replaces it with the input text. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-search-fields-01 agrees **Evidence:** FI-01 narrower (a lone search field is the accepted case for an inline hint)

### Adaptive design
- **MD-search-16** Keep the search bar close to the searchable content, within its pane, scaling in width with internal elements anchored to the edges. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-search-fields-17 agrees (proximity shows scope)
- **MD-search-17** Use the full-screen layout by default in compact windows and the docked layout in medium and expanded windows, swapping as the window changes. **Why:** none stated. **Kind:** usability

### Behaviour
- **MD-search-18** Focused search can show historical suggestions before typing, suggestions or results while typing, or wait until a query is run; the back icon releases focus, dismisses suggestions and results, and restores the bar. **Why:** none stated. **Kind:** usability **Evidence:** NG-09 agrees (Back undoes the perceived step) **vs Apple:** HIG-searching-10 differs (Apple asks teams to consider privacy before showing search history and to let people clear it; Google is silent)
- **MD-search-19** A search bar may scroll away with content and reappear on scroll up, or stay fixed at the top. **Why:** Depends on needs. **Kind:** system-behaviour **vs Apple:** HIG-search-fields-18 agrees (pin an inline field during scrolling as an option)
- **MD-search-20** Let people run a search by typing and pressing Enter or by selecting a suggestion or result; results list below the bar and scroll beneath it; after querying, keep the input text visible but not focused. **Why:** none stated. **Kind:** usability
- **MD-search-21** Give focused search a clear status indicator that it is searching, such as a search icon or a "Results" label. **Why:** "For accessibility". **Kind:** accessibility
- **MD-search-22** On Android, support predictive back on search: the surface detaches from the edge and the previous screen is previewed. **Why:** It signals that the full-screen layout will minimise. **Kind:** system-behaviour **vs Impeccable:** IMP-android-07 agrees

### Accessibility
- **MD-search-23** Support people using assistive technology to reach and focus the search bar, perceive the hint text or persistent label, enter text and complete a search, use the suggestion and result list, and clear the input. **Why:** none stated. **Kind:** accessibility
- **MD-search-24** Have the screen reader announce when suggestions or results appear. **Why:** So people know list items are available to select. **Kind:** accessibility **Evidence:** AX-08 agrees
- **MD-search-25** Land initial focus on the first interactive element, often a leading icon button (which activates search or opens navigation), otherwise the text field. **Why:** none stated. **Kind:** accessibility
- **MD-search-26** Keyboard: Tab and Shift+Tab move between elements; Space or Enter activates the text field for input; arrows move between results. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-23 agrees
- **MD-search-27** Use the hinted text as the search bar's accessibility label; give the field the Text field role on Android and Search field on iOS; label icon buttons by their own guidance; build suggestions and results as lists so screen readers announce them as lists. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-04 agrees; FI-01 narrower (hint text serves as the label only for search)

## Cross-check

### Counts
- Pages: 16 (all Material 3 component pages; no Android design-guide pages in this part).
- Entries: 398 (all-buttons 12, buttons 36, button-groups 19, fab 29, extended-fab 21, fab-menu 21, icon-buttons 25, segmented-buttons 18, split-button 12, toolbars 32, app-bars 33, nav-bar 30, nav-drawer 26, nav-rail 32, tabs 25, search 27).
- Entries with a stated reason: 178 (the other 220 have "none stated", sometimes with a note on what the page implies).
- Entries citing research: 1 (MD-fab-26, which asks teams to test, without citing a study).

### Conflicts found
With the graded evidence:
- MD-buttons-06 vs AX-01: Google lets alternative colour roles pass if container and label text reach 3:1; WCAG requires 4.5:1 for normal-size text such as a button label.
- MD-buttons-32 vs AX-01: outlined and text buttons are checked at 3:1 measured on the label text; that text needs 4.5:1 unless large.
- MD-app-bars-13 / MD-app-bars-32 vs AX-01: search hint text and container need only 3:1 "for readability"; body-size hint text needs 4.5:1.
- MD-nav-bar-07 vs NG-01: with more than five destinations Google allows hiding all navigation behind a menu icon (modal expanded rail); NG-01 says do not hide all main navigation behind a menu.
- MD-nav-drawer-07 vs NG-01: on phones the modal drawer puts all primary navigation behind a menu icon.

With Apple HIG:
- MD-toolbars-07 vs HIG-tab-bars-02: Google replaces the navigation bar with a toolbar on secondary pages; Apple keeps the tab bar visible throughout the sections, hiding it only under modals.
- MD-nav-bar-23 vs HIG-tab-bars-02: Google lets the navigation bar hide on scroll (except with a screen reader on); Apple keeps the tab bar visible (it only minimises a bar with an accessory, HIG-tab-bars-11).
- MD-app-bars-06 vs HIG-toolbars-23: for extra top-bar actions Google avoids an overflow menu and moves them to a separate toolbar; Apple moves them into a More menu.
- MD-search-09 vs HIG-search-fields-15: Google places the search bar at the top of the screen; Apple places iPhone search at the bottom when there is room, for reach.

With Impeccable:
- MD-fab-24 / MD-extended-fab-19 vs IMP-layout-13: Google deliberately moves focus from the app bar and navigation bar straight to the FAB, skipping content; Impeccable checks that focus order matches visual order.
- MD-nav-drawer-01 vs IMP-android-06 and IMP-adapt-27: Impeccable still recommends a navigation drawer for expanded width and tablets; M3 Expressive no longer recommends the drawer and uses the expanded navigation rail instead.
- MD-nav-rail-01 vs IMP-rubric-18: the rail takes 3 to 7 destinations; Impeccable caps top-level navigation at five.
- MD-button-groups-03 vs IMP-android-10 (partial): Impeccable asks for 8dp between targets on top of 48dp; M3 uses the padding in XS and S groups to build the 48dp target itself and uses 2dp gaps in connected groups.
- MD-icon-buttons-01 vs IMP-rubric-65 (partial): Material treats icon-only buttons as the normal form for common actions; Impeccable says to label icons (its rule targets navigation most directly).

Tensions, not counted as conflicts: MD-fab-11 and MD-segmented-buttons-06 vs NG-07 (icon-only controls); MD-app-bars-17 vs NG-01 (menu icon in the app bar); MD-search-09 vs TT-11 (top placement is out of thumb reach); MD-nav-bar-05 vs TT-15 (Google states bottom navigation is convenient without research, which is all TT-15 allows); MD-fab-13 vs TT-10 (the lower-right reach rationale rests on the unmeasured thumb-zone idea); MD-buttons-27 vs AX-05 (text buttons are recognised by colour alone); MD-tabs-01 vs NG-01 (scrollable tabs hide destinations off screen).

Inconsistencies inside Google's own pages:
- Navigation rail vs navigation bar: the bar page says medium windows can use a bar or a rail; the rail page says medium windows should use a rail and not a bar, yet its overview shows rails on phones in portrait while its guidelines say compact windows must always use a bar (MD-nav-rail-21, MD-nav-bar-19).
- Truncation of navigation labels: the drawer page says truncate a label that exceeds the width (MD-nav-drawer-12); the bar and rail pages say never truncate (MD-nav-bar-15, MD-nav-rail-16).
- Button labels: "never wrap" (MD-buttons-18) against "fit within two lines at 200% text" (MD-buttons-33).
- Button groups keyboard: the prose says arrow keys move between buttons, the key table says Tab does (MD-button-groups-18).

### Where Google gestures at research
- None of the 16 pages cites a study, names research or reports participant numbers. The only nod to evidence is MD-fab-26: Google calls it "critical" to test the upper-left FAB placement with users across browser windows, without naming a study.
- Several reach claims are stated as fact without data: the lower-right FAB is "easy to reach" (MD-fab-13), the bottom navigation bar gives "convenient access" (MD-nav-bar-05), centred rail items are easier to reach on tablets (MD-nav-rail-10), and edge-aligned docked-toolbar controls are easier on tablets (MD-toolbars-21). TT-10, TT-11 and TT-15 set the evidence limits for these claims.
- Default heights "were chosen to ensure readability" (MD-app-bars-15), with no basis given.

## Skipped
- Token tables, colour-role lists and anatomy part lists on every Specs tab, except where they carry a rule or a number a designer would check (heights, targets, margins, radii, contrast).
- Measurement diagrams with no numbers in the text (FAB and medium/large FAB size images, app bar and navigation bar measurement images, floating toolbar measurements, divided-style search measurements): the values exist only in images and token tables that were not in the source text.
- Availability and resources status tables (platform implementation status), and the "Differences from M2" notes, apart from the figures that changed a design value.
- Baseline (no longer recommended) specs for the small FAB, surface FABs, the baseline extended FAB, the baseline bottom app bar, the baseline navigation bar and the baseline navigation rail: only the deprecation and the replacement are recorded, plus the baseline extended FAB figures.
- Web-only and desktop-only detail was kept only where it also guides mobile or the Accessibility tab (web tooltips, toolbar role, 320 CSS px drawer swap, rapid-click motion curve); desktop-specific placement such as the 24dp FAB-menu margins in large windows is recorded briefly, not expanded.
