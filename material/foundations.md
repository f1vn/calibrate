# Material Design guidance: foundations

Paraphrased extraction of every phone-, tablet- and foldable-relevant guideline, do/don't caption and design-relevant number, with Google's stated reason, from 34 Material 3 pages (the home page, the Styles, Components and Develop hubs and their four platform pages, and every Foundations page: accessibility, usability, designing, content design and writing, customization, design tokens, glossary, interaction, layout, and the mobile-relevant parts of the desktop, watches and XR pages), taken from m3.material.io content version 2026-12-17_12-20-16 as downloaded on 2026-12-19. Two further pages (the Foundations hub and XR components) and the spatial-only parts of the desktop, watches and XR pages were checked and skipped (see "Skipped"). Every research claim Google makes on these pages is recorded under **Research claim:**.

## Material Design home (`home`)
Source: https://m3.material.io/

### M3 Expressive
- **MD-home-01** Treat M3 Expressive (vibrant colour, motion, adaptive components, flexible typography, contrasting shapes) as "emotion-driven UX" meant to make products more usable and engaging. **Why:** Google says it builds "more usable and engaging products". **Kind:** brand **Research claim:** a usability benefit is asserted with no study named or linked here; the Usability page attributes M3 Expressive to eye-tracking and focus-group research (MD-usability-16).
- **MD-home-02** Material supplies a set of 35 decorative shapes with built-in shape-morph motion. **Why:** none stated (offered for decorative elements). **Kind:** aesthetic **Values:** 35 shapes
- **MD-home-03** The M3 Expressive motion system is driven by tokens, for customisable transitions. **Why:** Google calls it easier to implement. **Kind:** system-behaviour

## Styles hub (`styles`)
Source: https://m3.material.io/styles

### Styles
- **MD-styles-01** Customise the look of a UI through the Material theme (colour, elevation, icons, motion, shape, typography) rather than per screen. **Why:** Styles are what give a UI its distinct look and feel. **Kind:** brand **vs Impeccable:** IMP-android-02 agrees (brand through Material theming)
- **MD-styles-02** Use colour both to express style and to communicate meaning; dynamic color puts personal colour preferences and individual needs first. **Why:** none stated beyond the description. **Kind:** brand
- **MD-styles-03** Give every surface and component an elevation value (distance along the z-axis). **Why:** none stated. **Kind:** system-behaviour
- **MD-styles-04** Use Material Symbols, variable icon fonts in seven weights across three styles. **Why:** none stated. **Kind:** aesthetic **Values:** 7 weights; 3 styles **vs Impeccable:** IMP-audit-native-30 agrees (one icon family, not mixed sets)
- **MD-styles-05** Use the shape scale to set container corner roundness, from square to fully circular. **Why:** none stated. **Kind:** aesthetic

## Components hub (`components`)
Source: https://m3.material.io/components

### Choosing components by purpose
- **MD-components-01** Use a navigation bar on smaller devices, a navigation rail on mid-sized devices and a navigation drawer on larger devices to switch between views. **Why:** none stated on the hub. **Kind:** expectation **Evidence:** NG-03 agrees (persistent bar for top-level destinations) **vs Apple:** HIG-layout-17 agrees (tab bar can become a sidebar as size changes) **vs Impeccable:** IMP-android-06 agrees
- **MD-components-02** Use loading indicators for short waits and progress indicators to show the real-time status of a process. **Why:** none stated. **Kind:** expectation **Evidence:** PF-08 related (show progress during longer waits)
- **MD-components-03** Use bottom sheets for secondary content anchored to the bottom of the screen and side sheets for secondary content anchored to the side. **Why:** none stated. **Kind:** expectation
- **MD-components-04** Use snackbars for short updates about app processes at the bottom of the screen. **Why:** none stated. **Kind:** expectation **vs Impeccable:** IMP-android-20 agrees
- **MD-components-05** Use a FAB or extended FAB for the primary action; the glossary defines the FAB as the most important action on a screen, placed within reach. **Why:** It puts key actions "within reach". **Kind:** usability **vs Impeccable:** IMP-android-19 agrees (one FAB for one primary action)
- **MD-components-06** Use dialogs for important prompts in a user flow, and toolbars for frequently used actions relevant to the current page. **Why:** none stated. **Kind:** expectation **Evidence:** NG-22 agrees (reserve interrupting prompts for what matters) **vs Impeccable:** IMP-android-20 agrees (dialogs only for decisions that must interrupt)

## Develop hub (`develop`)
Source: https://m3.material.io/develop

### Material platforms
- **MD-develop-01** Treat Jetpack Compose as the recommended Android toolkit; it receives Material updates first. **Why:** The Compose library is built in-house. **Kind:** system-behaviour
- **MD-develop-02** Expect Android Views (MDC-Android) and Material Web to get no feature updates: both are in maintenance mode. **Why:** Stated as library status. **Kind:** system-behaviour

## Jetpack Compose (`develop/android/jetpack-compose`)
Source: https://m3.material.io/develop/android/jetpack-compose

- **MD-compose-01** Use Compose for the Expressive components (stable) and the M3 Expressive motion theming system; Wear OS and Android XR have their own Material guidance. **Why:** none stated. **Kind:** system-behaviour

## Android Views (`develop/android/mdc-android`)
Source: https://m3.material.io/develop/android/mdc-android

- **MD-mdc-01** Plan to migrate from Views to Compose: Material Views 1.14 is the final stable release and only critical fixes follow. **Why:** Material Android is Compose-first. **Kind:** system-behaviour **Values:** 1.14 final stable release

## Flutter (`develop/flutter`)
Source: https://m3.material.io/develop/flutter

- **MD-flutter-01** Do not design Expressive components into a Flutter app: Flutter supports the original M3 components, not M3 Expressive. **Why:** Library availability. **Kind:** system-behaviour

## Web (`develop/web`)
Source: https://m3.material.io/develop/web

- **MD-web-01** Do not expect M3 Expressive on the web, and expect Angular Material to differ from these guidelines. **Why:** Material Web is in maintenance mode and Expressive is not implemented; the Angular implementation "may differ". **Kind:** system-behaviour

## Accessibility overview (`foundations/overview`)
Source: https://m3.material.io/foundations/overview

### Principles
- **MD-a11y-01** Treat accessibility as a default design value and build on the accessibility standards in Material components. **Why:** Anticipating a wide range of experiences and disabilities upfront "prevents costly redesigns", reduces tech and design debt and saves resources. **Kind:** accessibility **vs Apple:** HIG-accessibility-01 agrees (design for accessibility from the outset)
- **MD-a11y-02** Design for low vision, blindness, hearing, cognitive and motor impairments, and situational disabilities such as a broken arm. **Why:** Understanding accessibility can enhance usability for all users. **Kind:** accessibility **vs Apple:** HIG-inclusion-26 agrees (temporary and situational disability)
- **MD-a11y-03** Honour individuals: include customisable features in the default experience and support preferences that change over time. **Why:** Universal defaults "rarely meet everyone's needs", and a person's needs change across a day, a year or a life. **Kind:** accessibility **vs Apple:** HIG-accessibility-04 agrees (adaptable interface, personal settings)
- **MD-a11y-04** Learn before, not after: research the needs of people with a wide range of abilities before defining solutions, and treat unanticipated outcomes as material for learning. **Why:** Research can open new ways of thinking, reduce biases and find creative ways to provide access. **Kind:** accessibility **vs Apple:** HIG-inclusion-02 agrees (iterative, examine assumptions)
- **MD-a11y-05** Treat WCAG minimums as a starting point and as creative opportunities, not just constraints. **Why:** Features that began as responses to access needs (dark mode, text-to-speech, speech-to-text) came from problem-solving within constraints, and treating requirements as opportunities "has been shown" to lead to solutions that serve many. **Kind:** accessibility **Research claim:** "has been shown" with no study named or linked. **Evidence:** AX-21 related (WCAG applied to apps as guidance)

### Assistive technology
- **MD-a11y-06** Support the common assistive technologies: keyboards, D-pads and trackballs (linear navigation), screen readers such as TalkBack and braille displays, and switch input (Switch Access). **Why:** They let people with disabilities live more independently. **Kind:** accessibility **Evidence:** AX-23 agrees (every function through non-touch inputs) **vs Apple:** HIG-accessibility-33 agrees (test with VoiceOver, Switch Control, Full Keyboard Access)
- **MD-a11y-07** Extend an icon's target area beyond its visible bounds. **Why:** The expanded perimeter makes the action more accessible. **Kind:** accessibility **Evidence:** TT-05 agrees (enlarge the hit area)
- **MD-a11y-08** Label content (alt text for icons, headings) so screen-reader and text-only experiences work. **Why:** Screen readers read visible and hidden content aloud. **Kind:** accessibility **Evidence:** AX-04 agrees; AX-08 agrees (screen-reader users navigate by headings)

## Building for all (`foundations/building-for-all`)
Source: https://m3.material.io/foundations/building-for-all

### User needs
- **MD-building-01** Work with communities, organisations, experts and researchers to understand experiences your team cannot represent. **Why:** Including often-overlooked perspectives "leads to building more helpful products for everyone". **Kind:** usability **vs Apple:** HIG-inclusion-03 agrees
- **MD-building-02** Keep the dimensions of experience in mind in research, design, testing and marketing: age, culture, disability, education and literacy, ethnicity, gender, geography, physical attributes, race, religion, sexual orientation, socioeconomic status and technology proficiency. **Why:** It ensures a variety of lived experiences, shows whom to collaborate with, and expands product benefits. **Kind:** usability **Values:** 13 dimensions (an evolving list) **vs Apple:** HIG-inclusion-03 agrees

### Co-design
- **MD-building-03** Co-design with the people who use the product, engaging community members and experts early and often throughout development. **Why:** It supports innovation and goes beyond traditional research; building with everyone is ongoing. **Kind:** usability **vs Apple:** HIG-design-principles-28 agrees (iterate and test in real settings)
- **MD-building-04** Validate assumptions with research across a broad range of people, include overlooked communities in ongoing testing, and let their feedback shape priorities, functionality and messaging. **Why:** To validate assumptions and find new opportunities. **Kind:** usability
- **MD-building-05** Ask what risks and harms excluding overlooked communities would cause, and for ML or AI features mitigate bias. **Why:** none stated beyond the question of potential harms. **Kind:** privacy-trust

## Usability (`foundations/usability`)
Source: https://m3.material.io/foundations/usability

### Overview and definitions
- **MD-usability-01** Emphasise key actions with a strong visual hierarchy, avoid overwhelming people with visual information, and test and iterate. **Why:** These tactics guide people through the experience and make products intuitive. **Kind:** usability **vs Apple:** HIG-design-principles-26 agrees (hierarchy) **vs Impeccable:** IMP-rubric-26 agrees (one primary element, the rest muted)
- **MD-usability-02** Judge usability by the Nielsen Norman Group's five aspects: efficiency, errors (fewer mistakes, easy recovery), learnability, memorability and satisfaction. **Why:** none stated beyond the attribution. **Kind:** usability **Research claim:** the definition is attributed to the Nielsen Norman Group by name; no article is linked or cited.
- **MD-usability-03** Distinguish usability (intuitive and easy for everyone) from accessibility (perceivable, operable, understandable and robust for people with disabilities and assistive-technology users), and design for both. **Why:** none stated. **Kind:** none

### Usability design tactics
- **MD-usability-04** Do not combine every tactic at once: first build hierarchy with colour, size, spacing, placement and containment, then add special emphasis (illustration, scale, shape, shape morph) to celebrate success or progress. **Why:** An effective combination makes a product understandable, learnable and memorable, helps people see what to do next and minimises distraction. **Kind:** usability
- **MD-usability-05** Use eye-catching primary and secondary colours, and contrasting hues (purple and green) rather than similar ones, to emphasise key actions, always within accessibility guidelines. **Why:** Contrast creates hierarchy; Material's dynamic colour roles produce palettes with proper emphasis and accessible contrast. **Kind:** usability **Evidence:** AX-01 agrees (contrast minimums still apply) **vs Apple:** HIG-color-16 agrees (colour the primary action's background; do not colour many controls)
- **MD-usability-06** Group related elements in subtle containers and break content into sections with containment, spacing and headings. **Why:** Grouped content is easier to understand. **Kind:** usability **vs Apple:** HIG-layout-05 agrees **vs Impeccable:** IMP-rubric-08 agrees
- **MD-usability-07** Use motion sparingly, to emphasise key moments or unique experiences. **Why:** Motion "can be distracting". **Kind:** usability **vs Apple:** HIG-motion-02 agrees (purposeful motion only) **vs Impeccable:** IMP-floor-14 agrees (one motion moment)
- **MD-usability-08** Use shape to add emphasis, guide focus, differentiate containers, buttons and animations, signal interaction and set tone; use shape morph to show interaction states (selected, tap, swipe, scroll, release, long press) and actions in progress. **Why:** none stated beyond the listed functions. **Kind:** aesthetic **Values:** 35-shape library
- **MD-usability-09** Make the most important action or main call to action the largest element on screen. **Why:** Google says larger sizes for key actions "dramatically" increase usability and efficiency, and that users are more satisfied, make fewer errors and find products more learnable. **Kind:** usability **Research claim:** stated as an outcome with no study, data or link on the page (it is presumably part of the M3 Expressive research in MD-usability-16, but the page does not say so). **Evidence:** TT-01 broader (target size strongly affects touch accuracy; the satisfaction and learnability claims are not covered) **vs Impeccable:** IMP-rubric-26 agrees
- **MD-usability-10** Use type to separate levels of information: the largest, most legible text can signal the primary action, smaller text secondary or tertiary actions, and the same style groups similar content. **Why:** Type can separate hierarchies of information. **Kind:** usability **vs Apple:** HIG-typography-05 agrees **vs Impeccable:** IMP-typeset-16 agrees

### Design based on primary goals
- **MD-usability-11** Identify primary, secondary and tertiary goals from product needs and user satisfaction, give primary goals the strongest emphasis and keep the others discoverable. **Why:** Primary goals are the tasks needed to use the product successfully. **Kind:** usability **vs Apple:** HIG-design-principles-10 agrees (prioritise the most important features)
- **MD-usability-12** Aim for one primary task per page, using empty space to focus attention. **Why:** It guides people to the primary goal. **Kind:** usability **vs Apple:** HIG-design-principles-24 agrees **vs Impeccable:** IMP-rubric-06 agrees (single focus)
- **MD-usability-13** Make core actions recognisable and easy to reach, for example large buttons for the most frequent actions. **Why:** none stated beyond guiding people to the goal. **Kind:** usability **Evidence:** TT-11 agrees (frequent actions within reach)
- **MD-usability-14** Do not use too many expressive tactics at the same time, and keep the experience harmonious and easy to understand. **Why:** Too many tactics "can be distracting". **Kind:** usability **vs Apple:** HIG-design-principles-32 agrees (delight must not obstruct the task)
- **MD-usability-15** Test, iterate and gather feedback early and often from a range of users and contexts. **Why:** It validates design choices and minimises errors; user testing shows how people perceive and use the product. **Kind:** usability **vs Apple:** HIG-design-principles-28 agrees

### Applying M3 Expressive (the Aura example)
- **MD-usability-16** Google presents its conceptual Aura app as built from "the eye tracking and focus group research that played a key role in the creation of M3 Expressive", in which participants spotted key UI elements up to four times faster in M3 Expressive designs than in other designs. **Why:** Stated as the research basis for the tactics. **Kind:** usability **Values:** up to 4x faster **Research claim:** eye-tracking and focus-group research; no study, sample, comparison designs, task or link is given on the page. No matching entry in the evidence base.
- **MD-usability-17** Make the primary button extra large, high-contrast and placed low, as the final element of the vertical flow. **Why:** Easy to reach when holding a phone, and it naturally guides the eye down without competing with other content. **Kind:** usability **Evidence:** TT-11 agrees (lower screen within thumb reach) **vs Apple:** HIG-designing-for-ios-08 agrees (controls in the middle or bottom) **vs Impeccable:** IMP-rubric-105 agrees
- **MD-usability-18** Give supporting actions (settings) secondary colour and subtle containers, and the least important content (a daily message) the least emphasis even if it uses large containment and type. **Why:** They support the goal but are not required. **Kind:** usability
- **MD-usability-19** Separate the primary button from the other content with generous spacing, and give it larger label text. **Why:** It emphasises the primary action. **Kind:** usability
- **MD-usability-20** Use the primary colour role for the main button on a soft background. **Why:** The high contrast makes the button "easy to find and remember". **Kind:** usability
- **MD-usability-21** During a focused hero task, hide the navigation bar and keep pause and stop controls at the bottom, spaced away from the hero element and less prominent than it. **Why:** It keeps attention on the task while controls stay easy to reach. **Kind:** usability **Evidence:** NG-01 narrower (a temporary hide during a focused task, not navigation hidden behind a menu)
- **MD-usability-22** Animate a guiding hero element with Material spring motion tokens. **Why:** The motion guides the pace of the task. **Kind:** aesthetic **Evidence:** PF-22 agrees (springs are standard platform motion) **vs Impeccable:** IMP-detect-10 conflicts (bans bounce and elastic easing; its detector flags springs); IMP-animate-15 conflicts
- **MD-usability-23** For a secondary goal (a results screen), use fewer tactics, decreasing sizes that lead the eye down to the button, and a less emphasised button than on the primary screen. **Why:** To "reduce cognitive load" because it is not the hero moment. **Kind:** usability
- **MD-usability-24** Show at-a-glance metrics as dark text on light shapes, with key numbers larger and in emphasised styles. **Why:** Strong contrast makes each metric easy to read at a glance and the important data easy to scan. **Kind:** usability **Evidence:** RT-15 agrees (dark text on light)
- **MD-usability-25** For tertiary goals use subtler tactics; group related metrics with equal vertical spacing and keep key statistics large enough to scan without dominating. **Why:** Equal spacing makes data easy to scan. **Kind:** usability
- **MD-usability-26** Group competing settings as consistently styled list items above the main action rather than letting each fight for attention. **Why:** Google says testing version 1 found the settings created "unnecessary complexity"; the grouped version keeps focus on the main action. **Kind:** usability **Research claim:** describes a redesign informed by user testing; no participants, method or data given.

### Best practices
- **MD-usability-27** Caution: do not crowd the screen with many large or equally prominent elements; use scale and placement to create one focal point. **Why:** When everything is large the hierarchy is unclear. **Kind:** usability **vs Impeccable:** IMP-rubric-26 agrees
- **MD-usability-28** Use different colour roles for actions and for data (primary for the main button, secondary and secondary container for selections and dates); do not use one role for everything. **Why:** It makes it simple for people to see what they can do. **Kind:** usability **vs Apple:** HIG-color-03 agrees (consistent colour meaning)
- **MD-usability-29** Create calm layouts: uniform shapes and sizes, space between shapes and data, no overlapping shapes, elements aligned in a consistent flow. **Why:** It makes data easy to compare and supports a focused experience. **Kind:** aesthetic
- **MD-usability-30** While a hero element animates, keep surrounding text spacing constant and do not animate other elements at the same time. **Why:** People can then focus on the guiding motion. **Kind:** usability **vs Apple:** HIG-motion-02 agrees

## Designing (accessible design) (`foundations/designing`)
Source: https://m3.material.io/foundations/designing

### Implementing accessibility
- **MD-designing-01** Use standard platform controls (and semantic HTML on the web). **Why:** They automatically carry the markup assistive technology needs, and meeting each platform's standards gives users an efficient experience. **Kind:** accessibility **vs Impeccable:** IMP-android-18 agrees (Material components, never reinvented)
- **MD-designing-02** Do use the standard platform dialog; be wary of a non-standard element (such as a banner) for a standard dialog task. **Why:** Non-standard elements need extra testing to work with assistive technology. **Kind:** accessibility
- **MD-designing-03** Include accessibility markup (focus, key behaviour) in design specs. **Why:** It is "an integral part" of spec documentation. **Kind:** accessibility

### Colour and contrast
- **MD-designing-04** Use colour and enough contrast so people can see content, interact with the right elements and understand actions. **Why:** Contrast helps people with low vision, and low contrast is hard to see in bright sunlight or at night. **Kind:** accessibility **vs Apple:** HIG-color-06 agrees (test under varied lighting)
- **MD-designing-05** Meet at least 4.5:1 for small text and 3:1 for large text (14 pt bold or 18 pt regular and up) and graphics. **Why:** W3C recommends these ratios. **Kind:** accessibility **Values:** 4.5:1; 3:1; large = 14 pt bold / 18 pt regular **Evidence:** AX-01 agrees **vs Apple:** HIG-accessibility-11 agrees; HIG-dark-mode-08 conflicts (never below 4.5:1, no large-text exception) **vs Impeccable:** IMP-floor-05 agrees
- **MD-designing-06** Disabled states do not need to meet contrast requirements. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-01 agrees (WCAG exempts inactive components)
- **MD-designing-07** Give elements clustered with others (a group of buttons) at least 3:1 contrast between each container and the background, using components that each achieve it. **Why:** People must distinguish each element in the group; the patterns are "grounded in Material's research into contrast and functional changes when elements are combined". **Kind:** accessibility **Values:** 3:1 **Research claim:** internal Material research, not named, described or linked. **Evidence:** AX-01 agrees (3:1 for UI components)
- **MD-designing-08** Standalone, prominent elements such as a FAB do not need 3:1 contrast between container and background. **Why:** Their prominence already makes them distinguishable. **Kind:** accessibility **Values:** 3:1 waived **Evidence:** AX-01 conflicts in part (WCAG 1.4.11 asks 3:1 for the visual information needed to identify a component; Material waives it for the container on prominence alone, though the icon would still need contrast)

### Structure
- **MD-designing-09** Mark what is important with several visual and textual cues (colour, shape, text, motion). **Why:** Multiple cues add clarity and help people understand where they are. **Kind:** accessibility **Evidence:** AX-05 agrees
- **MD-designing-10** Give visual feedback (labels, colours, icons) and touch feedback that show what is available. **Why:** It shows users what the UI offers. **Kind:** usability **Evidence:** PF-04 agrees (fast visual acknowledgement of touch)
- **MD-designing-11** Give navigation clear task flows with minimal steps, easy-to-locate controls and clear labels, and implement focus control for frequent tasks. **Why:** Easy navigation tells people where they are and what matters. **Kind:** usability
- **MD-designing-12** Simplify: use clearly visible elements, sufficient contrast and size, a clear hierarchy and key information that can be taken in at a glance. **Why:** Every added button, image and line of text increases complexity. **Kind:** usability **vs Apple:** HIG-designing-for-ios-06 agrees (limit onscreen controls)
- **MD-designing-13** Place important actions at the top or bottom of the screen (reachable with shortcuts) and related items of similar hierarchy next to each other. **Why:** It conveys relative importance. **Kind:** accessibility **Evidence:** TT-11 narrower (the top is hard to reach one-handed) **vs Apple:** HIG-designing-for-ios-08 differs (Apple says middle or bottom)
- **MD-designing-14** Work with developers so the code order matches the intended reading order; screen readers on mobile and web follow the top-down structure, not the visual layout. **Why:** Otherwise the screen reader will not read content in the intended order. **Kind:** accessibility **Evidence:** AX-08 agrees **vs Apple:** HIG-focus-and-selection-13 agrees (sensible focus order)
- **MD-designing-15** Make a grid of cards read in a logical order (in a 2x2 grid: top left, top right, bottom left, bottom right). **Why:** Assistive technology interprets the screen linearly. **Kind:** accessibility **vs Impeccable:** IMP-rubric-41 agrees (natural reading flow)
- **MD-designing-16** (Web) Define landmarks for the high-level structure using the eight ARIA roles (navigation, search, main, banner, complementary, contentinfo, region, form), with only one main, banner and contentinfo. **Why:** Assistive-technology users navigate by landmarks and headings, and structure conveyed visually must also exist in code. **Kind:** accessibility **Values:** 8 roles; 1 main, 1 banner, 1 contentinfo **vs Impeccable:** IMP-audit-09 agrees
- **MD-designing-17** (Web) Give landmarks that repeat (navigation, region) clear unique labels, label every region, and do not repeat the role in the label. **Why:** Labels help users tell the areas apart. **Kind:** accessibility
- **MD-designing-18** Set headings by content hierarchy, not styling: sequential H1 to H6, never skipping a level, and a single H1 for the page title. **Why:** Assistive-technology users often navigate by headings. **Kind:** accessibility **Evidence:** AX-08 agrees **vs Impeccable:** IMP-audit-09 agrees
- **MD-designing-19** Make headings correspond to meaningful titles; if they do not, change the visible titles or add an assistive-technology label; visual prominence need not match heading level. **Why:** Heading levels come from the information architecture. **Kind:** accessibility

### Target sizes
- **MD-designing-20** Make touch targets at least 48x48dp (for example a 24dp icon with padding), and consider larger targets for a wider range of users. **Why:** Helps people who cannot see the screen or have difficulty with small targets; 48dp is about 9 mm physically on any screen, within the recommended 7-10 mm. **Kind:** accessibility **Values:** 48x48dp; about 9 mm; 7-10 mm; 24dp icon; 40dp star icon **Research claim:** the physical 7-10 mm recommendation is stated with no source. **Evidence:** TT-01 agrees (9-10 mm); TT-03 agrees (48dp default); TT-16 agrees (larger for motor impairment) **vs Apple:** HIG-buttons-01 differs (44x44 pt; Material notes iOS uses 44) **vs Impeccable:** IMP-android-10 agrees; IMP-audit-native-09 agrees
- **MD-designing-21** Make pointer (mouse, stylus) targets at least 44x44dp. **Why:** none stated. **Kind:** accessibility **Values:** 44x44dp **vs Apple:** HIG-pointing-devices-17 agrees in spirit (comfortable pointer hit regions; no number)
- **MD-designing-22** Separate targets by 8dp or more in most cases. **Why:** It "promotes balanced information density and usability". **Kind:** usability **Values:** 8dp **Evidence:** TT-05 conflicts in part (the evidence that gaps reduce phone errors is weak; enlarge targets first) **vs Apple:** HIG-accessibility-28 differs (about 12 pt or 24 pt padding) **vs Impeccable:** IMP-android-10 agrees

### Flow
- **MD-designing-23** Make every goal achievable without a mouse or touchscreen, using Tab, arrow and other common keys, with ordered tab stops and reduced page complexity. **Why:** To support keyboard, screen-reader and other assistive navigation. **Kind:** accessibility **Evidence:** AX-23 agrees **vs Apple:** HIG-accessibility-34 agrees
- **MD-designing-24** Use the default tab order (code order, generally left to right and top to bottom) and component-defined key traversal unless a journey needs tailoring. **Why:** It avoids extra work. **Kind:** accessibility **vs Apple:** HIG-focus-and-selection-03 agrees (rely on system focus behaviour)
- **MD-designing-25** Group use cases into primary and secondary journeys and let their priority set the priority of flows. **Why:** none stated. **Kind:** usability
- **MD-designing-26** Define initial focus on each screen (on the element serving the most common goal, such as a search field) and within complex components such as cards and dialogs. **Why:** Focus matters most when an element is activated or context changes. **Kind:** accessibility
- **MD-designing-27** When a dialog opens, put focus in it (on a specific control); when it closes or is cancelled, return focus to the element that opened it. **Why:** Context changes need managed focus. **Kind:** accessibility **vs Impeccable:** IMP-harden-34 agrees (focus management in modals)
- **MD-designing-28** Use Tab (Shift+Tab to reverse) between interactive elements, arrow keys within components and Enter to activate; for unusual layouts group elements as one tab stop with arrow keys inside. **Why:** These are the expected key roles. **Kind:** expectation **vs Apple:** HIG-focus-and-selection-13 agrees (focus groups)
- **MD-designing-29** Make keyboard shortcuts use two or more keys, document all custom shortcuts, and if a shortcut uses a single key let people remap it to include a non-printable key (most preferred), make it work only when a relevant component is focused (preferred) or turn it off (temporary only). **Why:** It stops speech users triggering several shortcuts at once and keyboard-only users triggering unwanted actions. **Kind:** accessibility **Values:** 2+ keys **vs Apple:** HIG-keyboards-12 differs (Command as main modifier; no single-key rule)

### Labelling elements
- **MD-designing-30** Label icon buttons without enough text, interactive images, visual cues (progress bars, error handling), meaningful icons such as status icons, and meaningful images. **Why:** Labels reduce confusion for people using assistive technology. **Kind:** accessibility **Evidence:** AX-04 agrees **vs Apple:** HIG-icons-10 agrees **vs Impeccable:** IMP-audit-07 agrees
- **MD-designing-31** Add context labels to generic links ("Learn more") and to generic buttons that repeat on a page ("Save"). **Why:** The visible text lacks context. **Kind:** accessibility **vs Apple:** HIG-writing-11 agrees (no "Click here")
- **MD-designing-32** Do not add labels to non-interactive text or to buttons whose text is sufficient ("Download image"). **Why:** The screen reader reads them automatically. **Kind:** accessibility
- **MD-designing-33** Never put the role or element type in a label ("Got it button", "Microphone"). **Why:** The role is added automatically, so the screen reader would repeat it ("Got it button button"). **Kind:** accessibility
- **MD-designing-34** Write labels that concisely describe purpose, content and behaviour, pairing task and input method where useful ("Voice search"), not appearance ("magnifying glass"). **Why:** The text-based experience should be as usable as the visual one. **Kind:** accessibility **vs Apple:** HIG-charts-25 agrees (describe what something represents, not how it looks) **vs Impeccable:** IMP-clarify-38 agrees
- **MD-designing-35** Mark decorative icons and images that add nothing for a visually impaired user as decorative so they are hidden. **Why:** They do not enhance the experience. **Kind:** accessibility **vs Impeccable:** IMP-clarify-37 agrees (empty alt for decoration)
- **MD-designing-36** Assign a role to every interactive element (ARIA on the web, component type on mobile), including elements that look alike but behave differently. **Why:** Roles tell assistive-technology users how to interact and what will happen. **Kind:** accessibility **vs Impeccable:** IMP-audit-07 agrees

## Content design overview (`foundations/content-design/overview`)
Source: https://m3.material.io/foundations/content-design/overview

- **MD-content-01** Write UI text that anyone can understand, following Associated Press style unless noted otherwise. **Why:** none stated. **Kind:** none **vs Apple:** HIG-writing-05 agrees (plain language for everyone)

## Alt text (`foundations/content-design/alt-text`)
Source: https://m3.material.io/foundations/content-design/alt-text

### How to write alt text
- **MD-alttext-01** Write alt text for informative images and never leave an automatically generated file name as alt text. **Why:** Alt text tells people what they need to know if they cannot see the image, and also shows when an image fails to load. **Kind:** accessibility **Evidence:** AX-04 agrees **vs Impeccable:** IMP-audit-10 agrees
- **MD-alttext-02** Treat an image as decorative if removing it loses no information: give it no alt text or caption and mark it with a null alt attribute. **Why:** It hides the image from screen-reader users. **Kind:** accessibility **vs Impeccable:** IMP-clarify-37 agrees
- **MD-alttext-03** Describe the meaning and context of the image, not its details (in a shopping app, the item for sale). **Why:** The primary purpose is usability for all, with search optimisation secondary. **Kind:** accessibility
- **MD-alttext-04** Keep alt text to about 140 characters. **Why:** Longer text "may be cut off by some screen readers". **Kind:** accessibility **Values:** 140 characters (the Writing page says 125, MD-writing-05)
- **MD-alttext-05** Do not begin alt text with "image of". **Why:** Screen readers already announce "image", so people would hear "image, image of". **Kind:** accessibility

### Context and nearby text
- **MD-alttext-06** Base alt text on the adjacent text (body, captions, headlines), do not repeat the caption, and keep word choice consistent with it (not "antique" in one and "vintage" in the other). **Why:** Repeating the caption makes people hear the same text twice. **Kind:** accessibility
- **MD-alttext-07** Change alt text for the same image according to where it appears, and use it to reinforce the caption's idea. **Why:** Alt text is subjective and should support the goals and style of its context. **Kind:** accessibility
- **MD-alttext-08** Write captions that help sighted and screen-reader users alike by supporting, not duplicating, the image. **Why:** A good caption also makes alt text easier to write. **Kind:** accessibility

### Types of imagery
- **MD-alttext-09** Name the image type (chart, infographic, map, screenshot, headshot, diagram) only occasionally, with caution. **Why:** It sometimes benefits users. **Kind:** accessibility
- **MD-alttext-10** For charts, summarise the purpose and key takeaways rather than copying every data point, using "Summary of [data type] + [reason for showing the chart]", and link to the source data. **Why:** Alt text matters most for visualisations; people need the information to use the chart. **Kind:** accessibility **Evidence:** AX-25 agrees in part (overview of purpose) **vs Apple:** HIG-charts-21 agrees (summaries where the aim is an overall impression)
- **MD-alttext-11** For editorial charts, state the main takeaway and the metrics that confirm it, reusing body text, labels and chart text. **Why:** The takeaway is the chart's purpose. **Kind:** accessibility
- **MD-alttext-12** For analysis charts, describe the general structure and point to ways to explore (a data link); do not summarise them. **Why:** To avoid introducing unintentional bias where there are many possible takeaways. **Kind:** accessibility
- **MD-alttext-13** Consider interactive charts instead of static images for complex visualisations, with tooltips for data points. **Why:** It improves the screen-reader experience. **Kind:** accessibility **vs Apple:** HIG-charts-11 agrees
- **MD-alttext-14** Give alt text to animation or GIFs whose information is not elsewhere on screen, summarising the action like a title rather than every motion detail; long-form video uses video description instead. **Why:** Such motion is informative. **Kind:** accessibility **vs Apple:** HIG-accessibility-22 agrees (audio descriptions for video)

## Global writing (`foundations/content-design/global-writing`)
Source: https://m3.material.io/foundations/content-design/global-writing

- **MD-globalwriting-01** Write inclusively and for localisation, even for text that will not be translated. **Why:** It makes writing easier to read, understand and translate. **Kind:** usability **vs Apple:** HIG-writing-05 agrees
- **MD-globalwriting-02** Use global examples (holidays, not Christmas), and explain unavoidable local references (locations, names, currencies, temperatures, date formats, internet and cable providers) in message descriptions for translators. **Why:** Local references do not always make sense to global audiences; translators can substitute a local example. **Kind:** usability **vs Apple:** HIG-inclusion-20 agrees (familiar, relatable settings)
- **MD-globalwriting-03** Write short, simple sentences and use bullets or headed sections. **Why:** Other languages average 1.5 times the length of English, so short text may be long after translation. **Kind:** usability **Values:** 1.5x average expansion **Research claim:** the average is stated without a source. **Evidence:** RT-09 agrees (concise copy) **vs Impeccable:** IMP-harden-11 conflicts (budgets 30-40% extra space, below Material's average)
- **MD-globalwriting-04** Avoid abbreviations and spell words out (common time abbreviations are fine); if you use one, explain it in the message description. **Why:** Abbreviations translate badly and confuse out of context. **Kind:** usability **vs Apple:** HIG-charts-24 agrees
- **MD-globalwriting-05** Repeat or clarify the noun instead of a vague pronoun such as "it" ("Couldn't move photo"). **Why:** Translators work with small unconnected strings, and many languages gender their nouns. **Kind:** usability
- **MD-globalwriting-06** Do not start a sentence with "this" or "that" unless the noun follows immediately. **Why:** An unclear noun makes the sentence harder to translate. **Kind:** usability
- **MD-globalwriting-07** Avoid idioms and colloquialisms; if you use one, explain its purpose for translators; plain everyday words can still be expressive when paired with imagery. **Why:** They confuse people and are hard to localise. **Kind:** usability **vs Apple:** HIG-inclusion-10 agrees
- **MD-globalwriting-08** Avoid "Please", "Sorry" and "Thank you", especially in error messages; "please" is acceptable when asking someone to do something inconvenient. **Why:** none stated beyond grouping polite expressions with idioms that can confuse. **Kind:** none **vs Apple:** HIG-writing-24 agrees (no "oops" interjections in errors)
- **MD-globalwriting-09** Reduce technical jargon; keep descriptions simple and sometimes literal. **Why:** Technical terms do not always translate, and confusing language obscures what people are doing. **Kind:** usability **vs Apple:** HIG-inclusion-09 agrees **vs Impeccable:** IMP-rubric-25 agrees
- **MD-globalwriting-10** Do not use a word in both its noun and verb senses ("filter", "change", "traffic") in one string, and give context for ambiguous words such as "Home". **Why:** Ambiguity leads to inaccurate translation. **Kind:** usability

## Notification writing (`foundations/content-design/notifications`)
Source: https://m3.material.io/foundations/content-design/notifications

- **MD-notifwriting-01** Make notifications about the user, not the product; precise, timely, actionable, contextual and relevant; easy to opt out of; and never unsolicited ads. **Why:** Notifications should help people see what they need at the right time. **Kind:** privacy-trust **vs Apple:** HIG-managing-notifications-13 agrees (no marketing without consent); HIG-notifications-04 agrees
- **MD-notifwriting-02** Put the most important information first, at the front of sentences. **Why:** People "skim rather than read, often in an F shape", and the end may be overlooked or truncated. **Kind:** usability **Research claim:** the F-shaped skimming pattern is asserted without citation (it comes from Nielsen Norman Group eye tracking, see RT-10). **Evidence:** RT-10 agrees (front-load) **vs Apple:** HIG-notifications-12 agrees
- **MD-notifwriting-03** Do not waste characters on app names, niceties or unimportant information. **Why:** Space is limited. **Kind:** usability **vs Apple:** HIG-notifications-18 agrees
- **MD-notifwriting-04** Make the next action clear with concise, specific, actionable CTAs, adding what motivates people if you know it. **Why:** So people know what they can do. **Kind:** usability **Evidence:** RT-20 agrees (specific verbs) **vs Apple:** HIG-notifications-24 agrees
- **MD-notifwriting-05** Send notifications only to the people who will benefit, using segments, in-app behaviour and personal information; be specific, not generic. **Why:** The broader the audience and message, the greater the risk of irrelevance. **Kind:** usability
- **MD-notifwriting-06** Avoid dynamic text in notifications; put it in the body, and if it must be in the title pair it with no more than one other word and prepare a backup that fits. **Why:** Dynamic text often breaks character limits, especially when translated, and a truncated headline does not expand even in expandable notifications. **Kind:** usability **Values:** no more than 1 additional word
- **MD-notifwriting-07** Keep the title under 29 characters, the collapsed body under 40, the expanded body under 80 (built on the collapsed body), and use 1-2 buttons of 1-2 words. **Why:** To prevent truncation on smaller devices, even though later Android versions allow more. **Kind:** usability **Values:** title <29; collapsed body <40; expanded body <80; 1-2 buttons of 1-2 words **vs Apple:** HIG-notifications-16 differs (Apple: do not truncate yourself; no character limits)
- **MD-notifwriting-08** Use SMS only for important or urgent messages, under 160 characters for Latin languages and 134 for non-Latin, and tell translators the limit. **Why:** Longer SMS splits into several messages and costs more. **Kind:** business-policy **Values:** <160 Latin; <134 non-Latin
- **MD-notifwriting-09** Use emoji sparingly, to enhance rather than replace words; prefer face and hand-gesture emoji to generic ones. **Why:** Many emoji do not translate or are not universally understood; "experiments show" face and hand-gesture emoji perform better because they tell a better story. **Kind:** usability **Research claim:** unnamed experiments; no method, metric or link. **vs Impeccable:** IMP-floor-36 agrees (emoji must not stand in for icons or words)
- **MD-notifwriting-10** Never use emoji to accentuate bad news or add negative emotion. **Why:** It is unclear whether the emoji sympathises or projects feelings; "in experiments" there was a strong negative reaction to negative emoji such as frowning, anguished and weary faces; Gen Z also invents new meanings. **Kind:** usability **Research claim:** unnamed experiments; the Gen Z claim has no source.
- **MD-notifwriting-11** Do not overdo delight: prefer straightforward, useful messages and no jokes. **Why:** What seems funny may not come across that way; when competing for attention, be useful; carefully tested polish better supports the brand. **Kind:** usability **vs Apple:** HIG-inclusion-11 agrees (care with humour) **vs Impeccable:** IMP-clarify-23 agrees; IMP-delight-16 agrees
- **MD-notifwriting-12** Name the day of the week instead of "today", "tomorrow" or "tonight", except in notifications that auto-dismiss at a set time. **Why:** "About 20% of users" do not see notifications on the day they are sent. **Kind:** usability **Values:** about 20% **Research claim:** the 20% figure is given with no source or data.
- **MD-notifwriting-13** Do not let notifications or emails about onboarding fire during onboarding, or interrupt an important moment. **Why:** They interrupt the flow. **Kind:** usability
- **MD-notifwriting-14** Do not name the product again in the content. **Why:** The OS already shows the app's name or logo. **Kind:** system-behaviour **vs Apple:** HIG-notifications-18 agrees
- **MD-notifwriting-15** Offer opt-out (and opt-in) in context, saying clearly what the person gains or loses. **Why:** Otherwise people must dig through settings and may get frustrated. **Kind:** usability **vs Apple:** HIG-managing-notifications-16 broader (Apple requires an in-app notification settings screen)

## Style guide (`foundations/content-design/style-guide`)
Source: https://m3.material.io/foundations/content-design/style-guide

### UX writing best practices
- **MD-styleguide-01** State the consequences of an action in neutral, direct language, including how to undo it; do not use alarming or condescending warnings, misrepresent consequences or steer the decision (the Don't is "Are you sure you want to move to trash?"). **Why:** Focus on what the function does. **Kind:** usability **Evidence:** RT-21 agrees (plain, serious tone for deletion) **vs Apple:** HIG-alerts-08 agrees **vs Impeccable:** IMP-clarify-11 agrees (name object and consequence)
- **MD-styleguide-02** Use specific titles and headings, and headings and subheads to group and prioritise. **Why:** People scan, and clear organisation helps hurried users avoid mistakes and unintended actions. **Kind:** usability **Evidence:** RT-09 agrees
- **MD-styleguide-03** Use sentence case for all text, including titles, headings, labels, menu items, navigation, app bars and buttons; capitalise only product and branded terms. **Why:** none stated. **Kind:** none **Evidence:** RT-20 agrees (one consistent style) **vs Apple:** HIG-writing-13 differs (Apple lets each element type choose, such as title case for alerts); HIG-notifications-25 differs (title-case action buttons)
- **MD-styleguide-04** Spell words out where possible and avoid Latin abbreviations (e.g., etc.); when an abbreviation is appropriate, format it correctly (AM, PM). **Why:** Short forms are hard for people to understand and for screen readers to read. **Kind:** accessibility **vs Apple:** HIG-charts-24 agrees

### Word choice
- **MD-styleguide-05** Address people as "you" and "your". **Why:** It makes the UI feel as if it is talking to them; impersonal text sounds robotic. **Kind:** usability **vs Apple:** HIG-inclusion-07 agrees
- **MD-styleguide-06** Do not mix "me/my" with "you/your" in the same context. **Why:** Both forms of address together cause confusion. **Kind:** usability **vs Apple:** HIG-writing-15 agrees
- **MD-styleguide-07** Use "I" and "we" with caution when writing for a large company; rewrite without "we" where possible. **Why:** First person on behalf of Google can seem robotic, disconcerting or jarring, even when it refers to real staff. **Kind:** usability **vs Apple:** HIG-writing-16 agrees (avoid "we"); HIG-inclusion-08 differs (Apple would reserve "we" for the company)
- **MD-styleguide-08** Use the first person ("I agree to the terms of service") in legal agreements and acknowledgements. **Why:** It emphasises ownership when people make impactful decisions. **Kind:** privacy-trust

### Grammar and punctuation
- **MD-styleguide-09** Leave out the full stop on single sentences in labels, tooltips, bulleted lists, dialog body text and hyperlinks; use full stops with multiple or long sentences. **Why:** It helps readers scan. **Kind:** usability **vs Apple:** HIG-notifications-15 differs (complete, punctuated sentences in notification body); HIG-alerts-09 differs (a complete-sentence alert title takes ending punctuation)
- **MD-styleguide-10** Use contractions, keeping "do not" for emphasis when caution is needed. **Why:** Contractions make sentences easier to understand and scan; uncontracted phrases feel stiff. **Kind:** usability
- **MD-styleguide-11** Use the serial comma (except before an ampersand) and put commas inside quotation marks. **Why:** none stated. **Kind:** none
- **MD-styleguide-12** Use commas in numbers from 1,000 to 1 million but not in addresses, radio frequencies or years; for a sense of volume above a million, round and abbreviate as "M". **Why:** none stated. **Kind:** none **Values:** 1,000 to 1 million; "23M"
- **MD-styleguide-13** Do not put colons in headings for lists; use a colon before a list in body text. **Why:** none stated. **Kind:** none
- **MD-styleguide-14** Use exclamation points sparingly, for greetings and real accomplishments, not for empty states or common tasks. **Why:** They can read as shouting or overly friendly. **Kind:** usability **vs Impeccable:** IMP-delight-06 agrees (no celebration for an ordinary action)
- **MD-styleguide-15** Use ellipses only for actions in progress or incomplete text, with no space before them, and omit them from menu items or buttons that open a dialog or start a process. **Why:** none stated (truncation ellipses are usually automatic). **Kind:** none **vs Apple:** HIG-menus-05 conflicts (append an ellipsis when the action needs more information in another view)
- **MD-styleguide-16** Use parentheses to define terms or acronyms or cite a source, not for asides. **Why:** Putting needed information in the sentence aids scanning and comprehension. **Kind:** usability
- **MD-styleguide-17** Use "&" only in headlines, column and table headers, navigation labels and buttons where space is short; spell out "and" in sentences, before the last item of a list and in email subject lines. **Why:** Spelling out "and" improves readability and scanning. **Kind:** usability
- **MD-styleguide-18** Avoid em dashes; use an en dash without spaces for ranges (9 AM–Noon). **Why:** Dashes interrupt a sentence and fragment the experience. **Kind:** usability
- **MD-styleguide-19** Hyphenate compound adjectives case by case and some noun phrases, never verb phrases, and never put spaces around hyphens; follow AP style when unsure. **Why:** Hyphens bind closely related words. **Kind:** none
- **MD-styleguide-20** Use bold, not italics, for emphasis; italicise at most a single word or a title, never a sentence. **Why:** Italics "typically aren't easy to read". **Kind:** usability
- **MD-styleguide-21** Never use blocks of capitals; use sentence case for all product text. **Why:** Caps blocks are "not accessible". **Kind:** accessibility **Evidence:** RT-14 conflicts in part (capitals are legible for short labels; only continuous text in capitals reads slower) **vs Impeccable:** IMP-detect-51 agrees on avoiding caps passages

## Writing and text (`foundations/writing`)
Source: https://m3.material.io/foundations/writing

### Accessibility text
- **MD-writing-01** Write for screen readers (TalkBack, VoiceOver, JAWS), which read visible text, controls and alternative text aloud. **Why:** Screen readers read both visible and non-visible text. **Kind:** accessibility
- **MD-writing-02** Present key information about an image in the text in and around it. **Why:** It makes the image more accessible. **Kind:** accessibility
- **MD-writing-03** Use captions to explain how an image relates to the content. **Why:** Sighted and screen-reader users both rely on captions. **Kind:** accessibility
- **MD-writing-04** Take care not to embed essential information as text in images; if you do, put it in the alt text. **Why:** Screen readers cannot read embedded text. **Kind:** accessibility
- **MD-writing-05** Write alt text as a short informative phrase of up to 125 characters, without "image of" or "picture of", including targeted keywords. **Why:** It translates the visual UI into text, appears when images fail to load, and keywords help search optimisation. **Kind:** accessibility **Values:** up to 125 characters (the Alt text page says 140, MD-alttext-04)
- **MD-writing-06** Give essential text and visuals in informative images 3:1 (large text) or 4.5:1 (small text) contrast; decorative elements need not comply. **Why:** Decorative elements relay no information. **Kind:** accessibility **Values:** 3:1; 4.5:1 **Evidence:** AX-01 agrees

### Text truncation
- **MD-writing-07** Never lose content, understandability or functionality when people enlarge text, add text spacing or switch to a longer language (some exceptions for non-Latin scripts). **Why:** Information must always be available. **Kind:** accessibility **Evidence:** AX-06 agrees **vs Apple:** HIG-typography-27 agrees
- **MD-writing-08** Wrap critical text, and if it still does not fit, give a way to see more; never cut text off without one. **Why:** Wrapping keeps text understandable. **Kind:** accessibility **vs Apple:** HIG-typography-28 agrees
- **MD-writing-09** Use flexible containers that resize to their content, and do not set text limits that leave available space unused. **Why:** none stated beyond fitting content. **Kind:** accessibility **vs Apple:** HIG-layout-12 agrees **vs Impeccable:** IMP-harden-10 agrees
- **MD-writing-10** Truncate with an ellipsis only when the full text is available through a tooltip or link (such as a linked card that expands). **Why:** An ellipsis with no way to see the text is not accessible, and even this option adds difficulty for some people. **Kind:** accessibility **vs Impeccable:** IMP-harden-05 conflicts in part (offers plain CSS ellipsis and line clamps with no access route)

### Text resizing
- **MD-writing-11** Support at least a 200% text increase. **Why:** People with low vision, or who prefer large text, must be able to scale text. **Kind:** accessibility **Values:** 200% **Evidence:** AX-06 agrees **vs Apple:** HIG-accessibility-08 agrees **vs Impeccable:** IMP-harden-09 agrees
- **MD-writing-12** When text scales, scale text size and line height proportionally but keep padding and spacing inside components at 1x (for example 8dp top and bottom and 24dp side padding on a button). **Why:** none stated beyond describing standard behaviour. **Kind:** system-behaviour **Values:** 8dp vertical; 24dp horizontal; 1x, 1.3x, 2x examples
- **MD-writing-13** Where the OS does not control text size, offer multipliers such as 1.5x and 2x and compute size as default size times scale (14 pt becomes 28 pt at 2x). **Why:** Multipliers are more feasible to implement, even if they give decimals. **Kind:** accessibility **Values:** 1.5x; 2x
- **MD-writing-14** Do not resize components that contain no text (icon buttons, progress indicators, checkboxes, radio buttons) when text is resized. **Why:** Text resizing does not affect them. **Kind:** system-behaviour **vs Apple:** HIG-typography-26 conflicts (enlarge meaningful interface icons as font size grows); HIG-accessibility-08 conflicts in part (enlarge text "or icons")
- **MD-writing-15** Design so large type helps people focus on one decision at a time. **Why:** Google says people who use large type enlarge text to read more easily, to limit interruptions and focus on one task, and to avoid sensory overload; small dense text can overwhelm. **Kind:** accessibility **Research claim:** user motivations are asserted without a source.
- **MD-writing-16** Prevent clipping, overlap, unresponsive text and unwanted truncation by enlarging containers and letting text reflow so the eye can follow from line to line. **Why:** These are the common text-resizing issues. **Kind:** accessibility **Evidence:** AX-06 agrees (recurring failure types)
- **MD-writing-17** Reflow long components at large text sizes, stacking side-by-side buttons vertically. **Why:** They no longer fit the width. **Kind:** accessibility **vs Apple:** HIG-layout-12 agrees; HIG-typography-30 agrees
- **MD-writing-18** If enlarged text does not fit, let content scroll, preferably vertically, and never require scrolling in both directions. **Why:** People should be asked to scroll in one direction only. **Kind:** accessibility
- **MD-writing-19** In top app bars, navigation bars, navigation rails and fixed tabs, keep text at 1x and show the enlarged label in a touch-and-hold tooltip. **Why:** These components have strict space and character limits, and it keeps space for content. **Kind:** accessibility **Evidence:** AX-06 conflicts in part (bar labels do not scale at all; the enlarged text is only on demand)

## Customizing Material (`foundations/customization`)
Source: https://m3.material.io/foundations/customization

- **MD-custom-01** Enable dynamic color so the app keeps its defining brand colours while giving users control over the styles that matter to them. **Why:** It honours the settings people choose and makes personal devices feel personal. **Kind:** brand **vs Impeccable:** IMP-android-15 agrees
- **MD-custom-02** Build a custom theme on the M3 colour system that user-generated schemes can map to, with a fallback scheme for people who do not enable dynamic color. **Why:** The app then respects device and app-level settings and always has a scheme. **Kind:** system-behaviour **vs Impeccable:** IMP-audit-native-22 agrees (flag Dynamic Color without a static fallback)
- **MD-custom-03** Rely on the colour system to handle accessible contrast, legibility, interaction states and component structure, including for custom components. **Why:** It makes these adjustments automatically. **Kind:** accessibility **Evidence:** AX-01 related (contrast still to be checked)
- **MD-custom-04** Consider applying dynamic color selectively alongside the brand scheme, for example on a profile or account screen. **Why:** It adds individuality to a personal space in the app. **Kind:** brand
- **MD-custom-05** Map brand colours to source colours: input one primary brand colour (optionally a second and third, or a full brand palette) and let the tool generate complementary tones. **Why:** It aligns app colours with dynamic color's roles and logic. **Kind:** brand **Values:** 1 to 3 input colours
- **MD-custom-06** Assign colours to roles across the five groups (primary, secondary, tertiary, neutral, neutral variant), each input generating a tonal palette for roles such as primary, on-primary and primary container. **Why:** Roles map colours to component elements by purpose. **Kind:** system-behaviour **Values:** 5 colour groups **vs Impeccable:** IMP-android-14 agrees (colour roles, not raw hex)

## Design tokens (`foundations/design-tokens`)
Source: https://m3.material.io/foundations/design-tokens

- **MD-tokens-01** Use design tokens instead of hard-coded values. **Why:** They give a single source of truth, propagate style changes consistently, and give designers and engineers a shared language that reduces handoff confusion. **Kind:** system-behaviour **vs Apple:** HIG-color-13 agrees (do not hard-code colour values) **vs Impeccable:** IMP-audit-native-20 agrees
- **MD-tokens-02** Name each token for how or where it is used, and keep the name when its value changes. **Why:** Designs and code referencing the same token stay in sync even when the hex value changes. **Kind:** system-behaviour **vs Impeccable:** IMP-typeset-17 agrees (name by purpose, not value)
- **MD-tokens-03** Use three token classes: reference (all options), system (theme decisions, pointing to reference tokens) and component (pointing to system or reference tokens, not hard values), with a token for any choice shared by components of similar intent. **Why:** Teams can update decisions globally or for one component. **Kind:** system-behaviour
- **MD-tokens-04** Use token contexts (dark theme, form factor, dense layout, right-to-left) to switch values, for example a high-contrast palette or a TV-legible type scale. **Why:** Tokens make systematic theme and context changes possible. **Kind:** accessibility
- **MD-tokens-05** Adopt tokens for new products, redesigns, multi-product systems and dynamic color; they help less for an app with hard-coded values unlikely to change in the next year or two, or one with no design system. **Why:** That is where tokens pay off. **Kind:** none **Values:** 1-2 years
- **MD-tokens-06** Apply token-backed styles in mock-ups rather than setting colours and type by hand. **Why:** Developers then understand and apply the design choices correctly. **Kind:** system-behaviour

## Material A-Z glossary (`foundations/glossary`)
Source: https://m3.material.io/foundations/glossary

- **MD-glossary-01** A tone difference of 40 guarantees a contrast ratio of at least 3:1, and 50 guarantees at least 4.5:1. **Why:** Stated as a property of the HCT colour space. **Kind:** accessibility **Values:** tone difference 40 = 3:1; 50 = 4.5:1; tonal palette of 13 tones **Evidence:** AX-01 agrees
- **MD-glossary-02** Treat dark theme as more than colour: elevation and state adjustments are integral to it. **Why:** Themes adjust several styles together for a context. **Kind:** aesthetic **vs Apple:** HIG-dark-mode-06 agrees (not an inversion) **vs Impeccable:** IMP-android-16 agrees
- **MD-glossary-03** Expect tooltips to show on hover, focus or tap, and the toolbar to hold navigation and key actions at the bottom of mobile screens. **Why:** Definitions. **Kind:** system-behaviour

## Gestures (`foundations/interaction/gestures`)
Source: https://m3.material.io/foundations/interaction/gestures

- **MD-gestures-01** Make UI elements respond to gestures in real time. **Why:** none stated. **Kind:** usability **Evidence:** PF-03 agrees (direct-manipulation latency) **vs Apple:** HIG-gestures-06 agrees
- **MD-gestures-02** Use tap to navigate and interact (tapping a card opens it). **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-gestures-03 agrees
- **MD-gestures-03** Use double tap to zoom in and out (a photo to full screen). **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-gestures-16 agrees (standard gesture set)
- **MD-gestures-04** Use long press for additional functionality, such as selecting a list item. **Why:** none stated. **Kind:** expectation **Evidence:** NG-08 narrower (long press is unsignified; Material gives a visible shortcut only on the Selection page) **vs Apple:** HIG-collections-04 differs (touch and hold edits or opens a context menu on iOS)
- **MD-gestures-05** Use scroll and pan to slide surfaces vertically, horizontally or in any direction. **Why:** none stated. **Kind:** expectation
- **MD-gestures-06** Use horizontal swipe to switch between peer views such as tabs, and to complete actions or reveal actions on a list item. **Why:** none stated. **Kind:** expectation **Evidence:** NG-08 narrower (Material names no visible alternative to swipe actions here)
- **MD-gestures-07** On Android, support predictive back: a left or right swipe on compatible components (bottom sheet, navigation bar, navigation rail, search bar, side sheet) goes back, and the person can preview and cancel before completing. **Why:** People can decide whether to continue or stay. **Kind:** system-behaviour **Evidence:** NG-09 agrees (Back closes sheets) **vs Apple:** HIG-gestures-14 differs (leading-edge swipe plus a Back button) **vs Impeccable:** IMP-android-07 agrees
- **MD-gestures-08** Use drag to move elements and slide surfaces in and out, such as reordering a list. **Why:** none stated. **Kind:** expectation **Evidence:** AX-10 related (single-pointer alternative not mentioned here; see MD-desktop-13)
- **MD-gestures-09** Use long press then drag to pick up and move content (a calendar event). **Why:** none stated. **Kind:** expectation
- **MD-gestures-10** Use pinch to scale surfaces and move between screens (a photo to full screen). **Why:** none stated. **Kind:** expectation **Evidence:** AX-10 related (pinch needs a single-pointer alternative)
- **MD-gestures-11** Let people move fluidly between gestures, such as panning and pinching a map. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-gestures-17 agrees (simultaneous gestures)

## Inputs (`foundations/interaction/inputs`)
Source: https://m3.material.io/foundations/interaction/inputs

- **MD-inputs-01** Design for touch, keyboard and mouse together, on phones, tablets and foldables as well as larger devices. **Why:** People connect external inputs and expect them to behave in familiar, useful ways; it makes products more usable and accessible on all screen sizes. **Kind:** expectation **vs Apple:** HIG-design-principles-22 agrees; HIG-pointing-devices-04 agrees **vs Impeccable:** IMP-adapt-25 agrees
- **MD-inputs-02** Show a mouse cursor whenever an external mouse is used, whatever the device. **Why:** none stated. **Kind:** expectation
- **MD-inputs-03** Give a mouse click the same feedback as touch (such as a ripple), while treating clicks differently from touch events where the device recognises a mouse. **Why:** Expected input behaviour. **Kind:** expectation
- **MD-inputs-04** Open a context menu with additional options for the object on secondary click. **Why:** Expected input behaviour. **Kind:** expectation **vs Apple:** HIG-edit-menus-02 agrees
- **MD-inputs-05** Change visual state on hover, and show tooltips on cursor or stylus hover where applicable. **Why:** The hover state helps people discover interactive objects. **Kind:** usability
- **MD-inputs-06** Use the standard cursors: pointer by default, hand for links and linked images, resize arrows on resizable edges, I-beam over text (single click places the cursor, double click selects a word, triple click a paragraph). **Why:** The cursor communicates what an element does. **Kind:** expectation **vs Apple:** HIG-pointing-devices-10 agrees
- **MD-inputs-07** With touch, always show touch selection handles even if other inputs are connected; with mouse, trackpad or stylus, show a single-colour highlight, no touch handles, and the I-beam and right-click menu even on a touch device. **Why:** Selection should follow the input in use. **Kind:** expectation **vs Apple:** HIG-pointing-devices-09 agrees (distinguish pointer from finger where it adds value)
- **MD-inputs-08** Do not show a cursor for a stylus unless it communicates tool properties such as brush size or shape. **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-apple-pencil-and-scribble-08 agrees (hover preview of the mark)
- **MD-inputs-09** Let the mouse wheel and two-finger trackpad drag scroll the list or panel under the cursor, vertically and horizontally (including carousels). **Why:** Expected input behaviour. **Kind:** expectation
- **MD-inputs-10** In text areas, let a touch drag scroll and a mouse drag select text. **Why:** Expected input behaviour. **Kind:** expectation
- **MD-inputs-11** With a physical keyboard, support everything the virtual keyboard does and more; hide the virtual keyboard when a physical one is attached and show it when removed. **Why:** none stated. **Kind:** expectation
- **MD-inputs-12** Make Enter perform the common action (such as sending a message) and Space (or media keys) play and pause media. **Why:** People "typically expect" it. **Kind:** expectation
- **MD-inputs-13** Make Tab focus follow a logical order (usually left to right, top to bottom) and show a ring-like focus indicator. **Why:** Expected keyboard behaviour. **Kind:** accessibility **vs Apple:** HIG-focus-and-selection-02 agrees **vs Impeccable:** IMP-audit-08 agrees
- **MD-inputs-14** Make Escape dismiss modal elements (menus, dialogs, bottom sheets), remove visible focus indicators and reset focus order, and remove the text cursor without deleting typed text. **Why:** People "typically expect" it. **Kind:** expectation

## Selection (`foundations/interaction/selection`)
Source: https://m3.material.io/foundations/interaction/selection

- **MD-selection-01** Show selection with a check mark, a checkbox, a surface colour change, or a combination. **Why:** none stated. **Kind:** expectation **Evidence:** AX-05 conflicts in part (a surface colour change alone is allowed here; the States page asks for two indicators)
- **MD-selection-02** In navigation bars, drawers, rails and tabs, show the current item with an active indicator, and allow only one selected item at a time. **Why:** none stated. **Kind:** expectation **vs Impeccable:** IMP-rubric-34 agrees (show current location)
- **MD-selection-03** On touch, enter selection mode with a long press, two-finger touch or a shortcut such as tapping the avatar; tap to add items; exit by deselecting every item or using a toolbar action. **Why:** none stated. **Kind:** expectation **Evidence:** NG-08 agrees in part (the avatar shortcut gives a visible route) **vs Apple:** HIG-collections-04 differs (touch and hold edits; multi-select uses an Edit mode)
- **MD-selection-04** Let long press and drag select items in batches, unless that gesture already picks up and moves items. **Why:** One gesture cannot do both. **Kind:** usability
- **MD-selection-05** With a pointer, show checkboxes always when selection is the primary activity; otherwise reveal one on hover and show all once one item is selected. **Why:** none stated. **Kind:** expectation

## States (`foundations/interaction/states`)
Source: https://m3.material.io/foundations/interaction/states

### Overview
- **MD-states-01** Give every state two visual indicators. **Why:** To ensure accessibility. **Kind:** accessibility **Evidence:** AX-05 agrees
- **MD-states-02** Apply states consistently across components, and allow them to combine (selected plus hover). **Why:** none stated. **Kind:** usability **vs Impeccable:** IMP-floor-17 agrees (ship every state)

### State layers
- **MD-states-03** Show state with a semi-transparent state layer in the content (on) colour between container and content, only one at a time. **Why:** It is a systematic way to visualise states by opacity. **Kind:** system-behaviour
- **MD-states-04** Use fixed state-layer opacities: hover 8%, focus 10%, pressed 10%, dragged 16%. **Why:** none stated. **Kind:** system-behaviour **Values:** 8%; 10%; 10%; 16%
- **MD-states-05** Make the state layer 40dp inside a 48dp interactive target. **Why:** none stated. **Kind:** accessibility **Values:** 40dp layer; 48dp target **Evidence:** TT-05 agrees (hit area larger than the visual)

### Applying states
- **MD-states-06** Show disabled with colour change and reduced elevation; disabled states need not meet contrast requirements, and there can be any number on a screen. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-01 agrees (WCAG exemption)
- **MD-states-07** Do not disable app bars, badges, dialogs, FABs, menus, navigation, sheets, tabs or tooltips; if a FAB's action is unavailable, do not show the FAB. **Why:** none stated beyond these components not inheriting disabled states. **Kind:** expectation **vs Apple:** HIG-tab-bars-05 differs (never hide or disable tabs); HIG-menus-04 differs (dim unavailable menu items)
- **MD-states-08** Make disabled components unfocusable, undraggable and unpressable, with no hover or tap change. **Why:** none stated. **Kind:** system-behaviour
- **MD-states-09** Apply hover to action, selection and input components (and to the actionable items inside an app bar, not the whole bar), as a low-emphasis animated fade, one element at a time. **Why:** none stated. **Kind:** expectation
- **MD-states-10** Apply focus to all interactive components as a higher-emphasis overlay with a ring-like keyboard indicator, one at a time, on the items within an app bar rather than the whole bar. **Why:** The indicator tells keyboard users where they are. **Kind:** accessibility **vs Impeccable:** IMP-audit-08 agrees
- **MD-states-11** Show pressed with a high-emphasis ripple, optionally elevation, one at a time, on individual items rather than whole bars, navigation or sheets. **Why:** none stated beyond high emphasis. **Kind:** usability **Evidence:** PF-04 agrees (immediate press feedback) **vs Impeccable:** IMP-adapt-43 agrees (ripples)
- **MD-states-12** Keep the dragged state low-emphasis (overlay, optional elevation), only on cards, chips, list items and sliders, never on fixed-placement components such as app bars, one at a time. **Why:** To avoid distracting people from their task; components that need consistent placement should not move. **Kind:** usability **vs Apple:** HIG-drag-and-drop-13 agrees (translucent drag image)

## Layout overview (`foundations/layout/layout-overview`)
Source: https://m3.material.io/foundations/layout/layout-overview

- **MD-layout-01** Use layout to organise elements, signal hierarchy and draw attention to key actions; adapt to the five breakpoints; start from a canonical layout; design for both LTR and RTL; keep arrangement, sizing and spacing consistent. **Why:** It creates a functional structure. **Kind:** usability
- **MD-layout-02** Keep primary content out of the safety region reserved for system UI (status bar, gesture bar). **Why:** It is reserved for system elements. **Kind:** system-behaviour **vs Apple:** HIG-layout-20 agrees **vs Impeccable:** IMP-android-08 agrees
- **MD-layout-03** Use the layout grid to group related information in columns, apply spacing consistently, create focal points for primary actions and align bars, rails and panes. **Why:** It is the structural framework for every layout. **Kind:** usability
- **MD-layout-04** Place the app bar at the top with a description of the screen and 1-2 essential actions such as search or back. **Why:** It helps people navigate. **Kind:** expectation **Values:** 1-2 actions
- **MD-layout-05** Use rails, the perimeter space around panes, for navigation rails, toolbars, chat inputs, FABs and other primary controls; on mobile the rail region can hold a toolbar. **Why:** none stated. **Kind:** expectation
- **MD-layout-06** Put all content in panes, 1-3 per layout, adapting to the breakpoint and to language (navigation on the right in RTL). **Why:** Several panes at once can make a product more efficient and easier to use. **Kind:** usability **Values:** 1-3 panes
- **MD-layout-07** Group panes implicitly (blending with the background) or explicitly (colours or outlines), using colour for emphasis and close spacing for related content. **Why:** Implicit grouping shows relationships between panes. **Kind:** usability
- **MD-layout-08** Design adaptively, not just responsively: change structure, components and layout for people (preferences), devices (watch to XR) and usage (resizing, rotation, switching devices). **Why:** Adaptive design optimises the experience on each device instead of scaling one layout. **Kind:** usability **vs Apple:** HIG-layout-01 agrees **vs Impeccable:** IMP-adapt-02 agrees
- **MD-layout-09** Start with mobile and scale up to desktop and spatial, designing for touch, pointer and keyboard on every device. **Why:** People may use the product in a desktop environment whatever their device. **Kind:** usability **vs Impeccable:** IMP-adapt-73 agrees (mobile-first)
- **MD-layout-10** Support the mobile window modes: full screen (default), split screen (tablets, foldables) and bubbles (floating windows). **Why:** none stated. **Kind:** system-behaviour **vs Apple:** HIG-multitasking-08 agrees **vs Impeccable:** IMP-audit-native-36 agrees
- **MD-layout-11** Adapt panes with three strategies (show and hide, levitate, reflow) and three presentations (co-planar, floating, docked). **Why:** They keep the experience cohesive across breakpoints. **Kind:** usability
- **MD-layout-12** Adapt components by resizing (buttons hug content or span the container), showing and hiding (list items reveal descriptions on tablets) and presentation changes (a FAB becomes an extended FAB, a rail expands, as the window grows). **Why:** Components should suit the space. **Kind:** usability

## Breakpoints (`foundations/layout/breakpoints`)
Source: https://m3.material.io/foundations/layout/breakpoints

### Overview
- **MD-breakpoints-01** Use five width breakpoints, for Android and web: compact under 600dp (phone portrait), medium 600-839dp (tablet portrait, unfolded foldable portrait), expanded 840-1199dp (phone landscape, tablet landscape, unfolded foldable landscape, desktop), large 1200-1599dp and extra-large 1600dp and up. **Why:** Focusing on breakpoints rather than countless display states makes layouts work across devices. **Kind:** system-behaviour **Values:** 600, 840, 1200, 1600dp **vs Apple:** HIG-layout-15 differs (size classes, no dp thresholds) **vs Impeccable:** IMP-adapt-38 conflicts (320-767, 768-1023, 1024px+); IMP-adapt-74 conflicts (content-driven, typically 640, 768, 1024px)
- **MD-breakpoints-02** Design for breakpoints, not specific devices. **Why:** Available window space changes with behaviour (multi-window, unfolding), and orientation moves devices between breakpoints. **Kind:** usability **vs Apple:** HIG-layout-15 agrees (size classes, not device type) **vs Impeccable:** IMP-adapt-59 differs (prefers content-driven breakpoints)
- **MD-breakpoints-03** Use height breakpoints (compact, medium, expanded) on Android only when vertical space is unusually small or large. **Why:** Most layouts scroll vertically, so height adjustments are rarely needed. **Kind:** system-behaviour

### Designing across breakpoints
- **MD-breakpoints-04** Give each view a layout for the breakpoints relevant to your platform and users, adapting automatically. **Why:** none stated. **Kind:** usability
- **MD-breakpoints-05** Use the recommended components per breakpoint: compact, 1 pane, navigation bar or modal expanded rail, simple or full-screen dialog, bottom sheet; medium, 1 pane (or 2), navigation bar or modal expanded rail, simple dialog, menu; expanded and large, 1 or 2 panes (2 recommended), modal or standard expanded rail, simple dialog, menu; extra-large, 1-3 panes. **Why:** Different components suit the same function at different sizes. **Kind:** expectation **vs Apple:** HIG-split-views-03 agrees (split views in regular, not compact, widths) **vs Impeccable:** IMP-android-06 agrees; IMP-adapt-native-07 agrees
- **MD-breakpoints-06** Design one breakpoint first, then for the next size ask what to reveal, divide, resize, reposition and swap. **Why:** none stated. **Kind:** usability
- **MD-breakpoints-07** Reveal UI hidden at small sizes in larger layouts (rail open by default, a second pane with the selected item); extra space is not for making things bigger. **Why:** none stated. **Kind:** usability **vs Impeccable:** IMP-audit-native-33 agrees (do not scale the phone UI up)
- **MD-breakpoints-08** Use one pane at compact and medium, two at expanded and large and consider three at extra-large; use two panes at medium only for low-density content with clear actions (such as settings). **Why:** Two panes of high-density content at medium "can reduce usability". **Kind:** usability **vs Impeccable:** IMP-adapt-22 agrees (two columns on tablets)
- **MD-breakpoints-09** Use a single immersive pane for distraction-free goals such as games, films, video calls and creative work, at any size. **Why:** It focuses attention on one action or view. **Kind:** usability
- **MD-breakpoints-10** Resize cards, feeds, lists and panes as breakpoints grow, adjusting margins, orientation, text size and density. **Why:** It can highlight imagery and improve readability. **Kind:** usability
- **MD-breakpoints-11** At every breakpoint, adjust margins and type styles to keep text at 40-60 characters per line. **Why:** none stated. **Kind:** usability **Values:** 40-60 characters **Evidence:** RT-04 narrower (readers prefer about 55 characters; no evidence for this band, and very short lines read slowest) **vs Apple:** HIG-layout-19 agrees (restrict text width) **vs Impeccable:** IMP-floor-09 conflicts (65-75ch); IMP-detect-40 conflicts (65-75ch); IMP-typeset-19 conflicts in part (45-75ch)
- **MD-breakpoints-12** Reposition elements to match changing ergonomics and inputs, such as moving actions from the bottom of a compact window to the leading edge of medium and expanded ones, and keep navigation and interactive elements reachable. **Why:** Ergonomic and input needs change with device size. **Kind:** usability
- **MD-breakpoints-13** Swap only functionally equivalent components for an ergonomic or functional reason (navigation bar to rail; collapsed rail to expanded rail); never swap a button for a chip or menu, and take care between list items and cards. **Why:** The swap must serve a functional and ergonomic purpose. **Kind:** usability **vs Apple:** HIG-layout-17 agrees (same functionality, different presentation) **vs Impeccable:** IMP-adapt-56 agrees
- **MD-breakpoints-14** Use the common swaps: navigation bar to collapsed rail (medium, expanded); modal expanded rail to standard expanded rail (expanded); basic or full-screen dialog to basic dialog; bottom sheet to menu (medium and up). **Why:** none stated. **Kind:** expectation

### Compact
- **MD-breakpoints-15** At compact width, use a navigation bar or modal expanded rail close to the bottom edge, a single pane and 16dp side margins. **Why:** Navigation near the bottom is easier to reach. **Kind:** usability **Values:** 16dp margins **Evidence:** TT-11 agrees; TT-15 narrower (no data that bottom beats top) **vs Apple:** HIG-designing-for-ios-08 agrees
- **MD-breakpoints-16** Make compact layouts transition dynamically to larger ones when a foldable unfolds, a phone rotates, a tablet leaves split screen or a window is resized. **Why:** none stated. **Kind:** system-behaviour **vs Impeccable:** IMP-audit-native-37 agrees; IMP-adapt-native-10 agrees

### Medium
- **MD-breakpoints-17** At medium width, use a navigation rail with a single pane and a navigation bar with two panes; the rail may be hidden in secondary destinations if a back button still reaches the primary one. **Why:** The navigation bar lets two panes use the full width. **Kind:** usability
- **MD-breakpoints-18** At medium width, prefer a single pane; keep two panes for low-density content, each 50% wide by default with no custom widths, a drag handle able to take either to 100%, and 24dp margins and spacer. **Why:** Screen width is limited. **Kind:** usability **Values:** 50% panes; 24dp margins; 24dp spacer
- **MD-breakpoints-19** On landscape tablets and unfolded foldables, limit interactions in the top 25% of the screen and keep essential controls away from the very bottom edge, planning around inconvenient, comfortable and challenging regions. **Why:** The top quarter is likely out of reach without a change of grip, and some people, particularly with larger hands, struggle near the bottom edge. **Kind:** usability **Values:** top 25% **Evidence:** TT-11 agrees (more area out of reach on larger devices); TT-10 conflicts in part (fixed reach-zone maps are sketches; people regrip) **vs Apple:** HIG-designing-for-ipados-07 agrees

### Expanded, large and extra-large
- **MD-breakpoints-20** At expanded width, use a collapsed or expanded navigation rail, tabs inside the pane for sorting, filtering or secondary navigation, usually two panes (one for dense media), a 360dp fixed pane in fixed-and-flexible layouts, a centred spacer in split layouts, and 24dp margins and spacer. **Why:** none stated. **Kind:** usability **Values:** 360dp fixed pane; 24dp
- **MD-breakpoints-21** Use large and extra-large breakpoints mainly for laptop and desktop web, only if your platform and users need them: 412dp fixed pane, a standard side sheet (max 400dp) as an optional third pane at extra-large, never more than three panes, 24dp margins, and watch line length. **Why:** Some products do not need them. **Kind:** usability **Values:** 1200-1599dp; 1600dp+; 412dp; 400dp; 3 panes max

## Canonical layout examples (`foundations/layout/canonical-examples`)
Source: https://m3.material.io/foundations/layout/canonical-examples

- **MD-canonical-01** Start layouts from the three canonical examples (feed, list-detail, supporting pane), each defined for compact, medium and expanded. **Why:** They address common expectations for how products adapt and exist in code. **Kind:** usability
- **MD-canonical-02** Use a supporting pane layout when secondary content only makes sense in relation to the primary content (primary area about two-thirds), and list-detail for parent-child content. **Why:** none stated. **Kind:** usability **Values:** about 2/3 primary
- **MD-canonical-03** Layer a pane above content (levitate) for focused tasks such as reviewing a basket, replying to comments or creating an event. **Why:** Layering helps people focus on a specific task. **Kind:** usability
- **MD-canonical-04** In a feed, stack cards vertically at full pane width on compact, add columns as width grows, let items reflow on rotation, unfolding or multi-window, and let position set order. **Why:** Feeds suit browsing large amounts of content. **Kind:** usability
- **MD-canonical-05** In list-detail, show one view at a time on compact; at medium use one pane for dense content or deep focus and two for browsing, with a bottom navigation bar or modal rail to maximise width; use two panes at expanded and above. **Why:** none stated. **Kind:** usability **Values:** compact 0-599, medium 600-839, expanded 840+ dp
- **MD-canonical-06** Show a back button in the detail view only in single-pane layouts, and a selected state in the list only in two-pane layouts; use implicit and explicit grouping to direct focus. **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-lists-and-tables-03 agrees (persistent highlight in a navigating list); HIG-gestures-14 agrees
- **MD-canonical-07** With nothing selected, show the list in one pane and placeholder or empty content in the detail pane of two; in multi-select keep the most recently used pane visible. **Why:** none stated. **Kind:** usability
- **MD-canonical-08** When moving from one pane to two, show both with the selected item's detail; from two to one, usually show the detail with an app bar (or the list with the item selected for multi-select), and return to whichever view was shown before. **Why:** "Consistency is key". **Kind:** usability **vs Apple:** HIG-multitasking-02 agrees (save and restore context) **vs Impeccable:** IMP-rubric-106 agrees
- **MD-canonical-09** Save state between detail views, including read or unread status and scroll position, across folding and unfolding. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-multitasking-02 agrees
- **MD-canonical-10** Place the supporting pane below the focus pane (flexible width) at compact and medium, perhaps as a bottom sheet on compact, and beside it (fixed 360dp) at expanded. **Why:** A bottom sheet keeps focus on the primary pane while giving access to supporting information. **Kind:** usability **Values:** 360dp

## Grids and spacing (`foundations/layout/grids-spacing`)
Source: https://m3.material.io/foundations/layout/grids-spacing

### Grids
- **MD-grids-01** Change column count, width and spacing with breakpoints, with fewer columns on compact screens (4) and more as space grows (8 on an unfolded foldable). **Why:** Fewer columns create a focused layout; more allow a richer one. **Kind:** usability **Values:** 4 columns compact; 8 columns on unfolded foldable or tablet
- **MD-grids-02** Fill the scaffold regions nearest the screen edges first (navigation bar or rail, toolbars, app bars), then the panes. **Why:** none stated. **Kind:** usability
- **MD-grids-03** Use bar and safety rulers so actionable content such as app bars is not covered by the status bar or gesture navigation. **Why:** They reserve space for system UI. **Kind:** system-behaviour **vs Apple:** HIG-layout-20 agrees **vs Impeccable:** IMP-android-08 agrees
- **MD-grids-04** Align app bar titles and icons to a title ruler, and headlines, carousels and key content to content rulers. **Why:** Consistent alignment creates strong hierarchy and visual rhythm. **Kind:** aesthetic **vs Apple:** HIG-layout-04 agrees
- **MD-grids-05** Adjust margin rulers to tighten or loosen content, including full-width media (a photo grid) beside components with wider margins (search). **Why:** It creates or removes negative space and expressive or immersive moments. **Kind:** aesthetic

### Spacing
- **MD-grids-06** Use spacing to group content, direct attention and set personality: denser feels serious and focused, more spacious feels calm and open. **Why:** none stated beyond the effect. **Kind:** aesthetic
- **MD-grids-07** Group explicitly with outlines, dividers and shadows (which also signal interactivity, as in list items or cards) or implicitly with proximity and open space. **Why:** Grouping ties related elements and separates unrelated ones. **Kind:** usability **vs Apple:** HIG-layout-05 agrees **vs Impeccable:** IMP-layout-08 agrees
- **MD-grids-08** Keep spacing consistent between related elements, such as equal horizontal gaps between cards of varying height. **Why:** Consistent spacing makes groups easier to navigate with the eye. **Kind:** usability
- **MD-grids-09** Give similar elements the same size and spacing, always align leading elements (thumbnails, avatars, icons), and use identical thumbnail sizes even if source images differ. **Why:** It shows they are related. **Kind:** usability
- **MD-grids-10** Place buttons close to the content they affect, and related elements in one container, row or column (a row of chips as one control). **Why:** Proximity and continuity show relationships between information and actions. **Kind:** usability **vs Impeccable:** IMP-rubric-08 agrees
- **MD-grids-11** Give the most important content generous spacing and the brightest surfaces, place key actions and information consistently across screens, and frame them with negative space. **Why:** Consistent placement builds recognisable focal points; space creates emphasis. **Kind:** usability

### Density
- **MD-grids-12** Keep default targets at least 48x48 (stated in CSS pixels on this page) and make density controls accessible. **Why:** none stated beyond accessibility. **Kind:** accessibility **Values:** 48x48 **Evidence:** TT-03 agrees
- **MD-grids-13** Raise information density through layout spacing when people need to scan or compare much information (tables, lists, long forms, news, finance, dashboards); keep lower density for aesthetics, focus or easier navigation. **Why:** Some people do not benefit from increased density. **Kind:** usability
- **MD-grids-14** Do not change density automatically across breakpoints or orientation unless the person changes it; a preference on desktop may not hold on mobile. **Why:** none stated. **Kind:** usability
- **MD-grids-15** Use the component density scale (0 default; -1, -2, -3 denser), each step usually removing 4dp of padding or height, with content centred and text size unchanged. **Why:** none stated. **Kind:** system-behaviour **Values:** 0 to -3; 4dp per step; 20dp label-to-input gap example
- **MD-grids-16** Do not increase density in focused tasks such as choosing from a menu, or in components that alert people (snackbars, dialogs). **Why:** Density limits selectable space and reduces usability. **Kind:** usability **Values:** 38dp dense menu item (don't)
- **MD-grids-17** Do not apply component scaling by default: let people opt in, use default 48x48 targets in the density settings themselves, and do not scale below 48x48dp by default. **Why:** So density can always be reverted. **Kind:** accessibility **Values:** 48x48dp **vs Impeccable:** IMP-adapt-26 agrees in part (denser tablet layouts with targets kept)
- **MD-grids-18** Keep accessible targets at least 48x48dp even when the visual element is smaller (24dp icon, 36dp-high button), and be cautious where density shrinks targets below 48dp (40dp example). **Why:** Dense components with smaller targets can be less accessible. **Kind:** accessibility **Values:** 48dp; 24dp; 36dp; 40dp **Evidence:** TT-01 agrees; TT-05 agrees **vs Impeccable:** IMP-android-10 agrees
- **MD-grids-19** Specify sizes in density-independent pixels (1dp = 1px at 160 dpi; dp = px x 160 / density). **Why:** dp shows elements consistently on screens of different densities. **Kind:** system-behaviour **Values:** 160 dpi baseline

## Scaffold (`foundations/layout/scaffold`)
Source: https://m3.material.io/foundations/layout/scaffold

- **MD-scaffold-01** Structure every adaptive layout as bars, rails and panes. **Why:** It gives a standard structure for assembling key components. **Kind:** system-behaviour
- **MD-scaffold-02** Use a navigation bar for 3-5 primary views at compact or medium widths, and a top app bar with a title and 1-2 essential actions. **Why:** none stated. **Kind:** expectation **Values:** 3-5 destinations; 1-2 actions **Evidence:** NG-03 agrees **vs Apple:** HIG-tab-bars-15 agrees (five or fewer) **vs Impeccable:** IMP-android-06 agrees; IMP-ios-06 differs (2-5 for iOS)
- **MD-scaffold-03** Place bars next to the safety regions and keep primary content out of those regions. **Why:** They protect system UI. **Kind:** system-behaviour **vs Apple:** HIG-layout-20 agrees
- **MD-scaffold-04** On compact screens use the top and bottom rail regions for toolbars, chat inputs, FABs and screen-specific primary controls; on larger screens the leading rail holds navigation and the trailing rail supporting controls. **Why:** none stated. **Kind:** expectation
- **MD-scaffold-05** Recommended panes: compact 1; medium 1 (2 possible); expanded and large 2 (1 possible); extra-large 2 (1 or 3 possible); every layout needs at least one flexible pane; panes may be permanent or temporary. **Why:** none stated. **Kind:** usability
- **MD-scaffold-06** In split-pane layouts keep the spacer visually centred, letting a rail or drawer shrink only one pane (50/50 with a navigation bar or no navigation). **Why:** It is best for foldables and dynamic layouts. **Kind:** usability **Values:** 50%
- **MD-scaffold-07** Use fixed-and-flexible layouts mainly at expanded and above, with the often-temporary fixed pane for side sheets or light lists. **Why:** none stated. **Kind:** usability
- **MD-scaffold-08** Never use more than three panes. **Why:** none stated. **Kind:** usability **Values:** 3
- **MD-scaffold-09** Let drag handles resize panes (free or snapping to 360dp, 412dp or a centred split) and also toggle sizes on tap, double tap or long press. **Why:** none stated. **Kind:** usability **Values:** 360dp; 412dp **Evidence:** AX-10 agrees (non-drag way to resize)
- **MD-scaffold-10** Remember a person's pane width (persistent resizing) for most resizable layouts, across app restarts and breakpoint changes. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-multitasking-02 agrees
- **MD-scaffold-11** Use temporary resizing, reset on reopen, for supporting panes where resizing is uncommon. **Why:** The default size suits most interactions. **Kind:** usability
- **MD-scaffold-12** Make persistent utilities such as tool panels co-planar, keep temporary tasks (dialogs) floating at every breakpoint, and dock small panes such as bottom sheets to an edge. **Why:** Co-planar placement keeps persistent utilities accessible. **Kind:** usability
- **MD-scaffold-13** On large screens float panes by default with an optional scrim, and give accessible controls for any pane that can be dragged or resized. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-10 agrees
- **MD-scaffold-14** Let docked panes (bottom sheets) become floating or co-planar at medium and expanded widths, and consider co-planar on large screens. **Why:** none stated. **Kind:** usability
- **MD-scaffold-15** Reflow panes when space runs out, stacking them vertically (a supporting pane moves below in portrait). **Why:** It preserves context and meaning. **Kind:** usability
- **MD-scaffold-16** Make focus order follow the visual arrangement of co-planar and docked panes. **Why:** none stated. **Kind:** accessibility **vs Impeccable:** IMP-audit-08 agrees
- **MD-scaffold-17** For a modal floating pane, block interaction behind it, move focus to its first element and back to the trigger on close (or to the next logical element if it opened automatically); Google also says it disappears when a person interacts with something behind it, which sits uneasily with the first point. **Why:** It behaves like a dialog. **Kind:** accessibility **vs Impeccable:** IMP-harden-34 agrees
- **MD-scaffold-18** For a non-modal floating pane, keep the rest interactive, let focus move to and from it, and place it in the logical reading order. **Why:** none stated. **Kind:** accessibility

## Bidirectionality and RTL (`foundations/layout/bidirectionality-rtl`)
Source: https://m3.material.io/foundations/layout/bidirectionality-rtl

- **MD-rtl-01** Support both LTR and RTL layouts through mirroring, alongside global writing and culturally appropriate icons. **Why:** "Over 2 billion people" read and write RTL languages (Arabic, Hebrew, Farsi, Urdu). **Kind:** expectation **Research claim:** the population figure is given without a source. **vs Apple:** HIG-right-to-left-01 agrees **vs Impeccable:** IMP-harden-04 agrees
- **MD-rtl-02** Build on Material's leading/trailing component and token naming, adding configuration for special RTL cases. **Why:** Components are built to support RTL. **Kind:** system-behaviour **vs Apple:** HIG-right-to-left-02 agrees **vs Impeccable:** IMP-harden-12 agrees (logical properties)
- **MD-rtl-03** Mirror alignment and order so reading starts top right, but do not mirror everything: graphs and charts stay LTR for Persian and Urdu. **Why:** none stated. **Kind:** expectation
- **MD-rtl-04** Render RTL text with right alignment and RTL directionality, watching text entry, cursor position, punctuation, phone numbers and URLs. **Why:** Improper rendering "can create cognitive overload and negatively impact user sentiment and trust". **Kind:** usability **Research claim:** stated without evidence. **vs Apple:** HIG-right-to-left-03 agrees; HIG-right-to-left-07 agrees (do not reverse digits)
- **MD-rtl-05** Never reverse an email address's username and domain, and never apply LTR directionality to RTL content. **Why:** It scrambles word order and harms readability. **Kind:** usability
- **MD-rtl-06** Mirror directional icons (back, forward, send); mirror the help icon in some languages (Urdu, Persian); check icon meanings across cultures. **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-right-to-left-10 agrees; HIG-right-to-left-20 agrees
- **MD-rtl-07** Run linear progress indicators right to left in most RTL languages but keep them LTR in Hebrew, where timelines and media controls also stay LTR; circular indicators always run clockwise. **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-right-to-left-09 conflicts (flip progress indicators and sliders, with no Hebrew exception)
- **MD-rtl-08** Keep media player controls and their progress LTR in every language. **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-right-to-left-09 conflicts in part (flips progress controls); HIG-right-to-left-11 agrees in part (keep controls that refer to real direction)
- **MD-rtl-09** Keep clocks turning clockwise and time direction LTR, place AM/PM on the left, and do not mirror clock icons, circular refresh icons or clockwise progress arrows (24-hour clocks are common outside English). **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-right-to-left-23 agrees
- **MD-rtl-10** Mirror the canonical layouts (list-detail, feed, supporting pane) in RTL. **Why:** none stated. **Kind:** expectation
- **MD-rtl-11** Mirror components: badges move to the top left of icons; toolbar order reverses (FAB on the left); app bars mirror and flip arrows; navigation and expanded rails sit on the right (leading edge) with mirrored icons; text-field leading and trailing icons swap; a chip's trailing icon sits at the end. **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-right-to-left-26 agrees (badges flip)
- **MD-rtl-12** Mirror swipe gestures (an action revealed by swiping from the right in LTR is revealed from the left in RTL) and predictive back. **Why:** RTL gestures should mirror their LTR counterparts. **Kind:** expectation

## Desktop (`foundations/desktop`), mobile-relevant parts
Source: https://m3.material.io/foundations/desktop

- **MD-desktop-01** Make layout and hierarchy flexible and modular from the start, since any Android phone or tablet app can run in a desktop environment (Chromebook, tablet docked to a folio, phone on an external monitor). **Why:** Adapting should not be an afterthought. **Kind:** usability **vs Impeccable:** IMP-adapt-native-06 agrees (restructure, not stretch)
- **MD-desktop-02** In larger windows show more information rather than scaling elements up to fill space, and consider denser layouts. **Why:** People expect greater information density on large screens. **Kind:** usability **vs Impeccable:** IMP-audit-native-33 agrees
- **MD-desktop-03** Adjust motion duration to distance and element size: faster for small elements over short distances, slower or simpler for large elements over long distances. **Why:** It prevents visual overwhelm. **Kind:** usability **Evidence:** PF-13 agrees (durations are convention) **vs Impeccable:** IMP-animate-13 agrees (time motion by distance)
- **MD-desktop-04** Let people multitask within the app (in-app panels, multi-window views). **Why:** People expect to work on more than one thing at a time. **Kind:** expectation
- **MD-desktop-05** Support touch, pointer and physical keyboard equally. **Why:** People frequently switch between them. **Kind:** usability **vs Apple:** HIG-pointing-devices-04 agrees
- **MD-desktop-06** If a large window keeps a single pane, cap and centre the content width. **Why:** To avoid looking like a stretched phone UI. **Kind:** aesthetic **vs Apple:** HIG-layout-19 agrees **vs Impeccable:** IMP-adapt-31 agrees
- **MD-desktop-07** Keep full-width buttons and text fields to phones; in larger windows keep default component widths and padding. **Why:** Stretched components feel imprecise on large screens. **Kind:** usability
- **MD-desktop-08** Switch a navigation bar to a navigation rail at medium and above, and consider expanding the rail by default at extra-large. **Why:** It gives content more vertical space, and expansion improves label readability. **Kind:** usability **vs Impeccable:** IMP-adapt-native-07 agrees
- **MD-desktop-09** Use bottom sheets on phones but replace them in large windows with context menus (for press-and-hold or overflow triggers), scrim-free side sheets (tools and configuration) or dialogs (decisions); a bottom sheet used there must be detached from the bottom edge. **Why:** On mobile bottom sheets are easy to reach and immersive; on desktop they need excessive cursor travel, hide content, and attention is "focused higher on the screen". **Kind:** usability **Research claim:** the claim about desktop attention is unsourced. **vs Impeccable:** IMP-adapt-11 agrees for mobile (bottom sheets)
- **MD-desktop-10** For carousels, show next and previous controls on hover or focus (built in only for hero carousels), add a "Show all" button and optional pagination dots, and provide a single-pointer alternative to scroll gestures. **Why:** It gives better cursor and keyboard control and a persistent way to see every item. **Kind:** usability **Evidence:** NG-11 agrees (carousels hide content; give a way to see all); AX-10 agrees
- **MD-desktop-11** Provide single-click controls, keyboard shortcuts and clear hover and focus states for drag and drop, zoom and refresh. **Why:** These interactions must work across inputs. **Kind:** accessibility
- **MD-desktop-12** In drag and drop, apply the dragged state and elevation, make the dragged item translucent, highlight valid targets, show a prohibitive cursor over invalid ones, and return or dissolve an item dropped where the action fails. **Why:** Clear feedback throughout, with drop targets visible beneath the item. **Kind:** usability **vs Apple:** HIG-drag-and-drop-13 agrees; HIG-drag-and-drop-15 agrees; HIG-drag-and-drop-17 agrees
- **MD-desktop-13** Give every drag-and-drop action a single-click alternative, such as a + button that opens an upload menu. **Why:** none stated beyond supporting all inputs. **Kind:** accessibility **Evidence:** AX-10 agrees **vs Apple:** HIG-drag-and-drop-03 agrees
- **MD-desktop-14** Start pointer drags instantly, whereas touch drags usually need a long press. **Why:** none stated. **Kind:** expectation
- **MD-desktop-15** Offer several ways to zoom, including dedicated + and - buttons as a single-pointer alternative and pinch on touchpads. **Why:** Efficient navigation of large content across inputs. **Kind:** accessibility **Evidence:** AX-10 agrees
- **MD-desktop-16** Open context menus with a secondary click, a long press or an overflow icon button. **Why:** It helps people keep focus on the main window during element-specific tasks. **Kind:** usability **Evidence:** NG-08 agrees (overflow button as a visible route) **vs Apple:** HIG-context-menus-04 agrees
- **MD-desktop-17** Secondary actions may appear on hover, but never only on hover. **Why:** To save space and reduce complexity without losing access. **Kind:** accessibility **Evidence:** NG-08 agrees **vs Impeccable:** IMP-adapt-79 agrees
- **MD-desktop-18** Support pointer and keyboard multi-select: Ctrl/Cmd+click, Shift+click for ranges, click-drag for groups, Ctrl/Cmd+A for all. **Why:** It helps bulk actions. **Kind:** expectation **vs Apple:** HIG-pointing-devices-08 agrees
- **MD-desktop-19** Include a dedicated refresh button, besides keyboard shortcuts and gestures. **Why:** People using non-touch pointers or assistive technology can then refresh with a single click. **Kind:** accessibility **Evidence:** AX-10 agrees (pull-to-refresh is a drag) **vs Apple:** HIG-progress-indicators-13 differs (refresh control revealed by dragging down)

## Watches (`foundations/watches`), mobile-transferable parts
Source: https://m3.material.io/foundations/watches

- **MD-watches-01** Use haptics for important moments or emphasis, with system-defined patterns, synchronised with motion and sound: stronger for key interactions (payment confirmation), subtler for precision ones (scrolling a list). **Why:** System patterns reinforce interaction expectations; synchronisation gives richer feedback. **Kind:** usability **Evidence:** PF-21 agrees **vs Apple:** HIG-playing-haptics-02 agrees; HIG-playing-haptics-04 agrees
- **MD-watches-02** Design for slow connections and offline use, showing network state with an offline icon or a dialog. **Why:** Watches are used while exercising and commuting. **Kind:** usability **vs Impeccable:** IMP-harden-20 agrees
- **MD-watches-03** Test designs in situations involving movement to make sure they work at a glance. **Why:** none stated beyond glanceability. **Kind:** usability **Evidence:** TT-14 agrees; RT-18 agrees
- **MD-watches-04** Test all font sizes and settings such as bold text. **Why:** They may change the size of UI elements. **Kind:** accessibility **Evidence:** AX-06 agrees
- **MD-watches-05** (Watches only, recorded for the evidence base) Use a black background. **Why:** To conserve battery. **Kind:** system-behaviour **Evidence:** RT-16 related (black does save power on OLED; the myth concerns everyday phone dark mode)

## XR design (`foundations/xr/design`), mobile-transferable parts
Source: https://m3.material.io/foundations/xr/design

- **MD-xr-01** Make gestures easy to learn, based on familiar mobile patterns (press, pinch, swipe) and comfortable to repeat; make essential actions one-handed and never require two-handed gestures. **Why:** Comfort and support for different mobility levels. **Kind:** accessibility **Evidence:** AX-10 agrees **vs Apple:** HIG-accessibility-29 agrees
- **MD-xr-02** Do not overlap the targets of different elements, and scale targets and icons with their parent container or label text. **Why:** Precise, accessible interaction. **Kind:** accessibility **vs Apple:** HIG-typography-26 agrees (icons grow with text; contrast MD-writing-14)
- **MD-xr-03** Confirm interactions with visual cues plus audio and haptics, and let people turn controller vibration off. **Why:** Virtual objects lack physical resistance. **Kind:** usability **vs Apple:** HIG-playing-haptics-07 agrees (haptics optional)

## Cross-check

**Counts:** 34 pages extracted (plus 2 skipped); 355 entries; 262 entries with a stated reason (the other 93 say "none stated", sometimes with a qualifier); 17 entries carry a **Research claim:**.

### Conflicts with Apple HIG
- MD-designing-05 vs HIG-dark-mode-08: Material allows 3:1 for large text; Apple's Dark Mode page says never below 4.5:1 (Apple's own Accessibility page, HIG-accessibility-11, uses the WCAG 3:1 figure).
- MD-writing-14 vs HIG-typography-26 (and HIG-accessibility-08 in part): Material says icon-only components do not resize with text; Apple says enlarge meaningful icons as the font size grows.
- MD-styleguide-15 vs HIG-menus-05: Material omits ellipses from menu items and buttons that open a dialog; Apple adds one when the action needs more input.
- MD-rtl-07 vs HIG-right-to-left-09: Material keeps linear progress (and timelines, media controls) LTR in Hebrew; Apple flips progress indicators with no exception.
- MD-rtl-08 vs HIG-right-to-left-09 (in part): Material keeps media playback progress LTR in every language; Apple flips progress controls.

### Conflicts with Impeccable
- MD-breakpoints-11 vs IMP-floor-09 / IMP-detect-40 / IMP-typeset-19: 40-60 characters per line versus 65-75ch (or 45-75ch).
- MD-breakpoints-01 vs IMP-adapt-38 / IMP-adapt-74: fixed 600/840/1200/1600dp breakpoints for Android and web versus 320-767/768-1023/1024px or content-driven 640/768/1024px.
- MD-usability-22 vs IMP-detect-10 / IMP-animate-15: Material animates with spring motion tokens; Impeccable bans bounce and elastic easing (PF-22 grades the ban D).
- MD-globalwriting-03 vs IMP-harden-11: Material says translations average 1.5x English; Impeccable budgets 30-40% extra space.
- MD-writing-10 vs IMP-harden-05 (in part): Material says an ellipsis without a way to see the full text is inaccessible; Impeccable offers plain CSS ellipsis and line clamps.

### Conflicts with the graded evidence
- MD-designing-08 vs AX-01 (in part): FAB container exempted from 3:1 on prominence alone; WCAG 1.4.11 asks 3:1 for visual information needed to identify a component.
- MD-designing-22 vs TT-05 (in part): 8dp spacing said to promote usability; the phone evidence for gaps is weak and favours bigger targets.
- MD-styleguide-21 vs RT-14 (in part): Material bans all caps as "not accessible"; evidence says capitals are legible for short labels and only continuous text reads slower.
- MD-breakpoints-19 vs TT-10 (in part): Material's fixed ergonomic regions (inconvenient, comfortable, challenging) are a zone map; TT-10 grades such maps as unmeasured.
- MD-selection-01 vs AX-05 (in part): selection may be shown by a surface colour change alone (the States page asks for two indicators).
- MD-writing-19 vs AX-06 (in part): bar, rail and tab labels stay at 1x text size, with enlarged text only in a touch-and-hold tooltip.

### Internal inconsistencies in Material
- Alt text length: 140 characters (MD-alttext-04) versus 125 (MD-writing-05).
- Target unit: 48x48dp on most pages, "48x48 CSS pixels" on the density page (MD-grids-12).
- Density: do not change density automatically across breakpoints (MD-grids-14), yet consider denser layouts on large screens (MD-desktop-02).
- Icon scaling: icon-only components should not grow with text (MD-writing-14), yet XR targets and icons should scale with their label text (MD-xr-02).
- Modal floating panes block the content behind them yet "disappear" when people interact with that content (MD-scaffold-17).
- Ellipsis: the Style guide's "Don't" shows a "Saving…" button while also allowing ellipses for actions in progress (MD-styleguide-15).

### Where Google gestures at research
- MD-usability-16: the only quantified study claim. Eye-tracking and focus-group research behind M3 Expressive found participants spotted key UI elements "up to four times faster". No study, sample, comparison designs or link is given.
- MD-usability-09: larger key actions "dramatically" increase usability, with fewer errors and better learnability and satisfaction. Stated as fact with no source.
- MD-usability-02: the definition of usability is attributed to the Nielsen Norman Group, with nothing linked.
- MD-designing-07: the cluster-contrast patterns are "grounded in Material's research", which is not described.
- MD-notifwriting-09 and MD-notifwriting-10: "experiments show" results on emoji (face and hand emoji perform better; strong negative reaction to negative emoji). No method or metric is given.
- MD-notifwriting-12: "about 20% of users" do not see notifications on the day they are sent. No source.
- MD-notifwriting-02: people skim "in an F shape". This is NN/g's eye-tracking finding, uncited here (RT-10).
- MD-globalwriting-03: other languages average 1.5x the length of English. No source.
- MD-a11y-05: treating requirements as opportunities "has been shown" to help many people. No source.
- Smaller unsourced claims: MD-designing-20 (7-10 mm targets), MD-rtl-01 (over 2 billion RTL readers), MD-rtl-04 (bad RTL rendering hurts trust), MD-writing-15 (why people use large type), MD-desktop-09 (attention sits higher on desktop) and MD-usability-26 (an iteration described as test-driven, with no data).

## Skipped
- `foundations` (Foundations hub): navigation tiles only, with no guidance beyond what the linked pages contain.
- `foundations/xr/components` (XR app bar, dialog, navigation bar, navigation rail and toolbar orbiters): all spatial-only. It covers orbiter offsets (20dp offset, 12dp inset), field of view, spatial elevation, and basic rather than full-screen dialogs in XR. None of it applies to phones, tablets or foldables.
- `foundations/xr/design`: skipped home and full space, spatial panels (1024x720dp at 1.75 m, 32dp corners, 5° below eye level, central 41° of view, 0.75-5 m depth), orbiters, anchoring, motion-sickness guidance, the 56dp XR target with 48dp visual and 4dp offset, the 14dp XR body text minimum, and spatial audio. Only MD-xr-01 to MD-xr-03 were kept.
- `foundations/watches`: skipped watch-face anatomy, physical buttons, round-screen shape system, arc and numeral type, Wear OS colour pairings, always-on displays, tiles, watch notification templates, and adaptive watch sizes (192dp, 225dp). Only MD-watches-01 to MD-watches-05 were kept.
- `foundations/desktop`: skipped desktop keyboard shortcuts specific to Chromebooks and Googlebooks, Shift-scroll for horizontal carousels, and free-form window behaviour, except where recorded above.
- `foundations/design-tokens` "How to use tokens" tab: Figma plugin steps and export procedure (tooling, no design rule).
- `foundations/customization`: Material Theme Builder and DSP tooling descriptions, except MD-custom-05.
- `foundations/glossary`: pure definitions (component names, M1/M2/M3 history, HCT, DSP, token types), except MD-glossary-01 to MD-glossary-03.
- `develop/*` resource link lists (codelabs, sample apps, videos): links only.
- `home` "Latest" and "Next steps" link tiles: links only.
