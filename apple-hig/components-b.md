# Apple HIG: components, part B (navigation, presentation, selection/input and status components)

Guidelines and Apple's stated reasons, paraphrased from 29 Human Interface Guidelines pages as downloaded on 2026-12-18; only guidance that applies to iOS or iPadOS (including all-platform guidance) is included, and pages with nothing for iPhone or iPad are listed under "Skipped".

## Search fields (`search-fields`)
Source: https://developer.apple.com/design/human-interface-guidelines/search-fields

### Best practices
- **HIG-search-fields-01** Use placeholder text in the search field to tell people what they can search for. **Why:** It reinforces the scope of the search or teaches people what kind of content search can reach. **Kind:** usability **Evidence:** FI-01 narrower (a lone search field is the case where FI-01's sources accept an inline hint)
- **HIG-search-fields-02** Where possible, start searching as soon as the person types. **Why:** The experience feels more responsive because results are refined continuously as the text gets more specific. **Kind:** usability
- **HIG-search-fields-03** Consider showing suggested search terms, such as recent searches before a search starts or predictive suggestions during typing. **Why:** Suggestions help someone search faster, even when the search itself does not start immediately. **Kind:** usability **Evidence:** FI-11 agrees (less typing)
- **HIG-search-fields-04** Put the most relevant results first, and consider grouping results into categories. **Why:** Ranking reduces the scrolling needed to find something; categories help people find what they want. **Kind:** usability
- **HIG-search-fields-05** Consider letting people filter search results, for example with a scope bar in the results area. **Why:** It lets people filter results "quickly and easily". **Kind:** usability

### Scope bars and tokens
- **HIG-search-fields-06** Use a scope bar to filter among clearly defined search categories. **Why:** It helps someone move from a broad scope to a narrower one (Mail on iPhone: all mailboxes to the current mailbox). **Kind:** usability
- **HIG-search-fields-07** Default to the broader scope and let people narrow it when they need to. **Why:** A broad scope gives context for the whole set of available results, which guides people when they decide to narrow. **Kind:** usability
- **HIG-search-fields-08** Use tokens to filter by common search terms or items. **Why:** A token's enclosed visual treatment shows that the term can be selected and edited as one item; tokens can clarify a term or focus a search on particular attributes. **Kind:** usability
- **HIG-search-fields-09** Consider pairing tokens with search suggestions. **Why:** People may not know which tokens exist, and suggestions help them learn to use them. **Kind:** usability

### Platform considerations: iOS
- **HIG-search-fields-10** Choose the search entry point from three positions (a tab in the tab bar, a toolbar at the bottom or top of the screen, or inline with content) according to the app's layout, content and navigation. **Why:** none stated (Apple says only that the best place depends on those three things). **Kind:** none **Values:** three positions
- **HIG-search-fields-11** Use a search tab in the tab bar when search should stay visible and available while people move between sections. **Why:** A tab keeps search visible and always available across sections. **Kind:** usability **Evidence:** NG-14 narrower (persistent entry point, but a tab rather than an open field)
- **HIG-search-fields-12** Choose the standard search-tab style (tab opens a search landing page with a field at the top) to offer suggestions and encourage discovery and exploration. **Why:** The landing page can show helpful content or suggestions before the field is tapped, which suits apps with varied, rich content. **Kind:** usability
- **HIG-search-fields-13** Choose the button-appearance search tab (tap focuses the field and raises the keyboard) when people need to find things quickly. **Why:** The keyboard appears at once with the field above it, and the experience is transient: leaving search returns people to the tab they were on. **Kind:** usability **Evidence:** NG-14 agrees (tapping the control gives a focused field and keyboard)
- **HIG-search-fields-14** Expect toolbar search to behave as the system defines: in a bottom toolbar it is an expanded field or a button depending on available space and animates into a field above the keyboard when tapped; in a top toolbar it is a button that animates into a field above the keyboard, or at the top when there is no room at the bottom. **Why:** System behaviour. **Kind:** system-behaviour
- **HIG-search-fields-15** Place search at the bottom of the screen if there is room, either in an existing toolbar or as a toolbar of its own. **Why:** Where search is a priority, bottom placement keeps it "easy to reach". **Kind:** usability **Evidence:** TT-11 agrees (reach rationale; Apple cites no data); NG-14 narrower (Apple accepts a field or a button depending on space)
- **HIG-search-fields-16** Place search at the top when the bottom of the screen must be left to content, or when there is no bottom toolbar. **Why:** Covering bottom content could interfere with a primary function of the app (Wallet's pass stack is the example). **Kind:** usability
- **HIG-search-fields-17** Use an inline search field when placing it beside the content it searches strengthens that relationship, for example filtering within a single view or when an app has more than one search field. **Why:** Proximity shows that the search applies to that content rather than globally. **Kind:** usability
- **HIG-search-fields-18** When an inline field is at the top, put it above the list it searches and consider pinning it to the top toolbar during scrolling. **Why:** This keeps it distinct from search that appears elsewhere in the app. **Kind:** usability

### Platform considerations: iPadOS, macOS (iPadOS parts)
- **HIG-search-fields-19** If the app runs on both iPad and Mac, keep the search experience as consistent as possible across them. **Why:** Search-field placement and behaviour are similar on the two platforms. **Kind:** expectation
- **HIG-search-fields-20** Put the search field at the trailing side of the toolbar for many common uses, particularly split-view apps and apps whose results appear in the detail view. **Why:** It is a familiar pattern, and it uses space well: people can move through results while their selection stays visible in the detail view. **Kind:** expectation
- **HIG-search-fields-21** Put search at the top of the sidebar when it filters the sidebar's content or navigation. **Why:** It quickly filters the sidebar and surfaces sections several levels deep, and it separates the filtered sidebar from a rich adjacent detail view. **Kind:** usability
- **HIG-search-fields-22** Make search an item in the sidebar or tab bar when you want a dedicated discovery area. **Why:** Rich suggestions, categories or content need space; a dedicated area also keeps search available as people switch sections. **Kind:** usability
- **HIG-search-fields-23** In a dedicated search area, consider focusing the field as soon as the person arrives, except on an iPad with only the virtual keyboard, where the field should stay unfocused. **Why:** Immediate focus helps people search faster and find the field; the exception stops the keyboard from "unexpectedly covering the view". **Kind:** usability
- **HIG-search-fields-24** Account for window resizing: in compact iPad views keep search where it is most useful in context (Notes and Mail move it above the content-list column). **Why:** The field resizes fluidly with the window on iPad, but in compact widths search must still be available where it is contextually useful. **Kind:** usability

## Sidebars (`sidebars`)
Source: https://developer.apple.com/design/human-interface-guidelines/sidebars

### Overview
- **HIG-sidebars-01** When space is limited, or more of the screen should go to other content, prefer a more compact control such as a tab bar, or a tab bar style that offers both. **Why:** A sidebar needs a large amount of vertical and horizontal space. **Kind:** usability

### Best practices
- **HIG-sidebars-02** Extend visually rich content beneath the sidebar, by horizontal scrolling or a background extension effect that mirrors adjacent content. **Why:** The sidebar floats above content in the Liquid Glass layer, and extending content under it reinforces that separation. **Kind:** aesthetic
- **HIG-sidebars-03** When possible, let people customise what the sidebar contains. **Why:** The sidebar leads to an app's important areas, so it works well when people choose which areas matter most and their order. **Kind:** usability
- **HIG-sidebars-04** If the app has a lot of content, group the hierarchy with disclosure controls. **Why:** It keeps the sidebar's vertical extent manageable. **Kind:** usability
- **HIG-sidebars-05** Consider familiar symbols (SF Symbols) for sidebar items, and make a custom symbol rather than a bitmap when a custom icon is needed. **Why:** none stated beyond familiarity. **Kind:** expectation
- **HIG-sidebars-06** Consider letting people hide the sidebar, using the platform interaction they already know (on iPadOS, the built-in edge swipe). **Why:** People sometimes want more room for content or less distraction, and they expect the familiar gesture. **Kind:** expectation
- **HIG-sidebars-07** Do not hide the sidebar by default. **Why:** So that it stays discoverable. **Kind:** usability **Evidence:** NG-01 agrees (keep navigation visible)
- **HIG-sidebars-08** In general, show no more than two levels of hierarchy in a sidebar; for deeper data use a split view with a content list between the sidebar and the detail view. **Why:** none stated. **Kind:** none **Values:** two levels
- **HIG-sidebars-09** If the sidebar has two levels, title each group with a succinct, descriptive label and drop unnecessary words. **Why:** none stated. **Kind:** none
- **HIG-sidebars-10** Make sure any sidebar icon colours serve a clear purpose, and use fixed colours sparingly. **Why:** Icons take the app accent colour by default; a sparingly used fixed colour can clarify an icon's meaning or draw attention to it. **Kind:** usability

### Platform considerations: iOS, iPadOS
- **HIG-sidebars-11** With the adaptable sidebar style of tab view, choose whether the app opens showing a sidebar or a tab bar; the system provides a button to switch between them and adapts the control to platform, rotation and window width. **Why:** System behaviour. **Kind:** system-behaviour
- **HIG-sidebars-12** Consider a tab bar first, and use its convertible sidebar form to expose areas that do not fit. **Why:** A tab bar leaves more room for content and is flexible enough for many apps' main areas; the sidebar form reaches less frequently used content. **Kind:** usability
- **HIG-sidebars-13** If the sidebar is not built with SwiftUI, apply the sidebar appearance of the collection-view list layout. **Why:** none stated. **Kind:** none

## Tab bars (`tab-bars`)
Source: https://developer.apple.com/design/human-interface-guidelines/tab-bars

### Best practices
- **HIG-tab-bars-01** Use a tab bar for navigation between top-level sections, not for actions; put controls that act on the current view in a toolbar. **Why:** A tab bar's job is moving among sections; it shows what the app offers and preserves each section's navigation state when switching. **Kind:** expectation
- **HIG-tab-bars-02** Keep the tab bar visible as people move through the app's sections, except when a modal view covers it. **Why:** With the bar hidden, people can forget which area they are in; a modal is acceptable because it is temporary and self-contained. **Kind:** usability **Evidence:** NG-03 agrees (persistent bar); NG-01 agrees (visible navigation)
- **HIG-tab-bars-03** Use only as many tabs as navigation needs, weighing the complexity of each extra tab against how often people need the section; consider a sidebar or adaptable tab bar for complex structures. **Why:** It is "generally easier to navigate among fewer tabs". **Kind:** usability **Evidence:** NG-03 agrees (still no fixed tab count for iPhone)
- **HIG-tab-bars-04** Avoid overflow: limit the cases where horizontal space turns the trailing tab into a More tab that lists the remaining items. **Why:** The More tab makes hidden tabs' content harder to reach and to notice. **Kind:** usability **Evidence:** NG-03 agrees (avoid overflow); NG-01 agrees (hidden destinations are used less)
- **HIG-tab-bars-05** Do not disable or hide tab bar buttons when their content is unavailable; explain why an empty section is empty. **Why:** Tabs that come and go make the interface seem "unstable and unpredictable". **Kind:** usability
- **HIG-tab-bars-06** Include tab labels, using single words where possible. **Why:** A label describes the content or function behind the tab and so aids navigation. **Kind:** usability **Evidence:** NG-07 agrees (label navigation icons)
- **HIG-tab-bars-07** Consider SF Symbols for tab icons, and prefer filled symbols or icons. **Why:** They are familiar and scalable and adapt automatically (icon above label in compact views, beside it in regular views); filled variants are consistent with the platform. **Kind:** expectation
- **HIG-tab-bars-08** Use a badge (red oval, white text, a number or exclamation mark) on a tab only for critical information. **Why:** Reserving badges keeps them from losing "impact and meaning". **Kind:** usability
- **HIG-tab-bars-09** Do not give tab labels a colour similar to the content-layer background; over bright, colourful content prefer a monochrome tab bar or a clearly differentiated accent colour. **Why:** Apple states only the need for "sufficient visual differentiation". **Kind:** usability

### Platform considerations: iOS
- **HIG-tab-bars-10** Expect the iPhone tab bar to float above content at the bottom of the screen on a Liquid Glass background that lets content show through. **Why:** System behaviour. **Kind:** system-behaviour
- **HIG-tab-bars-11** For a tab bar with an attached accessory (such as a mini player), you may let the bar minimise and the accessory move inline when the person scrolls down; tapping a tab or scrolling to the top restores it. **Why:** none stated. **Kind:** system-behaviour **Evidence:** NG-03 narrower (Apple allows the bar to minimise on scroll)
- **HIG-tab-bars-12** A tab bar may carry a dedicated search tab at its trailing end. **Why:** System behaviour (see search-fields). **Kind:** system-behaviour

### Platform considerations: iPadOS
- **HIG-tab-bars-13** Expect the iPad tab bar to appear near the top of the screen, either fixed or with a button that converts it to a sidebar. **Why:** System behaviour. **Kind:** system-behaviour **Evidence:** NG-03 narrower (on iPad the bar is at the top, not the bottom)
- **HIG-tab-bars-14** Prefer a tab bar for iPad navigation, offering conversion to a sidebar when the app is more complex. **Why:** The tab bar reaches the sections people use most; the sidebar gives access to a wider set of destinations. **Kind:** usability
- **HIG-tab-bars-15** Let people customise the tab bar (add frequently used items, remove others), and aim for a default list of five or fewer tabs. **Why:** Customisation helps in apps with many sections; five or fewer preserves continuity between compact and regular view sizes. **Kind:** usability **Values:** five or fewer default tabs **Evidence:** NG-03 agrees (five as the upper bound; this is the only tab number Apple gives)

## Action sheets (`action-sheets`)
Source: https://developer.apple.com/design/human-interface-guidelines/action-sheets

### Best practices
- **HIG-action-sheets-01** Use an action sheet, not an alert, to offer choices related to an action the person intentionally started. **Why:** An alert offers no additional choices and is usually unexpected, signalling a problem or a change in the situation. **Kind:** expectation
- **HIG-action-sheets-02** Use action sheets sparingly. **Why:** They interrupt the current task; using them no more than necessary encourages people to pay attention to them. **Kind:** usability
- **HIG-action-sheets-03** Aim for a title short enough to fit on one line. **Why:** A long title is hard to read quickly and may be truncated or need scrolling. **Kind:** usability **Values:** a single line
- **HIG-action-sheets-04** Add a message only if necessary. **Why:** The title together with the context of the action usually tells people enough to understand their choices. **Kind:** usability
- **HIG-action-sheets-05** If necessary, provide a Cancel button so people can reject an action that might destroy data, and place it at the bottom of the action sheet. **Why:** It lets people back out of a potentially destructive action; no reason is given for the position. **Kind:** usability
- **HIG-action-sheets-06** Make destructive choices visually prominent: use the destructive button style and put those buttons at the top. **Why:** The top is where buttons "tend to be most noticeable". **Kind:** usability

### Platform considerations: iOS, iPadOS
- **HIG-action-sheets-07** Use an action sheet, not a menu, for choices related to an action. **Why:** People are used to an action sheet appearing after an action that needs clarification, whereas they expect a menu only when they choose to reveal it. **Kind:** expectation
- **HIG-action-sheets-08** Do not let an action sheet scroll. **Why:** More buttons mean more time and effort to choose, and scrolling a sheet is hard to do without tapping a button by accident. **Kind:** usability

## Alerts (`alerts`)
Source: https://developer.apple.com/design/human-interface-guidelines/alerts

### Best practices
- **HIG-alerts-01** Use alerts sparingly, and make each one carry only essential information and useful actions. **Why:** Alerts interrupt the current task; restraint encourages people to pay attention to them. **Kind:** usability
- **HIG-alerts-02** Do not use an alert merely to inform; communicate the information within the relevant context instead. **Why:** People do not appreciate an interruption that is "informative, but not actionable". **Kind:** usability
- **HIG-alerts-03** Do not show alerts for common, undoable actions, even destructive ones such as deleting an email or file. **Why:** People take these actions intending to discard data, and they can undo them. **Kind:** usability
- **HIG-alerts-04** Do show an alert for an uncommon destructive action that cannot be undone. **Why:** The person may have started it by accident. **Kind:** usability
- **HIG-alerts-05** Do not show an alert when the app starts; make new information easy to discover, and for a start-up problem (such as no network) consider showing cached or placeholder data with a nonintrusive label. **Why:** none stated. **Kind:** none

### Content
- **HIG-alerts-06** Build an alert from a title, optional informative text and up to three buttons; on iOS and iPadOS it may also include a text field. **Why:** System behaviour. **Kind:** system-behaviour **Values:** up to three buttons
- **HIG-alerts-07** Write all alert copy in a direct, neutral, approachable tone; do not be oblique or accusatory or play down the severity. **Why:** Alerts often describe problems and serious situations. **Kind:** usability
- **HIG-alerts-08** Write a title that describes the situation clearly and succinctly (what happened, in what context, and why), avoiding uninformative titles such as a bare error label or code and titles that wrap to more than two lines. **Why:** People need to understand the situation quickly. **Kind:** usability **Values:** no more than two lines
- **HIG-alerts-09** Punctuate titles by form: a complete sentence takes sentence-style capitalisation and ending punctuation; a fragment takes title-style capitalisation and no ending punctuation. **Why:** none stated. **Kind:** none
- **HIG-alerts-10** Include informative text only if it adds value, and keep it as short as possible in complete, sentence-case, punctuated sentences. **Why:** none stated. **Kind:** none
- **HIG-alerts-11** Do not explain the alert's buttons; in the rare case guidance is needed, use a word such as "choose" and the button's exact title without quotation marks. **Why:** Clear alert text and button titles make explanation unnecessary; "choose" covers whatever device and interaction method the person is using. **Kind:** usability
- **HIG-alerts-12** Include a text field only if the person's input is needed to resolve the situation (for example a secure field for a password). **Why:** none stated. **Kind:** none

### Buttons
- **HIG-alerts-13** Give buttons succinct, logical titles: aim for one or two words describing the result, prefer verbs tied to the alert text, use "OK" only in informational alerts, avoid "Yes" and "No", always use "Cancel" for cancelling, and use sentence-style capitalisation with no ending punctuation. **Why:** none stated. **Kind:** none **Values:** one- or two-word titles
- **HIG-alerts-14** Do not use "OK" as the default button title unless the alert is purely informational; use a specific title such as "Erase" or "Delete". **Why:** "OK" can be ambiguous even in a confirmation (go ahead, or merely understood?); a specific title tells people what action they are taking. **Kind:** usability
- **HIG-alerts-15** Place buttons where people expect: the most likely choice and the default button on the trailing side of a row or at the top of a stack; Cancel on the leading side or at the bottom. **Why:** Matches where people expect buttons to be. **Kind:** expectation
- **HIG-alerts-16** Apply the destructive style only to a button whose destructive action the person did not deliberately choose; do not apply it when the alert confirms a destructive action they chose themselves. **Why:** People appreciate attention being drawn to an unintended destructive action; for a deliberate one, the convenience of confirming with Return outweighs restating that it is destructive. **Kind:** usability
- **HIG-alerts-17** When an alert includes a destructive action, include a button titled "Cancel". **Why:** It gives people "a clear, safe way to avoid the action". **Kind:** usability
- **HIG-alerts-18** Do not make Cancel the default button; to encourage reading, give the alert no default button; if a single-button alert must have a default, title it Done, not Cancel. **Why:** Without a default, people cannot simply press Return to dismiss the alert unread. **Kind:** usability
- **HIG-alerts-19** Where it makes sense, provide other ways to cancel an alert: exiting to the Home Screen (iOS, iPadOS), or Escape or Command-Period on an attached keyboard. **Why:** People appreciate keyboard shortcuts and other quick ways to cancel. **Kind:** usability

### Platform considerations: iOS, iPadOS
- **HIG-alerts-20** Use an action sheet, not an alert, to offer choices related to an intentional action. **Why:** An alert can confirm or cancel a destructive action but offers no further choices about it. **Kind:** expectation
- **HIG-alerts-21** Where possible, avoid an alert that scrolls, by keeping titles short and adding a brief message only when necessary. **Why:** An alert can start to scroll when the text size is large enough. **Kind:** system-behaviour **Evidence:** AX-06 narrower (alert copy must survive large text sizes)

## Page controls (`page-controls`)
Source: https://developer.apple.com/design/human-interface-guidelines/page-controls

### Overview
- **HIG-page-controls-01** Expect a page control to show one indicator (a dot by default, solid for the current page) per page of a flat list, with dots always equally spaced and clipped when too many to fit; it can represent any number of pages. **Why:** System behaviour. **Kind:** system-behaviour

### Best practices
- **HIG-page-controls-02** Use a page control only for movement through an ordered list of pages; for hierarchical or non-sequential relationships use a sidebar or split view. **Why:** Page controls do not represent hierarchical or non-sequential relationships. **Kind:** usability
- **HIG-page-controls-03** Centre the page control horizontally near the bottom of the view or window. **Why:** So people always know where to find it. **Kind:** expectation
- **HIG-page-controls-04** Do not display too many pages; with more than 10 peer pages consider another arrangement, such as a grid. **Why:** "More than about 10 dots are hard to count at a glance"; a grid lets people reach content in any order. **Kind:** usability **Values:** about 10 dots; more than 10 pages **Evidence:** NG-11 broader (Apple's limit of about 10 pages is looser than NG-11's "reach the end in about 3-4 swipes")

### Customizing indicators
- **HIG-page-controls-05** Keep custom indicator images simple and clear: no complex shapes, negative space, text or inner lines; consider simple SF Symbols. **Why:** Such details make an icon "muddy and indecipherable" at very small sizes. **Kind:** usability
- **HIG-page-controls-06** Replace the default indicator image only when doing so adds to the control's overall meaning (for example a bookmark symbol when every page holds bookmarks). **Why:** none stated. **Kind:** none
- **HIG-page-controls-07** Use no more than two different indicator images in one page control; a single unique image for one special page (such as Weather's current-location page) is fine. **Why:** Several unique images force people to memorise what each means, and more than two types tends to look "messy and haphazard". **Kind:** usability **Values:** no more than two indicator images
- **HIG-page-controls-08** Do not colour indicator images; let the system colour them. **Why:** Custom colours can reduce the contrast that distinguishes the current-page indicator and keeps the control visible in different contexts. **Kind:** usability

### Platform considerations: iOS, iPadOS
- **HIG-page-controls-09** Expect the system behaviours: the current page's indicator is highlighted so people can judge its relative position; indicators at both ends shrink when there are more than fit; tapping the leading or trailing side of the current indicator moves one page; on iPadOS a pointer can target a specific indicator; scrubbing (touch and drag) moves through pages in sequence, and scrubbing past either end jumps to the first or last page. **Why:** System behaviour. **Kind:** system-behaviour **Evidence:** AX-10 agrees (taps available alongside the drag)
- **HIG-page-controls-10** Do not animate page transitions during scrubbing; use the animated scroll transition only for taps. **Why:** People can scrub very fast, and animating every transition can make the app lag and produce distracting flashes. **Kind:** usability **Evidence:** PF-14 narrower (a case where Apple says not to animate a view change)
- **HIG-page-controls-11** Choose the background style by the control's role: automatic (background only during interaction) when the page control is not the primary navigation element; prominent (always shown) only when it is the screen's primary navigation control; minimal (never shown) when it only shows position. **Why:** The translucent rounded background supplies contrast for the indicators and feedback during interaction. **Kind:** usability
- **HIG-page-controls-12** Do not support scrubbing with the minimal background style; use automatic or prominent if people can scrub. **Why:** The minimal style gives no visual feedback during scrubbing. **Kind:** usability

## Popovers (`popovers`)
Source: https://developer.apple.com/design/human-interface-guidelines/popovers

### Best practices
- **HIG-popovers-01** Use a popover for a small amount of information or functionality, limited to a few related tasks. **Why:** A popover disappears after people interact with it. **Kind:** usability
- **HIG-popovers-02** Consider a popover when content is needed only temporarily and you want more room for other content. **Why:** Sidebars and panels take a lot of space; a temporary popover streamlines the interface. **Kind:** usability
- **HIG-popovers-03** Point the popover's arrow as directly as possible at the element that opened it, and ideally do not cover that element or essential content. **Why:** People may need to see that element or content while using the popover. **Kind:** usability
- **HIG-popovers-04** Include a Close button (including Cancel or Done) only for confirmation and guidance. **Why:** It is worth including when it adds clarity, such as leaving with or without saving; otherwise a popover closes on an outside tap or when an item is selected. **Kind:** usability
- **HIG-popovers-05** If multiple selections are possible, keep the popover open until people dismiss it explicitly or tap outside it. **Why:** none stated. **Kind:** none
- **HIG-popovers-06** Always save people's work when a nonmodal popover closes automatically; discard it only when they tap an explicit Cancel button. **Why:** People can dismiss a nonmodal popover unintentionally by tapping outside it. **Kind:** usability
- **HIG-popovers-07** Show one popover at a time, never a cascade or hierarchy; close the open one before showing another. **Why:** Multiple popovers clutter the interface and cause confusion. **Kind:** usability
- **HIG-popovers-08** Do not show any other view on top of a popover, except an alert. **Why:** none stated. **Kind:** none
- **HIG-popovers-09** When possible, let one tap close a popover and open another. **Why:** Avoiding extra gestures matters most when several bar buttons each open a popover. **Kind:** usability
- **HIG-popovers-10** Make a popover only big enough to show its contents and point to its origin; the system may adjust its size to fit. **Why:** none stated. **Kind:** none
- **HIG-popovers-11** Animate a change in a popover's size (for example between condensed and expanded views). **Why:** Otherwise it can look as though a new popover replaced the old one. **Kind:** usability **Evidence:** PF-14 agrees (animate layout changes for continuity)
- **HIG-popovers-12** Do not use the word "popover" in help documentation; refer to the task or selection instead. **Why:** none stated. **Kind:** none
- **HIG-popovers-13** Do not use a popover for a warning; use an alert. **Why:** People can miss a popover or close it by accident. **Kind:** usability

### Platform considerations: iOS, iPadOS
- **HIG-popovers-14** Do not show popovers in compact views; adapt to the size class, reserve popovers for wide views, and in compact views use a full-screen modal view such as a sheet. **Why:** A compact view should use all the available screen space. **Kind:** usability

## Scroll views (`scroll-views`)
Source: https://developer.apple.com/design/human-interface-guidelines/scroll-views

### Overview
- **HIG-scroll-views-01** Expect a scroll view to have no appearance of its own apart from a translucent scroll indicator that typically appears once scrolling starts and shows whether the visible content is near the beginning, middle or end. **Why:** System behaviour; the indicator gives visual feedback about the scrolling action. **Kind:** system-behaviour

### Best practices
- **HIG-scroll-views-02** Support the default scrolling gestures and keyboard shortcuts, and give custom scrolling the elastic behaviour people expect. **Why:** People are used to systemwide scrolling behaviour and expect it to work everywhere. **Kind:** expectation
- **HIG-scroll-views-03** Make it apparent when content is scrollable, for example by showing partial content at the edge of the view. **Why:** Scroll indicators are not always visible; Apple says most people try scrolling straight away to see if there is more, but that pointing it out is considerate. **Kind:** usability **Evidence:** NG-12 agrees (people scroll; cut-off content signals more); NG-11 agrees (partly visible item as cue)
- **HIG-scroll-views-04** Do not put a scroll view inside another scroll view of the same orientation; a horizontal one inside a vertical one (or the reverse) is fine. **Why:** Same-orientation nesting can produce an "unpredictable interface that's difficult to control". **Kind:** usability
- **HIG-scroll-views-05** Consider page-by-page scrolling where it suits the content, with a page typically the view's current height or width, optionally less a unit of overlap (a line of text, a row of glyphs, part of a picture). **Why:** People sometimes appreciate scrolling by a fixed amount per interaction; the overlap helps them keep context. **Kind:** usability
- **HIG-scroll-views-06** Scroll automatically only to help people find their place: when an operation selects content or puts the insertion point in a hidden area; when people start entering information at a location that is not visible; when the pointer passes the view's edge during a selection; and when people act on a selection they have scrolled away from. **Why:** People initiate almost all scrolling, but automatic scrolling helps when relevant content has gone out of view. **Kind:** usability
- **HIG-scroll-views-07** When scrolling automatically, move the content only as far as necessary (a partly visible selection need not be brought fully into view). **Why:** To help people retain context. **Kind:** usability
- **HIG-scroll-views-08** If zoom is supported, set sensible maximum and minimum scale values. **Why:** Extreme zoom, such as one character filling the screen, makes no sense in most situations. **Kind:** usability

### Scroll edge effects
- **HIG-scroll-views-09** Prefer the automatic scroll edge effect style; with custom bars add the effect manually if the top layer needs extra clarity; if you use the soft style, test thoroughly that controls stay legible in varied contexts. **Why:** The automatic style gives more opaque separation for top toolbars with many controls, for text outside Liquid Glass controls, and for pinned table headers. **Kind:** usability
- **HIG-scroll-views-10** Use a scroll edge effect only where a scroll view sits behind floating interface elements. **Why:** The effects are not decorative and do not block or darken like overlays; they exist to keep controls visually distinct. **Kind:** usability
- **HIG-scroll-views-11** Apply one scroll edge effect per view; in iPad split views each pane may have its own, kept consistent in height. **Why:** Consistent heights maintain alignment. **Kind:** aesthetic

### Platform considerations: iOS, iPadOS
- **HIG-scroll-views-12** Consider showing a page control when a scroll view is in page-by-page mode. **Why:** It shows how many pages or chunks of content exist and which one is visible. **Kind:** usability
- **HIG-scroll-views-13** When a page control accompanies a scroll view, do not show the scroll indicator on the same axis. **Why:** To avoid confusing people with redundant controls. **Kind:** usability

## Sheets (`sheets`)
Source: https://developer.apple.com/design/human-interface-guidelines/sheets

### Overview and anatomy
- **HIG-sheets-01** Use a sheet for a scoped task closely related to the current context, such as requesting specific information or a simple task completed before returning to the parent view. **Why:** That is what a sheet is for. **Kind:** expectation
- **HIG-sheets-02** On iOS and iPadOS a sheet may be modal (blocking the parent view until dismissed) or nonmodal (people use it to affect the parent view while it stays open). **Why:** System behaviour. **Kind:** system-behaviour
- **HIG-sheets-03** Use the standard sheet buttons for their standard meanings: Cancel (or Close) dismisses without saving and is common in most sheets; Done dismisses after completing the task or saving; Back moves to a previous step or parent view and is not meant to dismiss the sheet. **Why:** none stated. **Kind:** none **Evidence:** NG-18 agrees (a visible Cancel/Close is the norm); NG-09 narrower (an in-sheet Back button steps back rather than closing)

### Best practices
- **HIG-sheets-04** For complex or prolonged flows, consider alternatives to a sheet; on iOS and iPadOS a full-screen modal view suits videos, photos, camera views and multistep tasks such as document or photo editing. **Why:** The full-screen style works well for that content and those tasks. **Kind:** usability **Evidence:** NG-18 agrees (sheets suit short interactions)
- **HIG-sheets-05** Show only one sheet at a time from the main interface; if an action in a sheet leads to another sheet, close the first before showing the second (it can be shown again afterwards). **Why:** People expect closing a sheet to return them to the parent view; landing on another sheet can make them lose track of where they are. **Kind:** usability **Evidence:** NG-18 agrees (do not stack sheets)
- **HIG-sheets-06** Use a nonmodal view (on iOS and iPadOS, a nonmodal sheet) to present supplementary items that affect the main task in the parent view. **Why:** People get the information and actions they need while still interacting with the main content. **Kind:** usability
- **HIG-sheets-07** Always pair a Done button with a Cancel button or a Back button. **Why:** Done alone implies that finishing the task is the only way out, which can feel "restrictive or misleading". **Kind:** usability
- **HIG-sheets-08** Do not show Cancel, Done and Back all together. **Why:** none stated. **Kind:** none

### Platform considerations: iOS, iPadOS
- **HIG-sheets-09** In a single-view sheet, put Cancel on the leading edge of the top toolbar and Done, when present, on the trailing edge; in a multi-step sheet the placement can vary from step to step. **Why:** none stated. **Kind:** none
- **HIG-sheets-10** Expect resizable sheets to work by detents: a sheet expands when people scroll its contents or drag the grabber and rests at defined heights; the system defines large (fully expanded) and medium (about half of that), and custom detents are possible; large is supported automatically, adding medium allows both, and medium alone prevents full-height expansion. **Why:** System behaviour; detents were designed for iPhone. **Kind:** system-behaviour **Values:** medium detent is about half the fully expanded height
- **HIG-sheets-11** On iPhone, consider supporting the medium detent to disclose a sheet's content progressively; skip it when the content is more useful at full height. **Why:** The most relevant items are visible without resizing and more appear on scrolling or expanding (share sheet); full height gives room to create content (compose sheets). **Kind:** usability
- **HIG-sheets-12** Include a grabber in a resizable sheet. **Why:** It shows that the sheet can be dragged to resize, can be tapped to cycle through detents, and works with VoiceOver so people can resize the sheet without seeing the screen. **Kind:** accessibility **Evidence:** AX-10 agrees (tap alternative to the drag); NG-18 narrower (Apple treats the grabber as a resize cue, not the close control)
- **HIG-sheets-13** Support swiping to dismiss a sheet. **Why:** People expect to swipe vertically to dismiss a sheet "instead of tapping a dismiss button". **Kind:** expectation **Evidence:** NG-18 conflicts (NN/g reports swipe/handle dismissal is easy to miss and asks for a visible close button)
- **HIG-sheets-14** If a person starts to swipe away a sheet that has unsaved changes, present an action sheet so they can confirm. **Why:** It lets them confirm the action before changes are lost. **Kind:** usability
- **HIG-sheets-15** On iPadOS, prefer the page or form sheet presentation styles. **Why:** Each has a default size and centres the content over a dimmed background, giving a consistent experience. **Kind:** expectation

## Windows (`windows`)
Source: https://developer.apple.com/design/human-interface-guidelines/windows

### Overview
- **HIG-windows-01** Distinguish primary windows (main navigation and content) from auxiliary windows, which are dedicated to one task or area, do not allow navigation elsewhere in the app, and typically have a button to close them when the task is done. **Why:** none stated. **Kind:** none

### Best practices
- **HIG-windows-02** Make windows adapt fluidly to different sizes. **Why:** To support multitasking and multiwindow workflows. **Kind:** usability
- **HIG-windows-03** Open a new window only at the right moment, and not as default behaviour unless it suits the app. **Why:** A separate window helps people multitask or keep context (Mail's compose window), but too many create clutter and make the app more confusing to navigate. **Kind:** usability
- **HIG-windows-04** Consider offering an option to view content in a new window, for example a context-menu or File-menu command. **Why:** It gives people flexibility in how they view content. **Kind:** usability
- **HIG-windows-05** Do not create custom window frames or controls or imitate the system's. **Why:** People understand and recognise system windows; an imperfect imitation can make the app "feel broken". **Kind:** expectation
- **HIG-windows-06** Call them "windows" in user-facing content, not other terms such as "scene". **Why:** The system calls every app window a window, and other terms are likely to confuse people. **Kind:** expectation

### Platform considerations: iPadOS
- **HIG-windows-07** Expect iPad windows to present either full screen (switched through the app switcher) or windowed (freely resized, repositioned and layered, with size and placement remembered even after the app closes), according to the person's Multitasking & Gestures setting. **Why:** System behaviour. **Kind:** system-behaviour
- **HIG-windows-08** Keep toolbar items clear of the window controls: when the controls appear at the toolbar's leading edge, move leading-edge buttons inward. **Why:** Window controls shown in windowed mode can hide buttons placed directly on the leading edge. **Kind:** system-behaviour
- **HIG-windows-09** Consider letting people open content in a new window with a gesture (Notes expands an item with a pinch). **Why:** none stated. **Kind:** none
- **HIG-windows-10** To let people view a single file, you can present it without creating your own window, provided the app supports multiple windows. **Why:** Technical requirement. **Kind:** system-behaviour

## Color wells (`color-wells`)
Source: https://developer.apple.com/design/human-interface-guidelines/color-wells

### Best practices
- **HIG-color-wells-01** Consider using the system colour picker (shown when a colour well is tapped) rather than a custom one. **Why:** It gives a consistent, familiar experience across iOS, iPadOS and macOS and lets people save colours they can reach from any app. **Kind:** expectation

## Pickers (`pickers`)
Source: https://developer.apple.com/design/human-interface-guidelines/pickers

### Overview
- **HIG-pickers-01** Expect the values a picker shows, and their order, to depend on the device language (for date pickers, on the device location). **Why:** System behaviour. **Kind:** system-behaviour

### Best practices
- **HIG-pickers-02** Consider a picker for medium-to-long lists; for a fairly short list consider a pull-down button, and for a very large set a list or table. **Why:** A picker lets people scroll quickly through many items but adds too much visual weight for a short list; lists and tables adjust in height, and a table's index makes it "much faster to target a section". **Kind:** usability **Evidence:** FI-15 conflicts (for short lists Apple suggests a pull-down button, FI-15 says show the options); FI-15 agrees (a picker is acceptable for mid-length lists)
- **HIG-pickers-03** Use predictable, logically ordered values (such as countries in alphabetical order). **Why:** Many values are hidden before interaction; if people can predict them they can move through the items quickly. **Kind:** usability
- **HIG-pickers-04** Do not switch views to show a picker; show it in context, below or near the field being edited (typically at the bottom of a window or in a popover). **Why:** A picker works well when displayed in context. **Kind:** usability
- **HIG-pickers-05** Consider coarser minute intervals in a date picker; the interval must divide evenly into 60. **Why:** none stated. **Kind:** none **Values:** default 60 minute values (0 to 59); example quarter-hour interval (0, 15, 30, 45)

### Platform considerations: iOS, iPadOS
- **HIG-pickers-06** Choose among the system date picker styles and modes: styles are compact (a button that opens editable date and time content in a modal view), inline (wheels behind a button for time only; an inline calendar for dates and times), wheels (scrolling wheels that also accept entry from built-in or external keyboards) and automatic; modes are date, time, date and time, and countdown timer (hours and minutes up to 23 hours 59 minutes, unavailable in inline and compact styles). **Why:** Apple describes the date picker as "an efficient interface" for choosing a specific date or time by touch, keyboard or pointer; it cites no data. **Kind:** system-behaviour **Values:** countdown maximum 23 hours 59 minutes **Evidence:** FI-16 conflicts (Apple attaches no caution about wheels for distant dates); FI-16 narrower (the native wheels style also accepts keyboard entry)
- **HIG-pickers-07** Use the compact date picker style when space is constrained. **Why:** It shows only a button with the current value (in the app's accent colour) and opens a modal view with a familiar calendar-style editor and time picker where people can make several edits before tapping outside to confirm. **Kind:** usability

## Segmented controls (`segmented-controls`)
Source: https://developer.apple.com/design/human-interface-guidelines/segmented-controls

### Overview
- **HIG-segmented-controls-01** Expect a segmented control on iPhone and iPad to offer a single choice among two or more usually equal-width segments containing text or images (multiple selection is macOS only). **Why:** System behaviour. **Kind:** system-behaviour **Values:** two or more segments

### Best practices
- **HIG-segmented-controls-02** Use a segmented control for closely related choices that affect an object, state or view. **Why:** none stated. **Kind:** none
- **HIG-segmented-controls-03** Consider a segmented control when functions need to be grouped or their selection state shown clearly. **Why:** Unlike other button styles it keeps its grouping whatever the view size or placement, and the grouping shows at a glance which controls are selected. **Kind:** usability
- **HIG-segmented-controls-04** Keep one kind of behaviour per control: do not mix action segments into a selection-state control, or show selection state in a control that performs actions. **Why:** none stated. **Kind:** none
- **HIG-segmented-controls-05** Limit the number of segments: no more than about five to seven in a wide interface and no more than about five on iPhone. **Why:** Too many segments are "hard to parse and time-consuming to navigate". **Kind:** usability **Values:** about five to seven (wide interface); about five (iPhone) **Evidence:** FI-15 agrees (visible options for short option sets; Apple supplies the iPhone ceiling)
- **HIG-segmented-controls-06** In general keep segments the same size, and keep icon and title widths consistent as far as possible. **Why:** Equal-width segments make the control feel balanced. **Kind:** aesthetic

### Content
- **HIG-segmented-controls-07** Use either text or images in one segmented control, not a mix. **Why:** Mixing can produce a "disconnected and confusing interface". **Kind:** usability
- **HIG-segmented-controls-08** Give each segment content of similar size as far as possible. **Why:** Because segments are usually equal in width, it looks bad when content fills some and not others. **Kind:** aesthetic
- **HIG-segmented-controls-09** Label segments with nouns or noun phrases in title-style capitalisation; a control with text labels needs no introductory text. **Why:** none stated. **Kind:** none

### Platform considerations: iOS, iPadOS
- **HIG-segmented-controls-10** Consider a segmented control for switching between closely related subviews, and use a tab bar for completely separate sections of the app. **Why:** It is a quick way to switch between related subviews (Calendar's new event/new reminder switch). **Kind:** usability

## Sliders (`sliders`)
Source: https://developer.apple.com/design/human-interface-guidelines/sliders

### Best practices
- **HIG-sliders-01** Customise a slider's appearance (track colour, thumb image and tint, left and right icons) only if it adds value. **Why:** Customisation can blend the slider with the app's design and communicate intent, for example small and large image icons at the ends of an image-size slider. **Kind:** aesthetic
- **HIG-sliders-02** Use familiar slider directions: minimum on the leading side and maximum on the trailing side for horizontal sliders; minimum at the bottom and maximum at the top for vertical ones. **Why:** People expect the minimum and maximum sides to be consistent in all apps. **Kind:** expectation
- **HIG-sliders-03** Consider supplementing a slider with a corresponding text field and stepper, especially for a wide range of values. **Why:** People may appreciate seeing the exact value and being able to type a specific one; a stepper is a convenient way to move by whole values. **Kind:** usability **Evidence:** AX-10 agrees (non-drag alternative to a slider; Apple's stated reason is precision, not accessibility)

### Platform considerations: iOS, iPadOS
- **HIG-sliders-04** Do not use a slider for audio volume; use a volume view. **Why:** The volume view is customisable and includes both a volume-level slider and a control for changing the active audio output device. **Kind:** system-behaviour

## Steppers (`steppers`)
Source: https://developer.apple.com/design/human-interface-guidelines/steppers

### Best practices
- **HIG-steppers-01** Make it obvious which value a stepper changes (it sits beside a field showing the current value). **Why:** The stepper itself displays no value. **Kind:** usability
- **HIG-steppers-02** Consider pairing a stepper with a text field when large value changes are likely (for example number of copies when printing). **Why:** A stepper alone suits small changes needing a few taps; people appreciate a field for entering specific values when values vary widely. **Kind:** usability

## Text fields (`text-fields`)
Source: https://developer.apple.com/design/human-interface-guidelines/text-fields

### Best practices
- **HIG-text-fields-01** Use a text field for a small amount of information, such as a name or email address, and a text view for larger amounts. **Why:** none stated. **Kind:** none
- **HIG-text-fields-02** Show a hint (placeholder text) in a text field to communicate its purpose, and consider a separate label describing the field as well. **Why:** Placeholder text disappears when people start typing, so a separate label reminds them what the field is for. **Kind:** usability **Evidence:** FI-01 agrees (same failure mechanism; Apple makes the label optional, FI-01 requires it)
- **HIG-text-fields-03** Always use a secure text field when asking for sensitive data such as a password. **Why:** It hides private data. **Kind:** privacy-trust **Evidence:** FI-13 narrower (Apple says nothing about a show/hide control)
- **HIG-text-fields-04** As far as possible, size a text field to the amount of text expected. **Why:** The field's size helps people gauge how much information to give. **Kind:** usability
- **HIG-text-fields-05** Space multiple text fields evenly, with enough room between them. **Why:** So people can easily see which field belongs to which introductory label. **Kind:** usability
- **HIG-text-fields-06** Stack multiple text fields vertically when possible and use consistent widths (for example one width for first and last name, another for address and city). **Why:** It makes the layout more organised. **Kind:** aesthetic **Evidence:** FI-05 agrees (single column; Apple's reason is tidiness, not completion time)
- **HIG-text-fields-07** Make tabbing between fields move focus in a logical sequence. **Why:** People expect it; the system usually achieves this automatically. **Kind:** expectation
- **HIG-text-fields-08** Validate fields when it makes sense: alert people when input is not legitimate (for example non-digits in a digits-only field); validate an email address when people switch to another field, and a user name or password before they switch to another field. **Why:** Apple says the right moment depends on context but gives no reason for the two timings. **Kind:** none **Evidence:** FI-07 agrees (email validated on leaving the field); FI-07 conflicts (user name and password validated before leaving the field)
- **HIG-text-fields-09** Use a number formatter for numeric data, and do not assume how the value will be presented. **Why:** A formatter makes the field accept only numeric values and can display them in a set way (decimal places, percentage, currency); formatting varies significantly by locale. **Kind:** system-behaviour
- **HIG-text-fields-10** Set line-break behaviour to suit the field: by default the system clips text that overflows; alternatively wrap at character or word level, or truncate with an ellipsis at the beginning, middle or end. **Why:** System behaviour. **Kind:** system-behaviour
- **HIG-text-fields-11** Consider an expansion tooltip to show the full version of clipped or truncated text (it appears when the pointer rests over the field, so it applies only with a pointing device). **Why:** none stated. **Kind:** none
- **HIG-text-fields-12** Show the keyboard type appropriate to the content being entered. **Why:** Each keyboard type is designed for a different kind of input (such as numbers or URLs), and the right one streamlines data entry. **Kind:** usability **Evidence:** FI-06 agrees (match keyboard to field)

### Platform considerations: iOS, iPadOS
- **HIG-text-fields-13** Display a Clear button at the trailing end of a text field. **Why:** People can erase the field's contents with one tap instead of tapping Delete repeatedly. **Kind:** usability
- **HIG-text-fields-14** Use images and buttons in text fields for clarity and function: in general the leading end indicates the field's purpose and the trailing end offers extra features (such as bookmarking). **Why:** They add clarity and functionality. **Kind:** usability

## Toggles (`toggles`)
Source: https://developer.apple.com/design/human-interface-guidelines/toggles

### Best practices
- **HIG-toggles-01** Use a toggle for a choice between two opposing values that affect the state of content or a view; for other kinds of action (such as choosing from a list) use a different component. **Why:** A toggle always manages the state of something. **Kind:** expectation
- **HIG-toggles-02** Clearly identify the setting, view or content a toggle affects; for a button that behaves like a toggle, use an interface icon that conveys its purpose and change its appearance (typically the background) with the state. **Why:** Surrounding context usually tells people what they are turning on or off. **Kind:** usability
- **HIG-toggles-03** Make the visual difference between a toggle's states obvious (add or remove a colour fill, show or hide a background shape, change an inner detail such as a checkmark or dot), and do not rely on colour differences alone. **Why:** "not everyone can perceive the differences". **Kind:** accessibility **Evidence:** AX-05 agrees (colour not the only signal)

### Platform considerations: iOS, iPadOS
- **HIG-toggles-04** Use the switch style only in a list row, without a separate label. **Why:** The row's content supplies the context for the state the switch controls. **Kind:** usability
- **HIG-toggles-05** Change a switch's default colour only if necessary (for instance to the app's accent colour), and make sure it contrasts enough with the uncoloured state. **Why:** The default green works well in most cases; the on colour must contrast enough "to be perceptible". **Kind:** usability
- **HIG-toggles-06** Outside a list, use a button that behaves like a toggle rather than a switch (the Phone app's filter button gains a blue highlight when active). **Why:** none stated. **Kind:** none
- **HIG-toggles-07** Do not add a label explaining a toggle button's purpose. **Why:** The interface icon together with the alternative background appearances helps people understand what the button does. **Kind:** usability **Evidence:** NG-07 conflicts (Apple treats icon plus state as sufficient; NG-07's evidence, on navigation icons, finds icon-only controls understood less reliably)

## Virtual keyboards (`virtual-keyboards`)
Source: https://developer.apple.com/design/human-interface-guidelines/virtual-keyboards

### Overview
- **HIG-virtual-keyboards-01** Expect that a virtual keyboard can offer a key set optimised for the task (an email keyboard can include "@", a period or ".com"), does not support keyboard shortcuts, and can be replaced by a custom input view within an app or, on iOS and iPadOS, by an installed custom keyboard extension. **Why:** System behaviour. **Kind:** system-behaviour

### Best practices
- **HIG-virtual-keyboards-02** Choose a keyboard that matches the type of content being edited, and give the text input area a semantic meaning (content type). **Why:** A matching keyboard helps people enter the data; with a semantic meaning the system can supply a matching keyboard and may refine the corrections it offers. **Kind:** usability **Values:** keyboard types shown: ASCII capable, ASCII capable number pad, decimal pad, default, email address, name phone pad, number pad, numbers and punctuation, phone pad, Twitter, URL, web search **Evidence:** FI-06 agrees (match keyboard to field; Apple adds that content type tunes corrections)
- **HIG-virtual-keyboards-03** Consider customising the Return key type when it clarifies text entry (for example a search Return key when the app starts a search). **Why:** The experience is then consistent with other places where people start a search. **Kind:** expectation

### Custom input views
- **HIG-virtual-keyboards-04** Make sure a custom input view makes sense in the context of the app and that people understand its benefit. **Why:** Otherwise they may wonder why they cannot get the system keyboard back while in the app. **Kind:** usability
- **HIG-virtual-keyboards-05** Play the standard keyboard sound as people type in a custom input view. **Why:** The sound is familiar feedback from the system keyboard, so people are likely to expect it; they can turn keyboard sounds off in Settings. **Kind:** expectation

### Custom keyboards
- **HIG-virtual-keyboards-06** Expect a custom keyboard, once chosen in Settings, to be usable in any app except in secure text fields and phone number fields; people can install several and switch at any time. **Why:** System behaviour; no reason given for the exclusions. **Kind:** system-behaviour
- **HIG-virtual-keyboards-07** Build a custom keyboard only to offer unique functionality systemwide (a novel input method, or a language the system lacks); for in-app use only, build a custom input view. **Why:** none stated. **Kind:** none
- **HIG-virtual-keyboards-08** Provide an obvious, easy way to switch between keyboards. **Why:** People know the standard keyboard's Globe key switches keyboards quickly and expect something as intuitive. **Kind:** expectation
- **HIG-virtual-keyboards-09** Do not duplicate system keyboard features such as the Emoji/Globe and Dictation keys. **Why:** On some devices those keys appear automatically beneath the keyboard, beyond the app's control, so repeating them is likely to confuse. **Kind:** usability
- **HIG-virtual-keyboards-10** Consider a keyboard tutorial in the containing app (choosing, activating, using and switching away from the keyboard), and keep help content out of the keyboard itself. **Why:** People are used to the standard keyboard, and learning a new one takes time. **Kind:** usability

### Platform considerations: iOS, iPadOS
- **HIG-virtual-keyboards-11** Use the keyboard layout guide. **Why:** It makes the keyboard feel like an integrated part of the interface and helps keep important parts of the interface visible while the keyboard is on screen. **Kind:** usability
- **HIG-virtual-keyboards-12** Make any custom controls placed above the keyboard (an input accessory view) relevant to the current task. **Why:** Such controls exist to offer app-specific functionality related to the data people are working with. **Kind:** usability
- **HIG-virtual-keyboards-13** Apply Liquid Glass to the view holding those controls if other views in the app use it or the view looks out of place above the keyboard; a standard toolbar adopts it automatically. **Why:** To maintain consistency. **Kind:** aesthetic
- **HIG-virtual-keyboards-14** Use the keyboard layout guide and standard padding for controls above the keyboard. **Why:** So the system positions the controls as expected within the view. **Kind:** system-behaviour

## Activity rings (`activity-rings`)
Source: https://developer.apple.com/design/human-interface-guidelines/activity-rings

### Overview and iOS platform considerations
- **HIG-activity-rings-01** Expect the iOS Activity ring element to show all three rings (Move, Exercise, Stand) when an Apple Watch is paired and only the Move ring otherwise, an approximation based on steps and workout information from other apps; activity history can therefore mix both styles. **Why:** System behaviour. **Kind:** system-behaviour

### Best practices
- **HIG-activity-rings-02** Display Activity rings when they are relevant to the app's purpose, for example on a workout metrics or summary screen. **Why:** In a health or fitness app, especially one that contributes to HealthKit, people generally expect to find them. **Kind:** expectation
- **HIG-activity-rings-03** Use Activity rings only for Move, Exercise and Stand information: do not replicate or modify them for other purposes, never show other data in them, and never show Move, Exercise and Stand progress in another ring-like element. **Why:** The rings are designed to represent progress in those specific areas consistently. **Kind:** expectation
- **HIG-activity-rings-04** Show progress for one person only, and make clear whose it is with a label, photo or avatar. **Why:** none stated. **Kind:** none
- **HIG-activity-rings-05** Keep the rings' appearance identical everywhere: never change their colours (no filters or opacity changes); always use a black background; prefer enclosing rings and background in a circle by adjusting the enclosing view's corner radius rather than a circular mask; keep black visible around the outermost ring (add a thin black stroke if needed, no gradient, shadow or other effect); scale the rings so they do not look disconnected; and adapt the surrounding interface to the rings, never the reverse. **Why:** To provide a consistent experience. **Kind:** aesthetic
- **HIG-activity-rings-06** Display a label or value directly tied to a ring (the names Move, Exercise, Stand, or current and goal values) in that ring's matching colour. **Why:** none stated. **Kind:** none **Values:** Apple specifies the three colours as RGB values in a table; the values were not present in the downloaded text and are not reproduced here
- **HIG-activity-rings-07** Keep an outer margin around the ring element no smaller than the distance between rings, and never let other elements crop, obstruct or encroach on the margin or the rings. **Why:** none stated. **Kind:** none **Values:** minimum outer margin equal to the distance between rings
- **HIG-activity-rings-08** Differentiate any other ring-like elements from Activity rings using padding, lines or labels, and optionally colour and scale. **Why:** Mixing ring styles can make the interface visually confusing. **Kind:** usability
- **HIG-activity-rings-09** Do not send notifications that repeat what the Activity app already sends, and do not show an Activity ring element in notifications; reference Activity progress only in a way unique to the app. **Why:** The system already delivers Move, Exercise and Stand updates, so redundant ones are confusing. **Kind:** usability
- **HIG-activity-rings-10** Do not use Activity rings as decoration; never place them in labels or background graphics. **Why:** The rings give people information; they are not embellishment. **Kind:** expectation
- **HIG-activity-rings-11** Do not use Activity rings for branding; never put them in the app icon or marketing materials. **Why:** none stated beyond restricting the rings strictly to showing Activity progress. **Kind:** business-policy

## Gauges (`gauges`)
Source: https://developer.apple.com/design/human-interface-guidelines/gauges

### Anatomy
- **HIG-gauges-01** Choose among the system gauge forms: a circular or linear path with either a standard indicator marking the current value or a capacity-style fill that stops at it; the accessory variant, which resembles watchOS complications, suits iOS Lock Screen widgets. **Why:** System behaviour; a gauge shows a value within a range and can add context about the range. **Kind:** system-behaviour

### Best practices
- **HIG-gauges-02** Write succinct labels for the current value and both ends of the range. **Why:** Not every gauge style shows all labels, but VoiceOver reads the visible ones so people can understand the gauge without seeing the screen. **Kind:** accessibility
- **HIG-gauges-03** Consider filling the gauge's path with a gradient (for example red to blue for hot to cold). **Why:** It helps communicate the gauge's purpose. **Kind:** usability

## Progress indicators (`progress-indicators`)
Source: https://developer.apple.com/design/human-interface-guidelines/progress-indicators

### Overview
- **HIG-progress-indicators-01** Show a progress indicator while the app loads content or performs a lengthy operation, and only for as long as the operation runs. **Why:** It tells people the app has not stalled, and some indicators let them estimate the wait. **Kind:** usability **Evidence:** PF-08 agrees (show progress during waits)
- **HIG-progress-indicators-02** Use the system forms: determinate indicators (for tasks of well-defined duration) fill a track, leading to trailing for bars and clockwise for circles; indeterminate indicators (activity indicators, for unquantifiable tasks) show a spinning image. **Why:** System behaviour. **Kind:** system-behaviour

### Best practices
- **HIG-progress-indicators-03** Use a determinate progress indicator whenever possible. **Why:** An indeterminate one shows only that something is happening; a determinate one helps people decide whether to do something else meanwhile, restart later, or abandon the task. **Kind:** usability **Evidence:** PF-08 agrees (percent-done indicators preferred); PF-11 agrees (bounded waits)
- **HIG-progress-indicators-04** Report advancement as accurately as possible, and consider evening out its pace. **Why:** A steady pace helps people feel confident about the time needed; a bar that reaches 90 percent in five seconds and takes 5 minutes for the last 10 percent makes people wonder whether the app is still working and "can even feel deceptive". **Kind:** usability **Values:** example: 90 percent in five seconds, last 10 percent in 5 minutes **Evidence:** PF-09 agrees (never stall near the end); PF-09 conflicts (Apple asks for accuracy and an even pace; PF-09 recommends an accelerating mapping)
- **HIG-progress-indicators-05** Keep progress indicators moving. **Why:** People tend to associate a stationary indicator with a stalled process or frozen app. **Kind:** usability **Evidence:** PF-09 agrees (pauses make a wait feel longer)
- **HIG-progress-indicators-06** If a process does stall, give feedback that explains the problem and what people can do about it. **Why:** So people understand the problem and their options. **Kind:** usability
- **HIG-progress-indicators-07** When an indeterminate process reaches a point where its duration can be determined, switch the progress bar to determinate. **Why:** "People generally prefer a determinate progress indicator" because it helps them gauge what is happening and how long it will take. **Kind:** usability **Evidence:** PF-08 agrees (preference; Apple cites no data)
- **HIG-progress-indicators-08** Do not switch from the circular style to the bar style. **Why:** Spinners and bars differ in shape and size, so switching between them can disrupt the interface and confuse people. **Kind:** usability
- **HIG-progress-indicators-09** If helpful, show an accurate, succinct description giving context for the task, and avoid vague terms such as "loading" or "authenticating". **Why:** Vague terms "seldom add value". **Kind:** usability **Evidence:** PF-11 agrees (explain the wait; Apple adds that generic wording does not count)
- **HIG-progress-indicators-10** Show progress indicators in a consistent location. **Why:** People can then reliably find an operation's status across platforms and within or between apps. **Kind:** usability
- **HIG-progress-indicators-11** Where feasible, let people halt processing: a Cancel button when interruption has no negative side effects, plus a Pause button when it might (such as losing the downloaded part of a file). **Why:** none stated. **Kind:** none
- **HIG-progress-indicators-12** When cancelling would lose progress, show an alert offering to confirm the cancellation or resume the process. **Why:** none stated beyond letting people know about the negative consequence. **Kind:** none

### Platform considerations: iOS, iPadOS (refresh content controls)
- **HIG-progress-indicators-13** Expect a refresh control to be a specialised activity indicator that is hidden by default and appears when people drag down the view (typically a table) they want to reload. **Why:** System behaviour; it lets people reload immediately without waiting for the next automatic update. **Kind:** system-behaviour
- **HIG-progress-indicators-14** Update content automatically and regularly; do not make people start every refresh. **Why:** People appreciate an immediate manual refresh but also expect periodic automatic ones. **Kind:** expectation **Evidence:** NG-08 agrees (the hidden pull gesture is not the only route to fresh content)
- **HIG-progress-indicators-15** Give a refresh control a short title only if it adds value; do not use it to explain how to refresh, but to say something useful about the content (such as when it was last updated). **Why:** In most cases a title is unnecessary because the control's animation already shows that content is loading. **Kind:** usability

## Status bars (`status-bars`)
Source: https://developer.apple.com/design/human-interface-guidelines/status-bars

### Best practices
- **HIG-status-bars-01** Obscure content that passes under the status bar, preferably with a scroll edge effect that puts a blurred view behind it; keep the bar readable and do not imply that content behind it is interactive. **Why:** The status bar's background is transparent by default, which can make its information hard to see, and people may try and fail to use controls visible behind it. **Kind:** usability
- **HIG-status-bars-02** Consider hiding the status bar temporarily while showing full-screen media. **Why:** The bar can distract people who are attending to media; hiding it is more immersive. **Kind:** usability
- **HIG-status-bars-03** Do not hide the status bar permanently. **Why:** Without it, people must leave the app to check the time or whether they have a Wi-Fi connection. **Kind:** usability
- **HIG-status-bars-04** Let people bring back a hidden status bar with a simple, discoverable gesture (Photos uses a single tap). **Why:** none stated. **Kind:** none **Evidence:** NG-08 narrower (Apple's example relies on a tap with no visible signifier)

## Cross-check against the evidence base

### Conflicts and tensions
- **HIG-sheets-13 vs NG-18.** Apple says people expect to dismiss a sheet by swiping vertically "instead of tapping a dismiss button" and requires swipe-to-dismiss; NG-18 (NN/g) reports that drag-handle and swipe dismissal are easy to miss and calls for a visible close button on every sheet. The two can coexist (Apple also describes Cancel/Close as common in most sheets, HIG-sheets-03), but Apple treats the swipe as the expected route and does not require a close button. Apple cites no data for the expectation.
- **HIG-sheets-03 vs NG-09 / NG-18.** Apple says a Back button inside a sheet moves to the previous step and is not intended to dismiss the sheet. NG-09 and NG-18 say Back should close a sheet. These are different controls (an in-sheet Back button versus the browser or Android system Back), so the NG entries should state that scope; on iOS there is no system Back and Apple's dismissal routes are Cancel/Close, Done and the swipe.
- **HIG-pickers-02 vs FI-15.** For "fairly short" lists Apple suggests a pull-down button, which hides the options behind a tap; FI-15 says very short lists (2-4) should show all options. Apple's stated reason is the picker's visual weight, not selection speed. Apple gives no item counts for "short", "medium-to-long" or "very large", and for very large sets recommends a list or table with an index rather than FI-15's type-ahead field.
- **HIG-pickers-06 vs FI-16.** Apple calls the date picker "an efficient interface" for selecting a date or time and gives no caution about wheels for dates far from today; FI-16's mobile experiment found a scroll-wheel spinner the slowest control. Apple cites no data. Apple also adds a fact relevant to FI-16's boundary conditions: the native wheels style accepts typed entry from built-in or external keyboards, and the compact style opens a calendar-style editor.
- **HIG-text-fields-08 vs FI-07.** Apple agrees with FI-07 for email (validate when the person moves to another field) but says user-name and password validation "needs to happen before people switch to another field", that is, while the person is still in the field. FI-07 says never validate while the user is still typing. Apple gives no reason or data for either timing.
- **HIG-progress-indicators-04 vs PF-09.** Apple asks for progress to be reported as accurately as possible with an evened-out pace, and says a bar that races then crawls "can even feel deceptive". PF-09 recommends an accelerating (ease-in) mapping for estimated progress. They agree on not stalling near the end; they differ on deliberately shaping the curve. PF-09's own boundary note about trust costs is the point Apple makes.
- **HIG-toggles-07 vs NG-07.** Apple says not to add a visible label to an icon toggle button outside a list, on the grounds that the icon plus its changing background is enough. NG-07's evidence (on navigation icons) is that icon-only controls are understood less reliably, especially at first use. NG-07's scope is navigation icons, so this is a tension rather than a direct contradiction; Apple cites no data.
- **HIG-search-fields-14/15 vs NG-14.** NG-14 advises an open search field rather than an icon. Apple accepts either an expanded field or a toolbar button in a bottom toolbar "depending on how much space is available", a button in a top toolbar, and a search tab. Apple's button-appearance tab and toolbar buttons do open a focused field with the keyboard (consistent with NG-14's fallback condition).
- **HIG-tab-bars-11 and -13 vs NG-03 / TT-15.** NG-03's design implication says the bar stays visible while navigating within a section, and TT-15 describes tab bars at the bottom as iOS convention. Apple now (a) lets an iPhone tab bar with an attached accessory minimise when the person scrolls down, and (b) places the iPad tab bar near the top of the screen. "Bottom" holds for iPhone only.

### Sharpened points and new specific values
- **NG-03 (tab count).** Apple still gives no tab count for iPhone ("generally easier to navigate among fewer tabs", HIG-tab-bars-03). The one number on the page is for user-customisable tab bars on iPadOS: a default list of "five or fewer", with the stated reason of continuity between compact and regular view sizes (HIG-tab-bars-15). That is a layout-continuity reason, not a cognitive one, which matches NG-03's reading.
- **NG-03 / NG-01 (overflow).** Apple's stated reason for avoiding the More tab is that it makes hidden tabs harder to reach and notice (HIG-tab-bars-04); Apple also says never to hide or disable tabs whose content is unavailable (HIG-tab-bars-05) and not to hide a sidebar by default (HIG-sidebars-07).
- **NG-07 (labels).** Apple adds "single words whenever possible" for tab labels (HIG-tab-bars-06).
- **NG-18 (sheets).** New values and specifics: the medium detent is "about half" of the fully expanded height (HIG-sheets-10); only one sheet at a time, with the stated reason that people expect closing a sheet to return to the parent view (HIG-sheets-05); a swipe-dismiss with unsaved changes should raise a confirmation action sheet (HIG-sheets-14); Done must be paired with Cancel or Back (HIG-sheets-07); popovers should become sheets or full-screen modals in compact widths (HIG-popovers-14).
- **AX-10 (drag alternatives).** Apple states an accessibility reason for the sheet grabber: it can be tapped to cycle detents and works with VoiceOver (HIG-sheets-12). Page controls accept taps as well as scrubbing (HIG-page-controls-09), and sliders may be paired with a text field and stepper (HIG-sliders-03, reason given is precision).
- **NG-11 (carousels and page dots).** Apple's limit for a page control is about 10: "More than about 10 dots are hard to count at a glance", with a grid suggested above 10 peer pages (HIG-page-controls-04). This is looser than NG-11's "about 3-4 swipes". Apple also limits a page control to two indicator images (HIG-page-controls-07) and says not to show a scroll indicator on the same axis as a page control (HIG-scroll-views-13).
- **NG-12 (scrolling).** Apple recommends partial content at the view edge as the cue that more exists, matching NG-12's design implication and NG-11's "partly visible next item" (HIG-scroll-views-03).
- **FI-01 (labels).** Apple names the same mechanism as FI-01 (placeholder text disappears on typing) but makes the separate label optional ("can also be useful") rather than required (HIG-text-fields-02). On iOS a switch in a list row is to have no separate label because the row supplies it (HIG-toggles-04).
- **FI-05 (single column).** Apple says to stack text fields vertically when possible, for a "more organized layout"; it makes no speed or error claim (HIG-text-fields-06).
- **FI-06 (keyboards).** FI-06's verification note says the HIG text-fields page could not be read; it can now be cited. Apple says to show the keyboard type that matches the content to "streamline data entry" (HIG-text-fields-12), lists twelve keyboard types, and adds that giving the field a semantic content type lets the system refine the corrections it offers (HIG-virtual-keyboards-02). Apple says nothing on these pages about disabling autocorrect or autocapitalisation.
- **FI-13 (passwords).** Apple's only guidance is to always use a secure (masked) field for sensitive data (HIG-text-fields-03); there is no mention of a show/hide control. Custom keyboards cannot be used in secure text fields or phone number fields (HIG-virtual-keyboards-06).
- **FI-15 (option counts).** Apple's segment limits: no more than about five to seven segments in a wide interface and about five on iPhone (HIG-segmented-controls-05).
- **FI-16 (date pickers).** Values: default minute list has 60 values (0 to 59) and a custom interval must divide evenly into 60; countdown mode tops out at 23 hours 59 minutes and is unavailable in inline and compact styles (HIG-pickers-05, -06).
- **PF-08 / PF-11 (waits).** Apple gives decision-oriented reasons for determinate indicators (do something else, restart later, abandon), tells designers to avoid vague status words such as "loading" or "authenticating", to offer Cancel and, where interruption loses work, Pause, and never to switch from a spinner to a bar (HIG-progress-indicators-03, -08, -09, -11). Apple gives no time thresholds for when to show an indicator.
- **PF-14 (animation).** Apple agrees for popover resizing (animate so it does not look like a new popover, HIG-popovers-11) and supplies a counter-case: do not animate page transitions during fast scrubbing, because it causes lag and flashes (HIG-page-controls-10).
- **PF-15 (key feedback).** Apple's guidance on these pages concerns sound, not haptics: custom input views should play the standard keyboard click because people expect it (HIG-virtual-keyboards-05). It neither supports nor contradicts PF-15.
- **AX-05 (colour).** Apple states the reason in its own words for toggles: do not rely on colour alone because "not everyone can perceive the differences" (HIG-toggles-03); a recoloured switch must still contrast with its off state (HIG-toggles-05); page-control indicators should not be custom-coloured because that can reduce current-page contrast (HIG-page-controls-08).
- **AX-06 (text scaling).** Apple notes that an alert can start to scroll at large text sizes and asks for short titles and messages to minimise that (HIG-alerts-21); alert titles should not wrap past two lines and action-sheet titles should fit one line (HIG-alerts-08, HIG-action-sheets-03).
- **NG-08 (unsignified gestures).** Apple relies on gestures without visible signifiers in several places: swipe to dismiss sheets (HIG-sheets-13), a tap to restore a hidden status bar (HIG-status-bars-04), an edge swipe to hide the iPad sidebar (HIG-sidebars-06), and pull-to-refresh, whose title Apple says must not explain how to refresh (HIG-progress-indicators-15). In the refresh case Apple also requires automatic updates, so the gesture is not the only route (HIG-progress-indicators-14).
- **TT-11 / TT-15 (reach).** Apple's stated reason for bottom search placement is that it keeps search "easy to reach" (HIG-search-fields-15). This is a reach rationale with no data and no comparison of bottom against top placement, so it does not change TT-15's grade.
- **Other new values with no matching entry.** Alerts: up to three buttons; button titles of one or two words. Sidebars: no more than two levels of hierarchy. Activity rings: outer margin at least the distance between rings.

### Empirical claims Apple makes about people's behaviour, with no data cited
Apple cites no study, sample or measurement for any of the following.
- It is generally easier to navigate among fewer tabs; hiding the tab bar makes people forget which area they are in; a More tab makes hidden tabs harder to reach and notice (tab-bars). The first is the kind of "fewer options is easier" assertion that NG-04 warns should not be justified by Hick's law; Apple does not invoke Hick's law, and offers nothing else.
- Buttons at the top of an action sheet tend to be the most noticeable; more buttons take more time and effort to choose among; a scrolling action sheet is hard to scroll without accidental taps (action-sheets).
- People are used to action sheets following an action and expect menus only when they choose to reveal them (action-sheets).
- People do not appreciate informational, non-actionable alerts; "OK" is ambiguous in confirmation alerts; people press Return to dismiss alerts without reading (alerts).
- More than about 10 page dots are hard to count at a glance; several different indicator images force memorisation (page-controls).
- People can miss a popover or close it by accident; multiple popovers cause confusion (popovers).
- Most people immediately try scrolling a view to find out whether there is more content (scroll-views). This is consistent with NG-12 but is stated without evidence.
- People expect to swipe vertically to dismiss a sheet instead of tapping a button; when a sheet closes onto another sheet people lose track of where they are (sheets).
- A date picker is an efficient way to select a date or time; a table index makes targeting a section much faster; predictable ordering lets people move through picker values quickly (pickers).
- Too many segments are hard to parse and time-consuming to navigate (segmented-controls).
- People expect the minimum and maximum ends of sliders to be consistent across apps (sliders).
- The size of a text field helps people gauge how much to enter (text-fields).
- Searching as people type feels more responsive; suggestions help people search faster; bottom placement makes search easy to reach (search-fields).
- People generally prefer determinate progress indicators; people associate a stationary indicator with a stalled process or frozen app; uneven progress can feel deceptive (progress-indicators). The first matches PF-08's finding for percent-done indicators, but Apple does not cite it.
- People expect periodic automatic refreshes (progress-indicators).
- People are used to the standard keyboard and are likely to expect its click sound in custom input views; learning a new keyboard takes time (virtual-keyboards).
- A status bar can distract people who are watching full-screen media; people try to use controls they can see behind a transparent status bar (status-bars).

## Skipped

Whole pages skipped (nothing for iPhone or iPad):
- `path-controls`: macOS only; Apple states it is not supported in iOS or iPadOS.
- `token-fields`: macOS only; not supported in iOS or iPadOS (search tokens on iOS are covered under `search-fields`).
- `panels`: macOS only; not supported in iOS or iPadOS (Apple points other platforms to modal views).
- `combo-boxes`: macOS only; not supported in iOS or iPadOS.
- `digit-entry-views`: tvOS only; not supported in iOS or iPadOS.
- `image-wells`: macOS only; not supported in iOS or iPadOS.
- `rating-indicators`: macOS only; not supported in iOS or iPadOS.

Sections skipped within covered pages:
- `search-fields`: tvOS and watchOS sections; Mac-specific parts of the shared iPadOS/macOS section.
- `sidebars`: macOS and visionOS sections; the macOS accent-colour detail in the icon-colour guideline; the visionOS remark in the hide-sidebar guideline.
- `tab-bars`: tvOS and visionOS sections (including the tvOS bar dimensions).
- `action-sheets`: watchOS section (including the button-style table and the four-button limit, which appear under the watchOS heading).
- `alerts`: macOS and visionOS sections; macOS-only content elements (icon, accessory view, suppression checkbox, Help button); the tvOS row of the cancel-shortcut table.
- `page-controls`: tvOS, visionOS and watchOS sections.
- `popovers`: macOS section (detachable popovers).
- `scroll-views`: macOS, tvOS, visionOS (including Look to Scroll) and watchOS sections.
- `sheets`: macOS, visionOS and watchOS sections; macOS and visionOS alternatives named inside the general best practices.
- `windows`: macOS and visionOS sections (window anatomy and states, volumes). The page is not supported on iOS; the entries apply to iPadOS only.
- `color-wells`: macOS section.
- `pickers`: macOS, tvOS and watchOS sections.
- `segmented-controls`: macOS, tvOS and visionOS sections; macOS examples of multiple selection and momentary segments.
- `sliders`: macOS, visionOS and watchOS sections (tick marks, circular sliders, live feedback).
- `steppers`: macOS section (Shift-click).
- `text-fields`: macOS and watchOS sections; the best-practice item on minimising text entry, which Apple addresses to tvOS and watchOS apps only.
- `toggles`: macOS section (switches, checkboxes, radio buttons).
- `virtual-keyboards`: tvOS, visionOS and watchOS sections.
- `gauges`: macOS section (level indicators).
- `progress-indicators`: macOS and watchOS sections.
