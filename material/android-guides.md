# Material Design guidance: Android design guides

Paraphrased extraction of every mobile-relevant guideline, do/don't caption and design-relevant number, with Google's stated reason, from 34 pages of the Android design guides: 33 pages under developer.android.com/design/ui/mobile/guides plus the Android haptics design principles page (developer.android.com/develop/ui/views/haptics/haptics-principles), all downloaded on 2026-12-19 as local markdown. Two further files (the mobile design landing page and a duplicate widgets overview) were checked and skipped (see "Skipped"). The Android guides are licensed CC BY 4.0 under the site's Content License; every rule here is paraphrased, with at most a few quoted words. IDs use the `MDA-` prefix; page keys drop the `guides/` part of the path. "(fact)" marks a statement of platform behaviour rather than an instruction.

## System bars (`foundations/system-bars`)
Source: https://developer.android.com/design/ui/mobile/guides/foundations/system-bars

### Overview and takeaways
- **MDA-system-bars-01** Take the status bar, caption bar and navigation bar into account in every layout, input method and device capability, allowing for UI safe zones, system interactions, input methods and display cutouts across screen sizes and form factors. **Why:** The system bars carry important information (battery level, time, notification alerts) and give device interaction from anywhere. **Kind:** system-behaviour **vs Apple:** HIG-layout-20 agrees (respect the safe area)
- **MDA-system-bars-02** (fact) Expect system bars and navigation to vary by device manufacturer; older devices may have hardware navigation buttons instead of software ones. **Why:** none stated **Kind:** system-behaviour
- **MDA-system-bars-03** Keep the status and navigation bars transparent or translucent and draw content behind them to go edge-to-edge. **Why:** So the app's content spans the entire screen. **Kind:** system-behaviour **vs Apple:** HIG-layout-08 agrees (extend full-screen background content beneath bars) **vs Impeccable:** IMP-android-08 agrees
- **MDA-system-bars-04** Use `WindowInsets` to handle system bar intrusions so content is not obscured in adaptive layouts, including on large screens, foldables, multi-window and desktop windowing. **Why:** To ensure content is not obscured. **Kind:** system-behaviour **vs Apple:** HIG-layout-20 agrees **vs Impeccable:** IMP-android-08 agrees
- **MDA-system-bars-05** Use canonical layouts. **Why:** They use the screen space efficiently. **Kind:** usability

### Status bar
- **MDA-system-bars-06** (fact) The status bar holds notification and system icons; people pull it down to reach the notification shade, and an arriving notification usually puts an icon there (the app icon or a symbol for the channel) to signal there is something in the drawer. Status bar icons can change with context, time of day, user preferences and themes. **Why:** none stated **Kind:** system-behaviour
- **MDA-system-bars-07** Make the status bar transparent or translucent, then set the system bar icon style so the icons keep proper contrast. **Why:** So app content spans the whole screen while the icons stay legible. **Kind:** usability **Values:** edge-to-edge is enforced from Android 15 (status bar transparent by default); call `enableEdgeToEdge()` for backward compatibility **vs Apple:** HIG-status-bars-01 agrees (keep the status bar readable)
- **MDA-system-bars-08** Do go edge-to-edge (for example a top app bar background drawing behind a transparent status bar); don't have opaque system bars. **Why:** Going edge-to-edge enhances the content. **Kind:** aesthetic **vs Impeccable:** IMP-android-08 agrees
- **MDA-system-bars-09** Use a transparent status bar when no UI sits beneath it or when an image draws beneath it; use a translucent one when UI scrolls beneath it (gradient protection). **Why:** none stated on this page (the edge-to-edge page says translucency stops the icons looking cluttered). **Kind:** usability **vs Apple:** HIG-status-bars-01 agrees (obscure content that passes under the status bar)

### Navigation
- **MDA-system-bars-10** (fact) Android gives people three system controls: Back returns to the previous view, Home leaves the app for the home screen, Overview shows active and recently undismissed apps. **Why:** none stated **Kind:** system-behaviour **Evidence:** NG-09 broader (what Back should undo) **vs Apple:** differs; iOS has no system Back, and HIG-gestures-14 asks for an in-app Back button in the top toolbar
- **MDA-system-bars-11** Design for every navigation configuration people can choose, including gesture navigation and three-button navigation. **Why:** To deliver an optimal experience, since users pick their own configuration. **Kind:** system-behaviour
- **MDA-system-bars-12** (fact) Gesture navigation replaces the buttons with a single gesture handle: swipe in from the left or right edge to go back, swipe up from the bottom to go home, swipe up and hold for Overview. **Why:** none stated **Kind:** system-behaviour **Evidence:** NG-10 agrees (the screen edges belong to system Back)
- **MDA-system-bars-13** Support gesture navigation by going edge-to-edge and by not placing interactions or touch targets under the gesture navigation insets. **Why:** Google calls gesture navigation the more scalable pattern across mobile and larger screens. **Kind:** system-behaviour **Evidence:** NG-10 agrees **vs Apple:** HIG-gestures-15 agrees (no custom gestures that conflict with system gestures) **vs Impeccable:** IMP-android-07 agrees
- **MDA-system-bars-14** Switch between a navigation rail and a navigation bar according to the window size class, and consider how the system bars behave or are styled in compact and expanded windows and in different foldable postures. **Why:** The adaptive navigation components handle multiple form factors while keeping the system bars from interfering with the navigation components. **Kind:** usability **vs Apple:** HIG-layout-15 agrees (base layout on size classes) **vs Impeccable:** IMP-android-06 agrees

### Set a navigation style
- **MDA-system-bars-15** (fact) After targeting Android 15 or calling `enableEdgeToEdge`, the system draws a transparent gesture bar and applies dynamic colour adaptation: system bar contents change colour with the content behind them (the handle turns dark over light content and light over dark). **Why:** none stated **Kind:** system-behaviour
- **MDA-system-bars-16** Do keep the gesture navigation bar transparent; don't add a background to it. **Why:** Google always recommends transparent gesture bars; the system already protects the handle. **Kind:** system-behaviour **vs Impeccable:** IMP-android-08 agrees
- **MDA-system-bars-17** (fact) In three-button mode the system adds a translucent scrim behind the buttons, removable with `Window.setNavigationBarContrastEnforced(false)`. **Why:** none stated **Kind:** system-behaviour
- **MDA-system-bars-18** Use a transparent three-button navigation bar when a bottom app bar or bottom navigation bar is present or when UI does not scroll beneath it, padding bottom bars so they draw under the system navigation bar. **Why:** none stated **Kind:** aesthetic
- **MDA-system-bars-19** Use a translucent three-button navigation bar over scrolling content. **Why:** none stated (points to edge-to-edge guidance). **Kind:** usability

### Keyboard and navigation
- **MDA-system-bars-20** Synchronise the app's own transition with the on-screen keyboard sliding up and down (`WindowInsetsAnimationCompat`). **Why:** For a smooth transition. **Kind:** aesthetic **Evidence:** PF-14 agrees (animate layout changes) **vs Apple:** HIG-virtual-keyboards-11 agrees (integrate with the keyboard layout)

### Layouts and display cutouts
- **MDA-system-bars-21** When the app is edge-to-edge, verify that no content or control is hidden by system UI. **Why:** If the navigation bar covers a button, people may be unable to tap it. **Kind:** usability **vs Apple:** HIG-layout-20 agrees
- **MDA-system-bars-22** Consider how display cutouts, which vary by manufacturer, interact with content, orientation and edge-to-edge drawing. **Why:** Cutouts differ between devices. **Kind:** system-behaviour **vs Apple:** HIG-layout-20 agrees (hardware features must not obstruct content)

### Immersive mode
- **MDA-system-bars-23** Hide the system bars only when a full-screen experience is needed (for example watching a movie), and let people tap to bring them back to navigate or reach system controls. **Why:** People must still be able to navigate and interact with the system. **Kind:** usability **vs Apple:** HIG-status-bars-02 and HIG-status-bars-04 agree; HIG-going-full-screen-07 agrees

## Accessibility (`foundations/accessibility`)
Source: https://developer.android.com/design/ui/mobile/guides/foundations/accessibility

### Overview
- **MDA-accessibility-01** Treat accessibility as fundamental and design it in from the start, using the accessibility features Android ships by default. **Why:** Google cites a 2011 World Health Organization and World Bank report that about 15% of the world's population experiences a significant or temporary disability (the page glosses this as "about one in six", although 15% is nearer one in seven), and says accessibility gives the best results for users and can prevent costly rework. **Research claim:** WHO and World Bank, World report on disability (2011), named and linked; the rework claim has no source. **Kind:** accessibility **Evidence:** AX-07 agrees (treat accessibility needs as mainstream and quote figures with their source) **vs Apple:** HIG-accessibility-01 agrees

### Design for vision
- **MDA-accessibility-02** Specify font sizes in scalable pixels (sp). **Why:** So users can adjust the font size. **Kind:** accessibility **Evidence:** AX-06 agrees (honour system text scaling) **vs Apple:** HIG-accessibility-08 agrees (Dynamic Type) **vs Impeccable:** IMP-android-13 agrees
- **MDA-accessibility-03** Do not make body text smaller than 12 sp. **Why:** The floor matches the default Material type scale. **Kind:** accessibility **Values:** 12 sp minimum for body text **Evidence:** RT-01 agrees (11-12 sp floor; RT-01 gives 16 sp as the Android body default) **vs Apple:** differs (HIG-accessibility-09: 17 pt default and 11 pt minimum on iOS) **vs Impeccable:** IMP-typeset-18 conflicts in part (Impeccable treats 16 sp as the ordinary body floor on Android, allowing exceptions for dense roles or platform convention)
- **MDA-accessibility-04** Keep text-to-background contrast at 4.5:1 or more. **Why:** Legibility; Google links a contrast-checking codelab. **Kind:** accessibility **Values:** 4.5:1 **Evidence:** AX-01 agrees **vs Apple:** HIG-accessibility-11 agrees (Apple lowers the figure to 3:1 for 18 pt and bold text; this page gives no large-text exception)
- **MDA-accessibility-05** Use at least 3:1 between surfaces and non-text elements, such as an icon on its background. **Why:** none stated beyond visual comprehensibility. **Kind:** accessibility **Values:** 3:1 **Evidence:** AX-01 agrees
- **MDA-accessibility-06** Give actions such as links more than one visual affordance. **Why:** none stated **Kind:** accessibility **Evidence:** AX-05 agrees (colour never the only signal) **vs Apple:** HIG-accessibility-15 agrees
- **MDA-accessibility-07** Use Material's accessible colour system, which is built on tonal palettes. **Why:** Tonal palettes are central to making colour schemes accessible by default. **Kind:** accessibility **vs Impeccable:** IMP-android-14 agrees (colour roles)
- **MDA-accessibility-08** Check mid-tone text on very dark backgrounds: Google's failing examples are a primary30 olive at 1.83:1 and a neutral40 grey at 2.65:1 on near-black. **Why:** Both fall below the required ratio. **Kind:** accessibility **Values:** 1.83:1 and 2.65:1 (fail) **Evidence:** AX-01 agrees

### Design for sound (screen readers)
- **MDA-accessibility-09** Test manually by exploring the app with TalkBack and with the Accessibility Scanner app. **Why:** TalkBack is the Android screen reader that gives eyes-free control. **Kind:** accessibility **Evidence:** AX-18 agrees (automated checks plus manual testing) **vs Apple:** HIG-accessibility-05 agrees in kind (Accessibility Inspector)
- **MDA-accessibility-10** Describe UI elements in code (Compose semantics properties) and give icons and images an additional text description. **Why:** It informs accessibility services about what elements show and satisfies Android framework requirements. **Kind:** accessibility **Evidence:** AX-04 agrees **vs Apple:** HIG-accessibility-17 agrees
- **MDA-accessibility-11** Set the descriptions of decorative items to null. **Why:** none stated (the figure shows a decorative image hidden from TalkBack). **Kind:** accessibility
- **MDA-accessibility-12** Consider UI granularity and group elements so people can skip between blocks of actions and content. **Why:** It lets screen reader users skip between blocks. **Kind:** accessibility **Evidence:** AX-08 agrees (structure screens for navigation by headings and blocks)

### Design for audio
- **MDA-accessibility-13** (fact) Voice Access lets people open apps, navigate and edit text by spoken command, hands-free. **Why:** none stated **Kind:** accessibility **Evidence:** AX-23 agrees (support voice control) **vs Apple:** HIG-accessibility-31 agrees in kind (Voice Control)

### Design for motor skill
- **MDA-accessibility-14** Test the app with Switch Access. **Why:** It helps people with limited dexterity who have trouble using a touch screen directly. **Kind:** accessibility **Evidence:** AX-23 agrees **vs Apple:** HIG-accessibility-36 agrees (Switch Control)
- **MDA-accessibility-15** Do not rely on gestures for every action; create accessibility actions that cover all flows (Google's figure pairs swipe-to-delete with a trash icon button). **Why:** none stated beyond supporting every user flow. **Kind:** accessibility **Evidence:** AX-10 agrees; NG-08 agrees **vs Apple:** HIG-accessibility-30 agrees
- **MDA-accessibility-16** Make every touch target at least 48 dp, even where the target extends beyond the element's visible bounds. **Why:** none stated **Kind:** accessibility **Values:** 48 dp minimum **Evidence:** TT-03 agrees; TT-05 agrees (enlarge the hit area); TT-16 narrower (the standard size may not suffice for motor impairment) **vs Apple:** differs (HIG-accessibility-27: 44x44 pt default, 28x28 pt minimum) **vs Impeccable:** IMP-android-10 agrees (Impeccable adds an 8 dp gap)
- **MDA-accessibility-17** Consider haptic feedback to give people extra real-time sensory input. **Why:** It informs the user through another sense. **Kind:** accessibility **Evidence:** PF-21 agrees (haptics as a complement) **vs Apple:** HIG-accessibility-24 agrees

## Glossary (`foundations/glossary`)
Source: https://developer.android.com/design/ui/mobile/guides/foundations/glossary

- **MDA-glossary-01** (fact) A density-independent pixel (dp) is relative to a 160 dpi screen, on which 1 dp is roughly 1 px, and scales to keep uniform physical dimensions on any screen. **Why:** none stated **Kind:** system-behaviour **Values:** 160 dpi baseline; 1 dp ≈ 1 px at that density **vs Apple:** differs (points and @1x/@2x/@3x scale factors, HIG-images-01)
- **MDA-glossary-02** (fact) A scalable pixel (sp) defaults to the same size as a dp but the system adjusts it to the user's font-size preference in Settings. **Why:** none stated **Kind:** accessibility **Evidence:** AX-06 agrees
- **MDA-glossary-03** (fact) A task is a sequence of activities kept in a stack, the back stack, in the order each was opened. **Why:** none stated **Kind:** system-behaviour **Evidence:** NG-09 broader

## Translate iOS designs to Android (`foundations/translate-designs`)
Source: https://developer.android.com/design/ui/mobile/guides/foundations/translate-designs

### Approach
- **MDA-translate-designs-01** Put content first, then let the brand come through colour, type and shape. **Why:** Both platforms hold that content comes first; doing so keeps content legible and makes cohesion easier. **Kind:** brand
- **MDA-translate-designs-02** Have a user flow map ready before translating, to note and sketch differences that affect Android. **Why:** It helps visualise and document those differences. **Kind:** usability
- **MDA-translate-designs-03** Work through the iOS structure (bars, views, controls) and leave styling until last. **Why:** none stated beyond efficiency of ordering. **Kind:** none

### Frames and system UI
- **MDA-translate-designs-04** Delete the iOS status bar and home indicator first. **Why:** It is simpler to do at this stage. **Kind:** none
- **MDA-translate-designs-05** Resize frames to Android compact width, but also test at a smaller width and adapt across all window size classes. **Why:** To accommodate smaller screens and the range of devices within a size class. **Kind:** usability **Values:** 412 dp design width; test at 360 dp
- **MDA-translate-designs-06** Show stock Android system bars in mock-ups: the notification (status) bar at the top and a gesture or three-button navigation bar at the bottom. **Why:** System UI varies with device and settings, but a stock version gives designs more context. **Kind:** system-behaviour

### Navigation
- **MDA-translate-designs-07** Swap the iOS tab bar for a Material navigation bar with five or fewer items, kept for primary navigation; move secondary items such as profile or settings to the top app bar and turn a primary action into a FAB where it fits; drop any "More" tab. **Why:** Google notes that Apple's own guidance discourages the More pattern. **Kind:** expectation **Values:** five or fewer destinations **Evidence:** NG-03 agrees **vs Apple:** HIG-tab-bars-04 agrees (avoid the More tab); HIG-tab-bars-15 agrees (five or fewer) **vs Impeccable:** IMP-android-06 agrees
- **MDA-translate-designs-08** Always show primary navigation on parent views; child views may include it if they are high in the hierarchy and not modal. **Why:** none stated **Kind:** usability **Evidence:** NG-01 agrees (keep main navigation visible) **vs Apple:** HIG-tab-bars-02 agrees
- **MDA-translate-designs-09** Give the bottom navigation bar appropriate icons and labels. **Why:** none stated **Kind:** usability **Evidence:** NG-07 agrees **vs Apple:** HIG-tab-bars-06 agrees
- **MDA-translate-designs-10** Avoid lateral (sliding) motion when switching between navigation destinations. **Why:** Google says both platforms avoid it; no further reason. **Kind:** expectation
- **MDA-translate-designs-11** Convert iOS navigation bars to top app bars, parent views first: navigation icon and title on the left, actions on the right, with the title left-aligned by default. **Why:** none stated **Kind:** expectation
- **MDA-translate-designs-12** Show a drawer icon on parent views only when the app uses a navigation drawer; with no rail or drawer, parent views show no primary navigation icon. **Why:** none stated **Kind:** expectation
- **MDA-translate-designs-13** Give child views an Up arrow in the navigation icon slot, and keep it distinct from Back: Up moves one level up the app's hierarchy, while system Back (button or edge swipe) moves backwards and can leave the app. **Why:** They are different navigation behaviours. **Kind:** system-behaviour **Evidence:** NG-09 broader **vs Apple:** differs (HIG-gestures-14: iOS keeps an in-app Back button that returns to the previous view) **vs Impeccable:** IMP-android-04 agrees (a back arrow that ignores system Back is an iOS tell); IMP-android-07 agrees
- **MDA-translate-designs-14** Translate iOS large-title navigation bars to large flexible app bars that start expanded and collapse on scroll; keep large titles mainly for parent views, and use collapsing bars judiciously. **Why:** Collapsing top app bars can take up a lot of space. **Kind:** aesthetic

### Modality
- **MDA-translate-designs-15** For full-screen modals (video players, images), use a child-view app bar whose navigation icon is Close and dismisses the modal. **Why:** none stated **Kind:** expectation **Evidence:** NG-18 agrees (visible close control) **vs Apple:** HIG-modality-05 agrees in intent (obvious dismissal)
- **MDA-translate-designs-16** (fact) iOS dismisses with text buttons (Cancel, Done) where Android tends to use icons. **Why:** none stated **Kind:** expectation **vs Apple:** differs (HIG-sheets-03 uses Cancel and Done text buttons)
- **MDA-translate-designs-17** Replace iOS swipe-down sheet modals used for focused tasks with a full-screen dialog app bar; consider whether some become bottom sheets; translate action sheets and activity (share) sheets to bottom sheets. **Why:** Large modal views are best for focusing attention on a task. **Kind:** expectation **vs Apple:** differs (HIG-sheets-01, HIG-action-sheets-01)
- **MDA-translate-designs-18** Use system dialogs for alerts, including important information people must acknowledge, and swap inputs and pickers for Android ones. **Why:** none stated **Kind:** expectation **vs Apple:** HIG-alerts-01 agrees in kind

### Sibling content, content and controls
- **MDA-translate-designs-19** Translate iOS segmented controls to tabs, usually attached to the app bar; Android tabs also let people swipe between the content. **Why:** Both filter between views of similar but different information. **Kind:** expectation **Evidence:** NG-08 narrower (the swipe is an extra route; the tabs stay visible) **vs Apple:** differs (segmented controls)
- **MDA-translate-designs-20** Set margins, using 16 dp as a good standard on small screens. **Why:** none stated **Kind:** aesthetic **Values:** 16 dp
- **MDA-translate-designs-21** Use an 8 dp grid for components and 4 dp for type and icons; an 8 pt grid works on iOS too and can be the shared starting point. **Why:** none stated **Kind:** aesthetic **Values:** 8 dp; 4 dp
- **MDA-translate-designs-22** Replace iOS toggles, checkboxes, radio buttons and text fields with the Android equivalents, choosing outlined or filled Material text fields to suit the brand. **Why:** Android provides all of these. **Kind:** expectation **vs Impeccable:** IMP-android-18 agrees; IMP-android-04 agrees (Cupertino controls are a tell)
- **MDA-translate-designs-23** Adapt iOS table cells to Material lists: use dividers sparingly, omit disclosure indicators, and keep dimensions on the 8 dp grid. **Why:** To keep visual noise to a minimum. **Kind:** aesthetic

### Style and tidy-up
- **MDA-translate-designs-24** Apply colour by role through a colour scheme of accent, semantic and surface colours. **Why:** none stated **Kind:** system-behaviour **vs Impeccable:** IMP-android-14 agrees
- **MDA-translate-designs-25** Replace San Francisco with Roboto if using the system font, though brand type can be expressed through theming and downloadable Google Fonts. **Why:** Roboto is the Android system font. **Kind:** brand **vs Impeccable:** IMP-android-12 agrees
- **MDA-translate-designs-26** Convert every SF Symbol to Material Icons or Material Symbols, in the variant that suits the brand. **Why:** none stated **Kind:** expectation **vs Impeccable:** IMP-audit-native-30 agrees (no mixed icon sets)
- **MDA-translate-designs-27** Respect each platform's own motion: on Android use the ripple for touch feedback and the Material transition patterns (container transform, shared axis, fade through, fade), deciding from persistent containers and element relationships how things enter and exit. **Why:** Android and iOS have distinct motion design. **Kind:** expectation **Evidence:** PF-04 related (the ripple is the tap acknowledgement) **vs Apple:** HIG-motion-01 agrees (use system motion) **vs Impeccable:** IMP-android-21 agrees
- **MDA-translate-designs-28** When rewiring a prototype, recheck primary navigation and app bars, keep Up and Back distinct, and choose Android-appropriate page transitions. **Why:** none stated **Kind:** expectation
- **MDA-translate-designs-29** An existing design system can be used alongside Material through Material Theming; platform-specific guidelines are normal, and a one-sheet style guide may be enough instead of a full system. **Why:** Platform-specific guidelines can make a design system more user-centred; not every product needs a full custom system. **Kind:** brand

## Material components overview (`components/material-overview`)
Source: https://developer.android.com/design/ui/mobile/guides/components/material-overview

- **MDA-material-overview-01** On mobile, hold the primary navigation destinations in a navigation bar or navigation drawer, and use tabs, the bottom app bar and the top app bar for supporting information and actions. **Why:** none stated **Kind:** expectation **Evidence:** NG-03 agrees; NG-01 broader (a drawer hides navigation)
- **MDA-material-overview-02** Match the component to the job: FAB or extended FAB for the primary action, icon buttons for supporting actions, segmented buttons for choosing options, badges for alerts, progress indicators for status, snackbars for brief process messages, and explicit or implicit (divider-free) containment for lists. **Why:** Components are grouped by purpose (action, communication, containment, navigation, selection, text input). **Kind:** expectation **vs Impeccable:** IMP-android-18 and IMP-android-20 agree

## Layout basics (`layout-and-content/layout-basics`)
Source: https://developer.android.com/design/ui/mobile/guides/layout-and-content/layout-basics

- **MDA-layout-basics-01** Check that the app works well in landscape and portrait and across aspect ratios, size classes, resolutions and form factors. **Why:** People meet all of these. **Kind:** usability **Evidence:** AX-11 agrees **vs Apple:** HIG-layout-16 agrees
- **MDA-layout-basics-02** Honour device safe areas (display cutouts, edge-to-edge insets, edge displays, software keyboards, system bars) and keep the layout flexible when the keyboard appears. **Why:** none stated **Kind:** system-behaviour **vs Apple:** HIG-layout-20 agrees
- **MDA-layout-basics-03** Do focus inputs when the keyboard is present, moving the input up into a focused state or attaching it to the keyboard; don't hide inputs behind the keyboard. **Why:** Even on small screens people may not know they can scroll, or may be unable to. **Kind:** usability **Evidence:** FI-21 agrees (keep fields above the keyboard) **vs Apple:** HIG-virtual-keyboards-11 agrees
- **MDA-layout-basics-04** Keep essential interactions such as primary navigation in a reachable area of the screen; FABs give a prominent, reachable interaction point. **Why:** Interaction ergonomics. **Kind:** usability **Evidence:** TT-11 agrees (thumb reach) **vs Apple:** HIG-designing-for-ios-08 agrees
- **MDA-layout-basics-05** Use containment to group related content and its actions, for example cards for explicit containment. **Why:** It guides people through content and actions. **Kind:** usability **vs Apple:** HIG-layout-05 agrees
- **MDA-layout-basics-06** Do keep spacing consistent between like elements; don't space like elements inconsistently. **Why:** Inconsistent spacing disrupts readability and can make a design look haphazard. **Kind:** aesthetic **vs Apple:** HIG-layout-04 agrees (alignment conveys relationships)
- **MDA-layout-basics-07** Don't overwhelm people with too many actions on one view. **Why:** none stated **Kind:** usability **Evidence:** NG-04 related (Google invokes no choice-time law) **vs Apple:** HIG-designing-for-ios-06 agrees
- **MDA-layout-basics-08** When building custom layouts, notate how content sits in the layout (alignment, constraints, gravity) and how images respond to their containers. **Why:** So images display properly. **Kind:** none

## App anatomy (`layout-and-content/app-anatomy`)
Source: https://developer.android.com/design/ui/mobile/guides/layout-and-content/app-anatomy

- **MDA-app-anatomy-01** (fact) Most Android apps have three regions: system bars, a navigation region and a body region. **Why:** none stated **Kind:** system-behaviour
- **MDA-app-anatomy-02** Let body content continue beneath the navigation and system bar regions. **Why:** Stated as a requirement ("must"). **Kind:** system-behaviour **vs Apple:** HIG-layout-08 agrees **vs Impeccable:** IMP-android-08 agrees
- **MDA-app-anatomy-03** Choose composition and navigation patterns from an understanding of how people interact with the content and move through the information architecture. **Why:** It makes the UI more user-focused and actionable. **Kind:** usability

## Content structure (`layout-and-content/content-structure`)
Source: https://developer.android.com/design/ui/mobile/guides/layout-and-content/content-structure

### Base structure
- **MDA-content-structure-01** Design layout containers first, then add content. **Why:** It builds a flexible flow and rhythm. **Kind:** aesthetic
- **MDA-content-structure-02** Add margins and columns; keep body content and actions inside and aligned with the margins, and widen margins on larger screens. **Why:** Margins protect content from the screen edges and give consistent guardrails. **Kind:** aesthetic **Values:** 16 dp standard margin at compact size **vs Apple:** HIG-layout-19 agrees (standard margins)
- **MDA-content-structure-03** Apply system bar insets so crucial actions do not fall under the system bars, while still drawing content behind the bars. **Why:** Insets keep crucial actions clear of the bars. **Kind:** system-behaviour **vs Apple:** HIG-layout-20 agrees
- **MDA-content-structure-04** (fact) Mobile screens are often divided into four columns. **Why:** none stated **Kind:** aesthetic **Values:** 4 columns
- **MDA-content-structure-05** Pick the layout grid from the content: a hierarchical grid for clear hierarchy (editorial layouts, detail screens with large header and key art), a modular grid for equally important, structured content (photo gallery), a column grid for responsive one-directional layouts or more flexibility; make any grid adapt across sizes and form factors. **Why:** Content importance should dictate the structure. **Kind:** aesthetic
- **MDA-content-structure-06** Do not make the layout grid too granular; use the baseline grid for consistent spacing units instead. **Why:** none stated **Kind:** aesthetic
- **MDA-content-structure-07** Start from a consistent layout grid and break it only when the content requires; another grid may still fit. **Why:** none stated **Kind:** aesthetic

### Containment and position
- **MDA-content-structure-08** Group elements with implicit containment (whitespace) or explicit containment (dividers, cards), separating groups with open space, typography and dividers. **Why:** Grouping similar items helps guide people through the content. **Kind:** usability **vs Apple:** HIG-layout-05 agrees
- **MDA-content-structure-09** Decide whether content is one-dimensional or two-dimensional (for example a two-dimensional grid for an authentication layout, a one-dimensional flow for filter chips), combining layout types where useful. **Why:** none stated **Kind:** none
- **MDA-content-structure-10** Do establish consistent spacing between like elements; don't space them inconsistently. **Why:** Inconsistent spacing disrupts readability and looks haphazard. **Kind:** aesthetic

### Scale and crop
- **MDA-content-structure-11** Specify how images scale and position in their containers for every device, aspect ratio and orientation. **Why:** Otherwise the image's focus may be cut off, or the image may be too small or too large for the layout. **Kind:** usability **vs Apple:** HIG-layout-14 related (scale artwork rather than distort)
- **MDA-content-structure-12** Do notate how images should scale and crop; don't constrain image aspect ratios blindly, which can give undesirable results (a full-width hero filling a landscape phone). **Why:** Constrained ratios can produce poor results. **Kind:** aesthetic
- **MDA-content-structure-13** If content must keep its aspect ratio (vertical-only video), constrain the aspect and balance the empty space. **Why:** none stated **Kind:** aesthetic **vs Apple:** HIG-playing-video-04 agrees (original aspect ratio)
- **MDA-content-structure-14** Don't keep the same scale on larger screens; use the space and consider viewing distance. **Why:** none stated **Kind:** usability **vs Apple:** HIG-designing-for-ipados-08 agrees
- **MDA-content-structure-15** Pin elements where focus matters: keep FABs for critical actions fixed, and attach text input to the keyboard (messaging, authentication) so it has sole focus. **Why:** To prevent hidden inputs. **Kind:** usability **Evidence:** FI-21 agrees

## Grids and units (`layout-and-content/grids-and-units`)
Source: https://developer.android.com/design/ui/mobile/guides/layout-and-content/grids-and-units

- **MDA-grids-and-units-01** If you use a baseline grid, keep measurements to multiples of 4 and 8. **Why:** none stated **Kind:** aesthetic **Values:** 4, 8
- **MDA-grids-and-units-02** Notate specs in dp and sp, never pixels. **Why:** Elements with the same pixel size look larger on low-density screens and smaller on high-density ones. **Kind:** system-behaviour **vs Apple:** differs (points)
- **MDA-grids-and-units-03** Always specify font sizes in sp. **Why:** Scalable pixels preserve the user's font settings, so people with larger text settings see sizes that match their preference. **Kind:** accessibility **Evidence:** AX-06 agrees **vs Impeccable:** IMP-android-13 agrees
- **MDA-grids-and-units-04** Export bitmap graphics for every density bucket. **Why:** Android delivers the best asset for each device from these buckets. **Kind:** system-behaviour **Values:** mdpi x1, hdpi x1.5, xhdpi x2, xxhdpi x3, xxxhdpi x4; dp = (width in px × 160) / screen density **vs Apple:** differs (HIG-images-01: @1x, @2x, @3x)
- **MDA-grids-and-units-05** Use an 8 dp grid for layout, components and spacing, and a 4 dp grid for icons, type and small elements inside components. **Why:** An underlying grid gives consistent spacing and alignment. **Kind:** aesthetic **Values:** 8 dp; 4 dp
- **MDA-grids-and-units-06** Adapt layout grids by type: hierarchical grids reflow, resize and reveal cells; modular grids add cells, with content snapping or wrapping; column grids change column width and count at breakpoints while content scales. **Why:** Grids should reflect content hierarchy, amount and message. **Kind:** aesthetic
- **MDA-grids-and-units-07** (fact) Android defines three window size classes, Compact, Medium and Expanded, as breakpoints for designing, building and testing. **Why:** none stated **Kind:** system-behaviour **Values:** 3 classes **vs Apple:** differs (compact and regular size classes, HIG-layout-15)
- **MDA-grids-and-units-08** Use consistent aspect ratios for images, surfaces and screens, from the recommended set. **Why:** Consistency across the layout. **Kind:** aesthetic **Values:** 16:9, 3:2, 4:3, 1:1, 3:4, 2:3

## Adapt your layout (`layout-and-content/adapt-layout`)
Source: https://developer.android.com/design/ui/mobile/guides/layout-and-content/adapt-layout

### Principles
- **MDA-adapt-layout-01** Decide layout changes from the window width class first, then adjust for height. **Why:** none stated **Kind:** system-behaviour **vs Apple:** HIG-layout-15 agrees
- **MDA-adapt-layout-02** Use responsive techniques (flexible grids and images) and the adaptive methods reflow, reveal and presentation change. **Why:** So layouts respond to their context. **Kind:** usability
- **MDA-adapt-layout-03** Don't lock the app to portrait or design only for a portrait phone. **Why:** The app will be resized across devices, desktop windowing and multitasking, and a portrait lock causes letterboxing. **Kind:** usability **Evidence:** AX-11 agrees **vs Apple:** HIG-layout-11 conflicts in part (Apple accepts an app locked to one orientation and asks only that it resize well); HIG-launching-10 conflicts in part
- **MDA-adapt-layout-04** Make adaptive design the default, covering phones, foldables, tablets and everything in between, even if some features do not suit every size. **Why:** The Android market keeps changing, and adaptive design gives people more freedom in ergonomics, usability and app quality. **Kind:** usability **vs Impeccable:** IMP-adapt-native-06 agrees
- **MDA-adapt-layout-05** Either design key (hero) screens at each size class as breakpoints to guide the rest, or notate at a foundational level how content constrains, expands or reflows. **Why:** Hero screens showcase adaptive and form-factor qualities. **Kind:** none

### Methods and quality
- **MDA-adapt-layout-06** Do set a maximum width on content and components; don't let content stretch to full width. **Why:** To prevent stretching. **Kind:** usability **Evidence:** RT-04 agrees (cap line length on wide layouts) **vs Apple:** HIG-layout-19 agrees (restrict text width) **vs Impeccable:** IMP-adapt-native-20 agrees; IMP-adapt-31 agrees
- **MDA-adapt-layout-07** Do think in containment and panes. **Why:** Panes make designing across devices easier. **Kind:** usability
- **MDA-adapt-layout-08** Do let a component change its presentation at larger sizes (a bottom sheet becoming a side sheet); don't stretch components. **Why:** none stated beyond avoiding stretching. **Kind:** usability **vs Apple:** HIG-layout-17 agrees (change how much is visible, keep function) **vs Impeccable:** IMP-adapt-native-06 agrees
- **MDA-adapt-layout-09** Make sure inputs and buttons are never stretched. **Why:** none stated **Kind:** aesthetic **vs Impeccable:** IMP-adapt-native-20 agrees
- **MDA-adapt-layout-10** Use one pane at compact size, one or two at medium, and multiple panes at large and extra-large. **Why:** none stated **Kind:** usability **Values:** compact 1 pane; medium 1-2; large and extra-large multiple
- **MDA-adapt-layout-11** Group with intrinsic and visual containers; let panes move in, hide, expand, be constrained or pop up; keep containment groupings even where panes are not used. **Why:** Containment thinking gives flexibility. **Kind:** usability
- **MDA-adapt-layout-12** Let elements shift and rearrange around the grid, including vertical changes, combined with constraints and presentation changes. **Why:** none stated **Kind:** aesthetic
- **MDA-adapt-layout-13** Update the scale and amount of content by screen size, density and input. **Why:** A small video grid that suits a phone becomes tight and overwhelming on a tablet. **Kind:** usability **vs Apple:** HIG-designing-for-ipados-08 agrees
- **MDA-adapt-layout-14** Aim for the differentiated tier of the core app quality and large screen app quality guidelines. **Why:** Stated as the mark of a high-quality app. **Kind:** business-policy

### Form factors and beyond size classes
- **MDA-adapt-layout-15** Do not forget small screens, unusual aspect ratios and foldable cover screens. **Why:** Android phones span many sizes, and covers can display the app. **Kind:** usability
- **MDA-adapt-layout-16** For control-based layouts such as media players, let controls reflow and content reveal; anchor the layout on an element such as a large play button and let hero art become the background on a cover screen. **Why:** An anchor element helps people adjust. **Kind:** usability
- **MDA-adapt-layout-17** Prepare for external monitors, input devices, varied viewing distances and posture changes (the `mediaQuery` API), and adapt at component or pane level rather than designing whole screens per size, input, form factor and posture. **Why:** Window size alone is not enough. **Kind:** usability **vs Apple:** HIG-designing-for-ipados-09 agrees (combined input modes)

## Common layouts (`layout-and-content/common-layouts`)
Source: https://developer.android.com/design/ui/mobile/guides/layout-and-content/common-layouts

- **MDA-common-layouts-01** Use the list-detail layout for collections whose items reveal supplementary detail (messaging, contacts, file browsers); at compact size show only the list or the detail. **Why:** Lists are the most common app layout. **Kind:** usability
- **MDA-common-layouts-02** Use a feed layout (list or grid of cards or tiles) for quick viewing of many equivalent items, and apply spacing and logic consistently whether the grid is rigid or staggered. **Why:** Inconsistency confuses users. **Kind:** usability
- **MDA-common-layouts-03** Use supporting panes (sheets, dialogs) for supporting content or controls on mobile, opening as a side pane on larger screens. **Why:** They keep the primary view focused and uncluttered. **Kind:** usability
- **MDA-common-layouts-04** In most cases deliver web content through a standard browser such as Chrome (via an intent) rather than a WebView. **Why:** none stated **Kind:** expectation

## Layout and navigation patterns (`layout-and-content/layout-and-nav-patterns`)
Source: https://developer.android.com/design/ui/mobile/guides/layout-and-content/layout-and-nav-patterns

- **MDA-layout-nav-01** Use layout and navigation pairings that other apps commonly use. **Why:** Many people already hold mental models for them, so the app feels more intuitive. **Kind:** expectation **vs Apple:** HIG-design-principles-17 agrees
- **MDA-layout-nav-02** Use the navigation bar or the modal navigation drawer as primary navigation for parent views and primary destinations. **Why:** none stated **Kind:** expectation **vs Impeccable:** IMP-android-06 agrees
- **MDA-layout-nav-03** Put three to five same-level destinations in the navigation bar, which becomes a navigation rail on large screens. **Why:** none stated **Kind:** expectation **Values:** 3-5 destinations **Evidence:** NG-03 agrees **vs Apple:** HIG-tab-bars-15 agrees (five or fewer) **vs Impeccable:** IMP-android-06 agrees
- **MDA-layout-nav-04** Prefer the navigation bar to a drawer even though a drawer can hold more than five destinations. **Why:** On compact sizes people must reach up to the top bar to open the drawer. **Kind:** usability **Evidence:** TT-11 agrees (reach); NG-01 agrees (do not hide main navigation)
- **MDA-layout-nav-05** Use tabs and the bottom app bar as secondary navigation that supplements primary navigation or appears on child views; tabs group sibling content. **Why:** none stated **Kind:** expectation
- **MDA-layout-nav-06** Give the single most important action a FAB, with only one action at that level at a time; pin it with Scaffold so it stays visible while scrolling. **Why:** A FAB is large and prominent. **Kind:** usability **vs Impeccable:** IMP-android-19 agrees (one FAB); IMP-android-09 agrees
- **MDA-layout-nav-07** Put secondary actions in the top bar or inline near related content, and actions not needed promptly or often in an overflow menu. **Why:** none stated **Kind:** usability **vs Apple:** HIG-designing-for-ios-06 agrees
- **MDA-layout-nav-08** Use the navigation layout that fits the window size class: do switch to a navigation rail on large screens; don't use the bottom navigation bar on large screens. **Why:** The rail is more ergonomic and visually balanced given hand placement on larger devices and the wide spacing between items. **Kind:** usability **Evidence:** TT-11 agrees **vs Apple:** differs (HIG-tab-bars-14: iPad keeps a tab bar, at the top, convertible to a sidebar) **vs Impeccable:** IMP-android-06 agrees; IMP-adapt-native-07 agrees
- **MDA-layout-nav-09** At medium sizes use a rail or horizontal navigation items; on a compact cover screen a rail may still be more ergonomic, and larger covers can use either. **Why:** Consider how people interact with the content. **Kind:** usability

## Edge-to-edge design (`layout-and-content/edge-to-edge`)
Source: https://developer.android.com/design/ui/mobile/guides/layout-and-content/edge-to-edge

### Takeaways and insets
- **MDA-edge-to-edge-01** Draw backgrounds and scrolling content beneath the system bars. **Why:** For an immersive, edge-to-edge experience that uses the whole screen. **Kind:** aesthetic **vs Apple:** HIG-layout-08 agrees **vs Impeccable:** IMP-android-08 agrees
- **MDA-edge-to-edge-02** Avoid tap gestures and drag targets under system insets. **Why:** They conflict with edge-to-edge and gesture navigation. **Kind:** system-behaviour **Evidence:** NG-10 agrees **vs Apple:** HIG-gestures-15 agrees
- **MDA-edge-to-edge-03** (fact) Design with three kinds of inset: system bar insets (for tappable UI that the bars must not obscure), system gesture insets (OS gesture areas that take priority over the app) and display cutout insets. **Why:** none stated **Kind:** system-behaviour

### Status bar
- **MDA-edge-to-edge-04** Collapse top app bars while scrolling: small bars collapse to status bar height or scroll off screen; medium and large bars collapse to a smaller bar. **Why:** none stated **Kind:** usability
- **MDA-edge-to-edge-05** Do collapse a sticky small top app bar to status bar height; do add a matching background gradient when the small top app bar is not sticky. **Why:** none stated **Kind:** aesthetic
- **MDA-edge-to-edge-06** Make the status bar translucent when UI scrolls beneath it, using the Material 3 top app bar's automatic protection or a custom gradient. **Why:** So the status bar icons do not look cluttered. **Kind:** usability **vs Apple:** HIG-status-bars-01 agrees
- **MDA-edge-to-edge-07** In adaptive layouts give each pane with a different background its own status bar protection: don't let protection mismatch a pane's background; do match it. **Why:** none stated **Kind:** aesthetic
- **MDA-edge-to-edge-08** Give a navigation drawer its own status bar protection, separate from the rest of the app. **Why:** none stated **Kind:** aesthetic
- **MDA-edge-to-edge-09** Don't stack status bar protections, such as the Material 3 top app bar's built-in protection plus a custom one. **Why:** none stated **Kind:** aesthetic

### Navigation bar
- **MDA-edge-to-edge-10** Collapse a bottom app bar while scrolling. **Why:** none stated **Kind:** usability **vs Apple:** HIG-tab-bars-11 related (iOS lets a tab bar with an accessory minimise)
- **MDA-edge-to-edge-11** Do add a system bar scrim for three-button navigation when the bottom app bar animates away; do keep gesture navigation transparent with no extra scrim. **Why:** none stated **Kind:** aesthetic
- **MDA-edge-to-edge-12** Keep the navigation bar component visible while scrolling (it has no scroll behaviour). **Why:** The component offers no scroll behaviour parameter. **Kind:** system-behaviour **Evidence:** NG-01 agrees; NG-03 agrees (persistent bar) **vs Apple:** differs (HIG-tab-bars-11 allows a minimising tab bar)

### Display cutouts and other guidance
- **MDA-edge-to-edge-13** Do inset critical UI using display cutout insets; don't put critical UI at the very edge of the screen. **Why:** Important UI must not draw beneath the cutout. **Kind:** usability **vs Apple:** HIG-layout-20 agrees
- **MDA-edge-to-edge-14** Let solid app bar backgrounds and horizontal carousels draw into the display cutout area while important UI stays inset. **Why:** none stated **Kind:** aesthetic
- **MDA-edge-to-edge-15** Draw backgrounds and divider lines edge-to-edge, but inset text and buttons away from system UI and hardware features. **Why:** none stated beyond avoiding obstruction. **Kind:** usability **vs Apple:** HIG-layout-08 agrees

## Postures and orientation (`layout-and-content/postures-and-orientation`)
Source: https://developer.android.com/design/ui/mobile/guides/layout-and-content/postures-and-orientation

### Orientation
- **MDA-postures-01** Don't lock the app to portrait; support reorientation. **Why:** A portrait lock can look like a bug, and when a portrait-only app is used in landscape or multitasking it is letterboxed. **Kind:** usability **Evidence:** AX-11 agrees **vs Apple:** HIG-layout-11 conflicts in part (Apple accepts a single-orientation app)
- **MDA-postures-02** Treat landscape as a medium window with compact height: keep edge-to-edge, choose between a horizontal navigation bar and a rail, reflow or change density, and use a medium-width layout; a horizontally oriented bottom bar saves vertical space. **Why:** Vertical space is short in landscape. **Kind:** usability **vs Impeccable:** IMP-adapt-native-07 agrees
- **MDA-postures-03** Where content cannot reflow, letterbox it inside a container or provide alternative content for the other orientation. **Why:** none stated **Kind:** usability
- **MDA-postures-04** If a screen did not scroll in portrait, avoid making it scroll in landscape. **Why:** It can confuse people. **Kind:** usability
- **MDA-postures-05** Adapt elements on rotation: a hero can stick while a bottom app bar undocks, containers can rotate in place, and a filter sheet can become a side sheet or a full-screen two-column layout. **Why:** none stated **Kind:** usability

### Postures and hinges
- **MDA-postures-06** Consider foldable postures (folded, flat, tabletop) where they suit the content, but do not feel obliged to support every one; pick at least one where it helps, such as tabletop for media or a cover-screen UI. **Why:** Not every device or app benefits from every posture. **Kind:** usability **vs Impeccable:** IMP-adapt-native-12 agrees
- **MDA-postures-07** (fact) Flat posture behaves as a medium or large window, folded uses the compact outer screen, and tabletop suits large controls on the lower half and landscape video on the upper half. **Why:** none stated **Kind:** system-behaviour
- **MDA-postures-08** Be hinge-aware: keep controls and text out of the hinge area and use a wider gutter for two-pane layouts that straddle it; trifold devices have more than one hinge. **Why:** Content on the hinge is hard to see and use. **Kind:** usability **vs Impeccable:** IMP-adapt-native-12 agrees

### Cover screens
- **MDA-postures-09** On cover screens go edge-to-edge without letting camera cutouts cover content, focus on a few use cases, use cover art as a background with the hero and a peek of the title, focus on the input when the keyboard appears, and adapt sheets (a full-screen filter sheet with adapted buttons). **Why:** Cover screens are small and unusually shaped. **Kind:** usability
- **MDA-postures-10** Consider a navigation rail on a cover screen, and a small rail that avoids system UI and cutouts. **Why:** A rail may be more ergonomic there. **Kind:** usability
- **MDA-postures-11** Do let the UI continue beneath system UI; don't stop the UI short of the system bars. **Why:** none stated **Kind:** aesthetic **vs Impeccable:** IMP-android-08 agrees

## Images and graphics (`layout-and-content/images-graphics`)
Source: https://developer.android.com/design/ui/mobile/guides/layout-and-content/images-graphics

### Asset principles
- **MDA-images-01** Avoid putting fixed text inside image assets. **Why:** It cannot be translated, scaled or read by screen readers (implied by "immutable"). **Kind:** accessibility **Evidence:** AX-06 related
- **MDA-images-02** Prefer vector assets; use raster formats (WebP, PNG, JPG, GIF) only for photographs and complex gradients, exported for every density bucket. **Why:** Vectors scale without per-density exports and keep file size down. **Kind:** system-behaviour **vs Apple:** HIG-icons-09 agrees (vector glyphs)
- **MDA-images-03** Leave enough scrim or contrast between a background image and the text on it. **Why:** Legibility. **Kind:** accessibility **Evidence:** AX-01 agrees
- **MDA-images-04** Use gradients, colourisation and blur with caution; blur is only available from Android 12. **Why:** They can be costly to performance. **Kind:** system-behaviour
- **MDA-images-05** Use Animated Vector Drawables for small animations and prefer programmatic animation over motion files. **Why:** none stated beyond efficiency. **Kind:** system-behaviour
- **MDA-images-06** Tint a single asset rather than exporting coloured variants. **Why:** It reduces the number of assets. **Kind:** system-behaviour

### Export
- **MDA-images-07** Name files in lowercase with no resolution suffix, using prefixes such as "ic_", and organise raster exports into density folders. **Why:** Android picks the density from the folder. **Kind:** system-behaviour **Values:** mdpi x1, hdpi x1.5, xhdpi x2, xxhdpi x3, xxxhdpi x4 **vs Apple:** differs (HIG-images-01: @2x and @3x file suffixes)
- **MDA-images-08** Build icons with intrinsic padding at a consistent size (24 dp icons inside the touch area). **Why:** Padding gives touch target space and consistent sizing. **Kind:** usability **Values:** 24 dp icon **Evidence:** TT-05 agrees
- **MDA-images-09** Supply app icons as adaptive vector drawables (PNG for legacy launchers) with a monochrome version for system UI; Android 12+ shows the app icon in an animated splash screen. **Why:** System UI themes and masks icons. **Kind:** system-behaviour **vs Apple:** HIG-app-icons-06 related

### Scale and crop
- **MDA-images-10** Choose a content scale mode deliberately (Fit, Crop, FillHeight, FillWidth, FillBounds, Inside, None) and define responsive cropping per breakpoint: one fixed ratio, ratios that adapt (1:1 to 16:9), or a fixed height with fluid width. **Why:** So images keep their focal point across sizes. **Kind:** aesthetic

## Immersive content (`layout-and-content/immersive-content`)
Source: https://developer.android.com/design/ui/mobile/guides/layout-and-content/immersive-content

- **MDA-immersive-01** Use immersive mode only when its benefit goes beyond extra screen space, such as uninterrupted video or reading, or games that need to avoid accidental exits; not for all content. **Why:** People lose easy access to system navigation and tend to jump in and out of apps often. **Kind:** usability **vs Apple:** HIG-going-full-screen-03 and HIG-going-full-screen-08 agree
- **MDA-immersive-02** Give people an intuitive way to reveal the hidden UI, such as tapping during video. **Why:** They must be able to get back to controls and navigation. **Kind:** usability **vs Apple:** HIG-going-full-screen-07 agrees
- **MDA-immersive-03** Never permanently hide the system bars on personal devices; that is only appropriate for managed Android Enterprise devices such as kiosks. **Why:** People need system navigation. **Kind:** system-behaviour **vs Apple:** HIG-status-bars-03 agrees
- **MDA-immersive-04** Place an overlay or scrim behind text and controls drawn over immersive content. **Why:** Legibility. **Kind:** accessibility **Evidence:** AX-01 agrees
- **MDA-immersive-05** Hide one or both bars as needed, and consider combining immersive mode with picture-in-picture and casting. **Why:** none stated **Kind:** usability

## Live Updates (`home-screen/live-updates`)
Source: https://developer.android.com/design/ui/mobile/guides/home-screen/live-updates

- **MDA-live-updates-01** Use Live Updates for summary progress tracking that people can follow without opening the app, following general notification principles; people can dismiss or demote them. **Why:** none stated **Kind:** expectation **vs Apple:** HIG-widgets-68 and HIG-live-activities-11 agree in kind
- **MDA-live-updates-02** Do use them for finite, user-initiated, trackable activities (rideshare, delivery, navigation); don't use them for activities with no clear end. **Why:** none stated **Kind:** expectation **vs Apple:** HIG-live-activities-10 agrees
- **MDA-live-updates-03** Don't use Live Updates for content bundled from several apps, recommendations, or experiences that need bespoke visuals, animation or unique data structures. **Why:** The format is a standard template. **Kind:** business-policy **vs Apple:** HIG-live-activities-12 agrees in direction (no ads)
- **MDA-live-updates-04** Alert only on critical changes (the driver has arrived), not minor ones (a small ETA shift), and when alerting make the UI show why. **Why:** To avoid phantom alerts and alert fatigue. **Kind:** usability **Evidence:** NG-22 agrees **vs Apple:** HIG-live-activities-46 agrees
- **MDA-live-updates-05** Label discrete progress phases, and make a progress bar's fill match the real remaining time or distance. **Why:** Accurate progress. **Kind:** usability **Evidence:** PF-09 agrees; PF-08 agrees **vs Apple:** HIG-progress-indicators-04 agrees
- **MDA-live-updates-06** Use the same timestamp format in the collapsed status chip and the expanded card. **Why:** A mismatch causes friction. **Kind:** usability
- **MDA-live-updates-07** Use the rideshare, delivery and maps templates with predictable fields, and put the most critical information in the content title. **Why:** Predictable fields help people scan. **Kind:** usability **Evidence:** RT-17 agrees (glanceable text)

## Notifications (`home-screen/notifications`)
Source: https://developer.android.com/design/ui/mobile/guides/home-screen/notifications

### Purpose and anatomy
- **MDA-notifications-01** Use notifications for brief, timely and relevant information when the app is not in use, and know why each one is sent. **Why:** none stated **Kind:** expectation **vs Apple:** HIG-notifications-04 agrees
- **MDA-notifications-02** Show the app icon (monochrome in the status bar) and use a distinct symbol to tell different kinds of notification apart. **Why:** The status bar icon must identify the source. **Kind:** system-behaviour
- **MDA-notifications-03** Use header text for a brief headline or source (such as the account name) and content text to preview; show a large icon only when it reinforces meaning. **Why:** none stated **Kind:** usability
- **MDA-notifications-04** Reserve background colour for high-priority ongoing notifications such as navigation or an active call; Android 12+ derives the icon colour from the notification colour. **Why:** Colour signals priority. **Kind:** usability

### Actions
- **MDA-notifications-05** Provide icons for actions even though Android 7+ shows actions as text. **Why:** Wear OS and older Android versions still show them. **Kind:** system-behaviour **vs Apple:** differs (HIG-notifications-28: iOS shows an icon on each action)
- **MDA-notifications-06** Offer up to three actions in the expanded view (suggested replies, emphasised pill actions, text actions). **Why:** none stated **Kind:** usability **Values:** 3 actions **vs Apple:** differs (HIG-notifications-23: up to four)
- **MDA-notifications-07** Don't add a text action that duplicates tapping the notification body. **Why:** none stated **Kind:** usability **vs Apple:** HIG-notifications-26 agrees
- **MDA-notifications-08** Do let people act in place (the Clock app's pause and add-a-minute); offer a reply action for short text and send long replies into the app. **Why:** none stated **Kind:** usability **vs Apple:** HIG-notifications-24 agrees
- **MDA-notifications-09** For messaging, keep the notification after a reply until the conversation pauses. **Why:** none stated **Kind:** usability

### Templates
- **MDA-notifications-10** Pick the template that fits: standard, big text, big picture (thumbnail collapsed, large expanded), progress, media, messaging or call. **Why:** none stated **Kind:** expectation
- **MDA-notifications-11** Use progress notifications only for user-initiated activities, with a Cancel action; activities that cannot be cancelled do not warrant a notification. **Why:** none stated **Kind:** usability **vs Apple:** HIG-progress-indicators-11 agrees (offer Cancel)
- **MDA-notifications-12** (fact) Media notifications show three actions collapsed and five (with an image) or six (without) expanded, and inherit colours from the artwork. **Why:** none stated **Kind:** system-behaviour **Values:** 3 collapsed; 5 or 6 expanded
- **MDA-notifications-13** (fact) Notification appearance varies by device manufacturer. **Why:** none stated **Kind:** system-behaviour

### Permissions
- **MDA-notifications-14** (fact) From Android 13 most notifications need the user's consent; media sessions and call apps are exempt. **Why:** none stated **Kind:** privacy-trust **vs Apple:** HIG-notifications-01 agrees (consent)
- **MDA-notifications-15** Provide in-app notification settings (strongly recommended). **Why:** none stated **Kind:** usability **vs Apple:** HIG-managing-notifications-16 agrees
- **MDA-notifications-16** Prompt for opt-in to non-exempt notifications, but wait: first describe the benefit and what declining means, using dismissible contextual priming UI (card, bottom sheet or onboarding screen). **Why:** Google claims people who opt in find notifications more useful and less intrusive. **Research claim:** stated as fact, no study cited. **Kind:** privacy-trust **Evidence:** NG-16 agrees **vs Apple:** HIG-privacy-09 agrees (ask at point of use)
- **MDA-notifications-17** If the person dismisses the priming UI, don't show the system permission dialog. **Why:** Respect the declined request. **Kind:** privacy-trust **vs Apple:** HIG-privacy-13 and HIG-privacy-14 conflict (Apple's pre-alert screen has one button and must always lead to the system alert; Apple's scope lists camera, microphone and location rather than notifications)
- **MDA-notifications-18** (fact) Android 13+ allows re-prompting for notification permission. **Why:** none stated **Kind:** system-behaviour

### Foreground services
- **MDA-notifications-19** Show a non-dismissible notification for every foreground service and include a stop action. **Why:** Foreground services use battery and data. **Kind:** privacy-trust

### When not to notify
- **MDA-notifications-20** Don't use notifications for cross-promotion or ads (strictly prohibited by Google Play), for people who have never opened the app, as the primary communication channel, or for "haven't seen you" re-engagement with no value. **Why:** Play policy, and they bring no value. **Kind:** business-policy **vs Apple:** HIG-managing-notifications-13 agrees (no marketing without consent)
- **MDA-notifications-21** Don't send rating requests, work that needs no user involvement (such as sync), recoverable errors, or holiday and birthday greetings, and don't interrupt a task to ask "are we doing a good job". **Why:** none stated **Kind:** usability **Evidence:** NG-19 agrees (ratings via the system prompt) **vs Apple:** HIG-ratings-and-reviews-02 agrees; HIG-notifications-07 related; HIG-widgets-17 differs (Apple discusses holiday treatment on widgets, a different surface)

### Arrival, drawer and interaction
- **MDA-notifications-22** (fact) Arriving notifications can play sound or vibrate, add a status bar icon and show heads-up; the user can change these behaviours. **Why:** none stated **Kind:** system-behaviour
- **MDA-notifications-23** Dismiss stale notifications; the drawer orders them reverse-chronologically with adjustments. **Why:** none stated **Kind:** usability **vs Apple:** HIG-notifications-05 related
- **MDA-notifications-24** (fact) Notification dots appear automatically on Android 8+. **Why:** none stated **Kind:** system-behaviour **vs Apple:** differs (HIG-notifications-29 to -33: app-managed badges)
- **MDA-notifications-25** Make tapping a notification open UI directly related to it (for example the game turn), not a generic screen. **Why:** none stated **Kind:** expectation
- **MDA-notifications-26** (fact) On the lock screen people double-tap and enter a PIN; they expand by the indicator or a swipe down, dismiss by swiping sideways (ongoing notifications such as music cannot be swiped away), and snoozing a heads-up by swiping up blocks pulses from that event for one minute. Controls appear on touch-and-hold. **Why:** none stated **Kind:** system-behaviour **Values:** 1 minute snooze

### Grouping, channels and categories
- **MDA-notifications-27** Group several notifications under a parent that summarises its children; children show without duplicate headers and must make sense on their own. **Why:** none stated **Kind:** usability
- **MDA-notifications-28** Assign every notification a channel (Android 8+), which the user controls, and choose importance mindfully: HIGH (sound and on screen) for time-critical items such as messages, alarms and calls; DEFAULT (sound) for things needed at the earliest convenience; LOW (no sound) for subscribed content and social invites; MIN (no sound or visual) for nearby places, weather or promotions. **Why:** Fake urgency alarms people. **Kind:** usability **Evidence:** NG-22 agrees **vs Apple:** HIG-managing-notifications-05 and HIG-managing-notifications-10 agree (accurate interruption levels)
- **MDA-notifications-29** Assign the most suitable predefined category. **Why:** The system uses it for ranking and filtering. **Kind:** system-behaviour

### Lock screen visibility
- **MDA-notifications-30** Set public, private or secret visibility per notification; private shows the app name and icon plus optional non-revealing text such as "2 new messages". **Why:** Privacy is critical. **Kind:** privacy-trust **vs Apple:** HIG-notifications-17 agrees; HIG-notifications-09 related

### Text and images
- **MDA-notifications-31** Keep the content title to 30 characters or fewer with the most important information first (it truncates to one line even when expanded), avoid variables unless they are numbers or short strings or follow the text, and exclude the app name. **Why:** Truncation. **Kind:** usability **Values:** title ≤30 characters **Evidence:** RT-10 agrees; RT-09 agrees **vs Apple:** HIG-notifications-18 agrees; HIG-notifications-11 related
- **MDA-notifications-32** Keep content text to 40 characters or fewer and don't repeat the title. **Why:** none stated **Kind:** usability **Values:** ≤40 characters **Evidence:** RT-09 agrees
- **MDA-notifications-33** Use the large icon only for meaningful imagery (a person, a content source, a meaningful symbol), circular for people and square otherwise, never for branding. **Why:** none stated **Kind:** usability

## Picture-in-picture (`home-screen/picture-in-picture`)
Source: https://developer.android.com/design/ui/mobile/guides/home-screen/picture-in-picture

- **MDA-pip-01** In PiP, hide UI elements, keep playback going, and show only the video. **Why:** People can't use other app UI in the PiP window and small details are hard to see. **Kind:** usability **vs Apple:** differs (HIG-multitasking-07 describes iPhone PiP; HIG-multitasking-03 asks apps to pause in other multitasking contexts)
- **MDA-pip-02** Disable seamless resizing for non-video content. **Why:** none stated **Kind:** aesthetic
- **MDA-pip-03** (fact) The app must declare PiP support; the system picks the corner and keeps the window on top, with default close, expand, settings and media controls (custom actions allowed). **Why:** none stated **Kind:** system-behaviour
- **MDA-pip-04** Enter PiP on triggers that don't disrupt viewing: Home or the home swipe (Maps directions), Back from the video, the end of an episode while the next one is shown, or queueing more content. **Why:** To avoid disrupting viewing. **Kind:** usability
- **MDA-pip-05** If the person picks a new video while in PiP, play it full screen in the existing playback activity rather than a new one. **Why:** It avoids confusion. **Kind:** usability
- **MDA-pip-06** (fact) People drag the window, tap once for controls, double-tap to toggle size, stash it at an edge, pinch to resize and swipe down to remove it. **Why:** none stated **Kind:** system-behaviour
- **MDA-pip-07** On Android 12+ set `setAutoEnterEnabled(true)` (recommended for entertainment, communication and video player apps) and provide a `sourceRectHint`. **Why:** Without auto-enter the window first shrinks into the app icon; without the hint the transition shows a black overlay. **Kind:** aesthetic **Evidence:** PF-14 agrees

## Widgets (`widgets`)
Source: https://developer.android.com/design/ui/mobile/guides/widgets

- **MDA-widgets-01** Give each widget a single primary use case, design it within the sizing guidelines, test it on multiple screens and form factors, and meet the widget quality guidelines. **Why:** none stated **Kind:** usability **vs Apple:** HIG-widgets-13 agrees

## Widget adaptation (`widgets/adapt`)
Source: https://developer.android.com/design/ui/mobile/guides/widgets/adapt

- **MDA-widgets-adapt-01** Build widgets with Glance, make them responsive, support light and dark themes and dynamic theming, and fill the grid bounds. **Why:** Widgets must look right across hosts and themes. **Kind:** system-behaviour **vs Apple:** HIG-widgets-55 agrees (light and dark)

## Widget configuration (`widgets/configuration`)
Source: https://developer.android.com/design/ui/mobile/guides/widgets/configuration

- **MDA-widgets-config-01** Ask for configuration during placement only if the widget would be empty without it or customisation is central; otherwise offer it after placement through touch and hold. **Why:** none stated **Kind:** usability **vs Apple:** HIG-widgets-26 agrees
- **MDA-widgets-config-02** Provide a configuration step when the app has several content categories (such as email folders), lead with clear feedback, mirror the in-app flow, and keep it to one or two screens. **Why:** none stated **Kind:** usability **Values:** 1-2 screens
- **MDA-widgets-config-03** Do give a clear path that ends in adding the widget (selecting a category adds it); don't create dead ends or treat the step like in-app settings (an X close was unclear about whether the widget would be added). **Why:** Ambiguity about whether the widget gets added. **Kind:** usability
- **MDA-widgets-config-04** If configuration isn't completed, don't cancel adding the widget; show a restorable empty state with onboarding or a sign-in reminder. **Why:** none stated **Kind:** usability **vs Impeccable:** IMP-harden-24 agrees (designed empty states)
- **MDA-widgets-config-05** Start from a desirable default, preview the widget while customising, and put advanced controls behind progressive disclosure. **Why:** none stated **Kind:** usability **vs Apple:** HIG-settings-01 agrees (good defaults)
- **MDA-widgets-config-06** Show popular variations directly in the picker, limited to 6-8 previews, with more behind a confirmation screen; do offer distinct use cases (steps versus streak); don't show every variation. **Why:** none stated **Kind:** usability **Values:** 6-8 variations
- **MDA-widgets-config-07** Use Material components on the configuration screen. **Why:** Consistency. **Kind:** expectation **vs Impeccable:** IMP-android-18 agrees

## Widget discovery and promotion (`widgets/discovery-promotion`)
Source: https://developer.android.com/design/ui/mobile/guides/widgets/discovery-promotion

- **MDA-widgets-discovery-01** Choose the default size carefully, setting `targetCellWidth` and `targetCellHeight` with minimums that meet the targets across devices; don't use the same default size on every form factor. **Why:** The default size is the first impression in the picker, its "shop window". **Kind:** usability
- **MDA-widgets-discovery-02** Don't publish several widgets that differ only in colour or shape; use configuration instead. **Why:** none stated **Kind:** usability
- **MDA-widgets-discovery-03** Always provide a preview accurate to the widget's size and look, including dynamic colours; don't omit it or make it inaccurate, and don't let the widget change shape or size when dropped. **Why:** Without a preview only the app icon shows. **Kind:** expectation **vs Apple:** HIG-widgets-59 agrees
- **MDA-widgets-discovery-04** Write a clear, concise description that states the value. **Why:** none stated **Kind:** usability **vs Apple:** HIG-widgets-61 agrees
- **MDA-widgets-discovery-05** Promote widgets in-app at relevant moments (after a related task or repeated use of a feature) with a subtle hint such as an icon or brief animation, never blocking primary actions. **Why:** none stated **Kind:** usability **Evidence:** NG-21 agrees (rationed tips)

## Widget layouts (`widgets/layouts`)
Source: https://developer.android.com/design/ui/mobile/guides/widgets/layouts

- **MDA-widgets-layouts-01** Choose a canonical layout for the content: text-only or text with image, a search toolbar focused on search, a toolbar with branding and the most-used tasks, lists (text and image, checklists with clear tap targets, action lists with visual on/off feedback), image or image-and-text grids, and full-bleed images (Android 17+, snap scroll); auto lists do not scroll. **Why:** none stated **Kind:** usability
- **MDA-widgets-layouts-02** When resizing a toolbar widget, hide less-used items and add new buttons at breakpoints, each at least 48 dp. **Why:** none stated **Kind:** accessibility **Values:** 48 dp **Evidence:** TT-03 agrees **vs Apple:** HIG-widgets-39 differs (asks for adequate targets with no value)
- **MDA-widgets-layouts-03** Balance list row height against text clipping. **Why:** none stated **Kind:** aesthetic

## Widget sizing (`widgets/sizing`)
Source: https://developer.android.com/design/ui/mobile/guides/widgets/sizing

- **MDA-widgets-sizing-01** Design widgets to be adaptive rather than fixed-size, defining target cell sizes for handhelds and tablets and breakpoints for layout changes and optional extra content. **Why:** Cell sizes vary between devices. **Kind:** usability **vs Apple:** HIG-widgets-19 agrees (don't simply scale up)
- **MDA-widgets-sizing-02** Fill the bounds: do stretch the container edge-to-edge in its cell; don't add custom padding around it. **Why:** Google claims misalignment is one of the primary reasons people remove widgets. **Research claim:** stated without data. **Kind:** aesthetic **vs Apple:** differs (HIG-widgets-42: 16 pt internal margins; the system frames iOS widgets)
- **MDA-widgets-sizing-03** Make non-rectangular shapes touch the grid on at least one axis, and use responsive rectangles rather than fixed squares. **Why:** Alignment with the home screen grid. **Kind:** aesthetic

## Widget style (`widgets/style`)
Source: https://developer.android.com/design/ui/mobile/guides/widgets/style

- **MDA-widgets-style-01** Use Material colour roles and tokens, with an accent hierarchy or an expressive custom theme. **Why:** For contrast and dynamic colour support. **Kind:** accessibility **vs Impeccable:** IMP-android-14 agrees
- **MDA-widgets-style-02** Use the system corner radius property for rectangular widgets. **Why:** Consistency and preventing clipping. **Kind:** system-behaviour **vs Apple:** HIG-widgets-45 agrees in kind
- **MDA-widgets-style-03** Use expressive whole-widget shapes for minimal content, and shapes to create hierarchy in complex widgets. **Why:** none stated **Kind:** aesthetic
- **MDA-widgets-style-04** Support dynamic theming (Android 12+). **Why:** Consistency across widgets, icons and wallpaper. **Kind:** aesthetic **vs Impeccable:** IMP-android-15 agrees
- **MDA-widgets-style-05** Support the dark theme. **Why:** Google says people increasingly switch to dark for battery life and eye comfort, and a widget without it looks out of place and frustrates. **Research claim:** stated without data. **Kind:** expectation **Evidence:** RT-16 conflicts (battery saving is small at typical brightness); RT-15 conflicts (eye strain did not differ by polarity) **vs Apple:** HIG-widgets-55 agrees
- **MDA-widgets-style-06** Build type hierarchy through weight, size, line height and spacing across five roles (display, headline, title, subtitle, body), using system fonts but allowing dramatic scales, and watch spacing in small text. **Why:** none stated **Kind:** aesthetic **vs Apple:** HIG-widgets-46 agrees (system font)

## Help content (`patterns/help-content`)
Source: https://developer.android.com/design/ui/mobile/guides/patterns/help-content

- **MDA-help-01** Treat Help and Feedback as secondary navigation, placed in the overflow menu, at the bottom of the navigation drawer, or in settings. **Why:** none stated **Kind:** expectation **vs Apple:** HIG-offering-help-01 related
- **MDA-help-02** Name the entries consistently: "Help" and "Send feedback" are standard, "Help Center" is acceptable; the entry may include issue reporting. **Why:** Consistent naming across apps. **Kind:** expectation **Evidence:** RT-20 agrees
- **MDA-help-03** Consider the In-App Review API to encourage reviews from the help area. **Why:** none stated **Kind:** business-policy **Evidence:** NG-19 differs (ask after engagement, through the system prompt; a help visit may follow a problem) **vs Apple:** HIG-ratings-and-reviews-03 differs (pick moments after success)
- **MDA-help-04** Put the most frequently needed help at the top, linking to the features themselves, and keep Privacy and Terms less prominent (overflow or lower down). **Why:** none stated **Kind:** usability
- **MDA-help-05** Support instructions with images, video or animation. **Why:** none stated **Kind:** usability **vs Apple:** HIG-offering-help-07 agrees

## Onboarding (`patterns/onboarding`)
Source: https://developer.android.com/design/ui/mobile/guides/patterns/onboarding

### Takeaways and steps
- **MDA-onboarding-01** Keep onboarding short: use passkeys, collect only critical information, use clear assistive language, and explain the value and the reason for each permission. **Why:** Google says onboarding is often among the most abandoned and frustrating journeys. **Research claim:** stated without a source. **Kind:** usability **Evidence:** FI-09 agrees **vs Apple:** HIG-onboarding-01 agrees
- **MDA-onboarding-02** Separate what must happen up front from what can happen in the app, and avoid friction before people reach content. **Why:** none stated **Kind:** usability **vs Apple:** HIG-onboarding-03 agrees **vs Impeccable:** IMP-onboard-02 agrees
- **MDA-onboarding-03** Show value before asking for permissions or an account. **Why:** none stated **Kind:** privacy-trust **Evidence:** FI-20 agrees **vs Apple:** HIG-managing-accounts-04 agrees
- **MDA-onboarding-04** Prefer contextual (just-in-time) onboarding, which allows priming at the moment of need, over a front-loaded welcome flow; if you front-load, show content to reduce drop-off. **Why:** Google claims contextual onboarding improves retention and that front-loading risks losing people. **Research claim:** stated without a study. **Kind:** usability **Evidence:** NG-17 agrees **vs Apple:** HIG-onboarding-05 agrees

### Registration and sign-in
- **MDA-onboarding-05** Ask for minimal information (email and password), combine steps, split long flows across screens but not one input per screen, and state password requirements clearly. **Why:** none stated **Kind:** usability **Evidence:** FI-08 agrees; FI-09 agrees
- **MDA-onboarding-06** Make sign-in fast and unobtrusive: single sign-on that combines registration and sign-in, biometrics and autofill. **Why:** SSO and passkeys build trust. **Kind:** usability **Evidence:** FI-17 agrees; FI-20 agrees **vs Apple:** HIG-managing-accounts-05 agrees

### Education and permissions
- **MDA-onboarding-07** Question whether a walkthrough is needed; prefer subtle motion cues or tooltips, and a real content preview over static slides. **Why:** none stated **Kind:** usability **Evidence:** NG-17 agrees **vs Apple:** HIG-onboarding-06 agrees **vs Impeccable:** IMP-onboard-14 agrees
- **MDA-onboarding-08** If you use a walkthrough, keep a clear, persistent skip or sign-in control, and let people skip and resume later with cached progress, saying what happens to it. **Why:** none stated **Kind:** usability **vs Impeccable:** IMP-onboard-09 and IMP-onboard-49 agree
- **MDA-onboarding-09** Prime permissions at the moment of need, not in bulk at the start: do explain why; don't request permissions you can't explain. **Why:** none stated **Kind:** privacy-trust **Evidence:** NG-16 agrees **vs Apple:** HIG-privacy-09 and HIG-privacy-10 agree
- **MDA-onboarding-10** Do use common progress patterns (steppers, pagers, indicators); don't use indicators that could be mistaken for decoration, such as an illustration that changes per step. **Why:** Google claims progress indicators reduce abandonment. **Research claim:** stated without a study. **Kind:** usability **Evidence:** PF-08 agrees **vs Impeccable:** IMP-onboard-18 agrees
- **MDA-onboarding-11** Use rich tooltips, dialogs and sheets as education components. **Why:** none stated **Kind:** expectation

### Recovery
- **MDA-onboarding-12** Design account recovery with empathy and privacy and never assume the happy path: do place "Forgot password" where it is easy to find; don't hide it; help people recover or reset usernames. **Why:** none stated **Kind:** usability
- **MDA-onboarding-13** Do state password requirements up front; don't make people guess. **Why:** none stated **Kind:** usability **Evidence:** FI-08 agrees
- **MDA-onboarding-14** Never prefill passwords during a reset, and mask sensitive input by default. **Why:** Privacy. **Kind:** privacy-trust **Evidence:** FI-13 agrees (masked by default, with a show toggle)

### Forms, layout and writing
- **MDA-onboarding-15** Group related fields (first and last name), avoid long scrolling forms, and question every field. **Why:** Backing out of a long form means re-entering data, which leads to abandonment. **Kind:** usability **Evidence:** FI-05 agrees; FI-09 agrees
- **MDA-onboarding-16** Do break onboarding into small steps; don't overwhelm people. **Why:** none stated **Kind:** usability
- **MDA-onboarding-17** On expanded layouts don't stretch buttons and inputs; set a maximum width. **Why:** none stated **Kind:** aesthetic **vs Impeccable:** IMP-adapt-native-20 agrees
- **MDA-onboarding-18** Let mobile complete a sign-in started on another device such as a TV. **Why:** Easier input. **Kind:** usability
- **MDA-onboarding-19** Use snackbars or toasts for non-intrusive confirmation. **Why:** none stated **Kind:** usability **vs Impeccable:** IMP-android-20 conflicts in part (snackbars, never toasts)
- **MDA-onboarding-20** Keep error tone helpful, never mocking, and solution-focused, especially during password recovery. **Why:** People may already be frustrated. **Kind:** usability **Evidence:** RT-21 agrees

## Passkeys (`patterns/passkeys`)
Source: https://developer.android.com/design/ui/mobile/guides/patterns/passkeys

### Principles and creation
- **MDA-passkeys-01** Use the Credential Manager API to consolidate sign-in methods and make passkeys the default. **Why:** It means not every option has to be listed. **Kind:** usability **Evidence:** FI-20 agrees **vs Apple:** HIG-managing-accounts-05 agrees
- **MDA-passkeys-02** Design around simplicity (fewest steps), transparency (what data and why) and control (optional details later). **Why:** none stated **Kind:** privacy-trust
- **MDA-passkeys-03** Introduce passkeys at account creation, during recovery, straight after a password sign-in, and in account settings. **Why:** Google claims people who failed to recover with a password may be more open to passkeys. **Research claim:** stated without data. **Kind:** usability **Values:** single-tap creation on Android 15; two taps on 14 and earlier
- **MDA-passkeys-04** Do make the passkey the primary sign-up path while still allowing sign-up without one, with the passkey kept under "Other options"; don't list every option together as the default. **Why:** none stated **Kind:** usability **vs Apple:** HIG-sign-in-with-apple-19 differs (Apple asks only that its button be no smaller than other sign-in buttons)
- **MDA-passkeys-05** Keep the prompt concise with key benefits and a learn-more link; highlight benefits before creation and use visuals (passkey icon, fingerprint, face). **Why:** Google says its research shows people value speed, simplicity and security, and claims visuals raise understanding and reduce abandonment. **Research claim:** "Our research shows", unnamed study. **Kind:** usability **vs Apple:** HIG-sign-in-with-apple-02 agrees (explain benefits)
- **MDA-passkeys-06** Use familiar language ("sign in with your screen lock": fingerprint, face or PIN) and don't over-explain. **Why:** It reduces anxiety. **Kind:** usability **Evidence:** RT-09 agrees
- **MDA-passkeys-07** Include the word "passkey" without centring it: do lead the header with benefits; don't emphasise "passkey" in the header. **Why:** none stated **Kind:** usability
- **MDA-passkeys-08** Do use the label "Create a passkey" (lowercase, with an article; "Save a passkey to [manager]"); don't use other labels. **Why:** Consistency with Credential Manager. **Kind:** expectation **Evidence:** RT-20 agrees
- **MDA-passkeys-09** Do show a confirmation after creation; don't skip it. **Why:** none stated **Kind:** usability **Evidence:** PF-04 related
- **MDA-passkeys-10** Avoid creating duplicate passkeys for the same username in the same manager. **Why:** none stated **Kind:** usability

### Sign-in
- **MDA-passkeys-11** Do route all sign-in methods through Credential Manager; don't show a separate button per method. **Why:** The system proposes the passkey and sorts by last use. **Kind:** usability **Values:** Android 13 and earlier show Google Password Manager; 14+ show all managers
- **MDA-passkeys-12** Use the wording "Sign in" (or "Sign in with a passkey" / "Sign in with a password"), never "Log in"; the verb is "Sign in" and the noun "Sign-in". **Why:** Consistency. **Kind:** expectation **vs Apple:** HIG-managing-accounts-07 conflicts in part (Apple asks to name the method on the control, e.g. "Sign In with Face ID", not a bare "Sign In")
- **MDA-passkeys-13** (fact) With one account the selector signs in immediately on Android 15; people dismiss it or choose "Sign-in options" to enter a password. **Why:** none stated **Kind:** system-behaviour

### Management
- **MDA-passkeys-14** In settings show each passkey's manager name and icon, created and last-used timestamps, and a delete action; do show the manager; don't highlight the device name. **Why:** People assume the passkey lives only on that device. **Kind:** privacy-trust
- **MDA-passkeys-15** Use only the term "delete", note that deletion may be needed in both the app and the manager, and consider re-prompting after every passkey is deleted. **Why:** none stated **Kind:** usability
- **MDA-passkeys-16** Use the filled Google passkey icon only. **Why:** Recognisability. **Kind:** brand

## Predictive back (`patterns/predictive-back`)
Source: https://developer.android.com/design/ui/mobile/guides/patterns/predictive-back

### Principles
- **MDA-predictive-back-01** Support predictive back so people preview the destination during the back gesture and decide whether to commit; opt in to back-to-home, cross-activity and cross-task animations (Material components from 1.10.0-alpha02 animate bottom sheets, side sheets and search). **Why:** Built-in animations reduce unexpected outcomes. **Kind:** system-behaviour **Evidence:** NG-09 agrees **vs Apple:** HIG-gestures-07 agrees (feedback that predicts the outcome); HIG-gestures-14 differs (iOS Back is an in-app toolbar button with an edge swipe) **vs Impeccable:** IMP-android-07 agrees
- **MDA-predictive-back-02** Respect gesture insets; don't put touch or drag targets beneath them. **Why:** The system back gesture takes priority. **Kind:** system-behaviour **Evidence:** NG-10 agrees

### Full-screen surfaces
- **MDA-predictive-back-03** Scale the inner area down during the gesture and, past the commit threshold, swap contents with a fade through, using the (.1, .1, 0, 1) interpolator. **Why:** To match SystemUI. **Kind:** system-behaviour **Values:** exit scale 100% to 90%; enter scale 110% to 100%; exit fade to 0% by 35% progress; enter fade starts at 35%
- **MDA-predictive-back-04** On cancel, restore swiftly and undo any state changes. **Why:** none stated **Kind:** usability **vs Apple:** HIG-motion-07 agrees (let people cancel motion)

### Shared elements and custom transitions
- **MDA-predictive-back-05** Let the surface detach and follow the finger, but never suggest dismissal in the gesture's direction; only the system dismisses the app window, and the app keeps a pre-commit state. **Why:** none stated **Kind:** system-behaviour
- **MDA-predictive-back-06** Use a subtle overshoot to absorb spring tension in shared-element back transitions (detail to list). **Why:** none stated **Kind:** aesthetic **Evidence:** PF-22 agrees (a bounce ban is taste) **vs Impeccable:** IMP-detect-10, IMP-quieter-27 and IMP-animate-15 conflict (bounce, elastic and spring easing banned or flagged)
- **MDA-predictive-back-07** Use the default specs: 5% margin each side, x shift of ((screen width / 20) − 8) dp (56 dp at 1280), 90% scale, 8 dp edge gap, y shift of ((available height / 20) − 8) dp never past the 8 dp margin, and no more than 50% scale-down if the surface goes off screen. **Why:** Defaults are recommended for consistency; custom is allowed. **Kind:** expectation **Values:** 90%; 8 dp; 5%; 50%
- **MDA-predictive-back-08** Don't apply raw linear gesture progress; pass it through a decelerate curve (STANDARD_DECELERATE, PathInterpolator(0,0,0,1)). **Why:** So movement shows early in the gesture. **Kind:** usability **Evidence:** PF-04 agrees
- **MDA-predictive-back-09** On release past the threshold, run a confirming animation (absorbing a fling by first moving towards the maximum preview, scaled to fling strength); on release before it, return to the original state. **Why:** none stated **Kind:** usability

## Settings (`patterns/settings`)
Source: https://developer.android.com/design/ui/mobile/guides/patterns/settings

### What belongs in settings
- **MDA-settings-01** Respect system settings first (the app may need none), and include only infrequent preferences; put frequent actions in context. **Why:** none stated **Kind:** usability **vs Apple:** HIG-settings-02 and HIG-settings-07 agree
- **MDA-settings-02** Save preferences, and keep version and licence information out of settings. **Why:** none stated **Kind:** usability
- **MDA-settings-03** Avoid putting account management in settings. **Why:** none stated **Kind:** usability **vs Apple:** HIG-settings-06 conflicts (account options belong in the app's settings area)
- **MDA-settings-04** Don't replicate device settings or override system themes unless extending them. **Why:** System settings can be accessibility needs. **Kind:** accessibility **Evidence:** AX-22 agrees **vs Apple:** HIG-settings-05 agrees
- **MDA-settings-05** Choose defaults that most people would pick: neutral, low risk, lighter on battery and data, and interrupting only when important. **Why:** none stated **Kind:** usability **vs Apple:** HIG-settings-01 agrees
- **MDA-settings-06** Offer a Quick Settings tile for frequent tasks, and put frequent contextual preferences next to their feature (captions in the player). **Why:** none stated **Kind:** usability
- **MDA-settings-07** Filters are contextual and are not settings. **Why:** none stated **Kind:** expectation

### Access
- **MDA-settings-08** Keep settings out of top-level navigation unless crucial; place them in secondary locations, after every item except Help and Feedback in a drawer or app bar menu, and call them "Settings", not "Options" or "Preferences". **Why:** Consistency across apps. **Kind:** expectation **Evidence:** RT-20 agrees
- **MDA-settings-09** Settings may be combined with Account, but keep them reachable when signed out, and be cautious about reaching settings through a profile icon. **Why:** none stated **Kind:** usability

### Structure and controls
- **MDA-settings-10** Give each item a name as the primary label, status as secondary text, and icons only to clarify or show status. **Why:** none stated **Kind:** usability
- **MDA-settings-11** Open on an overview of the most important settings with their values; put account, about, help and feedback on separate screens; group small sets under headings; group 15 or more settings into subscreens; add search for deep hierarchies; make each label match its subscreen title. **Why:** none stated **Kind:** usability **Values:** 15 or more settings → subscreen
- **MDA-settings-12** Use a switch subscreen for an individual switch with a long description; place a dependent setting below its parent with an explanation, let a parent switch disable its children, and explain system dependencies with a link. **Why:** none stated **Kind:** usability
- **MDA-settings-13** Use a switch or checkbox (not a radio button) for a single on/off choice, radio buttons in a dialog or child screen for multiple choice (never for booleans or fewer than two choices), and a slider for ranges or imprecise values. **Why:** none stated **Kind:** expectation **vs Apple:** HIG-toggles-01 agrees
- **MDA-settings-14** On large screens use list-detail (overview as list, subscreens as detail); don't stretch single-pane items; set a maximum width or add content. **Why:** none stated **Kind:** aesthetic **vs Impeccable:** IMP-adapt-native-20 agrees

### Writing
- **MDA-settings-15** Write brief, meaningful labels that can wrap, with the most important text first. **Why:** none stated **Kind:** usability **Evidence:** RT-10 agrees; RT-09 agrees
- **MDA-settings-16** Use neutral rather than negative terms ("Block", not "Don't" or "Never") and impersonal labels ("Notifications", not "Notify me"); use second person if needed, never first person. **Why:** none stated **Kind:** usability **Evidence:** RT-21 related
- **MDA-settings-17** Be direct, use familiar acronyms only, explain unfamiliar settings, avoid generic verbs (Set, Change, Edit, Manage), don't repeat section-title words, and avoid jargon. **Why:** none stated **Kind:** usability **Evidence:** RT-20 agrees
- **MDA-settings-18** Add supporting text only when needed, show status rather than describing it, and move long explanations to a second screen. **Why:** none stated **Kind:** usability **Evidence:** RT-09 agrees

## Color (`styles/color`)
Source: https://developer.android.com/design/ui/mobile/guides/styles/color

### Takeaways
- **MDA-color-01** Check contrast and avoid similar tones next to each other; avoid relying on red/green distinctions. **Why:** Red/green is inaccessible for some colour blindness. **Kind:** accessibility **Evidence:** AX-01 agrees; AX-05 agrees **vs Apple:** HIG-accessibility-15 agrees
- **MDA-color-02** Stick to a palette and repeat colour patterns with consistent semantics. **Why:** Too many semantic colours confuse and too many decorative colours overwhelm. **Kind:** usability **vs Apple:** HIG-color-03 agrees
- **MDA-color-03** Build light and dark schemes, ideally with contrast themes too. **Why:** none stated **Kind:** accessibility **Evidence:** AX-22 agrees **vs Apple:** HIG-color-04 agrees
- **MDA-color-04** Use colour tokens and roles (on-primary, not on-blue) rather than hard-coded values; container/on-container pairs give accessible contrast. **Why:** Roles carry accessible pairings. **Kind:** system-behaviour **vs Apple:** HIG-color-13 agrees **vs Impeccable:** IMP-android-14 agrees
- **MDA-color-05** Avoid mixing many colour sources in one view, including pulling dynamic colour from several content pieces. **Why:** none stated **Kind:** aesthetic

### Colour system
- **MDA-color-06** (fact) HCT defines hue (0-360), chroma (up to about 120) and tone; the same tone can be inaccessible in some contexts, and some hues have limits (yellow has low chroma at dark tones). Google links its "Science of Color & Design" article. **Why:** none stated **Kind:** accessibility **Research claim:** links a Google design article on the colour science; no study.
- **MDA-color-07** (fact) A source colour yields five key colours and tonal palettes; a manually chosen key colour's tone may not match its role. Accent groups have 4-8 tones. **Why:** none stated **Kind:** system-behaviour
- **MDA-color-08** Support dynamic colour (Android 12+, from wallpaper or content) and strongly consider a static fallback scheme. **Why:** Otherwise the baseline purple scheme is used. **Kind:** brand **vs Impeccable:** IMP-android-15 agrees
- **MDA-color-09** (fact) Colour varies with device calibration and perception. **Why:** none stated **Kind:** aesthetic

### Applying colour
- **MDA-color-10** Use accents mindfully. **Why:** Google claims the eye is drawn to vibrant colours and cool vibrant colours read as foreground. **Research claim:** stated without a source. **Kind:** aesthetic
- **MDA-color-11** Give primary to crucial calls to action and FABs; the primary can be the brand colour, or an interactive colour with the brand used sparingly; use a vibrant primary for prominent actions, since a muted FAB blends in. **Why:** Emphasis. **Kind:** usability **vs Apple:** HIG-color-16 agrees in direction
- **MDA-color-12** Don't use only base roles; use containers and outline too. **Why:** Base roles alone look oversaturated. **Kind:** aesthetic
- **MDA-color-13** Keep semantic colours consistent (Google contrasts red and purple for errors and membership), and harmonise custom colours. **Why:** Consistency of meaning. **Kind:** usability **vs Apple:** HIG-color-03 agrees
- **MDA-color-14** Let surfaces carry most of the colour and use tonal surfaces for depth. **Why:** Google claims the eye needs space to relax; tonal surfaces aid depth and contrast. **Research claim:** stated without a source. **Kind:** aesthetic **vs Impeccable:** IMP-android-17 agrees
- **MDA-color-15** Test for colour blindness and remember that opacity and weight change perception; meet the contrast grades for text and non-text. **Why:** none stated **Kind:** accessibility **Evidence:** AX-01 agrees
- **MDA-color-16** Never use colour as the only affordance for an action; add a button, weight or icon. **Why:** none stated **Kind:** accessibility **Evidence:** AX-05 agrees **vs Apple:** HIG-color-10 agrees

## Themes (`styles/themes`)
Source: https://developer.android.com/design/ui/mobile/guides/styles/themes

- **MDA-themes-01** Adopt system preferences (light or dark, dynamic colour, contrast), provide a custom fallback theme, consider type settings, and check text and surface contrast. **Why:** none stated **Kind:** accessibility **Evidence:** AX-22 agrees **vs Apple:** HIG-dark-mode-01 agrees
- **MDA-themes-02** Support a dark theme. **Why:** Google says it improves legibility in sun or low light, reduces eye strain, saves battery, and is "often the most requested" app feature. **Research claim:** stated without sources. **Kind:** expectation **Evidence:** RT-15 conflicts (no measured eye-strain difference by polarity); RT-16 conflicts (battery saving is a myth at typical brightness, about 3-9%) **vs Impeccable:** IMP-android-16 agrees
- **MDA-themes-03** Reflect the system setting, but it is "a good idea" to add in-app controls for more granular theme changes. **Why:** none stated **Kind:** usability **vs Apple:** HIG-dark-mode-02 conflicts (no app-specific appearance setting) **vs Impeccable:** IMP-picks-03 agrees (follow the system with an explicit override)
- **MDA-themes-04** Don't lock the app to the light theme; handle WebView dark support, knowing Android can force dark or you can build a custom dark theme. **Why:** Accessibility and personalisation. **Kind:** accessibility **vs Apple:** HIG-dark-mode-06 related
- **MDA-themes-05** Use sp so the user's font settings carry into the app. **Why:** Font settings are system preferences. **Kind:** accessibility **Evidence:** AX-06 agrees **vs Impeccable:** IMP-android-13 agrees
- **MDA-themes-06** Draw content colour from one primary content source and keep one primary theme source; be cautious with several. **Why:** Theme hierarchy. **Kind:** aesthetic
- **MDA-themes-07** Test fully custom themes for contrast and legibility, check type legibility per role, and remember manufacturers apply their own themes; the baseline theme is purple with Roboto. **Why:** none stated **Kind:** accessibility
- **MDA-themes-08** Use corner shape to set character (round feels soft and fun, cut feels serious). **Why:** none stated **Kind:** brand
- **MDA-themes-09** Pick one Material icon style (Filled, Outlined, Sharp, Rounded, Two Tone) and use it throughout. **Why:** Consistency. **Kind:** aesthetic **vs Impeccable:** IMP-audit-native-30 and IMP-operate-17 agree

## Haptics design principles (`haptics-principles`)
Source: https://developer.android.com/develop/ui/views/haptics/haptics-principles

- **MDA-haptics-01** Use haptics sparingly: less is more. **Why:** Too much vibration annoys, numbs hands, distracts and leads people to turn haptics off. **Kind:** usability **Evidence:** PF-21 agrees **vs Apple:** HIG-playing-haptics-07 agrees
- **MDA-haptics-02** Use haptics to notify (call, message, meeting), confirm a state change (button, unlock, fingerprint, camera) or delight (scrolling, slider snap, sync with animation). **Why:** none stated **Kind:** usability **vs Apple:** HIG-playing-haptics-11 agrees in kind
- **MDA-haptics-03** Favour clear haptics, crisp and discrete like a mechanical action, using HapticFeedbackConstants first, then VibrationEffect predefined effects and Composition primitives. **Why:** Consistency, accessibility and platform fallback. **Kind:** system-behaviour **vs Apple:** HIG-playing-haptics-02 agrees (system patterns)
- **MDA-haptics-04** Plan a fallback for rich haptics. **Why:** They need wide-band actuators or sequenced primitives, which few devices support. **Kind:** system-behaviour
- **MDA-haptics-05** Given a choice between buzzy haptics and none for touch feedback, choose none; buzzy is acceptable only as a fallback for attention events such as calls. **Why:** Buzzy haptics are noisy with after-ring. **Kind:** usability **Evidence:** PF-15 agrees
- **MDA-haptics-06** Match strength to frequency and importance: very subtle for frequent events (scroll, text handles), stronger for important ones (refresh, submit), and ramp strength towards a target (ticks while dragging, snapping). **Why:** none stated **Kind:** usability **Evidence:** PF-21 agrees **vs Apple:** HIG-playing-haptics-05 agrees
- **MDA-haptics-07** Stay consistent within the app and with the system (time pickers, keyboards). **Why:** Consistency associates meaning. **Kind:** expectation **vs Apple:** HIG-playing-haptics-03 agrees
- **MDA-haptics-08** Co-design haptics with visuals and audio. **Why:** Out-of-sync haptics are unsettling and may seem broken. **Kind:** usability **Evidence:** AX-26 related **vs Apple:** HIG-playing-haptics-04 agrees
- **MDA-haptics-09** Avoid legacy one-shot vibrations (createOneShot, vibrate(long)). **Why:** They ring. **Kind:** system-behaviour
- **MDA-haptics-10** Keep a key click to 10-20 ms. **Why:** An actuator may ring for 20-50 ms after a 20 ms input. **Kind:** usability **Values:** 10-20 ms; 20-50 ms ring **Evidence:** PF-15 agrees

## Cross-check

- Pages extracted: 34 (36 files read; 2 skipped)
- Entries: 355
- Entries with a stated reason: 189 (166 say "none stated")
- Entries citing research (a **Research claim:** field): 13, of which 1 names a source (WHO and World Bank 2011)

### Conflicts
- MDA-themes-03 vs HIG-dark-mode-02: Google suggests in-app theme controls; Apple says not to offer an app-specific appearance setting.
- MDA-settings-03 vs HIG-settings-06: Google says avoid account management in settings; Apple puts account options in the app's settings area.
- MDA-notifications-17 vs HIG-privacy-13 / HIG-privacy-14: Google lets a dismissed priming screen suppress the system dialog; Apple's pre-alert screen has one button and always leads to the system alert (Apple's scope lists hardware permissions, not notifications).
- MDA-adapt-layout-03 vs HIG-layout-11 / HIG-launching-10: Google says never lock to portrait; Apple accepts single-orientation apps (in part).
- MDA-postures-01 vs HIG-layout-11: same portrait-lock disagreement (in part).
- MDA-passkeys-12 vs HIG-managing-accounts-07: Google's plain "Sign in" versus Apple's naming the method on the control (in part).
- MDA-accessibility-03 vs IMP-typeset-18: 12 sp body floor versus Impeccable's 16 sp ordinary body floor (in part).
- MDA-predictive-back-06 vs IMP-detect-10 / IMP-quieter-27 / IMP-animate-15: Google recommends a subtle overshoot; Impeccable bans or flags bounce and spring easing (PF-22 treats the ban as taste).
- MDA-onboarding-19 vs IMP-android-20: Google allows toasts for confirmation; Impeccable says snackbars, never toasts (in part).
- MDA-themes-02 vs RT-16: Google cites battery saving for dark theme; the evidence grades this a myth at typical brightness.
- MDA-themes-02 vs RT-15: Google cites reduced eye strain; measured eye strain did not differ by polarity.
- MDA-widgets-style-05 vs RT-16 / RT-15: same battery and eye-comfort claims for dark widgets.

### Notable "differs" (platform conventions, not conflicts)
- MDA-accessibility-16 vs HIG-accessibility-27: 48 dp versus 44 pt targets.
- MDA-accessibility-03 vs HIG-accessibility-09: 12 sp versus 11 pt minimum text.
- MDA-translate-designs-13 vs HIG-gestures-14: Up arrow plus system Back versus an in-app Back button.
- MDA-translate-designs-16 vs HIG-sheets-03: icon dismissal versus Cancel/Done text.
- MDA-notifications-05 / MDA-notifications-06 vs HIG-notifications-28 / HIG-notifications-23: text actions, up to three, versus icon actions, up to four.
- MDA-grids-and-units-04 / MDA-images-07 vs HIG-images-01: density buckets versus @2x/@3x.
- MDA-widgets-sizing-02 vs HIG-widgets-42: no custom widget padding versus 16 pt margins.
- MDA-edge-to-edge-12 vs HIG-tab-bars-11: persistent navigation bar versus a minimising tab bar.
- MDA-layout-nav-08 vs HIG-tab-bars-14: rail on large screens versus a top tab bar or sidebar on iPad.
- MDA-passkeys-04 vs HIG-sign-in-with-apple-19: one consolidated sign-in versus equal-size per-method buttons.
- MDA-help-03 vs NG-19 / HIG-ratings-and-reviews-03: review prompts from the help area versus after a success (tension).
- MDA-pip-01 vs HIG-multitasking-03: PiP keeps playing versus pausing in other multitasking contexts.

### Where Google gestures at research
- MDA-accessibility-01: WHO and World Bank World report on disability (2011), named and linked; "15%" is glossed as "one in six".
- MDA-passkeys-05: "Our research shows" people value speed, simplicity and security; unnamed study.
- MDA-color-06: links Google's "Science of Color & Design" article; no study.
- Effect claims with no source: MDA-notifications-16 (opted-in notifications more useful), MDA-onboarding-01 (onboarding among the most abandoned journeys), MDA-onboarding-04 (contextual onboarding helps retention), MDA-onboarding-10 (steppers reduce abandonment), MDA-passkeys-03 (failed-recovery users adopt passkeys), MDA-passkeys-05 (visuals reduce abandonment), MDA-widgets-sizing-02 (misalignment drives widget removal), MDA-themes-02 and MDA-widgets-style-05 (dark theme saves battery and eye strain, most requested), MDA-color-10 (vibrant and cool colours read as foreground), MDA-color-14 (the eye needs space to relax), MDA-layout-nav-01 (existing mental models).

## Skipped

- home.md (https://developer.android.com/design/ui/mobile): landing page linking to the guides; its only claim (accessibility helps 15% of people) is covered by MDA-accessibility-01.
- guides__home-screen__widgets.md: duplicate of the widgets overview (`widgets`), extracted once.
- Widget adaptation page: car, Android Auto and large-display glanceability content (out of scope); only the mobile rules were kept.
- Onboarding: cross-device handoff detail for TV, Wear OS and AI glasses (except the mobile step).
- Notifications: Wear OS mirroring detail.
- Adapt layout and layout patterns: desktop windowing and external monitor detail beyond the general rule in MDA-adapt-layout-17.
- Glossary definitions with no design rule (activity, intent, fragment and similar).
- Material components overview: descriptive component catalogue beyond MDA-material-overview-01 and -02.
- Code samples, Compose snippets and API tables (widget layout code table, predictive back code, notification category table summarised in MDA-notifications-29).
- Pure anatomy diagrams and token tables with no rule.
