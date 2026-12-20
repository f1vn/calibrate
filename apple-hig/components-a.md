# Apple HIG guidance: components A (content, layout and organisation, menus and actions)

Paraphrased extraction of every iOS/iPadOS-relevant guideline, with Apple's stated reason, from 20 Human Interface Guidelines pages as downloaded on 2026-12-18; six further pages were checked and skipped (see "Skipped").

## Charts (`charts`)
Source: https://developer.apple.com/design/human-interface-guidelines/charts

### Marks
- **HIG-charts-01** Pick the mark type (bar, line, point) according to what you want the data to communicate. **Why:** Each type suits a different message: bars help compare categories or parts of a whole and work well over time when each value is a sum; lines show change over time, with slope revealing the size of change and overall trend; points show individual values and help people spot relationships, outliers and clusters. **Kind:** usability
- **HIG-charts-02** Combine mark types (for example points on top of a line) when that makes the chart clearer. **Why:** People can follow the overall trend while their attention is also drawn to individual values. **Kind:** usability

### Axes
- **HIG-charts-03** Use a fixed axis range when particular minimum and maximum values are meaningful for all possible data, and a dynamic range when values vary widely and you want marks to fill the plot area. **Why:** People expect meaningful bounds (a battery chart running from 0% to 100%); a dynamic range keeps the largest value near the top of the chart. **Kind:** expectation **Values:** battery example 0% to 100%
- **HIG-charts-04** Set the lower bound of an axis according to the mark type and how the chart is used. **Why:** A zero lower bound lets people compare bar heights to estimate values, but zero can hide meaningful differences that occur far from zero (the heart-rate example). **Kind:** usability **Values:** lower bound of zero for bar charts (example, not a rule)
- **HIG-charts-05** Use familiar value sequences for tick and grid-line labels. **Why:** With a common sequence people are "likely to know at a glance" the interval; an uncommon sequence makes most people spend extra time working it out. **Kind:** usability **Values:** 0, 5, 10 (familiar) versus 1, 6, 11 (unfamiliar)
- **HIG-charts-06** Tune the density and visual weight of grid lines and labels to the chart's context, supported interactions and tasks. **Why:** Too many grid lines overwhelm and distract from the data; too few make values hard to estimate. Where people can inspect points interactively, fewer lines and lighter labels keep the data prominent. **Kind:** usability

### Descriptive content
- **HIG-charts-07** Write titles and labels that tell people what a chart is for before they look at it. **Why:** People get the context they need before examining details; this matters most for VoiceOver users and people with some cognitive disabilities, who rely on descriptions to decide whether to explore the chart. **Kind:** accessibility
- **HIG-charts-08** Summarise the chart's main message (for example in a title and subtitle). **Why:** People can grasp the key information quickly without having to study the chart's details. **Kind:** usability

### Best practices
- **HIG-charts-09** Give chart elements a consistent visual hierarchy, normally with the data most prominent. **Why:** Descriptions and axes should supply context "without competing with the data". **Kind:** usability
- **HIG-charts-10** In a compact environment, make the plot area as wide as possible: keep vertical-axis labels as short as clarity allows, consider stating units elsewhere (such as the title), and consider putting longer axis labels inside the plot area when they do not hide important information. **Why:** People need enough room to examine the chart comfortably. **Kind:** usability
- **HIG-charts-11** Make every chart accessible, including VoiceOver support, accessibility labels for chart components and, optionally, Audio Graphs. **Why:** Charts must be usable by everyone however they perceive content; Audio Graphs lets VoiceOver render values and trend as tones and present text summaries. **Kind:** accessibility **Evidence:** AX-04 broader (accessible names extended from icon buttons to chart components)
- **HIG-charts-12** Let people interact with chart data where it makes sense, but never make interaction the only way to see critical information. **Why:** none stated beyond an example (Stocks shows performance up front and lets people drag an indicator for detail). **Kind:** none **Evidence:** NG-08 agrees (essential content not gated behind a gesture)
- **HIG-charts-13** When marks are too small to target, consider making the whole plot area the hit target so people can scrub across it to reveal values. **Why:** Small marks make a chart hard for people with reduced motor control and "uncomfortable for everyone". **Kind:** accessibility **Evidence:** TT-16 agrees (larger targets and alternatives to precise taps for motor impairment)
- **HIG-charts-14** Make interactive charts easy to navigate with keyboard commands (including Full Keyboard Access) and Switch Control, either by defining a logical, predictable path through the data (for example along the X axis) or by letting focus move among subsets of values in very large datasets. **Why:** By default these inputs step through elements in a linear order such as data-file order; both customisations can also improve VoiceOver use even for non-interactive charts. **Kind:** accessibility
- **HIG-charts-15** Help people notice important changes to marks or axes; animate them, and also signal them another way. **Why:** People who miss a change can misread the chart; animation alone does not reach VoiceOver users or people who turn animations off. **Kind:** accessibility **Evidence:** PF-14 agrees (animation helps people track changes); AX-13 agrees (non-animated alternative for people who turn animation off)
- **HIG-charts-16** Align a chart with surrounding interface elements, typically its leading edge with that of other views; options include putting vertical grid-line labels on the trailing side of each line, moving the Y axis to the trailing side, and anchoring a stray label to a grid line with a tick. **Why:** Keeps a clean leading edge and stops tick labels protruding past it; a tick ties an otherwise unattached label to something. **Kind:** aesthetic

### Color
- **HIG-charts-17** Do not rely on colour alone to distinguish data or carry essential information; add shapes or patterns. **Why:** People must be able to use the chart "regardless of whether they can discern colors". **Kind:** accessibility **Evidence:** AX-05 agrees (colour never the only signal; chart series)
- **HIG-charts-18** Put visual separation between adjacent areas of colour, such as separators between stacked bar segments. **Why:** Helps people tell individual marks apart. **Kind:** usability

### Enhancing the accessibility of a chart
- **HIG-charts-19** Consider Audio Graphs, supplying a chart title and descriptive summary; if you do not use Audio Graphs, provide an overview that states the chart type, what each axis represents and details such as the axis bounds. **Why:** VoiceOver users need to understand the chart's purpose and main features; Swift Charts supplies a default Audio Graphs implementation and a default accessibility element per mark or group of marks. **Kind:** accessibility
- **HIG-charts-20** Provide an accessibility label for each important or interactive chart element, deciding by the chart's purpose and density whether to describe individual marks, groups of marks, or (for example for a small chart inside a button) the whole chart with one succinct label. **Why:** Unlike an image, which needs one label, a chart usually needs several to be usable non-visually. **Kind:** accessibility **Evidence:** AX-04 broader (accessible names for chart elements)
- **HIG-charts-21** Write accessibility labels that serve the chart's purpose: summaries where the purpose is an overall impression, per-mark values where the purpose is exact figures. **Why:** Apple's examples: Maps summarises elevation change over stretches of a route because the aim is a sense of terrain, while Health labels each Steps bar because the aim is the actual count. **Kind:** accessibility
- **HIG-charts-22** In accessibility labels give context with the value (such as its date or location), state the context first and then the element's details, and do not repeat information available elsewhere such as an axis name. **Why:** A bare value is rarely enough for people to understand it. **Kind:** accessibility
- **HIG-charts-23** Avoid subjective words (such as rapidly, gradually, almost) in chart descriptions; use actual values. **Why:** Subjective terms convey the author's interpretation; values let people "form their own interpretations". **Kind:** accessibility
- **HIG-charts-24** Avoid ambiguous formats and abbreviations in data descriptions. **Why:** Spelled-out forms are clearer. **Kind:** accessibility **Values:** "June 6" rather than "6/6"; "60 minutes" or "60 meters" rather than "60m"
- **HIG-charts-25** Describe what chart details represent, not how they look (identify the series, not its colour). **Why:** Describing colours adds unnecessary information and can distract. **Kind:** accessibility
- **HIG-charts-26** Refer to axes consistently throughout the app, for example always mentioning the X axis first. **Why:** People spend less time working out which axis a description refers to. **Kind:** usability
- **HIG-charts-27** Hide the visible axis and tick text labels from assistive technologies. **Why:** VoiceOver users get values and trends from accessibility labels and Audio Graphs, so they generally do not need the visible labels. **Kind:** accessibility

## Image views (`image-views`)
Source: https://developer.apple.com/design/human-interface-guidelines/image-views

### Best practices
- **HIG-image-views-01** Use an image view when the view's main purpose is just to show an image; if an image must be interactive, configure a system button to show it instead of adding button behaviour to an image view. **Why:** none stated (Apple notes image views are typically not interactive). **Kind:** none
- **HIG-image-views-02** To show an icon, consider an SF Symbol or interface icon instead of an image view. **Why:** Symbols are vector-based and can be rendered in various colours and opacities, and both symbols and interface icons can take the accent colour people choose. **Kind:** system-behaviour

### Content
- **HIG-image-views-03** Be careful when placing text over images: make sure the text contrasts well and consider a text shadow or background layer. **Why:** Overlaid text can reduce both the clarity of the image and the legibility of the text. **Kind:** usability **Evidence:** AX-01 agrees (text contrast; Apple gives no ratio here)
- **HIG-image-views-04** Use the same size for all images in an animated sequence, ideally prescaled to fit the view. **Why:** Prescaled images need no system scaling, and where scaling is needed performance is generally better when images share size and shape. **Kind:** system-behaviour

## Text views (`text-views`)
Source: https://developer.apple.com/design/human-interface-guidelines/text-views

### Best practices
- **HIG-text-views-01** Use a text view for text that is long, editable or specially formatted; for a small amount of text use a label, or a text field if it is editable. **Why:** Text views offer the most options for specialised display and input; for small amounts a label or text field is simpler. **Kind:** usability
- **HIG-text-views-02** Keep text legible when mixing fonts, colours and alignments; adopt Dynamic Type and test with accessibility options such as bold text turned on. **Why:** Readability must be maintained, and text should still look good when people change the device text size. **Kind:** accessibility **Evidence:** AX-06 agrees (support system text scaling; Apple gives no percentage here)
- **HIG-text-views-03** Consider making useful text (such as an error message, serial number or IP address) selectable. **Why:** People can copy it to paste elsewhere. **Kind:** usability

### Platform considerations (iOS, iPadOS)
- **HIG-text-views-04** Show the keyboard type that fits the content being edited. **Why:** Each keyboard type is designed for a kind of input, and the matching one streamlines data entry. (Apple also notes that on iOS and iPadOS a keyboard appears when people select an editable text view.) **Kind:** usability **Evidence:** FI-06 agrees (keyboard matched to field content)

## Web views (`web-views`)
Source: https://developer.apple.com/design/human-interface-guidelines/web-views

### Best practices
- **HIG-web-views-01** If people are likely to visit several pages in a web view, enable forward and back navigation and provide controls for it. **Why:** Web views support this navigation but it is not on by default. **Kind:** system-behaviour
- **HIG-web-views-02** Do not use a web view to build a web browser; brief access to a site without leaving the app is fine. **Why:** Safari is "the primary way people browse the web", and replicating it is described as unnecessary and discouraged. **Kind:** expectation

## Boxes (`boxes`)
Source: https://developer.apple.com/design/human-interface-guidelines/boxes

### Best practices
- **HIG-boxes-01** Keep a box fairly small relative to its containing view. **Why:** As a box approaches the size of the window or screen it communicates grouping less effectively and can crowd other content. **Kind:** usability
- **HIG-boxes-02** Use padding and alignment, not nested boxes, to show subgroups inside a box. **Why:** A border is a distinct visual element, and nested boxes can make the interface "feel busy and constrained". **Kind:** aesthetic

### Content
- **HIG-boxes-03** Give a box a succinct introductory title if that clarifies its contents. **Why:** The box shows the contents are related, but a title can say how, and it helps VoiceOver users predict what they will find inside. **Kind:** accessibility
- **HIG-boxes-04** Write a box title as a brief descriptive phrase in sentence-style capitalisation with no ending punctuation (except a colon when the box is in a settings pane). **Why:** none stated. **Kind:** none

### Platform considerations (iOS, iPadOS)
- **HIG-boxes-05** Expect boxes on iOS and iPadOS to use the secondary and tertiary background colours by default. **Why:** System default. **Kind:** system-behaviour

## Collections (`collections`)
Source: https://developer.apple.com/design/human-interface-guidelines/collections

### Best practices
- **HIG-collections-01** Use the standard row or grid layout whenever possible and avoid custom layouts that could confuse or call attention to themselves. **Why:** The default layouts are simple, effective and what people expect. (Apple adds that collections are generally ideal for image-based content.) **Kind:** expectation
- **HIG-collections-02** For text, consider a table instead of a collection. **Why:** Textual information is generally "simpler and more efficient" to view and digest in a scrollable list. **Kind:** usability
- **HIG-collections-03** Make items easy to choose, with enough padding around images. **Why:** If an item is too hard to reach, people "get frustrated and lose interest" before reaching what they want; padding keeps focus or hover effects visible and stops content overlapping. **Kind:** usability
- **HIG-collections-04** Add custom gestures only when the app requires them. **Why:** By default people can already tap to select, touch and hold to edit, and swipe to scroll. **Kind:** system-behaviour
- **HIG-collections-05** Consider animating insertions, deletions and reordering. **Why:** The animation gives feedback; collections supply standard animations for these actions and allow custom ones. **Kind:** usability **Evidence:** PF-14 agrees (animate layout changes such as reordering)

### Platform considerations (iOS, iPadOS)
- **HIG-collections-06** Be cautious with dynamic layout changes: make them sensible and easy to follow, and avoid changing the layout while people are viewing or interacting with it unless they explicitly asked for it. **Why:** none stated beyond the need for changes to make sense and be easy to track. **Kind:** usability **Evidence:** PF-17 agrees (no layout shift under the user unless it responds to their input)

## Disclosure controls (`disclosure-controls`)
Source: https://developer.apple.com/design/human-interface-guidelines/disclosure-controls

Apple states these controls are available on iOS and iPadOS through SwiftUI's DisclosureGroup; the triangle and button sections are written with macOS examples.

### Best practices
- **HIG-disclosure-controls-01** Use a disclosure control to hide details until they are relevant, keeping the most-used controls at the top of the hierarchy and always visible, with advanced functions hidden by default. **Why:** People find the essential information quickly without being overwhelmed by detailed options. **Kind:** usability

### Disclosure triangles
- **HIG-disclosure-controls-02** Give a disclosure triangle a descriptive label that says what is shown or hidden (for example "Advanced Options"). **Why:** none stated. **Kind:** none

### Disclosure buttons
- **HIG-disclosure-controls-03** Place a disclosure button near the content it shows and hides. **Why:** Makes the relationship between the control and the expanded choices clear. **Kind:** usability
- **HIG-disclosure-controls-04** Use no more than one disclosure button in a view. **Why:** Several add complexity and can confuse. **Kind:** usability **Values:** maximum one per view

## Labels (`labels`)
Source: https://developer.apple.com/design/human-interface-guidelines/labels

### Best practices
- **HIG-labels-01** Use a label for a small amount of text people do not need to edit; use a text field for a small amount of editable text and a text view for a large amount. **Why:** none stated. **Kind:** none
- **HIG-labels-02** Prefer system fonts in labels, and if you restyle a label or use custom fonts, check the text stays legible. **Why:** Labels support Dynamic Type by default where it is available. **Kind:** accessibility **Evidence:** AX-06 agrees (system text scaling supported by default)
- **HIG-labels-03** Use the system label colours to signal relative importance: label for primary information, secondary label for subheadings or supplemental text, tertiary label for text describing something unavailable, quaternary label for watermark text. **Why:** The four system colours vary in appearance to give text different levels of visual importance. **Kind:** system-behaviour **Values:** four label colours (label, secondaryLabel, tertiaryLabel, quaternaryLabel)
- **HIG-labels-04** Consider making useful label text (such as an error message, location or IP address) selectable. **Why:** People can copy it to paste elsewhere. **Kind:** usability

## Lists and tables (`lists-and-tables`)
Source: https://developer.apple.com/design/human-interface-guidelines/lists-and-tables

### Best practices
- **HIG-lists-and-tables-01** Prefer lists and tables for text; consider a collection for items that vary widely in size or for large numbers of images. **Why:** The row format is especially suited to making text "easy to scan and read". **Kind:** usability **Evidence:** RT-09 agrees (scannable presentation)
- **HIG-lists-and-tables-02** Let people edit a table when it makes sense, including reordering even where they cannot add or remove items. **Why:** People appreciate being able to reorder a list. (Apple notes that on iOS and iPadOS people must enter an edit mode before selecting table items.) **Kind:** usability
- **HIG-lists-and-tables-03** Give selection feedback suited to the list's role: keep the selected row highlighted in a list used to navigate a hierarchy; in a list of options, highlight briefly and then show an image such as a checkmark. **Why:** A persistent highlight clarifies the path people are taking; a checkmark indicates the chosen option. **Kind:** usability

### Content
- **HIG-lists-and-tables-04** Keep row text succinct; if items contain a lot of text, consider showing titles only and revealing the content in a detail view. **Why:** Short text reduces truncation and wrapping, which makes rows easier to read and scan, and avoids over-large rows. **Kind:** usability **Evidence:** RT-09 agrees (concise, scannable copy)
- **HIG-lists-and-tables-05** Look for ways to keep text readable when it would otherwise be clipped or truncated, for example in a narrow table; a middle ellipsis is sometimes the better choice. **Why:** A middle ellipsis keeps both the start and the end of the text, which can make an item easier to distinguish. **Kind:** usability **Evidence:** RT-10 conflicts (RT-10 advises truncating the end and keeping the unique part at the start)
- **HIG-lists-and-tables-06** In a multicolumn table use descriptive column headings written as nouns or short noun phrases in title-style capitalisation with no ending punctuation; in a single-column table without a heading, use a label or header. **Why:** People need to understand the context of the data. **Kind:** usability

### Style
- **HIG-lists-and-tables-07** Choose a list or table style that suits the data and platform; on iOS and iPadOS the grouped style separates groups with headers, footers and extra space. **Why:** Some styles use visual details to communicate grouping and hierarchy. **Kind:** system-behaviour
- **HIG-lists-and-tables-08** Choose a row style that fits the information to show (for example a small leading image followed by a short label), using built-in row styles where the platform offers them. **Why:** none stated. **Kind:** none

### Platform considerations (iOS, iPadOS)
- **HIG-lists-and-tables-09** Use an info (detail disclosure) button only to reveal more information about a row; use a disclosure indicator when people need to drill into a row's subviews. **Why:** An info button does not support navigation through a hierarchical list. **Kind:** system-behaviour
- **HIG-lists-and-tables-10** Do not add an index to a table whose rows have controls such as disclosure indicators at the trailing end. **Why:** Both sit on the trailing side, so it can be hard to use one "without activating the other". **Kind:** usability

## Split views (`split-views`)
Source: https://developer.apple.com/design/human-interface-guidelines/split-views

### Best practices
- **HIG-split-views-01** Keep the current selection highlighted in every pane that leads to the detail view. **Why:** The selected appearance clarifies how the panes' contents relate and "helps people stay oriented". **Kind:** usability
- **HIG-split-views-02** Consider letting people drag and drop content between panes. **Why:** Because a split view exposes several levels of the hierarchy at once, dragging between panes is a convenient way to move content around the app. **Kind:** usability

### Platform considerations (iOS)
- **HIG-split-views-03** Prefer a split view in a regular, not compact, environment. **Why:** Multiple panes need horizontal space; in a compact environment such as iPhone in portrait they are hard to show without wrapping or truncating content, making it less legible and harder to interact with. **Kind:** usability

### Platform considerations (iPadOS)
- **HIG-split-views-04** Design split-view layouts for narrow, compact and intermediate window widths, and make sure people can move between panes in a logical way at each. **Why:** iPad windows are fluidly resizable. (Apple notes an iPadOS split view can have two or three vertical panes.) **Kind:** system-behaviour **Values:** two or three panes

## Activity views (`activity-views`)
Source: https://developer.apple.com/design/human-interface-guidelines/activity-views

### Best practices
- **HIG-activity-views-01** Do not duplicate common actions the activity view already offers; if you need a similar app-specific action, give it a distinguishing custom title (such as "Print Transaction"). **Why:** A duplicate is unnecessary and confusing because people cannot tell your action from the system one. **Kind:** usability
- **HIG-activity-views-02** Consider an SF Symbol for a custom activity; if you draw a custom interface icon, centre it in an area of about 70x70 pixels. **Why:** SF Symbols offers a comprehensive, configurable set for communicating items and concepts in an activity view. **Kind:** aesthetic **Values:** about 70x70 pixels
- **HIG-activity-views-03** Give each custom action a succinct, descriptive title, preferably a single verb or brief verb phrase, without your company or product name. **Why:** The system wraps a long title and may truncate it. (Share activities differ: their title, typically a company name, appears below the icon.) **Kind:** system-behaviour
- **HIG-activity-views-04** Make sure the listed activities fit the current context: exclude system tasks that do not apply and show custom tasks only when relevant. **Why:** System tasks cannot be reordered, but inapplicable ones can be excluded. **Kind:** usability
- **HIG-activity-views-05** Use the Share button to open an activity view, and do not offer another way to do the same thing. **Why:** People are accustomed to reaching system activities through the Share button; an alternative route confuses them. **Kind:** expectation

### Share and action extensions
- **HIG-activity-views-06** If an extension needs a custom interface, make it familiar: for share extensions prefer the system composition view; for action extensions include your app name, and include elements of your app's interface in any UI you present. **Why:** The system view is a consistent sharing experience people already know; app elements help people see that the extension and the app are related. **Kind:** expectation
- **HIG-activity-views-07** Streamline and limit interaction in an extension. **Why:** People appreciate completing a task in a few steps (for example posting an image with a single tap). **Kind:** usability
- **HIG-activity-views-08** Do not place another modal view above an extension, other than an alert where necessary. **Why:** The system already presents the extension inside a modal view. **Kind:** system-behaviour **Evidence:** NG-18 agrees (do not stack sheets or modals)
- **HIG-activity-views-09** Provide an image that communicates the extension's purpose where needed: a share extension uses the app icon automatically; for an action extension prefer a symbol or interface icon that identifies the task. **Why:** The app icon gives people confidence that your app provided the extension. **Kind:** privacy-trust
- **HIG-activity-views-10** For a lengthy operation, continue it in the background and show its status in the main app; do not send a notification merely because the task finished (a notification about a problem is acceptable). **Why:** The activity view dismisses immediately after people complete the task in the extension. **Kind:** system-behaviour

## Buttons (`buttons`)
Source: https://developer.apple.com/design/human-interface-guidelines/buttons

### Best practices
- **HIG-buttons-01** Leave enough space around a button and give it a hit region of at least 44x44 pt. **Why:** Space lets people visually distinguish the button and is "critical" for activating it with any input method; the size is to ensure easy selection by fingertip, pointer, eyes or remote. Apple also says recognisable, understandable buttons make an app feel intuitive and well designed. **Kind:** usability **Values:** hit region at least 44x44 pt (visionOS 60x60 pt) **Evidence:** TT-03 agrees (44x44 pt; stated here as an "at least" hit region for buttons); TT-05 conflicts (Apple treats surrounding space as critical to activation; TT-05 finds the evidence for spacing weak)
- **HIG-buttons-02** Always give a custom button a press state. **Why:** Without one a button can feel unresponsive and leave people wondering whether it accepts input. **Kind:** usability **Evidence:** PF-04 agrees (pressed-state feedback; Apple gives no timing)

### Style
- **HIG-buttons-03** Use a prominent style for the most likely action in a view, and limit prominent buttons to one or two per view. **Why:** Coloured buttons are the most distinctive and help people quickly spot likely actions; too many "increases cognitive load", making people spend more time weighing options. **Kind:** usability **Values:** one or two prominent buttons per view
- **HIG-buttons-04** Distinguish the preferred choice by style, not size: keep buttons in a set the same size and give the preferred one a more prominent style. **Why:** Equal sizes signal a coherent set of choices; differently sized neighbouring buttons can look confusing and inconsistent. **Kind:** usability
- **HIG-buttons-05** Do not use similar colours for button labels and content-layer backgrounds; over bright, colourful content prefer the default monochromatic label appearance. **Why:** none stated (Apple points to its Liquid Glass colour guidance). **Kind:** none

### Content
- **HIG-buttons-06** Make sure each button clearly communicates its purpose with a symbol or icon, a text label, or both. **Why:** Helps people understand what the button does. **Kind:** usability
- **HIG-buttons-07** Pair familiar actions with familiar icons, considering existing or customised SF Symbols. **Why:** People can predict what a familiar symbol does (the share symbol is Apple's example). **Kind:** expectation
- **HIG-buttons-08** Consider text when a short label communicates more clearly than an icon: a few words in title-style capitalisation, ideally starting with a verb (for example "Add to Cart"). **Why:** A leading verb helps convey the button's action. **Kind:** usability **Evidence:** NG-07 narrower (Apple makes text conditional on being clearer than the icon; NG-07 asks for a label on every navigation icon)

### Role
- **HIG-buttons-09** Assign the primary role to the button people are most likely to choose. **Why:** A primary button responds to the Return key so people can confirm quickly, and in a temporary view (sheet, editable view, alert) the view can close automatically on Return. Roles also affect appearance: primary uses the app accent colour, destructive uses system red. **Kind:** system-behaviour
- **HIG-buttons-10** Never give the primary role to a destructive action, even when it is the most likely choice. **Why:** Because a primary button is so prominent, "people sometimes choose a primary button without reading it first"; keeping the primary role on non-destructive buttons helps people avoid losing content. **Kind:** usability

### Platform considerations (iOS, iPadOS)
- **HIG-buttons-11** For an action that does not finish instantly, configure the button to show an activity indicator, optionally with an alternative label (for example "Checkout" becoming "Checking out…"). **Why:** It saves interface space while clearly communicating why there is a delay; the system shows the indicator beside the label and hides the button image if there is one. **Kind:** usability **Evidence:** PF-08 agrees (show activity during waits; Apple gives no duration threshold)

## Context menus (`context-menus`)
Source: https://developer.apple.com/design/human-interface-guidelines/context-menus

Apple's overview states that a context menu is hidden by default, "so people might not know it's there"; on iOS and iPadOS it is revealed by touch and hold, and on iPadOS also by Control-click or secondary click.

### Best practices
- **HIG-context-menus-01** Choose context menu items by relevance: the commands people most likely need in the current context, not advanced or rarely used ones. **Why:** The menu's job is quick access to likely commands. **Kind:** usability
- **HIG-context-menus-02** Aim for a small number of items. **Why:** A long context menu is hard to scan and scroll. **Kind:** usability
- **HIG-context-menus-03** Support context menus consistently throughout the app. **Why:** If some items have them and others do not, people cannot tell where the feature works and may think something is wrong. **Kind:** expectation
- **HIG-context-menus-04** Always make context menu items available in the main interface as well. **Why:** none stated at the guideline; the overview gives the hidden-by-default discoverability problem. **Kind:** usability **Evidence:** NG-08 agrees (long press never the only route)
- **HIG-context-menus-05** If submenus are needed, keep them to one level and title each so its contents can be predicted without opening it. **Why:** Submenus can shorten the menu and clarify commands, but more than one level complicates the experience and can be hard to navigate. **Kind:** usability **Values:** one level of submenu **Evidence:** NG-05 conflicts (Apple fixes a depth rule without data; NG-05 finds no established depth rule for phones)
- **HIG-context-menus-06** Hide unavailable items in a context menu instead of dimming them. **Why:** Unlike a regular menu, which helps people discover actions even when unavailable, a context menu shows only actions relevant to the current selection. **Kind:** usability
- **HIG-context-menus-07** Put the most-used items where people will meet them first, reversing item order if needed when the menu opens above instead of below the content. **Why:** People "often read it starting from the part that's closest to" where their finger or pointer revealed it. **Kind:** usability
- **HIG-context-menus-08** Show keyboard shortcuts in the app's main menus, not in context menus. **Why:** A context menu is already a shortcut to task-specific commands, so showing shortcuts is redundant. **Kind:** usability
- **HIG-context-menus-09** Use separators to group items, with no more than about three groups. **Why:** Separators help people scan the menu more quickly. **Kind:** usability **Values:** about three groups
- **HIG-context-menus-10** On iOS and iPadOS, place destructive items (such as Delete or Remove) at the end of the menu and mark them as destructive. **Why:** To warn people about items that can destroy data; the system can show such items in red text. **Kind:** usability

### Content
- **HIG-context-menus-11** Give each item a short label that clearly describes what it does, and give the menu a title only if that clarifies its effect (for example stating how many messages are selected). **Why:** A title can remind people that the command affects everything they selected; otherwise context menus seldom show a title. **Kind:** usability
- **HIG-context-menus-12** Use familiar icons for menu item actions, the same ones the system uses for actions such as Copy, Share and Delete. **Why:** Icons help people recognise common actions throughout the app. **Kind:** expectation

### Platform considerations (iOS, iPadOS)
- **HIG-context-menus-13** Offer either a context menu or an edit menu for an item, never both. **Why:** Both together can confuse people and make it "difficult for the system to detect their intent". **Kind:** system-behaviour
- **HIG-context-menus-14** On iPadOS, consider a context menu as a way to create a new object (as Files does for a new folder in the space between items). **Why:** iPadOS can reveal a context menu on a long press or on a secondary click with a trackpad or keyboard. **Kind:** system-behaviour
- **HIG-context-menus-15** Prefer a graphical preview that makes clear what the menu's commands will act on. **Why:** A condensed version of the real content helps people confirm they are working with the intended item. (People can choose a command or, in some cases, tap the preview to open it or drag it elsewhere.) **Kind:** usability
- **HIG-context-menus-16** Make sure the preview looks good while it animates by matching its clipping path to the preview image's shape. **Why:** The system animates the preview out of the content and dims the screen behind it; a mismatched path makes contours such as rounded corners appear to change during the animation. **Kind:** aesthetic

## Edit menus (`edit-menus`)
Source: https://developer.apple.com/design/human-interface-guidelines/edit-menus

Apple's overview: on iOS the edit menu is a compact horizontal list shown when people touch and hold or double-tap to select content, with a trailing chevron that expands it into a context menu; on iPadOS it is horizontal for touch and opens directly as a context menu for keyboard or pointer; the system detects the selected data type and may add related actions (an address can add Get directions).

### Best practices
- **HIG-edit-menus-01** Prefer the system-provided edit menu. **Why:** People know its contents and behaviour, so a custom menu with the same commands is redundant and likely to confuse. **Kind:** expectation
- **HIG-edit-menus-02** Let people reveal the edit menu with the system-defined interactions they already know (touch and hold on a touchscreen; secondary click with a trackpad or keyboard). **Why:** People "don't appreciate having to learn a custom interaction" for a standard task. **Kind:** expectation
- **HIG-edit-menus-03** Offer only commands relevant to the current context, removing or dimming the rest (no Copy or Cut without a selection, no Paste with nothing to paste). **Why:** none stated. **Kind:** none
- **HIG-edit-menus-04** List custom commands near related system ones (for example custom formatting after the system format commands), and do not add too many. **Why:** Keeps the ordering people expect and avoids overwhelming them. **Kind:** expectation
- **HIG-edit-menus-05** Where it makes sense, let people select and copy non-editable content text, but generally not control labels. **Why:** People appreciate pasting static content (such as a caption or status) into a message, note or web search. **Kind:** usability
- **HIG-edit-menus-06** Support undo and redo when possible. **Why:** Edit menu actions, like all menu actions, run without confirmation, so undo and redo are how people recover a previous state. **Kind:** usability
- **HIG-edit-menus-07** In general, do not add other controls that duplicate edit menu items. **Why:** People expect to find familiar edit commands in the edit menu or via standard keyboard shortcuts; redundant controls crowd the interface and leave less room for actions people may not know about. **Kind:** expectation **Evidence:** NG-08 conflicts (Apple discourages a visible duplicate of commands reached by touch and hold; NG-08 asks for a visible alternative to every long press, while noting system-level gestures are widely known)
- **HIG-edit-menus-08** Distinguish different kinds of deletion command where needed. **Why:** Delete behaves like the Delete key, whereas Cut first copies the selection to the pasteboard. **Kind:** usability

### Content
- **HIG-edit-menus-09** Label custom commands briefly with a verb or short verb phrase describing the action. **Why:** none stated. **Kind:** none

### Platform considerations (iOS, iPadOS)
- **HIG-edit-menus-10** Make sure the edit menu works in both styles. **Why:** The system shows the compact horizontal style for Multi-Touch gestures and the vertical style for keyboard or pointing device. **Kind:** system-behaviour
- **HIG-edit-menus-11** Adjust the edit menu's position if it would cover important content or interface. **Why:** By default the menu appears above or below the insertion point or selection, depending on space, with an indicator pointing at the target; the shape and pointer cannot be changed but the position can. **Kind:** system-behaviour

## Home Screen quick actions (`home-screen-quick-actions`)
Source: https://developer.apple.com/design/human-interface-guidelines/home-screen-quick-actions

Apple's overview: people get the menu by touching and holding an app icon; each action has a title, an interface icon and an optional subtitle; the menu also lists system items for removing the app and editing the Home Screen.

### Best practices
- **HIG-home-screen-quick-actions-01** Create quick actions for compelling, high-value tasks, up to a total of four. **Why:** People "tend to expect every app to provide at least one useful quick action". **Kind:** expectation **Values:** at least one expected; maximum four
- **HIG-home-screen-quick-actions-02** Change dynamic quick actions only in ways people can predict (for example by location, recent activity, time of day or settings). **Why:** Dynamic actions keep the menu relevant, but unpredictable changes should be avoided. **Kind:** expectation
- **HIG-home-screen-quick-actions-03** Give each quick action a succinct title that instantly conveys its result, add a subtitle only for needed context, leave out the app name and extraneous information, keep text short and allow for localisation. **Why:** The title helps people understand what will happen; short text avoids truncation. **Kind:** usability
- **HIG-home-screen-quick-actions-04** Give each quick action a familiar interface icon, preferring SF Symbols; for a custom icon use Apple's Quick Action Icon Template. **Why:** none stated. **Kind:** none
- **HIG-home-screen-quick-actions-05** Do not use an emoji in place of a symbol or interface icon. **Why:** Emoji are full colour, whereas quick action symbols are monochromatic and change in Dark Mode to maintain contrast. **Kind:** system-behaviour

## Menus (`menus`)
Source: https://developer.apple.com/design/human-interface-guidelines/menus

Apple's overview: menus are space-efficient, most people already know how to use them, and people expect them to behave in familiar ways.

### Labels
- **HIG-menus-01** Write a clear, succinct label for each menu item, using a verb or verb phrase for items that start an action (such as View, Close, Select). **Why:** The label describes what the item does. **Kind:** usability
- **HIG-menus-02** Use title-style capitalisation for menu item labels. **Why:** Consistency with platform experiences. **Kind:** expectation
- **HIG-menus-03** Drop articles (a, an, the) from menu item labels. **Why:** In English they always lengthen labels but rarely improve understanding. **Kind:** usability
- **HIG-menus-04** Show when a menu item is unavailable (typically dimmed and unresponsive), and keep a menu openable even when all its items are unavailable. **Why:** People can still open the menu and learn what commands it contains. **Kind:** usability
- **HIG-menus-05** Append an ellipsis to a label when the action needs more information before it can complete. **Why:** The ellipsis signals that people will have to enter information or make further choices, typically in another view. **Kind:** expectation

### Icons
- **HIG-menus-06** Represent common actions (such as Share, Print, Search) with the standard system icons. **Why:** Standard icons make the app "easier to use and more familiar". **Kind:** expectation
- **HIG-menus-07** Use menu item icons sparingly and purposefully (for the most common actions and key features, file-system locations, connected devices, visual concepts such as rotating or flipping, and user content such as folders and documents), and show no icon when none clearly represents the item. **Why:** Icons let people "find menu items more quickly" and help clarify what an item does. **Kind:** usability
- **HIG-menus-08** Treat a group uniformly: give icons to all the items in a group or to none. **Why:** Visual consistency and balance. **Kind:** aesthetic

### Organization
- **HIG-menus-09** List important or frequently used items first. **Why:** People "tend to start scanning a menu from the top", so they can often find what they want without reading the whole menu. (Apple also says organisation that reflects how people use the app makes it feel straightforward.) **Kind:** usability **Evidence:** RT-10 agrees (front-load; top of a list is read first)
- **HIG-menus-10** Consider grouping logically related items and separating groups with a separator. **Why:** Grouping helps people remember where to find commands; the separator makes groups visually distinct. **Kind:** usability
- **HIG-menus-11** Keep logically related commands in the same group even when they differ in importance. **Why:** People expect to find a rarely used command (Paste and Match Style) alongside the related common ones (Copy, Cut, Paste). **Kind:** expectation
- **HIG-menus-12** Watch menu length: split an over-long menu into separate menus or use a submenu, except for user-defined or dynamically generated content, where a long, scrolling menu is acceptable. **Why:** A long menu takes more time and attention to read, so people may miss the command they want; for user content (History, Bookmarks) people expect the menu to hold everything they add. **Kind:** usability

### Submenus
- **HIG-menus-13** Use submenus sparingly; consider one when a term repeats in more than two items of a group, and use the repeated term in the parent item's label. **Why:** Each submenu adds complexity and hides its items; the repeated term helps people predict the submenu's contents. **Kind:** usability **Values:** a term appearing in more than two menu items
- **HIG-menus-14** Limit submenus to a single level, and consider a new menu when a submenu has more than about five items. **Why:** Revealing multiple levels of hierarchical submenus can be difficult for people. **Kind:** usability **Values:** one level; about five items **Evidence:** NG-05 conflicts (Apple fixes a depth rule without data; NG-05 finds no established depth rule for phones)
- **HIG-menus-15** Keep a submenu available even when all its nested items are unavailable. **Why:** People need to be able to open it and learn what commands it contains. **Kind:** usability
- **HIG-menus-16** Use a submenu in preference to indenting menu items. **Why:** Indentation is inconsistent with the system and does not clearly express how the items relate. **Kind:** expectation

### Toggled items
- **HIG-menus-17** Consider a single item whose label changes with the current state (Show Map / Hide Map) instead of two items. **Why:** Efficient: it avoids listing a separate item for each state while communicating the state and letting people change it. **Kind:** usability
- **HIG-menus-18** Add a verb when a changeable label is ambiguous (Turn HDR On / Turn HDR Off instead of HDR On / HDR Off). **Why:** People may not know whether the label describes an action or a state. **Kind:** usability
- **HIG-menus-19** Where needed, show both items instead of one toggled item, with only the applicable one available. **Why:** Sometimes it helps people to see both actions or states at once. **Kind:** usability
- **HIG-menus-20** Consider a checkmark to show that an attribute is in effect. **Why:** It is easy for people to scan a list for checkmarks to find what is selected. **Kind:** usability
- **HIG-menus-21** Consider an item that removes several toggled attributes at once (such as Plain for text styles). **Why:** Makes it easy to clear all applied attributes in one step. **Kind:** usability

### In-game menus
- **HIG-menus-22** Let players navigate in-game menus with the platform's default interaction method (touch on iOS and iPadOS). **Why:** People expect the same interactions they use for other menus on the device. **Kind:** expectation
- **HIG-menus-23** Keep in-game menus easy to open and read on every supported platform; if scaling makes them too small, resize the tap targets and consider other ways to present the menu's content. **Why:** Each platform has its own best sizes for fonts and interaction targets, and scaling game content to another screen, especially a mobile one, can make menus too small to read or use. **Kind:** usability

### Platform considerations (iOS, iPadOS)
- **HIG-menus-24** Choose the small or medium menu layout when it streamlines choices: medium for three important, frequently wanted actions; small only for closely related actions that normally appear as a group (such as Bold, Italic, Underline, Strikethrough), each with a symbol recognisable without a label. **Why:** These layouts give quick access to a few actions (Notes uses medium for Scan, Lock and Pin). Layout facts: small shows a top row of four items with symbol or icon only; medium shows a top row of three items with a symbol or icon above a short label; large, the default, lists all items. **Kind:** usability **Values:** small = row of four unlabelled items; medium = row of three labelled items; large = default list **Evidence:** NG-07 narrower (icon-only allowed for a small set of recognisable, closely related actions, consistent with NG-07's stated exception)

## Pop-up buttons (`pop-up-buttons`)
Source: https://developer.apple.com/design/human-interface-guidelines/pop-up-buttons

### Best practices
- **HIG-pop-up-buttons-01** Use a pop-up button for a flat list of mutually exclusive options or states; use a pull-down button instead to offer actions, allow multiple selection or include a submenu. **Why:** A pop-up button helps people make a choice that affects their content or the surrounding view. **Kind:** usability
- **HIG-pop-up-buttons-02** Provide a useful default selection, ideally the item most people are likely to want. **Why:** Until people choose, the button shows the default item you specify. **Kind:** usability
- **HIG-pop-up-buttons-03** Let people predict a pop-up button's options without opening it, for example with an introductory label or a button label describing its effect. **Why:** The label gives context to the options. **Kind:** usability **Evidence:** FI-15 agrees (drop-downs hide their choices)
- **HIG-pop-up-buttons-04** Consider a pop-up button when space is limited and the options need not all be visible all the time. **Why:** It is a space-efficient way to present "a wide array of choices". **Kind:** usability **Evidence:** FI-15 narrower (FI-15 limits drop-downs to roughly 5 to 10 options; Apple sets no count)
- **HIG-pop-up-buttons-05** If necessary, add a Custom option to the menu for items needed only in some situations, optionally with explanatory text below the list. **Why:** Avoids cluttering the interface with items or controls people need only occasionally; the text helps people understand how the options work. **Kind:** usability

### Platform considerations (iPadOS)
- **HIG-pop-up-buttons-06** In a popover or modal view, consider a pop-up button instead of a disclosure indicator for a list item with a fairly small, well-defined set of options. **Why:** People can choose quickly from the menu without navigating to a detail view. **Kind:** usability

## Pull-down buttons (`pull-down-buttons`)
Source: https://developer.apple.com/design/human-interface-guidelines/pull-down-buttons

### Best practices
- **HIG-pull-down-buttons-01** Use a pull-down button for commands or items directly related to the button's action (an Add button listing what to add, a Sort button listing attributes, a Back button listing places to return to); use a pop-up button for mutually exclusive choices that are not commands. **Why:** The menu lets people clarify the button's target or customise its behaviour without extra buttons in the interface. **Kind:** usability
- **HIG-pull-down-buttons-02** Do not put all of a view's actions in one pull-down button. **Why:** Primary actions must be easily discoverable, not hidden where people "have to open before they can do anything". **Kind:** usability **Evidence:** NG-01 agrees (do not hide everything behind one menu control; NG-01 concerns navigation)
- **HIG-pull-down-buttons-03** Balance menu length: list at least three items, use buttons, toggles or switches instead when there are only one or two, and avoid too many. **Why:** Because people must interact with the button before seeing the menu, three or more items make the interaction "feel worthwhile"; too many slow people down because finding an item takes longer. **Kind:** usability **Values:** minimum three items; one or two items use other components **Evidence:** FI-15 agrees (show few options directly; Apple's threshold is three items, FI-15's is about five)
- **HIG-pull-down-buttons-04** Show a succinct menu title only if it adds meaning. **Why:** The button's content plus descriptive items usually gives all the context needed. **Kind:** usability
- **HIG-pull-down-buttons-05** Mark destructive menu items and ask people to confirm. **Why:** Menus show destructive actions in red; on choosing one the system shows an action sheet (iOS) or popover (iPadOS) to confirm or cancel, and because that appears in a different place and needs deliberate dismissal it helps people avoid losing data by mistake. **Kind:** usability
- **HIG-pull-down-buttons-06** Add an interface icon or image to a menu item when it adds value, preferably an SF Symbol. **Why:** It can clarify the item's meaning; SF Symbols are familiar and stay aligned with the text at every scale. **Kind:** usability

### Platform considerations (iOS, iPadOS)
- **HIG-pull-down-buttons-07** Optionally let people reveal a pull-down menu with a specific gesture on a button (Safari's Tabs button responds to touch and hold in iOS 14 and later). **Why:** none stated (presented as an available capability). **Kind:** none **Values:** iOS 14 and later (Safari example)
- **HIG-pull-down-buttons-08** Consider a More pull-down button for items that do not need prominent positions, weighing its compact size against its cost to discoverability. **Why:** It helps where space is constrained but "can also hinder discoverability": people generally understand it offers more functionality, yet the ellipsis icon does not help them predict what is inside. **Kind:** usability **Evidence:** NG-01 agrees (hidden-menu discoverability cost; NG-01 concerns navigation)

## The menu bar (`the-menu-bar`)
Source: https://developer.apple.com/design/human-interface-guidelines/the-menu-bar

iPadOS only (Apple states the menu bar is not supported in iOS). The page's general sections are written for Mac and iPad together; entries below come from those sections where Apple does not mark them macOS-only, plus the iPadOS section. Apple says iPad menus mirror the Mac's order and items so people's Mac experience transfers, and that iPadOS keyboard shortcuts follow macOS patterns.

### Anatomy
- **HIG-the-menu-bar-01** Present the menus that exist in this order: app name (a short version), File, Edit, Format, View, app-specific menus, Window, Help. **Why:** Adopting the structure people know from the Mac helps them understand and use the iPad menu bar immediately. **Kind:** expectation

### Best practices
- **HIG-the-menu-bar-02** Support the default system-defined menus and their ordering. **Why:** People expect menus and items in a familiar order, and the system often implements standard items for you (for example enabling Edit > Copy when text is selected in a standard text field). **Kind:** expectation
- **HIG-the-menu-bar-03** Always show the same set of menu items, disabling items that cannot act instead of hiding them. **Why:** Visible items help people learn what the app supports even when an action is unavailable in the current context. **Kind:** usability
- **HIG-the-menu-bar-04** Use familiar icons for menu item actions, the same ones the system uses for actions such as Copy, Share and Delete. **Why:** Icons help people recognise common actions throughout the app. **Kind:** expectation
- **HIG-the-menu-bar-05** Support the standard keyboard shortcuts for the standard items you include, and define custom shortcuts only when necessary. **Why:** People expect the shortcuts they already know (Copy, Cut, Paste, Save, Print). **Kind:** expectation
- **HIG-the-menu-bar-06** Prefer short, one-word menu titles; use title-style capitalisation if more than one word is needed. **Why:** Display size and other factors affect menu spacing, and one-word titles take little space and are easy to scan. **Kind:** usability

### App menu
- **HIG-the-menu-bar-07** Use the Settings item only for app-level settings, put document-specific settings in the File menu, and list custom app-configuration items after Settings in the same group. **Why:** The app menu holds items that apply to the app as a whole, not to a specific task, document or window. (Apple states the About, Services and app-visibility items are not available on iPadOS.) **Kind:** expectation

### File menu
- **HIG-the-menu-bar-08** Rename or remove the File menu if the app handles no files, and leave out the Format menu if the app does not support formatted text editing. **Why:** The File menu is for managing the files or documents an app supports, and the Format menu is for adjusting text formatting. **Kind:** expectation
- **HIG-the-menu-bar-09** Name the New item after the type of thing the app creates (Calendar uses Event and Calendar). **Why:** none stated. **Kind:** none
- **HIG-the-menu-bar-10** Follow Open with an ellipsis when people must pick the item in a separate interface. **Why:** The ellipsis indicates that more input is required. **Kind:** expectation
- **HIG-the-menu-bar-11** In Open Recent, list recognisable document and file names (not paths) in order of last opening, most recent first; the submenu typically includes a Clear Menu item. **Why:** People should see names they recognise. **Kind:** usability
- **HIG-the-menu-bar-12** In a tab-based window, consider a Close Window item alongside Close Tab; consider Close File if the app can open several views of one file. **Why:** Close Window lets people close the whole window in one click or tap. **Kind:** usability
- **HIG-the-menu-bar-13** Autosave periodically as people work, prompt for a name and location for a new document, and prefer a format pop-up menu in the Save sheet for multiple formats. **Why:** So people "don't need to keep choosing File > Save". **Kind:** usability
- **HIG-the-menu-bar-14** Prefer Duplicate to items such as Save As, Export, Copy To and Save To. **Why:** Those items do not make clear how the original file relates to the new one. **Kind:** usability
- **HIG-the-menu-bar-15** Reserve Export As for exporting in a format the app does not normally handle. **Why:** none stated (Apple notes the current document stays open and the exported file does not open). **Kind:** none
- **HIG-the-menu-bar-16** Include Page Setup only for printing parameters tied to a specific document; put global or frequently changed parameters (printer name, number of copies) in the Print panel. **Why:** A document can save the printing parameters people specify. **Kind:** expectation

### Edit menu
- **HIG-the-menu-bar-17** Decide whether Find items belong in the Edit menu or, if the app searches for files or other objects, in the File menu. **Why:** The Edit menu concerns changes to content in the current document or text container; Apple notes it is useful even in apps that are not document-based. **Kind:** expectation
- **HIG-the-menu-bar-18** Make Undo and Redo name their target (for example Undo Paste and Match Style, Undo Typing). **Why:** Clarifies what will be undone or redone. **Kind:** usability
- **HIG-the-menu-bar-19** Provide a Delete item, not Erase or Clear. **Why:** Choosing Delete is equivalent to pressing the Delete key, so the naming should be consistent. **Kind:** expectation

### View menu
- **HIG-the-menu-bar-20** Provide a View menu even if the app supports only a subset of the standard view functions (for example only Enter/Exit Full Screen), and do not put window navigation or management items in it. **Why:** The View menu is for customising the appearance of the app's windows; the Window menu provides navigation and management. **Kind:** expectation
- **HIG-the-menu-bar-21** Make each show/hide item's title reflect the current state of its view (Show Toolbar when hidden, Hide Toolbar when visible). **Why:** none stated. **Kind:** none

### App-specific menus
- **HIG-the-menu-bar-22** Provide app-specific menus for custom commands, between View and Window, and list commands there even if they are available elsewhere, including infrequent or advanced ones. **Why:** People look in the menu bar for app-specific commands, especially on first use; listing them makes them easier to find, allows keyboard shortcuts and makes them more accessible to Full Keyboard Access users, whereas omitting them "risks making them difficult for everyone to find". **Kind:** accessibility
- **HIG-the-menu-bar-23** Reflect the app's hierarchy in the order of app-specific menus where possible (Mail: Mailbox, Message, Format). **Why:** The order mirrors how the objects contain one another. **Kind:** usability
- **HIG-the-menu-bar-24** Aim to order app-specific menus from most to least general or commonly used. **Why:** Apple states that people tend to expect menus at the leading end to be "more specialized" than those at the trailing end (wording as given on the page). **Kind:** expectation

### Window menu
- **HIG-the-menu-bar-25** Provide a Window menu even for a single-window app, including Minimize and Zoom, and keep window appearance and closing out of it. **Why:** So people using Full Keyboard Access can invoke these functions from the keyboard; customising belongs to View and closing to File. **Kind:** accessibility
- **HIG-the-menu-bar-26** Do not use Zoom to enter or exit full screen; put Enter/Exit Full Screen in the Window menu only if the app has no View menu, and still provide separate Minimize and Zoom items. **Why:** The View menu supports the full-screen functions. **Kind:** expectation
- **HIG-the-menu-bar-27** List open windows in alphabetical order and do not list panels or other modal views. **Why:** Alphabetical order is "for easy scanning". **Kind:** usability

### Help menu
- **HIG-the-menu-bar-28** Separate additional Help items (such as registration information or release notes) from the primary help with a separator, keep the total small, or link to them from within the help documentation. **Why:** To avoid overwhelming people with choices when they need help. **Kind:** usability

### Dynamic menu items
- **HIG-the-menu-bar-29** Do not make a dynamic menu item (one that changes when a modifier key is held) the only way to do a task. **Why:** Dynamic items are hidden by default, so they suit shortcuts to advanced actions achievable in other ways; on iPadOS they are available only when a hardware keyboard is connected. **Kind:** usability **Evidence:** NG-08 agrees (hidden interaction never the only route)
- **HIG-the-menu-bar-30** Use dynamic menu items mainly in menu bar menus. **Why:** In contextual menus they are even harder to discover. **Kind:** usability
- **HIG-the-menu-bar-31** Require only one modifier key to reveal a dynamic menu item. **Why:** Pressing more than one key while opening a menu and choosing an item can be physically awkward and further reduces discoverability. **Kind:** usability **Values:** one modifier key

### Platform considerations (iPadOS)
- **HIG-the-menu-bar-32** Expect the iPadOS menu bar to be hidden until people move the pointer to the top edge of the screen or swipe down from it, to occupy the same vertical space as the status bar, to be centred, to have no menu bar extras and no Apple menu, and to hold the window controls when the app is full screen. **Why:** System behaviour; Apple says the menu bar still gives people a familiar way to learn what an app does, find commands and discover keyboard shortcuts. **Kind:** system-behaviour
- **HIG-the-menu-bar-33** Make every function reachable through the app's own UI, always provide other routes for tasks assigned to dynamic menu items, and do not use the menu bar as a catch-all for functionality that fits nowhere else. **Why:** The menu bar is often hidden when an app runs full screen, and dynamic items need a hardware keyboard. **Kind:** usability **Evidence:** NG-08 agrees (hidden control never the only route); NG-01 agrees (do not rely on a hidden menu)
- **HIG-the-menu-bar-34** Reserve the Settings item in the app menu for opening the app's page in iPadOS Settings; link to any internal preferences area with a separate item beneath it in the same group, along with other app-wide configuration options. **Why:** none stated. **Kind:** none
- **HIG-the-menu-bar-35** For apps with tab-style navigation, consider listing each tab in the View menu and assigning key bindings to them. **Why:** Each tab is a different view of the app, so the View menu is a natural extra route between tabs; key bindings make navigation more convenient. **Kind:** usability
- **HIG-the-menu-bar-36** Consider grouping items into submenus more often than on the Mac. **Why:** iPad menu rows take more space than Mac rows "to make them easier to tap", and some iPads have smaller screens, so submenus conserve vertical space. **Kind:** system-behaviour

## Toolbars (`toolbars`)
Source: https://developer.apple.com/design/human-interface-guidelines/toolbars

Apple notes that on iOS a navigation-specific toolbar is sometimes called a navigation bar, and that a tab bar, unlike a toolbar, is specifically for moving between areas of an app.

### Best practices
- **HIG-toolbars-01** Choose toolbar items deliberately to avoid overcrowding, and define which items move to the overflow menu as the toolbar narrows. **Why:** People need to be able to distinguish and activate each item. **Kind:** usability
- **HIG-toolbars-02** Do not add an overflow menu manually, and avoid layouts whose items overflow by default. **Why:** On iPadOS the system adds an overflow menu automatically when items no longer fit. **Kind:** system-behaviour
- **HIG-toolbars-03** Add a More menu for additional, less important actions only if really needed; try to fit all actions in the toolbar. **Why:** none stated. **Kind:** none
- **HIG-toolbars-04** On iPadOS, consider letting people customise the toolbar with their most-used items. **Why:** Customisation is especially useful in apps with many items or advanced functions not everyone needs, and in apps used for long periods; people use different commands depending on work style and project. **Kind:** usability
- **HIG-toolbars-05** Reduce the use of toolbar backgrounds and tinted controls; let the content layer inform the toolbar's colour and use a scroll edge effect when the toolbar needs to be distinguished from content. **Why:** Custom backgrounds and appearances can overlay or interfere with system background effects; the recommended approach expresses personality "without distracting from content". **Kind:** aesthetic
- **HIG-toolbars-06** Do not use similar colours for toolbar item labels and content-layer backgrounds; over bright, colourful content prefer the default monochromatic toolbar appearance. **Why:** none stated (Apple points to its Liquid Glass colour guidance). **Kind:** none
- **HIG-toolbars-07** Prefer standard components in a toolbar, and give any custom component a corner radius concentric with the bar's corners. **Why:** Standard buttons, text fields, headers and footers already have corner radii concentric with bar corners. **Kind:** aesthetic
- **HIG-toolbars-08** Consider temporarily hiding toolbars where it makes sense contextually, and provide reliable ways to bring hidden elements back. **Why:** People sometimes appreciate a minimal interface that reduces distraction or reveals more content. **Kind:** usability

### Titles
- **HIG-toolbars-09** Give each window a useful title, leaving the title area empty only where a title would be redundant. **Why:** A title helps people confirm where they are as they navigate and tells multiple open windows apart. **Kind:** usability
- **HIG-toolbars-10** Do not use the app name as a window title. **Why:** The app name says nothing useful about the content hierarchy or any window or area. **Kind:** usability
- **HIG-toolbars-11** Write a concise title, a word or short phrase, under 15 characters. **Why:** Leaves enough room for other controls. **Kind:** usability **Values:** under 15 characters **Evidence:** RT-10 agrees (short, truncation-safe titles; RT-10's check uses 11 characters, Apple's cap is 15)

### Navigation
- **HIG-toolbars-12** Use the standard Back and Close buttons with their standard symbols and no "Back" or "Close" text label; any custom version must look the same, behave as expected, match the interface and be used consistently. **Why:** People know that standard Back retraces their steps through a hierarchy and standard Close closes a modal view. **Kind:** expectation **Evidence:** NG-09 agrees (Back returns through previous steps); NG-07 conflicts (Apple says not to add a text label; NG-07 asks for a label on every navigation icon, with near-universal icons a possible exception)

### Actions
- **HIG-toolbars-13** Provide actions that support people's main tasks, prioritising the commands they are most likely to want (usually the most frequent, or in some apps those tied to the highest-level or most important objects). **Why:** none stated. **Kind:** none
- **HIG-toolbars-14** Make each control's meaning clear, preferring simple, recognisable symbols to text except for actions such as edit that symbols do not represent well. **Why:** People should not have to "guess or experiment" to find out what an item does. **Kind:** usability **Evidence:** NG-07 conflicts (Apple prefers symbols over text for toolbar items; NG-07 finds icon-only controls are learned more slowly and understood less reliably)
- **HIG-toolbars-15** Prefer system-provided symbols without borders. **Why:** System symbols are familiar, get appropriate colouring and vibrancy automatically and respond consistently to interaction; borders are unnecessary because the toolbar section is a visible container and the system defines hover and selection appearances. **Kind:** system-behaviour
- **HIG-toolbars-16** Use the prominent style for a key action such as Done or Submit, specify only one primary action, and place it on the trailing side. **Why:** The style separates and tints the action so there is "a clear focal point". **Kind:** usability **Values:** one primary action; trailing side

### Item groupings
- **HIG-toolbars-17** Place items in the three standard areas: leading edge (return-to-previous-document and sidebar controls, then the view title and an optional document menu; not customisable), centre (common controls, or the title; customisable on iPadOS and collapsing into the overflow menu as the window shrinks), trailing edge (important items that must stay available, inspector buttons, optional search field, More menu, and the primary action; visible at all window sizes). **Why:** These areas are "familiar homes" for navigation, titles, common actions and search; leading items are fixed so they are always available. **Kind:** expectation **Values:** three areas (leading, centre, trailing)
- **HIG-toolbars-18** Group toolbar items logically by function and frequency of use. **Why:** none stated (Keynote's function-based sections are the example). **Kind:** none
- **HIG-toolbars-19** Put navigation controls and critical actions such as Done, Close or Save in dedicated, familiar, visually distinct sections. **Why:** This reflects their importance and helps people discover and understand them. **Kind:** usability
- **HIG-toolbars-20** Keep groupings and placement consistent across platforms. **Why:** People build familiarity with the app and trust that it behaves similarly wherever they use it. **Kind:** expectation
- **HIG-toolbars-21** Minimise the number of groups, generally to a maximum of three. **Why:** Too many groups can make a toolbar feel cluttered and confusing, even with the extra space on iPad. **Kind:** usability **Values:** maximum three groups
- **HIG-toolbars-22** Keep text-labelled actions separate from other items, inserting fixed space between them. **Why:** A text-labelled action next to a symbol can look like one combined action, causing misinterpretation, and adjacent text labels can appear to run together and become indistinguishable. **Kind:** usability

### Platform considerations (iOS)
- **HIG-toolbars-23** Put only the most important items in the main toolbar area and move the rest to a More menu. **Why:** Space is very limited on iPhone. **Kind:** usability
- **HIG-toolbars-24** Use a large title to help people stay oriented as they navigate and scroll. **Why:** By default the large title becomes a standard title as people start scrolling and returns when they scroll to the top, reminding them where they are. **Kind:** usability

### Platform considerations (iPadOS)
- **HIG-toolbars-25** Consider combining a toolbar with a tab bar in the same horizontal space at the top of the view. **Why:** Useful for moving between a few main areas while keeping the full window width for content. **Kind:** usability

## Cross-check against the evidence base

### Conflicts
- **HIG-lists-and-tables-05 vs RT-10.** Apple says a middle ellipsis can make a truncated item easier to distinguish because it keeps both the beginning and the end. RT-10's design implication says to truncate the end and keep the unique part at the start. Apple cites no data, and RT-10 itself records that no controlled study of truncation styles on phones was found.
- **HIG-toolbars-14 and HIG-toolbars-12 vs NG-07.** Apple prefers recognisable symbols to text for toolbar items (text only for actions such as edit that symbols represent poorly) and says not to use a "Back" or "Close" text label on the standard buttons. NG-07 calls for a text label on every navigation icon and treats icon-only as acceptable only for a small set of near-universal icons in secondary positions. Apple's stated reason is familiarity of system symbols; no data is cited.
- **HIG-edit-menus-07 vs NG-08.** Apple advises against adding visible controls that duplicate edit menu commands, which are reached by touch and hold or double-tap, on the grounds that people expect them in the edit menu and duplicates crowd the interface. NG-08 asks for a visible control alongside every long-press function, although its boundary conditions note that system-level gestures are widely known. By contrast HIG-context-menus-04 and HIG-the-menu-bar-33 agree with NG-08.
- **HIG-menus-14 and HIG-context-menus-05 vs NG-05.** Apple prescribes a single level of submenu, and a new menu beyond about five submenu items, on the stated ground that multiple levels are hard to navigate. NG-05 finds no established breadth-versus-depth rule for phone menus. Apple cites no data.
- **HIG-buttons-01 vs TT-05.** Apple describes space around a button as critical for selecting or activating it. TT-05 finds the phone evidence for spacing reducing errors weak and puts hit-area size first. Apple cites no data.

### Sharpened or newly specified values
- **HIG-buttons-01 and TT-03.** The Buttons page states the 44x44 pt figure as a hit region a button needs "at least" (visionOS 60x60 pt). TT-03 records the Accessibility page as giving 44x44 pt as the default control size and 28x28 pt as the minimum. The two Apple pages therefore frame 44 pt differently; the Buttons page supports the "44 pt minimum hit region" reading for buttons specifically.
- **HIG-toolbars-11 and RT-10.** Apple caps toolbar titles at under 15 characters, with the reason that this leaves room for other controls (not legibility or truncation). RT-10 uses an 11-character check.
- **HIG-pull-down-buttons-03 and FI-15.** Apple sets a floor of three items for a pull-down menu and says one or two items should be shown as buttons, toggles or switches. FI-15 advises against drop-downs below about five options. The direction agrees; the thresholds differ, and Apple's applies to action menus.
- **HIG-pop-up-buttons-04 and FI-15.** Apple calls pop-up buttons a space-efficient way to present "a wide array of choices" and gives no upper count. FI-15 advises against drop-downs beyond about 10 options.
- **HIG-menus-24 and NG-07.** Apple defines where icon-only menu items are acceptable: the small layout, a row of four, only for closely related actions that usually appear together, each with a recognisable symbol. The medium layout, a row of three, keeps a short label under each icon.
- **HIG-buttons-03.** One or two prominent buttons per view. No existing entry covers this.
- **HIG-toolbars-16 and HIG-toolbars-21.** One primary (prominent) toolbar action, placed on the trailing side; a maximum of three toolbar groups. No existing entry covers these.
- **HIG-context-menus-09.** No more than about three separator groups in a context menu. No existing entry covers this.
- **HIG-home-screen-quick-actions-01.** A maximum of four quick actions. No existing entry covers this.
- **HIG-activity-views-02.** Custom activity icon centred in about 70x70 pixels. No existing entry covers this.
- **HIG-disclosure-controls-04.** No more than one disclosure button per view. No existing entry covers this.

### Agreements worth recording
- **HIG-buttons-02 and PF-04.** Apple requires a press state on custom buttons but gives no timing; PF-04 supplies the timing.
- **HIG-buttons-11 and PF-08.** Apple recommends an in-button activity indicator for actions that do not finish instantly, with no duration threshold; PF-08 supplies thresholds.
- **HIG-charts-17 and AX-05.** Colour is not to be the only signal in a chart; Apple names shapes and patterns as the supplement.
- **HIG-charts-15 with PF-14 and AX-13.** Apple says animation helps people notice chart changes and that a second, non-animated signal is needed for VoiceOver users and people who turn animation off.
- **HIG-charts-13 and TT-16.** Expanding the hit target to the whole plot area is justified by reduced motor control.
- **HIG-collections-06 and PF-17.** Apple advises against changing a collection's layout while people are viewing or interacting with it unless they asked; this extends the layout-stability principle to native collections, without a metric.
- **HIG-collections-05 and PF-14.** Animate insert, delete and reorder as feedback.
- **HIG-text-views-04 and FI-06.** Match the keyboard to the content type.
- **HIG-text-views-02, HIG-labels-02 and AX-06.** Adopt Dynamic Type; Apple gives no scaling percentage on these pages.
- **HIG-image-views-03 and AX-01.** Text over images needs good contrast; Apple gives no ratio on this page.
- **HIG-context-menus-04, HIG-the-menu-bar-29, HIG-the-menu-bar-33, HIG-charts-12 and NG-08.** Hidden or gesture-revealed functions must also be reachable in the visible interface.
- **HIG-pull-down-buttons-02, HIG-pull-down-buttons-08 and NG-01.** Apple acknowledges that putting actions behind a menu button, including a More button, costs discoverability.
- **HIG-activity-views-08 and NG-18.** Do not stack another modal view on an extension's modal view.
- **HIG-menus-09 and RT-10.** Put important items first because people scan from the top.

### Empirical claims about people's behaviour for which Apple cites no data
Apple cites no data, study or source for any of the following on these pages.
- People sometimes choose a prominent (primary) button without reading it first (HIG-buttons-10). RT-11 is the nearest existing entry and warns against over-general "users don't read" claims.
- Too many prominent buttons increase cognitive load and make people spend more time considering options (HIG-buttons-03). NG-04 cautions against count-versus-time arguments of this kind when they lean on Hick's law; Apple names no basis.
- A hit region of at least 44x44 pt ensures people can select a button easily with fingertip, pointer, eyes or remote (HIG-buttons-01).
- A button without a press state feels unresponsive and makes people wonder whether input is being accepted (HIG-buttons-02).
- People tend to start scanning a menu from the top (HIG-menus-09), while in a context menu people often start reading from the part nearest to where their finger or pointer revealed it (HIG-context-menus-07). The two claims differ and neither is sourced.
- Icons let people find menu items more quickly (HIG-menus-07).
- A long menu takes more time and attention, so people may miss the command they want (HIG-menus-12); too many pull-down items slow people down (HIG-pull-down-buttons-03).
- Multiple levels of submenu are difficult for people to reveal and navigate (HIG-menus-14, HIG-context-menus-05).
- It is easy for people to scan a list for checkmarks (HIG-menus-20).
- People generally understand that a More button offers additional functionality, but the ellipsis icon does not help them predict its contents (HIG-pull-down-buttons-08).
- A context menu is hidden by default, so people might not know it is there (context-menus overview); inconsistent support makes people think there is a problem (HIG-context-menus-03).
- People do not appreciate having to learn a custom interaction for a standard task (HIG-edit-menus-02).
- People tend to expect every app to provide at least one useful Home Screen quick action (HIG-home-screen-quick-actions-01).
- If an item in a collection is too hard to get to, people get frustrated and lose interest (HIG-collections-03); textual information is simpler and more efficient to digest in a scrollable list (HIG-collections-02).
- People appreciate being able to reorder a list (HIG-lists-and-tables-02).
- A familiar tick sequence (0, 5, 10) is understood at a glance, while an unfamiliar one (1, 6, 11) costs most people extra time (HIG-charts-05); people who do not notice changes to marks or axes can misread a chart (HIG-charts-15).
- A text-labelled toolbar action next to a symbol can be read as a single combined action (HIG-toolbars-22).
- People are accustomed to reaching system activities through the Share button (HIG-activity-views-05); Safari is the primary way people browse the web (HIG-web-views-02).
- People look in the menu bar when searching for app-specific commands, especially on first use (HIG-the-menu-bar-22).

## Skipped
- `column-views`: Apple states it is not supported in iOS or iPadOS (macOS only). The page's only iPad remark is to consider a split view for hierarchical content.
- `outline-views`: Apple states it is not supported in iOS or iPadOS (macOS only).
- `lockups`: tvOS only; Apple states it is not supported in iOS or iPadOS.
- `dock-menus`: macOS only; Apple points iOS and iPadOS readers to Home Screen quick actions, which is covered above.
- `ornaments`: visionOS only; Apple states it is not supported in iOS or iPadOS.
- `tab-views`: Apple states it is not supported in iOS or iPadOS and suggests a segmented control for similar functionality; the page's guidance (including its limit of six tabs) was therefore not extracted.
- Within included pages: all macOS, tvOS, visionOS and watchOS subsections of "Platform considerations" (including the macOS button types, visionOS button sizes and spacing, watchOS chart, list, split-view and toolbar guidance, and macOS table sorting, column resizing and alternating rows).
- `the-menu-bar`: the macOS section and menu bar extras; items Apple marks "macOS only" or lists as unavailable on iPadOS (About, Services, Hide, Hide Others, Show All, the Apple menu); the Quit naming guidance, which depends on the About item; Option-key variants in the menu tables; the Help Book search behaviour; and the suggestion to add Window-menu items for panels. Menu table rows that describe an item without giving guidance were not turned into entries.
- `disclosure-controls`, `labels`, `image-views`: macOS developer notes and AppKit-only details.
