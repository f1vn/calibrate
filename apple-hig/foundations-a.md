# Apple HIG guidance: foundations (part A)

Every iOS- and iPadOS-relevant guideline, with Apple's stated reason, from 16 Human Interface Guidelines pages as downloaded on 2026-12-18; paraphrased, with Apple's specific values kept exactly and cross-referenced to the evidence base in `../evidence/`.

## Accessibility (`accessibility`)
Source: https://developer.apple.com/design/human-interface-guidelines/accessibility

### Overview
- **HIG-accessibility-01** Design for accessibility from the outset so that people can use the app whatever their capabilities or way of using the device. **Why:** Apple says an accessible design reaches a larger audience and makes information and interactions available to everyone. **Kind:** accessibility
- **HIG-accessibility-02** Make the interface intuitive by using familiar, consistent interactions. **Why:** Such interactions make tasks "straightforward to perform". **Kind:** usability
- **HIG-accessibility-03** Make the interface perceivable: do not rely on any single method to convey information. **Why:** People must be able to reach content whether they use sight, hearing, speech or touch. **Kind:** accessibility
- **HIG-accessibility-04** Make the interface adaptable by supporting system accessibility features or letting people personalise settings. **Why:** The interface should adapt to how people want to use their device. **Kind:** accessibility
- **HIG-accessibility-05** Audit the interface with Accessibility Inspector as you design. **Why:** It highlights accessibility issues and shows how the app presents itself to people using system accessibility features. **Kind:** accessibility
- **HIG-accessibility-06** Consider declaring the app's accessibility support on the App Store with Accessibility Nutrition Labels. **Why:** They communicate how accessible the app is. **Kind:** business-policy

### Vision
- **HIG-accessibility-07** Allow for users who are blind, colour blind, have low vision or light sensitivity, and for situations where lighting and screen brightness impair use. **Why:** Apple states these people and situations are part of the audience. **Kind:** accessibility
- **HIG-accessibility-08** Let people enlarge text (or icons), ideally by at least 200 percent, through Dynamic Type or custom UI. **Why:** Larger sizes make text more legible, visible and comfortable to read. **Kind:** accessibility **Values:** at least 200 percent (140 percent applies to watchOS only) **Evidence:** AX-06 agrees (200% text scaling)
- **HIG-accessibility-09** When using custom type styles, follow the platform's recommended default and minimum sizes. **Why:** The system's default and minimum sizes exist "to promote readability". **Kind:** usability **Values:** see table below **Evidence:** RT-01 agrees (17 pt default, 11 pt floor)

| Platform | Default size | Minimum size |
| --- | --- | --- |
| iOS, iPadOS | 17 pt | 11 pt |

- **HIG-accessibility-10** If a custom font has a thin weight, use sizes larger than the recommended ones. **Why:** Font weight affects how easy text is to read; larger sizes increase legibility. **Kind:** usability **Evidence:** RT-01 agrees (thin weights need larger sizes)
- **HIG-accessibility-11** Strive to meet minimum colour-contrast standards between foreground text or icons and their background, checking with standard contrast calculators. **Why:** Enough contrast is needed so that all information is legible. Apple names WCAG and APCA as "two popular standards of measure" and says Accessibility Inspector uses the WCAG Level AA values below. **Kind:** accessibility **Values:** see table below **Evidence:** AX-01 agrees (4.5:1 and 3:1), but Apple's size and weight cut-offs differ from WCAG's; AX-02 narrower/broader (Apple lists APCA beside WCAG as a measure, while its own tool uses WCAG AA values); AX-21 agrees (WCAG values applied to native apps as guidance)

| Text size | Text weight | Minimum contrast ratio |
| --- | --- | --- |
| Up to 17 pts | All | 4.5:1 |
| 18 pts | All | 3:1 |
| All | Bold | 3:1 |

- **HIG-accessibility-12** If the default colours miss the minimum contrast, at least provide a higher-contrast scheme when Increase Contrast is on. **Why:** none stated beyond the legibility reason above. **Kind:** accessibility **Evidence:** AX-01 conflicts in part (Apple accepts sub-minimum default contrast if an Increase Contrast variant exists; AX-01 treats the ratios as the floor)
- **HIG-accessibility-13** If the app supports Dark Mode, check minimum contrast in both light and dark appearances. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-01 agrees (check both themes)
- **HIG-accessibility-14** Prefer system-defined colours. **Why:** They have accessible variants that adapt automatically when people turn on Increase Contrast or switch between light and dark. **Kind:** system-behaviour
- **HIG-accessibility-15** Convey information with more than colour alone, adding indicators such as distinct shapes or icons. **Why:** Some people struggle to tell certain colours and shades apart; Apple says people who are colour blind may have particular difficulty with "red-green and blue-orange" pairings. **Kind:** accessibility **Evidence:** AX-05 agrees (colour never the only signal)
- **HIG-accessibility-16** Consider letting people customise colour schemes, such as chart colours or game characters. **Why:** People can then personalise the interface in a way that is comfortable for them. **Kind:** accessibility
- **HIG-accessibility-17** Describe the interface and content for VoiceOver. **Why:** VoiceOver lets people experience the interface without seeing the screen. **Kind:** accessibility **Evidence:** AX-04 agrees (accessible names)

### Hearing
- **HIG-accessibility-18** Allow for users who are deaf or hard of hearing, and for people in noisy or public environments. **Why:** Apple states these people and situations are part of the audience. **Kind:** accessibility
- **HIG-accessibility-19** Do not communicate dialogue or crucial information through audio alone; provide text-based alternatives and let people customise how that text is presented. **Why:** People who cannot hear the audio otherwise miss the information. **Kind:** accessibility
- **HIG-accessibility-20** Use captions for video or audio-only content where text synchronises live with the media, such as game cutscenes and video clips. **Why:** Captions give the textual equivalent of audible information. **Kind:** accessibility
- **HIG-accessibility-21** Use subtitles for content such as TV shows and movies. **Why:** They let people read live dialogue in their preferred language. **Kind:** accessibility
- **HIG-accessibility-22** Provide audio descriptions in the natural pauses of a video's main audio. **Why:** They narrate important information that is presented only visually. **Kind:** accessibility
- **HIG-accessibility-23** Provide transcripts for longer-form media such as podcasts and audiobooks. **Why:** A transcript covers both audible and visual information and lets people review the content as a whole or follow it during playback. **Kind:** accessibility
- **HIG-accessibility-24** Pair audio cues (success chime, error sound, game feedback) with matching haptics. **Why:** Some people cannot perceive the audio or have audio turned off. **Kind:** accessibility
- **HIG-accessibility-25** In iOS and iPadOS, consider Music Haptics and Audio graphs. **Why:** They let people experience music and infographics through vibration and texture. **Kind:** accessibility
- **HIG-accessibility-26** Add visual cues alongside audio cues, including indicators that point to where people should interact. **Why:** Especially in games, important content may be happening off screen. **Kind:** accessibility

### Mobility
- **HIG-accessibility-27** Make controls large enough, striving to meet the platform's recommended minimum control size. **Why:** Controls that are too small are "hard for many people to interact with and select"; the sizes are meant to keep controls and menus comfortable for everyone. **Kind:** usability **Values:** see table below **Evidence:** TT-03 agrees (44x44 pt default, 28x28 pt minimum, no data cited); TT-16 narrower/broader (Apple gives the same sizes under Mobility; TT-16 warns the standard size may not suffice for motor impairments)

| Platform | Default control size | Minimum control size |
| --- | --- | --- |
| iOS, iPadOS | 44x44 pt | 28x28 pt |

- **HIG-accessibility-28** Treat spacing between controls as being as important as their size, with about 12 points of padding around bezelled elements and about 24 points around the visible edges of elements without a bezel. **Why:** Enough padding reduces the chance that someone taps the wrong control. **Kind:** usability **Values:** about 12 pt (with bezel); about 24 pt (without bezel) **Evidence:** TT-05 conflicts (Apple rates spacing as important as size; the one phone study found no significant spacing effect); TT-03 agrees (values already recorded there)
- **HIG-accessibility-29** For frequent interactions use the simplest gesture possible and avoid custom multifinger and multihand gestures. **Why:** Complex gestures can be challenging "for many people, with or without disabilities"; simple ones keep repetitive actions comfortable and easy to remember. **Kind:** usability **Evidence:** AX-10 agrees (alternatives to multi-finger gestures)
- **HIG-accessibility-30** Make core functionality reachable through more than one type of physical interaction; for example, pair a swipe-to-dismiss with a button. **Why:** Gestures can be less comfortable for people with limited dexterity, and a button can be tapped or operated with an assistive device. **Kind:** accessibility **Evidence:** AX-10 agrees (tap alternative to gestures); NG-08 agrees (no gesture-only functions); NG-18 agrees (visible close control as well as swipe)
- **HIG-accessibility-31** Label interface elements appropriately so Voice Control works smoothly. **Why:** Voice Control lets people operate the device entirely by speaking, including gestures, element interaction and dictation. **Kind:** accessibility **Evidence:** AX-04 agrees (accessible names)
- **HIG-accessibility-32** Integrate with Siri and Shortcuts. **Why:** People can then perform and automate important, repetitive tasks using voice alone, starting them from Siri, the Action button, the Home Screen or Control Center. **Kind:** accessibility
- **HIG-accessibility-33** Test and verify support for VoiceOver, AssistiveTouch, Full Keyboard Access, Pointer Control and Switch Control, with elements appropriately labelled. **Why:** These features give people with low mobility alternative ways to interact with their devices. **Kind:** accessibility

### Speech
- **HIG-accessibility-34** Let people navigate and operate the app with the keyboard alone, and check it works with Full Keyboard Access. **Why:** People turn on Full Keyboard Access to navigate apps with a physical keyboard; Apple places this under support for people with speech disabilities and people who prefer text-based interaction. **Kind:** accessibility
- **HIG-accessibility-35** Avoid overriding system-defined keyboard shortcuts. **Why:** The system defines accessibility and other shortcuts "that many people use all the time". **Kind:** expectation
- **HIG-accessibility-36** Support Switch Control. **Why:** It lets people control the device through separate hardware, game controllers or sounds, performing actions such as selecting, tapping, typing and drawing. **Kind:** accessibility

### Cognitive
- **HIG-accessibility-37** Minimise complexity. **Why:** Apple says that when complexity is minimised "all people benefit". **Kind:** usability
- **HIG-accessibility-38** Keep actions simple and intuitive, using easy-to-remember and consistent interactions, and prefer system gestures and behaviours to custom gestures. **Why:** People already know system gestures, whereas custom ones must be learned and retained. **Kind:** expectation
- **HIG-accessibility-39** Minimise time-boxed interface elements and prefer dismissing views with an explicit action. **Why:** Auto-dismissing views can be a problem for people who need longer to process information and for people whose assistive technology takes more time to traverse the interface. **Kind:** accessibility **Evidence:** AX-12 agrees (do not auto-dismiss; Apple gives no time values)
- **HIG-accessibility-40** Consider offering difficulty accommodations in games, such as reduced success criteria, adjustable reaction time or control assistance. **Why:** People play in different ways, and such options support a variety of cognitive abilities. **Kind:** accessibility
- **HIG-accessibility-41** Do not autoplay audio or video without also giving discoverable, easy controls to start and stop it, and consider a global setting to opt out of autoplay. **Why:** none stated beyond letting people control playback. **Kind:** accessibility
- **HIG-accessibility-42** If the app plays video, respond appropriately to the Dim Flashing Lights setting. **Why:** People may want to avoid bright, frequent flashes; the setting lets the system calculate, mitigate and inform people about flashing lights in media. **Kind:** accessibility **Evidence:** AX-14 narrower/broader (Apple gives no flash-rate threshold, only a user setting to honour)
- **HIG-accessibility-43** Be cautious with fast-moving and blinking animations. **Why:** Used in excess they can distract, "cause dizziness", and in some cases even trigger epileptic episodes. **Kind:** accessibility **Evidence:** AX-13 agrees; AX-14 agrees (no values given by Apple)
- **HIG-accessibility-44** When Reduce Motion is on, reduce automatic and repetitive animations, including zooming, scaling and peripheral motion. **Why:** People prone to these effects turn the setting on. **Kind:** accessibility **Evidence:** AX-13 agrees (honour Reduce Motion)
- **HIG-accessibility-45** To reduce motion, also tighten animation springs to cut bounce, track animations directly with people's gestures, avoid animating depth changes in z-axis layers, replace x-, y- and z-axis transitions with fades, and avoid animating into and out of blurs. **Why:** Presented as best practices for reducing motion; no further reason stated. **Kind:** accessibility **Evidence:** AX-13 agrees on replacing movement with fades; AX-13 conflicts on blur (its practitioner source calls blur changes unlikely to be a problem; Apple says avoid animating into and out of blurs)
- **HIG-accessibility-46** Optimise the app for Assistive Access (iOS and iPadOS). **Why:** It gives people with cognitive disabilities a streamlined version of the app, with a default layout and control presentation that Apple says "reduces cognitive load". **Kind:** accessibility
- **HIG-accessibility-47** In Assistive Access, identify the app's core functionality and consider removing noncritical workflows and UI elements. **Why:** none stated beyond the streamlining purpose above. **Kind:** accessibility
- **HIG-accessibility-48** In Assistive Access, break multistep workflows up. **Why:** People can then focus on a single interaction per screen. **Kind:** accessibility
- **HIG-accessibility-49** In Assistive Access, always ask for confirmation twice before an action that is hard to recover from, such as deleting a file. **Why:** none stated beyond the action being difficult to recover from. **Kind:** accessibility **Values:** confirmation asked twice

### Platform considerations
- No additional considerations for iOS or iPadOS.

## App icons (`app-icons`)
Source: https://developer.apple.com/design/human-interface-guidelines/app-icons

### Overview
- **HIG-app-icons-01** Give the app a unique, memorable icon that expresses its purpose and personality. **Why:** The icon helps people recognise the app at a glance and appears on the Home Screen, in search results, notifications, system settings and share sheets. **Kind:** usability

### Layer design
- **HIG-app-icons-02** Prefer a layered icon (a background layer plus one or more foreground layers) to a nonlayered image. **Why:** Layers give the most control over how the design is represented, and the system applies Liquid Glass effects (specular highlights, refraction, translucency) that respond to the environment and to interaction. **Kind:** system-behaviour
- **HIG-app-icons-03** Give foreground layer shapes clearly defined edges and avoid soft or feathered edges. **Why:** System-drawn highlights and shadows then look their best. **Kind:** aesthetic
- **HIG-app-icons-04** Vary opacity in foreground layers, importing opaque layers and adjusting transparency in Icon Composer. **Why:** It increases the sense of depth and liveliness, and Icon Composer lets you preview how transparency and system effects interact. **Kind:** aesthetic
- **HIG-app-icons-05** Design a background that stands out and emphasises the foreground; make sure a gradient responds well to system lighting; make any imported background full-bleed and opaque. **Why:** Icon Composer supports solid colours and gradients, so custom background images are mostly unnecessary. **Kind:** aesthetic
- **HIG-app-icons-06** Bring layers into Icon Composer as vector graphics (such as SVG or PDF), outlining artwork and converting text to outlines; use PNG for mesh gradients and raster artwork. **Why:** Vectors scale gracefully and stay crisp at any size; PNG is lossless. **Kind:** system-behaviour

### Icon formats
- **HIG-app-icons-07** Provide the icon in the Icon Composer format rather than as a bitmap. **Why:** It gives more flexibility and control over how Liquid Glass and colour apply. With a bitmap the system tries to segment the icon into two layers, applies Liquid Glass only to large simple foreground shapes, and does not apply it to small complex elements such as text and thin lines. **Kind:** system-behaviour

### Icon shape
- **HIG-app-icons-08** Supply square, unmasked layers for iOS and iPadOS. **Why:** The system masks layer edges to produce rounded corners matching other interface elements and the device bezel; pre-masked layers harm specular highlights and make edges look jagged. **Kind:** system-behaviour
- **HIG-app-icons-09** Keep primary content centred, using the grids in Apple's icon production templates. **Why:** Centring avoids truncation when the system adjusts corners or applies masking. **Kind:** system-behaviour

### Design
- **HIG-app-icons-10** Embrace simplicity: build the icon around one core idea expressed with a minimal number of shapes. **Why:** Simple icons "tend to be easiest for people to understand and recognize"; fine features can look busy under system shadows and highlights and are hard to discern at small sizes. **Kind:** usability
- **HIG-app-icons-11** Prefer a simple background such as a solid colour or gradient, without filling the whole canvas with content. **Why:** It puts the emphasis on the primary design. **Kind:** aesthetic
- **HIG-app-icons-12** Keep the icon design visually consistent across every platform the app supports. **Why:** People find the app quickly wherever it appears and do not mistake it for multiple apps. **Kind:** usability
- **HIG-app-icons-13** Consider basing the design on filled, overlapping shapes. **Why:** Overlapping solid shapes, especially with transparency and blurring, give a sense of depth. **Kind:** aesthetic
- **HIG-app-icons-14** Include text only when essential to the experience or brand; avoid nonessential words such as "Watch" or "Play" and context-specific terms such as "New". **Why:** Icon text does not support accessibility or localisation, is often too small to read easily, can look cluttered, and may duplicate the app name shown nearby. A mnemonic such as the first letter of the name can aid recognition. **Kind:** usability
- **HIG-app-icons-15** Prefer illustrations to photos. **Why:** Photos contain detail that does not work across appearances, at small sizes or when split into layers. **Kind:** aesthetic
- **HIG-app-icons-16** Avoid extremely thin line weights and sharp corners. **Why:** They lose detail and crispness at smaller sizes and lower resolutions. **Kind:** aesthetic
- **HIG-app-icons-17** Do not replicate standard UI components or use app screenshots in the icon. **Why:** none stated. **Kind:** none
- **HIG-app-icons-18** Do not use replicas of Apple hardware products. **Why:** Apple states its products are copyrighted and cannot be reproduced in app icons. **Kind:** business-policy

### Visual effects
- **HIG-app-icons-19** Leave blurs, specular highlights, drop shadows between layers, bevels and glows to the system; if you add custom effects, do so intentionally and test them in Icon Composer and on devices. **Why:** The system applies these effects dynamically; custom effects are static and can interfere with the system's. **Kind:** system-behaviour
- **HIG-app-icons-20** Group layers when an effect should apply to several layers at once. **Why:** System effects normally apply per layer; groups allow group-level effects and extra Liquid Glass options. **Kind:** system-behaviour

### Appearances
- **HIG-app-icons-21** Design for the default, dark, clear and tinted Home Screen icon appearances. **Why:** People choose the appearance, for example to complement their wallpaper; the system generates any variant you do not provide. **Kind:** system-behaviour
- **HIG-app-icons-22** Keep the icon's core visual features the same in every appearance and avoid variants that swap elements in and out. **Why:** Swapping elements may make it harder for people to find the app when they change appearance. **Kind:** usability
- **HIG-app-icons-23** Design dark and tinted icons that fit beside system app icons and widgets, remembering that dark icons are more subdued and clear and tinted ones more so. **Why:** A great icon stays "visible, legible, and recognizable" in every variant. **Kind:** aesthetic
- **HIG-app-icons-24** Base the dark icon on the light one, using complementary colours and avoiding excessively bright images. **Why:** Apple says colour backgrounds generally give the greatest contrast in dark icons. **Kind:** aesthetic
- **HIG-app-icons-25** Consider offering alternate app icons chosen in the app's settings, each closely related to the content and not mistakable for another app. **Why:** People can personalise (for example, a team icon in a sports app) without losing recognition. **Kind:** usability
- **HIG-app-icons-26** Give each alternate icon its own dark, clear and tinted variants and ensure all alternate and variant icons follow the App Review Guidelines. **Why:** Apple requires the variants and subjects all icons to app review. **Kind:** business-policy

### Specifications
- **HIG-app-icons-27** Build the icon to the platform's layout specification. **Why:** The system scales the icon automatically for smaller placements such as Settings and notifications. **Kind:** system-behaviour **Values:** see table below; colour spaces supported are sRGB (colour), Gray Gamma 2.2 (greyscale) and Display P3 (wide gamut)

| Platform | Layout shape | Shape after masking | Layout size | Style | Appearances |
| --- | --- | --- | --- | --- | --- |
| iOS, iPadOS | Square | Rounded rectangle (square) | 1024x1024 px | Layered | Default, dark, clear light, clear dark, tinted light, tinted dark |

### Platform considerations
- No additional considerations for iOS or iPadOS.

## Branding (`branding`)
Source: https://developer.apple.com/design/human-interface-guidelines/branding

### Best practices
- **HIG-branding-01** Express brand identity so the app is recognisable while still feeling at home on the platform. **Why:** People get a consistent experience. **Kind:** expectation
- **HIG-branding-02** Use the brand's voice and tone in all written communication. **Why:** none stated beyond expressing the brand. **Kind:** aesthetic
- **HIG-branding-03** Apply the accent (brand) colour sparingly: minimise it on controls and reserve it for primary actions or status indicators such as unread badges or the selected tab's icon. **Why:** Overuse "can overwhelm your interface and dilute its impact". **Kind:** aesthetic
- **HIG-branding-04** To express the brand through colour, consider placing it in the content layer. **Why:** There it scrolls beneath Liquid Glass controls, which pick the colour up dynamically. **Kind:** system-behaviour
- **HIG-branding-05** If using a custom brand font, make sure it is legible at all sizes and supports bold text and Dynamic Type. **Why:** Legibility and support for accessibility features. **Kind:** accessibility
- **HIG-branding-06** Consider a custom font for headlines and subheadings with system fonts for body copy and captions. **Why:** Apple says the system fonts are designed for optimal legibility at small sizes. **Kind:** usability
- **HIG-branding-07** Express the brand with familiar components; if you customise a component's look, keep its sizing, placement and behaviour familiar. **Why:** Known components make the experience feel "immediately reliable and familiar" and let people focus on the app's own content and features. **Kind:** expectation
- **HIG-branding-08** Make branding defer to content and incorporate it unobtrusively. **Why:** Screen space spent only on a brand asset leaves less room for content people care about, and branding can distract. **Kind:** usability
- **HIG-branding-09** Use standard patterns consistently: put UI in expected locations, use standard symbols for common actions and follow conventions for navigation and modality. **Why:** Familiar behaviours keep even a highly stylised interface approachable and comfortable. **Kind:** expectation
- **HIG-branding-10** Do not show the logo throughout the app unless it is essential for context. **Why:** Apple says people "seldom need to be reminded which app they're using", and the space is better used for information and controls. **Kind:** usability
- **HIG-branding-11** Do not use the launch screen as a branding opportunity; consider a welcome or onboarding screen that carries the branding instead. **Why:** A launch screen disappears too quickly to convey any information. **Kind:** system-behaviour
- **HIG-branding-12** Follow Apple's trademark guidelines: Apple trademarks must not appear in the app name or images. **Why:** Apple's trademark rules. **Kind:** business-policy

### Platform considerations
- No additional considerations for iOS or iPadOS.

## Color (`color`)
Source: https://developer.apple.com/design/human-interface-guidelines/color

### Overview
- **HIG-color-01** Use colour judiciously. **Why:** Apple says well-judged colour improves communication, evokes the brand, gives visual continuity, conveys status and feedback, and helps people understand information. **Kind:** usability
- **HIG-color-02** Use system colours as the convenient default. **Why:** They look good on various backgrounds and appearance modes, adapt automatically to vibrancy and accessibility settings, and make the app feel at home on the device. **Kind:** system-behaviour

### Best practices
- **HIG-color-03** Do not use the same colour to mean different things; be consistent, especially where colour signals status or interactivity. **Why:** For example, using the colour that marks interactive borderless buttons on noninteractive text "is confusing". **Kind:** usability
- **HIG-color-04** Make all colours work in light, dark and increased-contrast contexts; for each custom colour supply light and dark variants plus an increased-contrast option for each with significantly more visual differentiation. **Why:** System colours shift subtly by appearance to keep differentiation and contrast, and far more with Increase Contrast on; custom colours must do the same. **Kind:** accessibility **Evidence:** AX-01 agrees (check both themes and Increase Contrast)
- **HIG-color-05** Provide both light and dark colours even if the app ships in a single appearance. **Why:** Liquid Glass adapts between light and dark contexts and needs both. **Kind:** system-behaviour
- **HIG-color-06** Test the colour scheme under varied lighting and tune it for the majority of use cases. **Why:** Apple says colours look darker and more muted in bright surroundings and brighter and more saturated in dark ones. **Kind:** usability
- **HIG-color-07** Test on different devices. **Why:** Displays differ; True Tone, for example, shifts the white point with ambient light. Reading, photo, video and gaming apps can strengthen or weaken this by setting a white point adaptivity style. **Kind:** system-behaviour
- **HIG-color-08** Consider how artwork and translucency affect nearby colours and adjust them where needed. **Why:** Doing so keeps visual continuity and stops elements becoming "overpowering or underwhelming"; colours also look different behind or on translucent elements such as toolbars. **Kind:** aesthetic
- **HIG-color-09** If people choose colours in the app, prefer the system colour picker. **Why:** It gives a consistent experience and lets people save colours they can reach from any app. **Kind:** expectation

### Inclusive color
- **HIG-color-10** Do not rely on colour alone to distinguish objects, show interactivity or communicate essential information; give the same information another way, such as text labels or glyph shapes. **Why:** People with colour blindness or other visual disabilities can then understand it. **Kind:** accessibility **Evidence:** AX-05 agrees (colour never the only signal)
- **HIG-color-11** Avoid colours that make content hard to perceive. **Why:** Insufficient contrast makes icons and text blend into the background, and colour-blind people may not distinguish some combinations. **Kind:** accessibility **Evidence:** AX-01 agrees (direction only; no ratio on this page)
- **HIG-color-12** Consider how colours are perceived in other countries and cultures. **Why:** Meanings differ; Apple's example is red signalling danger in some cultures and having positive connotations in others. **Kind:** usability

### System colors
- **HIG-color-13** Do not hard-code system colour values; apply system colours through the APIs. **Why:** Documented values are for reference and the actual values "may fluctuate from release to release". **Kind:** system-behaviour
- **HIG-color-14** Do not redefine the semantic meaning of dynamic system colours (for example, separator colour as text colour). **Why:** Using them as intended keeps the experience consistent and the interface looking right when the platform's appearance changes. **Kind:** expectation

### Liquid Glass color
- **HIG-color-15** Apply colour sparingly to Liquid Glass and to symbols or text on it, reserving it for elements that benefit from emphasis such as status indicators or primary actions. **Why:** Liquid Glass has no colour of its own and takes on colour from the content behind it; colour is a tool for emphasis. **Kind:** aesthetic
- **HIG-color-16** To emphasise a primary action, colour the control's background rather than its symbol or text, and do not colour the backgrounds of multiple controls. **Why:** This is how the system styles prominent buttons (accent colour on the background) to draw attention. **Kind:** expectation
- **HIG-color-17** Where the app has colourful backgrounds or visually rich content, keep toolbars and tab bars monochromatic or choose an accent colour with enough visual differentiation. **Why:** Too much colour "can be overwhelming" and make control labels harder to read. **Kind:** usability
- **HIG-color-18** Where content and backgrounds are mainly monochromatic, consider the brand colour as the accent colour. **Why:** It tailors the experience and reflects the company's identity. **Kind:** aesthetic
- **HIG-color-19** Watch where colour sits in the content layer: avoid similar colours overlapping between content and controls, and make sure the default or resting state (such as the top of a scrollable screen) is clearly legible. **Why:** To maintain sufficient contrast, even though colourful content may pass under controls intermittently. **Kind:** usability
- Related system behaviour stated by Apple: on small elements such as toolbars and tab bars, Liquid Glass switches between light and dark to suit the content beneath, with symbols and text following a monochromatic scheme; on larger elements such as sidebars it appears more opaque to preserve legibility.

### Color management
- **HIG-color-20** Apply colour profiles to images. **Why:** Profiles help colours appear as intended on different displays; Apple says sRGB produces accurate colours on most displays. **Kind:** system-behaviour
- **HIG-color-21** Use wide colour on compatible displays; where appropriate use the Display P3 profile at 16 bits per pixel (per channel) and export as PNG. **Why:** P3 gives richer, more saturated colour, making photos and video more lifelike and status indicators potentially more meaningful. **Kind:** aesthetic **Values:** Display P3, 16 bits per pixel (per channel), PNG
- **HIG-color-22** Provide colour-space-specific image and colour variants when needed. **Why:** Very similar P3 colours can be hard to tell apart on sRGB displays and P3 gradients can look clipped. **Kind:** system-behaviour

### Platform considerations: iOS, iPadOS
- **HIG-color-23** Use the grouped background colours (systemGroupedBackground, secondarySystemGroupedBackground, tertiarySystemGroupedBackground) with a grouped table view, and the system set (systemBackground, secondarySystemBackground, tertiarySystemBackground) otherwise. **Why:** The two sets of dynamic backgrounds exist to convey a hierarchy of information. **Kind:** system-behaviour
- **HIG-color-24** Use primary for the overall view, secondary for grouping content within it, and tertiary for grouping within secondary elements. **Why:** The variants indicate hierarchy. **Kind:** expectation
- **HIG-color-25** Use the dynamic foreground colours for their defined purposes. **Why:** Each dynamic colour is defined by purpose, not appearance, and adapts to light and dark contexts. **Kind:** system-behaviour **Values:** see table below

| Colour | Use for | UIKit API |
| --- | --- | --- |
| Label | Text label with primary content | label |
| Secondary label | Text label with secondary content | secondaryLabel |
| Tertiary label | Text label with tertiary content | tertiaryLabel |
| Quaternary label | Text label with quaternary content | quaternaryLabel |
| Placeholder text | Placeholder text in controls or text views | placeholderText |
| Separator | Separator that lets some underlying content show | separator |
| Opaque separator | Separator that lets no underlying content show | opaqueSeparator |
| Link | Text that functions as a link | link |

### Specifications
- The page lists system colours by name: Red, Orange, Yellow, Green, Mint, Teal, Cyan, Blue, Indigo, Purple, Pink, Brown (SwiftUI: red, orange, yellow, green, mint, teal, cyan, blue, indigo, purple, pink, brown), and the iOS/iPadOS system greys: Gray, Gray (2) to Gray (6) (UIKit: systemGray, systemGray2 to systemGray6; the SwiftUI equivalent of systemGray is gray). Each has default light, default dark, increased-contrast light and increased-contrast dark values, but those values are shown as swatches and are not present in the downloaded text, so none are recorded here.

## Dark Mode (`dark-mode`)
Source: https://developer.apple.com/design/human-interface-guidelines/dark-mode

### Overview
- **HIG-dark-mode-01** Respect the systemwide Dark Mode preference. **Why:** Apple says people "often choose Dark Mode as their default interface style" and generally expect every app to respect it; Apple describes Dark Mode as a comfortable viewing experience for low-light environments. **Kind:** expectation **Evidence:** RT-15 agrees on following the system setting; RT-15 narrower/broader on the comfort claim (measured strain did not differ by polarity; dark-on-light reads better, most of all for small text and in dim rooms); AX-07 narrower/broader (no usage figure given by Apple)

### Best practices
- **HIG-dark-mode-02** Do not offer an app-specific appearance setting. **Why:** It makes people adjust more than one setting, and they "may think your app is broken" if it ignores the systemwide choice. **Kind:** expectation **Evidence:** RT-15 agrees (follow the system setting)
- **HIG-dark-mode-03** Make sure the app looks good in both appearance modes. **Why:** People can also choose Auto, which switches appearance during the day, possibly while the app is running. **Kind:** system-behaviour
- **HIG-dark-mode-04** Test that content stays comfortably legible in both modes, including Dark Mode with Increase Contrast and Reduce Transparency on, separately and together. **Why:** Dark text on a dark background can become less legible, and Increase Contrast in Dark Mode can reduce contrast between dark text and a dark background; Apple says such text may be readable with strong vision but "could be illegible for many". **Kind:** accessibility **Evidence:** RT-15 agrees (re-test text in dark theme); AX-01 agrees
- **HIG-dark-mode-05** Only in rare cases use a permanently dark interface, for example for immersive media viewing. **Why:** A dark UI recedes and helps people focus on the media. **Kind:** usability

### Dark Mode colors
- **HIG-dark-mode-06** Do not assume dark colours are inversions of light ones. **Why:** The Dark Mode palette has dimmer backgrounds and brighter foregrounds, and only some colours are inverted. **Kind:** system-behaviour
- **HIG-dark-mode-07** Use colours that adapt to the current appearance: semantic colours, or custom Color Set assets with bright and dim variants; avoid hard-coded or non-adaptive colours. **Why:** Semantic colours adapt automatically. **Kind:** system-behaviour
- **HIG-dark-mode-08** Keep contrast sufficient in all appearances: never below 4.5:1, and for custom foreground and background colours strive for 7:1, especially for small text. **Why:** The ratio makes foreground content stand out and helps meet recommended accessibility guidelines; system colours help achieve a good ratio. **Kind:** accessibility **Values:** minimum 4.5:1; 7:1 target for custom colours, especially small text **Evidence:** AX-01 agrees on 4.5:1 and adds a 7:1 target (the WCAG AAA figure); RT-15 agrees (small text needs extra help in dark mode)
- **HIG-dark-mode-09** Consider slightly darkening content images that have white backgrounds. **Why:** It stops the background "glowing" against the surrounding dark interface. **Kind:** aesthetic

### Icons and images
- **HIG-dark-mode-10** Use SF Symbols wherever possible. **Why:** They adapt to Dark Mode automatically and work in both modes when tinted with dynamic colours or given vibrancy. **Kind:** system-behaviour
- **HIG-dark-mode-11** Design separate light and dark interface icons where necessary. **Why:** An icon may need an outline or border to contrast with one background and not the other. **Kind:** aesthetic
- **HIG-dark-mode-12** Make sure full-colour images and icons look good in both appearances; reuse one asset if it works in both, otherwise modify it or supply light and dark assets combined in an asset catalog. **Why:** none stated beyond looking good in both modes. **Kind:** aesthetic

### Text
- **HIG-dark-mode-13** Use the system label colours (primary, secondary, tertiary, quaternary) for labels. **Why:** They adapt automatically to light and dark. **Kind:** system-behaviour
- **HIG-dark-mode-14** Use system views for text fields and text views instead of drawing text yourself. **Why:** System views make text look good on all backgrounds and adjust for vibrancy; the system uses vibrancy and increased contrast to keep text legible on dark backgrounds. **Kind:** system-behaviour

### Platform considerations: iOS, iPadOS
- **HIG-dark-mode-15** Prefer the system background colours in Dark Mode. **Why:** The system switches between dimmer base and brighter elevated backgrounds so that foreground interfaces (popovers, modal sheets) appear to advance, and uses elevated colours to separate apps and windows in multitasking; a custom background can make these distinctions harder to perceive. **Kind:** system-behaviour

## Icons (`icons`)
Source: https://developer.apple.com/design/human-interface-guidelines/icons

### Overview
- **HIG-icons-01** Make each interface icon express a single concept with streamlined shapes and touches of colour, unlike the richer detail allowed in app icons. **Why:** Icons help people understand the items, actions and modes they can choose, and an effective one is understood instantly. **Kind:** usability

### Best practices
- **HIG-icons-02** Create a recognisable, highly simplified design that uses familiar visual metaphors directly related to the action or content. **Why:** Too many details can make an icon "confusing or unreadable"; a simple, universal design is recognised quickly. **Kind:** usability
- **HIG-icons-03** Keep all interface icons consistent in size, level of detail, stroke weight and perspective, adjusting dimensions for visual weight where needed. **Why:** So the icons appear visually consistent with one another. **Kind:** aesthetic
- **HIG-icons-04** Generally match the weight of icons to adjacent text. **Why:** Equal weight gives a consistent appearance and level of emphasis, unless you mean to emphasise one of them. **Kind:** aesthetic
- **HIG-icons-05** Add padding to a custom icon where needed for optical alignment. **Why:** Asymmetric icons can look unbalanced when centred geometrically; the adjustments are small but, Apple says, have a big effect on appearance. **Kind:** aesthetic
- **HIG-icons-06** Provide a selected-state version of an icon only if necessary. **Why:** Standard components such as toolbars, tab bars and buttons update the selected appearance automatically. **Kind:** system-behaviour
- **HIG-icons-07** Use inclusive images: prefer gender-neutral human figures and avoid images that are hard to recognise across cultures or languages. **Why:** Icons should be understandable and welcoming to everyone. **Kind:** usability
- **HIG-icons-08** Include text in an icon only when it is essential to the meaning; localise any characters, represent passages of text abstractly, and supply a flipped version for right-to-left contexts. **Why:** A character can be the most direct way to convey some concepts, such as text formatting. **Kind:** usability
- **HIG-icons-09** Use a vector format such as PDF or SVG for custom interface icons, or create a custom SF Symbol with a scale that matches adjacent text. **Why:** The system scales vectors automatically for high-resolution displays; PNG does not scale, so several versions would be needed. **Kind:** system-behaviour
- **HIG-icons-10** Provide alternative text labels (accessibility descriptions) for custom interface icons. **Why:** VoiceOver uses them to describe what is on screen, simplifying navigation for people with visual disabilities. **Kind:** accessibility **Evidence:** AX-04 agrees (accessible name for every icon control)
- **HIG-icons-11** Avoid replicas of Apple hardware; if hardware must be shown, use only the images in Apple Design Resources or the matching SF Symbols. **Why:** Hardware designs change often and can make the interface look dated. **Kind:** aesthetic

### Standard icons
- **HIG-icons-12** Use the SF Symbols below for common actions in menus, toolbars, buttons and elsewhere. **Why:** Apple offers them as the icons for common actions across its platforms; no further reason stated on this page. **Kind:** expectation **Values:** see table below (a blank symbol cell is blank in the downloaded text)

| Group | Action | Symbol name |
| --- | --- | --- |
| Editing | Cut | `scissors` |
| Editing | Copy | `document.on.document` |
| Editing | Paste | `document.on.clipboard` |
| Editing | Done | `checkmark` |
| Editing | Save | |
| Editing | Cancel | `xmark` |
| Editing | Close | |
| Editing | Delete | `trash` |
| Editing | Undo | `arrow.uturn.backward` |
| Editing | Redo | `arrow.uturn.forward` |
| Editing | Compose | `square.and.pencil` |
| Editing | Duplicate | `plus.square.on.square` |
| Editing | Rename | `pencil` |
| Editing | Move to | `folder` |
| Editing | Folder | |
| Editing | Attach | `paperclip` |
| Editing | Add | `plus` |
| Editing | More | `ellipsis` |
| Selection | Select | `checkmark.circle` |
| Selection | Deselect | `xmark` |
| Selection | Close | |
| Selection | Delete | `trash` |
| Text formatting | Superscript | `textformat.superscript` |
| Text formatting | Subscript | `textformat.subscript` |
| Text formatting | Bold | `bold` |
| Text formatting | Italic | `italic` |
| Text formatting | Underline | `underline` |
| Text formatting | Align Left | `text.alignleft` |
| Text formatting | Center | `text.aligncenter` |
| Text formatting | Justified | `text.justify` |
| Text formatting | Align Right | `text.alignright` |
| Search | Search | `magnifyingglass` |
| Search | Find | `text.page.badge.magnifyingglass` |
| Search | Find and Replace | |
| Search | Find Next | |
| Search | Find Previous | |
| Search | Use Selection for Find | |
| Search | Filter | `line.3.horizontal.decrease` |
| Sharing and exporting | Share | `square.and.arrow.up` |
| Sharing and exporting | Export | |
| Sharing and exporting | Print | `printer` |
| Users and accounts | Account | `person.crop.circle` |
| Users and accounts | User | |
| Users and accounts | Profile | |
| Ratings | Dislike | `hand.thumbsdown` |
| Ratings | Like | `hand.thumbsup` |
| Layer ordering | Bring to Front | `square.3.layers.3d.top.filled` |
| Layer ordering | Send to Back | `square.3.layers.3d.bottom.filled` |
| Layer ordering | Bring Forward | `square.2.layers.3d.top.filled` |
| Layer ordering | Send Backward | `square.2.layers.3d.bottom.filled` |
| Other | Alarm | `alarm` |
| Other | Archive | `archivebox` |
| Other | Calendar | `calendar` |

### Platform considerations
- No additional considerations for iOS or iPadOS.

## Images (`images`)
Source: https://developer.apple.com/design/human-interface-guidelines/images

### Resolution
- **HIG-images-01** Supply high-resolution assets for every bitmap image on every supported device, marking the scale factor in the filename ("@1x", "@2x", "@3x"). **Why:** A point maps to a number of pixels that varies with display resolution, and higher pixel densities need images with more pixels. **Kind:** system-behaviour **Values:** see table below

| Platform | Scale factors |
| --- | --- |
| iPadOS | @2x |
| iOS | @2x and @3x |

- **HIG-images-02** Generally design images at the lowest resolution and scale up, placing vector control points at whole values. **Why:** Points aligned at 1x stay aligned to the raster grid at 2x and 3x because those are multiples of 1x. **Kind:** system-behaviour

### Formats
- **HIG-images-03** Use the recommended format for each image type. **Why:** none stated. **Kind:** none **Values:** see table below

| Image type | Format |
| --- | --- |
| Bitmap or raster work | De-interlaced PNG files |
| PNG graphics that don't require full 24-bit color | An 8-bit color palette |
| Photos | JPEG files, optimized as necessary, or HEIC files |
| Stereo or spatial photos | Stereo HEIC |
| Flat icons, interface icons, and other flat artwork that requires high-resolution scaling | PDF or SVG files |

### Best practices
- **HIG-images-04** Include a colour profile with each image. **Why:** Profiles help colours appear as intended on different displays. **Kind:** system-behaviour
- **HIG-images-05** Always test images on a range of actual devices. **Why:** An image that looks right at design time may look pixelated, stretched or compressed on devices. **Kind:** aesthetic

### Platform considerations
- No additional considerations for iOS or iPadOS.

## Inclusion (`inclusion`)
Source: https://developer.apple.com/design/human-interface-guidelines/inclusion

### Overview
- **HIG-inclusion-01** Prioritise respectful communication and present content and functionality so that everyone can access and understand it. **Why:** Apple frames this as putting people first. **Kind:** usability
- **HIG-inclusion-02** Treat inclusive design as iterative: examine your assumptions about how others think and feel and stay open to evolving understanding. **Why:** Apple says it takes time to get right. **Kind:** usability

### Inclusive by design
- **HIG-inclusion-03** Investigate people's goals and perspectives, using empathy across characteristics such as age, gender and gender identity, race and ethnicity, sexuality, physical and cognitive attributes, disability (permanent, temporary, situational), language and culture, religion, education, political or philosophical opinions, and social and economic context. **Why:** It shows how people with different perspectives may respond; a word or image may be incomprehensible or carry an unintended meaning for some. **Kind:** usability
- **HIG-inclusion-04** Do not frame the work as only a search for offensive content. **Why:** An inoffensive app "isn't necessarily an inclusive one"; a focus on inclusion avoids offence and also creates a welcoming experience. **Kind:** usability

### Welcoming language
- **HIG-inclusion-05** Use plain, inclusive language and review copy so that tone and wording do not exclude people. **Why:** Plain language welcomes everyone and helps them understand the app. **Kind:** usability **Evidence:** RT-09 agrees in direction (plain, concise copy); Apple cites no data
- **HIG-inclusion-06** Consider the tone of copy from different perspectives; be clear, direct and respectful. **Why:** Style communicates almost as much as the words; an academic tone, for example, can suggest only the highly educated are welcome. **Kind:** usability
- **HIG-inclusion-07** Address people directly as "you" and "your" rather than "the user" or "the player". **Why:** Indirect reference can make the experience feel "distant and unwelcoming". **Kind:** usability
- **HIG-inclusion-08** Consider reserving "we" and "our" for the software or company. **Why:** Otherwise the words can imply a personal relationship that people may find insulting or condescending. **Kind:** usability
- **HIG-inclusion-09** Do not use specialised or technical terms without defining them, and make definitions easy to look up. **Why:** Such terms exclude people who do not know them, and plain language is easier to read and translate even for those who do. **Kind:** usability
- **HIG-inclusion-10** Replace colloquial expressions with plain language. **Why:** They are often culture-specific, hard to translate, may have exclusionary origins, and exclude anyone who does not understand them. **Kind:** usability
- **HIG-inclusion-11** Think carefully before using humour. **Why:** Humour is subjective and hard to translate; it can confuse people who miss it, irritate people who meet it repeatedly, and insult people who read it differently. **Kind:** usability

### Being approachable
- **HIG-inclusion-12** Do not require particular skills or knowledge before use; present a clear, straightforward interface. **Why:** An approachable app also gives people a clear path to deeper understanding over time. **Kind:** usability
- **HIG-inclusion-13** Build in ways to learn the app, such as an onboarding flow that new people can follow step by step and others can skip. **Why:** It helps newcomers while letting others go straight to the content they want. **Kind:** usability **Evidence:** NG-17 narrower/broader (Apple endorses skippable onboarding; NG-17 found no benefit from a first-launch card tutorial)

### Gender identity
- **HIG-inclusion-14** Avoid unnecessary references to specific genders in copy, using gender-neutral nouns and avoiding gendered singular pronouns. **Why:** It helps everyone feel welcome and keeps sentences inclusive when localised into languages with gendered pronouns. **Kind:** usability
- **HIG-inclusion-15** Avoid referencing a specific gender in avatars, emoji, glyphs or game characters, and prefer giving people tools to customise them. **Why:** To welcome everyone. **Kind:** usability
- **HIG-inclusion-16** Use a nongendered human image for a generic person; SF Symbols provides nongendered figure and person glyphs. **Why:** It reinforces that a generic person means human, not man or woman. **Kind:** usability
- **HIG-inclusion-17** Ask for gender only if required (for example for health or legal reasons); if so, consider inclusive options such as nonbinary, self-identify and decline to state, and consider letting people give their pronouns. **Why:** Apple says most apps do not need to know a person's gender; pronouns let you address people properly. **Kind:** privacy-trust

### People and settings
- **HIG-inclusion-18** Portray a range of human characteristics and activities in copy and images. **Why:** Apple says people who recognise others like themselves are less likely to feel excluded and more likely to think they will benefit. **Kind:** usability
- **HIG-inclusion-19** Avoid stereotypical depictions of occupations and behaviours. **Why:** They may perpetuate real-world racial or gender stereotypes. **Kind:** usability
- **HIG-inclusion-20** Review the settings and objects shown; prefer places, homes, activities and items that are familiar and relatable to most people. **Why:** Showing high affluence, for example, can be unwelcoming and seem out of touch. **Kind:** usability

### Avoiding stereotypes
- **HIG-inclusion-21** Become aware of your own biases and generalisations so you can see where they shape design decisions. **Why:** Decisions based on stereotypes or assumptions inevitably exclude, because generalisations cannot reflect human diversity. **Kind:** usability
- **HIG-inclusion-22** Do not assume a narrow definition of family (or similar concepts) in copy and images. **Why:** It excludes everyone whose family is different. **Kind:** usability
- **HIG-inclusion-23** Base prompts such as security questions on universal human experiences rather than culture- or capability-specific ones (college, first car, seeing a rainbow). **Why:** A context-specific experience is useless to anyone who does not share that context and effectively excludes them. **Kind:** usability

### Accessibility
- **HIG-inclusion-24** Support Apple's accessibility features, such as VoiceOver, Display Accommodations, closed captioning, Switch Control and Speak Screen. **Why:** People rely on them to customise their devices for individual needs. **Kind:** accessibility
- **HIG-inclusion-25** Do not assume a disability would stop someone wanting to use the app. **Why:** Such assumptions lead to designs that limit the potential audience. **Kind:** accessibility
- **HIG-inclusion-26** Remember that each disability is a spectrum and that everyone can experience disability, including temporary and situational forms. **Why:** Apple notes most people experience disabilities with age, and temporary or situational ones can affect anyone. **Kind:** accessibility
- **HIG-inclusion-27** Avoid images and language that exclude people with disabilities; include them when representing a variety of people, and avoid language that uses a disability to express a negative quality. **Why:** To welcome people of all abilities. **Kind:** accessibility
- **HIG-inclusion-28** Write about people with disabilities people-first, and find out how a specific person or community self-identifies. **Why:** none stated. **Kind:** none
- **HIG-inclusion-29** Prioritise simplicity and perceivability: familiar, consistent interactions and content perceivable by sight, hearing or touch. **Why:** Tasks stay simple and everyone can perceive the content. **Kind:** accessibility

### Languages
- **HIG-inclusion-30** Internationalise the software and provide translated text and resources for specific locales. **Why:** People expect to choose a language for text and a region for formatting dates, times and money. **Kind:** expectation
- **HIG-inclusion-31** Use SF Symbols for glyphs. **Why:** It can streamline localisation: there are language-specific glyphs and glyphs for both left-to-right and right-to-left contexts. **Kind:** system-behaviour
- **HIG-inclusion-32** Find out how people respond to specific colours in each supported locale and make colour communicate the same thing in each localised version. **Why:** Colours have strong culture-specific meanings; Apple's example is white signifying death or grief in some places and purity or peace in others. **Kind:** usability

### Platform considerations
- No additional considerations for iOS or iPadOS.

## Layout (`layout`)
Source: https://developer.apple.com/design/human-interface-guidelines/layout

### Overview
- **HIG-layout-01** Use a consistent layout that adapts across display sizes, orientations and multitasking configurations. **Why:** It helps people understand the content from first launch; familiar relationships between controls and content let people find and use features right away. **Kind:** usability

### Visual hierarchy
- **HIG-layout-02** Order content by importance, placing the most important items near the top and leading side. **Why:** Apple says people "often start by viewing content in reading order", top to bottom and leading to trailing. **Kind:** usability
- **HIG-layout-03** Prefer standard system components to support right-to-left languages. **Why:** They adapt automatically to each language's natural reading order. **Kind:** system-behaviour
- **HIG-layout-04** Align elements and use indentation to convey hierarchy. **Why:** Alignment makes content easier to scan and to track while scrolling; Apple says people assume aligned items are related and see indented items as subordinate. **Kind:** usability
- **HIG-layout-05** Group related items using negative space, container shapes or separator lines. **Why:** Grouping shows which elements are related and which are not. **Kind:** usability
- **HIG-layout-06** Use progressive disclosure (disclosure triangles, menus, nested views, scrollable sections) to limit what is shown initially. **Why:** Too much content and too many choices make it harder to find information quickly and to understand the available choices. **Kind:** usability
- **HIG-layout-07** Differentiate controls from content using Liquid Glass, with a scroll edge effect rather than a solid or semi-opaque background beneath controls. **Why:** It gives controls a distinct appearance and visually lifts them above content. **Kind:** aesthetic
- **HIG-layout-08** Extend full-screen background content beneath sidebars, toolbars and tab bars; where components would cover important parts of an image, use a background extension effect. **Why:** The background then fills the whole screen or window; the effect mirrors and blurs the image beneath adjacent components. **Kind:** aesthetic

### Adaptability
- **HIG-layout-09** Use SwiftUI or Auto Layout to adapt to size classes, screen sizes, orientations and aspect ratios, the Dynamic Island, external displays, Display Zoom, resizable windows, text-size changes and locale features (layout direction, formatting, font variation, text length). **Why:** The system defines these characteristics and they affect how the app looks. **Kind:** system-behaviour
- **HIG-layout-10** Design a layout that adapts gracefully and consistently, respecting system safe areas, margins and guides. **Why:** People expect the experience to stay familiar when they rotate the device, resize a window, add a display or change device. **Kind:** expectation
- **HIG-layout-11** Even if the app is locked to one orientation (such as a landscape-only game), make the interface resize well. **Why:** For the best experience across devices and window sizes. **Kind:** usability **Evidence:** AX-11 conflicts in part (Apple treats orientation lock as acceptable for some apps; AX-11 says do not lock unless essential)
- **HIG-layout-12** Accommodate larger text: stack horizontally adjacent views vertically, let rows and containers grow in height, and allow single-line rows to become multi-line. **Why:** People enlarge text for readability; apps that ignore the setting can be "difficult or impossible to use" for those who rely on it. **Kind:** accessibility **Evidence:** AX-06 agrees (no clipping or overlap at large text sizes)
- **HIG-layout-13** Preview the app on multiple devices, size classes, localisations and text sizes, starting with the largest and smallest layouts. **Why:** Testing reveals clipping and other layout issues; starting with the extremes streamlines the process. **Kind:** usability
- **HIG-layout-14** Scale background artwork to fill the screen rather than changing its aspect ratio, and let it extend beyond the usual visible area. **Why:** A different aspect ratio can leave artwork cropped, letterboxed or pillarboxed, and windows can be very wide or very tall. **Kind:** aesthetic

### Size classes
- **HIG-layout-15** Base layout decisions on size classes, not device type or orientation. **Why:** Size classes describe the space actually available; orientation and idiom do not. They also cover resizable windows on iPad and iPhone Mirroring. **Kind:** system-behaviour
- **HIG-layout-16** Consider every combination of size classes, in portrait and landscape aspect ratios. **Why:** A layout made for one combination can waste or lack space in another when a window is resized. **Kind:** usability
- **HIG-layout-17** Keep functionality the same as size classes change; change only how much of it is visible (for example, tab bar to sidebar, or surfacing items from an overflow menu). **Why:** Apple says not to change what the app does based on the space it occupies; no further reason stated. **Kind:** expectation
- **HIG-layout-18** Keep the layout recognisable and familiar to the platform when resized. **Why:** The idiom (the device type the app is made for) stays the same even when size classes change. **Kind:** expectation

### Guides and safe areas
- **HIG-layout-19** Use system layout guides to apply standard margins and restrict text width. **Why:** Apple says the guides restrict text width "for optimal readability". **Kind:** usability
- **HIG-layout-20** Respect the safe area. **Why:** It ensures system UI and hardware features such as the Dynamic Island do not obstruct content and controls. **Kind:** system-behaviour

### Platform considerations
- No additional considerations for iOS or iPadOS.

## Materials (`materials`)
Source: https://developer.apple.com/design/human-interface-guidelines/materials

### Overview
- **HIG-materials-01** Use materials to separate foreground elements (text, controls) from background elements (content, solid colours). **Why:** Letting colour pass from background to foreground establishes visual hierarchy and helps people "retain a sense of place". **Kind:** usability

### Liquid Glass
- **HIG-materials-02** Do not use Liquid Glass in the content layer; use standard materials there. Exception: controls with a transient interactive element (sliders, toggles) take on Liquid Glass while activated. **Why:** Liquid Glass works best as a clear distinction between interactive elements and content; in the content layer it adds needless complexity and a confusing hierarchy. **Kind:** usability
- **HIG-materials-03** Apply Liquid Glass effects to custom controls sparingly, limited to the most important functional elements. **Why:** Standard components get the material automatically; overuse in custom controls distracts from the content the material is meant to highlight. **Kind:** usability
- **HIG-materials-04** Use the clear variant only for components over visually rich backgrounds such as photos and video. **Why:** Clear is highly translucent and keeps rich content prominent; elsewhere legibility suffers. **Kind:** usability
- **HIG-materials-05** Use the regular variant when background content might cause legibility problems or the component has a lot of text (alerts, sidebars, popovers). **Why:** Regular blurs and adjusts the luminosity of the background to keep foreground text legible; scroll edge effects add further blur and reduced opacity. **Kind:** usability
- **HIG-materials-06** Behind clear Liquid Glass, consider a dark dimming layer of 35% opacity when the underlying content is bright; none is needed when content is dark enough or standard AVKit playback controls supply their own. **Why:** For "optimal contrast and legibility". **Kind:** usability **Values:** 35% opacity dimming layer
- System behaviour stated by Apple: the appearance of both variants can change with settings, such as a preferred Liquid Glass look or accessibility settings that reduce transparency or increase contrast.

### Standard materials
- **HIG-materials-07** Use standard materials and effects to give structure to the content beneath Liquid Glass. **Why:** They help with visual differentiation within the content layer. **Kind:** aesthetic
- **HIG-materials-08** Choose a material or effect by its semantic meaning and recommended use, not by the colour it seems to impart. **Why:** System settings can change a material's appearance and behaviour. **Kind:** system-behaviour
- **HIG-materials-09** Use system-defined vibrant colours on top of any material. **Why:** They keep content legible, so colours do not look too dark, bright, saturated or low in contrast in different contexts. **Kind:** usability
- **HIG-materials-10** Weigh contrast and visual separation when choosing material thickness. **Why:** Thicker, more opaque materials give better contrast for text and fine features; thinner, more translucent ones help people keep their context by showing the background. **Kind:** usability

### Platform considerations: iOS, iPadOS
- **HIG-materials-11** Use the four standard materials (ultra-thin, thin, regular (default), thick) in the content layer. **Why:** They create visual distinction. **Kind:** system-behaviour **Values:** four materials: ultra-thin, thin, regular (default), thick
- **HIG-materials-12** Use the vibrancy levels defined for labels, fills and separators on each material. **Why:** They are designed to work with each material; the level name indicates relative contrast, default being highest and quaternary lowest. **Kind:** system-behaviour **Values:** labels: label (default), secondaryLabel, tertiaryLabel, quaternaryLabel; fills: fill (default), secondaryFill, tertiaryFill; separator: one level
- **HIG-materials-13** Generally avoid the quaternary label vibrancy on thin and ultraThin materials. **Why:** The contrast is too low. **Kind:** usability

## Motion (`motion`)
Source: https://developer.apple.com/design/human-interface-guidelines/motion

### Overview
- **HIG-motion-01** Rely on the motion built into system components. **Why:** It gives familiar, consistent experiences and adjusts automatically to accessibility settings and input method (for example, Liquid Glass moves with more emphasis under touch than with a trackpad). **Kind:** system-behaviour

### Best practices
- **HIG-motion-02** Add motion purposefully and never for its own sake. **Why:** Gratuitous or excessive animation can distract people and may make them feel "disconnected or physically uncomfortable". **Kind:** usability **Evidence:** AX-13 agrees (direction; Apple cites no data)
- **HIG-motion-03** Make motion optional: never use it as the only way to convey important information, and supplement it with haptics and audio. **Why:** Not everyone can or wants to experience motion. **Kind:** accessibility **Evidence:** AX-13 agrees; PF-13 agrees (motion not the only carrier of information)

### Providing feedback
- **HIG-motion-04** Make feedback motion realistic and consistent with people's gestures and expectations. **Why:** Accurate motion helps people understand how something works; motion that does not make sense can disorient them (a view slid down from the top is not expected to dismiss sideways). **Kind:** usability **Evidence:** PF-14 agrees in direction (animation aids tracking; Apple cites no data)
- **HIG-motion-05** Keep feedback animations brief and precise. **Why:** Brief, precise feedback feels lightweight and unobtrusive and, Apple says, can convey information more effectively than prominent animation. **Kind:** usability **Evidence:** PF-13 agrees (Apple gives no durations)
- **HIG-motion-06** In apps, generally avoid adding motion to frequently repeated UI interactions. **Why:** The system already animates standard elements subtly; custom motion makes people spend extra time attending to it on every interaction. **Kind:** usability **Evidence:** PF-13 agrees (already recorded there)
- **HIG-motion-07** Let people cancel motion; do not make them wait for an animation to finish before acting, especially a repeated one. **Why:** Waiting delays people, more so when they see the animation more than once. **Kind:** usability **Evidence:** PF-13 agrees (never block input for an animation)
- **HIG-motion-08** Consider animated SF Symbols where they make sense. **Why:** SF Symbols 5 or later supports animating system and custom symbols; no further reason stated. **Kind:** system-behaviour

### Leveraging platform capabilities
- **HIG-motion-09** Make game motion look good by default on each platform, using the device's graphics capabilities for default settings. **Why:** Apple says a consistent 30 to 60 fps typically gives a smooth, appealing experience, and people should not have to change settings first. **Kind:** usability **Values:** 30 to 60 fps
- **HIG-motion-10** Let people customise a game's visual experience for performance or battery life, for example switching power modes when external power is detected. **Why:** To optimise performance or battery life. **Kind:** usability

### Platform considerations
- No additional considerations for iOS or iPadOS.

## Design principles (`design-principles`)
Source: https://developer.apple.com/design/human-interface-guidelines/design-principles

### The eight principles (overview)
Apple says lasting designs rest on understanding how people think, feel and interact, that there is no single right way to apply the principles, and that they are tools for weighing competing priorities.
- **HIG-design-principles-01** Purpose: make something meaningful by identifying what matters most to the people you design for and making those things great. **Why:** That produces an experience people truly value. **Kind:** usability
- **HIG-design-principles-02** Agency: let people do things their own way, with freedom to act, information about what is happening, and easy recovery from mistakes. **Why:** An interface exists to help people accomplish their goals. **Kind:** usability
- **HIG-design-principles-03** Responsibility: act in people's best interest, prioritising safety and privacy and being transparent about what the product does and why. **Why:** The work affects people's lives, and this earns their trust. **Kind:** privacy-trust
- **HIG-design-principles-04** Familiarity: build on what people know, grounding the experience in established physical and digital patterns applied consistently. **Why:** Concepts people already understand help them "feel immediately at home". **Kind:** expectation
- **HIG-design-principles-05** Flexibility: adapt to diverse contexts and needs, supporting as many devices, interaction types and perspectives as possible. **Why:** The more a design acknowledges varied use, the more people feel welcome to use it. **Kind:** accessibility
- **HIG-design-principles-06** Simplicity: be clear and direct, removing the unnecessary and organising logically. **Why:** A logically organised, easily navigated interface makes it easier to get things done. **Kind:** usability
- **HIG-design-principles-07** Craft: care about every detail. **Why:** The design reflects how much you care about delivering the best experience. **Kind:** aesthetic
- **HIG-design-principles-08** Delight: make it human, aiming for the emotions that suit the experience. **Why:** People remember how a product makes them feel. **Kind:** aesthetic

### Purpose
- **HIG-design-principles-09** Create value: at every stage ask what the product is for and whether the design serves it. **Why:** The best designs stay oriented to what makes a product useful. **Kind:** usability
- **HIG-design-principles-10** Keep focused: prioritise the most important features in line with how people want to use the app. **Why:** A product with a clear use is "more effective at helping people meet their goals". **Kind:** usability
- **HIG-design-principles-11** Find new ways to solve the problem: study existing solutions without re-creating them and define what sets the product apart. **Why:** none stated. **Kind:** none

### Agency
- **HIG-design-principles-12** Stay out of the way: take people directly to the task or content. **Why:** People use the product to get things done; the best designs are unobtrusive and present when needed. **Kind:** usability
- **HIG-design-principles-13** Give people freedom to explore without locking them into flows or modes; make any necessary guided flow easy to skip or escape. **Why:** People can then reach the main experience quickly. **Kind:** usability **Evidence:** NG-17 agrees (do not gate first use behind a tutorial)
- **HIG-design-principles-14** Help people recover from mistakes: make reversing an action or returning to a previous state easy, without costing time or work. **Why:** Knowing they can reverse actions makes people feel free to explore, which makes the interface more inviting. **Kind:** usability

### Responsibility
- **HIG-design-principles-15** Be fully transparent about what the product does and why; give a clear rationale when asking permission and be clear about what data you collect and how you use it. **Why:** The relationship with a person starts at their first interaction. **Kind:** privacy-trust **Evidence:** NG-16 agrees (attach a reason to permission requests)
- **HIG-design-principles-16** Keep people's information safe: collect only what the product needs, handle it with care, anticipate misuse or harm and add protections. **Why:** People trust you to maintain the integrity of their data. **Kind:** privacy-trust

### Familiarity
- **HIG-design-principles-17** Use concepts people know from the real world and other software. **Why:** People bring that knowledge to every new experience; drawing on it makes the interface feel familiar and intuitive. **Kind:** expectation
- **HIG-design-principles-18** Keep visuals and interactions consistent once a behaviour or appearance is established. **Why:** Apple says consistency "helps people learn more quickly" and gives confidence that new interactions will work as expected. **Kind:** usability
- **HIG-design-principles-19** Provide clear feedback: show when controls are available, indicate when content changes, and use system patterns for alerts and choices. **Why:** Consistent feedback keeps people informed and in control. **Kind:** usability

### Flexibility
- **HIG-design-principles-20** Design for everyone, treating accessibility as a priority from the start and designing inclusively. **Why:** It reaches the broadest audience and creates "a better experience for all". **Kind:** accessibility
- **HIG-design-principles-21** Preserve a person's context across platforms and configurations: keep content and controls in consistent, predictable positions and ease transitions with natural animations. **Why:** People feel at home as the design adapts. **Kind:** usability **Evidence:** PF-14 agrees (animate view changes so people can follow)
- **HIG-design-principles-22** Design for as many input methods as possible, including voice, touch and keyboard. **Why:** More people can then use the product in the way that works best for them. **Kind:** accessibility
- **HIG-design-principles-23** Approach every platform with intention and equal care. **Why:** The software should feel polished and at home wherever it runs. **Kind:** expectation

### Simplicity
- **HIG-design-principles-24** Include just what is necessary: keep important things close and let the rest fall away. **Why:** Apple distinguishes simplicity from minimalism; the aim is a focused, useful experience. **Kind:** usability
- **HIG-design-principles-25** Be concise: choose exactly the words needed to convey a concept or label a control. **Why:** The simplest way to say something is often "the most universal, and the most helpful". **Kind:** usability **Evidence:** RT-09 agrees (concise copy; Apple cites no data)
- **HIG-design-principles-26** Establish hierarchy with recognisable controls and a consistent structure. **Why:** When form and function are apparent, people know how to reach an outcome, where they are and what comes next. **Kind:** usability

### Craft
- **HIG-design-principles-27** Let quality set the tone: be deliberate about visuals, animation, wording and audio. **Why:** Every element shows people how much you care. **Kind:** aesthetic
- **HIG-design-principles-28** Experiment and iterate: prototype early, discard what does not work, and test in real-world settings. **Why:** Real-world testing confirms the product is durable, reliable and high-performing. **Kind:** usability
- **HIG-design-principles-29** Maintain the craft after shipping, keeping the interface current with platform capabilities and patterns. **Why:** Apple calls design "an ongoing commitment". **Kind:** expectation

### Delight
- **HIG-design-principles-30** Identify the emotion you want to inspire and let it shape the design. **Why:** Different software should feel different (energising, calming, thrilling). **Kind:** aesthetic
- **HIG-design-principles-31** Create defining moments: consider whether each interaction, from a button press to an error message, can carry some character. **Why:** Every interaction shows what the software stands for. **Kind:** aesthetic
- **HIG-design-principles-32** Do not mistake delight for decoration or let it obstruct the product's core purpose. **Why:** People are trying to accomplish a task. **Kind:** usability
- **HIG-design-principles-33** Consider the whole experience. **Why:** Apple says delight is the sum of everything a person experiences: freedom to act, safety to explore, familiar metaphors and flexibility across contexts. **Kind:** aesthetic

## Designing for iOS (`designing-for-ios`)
Source: https://developer.apple.com/design/human-interface-guidelines/designing-for-ios

### Device characteristics
Apple asks designers to let these characteristics inform design decisions. It cites no data for any of them.
- **HIG-designing-for-ios-01** Design for a medium-size, high-resolution display. **Why:** Stated as a device characteristic. **Kind:** system-behaviour
- **HIG-designing-for-ios-02** Design for a device held in one or both hands, in landscape or portrait as needed, at a viewing distance of generally no more than a foot or two. **Why:** Stated as how people generally hold and view iPhone. **Kind:** usability **Values:** viewing distance no more than a foot or two **Evidence:** TT-09 agrees (several grips; switching between them)
- **HIG-designing-for-ios-03** Design for Multi-Touch gestures, virtual keyboards and voice control, and for use of personal data, gyroscope and accelerometer input and spatial interactions. **Why:** These let people act while on the go, and Apple says people often want apps to use them. **Kind:** expectation
- **HIG-designing-for-ios-04** Design for both short sessions (a minute or two) and long ones (an hour or more), and for frequent switching among several open apps. **Why:** Stated as how people use iPhone. **Kind:** usability **Values:** a minute or two; an hour or more
- **HIG-designing-for-ios-05** Integrate system features (Widgets, Home Screen quick actions, Spotlight, Shortcuts, Activity views). **Why:** They let people interact with the system and apps in familiar, consistent ways. **Kind:** expectation

### Best practices
- **HIG-designing-for-ios-06** Limit the number of onscreen controls while keeping secondary details and actions discoverable with minimal interaction. **Why:** It helps people concentrate on primary tasks and content. **Kind:** usability
- **HIG-designing-for-ios-07** Adapt seamlessly to appearance changes such as device orientation, Dark Mode and Dynamic Type. **Why:** People can choose the configurations that work best for them. **Kind:** accessibility **Evidence:** AX-11 agrees (support orientation changes); AX-06 agrees (Dynamic Type)
- **HIG-designing-for-ios-08** Support interactions that suit how people usually hold the device, placing controls in the middle or bottom area of the display and letting people swipe to navigate back or to act on a list row. **Why:** Apple says controls in the middle or bottom of the display tend to be easier and more comfortable to reach. **Kind:** usability **Evidence:** TT-11 agrees (lower-middle reach); TT-15 narrower/broader (Apple asserts easier reach with no data; no bottom-versus-top comparison exists); NG-08 narrower/broader (Apple promotes swipe actions; NG-08 requires a visible alternative, which the Accessibility page also asks for)
- **HIG-designing-for-ios-09** With permission, use platform capabilities (payments, biometric authentication, location) instead of asking people to enter data. **Why:** It enhances the experience without data entry. **Kind:** usability

## Designing for iPadOS (`designing-for-ipados`)
Source: https://developer.apple.com/design/human-interface-guidelines/designing-for-ipados

### Device characteristics
Apple asks designers to let these characteristics inform design decisions. It cites no data for any of them.
- **HIG-designing-for-ipados-01** Design for a large, high-resolution display. **Why:** Stated as a device characteristic. **Kind:** system-behaviour
- **HIG-designing-for-ipados-02** Design for a device that may be held, set on a surface or placed on a stand, typically viewed from within about 3 feet. **Why:** Positioning changes the viewing distance. **Kind:** usability **Values:** within about 3 feet
- **HIG-designing-for-ipados-03** Design for Multi-Touch gestures, virtual keyboards, an attached keyboard or pointing device, Apple Pencil and voice, often in combination. **Why:** Stated as the inputs people use on iPad. **Kind:** expectation
- **HIG-designing-for-ipados-04** Design for both quick actions and hours-long sessions, for more than one app on screen at once, and for inter-app features such as drag and drop. **Why:** Stated as how people use iPad. **Kind:** usability
- **HIG-designing-for-ipados-05** Integrate system features (Multitasking, Widgets, Drag and drop). **Why:** They let people interact with the system and apps in familiar, consistent ways. **Kind:** expectation

### Best practices
- **HIG-designing-for-ipados-06** Use the large display to elevate content, minimising modal interfaces and full-screen transitions. **Why:** To keep the content people care about prominent. **Kind:** usability
- **HIG-designing-for-ipados-07** Position onscreen controls where they are easy to reach but not in the way. **Why:** none stated beyond reach and non-obstruction. **Kind:** usability
- **HIG-designing-for-ipados-08** Use viewing distance and input mode to decide the size and density of onscreen content. **Why:** none stated. **Kind:** none
- **HIG-designing-for-ipados-09** Let people use Multi-Touch gestures, a physical keyboard or trackpad, or Apple Pencil, and consider interactions that combine input modes. **Why:** none stated beyond these being the inputs people use. **Kind:** expectation
- **HIG-designing-for-ipados-10** Adapt seamlessly to device orientation, multitasking modes, Dark Mode and Dynamic Type, and to running in macOS. **Why:** People can choose the configurations that work best for them. **Kind:** accessibility **Evidence:** AX-11 agrees; AX-06 agrees

## Designing for iPhone Duo (`designing-for-iphone-duo`)
Source: https://developer.apple.com/design/human-interface-guidelines/designing-for-iphone-duo

### Overview
- **HIG-designing-for-iphone-duo-01** Make the app adapt to both displays and stay continuous as the device opens and closes, using standard components and supporting resizing. **Why:** The device has two displays and a hinge allowing many poses; apps built with standard components that support resizing adapt automatically with little adjustment. **Kind:** system-behaviour
- **HIG-designing-for-iphone-duo-02** Keep applying iOS patterns and best practices. **Why:** Apple says "you're still designing for iPhone". **Kind:** expectation

### Anatomy
- System behaviour stated by Apple: on the outer display (device closed) the system puts toolbars and tab bars on the side to maximise vertical space, and keeps them on the side when the device opens in landscape for consistency. The hinge affects the space available as the device folds. The outer front camera sits in the corner, always visible and vertically aligned with the side controls; the inner camera is behind the display and hidden until active.

### Device poses
- **HIG-designing-for-iphone-duo-03** Do not design a custom layout per pose; use size classes, with compact width for the outer display and regular width for the inner display. **Why:** Those two layouts give "the fundamentals for every pose", and the app adapts naturally as its size changes. **Kind:** system-behaviour
- **HIG-designing-for-iphone-duo-04** Do not reinvent the app when it resizes; let the existing layout expand into the available space. **Why:** none stated. **Kind:** none
- **HIG-designing-for-iphone-duo-05** Preview the app in each pose with Device Hub in Xcode. **Why:** To test how it appears in the various poses. **Kind:** system-behaviour

### Best practices
- **HIG-designing-for-iphone-duo-06** Build the app to resize, using size classes, layout margins and safe area insets, and avoiding fixed widths and display-specific dependencies. **Why:** Two displays, many poses and Split View multitasking mean the app can appear at many sizes. **Kind:** system-behaviour
- **HIG-designing-for-iphone-duo-07** Keep functionality and element state the same across displays; keep the information hierarchy, showing one more level on the larger inner display where it suits the content (Mail shows list or message when closed, both when open). **Why:** For a consistent experience across displays. **Kind:** expectation
- **HIG-designing-for-iphone-duo-08** Provide the same controls and content in every pose, even though controls may overflow and content may move or resize. **Why:** People should have the same access however they hold or view the device. **Kind:** expectation
- **HIG-designing-for-iphone-duo-09** Follow the system's vertical layout for toolbars, tab bars and navigation controls. **Why:** The outer display is wider and shorter than other iPhone displays, so the system moves controls to the side to save vertical space; on the inner display in landscape they stay there for continuity. Standard components do this automatically. **Kind:** system-behaviour
- **HIG-designing-for-iphone-duo-10** Make games playable in every pose: orientation may be locked to portrait or landscape, but fill the screen as the pose changes and keep text and control sizes as consistent as possible. **Why:** none stated beyond playability in every pose. **Kind:** usability **Evidence:** AX-11 conflicts in part (Apple permits orientation lock for games)
- **HIG-designing-for-iphone-duo-11** In games prefer changing the aspect ratio to letterboxing or pillarboxing; if unavoidable, put artwork in the padding area. **Why:** Artwork in the padding helps the experience feel full screen. **Kind:** aesthetic

### Dynamic layouts
- **HIG-designing-for-iphone-duo-12** Build layouts with layout margins and safe area insets, avoiding fixed widths or anything tied to a specific display. **Why:** The device has many hardware and software configurations. **Kind:** system-behaviour
- **HIG-designing-for-iphone-duo-13** Account for the reserved regions: the outer front camera (always present; expands into the Dynamic Island for Live Activities), the inner front camera (present only while active, when the UI moves aside), and the folding region (present when partially open, splitting the inner display into usable regions). **Why:** Content must avoid these areas or components must adapt to them. Many system components (alerts, context menus, sheets, split views) adapt automatically; custom components can use the ReservedRegion API. **Kind:** system-behaviour
- **HIG-designing-for-iphone-duo-14** Adapt the layout when the device folds, preferring containers that adapt automatically (such as a split view that adjusts pane widths). **Why:** Each pane stays clearly visible as the device folds. **Kind:** usability
- **HIG-designing-for-iphone-duo-15** In grid layouts prefer an even number of columns. **Why:** Content then divides cleanly at the fold. **Kind:** aesthetic **Values:** an even number of columns
- **HIG-designing-for-iphone-duo-16** Use the ReservedRegion API to keep important elements clear of the centre when the system does not move them. **Why:** The fold excludes the central region when the device is partially open. **Kind:** system-behaviour
- **HIG-designing-for-iphone-duo-17** Avoid extreme layout changes as people fold the device; move only what is needed to keep elements visible and tappable. **Why:** Apple says controls that disappear or shift dramatically "are harder to find and track". **Kind:** usability **Evidence:** PF-17 agrees in direction (keep targets from moving; PF-17 concerns load-time shift on the web)

### Split views
- System behaviour stated by Apple: a split view expands on the inner display and collapses to one pane on the outer display, as between regular and compact environments on other iPhones; built with standard components it adjusts width and margins to the fold automatically.

### Arrangement views
- System behaviour stated by Apple: an arrangement view holds a primary and a secondary view and organises them by display size, orientation and reserved regions. A split arrangement divides its area horizontally when wider than tall and vertically when taller than wide. An overlay arrangement layers the two views, moving them to either side when partially folded. The axes of a split arrangement can be limited and the secondary view of an overlay arrangement can be collapsed.
- **HIG-designing-for-iphone-duo-18** Consider an arrangement view when the layout already resembles one. **Why:** Two views side by side or stacked (HStack, VStack) map directly to a split arrangement, and one layered over another (ZStack) to an overlay arrangement. **Kind:** system-behaviour
- **HIG-designing-for-iphone-duo-19** Keep navigation containers (navigation split views, tab views) around an arrangement view, not inside it. **Why:** An arrangement view lays out content but does not handle navigation. **Kind:** system-behaviour

### Vertical controls
- System behaviour stated by Apple: toolbars, tab bars and navigation controls move to the side, which Apple says saves vertical space and keeps controls "within easy reach"; the inner display in portrait keeps standard horizontal bars. Side controls include the Dynamic Island, status bar, toolbar (with navigation buttons) and tab bar. In Split View multitasking each app places controls along its outer edge. Vertical controls stay aligned with the hardware and stay on the same side in right-to-left languages.
- **HIG-designing-for-iphone-duo-20** Account for asymmetry: use safe areas so controls on one edge, and on the opposite edge in Split View, do not cover content. **Why:** With controls along one edge the space for content is asymmetrical. **Kind:** system-behaviour
- **HIG-designing-for-iphone-duo-21** Keep controls' relative positions as similar as possible across poses. **Why:** People should not have to "relearn where actions live" when the pose changes. **Kind:** usability
- **HIG-designing-for-iphone-duo-22** Follow the standard toolbar order: primary navigation controls such as Back or Close at the top of the vertical axis, then prominent actions such as Done, with remaining items in their original groups. **Why:** It preserves familiar navigation patterns and keeps important actions within reach; the system adds vertical space between items from the top and bottom bars. **Kind:** expectation
- **HIG-designing-for-iphone-duo-23** Give toolbar items a visibility priority, by group first and then by item, preserving frequently used actions (such as Compose in Mail) first and keeping status-bearing items such as badged items visible longer. **Why:** Items overflow from bottom to top by default; priorities keep frequent actions available and status visible at a glance. **Kind:** usability
- **HIG-designing-for-iphone-duo-24** In general, do not override the default bar placement. **Why:** Vertical placement is a core pattern of the device; familiar positions help people learn the app right away and reinforce a unified platform experience. **Kind:** expectation
- **HIG-designing-for-iphone-duo-25** Consider the full display width for visual, immersive, non-scrolling interfaces that need no bars, provided nothing conflicts with the Dynamic Island or status bar; a full-width background or header can be combined with inset scrolling content. **Why:** Some layouts work well spanning the display (Calculator is Apple's example). **Kind:** aesthetic
- **HIG-designing-for-iphone-duo-26** Group related toolbar items with the grouping APIs rather than adding fixed spacing. **Why:** Groups space items automatically and adapt as available space changes. **Kind:** system-behaviour
- **HIG-designing-for-iphone-duo-27** Keep controls beside the content they affect rather than moving them to the side when they belong to a content area other than the trailing one. **Why:** Proximity makes the relationship between controls and content clear (Mail's list controls stay above the list pane). **Kind:** usability
- **HIG-designing-for-iphone-duo-28** Give every toolbar item that is not text-only both a title and a symbol. **Why:** The system picks the representation that suits the context and uses the title in overflow menus and expanded forms. **Kind:** system-behaviour **Evidence:** NG-07 narrower/broader (title is required but shown only in overflow and expanded forms, not beside the icon)
- **HIG-designing-for-iphone-duo-29** Keep text-based buttons to a minimum and prefer a symbol wherever one works. **Why:** Labels that include text stay in a horizontal bar rather than moving to the side. **Kind:** system-behaviour **Evidence:** NG-07 conflicts (Apple steers toolbar items toward symbol-only display for layout reasons; NG-07 finds labelled icons are understood better, though it addresses navigation icons)
- **HIG-designing-for-iphone-duo-30** When space is short in a navigation-focused view, move toolbar items into the overflow menu (the default compression behaviour). **Why:** The tab bar and primary destinations remain accessible. **Kind:** usability **Evidence:** NG-01 agrees (keep main navigation visible)
- **HIG-designing-for-iphone-duo-31** When space is short in a task-oriented view, minimise the tab bar instead. **Why:** The toolbar actions central to the task are preserved, mirroring the minimised tab bar on other iPhones. **Kind:** usability **Evidence:** NG-01 conflicts in part (navigation is deliberately minimised for task-focused views)
- **HIG-designing-for-iphone-duo-32** Use the system overflow menu, moving any custom overflow actions into it. **Why:** People then find everything in one place. **Kind:** expectation
- **HIG-designing-for-iphone-duo-33** Reserve the ellipsis symbol for overflow and give other menus a distinct symbol. **Why:** none stated beyond keeping overflow distinct. **Kind:** expectation

## Designing for games (`designing-for-games`)
Source: https://developer.apple.com/design/human-interface-guidelines/designing-for-games

### Jump into gameplay
- **HIG-designing-for-games-01** Let people play as soon as installation completes: include as much playable content as possible in the initial install while keeping download time to 30 minutes or less, and download the rest in the background. **Why:** A player's first experience should not be waiting for a lengthy download. **Kind:** usability **Values:** download time 30 minutes or less
- **HIG-designing-for-games-02** Provide good default settings chosen from device information (resolution, paired accessories and controllers, accessibility settings). **Why:** Apple says people appreciate starting to play without changing many settings. **Kind:** usability
- **HIG-designing-for-games-03** Support the platform's most common interaction methods. **Why:** none stated here (see the interaction section). **Kind:** expectation
- **HIG-designing-for-games-04** Teach through play by folding configuration and onboarding into a playable tutorial. **Why:** Apple says players "often learn better" when they discover mechanics in the context of the game world; it engages them quickly and helps them feel successful. **Kind:** usability **Evidence:** NG-17 agrees (teach in context rather than up front; Apple cites no data)
- **HIG-designing-for-games-05** Offer any written tutorial as a reference rather than a prerequisite for play. **Why:** Players can consult it when they have questions. **Kind:** usability **Evidence:** NG-17 agrees (do not gate first use behind a tutorial)
- **HIG-designing-for-games-06** Defer permission requests until the scenario that needs the data, and avoid many requests before play starts. **Why:** Tying the request to the scenario helps people understand why it is being made; permission is mandatory before using certain sensors or personal data. **Kind:** privacy-trust **Evidence:** NG-16 agrees (ask in context, with a reason)
- **HIG-designing-for-games-07** Ask for a rating or review only after people have spent quality time with the game. **Why:** none stated. **Kind:** none

### Look stunning on every display
- **HIG-designing-for-games-08** Keep text legible: contrast it well with the background and use at least the platform's recommended minimum size. **Why:** Hard-to-read text makes it difficult to follow the narrative, understand instructions and stay engaged. **Kind:** usability **Values:** see table below **Evidence:** RT-01 agrees (17 pt default, 11 pt minimum)

| Platform | Default text size | Minimum text size |
| --- | --- | --- |
| iOS, iPadOS | 17 pt | 11 pt |

- **HIG-designing-for-games-09** Keep buttons easy to use, meeting the platform's recommended button size. **Why:** Buttons that are too small or too close together "can frustrate players"; each platform's minimum is based on its default interaction method. Apple's text says iOS buttons must be at least 44x44 pt to accommodate touch, while its table lists 44x44 pt as the default and 28x28 pt as the minimum. **Kind:** usability **Values:** see table below; text states at least 44x44 pt for iOS **Evidence:** TT-03 agrees (44 pt), and this page is internally inconsistent about whether 44 pt or 28 pt is the minimum; TT-05 narrower/broader (Apple again cites closeness as a problem)

| Platform | Default button size | Minimum button size |
| --- | --- | --- |
| iOS, iPadOS | 44x44 pt | 28x28 pt |

- **HIG-designing-for-games-10** Prefer resolution-independent textures and graphics; otherwise match the game's resolution to the device's. **Why:** none stated for iOS and iPadOS. **Kind:** none
- **HIG-designing-for-games-11** Accommodate device features such as rounded corners and camera housings in the layout, relying on platform safe areas where possible. **Why:** They can affect parts of the interface; accommodating them helps the game look at home on each device. **Kind:** system-behaviour
- **HIG-designing-for-games-12** Make in-game menus adapt to different aspect ratios (such as 16:10, 19.5:9 and 4:3) and, if supported, both orientations, using dynamic layouts with relative constraints; avoid fixed layouts and build device-specific layouts only when necessary. **Why:** Menus must stay legible and easy to use on every device without obscuring other content. **Kind:** usability **Values:** example aspect ratios 16:10, 19.5:9, 4:3
- **HIG-designing-for-games-13** Design for full-screen play. **Why:** Apple says people often enjoy a distraction-free, full-screen context; in iOS and iPadOS full-screen mode hides other apps and parts of the system UI. **Kind:** usability

### Enable intuitive interactions
- **HIG-designing-for-games-14** Support each platform's default interaction method, paying special attention to control sizing and menu behaviour when moving from a pointer-based to a touch-based context. **Why:** People generally use touch to play on iPhone and expect the platform's default method to work. **Kind:** expectation **Values:** see table below

| Platform | Default interaction methods | Additional interaction methods |
| --- | --- | --- |
| iOS | Touch | Game controller |
| iPadOS | Touch | Game controller, keyboard, mouse, trackpad, Apple Pencil |

- **HIG-designing-for-games-15** Support physical game controllers and also offer alternative ways to play. **Why:** Controllers ease porting and complex control mappings, but not every player can use one; alternatives make the game available to as many players as possible. **Kind:** accessibility
- **HIG-designing-for-games-16** On iPhone and iPad offer touch controls that suit the touchscreen: direct interaction with game elements and virtual controls over the game content. **Why:** none stated beyond embracing the touchscreen experience. **Kind:** expectation

### Welcome everyone
- **HIG-designing-for-games-17** Prioritise perceivability: do not rely on colour alone for an important detail, and give cutscenes descriptive subtitles or another way to read the content. **Why:** People must be able to perceive the game whether they use sight, hearing or touch. **Kind:** accessibility **Evidence:** AX-05 agrees (colour never the only signal)
- **HIG-designing-for-games-18** Let players customise parameters such as type size, control mapping, motion intensity and sound balance, using built-in accessibility technologies. **Why:** Players' preferences and abilities vary and "there's no universal configuration that suits everyone". **Kind:** accessibility **Evidence:** AX-13 agrees (user control of motion)
- **HIG-designing-for-games-19** Where players create avatars or supply names or descriptions, support the spectrum of self-identity and represent as many human characteristics as possible. **Why:** Players need the tools to represent themselves. **Kind:** usability
- **HIG-designing-for-games-20** Avoid stereotypes in stories and characters; remove biases, and keep any necessary references to real cultures and languages respectful. **Why:** Depictions can perpetuate real-life stereotypes. **Kind:** usability

### Adopt Apple technologies
- **HIG-designing-for-games-21** Integrate Game Center. **Why:** It helps players discover the game across devices, connect with friends and track progress, and supports leaderboards, challenges and multiplayer. **Kind:** business-policy
- **HIG-designing-for-games-22** Support GameSave so players can resume on any of their devices. **Why:** Apple says people often use one iCloud account across several devices; saved state lets them continue exactly where they left off. **Kind:** usability
- **HIG-designing-for-games-23** Support haptics with Core Haptics. **Why:** It helps players "feel the action"; custom patterns can be combined with audio and are available in iOS and iPadOS and on many controllers. **Kind:** usability
- **HIG-designing-for-games-24** Provide multichannel audio for Spatial Audio. **Why:** Audio then adapts automatically to the device and can be immersive where supported. **Kind:** system-behaviour
- **HIG-designing-for-games-25** Consider Apple technologies (augmented reality, machine learning, HealthKit, location, camera, microphone) for distinctive gameplay mechanics. **Why:** They enable unique mechanics. **Kind:** business-policy

## Cross-check against the evidence base

### Conflicts
- **TT-05 vs HIG-accessibility-28 (and HIG-designing-for-games-09).** Apple tells designers to treat spacing between controls as being as important as size, and says padding reduces wrong-control taps. TT-05 reports that the one phone study measuring spacing found no significant effect while size had a large one. Apple cites no data for its position.
- **AX-01 vs HIG-accessibility-11.** Apple's contrast table (the values Accessibility Inspector uses, attributed by Apple to WCAG Level AA) sets the 3:1 tier at 18 pt for any weight and for bold text of any size, with 4.5:1 for text up to 17 pt. AX-01 records WCAG's large-text cut-off as 18 pt, or 14 pt bold. Apple's "bold at any size gets 3:1" is looser than WCAG for small bold text.
- **AX-01 vs HIG-accessibility-12.** Apple accepts default colours below the minimum contrast provided a higher-contrast scheme appears when Increase Contrast is on. AX-01 treats 4.5:1 and 3:1 as the floor for the default presentation.
- **AX-02 vs HIG-accessibility-11.** Apple describes WCAG and APCA together as "two popular standards of measure" for contrast. AX-02 notes APCA has no standards status in the current WCAG 3 draft. Apple does not claim APCA is WCAG 3, and its own tool uses WCAG AA values, so this is a framing difference worth a note in AX-02 rather than a direct contradiction.
- **AX-11 vs HIG-layout-11 and HIG-designing-for-iphone-duo-10.** Apple treats an orientation-locked app (its example is a landscape-only game) as acceptable so long as the interface resizes well, and explicitly allows games on iPhone Duo to lock to portrait or landscape. AX-11 says not to lock orientation unless essential. Elsewhere Apple agrees with AX-11 (HIG-designing-for-ios-07, HIG-designing-for-ipados-10).
- **AX-13 vs HIG-accessibility-45.** Apple lists "avoiding animating into and out of blurs" as a reduce-motion practice. AX-13's practitioner source describes opacity, colour and blur changes as unlikely to be a problem. Both agree on replacing movement with fades.
- **NG-07 vs HIG-designing-for-iphone-duo-29 (and -28).** On iPhone Duo Apple advises minimising text-based toolbar buttons and preferring symbols, for a layout reason (text labels cannot move to the vertical bar). Titles are still required but appear only in overflow menus and expanded forms. NG-07 finds labelled icons are learned and understood better than icon-only ones; it addresses navigation icons, so the conflict is one of direction for toolbar items.
- **NG-01 vs HIG-designing-for-iphone-duo-31.** For task-oriented views with limited space Apple recommends minimising the tab bar to keep toolbar actions. NG-01 says keep main navigation visible. Apple's default (HIG-designing-for-iphone-duo-30) agrees with NG-01.
- **RT-15 vs HIG-dark-mode-01.** Apple calls Dark Mode "a comfortable viewing experience tailored for low-light environments". RT-15 reports that measured strain and fatigue did not differ by polarity and that the legibility advantage of dark-on-light is largest for small text and in dim rooms. Apple and RT-15 agree on the practical rule of following the system setting (HIG-dark-mode-02).
- **NG-17 vs HIG-inclusion-13.** Apple suggests an onboarding flow that newcomers can step through and others can skip. NG-17 found a first-launch card tutorial gave no benefit. Apple's other statements (HIG-design-principles-13, HIG-designing-for-games-04 and -05) agree with NG-17.

### New or sharper specific values
- **AX-01 / RT-15, from HIG-dark-mode-08.** Apple gives a second contrast target not in AX-01's Apple material: no lower than 4.5:1 in any appearance, and "strive for" 7:1 for custom foreground and background colours, especially small text.
- **AX-01, from HIG-accessibility-11.** Exact Apple table: up to 17 pts, all weights, 4.5:1; 18 pts, all weights, 3:1; all sizes, bold, 3:1.
- **TT-03, from HIG-accessibility-27 and HIG-designing-for-games-09.** The Accessibility page confirms 44x44 pt default and 28x28 pt minimum for iOS and iPadOS. The Designing for games page repeats that table but also says in prose that iOS buttons "must be at least 44x44 pt", so Apple's own pages disagree on whether 44 pt or 28 pt is the minimum.
- **TT-03 / TT-05, from HIG-accessibility-28.** About 12 points of padding around elements with a bezel and about 24 points around the visible edges of elements without one (already in TT-03; the 24 pt figure is not carried into TT-03's design implication).
- **AX-06, from HIG-accessibility-08.** Apple's HIG itself (not only the App Store label criteria) says to let people enlarge text by at least 200 percent.
- **RT-01, from HIG-accessibility-09 and HIG-designing-for-games-08.** 17 pt default and 11 pt minimum for iOS and iPadOS appear on two further pages (custom type styles and game text) besides Typography.
- **AX-12, from HIG-accessibility-39.** Apple gives no time values; it says to minimise auto-dismissing views and prefer explicit dismissal. This supports AX-12's inference about toasts with a platform source.
- **AX-10 / NG-08 / NG-18, from HIG-accessibility-30.** Apple's example is specific: a swipe-to-dismiss view should also have a button.
- **AX-14, from HIG-accessibility-42 and -43.** Apple gives no flash-rate number; it points to the Dim Flashing Lights setting for video and a general caution about blinking animation.
- **PF-13, from the Motion page.** Confirmed again that Apple gives no durations; the only number relevant to iOS is 30 to 60 fps for games (HIG-motion-09).
- **TT-11 / TT-15, from HIG-designing-for-ios-08.** Apple states that controls in the "middle or bottom area of the display" tend to be easier and more comfortable to reach, with no measurement. For iPhone Duo it says side-mounted bars keep controls "within easy reach", also without data.
- **TT-09 and viewing distance, from HIG-designing-for-ios-02 and HIG-designing-for-ipados-02.** iPhone is held in one or both hands at "no more than a foot or two"; iPad is typically within "about 3 feet". These may be useful for RT-02's visual-angle reasoning; RT-02 was not opened for this cross-check.
- **New values with no existing entry.** Assistive Access: ask for confirmation twice before hard-to-recover actions (HIG-accessibility-49). Clear Liquid Glass: dark dimming layer of 35% opacity over bright content (HIG-materials-06). Games: initial download of 30 minutes or less (HIG-designing-for-games-01); aspect ratios 16:10, 19.5:9, 4:3 (HIG-designing-for-games-12). App icon canvas 1024x1024 px (HIG-app-icons-27). Image scale factors @2x for iPadOS, @2x and @3x for iOS (HIG-images-01). Wide colour: Display P3 at 16 bits per pixel (per channel) (HIG-color-21).

### Empirical claims Apple makes without citing data
Apple cites no study or data for any of these.
- Controls that are too small are hard for many people to interact with and select (HIG-accessibility-27).
- Padding between controls reduces wrong-control taps, and about 12 pt and 24 pt "works well" (HIG-accessibility-28).
- Complex gestures are challenging for many people, with or without disabilities (HIG-accessibility-29).
- People who are colour blind have particular difficulty with red-green and blue-orange pairings (HIG-accessibility-15).
- Auto-dismissing views are a problem for people who need longer to process information or who use assistive technologies (HIG-accessibility-39).
- Excess fast-moving and blinking animation can distract, cause dizziness and in some cases trigger epileptic episodes (HIG-accessibility-43).
- The Assistive Access layout reduces cognitive load (HIG-accessibility-46).
- Simple app icons tend to be easiest to understand and recognise (HIG-app-icons-10).
- People seldom need reminding which app they are using (HIG-branding-10); a launch screen disappears too quickly to convey information (HIG-branding-11).
- System fonts are designed for optimal legibility at small sizes (HIG-branding-06).
- Colours look darker and more muted in bright surroundings and brighter and more saturated in dark ones (HIG-color-06).
- People often choose Dark Mode as their default and expect apps to respect it; an app-specific appearance setting may make people think the app is broken (HIG-dark-mode-01, -02).
- Low-contrast dark-mode text readable with strong vision could be illegible for many (HIG-dark-mode-04).
- People who see others like themselves in an app are less likely to feel excluded and more likely to expect benefit (HIG-inclusion-18).
- People often start by viewing content in reading order; people assume aligned items are related and indented items subordinate; too much content makes information harder to find (HIG-layout-02, -04, -06).
- System layout guides restrict text width for optimal readability (HIG-layout-19).
- Gratuitous animation can make people feel disconnected or physically uncomfortable; brief, precise feedback can convey information more effectively than prominent animation (HIG-motion-02, -05).
- A consistent 30 to 60 fps typically gives a smooth experience in most games (HIG-motion-09).
- Consistency helps people learn more quickly (HIG-design-principles-18).
- iPhone viewing distance is no more than a foot or two; sessions run from a minute or two to an hour or more; controls in the middle or bottom of the display are easier and more comfortable to reach (HIG-designing-for-ios-02, -04, -08).
- iPad viewing distance is typically within about 3 feet (HIG-designing-for-ipados-02).
- On iPhone Duo, controls that disappear or shift dramatically are harder to find and track; side placement keeps controls within easy reach (HIG-designing-for-iphone-duo-17 and the Vertical controls overview).
- Players often learn better when they discover mechanics in the context of the game; buttons that are too small or too close together frustrate players (HIG-designing-for-games-04, -09).

## Skipped
No whole page was skipped; all 16 pages have iOS or iPadOS content. Sections skipped as not applicable to iPhone and iPad:
- `accessibility`: Platform considerations, visionOS (comfort guidance); non-iOS rows of the text-size and control-size tables; the 140 percent watchOS text-enlargement figure is noted only as out of scope.
- `app-icons`: tvOS layer and parallax description, tvOS safe zone, visionOS background-shape guidance, watchOS black-background guidance; tvOS, visionOS and watchOS rows of the specifications table; the tvOS note about icon text and parallax cropping.
- `color`: macOS dynamic system colour table and app accent colours; tvOS, visionOS and watchOS subsections; tvOS and Mac colour-profile testing notes.
- `dark-mode`: macOS desktop tinting and component transparency.
- `icons`: macOS document icons (all sizes and margins).
- `images`: tvOS parallax and layered images; visionOS images, spatial photos and spatial scenes; watchOS transparency and autoscaling PDFs; non-iOS rows of the scale-factor table.
- `layout`: macOS, tvOS (safe-area insets and grid tables), visionOS and watchOS subsections.
- `materials`: macOS, tvOS, visionOS and watchOS subsections.
- `motion`: visionOS (peripheral motion, large objects, fades, rotation, frame of reference, 0.2 Hz oscillation) and watchOS subsections; the visionOS Photos example under feedback.
- `designing-for-games`: non-iOS rows of the text-size, button-size and interaction-method tables; visionOS-only remarks (vector art scaling, Full Space, hand-tracking example).
- All pages: Resources, related links, videos and change logs (no guidance).
