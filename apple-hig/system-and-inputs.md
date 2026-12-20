# Apple HIG: system experiences and inputs

Paraphrased extraction of every iPhone- and iPad-relevant guideline, with Apple's stated reason, from 16 Human Interface Guidelines pages (system experiences and inputs) as downloaded on 2026-12-18; entries marked "fact" record a system behaviour Apple describes rather than an instruction.

## Gestures (`gestures`)
Source: https://developer.apple.com/design/human-interface-guidelines/gestures

### Overview
- **HIG-gestures-01** (fact) Treat tap, swipe and drag as basic gestures that every platform supports, whether made on a touchscreen or on an input device such as a trackpad, mouse or game controller with a touch surface. **Why:** The exact movements differ by platform and input device, but people know what these gestures do and "expect to use them everywhere". **Kind:** expectation **Evidence:** NG-08 broader (NG-08 found awareness high for system gestures but uneven for in-app ones; Apple cites no data)

### Best practices
- **HIG-gestures-02** Give people more than one way to interact, and do not assume a person can perform a particular gesture for a task. **Why:** People often prefer, or need, other inputs such as voice, a keyboard or Switch Control. **Kind:** accessibility **Evidence:** AX-10 broader (Apple asks for an alternative to any gesture, not only multi-finger, path or drag); TT-16 agrees (alternatives to precise touch); NG-08 agrees (alternative route; Apple's reason is ability and preference, not discoverability)
- **HIG-gestures-03** Respond to gestures in ways that match what people expect; for example, tap activates or selects an object. **Why:** People expect most gestures to behave the same whatever the context. **Kind:** expectation **Evidence:** NG-08 agrees (keep a gesture's meaning constant)
- **HIG-gestures-04** Do not use a familiar gesture such as tap or swipe for an action that is unique to your app. **Why:** Same expectation of consistent gesture behaviour across contexts. **Kind:** expectation
- **HIG-gestures-05** Do not invent a unique gesture for a standard action such as activating a button or scrolling a long view. **Why:** Same expectation of consistent gesture behaviour across contexts. **Kind:** expectation
- **HIG-gestures-06** Handle gestures as responsively as possible. **Why:** Useful gestures strengthen the feeling of direct manipulation and give immediate feedback. **Kind:** usability **Evidence:** PF-03 agrees (direct manipulation must track the finger closely; Apple gives no latency value); PF-04 agrees (immediate feedback; no value given)
- **HIG-gestures-07** While a gesture is in progress, give feedback that lets people predict its result and, where needed, shows how far and in what way they must move to complete the action. **Why:** So people can predict the outcome and know what movement is required. **Kind:** usability
- **HIG-gestures-08** Indicate when a gesture is not available, for example when an object is locked in position or a button is unavailable, and make an unavailable state clearly distinct from the available one. **Why:** Without a clear signal, people may conclude the app has frozen or that they are performing the gesture wrongly, "leading to frustration". **Kind:** usability

### Custom gestures
- **HIG-gestures-09** Add custom gestures only when necessary. **Why:** They work best for specialised tasks that people do often and that existing gestures do not cover, as in a game or a drawing app. **Kind:** usability
- **HIG-gestures-10** If you add a custom gesture, make sure it is discoverable, straightforward to perform, distinct from other gestures, and not the only way to perform an important action. **Why:** none stated **Kind:** none **Evidence:** NG-08 agrees (never the only route); AX-15 agrees (gestures need to be discoverable)
- **HIG-gestures-11** Make custom gestures easy to learn: provide moments in the app that help people learn and perform them quickly, and test the interactions in real use. **Why:** none stated beyond helping people learn and perform the gesture quickly. **Kind:** usability **Evidence:** NG-17 narrower (covers only first-launch swipe-through tutorials; Apple does not say when or how to teach)
- **HIG-gestures-12** Treat difficulty in describing a gesture with simple language and graphics as a warning sign. **Why:** It may mean people will find the gesture hard to learn and perform. **Kind:** usability
- **HIG-gestures-13** Use shortcut gestures to supplement standard gestures, never to replace them. **Why:** People still need simple, familiar ways to navigate and act, "even if it means an extra tap or two". **Kind:** expectation **Evidence:** NG-08 agrees (visible control alongside every shortcut gesture)
- **HIG-gestures-14** In an app that navigates a hierarchy of views, keep a Back button in a top toolbar that returns to the previous view with a single tap, even when you also offer a swipe from the side of the screen or window as an accelerator. **Why:** People expect to find the Back button there; the swipe only speeds up the same action. **Kind:** expectation **Evidence:** NG-08 agrees (edge swipe backed by a visible control)
- **HIG-gestures-15** Do not define custom gestures that could conflict with gestures that open system UI; in specific circumstances a game or immersive experience may instead defer the system gesture. **Why:** People expect system controls to work consistently. (Apple's examples are edge swipes in watchOS and a hand roll in visionOS; the page points to the iOS and iPadOS platform considerations but those give no further detail on deferral.) **Kind:** expectation **Evidence:** NG-10 agrees (Android analogue: edge swipe conflicts with the system back gesture)

### Platform considerations: iOS, iPadOS
- **HIG-gestures-16** Support the additional gestures that iOS and iPadOS define beyond the standard set (table below). **Why:** These are gestures "that people expect" on iPhone and iPad. **Kind:** expectation **Values:** see table **Evidence:** AX-10 broader (each multi-finger gesture needs a single-pointer route; Apple's general rule is HIG-gestures-02); AX-11 broader (shake needs an on-screen control)

| Gesture (iOS, iPadOS) | Common action |
| --- | --- |
| Three-finger swipe | Start undo (swipe left); start redo (swipe right) |
| Three-finger pinch | Copy selected text (pinch in); paste copied text (pinch out) |
| Four-finger swipe (iPadOS only) | Switch between apps |
| Shake | Start undo; start redo |

- **HIG-gestures-17** Consider recognising several gestures at the same time if that improves the experience. **Why:** Simultaneous gestures are unlikely to help in nongame apps, but a game may have several onscreen controls, such as a joystick and firing buttons, that people operate together. **Kind:** usability **Evidence:** AX-10 broader (requires a single-pointer alternative, which Apple does not mention here)

### Specifications: standard gestures
- **HIG-gestures-18** Use the system gesture APIs to support the standard gestures listed below, each of which Apple lists as supported in iOS and iPadOS. **Why:** These are "the familiar gestures people use with their devices", across touchscreens and other input devices. **Kind:** expectation **Values:** see table **Evidence:** NG-08 broader (swipe-to-reveal and touch-and-hold are listed as familiar; NG-08 found no controlled data for long press and lower awareness of less common in-app swipes)

| Standard gesture | In iOS and iPadOS | Common action |
| --- | --- | --- |
| Tap | Yes | Activate a control; select an item |
| Swipe | Yes | Reveal actions and controls; dismiss views; scroll |
| Drag | Yes | Move a UI element |
| Touch and hold | Yes | Reveal additional controls or functionality |
| Double tap | Yes | Zoom in; zoom out if already zoomed in (the other actions Apple lists are for Mac touch displays and Apple Watch) |
| Zoom | Yes | Zoom a view; magnify content |
| Rotate | Yes | Rotate a selected item |

## Keyboards (`keyboards`)
Source: https://developer.apple.com/design/human-interface-guidelines/keyboards

### Overview
- **HIG-keyboards-01** (fact) Recognise that people can connect a physical keyboard to any Apple device except Apple Watch, so iPhone and iPad apps may be used with one. **Why:** Apple says iPad users often use a physical keyboard, many games work well with one, and people can prefer one to the virtual keyboard when entering a lot of text. **Kind:** usability **Evidence:** FI-11 agrees (physical keyboards suit long text better than phone typing; Apple cites no data)

### Best practices
- **HIG-keyboards-02** Support Full Keyboard Access when possible, and test it by turning it on in the Accessibility area of Settings. **Why:** It lets people navigate and activate windows, menus, controls and system features with the keyboard alone; it is available in iOS and iPadOS (and macOS, visionOS). **Kind:** accessibility
- **HIG-keyboards-03** On iPadOS, do not build keyboard navigation for controls such as buttons, segmented controls and switches; leave those to Full Keyboard Access. **Why:** iPadOS supports keyboard navigation in text fields, text views and sidebars and offers APIs for collection views and custom views; Full Keyboard Access is the route for activating controls, reaching every onscreen component and performing gesture-based interactions such as drag and drop. **Kind:** system-behaviour
- **HIG-keyboards-04** Respect the standard keyboard shortcuts. **Why:** People expect the shortcuts that work in other apps and across the system to work in yours; Apple says standard shortcuts help people "transfer their knowledge to new experiences". **Kind:** expectation
- **HIG-keyboards-05** For a unique action that people perform often, create a custom shortcut instead of repurposing a standard one. **Why:** People associate the standard shortcut with a different action. **Kind:** expectation
- **HIG-keyboards-06** In a game, keep the standard shortcuts players expect (Apple's example is Command–Q to quit) and let players modify the key bindings. **Why:** Players expect certain standard shortcuts and also expect to adjust bindings to fit their own play style. **Kind:** expectation

### Standard keyboard shortcuts
- **HIG-keyboards-07** In general, do not repurpose standard keyboard shortcuts for custom actions. **Why:** People can become confused when shortcuts they know behave differently. **Kind:** expectation
- **HIG-keyboards-08** Redefine a standard shortcut only when its action makes no sense in your app; for example, an app with no text editing has no need for Italic and could use Command–I for Get Info. **Why:** The standard action has no relevance in that experience. **Kind:** expectation
- **HIG-keyboards-09** Make each standard shortcut in Apple's table perform the action listed for it. **Why:** People expect each of these shortcuts to perform its listed action. **Kind:** expectation **Values:** see source; a long table keyed by primary key (Space, Tab, Esc, Eject, F1–F12, punctuation keys, 3, 4, 8, letters A–Z, arrow keys). Rows include Command-A select all, Command-C copy, Command-X cut, Command-V paste, Command-Z undo, Shift-Command-Z redo, Command-F find, Command-B bold, Command-I italic, Command-U underline, Shift-Tab reverse navigation through controls, Esc cancel the current action, and Command-Period cancel an operation. A second table covers input sources (Control-Space toggles between the current and last input source; Control-Option-Space switches to the next one). Many rows name Mac features (Dock, Force Quit, Dashboard, Eject); the page does not mark which rows apply on iPad.

### Custom keyboard shortcuts
- **HIG-keyboards-10** Define custom shortcuts only for the app-specific commands people use most. **Why:** People value shortcuts for frequent actions, but too many new ones "can make your app seem difficult to learn". **Kind:** usability
- **HIG-keyboards-11** Use modifier keys in the ways people expect: Command while dragging moves items as a group, Shift while drag-resizing keeps the aspect ratio, and holding an arrow key moves the selected item by the smallest app-defined unit until the key is released. **Why:** none stated beyond matching what people expect. **Kind:** expectation
- **HIG-keyboards-12** Prefer Command as the main modifier key in a custom shortcut. **Why:** none stated (a tip adds that Command is usually safe to use as a modifier across keyboards). **Kind:** none
- **HIG-keyboards-13** Prefer Shift as a secondary modifier that complements a related shortcut. **Why:** none stated **Kind:** none
- **HIG-keyboards-14** Use Option sparingly, for less-common commands or power features. **Why:** none stated **Kind:** none
- **HIG-keyboards-15** Avoid Control as a modifier. **Why:** The system uses Control in many systemwide features and shortcuts, such as moving focus or capturing screenshots. **Kind:** system-behaviour
- **HIG-keyboards-16** Do not combine an extra modifier with characters that are not available on all keyboards; if you must use a modifier other than Command, use it only with alphabetic characters. **Why:** Some languages need modifier keys to produce certain characters; on a French keyboard, for example, Option-5 produces "{". **Kind:** system-behaviour
- **HIG-keyboards-17** When a custom shortcut has more than one modifier, list them in this order: Control, Option, Shift, Command. **Why:** none stated **Kind:** none **Values:** order Control, Option, Shift, Command
- **HIG-keyboards-18** Do not add Shift to a shortcut that uses the upper character of a two-character key; list the upper character itself (Command-Question mark, not Shift-Command-Slash). **Why:** People already know they must hold Shift to type the upper character, so naming only that character is clearer. **Kind:** usability
- **HIG-keyboards-19** Let the system localise and mirror your keyboard shortcuts. **Why:** The system automatically localises a shortcut's primary and modifier keys for the connected keyboard and mirrors the shortcut when the app switches to a right-to-left layout. **Kind:** system-behaviour
- **HIG-keyboards-20** Do not create a new shortcut by adding a modifier to an existing shortcut for an unrelated command. **Why:** People are used to Command-Z for undo, so Shift-Command-Z for something unrelated to undo and redo would be confusing. **Kind:** expectation

### Platform considerations
Apple states no additional considerations for iOS or iPadOS. The visionOS subsection is skipped.

## Notifications (`notifications`)
Source: https://developer.apple.com/design/human-interface-guidelines/notifications

### Overview and anatomy
- **HIG-notifications-01** Get people's consent before sending any notification. **Why:** Apple states it as a requirement; after agreeing, people generally use settings to choose notification styles and delivery times for different urgency levels. **Kind:** privacy-trust **Evidence:** NG-16 broader (covers how to ask; Apple here says only that consent is required)
- **HIG-notifications-02** (fact) Expect a notification to appear in different styles depending on platform: a banner or view on the Lock Screen or Home Screen, a badge on the app icon, or an item in Notification Center. **Why:** none stated **Kind:** system-behaviour
- **HIG-notifications-03** (fact) Expect notifications about direct communication, such as calls and messages, to use a distinct interface with prominent contact images or group names in place of the app icon. **Why:** none stated **Kind:** system-behaviour

### Best practices
- **HIG-notifications-04** Keep notifications concise and informative. **Why:** People turn notifications on to get quick updates, so valuable information has to be delivered succinctly. **Kind:** usability **Evidence:** RT-09 agrees (concise copy)
- **HIG-notifications-05** Do not send several notifications for the same thing, even when the person has not responded. **Why:** People deal with notifications when it suits them; repeats fill up Notification Center and people "may turn off all notifications from your app". **Kind:** usability
- **HIG-notifications-06** Do not send a notification that tells people to carry out specific tasks in your app; where simple tasks can be done without opening the app, offer notification actions instead. **Why:** People find such instructions hard to remember once they have dismissed the notification. **Kind:** usability
- **HIG-notifications-07** Show an error message in an alert, not in a notification. **Why:** People know both components, and using the wrong one causes confusion. **Kind:** expectation
- **HIG-notifications-08** When your app is in the foreground, present incoming information in a way that is discoverable but not distracting or invasive, such as incrementing a badge or quietly inserting new data into the current view. **Why:** The system does not show your notifications while your app is in front, though the app still receives the information; a notification about content the person is already viewing would be unnecessary and distracting (Apple's example is Mail adding a message to the unread list). **Kind:** system-behaviour
- **HIG-notifications-09** Do not put sensitive, personal or confidential information in a notification. **Why:** You cannot predict what people will be doing when it arrives, so private information could be seen by others. **Kind:** privacy-trust

### Content
- **HIG-notifications-10** (fact) Expect the system to show a notification's title at the top, where it is most visible; for a communication notification it shows the sender's name there, and for other notifications it shows your app name if you give no title. **Why:** none stated **Kind:** system-behaviour
- **HIG-notifications-11** Write a short title when it gives context for the notification content. **Why:** Brief titles can be read at a glance. **Kind:** usability **Evidence:** RT-10 agrees (short, front-loaded text for anything that may truncate)
- **HIG-notifications-12** Use the title area for useful information such as a headline, event name or email subject. **Why:** The title area is prominent. **Kind:** usability
- **HIG-notifications-13** If you can only offer a generic title for a noncommunication notification (Apple's example is "New Document"), consider letting the system show your app name instead. **Why:** none stated **Kind:** none
- **HIG-notifications-14** Use title-style capitalisation and no ending punctuation in a notification title. **Why:** none stated **Kind:** none
- **HIG-notifications-15** Write succinct, easy-to-read body content using complete sentences, sentence case and proper punctuation. **Why:** none stated **Kind:** none **Evidence:** RT-09 agrees (concise copy)
- **HIG-notifications-16** Do not truncate your message yourself. **Why:** The system truncates automatically when necessary. **Kind:** system-behaviour
- **HIG-notifications-17** Provide generic descriptive body text, in sentence-style capitalisation, for display when notification previews are hidden (Apple's examples: "Friend request", "New comment", "Reminder", "Shipment"). **Why:** People can hide previews for all apps in Settings, in which case the system shows only your app icon and the default title "Notification"; the placeholder gives enough context to decide whether to open the full notification without revealing too much. **Kind:** privacy-trust
- **HIG-notifications-18** Do not include your app name or icon in the notification content. **Why:** The system already shows a large app icon at the leading edge of each notification and, for communication notifications, the sender's contact image badged with a small app icon. **Kind:** system-behaviour **Evidence:** RT-10 agrees (do not spend leading words on the brand name; Apple's reason is duplication, not truncation)
- **HIG-notifications-19** Consider adding a sound, either a custom one or a system alert sound. **Why:** Sound can distinguish your app's notifications and get attention when someone is not looking at the device. **Kind:** usability
- **HIG-notifications-20** Make a custom notification sound short, distinctive and professionally produced. **Why:** none stated **Kind:** none
- **HIG-notifications-21** Do not rely on sound to communicate important information. **Why:** People may not hear it. **Kind:** usability
- **HIG-notifications-22** (fact) Do not plan on a custom vibration: an app cannot programmatically provide a vibration to accompany its alert sound. **Why:** A platform limit, although Apple notes people might want one. **Kind:** system-behaviour

### Notification actions
- **HIG-notifications-23** (fact) A notification can present a customisable detail view with buttons that let people act without opening the app. **Why:** none stated **Kind:** system-behaviour **Values:** up to four buttons
- **HIG-notifications-24** Offer actions that are beneficial and make sense in the context of the notification, preferring common, time-saving tasks. **Why:** Such actions remove the need to open the app. **Kind:** usability
- **HIG-notifications-25** Label each action button with a short, title-case term or phrase that clearly describes the result; leave out the app name and anything extraneous, and write with localisation in mind. **Why:** Brief text avoids truncation. **Kind:** usability **Evidence:** RT-10 agrees (labels that survive truncation)
- **HIG-notifications-26** Do not offer an action that merely opens your app. **Why:** People already expect tapping the notification or its preview to open the app at related content, so a duplicate button clutters the detail view and can confuse. **Kind:** expectation
- **HIG-notifications-27** Prefer nondestructive actions; if a destructive action is unavoidable, give people enough context to avoid unintended consequences. **Why:** To prevent unintended consequences; the system gives actions you mark as destructive a distinct appearance. **Kind:** usability
- **HIG-notifications-28** Give each notification action a simple, recognisable interface icon. **Why:** An icon reinforces the action's meaning, "helping people instantly understand what it does"; the system places it on the trailing side of the action title. **Kind:** usability **Evidence:** NG-07 agrees (icon shown together with a text label)

### Badging
- **HIG-notifications-29** Use a badge only to show how many unread notifications there are, never for other numbers such as weather data, dates and times, stock prices or game scores. **Why:** none stated beyond Apple's definition of a badge as an unread-notification count. **Kind:** none
- **HIG-notifications-30** Do not make a badge the only way you communicate essential information; make important information easy to find as soon as the app opens. **Why:** People can turn badging off for your app and would then miss the message. **Kind:** usability
- **HIG-notifications-31** Keep badges up to date, updating the badge as soon as people open the corresponding notifications. **Why:** Otherwise people think new notifications are waiting and then find they have already seen them all. **Kind:** usability
- **HIG-notifications-32** (fact) Reducing a badge count to zero removes all related notifications from Notification Center. **Why:** none stated **Kind:** system-behaviour
- **HIG-notifications-33** Do not create a custom image or component that imitates the look or behaviour of a badge. **Why:** People who have turned notification badges off become frustrated when they see something that appears to be one. **Kind:** privacy-trust

### Platform considerations
Apple states no additional considerations for iOS or iPadOS. The watchOS subsection (short looks, long looks, double tap) is skipped.

## Widgets (`widgets`)
Source: https://developer.apple.com/design/human-interface-guidelines/widgets

### Overview
- **HIG-widgets-01** (fact) A widget shows timely, glanceable content and offers specific functionality from an app in other contexts, including the Home Screen and Lock Screen of iPhone and iPad. **Why:** Apple says widgets help people organise and personalise their devices and appear in several contexts for a consistent experience across platforms. **Kind:** system-behaviour

### Anatomy
- **HIG-widgets-02** When designing a widget, decide which sizes to support, which contexts (devices and system experiences) it may appear in, and which rendering modes and colour treatments it receives for each size and context. **Why:** Widgets change appearance with the context they appear in and with the person's device customisation. **Kind:** system-behaviour
- **HIG-widgets-03** Consider a custom design for each context instead of relying on the WidgetKit defaults. **Why:** WidgetKit supplies default appearances and treatments for every size, but a custom design can give the best experience for your content in a specific context. **Kind:** usability
- **HIG-widgets-04** (fact) System family widgets appear in these iPhone and iPad contexts and may contain one or more interactive elements: small on iPhone Home Screen, Today View and StandBy, and on iPad Home Screen, Today View and Lock Screen; medium and large on Home Screen and Today View of both; extra large on iPad Home Screen and Today View only; extra large portrait on neither. **Why:** none stated **Kind:** system-behaviour
- **HIG-widgets-05** (fact) Accessory widgets (circular, inline, rectangular) appear on the Lock Screen of iPhone and iPad; the accessory corner size is not supported on either. **Why:** Because of their size, accessory widgets show only a very limited amount of information. **Kind:** system-behaviour
- **HIG-widgets-06** (fact) A widget can appear in full colour, in monochrome with a tint colour, or in a clear translucent style, and the system may apply a tinted or clear appearance to the widget and to its full-colour images, symbols and glyphs. **Why:** The appearance depends on location, device and the person's customisation. **Kind:** system-behaviour
- **HIG-widgets-07** (fact) On the iPhone and iPad Home Screen people choose a light, dark, clear or tinted widget appearance: light and dark are full colour; clear desaturates the widget and adds translucency, highlights and the Liquid Glass material; tinted desaturates the widget and its content and applies the person's chosen tint. **Why:** none stated **Kind:** system-behaviour
- **HIG-widgets-08** (fact) On the Lock Screen, widgets (a small system widget on iPad, accessory widgets on iPhone and iPad) take a monochromatic appearance without a tint colour. **Why:** none stated **Kind:** system-behaviour
- **HIG-widgets-09** (fact) On iPhone in StandBy, a small system widget appears scaled up with its background removed, and the system renders it with a monochromatic red tint when ambient light falls below a threshold. **Why:** none stated **Kind:** system-behaviour
- **HIG-widgets-10** (fact) In the full-colour rendering mode the system shows a system family widget in full colour and does not change the colour of its views; on iPhone it applies on the Home Screen, in Today view and in StandBy (background removed), on iPad on the Home Screen and in Today view. **Why:** none stated **Kind:** system-behaviour
- **HIG-widgets-11** (fact) In the accented rendering mode (Home Screen and Today view on iPhone and iPad) the system removes the widget background, replaces it with a tinted colour effect for a tinted appearance or a Liquid Glass background for a clear appearance, splits the views into an accent group and a primary group, and applies a solid colour to each group. **Why:** none stated **Kind:** system-behaviour
- **HIG-widgets-12** (fact) In the vibrant rendering mode (Lock Screen on iPhone and iPad, and StandBy in Night Mode on iPhone) the system desaturates text, images and gauges and colours the content to suit the Lock Screen background; people can add a Lock Screen tint, and StandBy in low light uses a red tint. **Why:** none stated **Kind:** system-behaviour

### Best practices
- **HIG-widgets-13** Choose simple ideas that relate to your app's main purpose, with timely content and relevant functionality. **Why:** Apple's example: Weather users care most about current highs, lows and conditions, so the Weather widgets put that first. **Kind:** usability
- **HIG-widgets-14** Build a widget that gives quick access to content people want, with meaningful content, useful actions and deep links to key areas of the app. **Why:** People appreciate widgets that do this. **Kind:** usability
- **HIG-widgets-15** Do not make a widget that merely replicates an app icon. **Why:** It adds little value and people "may be less likely to keep it on their screens". **Kind:** usability
- **HIG-widgets-16** Prefer dynamic information that changes through the day, and find ways to keep content fresh. **Why:** If content never seems to change, people may not keep the widget in a prominent place; fresh content invites frequent viewing, even though widgets do not update minute to minute. **Kind:** usability
- **HIG-widgets-17** Look for chances to surprise and delight, such as a special visual treatment in a calendar widget on birthdays or holidays. **Why:** none stated **Kind:** none
- **HIG-widgets-18** Offer a widget in several sizes only when doing so adds value. **Why:** Small widgets typically show one piece of information, while larger sizes can carry further layers of information and actions. **Kind:** usability
- **HIG-widgets-19** Do not simply stretch a smaller widget's content to fill a larger area; one widget in the size that best represents the content matters more than offering every size. **Why:** none stated **Kind:** none
- **HIG-widgets-20** Balance information density. **Why:** A sparse layout can make the widget seem unnecessary, and an overly dense one is less glanceable. **Kind:** usability
- **HIG-widgets-21** Lay out a widget so essential information is available at a glance and further detail is available on a longer look. **Why:** none stated beyond glanceability. **Kind:** usability **Evidence:** RT-17 agrees (glance reading as the design case)
- **HIG-widgets-22** If a layout is too dense, use a larger widget size or replace text with graphics. **Why:** To improve clarity. **Kind:** usability
- **HIG-widgets-23** Show only information directly related to the widget's main purpose, including in larger sizes. **Why:** Larger widgets can hold more data or more detailed visualisations, but should not lose sight of the primary purpose (Apple's example: every Calendar widget size stays centred on upcoming events). **Kind:** usability
- **HIG-widgets-24** Use brand colours, typefaces and stylised glyphs thoughtfully. **Why:** They make the widget recognisable, but should not overpower useful information or make the widget look out of place. **Kind:** aesthetic
- **HIG-widgets-25** Leave out your logo or app icon in most cases; if a logo helps, for example when content comes from several sources, a small one in the top-right corner is enough. **Why:** When brand elements are present, people seldom need a logo or icon to recognise the widget. **Kind:** aesthetic **Values:** small logo, top-right corner
- **HIG-widgets-26** Decide whether the widget shows content automatically or lets people configure what it shows. **Why:** Some widgets need configuration to show what is most useful to the person (Stocks), while others can show recent content automatically (Podcasts). **Kind:** usability
- **HIG-widgets-27** Do not place an element in your app that looks like your widget. **Why:** Something that looks like the widget but behaves differently can confuse people, and they may be less likely to try other ways of interacting with it because they expect widget behaviour. **Kind:** expectation
- **HIG-widgets-28** Tell people when signing in adds functionality, for example with a message like "Sign in to view reservations". **Why:** So people know the widget offers more when they are signed in. **Kind:** usability

### Updating widget content
- **HIG-widgets-29** (fact) Widgets refresh periodically, do not support continuous real-time updates, and are subject to update limits that the system may adjust. **Why:** none stated **Kind:** system-behaviour
- **HIG-widgets-30** Keep the widget up to date, choosing an update frequency from how often the data changes and when people need to see new data. **Why:** To stay relevant and useful; Apple's example is a tidal-conditions widget that is useful with hourly updates although conditions change constantly. **Kind:** usability
- **HIG-widgets-31** If people are likely to check the widget more often than you can update it, consider showing text that says when the data was last updated. **Why:** none stated beyond the update limit. **Kind:** system-behaviour
- **HIG-widgets-32** Let the system refresh dates and times in the widget. **Why:** Update frequency is limited, and system-refreshed dates and times preserve update opportunities. **Kind:** system-behaviour
- **HIG-widgets-33** Show content quickly, and do not hide stale data behind placeholder content. **Why:** none stated **Kind:** none
- **HIG-widgets-34** Use animated transitions to draw attention to data updates. **Why:** Animation lets people know that new information is available or that content is displayed differently; many SwiftUI views animate content updates by default. **Kind:** usability **Values:** standard and custom animations of up to two seconds **Evidence:** PF-14 agrees (animate changes so people can follow them); PF-13 broader (150-400 ms convention for transitions; Apple's two seconds is a ceiling for widget content animation)

### Adding interactivity
- **HIG-widgets-35** (fact) Tapping a widget launches its app; a widget can also contain buttons and toggles that work without launching the app, and any tap outside those controls launches the app. **Why:** none stated **Kind:** system-behaviour
- **HIG-widgets-36** Offer simple, relevant functionality in the widget and keep complexity in the app. **Why:** A useful widget gives an easy way to complete a task or action directly related to its content. **Kind:** usability
- **HIG-widgets-37** Make a widget interaction open the app at the right place by deep linking to the details and actions related to the widget's content. **Why:** People should not have to navigate to the relevant area themselves. **Kind:** usability
- **HIG-widgets-38** Keep an interactive widget glanceable and uncluttered, and avoid app-like layouts even where several links, buttons and toggles would make sense. **Why:** none stated beyond staying glanceable and uncluttered. **Kind:** usability
- **HIG-widgets-39** Size interaction targets so people can tap them with confidence. **Why:** To prevent people from accidentally triggering an unintended interaction. **Kind:** usability **Evidence:** TT-03 broader (gives 44 pt; Apple gives no value on this page)
- **HIG-widgets-40** (fact) An inline accessory widget offers only one tap target. **Why:** none stated **Kind:** system-behaviour **Values:** one tap target

### Choosing margins and padding
- **HIG-widgets-41** Supply content at appropriate sizes, use the values in Specifications and Apple Design Resources for design work, build the production widget in SwiftUI, and let the system resize or scale it. **Why:** Widgets scale to different screens and onscreen areas: iOS resizes content designed for large devices to fit small ones, and iPadOS renders the widget at a large size and then scales it down for the Home Screen. **Kind:** system-behaviour
- **HIG-widgets-42** In general, use the standard widget margin. **Why:** For legibility, and to avoid crowding the edges and a cluttered look. **Kind:** usability **Values:** 16 points for most widgets
- **HIG-widgets-43** Where tighter margins are needed, for example to group content around graphics, buttons or background shapes, use a smaller margin. **Why:** none stated **Kind:** none **Values:** 11 points
- **HIG-widgets-44** (fact) Widgets use smaller margins on the Lock Screen, including in StandBy. **Why:** none stated **Kind:** system-behaviour
- **HIG-widgets-45** Match the corner radius of your content to the widget's corner radius by using a SwiftUI container (ContainerRelativeShape). **Why:** So content looks good inside the widget's rounded corners. **Kind:** aesthetic

### Displaying text in widgets
- **HIG-widgets-46** Prefer the system font, text styles and SF Symbols. **Why:** The system font helps a widget look at home on any platform and makes good text in many weights, styles and sizes easier; SF Symbols align and scale with system-font text. **Kind:** aesthetic
- **HIG-widgets-47** Use a custom font sparingly and make sure it is easy to read at a glance; a custom font for the large text with SF Pro for the smaller text often works. **Why:** Readability at a glance. **Kind:** usability **Evidence:** RT-17 agrees (glance legibility depends on typeface design; system fonts qualify)
- **HIG-widgets-48** Avoid very small font sizes. **Why:** Smaller text "can be too hard for many people to read". **Kind:** usability **Values:** in general 11 points or larger **Evidence:** RT-01 agrees (11 pt floor); RT-17 conflicts (its implication asks for at least 17 pt on glanceable surfaces; Apple's widget floor is 11 pt)
- **HIG-widgets-49** Do not rasterise text; always use text elements and styles. **Why:** So text scales well and VoiceOver can speak the content. **Kind:** accessibility **Evidence:** AX-06 agrees (text must scale)
- **HIG-widgets-50** (fact) In iOS and iPadOS, widgets support Dynamic Type sizes when a system font is chosen with Font or a custom font with custom(_:size:). **Why:** none stated **Kind:** system-behaviour **Values:** Dynamic Type sizes from Large to AX5 **Evidence:** AX-06 agrees (adds the supported range for widgets)

### Using color
- **HIG-widgets-51** Use colour to enhance a widget's appearance without competing with its content. **Why:** Attractive colours draw the eye but should not stop people absorbing the information at a glance. **Kind:** usability
- **HIG-widgets-52** (fact) You can specify, in the asset catalog, the colours the system uses when it generates the widget's editing-mode interface. **Why:** none stated **Kind:** system-behaviour
- **HIG-widgets-53** Do not rely on specific colours to carry meaning; add text and iconography. **Why:** Widgets can be rendered monochromatic, with or without a custom tint colour. **Kind:** system-behaviour **Evidence:** AX-05 agrees (never colour alone; Apple's reason is system recolouring, not colour-vision deficiency)
- **HIG-widgets-54** Use full-colour images judiciously: consider reserving them for media content such as album art, and make them smaller than the widget. **Why:** In tinted or clear appearances the system desaturates full-colour images by default; opting to keep them in full colour draws special attention to the widget and can make it feel as if it does not belong to the platform. **Kind:** aesthetic

### Rendering modes
- **HIG-widgets-55** In full-colour mode, support light and dark appearances: prefer light backgrounds for light and dark backgrounds for dark, and consider semantic system colours or colour variants in the asset catalog. **Why:** Semantic colours adapt automatically to the current appearance. **Kind:** system-behaviour
- **HIG-widgets-56** For accented mode, group the widget's components into an accented group and a primary group. **Why:** Accented rendering divides the view hierarchy into those two groups; on iPhone and iPad the system tints both primary and accented content white. **Kind:** system-behaviour
- **HIG-widgets-57** In vibrant mode, provide enough contrast for legibility. **Why:** Pixel opacity sets the strength of the blurred background-material effect (fully transparent pixels let the material through unchanged) and pixel brightness sets how vibrant content looks on the Lock Screen: brighter greys give more contrast, darker greys less. **Kind:** system-behaviour **Evidence:** AX-01 broader (gives ratios; Apple gives none)
- **HIG-widgets-58** Create assets optimised for vibrant mode: render images, numbers and text at full opacity, use white or light grey for the most prominent content and darker greys for secondary elements, check that images have enough contrast in greyscale, and use opaque greyscale values instead of opacities of white. **Why:** This establishes hierarchy and gives the best vibrant material effect. **Kind:** aesthetic

### Previews and placeholders
- **HIG-widgets-59** Design a realistic preview for the widget gallery, using real data or, if that takes too long to generate or load, realistic simulated data. **Why:** Showing the widget's capabilities and what each type or size provides helps people make an informed decision. **Kind:** usability
- **HIG-widgets-60** Design placeholder content that helps people recognise the widget, combining static interface components with semi-opaque shapes that stand in for dynamic content (rectangles of varying width for lines of text, circles or squares for glyphs and images). **Why:** An installed widget shows placeholder content while its data loads. **Kind:** system-behaviour
- **HIG-widgets-61** Write a succinct widget description that begins with an action verb, avoids phrases referring to the widget itself (such as "This widget shows…"), and uses approachable language and sentence-style capitalisation. **Why:** The gallery shows descriptions to help people understand what each widget does. **Kind:** usability
- **HIG-widgets-62** Group a widget's sizes together and give them a single description. **Why:** So people do not take each size for a different widget, to avoid repetition, and to help people see that each size is a slightly different view of the same content and functionality. **Kind:** usability
- **HIG-widgets-63** Consider giving the gallery's Add button a colour. **Why:** It can help remind people of your brand. **Kind:** aesthetic

### Platform considerations: iOS, iPadOS
- **HIG-widgets-64** Design Lock Screen widgets by the principles for complications as well as those for widgets, and consider designing the two in tandem. **Why:** Lock Screen widgets are functionally similar to watch complications, and a design for one often works for the other. **Kind:** system-behaviour
- **HIG-widgets-65** Give a Lock Screen widget useful information; do not treat it as one more way to launch your app. **Why:** none stated **Kind:** none
- **HIG-widgets-66** (fact) An app can offer Lock Screen widgets in three styles: inline text above the clock, and circular and rectangular shapes below the clock. **Why:** none stated **Kind:** system-behaviour **Values:** three styles
- **HIG-widgets-67** Support the Always-On display on iPhone by using levels of grey with enough contrast and checking that content stays legible. **Why:** Devices with the Always-On display render Lock Screen widgets with reduced luminance. **Kind:** system-behaviour **Evidence:** AX-01 broader (gives ratios; Apple gives none)
- **HIG-widgets-68** Offer a Live Activity, not a widget, when people need real-time updates. **Why:** Widgets do not show real-time information; Live Activities suit tracking a task or event for a limited time with frequent updates. **Kind:** system-behaviour
- **HIG-widgets-69** Develop widgets and Live Activities in tandem and reuse code and design components. **Why:** They use the same underlying frameworks and share design similarities. **Kind:** system-behaviour

### StandBy
- **HIG-widgets-70** (fact) On iPhone in StandBy the system shows small system family widgets side by side, with backgrounds removed and scaled up to fill the Lock Screen. **Why:** none stated **Kind:** system-behaviour **Values:** two widgets side by side
- **HIG-widgets-71** In StandBy, limit the use of rich images or colour to convey meaning; use the extra space to scale up and rearrange text. **Why:** So people can glance at the content "from a greater distance". **Kind:** usability **Evidence:** RT-17 agrees (bigger text for glance reading at distance); AX-05 agrees (do not lean on colour)
- **HIG-widgets-72** Mark the widget's background as removable. **Why:** This ensures the widget can appear in StandBy. **Kind:** system-behaviour

### Apple HomeView
- **HIG-widgets-73** (fact) Small system family widgets from a person's connected iPhone or iPad can be placed on Apple HomeView, where they share the appearance of iPhone widgets; the Modular face is shared by the household (a Calendar widget placed there shows that person's calendar to everyone), while each enrolled member has a personal Home Screen. **Why:** none stated **Kind:** system-behaviour **Values:** Modular face holds up to four widgets; one Modular face per household

### Specifications
- **HIG-widgets-74** Use Apple's iOS widget dimensions as design guidance. **Why:** none stated **Kind:** none **Values:** see source; for portrait screens from 320x568 to 430x932 pt: small 141x141 to 170x170, medium 292x141 to 364x170, large 292x311 to 364x382, circular 68x68 to 76x76, rectangular 153x68 to 172x76, inline 225x26 to 257x26 (accessory sizes N/A at 320x568)
- **HIG-widgets-75** Use Apple's iPadOS widget dimensions as design guidance; each screen size lists a canvas size and a device size. **Why:** iPadOS renders at a larger size and scales down for the Home Screen (see HIG-widgets-41). **Kind:** system-behaviour **Values:** see source; for portrait screens from 768x1024 to 1192x1590 pt, device sizes: small 120x120 to 188x188, medium 260x120 to 412x188, large 260x260 to 412x412, extra large 540x260 to 860x412; canvas sizes: small 141x141 to 188x188, medium 305.5x141 to 412x188, large 305.5x305.5 to 412x412, extra large 634.5x305.5 to 860x412

## Live Activities (`live-activities`)
Source: https://developer.apple.com/design/human-interface-guidelines/live-activities

### Overview
- **HIG-live-activities-01** (fact) A Live Activity lets people follow an activity, event or task at a glance, delivering frequent content and status updates over a few hours and allowing interaction with what is shown. **Why:** Apple positions it as going beyond push notifications. **Kind:** system-behaviour
- **HIG-live-activities-02** (fact) A Live Activity starts on iPhone or iPad and automatically appears on the Lock Screen and Home Screen of both, and in the Dynamic Island and StandBy on iPhone (and on other paired devices). **Why:** none stated **Kind:** system-behaviour

### Anatomy
- **HIG-live-activities-03** Support all four presentations: compact, minimal, expanded and Lock Screen. **Why:** The system picks a presentation, or a combination, for each device and location, and also builds default appearances for other contexts from them. **Kind:** system-behaviour **Values:** four presentations
- **HIG-live-activities-04** (fact) The compact presentation is used in the Dynamic Island when only one Live Activity is active and has two separate elements, one on the leading and one on the trailing side of the TrueDepth camera. **Why:** none stated **Kind:** system-behaviour
- **HIG-live-activities-05** (fact) When several Live Activities are active, the system shows them in the minimal presentation: one attached to the Dynamic Island and a second (and third, where supported) detached, circular or oval depending on content size; a tap opens the app and touch and hold shows the expanded presentation. **Why:** none stated **Kind:** system-behaviour **Values:** up to three in the Dynamic Island
- **HIG-live-activities-06** (fact) The expanded presentation appears when people touch and hold a Live Activity in its compact or minimal presentation. **Why:** none stated **Kind:** system-behaviour
- **HIG-live-activities-07** (fact) The Lock Screen presentation is a banner at the bottom of the Lock Screen; on devices without a Dynamic Island, an alert shows it briefly as a banner over the Home Screen or other apps. **Why:** none stated **Kind:** system-behaviour
- **HIG-live-activities-08** Give the Lock Screen presentation a layout similar to the expanded presentation. **Why:** none stated **Kind:** none
- **HIG-live-activities-09** (fact) On iPhone in StandBy a Live Activity appears in the minimal presentation; tapping it switches to the Lock Screen presentation scaled up to fill the screen, and a custom background colour is extended to the whole screen. **Why:** The extension creates a seamless full-screen design. **Kind:** system-behaviour **Values:** scaled up by 2x

### Best practices
- **HIG-live-activities-10** Offer Live Activities for tasks and events that have a defined beginning and end. **Why:** Apple says they "work best" for short to medium duration activities. **Kind:** usability **Values:** activities that do not exceed eight hours
- **HIG-live-activities-11** Show only the important information people need at a glance, prioritised and concise, not everything. **Why:** A person who wants more can tap the Live Activity to open the app. **Kind:** usability **Evidence:** RT-17 agrees (glance reading; keep to a few words)
- **HIG-live-activities-12** Do not use a Live Activity to show ads or promotions. **Why:** Live Activities exist to keep people informed about ongoing events and tasks, so only information related to those belongs there. **Kind:** business-policy
- **HIG-live-activities-13** Avoid showing sensitive information. **Why:** Live Activities are prominently visible, for example on the Lock Screen or the Always-On display, and "could be viewed by casual observers". **Kind:** privacy-trust
- **HIG-live-activities-14** For content people may consider sensitive or private, show an innocuous summary and let them tap through to the app, or redact the relevant views and let people configure whether sensitive data is shown. **Why:** Same visibility to onlookers. **Kind:** privacy-trust
- **HIG-live-activities-15** Make the Live Activity match your app's visual aesthetic and personality in both dark and light appearances. **Why:** People recognise it more easily and it creates a visual link to the app. **Kind:** aesthetic
- **HIG-live-activities-16** If you include a logo mark, show it without a container, and do not use the whole app icon. **Why:** The mark integrates better with the layout. **Kind:** aesthetic
- **HIG-live-activities-17** Do not add elements to your app that draw attention to the Dynamic Island. **Why:** Your Live Activity is in the Dynamic Island while your app is not in use, and other items can occupy it while your app is open. **Kind:** system-behaviour
- **HIG-live-activities-18** Make text easy to read: use large, heavier-weight text, use small text sparingly, and keep key information legible at a glance. **Why:** Legibility at a glance. **Kind:** usability **Values:** medium weight or higher **Evidence:** RT-17 agrees (large, sturdy text for glance reading; its implication allows Regular weight, Apple asks for medium or higher)

### Creating Live Activity layouts
- **HIG-live-activities-19** Adapt to different screen sizes and presentations by creating layouts and assets for various devices and scale factors, using the Specifications values as guidance. **Why:** Live Activities scale to fit different screens, and the actual onscreen size may vary or change. **Kind:** system-behaviour
- **HIG-live-activities-20** Adjust the size and placement of elements so they fit together and the layout uses only the space it needs. **Why:** To display content clearly and use space efficiently. **Kind:** usability
- **HIG-live-activities-21** Support limited-width presentations by making the compact and minimal presentations fit inside a small circle, using a short abbreviation or a graphic in place of a full text string. **Why:** To avoid truncated text where width is limited, such as the Dynamic Island on iPhone in landscape. **Kind:** system-behaviour **Values:** 28pt-diameter circle
- **HIG-live-activities-22** If limited-width versions of both compact views make no sense, provide a leading view only and leave the trailing view empty. **Why:** The system automatically hides the trailing view. **Kind:** system-behaviour
- **HIG-live-activities-23** Use familiar layouts for custom views, starting from the Apple Design Resources templates with default system margins and recommended text sizes. **Why:** This keeps the Live Activity legible at a glance and consistent with the visual language of its surroundings. **Kind:** usability
- **HIG-live-activities-24** Use even, matching margins between rounded shapes and the edges of the Live Activity. **Why:** For a harmonious fit; it stops elements poking into the rounded shape and "creating visual tension". **Kind:** aesthetic
- **HIG-live-activities-25** For a rounded element near a corner, match the Live Activity's corner radius with ContainerRelativeShape instead of hard-coding a value. **Why:** none stated **Kind:** none
- **HIG-live-activities-26** Keep content compact and snug inside a margin concentric with the outer edge of the Live Activity. **Why:** none stated **Kind:** none
- **HIG-live-activities-27** Separate a block of content with an inset container shape or a thick line, and do not draw content all the way to the edge of the Dynamic Island. **Why:** none stated **Kind:** none
- **HIG-live-activities-28** (tip) To align nonrounded content in the rounded corners, try blurring that content in your drawing tool. **Why:** Blurred content can make it easier to find the position that best follows the outer perimeter. **Kind:** aesthetic
- **HIG-live-activities-29** Change the height of the Live Activity dynamically on the Lock Screen and in the expanded presentation: shorter when there is less to show, taller when more becomes available. **Why:** So it uses only the space its content needs (Apple's example is a rideshare activity that grows once a driver is found). **Kind:** aesthetic

### Choosing colors
- **HIG-live-activities-30** (fact) Background colours cannot be customised for the compact, minimal and expanded presentations, but can be for the Lock Screen presentation. **Why:** none stated **Kind:** system-behaviour
- **HIG-live-activities-31** If you set a custom background colour or image for the Lock Screen presentation, ensure sufficient contrast, especially for tint colours. **Why:** Devices with an Always-On display show it at reduced luminance. **Kind:** usability **Evidence:** AX-01 broader (gives ratios; Apple gives none)
- **HIG-live-activities-32** Use colour to express your app's character and identity; consider bold colours for text and objects. **Why:** Live Activities in the Dynamic Island sit on an opaque black background; bold colours make yours recognisable at a glance, distinct from other Live Activities, and can reinforce relationships between its elements. **Kind:** aesthetic
- **HIG-live-activities-33** Tint the key line so it matches the colour of the other elements in your Live Activity. **Why:** On a dark background, such as in Dark Mode, a key line is drawn around the Dynamic Island to separate it from other content. **Kind:** aesthetic

### Adding transitions and animating content updates
- **HIG-live-activities-34** (fact) Besides extending and contracting transitions, Live Activities use system and custom animations with a capped duration, and the system performs no animations on Always-On displays at reduced luminance. **Why:** none stated **Kind:** system-behaviour **Values:** maximum duration of two seconds **Evidence:** PF-13 broader (150-400 ms convention; Apple's two seconds is a ceiling, not a recommendation)
- **HIG-live-activities-35** Use animation to reinforce the information and draw attention to updates, by moving elements, using the default content-replace transition, or building custom transitions from scale, opacity and movement. **Why:** To reinforce what is being communicated and bring attention to updates (examples: numeric transitions for score changes, fading a timer at zero). **Kind:** usability **Evidence:** PF-14 agrees (animate changes so people can track them)
- **HIG-live-activities-36** Animate layout changes, keeping as much of the existing layout as possible by moving existing elements to their new positions instead of removing them and animating them back in. **Why:** none stated **Kind:** none **Evidence:** PF-14 agrees (the same element stays visibly continuous across a layout change)
- **HIG-live-activities-37** Try to avoid overlapping elements during a transition; where needed, animate an element out and back in at its new position, and in lists animate only the element that moves while fading the others. **Why:** To avoid collisions with other parts of the transition. **Kind:** aesthetic

### Offering interactivity
- **HIG-live-activities-38** Make a tap on the Live Activity open your app at the right location, with the related details and actions. **Why:** People should not have to navigate to find the relevant information. **Kind:** usability
- **HIG-live-activities-39** Keep to simple, direct actions: include interactive elements only for essential functionality directly related to the Live Activity that people activate once or pause and resume, such as music playback, workouts or live audio recording. **Why:** Buttons and toggles occupy space that could otherwise show useful information. **Kind:** usability
- **HIG-live-activities-40** If you offer interactivity, prefer limiting it to a single element. **Why:** It helps people avoid tapping the wrong control by accident. **Kind:** usability **Values:** a single interactive element
- **HIG-live-activities-41** Consider a button or toggle that lets people respond when an update is something they could act on, such as contacting the driver while waiting for a ride. **Why:** none stated **Kind:** none

### Starting, updating, and ending a Live Activity
- **HIG-live-activities-42** Start Live Activities at appropriate times. **Why:** People expect one to start, even automatically, for a task at hand or at a specific time (after a food order or rideshare request, or when a favourite team's match begins), but one that appears unexpectedly "can be surprising or even unwanted". **Kind:** expectation
- **HIG-live-activities-43** Make it easy to turn a Live Activity off in your app, for example with a control in the app view that corresponds to the activity (such as unfollowing a game or team). **Why:** If people cannot easily control Live Activities from the app, they may turn Live Activities off altogether in Settings. **Kind:** usability
- **HIG-live-activities-44** Offer an App Shortcut that starts your Live Activity. **Why:** App Shortcuts expose functionality to the system in various contexts; for example, people can then start the Live Activity from the Action button on iPhone. **Kind:** system-behaviour
- **HIG-live-activities-45** Update a Live Activity only when new content is available, keeping the display unchanged while the underlying content or status is unchanged. **Why:** none stated **Kind:** none
- **HIG-live-activities-46** Alert people only for essential updates that need their attention, and avoid alerting too often or for updates that are not crucial. **Why:** An alert lights up the screen, plays the notification sound by default, and shows the expanded presentation in the Dynamic Island or a banner on devices without one; restraint keeps the Live Activity valuable. **Kind:** usability
- **HIG-live-activities-47** Do not send push notifications alongside a Live Activity for the same updates. **Why:** Stated only as part of keeping Live Activities valuable and not over-alerting. **Kind:** usability
- **HIG-live-activities-48** Let people follow several events in one Live Activity that uses a dynamic layout and rotates through events. **Why:** People then do not have to jump between separate Live Activities. **Kind:** usability
- **HIG-live-activities-49** Always end a Live Activity immediately when the task or event ends. **Why:** none stated; Apple notes that on ending, the system removes it from the Dynamic Island at once while it can stay on the Lock Screen. **Kind:** system-behaviour **Values:** remains on the Lock Screen for up to four hours
- **HIG-live-activities-50** Consider a custom dismissal time proportional to the Live Activity's duration. **Why:** A closing summary may be relevant only briefly after the activity ends (Apple's example: a ride summary kept for 30 minutes so people can review it and tip). **Kind:** usability **Values:** in most cases 15 to 30 minutes

### Presentation
- **HIG-live-activities-51** Create layouts that best support each place the Live Activity appears, covering all locations, devices and appearances. **Why:** It appears across systems at different dimensions. **Kind:** system-behaviour
- **HIG-live-activities-52** Start with the iPhone design, creating standard designs for each presentation, then refine with custom layouts for specific contexts such as iPhone in StandBy. **Why:** none stated **Kind:** none

### Compact presentation
- **HIG-live-activities-53** In the compact presentation, show the most important information: dynamic, up to date, essential and easy to understand (for example two team logos and the score). **Why:** none stated beyond the presentation's limited space. **Kind:** usability
- **HIG-live-activities-54** Design the leading and trailing compact elements to read as one piece of information, with consistent colour and typography. **Why:** The TrueDepth camera separates the two elements, and consistency creates a connection between them. **Kind:** usability
- **HIG-live-activities-55** Keep compact content as narrow as possible and snug against the TrueDepth camera, with no padding between content and camera. **Why:** To avoid obscuring key information in the status bar. **Kind:** usability
- **HIG-live-activities-56** Keep the compact layout balanced with similarly sized leading and trailing views, for example by using shortened units or less precise data. **Why:** To maintain appropriate width and balance. **Kind:** aesthetic
- **HIG-live-activities-57** Open the app directly at the related details when people tap a compact Live Activity, and make the leading and trailing elements link to the same screen. **Why:** none stated **Kind:** none

### Minimal presentation
- **HIG-live-activities-58** Make the Live Activity recognisable in the minimal presentation, showing updated information where possible instead of only a logo (Apple's example: Timer shows remaining time, not a static icon). **Why:** People need to recognise the app quickly. **Kind:** usability

### Expanded presentation
- **HIG-live-activities-59** Keep the relative placement of elements the same between presentations so that information and layout expand predictably. **Why:** The expanded presentation is an enlarged version of the compact or minimal one, and consistent placement gives a coherent layout. **Kind:** usability
- **HIG-live-activities-60** Wrap expanded content tightly around the TrueDepth camera and avoid leaving much room around it. **Why:** It uses space more efficiently and helps "diminish the camera's presence". **Kind:** aesthetic

### Lock Screen presentation
- **HIG-live-activities-61** Do not replicate notification layouts; create a layout specific to the Live Activity's information. **Why:** none stated **Kind:** none
- **HIG-live-activities-62** Choose colours that work on a personalised Lock Screen, using custom background or tint colours and opacity sparingly. **Why:** People customise the Lock Screen with wallpapers, tint colours and widgets, and the Live Activity should fit that look while staying legible. **Kind:** aesthetic
- **HIG-live-activities-63** Check that design, assets and colours give enough contrast in Dark Mode and on an Always-On display; with a custom background colour, pick one that works in both appearances or one per appearance, and verify on an Always-On device. **Why:** By default the Lock Screen Live Activity uses a light background in the light appearance and a dark one in the dark appearance, and the system adapts colours as needed at reduced luminance. **Kind:** system-behaviour **Evidence:** AX-01 broader (gives ratios; Apple gives none)
- **HIG-live-activities-64** Verify the colour of the system-generated dismiss button and adjust it if needed. **Why:** The system generates a matching dismiss button automatically from the Live Activity's background and foreground colours. **Kind:** system-behaviour
- **HIG-live-activities-65** Use the standard layout margin on the Lock Screen; tighter margins can suit graphics or buttons, but avoid crowding the edges. **Why:** The standard margin aligns the design with notifications, and crowding creates a cluttered look. **Kind:** aesthetic **Values:** 14 points

### StandBy presentation
- **HIG-live-activities-66** Update your layout for StandBy: check that assets look good at the larger scale and consider a custom layout that uses the extra space. **Why:** The presentation is scaled up in StandBy. **Kind:** system-behaviour
- **HIG-live-activities-67** Consider using the default background colour in StandBy. **Why:** It blends the Live Activity with the device bezel, gives a softer look that fits the surroundings, and lets the system scale the Live Activity slightly larger because no margins around the TrueDepth camera are needed. **Kind:** aesthetic
- **HIG-live-activities-68** In StandBy, use standard margins and do not extend graphic elements to the edge of the screen. **Why:** Without standard margins, content is cut off as the Live Activity extends, "making it feel broken". **Kind:** aesthetic
- **HIG-live-activities-69** Verify your design in Night Mode and check that its colours keep enough contrast. **Why:** In Night Mode the system applies a red tint to the Live Activity. **Kind:** system-behaviour

### Specifications
- **HIG-live-activities-70** Use Apple's iOS Live Activity dimensions as design guidance. **Why:** none stated **Kind:** none **Values:** in points; screen 430x932: compact leading and trailing 62.33x36.67, minimal 36.67–45x36.67, expanded 408x84–160, Lock Screen 408x84–160, limited width 28x28; screen 393x852: compact 52.33x36.67, minimal 36.67–45x36.67, expanded 371x84–160, Lock Screen 371x84–160, limited width 28x28
- **HIG-live-activities-71** Use Apple's iPadOS Live Activity dimensions as design guidance. **Why:** none stated **Kind:** none **Values:** in points; Lock Screen 500x84–160 on a 1366x1024 screen, and 425x84–160 on 1194x834, 1012x834, 1080x810 and 1024x768 screens

### Platform considerations
Apple states no additional considerations for iOS or iPadOS. The CarPlay section, the macOS and watchOS subsections, and the CarPlay and watchOS dimension tables are skipped.

## App Shortcuts (`app-shortcuts`)
Source: https://developer.apple.com/design/human-interface-guidelines/app-shortcuts

### Overview
- **HIG-app-shortcuts-01** (fact) An App Shortcut exposes an app's key functions or content across the system: through Siri, Spotlight and the Shortcuts app, through the Action button on iPhone, and by squeezing Apple Pencil. **Why:** none stated **Kind:** system-behaviour
- **HIG-app-shortcuts-02** (fact) App Shortcuts are available as soon as installation finishes, before the app is first opened, and can later reflect the person's choices (as FaceTime does for recent contacts). **Why:** They are part of the app itself. **Kind:** system-behaviour
- **HIG-app-shortcuts-03** (fact) Each App Shortcut is built from one or more App Intents actions that together represent the steps of a task, and the number per app is capped. **Why:** none stated **Kind:** system-behaviour **Values:** up to 10 App Shortcuts per app
- **HIG-app-shortcuts-04** (fact) When an app exposes actions with App Intents, people can also build their own custom shortcuts from those actions in the Shortcuts app. **Why:** Custom shortcuts let people configure how actions behave and build workflows across several apps. **Kind:** system-behaviour

### Best practices
- **HIG-app-shortcuts-05** To surface common kinds of app functionality across the system, consider adopting app schemas instead of App Shortcuts. **Why:** Apps in common domains can make actions and content available to Apple Intelligence, so that on supported devices Siri and other system experiences surface app features contextually without individual App Shortcuts. **Kind:** system-behaviour
- **HIG-app-shortcuts-06** Use App Shortcuts to expose unique features or custom content in areas app schemas do not cover. **Why:** none stated **Kind:** none
- **HIG-app-shortcuts-07** Offer App Shortcuts for your app's most common and important tasks. **Why:** Straightforward tasks that can be finished without leaving the current context work best, though a shortcut may open the app when that makes a multistep task easier. **Kind:** usability
- **HIG-app-shortcuts-08** Add flexibility by letting people choose from a set of options, where it makes sense (Apple's example: "Start [morning, daily, sleep] meditation"). **Why:** none stated beyond flexibility. **Kind:** usability **Values:** a single optional parameter
- **HIG-app-shortcuts-09** Make the parameter options predictable and familiar. **Why:** People will not have the list in front of them to refer to. **Kind:** usability
- **HIG-app-shortcuts-10** When a request leaves out optional information, ask for clarification, for example by suggesting the option used most recently or one that fits the time of day. **Why:** none stated **Kind:** none
- **HIG-app-shortcuts-11** If one option is the most likely, consider presenting it as the default with a short list of alternatives. **Why:** none stated **Kind:** none
- **HIG-app-shortcuts-12** Keep voice interactions simple. **Why:** A phrase that feels too complicated when spoken aloud is probably too hard to remember or say correctly. **Kind:** usability
- **HIG-app-shortcuts-13** If further information is absolutely required, ask for it in a later step instead of adding a second parameter to the phrase. **Why:** Same reason: a phrase with two apparent parameters is too complicated to remember and say. **Kind:** usability
- **HIG-app-shortcuts-14** Make App Shortcuts discoverable in your app, for example with occasional tips shown when people perform common actions. **Why:** People are most likely to remember and use App Shortcuts for tasks they do often, once they know a shortcut exists. **Kind:** usability **Evidence:** NG-17 agrees (teach at the point of use, not in a first-launch tutorial; Apple cites no data)

### Responding to App Shortcuts
- **HIG-app-shortcuts-15** Respond with a snippet when a custom view needs to show static information or dialog options, such as the weather at a location or an order confirmation. **Why:** none stated beyond fit. **Kind:** none
- **HIG-app-shortcuts-16** Respond with a Live Activity for information that stays relevant and changes over a period, such as timers and countdowns shown until an event completes. **Why:** Live Activities give continuous access to such information. **Kind:** system-behaviour
- **HIG-app-shortcuts-17** Put all critical information in the full dialogue text of the App Shortcut. **Why:** Responses can arrive on audio-only devices such as AirPods and HomePod, and people may not always be able to see the screen. **Kind:** usability

### Editorial guidelines
- **HIG-app-shortcuts-18** Provide brief, memorable activation phrases and natural variants. **Why:** The phrase, or a variant you define, is what people say to Siri to run the shortcut, and brevity makes it easier to remember. **Kind:** usability
- **HIG-app-shortcuts-19** Include your app name in each activation phrase; you can be creative with how (Keynote accepts both "Create a Keynote" and "Add a new presentation in Keynote"). **Why:** Apple states it as a requirement. **Kind:** system-behaviour
- **HIG-app-shortcuts-20** When referring to App Shortcuts or the Shortcuts app, use title case and keep "Shortcuts" plural. **Why:** none stated **Kind:** none
- **HIG-app-shortcuts-21** When referring to individual shortcuts (not App Shortcuts or the Shortcuts app), use lowercase. **Why:** none stated **Kind:** none

### Platform considerations: iOS, iPadOS
- **HIG-app-shortcuts-22** (fact) App Shortcuts can appear in the Top Hit area of Spotlight when people search for your app, or in the Shortcuts area below it, each with an SF Symbol you choose or a preview image of the item it links to. **Why:** none stated **Kind:** system-behaviour
- **HIG-app-shortcuts-23** Order App Shortcuts by importance, most generally useful first. **Why:** Your order sets how they first appear in Spotlight and the Shortcuts app; once people use them, the system reprioritises by frequency of use. **Kind:** system-behaviour

## Controls (`controls`)
Source: https://developer.apple.com/design/human-interface-guidelines/controls

### Overview and anatomy
- **HIG-controls-01** (fact) A control is a button or toggle that gives quick access to an app feature from Control Center, the Lock Screen or the Action button: a control button performs an action, links to a specific area of the app, or launches a camera experience on a locked device; a control toggle switches between two states. **Why:** none stated **Kind:** system-behaviour
- **HIG-controls-02** (fact) People add controls by pressing and holding an empty area of Control Center, by customising the Lock Screen, or by configuring the Action button in Settings. **Why:** none stated **Kind:** system-behaviour
- **HIG-controls-03** (fact) A control has a symbol, a title and optionally a value; Control Center shows the symbol and, at larger sizes, the title and value; the Lock Screen shows only the symbol; pressing and holding an Action button with a control assigned shows the symbol, and the value if present, in the Dynamic Island. **Why:** none stated **Kind:** system-behaviour

### Best practices
- **HIG-controls-04** Offer controls for the actions that give the most benefit without launching the app; Apple's example is starting a Live Activity from a control. **Why:** It is an easy, seamless experience that keeps someone informed about progress without navigating to the app. **Kind:** usability
- **HIG-controls-05** Update a control when someone interacts with it, when an action completes, or remotely with a push notification. **Why:** So its contents accurately reflect state and show whether an action is still in progress. **Kind:** usability **Evidence:** PF-08 agrees (show that an operation is in progress)
- **HIG-controls-06** Choose a descriptive symbol that suggests what the control does. **Why:** Depending on where the control is added, the title and value may not be shown, so the symbol has to convey enough on its own. **Kind:** system-behaviour **Evidence:** NG-07 conflicts (in part: NG-07 asks for a text label on icons; here the system shows the control icon-only on the Lock Screen and at small Control Center sizes)
- **HIG-controls-07** For a control toggle, provide a symbol for both the on and the off state (for example `door.garage.open` and `door.garage.closed`). **Why:** none stated **Kind:** none
- **HIG-controls-08** Use symbol animations to highlight state changes: animate a toggle's transition between on and off, and for a button whose action takes time, animate indefinitely while it runs and stop when it completes. **Why:** To highlight the change of state. **Kind:** usability **Evidence:** PF-08 agrees (indicate an action in progress)
- **HIG-controls-09** Select a tint colour that works with your app's brand. **Why:** The system applies the tint to a toggle's symbol in its on state, and uses it for the value and symbol in the Dynamic Island when the control is run from the Action button. **Kind:** aesthetic
- **HIG-controls-10** If a control needs configuration, such as choosing which light to switch, prompt people to complete it when they first add the control. **Why:** The system needs that information to perform the action; people can reconfigure the control at any time. **Kind:** usability
- **HIG-controls-11** Provide hint text for the Action button, built from verbs. **Why:** When someone presses the Action button, the system shows the hint text to help them understand what a press and hold will do. **Kind:** usability
- **HIG-controls-12** If the control's title or value can vary, include a placeholder. **Why:** The placeholder tells people what the control does when title and value are situational; the system shows it in the controls gallery and before the control is assigned to the Action button. **Kind:** usability
- **HIG-controls-13** Hide sensitive information when the device is locked by having the system redact the title and value, and specify whether the symbol state should be redacted too (the symbol is then shown in its off state). **Why:** To hide personal or security-related information. **Kind:** privacy-trust
- **HIG-controls-14** Require authentication for actions that affect security, such as locking or unlocking a house door or starting a car. **Why:** These actions affect security, so people should have to unlock the device first. **Kind:** privacy-trust

### Camera experiences on a locked device
- **HIG-controls-15** (fact) An app that supports camera capture can offer a control that opens its camera experience directly while the device is locked; for anything beyond capture, the person must authenticate and unlock the device. **Why:** none stated **Kind:** system-behaviour **Values:** starting with iOS 18
- **HIG-controls-16** Use the same camera UI in the app and in the locked camera experience. **Why:** Shared UI draws on people's familiarity with the app and makes the handoff seamless when someone captures content and then taps to do more, such as posting or editing. **Kind:** expectation
- **HIG-controls-17** Provide instructions for adding the control that launches the camera experience. **Why:** To help people understand how to add it. **Kind:** usability

### Platform considerations
Apple states no additional considerations for iOS or iPadOS.

## Snippets (`snippets`)
Source: https://developer.apple.com/design/human-interface-guidelines/snippets

### Overview and anatomy
- **HIG-snippets-01** (fact) A snippet is a compact view shown in response to an action taken with Siri, Spotlight or the Shortcuts app; a confirmation snippet lets people confirm or cancel (and may include options affecting the result), a result snippet gives information needing no further action, and an app intent that shows a snippet always shows a result while confirmation is optional. **Why:** none stated **Kind:** system-behaviour **Values:** two snippet types
- **HIG-snippets-02** (fact) A snippet consists of dialogue (spoken by Siri, with its text placed above the custom view by default), a custom view that may contain buttons, and system-provided buttons: Cancel plus a primary button with a customisable label on a confirmation snippet, and a single Done button on a result snippet. **Why:** none stated **Kind:** system-behaviour

### Best practices
- **HIG-snippets-03** Ensure legibility by checking contrast between the snippet's custom content and the system-provided background in both light and dark appearances. **Why:** It clarifies the layout and helps people interpret the snippet "quickly and reliably". **Kind:** usability **Evidence:** AX-01 broader (gives ratios; Apple gives none)
- **HIG-snippets-04** Keep consistent margins for content within the snippet view. **Why:** Same reason: a clearer layout that is interpreted quickly and reliably. **Kind:** usability
- **HIG-snippets-05** Keep snippet content concise, short and easily legible. **Why:** Snippets exist for lightweight, quick interactions. **Kind:** usability **Evidence:** RT-09 agrees (concise copy)
- **HIG-snippets-06** Keep custom views within the maximum height. **Why:** So that all content is visible. **Kind:** system-behaviour **Values:** no taller than 400 points
- **HIG-snippets-07** When deciding how much text to include, allow for larger text sizes. **Why:** Fonts are drawn at different sizes according to the person's preferred text size setting. **Kind:** accessibility **Evidence:** AX-06 agrees (content must survive text scaling)
- **HIG-snippets-08** If a result snippet needs more detail, deep-link to the content in your app instead of putting it in the custom view. **Why:** none stated beyond keeping the snippet concise. **Kind:** usability
- **HIG-snippets-09** Choose a descriptive label for a confirmation snippet's primary button, from the system-provided names or a custom one (for ordering coffee, "Order" in preference to "OK" or "Proceed"). **Why:** A descriptive label is clearer. **Kind:** usability **Values:** system default label is "Continue"
- **HIG-snippets-10** Convey a snippet's purpose through the custom view, not through the dialogue text; prefer to omit the dialogue text from the visual presentation. **Why:** The spoken dialogue is essential when someone is not looking at the screen, but the visual should carry the information itself. **Kind:** usability

### Platform considerations
Apple states no additional considerations for iOS or iPadOS.

## Action button (`action-button`)
Source: https://developer.apple.com/design/human-interface-guidelines/action-button

### Overview
- **HIG-action-button-01** (fact) On supported iPhone models the Action button runs an App Shortcut or a system function such as the flashlight; people choose its function during device setup and can change it in Settings, and a press runs an assigned App Shortcut much as Siri or Spotlight would. It is not supported in iPadOS. **Why:** none stated **Kind:** system-behaviour
- **HIG-action-button-02** Treat the Action button as another way for someone to reach quickly a function they use regularly. **Why:** none stated **Kind:** none

### Best practices
- **HIG-action-button-03** Support the Action button with a set of your app's essential functions (Apple's example: "Start Egg Timer" in a cooking app). **Why:** These are the actions people may want to start with a button press. **Kind:** usability
- **HIG-action-button-04** Do not offer an App Shortcut whose only job is to open your app. **Why:** The system already provides that function, and the app icon and widgets give people other quick ways to open the app. **Kind:** system-behaviour
- **HIG-action-button-05** Write a short label for each action in title-style capitalisation, beginning with a verb, in the present tense, without articles or prepositions ("Start Race", not "Started Race" or "Start the Race"). **Why:** People see these labels in Settings when they configure the Action button. **Kind:** usability **Values:** maximum of three words **Evidence:** RT-10 agrees (short labels led by the distinguishing word)
- **HIG-action-button-06** Let the system show people how to use the Action button with your app, and do not create content that repeats the guidance in Settings or other system-provided usage tips. **Why:** When you support the Action button, the system automatically helps people configure it for one of your app's functions. **Kind:** system-behaviour

### Platform considerations: iOS
- **HIG-action-button-07** Let people use your actions without leaving their current context, using lightweight multitasking such as Live Activities and custom snippets (Apple's example: "Set Timer" asks for a duration and starts a Live Activity without opening Clock). **Why:** none stated beyond providing the function without opening the app. **Kind:** usability

## Apple Pencil and Scribble (`apple-pencil-and-scribble`)
Source: https://developer.apple.com/design/human-interface-guidelines/apple-pencil-and-scribble

Applies to iPadOS only; Apple lists the page as not supported in iOS.

### Best practices
- **HIG-apple-pencil-and-scribble-01** Support the behaviours people intuitively expect from a marking instrument, such as writing in the margins of a document. **Why:** Most people have long experience with real marking tools, and that experience shapes what they expect and attempt with Apple Pencil. **Kind:** expectation
- **HIG-apple-pencil-and-scribble-02** Let people choose when to switch between Apple Pencil and finger; if the app supports Pencil for marking, make its controls respond to Pencil too. **Why:** Otherwise people must switch to a finger to operate controls, and a control that ignores Pencil can seem unresponsive, "giving the impression of a malfunction or low battery". (Scribble itself accepts only Pencil input.) **Kind:** usability
- **HIG-apple-pencil-and-scribble-03** Let people make a mark the moment Apple Pencil touches the screen, without first tapping a button or entering a special mode. **Why:** Putting Pencil to screen should mirror putting a pencil to paper. **Kind:** expectation
- **HIG-apple-pencil-and-scribble-04** Respond to how people use Apple Pencil by using tilt (altitude), force (pressure), orientation (azimuth) and barrel roll to affect strokes, for example in thickness and intensity. **Why:** It helps people express themselves. **Kind:** usability
- **HIG-apple-pencil-and-scribble-05** Keep pressure responses simple and intuitive, mapping pressure to continuous properties such as ink opacity or brush size. **Why:** Varying a continuous property with pressure "feels natural". **Kind:** expectation
- **HIG-apple-pencil-and-scribble-06** Give visual feedback that shows a direct connection with content: Pencil should appear to manipulate what it touches directly and immediately, and should not appear to trigger disconnected actions or affect content elsewhere on the screen. **Why:** none stated beyond conveying the direct connection. **Kind:** usability **Evidence:** PF-03 agrees (stylus content must follow the tip without visible lag; Apple gives no value)
- **HIG-apple-pencil-and-scribble-07** Design for both left- and right-handed use: avoid placing controls where either hand may cover them, and consider letting people reposition controls that might be covered. **Why:** A hand can obscure controls. **Kind:** usability **Evidence:** TT-09 agrees (do not optimise layouts for the right hand only)

### Hover
- **HIG-apple-pencil-and-scribble-08** Use hover to help people predict what will happen when Pencil touches the screen, for example a preview of the size and colour of the mark the current tool will make. **Why:** To let people predict the result. **Kind:** usability
- **HIG-apple-pencil-and-scribble-09** As far as possible, do not keep changing the hover preview as Pencil moves closer to or farther from the screen. **Why:** A preview that varies with height is unlikely to clarify the mark, and frequent visual changes "can be very distracting". **Kind:** usability
- **HIG-apple-pencil-and-scribble-10** Do not use hover to initiate an action. **Why:** Hovering is relatively imprecise and people do not think about the exact distance to the display, so they could trigger an action, possibly a destructive one, merely by holding Pencil near the screen. **Kind:** usability
- **HIG-apple-pencil-and-scribble-11** For dynamic properties such as opacity or flow, show a preview value near the middle of the range. **Why:** The extremes are hard to depict: a maximum-pressure preview could cover the area being marked, and a minimum-pressure one could be hard to detect or invisible, making the preview inaccurate. **Kind:** usability
- **HIG-apple-pencil-and-scribble-12** Consider using hover to support relevant interactions close to where people are marking, such as a contextual menu of tool sizes shown on a squeeze or a modifier key press. **Why:** People can make choices without moving Pencil or their hands to another part of the screen. **Kind:** usability
- **HIG-apple-pencil-and-scribble-13** Prefer showing hover previews for Apple Pencil and not for a pointing device. **Why:** Giving the same visual feedback for both devices might be confusing. **Kind:** usability

### Double tap
- **HIG-apple-pencil-and-scribble-14** Respect people's systemwide double-tap setting where its behaviours make sense in your app. **Why:** By default double tap toggles between the current tool and the eraser, but people can set it to switch to the previous tool, show or hide the colour picker, or do nothing, and they should be able to use their preferred gesture. **Kind:** expectation
- **HIG-apple-pencil-and-scribble-15** If the systemwide double-tap settings make no sense in your app, you may use the gesture to change the interaction mode (Apple's example: toggling a mesh tool between raise and lower). **Why:** none stated **Kind:** none
- **HIG-apple-pencil-and-scribble-16** If you offer custom double-tap behaviour alongside default behaviours, provide a control that lets people choose the custom behaviour mode. **Why:** People need to know which mode they are in, or they may be confused when the app responds differently. **Kind:** usability
- **HIG-apple-pencil-and-scribble-17** Make custom double-tap behaviour easy to discover, but do not turn it on by default. **Why:** none stated **Kind:** none
- **HIG-apple-pencil-and-scribble-18** Do not use double tap for an action that modifies content; prefer actions that are easy to undo, and in particular avoid potentially destructive actions that could lose data. **Why:** "In rare cases" people double-tap by accident and may not realise the app has done something. **Kind:** usability

### Squeeze
- **HIG-apple-pencil-and-scribble-19** (fact) With Apple Pencil Pro people can squeeze to perform an action, and may configure squeeze to run an App Shortcut instead of an app-specific action; squeeze works only while the paired iPad's screen is on and the Pencil is not touching it, so people may not always see the onscreen result. **Why:** none stated **Kind:** system-behaviour
- **HIG-apple-pencil-and-scribble-20** Treat squeeze as a single, quick gesture that performs a discrete, not continuous, action; respond to one squeeze and show the result promptly. **Why:** People sometimes squeeze with a lot of force, so holding a squeeze or squeezing repeatedly can be tiring. **Kind:** usability
- **HIG-apple-pencil-and-scribble-21** If squeeze reveals UI such as a contextual menu, show it close to the tip of Apple Pencil Pro. **Why:** It strengthens the connection between the device and the gesture and can help people stay engaged with their task. **Kind:** usability
- **HIG-apple-pencil-and-scribble-22** Define squeeze actions that are nondestructive and easy to undo. **Why:** As with double tap, people can squeeze without meaning to, so squeeze must not cause data loss. **Kind:** usability

### Barrel roll
- **HIG-apple-pencil-and-scribble-23** Use barrel roll only to modify marking behaviour, not for navigation or to show other controls. **Why:** Unlike double tap and squeeze, barrel roll is naturally tied to marking and makes no sense as an interface action. **Kind:** expectation

### Scribble
- **HIG-apple-pencil-and-scribble-24** (fact) Scribble lets people write with Apple Pencil wherever text is accepted without tapping or switching modes first; it is available to all apps by default and works in all standard text components, including text fields, text views, search fields and editable fields in web content, except password fields. **Why:** Scribble is fully integrated into iPadOS. **Kind:** system-behaviour
- **HIG-apple-pencil-and-scribble-25** In a custom text field, do not make people tap or select the field before they can start writing. **Why:** Text entry should feel fluid and effortless. **Kind:** usability
- **HIG-apple-pencil-and-scribble-26** Make Scribble available everywhere people might want to enter text, including places without a text field where writing seems natural (Apple's example: the blank space below the last item in Reminders). **Why:** Unlike a keyboard, Pencil encourages people to treat the screen like a sheet of paper. **Kind:** expectation
- **HIG-apple-pencil-and-scribble-27** Do not show autocompletion text while people write in a text field. **Why:** Suggestions can visually interfere with the writing; some field behaviours that suit keyboard input disrupt the natural writing experience. **Kind:** usability
- **HIG-apple-pencil-and-scribble-28** Hide a field's placeholder text the moment people begin to write. **Why:** So their input does not appear to overlap it. **Kind:** usability
- **HIG-apple-pencil-and-scribble-29** Keep a text field stationary while people write in it; if it must move or resize, consider delaying the change until they pause. **Why:** A field that moves, as a search field might when focused, can make people "feel like they've lost control" of where their input goes; that movement is fine for keyboard input. **Kind:** usability
- **HIG-apple-pencil-and-scribble-30** Prevent text from autoscrolling while people write and edit in a text field. **Why:** People may try to avoid writing over transcribed text that scrolls, and if text scrolls during a Pencil selection they may select a different range than intended. **Kind:** usability
- **HIG-apple-pencil-and-scribble-31** Give people enough space to write: where Pencil input is likely, enlarge the text field before they start or when they pause, and do not resize it while they are writing. **Why:** A small text field "can feel uncomfortable to write in". **Kind:** usability

### Custom drawing
- **HIG-apple-pencil-and-scribble-32** (fact) PencilKit lets apps offer note taking, annotation and drawing with the system's low-latency experience, plus a custom drawing canvas, tool picker and ink palette. **Why:** none stated **Kind:** system-behaviour
- **HIG-apple-pencil-and-scribble-33** When people draw on top of existing content such as a PDF or photo, prevent the canvas colours from adjusting dynamically. **Why:** PencilKit canvas colours adapt to Dark Mode by default; over existing content the markup needs to stay sharp and visible. **Kind:** system-behaviour
- **HIG-apple-pencil-and-scribble-34** Consider showing your own undo and redo buttons, for example in a toolbar, when the app runs in a compact environment. **Why:** The tool picker includes undo and redo buttons in a regular environment but not in a compact one. **Kind:** system-behaviour
- **HIG-apple-pencil-and-scribble-35** Consider supporting the standard 3-finger undo/redo gesture. **Why:** People can then use it in any environment. **Kind:** usability **Evidence:** AX-10 broader (a multi-finger gesture needs a single-tap route, which the buttons in HIG-apple-pencil-and-scribble-34 provide)

## Camera Control (`camera-control`)
Source: https://developer.apple.com/design/human-interface-guidelines/camera-control

Applies to iPhone only; Apple lists the page as not supported in iPadOS.

### Overview and anatomy
- **HIG-camera-control-01** (fact) On iPhone 16 and iPhone 16 Pro models the Camera Control opens an app's camera experience; a light press shows an overlay extending from the device bezel, a light double press shows the available controls, and sliding a finger on the Camera Control adjusts the selected control's value. **Why:** none stated **Kind:** system-behaviour
- **HIG-camera-control-02** (fact) The overlay offers two control types, a slider for a range of values and a picker for discrete options, and the system provides optional standard controls for zoom and exposure. **Why:** none stated **Kind:** system-behaviour **Values:** two control types

### Best practices
- **HIG-camera-control-03** Represent each control with an SF Symbol that clearly denotes its behaviour; symbols for controls do not show current state. **Why:** The system does not support custom symbols here. **Kind:** system-behaviour
- **HIG-camera-control-04** Keep control names short. **Why:** Control labels follow Dynamic Type sizes, and longer names may obscure the viewfinder. **Kind:** usability **Evidence:** AX-06 agrees (labels scale with text size, so length must allow for it)
- **HIG-camera-control-05** Include units or symbols with slider values, such as EV, % or a custom string. **Why:** Descriptive information in the overlay helps people understand what the slider controls. **Kind:** usability
- **HIG-camera-control-06** Define prominent values for a slider: the values people choose most often, or evenly spaced ones such as the major increments of zoom factor. **Why:** When someone slides on the Camera Control, the system lands more easily on the prominent values you define. **Kind:** usability
- **HIG-camera-control-07** Make space for the overlay: place your UI outside the overlay areas, maximise the viewfinder's height and width, and let the overlay appear and disappear over it. **Why:** The overlay and control labels occupy the screen area next to the Camera Control in both portrait and landscape, and would otherwise overlap your capture UI. **Kind:** system-behaviour
- **HIG-camera-control-08** Minimise distractions in the viewfinder; do not duplicate controls such as sliders and toggles in your own UI while the system overlay is showing. **Why:** When capturing a photo or video, people appreciate a large preview with as few visual distractions as possible. **Kind:** usability
- **HIG-camera-control-09** Enable or disable controls according to the camera mode, for example disabling video controls when taking photos. **Why:** The overlay supports multiple controls, but controls cannot be added or removed at runtime. **Kind:** system-behaviour
- **HIG-camera-control-10** Order commonly used controls toward the middle and less-used ones on either side. **Why:** It allows quick access; when the overlay is opened again, the system remembers the last control the person used in your app. **Kind:** usability
- **HIG-camera-control-11** Let people launch your camera experience from anywhere by creating a locked camera capture extension. **Why:** People can then configure the Camera Control to open your camera from the locked device, the Home Screen or inside other apps. **Kind:** system-behaviour

## Focus and selection (`focus-and-selection`)
Source: https://developer.apple.com/design/human-interface-guidelines/focus-and-selection

Applies to iPadOS only; Apple lists the page as not supported in iOS.

### Overview
- **HIG-focus-and-selection-01** (fact) Focus lets people confirm visually which object their interaction targets when they use an input such as a keyboard or game controller; focusing an item often also selects it, except where automatic selection would cause a distracting context shift such as opening a new view. **Why:** none stated **Kind:** system-behaviour
- **HIG-focus-and-selection-02** (fact) iPadOS shows focus by drawing a ring around an item or by highlighting it. **Why:** none stated **Kind:** system-behaviour

### Best practices
- **HIG-focus-and-selection-03** Rely on system-provided focus effects and create custom ones only if absolutely necessary. **Why:** System effects are tuned to feel responsive and fluid, and using them gives an app consistency and predictability that helps people understand it quickly. **Kind:** expectation
- **HIG-focus-and-selection-04** Do not change focus without the person's interaction. **Why:** People rely on focus to know where they are; if it moves on its own they must spend time finding the newly focused item, "delaying their current task". **Kind:** usability **Evidence:** AX-08 agrees (do not move focus unexpectedly; AX-08 concerns screen-reader focus)
- **HIG-focus-and-selection-05** As an exception, when people are moving focus with a discrete, directional input (keyboard, remote, game controller) and the focused item disappears, move focus to one of the remaining nearby items. **Why:** Only a few items lie within one discrete step of the old position, so the focus indicator lands somewhere people can easily find. **Kind:** usability
- **HIG-focus-and-selection-06** When people are not using such an input and the focused object disappears, hide the focus indicator. **Why:** You cannot predict which item they will target next. **Kind:** usability
- **HIG-focus-and-selection-07** Follow the platform when deciding what can take focus: on iPadOS support focus for content elements such as list items, text fields and search fields, not for controls such as buttons, sliders and toggles. **Why:** On iPadOS a full keyboard access mode already lets people reach every control with the keyboard. **Kind:** system-behaviour
- **HIG-focus-and-selection-08** Indicate focus with appearances consistent with the platform; in an iPadOS list the system draws focused items with white text on a background highlight in the app's accent colour, and unfocused items with the standard text colour on a grey highlight. **Why:** none stated beyond platform consistency. **Kind:** expectation
- **HIG-focus-and-selection-09** In general, use a focus ring for a text or search field and a highlight in a list or collection; a ring can suit an item that fills a cell, such as a photo. **Why:** Lists and collections are usually easier to view when the entire row is highlighted. **Kind:** usability

### Platform considerations: iPadOS
- **HIG-focus-and-selection-10** (fact) The iPadOS focus system supports keyboard navigation of text fields, text views, sidebars, collection views and custom views, organised into focus groups (areas such as a sidebar, grid or list): Tab moves focus between groups, and arrow keys move among items within one group. **Why:** none stated **Kind:** system-behaviour **Values:** iPadOS 15 and later
- **HIG-focus-and-selection-11** (fact) Components show focus with the halo effect (the focus ring, a customisable outline that can be applied to custom views and to fully opaque content in a cell) or with the highlighted appearance (text in the app's accent colour), which is not itself a focus effect and appears automatically on selected collection view cells that use content configurations. **Why:** none stated **Kind:** system-behaviour
- **HIG-focus-and-selection-12** Customise the halo when necessary: refine its shape to follow rounded corners or Bézier paths, and adjust its position if another component covers or clips it (for example so a badge sits above the halo). **Why:** The system infers the halo from the item's shape, which may not give the appearance you want. **Kind:** aesthetic
- **HIG-focus-and-selection-13** Make focus move through custom views in a sensible order, for example by declaring a vertical stack as a single focus group so focus travels down it before moving on. **Why:** With repeated Tab presses focus moves through groups in reading order, leading to trailing and top to bottom; system views behave as people expect, but custom views may need adjusting. **Kind:** expectation **Evidence:** AX-09 agrees (focus order should equal reading order)
- **HIG-focus-and-selection-14** Raise an item's priority to reflect its importance within a focus group. **Why:** When a group receives focus its primary item is focused automatically, making it easy to select the item people most likely want. **Kind:** usability

## Game controls (`game-controls`)
Source: https://developer.apple.com/design/human-interface-guidelines/game-controls

### Overview
- **HIG-game-controls-01** Support the platform's default interaction method, touch on iPhone and iPad, even if players might prefer a physical controller. **Why:** Not every player has access to a controller, and players appreciate being able to use the interaction method they know best. **Kind:** usability

### Touch controls
- **HIG-game-controls-02** (fact) In iOS and iPadOS games, touch support means virtual controls can be layered over game content while players also touch game elements directly; the Touch Controller framework provides the virtual controls. **Why:** none stated **Kind:** system-behaviour
- **HIG-game-controls-03** Decide whether virtual controls over the game content make sense at all. **Why:** Virtual controls help games with many actions or with movement to control, but gameplay is sometimes more immersive and effective when players interact directly with in-game objects. **Kind:** usability
- **HIG-game-controls-04** Reduce the number of virtual controls overlapping game content by tying actions to in-game gestures, such as tapping an object to select it instead of adding a selection button. **Why:** Less overlap with game content. **Kind:** usability
- **HIG-game-controls-05** Place virtual buttons where they are easy to reach, taking into account the device's boundaries, safe areas and comfortable locations. **Why:** Ease of access. **Kind:** usability
- **HIG-game-controls-06** Do not let buttons overlap system features such as the Home indicator or the Dynamic Island on iPhone. **Why:** none stated **Kind:** system-behaviour
- **HIG-game-controls-07** Place frequently used buttons near the player's thumb, outside the circular regions where players expect movement and camera input. **Why:** Ease of access, and to keep clear of the areas players expect to use for movement and camera. **Kind:** usability **Evidence:** TT-11 agrees (frequent actions within the thumb's natural reach)
- **HIG-game-controls-08** Place secondary controls, such as menus, at the top of the screen. **Why:** none stated **Kind:** none **Evidence:** TT-11 agrees (less frequent controls can sit outside the thumb arc)
- **HIG-game-controls-09** Make controls large enough. **Why:** "To accommodate people's fingers." **Kind:** usability **Values:** frequently used controls at least 44x44 pt; less important controls, such as menus, at least 28x28 pt **Evidence:** TT-03 agrees (same 44 pt and 28 pt figures; here 44 pt is a minimum for frequent controls, where TT-03 records 44 pt as the default and 28 pt as the minimum)
- **HIG-game-controls-10** Always include visible and tactile press states. **Why:** Without a visual and physical press state a virtual control "feels unresponsive". **Kind:** usability **Evidence:** PF-04 agrees (immediate press feedback; Apple gives no timing)
- **HIG-game-controls-11** Use a visual press effect, such as a glow, that players can see even while their finger covers the control. **Why:** It helps players understand that they have successfully pressed the button. **Kind:** usability
- **HIG-game-controls-12** Combine the press state with sound and haptics. **Why:** To strengthen the feeling of feedback. **Kind:** usability **Evidence:** PF-15 narrower (haptic feedback studied for keyboard key presses)
- **HIG-game-controls-13** Use artwork that depicts the action each button performs, such as a weapon graphic for attack, and avoid abstract shapes or controller-style names like A, X or R1. **Why:** Abstract shapes and controller names make it harder for players to understand and remember what a control does. **Kind:** usability
- **HIG-game-controls-14** Show and hide virtual controls according to gameplay, hiding a control when its action is unavailable or irrelevant (for example hiding movement controls until the player touches the screen). **Why:** It reduces clutter and helps players concentrate on what matters. **Kind:** usability **Evidence:** NG-08 conflicts (in part: a control hidden until touch has no visible signifier)
- **HIG-game-controls-15** Combine functionality into a single control: consider redesigning mechanics that need several buttons pressed together or in sequence, use double tap and touch and hold for variations of one action, and fold related actions such as walking and sprinting into one control. **Why:** none stated **Kind:** none **Evidence:** AX-10 agrees (in part: fewer simultaneous presses; Apple's substitutes are still gestures, not single taps)
- **HIG-game-controls-16** Map movement to the left side of the screen and camera direction to the right side. **Why:** Players typically expect this arrangement. **Kind:** expectation
- **HIG-game-controls-17** Use as large an input area as possible for movement and camera. **Why:** To maximise the space in which players can control both. **Kind:** usability
- **HIG-game-controls-18** For movement, show a virtual thumbstick wherever the player's thumb lands instead of at a fixed position. **Why:** none stated **Kind:** none
- **HIG-game-controls-19** For camera control, use direct touch to pan instead of a virtual thumbstick. **Why:** none stated **Kind:** none

### Physical controllers
- **HIG-game-controls-20** If you support game controllers, try to provide a fallback using the platform's default interaction method. **Why:** A controller is an optional purchase, but every iPhone and iPad has a touchscreen. **Kind:** usability
- **HIG-game-controls-21** Detect automatically whether a controller is paired and read its profile. **Why:** So players do not have to set up a controller manually. **Kind:** usability
- **HIG-game-controls-22** Match onscreen content to the connected controller, using that controller's own labelling scheme when referring to controls. **Why:** The Game Controller framework assigns standard element names by position, but the colours and symbols on a real controller may differ. **Kind:** system-behaviour
- **HIG-game-controls-23** Outside gameplay, map controller buttons to the UI behaviour Apple lists for all its platforms. **Why:** Players expect to navigate a game's UI in a way that matches the familiar behaviour of the platform. **Kind:** expectation **Values:** A activates a control; B cancels an action or returns to the previous screen; X, Y and the left and right triggers have no assigned UI behaviour; left and right shoulder navigate left and right to a different screen or section; thumbsticks and directional pad move selection; Home/logo is reserved for system controls; Menu opens game settings or pauses gameplay **Evidence:** NG-09 agrees (a back control returns to the previous screen)
- **HIG-game-controls-24** With several controllers connected, use labels and glyphs matching the one the player is actively using; in multiplayer use each player's own controller labels, and list buttons together when referring to several controllers. **Why:** none stated **Kind:** none
- **HIG-game-controls-25** Prefer symbols to text when referring to game controller elements. **Why:** The framework supplies SF Symbols for most elements across controller brands, and symbols help players who are new to controllers because they need not "hunt for a specific button label" during play. **Kind:** usability

### Keyboards
- **HIG-game-controls-26** Prioritise single-key commands, for example the first letter of a menu item (I for Inventory, M for Map) and the Space bar for the main action. **Why:** Single keys are generally easier and faster, especially while the player also uses a mouse or trackpad; the Space bar is relatively large. **Kind:** usability
- **HIG-game-controls-27** Test key-binding comfort on an Apple keyboard; for example, consider remapping a binding that uses Control on a non-Apple keyboard to Command. **Why:** On Apple keyboards Command sits next to the Space bar, easy to reach while using the W, A, S and D keys. **Kind:** usability
- **HIG-game-controls-28** Take key proximity into account: put other high-value commands near the navigation keys, and map closely related actions to keys that are physically close, such as number keys for inventory categories. **Why:** none stated beyond proximity. **Kind:** usability
- **HIG-game-controls-29** Let players customise key bindings. **Why:** Players expect reasonable defaults, but many need to change bindings for personal comfort and play style. **Kind:** usability

### Platform considerations
Apple states no additional considerations for iOS or iPadOS.

## Gyroscope and accelerometer (`gyro-and-accelerometer`)
Source: https://developer.apple.com/design/human-interface-guidelines/gyro-and-accelerometer

### Overview
- **HIG-gyro-and-accelerometer-01** (fact) Apps and games in iOS and iPadOS can use accelerometer and gyroscope data to build experiences on real-time motion information. **Why:** none stated **Kind:** system-behaviour

### Best practices
- **HIG-gyro-and-accelerometer-02** Use motion data only to give people a tangible benefit, such as activity feedback in a fitness app or enhanced gameplay, and do not gather data simply to have it. **Why:** none stated beyond the benefit test. **Kind:** privacy-trust
- **HIG-gyro-and-accelerometer-03** If your experience needs motion data, provide copy that explains why. **Why:** Apple states it as a requirement: the system puts your copy in the permission request shown the first time the app tries to access the data, where people grant or deny access. **Kind:** privacy-trust **Evidence:** NG-16 agrees (attach a reason to the permission request)
- **HIG-gyro-and-accelerometer-04** Outside active gameplay, do not use accelerometers or gyroscopes for direct manipulation of the interface. **Why:** Some motion gestures are hard to repeat precisely, can be physically challenging for some people, and may affect battery usage. **Kind:** usability **Evidence:** AX-11 agrees (Apple goes further: avoid motion input outside games, not just back it with a control; it adds precision and battery reasons)

### Platform considerations
Apple states no additional considerations for iOS or iPadOS.

## Nearby interactions (`nearby-interactions`)
Source: https://developer.apple.com/design/human-interface-guidelines/nearby-interactions

### Overview
- **HIG-nearby-interactions-01** (fact) Nearby interactions work on devices with Ultra Wideband technology; people grant permission for their device to interact while they use the app, and the APIs use randomly generated device identifiers that last only for the interaction session. **Why:** The identifiers help preserve people's privacy. **Kind:** privacy-trust

### Best practices
- **HIG-nearby-interactions-02** Look at a task from the perspective of the physical world to find ideas for a nearby interaction (Apple's example: transferring a song by bringing iPhone close to HomePod mini). **Why:** Basing the interaction on the physical actions behind a task makes it feel rooted in the physical world, "easy and natural". **Kind:** usability
- **HIG-nearby-interactions-03** Use distance, direction and context to inform an interaction, prioritising nearby, contextually relevant information. **Why:** It helps the experience feel organic (Apple's example: the share sheet suggesting the closest contact the person is facing). **Kind:** usability
- **HIG-nearby-interactions-04** Consider letting changes in physical distance guide the interaction, with feedback that changes with proximity (Apple's example: finding an AirTag moves from a directional arrow to a pulsing circle). **Why:** In the physical world people generally expect their perception of an object to sharpen as they approach it. **Kind:** expectation
- **HIG-nearby-interactions-05** Provide continuous, uninterrupted feedback that responds to people's movements. **Why:** It reflects the dynamism of the physical world, strengthens the link between the interaction and the task, and keeps people engaged. **Kind:** usability
- **HIG-nearby-interactions-06** Consider combining visual, audible and haptic feedback and moving fluidly among them. **Why:** It makes the task feel more engaging and real and lets feedback suit the context: visual while people look at the screen, audible and haptic while they attend to their environment. **Kind:** usability
- **HIG-nearby-interactions-07** Do not make a nearby interaction the only way to perform a task. **Why:** You cannot assume everyone can experience a nearby interaction. **Kind:** usability **Evidence:** AX-11 agrees (device-movement input needs another route)

### Device usage
- **HIG-nearby-interactions-08** Encourage people to hold the device in portrait orientation. **Why:** Holding it in landscape can reduce the accuracy and availability of distance and direction information about other devices. **Kind:** system-behaviour **Evidence:** AX-11 conflicts (in part: AX-11 says do not lock orientation unless essential; Apple accepts portrait-only while the feature runs, for a sensor reason)
- **HIG-nearby-interactions-09** If only portrait is supported while the feature runs, prefer implicit visual feedback about how to hold the device, and where possible avoid telling people outright to hold it in portrait. **Why:** none stated **Kind:** none
- **HIG-nearby-interactions-10** Design for the device's directional field of view. **Why:** The hardware sensor has a field of view similar to the Ultra Wide camera in iPhone 11 and later; for a device outside it the app might receive distance but not relative direction. **Kind:** system-behaviour
- **HIG-nearby-interactions-11** Help people understand how intervening objects affect the experience, for example with advice in onboarding or tutorial content. **Why:** Other people, animals or sufficiently large objects between two devices can reduce the accuracy or availability of distance and direction information. **Kind:** system-behaviour **Evidence:** NG-17 narrower (found first-launch tutorial decks did not improve performance; Apple suggests onboarding or tutorial content without data)

### Platform considerations: iOS
- **HIG-nearby-interactions-12** (fact) On iPhone the Nearby Interaction APIs provide a peer device's distance and direction. Apple states no additional considerations for iPadOS. **Why:** none stated **Kind:** system-behaviour

## Pointing devices (`pointing-devices`)
Source: https://developer.apple.com/design/human-interface-guidelines/pointing-devices

Apple states no additional considerations for iOS; the iPad-specific guidance is under iPadOS.

### Overview
- **HIG-pointing-devices-01** (fact) On iPad a pointing device such as a trackpad or mouse is an additional way to interact with apps and content and does not replace touch. **Why:** Apple says people appreciate the precision and flexibility pointing devices offer. **Kind:** system-behaviour

### Best practices
- **HIG-pointing-devices-02** Respond consistently to mouse and trackpad gestures. **Why:** People expect most gestures to work the same across the system, whichever app or game they are using. **Kind:** expectation
- **HIG-pointing-devices-03** Do not redefine systemwide trackpad gestures. **Why:** Even in a game with its own custom gestures, people expect the systemwide gestures to stay available (Apple's examples are from macOS). **Kind:** expectation
- **HIG-pointing-devices-04** Give a consistent experience whether people use gestures, a pointing device or a keyboard. **Why:** People expect to move fluidly between input types and do not want to learn different interactions for each mode or each app. **Kind:** expectation
- **HIG-pointing-devices-05** Let people use the pointer to reveal and hide controls that automatically minimise or fade out (in iPadOS, holding the pointer over the minimised Safari toolbar reveals it; moving the pointer shows or hides full-screen video playback controls). **Why:** none stated **Kind:** none
- **HIG-pointing-devices-06** Make modifier-key interactions give the same result with touch and with the pointer; for example, Option-dragging to duplicate an object should work identically either way. **Why:** none stated beyond consistency. **Kind:** expectation

### Platform considerations: iPadOS
- **HIG-pointing-devices-07** (fact) The iPadOS pointer adapts automatically to its context and gives rich visual feedback, at a level of precision Apple says enhances productivity and simplifies common tasks on a touchscreen device. **Why:** none stated **Kind:** system-behaviour
- **HIG-pointing-devices-08** Support multiple selection in custom views when necessary. **Why:** When someone clicks and drags over several items the pointer expands into a visible selection rectangle; standard nonlist collection views support this by default, but custom views must implement it. **Kind:** system-behaviour
- **HIG-pointing-devices-09** Distinguish pointer input from finger input only when that provides value (Apple's example: a video scrubber where either input can drag the playhead but the pointer can also click a precise seek position). **Why:** The distinction should give people something extra, such as an additional way to target a location. **Kind:** usability

### Pointer shape and content effects
- **HIG-pointing-devices-10** (fact) The pointer is an arrow by default and can take a system-defined or custom shape over particular elements or regions, such as the I-beam over a text-entry area. **Why:** none stated **Kind:** system-behaviour
- **HIG-pointing-devices-11** (fact) iPadOS defines three content effects: highlight, a Liquid Glass shape between pointer and control, applied by default to bar buttons, tab bars, segmented controls and edit menus; lift, which scales the element up with a shadow beneath and a soft specular highlight on top, applied by default to standalone Liquid Glass controls, app icons and Control Center buttons; and hover, a generic effect applying custom scale, tint or shadow without changing the pointer shape. **Why:** The effects bring focus to the targeted item; highlight does so "without distracting people from their task". **Kind:** system-behaviour **Values:** three content effects

### Pointer accessories
- **HIG-pointing-devices-12** (fact) Pointer accessories are secondary visual indicators that can combine with any pointer to show how the current element can be used, such as small arrows near a resizable element. **Why:** They help people understand how the pointer can interact with the element. **Kind:** system-behaviour
- **HIG-pointing-devices-13** Use clear, simple images for custom accessories. **Why:** An accessory is small, so the image must communicate the interaction without much detail. **Kind:** usability
- **HIG-pointing-devices-14** Consider using the accessory transition to signal a change in an element's state or behaviour, such as moving from the `plus` symbol to `circle.slash` when an add action becomes unavailable. **Why:** The system animates transitions among accessory shapes and positions, which can communicate the change. **Kind:** usability

### Standard pointers and effects
- **HIG-pointing-devices-15** Support the system-provided content effects where possible and follow each one's intent: highlight for a group of controls inside a Liquid Glass container, lift for a standalone Liquid Glass control or a small element with an opaque background, hover for large elements. **Why:** People quickly get used to the content effects they see across the system and generally expect the same in every app. **Kind:** expectation
- **HIG-pointing-devices-16** Prefer the system-provided pointer appearances for standard buttons and text-entry areas. **Why:** People feel more comfortable with an app when the pointer behaves as they expect. **Kind:** expectation
- **HIG-pointing-devices-17** Add padding around interactive elements to make comfortable pointer hit regions, experimenting to find the right size. **Why:** With too small a hit region people feel they must be extra precise; with too large a one they feel it takes effort to pull the pointer away from the element. **Kind:** usability **Values:** about 12 points of padding around elements that include a bezel; about 24 points around the visible edges of elements without a bezel **Evidence:** TT-03 narrower (quotes the same 12 pt and 24 pt as padding around controls; on this page the values are for pointer hit regions on iPadOS); TT-05 narrower (treats "about 12 pt" as a gap convention between touch targets)
- **HIG-pointing-devices-18** Make the hit regions of custom bar buttons contiguous. **Why:** A gap between adjacent hit regions causes a distracting motion as the highlight shape briefly disappears while the pointer crosses it. **Kind:** usability **Evidence:** TT-05 agrees (extend hit areas instead of leaving gaps; Apple's reason is pointer highlight continuity)

### Customizing pointers
- **HIG-pointing-devices-19** Prefer system-provided pointer effects for custom elements that behave like standard ones. **Why:** People expect familiar pointer interactions on such elements; if custom toolbar buttons lack the standard highlight effect, people "might think they're broken". **Kind:** expectation
- **HIG-pointing-devices-20** Use pointer effects consistently throughout the app, for example the same pointer experience in every drawing area. **Why:** People can apply what they learn in one area to the others. **Kind:** expectation
- **HIG-pointing-devices-21** Do not create gratuitous pointer or content effects. **Why:** People notice when the pointer or the element beneath it changes and expect the change to be useful; a purely decorative effect can distract and irritate without practical value. **Kind:** usability
- **HIG-pointing-devices-22** Keep custom pointer shapes simple. **Why:** A shape should signal the available action without drawing much attention, and if people do not understand it instantly they are likely to waste time working out what it means. **Kind:** usability
- **HIG-pointing-devices-23** Consider custom annotations that give useful information, such as X and Y values over a graphing area (Keynote shows the width and height of a resizable image). **Why:** none stated beyond usefulness. **Kind:** usability
- **HIG-pointing-devices-24** Do not display instructional text with a pointer; prioritise clarity and simplicity in the interface instead. **Why:** Instructional text on the pointer can make an app seem complicated and hard to use; people should grasp the app quickly whether they use the pointer or touch. **Kind:** usability
- **HIG-pointing-devices-25** In custom hover effects, weigh shadow, scale and spacing together: reserve scaling for elements that can grow without crowding neighbours (not a table row), use tint without scale or shadow where there is little space, and do not use shadow without scale. **Why:** A row cannot expand without overlapping adjacent rows, and an unscaled element does not look closer to the viewer even when its shadow implies elevation. **Kind:** aesthetic

## Cross-check against the evidence base

### Conflicts and tensions
- **RT-17 vs HIG-widgets-48.** RT-17's design implication asks for at least body size (17 pt) on glanceable surfaces including widgets and lock-screen text. Apple's stated floor for widget text is 11 points, with only the reason that smaller text "can be too hard for many people to read". The two are a recommendation and a floor, but RT-17 should say that Apple's own widget minimum is 11 pt (which matches RT-01).
- **RT-17 vs HIG-live-activities-18.** RT-17's implication says "Regular or Medium weight" for glanceable text. Apple asks for "a medium weight or higher" in Live Activities and for large text, so Regular is below Apple's stated weight for that surface.
- **NG-07 vs HIG-controls-03 and HIG-controls-06.** NG-07 asks for a text label on icons. System controls are shown icon-only by the system on the Lock Screen and at small Control Center sizes, which is why Apple tells developers the symbol must convey enough alone. NG-07 is scoped to navigation icons, so this is a boundary case and not a direct contradiction.
- **NG-08 vs HIG-game-controls-14.** NG-08 says never make an unsignified gesture the only way to do something. Apple suggests hiding virtual movement controls until the player touches the screen, to reduce clutter; that leaves no visible signifier until first touch. Apple's scope is games.
- **AX-11 vs HIG-nearby-interactions-08 and -09.** AX-11 says do not lock orientation unless essential. Apple encourages portrait, and contemplates portrait-only support while a nearby-interaction feature runs, because landscape reduces sensor accuracy and availability. This may fall under AX-11's "essential" exception, with a stated technical reason.
- **AX-10 vs HIG-gestures-17 and HIG-gestures-16.** AX-10 requires a single-tap alternative to multi-finger interaction. Apple suggests simultaneous multi-touch controls in games and lists three- and four-finger system gestures as expected, without mentioning an alternative at those points; its general rule (HIG-gestures-02) does require more than one way to interact.
- **NG-17 vs HIG-nearby-interactions-11.** NG-17 found that first-launch tutorial decks did not help. Apple suggests placing advice about intervening objects in "onboarding or tutorial content". Elsewhere Apple leans the other way, towards point-of-use tips (HIG-app-shortcuts-14) and not repeating system guidance (HIG-action-button-06).

### Sharpenings and new specific values
- **TT-03 and TT-05 vs HIG-pointing-devices-17.** TT-03 quotes "about 12 points of padding around elements that include a bezel" and "about 24 points" without a bezel, and TT-05 treats about 12 pt as a spacing convention between touch targets. On the pointing-devices page these exact values are given for pointer hit regions on iPadOS, with a pointer-specific reason (too small feels like it demands precision; too large makes it effortful to pull the pointer away). The entries should check whether they describe these values as finger-target spacing.
- **TT-03 vs HIG-game-controls-09.** Apple gives the reason "to accommodate people's fingers" and applies the figures differently from the Accessibility page as TT-03 records it: frequently used virtual game controls at least 44x44 pt, less important controls such as menus at least 28x28 pt. So on this page 44 pt is a minimum for frequent controls and 28 pt a minimum for infrequent ones. No data is cited. The 28 pt minimum is well under TT-03's 44 pt default, so it is worth checking against TT-01's millimetre thresholds.
- **TT-11 vs HIG-game-controls-07 and -08.** Apple agrees with thumb-reach placement (frequent buttons near the thumb, menus at the top) and adds a game-specific constraint: keep buttons out of the circular regions players expect to use for movement and camera. HIG-game-controls-16 adds the convention of movement on the left and camera on the right. No data cited.
- **NG-08 vs HIG-gestures-10, -13, -14.** Apple agrees and gives a concrete pattern: a Back button in a top toolbar that works with a single tap, with the side swipe as a supplementary shortcut. Apple's four conditions for custom gestures are discoverable, straightforward to perform, distinct from other gestures, and not the only way to do something important.
- **NG-08 vs HIG-gestures-02.** Apple's stated reason for alternatives is different from NG-08's: people prefer or need other inputs (voice, keyboard, Switch Control), not that gestures are undiscovered. This also broadens AX-10 and TT-16 from specific gesture classes to any gesture.
- **NG-08 vs HIG-gestures-18.** Apple lists swipe to reveal actions and touch and hold to reveal additional controls among "familiar" standard gestures. NG-08 found awareness of less common in-app gestures uneven and no controlled data for long press. Apple cites no data for familiarity.
- **AX-10 and AX-11 vs HIG-gestures-16.** New specific values for the evidence base: the iOS and iPadOS gesture table (three-finger swipe for undo and redo, three-finger pinch for copy and paste, four-finger swipe on iPadOS to switch apps, shake for undo and redo).
- **AX-11 vs HIG-gyro-and-accelerometer-04.** Apple goes further than AX-11: outside active gameplay, avoid motion for direct manipulation altogether. It gives three reasons (hard to repeat precisely, physically challenging for some people, battery use), of which only the second is an accessibility reason.
- **AX-05 vs HIG-widgets-53 and -71.** Apple agrees, for a different reason: the system itself renders widgets monochrome, tinted, clear or red-tinted (Lock Screen, tinted Home Screen, StandBy at night), so colour-only meaning is lost for every user in those modes, independent of colour-vision deficiency.
- **AX-06 vs HIG-widgets-50, HIG-snippets-06 and -07, HIG-camera-control-04.** New values and facts: widgets support Dynamic Type from Large to AX5; snippet custom views are capped at 400 points tall while text still scales; Camera Control labels follow Dynamic Type.
- **AX-01 vs HIG-widgets-57, -58, -67, HIG-live-activities-31, -63, -69, HIG-snippets-03.** Apple repeatedly asks for "enough" or "sufficient" contrast on the Lock Screen, Always-On display, StandBy Night Mode and snippets but gives no ratio anywhere on these pages. It adds system facts AX-01 does not cover: Always-On reduces luminance, vibrant mode maps pixel brightness to contrast, and Night Mode applies a red tint.
- **PF-13 and PF-14 vs HIG-widgets-34, HIG-live-activities-34 to -37.** New value: content animations in widgets and Live Activities may last up to two seconds (a ceiling, not a recommendation), and the system does not animate on Always-On displays at reduced luminance. Apple's advice to move existing elements to new positions instead of removing and re-adding them agrees with PF-14's continuity principle; it adds that overlapping elements should be avoided by fading where necessary.
- **PF-04 and PF-15 vs HIG-game-controls-10 to -12, HIG-gestures-06.** Apple agrees on immediate press feedback and on combining visual, sound and haptic feedback, and adds that the visual press state must be visible while the finger covers the control. No timing values are given.
- **PF-08 vs HIG-controls-05 and -08.** Apple agrees that an in-progress action should be shown, and specifies an indefinite symbol animation that stops on completion. No duration threshold is given.
- **RT-10 vs HIG-action-button-05, HIG-notifications-11, -18, -25.** New values and rules: Action button labels are at most three words, start with a verb, use present tense and drop articles and prepositions; notification titles use title-style capitalisation with no ending punctuation; the app name should be left out of notification content because the system already shows the icon; the system truncates notification text itself.
- **NG-16 vs HIG-gyro-and-accelerometer-03 and HIG-notifications-01.** Apple requires purpose copy for motion data, shown in the system permission request, which agrees with NG-16. For notifications the page says only that consent is required and gives no guidance on wording or timing.
- **FI-11 vs HIG-keyboards-01.** Apple says people can prefer a physical keyboard to the virtual keyboard when entering a lot of text, which agrees in direction with FI-11. No data cited.
- **AX-08 vs HIG-focus-and-selection-04 to -06.** Apple agrees that focus should not move without the person's action and adds a specific exception (move focus to a neighbouring item when the focused item disappears during discrete directional navigation; otherwise hide the indicator).
- **Other new specific values with no matching entry:** widget margins of 16 points (standard) and 11 points (tight); Live Activity Lock Screen margin of 14 points; Live Activities suited to activities not exceeding eight hours; an ended Live Activity stays on the Lock Screen up to four hours, with a suggested custom dismissal of 15 to 30 minutes; compact and minimal presentations must fit a 28pt-diameter circle at limited width; up to three minimal Live Activities in the Dynamic Island; StandBy scales the Lock Screen presentation by 2x; up to four notification action buttons; up to 10 App Shortcuts per app; one optional parameter per App Shortcut phrase; modifier order Control, Option, Shift, Command.

### Empirical claims Apple makes without citing data
Apple cites no data, study or source for any claim on these pages. The behavioural claims are:
- People are familiar with the basic gestures and "expect to use them everywhere"; people expect most gestures to work the same in any context (gestures).
- People "commonly prefer or need" other inputs such as voice, keyboard or Switch Control (gestures).
- When a gesture silently fails, people may think the app has frozen or that they are doing it wrong (gestures).
- A gesture that is hard to describe simply is likely to be hard to learn and perform (gestures).
- People expect a Back button in a top toolbar (gestures).
- People turn notifications on to get quick updates; repeated notifications lead people to turn off all notifications from an app; instructions in a notification are hard to remember after it is dismissed; people who turned badges off are frustrated by lookalikes (notifications).
- Widgets that never change, or that only replicate an app icon, are less likely to be kept in place; sparse layouts seem unnecessary and dense ones are less glanceable; text below 11 points is too hard for many people to read (widgets).
- Live Activities work best for activities of eight hours or less; unexpected Live Activities are unwanted and lead people to disable the feature in Settings; a single interactive element reduces accidental taps; 15 to 30 minutes is an adequate dismissal time in most cases (live-activities).
- People are most likely to remember and use App Shortcuts for tasks they do often; a phrase that is complicated to say is hard to remember (app-shortcuts).
- iPad users often use a physical keyboard; people can prefer one for long text; too many custom shortcuts make an app seem hard to learn; repurposed shortcuts confuse people (keyboards).
- Accidental Pencil double taps happen "in rare cases"; people sometimes squeeze hard enough that holding or repeating is tiring; a small text field is uncomfortable to write in; a moving text field makes people feel they have lost control (apple-pencil-and-scribble).
- People appreciate a large camera preview with few distractions (camera-control).
- Unprompted focus changes cost people time finding the focused item (focus-and-selection).
- Players typically expect movement on the left and camera on the right; abstract shapes and controller names are harder to understand and remember than action artwork; symbols help inexperienced players more than text when referring to controller buttons; single-key commands are easier and faster; frequent controls need 44x44 pt and others 28x28 pt (game-controls).
- Some motion gestures are hard to replicate precisely and physically challenging for some people (gyro-and-accelerometer).
- People expect perception of an object to sharpen as they get closer (nearby-interactions).
- Pointer hit regions that are too small make people feel they must be extra precise and ones that are too large make it effortful to move away; about 12 and 24 points of padding "works well"; decorative pointer effects distract and irritate (pointing-devices).

## Skipped

Whole pages, each stated by Apple as not supported in iOS or iPadOS:
- `complications`: watchOS only. Note that the widgets page says Lock Screen widgets on iPhone and iPad also follow the design principles for complications (HIG-widgets-64); those principles were not extracted here because the page itself is scoped to watchOS.
- `top-shelf`: tvOS only.
- `watch-faces`: watchOS only (its one mention of iPhone is adding a shared watch face through the Watch app).
- `digital-crown`: not supported in iOS or iPadOS (Apple Watch and Apple Vision Pro hardware).
- `eyes`: visionOS only.
- `remotes`: tvOS only.

Sections skipped within covered pages:
- `gestures`: macOS (including touch on Mac and the trackpad and touch display table), tvOS, visionOS (direct and indirect gestures, custom gestures, system overlays) and watchOS (double tap).
- `keyboards`: visionOS shortcut interface and keyboard overlay. The standard shortcut table is summarised, not reproduced; it is not marked by platform and many rows name Mac features.
- `notifications`: watchOS short looks, long looks and double tap.
- `widgets`: visionOS (thresholds and sizes, mounting styles, treatment styles), watchOS Smart Stack guidance, CarPlay parts of the StandBy and CarPlay section, the Mac, Apple Watch and Apple Vision Pro columns of the context and rendering-mode tables, and the visionOS and watchOS dimension tables.
- `live-activities`: the CarPlay section, the macOS and watchOS platform considerations, and the CarPlay, macOS and watchOS dimension tables.
- `app-shortcuts`: macOS note (App Shortcuts are not supported in macOS).
- `action-button`: watchOS guidance (secondary functions, stopping, pausing with the side button).
- `focus-and-selection`: tvOS (full-screen gestures, pointer, five focus states) and visionOS.
- `game-controls`: the guideline on telling people about game controller requirements, which Apple scopes to tvOS and visionOS, and the visionOS spatial game controller guidance.
- `nearby-interactions`: watchOS note.
- `pointing-devices`: macOS (click and gesture table, pointer styles table, touch support for hidden controls) and visionOS.
