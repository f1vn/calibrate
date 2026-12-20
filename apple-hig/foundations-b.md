Apple Human Interface Guidelines, foundations part B: every iPhone- and iPad-relevant guideline from nine HIG pages, paraphrased, with Apple's stated reason, extracted from page text downloaded 2026-12-18.

## Typography (`typography`)
Source: https://developer.apple.com/design/human-interface-guidelines/typography

### Ensuring legibility
- **HIG-typography-01** Use font sizes most people can read easily, following the platform's recommended default and minimum sizes for both system and custom fonts. **Why:** People have to read content at different viewing distances and in varied conditions; following the sizes keeps text legible on all devices. **Kind:** usability **Values:** iOS and iPadOS: default 17 pt, minimum 11 pt **Evidence:** RT-01 agrees (17 pt default, 11 pt floor; RT-01 already cites this table)
- **HIG-typography-02** If a custom font has a thin weight, set it larger than the recommended sizes. **Why:** Font weight also affects how easy text is to read. **Kind:** usability **Evidence:** RT-01 agrees (thin weights need more size)
- **HIG-typography-03** Test legibility in different contexts (for a game, on every platform it runs on), and if text proves hard to read, enlarge the type, raise contrast by changing text or background colour, or switch to a typeface designed for legibility such as the system fonts. **Why:** none stated **Kind:** none
- **HIG-typography-04** In general avoid light font weights: with system fonts prefer Regular, Medium, Semibold or Bold and avoid Ultralight, Thin and Light. **Why:** Light weights "can be difficult to see, especially when text is small". **Kind:** usability **Evidence:** RT-01 agrees (no weights below Regular at small sizes); RT-17 agrees (no light variants for glanceable text)

### Conveying hierarchy
- **HIG-typography-05** Vary font weight, size and colour as needed to emphasise important information. **Why:** It helps people see the hierarchy of the content. **Kind:** usability
- **HIG-typography-06** Keep the relative hierarchy and visual distinction between text elements intact when people change the text size. **Why:** none stated **Kind:** none
- **HIG-typography-07** Use as few typefaces as possible, even in a heavily customised interface. **Why:** Too many typefaces can hide the information hierarchy, hurt readability, and make the interface feel inconsistent or badly designed. **Kind:** usability
- **HIG-typography-08** When responding to a text-size change, give priority to the important content rather than enlarging everything equally. **Why:** Apple says people who pick a larger size typically want the content they care about to be easier to read and do not always want every word bigger; its examples are that people do not expect tab titles to grow, and that game players care more about dialogue than transient hit-damage numbers. **Kind:** expectation **Evidence:** AX-06 conflicts (partial: AX-06 expects text to scale to 200% without lost content; Apple allows less important text to scale less)

### Using system fonts
- **HIG-typography-09** Choose from the two system typeface families: San Francisco (SF), a sans serif family with SF Pro, SF Compact, SF Arabic, SF Armenian, SF Georgian, SF Hebrew and SF Mono variants, and New York (NY), a serif family. **Why:** The families cover a wide range of weights, sizes, styles and languages, and NY is designed to work alone or beside SF. **Kind:** system-behaviour **Evidence:** RT-12 agrees (Apple offers serif and sans without ranking their legibility)
- **HIG-typography-10** Use the rounded variants of SF Pro, SF Compact, SF Arabic, SF Armenian, SF Georgian and SF Hebrew when you want text to match soft or rounded UI elements or want a different typographic voice. **Why:** Coordination with rounded interface elements, or an alternative voice. **Kind:** aesthetic
- **HIG-typography-11** Do not pick discrete optical sizes (such as Text and Display) by hand unless your design tool lacks full variable-font support. **Why:** The system fonts are variable fonts with dynamic optical sizes, so the system interpolates each glyph to suit the point size. **Kind:** system-behaviour
- **HIG-typography-12** Use the system fonts' range of weights (Ultralight to Black) and, for SF, widths (including Condensed and Expanded) to build hierarchy and stay legible across sizes and contexts. **Why:** The range exists to support clear hierarchy and legibility, and SF Symbols share the same weights so symbols and adjacent text can be weight-matched exactly at any size or style. **Kind:** system-behaviour
- **HIG-typography-13** Consider using an SF Symbol when you need to show a concept or object, especially inside text. **Why:** Symbols integrate with the San Francisco font and align automatically with text at every weight and size. **Kind:** system-behaviour
- **HIG-typography-14** Consider using the built-in text styles (each defines a weight, point size and leading for every text size). **Why:** They give a convenient, consistent hierarchy, and with system fonts they bring support for Dynamic Type and the larger accessibility sizes so people can pick the text size that works for them. **Kind:** accessibility **Evidence:** AX-06 agrees (use text styles to get scaling)
- **HIG-typography-15** Modify the built-in text styles with symbolic traits when needed, for example the bold trait to add a level of hierarchy, or a leading adjustment. **Why:** Traits let you add hierarchy, improve readability or save space. **Kind:** usability
- **HIG-typography-16** Use loose leading (more space between lines) for text in wide columns or long passages. **Why:** Extra line space can make it easier for people to keep their place when moving to the next line. **Kind:** usability **Evidence:** RT-05 broader (RT-05 records this long-line benefit as untested; it advises moderate leading generally)
- **HIG-typography-17** Use tight leading when several lines must fit in a height-constrained area such as a list row. **Why:** It helps the text fit. **Kind:** aesthetic **Evidence:** RT-05 conflicts (partial: RT-05 advises against tight leading for any multi-line text)
- **HIG-typography-18** Do not use tight leading for three or more lines of text, even where height is limited. **Why:** none stated **Kind:** none **Values:** three or more lines **Evidence:** RT-05 agrees (avoid tight leading; Apple adds the three-line threshold)
- **HIG-typography-19** Do not embed system fonts in an app or game; reach them through the system font-design constants (default for the system font, serif for New York). **Why:** none stated **Kind:** none
- **HIG-typography-20** Adjust tracking by hand in interface mockups where needed, using the published tracking values. **Why:** In a running app the system font changes tracking dynamically at every point size, so a mockup needs matching tracking to be accurate (though not a discrete optical size). **Kind:** system-behaviour **Values:** see the tracking table under Specifications **Evidence:** RT-06 conflicts (RT-06 says keep body tracking at 0 and never negative; Apple's own values are negative at body sizes)

### Using custom fonts
- **HIG-typography-21** Make sure a custom font is legible, guided by the minimum sizes for styles and weights in the Specifications. **Why:** People need to read it easily at various distances and in varied conditions. **Kind:** usability **Evidence:** RT-01 agrees (platform minimums apply to custom fonts too)
- **HIG-typography-22** Make a custom font behave like the system fonts for accessibility: support Dynamic Type and respond to settings such as Bold Text. **Why:** System fonts do this automatically; a custom font only does it if you implement it. **Kind:** accessibility **Evidence:** AX-06 agrees (custom text must also scale)
- **HIG-typography-23** In a Unity-based game, use Apple's Unity plug-ins to support Dynamic Type, and if they do not suit the game, give players another way to change text size. **Why:** none stated **Kind:** none

### Supporting Dynamic Type
- **HIG-typography-24** Support Dynamic Type, the system feature (on iOS and iPadOS among others) that lets people change the size of visible text. **Why:** It lets people adjust text "to ensure readability and comfort". **Kind:** accessibility **Evidence:** AX-06 agrees (honour system text scaling)
- **HIG-typography-25** Make the layout adapt to every font size, and verify it on iPhone or iPad by turning on Larger Accessibility Text Sizes (Settings > Accessibility > Display & Text Size > Larger Text). **Why:** Text and glyphs need to stay legible and the app comfortably readable at all sizes. **Kind:** accessibility **Evidence:** AX-06 agrees (test at the largest accessibility sizes)
- **HIG-typography-26** Enlarge meaningful interface icons as the font size grows. **Why:** Icons that carry important information must stay easy to see at larger text sizes; SF Symbols scale automatically with Dynamic Type. **Kind:** accessibility
- **HIG-typography-27** Keep truncation to a minimum as font size grows, aiming to show as much useful text at the largest accessibility size as at the largest standard size. **Why:** none stated **Kind:** none **Evidence:** AX-06 agrees (truncated and cropped views are a recorded large-text failure); RT-10 agrees (prefer wrapping to truncating)
- **HIG-typography-28** Do not truncate text in scrollable regions unless people can open a separate view to read the rest. **Why:** none stated **Kind:** none
- **HIG-typography-29** Let a label use as many lines as it needs to show a useful amount of text. **Why:** This prevents truncation in the label. **Kind:** system-behaviour **Evidence:** AX-06 agrees (unlimited label lines)
- **HIG-typography-30** At large font sizes in a horizontally constrained space, consider a stacked layout with the text above secondary items. **Why:** Inline items such as glyphs and timestamps, and container edges, crowd the text and cause truncation or overlap; stacking improves readability. **Kind:** usability **Evidence:** AX-06 agrees (overlap and truncation at large sizes)
- **HIG-typography-31** Reduce the number of text columns as font size increases. **Why:** Multicolumn text is less readable at large sizes because of the limited width; fewer columns avoid truncation. **Kind:** usability **Evidence:** RT-04 agrees (avoid multi-column text that shortens lines)
- **HIG-typography-32** Keep the information hierarchy consistent at every font size, for example keeping primary elements near the top of the view even at very large sizes. **Why:** So people do not lose track of the primary elements. **Kind:** usability

### Platform considerations: iOS, iPadOS
- **HIG-typography-33** Treat SF Pro as the system font on iOS and iPadOS; New York is also available to iOS and iPadOS apps. **Why:** Fact about the platform. **Kind:** system-behaviour

### Specifications
- **HIG-typography-34** Show emphasised variants of the system text styles through symbolic traits (the bold modifier in SwiftUI, the bold trait on the font descriptor in UIKit). **Why:** Fact about the system; the emphasised weight can be medium, semibold, bold or heavy depending on the style. **Kind:** system-behaviour **Values:** emphasised weights per style are in the table below
- **HIG-typography-35** Use the following Dynamic Type values for iOS and iPadOS text styles (cells are size/leading in points; "Large" is the default size). **Why:** Published specification. **Kind:** system-behaviour **Values:** tables below **Evidence:** RT-01 agrees (Body 17/22, Footnote 13/18, Caption 1 12/16, Caption 2 11/13 at Large); RT-05 agrees (Body 17 pt on 22 pt leading); AX-06 agrees (Body reaches 40 pt at AX3 and 53 pt at AX5)

iOS, iPadOS Dynamic Type sizes (size/leading, points):

| Style | Weight | Emphasized weight | xSmall | Small | Medium | Large (default) | xLarge | xxLarge | xxxLarge |
|---|---|---|---|---|---|---|---|---|---|
| Large Title | Regular | Bold | 31/38 | 32/39 | 33/40 | 34/41 | 36/43 | 38/46 | 40/48 |
| Title 1 | Regular | Bold | 25/31 | 26/32 | 27/33 | 28/34 | 30/37 | 32/39 | 34/41 |
| Title 2 | Regular | Bold | 19/24 | 20/25 | 21/26 | 22/28 | 24/30 | 26/32 | 28/34 |
| Title 3 | Regular | Semibold | 17/22 | 18/23 | 19/24 | 20/25 | 22/28 | 24/30 | 26/32 |
| Headline | Semibold | Semibold | 14/19 | 15/20 | 16/21 | 17/22 | 19/24 | 21/26 | 23/29 |
| Body | Regular | Semibold | 14/19 | 15/20 | 16/21 | 17/22 | 19/24 | 21/26 | 23/29 |
| Callout | Regular | Semibold | 13/18 | 14/19 | 15/20 | 16/21 | 18/23 | 20/25 | 22/28 |
| Subhead | Regular | Semibold | 12/16 | 13/18 | 14/19 | 15/20 | 17/22 | 19/24 | 21/28 |
| Footnote | Regular | Semibold | 12/16 | 12/16 | 12/16 | 13/18 | 15/20 | 17/22 | 19/24 |
| Caption 1 | Regular | Semibold | 11/13 | 11/13 | 11/13 | 12/16 | 14/19 | 16/21 | 18/23 |
| Caption 2 | Regular | Semibold | 11/13 | 11/13 | 11/13 | 11/13 | 13/18 | 15/20 | 17/22 |

iOS, iPadOS larger accessibility type sizes (size/leading, points; weights as above):

| Style | AX1 | AX2 | AX3 | AX4 | AX5 |
|---|---|---|---|---|---|
| Large Title | 44/52 | 48/57 | 52/61 | 56/66 | 60/70 |
| Title 1 | 38/46 | 43/51 | 48/57 | 53/62 | 58/68 |
| Title 2 | 34/41 | 39/47 | 44/52 | 50/59 | 56/66 |
| Title 3 | 31/38 | 37/44 | 43/51 | 49/58 | 55/65 |
| Headline | 28/34 | 33/40 | 40/48 | 47/56 | 53/62 |
| Body | 28/34 | 33/40 | 40/48 | 47/56 | 53/62 |
| Callout | 26/32 | 32/39 | 38/46 | 44/52 | 51/60 |
| Subhead | 25/31 | 30/37 | 36/43 | 42/50 | 49/58 |
| Footnote | 23/29 | 27/33 | 33/40 | 38/46 | 44/52 |
| Caption 1 | 22/28 | 26/32 | 32/39 | 37/44 | 43/51 |
| Caption 2 | 20/25 | 24/30 | 29/35 | 34/41 | 40/48 |

- **HIG-typography-36** Use the following tracking values when mocking up iOS and iPadOS interfaces in SF Pro, SF Pro Rounded or New York (Apple publishes one table for iOS, iPadOS and visionOS). **Why:** Published specification; see HIG-typography-20. **Kind:** system-behaviour **Values:** table below **Evidence:** RT-06 conflicts (SF Pro tracking is negative from 13 pt to 23 pt, including -26 thousandths of an em at 17 pt)

iOS, iPadOS tracking values (each cell: tracking in 1/1000 em, then tracking in points in parentheses, as printed by Apple; a dash means Apple lists no row for that size):

| Size (pt) | SF Pro | SF Pro Rounded | New York |
|---|---|---|---|
| 6 | +41 (+0.24) | +87 (+0.51) | +40 (+0.23) |
| 7 | +34 (+0.23) | +80 (+0.54) | +32 (+0.22) |
| 8 | +26 (+0.21) | +72 (+0.57) | +25 (+0.20) |
| 9 | +19 (+0.17) | +65 (+0.57) | +20 (+0.18) |
| 10 | +12 (+0.12) | +58 (+0.57) | +16 (+0.15) |
| 11 | +6 (+0.06) | +52 (+0.56) | +11 (+.12) |
| 12 | 0 (0.0) | +46 (+0.54) | +6 (+0.07) |
| 13 | -6 (-0.08) | +40 (+0.51) | +4 (+0.05) |
| 14 | -11 (-0.15) | +35 (+0.48) | +2 (+0.03) |
| 15 | -16 (-0.23) | +30 (+0.44) | +0 (+0.00) |
| 16 | -20 (-0.31) | +26 (+0.41) | -2 (-0.03) |
| 17 | -26 (-0.43) | +22 (+0.37) | -4 (-0.07) |
| 18 | -25 (-0.44) | +21 (+0.37) | -6 (-0.11) |
| 19 | -24 (-0.45) | +20 (+0.37) | -8 (-0.15) |
| 20 | -23 (-0.45) | +18 (+0.36) | -10 (-0.20) |
| 21 | -18 (-0.36) | +17 (+0.35) | -10 (-0.21) |
| 22 | -12 (-0.26) | +16 (+0.34) | -10 (-0.23) |
| 23 | -4 (-0.10) | +16 (+0.35) | -11 (-0.25) |
| 24 | +3 (+0.07) | +15 (+0.35) | -11 (-0.26) |
| 25 | +6 (+0.15) | +14 (+0.35) | -11 (-0.27) |
| 26 | +8 (+0.22) | +14 (+0.36) | -12 (-0.29) |
| 27 | +11 (+0.29) | +14 (+0.36) | -12 (-0.32) |
| 28 | +14 (+0.38) | +13 (+0.36) | -12 (-0.33) |
| 29 | +14 (+0.40) | +13 (+0.37) | -12 (-0.34) |
| 30 | +14 (+0.40) | +12 (+0.37) | -12 (-0.37) |
| 31 | +13 (+0.39) | +12 (+0.36) | -13 (-0.39) |
| 32 | +13 (+0.41) | +12 (+0.38) | -13 (-0.41) |
| 33 | +12 (+0.40) | +12 (+0.39) | -13 (-0.42) |
| 34 | +12 (+0.40) | +12 (+0.38) | -14 (-0.45) |
| 35 | +11 (+0.38) | +11 (+0.38) | -14 (-0.48) |
| 36 | +10 (+0.37) | +11 (+0.39) | -14 (-0.49) |
| 37 | +10 (+0.36) | +10 (+0.38) | - |
| 38 | +10 (+0.37) | +10 (+0.39) | -14 (-0.52) |
| 39 | +10 (+0.38) | +10 (+0.38) | - |
| 40 | +10 (+0.37) | +10 (+0.39) | -14 (-0.55) |
| 41 | +9 (+0.36) | +10 (+0.38) | - |
| 42 | +9 (+0.37) | +10 (+0.39) | -14 (-0.57) |
| 43 | +9 (+0.38) | +9 (+0.38) | - |
| 44 | +8 (+0.37) | +8 (+0.37) | -14 (-0.62) |
| 45 | +8 (+0.35) | +8 (+0.37) | - |
| 46 | +8 (+0.36) | +8 (+0.36) | -14 (-0.65) |
| 47 | +8 (+0.37) | +8 (+0.37) | - |
| 48 | +8 (+0.35) | +8 (+0.35) | -14 (-0.68) |
| 49 | +7 (+0.33) | +8 (+0.36) | - |
| 50 | +7 (+0.34) | +7 (+0.34) | -14 (-0.71) |
| 51 | +7 (+0.35) | +6 (+0.32) | - |
| 52 | +6 (+0.33) | +6 (+0.33) | -14 (-0.74) |
| 53 | +6 (+0.31) | +6 (+0.31) | - |
| 54 | +6 (+0.32) | +6 (+0.32) | -15 (-0.79) |
| 56 | +6 (+0.30) | +6 (+0.30) | - |
| 58 | +5 (+0.28) | +4 (+0.25) | -15 (-0.85) |
| 60 | +4 (+0.26) | +4 (+0.23) | - |
| 62 | +4 (+0.24) | +4 (+0.21) | -15 (-0.91) |
| 64 | +4 (+0.22) | +3 (+0.19) | - |
| 66 | +3 (+0.19) | +2 (+0.16) | -15 (-0.97) |
| 68 | +2 (+0.17) | +2 (+0.13) | - |
| 70 | +2 (+0.14) | +2 (+0.14) | -16 (-1.06) |
| 72 | +2 (+0.14) | +2 (+0.11) | -16 (-1.09) |
| 76 | +1 (+0.07) | +1 (+0.07) | - |
| 80 | 0 (0) | 0 (0.00) | -16 (-1.21) |
| 84 | 0 (0) | 0 (0.00) | - |
| 88 | 0 (0) | 0 (0.00) | -16 (-1.33) |
| 92 | 0 (0) | 0 (0.00) | - |
| 96 | 0 (0) | 0 (0.00) | -16 (-1.50) |
| 100 | - | - | -16 (-1.56) |
| 120 | - | - | -16 (-1.88) |
| 140 | - | - | -16 (-2.26) |
| 160 | - | - | -16 (-2.58) |
| 180 | - | - | -17 (-2.99) |
| 200 | - | - | -17 (-3.32) |
| 220 | - | - | -18 (-3.76) |
| 240 | - | - | -18 (-4.22) |
| 260 | - | - | -18 (-4.57) |

## SF Symbols (`sf-symbols`)
Source: https://developer.apple.com/design/human-interface-guidelines/sf-symbols

### Overview
- **HIG-sf-symbols-01** Use a symbol to convey an object or concept anywhere an interface icon can appear, such as toolbars, tab bars, context menus and inside text. **Why:** The library offers thousands of consistent, configurable symbols that integrate with the San Francisco font and align automatically with text at all weights and sizes. **Kind:** system-behaviour
- **HIG-sf-symbols-02** Check each symbol and symbol feature against the system version you target. **Why:** Symbols and features introduced in a given year are not available on earlier operating systems. **Kind:** system-behaviour
- **HIG-sf-symbols-03** Do not use SF Symbols, or images confusingly similar to them, in app icons, logos or any other trademarked use. **Why:** The SF Symbols terms and conditions prohibit it. **Kind:** business-policy

### Rendering modes
- **HIG-sf-symbols-04** Choose among the four rendering modes when colouring a symbol: monochrome (one colour on all layers), hierarchical (one colour, opacity varied by each layer's level), palette (two or more colours, one per layer) and multicolor (intrinsic colours). **Why:** The modes give several ways to apply colour, for example several opacities of the accent colour for depth and emphasis, or a contrasting palette that fits different colour schemes. **Kind:** aesthetic **Values:** four rendering modes; in palette mode, giving only two colours to a symbol with three hierarchy levels makes the secondary and tertiary layers share a colour
- **HIG-sf-symbols-05** Use multicolor mode where a symbol's intrinsic colours add meaning. **Why:** Intrinsic colours enhance meaning; Apple's examples are green for a leaf, and red on the slashed-trash symbol to signal data loss. **Kind:** usability
- **HIG-sf-symbols-06** Use system-provided colours for symbols in any rendering mode. **Why:** Symbols then adapt automatically to accessibility accommodations and to appearance modes such as vibrancy and Dark Mode. **Kind:** system-behaviour
- **HIG-sf-symbols-07** Confirm that a symbol's rendering mode works in every context, even when you use the automatic setting that picks the symbol's preferred mode. **Why:** Symbol size and contrast with the background change how well people can make out its details, and a different mode may be more legible in some places. **Kind:** usability

### Gradients
- **HIG-sf-symbols-08** Prefer gradient rendering at larger symbol sizes. **Why:** Gradients (a smooth linear gradient generated from a single source colour, usable in all rendering modes, with system or custom colours, and on custom symbols) render at any size but "look best at larger sizes". **Kind:** aesthetic **Values:** SF Symbols 7 and later

### Variable color
- **HIG-sf-symbols-09** Use variable color to show a characteristic that changes over time, such as capacity or strength, in any rendering mode. **Why:** Variable color applies colour to successive layers as a value crosses thresholds, which communicates the change visually; Apple's example maps the three wave layers of the speaker symbol to three sound ranges plus a no-sound state. **Kind:** system-behaviour **Values:** thresholds between zero and 100 percent
- **HIG-sf-symbols-10** Let a layer opt out of variable color when the thing it depicts does not change. **Why:** In the speaker example, the speaker itself does not change as the sound level changes. **Kind:** usability
- **HIG-sf-symbols-11** Use variable color to communicate change, not depth; use hierarchical rendering for depth and visual hierarchy. **Why:** none stated (Apple only names hierarchical mode as the tool for raising layers and separating foreground from background) **Kind:** none

### Weights and scales
- **HIG-sf-symbols-12** Match a symbol's weight to the adjacent text using the nine symbol weights, ultralight to black. **Why:** Each weight corresponds to a weight of the San Francisco font, allowing precise weight matching while staying flexible across sizes and contexts. **Kind:** system-behaviour **Values:** nine weights
- **HIG-sf-symbols-13** Use the symbol scale (small, medium as the default, or large) to change a symbol's emphasis relative to adjacent text. **Why:** Scales are defined relative to the San Francisco cap height, so changing scale adjusts emphasis without breaking weight matching with text of the same point size. **Kind:** system-behaviour **Values:** three scales; medium is the default

### Design variants
- **HIG-sf-symbols-14** Use design variants such as fill, slash and enclosed to communicate specific states and actions, for example slash for an unavailable item or action and fill for selection. **Why:** Variants communicate precise states and actions while keeping the interface visually consistent and simple. **Kind:** usability
- **HIG-sf-symbols-15** Use the outline variant in toolbars, lists and other places where a symbol sits beside text. **Why:** An outlined symbol has no solid areas and so resembles text. **Kind:** aesthetic
- **HIG-sf-symbols-16** Consider a variant with an enclosing shape, such as a square or circle, at small sizes. **Why:** Enclosures "can improve legibility at small sizes". **Kind:** usability
- **HIG-sf-symbols-17** Use the fill variant in iOS tab bars, swipe actions, and places where an accent colour signals selection. **Why:** Solid areas tend to give a symbol more visual emphasis. **Kind:** usability
- **HIG-sf-symbols-18** Leave the outline-or-fill choice to the containing view in most cases. **Why:** The view that shows a symbol often decides the variant itself: an iOS tab bar prefers fill, a toolbar takes outline. **Kind:** system-behaviour
- **HIG-sf-symbols-19** Rely on the language- and script-specific symbol variants (Latin, Arabic, Hebrew, Hindi, Thai, Chinese, Japanese, Korean, Cyrillic, Devanagari and several Indic numeral systems). **Why:** These variants adapt automatically when the device language changes. **Kind:** system-behaviour

### Animations
- **HIG-sf-symbols-20** Use symbol animations to communicate ideas, give feedback on people's actions, and signal status changes or ongoing activity. **Why:** Apple describes the animations as expressive and configurable; they work on every symbol, rendering mode, weight and scale, and on custom symbols, with control over playback, speed, repetition and reversal. **Kind:** system-behaviour
- **HIG-sf-symbols-21** Use Appear and Disappear to make a symbol gradually emerge into view or recede from it. **Why:** none stated (description of the effect only) **Kind:** none
- **HIG-sf-symbols-22** Use Bounce to signal that an action happened or needs to happen. **Why:** Bounce briefly scales the symbol with an elastic movement, up or down, then returns it to its initial state; it plays once by default. **Kind:** system-behaviour **Values:** plays once by default
- **HIG-sf-symbols-23** Use Scale to draw attention to a selected item or as feedback when people choose a symbol. **Why:** Unlike Bounce, the size change persists until you set a new scale or remove the effect. **Kind:** system-behaviour
- **HIG-sf-symbols-24** Use Pulse to show ongoing activity, playing it continuously until a condition is met. **Why:** Pulse varies opacity over time, by default only on layers annotated to pulse, optionally on all layers. **Kind:** system-behaviour
- **HIG-sf-symbols-25** Use the Variable color animation to show progress or ongoing activity such as playback, connecting or broadcasting. **Why:** It varies layer opacity step by step, either cumulatively (changes persist until the cycle ends) or iteratively (one layer at a time), and can auto-reverse or hide inactive layers; closed-loop symbols (start and end points meet, as in a circular progress indicator) play back seamlessly, unlike open-loop ones. **Kind:** system-behaviour
- **HIG-sf-symbols-26** Use Replace to swap one symbol for another, choosing down-up for a change of state, up-up for a state change with a sense of forward progress, or off-up to emphasise the next available state or action. **Why:** Each configuration carries the meaning Apple assigns to it; Replace works between arbitrary symbols and across all weights and rendering modes. **Kind:** system-behaviour **Values:** three configurations
- **HIG-sf-symbols-27** Expect Magic Replace between symbols with related shapes (slashes drawing on and off, badges appearing or disappearing), and choose a fallback direction if you do not want the default. **Why:** Magic Replace is the default replace animation but does not happen between unrelated symbols, where the down-up animation is used instead. **Kind:** system-behaviour
- **HIG-sf-symbols-28** Use Wiggle to highlight a change or call to action that people might overlook, to add emphasis to an interaction, or to reinforce what a symbol represents (such as an arrow's direction). **Why:** Wiggle moves the symbol back and forth along a directional axis. **Kind:** usability
- **HIG-sf-symbols-29** Use Breathe to convey status changes or ongoing activity such as a recording in progress. **Why:** Breathe smoothly changes both opacity and size (Pulse changes opacity only), giving the symbol a living quality. **Kind:** system-behaviour
- **HIG-sf-symbols-30** Use Rotate as a visual indicator or to imitate a real object's behaviour, for example to confirm that a task in progress is working. **Why:** Rotation turns the whole symbol or, with the By Layer option, only certain parts (such as fan blades). **Kind:** system-behaviour
- **HIG-sf-symbols-31** Use Draw On and Draw Off to convey progress (as with a download) or to reinforce a symbol's meaning (as with a directional arrow). **Why:** The symbol is drawn along a path through guide points, onto or off the screen, with all layers at once, staggered, or one at a time. **Kind:** system-behaviour **Values:** SF Symbols 7 and later
- **HIG-sf-symbols-32** Apply symbol animations sparingly. **Why:** There is no technical limit, but too many animations "can overwhelm an interface and distract people". **Kind:** usability
- **HIG-sf-symbols-33** Make sure each animation serves a clear purpose in communicating the symbol's intent, and consider whether an animation or combination could confuse. **Why:** Each animation type has a distinct movement that communicates a certain kind of action or prompts a certain response, so people will interpret it. **Kind:** usability
- **HIG-sf-symbols-34** Use symbol animations to communicate information more efficiently. **Why:** Animation gives visual feedback that something happened, and can present complex information simply without taking much space. **Kind:** usability
- **HIG-sf-symbols-35** Consider the app's tone when adding animations. **Why:** What an animation conveys should fit the brand identity and the app's overall style and tone. **Kind:** aesthetic

### Custom symbols
- **HIG-sf-symbols-36** Create a custom symbol only when the library lacks what you need, starting from the exported template of a similar symbol. **Why:** none stated (description of the process) **Kind:** none
- **HIG-sf-symbols-37** Do not customise symbols that depict Apple products and features; they may be displayed but not altered. **Why:** They are copyrighted; the SF Symbols app marks them with an Info badge and lists their usage restrictions. **Kind:** business-policy
- **HIG-sf-symbols-38** Annotate each layer of a custom symbol with a specific colour or a hierarchy level (primary, secondary, tertiary). **Why:** Annotation is what lets a custom symbol support the rendering modes, and a different mode can then be used for each instance. **Kind:** system-behaviour
- **HIG-sf-symbols-39** Use the template as a guide, making the custom symbol consistent with system symbols in level of detail, optical weight, alignment, position and perspective, and aim for a symbol that is simple, recognisable, inclusive and directly related to the action or content it stands for. **Why:** none stated beyond consistency with the system-provided symbols **Kind:** aesthetic
- **HIG-sf-symbols-40** Assign negative side margins to a custom symbol if needed, naming each margin with the relevant configuration (for example "left-margin-Regular-M"). **Why:** Negative side margins help optical horizontal alignment when a badge or other element widens the symbol, for example in a stack of folder symbols where only some have a badge. **Kind:** aesthetic
- **HIG-sf-symbols-41** Annotate layers in the SF Symbols app if you want to animate a custom symbol by layer; set the Z-order and, where useful, layer groups. **Why:** The Z-order decides the order in which colour is applied to a variable-color symbol's layers (front-to-back or back-to-front), and groups make related layers move together. **Kind:** system-behaviour
- **HIG-sf-symbols-42** Test a custom symbol with all of the animation presets, and draw it with whole shapes plus an offset path annotated as an erase layer rather than with cutouts. **Why:** Shapes and paths may not look as expected when layers move; whole shapes keep extra layer information that lets animations behave as expected. **Kind:** system-behaviour
- **HIG-sf-symbols-43** Do not draw common variants such as enclosures or badges into a custom symbol; build them with the SF Symbols app's component library. **Why:** The component library produces the common variants while keeping design consistency with the built-in symbols. **Kind:** aesthetic
- **HIG-sf-symbols-44** Provide an alternative text label (accessibility description) for every custom symbol. **Why:** The labels let VoiceOver describe visible interface and content, making navigation easier for people with visual disabilities. **Kind:** accessibility **Evidence:** AX-04 agrees (accessible name for every icon control)
- **HIG-sf-symbols-45** Do not design replicas of Apple products as custom symbols, and do not customise a symbol identified as representing an Apple feature or product. **Why:** Apple products are copyrighted and may not be reproduced. **Kind:** business-policy

### Platform considerations
No additional considerations for iOS or iPadOS.

## Writing (`writing`)
Source: https://developer.apple.com/design/human-interface-guidelines/writing

### Getting started
- **HIG-writing-01** Decide on the app's voice by thinking about who you are addressing, which words are familiar to them, and how you want them to feel. **Why:** Knowing the audience tells you what vocabulary to use; Apple's examples are trust and stability for a banking app, excitement and fun for a game. **Kind:** aesthetic
- **HIG-writing-02** Keep a list of common terms and refer to it. **Why:** Consistent language, with a voice that reflects the app's values, makes everything feel more cohesive. **Kind:** aesthetic
- **HIG-writing-03** Match tone to context: keep the voice but vary the tone with the situation, considering what people are doing in the physical world and in the app (reaching an exercise goal versus hitting a payment error). **Why:** Situational factors affect both what you say and how the text is shown; serious situations call for a straightforward tone, achievements for a light one. **Kind:** usability
- **HIG-writing-04** Be clear: choose easily understood words that convey the right thing, check that every word is needed, use fewer words where possible, and read the text aloud when unsure. **Why:** none stated **Kind:** none **Evidence:** RT-09 agrees (concise copy)
- **HIG-writing-05** Write for everyone: use simple, plain language, write with accessibility and localisation in mind, and avoid jargon and gendered terms. **Why:** To be useful to as many people as possible the app has to speak to as many people as possible. **Kind:** accessibility

### Best practices
- **HIG-writing-06** Consider each screen's purpose, mind the order of elements, and put the most important information first. **Why:** none stated **Kind:** none **Evidence:** RT-10 agrees (front-load the important content)
- **HIG-writing-07** Format text so it is easy to read. **Why:** none stated **Kind:** none **Evidence:** RT-09 agrees (scannable formatting)
- **HIG-writing-08** When conveying more than one idea, consider splitting the text across several screens and think about how information flows across them. **Why:** none stated **Kind:** none
- **HIG-writing-09** Be action oriented: use active voice and clear labels. **Why:** They help people move through the app from one step or screen to the next. **Kind:** usability
- **HIG-writing-10** Label buttons and links with a verb in almost all cases, and put clarity ahead of cute or clever wording ("Send" rather than "Let's do it!"). **Why:** none stated (Apple says the plain label "often works better" without giving a reason) **Kind:** none
- **HIG-writing-11** Do not use "Click here" for links; use descriptive words or phrases instead. **Why:** Descriptive link text is especially important for people who use screen readers. **Kind:** accessibility **Evidence:** AX-04 agrees (the survey it cites ranks links or buttons that do not make sense among the most problematic items)
- **HIG-writing-12** Build language patterns and reuse them. **Why:** Consistency builds familiarity, makes the app feel cohesive, intuitive and carefully designed, and makes writing for the app easier. **Kind:** expectation
- **HIG-writing-13** Adopt capitalisation rules that fit the app's style and apply them consistently, choosing one style per type of UI element (for example title case for all alerts, or sentence case for all headlines). **Why:** How text is formatted reflects the app's voice; Apple says title case is generally seen as formal and sentence case as more casual. **Kind:** aesthetic
- **HIG-writing-14** In multi-step flows give clear guidance and consistent wording: open with something like "Get Started", label onward buttons either with a hint of the next step or with "Continue" or "Next" (but consistently), and signal the end with something like "Done". **Why:** The wording shows that a flow is starting and makes clear when it is complete. **Kind:** usability
- **HIG-writing-15** Use possessive pronouns such as "my" and "your" sparingly, and if you use them, use them consistently without switching perspective. **Why:** They are often unnecessary to establish context; "Favorites" says the same as "Your Favorites" more succinctly. **Kind:** usability
- **HIG-writing-16** Avoid "we" altogether. **Why:** It may be unclear who "we" is, which is a particular problem in error messages; "Unable to load content" is much clearer than a "We're having trouble" message. **Kind:** usability
- **HIG-writing-17** Write for how people use each device: keep language consistent across devices but adjust it where helpful, and describe gestures correctly (say "tap", not "click", on iPhone and iPad). **Why:** People may use the app on several kinds of device, and where and how a device is used, its screen size and its location all affect the writing. **Kind:** expectation
- **HIG-writing-18** Keep text brief on iPhone. **Why:** iPhone offers opportunities for personalisation, but its small screen requires brevity. **Kind:** usability **Evidence:** RT-09 agrees (concise copy)
- **HIG-writing-19** Give clear next steps on any blank screen: guide people toward actions they can take and, if possible, provide a button or link for them. **Why:** An empty screen "can be daunting" when it is not obvious what to do next, and an empty state is a chance to welcome people and teach them about the app. **Kind:** usability **Evidence:** NG-17 agrees (instruction at the point of use rather than in an upfront tutorial)
- **HIG-writing-20** Let an empty state show the app's voice only if the content is useful and fits the context. **Why:** none stated **Kind:** none
- **HIG-writing-21** Do not put crucial information in an empty state. **Why:** Empty states are usually temporary, so the information could disappear. **Kind:** usability
- **HIG-writing-22** Help people avoid errors in the first place. **Why:** none stated (Apple says prevention is always best) **Kind:** none
- **HIG-writing-23** When an error message is needed, show it as close to the problem as possible, avoid blame, and say clearly what the person can do to fix it. **Why:** Errors can be frustrating, and a message that states the fix is more helpful; Apple's example prefers a message giving the required password length over one that only says the password is too short. **Kind:** usability **Evidence:** FI-08 agrees (specific message next to the field)
- **HIG-writing-24** Leave out interjections such as "oops!" and "uh-oh" in error messages. **Why:** They are typically unnecessary and "can sound insincere". **Kind:** aesthetic
- **HIG-writing-25** If wording alone cannot deal with an error that is likely to affect many people, rethink the interaction. **Why:** none stated **Kind:** none
- **HIG-writing-26** Choose the right delivery method (such as a notification, alert or action sheet) and a fitting tone for each message, weighing its urgency and importance, the context in which it will be seen, whether it needs immediate action, and how much supporting information is needed. **Why:** none stated **Kind:** none
- **HIG-writing-27** Keep settings labels clear and simple, labelling them as practically as possible. **Why:** It helps people find the settings they need easily. **Kind:** usability
- **HIG-writing-28** If a setting's label is not enough, add an explanation that describes what the setting does when turned on. **Why:** People can infer the opposite, so the off state need not be described. **Kind:** usability
- **HIG-writing-29** To send someone to a setting, give a direct link or button rather than describing where it is. **Why:** none stated **Kind:** none
- **HIG-writing-30** In text fields, label every field clearly and use hint or placeholder text to show how to format the entry, either as an example (such as "name@example.com") or as a description (such as "Your name"). **Why:** So people know how to format the information. **Kind:** usability **Evidence:** FI-01 agrees (label plus placeholder used only as a format hint; Apple does not say the label must persist); FI-08 agrees (state format before input), but see the cross-check on placeholder versus persistent helper text
- **HIG-writing-31** Show field errors right next to the field, tell people how to enter the information correctly instead of scolding them, and avoid robotic messages with no helpful information such as "Invalid name". **Why:** A message that says what to do ("Use only letters for your name") is better than one that says what not to do. **Kind:** usability **Evidence:** FI-08 agrees (specific error message next to the field)

### Platform considerations
No additional considerations for iOS or iPadOS.

## Privacy (`privacy`)
Source: https://developer.apple.com/design/human-interface-guidelines/privacy

### Overview
- **HIG-privacy-01** Supply details of your privacy practices and the privacy-relevant data you collect when submitting a new or updated app. **Why:** It is required so the App Store can show the information on the product page, where people use it to make an informed decision before downloading. **Kind:** business-policy

### Best practices
- **HIG-privacy-02** Request access only to data you actually need. **Why:** Asking for more than a feature needs, or before the person has shown interest in the feature, "can make it hard for people to trust your app". **Kind:** privacy-trust
- **HIG-privacy-03** Make permission requests as specific as possible. **Why:** It gives people precise control over their data. **Kind:** privacy-trust
- **HIG-privacy-04** Be transparent about how the app collects and uses people's data. **Why:** Apple says people are less likely to be comfortable sharing data when they do not understand exactly how it will be used. **Kind:** privacy-trust **Evidence:** NG-16 agrees (stated reasons raise approval)
- **HIG-privacy-05** Always respect people's choice to use system features such as Hide My Email and Mail Privacy Protection, and understand your obligations on app tracking. **Why:** none stated **Kind:** none
- **HIG-privacy-06** Process data on the device where possible (on iOS, for example, with the Apple Neural Engine and custom Create ML models). **Why:** It avoids "lengthy and potentially risky round trips" to a remote server. **Kind:** privacy-trust
- **HIG-privacy-07** Adopt system-defined privacy protections and follow security best practices, for example relying on CloudKit for encryption and key management of additional data types such as strings, numbers and dates. **Why:** none stated **Kind:** none **Values:** CloudKit example applies to iOS 15 and later

### Requesting permission
- **HIG-privacy-08** Request permission before accessing personal data (location, health, financial, contact and other personally identifying information), user-generated content (emails, messages, calendar data, contacts, gameplay information, Apple Music activity, HomeKit data, and audio, video and photo content), protected resources (Bluetooth peripherals, home automation features, Wi-Fi connections, local networks), device capabilities (camera, microphone), and the advertising identifier used for app tracking. **Why:** The system requires it and shows a standard alert containing your description of why access is needed; people can see the description and change their choice later in Settings > Privacy. **Kind:** system-behaviour
- **HIG-privacy-09** Request permission only when the app clearly needs the data or resource, ideally waiting until people actually use a feature that requires it (for example by offering the Location button once they show interest in such a feature). **Why:** Apple says it is natural for people to be suspicious of a request for personal information or a device capability, especially when the need is not obvious. **Kind:** privacy-trust **Evidence:** NG-16 agrees (ask when the user triggers the feature)
- **HIG-privacy-10** Do not request permission at launch unless the data or resource is required for the app to function. **Why:** People are less likely to be bothered by a launch-time request when the reason is obvious, as with a navigation app and location. **Kind:** privacy-trust **Evidence:** NG-16 agrees (an upfront request especially needs an evident reason)
- **HIG-privacy-11** Write a purpose string that clearly describes how the app uses the ability, data or resource: a brief, complete sentence that is straightforward, specific and easy to understand, in sentence case, without passive voice, ending with a period. **Why:** none stated directly; the alert shows the string after the app name and before the buttons, and Apple's examples favour an active sentence that says how and why the data is collected over a vague passive one or an imperative with no justification. **Kind:** none **Evidence:** NG-16 broader (a purpose string raised approval, but its content showed no detectable effect in the study cited there)

### Pre-alert screens, windows, or views
- **HIG-privacy-12** Rely on the current context to explain a permission request, and show a custom screen before the system alert only if extra detail is essential (this guidance covers camera, microphone, location, contact, calendar and tracking requests). **Why:** Ideally the context already helps people understand why permission is being requested. **Kind:** privacy-trust
- **HIG-privacy-13** Give a pre-alert screen exactly one button, make clear that it opens the system alert, and title it with a term like "Continue" or "Next" rather than "Allow". **Why:** Apple says people can feel manipulated when the screen has a button that does not open the alert, because it diverts them from making their choice, and that a button resembling the alert's allow button in meaning and visual weight makes people more likely to choose the alert's allow button without meaning to. **Kind:** privacy-trust **Values:** one button
- **HIG-privacy-14** Do not add other actions to the pre-alert screen, such as a way to close or cancel without seeing the system alert, unless they are needed to obtain a legal consent. **Why:** none stated separately (it follows the manipulation concern in HIG-privacy-13) **Kind:** none

### Tracking requests
- **HIG-privacy-15** If you want to track as soon as people launch the app, show the system-provided tracking alert before collecting any tracking data. **Why:** Apple states this as a requirement; it calls app tracking a sensitive issue. **Kind:** business-policy
- **HIG-privacy-16** Never put a custom screen, window or view that could confuse or mislead people in front of the system tracking alert (a custom screen describing the benefits of tracking can make sense in some cases). **Why:** Apple says people sometimes tap quickly to dismiss alerts without reading them, and a custom screen that exploits this to influence choices will be rejected by App Store review. **Kind:** business-policy
- **HIG-privacy-17** Do not use the prohibited pre-alert designs: offering incentives, showing a screen that looks like a request, showing an image of the alert, or annotating the screen behind the alert. **Why:** These designs cause App Store rejection. **Kind:** business-policy **Values:** App Review Guidelines 5.1.1 (iv)
- **HIG-privacy-18** You may show a consent screen before or after the App Tracking Transparency alert when it is needed to comply with local privacy laws. **Why:** Apple explicitly allows it. **Kind:** business-policy

### Location button
- **HIG-privacy-19** Understand how the system location button (iOS, iPadOS) behaves: the first tap shows a standard alert explaining how the button limits access and reminding people of the location indicator; after that, each tap grants one-time access that expires when people stop using the app, with no need to reconfirm. **Why:** Fact about the system; with no authorisation status a tap equals choosing Allow Once, and if people earlier chose While Using the App a tap does not change the status. **Kind:** system-behaviour
- **HIG-privacy-20** Consider the location button as a lightweight way to share location for specific features (attaching a location to a message or post, finding a store, identifying something nearby), especially if people often grant your app Allow Once. **Why:** People get the benefit of sharing their location without repeatedly dealing with the alert. **Kind:** usability
- **HIG-privacy-21** Consider customising the location button to harmonise with your interface, within the allowed options: one of the system-provided titles (such as "Current Location" or "Share My Current Location"), the filled or outlined location glyph, the background colour, the title and glyph colour, and the corner radius. **Why:** So the button fits the app's interface. **Kind:** aesthetic
- **HIG-privacy-22** Do not try to change any other visual attribute of the location button. **Why:** The other attributes are fixed "to help people recognize and trust location buttons". **Kind:** privacy-trust
- **HIG-privacy-23** Fix legibility problems the system warns about on a customised location button (such as low-contrast colour combinations or too much translucency), and make sure the title fits without truncation at all accessibility text sizes and in translation. **Why:** If the system finds consistent problems it will not grant location access when the button is tapped, and people may lose trust in the app if the button does not work as they expect. **Kind:** system-behaviour **Evidence:** AX-06 agrees (no truncation at the largest text sizes)

### Protecting data
- **HIG-privacy-24** Use system-provided security technologies when storing information locally, authorising people for specific operations, and moving information across a network. **Why:** It gives people confidence in the app's security and helps preserve their privacy. **Kind:** privacy-trust
- **HIG-privacy-25** Do not rely on passwords alone for authentication: use passkeys in place of passwords where possible, and if passwords remain, require two-factor authentication. **Why:** Two-factor authentication augments security. **Kind:** privacy-trust
- **HIG-privacy-26** Use biometric identification (Apple lists Face ID, Optic ID and Touch ID) for apps people stay logged in to on their device. **Why:** It further protects access to those apps. **Kind:** privacy-trust
- **HIG-privacy-27** Store sensitive information in a keychain. **Why:** A keychain gives "a secure, predictable user experience" for private information. **Kind:** privacy-trust
- **HIG-privacy-28** Never store passwords or other secure content in plain-text files. **Why:** Even with restrictive file permissions, sensitive information is much safer in an encrypted keychain. **Kind:** privacy-trust
- **HIG-privacy-29** Do not invent a custom authentication scheme; prefer system features such as passkeys, Sign in with Apple or Password AutoFill. **Why:** none stated **Kind:** none

### Platform considerations
No additional considerations for iOS or iPadOS.

## Right to left (`right-to-left`)
Source: https://developer.apple.com/design/human-interface-guidelines/right-to-left

### Overview
- **HIG-right-to-left-01** Support right-to-left languages such as Arabic and Hebrew by reversing the interface as needed to match the reading direction of the script. **Why:** When people choose a language for their device, or for just your app, they expect the interface to adapt. **Kind:** expectation
- **HIG-right-to-left-02** Use system-provided elements and standard layouts where you can. **Why:** The system UI frameworks support right-to-left by default and flip their components automatically, so you may not need to change anything. **Kind:** system-behaviour

### Text alignment
- **HIG-right-to-left-03** Adjust text alignment to match the interface direction where the system does not do it for you (text left-aligned with content in a left-to-right layout becomes right-aligned in a right-to-left one). **Why:** The text should follow its content's mirrored position. **Kind:** expectation
- **HIG-right-to-left-04** Align a paragraph according to its own language rather than the current context, while still aligning one- and two-line text blocks to the context's reading direction. **Why:** A paragraph aligned against its language can be hard to read; right-aligning left-to-right text makes the start of each line hard to see. **Kind:** usability **Values:** a paragraph is three or more lines of text; one- and two-line blocks follow the context
- **HIG-right-to-left-05** Use one alignment for all text items in a list, reversing every item including those in a different script. **Why:** It keeps reading and scanning comfortable. **Kind:** usability

### Numbers and characters
- **HIG-right-to-left-06** If the app deals with mathematics or other number-centric topics, find out the appropriate way to display numbers in each supported locale; otherwise rely on the system's number representations. **Why:** Right-to-left languages use different number systems (Hebrew text uses Western Arabic numerals; Arabic text may use Western or Eastern Arabic numerals), and usage varies between and within countries and regions. **Kind:** expectation
- **HIG-right-to-left-07** Do not reverse the order of the digits within a specific number, such as "541", a phone number or a credit card number. **Why:** The digits of a specific number always appear in the same order whatever the language or surrounding content. **Kind:** expectation
- **HIG-right-to-left-08** Reverse the order of numerals that show progress, a counting direction or a specific sequence (as on progress bars, sliders and rating controls), but never flip the numerals themselves. **Why:** The order has to match the direction of the flipped control. **Kind:** expectation

### Controls
- **HIG-right-to-left-09** Flip controls that show progress from one value to another, such as sliders and progress indicators, and swap the positions of the glyphs or images that mark the start and end values. **Why:** Apple says people tend to see forward progress as moving in the direction of the language they read. **Kind:** expectation
- **HIG-right-to-left-10** Flip controls that help people navigate or reach items in a fixed order: a back button points right in a right-to-left layout, and next and previous buttons for an ordered list flip too. **Why:** The flow of screens and items then matches the reading order of the language. **Kind:** expectation
- **HIG-right-to-left-11** Keep the direction of a control that refers to an actual direction or points to an area of the screen. **Why:** A control meaning "to the right" must always point right, whatever the context. **Kind:** usability
- **HIG-right-to-left-12** Visually balance adjacent Latin and right-to-left scripts where needed, typically by increasing the right-to-left font size by about 2 points next to all-capitals Latin text. **Why:** Arabic and Hebrew have no uppercase letters, so in buttons, labels and titles they can look too small beside uppercase Latin text. **Kind:** aesthetic **Values:** about 2 points **Evidence:** RT-14 broader (all caps for short labels; Apple adds a size correction for mixed-script labels)

### Images
- **HIG-right-to-left-13** Do not flip photographs, illustrations or general artwork. **Why:** Flipping often changes an image's meaning, and flipping a copyrighted image could be a violation. **Kind:** usability
- **HIG-right-to-left-14** If an image's content is strongly tied to reading direction, consider making a new version rather than flipping the original. **Why:** none stated separately **Kind:** none
- **HIG-right-to-left-15** Reverse the positions of images whose order is meaningful (chronological, alphabetical, favourite order). **Why:** It preserves the meaning of the order in the right-to-left context. **Kind:** usability

### Interface icons
- **HIG-right-to-left-16** Use SF Symbols for interface icons where possible, and specify directionality on custom symbols. **Why:** SF Symbols supply right-to-left variants and localised symbols for Arabic and Hebrew, among other languages. **Kind:** system-behaviour
- **HIG-right-to-left-17** Flip interface icons that represent text or reading direction (left-aligned bars standing for text become right-aligned bars). **Why:** none stated **Kind:** none
- **HIG-right-to-left-18** Consider a localised version of a custom interface icon that displays actual text. **Why:** Some icons use letters or words to convey a script-related concept, such as font size or a signature; SF Symbols offers separate Latin, Hebrew and Arabic versions of the signature, rich-text and I-beam pointer symbols, among others. **Kind:** expectation
- **HIG-right-to-left-19** For a custom icon that uses letters or words for a concept unrelated to reading or writing, consider an alternative image with no text. **Why:** none stated **Kind:** none
- **HIG-right-to-left-20** Flip an interface icon that shows forward or backward motion (a speaker icon's sound waves should come from the right in a right-to-left layout). **Why:** Apple says people typically read motion in their reading direction as forward and motion against it as backward, so flipping preserves the meaning. **Kind:** expectation
- **HIG-right-to-left-21** Do not flip logos; always show a logo in its original form even if it contains text. **Why:** A flipped logo "confuses people and can have legal repercussions". **Kind:** usability
- **HIG-right-to-left-22** Do not flip universal signs and marks such as the checkmark. **Why:** People expect these to look the same everywhere. **Kind:** expectation
- **HIG-right-to-left-23** In general do not flip interface icons that depict real-world objects unless the object is used to indicate direction (a traditional clock icon stays the same). **Why:** Familiar items work the same everywhere, regardless of language direction. **Kind:** expectation
- **HIG-right-to-left-24** Do not flip an icon just because it shows a tool slanted for right-handed use. **Why:** Apple says most people are right-handed, so flipping is unnecessary and might confuse. **Kind:** usability
- **HIG-right-to-left-25** Before simply flipping a complex custom icon, look at its individual components and overall visual balance, keeping components such as a badge, slash or magnifying glass unflipped where they belong to a design language that applies in every localisation. **Why:** Visual consistency; SF Symbols uses the same backslash for prohibition or negation in both left-to-right and right-to-left versions. **Kind:** aesthetic
- **HIG-right-to-left-26** Flip a component or its position where the localised icon would otherwise not make sense: a badge that depicts actual interface must flip when the interface flips, and for a badge that modifies meaning, check that flipping preserves both the meaning and the icon's balance. **Why:** The localised icon must still make sense and stay visually balanced. **Kind:** aesthetic
- **HIG-right-to-left-27** If a custom icon includes a component that implies handedness, such as a tool, consider keeping the tool's orientation while flipping the base image if necessary. **Why:** none stated **Kind:** none

### Platform considerations
No additional considerations for iOS or iPadOS.

## Generative AI (`generative-ai`)
Source: https://developer.apple.com/design/human-interface-guidelines/generative-ai

### Best practices
- **HIG-generative-ai-01** Design generative features responsibly, considering their direct and indirect effects on people, systems and society, and aim for experiences that are inclusive, carefully designed and protective of privacy. **Why:** A feature is easy to prototype but hard to make robust: unlike classic programming, small input changes, or even the same input repeated, often produce very different outputs, and you cannot always anticipate requests or responses. **Kind:** system-behaviour
- **HIG-generative-ai-02** Keep people in control, so they stay in charge of decisions and of the overall experience. **Why:** Respect for people's agency, given that AI can manipulate and create content. **Kind:** privacy-trust
- **HIG-generative-ai-03** Honour requests when they are in scope and the expected output is clear, and handle sensitive content carefully. **Why:** none stated **Kind:** none
- **HIG-generative-ai-04** Let people dismiss new content they do not want, and revert or retry transformations or other actions they disagree with. **Why:** none stated separately (part of keeping people in control) **Kind:** none
- **HIG-generative-ai-05** Take extra care over how assumptions and personal attributes could affect an AI feature. **Why:** Models learn from data and tend to favour the most common information, which can produce harmful, unintended biases and stereotypes. **Kind:** system-behaviour
- **HIG-generative-ai-06** When generating images or descriptions of people, ask people for the information the feature needs instead of only inferring personal or cultural characteristics, and seek clarity before assuming things such as gender identity or relationship type. **Why:** Assumptions can lead to common stereotypes. **Kind:** usability
- **HIG-generative-ai-07** Test the feature with a diverse set of people. **Why:** To find and correct stereotypes and ensure inclusive results. **Kind:** usability
- **HIG-generative-ai-08** Offer generative features only when and where they provide clear, specific value, such as time savings, better communication or enhanced creativity. **Why:** Generative AI is powerful but is not the right solution for every situation. **Kind:** usability
- **HIG-generative-ai-09** Make the experience good even when generative features are unavailable or people choose not to use them, offering a non-AI fallback when possible. **Why:** AI often plays a complementary role that is not critical to people's goals; Apple's examples are regular emoji alongside Genmoji, and reading notifications without summaries. **Kind:** usability

### Transparency
- **HIG-generative-ai-10** Communicate when and where the app uses AI. **Why:** It sets expectations and lets people knowingly choose to use an AI-powered feature. **Kind:** privacy-trust
- **HIG-generative-ai-11** Never trick someone into thinking they are interacting with, or viewing content written by, a human when it is AI. **Why:** none stated **Kind:** none
- **HIG-generative-ai-12** Make sure the approach to disclosure matches regulations in the regions where the app is offered. **Why:** Regulatory compliance. **Kind:** business-policy
- **HIG-generative-ai-13** Set clear expectations about what an AI feature can and cannot do. **Why:** Making capabilities and limits clear helps people form a mental model of the feature. **Kind:** usability
- **HIG-generative-ai-14** Consider a brief tutorial when introducing an AI feature. **Why:** Offered as one way to set expectations. **Kind:** usability **Evidence:** NG-17 narrower (its one test covered first-launch swipe-through tutorials and found no performance benefit)
- **HIG-generative-ai-15** For open-ended features such as a search bar or generation prompt, consider offering curated suggestions. **Why:** They make it easy to get started. **Kind:** usability
- **HIG-generative-ai-16** If a feature has known limitations, tell people up front, show them how to get good results, and explain why inferior results happen. **Why:** none stated separately (part of setting expectations) **Kind:** none

### Privacy
- **HIG-generative-ai-17** Choose a model type that fits the feature and protects privacy, always weighing privacy alongside capability and performance. **Why:** On-device models keep information on the device, respond quickly and work offline; server-based models are worth considering when a feature needs more processing power or a larger context. **Kind:** privacy-trust
- **HIG-generative-ai-18** For server-based processing, process as much as possible locally and minimise what is shared. **Why:** To protect people's privacy. **Kind:** privacy-trust
- **HIG-generative-ai-19** Tell people their information may be sent to a server, show them what is shared, and help them understand what may be stored off-device or used for training. **Why:** Transparency about server processing. **Kind:** privacy-trust
- **HIG-generative-ai-20** Ask permission before using personal information and usage data. **Why:** Interactions with a model can involve sensitive information such as personal details, messages, photos and feature usage. **Kind:** privacy-trust
- **HIG-generative-ai-21** After getting permission, use the minimum data needed and always offer a clear way to opt out. **Why:** none stated **Kind:** none
- **HIG-generative-ai-22** Get explicit permission, and take care, if sensitive data is needed for model improvement or storage. **Why:** none stated **Kind:** none
- **HIG-generative-ai-23** Understand the privacy approach of any third party you share data with. **Why:** none stated **Kind:** none
- **HIG-generative-ai-24** Be aware that model outputs can inadvertently contain sensitive information. **Why:** Fact about model behaviour. **Kind:** system-behaviour
- **HIG-generative-ai-25** Follow the stricter data rules that apply to apps for children. **Why:** Kids' apps are subject to stricter rules and laws about what data may be used. **Kind:** business-policy
- **HIG-generative-ai-26** Clearly disclose how the app and its model use and store personal information, explaining the benefits concisely and specifically when asking permission, and saying whether personal information is used for training and improvement. **Why:** Apple says people are more likely to be comfortable sharing data when they understand how it is used, and disclosure lets them make an informed decision. **Kind:** privacy-trust **Evidence:** NG-16 agrees (give a reason with a permission request)

### Models and datasets
- **HIG-generative-ai-27** Evaluate model capabilities carefully and get hands-on with the available models and data as early as possible. **Why:** Models differ (some have general knowledge, others are trained for specific tasks), and early hands-on experience orients the design. **Kind:** system-behaviour
- **HIG-generative-ai-28** Plan for some model types being unavailable to people in certain situations. **Why:** Availability depends on device compatibility, network access and battery level; for example the Foundation Models framework needs a compatible device with Apple Intelligence turned on. **Kind:** system-behaviour
- **HIG-generative-ai-29** Choose or create datasets deliberately: include a diverse range of subject-matter representations when teaching and evaluating a model, and learn where the data came from and how it was gathered. **Why:** The data chosen greatly affects the model's behaviour. **Kind:** system-behaviour
- **HIG-generative-ai-30** Hold the relevant licences for all data you do not own, and offer appropriate choices when using people's data. **Why:** none stated (licensing requirement) **Kind:** business-policy
- **HIG-generative-ai-31** Allow time for testing and evaluation to reduce bias and misinformation a model might learn and repeat. **Why:** Most datasets gathered from the real world are imperfect. **Kind:** system-behaviour

### Inputs
- **HIG-generative-ai-32** Guide people in using a generative feature, for example with diverse predefined example inputs. **Why:** Examples hint at what is possible and steer people toward good results. **Kind:** usability
- **HIG-generative-ai-33** Clearly communicate that AI-generated content may contain errors. **Why:** A model unsure how to respond may produce plausible but made-up content, presented convincingly as fact, which can misinform; models sometimes get details such as dates or facts about people wrong. **Kind:** usability
- **HIG-generative-ai-34** Reduce hallucinations by carefully scoping what you ask a model to generate, and do not request factual information unless you are confident the model has verified, current information for the task. **Why:** Scoping lowers the chance of hallucinations and limits their impact. **Kind:** system-behaviour
- **HIG-generative-ai-35** Do not use AI-generated content where a hallucination could misinform and harm someone. **Why:** The potential for harm from misinformation. **Kind:** usability
- **HIG-generative-ai-36** Consider consequences and get permission before irreversible or potentially problematic tasks: avoid automating destructive actions (such as deleting photos) and hard-to-undo actions (such as buying something for a person), and generally ask for confirmation before a significant action on someone's behalf. **Why:** A mistake, or being unable to reverse the action, could cause people more work or stress. **Kind:** usability
- **HIG-generative-ai-37** Review and follow model-specific usage policies and the government and regulatory AI policy of each locale where the feature is available. **Why:** Some situations are prohibited or carry extra rules. **Kind:** business-policy

### Outputs
- **HIG-generative-ai-38** Make generated results easy to refine or revert, for example with controls such as Edit, Undo, Retry or Adjust near the generated content. **Why:** It preserves people's agency while they still benefit from automation. **Kind:** usability
- **HIG-generative-ai-39** Acknowledge when a person's correction or personalisation takes effect with a clear signal. **Why:** The feedback helps people build an accurate mental model of the feature and "fosters trust over time". **Kind:** usability
- **HIG-generative-ai-40** When output is blocked or undesirable, help people improve their request by coaching them on how to succeed next time, and where possible offer example requests. **Why:** Coaching minimises scoped or blocked output and leads to better results; Apple's example is Image Playground saying it cannot use a description. **Kind:** usability
- **HIG-generative-ai-41** Reduce unexpected and harmful outcomes through design and thorough testing: identify risks, write policies for them, and test out-of-scope, unrelated, under-represented, poorly phrased, vague, ambiguous, personal, sensitive, controversial and harm-seeking requests, then use the findings. **Why:** Although people generally mean well, harm can come from accidental or deliberate misuse and from sensitive topics; not every scenario can be mitigated, but a proactive approach reduces the chance of misuse and harm. **Kind:** privacy-trust
- **HIG-generative-ai-42** Strive not to replicate copyrighted content, by building on models that already guard against it, curating inputs (for example a set of pre-approved prompts), or telling the model not to mimic certain content or styles. **Why:** Large models are trained on vast datasets and can unintentionally produce content similar to published, including copyrighted, work. **Kind:** business-policy
- **HIG-generative-ai-43** Factor processing time into the design by providing a loading experience or generating in the background while the person uses another part of the app. **Why:** Generative models typically take longer to produce a result than low-latency non-generative models that can run in real time. **Kind:** system-behaviour **Evidence:** PF-08 agrees (show progress during multi-second waits)
- **HIG-generative-ai-44** Consider giving specific, reassuring feedback during generation that says what is actually happening (for example naming the task) instead of a vague "Processing…" message. **Why:** Apple says specific feedback "reduces uncertainty and makes waiting feel purposeful". **Kind:** usability **Evidence:** PF-11 agrees (explain waits; PF-11 grades the idea as an untested proposition)
- **HIG-generative-ai-45** If something goes wrong during generation, describe what happened in plain language and offer a clear next step. **Why:** none stated **Kind:** none
- **HIG-generative-ai-46** Consider offering several meaningfully different versions of a result instead of one, depending on the feature. **Why:** A choice can give people a greater sense of control and helps close the gap between the model's interpretation and what the person wants. **Kind:** usability

### Continuous improvement
- **HIG-generative-ai-47** Plan how to improve the model over time: make small changes (such as a blocked-word list) often and independently of app releases, schedule significant improvements around regular app updates, plan for fine-tuning, retesting and prompt engineering when moving to a newer base model, and retrain your own model with more data. **Why:** Models may need to adapt to people's behaviour, respond to feedback, include new data and use improved capabilities. **Kind:** system-behaviour
- **HIG-generative-ai-48** Thoroughly test and refine every model update. **Why:** To find and correct unexpected behaviour. **Kind:** system-behaviour
- **HIG-generative-ai-49** Let people give feedback on outputs. **Why:** Feedback helps find and respond to unexpected outcomes that arise despite testing, and lets people say what they like and report outputs that miss their expectations. **Kind:** usability
- **HIG-generative-ai-50** Take feedback seriously and resolve issues quickly. **Why:** It establishes trust. **Kind:** privacy-trust
- **HIG-generative-ai-51** Always make giving feedback voluntary. **Why:** none stated **Kind:** none
- **HIG-generative-ai-52** Put the feedback control in a clear place that does not interrupt the experience. **Why:** To respect people's time. **Kind:** usability
- **HIG-generative-ai-53** Consider a quick way to give positive and negative feedback, such as thumbs-up and thumbs-down buttons, and optionally a way to send detailed feedback for complicated issues. **Why:** none stated **Kind:** none
- **HIG-generative-ai-54** Design features to be flexible and adaptable, for example by separating the model from the user experience so the model can be swapped later without changing the experience. **Why:** Generative AI is advancing quickly and models and their resource needs keep changing. **Kind:** system-behaviour

### Platform considerations
No additional considerations for iOS or iPadOS.

## Machine learning (`machine-learning`)
Source: https://developer.apple.com/design/human-interface-guidelines/machine-learning

### Planning your design
- **HIG-machine-learning-01** Keep the intended app experience in mind while designing models, and be ready to change how you use data and metrics if the experience has to change. **Why:** Adjusting a model's behaviour can take a long time. **Kind:** system-behaviour
- **HIG-machine-learning-02** Start by defining the role machine learning plays in the app, then use that role to decide how the app receives and displays data. **Why:** A machine-learning app reacts to changing data, so you cannot design fixed reactions to a fixed set of scenarios; defining the role reveals where ML can affect the experience. **Kind:** system-behaviour

### The role of machine learning in your app
- **HIG-machine-learning-03** Decide whether ML is critical or complementary to the app (complementary if the app still works without the feature), and make results more accurate and reliable the more central the feature is. **Why:** Apple says people expect accurate, reliable results from features central to an app's purpose and are often more forgiving of secondary features. **Kind:** expectation
- **HIG-machine-learning-04** Know as much as possible about the data a feature needs, and prioritise accuracy and reliability for features that use sensitive data. **Why:** The more sensitive the data, the more serious the consequences of wrong results: a mistaken health recommendation may cause anxiety and lost trust, a mistaken music recommendation is inconsequential. **Kind:** privacy-trust
- **HIG-machine-learning-05** Protect user privacy at all times, whatever the sensitivity of the data. **Why:** none stated **Kind:** none
- **HIG-machine-learning-06** For a proactive feature (one that gives results unasked), consider using additional data to make results less likely to seem intrusive or irrelevant. **Why:** Because people did not ask for the results, they may tolerate low-quality information less. **Kind:** expectation
- **HIG-machine-learning-07** Consider whether a feature is visible or invisible when thinking about how it communicates reliability and receives feedback. **Why:** With a visible feature people judge reliability as they choose among its results; an invisible feature struggles to communicate reliability or get feedback because people may not know it exists. **Kind:** usability
- **HIG-machine-learning-08** Consider whether the model improves dynamically (as people use the feature) or statically (only with app updates). **Why:** The choice affects other parts of the experience; dynamic features often include calibration and feedback, static ones might not. **Kind:** system-behaviour

### Explicit feedback
- **HIG-machine-learning-09** Treat favouriting and social feedback as implicit feedback, not explicit. **Why:** They do not answer an app-specific request; people use them for their own goals. **Kind:** usability
- **HIG-machine-learning-10** Request explicit feedback only when necessary, and consider implicit feedback first. **Why:** Explicit feedback requires people to act, and implicit feedback teaches you how people use the app without extra work for them. **Kind:** usability
- **HIG-machine-learning-11** Always make giving explicit feedback voluntary. **Why:** You want to show that feedback can improve the experience without making people feel it is mandatory. **Kind:** usability
- **HIG-machine-learning-12** Describe each explicit feedback option and its consequence in simple, direct language (for example an option to suggest less of a genre, or to mute a topic for a week), and avoid imprecise terms such as "dislike". **Why:** Imprecise terms do not convey consequences and can be hard to translate; a concrete description tells people what will happen. **Kind:** usability
- **HIG-machine-learning-13** Add an icon to an option description if it aids understanding, but do not use an icon alone. **Why:** Icons can clarify or emphasise part of a description; alone, an icon may not be clear enough to convey granularity or consequences. **Kind:** usability **Evidence:** NG-07 agrees (pair icons with text labels)
- **HIG-machine-learning-14** Consider offering several options when requesting explicit feedback, becoming progressively more specific. **Why:** Several options can give a sense of control and help people identify and remove unwanted suggestions; progressive specificity makes it easy to clarify a response. **Kind:** usability
- **HIG-machine-learning-15** Act on explicit feedback immediately and persist the result, for example hiding content people reject and keeping it from appearing elsewhere in the app. **Why:** Reacting at once and showing that the app remembers builds people's trust in the value of giving feedback. **Kind:** privacy-trust
- **HIG-machine-learning-16** Consider using explicit feedback to improve when and where results are shown. **Why:** People may like a result but not want it at certain times or in certain contexts. **Kind:** usability

### Implicit feedback
- **HIG-machine-learning-17** Always secure people's information gathered through implicit feedback. **Why:** Implicit feedback can collect potentially sensitive information. **Kind:** privacy-trust
- **HIG-machine-learning-18** Help people control their information: tell them how the app gets and shares it, and give them ways to restrict its flow. **Why:** Apple says that although most people understand the benefit of making information available to multiple apps, they may be surprised when actions in one app affect another, and may assume apps are sharing private information and lose trust. **Kind:** privacy-trust
- **HIG-machine-learning-19** Do not let implicit feedback reduce people's opportunities to explore. **Why:** Implicit feedback reinforces existing behaviour, which can help in the short term and hurt in the long term by not encouraging new things. **Kind:** usability
- **HIG-machine-learning-20** Where possible combine several feedback signals from multiple sources and interactions. **Why:** Implicit feedback is indirect, so intent is hard to read: viewing, sharing and saving a photo does not necessarily mean liking it. **Kind:** usability
- **HIG-machine-learning-21** Consider withholding recommendations based on implicit feedback about private or sensitive topics. **Why:** Apple says people often share accounts and devices or move from a personal device to a communal one. **Kind:** privacy-trust
- **HIG-machine-learning-22** Give priority to recent implicit feedback, falling back to historical feedback when none is available. **Why:** Apple says people's tastes can change frequently; Face ID likewise prioritises recent facial input. **Kind:** usability
- **HIG-machine-learning-23** Update predictions at a pace that fits the person's mental model of the feature. **Why:** People expect typing suggestions to update at once, whereas continuously changing song recommendations are hard to consider and could leave people feeling rushed or overwhelmed. **Kind:** expectation
- **HIG-machine-learning-24** Expect implicit feedback to change when you change the interface, and allow for that when interpreting it. **Why:** Even small changes, such as moving a button, can noticeably change the amount and type of feedback without any change in the benefit people get. **Kind:** system-behaviour
- **HIG-machine-learning-25** Beware of confirmation bias; do not rely on implicit feedback alone. **Why:** Implicit feedback is limited to what people can see and do, and rarely reveals new things they might want. **Kind:** usability

### Calibration
- **HIG-machine-learning-26** Use calibration (asking people for information a feature needs in order to work) only when the feature cannot function without it; otherwise gather the information through implicit or possibly explicit feedback. **Why:** none stated **Kind:** none
- **HIG-machine-learning-27** Always secure the information people provide during calibration. **Why:** It may be sensitive. **Kind:** privacy-trust
- **HIG-machine-learning-28** Be clear about why you need people's information, describing briefly what the feature does rather than how it works. **Why:** Calibration usually comes before people can use the feature, so they must understand the value of providing information. **Kind:** privacy-trust
- **HIG-machine-learning-29** Collect only the most essential information. **Why:** Asking for little can make people more comfortable taking part and increase their trust in the app. **Kind:** privacy-trust
- **HIG-machine-learning-30** Do not ask people to calibrate more than once, do it early, and afterwards update what you know through implicit or explicit feedback; the exception is calibration against an object rather than a person (such as each new playing field). **Why:** none stated **Kind:** none **Values:** once
- **HIG-machine-learning-31** Make calibration quick and easy: ask for a few important items and infer the rest, do not ask for information most people would have to look up, and do not ask for actions that might be difficult. **Why:** Even a short calibration takes people's time and effort; it should be easy to respond without lowering the quality of the information. **Kind:** usability
- **HIG-machine-learning-32** Make sure people know how to calibrate successfully by giving an explicit goal and showing progress toward it. **Why:** none stated (Apple's example is Face ID's brief instructions and changing tick marks) **Kind:** none
- **HIG-machine-learning-33** Give help immediately if progress stalls: offer actionable recommendations, never imply something is wrong or that the person is at fault, and never leave them without a next step. **Why:** Stalled progress can make people feel stuck or powerless and lose trust in the app. **Kind:** usability
- **HIG-machine-learning-34** Confirm success the moment calibration is complete and give a clear path to using the feature. **Why:** It rewards people's time and effort, and an explicit ending helps them turn their attention to the feature. **Kind:** usability
- **HIG-machine-learning-35** Let people cancel calibration at any point, without implied judgement and without any message about the cancelled calibration. **Why:** No message is needed because people get another chance the next time they try the feature. **Kind:** usability
- **HIG-machine-learning-36** Give people a way to update or remove information they provided during calibration, including outside the calibration experience. **Why:** Editing gives people more control and can raise their trust in the app; access outside calibration lets them feel free to change it at any time. **Kind:** privacy-trust

### Mistakes
- **HIG-machine-learning-37** Anticipate mistakes, designing ways to avoid them and to soften them when they happen. **Why:** Mistakes are inevitable, and they can damage the experience and reduce people's trust. **Kind:** usability
- **HIG-machine-learning-38** Give people tools to handle mistakes that can address the consequences. **Why:** Mistakes have a wide range of consequences. **Kind:** usability
- **HIG-machine-learning-39** Learn from mistakes only when doing so improves the app. **Why:** Each mistake can refine the models, but learning from some mistakes may make the experience unpredictable. **Kind:** system-behaviour
- **HIG-machine-learning-40** Understand how serious a mistake's consequences are, and provide corrective actions or tools in proportion. **Why:** Consequences differ: a wrong keyboard suggestion may annoy, a route that causes a missed flight is a serious inconvenience. **Kind:** usability
- **HIG-machine-learning-41** Make frequent or predictable mistakes easy to correct. **Why:** Without an easy way to correct mistakes, people can lose trust in the app. **Kind:** privacy-trust
- **HIG-machine-learning-42** Keep updating the feature to reflect people's changing interests and preferences (for example through implicit feedback and domain information such as current trends), ideally with no work required from people. **Why:** It helps avoid mistakes. **Kind:** usability
- **HIG-machine-learning-43** Where possible address mistakes without complicating the interface, weighing each pattern's effect on the UI against its potential to compound the mistake. **Why:** Corrections and limitations tend to fit into an interface easily while attributions can be harder to fit, and a wrong attribution magnifies the original mistake. **Kind:** usability
- **HIG-machine-learning-44** Take particular care to avoid mistakes in proactive features. **Why:** People did not request the feature, so they often have less patience with its mistakes, and such mistakes can make them feel less in control. **Kind:** expectation
- **HIG-machine-learning-45** When reducing mistakes in one area, consider the effect on other areas and on overall accuracy, and use what you know of people's preferences to choose where to work. **Why:** Optimising for one case can degrade another (better dog recognition may mean worse cat recognition), and mistakes evolve as models evolve. **Kind:** system-behaviour

### Corrections
- **HIG-machine-learning-46** Give people familiar, easy ways to correct the app's mistakes, for example by showing the steps the app took in an automated task so the same controls can refine or undo the result. **Why:** People should not be confused about how to fix a mistake. **Kind:** usability
- **HIG-machine-learning-47** Deliver immediate value when people make a correction by showing the corrected content at once, especially for critical features or direct input, and persist the update. **Why:** It rewards people's effort and spares them from making the same correction again. **Kind:** usability
- **HIG-machine-learning-48** Let people correct their corrections, responding immediately and persisting the change. **Why:** People sometimes make a correction without realising they have made a mistake. **Kind:** usability
- **HIG-machine-learning-49** Always weigh a feature's benefit against the effort needed to correct it. **Why:** People may accept mistakes from an automating feature but are likely to stop using it if doing the task themselves seems easier. **Kind:** usability
- **HIG-machine-learning-50** Never rely on corrections to compensate for low-quality results. **Why:** Depending on corrections may erode trust in the app and reduce the feature's value. **Kind:** privacy-trust
- **HIG-machine-learning-51** Learn from corrections when it makes sense, first making sure the correction will lead to better results. **Why:** A correction is implicit feedback about where the app falls short of expectations. **Kind:** system-behaviour
- **HIG-machine-learning-52** Prefer guided corrections (which suggest specific alternatives) to freeform ones where possible; the two can be combined. **Why:** Guided corrections need less effort; freeform ones need more input from people. **Kind:** usability

### Multiple options
- **HIG-machine-learning-53** Consider presenting several results to choose from rather than one (as suggested options, requested options, or corrections), depending on the feature. **Why:** Several options can give a greater sense of control, help close the gap between the model's predictions and what people want, and encourage realistic expectations of the results. **Kind:** usability
- **HIG-machine-learning-54** Prefer diverse options, balancing accuracy against diversity where possible. **Why:** Different types of options help people pick the one they prefer and can suggest new items of interest. **Kind:** usability
- **HIG-machine-learning-55** In general do not provide too many options. **Why:** People must evaluate each option before choosing, so "having more options increases cognitive load". **Kind:** usability **Evidence:** NG-04 narrower (it rejects Hick's law as a basis for "fewer options are faster" but accepts that scanning time limits how many options fit)
- **HIG-machine-learning-56** Where possible list options on one screen. **Why:** So people do not have to scroll to find the right one. **Kind:** usability
- **HIG-machine-learning-57** List the most likely option first, using confidence values (if you know how they relate to result quality) or context such as time of day or location to rank. **Why:** none stated **Kind:** none
- **HIG-machine-learning-58** If it makes sense, select the first option by default. **Why:** People can then reach their goal quickly without reading every option. **Kind:** usability
- **HIG-machine-learning-59** Make options easy to tell apart and choose: when they look alike give each a brief description that highlights the differences, and when there are too many for one view consider grouping them into categories people can scan quickly. **Why:** People often have to choose quickly, as when picking a route. **Kind:** usability
- **HIG-machine-learning-60** Learn from people's selections when it does not harm the experience. **Why:** Each selection is implicit feedback that can refine the options and make the first option more likely to be right; continuing to offer wrong results is likely to reduce trust in the app's predictions. **Kind:** usability

### Confidence
- **HIG-machine-learning-61** Verify that confidence values correspond to result quality (for example by reviewing several thresholds or comparing app versions), and do not convey confidence to people if you are unsure of the relationship. **Why:** Higher confidence does not necessarily mean a better result or experience. **Kind:** system-behaviour
- **HIG-machine-learning-62** Know what your confidence values mean before deciding how to present them. **Why:** People may forgive low-quality results, especially with attribution or context, but showing low-quality results prominently is likely to erode trust. **Kind:** privacy-trust
- **HIG-machine-learning-63** In general translate confidence values into concepts people already understand, such as an attribution naming the behaviour behind a suggestion, instead of displaying a raw value. **Why:** A bare number (Apple's example is a "97% match" label) does not tell people enough to make a choice, whereas an attribution can be more actionable. **Kind:** usability
- **HIG-machine-learning-64** Where attributions do not help, consider ranking or ordering results to imply confidence, and if confidence must be shown directly consider semantic categories such as "high chance" and "low chance". **Why:** Categories give the values context and help people understand and compare results. **Kind:** usability
- **HIG-machine-learning-65** Where people expect statistical or numerical information (weather forecasts, sports statistics, polling), show confidence values that help them interpret the results, such as an interval or percentage. **Why:** In these domains results usually come with specific values expressing accuracy. **Kind:** expectation
- **HIG-machine-learning-66** Whenever possible convey confidence as an actionable suggestion (for example whether now is a good time to buy). **Why:** Knowing people's goals lets you express confidence in a way that helps them decide; numerical values would be less valuable than a suggestion. **Kind:** usability
- **HIG-machine-learning-67** Consider changing how results are presented at different confidence thresholds, for example showing results directly when confidence is high and asking people to confirm when it is lower. **Why:** It is worth adapting when high or low confidence meaningfully changes how people can experience the results. **Kind:** usability
- **HIG-machine-learning-68** When confidence values are known to track quality, generally do not show low-confidence results, and set a confidence threshold below which suggestions and proactive features offer nothing. **Why:** Poor results, especially unrequested ones, can annoy people and cost their trust in the feature. **Kind:** usability

### Attribution
- **HIG-machine-learning-69** Consider attributions (statements of the basis for a result, without explaining how the model works) to give transparency and insight, deciding by the effect you want: encouraging people to change what they do, reducing the impact of mistakes, helping people build a mental model, or promoting trust over time. **Why:** Attributions give people insight into where results come from. **Kind:** privacy-trust
- **HIG-machine-learning-70** Consider attributions to help people tell results apart. **Why:** When results are offered as options, an attribution lets people choose by understanding the premise behind each. **Kind:** usability
- **HIG-machine-learning-71** Make attributions neither too specific nor too general. **Why:** Overly specific ones can feel like extra interpretive work or like being watched too closely; overly general ones give little useful information and can make people feel they are not treated as individuals. **Kind:** usability
- **HIG-machine-learning-72** Keep attributions factual and based on objective analysis, never implying understanding or judgement of people's emotions, preferences or beliefs (say they have read a genre, not that they love it). **Why:** An attribution should help people reason about a result, not provoke an emotional response. **Kind:** usability
- **HIG-machine-learning-73** In general avoid technical or statistical jargon in attributions, unless the result itself is statistical or technical (weather, sports, polling and election results, scientific data). **Why:** In most situations percentages, statistics and jargon do not help people assess the results. **Kind:** usability

### Limitations
- **HIG-machine-learning-74** Identify the scenarios in which a feature's limitations affect the experience and design ways for people to work with them. **Why:** When expectations and actual capability do not match, a limitation can look like a defect. **Kind:** expectation
- **HIG-machine-learning-75** Help people form realistic expectations: for a serious but rare limitation consider telling people before they use the feature (in marketing or in context), and for minor ones use attribution. **Why:** People can then decide how far to rely on the feature. **Kind:** usability
- **HIG-machine-learning-76** Show people proactively how to get the best results. **Why:** Without guidance people may assume the feature will do everything they want; guidance helps them benefit and build a more accurate mental model. **Kind:** usability **Evidence:** NG-17 agrees (guidance in context rather than an upfront tutorial)
- **HIG-machine-learning-77** Use placeholder text to suggest input, as a search field does by naming the kinds of things that can be searched. **Why:** It shows people what the feature accepts before they start typing. **Kind:** usability
- **HIG-machine-learning-78** Give feedback on people's actions as they use the feature, guiding them toward a result without overwhelming them (for example suggesting better lighting or moving closer to the camera). **Why:** It steers people toward good results in the moment. **Kind:** usability
- **HIG-machine-learning-79** Suggest alternative ways to reach the goal instead of showing no results. **Why:** none stated (Apple adds that this only works if you understand the goal well enough to suggest sensible alternatives) **Kind:** none
- **HIG-machine-learning-80** Explain how limitations cause unsatisfactory results, ideally by recognising and describing the reason for a poor result. **Why:** People can become frustrated when a feature seems to work only intermittently; explanations make them aware of limits and adjust expectations. **Kind:** usability
- **HIG-machine-learning-81** Consider telling people when a limitation has been removed. **Why:** Frequent users learn to avoid interactions that fail, so a notice lets them update their mental model and return to what they had been avoiding. **Kind:** usability

### Platform considerations
No additional considerations for iOS or iPadOS.

## Cross-check against the evidence base

Conflicts and tensions:
- **HIG-typography-20, HIG-typography-36 vs RT-06.** RT-06's design implication says to keep body text at tracking 0 and never apply negative letter spacing to body or caption text. Apple's published SF Pro tracking is negative from 13 pt to 23 pt (for example -26 thousandths of an em, -0.43 pt, at 17 pt), is 0 only at 12 pt, and is positive at 11 pt and below and at 24 pt and above; New York is negative from 16 pt upward. The system applies these automatically, so the platform default for body text is itself slightly negative and RT-06 should be worded as "do not tighten beyond the font's default".
- **HIG-typography-08 vs AX-06.** Apple says not all text needs to grow equally when people enlarge text (tab titles are its example of text people do not expect to grow), on the stated ground that people mainly want the content they care about to be larger. AX-06 (WCAG 1.4.4 and Apple's own Larger Text criteria) expects text to reach 200% without loss of content. Apple cites no data for its claim about what people want.
- **HIG-typography-17, HIG-typography-18 vs RT-05.** RT-05 advises against tight leading for multi-line text. Apple permits tight leading where height is constrained and draws the line at three or more lines, so by implication tight leading is acceptable for two-line text. Apple gives no reason for the three-line threshold.
- **HIG-typography-16 vs RT-05.** Apple states that looser leading helps people keep their place on wide columns and long passages. RT-05 records (from Dyson 2004) that this effect has not been established. Apple cites no data.
- **HIG-typography-35 vs RT-05 (arithmetic on Apple's table, not an Apple statement).** RT-05 recommends line height of 1.3 to 1.5 times font size and never below about 1.15. Apple's Body is 17/22 (about 1.29) at the default size but 53/62 (about 1.17) at AX5, and Caption 2 is 11/13 (about 1.18) at the default size, so the system's own leading falls below RT-05's recommended band for captions and at accessibility sizes.
- **HIG-privacy-11 vs NG-16.** Apple prescribes the wording of the purpose string in detail (specific, active voice, says how and why) but gives no evidence that wording quality changes outcomes. NG-16 reports that the presence of a purpose string raised approval while its content had no detectable effect in the study it cites.
- **HIG-writing-30 vs FI-08 and FI-01.** Apple recommends hint or placeholder text to show the expected format. FI-08 asks for format rules as persistent helper text, and FI-01 notes that placeholder hints vanish once typing starts, which is when people correcting an error need them. Apple does say to label every field, which agrees with FI-01, but does not say the label or hint must stay visible.
- **HIG-generative-ai-14 vs NG-17.** Apple suggests a brief tutorial when introducing an AI feature. NG-17's one quantitative test found first-launch card tutorials gave no gain in success or speed and lowered perceived ease. The cases differ (feature introduction versus first launch), and Apple's other suggestions (HIG-generative-ai-15, HIG-machine-learning-76 to -78, HIG-writing-19) are in-context guidance, which NG-17 favours.
- **HIG-writing-18 vs RT-08.** Apple says small screens such as iPhone "require brevity". RT-08 warns against cutting content for phones on the assumption that mobile readers understand less. Apple's stated ground is screen size, not comprehension, so this is a tension in emphasis rather than a contradiction; it agrees with RT-09.
- **HIG-machine-learning-55 vs NG-04.** Apple asserts that more options increase cognitive load and recommends limiting them. NG-04 rejects the usual Hick's-law justification for "fewer options are faster". Apple's claim concerns evaluating ML-generated options, not navigation, and cites no data.

Sharpening and new specific values:
- **RT-01:** HIG-typography-35 confirms the 11 pt floor across the whole Dynamic Type range: Caption 1 and Caption 2 sit at 11 pt from xSmall through Medium (Caption 2 also at Large), Footnote stays at 12 pt from xSmall through Medium, and the smallest Body is 14 pt at xSmall. There are 12 sizes: seven standard (xSmall to xxxLarge) and five accessibility (AX1 to AX5). The December 16, 2025 revision added an emphasised weight for each style (Bold for Large Title, Title 1 and Title 2; Semibold for the others).
- **AX-06:** HIG-typography-35 gives the values behind Apple's 200% statement. Body is 17 pt at Large and 28, 33, 40, 47 and 53 pt at AX1 to AX5. By my arithmetic that is about 235% at AX3 and about 312% at AX5, matching the Apple wording quoted in AX-06. Scaling is not uniform across styles (again my arithmetic): Large Title goes from 34 pt to 60 pt (about 176%, never reaching 200%), while Caption 2 goes from 11 pt to 40 pt (about 364%).
- **AX-06:** HIG-typography-26 to -32 add concrete large-text layout rules: enlarge meaningful icons, show as much useful text at the largest accessibility size as at the largest standard size, do not truncate in scrollable regions without a way to read the rest, stack text above secondary items, reduce columns, and keep primary elements near the top.
- **RT-05:** HIG-typography-18 adds a threshold: no tight leading for three or more lines.
- **RT-14:** HIG-right-to-left-12 adds a value for mixed-script labels: increase Arabic or Hebrew text by about 2 points beside all-capitals Latin text.
- **RT-10:** its boundary conditions say right-to-left reading was not checked. The right-to-left page supplies Apple's rules (mirror layouts; a paragraph is three or more lines and is aligned by its own language; one- and two-line blocks follow the interface direction), but these are guidance, not data on scanning behaviour.
- **NG-16:** HIG-privacy-13, -14 and -17 add constraints on a pre-permission screen that NG-16's design implication does not mention: exactly one button, labelled "Continue" or "Next" rather than "Allow", no close or cancel, and for tracking no incentives, imitation requests, alert images or annotations (App Review Guidelines 5.1.1 (iv)). HIG-privacy-09 and -10 agree with NG-16 on asking in context.
- **FI-08:** HIG-writing-23 and -31 agree and add wording guidance: state the fix rather than the fault, no blame, no interjections, no "we".
- **AX-04:** HIG-sf-symbols-44 (accessibility descriptions for custom symbols) and HIG-writing-11 (no "Click here" links) agree.
- **NG-07:** HIG-machine-learning-13 agrees for feedback options (no icon on its own).
- **PF-08, PF-11:** HIG-generative-ai-43 and -44 agree. Apple's statement that specific progress text reduces uncertainty and makes waiting feel purposeful is the same untested proposition PF-11 grades C.
- **RT-12:** the typography page offers a serif (New York) and a sans serif (San Francisco) family and makes no legibility claim for either.
- **Internal inconsistency within the HIG:** HIG-generative-ai-53 suggests thumbs-up and thumbs-down buttons for quick feedback, while HIG-machine-learning-12 and -13 say to avoid imprecise terms like "dislike" and not to use an icon alone because neither conveys consequences.

Empirical claims Apple makes without citing data (none of the nine pages cites a study, dataset or figure for any behavioural claim):
- Typography: light weights are hard to see, especially when small (HIG-typography-04); too many typefaces hinder readability (HIG-typography-07); people who choose larger text mainly want the content they care about enlarged and do not expect tab titles to grow (HIG-typography-08); loose leading helps people keep their place on long lines (HIG-typography-16); multicolumn text is less readable at large sizes (HIG-typography-31).
- SF Symbols: enclosing shapes can improve legibility at small sizes (HIG-sf-symbols-16); too many animations overwhelm and distract (HIG-sf-symbols-32).
- Writing: a plain verb label often works better than a clever one (HIG-writing-10); consistency builds familiarity (HIG-writing-12); an empty screen can be daunting (HIG-writing-19); interjections can sound insincere (HIG-writing-24).
- Privacy: over-asking makes it hard for people to trust an app (HIG-privacy-02); people are less comfortable sharing data when they do not understand its use (HIG-privacy-04); people are naturally suspicious of permission requests with no obvious need (HIG-privacy-09); launch-time requests bother people less when the reason is obvious (HIG-privacy-10); a pre-alert button resembling "Allow" makes people more likely to allow without meaning to (HIG-privacy-13); people sometimes tap quickly to dismiss alerts without reading them (HIG-privacy-16).
- Right to left: a paragraph aligned against its language is hard to read (HIG-right-to-left-04); people see forward progress and forward motion as following their reading direction (HIG-right-to-left-09, -20); most people are right-handed (HIG-right-to-left-24).
- Generative AI: people are more comfortable sharing data when they understand its use (HIG-generative-ai-26); specific progress messages reduce uncertainty and make waiting feel purposeful (HIG-generative-ai-44); a choice of results gives a greater sense of control (HIG-generative-ai-46); acknowledging corrections fosters trust over time (HIG-generative-ai-39).
- Machine learning: people expect more accuracy from central features and forgive secondary ones (HIG-machine-learning-03); people tolerate mistakes less in proactive features (HIG-machine-learning-06, -44); most people understand the benefit of sharing information across apps but may be surprised by cross-app effects (HIG-machine-learning-18); people often share accounts and devices (HIG-machine-learning-21); tastes change frequently (HIG-machine-learning-22); small interface changes noticeably change implicit feedback (HIG-machine-learning-24); people stop using an automating feature if correcting it seems harder than doing the task (HIG-machine-learning-49); more options increase cognitive load (HIG-machine-learning-55); several options give a sense of control (HIG-machine-learning-14, -53).

## Skipped
- `immersive-experiences`: whole page skipped. It covers visionOS Shared Space, Full Space and immersion styles, and its Platform considerations section says it is not supported in iOS or iPadOS.
- `spatial-layout`: whole page skipped. It covers field of view, depth and scale on Apple Vision Pro, and its Platform considerations section says it is not supported in iOS or iPadOS.
- `typography`: skipped the macOS, tvOS, visionOS and watchOS subsections of Platform considerations; the macOS, tvOS and watchOS text-style and Dynamic Type tables; the macOS, tvOS and watchOS tracking tables; and the non-iOS rows of the default and minimum size table (macOS 13 pt/10 pt, tvOS 29 pt/23 pt, visionOS 17 pt/12 pt, watchOS 16 pt/12 pt).
- `privacy`: skipped the macOS subsection (Developer ID signing, app sandboxing, fast user switching), the visionOS subsection (ARKit data access, private input, camera access), the visionOS-only item in the list of things requiring permission, and the visionOS game example under launch-time requests.
- `writing`: skipped the Apple Watch tone examples and the remarks about writing for TVs; the rest applies to all platforms.
- `sf-symbols`, `right-to-left`, `generative-ai`, `machine-learning`: nothing skipped; each states it has no additional platform considerations.
