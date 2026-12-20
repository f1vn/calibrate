# Material Design guidance: components B (containment and feedback)

Paraphrased extraction of every phone-, tablet- and foldable-relevant guideline, do/don't caption and design-meaningful number, with Google's stated reason where one is given, from 12 Material Design 3 component pages on containment and feedback (bottom sheets, side sheets, dialogs, cards, carousel, divider, badges, tooltips, snackbar, loading indicator, progress indicators, menus), including each page's Accessibility tab in full. Source: m3.material.io content version 2026-12-17_12-20-16, downloaded 2026-12-19. Each entry is compared with the Apple HIG layer (`apple-hig/`), the Impeccable layer (`impeccable/`) and the graded evidence (`evidence/`); desktop-only and token-table material is listed under "Skipped".

## Bottom sheets (`components/bottom-sheets`)
Source: https://m3.material.io/components/bottom-sheets

### Overview
- **MD-bottom-sheets-01** Use bottom sheets at compact and medium window sizes. **Why:** none stated. **Kind:** usability
- **MD-bottom-sheets-02** Put secondary content in a bottom sheet, never the product's main content, and let people dismiss the sheet to get back to the main content. **Why:** none stated beyond the sheet's supplementary role. **Kind:** usability **Evidence:** NG-18 agrees (sheets must not hide the content people need) **vs Apple:** HIG-sheets-01 agrees (a sheet is for a scoped task tied to the current context)
- **MD-bottom-sheets-03** Give bottom sheets a 28dp top corner radius, a maximum width of 640dp, and, if a drag handle is shown, an accessible 48dp hit target for it. **Why:** The 48dp target is described as "accessible"; no reason for the radius or width. **Kind:** accessibility **Values:** 28dp top corners; max width 640dp; 48dp drag-handle hit target **Evidence:** TT-03 agrees (48dp) **vs Impeccable:** IMP-android-10 agrees (48x48dp targets)

### Specs
- **MD-bottom-sheets-04** Show a scrim behind modal bottom sheets only; standard sheets have none. On Android the system UI handles the scrim's colour and opacity. **Why:** System behaviour. **Kind:** system-behaviour
- **MD-bottom-sheets-05** Span the full window width up to 640dp with a 72dp top margin; once the window is wider than 640dp, use 56dp top and side margins. Centre the drag handle with 16dp of padding above and below; let height vary with content. **Why:** none stated. **Kind:** aesthetic **Values:** max width 640dp; top margin 72dp; 56dp top and side margins above 640dp window width; drag handle padding 16dp

### Usage and anatomy
- **MD-bottom-sheets-06** Use a bottom sheet for supplementary content and actions on mobile: menu items in a list or grid, actions, or supplemental content. Only the container is required; dividers may separate related content, and media (thumbnails, images, video) may appear. **Why:** none stated. **Kind:** none

### Standard bottom sheets
- **MD-bottom-sheets-07** Use a standard bottom sheet for content that complements the main screen and must stay usable alongside it (a music player while browsing, location details over a map), especially when the main region is often scrolled or panned. **Why:** People can view and interact with both regions at once. **Kind:** usability **vs Apple:** HIG-sheets-06 agrees (nonmodal sheet for supplementary items that affect the parent view)
- **MD-bottom-sheets-08** Give a standard sheet preset positions from preview to full screen, and at full-screen height put a collapse icon in an app bar to return it to its initial position. **Why:** none stated. **Kind:** usability **Evidence:** NG-18 agrees (a visible control alongside the drag)

### Modal bottom sheets
- **MD-bottom-sheets-09** Expect a modal bottom sheet, like a dialog, to block all other app functionality until it is confirmed, dismissed or its required action is taken. **Why:** Its blocking behaviour helps people focus on the choices available (Google's files-app filter example). **Kind:** usability
- **MD-bottom-sheets-10** On mobile, use a modal bottom sheet instead of an inline menu or a simple dialog, especially for a long list of actions or for items that need longer descriptions and icons. Use modal bottom sheets in mobile apps only. **Why:** none stated beyond those cases. **Kind:** usability **vs Apple:** HIG-action-sheets-08 differs (Apple's action sheets must not scroll, so long action lists do not belong there) **vs Impeccable:** IMP-adapt-11 agrees (bottom sheets instead of dropdowns)
- **MD-bottom-sheets-11** Cap a modal bottom sheet's initial height at 50% of the screen; if its content is longer, let people pull it to full screen and scroll inside it. **Why:** Keeps the sheet's top actions accessible. **Kind:** usability **Values:** initial height at most 50% of screen height **vs Apple:** HIG-sheets-10 agrees (medium detent at about half height) and HIG-sheets-11 agrees (progressive disclosure)
- **MD-bottom-sheets-12** Open a modal bottom sheet from an action (a button or overflow icon) and let people dismiss it by tapping an item or action in it, tapping the scrim, swiping it down, or using a close affordance in its app bar "if available". **Why:** none stated. **Kind:** system-behaviour **Evidence:** NG-18 conflicts in part (NG-18 asks for a visible close control on every sheet; Material makes one optional except at full screen) **vs Apple:** HIG-sheets-13 agrees (swipe down to dismiss)
- **MD-bottom-sheets-13** Show a close affordance in a full-screen modal bottom sheet. **Why:** none stated. **Kind:** usability **Evidence:** NG-18 agrees **vs Apple:** HIG-modality-05 agrees (obvious dismiss control) **vs Impeccable:** IMP-rubric-44 agrees (cancel on modals)

### Adaptive design
- **MD-bottom-sheets-14** At compact sizes, extend bottom sheets across the full screen width, elevated above the main content. **Why:** none stated. **Kind:** expectation
- **MD-bottom-sheets-15** At medium and expanded sizes, keep the default maximum width (it can be overridden), and for complex tasks and flows consider a non-transient surface such as a floating sheet. **Why:** The maximum width prevents undesired layouts and awkward spacing. **Kind:** aesthetic **vs Apple:** HIG-sheets-04 agrees (alternatives to a sheet for complex flows)
- **MD-bottom-sheets-16** At expanded sizes and above, consider replacing a bottom sheet with a side sheet carrying the same content. **Why:** A side sheet "may be more suitable" on desktop. **Kind:** usability

### Behaviour
- **MD-bottom-sheets-17** Consider an expansion option in which the sheet is fully raised and toggles between collapsed and expanded, set by the system or by the person. **Why:** It gives the sheet a more predictable footprint. **Kind:** usability
- **MD-bottom-sheets-18** Let people drag or select the drag handle to change height; sheets should cycle through preset heights and close completely without dragging. Selecting the handle steps through heights or closes the sheet; selecting the scrim always closes it. **Why:** none stated (the rule is repeated as an accessibility requirement). **Kind:** accessibility **Evidence:** AX-10 agrees (tap alternative to a drag) **vs Apple:** HIG-sheets-12 agrees (tap the grabber to cycle detents)
- **MD-bottom-sheets-19** If a sheet has several preset heights but cannot use a drag handle, provide a single-pointer alternative for changing height (Material says this is required). **Why:** none stated beyond the requirement. **Kind:** accessibility **Evidence:** AX-10 agrees
- **MD-bottom-sheets-20** Make a bottom sheet scrollable when its content exceeds the initial visible area; it may scroll horizontally, independently of the rest of the screen. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-scroll-views-04 agrees (horizontal scroll inside vertical content is fine)
- **MD-bottom-sheets-21** On Android, support predictive back on the sheet: as people swipe left or right, the sheet detaches from the side edges to signal it will close and the previous screen shows as a preview; releasing or flinging commits, reversing cancels. **Why:** The detachment signals that the sheet will close. **Kind:** system-behaviour **Evidence:** NG-09 agrees (Back closes sheets) **vs Impeccable:** IMP-audit-native-26 agrees (do not hijack predictive Back)

### Accessibility
- **MD-bottom-sheets-22** Let people resize bottom sheets without relying on touch gestures. **Why:** Stated as a use case. **Kind:** accessibility **Evidence:** AX-10 agrees; AX-23 agrees (non-touch inputs)
- **MD-bottom-sheets-23** When people can resize the sheet and a drag handle is present, make the top 48dp of the sheet interactive for resizing. **Why:** To ensure touch-target accessibility. **Kind:** accessibility **Values:** top 48dp **Evidence:** TT-03 agrees **vs Impeccable:** IMP-android-10 agrees
- **MD-bottom-sheets-24** Put the optional drag handle in the tab order, operable with keyboard or switch controls, with a visible focus indicator. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-23 agrees **vs Apple:** HIG-sheets-12 agrees (grabber works with VoiceOver)
- **MD-bottom-sheets-25** Give every action that can be done by dragging a single-pointer alternative; selecting the handle should cycle through heights, and if a handle cannot be used, add a button that does it. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-10 agrees **vs Apple:** HIG-accessibility-30 agrees (pair gestures with a button)
- **MD-bottom-sheets-26** Support keyboard control: Tab focuses the drag handle; Space or Enter toggles between available heights. **Why:** none stated. **Kind:** accessibility
- **MD-bottom-sheets-27** Label only the drag handle, and give it the button role. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-04 agrees (accessible names)

## Side sheets (`components/side-sheets`)
Source: https://m3.material.io/components/side-sheets

### Overview and specs
- **MD-side-sheets-01** Use side sheets for optional content and actions that should not interrupt the main content; people can move to another region within the sheet, and a back icon can provide navigation. **Why:** none stated. **Kind:** usability
- **MD-side-sheets-02** Give modal side sheets a 16dp corner radius. **Why:** none stated. **Kind:** aesthetic **Values:** 16dp
- **MD-side-sheets-03** Lay out side sheets with 24dp start and end padding (16dp start padding next to an icon in modal sheets), 12dp between top elements, a 72dp bottom action area with 16dp top and 24dp bottom padding and left-aligned buttons, a 400dp maximum width and 16dp margins when detached. **Why:** none stated. **Kind:** aesthetic **Values:** 24dp side padding; 16dp with icon; 12dp; 72dp action area; max width 400dp; 16dp detached margins

### Usage
- **MD-side-sheets-04** Use standard side sheets mainly at medium to expanded sizes (tablet, desktop), visible alongside the primary content, for lists of actions that affect that content (such as filters) or supplemental content and features. **Why:** They give "a consistent and predictable surface" for contextual actions and information. **Kind:** usability **vs Apple:** HIG-split-views-03 agrees (extra panes belong in regular, not compact, widths)
- **MD-side-sheets-05** Prefer modal side sheets at compact sizes; they hold the same kinds of content but must be dismissed before people can use the content beneath. **Why:** Limited screen size. **Kind:** usability
- **MD-side-sheets-06** Give side sheets a fixed width, typically spanning the screen height, sized according to how the layout is divided into regions. **Why:** none stated. **Kind:** aesthetic
- **MD-side-sheets-07** Place a side sheet against a screen edge, usually the right, optionally inset by 16dp. **Why:** The right edge avoids interfering with navigation components on the left. **Kind:** usability **Values:** 16dp inset
- **MD-side-sheets-08** Do not inset a side sheet much beyond the recommended margin. **Why:** It makes the sheet's position and scroll behaviour unclear and obscures the primary content. **Kind:** usability

### Anatomy
- **MD-side-sheets-09** Provide icon buttons for leaving a side sheet or moving to another experience (a back icon button is optional). **Why:** The primary content behind or beside a side sheet is always visible, so people need clear ways to leave the sheet and return to it. **Kind:** usability
- **MD-side-sheets-10** Include a close icon button. **Why:** It gives a consistent way to dismiss the sheet, "increases accessibility" and makes focused side sheets easier to close. **Kind:** accessibility **Evidence:** NG-18 agrees (visible close control on sheets) **vs Apple:** HIG-modality-05 agrees
- **MD-side-sheets-11** Use elevation, fill and tone to draw attention to specific action buttons (Save, Edit, Download). **Why:** none stated. **Kind:** aesthetic
- **MD-side-sheets-12** Use dividers to separate action buttons from content and user-generated from system-generated content. **Why:** Dividers create distinct regions. **Kind:** usability
- **MD-side-sheets-13** Let a modal side sheet on a small screen become a standard side sheet at larger sizes. **Why:** none stated. **Kind:** expectation

### Adaptive design and behaviour
- **MD-side-sheets-14** When a standard side sheet opens, shrink the body area to make room while keeping a margin on its trailing edge; the sheet's default width can be resized for the layout. **Why:** none stated. **Kind:** system-behaviour
- **MD-side-sheets-15** In right-to-left languages, put side sheets on the left edge with all elements reversed. **Why:** none stated. **Kind:** expectation
- **MD-side-sheets-16** Let a side sheet scroll vertically, independently of the rest of the UI. **Why:** Its scroll position and content persist while the page scrolls, and vice versa. **Kind:** usability
- **MD-side-sheets-17** Do not let a side sheet scroll horizontally or lay it out so that it suggests horizontal scrolling. **Why:** Its narrow width leaves too little room to view items fully. **Kind:** usability
- **MD-side-sheets-18** On Android, support predictive back on side sheets: the sheet detaches from the top and bottom edges to signal it will close, the previous screen shows as a preview, and the sheet scales in the direction of the gesture. **Why:** The detachment signals the close. **Kind:** system-behaviour **Evidence:** NG-09 agrees

### Accessibility
- **MD-side-sheets-19** Let people dismiss side sheets with assistive technology. **Why:** Stated as a use case. **Kind:** accessibility
- **MD-side-sheets-20** Always include a close affordance such as a close icon button (Material states this as a requirement). **Why:** Without one people cannot predict how the sheet opens and closes or tell whether it is transient or permanent. **Kind:** accessibility **Evidence:** NG-18 agrees **vs Apple:** HIG-modality-05 agrees **vs Impeccable:** IMP-rubric-44 agrees
- **MD-side-sheets-21** Make every action in a side sheet reachable in tab order by keyboard or switch control, with visible focus (Google's example order: headline, close, then the bottom actions). **Why:** none stated. **Kind:** accessibility **Evidence:** AX-23 agrees
- **MD-side-sheets-22** Support keyboard control: Tab moves to non-disabled icon buttons; Space or Enter activates them. **Why:** none stated. **Kind:** accessibility
- **MD-side-sheets-23** Give a side sheet the Dialog accessibility role. **Why:** none stated. **Kind:** accessibility

## Dialogs (`components/dialogs`)
Source: https://m3.material.io/components/dialogs

### Overview and specs
- **MD-dialogs-01** Use a dialog to make sure people act on information; dedicate each dialog to one task (it may show information relevant to that task); dialogs commonly confirm high-risk actions such as deleting progress. **Why:** none stated. **Kind:** usability **Evidence:** NG-22 agrees (confirm uncommon irreversible actions) **vs Apple:** HIG-alerts-04 agrees **vs Impeccable:** IMP-clarify-12 agrees in part (prefer undo where recovery is safe)
- **MD-dialogs-02** Build basic dialogs with a 28dp corner radius, width between 280dp and 560dp, 24dp padding on all sides, 8dp between buttons, 16dp between title and body and between icon and title, 24dp between body and actions, and a 24dp icon; centre-align content when there is an icon, otherwise start-align. **Why:** none stated. **Kind:** aesthetic **Values:** 28dp radius; 280-560dp width; 24dp padding; 8dp; 16dp; 24dp; 24dp icon
- **MD-dialogs-03** Build full-screen dialogs with square corners, maximum width 560dp, a 56dp header, a 56dp bottom action bar, a 24dp close icon, a start-aligned headline, 24dp top and side padding and 8dp between elements. **Why:** none stated. **Kind:** aesthetic **Values:** 0dp radius; max 560dp; 56dp header; 56dp action bar; 24dp; 8dp

### Usage
- **MD-dialogs-04** Use dialogs sparingly: they are modal, disable all app functionality and stay until confirmed, dismissed or acted on. Consider a dropdown menu as a less disruptive way to offer options. **Why:** Dialogs are "purposefully interruptive". **Kind:** usability **Evidence:** NG-22 agrees **vs Apple:** HIG-alerts-01 agrees **vs Impeccable:** IMP-operate-27 agrees (modal not the first thought); IMP-floor-28 agrees
- **MD-dialogs-05** Use dialogs for prompts that block the app's normal operation and for critical information that needs a specific task, decision or acknowledgement. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-feedback-05 agrees (alerts for critical information)
- **MD-dialogs-06** Do not use dialogs for low- or medium-priority information; use a snackbar, which can be dismissed or disappear by itself. **Why:** none stated beyond the priority match. **Kind:** usability **vs Apple:** HIG-alerts-02 agrees (do not use an alert merely to inform) **vs Impeccable:** IMP-android-20 agrees
- **MD-dialogs-07** Choose between snackbar and dialog by the message's importance: snackbars for low importance with an optional action (they may vanish automatically), dialogs for high importance where an action is required before the content is usable again. **Why:** This messaging strategy "helps avoid overusing dialogs". **Kind:** usability **vs Apple:** HIG-feedback-02 agrees (match delivery to significance)

### Anatomy: container, headline
- **MD-dialogs-08** Scrim the surfaces behind a dialog with a temporary overlay. **Why:** It focuses attention on the dialog by making the background less prominent. **Kind:** usability
- **MD-dialogs-09** Communicate the dialog's purpose through its headline and buttons; write the headline as a brief, clear statement or question and avoid apologies ("Sorry for the interruption"), alarm ("Warning!") and ambiguity ("Are you sure?"). **Why:** A specific question concisely explains what is involved and pairs with clear actions. **Kind:** usability **Evidence:** RT-21 agrees (plain, serious tone) **vs Apple:** HIG-alerts-07 and HIG-alerts-08 agree
- **MD-dialogs-10** Keep headlines succinct; they may wrap to a second line and be truncated. **Why:** none stated. **Kind:** usability **Values:** up to two lines **vs Apple:** HIG-alerts-08 agrees (no more than two lines)
- **MD-dialogs-11** In full-screen dialogs, shorten app-bar text and put long or variable-length headlines (such as translations) in the content area instead. **Why:** Truncated app-bar text "may lead to misunderstanding". **Kind:** usability

### Buttons
- **MD-dialogs-12** Align dialog buttons to the trailing edge with the confirming button nearest the edge; alignment mirrors automatically in right-to-left languages. **Why:** "For easier interaction". **Kind:** usability **vs Apple:** HIG-alerts-15 agrees (likely choice on the trailing side)
- **MD-dialogs-13** Do not place dismissive actions to the right of confirming actions; put them to the left. **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-alerts-15 agrees (Cancel on the leading side)
- **MD-dialogs-14** Disable the confirming action until a required choice is made; never disable dismissive actions. **Why:** none stated. **Kind:** usability
- **MD-dialogs-15** Offer a single action only when it is an acknowledgement, and do not present unclear choices (a Cancel next to "Got it" when nothing is proposed). **Why:** Cancel makes no sense when no clear action is proposed. **Kind:** usability **vs Apple:** HIG-alerts-13 agrees ("OK" only in informational alerts)
- **MD-dialogs-16** Limit dialogs to two actions: one must be an acknowledgement; two must be one confirming and one dismissing action. **Why:** none stated here (see MD-dialogs-18). **Kind:** usability **Values:** at most 2 actions **Evidence:** NG-22 differs (records Apple's three-button limit) **vs Apple:** HIG-alerts-06 differs (Apple allows up to three buttons)
- **MD-dialogs-17** Show two text buttons side by side; stack them only to fit longer labels, with the confirming action above the dismissive one. **Why:** Stacked buttons fit longer text but take up more room. **Kind:** usability **vs Apple:** HIG-alerts-15 agrees (likely choice at the top of a stack)
- **MD-dialogs-18** Do not add a third action such as Learn more; use an inline expansion for more information, or give extensive information before the dialog opens. **Why:** A third action navigates away, leaving the dialog task unfinished or "in an indeterminate state". **Kind:** usability

### Basic and full-screen dialogs
- **MD-dialogs-19** Use basic dialogs for urgent information, details or actions: alerts, quick selection, confirmation, and layouts such as lists, date pickers and time pickers confirmed with OK. **Why:** none stated. **Kind:** usability
- **MD-dialogs-20** Use full-screen dialogs for tasks that need a series of steps (creating a calendar event with title, date, location and time); they are the only dialogs over which other dialogs may appear. **Why:** They take up the whole screen. **Kind:** usability **vs Apple:** HIG-modality-04 agrees (full-screen modal for complex tasks)
- **MD-dialogs-21** Use a container transform to turn a FAB into a full-screen dialog. **Why:** none stated. **Kind:** aesthetic **Evidence:** PF-14 agrees (animated transitions help tracking)
- **MD-dialogs-22** Use a full-screen dialog when the task includes keyboard input such as form fields, when changes are not saved instantly, or when its components open further dialogs. **Why:** none stated. **Kind:** usability
- **MD-dialogs-23** Use full-screen dialogs only at compact sizes; use a basic dialog at medium and expanded sizes. **Why:** none stated. **Kind:** expectation
- **MD-dialogs-24** Save a full-screen dialog's selections with a Save action; let the close icon or a dismissive action (Cancel, Back) close it. **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-sheets-09 differs (iOS uses a Cancel text button on the leading edge and Done on the trailing edge)
- **MD-dialogs-25** Label the confirming action with what happens next (Send, Create), not a vague term such as Done, OK or Close. **Why:** The action should be clear about what follows. **Kind:** usability **Evidence:** RT-20 agrees (specific verb labels) **vs Apple:** HIG-alerts-14 agrees (specific title, not OK); HIG-sheets-03 conflicts (Apple's standard confirm button for a sheet task is Done)
- **MD-dialogs-26** In full-screen dialogs, do not disable the confirmation button and do not show an extra basic dialog when it is pressed; show one only if the action fails. **Why:** none stated. **Kind:** usability
- **MD-dialogs-27** When someone dismisses a full-screen dialog with unsaved changes, show a basic dialog asking them to confirm discarding; do not use the confirming action to dismiss. **Why:** none stated beyond confirming the discard. **Kind:** usability **vs Apple:** HIG-modality-06 and HIG-sheets-14 agree (confirm before losing changes)
- **MD-dialogs-28** Show field errors inline where they occur (adding messages next to checkboxes and radio buttons, which lack built-in error text); show general errors such as network failure in a basic dialog when the confirming action fails; explain briefly the source and the fix; show all errors at once. **Why:** So people can fix everything before trying again. **Kind:** usability **Evidence:** FI-08 agrees (specific error next to the field)
- **MD-dialogs-29** Expect a full-screen dialog to reset the app's perceived elevation so that simple menus or dialogs can appear above it; full-screen dialogs cover the screen rather than floating. **Why:** System behaviour. **Kind:** system-behaviour
- **MD-dialogs-30** Make the close "X" icon button the only navigation option in a full-screen dialog's app bar. **Why:** A full-screen dialog can only be completed, dismissed or closed. **Kind:** usability **vs Apple:** HIG-modality-03 agrees (single path, nothing mistakable for the dismiss button)

### Adaptive design
- **MD-dialogs-31** Let dialogs swap variants as the window size changes (a full-screen dialog on a phone becomes a basic dialog on a tablet). **Why:** none stated. **Kind:** expectation
- **MD-dialogs-32** At medium sizes, centre basic dialogs by default, overriding the position where that is more ergonomic. **Why:** A custom position can be more ergonomic. **Kind:** usability
- **MD-dialogs-33** On larger screens, basic dialogs are modal windows above a scrim and may be placed anywhere at least 56dp from the screen edges. **Why:** Puts the dialog at the forefront and calls attention to the required action; the margin prevents edge collision. **Kind:** usability **Values:** 56dp margin

### Behaviour
- **MD-dialogs-34** Use dialogs sparingly because they appear without warning and stop the current task; not every choice or setting warrants an interruption. Use the enter and exit (fade) transition pattern. **Why:** They require people to stop what they are doing. **Kind:** usability **vs Apple:** HIG-alerts-01 agrees
- **MD-dialogs-35** Keep focus in the dialog until it is dismissed or acted on, and never let a dialog be obscured or partly off screen (full-screen dialogs excepted). **Why:** none stated. **Kind:** usability
- **MD-dialogs-36** Avoid scrolling dialog content; where it must scroll, pin the title at the top and the buttons at the bottom, and do not scroll the dialog with the background. **Why:** Selected content stays visible alongside the title and buttons. **Kind:** usability **vs Apple:** HIG-alerts-21 agrees (avoid scrolling alerts)

### Accessibility
- **MD-dialogs-37** Let people open and close dialogs, enter and submit inputs, and scroll to all content with assistive technology. **Why:** Stated as use cases. **Kind:** accessibility **Evidence:** AX-23 agrees
- **MD-dialogs-38** Use dialogs only for critical information and present less critical information without blocking, in the flow of the content (an inline tooltip is Google's example). **Why:** Dialogs disrupt the flow, for example for screen reader users navigating the page. **Kind:** accessibility **vs Apple:** HIG-alerts-02 agrees **vs Impeccable:** IMP-distill-25 agrees (inline instead of modal)
- **MD-dialogs-39** Choose concise strings to avoid heavy wrapping or truncation; on Android, keep headlines within four lines at 200% text size, and if a headline is truncated, provide a single-tap way to read it in full. **Why:** Long strings wrap and cover most of the screen at large text sizes. **Kind:** accessibility **Values:** 200% text size; four lines **Evidence:** AX-06 agrees **vs Apple:** HIG-alerts-21 agrees (keep alert text short for large text)
- **MD-dialogs-40** Apply each contained element's own accessibility guidance (text fields, typography, buttons). **Why:** Dialogs can contain many kinds of element. **Kind:** accessibility
- **MD-dialogs-41** Put initial focus on the first interactive element; Tab moves forward and wraps from last to first, Shift+Tab moves back and wraps, Space or Enter activates, Escape closes. **Why:** none stated. **Kind:** accessibility **vs Apple:** HIG-alerts-19 agrees (Escape cancels) **vs Impeccable:** IMP-onboard-39 agrees (focus trap and ESC); IMP-harden-34 agrees
- **MD-dialogs-42** Use the dialog's title or headline as its accessibility label, give basic dialogs the alert dialog role on web, and label contained components by their own guidance. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-04 agrees

## Cards (`components/cards`)
Source: https://m3.material.io/components/cards

### Overview and specs
- **MD-cards-01** Use cards to contain related elements on one topic; choose from three variants (elevated, filled, outlined) whose layouts and sizes follow their content, which may include images, headlines, supporting text, buttons, lists and other components. **Why:** none stated. **Kind:** usability
- **MD-cards-02** Give M3 cards lower elevation and no shadow by default. **Why:** none stated. **Kind:** aesthetic **vs Impeccable:** IMP-android-17 agrees (tonal elevation, not arbitrary shadows); IMP-design-10 agrees (flat by default)
- **MD-cards-03** Use a 12dp corner radius, 16dp left and right padding, no more than 8dp between cards, and start-aligned label text. **Why:** none stated. **Kind:** aesthetic **Values:** 12dp radius; 16dp padding; max 8dp between cards

### Usage
- **MD-cards-04** Make cards easy to scan for relevant, actionable information, placing text and images so the hierarchy is clear. **Why:** none stated. **Kind:** usability **Evidence:** RT-09 agrees (scannable presentation)
- **MD-cards-05** Use cards as entry points to deeper detail or navigation (an album, a trip). **Why:** none stated. **Kind:** usability
- **MD-cards-06** Show cards together in a grid, vertical list or carousel, but do not force content into cards when spacing, headlines or dividers would make a simpler hierarchy. **Why:** A simpler visual hierarchy. **Kind:** aesthetic **vs Apple:** HIG-boxes-02 agrees (padding and alignment rather than extra containers) **vs Impeccable:** IMP-floor-23 agrees (card grids as page structure refused); IMP-distill-15 agrees
- **MD-cards-07** Pick the card variant by style alone: all three offer the same legibility and function. Elevated cards (drop shadow) separate more from the background than filled cards but less than outlined cards; filled cards give subtle separation and the least emphasis; outlined cards have a visible boundary and can give the most emphasis. **Why:** The variants differ only in style. **Kind:** aesthetic **vs Impeccable:** IMP-floor-41 agrees (one elevation signal per surface)

### Anatomy
- **MD-cards-08** Treat the container as the only required element: its size follows its contents and it carries the card's elevation; group content into blocks with emphasis matching importance. **Why:** none stated. **Kind:** none
- **MD-cards-09** Use full-width dividers to mark content that can expand and inset dividers to separate related content within a card. **Why:** none stated. **Kind:** usability
- **MD-cards-10** Avoid putting text or icons on images; where you must, make sure the text meets accessible contrast, adding a translucent scrim or bounding shape behind it. **Why:** To keep sufficient contrast for accessibility standards. **Kind:** accessibility **Evidence:** AX-01 agrees **vs Impeccable:** IMP-browser-12 agrees (measure contrast of text over images)

### Actions
- **MD-cards-11** Make a card either one large touch target that opens a detail screen, or give it buttons, icon buttons, selection controls (chips, sliders, checkboxes) and links in the supporting text. **Why:** none stated. **Kind:** usability
- **MD-cards-12** Put a card's overflow menu in its upper-right or lower-right corner. **Why:** none stated. **Kind:** expectation

### Cards in a collection
- **MD-cards-13** Keep cards in a collection coplanar, sharing one resting elevation unless picked up or dragged. **Why:** none stated. **Kind:** aesthetic
- **MD-cards-14** If a collection can be filtered or sorted, apply the filter to every card and put the filter and sort controls outside the collection. **Why:** none stated. **Kind:** usability
- **MD-cards-15** Lay collections out in a straightforward, easy-to-use way; the default grid can be customised into staggered or mosaic grids. **Why:** A collection's layout "affects how they are perceived". **Kind:** usability **vs Apple:** HIG-collections-01 differs (Apple prefers the standard row or grid and warns against custom layouts)

### Adaptive design
- **MD-cards-16** Let card position and alignment (left, right or centre) change as the layout scales. **Why:** none stated. **Kind:** aesthetic
- **MD-cards-17** Adapt card layout to large-screen ergonomics, for example turning a horizontal compact card into a larger vertical card with more room for image and text. **Why:** Keeps content the main focus on large screens. **Kind:** usability
- **MD-cards-18** Start with spacing when adapting content-focused components, letting lists, cards and images fill the region that suits the breakpoint. **Why:** none stated. **Kind:** aesthetic
- **MD-cards-19** On phones, stretch cards and lists to full width; at expanded sizes, use multiple columns, avoid stretching UI across the screen, and regroup related cards into rows or carousels. **Why:** Better organisation of content on large screens. **Kind:** usability
- **MD-cards-20** At compact sizes, consider replacing cards with a list, keeping the controls and actions. **Why:** Lists show images and text more compactly, and some devices and contexts need different components to meet platform expectations. **Kind:** usability **vs Apple:** HIG-collections-02 agrees (a list or table is more efficient for text)

### Behaviour
- **MD-cards-21** Use the container transform to expand a card into more content, reserving it for expressive hero moments. **Why:** none stated beyond its expressiveness. **Kind:** aesthetic **Evidence:** PF-14 agrees
- **MD-cards-22** Expand a card to reveal information; do not scroll inside the card to reveal it. **Why:** none stated. **Kind:** usability
- **MD-cards-23** Use the forward and backward transition when cards navigate between screens at consecutive hierarchy levels. **Why:** Its simpler motion suits common navigation. **Kind:** usability
- **MD-cards-24** Allow a swipe on one card at a time, anywhere on it, to dismiss it or change its state (flag, archive), and assign only one swipe action per card. **Why:** none stated. **Kind:** usability
- **MD-cards-25** Do not put swipeable content (image carousels, pagination) inside a swipeable card, and do not let a swipe detach part of a card. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-scroll-views-04 agrees in part (no competing same-axis scrolling)
- **MD-cards-26** When a card is picked up to reorder, raise its elevation so it sits above everything except app bars and navigation, and do not let it bump other cards out of the way. **Why:** none stated. **Kind:** usability
- **MD-cards-27** On mobile, truncate content taller than the card's maximum height instead of scrolling inside the card; let the card expand (beyond the screen if needed) and scroll with the screen. (On desktop, content may scroll inside the card.) **Why:** Internal scrolling could show two scroll bars. **Kind:** usability **vs Apple:** HIG-scroll-views-04 agrees (no nested same-orientation scrolling)

### Accessibility
- **MD-cards-28** Let people reach a card and its elements with assistive technology and get feedback suited to their input type. **Why:** Stated as use cases. **Kind:** accessibility
- **MD-cards-29** Make a card either a non-actionable container holding buttons and links, or directly actionable with no buttons or links; never put an action on an actionable surface. **Why:** To avoid stacking actionable elements. **Kind:** accessibility
- **MD-cards-30** Show a touch ripple across a directly actionable card when tapped; non-actionable cards do not ripple. **Why:** The ripple indicates feedback. **Kind:** usability **Evidence:** PF-04 agrees **vs Impeccable:** IMP-adapt-43 agrees
- **MD-cards-31** Give every drag or swipe a single-pointer alternative (Material calls it a requirement), such as a menu opened by tapping or pressing and holding the card, offering move and delete; bottom sheets or menus can hold the options. **Why:** To meet Material's accessibility standards. **Kind:** accessibility **Evidence:** AX-10 agrees; NG-08 agrees **vs Apple:** HIG-accessibility-30 agrees
- **MD-cards-32** Avoid placing a menu over a card in its draggable state; if you must, make sure the interaction can be completed and the menu does not cover the card. **Why:** none stated. **Kind:** usability
- **MD-cards-33** With a pointer, show a hover state and click ripple on directly actionable cards only. **Why:** The hover state signals that the element is interactive. **Kind:** usability
- **MD-cards-34** Show a focus indicator on actionable elements when tabbing; Tab moves between actionable elements (to the next card for actionable cards, to buttons and links inside non-actionable cards); Space or Enter performs the action or opens a secondary menu, navigated with arrows and Space or Enter and exited with Tab. **Why:** The focus indicator tells people the destination is focused and actionable. **Kind:** accessibility **Evidence:** AX-23 agrees
- **MD-cards-35** Make directly actionable cards tab stops; for non-actionable cards make every actionable element inside a tab stop so all are visited before focus moves to the next card. **Why:** none stated. **Kind:** accessibility
- **MD-cards-36** Have screen readers read a card's informative contents (Google's order: heading, image, body, primary button, secondary button); hide purely decorative images; give every actionable element screen-reader and keyboard focus; give directly actionable cards the button or link role and non-actionable cards no role. **Why:** Non-actionable cards are purely containers. **Kind:** accessibility **Evidence:** AX-04 agrees

## Carousel (`components/carousel`)
Source: https://m3.material.io/components/carousel

### Overview
- **MD-carousel-01** Use a carousel for visual items (images, video) with optional label text, in one of six layouts (multi-browse, uncontained, uncontained multi-aspect ratio, hero, centre-aligned hero, full-screen), start- or centre-aligned; item visuals move with a parallax effect and items change size as they move. **Why:** none stated. **Kind:** system-behaviour
- **MD-carousel-02** Expect items to snap into place to keep the layout; hero carousels swipe one item at a time, multi-browse carousels scroll several at once. **Why:** System behaviour. **Kind:** system-behaviour

### Research
- **MD-carousel-03** Treat carousels as a good way to explore many kinds of content. **Why:** Participants in Material's studies thought so. **Kind:** usability **Research claim:** the Material Research Team ran two studies (one quantitative, one qualitative) with over 200 participants comparing five carousel designs, measuring understanding of interaction, expected item count and expected use; the studies are not named, linked or dated and no method details or effect sizes are given. **Evidence:** NG-11 differs (NG-11's low-engagement data are for promotional web carousels; its boundary excludes in-app content rows)
- **MD-carousel-04** Show a previewed or squished item to signal that there is more to swipe through. **Why:** In Material's studies a previewed or squished item "strongly indicated" more content. **Kind:** usability **Research claim:** same unnamed studies as MD-carousel-03. **Evidence:** NG-11 agrees (part of the next item as the cue) **vs Apple:** HIG-scroll-views-03 agrees (partial content at the edge signals scrolling)
- **MD-carousel-05** Expect people to anticipate around 10 items in a carousel that scrolls several items at once. **Why:** Participants' expectation in Material's studies. **Kind:** expectation **Values:** about 10 items **Research claim:** same unnamed studies as MD-carousel-03. **Evidence:** NG-11 broader (an expectation, not a limit; NG-11 asks that the end be reachable in about 3-4 swipes) **vs Apple:** HIG-page-controls-04 agrees (about 10 pages)
- **MD-carousel-06** Choose among the carousel designs by context; all were found similarly usable. **Why:** Participants rated all designs similarly usable, though some contexts suited some designs better. **Kind:** usability **Research claim:** same unnamed studies as MD-carousel-03.

### Specs
- **MD-carousel-07** Let items adapt to the container's width: large items have a customisable maximum width, small items are 40dp to 56dp wide. **Why:** The maximum width fits items optimally into the available space. **Kind:** aesthetic **Values:** small items 40-56dp
- **MD-carousel-08** Use 16dp leading and trailing padding (leading only for uncontained layouts), 8dp top and bottom padding, 8dp between items and a 28dp item corner radius; multi-browse shows at least one large, one medium and one small item, hero at least one large and one small, centre-aligned hero one large and two small; full-screen shows one edge-to-edge item with no padding and 16dp between items. **Why:** none stated. **Kind:** aesthetic **Values:** 16dp; 8dp; 28dp radius; full-screen 0dp padding, 16dp gap

### Usage
- **MD-carousel-09** Let carousel items emphasise visuals, with only brief text that adapts to the item's size. **Why:** none stated. **Kind:** usability
- **MD-carousel-10** Use default (free) scrolling for uncontained layouts only; use snap-scrolling, which aligns items to the layout grid on release, for multi-browse, hero and full-screen layouts. Full-screen layouts must snap to the container edges and must not scroll freely or stop halfway. **Why:** Snap-scrolling keeps items recognisable and consistently sized. **Kind:** usability
- **MD-carousel-11** Pick the layout by purpose: multi-browse for browsing many visual items such as photos; uncontained for highly customised or text-heavy carousels with traditional behaviour; hero for spotlighting very large visuals; centre-aligned hero for centred large visuals; full-screen for vertically scrolling video or image feeds and immersive experiences. **Why:** Some layouts are more visual, others more customisable. **Kind:** usability
- **MD-carousel-12** Keep items fully visible on screen (except in the uncontained layout); scrolled items resize and snap automatically to keep the layout. **Why:** none stated. **Kind:** system-behaviour
- **MD-carousel-13** Set the large item size so images and text are easy to read and recognise; never make items so small that the image is unrecognisable. **Why:** none stated. **Kind:** usability
- **MD-carousel-14** On a vertically scrolling page, give people an accessible way to see all items without horizontal scrolling (Material calls this a requirement; full-screen carousels are exempt): a Show all button below the carousel opening a vertically scrolling page of all items, or an arrow icon button if the carousel has a header. **Why:** Horizontal scrolling alone is not accessible. **Kind:** accessibility **Evidence:** NG-11 agrees (content also reachable elsewhere); AX-10 agrees **vs Impeccable:** IMP-adapt-10 agrees in part (swipe for carousels; Material adds a non-swipe route)
- **MD-carousel-15** Use multi-browse for browsing many items at once (photos, event feeds), with snap-scrolling; avoid it when items need a lot of text or have complicated imagery. Larger screens show more large and medium items. **Why:** Snap-scrolling keeps items recognisable and consistently sized. **Kind:** usability
- **MD-carousel-16** At compact sizes, show at most three items when they carry text, and more than three only if every item stays easy to understand and recognise. **Why:** none stated. **Kind:** usability **Values:** three items
- **MD-carousel-17** Use the uncontained layout for traditional carousels whose items keep one size and flow past the screen edge; it can show more text or UI above or below items without masking or cropping. **Why:** Items do not change size. **Kind:** usability
- **MD-carousel-18** Use the uncontained multi-aspect ratio layout only when items genuinely vary in width (from 9:16 to 16:9). **Why:** none stated. **Kind:** usability **Values:** 9:16 to 16:9
- **MD-carousel-19** Use the hero layout to spotlight media that needs attention, one large item plus a peek of the next, with snap-scrolling one item at a time; at compact sizes show one large and one small item. **Why:** It focuses on one image while previewing what is next. **Kind:** usability
- **MD-carousel-20** Centre-aligning a hero carousel adds a previewed item on the leading edge so the large item sits in the centre. **Why:** System behaviour. **Kind:** system-behaviour
- **MD-carousel-21** Use the full-screen layout for immersive, visually rich content (video articles, headlines), which may carry text and UI over the image; it suits content taller than wide, scrolls vertically, works only in portrait at compact and medium sizes, and must not be used in landscape. **Why:** none stated. **Kind:** usability **Evidence:** AX-11 differs (a layout choice per orientation, not an orientation lock)

### Anatomy
- **MD-carousel-22** Expect the number of visible items to vary with layout and breakpoint; items have no fixed width and take large, medium or small widths. **Why:** System behaviour. **Kind:** system-behaviour
- **MD-carousel-23** Keep large items big enough to be easy to understand; narrowing their maximum width to fit more items is recommended at compact sizes only for simple imagery. **Why:** none stated. **Kind:** usability
- **MD-carousel-24** Keep item text optional and brief; avoid more than two lines at compact sizes unless the background is simple (a single colour); make text understandable at every size, using brief labels on smaller items; for text-heavy items use the uncontained layout or cards instead. **Why:** none stated. **Kind:** usability **Values:** two lines

### Adaptive design and behaviour
- **MD-carousel-25** Show up to three items at once at compact sizes and add and scale items at larger sizes; full-screen carousels always show one. **Why:** Compact windows show three "comfortably". **Kind:** usability **Values:** three items at compact
- **MD-carousel-26** Expect items to move with a parallax effect when scrolled. **Why:** none stated. **Kind:** aesthetic

### Accessibility
- **MD-carousel-27** Let people navigate to the carousel, move between items, activate an item and skip over the carousel with assistive technology. **Why:** Stated as use cases. **Kind:** accessibility **Evidence:** AX-23 agrees
- **MD-carousel-28** Give the Show all button 4dp of padding; with a header, use a 48dp arrow icon button next to or in the same row as a leading-aligned header, and repeat the header on the all-items page. **Why:** none stated. **Kind:** accessibility **Values:** 4dp; 48dp **Evidence:** TT-03 agrees (48dp)
- **MD-carousel-29** Avoid customising this accessibility solution; if needed, put a Show all button in nearby navigation or alternative controls close to the carousel. Place buttons above or below the carousel, never inside or beside it, and never cover it with buttons or other UI. **Why:** Side arrows reduce the container's width; overlaid buttons conceal items. **Kind:** usability
- **MD-carousel-30** On tap, change the item's shape slightly and show a ripple; with a pointer, show a hover state and a click ripple. **Why:** Interaction feedback; hover signals interactivity. **Kind:** usability **Evidence:** PF-04 agrees
- **MD-carousel-31** Put initial focus on the first carousel item, not the container; Tab or arrow keys move between items, Space or Enter activates, and Up and Down arrows leave the carousel for the next element (such as Show all). **Why:** none stated. **Kind:** accessibility **Evidence:** AX-23 agrees
- **MD-carousel-32** Give the carousel container the container role with a label, and have each item's label announce the current item and the total number of items. **Why:** Carousels hold different numbers of items. **Kind:** accessibility **Evidence:** AX-04 agrees
- **MD-carousel-33** With reduced motion on, remove the parallax and the expansion of items coming into view, make all items the same size, let the carousel reach the window edges to avoid clipping, and show hero carousels' small item only partly. **Why:** none stated beyond the setting. **Kind:** accessibility **Evidence:** AX-13 agrees **vs Apple:** HIG-accessibility-44 agrees (reduce peripheral and scaling motion) **vs Impeccable:** IMP-ios-23 agrees; IMP-audit-native-10 agrees

## Divider (`components/divider`)
Source: https://m3.material.io/components/divider

### Overview and specs
- **MD-divider-01** Make dividers visible but not bold. **Why:** none stated. **Kind:** aesthetic
- **MD-divider-02** Use dividers only when items cannot be grouped with open space. **Why:** none stated. **Kind:** aesthetic **vs Apple:** HIG-boxes-02 agrees (padding and alignment first) **vs Impeccable:** IMP-distill-14 agrees (remove borders that do not serve hierarchy)
- **MD-divider-03** Use dividers to group things, not to separate individual items. **Why:** none stated. **Kind:** usability
- **MD-divider-04** Draw dividers 1dp thick; inset dividers start 16dp from the leading edge (0dp trailing), middle-inset dividers 16dp from both; leave 4dp to supporting text and 8dp above and below. **Why:** none stated. **Kind:** aesthetic **Values:** 1dp; 16dp; 4dp; 8dp

### Usage
- **MD-divider-05** Use dividers to group components visually, build hierarchy and imply nested parent-child relationships, in full-width or inset form. **Why:** none stated. **Kind:** usability
- **MD-divider-06** Use full-width dividers to separate larger sections of unrelated content (on a surface or inside cards and lists) and to separate interactive from non-interactive areas of a container such as a card. **Why:** They group elements and show when elements are related from an interaction perspective. **Kind:** usability
- **MD-divider-07** Use full-width dividers sparingly. **Why:** Too many make the interface look cluttered. **Kind:** aesthetic **vs Impeccable:** IMP-distill-14 agrees
- **MD-divider-08** Use inset dividers, equally indented from both sides by default, to separate related content within a section; pair them with anchoring elements such as icons or avatars aligned to the leading edge; they can also sit mid-layout between body text and chips. **Why:** none stated. **Kind:** usability
- **MD-divider-09** When a screen uses both kinds, make them reinforce the hierarchy: full-width between different kinds of content, inset between nested items. **Why:** Dividers must reflect the hierarchy of information. **Kind:** usability
- **MD-divider-10** Skip dividers in lists with repetitive item formats; margins alone are acceptable. **Why:** none stated. **Kind:** aesthetic **vs Apple:** HIG-lists-and-tables-07 agrees (space as a grouping cue)
- **MD-divider-11** On larger screens, use a vertical divider to separate content such as paragraph text from video or images. **Why:** none stated. **Kind:** aesthetic

### Accessibility
- **MD-divider-12** Treat dividers as decorative elements with no contrast minimum. **Why:** Decorative elements have no contrast requirement (Google's example divider sits between messages already separated by type and spacing). **Kind:** accessibility **Evidence:** AX-01 narrower (the 3:1 non-text figure applies to UI components and meaningful graphics, not decoration)

## Badges (`components/badges`)
Source: https://m3.material.io/components/badges

### Overview and specs
- **MD-badges-01** Use badges for labels or numbers, in small and large variants. **Why:** none stated. **Kind:** none
- **MD-badges-02** Anchor a badge inside the icon's bounding box at its upper trailing edge. **Why:** none stated. **Kind:** expectation
- **MD-badges-03** Limit badge content to four characters, including a "+". **Why:** Keeps labels inside the badge container. **Kind:** usability **Values:** 4 characters
- **MD-badges-04** Keep the default badge colour mapping (the error colour role). **Why:** Badge colour is meant to stand out against labels, icons and navigation; the default avoids colour conflicts. **Kind:** usability **vs Apple:** HIG-tab-bars-08 agrees (red badge)
- **MD-badges-05** Size small badges at 6dp (3dp radius) and large badges at 16dp high (16dp wide for one digit, 34dp at the maximum character count, 8dp radius); offset them from the icon's top trailing corner by 6x6dp (small) or 14x12dp (large), with 4dp padding around the text. **Why:** none stated. **Kind:** aesthetic **Values:** 6dp; 16dp; 16x34dp; 6x6dp; 14x12dp; 4dp

### Usage
- **MD-badges-06** Use badges to show a notification, an item count or other information about a navigation destination, placed on the ending edge of icons, usually inside navigation bars, rails, app bars and tabs. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-notifications-29 differs (Apple restricts app-icon badges to unread counts); HIG-tab-bars-08 differs (Apple reserves tab badges for critical information)
- **MD-badges-07** Use a small badge (a plain shape) for an unread notification or status change and a large badge for a count. **Why:** none stated. **Kind:** usability
- **MD-badges-08** Hide a navigation-bar badge once its destination is selected; an unread-notification badge disappears once selected (repeated on the Accessibility tab). **Why:** none stated. **Kind:** usability **vs Apple:** HIG-notifications-31 agrees (update badges as soon as people see the content)
- **MD-badges-09** Let large badges grow in width, not height, as the count rises, keeping the same anchor. **Why:** none stated. **Kind:** system-behaviour
- **MD-badges-10** Move badges to the other side in right-to-left languages. **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-right-to-left-26 agrees (badges flip with the interface)
- **MD-badges-11** Keep badges in their fixed position; do not move them arbitrarily or place them over the icon. **Why:** none stated. **Kind:** expectation
- **MD-badges-12** Avoid custom colour roles for the badge container and label; if you must use them, keep at least 3:1 contrast. **Why:** none stated beyond contrast. **Kind:** accessibility **Values:** 3:1 **Evidence:** AX-01 agrees
- **MD-badges-13** Label large badges with counts or a status, truncating with "+" to fit (for example 999+), and never let a badge be cut off or collide with another element. **Why:** Labels must not extend beyond the badge container. **Kind:** usability **Values:** 4 characters including +
- **MD-badges-14** Use large badges where collisions are not a problem (navigation rail) and small badges where space is tight (app bars); when an icon is followed by text, put a large badge at the trailing edge, and never let it overlap a trailing element. **Why:** Small badges "won't run into the edge of the screen". **Kind:** usability

### Accessibility
- **MD-badges-15** Let people understand a badge's dynamic content (counts, labels) with assistive technology and act on it by selecting the destination. **Why:** Stated as use cases. **Kind:** accessibility
- **MD-badges-16** Use the default badge colour with at least 3:1 contrast. **Why:** The colour must stand out against labels, icons and navigation. **Kind:** accessibility **Values:** 3:1 **Evidence:** AX-01 agrees
- **MD-badges-17** Read the badge's accessibility label after its navigation destination: numbers are read out, and non-counting badges announce "New notification". **Why:** none stated. **Kind:** accessibility **Evidence:** AX-04 agrees

## Tooltips (`components/tooltips`)
Source: https://m3.material.io/components/tooltips

### Overview and specs
- **MD-tooltips-01** Use tooltips to add context to a button or other element: plain tooltips describe the elements or actions of icon buttons; rich tooltips give more detail (such as a feature's value) and may include a title, a link and buttons. **Why:** none stated. **Kind:** usability
- **MD-tooltips-02** Give plain tooltips a minimum 24dp height and 8dp padding; give rich tooltips 12dp top, 8dp bottom and 16dp side padding, a headline, body and up to two buttons. **Why:** none stated. **Kind:** aesthetic **Values:** 24dp min height; 8dp; 12dp; 16dp; up to 2 buttons

### Usage
- **MD-tooltips-03** Use plain tooltips to label elements that have no text, such as icon-only buttons and fields. **Why:** none stated. **Kind:** usability **Evidence:** NG-07 differs (a touch-and-hold tooltip is not the visible label NG-07 asks for on navigation icons)
- **MD-tooltips-04** Do not add a plain tooltip to an element that already has label text. **Why:** It only repeats the label. **Kind:** usability
- **MD-tooltips-05** Use rich tooltips for longer text such as definitions or explanations, and for extra information and actions about an element or a new feature. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-offering-help-08 agrees (tips teach new features) **vs Impeccable:** IMP-onboard-21 agrees
- **MD-tooltips-06** Do not hide critical information (such as a warning that an action permanently deletes files) in a tooltip; use an interruptive dialog. **Why:** Tooltips are easy to miss. **Kind:** usability **vs Apple:** HIG-popovers-13 agrees (warnings belong in alerts)

### Anatomy
- **MD-tooltips-07** Keep plain tooltip text to a brief description; avoid wrapping to several lines or packing in several pieces of information. **Why:** none stated. **Kind:** usability
- **MD-tooltips-08** Keep a rich tooltip's subhead to about one line summarising the message, and include it when the tooltip appears automatically (for example on page load). **Why:** none stated. **Kind:** usability **Values:** one line
- **MD-tooltips-09** Give rich tooltips at most two short text buttons relevant to the message, side by side, and avoid stacking them. **Why:** none stated. **Kind:** usability **Values:** 2 buttons **vs Apple:** HIG-offering-help-16 agrees (buttons leading to settings or more information)

### Placement
- **MD-tooltips-10** Place plain tooltips directly above the parent element, 4dp away when the element has a visible boundary such as a button and 8dp when it does not (such as text); in an app bar, place them below at the same distance. **Why:** none stated. **Kind:** aesthetic **Values:** 4dp; 8dp
- **MD-tooltips-11** Place rich tooltips to the bottom right of the parent by default, shifting in 8dp steps to stay on screen, and never covering the parent element. **Why:** To avoid going off screen. **Kind:** usability **Values:** 8dp increments **vs Apple:** HIG-popovers-03 agrees (do not cover the element that opened it)

### Behaviour
- **MD-tooltips-12** Show tooltips on hover with a pointer and on touch and hold on mobile; persistent rich tooltips appear only when clicked or tapped. **Why:** none stated. **Kind:** system-behaviour **Evidence:** NG-21 agrees (touch screens need a non-hover trigger); NG-08 narrower (the mobile trigger is an unsignified touch and hold, acceptable only because the tooltip is not the sole route to anything essential)
- **MD-tooltips-13** Make plain and rich tooltips transient: they disappear 1.5 seconds after focus or the pointer leaves the target, a new tooltip closes any open one, and only one shows at a time. **Why:** none stated. **Kind:** usability **Values:** 1.5 s **vs Apple:** HIG-popovers-07 agrees (one at a time)
- **MD-tooltips-14** Use persistent rich tooltips when the parent is clicked or when the page loads and a new feature is being explained; they stay until people interact with another element, and hover does not trigger them. **Why:** none stated. **Kind:** usability **vs Impeccable:** IMP-onboard-21 agrees (first-time contextual tooltips pointing at the element)
- **MD-tooltips-15** Do not use persistent rich tooltips on icon buttons. **Why:** none stated. **Kind:** usability

### Accessibility
- **MD-tooltips-16** Let people receive tooltip messages and activate tooltips with a keyboard or switch input. **Why:** Stated as use cases. **Kind:** accessibility **Evidence:** AX-23 agrees
- **MD-tooltips-17** Keep tooltips that need no action on screen long enough to be read without disrupting people's flow; plain tooltips should linger briefly after the pointer leaves. **Why:** People need time to receive the information. **Kind:** accessibility **vs Apple:** HIG-accessibility-39 agrees in part (time-boxed views are a problem for people who need longer)
- **MD-tooltips-18** Let tooltips appear on hover or focus of an actionable element (or, for rich tooltips, on selection), but never hide crucial information in them. **Why:** none stated. **Kind:** accessibility
- **MD-tooltips-19** Do not let tooltip containers block important information or stop people completing an action; move focus top to bottom through a rich tooltip's interactive elements (parent, inline link, text button), never trap screen reader or keyboard focus in it, and let people move on linearly through the page. **Why:** none stated. **Kind:** accessibility **vs Impeccable:** IMP-audit-08 agrees (no keyboard traps)
- **MD-tooltips-20** Support keyboard control: Tab lands on a tooltip button if there is one; Space or Enter activates the focused element. **Why:** none stated. **Kind:** accessibility
- **MD-tooltips-21** Give tooltips the Tooltip role (or similar) and label each element inside by its own guidance. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-04 agrees

## Snackbar (`components/snackbar`)
Source: https://m3.material.io/components/snackbar

### Overview
- **MD-snackbar-01** Keep snackbars from interrupting the experience; show them near the bottom of the UI, either disappearing by themselves or staying until people act. **Why:** none stated. **Kind:** usability

### Usage
- **MD-snackbar-02** Use snackbars to report a process the app has performed or will perform, shown temporarily near the bottom, so people can keep browsing without having to interact with them. **Why:** They should not interrupt. **Kind:** usability **vs Apple:** HIG-feedback-02 agrees (show status passively) **vs Impeccable:** IMP-android-20 agrees
- **MD-snackbar-03** Show only one snackbar at a time. **Why:** none stated. **Kind:** usability **Values:** 1
- **MD-snackbar-04** Give a snackbar at most one action; Dismiss or Cancel actions are optional. **Why:** none stated. **Kind:** usability **Values:** 1 action
- **MD-snackbar-05** Choose between snackbar and dialog by priority: snackbars for low-priority messages whose action is optional and which disappear automatically; dialogs for high-priority messages that block the app until acted on. **Why:** This messaging strategy "can help avoid overusing snackbars". **Kind:** usability **vs Apple:** HIG-feedback-02 agrees
- **MD-snackbar-06** On web, never rely on an auto-dismissing snackbar alone: either repeat its information inline near the triggering action (a Save button becoming "Saved") or give it an action so it stays until acted on. **Why:** Auto-dismissing snackbars are inaccessible for people with low vision or who need more time to perceive information. **Kind:** accessibility **Evidence:** AX-12 agrees **vs Apple:** HIG-accessibility-39 agrees; HIG-feedback-04 agrees (status near the item)

### Anatomy
- **MD-snackbar-07** Write a short, clear text label about the process just performed; keep it to one line where possible, at most two at compact sizes. **Why:** none stated. **Kind:** usability **Values:** 1 line preferred; 2 lines max at compact
- **MD-snackbar-08** Avoid icons in snackbars (use another component, such as a dialog, if the message needs one) and avoid stylised text and inline links (use a button or another component instead). **Why:** They "can add unwanted complexity". **Kind:** usability
- **MD-snackbar-09** Use a fully opaque container in a solid colour with a shadow; slight transparency is acceptable only if text stays clearly legible; do not significantly change the container's shape. **Why:** Opacity keeps the label legible; the solid colour and shadow make it stand out against content. **Kind:** aesthetic
- **MD-snackbar-10** Show the action as a text button in a colour distinct from the label; do not use a filled or elevated button. **Why:** The colour distinguishes action from label; a filled or elevated button "draws too much attention". **Kind:** aesthetic
- **MD-snackbar-11** In wide layouts, widen the container for longer labels. **Why:** none stated. **Kind:** aesthetic
- **MD-snackbar-12** Never make a snackbar the only way to reach a core use case. **Why:** The app must stay usable. **Kind:** usability **Evidence:** NG-08 agrees in principle (no hidden, sole route to a function)
- **MD-snackbar-13** Offer Undo so people can amend a choice; a long action label can go on a third line; skip a Dismiss action. **Why:** Snackbars disappear on their own by default, so Dismiss is unnecessary. **Kind:** usability **Evidence:** NG-22 agrees (undo instead of confirmation) **vs Apple:** HIG-alerts-03 agrees **vs Impeccable:** IMP-clarify-12 agrees

### Placement
- **MD-snackbar-14** Place snackbars at the bottom, in front of the main content, nudging them up to clear FABs or docked toolbars, and never in front of frequently used touch targets or navigation. **Why:** none stated. **Kind:** usability
- **MD-snackbar-15** On web, size and place snackbars so they do not completely cover a focused element. **Why:** Blocked elements make it hard for keyboard users to know what is focused and selected. **Kind:** accessibility
- **MD-snackbar-16** Let snackbars span the full width only when the UI has no persistent navigation such as app bars or navigation bars; a full-width snackbar may push a FAB up, but must not cover navigation or other important UI such as a FAB. **Why:** none stated. **Kind:** usability
- **MD-snackbar-17** Show snackbars above FABs, never in front of or behind them. **Why:** none stated. **Kind:** usability

### Responsive layout
- **MD-snackbar-18** At compact sizes, let snackbars grow from 48dp to 64dp tall for one or two lines, at a fixed distance from the leading, trailing and bottom edges. **Why:** none stated. **Kind:** aesthetic **Values:** 48-64dp height
- **MD-snackbar-19** At medium and expanded sizes, widen snackbars for longer text, aiming for a single line with an optional button, with a flexible distance from the trailing edge. **Why:** Google states the "ideal line length" for text is typically 40 to 60 characters. **Kind:** usability **Values:** 40-60 characters **Research claim:** stated as a fact with no source. **Evidence:** RT-04 conflicts (RT-04 finds no empirical optimum line length) **vs Impeccable:** IMP-demo-design-09 differs (a different figure, 65-75ch, for body text)
- **MD-snackbar-20** In wide layouts, left-align or centre snackbars consistently in one spot at the bottom; never place them flush to one edge or put consecutive snackbars side by side. **Why:** none stated. **Kind:** aesthetic

### Behaviour
- **MD-snackbar-21** Expect snackbars to appear without warning but never block interaction with the page. **Why:** none stated. **Kind:** system-behaviour
- **MD-snackbar-22** Let snackbars without actions auto-dismiss after 4 to 10 seconds depending on platform; avoid auto-dismissal on web unless there is also inline feedback. **Why:** none stated (platform duration requirements differ). **Kind:** system-behaviour **Values:** 4-10 s **Evidence:** AX-12 conflicts in part (AX-12 extends timing-adjustable rules to auto-dismissing snackbars that carry needed information; Material accepts a fixed timeout on Android) **vs Apple:** HIG-accessibility-39 conflicts in part (Apple asks to minimise time-boxed views and prefer explicit dismissal)
- **MD-snackbar-23** Keep snackbars with actions on screen until the person acts on or dismisses them. **Why:** none stated here (see MD-snackbar-27). **Kind:** accessibility **Evidence:** AX-12 agrees
- **MD-snackbar-24** Show consecutive snackbars one at a time, never stacked; a snackbar with updated information may immediately replace an outdated one. **Why:** none stated. **Kind:** usability
- **MD-snackbar-25** Do not animate other components, such as the FAB, along with the snackbar's animation. **Why:** none stated. **Kind:** aesthetic

### Accessibility
- **MD-snackbar-26** Let people be alerted but not disrupted when a snackbar appears, move focus to an actionable snackbar, and act on it with assistive technology. **Why:** Stated as use cases. **Kind:** accessibility
- **MD-snackbar-27** Do not auto-dismiss snackbars with actions. **Why:** People can read and interact with them at their own pace. **Kind:** accessibility **Evidence:** AX-12 agrees **vs Apple:** HIG-accessibility-39 agrees
- **MD-snackbar-28** Keep auto-dismissing snackbars on screen long enough to read (commonly 4 to 10 seconds), knowing this can still cause difficulty on web without other feedback. **Why:** People need time to read the message. **Kind:** accessibility **Values:** 4-10 s **Evidence:** AX-12 conflicts in part (see MD-snackbar-22)
- **MD-snackbar-29** Use the default colour mapping (inverse surface) so the snackbar stands out. **Why:** Avoids colour conflicts. **Kind:** aesthetic
- **MD-snackbar-30** When a snackbar appears, announce its message but do not move focus automatically and never trap focus; on web, provide a documented shortcut (such as Alt+G) to reach actionable snackbars. **Why:** People should be able to move freely in and out. **Kind:** accessibility **vs Impeccable:** IMP-audit-08 agrees (no keyboard traps)
- **MD-snackbar-31** When focus leaves a snackbar, return it to the triggering element or the next logical element; on Android Compose it may go to the nearest visible or first actionable element. **Why:** none stated. **Kind:** accessibility
- **MD-snackbar-32** Support keyboard control: Tab moves between interactive elements; Esc dismisses a focused snackbar. **Why:** none stated. **Kind:** accessibility
- **MD-snackbar-33** Announce snackbars politely: on Android and web use a polite (queued) live region, not an assertive one; iOS 17 and later announce politely by default; a snackbar shown at launch is announced after the page title without taking focus. **Why:** Announcements should not grab focus or stop people completing their current task. **Kind:** accessibility

## Loading indicator (`components/loading-indicator`)
Source: https://m3.material.io/components/loading-indicator

### Overview and specs
- **MD-loading-indicator-01** Use the loading indicator in place of most indeterminate circular progress indicators, only to reflect an ongoing process (never as decoration), including pull-to-refresh, and not for processes that become determinate. **Why:** none stated. **Kind:** usability
- **MD-loading-indicator-02** Use it for progress that completes in under five seconds. **Why:** It is designed for that range. **Kind:** usability **Values:** under 5 s
- **MD-loading-indicator-03** Size the loading indicator at 48dp, with a 38dp shape container. **Why:** To ensure sufficient margins. **Kind:** aesthetic **Values:** 48dp; 38dp

### Usage
- **MD-loading-indicator-04** Use a loading indicator when progress cannot be detected or when it is unnecessary to show how long an activity will take. **Why:** Its animation grabs attention, "mitigate[s] perceived latency" and shows that activity is in progress. **Kind:** usability **Research claim:** the perceived-latency benefit is asserted with no study cited. **Evidence:** PF-11 broader (filling waits is treated there as a hypothesis)
- **MD-loading-indicator-05** Choose the indicator by expected wait: under 200ms show nothing and display content immediately; 200ms to 5s use a loading indicator; over 5s use a progress indicator. **Why:** none stated. **Kind:** usability **Values:** 200ms; 5s **Evidence:** PF-08 conflicts (PF-08 advises no spinner for operations under about 1 s, where a brief flash can be worse than nothing); PF-01 differs (bands of 0.1, 1 and 10 s) **vs Apple:** HIG-loading-07 differs (Apple gives no number: "more than a moment or two")
- **MD-loading-indicator-06** For very long waits, consider letting people navigate away while the process finishes. **Why:** none stated. **Kind:** usability **Evidence:** PF-11 agrees; PF-01 agrees (allow leaving beyond about 10 s) **vs Apple:** HIG-loading-03 agrees
- **MD-loading-indicator-07** When a process can move from indeterminate to determinate, transition between the matching progress indicators; never turn a loading indicator into a determinate progress indicator. **Why:** none stated. **Kind:** usability **Evidence:** PF-23 agrees (never swap indicator types mid-task) **vs Apple:** HIG-progress-indicators-08 agrees

### Anatomy
- **MD-loading-indicator-08** Expect the active indicator to be a looping morph through seven Material shapes. **Why:** The shape morph captures attention. **Kind:** system-behaviour **Values:** 7 shapes
- **MD-loading-indicator-09** Show the circular container when the indicator sits over other content and with pull-to-refresh, switching the indicator from primary to on-primary-container colour; omit the container when the indicator sits directly on a surface. **Why:** The container gives stronger contrast over content. **Kind:** accessibility

### Placement
- **MD-loading-indicator-10** Centre the loading indicator on the page or container being loaded. **Why:** none stated. **Kind:** expectation **Evidence:** PF-10 neutral (no evidence that skeletons beat spinners) **vs Apple:** HIG-loading-02 differs (Apple suggests placeholder content) **vs Impeccable:** IMP-operate-15 conflicts (skeleton states, not spinners in the middle of content)
- **MD-loading-indicator-11** When loading more items on a page with content, put the indicator in the empty space where the new content will appear, without overlapping existing content. **Why:** none stated. **Kind:** usability **Evidence:** PF-17 agrees in part (reserve the space where content arrives)
- **MD-loading-indicator-12** Place loading indicators inside components, such as a button whose action takes a few seconds or a tab icon. **Why:** It shows progress without taking up much space. **Kind:** usability **vs Apple:** HIG-buttons-11 agrees (activity indicator in the button)

### Responsive layout
- **MD-loading-indicator-13** Keep the indicator between 24dp and 240dp (default 48dp), keep the container-to-indicator ratio when resizing, scale it with the pane so it stays proportional to the surrounding empty space, and reserve very large sizes for large windows such as desktop. **Why:** The default suits phones; proportion to the empty space. **Kind:** aesthetic **Values:** 24-240dp; default 48dp

### Pull-to-refresh
- **MD-loading-indicator-14** Use pull-to-refresh (with the loading indicator, on Jetpack Compose) at the start of lists, grids and card collections where the newest content appears, for dynamic content that updates often. **Why:** People then have a good chance of seeing new content after refreshing. **Kind:** usability **vs Apple:** HIG-progress-indicators-13 agrees
- **MD-loading-indicator-15** Require the pull to pass a threshold before refreshing; reversing past the threshold cancels. **Why:** To ensure the gesture is intentional. **Kind:** usability
- **MD-loading-indicator-16** Keep the indicator in view until the refresh completes and new content is visible or the person leaves; never scroll it off screen. **Why:** Scrolling it away hides the refresh status and could imply the refresh belongs to one component, such as a card, rather than the whole screen. **Kind:** usability

### Accessibility
- **MD-loading-indicator-17** Let people navigate to the indicator, understand what progress it communicates and refresh content without a gesture. **Why:** Stated as use cases. **Kind:** accessibility
- **MD-loading-indicator-18** Give the active indicator at least 3:1 contrast with the background, and with the host component when placed inside one such as a button; the container itself need not meet 3:1. **Why:** none stated beyond contrast. **Kind:** accessibility **Values:** 3:1 **Evidence:** AX-01 agrees
- **MD-loading-indicator-19** Provide a single-pointer way to refresh, such as a refresh button in a menu, alongside the content or in the app bar. **Why:** Pull-to-refresh cannot be accessible by swiping alone. **Kind:** accessibility **Evidence:** AX-10 agrees; NG-08 agrees **vs Apple:** HIG-progress-indicators-14 agrees (pull is not the only route to fresh content)
- **MD-loading-indicator-20** Give the loading indicator the progress bar role and a label describing what is loading ("loading news article", "refreshing page"). **Why:** It is a visual cue that people who cannot rely on visuals need described. **Kind:** accessibility **Evidence:** AX-04 agrees **vs Apple:** HIG-progress-indicators-09 differs (Apple discourages vague visible text such as "loading"; Material's label pairs the verb with what is loading)

## Progress indicators (`components/progress-indicators`)
Source: https://m3.material.io/components/progress-indicators

### Overview and specs
- **MD-progress-indicators-01** Use linear or circular progress indicators, with the same configuration for every instance of a process; an optional wave on the active track adds expressiveness. **Why:** none stated. **Kind:** usability
- **MD-progress-indicators-02** Include the end stop indicator and keep strong contrast between track and active indicator (December 2023 update). **Why:** The stop indicator improves accessibility; higher contrast "enhance[s] the perception of progress". **Kind:** accessibility **Research claim:** none cited.
- **MD-progress-indicators-03** Use a 4dp track by default (configurable in M3 Expressive) and inset linear indicators 4dp from the screen edge. **Why:** none stated. **Kind:** aesthetic **Values:** 4dp track; 4dp inset

### Usage
- **MD-progress-indicators-04** Use progress indicators for the status of ongoing processes such as loading an app, submitting a form or saving. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-progress-indicators-01 agrees
- **MD-progress-indicators-05** When several items load, use one indicator for the group, not one per activity. **Why:** none stated. **Kind:** usability **Evidence:** PF-23 agrees
- **MD-progress-indicators-06** Apply the same wait-time rule as loading indicators: no indicator under 200ms, a loading indicator from 200ms to 5s, a progress indicator over 5s; for very long waits, consider letting people navigate away. **Why:** none stated. **Kind:** usability **Values:** 200ms; 5s **Evidence:** PF-08 conflicts (see MD-loading-indicator-05); PF-11 agrees (let people leave)
- **MD-progress-indicators-07** Place linear indicators on the edge of a container and centre circular indicators in an element. **Why:** Each works best there. **Kind:** usability
- **MD-progress-indicators-08** Represent a given process with the same indicator variant throughout the product (circular for refreshing in one place means circular everywhere). **Why:** none stated. **Kind:** expectation **Evidence:** PF-23 agrees **vs Apple:** HIG-progress-indicators-10 agrees (consistent presentation)
- **MD-progress-indicators-09** Use determinate indicators when progress and wait are known, and make them represent progress accurately; use indeterminate indicators when the wait is unknown. **Why:** none stated. **Kind:** usability **Evidence:** PF-09 conflicts (PF-09 recommends an accelerating mapping toward the end; Material requires accuracy) **vs Apple:** HIG-progress-indicators-04 agrees (accurate reporting)
- **MD-progress-indicators-10** Switch from indeterminate to determinate as information about the process becomes available. **Why:** none stated. **Kind:** usability **Evidence:** PF-23 agrees **vs Apple:** HIG-progress-indicators-07 agrees

### Anatomy
- **MD-progress-indicators-11** Animate linear indicators from leading to trailing edge and circular indicators clockwise from the top; indeterminate indicators grow and shrink along the track. **Why:** System behaviour. **Kind:** system-behaviour **vs Apple:** HIG-progress-indicators-02 agrees
- **MD-progress-indicators-12** Show the active indicator as soon as progress begins, as a dot at low percentages. **Why:** It helps people see that progress is under way. **Kind:** usability **vs Apple:** HIG-progress-indicators-05 agrees in spirit (a static indicator reads as stalled)
- **MD-progress-indicators-13** Choose flat or wavy by the product's tone; wavy suits expressive contexts, raises the component's height and is less visible at very small sizes. **Why:** The wavy shape "can make longer processes feel less static". **Kind:** aesthetic **Research claim:** none cited. **Evidence:** PF-09 broader (PF-09's studies show bar animation affects perceived duration; a wavy track was not tested)
- **MD-progress-indicators-14** Mark the end of linear determinate indicators with a 4dp stop indicator (not for indeterminate or circular ones); it is required when the track has under 3:1 contrast with its container or the surface behind; remove it only where contrast is at least 3:1. **Why:** To meet Material's accessibility standards. **Kind:** accessibility **Values:** 4dp; 3:1 **Evidence:** AX-01 agrees

### Placement
- **MD-progress-indicators-15** Put linear indicators along the edge of the container that is loading (the animating edge if its shape changes), or in its middle. **Why:** none stated. **Kind:** usability
- **MD-progress-indicators-16** Put one indicator at the top of the page for page-wide loading, on a card for that card's content, or on a card's expanding edge to show it will expand; add one per element only if they are activated independently. **Why:** Position tells people what is loading. **Kind:** usability
- **MD-progress-indicators-17** Centre circular indicators on the loading container or page (button, card); when loading more items, place them in the empty space where items will appear, not over existing content; for short loads consider a loading indicator. **Why:** none stated. **Kind:** usability
- **MD-progress-indicators-18** In a button, use a circular indicator to show the action is in progress; use the flat shape in very small buttons, colour the active indicator like the button's icon or label, and remove the track. **Why:** The wavy shape is hard to see at small sizes; matching colour ensures at least 3:1 contrast. **Kind:** accessibility **Values:** 3:1 **vs Apple:** HIG-buttons-11 agrees
- **MD-progress-indicators-19** Use circular indicators for short indeterminate activities under five seconds, and do not put progress indicators on every button in a list. **Why:** Indicators on many buttons look cluttered and confusing. **Kind:** usability **Values:** under 5 s

### Responsive layout
- **MD-progress-indicators-20** Mirror linear indicators in right-to-left languages; circular indicators need not be mirrored. **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-right-to-left-09 conflicts in part (Apple flips progress indicators generally)
- **MD-progress-indicators-21** Size circular indicators from 24dp to 240dp by placement and breakpoint, reserving very large sizes for large windows, and scale the waveform with size. **Why:** Keeps proportions the same across sizes. **Kind:** aesthetic **Values:** 24-240dp
- **MD-progress-indicators-22** Let linear indicators span the width of their window or element, never in elements narrower than 40dp, with at least 4dp padding at each end. **Why:** none stated. **Kind:** aesthetic **Values:** 40dp minimum element; 4dp end padding

### Accessibility
- **MD-progress-indicators-23** Let people navigate to the progress indicator and understand what it communicates with assistive technology. **Why:** Stated as use cases. **Kind:** accessibility
- **MD-progress-indicators-24** Give the active indicator at least 3:1 contrast with the background, and inside a component such as a button use the label or icon colour and remove the track. **Why:** none stated beyond contrast. **Kind:** accessibility **Values:** 3:1 **Evidence:** AX-01 agrees
- **MD-progress-indicators-25** Make the end of a linear track easy to identify: keep the stop indicator unless the track has at least 3:1 contrast with every adjacent container and surface. **Why:** The end of the track must be identifiable. **Kind:** accessibility **Values:** 3:1 **Evidence:** AX-01 agrees
- **MD-progress-indicators-26** Give progress indicators the progress bar role and a label stating the process and the affected content ("Loading news article", "Refreshing page"). **Why:** It is a visual cue, so it needs a label describing the kind and amount of progress. **Kind:** accessibility **Evidence:** AX-04 agrees **vs Apple:** HIG-progress-indicators-09 differs (see MD-loading-indicator-20)

## Menus (`components/menus`)
Source: https://m3.material.io/components/menus

### Overview and specs
- **MD-menus-01** Use a menu for a temporary set of actions; use a toolbar for actions that should be on screen at all times. **Why:** none stated. **Kind:** usability
- **MD-menus-02** Open menus from icon buttons, split buttons, text fields and similar components; context menus offer actions for one element (an image, highlighted text) and usually open with a secondary click. **Why:** none stated. **Kind:** expectation
- **MD-menus-03** Prefer the M3 Expressive vertical menu for new designs; the baseline menu remains available without the newer shapes, colours, selection states and motion. **Why:** none stated. **Kind:** aesthetic
- **MD-menus-04** Use the standard (surface-based) colour style for lower emphasis and the vibrant (tertiary-based) style for higher emphasis, sparingly. **Why:** Vibrant menus are more prominent. **Kind:** aesthetic
- **MD-menus-05** Build baseline menus 112dp to 280dp wide with 4dp corners, 48dp items, 12dp side padding and 12dp between elements, 24dp icons and 1dp dividers with 8dp above and below. **Why:** none stated. **Kind:** aesthetic **Values:** 112-280dp; 48dp item height; 12dp; 24dp icons; 8dp **Evidence:** TT-03 agrees (48dp)

### Usage
- **MD-menus-06** Consider a menu where a set of radio buttons or chips would take more space. **Why:** A menu takes up less space. **Kind:** usability **Evidence:** FI-15 conflicts in part (FI-15 advises visible options, not a drop-down, for very short lists)
- **MD-menus-07** Show menus temporarily in front of all permanent UI, opening when a person selects an element (icon, button, text field) or performs a specific trigger (right-click, press and hold). **Why:** none stated. **Kind:** system-behaviour
- **MD-menus-08** Use menus for overflow menus, text field dropdowns, select menus and context menus. **Why:** These situations need extra actions. **Kind:** usability
- **MD-menus-09** Group similar actions in vertical menus with a divider or small gap. **Why:** Grouped items are more scannable. **Kind:** usability **vs Apple:** HIG-menus-10 agrees
- **MD-menus-10** Open context menus with a secondary click (right-click, two-finger trackpad tap) to list further actions on an item. **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-context-menus-04 differs (Apple adds that context-menu items must also be in the main interface; Material is silent)

### Anatomy
- **MD-menus-11** Let menu items carry label text, leading and trailing icons and keyboard commands. **Why:** none stated. **Kind:** none **vs Apple:** HIG-context-menus-08 differs (Apple shows shortcuts in main menus, not context menus)
- **MD-menus-12** Show an item that works only under certain conditions as disabled rather than removing it. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-menus-04 agrees; HIG-context-menus-06 conflicts (Apple hides unavailable items in context menus)
- **MD-menus-13** Use gaps to divide items into distinct groups: keep gap size unchanged, use at most one or two gaps, and none in scrollable menus. **Why:** Gaps are more expressive than dividers and make relationships clear; gaps in scrolling menus are unsupported. **Kind:** aesthetic **Values:** 1-2 gaps **vs Apple:** HIG-context-menus-09 agrees (about three groups)
- **MD-menus-14** Use dividers for subtler separation, in scrollable menus, in text-field dropdowns where grouping is unsuitable, and on web. **Why:** none stated. **Kind:** aesthetic

### Flexibility and slots
- **MD-menus-15** Use custom slots only for simple content (images, progress indicators, colour swatches) and keep the menu accessible: follow the menu's rules and interaction patterns, keep item padding, make targets 48x48dp or larger, and never put buttons, switches or other direct actions inside a menu item; each nested element performs one action (repeated on the Accessibility tab). **Why:** Multiple actions can break keyboard navigation and screen reader functionality. **Kind:** accessibility **Values:** 48x48dp **Evidence:** TT-03 agrees **vs Impeccable:** IMP-android-10 agrees

### Placement
- **MD-menus-16** Position menus relative to the window edge, below, beside or in front of the element that opened them, repositioning left, right or above when they would be cut off. **Why:** To avoid being cut off. **Kind:** system-behaviour **vs Apple:** HIG-edit-menus-11 agrees
- **MD-menus-17** Open submenus beside the parent item without covering it, mainly on large screens; on mobile use the adaptive alternatives (not available in Jetpack Compose). **Why:** Submenus need space. **Kind:** usability **Evidence:** NG-20 differs (Apple caps submenus at one level) **vs Apple:** HIG-menus-14 differs (Material sets no depth limit)

### Adaptive design
- **MD-menus-18** At compact sizes, consider a bottom sheet instead of a menu. **Why:** Sheets have room for more items and longer labels. **Kind:** usability **vs Apple:** HIG-popovers-14 agrees (sheets rather than popovers in compact views) **vs Impeccable:** IMP-adapt-11 agrees
- **MD-menus-19** At medium and expanded sizes, prefer menus, which appear in context with content and can show more items and submenus. **Why:** They are most effective in context. **Kind:** usability

### Behaviour
- **MD-menus-20** Open a menu in whichever direction avoids cropping (downwards near the top of the screen, upwards near the bottom), from buttons, text fields, filter chips or selections. **Why:** To adapt to the space available. **Kind:** system-behaviour
- **MD-menus-21** Use an enter and exit transition that links the menu to its trigger; show the trigger pressed while the menu is open and a ripple when an item is chosen; in dense desktop products menus may open instantly to reduce motion. **Why:** The animation relates the menu to the element that opened it. **Kind:** usability **Evidence:** PF-14 agrees
- **MD-menus-22** Pair a menu with a text field as a combo box or autocomplete, highlighting the nearest match or filtering to matches as people type. **Why:** It helps people choose the right option. **Kind:** usability **Evidence:** FI-15 agrees (type-ahead for long lists)
- **MD-menus-23** Let menus scroll when items do not fit, with a persistent scrollbar. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-menus-12 agrees in part (long scrolling menus acceptable for dynamic content)
- **MD-menus-24** Keep the opening button or icon visually unchanged apart from a pressed state, including when opened by keyboard shortcut. **Why:** none stated. **Kind:** expectation
- **MD-menus-25** In single-select menus, selecting an item deselects the previous one; keep multi-select menus open until the person dismisses them. **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-popovers-05 agrees (multi-selection stays open)
- **MD-menus-26** Let focus follow the hovered or focused submenu, rounding the focused submenu's corners and squaring the unfocused one. **Why:** It adds a dynamic quality to menu interactions. **Kind:** aesthetic

### Accessibility
- **MD-menus-27** Let people navigate to, open and close menus and move between and select items with assistive technology. **Why:** Stated as use cases. **Kind:** accessibility **Evidence:** AX-23 agrees
- **MD-menus-28** Show selection with more than one cue: by default selected items change shape and colour, with 3:1 contrast between selected and unselected; adding a checkmark is recommended. **Why:** Selection must be clearly shown. **Kind:** accessibility **Values:** 3:1 **Evidence:** AX-05 agrees; AX-01 agrees **vs Apple:** HIG-menus-20 agrees (checkmarks)
- **MD-menus-29** Place focus on the first menu item when a menu opens. **Why:** Keyboard and assistive-technology users can start navigating immediately. **Kind:** accessibility
- **MD-menus-30** Let people leave a menu by choosing an option, pressing Escape, tapping outside or using the system back button; where focus goes afterwards depends on the app. **Why:** People expect these exits. **Kind:** expectation **Evidence:** NG-09 agrees (Back closes overlays)
- **MD-menus-31** Support keyboard control: Tab focuses the menu; Space or Enter opens a menu or submenu or selects an item; Up and Down arrows open a closed menu or move between items; Left and Right open or close submenus; a letter jumps to the next item starting with it; Escape closes. **Why:** none stated. **Kind:** accessibility
- **MD-menus-32** Let disabled items receive focus without being selectable; dividers and gaps never receive focus. **Why:** none stated. **Kind:** accessibility **vs Apple:** HIG-menus-04 agrees (unavailable items stay discoverable)
- **MD-menus-33** Make each item's accessibility label match its visible text, use the platform's role (menu item on web, generic actionable element on Android), and mark icons next to text as decorative. **Why:** Avoids redundant announcements. **Kind:** accessibility **Evidence:** AX-04 agrees

## Cross-check

**Counts:** 12 pages; 323 entries; 139 entries with a reason Google states (the rest are marked "none stated", system behaviour, or a stated use case); 4 entries citing research (MD-carousel-03 to -06, all from one pair of unnamed studies). Four further entries carry a **Research claim:** note recording an unsupported effect claim with no study (MD-loading-indicator-04, MD-progress-indicators-02, MD-progress-indicators-13, MD-snackbar-19).

### Conflicts with Apple HIG
- MD-dialogs-25 vs HIG-sheets-03: Material says never label a full-screen task's confirm button Done (use a specific verb such as Create or Send); Apple's standard confirm button for a sheet task is Done.
- MD-snackbar-22 vs HIG-accessibility-39 (in part): Material accepts snackbars without actions auto-dismissing after 4-10 s on Android; Apple asks to minimise time-boxed views and prefer explicit dismissal.
- MD-progress-indicators-20 vs HIG-right-to-left-09 (in part): Material says circular progress indicators need not be mirrored in right-to-left languages; Apple says to flip progress indicators.
- MD-menus-12 vs HIG-context-menus-06: Material shows conditionally unavailable menu items as disabled (its menus include context menus); Apple hides unavailable items in context menus.

### Conflicts with Impeccable
- MD-loading-indicator-10 vs IMP-operate-15: Material centres the loading indicator on the page or container being loaded; Impeccable says to use skeleton states, not spinners in the middle of content.

### Conflicts with the graded evidence
- MD-bottom-sheets-12 vs NG-18 (in part): Material lets modal bottom sheets close by scrim tap or swipe and requires a visible close affordance only at full screen; NG-18 asks for a visible close control on every sheet.
- MD-snackbar-19 vs RT-04: Material states an "ideal" line length of 40-60 characters; RT-04 finds no empirical optimum line length.
- MD-snackbar-22 / MD-snackbar-28 vs AX-12 (in part): Material accepts a fixed 4-10 s auto-dismiss for info-only snackbars (inline feedback required only on web); AX-12 extends timing-adjustable rules to auto-dismissing snackbars that carry needed information.
- MD-loading-indicator-05 / MD-progress-indicators-06 vs PF-08: Material shows a loading indicator from 200 ms; PF-08 advises against a spinner for operations under about 1 s.
- MD-progress-indicators-09 vs PF-09: Material requires determinate indicators to represent progress accurately; PF-09 recommends an accelerating mapping toward the end (the same tension already recorded for HIG-progress-indicators-04).
- MD-menus-06 vs FI-15 (in part): Material recommends a menu because it takes less space than radio buttons or chips; FI-15 advises visible options instead of a drop-down for very short lists.

### Notable differences (not conflicts)
- MD-dialogs-16 vs HIG-alerts-06: at most two dialog actions on Android, up to three alert buttons on iOS.
- MD-dialogs-24 vs HIG-sheets-09: a close "X" and a Save action in Material full-screen dialogs; text Cancel and Done buttons in iOS sheets.
- MD-menus-17 vs HIG-menus-14 / NG-20: Material sets no submenu depth limit; Apple caps it at one level.
- MD-bottom-sheets-10 vs HIG-action-sheets-08: Material recommends modal bottom sheets for long action lists; Apple's action sheets must not scroll.
- MD-badges-06 vs HIG-notifications-29 / HIG-tab-bars-08: Material badges carry counts or status on any navigation destination; Apple restricts badges to unread counts and critical information.
- MD-tooltips-03 / MD-tooltips-12 vs NG-07 / NG-08: Material labels icon-only buttons with tooltips revealed on phones by touch and hold. That is not a visible label, so it does not satisfy NG-07 for navigation icons, though no essential function depends on the tooltip.

### Where Google gestures at research
- Carousel (MD-carousel-03 to -06): the only research Google cites on these pages. It says the "Material Research Team" ran two studies, one quantitative and one qualitative, with "over 200 participants" comparing five carousel designs. Findings: carousels are good for exploring varied content; a previewed or squished item strongly signals more content; people expected about 10 items in a multi-item carousel; all designs were similarly usable. No study is named, linked or dated, and no method, measures or effect sizes are given.
- Loading indicator (MD-loading-indicator-04): says the animation "mitigate[s] perceived latency", with no source.
- Progress indicators (MD-progress-indicators-02, -13): says higher track contrast enhances "the perception of progress" and the wavy shape makes long processes "feel less static", with no source.
- Snackbar (MD-snackbar-19): states that the "ideal line length" is 40-60 characters as fact, with no source.
- The 200 ms / 5 s wait-time bands (MD-loading-indicator-05) are presented without any research basis.

### Internal inconsistencies noticed in the source
- Dialogs: basic dialogs say to disable the confirming action until a choice is made (MD-dialogs-14); full-screen dialogs say never to disable the confirmation button (MD-dialogs-26).
- Snackbar: a full-width snackbar "can push up FABs" (MD-snackbar-16), but other components such as the FAB must not animate with the snackbar (MD-snackbar-25).
- Side sheets: the focus-order caption lists headline, close, cancel, save; the image alt text gives headline, close, save, cancel.
- Progress indicators: the DO caption says circular indicators are for short indeterminate activities, but its alt text describes a determinate download indicator.
- Carousel: the overview lists six layouts, but the Usage section says there are four.

## Skipped
- Token tables (`[RESOURCE TOKEN_TABLE ...]`), availability tables and colour-role lists on every page: they carry no rule or number beyond token names. Colour roles are recorded only where they carry guidance (badge error colour, snackbar inverse surface, loading-indicator container colour).
- Pure anatomy part lists and state diagrams (hovered, focused, pressed, dragged, disabled), and the badge configuration matrix of navigation-item states. Covered only where they carry a rule.
- "Differences from M2" and update notes, except where they state a rule or value (bottom sheet 48dp handle, card shadows, progress stop indicator).
- Menus: web-only density levels (0 to -3), the "gaps not available on web" and "submenus not in Jetpack Compose" platform-availability notes (kept only as context), and the baseline-variant spec links.
- Tooltips: desktop placement (centred below the parent, staying visible while the pointer moves in the target region). Desktop-only.
- Cards: desktop internal scrolling of expanded cards (noted inside MD-cards-27 for contrast only).
- Snackbar: the note that Material Web lacks a snackbar component (implementation status, not guidance).
- Progress indicators: the deprecated baseline token sets.
