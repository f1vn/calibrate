# Apple HIG: Patterns

Paraphrased extraction of every iPhone- and iPad-relevant guideline, with Apple's stated reason, from 25 "Patterns" pages of Apple's Human Interface Guidelines as downloaded on 2026-12-18; Apple cites no research data on any of these pages, so every "Why" below is Apple's assertion.

## Charting data (`charting-data`)
Source: https://developer.apple.com/design/human-interface-guidelines/charting-data

### Overview
- **HIG-charting-data-01** Use a chart only when you need to convey something about the data or help people analyse it; when you simply need to supply data, consider a list or table people can scroll, search and sort. **Why:** Charts communicate complex information efficiently without making people read and interpret a lot of text, but not every dataset needs one. **Kind:** usability

### Best practices
- **HIG-charting-data-02** Use a chart to highlight the important information in a dataset and make clear what people can learn from it. **Why:** Charts are visually prominent and so tend to attract attention. **Kind:** usability
- **HIG-charting-data-03** Keep each chart simple and let people decide when to see more detail, for example by revealing levels of detail or subsets of data gradually. **Why:** Too much data makes a chart visually overwhelming and hard to use, and hides the relationships you want to show. **Kind:** usability
- **HIG-charting-data-04** To teach an interactive chart, consider offering several versions of it, each adding functionality to the previous one. **Why:** It helps people learn how to use the chart. **Kind:** usability
- **HIG-charting-data-05** Make every chart accessible by providing accessibility labels that describe its values and components and accessibility elements that let people interact with it. **Why:** A chart communicates visually, so the visual descriptions alone are not enough. **Kind:** accessibility **Evidence:** AX-04 narrower/broader (accessible names extended from icon controls to chart values and components)

### Designing effective charts
- **HIG-charting-data-06** Prefer common chart types such as bar and line charts. **Why:** People tend to know these types already, so they are more likely to know how to read the chart. **Kind:** expectation
- **HIG-charting-data-07** If a chart presents data in a novel way, help people learn to interpret it (Apple's example: Activity animates each ring separately to show which metric it maps to). **Why:** People cannot rely on prior familiarity with a novel chart. **Kind:** usability
- **HIG-charting-data-08** Look at the data at macro, mid and individual-point levels to find summaries (totals, averages), useful subsets and notable values worth displaying. **Why:** Information that lets people view the chart from several perspectives can encourage them to engage with it. **Kind:** usability
- **HIG-charting-data-09** Add descriptive text (titles, subtitles, annotations, or a brief headline or summary) to the chart. **Why:** Text emphasises the most important information, can point out actionable takeaways, and lets people "grasp essential information at a glance". **Kind:** usability
- **HIG-charting-data-10** Do not treat a descriptive headline or summary as a replacement for accessibility labels. **Why:** A headline can make a chart more accessible but does not do the job of the labels. **Kind:** accessibility
- **HIG-charting-data-11** Size a chart to fit its functionality, topic and level of detail: large enough to read details and descriptive text comfortably and roomy enough for the interactions it supports. **Why:** People must always be able to read labels and annotations easily and need room to change scope or explore. **Kind:** usability
- **HIG-charting-data-12** Use a small chart when you want glanceable information about one item or a snapshot/preview of a larger chart shown elsewhere. **Why:** none stated **Kind:** none
- **HIG-charting-data-13** Keep charts that serve a similar purpose consistent in type and style, and deviate only to signal meaningful differences. **Why:** Different styles imply the charts are unrelated, and consistency lets people apply what they learned from one chart to another. **Kind:** usability
- **HIG-charting-data-14** When several charts show the same dataset, keep one chart type and consistent colours, annotations, layouts and descriptive text across them. **Why:** Consistency signals that the dataset has not changed and strengthens the link between, for example, a small chart and its expanded version. **Kind:** usability

## Collaboration and sharing (`collaboration-and-sharing`)
Source: https://developer.apple.com/design/human-interface-guidelines/collaboration-and-sharing

### Overview
- **HIG-collaboration-and-sharing-01** Use the system sharing interfaces and Messages integration to let people share and collaborate, whichever backend you use (CloudKit, iCloud Drive or custom). **Why:** They give people consistent, convenient ways to share, such as the familiar share sheet. **Kind:** expectation
- **HIG-collaboration-and-sharing-02** If you use a custom collaboration infrastructure, support universal links. **Why:** The system features require them when the infrastructure is custom. **Kind:** system-behaviour

### Best practices
- **HIG-collaboration-and-sharing-03** Put the Share button somewhere convenient, such as a toolbar. **Why:** It makes starting to share or collaborate easy. **Kind:** usability
- **HIG-collaboration-and-sharing-04** Where needed, customise the share sheet or sharing popover to offer the kinds of file sharing your app supports, including "send copy". **Why:** The share sheet handles multiple items, so it detects a file passed alongside the collaboration object and offers "send copy" automatically; iCloud Drive supports it by default and custom solutions need a file or plain-text representation in the collaboration object. **Kind:** system-behaviour **Values:** share sheet collaboration options from iOS 16; sharing popover from iPadOS 16
- **HIG-collaboration-and-sharing-05** Write short phrases that summarise the sharing permissions you support (for example who can edit). **Why:** The system places your summary on the button that opens the sharing options. **Kind:** system-behaviour
- **HIG-collaboration-and-sharing-06** Offer a simple set of sharing options, keep custom choices to a minimum and group them. **Why:** It streamlines collaboration setup and lets people understand the choices "at a glance". **Kind:** usability
- **HIG-collaboration-and-sharing-07** Show the Collaboration button prominently as soon as collaboration starts, next to the Share button. **Why:** The button reminds people the content is shared and shows who is sharing it; it usually appears after people use the share sheet, so beside Share is a natural place. **Kind:** usability
- **HIG-collaboration-and-sharing-08** Add custom actions to the collaboration popover only if needed, limited to the most essential items. **Why:** Too much information overwhelms people. **Kind:** usability **Values:** the popover has three sections (collaborators and communication buttons; your custom items; a manage-file button)
- **HIG-collaboration-and-sharing-09** If it suits your app, customise the title of the collaboration-management button (default "Manage Shared File"), and build your own management view unless you use CloudKit sharing. **Why:** With CloudKit sharing the system supplies the management view; otherwise it does not. **Kind:** system-behaviour
- **HIG-collaboration-and-sharing-10** Consider posting collaboration event notifications (content changes, membership changes, mentions) in Messages, with a universal link to the relevant view. **Why:** none stated **Kind:** none

## Drag and drop (`drag-and-drop`)
Source: https://developer.apple.com/design/human-interface-guidelines/drag-and-drop

### Overview
- **HIG-drag-and-drop-01** Treat a drop within the same container as a move and a drop into a different container as a copy; a drag between apps always copies. **Why:** This is the system's general rule. **Kind:** system-behaviour

### Best practices
- **HIG-drag-and-drop-02** Support drag and drop throughout the app as far as possible. **Why:** Most people know drag and drop and "often try it everywhere"; system text fields and text views support it automatically. **Kind:** expectation
- **HIG-drag-and-drop-03** Offer other ways to achieve whatever drag and drop does, such as menu commands to copy and move. **Why:** Dragging is sometimes inconvenient or impossible for people. **Kind:** accessibility **Evidence:** AX-10 agrees (non-drag alternative)
- **HIG-drag-and-drop-04** In iOS and iPadOS, use the accessibility APIs to identify drag sources and drop destinations. **Why:** It lets people drag and drop with assistive technologies. **Kind:** accessibility **Evidence:** AX-10 agrees (expose the action to assistive tech)
- **HIG-drag-and-drop-05** Decide deliberately whether an in-app drag moves or copies, and before departing from the defaults choose the behaviour most people expect. **Why:** Prefer the option "least likely to result in frustration or data loss". **Kind:** expectation
- **HIG-drag-and-drop-06** Support dragging several items at once where it makes sense. **Why:** People value dragging a group rather than each item separately. **Kind:** usability
- **HIG-drag-and-drop-07** Prefer to let people undo a drag and drop. **Why:** People sometimes drop content in the wrong place by accident and want to get back to the previous state. **Kind:** usability
- **HIG-drag-and-drop-08** Consider asking for confirmation before completing a drop that cannot be undone. **Why:** It can help people avoid mistakes. **Kind:** usability
- **HIG-drag-and-drop-09** Where undo is impossible, consider providing another way to reverse the result (Apple's example: cancelling a photo share after the drop). **Why:** none stated **Kind:** none
- **HIG-drag-and-drop-10** Consider offering dragged content in several representations ordered from highest to lowest fidelity. **Why:** The destination can then take the best version it is able to accept. **Kind:** system-behaviour
- **HIG-drag-and-drop-11** Consider supporting spring loading, where dragging content over a button or segmented control activates it. **Why:** It is a convenient way to act on dragged content; on iPad these controls can activate when content is held hovering over them. **Kind:** usability

### Providing feedback
- **HIG-drag-and-drop-12** Give clear, continuous feedback for the whole drag. **Why:** Drag and drop is dynamic with several possible outcomes, and feedback helps people feel in control. **Kind:** usability
- **HIG-drag-and-drop-13** Show a drag image once the selection has been dragged about three points, make it translucent, and keep it until the drop. **Why:** Translucency separates the representation from the original and lets people see destinations beneath it. **Kind:** usability **Values:** about three points
- **HIG-drag-and-drop-14** Where it adds clarity, change the drag image to preview the result (for example expanding to the dropped size, or flocking multiple items), without changing it constantly or radically. **Why:** It helps people predict the outcome and confirm no item was missed; constant change is distracting. **Kind:** usability
- **HIG-drag-and-drop-15** Show whether a destination can accept the content, for example an insertion point or highlight when it can, and nothing or an explicit "not allowed" image when it cannot. **Why:** none stated beyond the section's reason (feedback keeps people in control) **Kind:** usability
- **HIG-drag-and-drop-16** Show destination highlighting only while the content is over that destination, and when there are several destinations cue one at a time. **Why:** It helps people identify a single destination. **Kind:** usability
- **HIG-drag-and-drop-17** Give visual feedback when an item lands on an invalid destination or the drop fails, such as returning to the source or scaling up and fading out. **Why:** It conveys that the item did not land successfully. **Kind:** usability

### Accepting drops
- **HIG-drag-and-drop-18** Auto-scroll a scrolling destination while people drag over it, and stop when the drag leaves the container. **Why:** It makes finding the right drop position easy. **Kind:** usability
- **HIG-drag-and-drop-19** When several versions of dropped content are offered, take the richest one your app can accept. **Why:** none stated **Kind:** none
- **HIG-drag-and-drop-20** Extract only the relevant part of dropped content when necessary (for example name and email from a dropped contact). **Why:** none stated **Kind:** none
- **HIG-drag-and-drop-21** When a physical keyboard is attached, check for the Option key at the moment of the drop. **Why:** Holding Option forces a same-container drag to copy; releasing it before the drop makes it a move. **Kind:** expectation
- **HIG-drag-and-drop-22** Give feedback when dropped content takes time to transfer, such as a progress indicator, or a placeholder at the drop position in collections, lists and tables. **Why:** People can estimate how long the transfer will take and know where the content will appear; the system may show an alert for slow transfers between apps. **Kind:** usability **Evidence:** PF-08 agrees (show progress during waits)
- **HIG-drag-and-drop-23** When a drop starts a task (such as printing), show that it has begun and report its progress. **Why:** none stated **Kind:** none
- **HIG-drag-and-drop-24** Keep dropped text's original font, size and attributes when source and destination support the same styles; otherwise apply the destination's style. **Why:** none stated **Kind:** none
- **HIG-drag-and-drop-25** After a drop, keep the content selected in the destination and update the source (remove a moved item; deselect the original after a same-container copy or a drop into another container). **Why:** People expect dropped content to stay selected so they can act on it straight away. **Kind:** expectation

### Platform considerations (iOS, iPadOS)
- **HIG-drag-and-drop-26** Allow multiple simultaneous drag activities: let people add items to a drag already in progress, show flocking, and accept multiple simultaneous drops. **Why:** In iPadOS people can keep adding items to a drag session, as many as their fingers can manage. **Kind:** system-behaviour

## Entering data (`entering-data`)
Source: https://developer.apple.com/design/human-interface-guidelines/entering-data

### Overview
- **HIG-entering-data-01** Support every available input method. **Why:** People can then pick the method that works for them. **Kind:** usability

### Best practices
- **HIG-entering-data-02** Get information from the system (settings, or with permission location or calendar data) instead of asking people to enter it. **Why:** Entering information can be tedious whatever the input method, so the amount people must supply should be minimised. **Kind:** usability **Evidence:** FI-09 agrees (do not ask for what is not needed); FI-11 agrees (typing is costly); FI-17 narrower/broader (Apple covers system-held data generally, not autofill specifically)
- **HIG-entering-data-03** Make clear what data is needed, for example with a prompt inside the text field or an introductory label describing it. **Why:** none stated beyond the page goal of letting people provide information without mistakes **Kind:** usability **Evidence:** FI-01 conflicts (Apple offers an in-field prompt as an alternative to a label); FI-08 agrees (show the expected format before input)
- **HIG-entering-data-04** Consider prefilling fields with reasonable default values. **Why:** Defaults can reduce decision making and speed up entry. **Kind:** usability **Evidence:** FI-11 agrees (defaults over typing)
- **HIG-entering-data-05** Use a secure text-entry field, which hides each character as it is typed, for sensitive data. **Why:** none stated beyond the data being sensitive **Kind:** privacy-trust **Evidence:** FI-13 narrower/broader (Apple says mask; it does not mention a show/hide control)
- **HIG-entering-data-06** Never prepopulate a password field; always have people enter the password or authenticate with biometrics or the keychain. **Why:** none stated **Kind:** none
- **HIG-entering-data-07** Where possible offer choices (picker, menu or other selection component) rather than requiring typed text. **Why:** Choosing from a list is "usually easier and more efficient" than typing, even with a keyboard readily available. **Kind:** usability **Evidence:** FI-11 agrees (selection over typing); FI-15 narrower/broader (evidence qualifies this by list length; long lists favour type-ahead); FI-16 conflicts (typed entry beat pickers for dates far from today)
- **HIG-entering-data-08** As far as possible let people supply data by drag and drop or by pasting. **Why:** It eases entry and makes the app feel more integrated with the system. **Kind:** usability **Evidence:** FI-17 agrees (do not block paste)
- **HIG-entering-data-09** Validate field values dynamically, checking each value as soon as it is entered and reporting a problem as soon as it is detected. **Why:** People get frustrated when they must go back and fix mistakes after completing a long form; immediate feedback lets them correct errors right away. **Kind:** usability **Evidence:** FI-07 narrower/broader (agrees on not waiting for submit; Apple does not separate validating on field exit from validating mid-typing, which FI-07 warns against)
- **HIG-entering-data-10** For numeric data, consider a number formatter that restricts the field to numeric values and can display them in a set format (decimal places, percentage, currency). **Why:** The formatter configures the field automatically. **Kind:** system-behaviour
- **HIG-entering-data-11** Make sure people understand that required data must be supplied before they can continue, for example by enabling a Next or Continue button only once it has been entered. **Why:** none stated **Kind:** none **Evidence:** FI-18 narrower/broader (Apple signals required input by disabling the proceed button rather than marking each field)

## Feedback (`feedback`)
Source: https://developer.apple.com/design/human-interface-guidelines/feedback

### Overview
- **HIG-feedback-01** Give clear, consistent feedback as people interact. **Why:** Feedback tells people what is happening, what they can do next, what their actions did and how to avoid mistakes; Apple says it can make an app feel intuitive and "encourage deeper exploration". **Kind:** usability
- **HIG-feedback-02** Match how feedback is delivered to how significant it is: show status passively, but interrupt for a warning about possible data loss. **Why:** People can look at status when they need it, whereas a data-loss warning must give them the chance to avoid the problem. **Kind:** usability

### Best practices
- **HIG-feedback-03** Make all feedback accessible by delivering it in several ways (colour, text, sound, haptics). **Why:** More people receive it, including when the device is silenced, when they are looking away, or when they use VoiceOver. **Kind:** accessibility **Evidence:** AX-05 agrees (colour never the only signal); PF-15 agrees (haptics never the only feedback)
- **HIG-feedback-04** Consider building status feedback into the interface near the items it describes. **Why:** People get the information without taking an action or leaving their context. **Kind:** usability
- **HIG-feedback-05** Use alerts for critical, ideally actionable, information only. **Why:** Alerts interrupt by design, so importance must justify the interruption, and they "lose their impact" when overused or used for unimportant information. **Kind:** usability
- **HIG-feedback-06** Warn people when they start something that can cause unexpected, irreversible data loss; do not warn when data loss is the expected result of the action. **Why:** A warning is unnecessary when deletion is what people intended (Apple's example: the Finder does not warn on every file deletion). **Kind:** expectation
- **HIG-feedback-07** Confirm completion of a significant action or task where it makes sense, and reserve such confirmations for sufficiently important activities. **Why:** People generally expect an action to succeed, so they mainly need to know when it does not. **Kind:** expectation
- **HIG-feedback-08** Show people when a command cannot be carried out and help them understand why. **Why:** none stated **Kind:** none

## File management (`file-management`)
Source: https://developer.apple.com/design/human-interface-guidelines/file-management

### Creating and opening files
- **HIG-file-management-01** Use app menus and keyboard shortcuts for creating and opening documents. **Why:** In iPadOS people expect familiar commands such as New and Open, and the system shows them in the shortcut interface that appears when Command is held on a hardware keyboard. **Kind:** expectation
- **HIG-file-management-02** Include an Add (+) button for creating a new document whether or not keyboard shortcuts are available. **Why:** It helps people create a new document. **Kind:** usability
- **HIG-file-management-03** If you need a custom file browser, respect people's understanding of the platform file system: you may open at the most relevant location, but let people reach the rest of the file system. **Why:** People who use Files already understand the basic layout of their device's file system. **Kind:** expectation

### Saving work
- **HIG-file-management-04** Save automatically (periodically during editing, on closing a file and on switching apps) rather than requiring an explicit save. **Why:** People should be confident their work is always preserved unless they cancel or delete it. **Kind:** usability
- **HIG-file-management-05** Hide file extensions by default, let people show them, and reflect the current choice in every save and open interface. **Why:** none stated **Kind:** none

### Quick Look previews
- **HIG-file-management-06** Use a Quick Look viewer so people can preview files your app cannot open. **Why:** People can preview attached or otherwise unsupported files without leaving the app. **Kind:** usability
- **HIG-file-management-07** Consider a Quick Look generator if your app produces custom file types. **Why:** Other apps, including Files and Spotlight, can then show previews, which makes the documents easier to find. **Kind:** usability

### Platform considerations (iOS, iPadOS): Document launcher
- **HIG-file-management-08** In a document-based app, consider the system document launcher for browsing, opening and creating files. **Why:** It gives a consistent, highly graphical full-screen experience and makes creating documents easy. **Kind:** expectation **Values:** from iOS 18 and iPadOS 18; three parts (title card with app title and two buttons; background image plus accessories; sheet with file browser)
- **HIG-file-management-09** Assign the title card's two buttons to the app's most important functions; typically the primary button creates a document and the secondary offers further options. **Why:** none stated **Kind:** none
- **HIG-file-management-10** Give the launcher a background (solid colour, gradient or pattern) clearly distinct from the accessories and title card, and avoid complex images or patterns. **Why:** Complex backgrounds can distract from the foreground elements. **Kind:** aesthetic
- **HIG-file-management-11** Place accessories carefully: keep the app name and both buttons clearly visible, do not clutter the title card, and test across the screen sizes and orientations you support. **Why:** Accessories in front of and behind the card create depth but can obscure the card's content. **Kind:** aesthetic
- **HIG-file-management-12** Use animation sparingly in the launcher; if accessories animate, prefer gentle repeating motion. **Why:** Too much motion "can confuse or disorient people". **Kind:** usability **Evidence:** AX-13 narrower/broader (Apple limits motion for everyone here; AX-13 concerns honouring the Reduce Motion preference)

### Platform considerations (iOS, iPadOS): File provider app extension
- **HIG-file-management-13** In a file provider extension used to open or import, list only documents appropriate to the current context (for example only PDFs for a PDF editor), optionally with details such as modification date, size and local/remote status. **Why:** none stated **Kind:** none
- **HIG-file-management-14** Let people choose a destination when exporting or moving documents, unless everything lives in a single directory; consider allowing new subdirectories. **Why:** none stated **Kind:** none
- **HIG-file-management-15** Do not add a custom top toolbar to a file provider extension. **Why:** The extension loads inside a modal view that already has a toolbar; a second one is confusing and takes space from content. **Kind:** usability

## Going full screen (`going-full-screen`)
Source: https://developer.apple.com/design/human-interface-guidelines/going-full-screen

### Best practices
- **HIG-going-full-screen-01** Support full-screen mode where it suits the experience, such as games, video or slideshows, and in-depth tasks. **Why:** People value full screen when they want to concentrate on a task or be immersed in content. **Kind:** usability
- **HIG-going-full-screen-02** Adjust layout in full-screen mode if necessary, subtly, and do not resize the window programmatically. **Why:** Essential content should stay prominent while the extra space is used well; subtle changes keep the interface consistent and avoid jarring transitions between modes. **Kind:** aesthetic
- **HIG-going-full-screen-03** Keep essential features and controls reachable in full screen (for example playback controls always available or easy to reveal). **Why:** People should be able to finish their task without leaving full-screen mode. **Kind:** usability
- **HIG-going-full-screen-04** Outside games, let people reveal the Dock while an iPadOS app is full screen; in a full-screen game you can ask iPadOS to ignore the first swipe up from the bottom edge. **Why:** The Dock gives quick access to other apps; ignoring the first swipe prevents accidental reveals during play. **Kind:** usability
- **HIG-going-full-screen-05** Help people resume where they left off after switching away from a full-screen experience, for example by pausing a game or slideshow automatically. **Why:** People should not miss anything while away. **Kind:** usability
- **HIG-going-full-screen-06** Let people decide when to leave full-screen mode. **Why:** People do not generally expect full screen to end on its own when they switch to something else or finish an absorbing activity. **Kind:** expectation
- **HIG-going-full-screen-07** Put content first by temporarily hiding toolbars and navigation controls when content is the focus, let people bring them back with a familiar gesture or action (tap, swipe down), and keep controls visible when they are essential for navigation or tasks. **Why:** Hiding controls gives a distraction-free environment. **Kind:** usability

### Platform considerations (iOS, iPadOS)
- **HIG-going-full-screen-08** Consider deferring system gestures in a full-screen app or game to prevent accidental exits, but keep the default Home Screen indicator behaviour whenever possible. **Why:** By default the indicator hides shortly after the app opens and reappears on interaction near the bottom of the screen; that behaviour is familiar and expected, so require a second swipe only if unexpected exits occur. **Kind:** expectation **Values:** default one swipe to exit; optional two swipes

## Launching (`launching`)
Source: https://developer.apple.com/design/human-interface-guidelines/launching

### Best practices
- **HIG-launching-01** Launch instantly. **Why:** People want to start interacting straight away, and sometimes "don't want to wait more than a couple of seconds". **Kind:** usability **Values:** "a couple of seconds" **Evidence:** PF-01 narrower/broader (Apple's informal bound sits between the 1 s and 10 s bands; no data cited)
- **HIG-launching-02** Provide a launch screen on iOS and iPadOS. **Why:** The system shows it the moment the app starts and quickly swaps in the first screen, which gives the impression of a fast, responsive app. **Kind:** system-behaviour **Evidence:** PF-10 conflicts (Apple asserts a placeholder first screen improves perceived speed; PF-10 finds that kind of claim unproven)
- **HIG-launching-03** If you need a splash screen, consider showing it at the start of onboarding, or right after launch completes if there is no onboarding. **Why:** A splash screen is a graphic conveying branding and other information; it is distinct from the launch screen. **Kind:** none
- **HIG-launching-04** Restore the previous state on restart, in as much detail as possible (for example scroll position). **Why:** People can continue where they left off without retracing steps. **Kind:** usability

### Launch screens
- **HIG-launching-05** Downplay the launch experience: do not treat the launch screen as onboarding, a splash screen or artistic expression. **Why:** Its "sole function" is to strengthen the perception that the app launches quickly and is ready to use at once. **Kind:** usability **Evidence:** PF-10 conflicts (perceived-speed claim for a placeholder, no data cited)
- **HIG-launching-06** Make the launch screen nearly identical to the first screen; if the app shows a solid colour before its first screen, make the launch screen only that colour. **Why:** Elements that differ can cause "an unpleasant flash" when the first screen replaces the launch screen. **Kind:** aesthetic **Evidence:** PF-10 narrower/broader (matches PF-10's advice that a placeholder must match the final layout)
- **HIG-launching-07** Match the launch screen to the device's current orientation and appearance mode. **Why:** none stated **Kind:** none
- **HIG-launching-08** Do not put text on the launch screen, even if the first screen has text. **Why:** Launch screen content is static, so its text will not be localised. **Kind:** system-behaviour
- **HIG-launching-09** Do not advertise on the launch screen: no splash-like or "About"-like design and no logos or branding unless they are a fixed part of the first screen. **Why:** Apple states only that the launch screen is not a branding opportunity. **Kind:** none

### Platform considerations (iOS, iPadOS)
- **HIG-launching-10** Launch in the right orientation: use the device's current orientation if both are supported; if only one is supported, launch in it and let people rotate the device; make a landscape-only interface work whichever way the device was rotated. **Why:** none stated **Kind:** none **Evidence:** AX-11 narrower/broader (Apple accommodates single-orientation apps here; AX-11 says not to lock orientation unless essential)

## Live-viewing apps (`live-viewing-apps`)
Source: https://developer.apple.com/design/human-interface-guidelines/live-viewing-apps

### Overview
- **HIG-live-viewing-apps-01** On every screen draw attention to live content and make it distinguishable from video on demand at a glance. **Why:** Live-viewing apps need to elevate and prioritise live content. **Kind:** usability

### Best practices
- **HIG-live-viewing-apps-02** Feature live content prominently and make it easy to reach, for example in the first tab. **Why:** People come to watch, so the time between opening the app and playing content should be minimal; in the first tab it takes no more than one tap. **Kind:** usability **Values:** no more than one tap
- **HIG-live-viewing-apps-03** Let people start playback with one tap or none (for example a Watch Now button over featured or recent live content that disappears and goes straight to full-screen playback). **Why:** none stated beyond minimising time to content **Kind:** usability **Values:** one tap or zero
- **HIG-live-viewing-apps-04** Make live content look live, for example a row titled "Live" and a badge, symbol or sash on each live item. **Why:** People need to tell live content from on-demand content. **Kind:** usability
- **HIG-live-viewing-apps-05** Consider showing the progress of live content that is currently playing, for example with a progress bar. **Why:** People like knowing where they will land when joining a programme in progress and how much remains. **Kind:** usability
- **HIG-live-viewing-apps-06** Keep playback the primary action, and make other supported actions (record, restart, download and so on) easy to reach, in the same order throughout the app. **Why:** none stated **Kind:** none
- **HIG-live-viewing-apps-07** If the current content airs again at other times, show those times. **Why:** People can schedule their viewing. **Kind:** usability
- **HIG-live-viewing-apps-08** Consider a content footer for browsing channels during playback. **Why:** People can browse without leaving live playback. **Kind:** usability
- **HIG-live-viewing-apps-09** Give a content footer a subtle treatment such as darkening. **Why:** Text stays legible and items stay distinct from the video behind. **Kind:** usability
- **HIG-live-viewing-apps-10** In a content footer, make the thumbnail for the currently playing content easy to identify (for example a badge or tinted progress bar). **Why:** none stated **Kind:** none
- **HIG-live-viewing-apps-11** Match the content footer's categories to those in the programme guide. **Why:** none stated **Kind:** none
- **HIG-live-viewing-apps-12** Make invoking and dismissing the content footer simple and predictable. **Why:** People expect symmetry: if swiping up opens it, swiping down should close it. **Kind:** expectation
- **HIG-live-viewing-apps-13** Give instant visual feedback when people change channel. **Why:** People need confirmation that they reached the intended channel, and the feedback gives the stream time to load. **Kind:** usability
- **HIG-live-viewing-apps-14** Match audio to context: keep live audio playing while people browse within the live context, and stop it when they leave the live tab. **Why:** People expect audio to match what is playing while browsing, but leaving the live tab leaves the live-viewing context. **Kind:** expectation

### EPG experience
- **HIG-live-viewing-apps-15** When the programme guide opens, make the current programme, channel and time easy to spot. **Why:** People can return to the current channel instantly. **Kind:** usability
- **HIG-live-viewing-apps-16** Make the guide easy to page, scroll or jump through, and consider a My Channels or Favorites group. **Why:** A guide holds a lot of information, and a favourites group gives quick access to what people watch most. **Kind:** usability
- **HIG-live-viewing-apps-17** Group guide content into familiar categories (such as Movies, TV Shows, Kids, Sports), and use the same categories in any content footer. **Why:** Familiar categories help people find content more easily. **Kind:** expectation
- **HIG-live-viewing-apps-18** Let people browse the guide without leaving their current content, for example by continuing playback in Picture in Picture or in the background. **Why:** none stated **Kind:** none

### Cloud DVR
- **HIG-live-viewing-apps-19** Let people start and stop recording from the info panel. **Why:** While watching a live stream people want to start recording immediately. **Kind:** usability
- **HIG-live-viewing-apps-20** Let people record a future programme from a view showing its details, with the option of that programme only or all future episodes. **Why:** none stated **Kind:** none
- **HIG-live-viewing-apps-21** Let people specify precisely what to record (for example only the current episode, only new episodes, only games with certain teams). **Why:** People can fit recording to their needs. **Kind:** usability
- **HIG-live-viewing-apps-22** In the cloud DVR area, let people play, delete and where applicable adjust recording settings from a content detail view. **Why:** none stated **Kind:** none
- **HIG-live-viewing-apps-23** Consider a control for managing cloud DVR settings, ideally including automatic storage management that overwrites the oldest or already-watched content. **Why:** It helps people avoid running out of space. **Kind:** usability

## Loading (`loading`)
Source: https://developer.apple.com/design/human-interface-guidelines/loading

### Overview
- **HIG-loading-01** Design loading so it does not disrupt or harm the experience. **Why:** Apple holds that the best loading experience "finishes before people become aware of it". **Kind:** usability

### Best practices
- **HIG-loading-02** Show something as soon as possible, for example placeholder text, graphics or animations that are replaced as content arrives. **Why:** If nothing appears until loading completes, people can read the absence of content as a fault in the app. **Kind:** usability **Evidence:** PF-10 narrower/broader (Apple recommends placeholders but on a "looks broken" rationale, not a "feels faster" one)
- **HIG-loading-03** Let people do other things in the app while content loads, by loading in the background. **Why:** Background loading keeps other actions available. **Kind:** usability **Evidence:** PF-11 agrees (let people do something else during a wait)
- **HIG-loading-04** If loading is unavoidably long, give people something interesting to look at (hints, tips, feature introductions). **Why:** none stated beyond making the wait interesting **Kind:** usability **Evidence:** PF-11 agrees (fill the wait; PF-11 treats this as a hypothesis)
- **HIG-loading-05** Estimate remaining loading time as accurately as possible when showing placeholder content. **Why:** People should not get too little time to take in the placeholder content, nor so much that it has to repeat. **Kind:** usability
- **HIG-loading-06** Download large assets in the background (right after installation, during updates or at other nondisruptive times). **Why:** It improves installation and launch time. **Kind:** usability

### Showing progress
- **HIG-loading-07** Make clear that content is loading and roughly how long it may take: when loading lasts more than "a moment or two", use a system progress indicator, determinate when the duration is known and indeterminate when it is not. **Why:** Ideally content appears instantly; otherwise the indicator shows that loading is still under way. **Kind:** usability **Values:** "more than a moment or two" **Evidence:** PF-08 agrees (show progress during waits); PF-01 narrower/broader (Apple gives no numeric threshold)
- **HIG-loading-08** In a game, consider a custom loading view with animations and elements in the game's style. **Why:** Standard progress indicators can feel out of place in a game. **Kind:** aesthetic

## Managing accounts (`managing-accounts`)
Source: https://developer.apple.com/design/human-interface-guidelines/managing-accounts

### Overview
- **HIG-managing-accounts-01** Ask people to create an account only if core functionality requires it; otherwise let them use the app without one. **Why:** An account should not be "an unnecessary barrier" to the experience. **Kind:** usability
- **HIG-managing-accounts-02** If an account is required, consider Sign in with Apple. **Why:** It gives a consistent sign-in people can trust and spares them remembering multiple accounts and authentication methods. **Kind:** privacy-trust

### Best practices
- **HIG-managing-accounts-03** If an account is required, explain why and what the benefits are in a brief, friendly message in the sign-in view, along with how to sign up. **Why:** none stated **Kind:** none
- **HIG-managing-accounts-04** Delay sign-in as long as possible (for example let people browse a shop freely and sign in only at purchase). **Why:** Apple says people "often abandon apps" when made to sign in before doing anything useful; they should first get a sense of what the app does. **Kind:** usability
- **HIG-managing-accounts-05** If you do not use Sign in with Apple in an iOS or iPadOS app, prefer a passkey. **Why:** Passkeys simplify account creation and sign-in and remove the need to create or enter passwords; people supply only a user name. **Kind:** usability
- **HIG-managing-accounts-06** If you must keep passwords, require two-factor authentication. **Why:** It strengthens security. **Kind:** privacy-trust
- **HIG-managing-accounts-07** Always name the authentication method on its control (for example "Sign In with Face ID" rather than "Sign In"). **Why:** none stated **Kind:** none
- **HIG-managing-accounts-08** Refer only to authentication methods available on the current device, using the right terminology after checking device capabilities. **Why:** none stated **Kind:** none
- **HIG-managing-accounts-09** In general, do not offer an in-app setting for opting in to biometric authentication. **Why:** People turn biometrics on at system level, so an in-app setting is redundant and could confuse. **Kind:** system-behaviour
- **HIG-managing-accounts-10** Do not use the word "passcode" for account authentication. **Why:** A passcode unlocks the device or authenticates for Apple services, so people might think you want them to reuse it in your app. **Kind:** privacy-trust

### Deleting accounts
- **HIG-managing-accounts-11** If people can create an account in the app, you must also let them delete it, not merely deactivate it, and comply with regional legal requirements on deletion and the right to be forgotten. **Why:** Stated as a requirement ("must"), with reference to legal obligations. **Kind:** business-policy
- **HIG-managing-accounts-12** If the law requires you to keep accounts or information (for example digital health records) or follow a set deletion process, describe that clearly. **Why:** People can then understand what you must keep and the process you must follow. **Kind:** business-policy
- **HIG-managing-accounts-13** Provide a clear way to start account deletion inside the app; if deletion cannot be done in the app, you must link directly to the web page where it can, and the link must be easy to find rather than buried in privacy policy or terms pages. **Why:** Stated as a requirement; no further reason. **Kind:** business-policy
- **HIG-managing-accounts-14** If the account was created with Sign in with Apple, revoke the associated tokens when it is deleted. **Why:** none stated **Kind:** business-policy
- **HIG-managing-accounts-15** Make account deletion consistent between app and website; neither flow should be longer or more complicated. **Why:** none stated **Kind:** none
- **HIG-managing-accounts-16** Consider letting people schedule deletion for a future date, and if you do, also offer immediate deletion. **Why:** People may want to use up remaining services or wait for a subscription renewal first. **Kind:** usability
- **HIG-managing-accounts-17** Tell people when deletion will complete and notify them when it has. **Why:** Full deletion can take a while, and people need to know what to expect. **Kind:** usability
- **HIG-managing-accounts-18** If you support in-app purchases, explain how billing and cancellation work on deletion (auto-renewable subscription billing continues through Apple until cancelled; people must cancel or request a refund after deleting), and explain how to cancel subscriptions and manage purchases. **Why:** Billing continues regardless of account deletion, so people need to understand it. **Kind:** business-policy
- **HIG-managing-accounts-19** Support account deletion even when the subscription was not bought through your app. **Why:** none stated **Kind:** business-policy

### TV provider accounts
- **HIG-managing-accounts-20** If a TV provider app requires sign-in, use TV Provider Authentication. **Why:** Many providers allow system-level sign-in, which removes per-app authentication and gives "the most efficient onboarding experience". **Kind:** usability
- **HIG-managing-accounts-21** Do not show a sign-out option when people are signed in at system level; if one is unavoidable, have it direct people to Settings > TV Provider. **Why:** Sign-in is held at system level. **Kind:** system-behaviour
- **HIG-managing-accounts-22** Never tell people to sign out by changing privacy controls. **Why:** The TV provider controls under Settings > Privacy manage which apps can access the account; they are not a sign-out mechanism. **Kind:** system-behaviour

## Managing notifications (`managing-notifications`)
Source: https://developer.apple.com/design/human-interface-guidelines/managing-notifications

### Overview
- **HIG-managing-notifications-01** Get permission before sending any notification. **Why:** Stated as a requirement; people can change the decision in settings and can silence all notifications (except government alerts in some locales). **Kind:** privacy-trust

### Integrating with Focus
- **HIG-managing-notifications-02** Design for Focus and scheduled delivery: people may filter notifications during a Focus, receive alerts in a scheduled summary, and choose which contacts and apps break through. **Why:** People like notifications about things they care about but do not always want to be interrupted. **Kind:** system-behaviour
- **HIG-managing-notifications-03** Remember that a Focus can delay the alert but the notification itself is available as soon as it arrives. **Why:** This is how the system delivers notifications. **Kind:** system-behaviour
- **HIG-managing-notifications-04** Classify each notification type: use communication notifications for direct communication (calls, messages), adopting SiriKit intents, and noncommunication notifications for everything else. **Why:** The system uses the sender to time communication alerts, and adopting the intents lets people customise behaviour with Siri. **Kind:** system-behaviour
- **HIG-managing-notifications-05** Give every noncommunication notification one of the system's interruption levels. **Why:** The system uses the level to help decide when to deliver the alert. **Kind:** system-behaviour **Values:** four levels: Passive, Active (default), Time Sensitive, Critical
- **HIG-managing-notifications-06** Use Passive for information people can view at their leisure (for example a restaurant recommendation). **Why:** Passive alerts do not override scheduled delivery, break through Focus or override the Ring/Silent switch. **Kind:** system-behaviour
- **HIG-managing-notifications-07** Use Active, the default, for information people might like to know when it arrives (for example a score update). **Why:** Active alerts do not override scheduled delivery, break through Focus or override the Ring/Silent switch. **Kind:** system-behaviour
- **HIG-managing-notifications-08** Use Time Sensitive for information that directly affects the person and needs immediate attention (for example an account security issue or package delivery). **Why:** Time Sensitive alerts override scheduled delivery and break through Focus, but do not override the Ring/Silent switch. **Kind:** system-behaviour
- **HIG-managing-notifications-09** Use Critical only for urgent health and safety information that demands immediate attention; you must obtain an entitlement. **Why:** Critical alerts override scheduled delivery, Focus and the Ring/Silent switch on iPhone and iPad; Apple describes them as "extremely rare", typically from government or public agencies or health and home apps. **Kind:** business-policy

### Best practices
- **HIG-managing-notifications-10** Represent each notification's urgency accurately when choosing its interruption level. **Why:** It builds trust; people can adjust or switch off notifications entirely, and should not feel a high urgency level was used to interrupt them with low-priority information. **Kind:** privacy-trust
- **HIG-managing-notifications-11** Use Time Sensitive only for notifications relevant in the moment: about something happening now or within an hour. **Why:** It helps people see the benefit of letting such notifications break through a Focus or scheduled delivery. **Kind:** usability **Values:** happening now or within an hour
- **HIG-managing-notifications-12** Expect the system to explain Time Sensitive notifications the first time one arrives from your app, offer a way to turn them off, and periodically invite people to re-evaluate. **Why:** People can switch them off if they disagree that the information needs immediate attention. **Kind:** system-behaviour

### Sending marketing notifications
- **HIG-managing-notifications-13** Do not send marketing or promotional notifications unless people have explicitly agreed to receive them. **Why:** Stated as a requirement; people who want news of features, content or events can grant permission. **Kind:** privacy-trust
- **HIG-managing-notifications-14** Never send a marketing notification at the Time Sensitive level. **Why:** Even with consent, marketing "must never break through" a Focus or scheduled delivery. **Kind:** privacy-trust
- **HIG-managing-notifications-15** To get permission for marketing notifications, present an alert, modal view or other interface that describes the kinds of information you want to send and offers a clear way to opt in or out. **Why:** Explicit permission is required before sending. **Kind:** privacy-trust **Evidence:** NG-16 agrees (explain what the permission is for)
- **HIG-managing-notifications-16** Provide an in-app settings screen where people can change their notification choices. **Why:** Stated as a requirement ("must") alongside requesting permission for informational or marketing notifications. **Kind:** privacy-trust

## Modality (`modality`)
Source: https://developer.apple.com/design/human-interface-guidelines/modality

### Best practices
- **HIG-modality-01** Present content modally only when there is a clear benefit: when it helps people focus or make choices affecting their content or device. **Why:** A modal view removes people from their current context and needs an action to dismiss. **Kind:** usability
- **HIG-modality-02** Keep modal tasks simple, short and streamlined. **Why:** In a complicated modal task people can lose track of what they suspended, especially when the modal view hides the previous context. **Kind:** usability **Evidence:** NG-18 agrees (keep sheets to short tasks)
- **HIG-modality-03** Do not let a modal experience feel like "an app within your app"; if it must contain subviews, give a single path through them and avoid buttons that could be mistaken for the dismiss button. **Why:** A hierarchy of views inside a modal task can make people forget how to retrace their steps. **Kind:** usability
- **HIG-modality-04** Consider a full-screen modal style for in-depth content or complex tasks (video, photos, camera, multistep editing or markup). **Why:** Filling the window or display minimises distraction. **Kind:** usability **Evidence:** NG-18 agrees (longer tasks belong on a full screen)
- **HIG-modality-05** Always give an obvious way to dismiss a modal view, following platform convention: on iOS and iPadOS a button in the top toolbar or a swipe down. **Why:** It works well to follow conventions people already know and expect. **Kind:** expectation **Evidence:** NG-18 agrees (visible close control alongside the gesture)
- **HIG-modality-06** Where closing a modal view could lose user-generated content, confirm first, explain the situation and offer ways to resolve it (for example an action sheet with a save option), whether the view is closed by gesture or by button. **Why:** It helps people avoid data loss. **Kind:** usability
- **HIG-modality-07** Make the modal view's task easy to identify with a title naming it, or extra text describing it or giving guidance. **Why:** People leave their previous context on entering a modal view and may not return right away; naming the task helps them keep their place. **Kind:** usability
- **HIG-modality-08** Let people dismiss one modal view before presenting another. **Why:** Several visible modal views create clutter and make the app seem scattered; people must remember the context before each one, which adds "to people's cognitive load", especially when one covers another. **Kind:** usability **Evidence:** NG-18 agrees (do not stack sheets)
- **HIG-modality-09** Never display more than one alert at a time, although an alert may appear above other content including modal views. **Why:** none stated **Kind:** none

## Multitasking (`multitasking`)
Source: https://developer.apple.com/design/human-interface-guidelines/multitasking

### Overview
- **HIG-multitasking-01** Make the app work well with multitasking; exceptions are rare, such as some games. **Why:** People expect multitasking and may think something is wrong if an app does not allow it. **Kind:** expectation

### Best practices
- **HIG-multitasking-02** Always be ready to save and restore people's context. **Why:** You cannot know when people will start multitasking. **Kind:** system-behaviour
- **HIG-multitasking-03** Pause activities that need attention or participation (games, media viewing) when people switch away, and let them continue as if they had never left. **Why:** People should not miss anything while in another app. **Kind:** usability
- **HIG-multitasking-04** Handle audio interruptions smoothly: pause indefinitely for primary audio interruptions (music, podcasts, audiobooks), and lower the volume or pause for short ones (such as navigation prompts), then restore volume or playback when they end. **Why:** This is how people expect an app to respond when other audio interrupts. **Kind:** expectation
- **HIG-multitasking-05** Finish user-initiated tasks (downloads, video processing) in the background before suspending when no further input is needed. **Why:** People expect a task they started to complete even if they switch away. **Kind:** expectation
- **HIG-multitasking-06** Use notifications sparingly: consider notifying when an important or time-sensitive task finishes after people have left, but not when a routine or secondary task does. **Why:** People may want to return and take the next step for important tasks, but generally do not need to know the moment a routine task ends and can check on return. **Kind:** usability

### Platform considerations (iOS)
- **HIG-multitasking-07** On iPhone, expect people to use FaceTime or watch video in Picture in Picture while using another app. **Why:** This is the multitasking the system provides on iPhone. **Kind:** system-behaviour

### Platform considerations (iPadOS)
- **HIG-multitasking-08** Make the app adapt gracefully to different sizes so it behaves correctly when opened in a window on iPad. **Why:** People can run apps full screen or in resizable, tileable windows, with several windows per app and Picture in Picture above them; apps neither control these configurations nor are told which one people chose. **Kind:** system-behaviour

## Offering help (`offering-help`)
Source: https://developer.apple.com/design/human-interface-guidelines/offering-help

### Overview
- **HIG-offering-help-01** Provide contextual help only when necessary. **Why:** Apple holds that the most effective experiences are approachable and intuitive without it. **Kind:** usability

### Best practices
- **HIG-offering-help-02** Let the app's tasks determine the type of help: for example an inline view with a short description for simple tasks, and a tutorial for complex or multistep tasks. **Why:** Different tasks call for different help. **Kind:** usability **Values:** inline help for one- or two-step tasks
- **HIG-offering-help-03** Tie help directly to the exact action or task people are doing now, and make it easy to dismiss or avoid. **Why:** People who do not need the help should not be held up by it. **Kind:** usability **Evidence:** NG-17 agrees (help at point of use, skippable)
- **HIG-offering-help-04** Use language and images in help that fit the current context and the platform's terminology (for example do not say "click" on iPhone). **Why:** Guidance must be appropriate to the device and input people are actually using. **Kind:** expectation
- **HIG-offering-help-05** Make all help content inclusive. **Why:** none stated **Kind:** none
- **HIG-offering-help-06** Do not explain how standard components or patterns work; describe what the standard element does in your app. **Why:** Explaining standard behaviour bloats help content. **Kind:** usability
- **HIG-offering-help-07** For a unique control or a nonstandard use of an input device, orient people quickly and prefer animation or graphics to a long description. **Why:** none stated **Kind:** none

### Creating tips
- **HIG-offering-help-08** Use tips (small transient views briefly describing a feature) to teach new or less obvious features or faster ways to do a task. **Why:** Apple describes tips as "a great way" to do this. **Kind:** usability **Evidence:** NG-17 agrees (contextual instruction rather than a first-launch tutorial; not tested by NG-17's source)
- **HIG-offering-help-09** Choose the tip type that suits the interface: a popover tip to preserve the content flow, an inline tip to keep surrounding information visible; an annotation-style inline tip when pointing at a specific element, a hint-style tip when not tied to one. **Why:** Each type preserves something different (content flow or visibility of surrounding information). **Kind:** usability
- **HIG-offering-help-10** Use tips only for simple features. **Why:** Tips work best for features that are easy to describe and take a few simple steps; a feature needing more than three actions is probably too complicated for a tip. **Kind:** usability **Values:** more than three actions is too complex
- **HIG-offering-help-11** Keep tips short, actionable and engaging: direct, action-oriented wording, one or two sentences, and nothing promotional or about another feature or flow. **Why:** A tip's purpose is to encourage people to try a feature; promotional content is anything that advertises, sells or does not fit what the person is currently doing. **Kind:** usability **Values:** one or two sentences **Evidence:** RT-09 agrees (concise, non-promotional copy)
- **HIG-offering-help-12** Define eligibility rules (parameter-based or event-based) so a tip appears only to people who might benefit. **Why:** Not everyone benefits from every tip; people who have already used a feature will not welcome a tip about it. **Kind:** usability
- **HIG-offering-help-13** When the app has more than one tip, set a display frequency so tips appear at a reasonable cadence. **Why:** none stated **Kind:** none **Values:** for example once every 24 hours
- **HIG-offering-help-14** If people associate an image or symbol with the feature, consider including it in the tip, preferring the filled variant. **Why:** The symbol helps people understand what the tip relates to (a star for favourites). **Kind:** usability
- **HIG-offering-help-15** If the tip points directly at the image that represents the feature, do not repeat that image inside the tip. **Why:** none stated **Kind:** none
- **HIG-offering-help-16** Consider adding buttons to a tip that lead to the feature's settings or to further information such as a setup flow. **Why:** Buttons take people directly to where they can adjust or learn more. **Kind:** usability

## Onboarding (`onboarding`)
Source: https://developer.apple.com/design/human-interface-guidelines/onboarding

### Overview
- **HIG-onboarding-01** If onboarding is needed at all, make it "fast, fun, and optional", and run it after launch completes rather than as part of launching. **Why:** Ideally people understand an app just by using it. **Kind:** usability **Evidence:** NG-17 agrees (do not rely on a first-launch tutorial)

### Best practices
- **HIG-onboarding-02** Teach through interactivity: let people safely try an action, discover a feature or test a game mechanic. **Why:** Apple says people "tend to grasp and retain information better" when they perform the task than when they only view instructional material. **Kind:** usability **Evidence:** NG-17 narrower/broader (static tutorials gave no benefit; interactive ones were not tested)
- **HIG-onboarding-03** Consider a set of context-specific tips in place of a single onboarding flow. **Why:** People learn about the current task while making progress, and Apple says they learn better when concentrating on one action before meeting new information. **Kind:** usability **Evidence:** NG-17 agrees (instruction at point of use; untested by its source)
- **HIG-onboarding-04** Show instructions that refer to a specific part of the interface near that part. **Why:** none stated **Kind:** none
- **HIG-onboarding-05** If a prerequisite onboarding flow is unavoidable, keep it brief and enjoyable and do not require people to memorise much. **Why:** People are more likely to finish quick, entertaining onboarding; teaching too much can overwhelm them and reduce what they remember. **Kind:** usability
- **HIG-onboarding-06** If you offer a separate tutorial, consider making it optional; if skipped, do not show it again on later launches, but keep it easy to find (for example in help, account or settings). **Why:** People can view it later if they want. **Kind:** usability **Evidence:** NG-17 agrees (keep tutorials skippable)
- **HIG-onboarding-07** Keep onboarding about your own app or game. **Why:** People enter onboarding to learn about the app, not how to use the system or device. **Kind:** usability

### Additional content
- **HIG-onboarding-08** If a splash screen is necessary, show it briefly: just long enough to absorb at a glance. **Why:** People should not feel it is delaying them. **Kind:** usability
- **HIG-onboarding-09** Do not let large downloads hold up onboarding; consider bundling enough media and content in the app package. **Why:** People want to start using the app immediately after first launch, whether or not they go through onboarding. **Kind:** usability
- **HIG-onboarding-10** Avoid showing licensing details in onboarding; if you must, integrate them without disrupting the flow. **Why:** The App Store can display agreements and disclaimers so people read them before downloading. **Kind:** usability

### Additional requests
- **HIG-onboarding-11** Postpone nonessential setup and customisation, and supply reasonable defaults. **Why:** Most people can then start using the app at once without configuration. **Kind:** usability
- **HIG-onboarding-12** If the app cannot function without access to private data or resources, consider making the permission request part of onboarding; otherwise ask when people first use the feature that needs it. **Why:** Asking during onboarding lets you show why the permission is needed and what granting it brings. **Kind:** privacy-trust **Evidence:** NG-16 agrees (give a reason; ask at the point of use where possible)
- **HIG-onboarding-13** Prefer to let people experience the app before prompting for ratings or purchases. **Why:** Apple says people "can be more likely to respond positively" once they are engaged. **Kind:** usability

## Playing audio (`playing-audio`)
Source: https://developer.apple.com/design/human-interface-guidelines/playing-audio

### Overview
- **HIG-playing-audio-01** Make sound behave as people expect when they change volume or output, whether sound is central or an embellishment. **Why:** People control sound through many routes (volume buttons, the Ring/Silent switch, headphone controls, Control Center, accessories). **Kind:** expectation
- **HIG-playing-audio-02** In silent mode, silence nonessential sounds (keyboard clicks, effects, game soundtracks, other audible feedback) and play only audio people explicitly start, such as media playback, alarms and audio/video messaging. **Why:** People silence a device to avoid interruption by unexpected sounds. **Kind:** expectation
- **HIG-playing-audio-03** Let the system volume setting govern all of the app's sound, including music and effects. **Why:** People expect their volume setting to affect all sound however they adjust it; the exception is iPhone ringer volume, adjustable separately in Settings. **Kind:** expectation
- **HIG-playing-audio-04** Reroute sound automatically and without interruption when headphones connect, and pause playback immediately when they disconnect. **Why:** People use headphones for privacy and sometimes to free their hands, and they expect these behaviours. **Kind:** expectation

### Best practices
- **HIG-playing-audio-05** Adjust relative levels within your app when needed, but never the overall volume. **Why:** The system volume always governs final output. **Kind:** system-behaviour
- **HIG-playing-audio-06** Allow audio rerouting unless there is a compelling reason not to. **Why:** People often want a different output device (stereo, car, Apple TV). **Kind:** expectation
- **HIG-playing-audio-07** Use the system volume view for audio adjustments. **Why:** It provides a volume slider, whose appearance you can customise, and an output-routing control. **Kind:** system-behaviour
- **HIG-playing-audio-08** Choose the audio category that matches how the app uses sound, and do not stop other apps' music unless necessary. **Why:** The category determines whether sound mixes with other audio, plays in the background, or stops with the Ring/Silent switch; picking well meets people's expectations. **Kind:** expectation
- **HIG-playing-audio-09** Use the Solo ambient category when sound is not essential but should silence other audio (for example a game with a soundtrack). **Why:** It responds to the silence switch, does not mix with other sounds and does not play in the background. **Kind:** system-behaviour
- **HIG-playing-audio-10** Use the Ambient category when sound is not essential and should not silence other audio (for example a game that lets people play their own music). **Why:** It responds to the silence switch, mixes with other sounds and does not play in the background. **Kind:** system-behaviour
- **HIG-playing-audio-11** Use the Playback category when sound is essential (for example an audiobook or language-learning app). **Why:** It ignores the silence switch, may or may not mix with other sounds, and can play in the background. **Kind:** system-behaviour
- **HIG-playing-audio-12** Use the Record category when sound is recorded (for example audio notes), switching to Playback for listening back. **Why:** It ignores the silence switch, does not mix with other sounds, and can record in the background. **Kind:** system-behaviour
- **HIG-playing-audio-13** Use the Play and record category when sound is recorded and played, possibly together (audio messaging, video calls). **Why:** It ignores the silence switch, may or may not mix, and can record and play in the background. **Kind:** system-behaviour
- **HIG-playing-audio-14** Respond to external audio controls (Control Center, headphone controls) only when the app is actively playing audio, is in a clearly audio-related context, or is connected over Bluetooth or AirPlay; otherwise do not halt another app's audio. **Why:** People can use these controls whether the app is in the foreground or background. **Kind:** expectation
- **HIG-playing-audio-15** Do not repurpose audio controls, and do not respond to controls you do not support. **Why:** People expect audio controls to behave the same in every app. **Kind:** expectation
- **HIG-playing-audio-16** Create custom audio player controls only if you need commands the system lacks, such as custom skip increments or related content. **Why:** none stated **Kind:** none
- **HIG-playing-audio-17** When the app finishes temporary audio that interrupted others, flag the audio session so other apps know they can resume. **Why:** Other apps need the signal to resume their audio. **Kind:** system-behaviour

### Handling interruptions
- **HIG-playing-audio-18** Decide how to respond to audio-session interruptions; for example, for recording tasks you can ask the system not to interrupt for an incoming call unless it is accepted. **Why:** Most apps rely on default interruption behaviour, but some tasks should not be interrupted. **Kind:** system-behaviour
- **HIG-playing-audio-19** A VoIP app must end the call when people close an iPad's Smart Folio while using the built-in microphone, and must not restart the audio session when the folio reopens. **Why:** Closing the folio mutes the microphone and interrupts the session; restarting it risks unmuting the microphone "without their knowledge", invading privacy. **Kind:** privacy-trust
- **HIG-playing-audio-20** When an interruption ends, decide whether to resume automatically using the interruption type and the app type: a media app should confirm the interruption is resumable (such as a phone call, unlike a newly started playlist); a game can resume without checking. **Why:** A game plays audio without an explicit user choice, whereas media playback was explicitly chosen. **Kind:** expectation

### Platform considerations (iOS, iPadOS)
- **HIG-playing-audio-21** Use the system's sound services for short sounds and vibrations. **Why:** none stated **Kind:** none

### Platform considerations (cross-platform note in the visionOS section)
- **HIG-playing-audio-22** On every platform, do not convey important information by sound alone; always provide other ways to understand the app. **Why:** none stated (Apple points to its accessibility guidance) **Kind:** accessibility

## Playing haptics (`playing-haptics`)
Source: https://developer.apple.com/design/human-interface-guidelines/playing-haptics

### Overview
- **HIG-playing-haptics-01** Know where haptics come from: standard components such as switches, sliders and pickers play haptics automatically on supported iPhone models, and on iPad game controllers, Apple Pencil and some trackpads can provide haptic feedback on certain models. **Why:** Haptics engage touch and bring familiarity with the physical world into the app. **Kind:** system-behaviour

### Best practices
- **HIG-playing-haptics-02** Use system haptic patterns only for their documented meanings; if none fits, use a generic pattern or a custom one. **Why:** People recognise standard haptics because the system plays them consistently with standard controls. **Kind:** expectation **Evidence:** PF-15 agrees (use platform standard haptics)
- **HIG-playing-haptics-03** Use haptics consistently so each one has a clear causal link to an action. **Why:** People learn to associate patterns with experiences; a haptic that does not reinforce cause and effect is confusing and feels gratuitous, and reusing one pattern for opposite outcomes confuses people. **Kind:** usability
- **HIG-playing-haptics-04** Prefer haptics as a complement to other feedback, matching intensity and sharpness to the accompanying animation and optionally synchronising sound. **Why:** When visual, auditory and tactile feedback agree, as in the physical world, the experience is more coherent and can seem more natural. **Kind:** aesthetic **Evidence:** PF-15 agrees (haptics never the only feedback)
- **HIG-playing-haptics-05** Do not overuse haptics; use user testing to find a balance. **Why:** A haptic that feels right occasionally can become tiresome when frequent; Apple says the best haptics are often ones people are not conscious of but miss when turned off. **Kind:** usability
- **HIG-playing-haptics-06** In most apps, prefer short haptics tied to discrete events over long-running ones. **Why:** Long-running haptics can suit gameplay but in an app dilute the meaning of feedback and distract from the task; on Apple Pencil Pro continuous haptics do not clarify writing or drawing and can make the pencil less pleasant to hold. **Kind:** usability **Evidence:** PF-15 agrees (short, crisp effects; Apple gives no duration)
- **HIG-playing-haptics-07** Make haptics optional: let people turn them off or mute them, and make sure the app is still enjoyable without them. **Why:** none stated **Kind:** none **Evidence:** PF-15 agrees (respect haptics being disabled)
- **HIG-playing-haptics-08** Make sure haptic vibration does not disrupt experiences that use the camera, gyroscope or microphone. **Why:** Haptics by design produce enough physical force to be felt. **Kind:** system-behaviour

### Custom haptics
- **HIG-playing-haptics-09** Consider custom haptics, which can vary dynamically with input or context, mainly in games; nongame apps use them less often. **Why:** They can enhance gameplay or make an app richer and more delightful. **Kind:** aesthetic
- **HIG-playing-haptics-10** Build custom patterns from transient events (brief, like taps) and continuous events (sustained vibration), and control sharpness (soft and rounded through crisp and mechanical) and intensity (strength), optionally with audio. **Why:** These are the building blocks the system offers; sharpness tells the system the intended character of the sensation. **Kind:** system-behaviour

### Platform considerations (iOS)
- **HIG-playing-haptics-11** On supported iPhone models, add haptics by using standard components (toggles, sliders, pickers), which play system haptics by default, and where sensible by using a feedback generator's predefined patterns. **Why:** These are the mechanisms iOS provides. **Kind:** system-behaviour **Values:** three predefined categories: notification, impact, selection
- **HIG-playing-haptics-12** Use notification haptics for feedback about the outcome of a task or action (for example depositing a cheque or unlocking a vehicle). **Why:** none stated (documented meaning) **Kind:** none
- **HIG-playing-haptics-13** Use impact haptics as a physical metaphor that complements a visual experience (a tap when a view snaps into place, a thud when heavy objects collide). **Why:** none stated (documented meaning) **Kind:** none
- **HIG-playing-haptics-14** Use selection haptics for feedback while the values of an interface element are changing. **Why:** none stated (documented meaning) **Kind:** none

## Playing video (`playing-video`)
Source: https://developer.apple.com/design/human-interface-guidelines/playing-video

### Overview
- **HIG-playing-video-01** Expect the system player to choose the default playback mode from the video's aspect ratio: aspect-fill (scaled to fill the display, possibly cropping edges) for wide video, and aspect-fit (whole video visible, letterboxed or pillarboxed) for standard and ultrawide video; people can switch during playback. **Why:** This is the system player's behaviour. **Kind:** system-behaviour **Values:** fill for 2:1 through 2.40:1; fit for 4:3, 16:9 and anything up to 2:1, and for anything above 2.40:1

### Best practices
- **HIG-playing-video-02** Use the system video player. **Why:** It gives a familiar, convenient experience with consistent interactions and behaviours, so people can concentrate on the content. **Kind:** expectation
- **HIG-playing-video-03** If a custom player is truly required, model its behaviour and interface on the system player. **Why:** A player that diverges slightly causes frustration because people do not know which habitual interactions still work. **Kind:** expectation
- **HIG-playing-video-04** Always show video at its original aspect ratio, with no letterbox or pillarbox padding embedded in the frame. **Why:** Embedded padding can stop the system scaling correctly, makes video look smaller in both modes, and breaks edge-to-edge non-full-screen contexts such as Picture in Picture on iPad. **Kind:** system-behaviour
- **HIG-playing-video-05** Provide additional information (image, title, description and so on) when it adds value, limited so it does not obscure playback. **Why:** none stated **Kind:** none
- **HIG-playing-video-06** Support the interactions people expect from whatever input device controls playback, for example Space on a connected keyboard to play or pause on iPhone and iPad. **Why:** People expect these interactions. **Kind:** expectation
- **HIG-playing-video-07** Do not let audio from different sources mix as viewers move between modes (for example a game's music mixing with a video unmuted in Picture in Picture); handle secondary audio correctly. **Why:** Mixed audio is unpleasant and frustrating, and arises when a source mishandles secondary audio. **Kind:** usability

### Integrating with the TV app
- **HIG-playing-video-08** When the TV app hands off to your app, immediately show your own black screen before playing or resuming content. **Why:** The TV app fades to black and does not show your launch screen, so black preserves visual continuity. **Kind:** aesthetic
- **HIG-playing-video-09** Start the chosen content immediately after the transition, with no splash screens, detail screens, intro animations or other barriers. **Why:** People expect what they chose to start playing as soon as the transition ends, especially when resuming. **Kind:** expectation
- **HIG-playing-video-10** In the rare case an interstitial must precede the media, let people step through it or skip it and start playback (Apple describes this with the remote's Select and Play). **Why:** none stated **Kind:** none
- **HIG-playing-video-11** Do not ask whether to resume playback; if it can be resumed, resume automatically. **Why:** none stated **Kind:** none
- **HIG-playing-video-12** Play or pause when people press Space on a connected Bluetooth keyboard. **Why:** People expect it whatever keyboard they use. **Kind:** expectation
- **HIG-playing-video-13** Play content for the right viewer: switch automatically to the profile the TV app specifies, and if none is specified ask the viewer to choose before playback. **Why:** Asking once makes the profile information available in future. **Kind:** system-behaviour
- **HIG-playing-video-14** Resume a long video from its previous end time. **Why:** People can quickly continue where they stopped. **Kind:** usability

### Integrating with the TV app: Loading content
- **HIG-playing-video-15** Avoid loading screens where possible; if loading takes more than two seconds, consider a black loading screen with a centred activity spinner and no surrounding content. **Why:** A loading screen is unnecessary when content loads quickly. **Kind:** usability **Values:** more than two seconds **Evidence:** PF-08 agrees (matches its roughly 2 s threshold for an activity indicator)
- **HIG-playing-video-16** If a loading screen is needed, show it only until enough has loaded for playback to begin, then keep loading in the background. **Why:** Playback should start immediately. **Kind:** usability
- **HIG-playing-video-17** Keep branding and images on a loading screen minimal and keep the black background. **Why:** The black background supports a seamless transition into playback. **Kind:** aesthetic

### Integrating with the TV app: Exiting playback
- **HIG-playing-video-18** On exit from playback, show a contextually relevant screen: a detail view of what was just watched with a resume option, or failing that a menu listing the content or the main menu. **Why:** People stay in your app rather than returning to the TV app, so this helps them avoid becoming disoriented. **Kind:** usability
- **HIG-playing-video-19** Prepare the exit view as soon as possible after a playback notification arrives. **Why:** People may exit immediately after playback begins. **Kind:** system-behaviour

## Printing (`printing`)
Source: https://developer.apple.com/design/human-interface-guidelines/printing

### Best practices
- **HIG-printing-01** Make printing discoverable by putting it in the standard place: in an iOS or iPadOS app, a toolbar button that opens an action sheet. **Why:** Standard system locations help people find the print action. **Kind:** expectation
- **HIG-printing-02** Offer printing only when it is possible: remove the Print action from the action sheet when nothing onscreen can be printed or no printer is available, and dim or hide a custom print button. **Why:** none stated **Kind:** none
- **HIG-printing-03** Present relevant print options (page range, copies, double-sided) with the system-provided view, when the printer supports them. **Why:** none stated **Kind:** none

## Ratings and reviews (`ratings-and-reviews`)
Source: https://developer.apple.com/design/human-interface-guidelines/ratings-and-reviews

### Overview
- **HIG-ratings-and-reviews-01** Choose the moment to ask for feedback using engagement signals such as number or frequency of launches, features explored or tasks completed. **Why:** People often look at ratings and reviews before downloading; a great experience is the best route to good ratings, but timing is also "crucial". **Kind:** usability

### Best practices
- **HIG-ratings-and-reviews-02** Ask for a rating only after people have shown engagement, for example on finishing a game level or significant task, and not on first launch or during onboarding. **Why:** People need time to understand the app's value and form an opinion; Apple adds they may be more likely to leave negative feedback if asked before they have used the app. **Kind:** usability
- **HIG-ratings-and-reviews-03** Do not interrupt a task or game to ask for a rating; use natural breaks or stopping points. **Why:** The request can disrupt the experience and "feel like a burden". **Kind:** usability
- **HIG-ratings-and-reviews-04** Do not pester: consider leaving at least a week or two between requests and asking again only after further engagement. **Why:** Repeated requests are irritating and may lower people's opinion of the app. **Kind:** usability **Values:** at least a week or two between requests
- **HIG-ratings-and-reviews-05** Prefer the system-provided rating prompt. **Why:** It is consistent and nonintrusive: the system checks for prior feedback, asks for a rating and optional review, can be answered or dismissed with one tap, can be opted out of for all apps, and is rate-limited automatically. **Kind:** system-behaviour **Values:** at most three prompts per app within a 365-day period
- **HIG-ratings-and-reviews-06** Weigh resetting the summary rating for a new version against the cost of showing fewer ratings. **Why:** A reset makes ratings reflect the current version but leaves fewer ratings overall, which "can discourage some people" from downloading. **Kind:** business-policy

## Searching (`searching`)
Source: https://developer.apple.com/design/human-interface-guidelines/searching

### Overview
- **HIG-searching-01** Use a search field for searching within an app. **Why:** It is what people generally expect to use. **Kind:** expectation
- **HIG-searching-02** Where it makes sense, personalise search with recent searches, suggestions, completions or corrections based on earlier searches in the app. **Why:** none stated **Kind:** none
- **HIG-searching-03** Where useful, let people scope a search or filter results by attributes such as creation date, file size or file type. **Why:** In some cases people value this ability. **Kind:** usability
- **HIG-searching-04** Consider letting people find content within an open document or file. **Why:** none stated **Kind:** none

### Best practices
- **HIG-searching-05** If search is important, give it a primary position in the app or view, such as a search field in the bottom toolbar or a dedicated search tab in a tab bar app. **Why:** none stated (Apple gives Notes, Photos and Apple TV as examples) **Kind:** none **Evidence:** NG-14 narrower/broader (both want search prominent; Apple accepts a dedicated tab, NG-14 prefers an open field)
- **HIG-searching-06** Aim for a single location from which all the app's content can be searched. **Why:** People value "one clearly identified location" for finding anything in the app. **Kind:** usability
- **HIG-searching-07** In apps with clearly distinct sections, consider also offering local search that filters the current view. **Why:** It may still be useful there (Apple's example: searching songs and albums in Music). **Kind:** usability
- **HIG-searching-08** Show the current search scope clearly with descriptive placeholder text, a scope bar or tokens, or a title. **Why:** It reinforces what is currently being searched. **Kind:** usability
- **HIG-searching-09** Provide suggestions: recent searches before typing starts and predictive suggestions during typing. **Why:** People can "search faster and type less". **Kind:** usability **Evidence:** FI-11 agrees (reduce typed characters)
- **HIG-searching-10** Consider privacy before showing search history, and if you show it, let people clear it. **Why:** People may not want their search history visible where others might see it. **Kind:** privacy-trust

### Systemwide search
- **HIG-searching-11** Make app content searchable in Spotlight by indexing it and supplying descriptive metadata. **Why:** People can then find the app's content without opening the app; Spotlight stores and organises the metadata for fast, comprehensive search. **Kind:** system-behaviour
- **HIG-searching-12** Define metadata for custom file types by supplying a Spotlight file importer plug-in. **Why:** It tells Spotlight what metadata the format contains. **Kind:** system-behaviour
- **HIG-searching-13** Consider using Spotlight for advanced file search inside the app, for example a button that searches on the current selection and a custom results view. **Why:** none stated **Kind:** none
- **HIG-searching-14** Prefer the system-provided open and save views. **Why:** They generally include a search field that searches and filters the whole system. **Kind:** system-behaviour
- **HIG-searching-15** Implement a Quick Look generator if the app produces custom file types. **Why:** Spotlight and other apps can then show previews of the documents. **Kind:** system-behaviour

## Settings (`settings`)
Source: https://developer.apple.com/design/human-interface-guidelines/settings

### Best practices
- **HIG-settings-01** Choose default settings that give the best experience to the largest number of people (for example tune game performance to the device automatically). **Why:** With good defaults people may need no adjustments before they start; people expect apps to "just work". **Kind:** usability
- **HIG-settings-02** Keep the number of settings to a minimum. **Why:** Too many settings make the experience feel less approachable and make any one setting hard to find. **Kind:** usability
- **HIG-settings-03** Make settings reachable in the ways people expect, for example Command-Comma when a physical keyboard is connected, or Esc in a game. **Why:** People often use these standard shortcuts. **Kind:** expectation
- **HIG-settings-04** Do not use settings to ask for setup information obtainable another way (for example detect a connected controller, or whether Dark Mode is on). **Why:** The app can detect it automatically. **Kind:** usability
- **HIG-settings-05** Respect systemwide settings and do not duplicate them in a custom settings area. **Why:** People expect to manage global options (accessibility accommodations, scrolling behaviour, authentication methods) in the system Settings app and expect every app to follow them; duplicates confuse by implying the system settings may not apply to the app, or that the app's version changes other apps too. **Kind:** expectation **Evidence:** AX-13 narrower/broader (Apple's rule covers all system settings, of which Reduce Motion is one); AX-06 narrower/broader (same, for system text size)

### General settings
- **HIG-settings-06** Put general, infrequently changed settings (and account options) in the custom settings area. **Why:** People have to suspend what they are doing to open settings, so it should hold options that do not need changing all the time. **Kind:** usability

### Task-specific options
- **HIG-settings-07** Prefer to let people change task-specific options (showing or hiding parts of a view, reordering, filtering) on the screens they affect rather than in settings. **Why:** There they are discoverable and convenient; a separate settings area detaches the option from its context, forces people to suspend the task and often hides the result until they return. **Kind:** usability

### System settings
- **HIG-settings-08** Add only the most rarely changed options to the system Settings app. **Why:** none stated **Kind:** none
- **HIG-settings-09** If the app has settings in the system Settings app, consider a button in the app that opens them directly. **Why:** none stated **Kind:** none

## Undo and redo (`undo-and-redo`)
Source: https://developer.apple.com/design/human-interface-guidelines/undo-and-redo

### Best practices
- **HIG-undo-and-redo-01** Help people predict what undo and redo will do, for example by describing the result in the alert shown when people shake an iPhone, or in menu item labels such as Undo Typing. **Why:** People tend to undo repeatedly until something changes and may not remember which action is targeted, which can cause unintended changes and frustration. **Kind:** usability
- **HIG-undo-and-redo-02** Show the result of each undo or redo, for example by scrolling to restored content that is offscreen. **Why:** Otherwise people may think nothing happened and repeat the action. **Kind:** usability
- **HIG-undo-and-redo-03** Allow multiple undos without unnecessary limits. **Why:** People generally expect to undo every action since a logical step such as opening a document or saving. **Kind:** expectation
- **HIG-undo-and-redo-04** Consider letting people revert several changes at once: a batch of related adjustments, or everything since opening or saving. **Why:** People are spared undoing each small adjustment individually. **Kind:** usability
- **HIG-undo-and-redo-05** Provide dedicated undo and redo buttons only when necessary. **Why:** People generally expect system-supported ways to undo, such as keyboard shortcuts on iPad or shaking their iPhone. **Kind:** expectation **Evidence:** AX-11 conflicts (AX-11 requires an on-screen control for every shake feature); NG-08 conflicts (unsignified gesture as the main route)
- **HIG-undo-and-redo-06** If dedicated undo and redo buttons matter in your app, use the standard system symbols and place them in a toolbar. **Why:** none stated **Kind:** none
- **HIG-undo-and-redo-07** Undo and redo also help people "explore and experiment safely" while learning; support them for that reason. **Why:** They give easy ways to reverse many kinds of action. **Kind:** usability

### Platform considerations (iOS, iPadOS)
- **HIG-undo-and-redo-08** Do not redefine the standard undo and redo gestures (three-finger swipe, shaking an iPhone). **Why:** Redefining any standard gesture risks confusing people and making the app unpredictable. **Kind:** expectation **Evidence:** AX-10 narrower/broader (the standard gesture is multi-finger; AX-10 asks for a single-tap alternative)
- **HIG-undo-and-redo-09** Describe the operation being undone or redone briefly and precisely, in a word or two. **Why:** The alert title automatically begins with "Undo " or "Redo " (with trailing space), and your text follows it. **Kind:** system-behaviour **Values:** a word or two after the automatic prefix

## Workouts (`workouts`)
Source: https://developer.apple.com/design/human-interface-guidelines/workouts

### Best practices
- **HIG-workouts-01** Do not distract people during a workout with irrelevant information, such as the list of available workouts or other parts of the app. **Why:** People do not need those while working out. **Kind:** usability
- **HIG-workouts-02** Give an active workout a distinct visual appearance, for example a metrics page with live-updating values and a unique layout. **Why:** People like being able to recognise an active session at a glance. **Kind:** usability
- **HIG-workouts-03** Make workout controls (pause, resume, stop) easy to find and tap. **Why:** none stated **Kind:** none **Evidence:** TT-14 agrees (larger targets for use in motion; Apple gives no size)
- **HIG-workouts-04** Give clear feedback when a session starts or stops. **Why:** none stated **Kind:** none
- **HIG-workouts-05** Explain what health information is still recorded when sensor data is unavailable (for example water blocking heart-rate measurement), in language similar to the system Workout app. **Why:** The app can still record data such as distance and calories, and people need to understand that. **Kind:** usability
- **HIG-workouts-06** Show a summary at the end of a session, optionally with Activity rings. **Why:** It confirms the workout is finished and shows what was recorded; rings let people check progress easily. **Kind:** usability
- **HIG-workouts-07** Discard extremely brief sessions, or ask whether to record them. **Why:** none stated **Kind:** none **Values:** a session ending "a few seconds" after starting
- **HIG-workouts-08** Keep text legible for people in motion: large font sizes, high-contrast colours, and layout that makes the most important information easy to read. **Why:** The session involves movement. **Kind:** usability **Evidence:** RT-17 agrees (glanceable text needs to be bigger; Apple gives no size); RT-18 narrower/broader (bigger text alone did not restore reading while walking; Apple also asks for prioritised layout)
- **HIG-workouts-09** Use Activity rings only for their documented purpose. **Why:** They are an Apple-designed element whose colours and meanings match the Activity app. **Kind:** business-policy

## Cross-check against the evidence base

### Conflicts
- **HIG-entering-data-03 vs FI-01.** Apple presents an in-field prompt (placeholder) and an introductory label as interchangeable ways to say what a field needs. FI-01 says placeholder text must never be the only label except in a single-field or simple two-field form.
- **HIG-entering-data-07 vs FI-16 (and FI-15).** Apple states without qualification that choosing from a list is usually easier and more efficient than typing, and recommends pickers and menus. FI-16 reports a mobile experiment in which a scroll-wheel picker was the slowest way to enter far-off dates, and FI-15 limits selection controls by list length (type-ahead for long lists). Apple cites no data.
- **HIG-entering-data-09 vs FI-07.** Apple says to validate "as soon as people enter" values and report problems at once, giving frustration at late correction as the reason. FI-07 agrees on not deferring everything, but its B-graded core is "never while still typing", a distinction Apple does not draw, and its peer-reviewed source found immediate error presentation worst.
- **HIG-launching-02 and HIG-launching-05 vs PF-10.** Apple asserts that a launch screen resembling the first screen gives the impression of a fast, responsive app and that this is its sole function. PF-10 grades the equivalent "placeholders feel faster" claim D (unproven). Apple cites no data.
- **HIG-undo-and-redo-05 and HIG-undo-and-redo-08 vs AX-11, NG-08 and AX-10.** Apple says to add undo/redo buttons only when necessary because people expect shake (iPhone), the three-finger swipe or keyboard shortcuts. AX-11 requires an on-screen control for every shake feature, NG-08 says an unsignified gesture must never be the only route, and AX-10 asks for a single-tap alternative to multi-finger gestures (AX-10 notes unmodified platform gestures are exempt from WCAG 2.5.7).
- **HIG-launching-10 vs AX-11 (tension).** Apple gives launch behaviour for apps that run in only one orientation without discouraging the restriction on this page; AX-11 says not to lock orientation unless essential.

### Sharpens or qualifies an existing entry
- **HIG-loading-02 vs PF-10.** Apple recommends placeholder text, graphics or animations during loading, but its stated reason is that an empty screen is read as a fault, not that placeholders feel faster. This supports using placeholders without the perceived-speed claim PF-10 rejects.
- **HIG-launching-06 vs PF-10.** Apple wants the launch screen nearly identical to the first screen to avoid a flash, which matches PF-10's implication that a placeholder must match the final layout.
- **HIG-entering-data-05 vs FI-13.** Apple says to obscure sensitive input and says nothing about a show/hide control; FI-13 recommends the toggle. Not a contradiction, but Apple gives no support for the toggle.
- **HIG-entering-data-11 vs FI-18.** Apple's mechanism for required data is to keep Next/Continue unavailable until it is entered; FI-18 asks for explicit required and optional marking on fields. Apple gives no reason.
- **HIG-entering-data-02, -04, -07, -08 and HIG-searching-09 vs FI-11, FI-09, FI-17.** Apple agrees in direction (minimise typing through system data, defaults, selection, paste, suggestions) and gives tedium, speed and reduced decision making as reasons, with no figures.
- **HIG-searching-05 vs NG-14.** Apple wants important search in a primary position but offers a dedicated search tab as an acceptable form alongside a visible field in a bottom toolbar; NG-14 prefers an open field and notes sources disagree. Apple gives no reason.
- **HIG-modality-02, -04, -05, -08 vs NG-18.** Apple agrees on an obvious dismiss control (top-toolbar button or swipe down on iOS and iPadOS), short modal tasks, full-screen presentation for complex ones, and one modal at a time. It adds reasons NG-18 lacks: losing track of the suspended task, visual clutter and added "cognitive load". Apple says nothing about a Back action dismissing sheets (NG-09, NG-18).
- **HIG-onboarding-01, -02, -03, -06 and HIG-offering-help-03, -08 vs NG-17.** Apple agrees that a first-launch tutorial should not be relied on and prefers interactive teaching and contextual tips. NG-17's source did not test interactive or contextual help, so Apple's claims that people learn and retain better this way remain unevidenced there.
- **HIG-onboarding-12 and HIG-managing-notifications-15 vs NG-16.** Apple agrees that a permission request should come with its reason and benefits, and adds a timing rule: ask in onboarding only if the app cannot function without the access, otherwise at first use of the feature.
- **HIG-loading-03, -04, -07 vs PF-08, PF-11, PF-01.** Apple agrees on showing progress and filling or bypassing waits, with determinate indicators when duration is known, but its only threshold is "more than a moment or two".
- **HIG-launching-01 vs PF-01.** Apple's bound for launch is that people sometimes will not wait "more than a couple of seconds"; no source or measurement is given.
- **HIG-playing-haptics-02, -04, -06, -07 vs PF-15.** Apple agrees on standard system haptics, haptics as a complement to other feedback, short effects, and letting people turn haptics off. It adds a caution PF-15 lacks: frequent haptics become tiresome (HIG-playing-haptics-05) and can disturb the camera, gyroscope or microphone (HIG-playing-haptics-08). Apple gives no durations.
- **HIG-feedback-03 vs AX-05 and PF-15.** Apple agrees that feedback should not rest on one channel and lists colour, text, sound and haptics together; HIG-playing-audio-22 adds that important information must not rely on sound alone.
- **HIG-drag-and-drop-03, -04 vs AX-10.** Apple agrees that drag actions need alternatives (menu commands, accessibility drag and drop descriptors), giving "inconvenient or impossible" as the reason.
- **HIG-workouts-03, -08 vs TT-14, RT-17, RT-18.** Apple agrees that use in motion needs easy-to-tap controls and large, high-contrast text, with no sizes. Its added instruction to arrange text so the most important information is easiest to read is consistent with RT-18's finding that enlargement alone is not enough.
- **HIG-file-management-12 and HIG-settings-05 vs AX-13, AX-06.** Apple says too much motion can confuse or disorient (no data) and that apps must follow systemwide accessibility settings rather than duplicate them.
- **HIG-offering-help-11 vs RT-09.** Apple's rule for tips (one or two sentences, action-oriented, nothing promotional) agrees with RT-09's concise, objective copy.
- **HIG-charting-data-05 vs AX-04.** Apple extends accessible naming to chart values and components and adds that a visible headline does not replace accessibility labels.

### Specific values that add to an existing entry
- **PF-08 / PF-01:** HIG-playing-video-15 gives "more than two seconds" as the point at which to consider a loading screen with an activity spinner (TV app handoff context). This matches PF-08's roughly 2 s design threshold; Apple gives no source.
- **PF-01:** HIG-launching-01 gives "a couple of seconds" as a tolerance for launch; HIG-loading-07 gives "more than a moment or two" for showing a progress indicator.
- **NG-17:** HIG-offering-help-10 (a feature needing more than three actions is too complex for a tip), HIG-offering-help-11 (one or two sentences), HIG-offering-help-13 (for example one tip every 24 hours), HIG-offering-help-02 (inline help for one- or two-step tasks).
- **NG-18:** HIG-modality-05 names the expected dismissal affordances on iOS and iPadOS (top-toolbar button or swipe down); HIG-modality-09 sets a limit of one alert at a time.
- **AX-11 / NG-08:** HIG-going-full-screen-08 (one swipe to exit by default, optionally two) and HIG-undo-and-redo-08 (three-finger swipe and shake as the standard undo gestures).

### Specific values with no matching evidence entry
- Drag image appears after about three points of movement (HIG-drag-and-drop-13).
- Time Sensitive notifications: event happening now or within an hour (HIG-managing-notifications-11); four interruption levels with the override behaviour listed in HIG-managing-notifications-06 to -09.
- Rating prompts: at least a week or two between requests (HIG-ratings-and-reviews-04); system limit of three prompts per app per 365 days (HIG-ratings-and-reviews-05).
- Live content reachable in no more than one tap; playback started with one tap or none (HIG-live-viewing-apps-02, -03).
- Video playback mode defaults: fill for 2:1 through 2.40:1; fit for 4:3, 16:9, anything up to 2:1, and anything above 2.40:1 (HIG-playing-video-01).
- Document launcher available from iOS 18 and iPadOS 18 (HIG-file-management-08); collaboration options in the share sheet from iOS 16 and iPadOS 16 (HIG-collaboration-and-sharing-04).

### Empirical claims about behaviour for which Apple cites no data
Apple cites no data, study or source for any of the following.
- People "often abandon apps" when forced to sign in before doing anything useful (HIG-managing-accounts-04).
- People "tend to grasp and retain information better" by performing a task than by viewing instructions; context-specific tips help people "learn better" (HIG-onboarding-02, -03).
- People are more likely to complete quick, entertaining onboarding, and less likely to remember when taught too much (HIG-onboarding-05).
- People are more likely to respond positively to rating or purchase prompts after becoming engaged (HIG-onboarding-13); people may be more likely to leave negative feedback if asked to rate too early (HIG-ratings-and-reviews-02); repeated requests may lower opinion of the app (HIG-ratings-and-reviews-04); fewer ratings can discourage downloads (HIG-ratings-and-reviews-06).
- Choosing from a list is usually easier and more efficient than typing, even with a keyboard available (HIG-entering-data-07); defaults reduce decision making and speed entry (HIG-entering-data-04); people get frustrated correcting mistakes after a long form (HIG-entering-data-09).
- People sometimes do not want to wait more than a couple of seconds at launch (HIG-launching-01); a launch screen gives the impression of speed (HIG-launching-02, -05).
- People interpret an empty screen during loading as a problem with the app (HIG-loading-02).
- Alerts lose impact when overused (HIG-feedback-05); people expect actions to succeed and mainly need to hear about failures (HIG-feedback-07).
- Complicated modal tasks make people lose track of the suspended task; multiple modal views add to cognitive load (HIG-modality-02, -08).
- Most people are familiar with drag and drop and try it everywhere (HIG-drag-and-drop-02).
- People tend to be familiar with common chart types; charts draw attention (HIG-charting-data-02, -06).
- Frequent haptics become tiresome; the best haptics go unnoticed but are missed when off (HIG-playing-haptics-05).
- Recent and predictive search suggestions help people search faster and type less (HIG-searching-09).
- Too many settings make an app less approachable and settings harder to find (HIG-settings-02).
- People undo repeatedly until something changes and may not remember which action is targeted (HIG-undo-and-redo-01).
- A custom video player that diverges slightly from the system one causes frustration (HIG-playing-video-03).
- Too much motion can confuse or disorient people (HIG-file-management-12).
- People may think something is wrong if an app does not support multitasking (HIG-multitasking-01).
- A feature needing more than three actions is probably too complicated for a tip (HIG-offering-help-10): a threshold given without data.

## Skipped

No page was skipped in full; all 25 pages contain guidance that applies to iPhone or iPad. The following sections were skipped as specific to other platforms:
- `collaboration-and-sharing`: visionOS and watchOS platform considerations.
- `drag-and-drop`: macOS and visionOS platform considerations; macOS-only details inside general guidelines (force click on Magic Trackpad, the Finder example, multi-app selection).
- `entering-data`: macOS expansion tooltips; the tvOS and visionOS remarks inside the secure-field guideline.
- `feedback`: watchOS guidance on indeterminate progress indicators.
- `file-management`: macOS custom file management and Finder Sync extensions (including the autosave-off guidance); macOS File menu details.
- `going-full-screen`: macOS platform considerations; the visionOS remark about immersive experiences.
- `launching`: tvOS and visionOS platform considerations.
- `loading`: watchOS loading indicator guidance.
- `managing-accounts`: tvOS and watchOS platform considerations.
- `managing-notifications`: watchOS notification settings note.
- `multitasking`: macOS, tvOS and visionOS platform considerations.
- `offering-help`: macOS and visionOS tooltips (including the 60 to 75 character limit).
- `playing-audio`: macOS, tvOS, visionOS (except the cross-platform note on sound-only information) and watchOS platform considerations.
- `playing-haptics`: macOS trackpad patterns and the watchOS haptic set.
- `playing-video`: tvOS, visionOS and watchOS platform considerations; the tvOS-only transport control / content tab guideline in Best practices. The "Integrating with the TV app" section was kept because the page says the TV app is offered on iOS and iPadOS, though some of its wording assumes a remote.
- `printing`: macOS platform considerations and the macOS File menu / toolbar details.
- `settings`: macOS settings window guidance and the watchOS note.
- `undo-and-redo`: macOS Edit menu guidance.
- `workouts`: the first guideline, which is addressed to watchOS fitness apps (workout sessions keeping the app displayed between wrist raises), and the watchOS screen arrangement example.
- Resources, related links, video lists and change logs on every page (no guidance).
