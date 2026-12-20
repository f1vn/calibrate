# Apple HIG extraction: technologies (part B)

Paraphrased extraction of every iPhone- and iPad-relevant guideline, with Apple's stated reason, from 15 Human Interface Guidelines technology pages as downloaded on 2026-12-18; "none stated" means Apple gives no reason, and Kind is "none" in that case unless the item is itself a system fact, a specification or a stated programme requirement.

## iCloud (`icloud`)
Source: https://developer.apple.com/design/human-interface-guidelines/icloud

### Best practices
- **HIG-icloud-01** Make the app work with iCloud without setup; if people may want a choice, offer one simple option at first open between using iCloud for all data or for none. **Why:** People switch iCloud on in Settings and expect apps to work with it automatically. **Kind:** expectation
- **HIG-icloud-02** Do not ask people which individual documents to keep in iCloud; handle more file management automatically. **Why:** Apple says most people expect all their content to be in iCloud and do not want to manage storage per document. **Kind:** expectation
- **HIG-icloud-03** Keep content current where possible, balancing this against device storage and bandwidth. **Why:** Apple says it is best when people always have the most recent content. **Kind:** usability
- **HIG-icloud-04** If the app works with very large documents, consider letting people decide when updated content downloads, and show that a newer version exists in iCloud. **Why:** Storage and bandwidth constraints. **Kind:** system-behaviour
- **HIG-icloud-05** Give subtle feedback while a document is updating if the download takes longer than a few seconds. **Why:** none stated. **Kind:** none **Values:** "more than a few seconds" (no number given) **Evidence:** PF-08 agrees (progress during multi-second waits; Apple gives no numeric threshold)
- **HIG-icloud-06** Store in iCloud only information people create and understand; keep app resources and regenerable content out of it. **Why:** iCloud is "a finite resource for which people pay". **Kind:** system-behaviour
- **HIG-icloud-07** Be selective about what goes in the Documents folder, even if the app has no iCloud support. **Why:** iCloud backups include every app's Documents folder, so careless use consumes people's space. **Kind:** system-behaviour
- **HIG-icloud-08** Do not show an alert when iCloud is unavailable because the person turned it off or enabled Airplane Mode; optionally tell them unobtrusively that changes will not reach other devices until access returns. **Why:** Apple says the alert is not needed in these cases and that an unobtrusive note may still help; no further reason. **Kind:** usability
- **HIG-icloud-09** Consider storing app state in iCloud (for example the last page read). **Why:** So a person can continue where they left off on another device. **Kind:** usability
- **HIG-icloud-10** Sync only those settings people want applied on all their devices. **Why:** Some settings suit one context more than another (Apple's example: work versus home). **Kind:** usability
- **HIG-icloud-11** Warn and ask for confirmation before deleting a document. **Why:** Deleting removes the document from iCloud and from every other device. **Kind:** system-behaviour
- **HIG-icloud-12** Detect and resolve version conflicts automatically where possible; otherwise show an unobtrusive notification that makes the versions easy to tell apart and choose between, as early as possible. **Why:** Early resolution means "time isn't wasted in the wrong version". **Kind:** usability
- **HIG-icloud-13** Include iCloud content in search results. **Why:** People with iCloud accounts assume their content is available everywhere and expect search to reflect that. **Kind:** expectation
- **HIG-icloud-14** In games, consider saving player progress in iCloud (Apple points to the GameSave framework, or custom UI built on its data). **Why:** GameSave synchronises save data across devices and supplies built-in alerts for sync problems during offline play or conflicts. **Kind:** system-behaviour

## ID Verifier (`id-verifier`)
Source: https://developer.apple.com/design/human-interface-guidelines/id-verifier

iPhone only (iOS 17 and later); Apple states it is not supported in iPadOS.

### Overview (request types)
- **HIG-id-verifier-01** Use a Display Only request when the person operating the app only needs to confirm identity visually (for example name or age beside a portrait). **Why:** The customer's data stays inside system-provided UI and is not transmitted to the app. **Kind:** privacy-trust
- **HIG-id-verifier-02** Use a Data Transfer request only when there is a legal verification requirement and the data (such as address or date of birth) must be stored or processed. **Why:** Apple restricts this request type; an additional entitlement must be requested. **Kind:** business-policy

### Best practices
- **HIG-id-verifier-03** Request only the data needed for the current verification; for a minimum-age check, request an age threshold, not the age or birth date. **Why:** "People may lose trust in the experience" if more data is requested than needed. **Kind:** privacy-trust **Evidence:** FI-09 agrees (drop data requests with no need; Apple's reason is trust, not effort)
- **HIG-id-verifier-04** If the app qualifies, register for ID Verifier with Apple Business Register. **Why:** Registration lets the system show the organisation's official name and logo on the customer's device in the verification UI. **Kind:** privacy-trust
- **HIG-id-verifier-05** Provide a button that starts verification, labelled like "Verify Age" for a simple age check or "Verify Identity" for a fuller identity request. **Why:** none stated. **Kind:** none
- **HIG-id-verifier-06** Do not put a symbol for a particular communication type (such as NFC or QR codes) on that button. **Why:** none stated. **Kind:** none
- **HIG-id-verifier-07** Never put the Apple logo in a button label. **Why:** none stated. **Kind:** none
- **HIG-id-verifier-08** In a Display Only request, give the app's operator a way to record the outcome of the visual check (Apple's example labels: "Matches Person" and "Doesn't Match Person"). **Why:** So the app receives an approved or rejected value in the response. **Kind:** system-behaviour

## iMessage apps and stickers (`imessage-apps-and-stickers`)
Source: https://developer.apple.com/design/human-interface-guidelines/imessage-apps-and-stickers

### Best practices
- **HIG-imessage-apps-and-stickers-01** Offer one primary experience per iMessage app. **Why:** People are in "a conversational flow" when they pick the app, so its function or content must be easy to grasp and immediately available. **Kind:** usability
- **HIG-imessage-apps-and-stickers-02** If there are several kinds of functionality or separate content collections, consider a separate iMessage app for each. **Why:** Same reason as the previous entry. **Kind:** usability
- **HIG-imessage-apps-and-stickers-03** Consider surfacing content from the main iOS or iPadOS app, such as shareable information or a simple collaborative task. **Why:** none stated (examples only). **Kind:** none
- **HIG-imessage-apps-and-stickers-04** Put the most frequently used items in the compact view and keep extra content and features for the expanded view. **Why:** none stated (Apple only describes the two views: compact sits below the transcript, expanded fills most of the window). **Kind:** none
- **HIG-imessage-apps-and-stickers-05** In general, allow text editing only in the expanded view. **Why:** The compact view takes roughly the same space as the keyboard, so showing the keyboard in the expanded view keeps the app's content visible during editing. **Kind:** usability
- **HIG-imessage-apps-and-stickers-06** Make stickers expressive, inclusive and versatile, and legible against many backgrounds and when rotated or scaled. **Why:** none stated. **Kind:** none
- **HIG-imessage-apps-and-stickers-07** Consider using transparency in stickers. **Why:** It helps people blend a sticker visually with text, photos and other stickers. **Kind:** aesthetic
- **HIG-imessage-apps-and-stickers-08** Give every sticker a localised alternative description. **Why:** VoiceOver can speak the description, helping people use the sticker pack. **Kind:** accessibility **Evidence:** AX-04 agrees (text alternative for image-based items)

### Specifications: icon sizes
- **HIG-imessage-apps-and-stickers-09** Supply a square-cornered icon for each extension in every listed size. **Why:** The system applies the rounded-corner mask itself, and the icon appears in Messages (including the app drawer), the App Store, notifications and Settings. **Kind:** system-behaviour **Values:** Messages and notifications (the source table leaves the usage cell blank on the rows after the first): 148x110 px @2x; 143x100 px @2x; 120x90 px @2x and 180x135 px @3x; 64x48 px @2x and 96x72 px @3x; 54x40 px @2x and 81x60 px @3x. Settings: 58x58 px @2x, 87x87 px @3x. App Store: 1024x1024 px (@2x and @3x)

### Specifications: sticker sizes
- **HIG-imessage-apps-and-stickers-10** Choose one sticker size (small, regular or large) and prepare every sticker in the pack at that size; do not mix sizes. **Why:** Messages shows stickers in a grid whose arrangement depends on the size. **Kind:** system-behaviour **Values:** @3x dimensions: Small 300x300 px, Regular 408x408 px, Large 618x618 px
- **HIG-imessage-apps-and-stickers-11** Supply sticker images at the @3x dimensions. **Why:** The system creates @2x and @1x versions by downscaling at runtime when needed. **Kind:** system-behaviour
- **HIG-imessage-apps-and-stickers-12** Keep each sticker file within the size limit and use a supported format. **Why:** none stated (given as a requirement). **Kind:** system-behaviour **Values:** 500 KB or smaller per file. PNG: 8-bit transparency, no animation. APNG: 8-bit transparency, animation. GIF: single-color transparency, animation. JPEG: no transparency, no animation

## Live Photos (`live-photos`)
Source: https://developer.apple.com/design/human-interface-guidelines/live-photos

### Best practices
- **HIG-live-photos-01** Apply effects or adjustments to the whole Live Photo (all frames). **Why:** none stated. **Kind:** none
- **HIG-live-photos-02** If whole-photo adjustment is not supported, offer to convert the Live Photo to a still photo. **Why:** none stated. **Kind:** none
- **HIG-live-photos-03** Keep Live Photo content intact; do not split it up and present frames or audio separately. **Why:** People should meet Live Photos with the same visual treatment and interaction model in every app. **Kind:** expectation
- **HIG-live-photos-04** If the app supports sharing, let people preview the full contents of a Live Photo before they decide to share. **Why:** none stated. **Kind:** none
- **HIG-live-photos-05** Always offer to share a Live Photo as a traditional photo. **Why:** none stated. **Kind:** none
- **HIG-live-photos-06** Show a progress indicator while a Live Photo downloads and indicate when the download is complete and the photo is playable. **Why:** none stated. **Kind:** none **Evidence:** PF-08 agrees (progress during waits)
- **HIG-live-photos-07** In environments without Live Photos support, show a still version and do not try to imitate the Live Photos experience. **Why:** none stated. **Kind:** none
- **HIG-live-photos-08** Make Live Photos easy to tell apart from stills, preferably with a hint of movement, which must be designed and built as a custom motion effect. **Why:** Apple calls a hint of movement the best identifier without giving a reason; custom effects are needed because no built-in Live Photo motion effects are provided. **Kind:** system-behaviour
- **HIG-live-photos-09** Where movement is not possible, show a system-provided badge above the photo, with or without text. **Why:** none stated. **Kind:** none
- **HIG-live-photos-10** Never show a playback button that a viewer could read as a video playback button. **Why:** Stated within the guideline itself: it could be mistaken for a video control. **Kind:** usability
- **HIG-live-photos-11** If a badge is shown, put it in the same place on every photo, typically a corner. **Why:** Consistency; Apple says a badge usually "looks best in a corner". **Kind:** aesthetic

## Maps (`maps`)
Source: https://developer.apple.com/design/human-interface-guidelines/maps

### Best practices
- **HIG-maps-01** In general, make the map interactive. **Why:** People expect to zoom, pan and otherwise interact with maps in familiar ways. **Kind:** expectation
- **HIG-maps-02** Avoid noninteractive elements that obscure the map. **Why:** They can interfere with people's expectations of how maps behave. **Kind:** expectation
- **HIG-maps-03** Use the default emphasis style (fully saturated colours) for most standard map uses without many custom elements. **Why:** It suits standard uses and keeps the map visually aligned with the Maps app when people may switch between the two. **Kind:** expectation
- **HIG-maps-04** Use the muted emphasis style (desaturated map) when there is a lot of information-rich content. **Why:** The content stands out against the map. **Kind:** usability
- **HIG-maps-05** Help people find places, for example with search combined with category filters. **Why:** Filters make common categories easy to find (Apple's example: store types in a shopping mall). **Kind:** usability
- **HIG-maps-06** Clearly mark what people select, using distinct styling such as an outline and a colour variation. **Why:** To draw attention to the selection. **Kind:** usability **Evidence:** AX-05 agrees (outline in addition to colour)
- **HIG-maps-07** Cluster overlapping points of interest under a single pin that expands as people zoom in. **Why:** To improve map legibility. **Kind:** usability
- **HIG-maps-08** Keep the Apple logo and legal link visible; interface elements may cover them temporarily but not permanently. **Why:** none stated. **Kind:** none
- **HIG-maps-09** Separate the logo and link from the map edges and from custom controls with adequate padding. **Why:** none stated. **Kind:** none **Values:** Apple's example: 7 points at the sides, 10 points above and below
- **HIG-maps-10** Do not let the logo and link move with the interface; they should appear fixed to the map. **Why:** none stated. **Kind:** none
- **HIG-maps-11** If custom interface can move relative to the map, place the logo and link relative to the lowest position of that element. **Why:** none stated. **Kind:** none **Values:** Apple's example: 10 points above the lowest resting position of a pull-up card
- **HIG-maps-12** Expect the Apple logo and legal link to be absent on very small maps. **Why:** System behaviour. **Kind:** system-behaviour **Values:** not shown on maps smaller than 200x100 pixels

### Custom information
- **HIG-maps-13** Style annotations to match the app: the tint can be changed, and the icon can be replaced by a string or an image such as a logo. **Why:** The default marker is red with a white pin; changing it lets annotations match the app's colour scheme. **Kind:** aesthetic
- **HIG-maps-14** Keep an annotation's icon string short. **Why:** Readability. **Kind:** usability **Values:** two to three characters (any characters, including Unicode, are allowed)
- **HIG-maps-15** When custom information relates to standard map features, consider making those features independently selectable. **Why:** The system treats Apple-provided features (points of interest, territories, physical features) separately from added annotations, and custom appearance and information can be configured for them on selection. **Kind:** system-behaviour
- **HIG-maps-16** Use overlays for map areas tied to the app's content; use the "above roads" level (the default) when people should still sense what lies beneath. **Why:** It sits above roads but below buildings, trees and other features, so the area reads as a defined space while what is under it remains apparent. **Kind:** usability
- **HIG-maps-17** Use the "above labels" overlay level for content that should be fully abstracted from the map, or to hide irrelevant areas. **Why:** It sits above roads and labels and hides everything beneath. **Kind:** system-behaviour
- **HIG-maps-18** Ensure enough contrast between custom controls and the map, for example with a thin stroke, a light drop shadow, or blend modes applied to the map area. **Why:** With too little contrast, controls are hard to see and can blend into the map. **Kind:** usability **Evidence:** AX-01 narrower (AX-01 gives 3:1 for UI components; Apple gives no ratio)

### Place cards: displaying place cards in a map
- **HIG-maps-19** Consider presenting a place card directly in the map when someone selects a place the app specifies. **Why:** Apple calls it a good way to give place information on a map with several specified places. **Kind:** usability
- **HIG-maps-20** Consider also showing place cards for other places (points of interest, territories, physical features). **Why:** They give people useful context about nearby places. **Kind:** usability
- **HIG-maps-21** Know the system place card styles: automatic (system picks by map view size), callout (full, compact, or automatic), caption (shows an "Open in Apple Maps" link) and sheet. **Why:** System behaviour; the full callout appears as a popover in iPadOS and as a sheet in iOS. **Kind:** system-behaviour
- **HIG-maps-22** Choose the place card style to suit the map's presentation; for a small map with many annotations consider the compact callout. **Why:** The full callout is the richest, but the compact callout saves space and keeps the other places in context. **Kind:** usability
- **HIG-maps-23** Check that place card content stays viewable across devices and window sizes; a minimum width can be set for full callouts. **Why:** To stop text overflowing on smaller devices. **Kind:** usability
- **HIG-maps-24** Avoid duplicating information; if the app already shows what a full callout would, consider the compact callout or caption style. **Why:** The full callout might repeat information already on screen. **Kind:** usability
- **HIG-maps-25** Keep the selected location visible while its place card is shown; an offset can be set and the card pointed at the location. **Why:** People keep a sense of where the place is while reading its details. **Kind:** usability

### Place cards: adding place cards outside of a map
- **HIG-maps-26** Place cards may be presented outside a map, for example from a list of search results or a store locator. **Why:** Some content is better shown as a list than a map. **Kind:** usability
- **HIG-maps-27** If a place card is not shown directly within a map view, include a map in the place card. **Why:** none stated (given as a requirement). **Kind:** none
- **HIG-maps-28** Use location-related cues in surrounding content, such as place names and addresses beside a details button, or a map pin icon with the place name where space is tight. **Why:** They signal that a place card can be opened. **Kind:** usability

### Indoor maps
- **HIG-maps-29** Vary map detail with zoom level: show large areas such as rooms and buildings at every level and add finer features and labels as people zoom in. **Why:** Too much detail makes the map look cluttered. **Kind:** usability
- **HIG-maps-30** Differentiate map features with distinctive styling, using colour together with icons. **Why:** It distinguishes kinds of areas, stores and services and helps people find things quickly. **Kind:** usability **Evidence:** AX-05 agrees (colour paired with icons)
- **HIG-maps-31** Offer a floor picker when the venue has several levels. **Why:** People can jump between floors quickly. **Kind:** usability
- **HIG-maps-32** Keep floor labels concise; a list of floor numbers is usually enough, without floor names. **Why:** Simplicity. **Kind:** usability
- **HIG-maps-33** Include surrounding areas such as adjacent streets and nearby locations. **Why:** They help orient people. **Kind:** usability
- **HIG-maps-34** If surrounding areas are noninteractive, dim them and give them a distinct colour. **Why:** So they read as supplemental. **Kind:** usability
- **HIG-maps-35** Consider routing between the venue and nearby transit points (bus stops, stations, parking), and a quick switch to Apple Maps. **Why:** It eases entering and leaving the venue and gives access to more navigation options. **Kind:** usability
- **HIG-maps-36** Limit scrolling beyond the venue, keep at least part of the indoor map on screen where possible, and adjust the permitted scrolling by zoom level. **Why:** People can get lost "when they swipe too hard"; limiting scrolling keeps them oriented. **Kind:** usability
- **HIG-maps-37** Make the indoor map feel like part of the app: match overlays, icons and text to the app's style and do not copy the look of Apple Maps. **Why:** So it feels like "a natural extension" of the app. **Kind:** aesthetic

## NFC (`nfc`)
Source: https://developer.apple.com/design/human-interface-guidelines/nfc

### In-app tag reading
- **HIG-nfc-01** Expect a scanning sheet to be shown whenever people are about to scan; in-app reading works while the app is active and can cover one or several objects. **Why:** System behaviour. **Kind:** system-behaviour
- **HIG-nfc-02** Do not encourage people to touch objects; write "scan" and "hold near", not "tap" and "touch". **Why:** The device only has to be close to the tag, not in contact with it. **Kind:** system-behaviour
- **HIG-nfc-03** Use approachable wording and avoid technical terms such as NFC, Core NFC, Near-field communication and tag. **Why:** NFC "may be unfamiliar to some people". **Kind:** usability
- **HIG-nfc-04** Write the scanning sheet instruction as a complete sentence in sentence case with ending punctuation. **Why:** none stated. **Kind:** none
- **HIG-nfc-05** Name the object to scan, and change the text for later scans (Apple's pattern: first "Hold your iPhone near the [object name] to learn more about it.", then "Now hold your iPhone near another [object name]."). **Why:** none stated. **Kind:** none
- **HIG-nfc-06** Keep the instruction short. **Why:** To avoid truncation. **Kind:** system-behaviour **Evidence:** RT-10 broader (both address truncation; Apple says shorten, RT-10 adds front-loading)

### Background tag reading
- **HIG-nfc-07** Understand background tag reading: on supporting devices the system looks for compatible tags whenever the screen is lit and shows a notification people tap to pass the tag data to the app. **Why:** System behaviour; it is unavailable while an NFC scanning sheet is visible, while Wallet or Apple Pay is in use, while cameras are in use, in Airplane Mode, and while the device is locked after a restart. **Kind:** system-behaviour
- **HIG-nfc-08** Support in-app tag reading as well as background reading. **Why:** Some devices do not support background tag reading. **Kind:** system-behaviour

## Photo editing (`photo-editing`)
Source: https://developer.apple.com/design/human-interface-guidelines/photo-editing

### Overview
- **HIG-photo-editing-01** Design the extension for its host: it opens from the Photos edit-mode toolbar in a modal view with a top toolbar, and dismissing that view either confirms and saves the edit or cancels it. **Why:** System behaviour; edits are saved as new files and the originals are preserved. **Kind:** system-behaviour

### Best practices
- **HIG-photo-editing-02** When someone taps Cancel after making edits, ask for confirmation and say the edits will be lost. **Why:** Editing a photo or video can be time-consuming. **Kind:** usability
- **HIG-photo-editing-03** Skip the confirmation if no edits have been made. **Why:** none stated (Apple says there is no need). **Kind:** none
- **HIG-photo-editing-04** Do not add a custom top toolbar. **Why:** The modal view already has one; a second is "confusing" and takes room from the content being edited. **Kind:** usability
- **HIG-photo-editing-05** Let people preview the result before they close the extension and return to Photos. **Why:** It is hard to approve an edit without seeing it. **Kind:** usability
- **HIG-photo-editing-06** Use the app icon as the extension icon. **Why:** It "instills confidence" that the extension comes from the app. **Kind:** privacy-trust

## ResearchKit (`researchkit`)
Source: https://developer.apple.com/design/human-interface-guidelines/researchkit

### Creating the onboarding experience
- **HIG-researchkit-01** Make the onboarding screens clear. **Why:** They are not usually revisited once completed. **Kind:** usability
- **HIG-researchkit-02** Always show the onboarding screens in the set order: introduction, eligibility, informed consent, data-access permission. **Why:** none stated. **Kind:** none

### 1. Introduction
- **HIG-researchkit-03** Write an introduction that informs and gives a call to action, describing the study's subject and purpose clearly. **Why:** none stated. **Kind:** none
- **HIG-researchkit-04** Let existing participants log in quickly and continue a study in progress. **Why:** none stated. **Kind:** none

### 2. Determine eligibility
- **HIG-researchkit-05** Establish eligibility as early as possible. **Why:** People who are not eligible have no need to go on to consent. **Kind:** usability
- **HIG-researchkit-06** Present only the eligibility requirements the study needs. **Why:** none stated. **Kind:** none **Evidence:** FI-09 agrees (ask only for what is needed)
- **HIG-researchkit-07** Describe requirements in simple, straightforward language and make the information easy to enter. **Why:** none stated. **Kind:** none

### 3. Get informed consent
- **HIG-researchkit-08** Make sure participants understand the study before taking consent, including any legal, institutional review board or ethics board requirements, and comply with the applicable App Store guidelines on consent. **Why:** Legal, review-board and App Store requirements. **Kind:** business-policy
- **HIG-researchkit-09** Split a long consent form into sections, each on one aspect of the study (such as data gathering, data use, benefits, risks, time commitment, withdrawal), with a plain high-level overview and, where needed, a Learn More button for detail. **Why:** Stated only as making the form "easily digestible". **Kind:** usability
- **HIG-researchkit-10** Let participants view the whole consent form before they agree. **Why:** none stated. **Kind:** none
- **HIG-researchkit-11** Where it makes sense, add a quiz that tests the participant's understanding. **Why:** It can cover questions that would be asked when taking consent in person. **Kind:** privacy-trust
- **HIG-researchkit-12** After the participant agrees, confirm, then collect a signature and, if appropriate, contact details; most research apps email a PDF of the consent form. **Why:** none stated (described as the typical flow). **Kind:** none

### 4. Request permission to access data
- **HIG-researchkit-13** Ask permission to access the device or data, and explain clearly why the app needs location, Health or other data. **Why:** none stated. **Kind:** none **Evidence:** NG-16 agrees (give a reason with a permission request)
- **HIG-researchkit-14** Do not request access to data that is not critical to the study. **Why:** none stated. **Kind:** none
- **HIG-researchkit-15** Ask for notification permission only if the app requires it. **Why:** none stated. **Kind:** none

### Conducting research
- **HIG-researchkit-16** Tell participants how many questions a survey has and roughly how long it takes. **Why:** none stated beyond keeping participants engaged. **Kind:** none
- **HIG-researchkit-17** Use one screen per survey question. **Why:** none stated. **Kind:** none
- **HIG-researchkit-18** Show participants their progress through the survey. **Why:** none stated. **Kind:** none
- **HIG-researchkit-19** Keep each survey as short as possible. **Why:** Apple asserts that several short surveys "tend to work better than one long survey". **Kind:** usability
- **HIG-researchkit-20** Where a question needs explanation, set the question in the standard font and the explanation slightly smaller. **Why:** none stated. **Kind:** none **Values:** "slightly smaller" (no size given)
- **HIG-researchkit-21** Tell participants when the survey is finished. **Why:** none stated. **Kind:** none
- **HIG-researchkit-22** Describe how to perform an active task in clear, simple language. **Why:** To encourage participants to do the task and give them "the best chance of success". **Kind:** usability
- **HIG-researchkit-23** Explain any requirements of an active task, such as a particular time or circumstances. **Why:** Same reason as the previous entry. **Kind:** usability
- **HIG-researchkit-24** Make it obvious when an active task is complete. **Why:** Same reason as the previous entry. **Kind:** usability

### Managing personal information and providing encouragement
- **HIG-researchkit-25** Ideally keep the profile screen and the progress screen reachable at all times. **Why:** none stated. **Kind:** none
- **HIG-researchkit-26** Use a profile screen for editing data that may change during the study, reminders of upcoming activities, an easy way to leave the study, and access to the consent document and privacy policy. **Why:** To help participants manage personal data related to the study. **Kind:** privacy-trust
- **HIG-researchkit-27** Use a dashboard with encouraging feedback such as daily progress, weekly assessments, activity results and comparison with aggregated results from other participants. **Why:** To show progress and motivate participants to continue. **Kind:** usability

## SharePlay (`shareplay`)
Source: https://developer.apple.com/design/human-interface-guidelines/shareplay

### Overview
- **HIG-shareplay-01** Design around what the system does: it keeps an activity in sync across devices alongside FaceTime or Messages, asks each participant to open the app, invites those without it to download it, and prompts anyone lacking access to bought or subscribed content to download or subscribe. **Why:** System behaviour; each participant needs their own copy or subscription. **Kind:** system-behaviour

### Best practices
- **HIG-shareplay-02** Use SharePlay for real-time experiences. **Why:** It is designed for things people do together at the same moment. **Kind:** system-behaviour
- **HIG-shareplay-03** To support asynchronous collaboration as well, let people share or save the activity when the session ends. **Why:** People can then keep contributing on their own schedule. **Kind:** usability
- **HIG-shareplay-04** Fit the experience to the activity: one shared view for watching or browsing, views adapted to each person's role for activities such as games. **Why:** Apple says a shared view makes sense for many activities and others "feel richer" with role-specific views. **Kind:** usability
- **HIG-shareplay-05** Design activities that work across Apple platforms. **Why:** People share with others on different devices, in different settings and through different communication methods, and everyone should be able to take part. **Kind:** usability
- **HIG-shareplay-06** Give people a clear, recognisable way to start an activity, such as a button with the SharePlay symbol; system features like the share sheet can also start one. **Why:** none stated. **Kind:** none
- **HIG-shareplay-07** When someone joins, take them to the shared content quickly and do not show unrelated views. **Why:** none stated beyond joining "without friction". **Kind:** none
- **HIG-shareplay-08** If joining requires signing in, downloading content or subscribing, guide people through it in a view that dismisses as soon as they finish. **Why:** none stated. **Kind:** none
- **HIG-shareplay-09** For purchases or subscriptions, offer provisional access to nonsubscribers or support Family Sharing. **Why:** To lower the barrier to joining. **Kind:** usability
- **HIG-shareplay-10** Defer nonessential steps to more natural moments (Apple's example: join a match now, set up profiles once connected). **Why:** none stated. **Kind:** none
- **HIG-shareplay-11** Describe activities clearly and concisely (for a movie: title, short summary, poster image). **Why:** A clear description helps an invited person understand what they are about to join. **Kind:** usability
- **HIG-shareplay-12** Keep activity descriptions brief. **Why:** To avoid truncation. **Kind:** system-behaviour **Evidence:** RT-10 broader (both address truncation; Apple says shorten)
- **HIG-shareplay-13** When one person's action changes the activity for everyone, show who is doing what with in-app cues. **Why:** People need to understand why the activity changed; showing a participant's initials beside a contribution strengthens "the sense of presence". **Kind:** usability
- **HIG-shareplay-14** For media, rely on system-coordinated playback. **Why:** The system can coordinate playback across devices, so a pause by one person pauses for all. **Kind:** system-behaviour
- **HIG-shareplay-15** Use the term SharePlay only as a noun or as a verb naming an action; do not pair it with an adjective or alter it (SharePlayed, SharePlays, SharePlaying). **Why:** none stated. **Kind:** none

### Platform considerations: iOS, iPadOS, macOS
- **HIG-shareplay-16** Support Picture in Picture for shared video on iPhone and iPad. **Why:** People can keep watching together while doing other things on the device. **Kind:** usability

## ShazamKit (`shazamkit`)
Source: https://developer.apple.com/design/human-interface-guidelines/shazamkit

### Overview
- **HIG-shazamkit-01** Request microphone access when the microphone is needed for audio samples, and help people understand why access is requested. **Why:** Apple says this matters for every permission request (it points to the Privacy page). **Kind:** privacy-trust **Evidence:** NG-16 agrees (give a reason with a permission request)

### Best practices
- **HIG-shazamkit-02** Stop recording as soon as possible; record only as long as the sample requires. **Why:** People who allow recording for recognition "don't expect the microphone to stay on"; brief recording helps preserve privacy. **Kind:** privacy-trust
- **HIG-shazamkit-03** Let people approve before the app stores recognised songs in their iCloud library. **Why:** People appreciate control over which apps can store content in their library, even though the system shows the app as the source of the song. **Kind:** privacy-trust

## Sign in with Apple (`sign-in-with-apple`)
Source: https://developer.apple.com/design/human-interface-guidelines/sign-in-with-apple

### Overview
- **HIG-sign-in-with-apple-01** Consider supporting Sign in with Apple, which can be offered on every platform including non-Apple ones. **Why:** People use an existing Apple Account and skip form filling, email verification and choosing a password; they can share a random relay email address; authentication uses Face ID, Touch ID or Optic ID with two-factor authentication built in; Apple says it does not use the feature to profile people. **Kind:** usability **Evidence:** FI-09 agrees (fewer fields to complete)

### Offering Sign in with Apple
- **HIG-sign-in-with-apple-02** Ask people to sign in only in exchange for value, and show a brief, approachable description of the benefits. **Why:** People need to understand why they are being asked to sign in. **Kind:** usability
- **HIG-sign-in-with-apple-03** Delay sign-in as long as possible and let people get to know the app first. **Why:** Apple asserts that people "often abandon apps" when forced to sign in before doing anything useful. **Kind:** usability
- **HIG-sign-in-with-apple-04** If an account is required, explain why, have people set it up, and only then offer Sign in with Apple and any other sign-in methods. **Why:** none stated. **Kind:** none
- **HIG-sign-in-with-apple-05** Consider letting people link an existing account to Sign in with Apple. **Why:** They gain its convenience while keeping access to the information in the account they already have. **Kind:** usability
- **HIG-sign-in-with-apple-06** Offer linking before or after sign-in: suggest it when a shared email address matches an existing account, or show a suggestion in account settings (or another logical place) after a user name and password sign-in. **Why:** none stated. **Kind:** none
- **HIG-sign-in-with-apple-07** In a commerce app, ask people to create an account only after they have made a purchase; with guest checkout, offer quick account creation once the transaction completes (for Apple Pay, on the order confirmation page). **Why:** none stated. **Kind:** none
- **HIG-sign-in-with-apple-08** Do not ask again for a name and email address already supplied during an Apple Pay transaction. **Why:** The information has already been provided. **Kind:** usability **Evidence:** FI-09 agrees (do not ask for what is not needed)
- **HIG-sign-in-with-apple-09** Welcome people to their new account as soon as Sign in with Apple completes, without first asking for information that is not required. **Why:** So people can use the account right away. **Kind:** usability **Evidence:** FI-09 agrees (defer non-required fields)
- **HIG-sign-in-with-apple-10** Show when people are signed in, for example the phrase "Using Sign in with Apple" in a settings or account screen. **Why:** It helps people confirm which sign-in method they used. **Kind:** usability

### Collecting data
- **HIG-sign-in-with-apple-11** Keep data requests during account setup to a minimum, explain why any extra data is needed, and clearly display the data received. **Why:** People value Sign in with Apple for privacy and convenience, and this builds on the trust they place in it. **Kind:** privacy-trust **Evidence:** FI-09 agrees (remove unneeded fields; Apple's reason is trust)
- **HIG-sign-in-with-apple-12** Make clear whether extra data is required or only recommended: for legally or contractually required data, say that it must be supplied to finish setup; for optional data, say that it is optional and explain the benefit. **Why:** none stated beyond making sure people understand. **Kind:** none **Evidence:** FI-18 agrees (mark required and optional explicitly)
- **HIG-sign-in-with-apple-13** Do not ask people for a password unless they have stopped using Sign in with Apple with the app or site. **Why:** A key benefit is not having to "create and memorize additional passwords". **Kind:** usability
- **HIG-sign-in-with-apple-14** Do not ask for a personal email address when someone has supplied a private relay address. **Why:** Apple calls it essential to respect the person's choice and not override it. **Kind:** privacy-trust
- **HIG-sign-in-with-apple-15** Where identification by email is needed (customer service, retail), show people their relay address in the app or site, direct them to Settings > Apple Account > Password & Security > Apps using Apple Account, or use another identifier such as an order number or a phone number collected with the purchase. **Why:** none stated (alternatives to overriding the relay address). **Kind:** none
- **HIG-sign-in-with-apple-16** Let people use the app before asking for optional data, and suggest sharing it at the point where it helps them (for example a phone number for text updates). **Why:** People discover where sharing more benefits them. **Kind:** usability
- **HIG-sign-in-with-apple-17** If people decline to give optional information, do not block their account or any feature. **Why:** none stated. **Kind:** none
- **HIG-sign-in-with-apple-18** Be open about the data collected, for example by greeting people with the name or email address they shared. **Why:** People value knowing how their data is used; showing it establishes the use and shows where to find a relay address; if not all supplied data is displayed, people "are likely to wonder why you asked for it". **Kind:** privacy-trust

### Displaying buttons
- **HIG-sign-in-with-apple-19** Display the Sign in with Apple button prominently: no smaller than other sign-in buttons and visible without scrolling. **Why:** none stated. **Kind:** none **Evidence:** NG-12 agrees (primary action in the first screenful)

### Using the system-provided buttons
- **HIG-sign-in-with-apple-20** Prefer the system-provided button APIs. **Why:** They guarantee an Apple-approved appearance, keep the contents in proportion as the style changes, translate the title into the device language, allow a configurable corner radius (iOS, macOS, web) and include a system alternative text label for VoiceOver. **Kind:** system-behaviour **Evidence:** AX-04 agrees (accessible name supplied)
- **HIG-sign-in-with-apple-21** Choose the title variant that matches the app's sign-in wording and use it consistently. **Why:** none stated. **Kind:** none
- **HIG-sign-in-with-apple-22** Choose the button appearance (white, white with outline, or black) that works best with the background. **Why:** Contrast with the background. **Kind:** usability
- **HIG-sign-in-with-apple-23** Use the white style on dark backgrounds that give enough contrast. **Why:** Contrast. **Kind:** usability
- **HIG-sign-in-with-apple-24** Use the white-with-outline style (iOS, macOS, web) on white or light backgrounds that do not contrast enough with the white fill; avoid it on dark or saturated backgrounds. **Why:** On dark or saturated backgrounds the black outline "can add visual clutter". **Kind:** aesthetic
- **HIG-sign-in-with-apple-25** Use the black style on white or light backgrounds that give enough contrast, never on black or dark backgrounds. **Why:** Contrast. **Kind:** usability

### Button size and corner radius
- **HIG-sign-in-with-apple-26** Adjust the corner radius (from square corners to a capsule) to match the app's other buttons. **Why:** To match their appearance; the default has rounded corners. **Kind:** aesthetic
- **HIG-sign-in-with-apple-27** Keep to the minimum button size and surrounding margin in iOS, macOS and the web. **Why:** Apple notes the title length varies with locale; no other reason. **Kind:** system-behaviour **Values:** minimum width 140pt (140px @1x, 280px @2x); minimum height 30pt (30px @1x, 60px @2x); minimum margin 1/10 of the button's height **Evidence:** TT-03 conflicts in part (30 pt minimum height is below the 44 pt convention; the same page calls 44 points the default and recommended height in iOS)

### Creating a custom Sign in with Apple button
- **HIG-sign-in-with-apple-28** Create a custom button (iOS, macOS, web) only if the interface requires it, and make sure people can instantly identify it as a Sign in with Apple button. **Why:** If it differs too much from the standard one, people "may not feel comfortable" using it. **Kind:** privacy-trust
- **HIG-sign-in-with-apple-29** Expect custom buttons to be reviewed. **Why:** App Review evaluates all custom Sign in with Apple buttons. **Kind:** business-policy
- **HIG-sign-in-with-apple-30** Use only the logo artwork downloaded from Apple Design Resources and never draw a custom Apple logo. **Why:** none stated. **Kind:** none **Values:** logo files come in PNG, SVG and PDF, in black and white versions, for logo-only and logo-plus-text buttons
- **HIG-sign-in-with-apple-31** Use the logo file to position the Apple logo inside a button; never use the Apple logo itself as a button. **Why:** none stated. **Kind:** none
- **HIG-sign-in-with-apple-32** Match the logo file's height to the button's height, do not crop the file, and do not add vertical padding. **Why:** The files already include padding that keeps the logo in proportion to the button and, for buttons with text, a minimum margin between the logo and the leading edge and title. **Kind:** system-behaviour
- **HIG-sign-in-with-apple-33** Do not change the titles (only "Sign in with Apple", "Sign up with Apple" or "Continue with Apple"), the general shape (logo-plus-text buttons are always rectangular; logo-only buttons may be circular or rectangular) or the logo and title colours (both black or both white, no custom colours). **Why:** To stay visually consistent with the system-provided button. **Kind:** expectation
- **HIG-sign-in-with-apple-34** The title font (including weight and size), title case (all capitals allowed), background (overall still black or white, with a subtle texture or gradient if needed), corner radius, and bezel and shadow may be changed. **Why:** To coordinate with the app's design. **Kind:** aesthetic

### Custom buttons with a logo and text
- **HIG-sign-in-with-apple-35** Pick the logo file format by button height: SVG or PDF at any height, PNG only at 44 points. **Why:** SVG and PDF are vector formats; Apple calls 44 points "the default (and recommended) button height in iOS". **Kind:** system-behaviour **Values:** 44 points **Evidence:** TT-03 agrees (44 pt as the iOS default)
- **HIG-sign-in-with-apple-36** Use the small, medium or large logo size that matches the logos in the other sign-up buttons shown. **Why:** So logo sizes match across buttons. **Kind:** aesthetic
- **HIG-sign-in-with-apple-37** Prefer the system font for the title, and with any font keep the system's proportion between title and button height. **Why:** The custom button must use the same proportions as the system button. **Kind:** expectation **Values:** with the system font, title font size is 43% of button height (button height is 233% of the title font size, rounded to the nearest integer)
- **HIG-sign-in-with-apple-38** In general keep the title's capitalisation (first word and "Apple" capitalised, the rest lowercase) unless the interface uses only uppercase. **Why:** none stated. **Kind:** none
- **HIG-sign-in-with-apple-39** Keep title and logo vertically aligned: centre the title vertically in the button, then add the logo image at the button's full height. **Why:** The logo image includes top and bottom padding, so this keeps title, logo and button aligned. **Kind:** system-behaviour
- **HIG-sign-in-with-apple-40** If needed, inset the logo by adjusting the space between it and the button's leading edge. **Why:** To align the Apple logo horizontally with other authentication logos. **Kind:** aesthetic
- **HIG-sign-in-with-apple-41** Keep a minimum margin between the title and the right edge of the button. **Why:** none stated. **Kind:** none **Values:** at least 8% of the button's width
- **HIG-sign-in-with-apple-42** Keep to the minimum button size and surrounding margin for custom buttons. **Why:** Apple notes the title length varies with locale; no other reason. **Kind:** system-behaviour **Values:** minimum width 140 pt (140 px @1x, 280 px @2x); minimum height 30 pt (30 px @1x, 60 px @2x); minimum margin 1/10 of the button's height **Evidence:** TT-03 conflicts in part (30 pt minimum height is below the 44 pt convention)

### Custom logo-only buttons
- **HIG-sign-in-with-apple-43** Pick the logo-only file format by button size: SVG or PDF at any size, PNG only at 44x44 pt. **Why:** SVG and PDF are vector formats. **Kind:** system-behaviour **Values:** 44x44 pt **Evidence:** TT-03 agrees (44 pt)
- **HIG-sign-in-with-apple-44** Do not add horizontal padding to a logo-only image. **Why:** A logo-only button always has a 1:1 aspect ratio and the artwork already has the right padding on every side. **Kind:** system-behaviour **Values:** 1:1 aspect ratio
- **HIG-sign-in-with-apple-45** Change the default square shape with a mask (for example circular or rounded rectangle); never crop the artwork to reduce its built-in padding, never use the logo by itself, and avoid adding padding. **Why:** none stated. **Kind:** none
- **HIG-sign-in-with-apple-46** Keep a minimum margin around a logo-only button. **Why:** none stated. **Kind:** none **Values:** at least 1/10 of the button's height

## Siri (`siri`)
Source: https://developer.apple.com/design/human-interface-guidelines/siri

### Getting your app to work with Siri
- **HIG-siri-01** Expose the app's actions (intents) and content (entities) through the App Intents framework. **Why:** By default the system has no specific awareness of what an app can do or contains; exposing them makes them available to Siri, Spotlight and Shortcuts. **Kind:** system-behaviour
- **HIG-siri-02** Where the app falls in a common area such as email, music or photos, associate its features and content with App schema domains. **Why:** The system's existing knowledge then handles requests with more natural conversation and deeper contextual understanding. **Kind:** system-behaviour

### Sharing contextual information
- **HIG-siri-03** Annotate views and other content with app entities to tell the system what is on screen. **Why:** Siri can then work out what a person means when they refer to on-screen content during a conversation. **Kind:** system-behaviour
- **HIG-siri-04** Donate entities to the on-device Spotlight index. **Why:** The app's information becomes available to people searching in Spotlight or with Siri. **Kind:** system-behaviour
- **HIG-siri-05** Donate actions people take (such as recent activity or items they showed interest in) as intents. **Why:** Siri can anticipate future actions and surface them in system experiences at suitable times. **Kind:** system-behaviour

### Best practices
- **HIG-siri-06** Identify the app's most popular actions and when and where they happen. **Why:** Knowing the contexts (for example hands-free use or a particular device) helps prioritise which actions and content to expose and informs the design. **Kind:** usability
- **HIG-siri-07** Name content and actions with terms people are most likely to recognise. **Why:** It makes interacting through Siri "more natural and intuitive". **Kind:** usability
- **HIG-siri-08** Give Spotlight relevant content (recent searches, favourites or bookmarks, a wishlist) instead of everything; categories such as email or messaging may justify the whole catalogue. **Why:** Relevance to the person's own context. **Kind:** usability
- **HIG-siri-09** Do not put advertisements, marketing or in-app purchase pitches in content Siri delivers. **Why:** none stated. **Kind:** none
- **HIG-siri-10** Provide a custom response only when the built-in responses do not meet the app's needs. **Why:** Siri is designed to anticipate many natural-language requests and respond helpfully with no extra configuration. **Kind:** system-behaviour

### Customizing your app's experience with Siri
- **HIG-siri-11** Use App Shortcuts for functionality outside the schema domains, and do not depend on optional custom properties (such as snippets) always appearing. **Why:** Responses appear in many contexts, some not visual, so optional properties may be omitted. **Kind:** system-behaviour
- **HIG-siri-12** Write response dialogue that is clear and descriptive, and customise default follow-up questions (Apple's example: "Which soup?" over "Which one?"). **Why:** An effective response makes clear what happens when Siri performs the action. **Kind:** usability
- **HIG-siri-13** Keep responses as succinct as possible: use the conversation's context to drop details, and leave out unnecessary words and attempts at humour. **Why:** People may hear the same response many times, and extra words and humour "can become irritating over time". **Kind:** usability **Evidence:** RT-09 agrees (concise copy)
- **HIG-siri-14** Provide responses that work both spoken and on screen, with a voice response that stands alone without visual elements. **Why:** Siri chooses the delivery method for the situation (Apple's example: on screen on iPhone, spoken through AirPods). **Kind:** system-behaviour
- **HIG-siri-15** Avoid specific pronouns in dialogue when they are not needed (Apple's example: "Who should I send it to?"). **Why:** An inclusion reason: to make interactions welcoming for everyone. **Kind:** usability
- **HIG-siri-16** Ask an open-ended follow-up question when the full list of options is too long. **Why:** Siri could not read the full list in a timely way; the question narrows the scope. **Kind:** usability
- **HIG-siri-17** Keep responses device-independent where possible; if a device must be named, make sure it is accurate and makes sense in context. **Why:** A request made on one device can take effect on another, so device-specific wording can be "confusing or misleading". **Kind:** usability
- **HIG-siri-18** Leave the app name out of responses. **Why:** The system already gives verbal and visual attribution for the app. **Kind:** system-behaviour
- **HIG-siri-19** Use appropriate language, include no offensive language, and respect parental controls. **Why:** Many families restrict explicit and rated content with parental controls, and Siri may speak aloud where others can hear. **Kind:** privacy-trust
- **HIG-siri-20** Improve on default error descriptions with errors specific to the situation. **Why:** A specific error is much clearer than a generic one (Apple's example: saying the particular soup is sold out). **Kind:** usability **Evidence:** FI-08 agrees (specific, plain-language error messages; FI-08 concerns form fields)

### Editorial guidelines
- **HIG-siri-21** Refer to Siri by name, not with pronouns. **Why:** none stated (Apple points to its trademark guidelines). **Kind:** none
- **HIG-siri-22** Never impersonate Siri, reproduce its functionality, give a response that seems to come from Apple, or use reserved phrases such as "Call 911" or "Hey Siri". **Why:** The system reserves important actions and phrases for Siri. **Kind:** business-policy
- **HIG-siri-23** In localised text translate only the word "Hey" in "Hey Siri". **Why:** Siri is an Apple trademark and is never translated. **Kind:** business-policy **Values:** accepted translations by locale: ar_AE يا Siri; ar_SA يا Siri; da_DK Hej Siri; de_AT, de_CH, de_DE Hey Siri; en_AU, en_CA, en_GB, en_IE, en_IN, en_NZ, en_SG, en_US, en_ZA Hey Siri; es_CL, es_ES, es_MX, es_US Oye Siri; fi_FI Hei Siri; fr_BE, fr_CA, fr_CH, fr_FR Dis Siri; it_CH, it_IT Ehi Siri; ja_JP Hey Siri; ko_KR Siri야; ms_MY Hai Siri; nb_NO Hei Siri; nl_BE Hé, Siri; nl_NL Hé Siri; no_NO Hei Siri; pt_BR E aí Siri; ru_RU привет Siri; sv_SE Hej Siri; th_TH หวัดดี Siri; tr_TR Hey Siri; zh_CN 嘿Siri; zh_HK 喂 Siri; zh_TW 嘿 Siri

## Tap to Pay on iPhone (`tap-to-pay-on-iphone`)
Source: https://developer.apple.com/design/human-interface-guidelines/tap-to-pay-on-iphone

iPhone only; Apple states it is not supported in iPadOS. The "people" in this page are merchants.

### Overview
- **HIG-tap-to-pay-on-iphone-01** Before integrating, work with a supported payment service provider (PSP), request the Tap to Pay on iPhone entitlement, and use the Proximity Reader APIs (directly or through the PSP's SDK). **Why:** Programme requirements. **Kind:** business-policy

### Enabling Tap to Pay on iPhone
- **HIG-tap-to-pay-on-iphone-02** Have the merchant accept the relevant terms and conditions before enabling the feature or configuring the device, checking status through the API and showing the acceptance flow only when needed. **Why:** Acceptance is required before the app can enable the feature. **Kind:** business-policy
- **HIG-tap-to-pay-on-iphone-03** Help merchants accept the terms before they start dealing with customers, for example through buttons in in-app messaging or onboarding. **Why:** Acceptance must come before the initial device configuration, so it works well ahead of checkout or any customer-facing flow. **Kind:** usability
- **HIG-tap-to-pay-on-iphone-04** Show the terms and conditions only to an administrative user; if someone else tries to activate the feature, explain that administrator access is required. **Why:** none stated. **Kind:** none
- **HIG-tap-to-pay-on-iphone-05** If most users are enterprise or nonadministrative, let an administrator accept the terms through a web interface or another app, which may run on devices other than iPhone. **Why:** none stated. **Kind:** none
- **HIG-tap-to-pay-on-iphone-06** If the PSP requires particular iOS versions, show the terms only after the merchant has updated the device. **Why:** PSP version requirements. **Kind:** business-policy

### Educating merchants
- **HIG-tap-to-pay-on-iphone-07** Give merchants a tutorial that describes the supported payment types and shows how to accept each. **Why:** Some merchants "may be unfamiliar" with the feature and need a quick, easy start. **Kind:** usability **Evidence:** NG-17 narrower (NG-17 tested static first-launch tutorials in four consumer apps and found no benefit; it did not test this kind of task education)
- **HIG-tap-to-pay-on-iphone-08** Offer the tutorial through a Learn More option in in-app messaging, automatically after the terms are accepted, automatically to new users, or in a consistent place such as help or settings. **Why:** none stated. **Kind:** none **Evidence:** NG-17 conflicts in part (Apple suggests auto-presenting a tutorial to new users)
- **HIG-tap-to-pay-on-iphone-09** Build the tutorial from Apple-approved assets in the Tap to Pay on iPhone marketing guidelines, or use the ProximityReaderDiscovery API for a pre-built education experience. **Why:** Apple keeps the API's content up to date and localised for the merchant's region. **Kind:** system-behaviour
- **HIG-tap-to-pay-on-iphone-10** A custom tutorial must show how to launch a checkout flow for each payment type, how to help a customer position a contactless card or digital wallet on the merchant's device, and how to handle card PIN entry, including accessibility mode. **Why:** none stated. **Kind:** none
- **HIG-tap-to-pay-on-iphone-11** At the end of the tutorial, let merchants who have not yet accepted the terms do so. **Why:** none stated. **Kind:** none

### Checking out
- **HIG-tap-to-pay-on-iphone-12** Design checkout to offer other payment options as needed, to respond quickly if a merchant starts checkout before enabling the feature, to allow checkout while configuration is still running, and to present actions that change the total before checkout completes. **Why:** Checkout is "a time-sensitive action" and merchants need it to run smoothly. **Kind:** usability
- **HIG-tap-to-pay-on-iphone-13** Show Tap to Pay on iPhone as a checkout option whether or not it is enabled; when tapped, present the terms if needed and open the Tap to Pay screen automatically once configuration finishes. **Why:** Merchants can use the feature without leaving the checkout flow. **Kind:** usability
- **HIG-tap-to-pay-on-iphone-14** Prepare the feature as soon as the app starts and immediately after every return to the foreground. **Why:** Configuration is needed once per device and again each time the app becomes frontmost; preparing early minimises waiting. **Kind:** usability
- **HIG-tap-to-pay-on-iphone-15** Keep the checkout option selectable while configuration continues in the background, then show a progress indicator after selection. **Why:** Apple says merchants must always be able to select the option; no further reason. **Kind:** usability
- **HIG-tap-to-pay-on-iphone-16** Use an indeterminate progress indicator in most cases and a determinate one when the API reports that configuration is ongoing. **Why:** none stated. **Kind:** none **Evidence:** PF-08 agrees (determinate progress where progress is measurable)
- **HIG-tap-to-pay-on-iphone-17** If several payment-acceptance methods are supported, make the Tap to Pay on iPhone button easy to find without scrolling. **Why:** none stated. **Kind:** none **Evidence:** NG-12 agrees (primary action in the first screenful)
- **HIG-tap-to-pay-on-iphone-18** If no other payment-acceptance method is supported, open Tap to Pay on iPhone automatically when checkout begins. **Why:** none stated. **Kind:** none
- **HIG-tap-to-pay-on-iphone-19** Make it easy to switch between Tap to Pay on iPhone and supported hardware accessories: help merchants set up both together and let them choose the method during checkout without visiting settings. **Why:** To streamline the experience. **Kind:** usability
- **HIG-tap-to-pay-on-iphone-20** Label the activating button "Tap to Pay on iPhone" or, where space is tight, "Tap to Pay"; if it is the only method supported, the existing Charge or Checkout button may be reused. **Why:** none stated (Apple says these labels must be used). **Kind:** business-policy
- **HIG-tap-to-pay-on-iphone-21** If payment-method buttons carry icons, use the SF Symbol `wave.3.right.circle` or `wave.3.right.circle.fill` on the Tap to Pay on iPhone button. **Why:** none stated. **Kind:** none
- **HIG-tap-to-pay-on-iphone-22** Never put the Apple logo in a Tap to Pay on iPhone button. **Why:** none stated. **Kind:** none
- **HIG-tap-to-pay-on-iphone-23** Use the "Tap to Pay on iPhone" label only for payment actions. **Why:** none stated (given as a requirement). **Kind:** business-policy
- **HIG-tap-to-pay-on-iphone-24** Give the button the colour and shape that match the app's other buttons. **Why:** To coordinate with the interface. **Kind:** aesthetic
- **HIG-tap-to-pay-on-iphone-25** Settle the final amount, including tipping or other customer interactions that change it, before starting the Tap to Pay experience, and aim to show the final amount on the Tap to Pay screen. **Why:** none stated. **Kind:** none
- **HIG-tap-to-pay-on-iphone-26** Show any pre-payment options (such as choosing a payment type) after the merchant taps the button and before the Tap to Pay screen opens. **Why:** none stated. **Kind:** none

### Displaying results
- **HIG-tap-to-pay-on-iphone-27** Take responsibility for showing transaction results after a successful tap and for offering other payment options after a failed one. **Why:** The system shows only a checkmark (after a successful tap and any PIN entry) or an error screen, and hands the app encrypted payment data to send to the PSP. **Kind:** system-behaviour
- **HIG-tap-to-pay-on-iphone-28** Start processing the transaction as early as possible. **Why:** An API can return the result of a successful tap before the checkmark animation finishes. **Kind:** system-behaviour
- **HIG-tap-to-pay-on-iphone-29** Show a progress indicator while payment is authorising, after the Tap to Pay screen animation finishes and before the result screen. **Why:** Authorisation "can take several seconds" depending on connectivity; showing the indicator after the animation gives a smooth visual transition. **Kind:** usability **Values:** "several seconds" (no number given) **Evidence:** PF-08 agrees (progress during multi-second waits)
- **HIG-tap-to-pay-on-iphone-30** Display the transaction result clearly whether declined or successful. **Why:** Transactions can be declined for reasons such as insufficient funds, suspected fraud or an incorrect PIN. **Kind:** usability
- **HIG-tap-to-pay-on-iphone-31** Where possible, give merchants ways to offer a digital receipt, such as a QR code or a text message. **Why:** none stated. **Kind:** none
- **HIG-tap-to-pay-on-iphone-32** When a payment cannot complete with Tap to Pay on iPhone, help the merchant finish checkout: accept another form of payment such as cash, use another method such as external hardware or a payment link, or relaunch Tap to Pay for a different card. **Why:** A tap can fail when a card is unreadable, is from an unsupported network, does not allow the amount, or does not allow online PIN entry. **Kind:** system-behaviour
- **HIG-tap-to-pay-on-iphone-33** Be ready for regional cases after card data is received, and ask the PSP for guidance: an issuer may request a PIN after the tap where Strong Customer Authentication applies (so the PIN entry screen may be needed before the result), and Offline PIN markets may need PIN fallback such as a payment link. **Why:** Regional regulatory and card requirements. **Kind:** business-policy
- **HIG-tap-to-pay-on-iphone-34** When the system returns an error the merchant must deal with, describe the problem clearly and recommend a resolution (Apple's example: an alert recommending an iOS update). **Why:** none stated. **Kind:** none **Evidence:** FI-08 agrees (name the problem and the fix; FI-08 concerns form fields)
- **HIG-tap-to-pay-on-iphone-35** Make it easy to get help with issues merchants cannot resolve, by pointing to help content in the app or on the website and providing an action that contacts support. **Why:** none stated. **Kind:** none

### Additional interactions
- **HIG-tap-to-pay-on-iphone-36** For a button that reads a payment card with no transaction amount, use a generic label such as "Look Up", "Store Card", "Verify" or "Refund", and not "Tap to Pay on iPhone" or "Tap to Pay". **Why:** none stated (follows the payment-only labelling requirement). **Kind:** business-policy
- **HIG-tap-to-pay-on-iphone-37** Keep an independent loyalty-card transaction distinct from payment acceptance, with its own clearly labelled button free of "Tap to Pay on iPhone", "Tap to Pay" and other payment terms. **Why:** To help merchants avoid choosing the wrong button by mistake. **Kind:** usability

## VoiceOver (`voiceover`)
Source: https://developer.apple.com/design/human-interface-guidelines/voiceover

### Overview
- **HIG-voiceover-01** Support VoiceOver. **Why:** It lets people who are blind or have low vision get information and navigate when they cannot see the display. **Kind:** accessibility **Evidence:** AX-08 agrees (VoiceOver is the main mobile screen reader in the survey AX-08 cites)

### Descriptions
- **HIG-voiceover-02** Provide alternative labels for all key interface elements, replacing the generic default labels of system controls with ones that describe the app's functionality. **Why:** VoiceOver uses these labels, which are not visible on screen, to describe the interface aloud. **Kind:** accessibility **Evidence:** AX-04 agrees (accessible names)
- **HIG-voiceover-03** Add labels to every custom element. **Why:** Same reason as the previous entry. **Kind:** accessibility **Evidence:** AX-04 agrees (accessible names)
- **HIG-voiceover-04** Keep descriptions up to date as the interface and content change. **Why:** none stated. **Kind:** none
- **HIG-voiceover-05** Describe meaningful images. **Why:** Without descriptions, people cannot fully experience key images through VoiceOver. **Kind:** accessibility **Evidence:** AX-04 broader (AX-04 covers image controls; Apple extends to content images)
- **HIG-voiceover-06** In an image description, give only what the image itself conveys. **Why:** VoiceOver already helps people with the surrounding interface, such as nearby captions. **Kind:** accessibility
- **HIG-voiceover-07** Make charts and infographics fully accessible: give a concise description of what each conveys and make any interaction available to VoiceOver users. **Why:** The accessibility APIs can represent custom interactive elements so that assistive technologies can help people use them. **Kind:** accessibility
- **HIG-voiceover-08** Exclude purely decorative images from VoiceOver. **Why:** Describing them is unnecessary; leaving them out "shows respect for people's time and reduces cognitive load". **Kind:** accessibility **Evidence:** AX-04 agrees (hide decorative images)

### Navigation
- **HIG-voiceover-09** Give each page or screen a unique title that succinctly describes its content and purpose. **Why:** The title is the first thing an assistive technology gives someone on arriving at a screen. **Kind:** accessibility
- **HIG-voiceover-10** Use accurate section headings. **Why:** They help people build a mental model of the page's information hierarchy. **Kind:** accessibility **Evidence:** AX-08 agrees (heading navigation)
- **HIG-voiceover-11** Find relationships between elements that are only visual and describe the grouping, order or linkage to VoiceOver. **Why:** Proximity, alignment and other visible cues convey relationships only to sighted people. **Kind:** accessibility **Evidence:** AX-09 agrees (focus order matching reading order)
- **HIG-voiceover-12** Group related elements so they are read together (Apple's example: each image with its own caption, not all images and then all captions). **Why:** VoiceOver reads elements in the reading order of the active language and locale (in US English, top to bottom and left to right). **Kind:** system-behaviour
- **HIG-voiceover-13** Tell VoiceOver when visible content or layout changes. **Why:** An unexpected change can confuse because the person's "mental map" is no longer accurate; reporting it lets assistive technologies help people update their understanding. **Kind:** accessibility **Evidence:** AX-08 agrees (AX-08 says avoid unexpected changes; Apple adds announcing them)
- **HIG-voiceover-14** Support the VoiceOver rotor where possible by identifying headings, links and other content types to it. **Why:** People use the rotor to move through a document or page by content type; it can also bring up the braille keyboard. **Kind:** accessibility **Evidence:** AX-08 agrees (heading navigation)

## Wallet (`wallet`)
Source: https://developer.apple.com/design/human-interface-guidelines/wallet

### Passes
- **HIG-wallet-01** When an action produces a new pass (a ticket purchase, a reward programme sign-up), offer to add it to Wallet using the system UI. **Why:** The system UI adds the pass with one tap; no further reason. **Kind:** system-behaviour
- **HIG-wallet-02** For frequent, predictable actions such as flight check-in, add passes in the background after a one-time authorisation. **Why:** People need not tap an Add to Apple Wallet button every time; Wallet notifies them whenever a pass is added. **Kind:** usability
- **HIG-wallet-03** If someone wants to review a pass first, show a custom view with an Add to Apple Wallet button. **Why:** none stated. **Kind:** none
- **HIG-wallet-04** If a pass was created on the website or another device, suggest adding it to Wallet the next time the app opens. **Why:** none stated. **Kind:** none
- **HIG-wallet-05** If people decline that suggestion, do not ask again. **Why:** none stated. **Kind:** none
- **HIG-wallet-06** Add related passes as a group (for example boarding passes for a multi-connection flight), and bundle groups of passes distributed on a website. **Why:** People do not have to add each pass individually and can download them all at once. **Kind:** usability
- **HIG-wallet-07** Show an Add to Apple Wallet button wherever the matching pass information appears, for passes not already in Wallet (a badge exists for email and web pages). **Why:** It makes adding easy for someone who declined the earlier suggestion or removed the pass and has changed their mind. **Kind:** usability
- **HIG-wallet-08** Where the app shows information about a pass that is in Wallet, offer a link that opens it, labelled something like "View in Wallet". **Why:** none stated. **Kind:** none
- **HIG-wallet-09** Set each pass's expiration date, relevant date and voided properties correctly. **Why:** Wallet hides expired passes automatically "to reduce crowding" and gives people a button to see them again. **Kind:** system-behaviour
- **HIG-wallet-10** Always get permission before deleting passes from Wallet, for example with a setting for manual or automatic removal, and an alert if needed. **Why:** none stated. **Kind:** none
- **HIG-wallet-11** Give the system information about when and where a pass is relevant. **Why:** Ideally passes appear when needed so people need not find them; the system can show a Lock Screen link at the likely moment and, for some pass types such as event tickets, start a Live Activity. **Kind:** usability
- **HIG-wallet-12** Keep passes up to date. **Why:** Unlike a physical pass, a digital pass can reflect changes as they happen, such as flight delays and gate changes. **Kind:** usability
- **HIG-wallet-13** Send change messages only for updates to time-critical information. **Why:** "A change message interrupts people". **Kind:** usability
- **HIG-wallet-14** Never use a change message for marketing or other noncritical communication. **Why:** Same reason as the previous entry. **Kind:** usability

### Pass anatomy
- **HIG-wallet-15** Define a pass with pass fields (what appears and how it is arranged) and semantic tags (which describe the content to the system). **Why:** Semantic tags enable surfacing a pass when needed and featured actions; they are required for poster event and semantic boarding passes, where they enable automatic layout. **Kind:** system-behaviour
- **HIG-wallet-16** For poster event and semantic boarding passes, include pass fields alongside the semantic tags. **Why:** So the passes display correctly on devices running older iOS versions. **Kind:** system-behaviour
- **HIG-wallet-17** Put settings and rarely needed information, such as legal text, on the back of the pass; supplemental information can go on sheets linked from the front. **Why:** none stated (described as how passes are organised). **Kind:** system-behaviour

### Pass field types
- **HIG-wallet-18** Assign content to field areas by importance: logo and logo text (brand icon and name), header fields (critical information), primary field (the most important information), secondary and auxiliary fields (useful, less critical), footer fields (supplemental, such as pass category), back fields (supplemental details shown in pass details). **Why:** Logo, logo text and header fields stay visible when the pass is collapsed in Wallet; layout varies by pass style. **Kind:** system-behaviour

### Designing passes
- **HIG-wallet-19** Design a clean, simple pass that feels at home in Wallet; do not merely copy its physical counterpart. **Why:** Wallet uses a consistent visual style "to build familiarity and trust". **Kind:** expectation
- **HIG-wallet-20** Use Pass Designer to design and preview passes, from Apple templates or a blank pass (boarding passes, coupons, event tickets, store cards, generic passes, poster generic passes). **Why:** none stated. **Kind:** none
- **HIG-wallet-21** Design for all devices and keep essential information out of elements that may be missing on some. **Why:** Passes look different by device; on Apple Watch a pass shows less information and fewer images than on iPhone. **Kind:** system-behaviour
- **HIG-wallet-22** Do not add padding to pass images. **Why:** watchOS crops white space from some images. **Kind:** system-behaviour
- **HIG-wallet-23** Keep the pass front uncluttered and put essential information, such as an event date or account balance, in the header. **Why:** The header is visible when the pass is collapsed in Wallet. **Kind:** usability
- **HIG-wallet-24** Use the rest of the front for information people need quickly, and put rarely needed details on the additional pass information sheet. **Why:** none stated. **Kind:** none
- **HIG-wallet-25** Make the pass instantly identifiable with brand colours and visual elements such as images, icons and full-art backgrounds. **Why:** People can recognise it at a glance. **Kind:** usability
- **HIG-wallet-26** Ensure sufficient contrast between background and text colours, on both solid backgrounds and background images. **Why:** To keep text legible. **Kind:** usability **Evidence:** AX-01 narrower (AX-01 gives 4.5:1 and 3:1; Apple gives no ratio)
- **HIG-wallet-27** Use wording that makes sense on every device. **Why:** Passes appear on several devices (Apple's example: "Slide to view" means something on iPhone but not on Apple Watch). **Kind:** usability

### Pass styles
- **HIG-wallet-28** Use the boarding pass style for travel tickets (airline, train, bus, boat, generic transit), typically one pass per trip; use semantic tags for airline boarding passes and pass fields for other transit types. **Why:** none stated (style definition). **Kind:** system-behaviour
- **HIG-wallet-29** Use the coupon style for coupons, special offers and other discounts. **Why:** none stated (style definition). **Kind:** system-behaviour
- **HIG-wallet-30** Use the event ticket style for entry to events, typically one pass per event though one pass can cover several (a season ticket). **Why:** The style supports a full-art background that evokes the event; non-poster event tickets use standard pass fields and can have a background image and thumbnail. **Kind:** system-behaviour
- **HIG-wallet-31** Use the store card style for loyalty, discount, points and gift cards; if the account has a balance, the pass usually shows it. **Why:** none stated (style definition). **Kind:** system-behaviour
- **HIG-wallet-32** Use the poster generic style whenever no other style fits. **Why:** It has a full background image and its own field layout and is not tied to a category. **Kind:** system-behaviour
- **HIG-wallet-33** Use the generic style for passes outside the other categories, such as a gym membership card or coat-check ticket. **Why:** none stated (style definition). **Kind:** system-behaviour

### Pass images
- **HIG-wallet-34** Create pass images as PNG at @2x and @3x. **Why:** none stated (specification). **Kind:** system-behaviour
- **HIG-wallet-35** Use pass images only for visual content, and put text in text fields and semantic tags. **Why:** Text embedded in images "isn't accessible" and may not be seen if images are not displayed on every device. **Kind:** accessibility
- **HIG-wallet-36** Add barcodes with Pass Designer or the corresponding APIs, not by embedding them in images. **Why:** none stated. **Kind:** none
- **HIG-wallet-37** Keep image files as small as possible while still looking good. **Why:** People may receive passes by email or web page, and small files download faster. **Kind:** usability
- **HIG-wallet-38** Provide a pass icon (the app icon or a separate design). **Why:** The system uses it to represent the pass on the Lock Screen, in Mail and on passes in Wallet. **Kind:** system-behaviour

### Logo
- **HIG-wallet-39** Supply the logo at the specified size; it is typically a horizontal text logo for the brand, optionally with a graphic element. **Why:** It appears in the top leading corner of passes that use pass fields. **Kind:** system-behaviour **Values:** logo.png; minimum width 50 pt; maximum width 160 pt; height 50 pt; supported styles: non-semantic airline boarding passes, non-airline boarding pass styles, coupons, non-poster event tickets, generic passes, store cards
- **HIG-wallet-40** Avoid inner drop shadows on logo artwork. **Why:** They can reduce legibility when the logo renders on the pass. **Kind:** usability

### Primary logo
- **HIG-wallet-41** Supply a primary logo for semantic passes at the specified size. **Why:** It appears in the top-leading corner and is used only for semantic passes. **Kind:** system-behaviour **Values:** primaryLogo.png; minimum width 30 pt; maximum width 126 pt; height 30 pt; supported styles: airline boarding passes, poster event tickets, poster generic passes

### Secondary logo
- **HIG-wallet-42** Supply a secondary logo for a ticket issuer or event organiser at the specified size. **Why:** It appears in the bottom-trailing corner of a poster event ticket. **Kind:** system-behaviour **Values:** secondaryLogo.png; minimum width 12 pt; maximum width 135 pt; height 12 pt; supported style: poster event ticket

### Icon
- **HIG-wallet-43** Supply a square icon and do not round its corners. **Why:** The system applies rounded corners automatically; the icon represents the company or brand on the Lock Screen, in Mail and on passes in Wallet. **Kind:** system-behaviour **Values:** icon.png; width 38 pt; height 38 pt; all pass styles

### Strip image
- **HIG-wallet-44** Supply the strip image at the specified size. **Why:** It appears on coupons and store cards to reinforce the brand or offer. **Kind:** system-behaviour **Values:** strip.png; width 375 pt; height 144 pt; supported styles: coupon, store card
- **HIG-wallet-45** In a strip image, ensure contrast with overlaid text, keep the areas behind text uncluttered, place important visual elements toward the bottom or trailing edge, and do not embed text. **Why:** Text can appear over strip images. **Kind:** usability

### Thumbnail
- **HIG-wallet-46** Supply a thumbnail (such as a movie poster) with rounded corners in the artwork, exported as a transparent PNG. **Why:** Apple describes thumbnails as square, small images on event tickets and generic passes; no further reason. **Kind:** system-behaviour **Values:** thumbnail.png; minimum width 60 pt; maximum width 90 pt; height 90 pt; supported styles: event ticket, generic pass

### Background
- **HIG-wallet-47** Supply the background image at the size for the pass type. **Why:** Apple calls the background the visual centrepiece of a pass. **Kind:** system-behaviour **Values:** non-poster (event tickets): background.png, width 343 pt, height 503 pt. Poster (poster event tickets, poster generic passes): artwork.png, width 358 pt, height 448 pt
- **HIG-wallet-48** Keep background content within the safe area, allow for a barcode if the pass has one, and check placement by previewing in Pass Designer. **Why:** On poster generic passes and poster event tickets a material strip covers the bottom edge of the image. **Kind:** system-behaviour

### Footer
- **HIG-wallet-49** Supply a footer image only for airline boarding passes. **Why:** The footer is available only for that style. **Kind:** system-behaviour **Values:** footer.png; width 268 pt; height 15 pt

### Order tracking
- **HIG-wallet-50** Supply as much order information as possible, using the Wallet Orders properties that match the order process. **Why:** Wallet shows it in consistent system-defined interfaces, and fuller data helps people get what they need quickly and conveniently. **Kind:** usability
- **HIG-wallet-51** Make adding an order to Wallet easy: add it automatically when an Apple Pay transaction completes, and in iOS 17 and later show the system Track with Apple Wallet button on order confirmation, status or tracking pages or in emails. **Why:** none stated; Apple notes that adding an order already in Wallet simply opens it. **Kind:** none **Values:** iOS 17 and later
- **HIG-wallet-52** Make order information available immediately after the order is placed; if details come later, provide what is known with a status description such as "Check back later for full order details." **Why:** People need to confirm the order was received even while payment, processing and fulfilment are pending. **Kind:** usability
- **HIG-wallet-53** Provide fulfilment information as soon as it is available and keep the status current. **Why:** When fulfilment data or status changes, the system updates the order and can notify customers automatically; it maps the reported status to values such as Order Placed, Processing, Ready for Pickup, Picked Up, Out for Delivery, Delivered, Issue or Canceled. **Kind:** system-behaviour
- **HIG-wallet-54** Supply a high-resolution logo image on a nontransparent background. **Why:** The system shows it in the dashboard and detail view at various sizes, where it should be instantly recognisable; a nontransparent background helps it render correctly. **Kind:** system-behaviour **Values:** PNG or JPEG, 300x300 pixels
- **HIG-wallet-55** Supply distinct, high-resolution product images that depict the product plainly on a solid, nontransparent background. **Why:** A "lifestyle" setting or busy background can make the item hard to make out at small sizes; the image appears in detail views, the dashboard and notifications. **Kind:** usability **Values:** PNG or JPEG, 300x300 pixels per product
- **HIG-wallet-56** In general keep order text brief. **Why:** People like to read text at a glance, and the system can truncate long text. **Kind:** usability **Evidence:** RT-09 agrees (concise copy); RT-10 broader (truncation; Apple says shorten)
- **HIG-wallet-57** Use clear, approachable language and localise the text. **Why:** So all customers can read the order information. **Kind:** usability
- **HIG-wallet-58** Make sure the price shown matches the final price the customer confirmed. **Why:** none stated. **Kind:** none

### Displaying order and fulfillment details
- **HIG-wallet-59** Provide a link to the place where people manage their order, as a universal link. **Why:** A universal link opens the order management area even when the app is not installed. **Kind:** system-behaviour
- **HIG-wallet-60** Describe each item clearly (for example price, name and image); a PDF receipt can be attached to an individual transaction where appropriate. **Why:** People can check the order contains everything they expect; an order lists all line items and a fulfilment only its own. **Kind:** usability
- **HIG-wallet-61** Supply a prioritised list of the merchant's apps that may be installed. **Why:** The system links to the highest-listed installed app in the order details, or to the first app on the list if none is installed. **Kind:** system-behaviour
- **HIG-wallet-62** Avoid duplicate notifications, for example by telling the system not to send order notifications through Wallet when the customer has an associated app installed. **Why:** none stated. **Kind:** none
- **HIG-wallet-63** Make contacting the merchant easy with several contact methods: at minimum a link to the merchant's website or landing page, optionally a Messages for Business link, phone number, email address and support page link. **Why:** People can pick the method that suits them; the order's Contact button shows a menu of the methods supplied. **Kind:** usability
- **HIG-wallet-64** Whatever the fulfilment type, give enough information for people to know where their items are and when to expect them, including an estimated time of arrival. **Why:** A multi-item order can have several fulfilments, each either shipping or pickup. **Kind:** usability
- **HIG-wallet-65** For a shipping fulfilment, provide a direct link to the carrier's page in addition to a tracking number, and repeat the link on any intermediate tracking page. **Why:** People can easily see the most current shipping information. **Kind:** usability
- **HIG-wallet-66** For a pickup fulfilment that requires a barcode, provide a scannable one in the order. **Why:** Showing it from Wallet is more convenient than finding it in an email or web page. **Kind:** usability
- **HIG-wallet-67** Give clear, detailed instructions for receiving or picking up the order. **Why:** Apple lists this among information people "particularly appreciate". **Kind:** usability
- **HIG-wallet-68** Keep the fulfilment screen focused on order tracking, ahead of any recommendation of the app or other services. **Why:** none stated. **Kind:** none
- **HIG-wallet-69** Choose shipping-fulfilment values that match what is known: the carrier's name if known (otherwise the default "Track Shipment"), specific statuses such as `onTheWay`, `outForDelivery` or `delivered` when interim steps are known (otherwise `shipped`), and a tracking link whenever available. **Why:** The values should reflect the detail actually available, and a tracking link lets people track the order themselves. **Kind:** system-behaviour
- **HIG-wallet-70** Write fulfilment status descriptions that are approachable, accurate and clearly tied to the status; the brand's own tone may be used. **Why:** They help people understand the state of their order. **Kind:** usability
- **HIG-wallet-71** Be direct and thorough when describing an Issue or Canceled status. **Why:** People generally need to know why there is a problem and what they can do. **Kind:** usability

### Identity verification
Applies on iPhone running iOS 16 and later.
- **HIG-wallet-72** Use the Apple-provided Verify with Wallet button when asking for identity verification. **Why:** It gives a consistent experience people can trust; the button opens a sheet that describes the request and lets people agree or cancel. Apple states it does not create or see the ID documents and that the app receives only encrypted data. **Kind:** privacy-trust
- **HIG-wallet-73** Show a Wallet verification option only when the device supports it, and be ready with a fallback view offering another verification method. **Why:** The device may be unable to return the identity information requested. **Kind:** system-behaviour
- **HIG-wallet-74** Ask for identity information only at the exact moment it is needed, when people are completing the process that requires it, not before they are ready and not at account creation. **Why:** "People can be suspicious" of a request for personal information that seems unrelated to what they are doing. **Kind:** privacy-trust **Evidence:** NG-16 agrees (ask when the user triggers the feature)
- **HIG-wallet-75** Write a purpose string that states clearly and succinctly why the information is needed. **Why:** The system shows it in the verification sheet so people can make an informed decision. **Kind:** privacy-trust **Evidence:** NG-16 agrees (give a reason with the request)
- **HIG-wallet-76** Make each purpose string a brief, complete sentence that is direct, specific and easy to understand, in sentence case, without passive voice, ending with a period. **Why:** none stated. **Kind:** none
- **HIG-wallet-77** Ask only for the data actually needed; to check a minimum age, request an age threshold, not the age or birth date. **Why:** "People may lose trust" in the app if asked for more than the current task needs. **Kind:** privacy-trust **Evidence:** FI-09 agrees (drop data requests with no need; Apple's reason is trust)
- **HIG-wallet-78** State clearly whether the data will be kept and, if so, for how long. **Why:** Apple calls this essential for trust; when a duration is specified through PassKit, the system shows explanatory content in the verification sheet automatically. **Kind:** privacy-trust
- **HIG-wallet-79** Choose the system verification button label that fits the case: "Verify Age" when the transaction can complete after an age check, "Verify Identity" when it can complete after an identity check, "Continue" when Verify with Wallet is one part of a process that also needs other information, or the remaining system label when none of those three suits (the source table shows the labels as images, so the fourth label's text is not available here). **Why:** The system provides the labels to support different use cases. **Kind:** system-behaviour
- **HIG-wallet-80** Expect a multiline variant of every button label. **Why:** The system uses it automatically when horizontal space is constrained. **Kind:** system-behaviour
- **HIG-wallet-81** Choose the button style to suit the app's design: the button is always white lettering on black, with an optional light-outline style, and its corner radius can be adjusted. **Why:** The outline keeps contrast against a dark background; the corner radius can match related buttons. **Kind:** aesthetic

## Cross-check against the evidence base

### Conflicts and tensions
- **HIG-sign-in-with-apple-27, -42 vs TT-03.** Apple sets a minimum Sign in with Apple button height of 30 pt (minimum width 140 pt), which is below the 44 pt iOS convention recorded in TT-03. The same page (HIG-sign-in-with-apple-35, -43) calls 44 points "the default (and recommended) button height in iOS". So Apple's own published floor for a primary account button is 30 pt, with 44 pt as the recommendation. Apple gives no data for either figure.
- **HIG-tap-to-pay-on-iphone-07, -08 vs NG-17.** Apple recommends a tutorial for merchants and lists presenting it automatically to new users as one option. NG-17 reports that static first-launch tutorials did not help in the one quantitative test found. The cases differ (NG-17 covers four consumer iOS apps and swipe-through decks; Apple's case is task education for merchants, also offered on demand), so this is a tension, not a direct contradiction. Apple cites no data.

### Agreement that sharpens an entry or adds a reason
- **HIG-voiceover-02, -03, -05, -08 and HIG-imessage-apps-and-stickers-08 vs AX-04.** Apple agrees and adds three points: system controls carry generic default labels that should be replaced with descriptive ones; labels must be kept current as content changes (HIG-voiceover-04); and an image description should cover only what the image itself conveys, because VoiceOver already reads nearby captions (HIG-voiceover-06). Apple's reason for hiding decorative images is that it respects people's time and "reduces cognitive load"; Apple cites no data.
- **HIG-voiceover-09, -10, -13, -14 vs AX-08.** Apple agrees on headings and adds that the screen title is the first thing an assistive technology announces on arrival, that the rotor should be supported for navigation by headings, links and other types, and that visible content or layout changes should be reported to VoiceOver. AX-08's implication says not to change content unexpectedly; Apple's guidance covers the case where content does change.
- **HIG-voiceover-11, -12 vs AX-09.** Apple agrees that reading order matters and adds a grouping rule: group elements whose relationship is only visual (for example an image with its caption) so they are read together.
- **HIG-sign-in-with-apple-12 vs FI-18.** Apple agrees that required and optional data must both be identified, and adds: explain the benefit of optional data, and do not block the account or any feature when optional data is declined (HIG-sign-in-with-apple-17).
- **HIG-sign-in-with-apple-01, -08, -09, -11, HIG-id-verifier-03, HIG-wallet-77, HIG-researchkit-06 vs FI-09.** Apple agrees that unneeded data requests should be removed or deferred, but its stated reason is trust and privacy ("People may lose trust"), not typing effort or completion. Apple cites no data. Apple also gives a concrete pattern for age checks: request an age threshold, not the age or birth date.
- **HIG-sign-in-with-apple-13 vs FI-13.** No conflict, but relevant to scope: where Sign in with Apple is used, Apple says not to ask for a password at all, so FI-13's show/hide guidance applies only to the other sign-in methods.
- **HIG-wallet-74, -75, -76, HIG-shazamkit-01, HIG-researchkit-13 vs NG-16.** Apple agrees that a reason should accompany a permission or data request and that the request should come at the moment of need. Its stated reason for timing is that people "can be suspicious" of requests unrelated to their current action. Apple prescribes a wording style for purpose strings (brief complete sentence, sentence case, no passive voice, ending period) with no data; NG-16 notes that explanation content made no detectable difference in the study it cites.
- **HIG-icloud-05, HIG-live-photos-06, HIG-tap-to-pay-on-iphone-16, -29 vs PF-08.** Apple agrees that waits need progress feedback. It gives only verbal thresholds ("more than a few seconds" for an iCloud document update; authorisation that "can take several seconds"), no numbers. For Tap to Pay configuration it chooses determinate versus indeterminate by whether the API reports ongoing progress, not by expected duration.
- **HIG-sign-in-with-apple-19, HIG-tap-to-pay-on-iphone-17 vs NG-12.** Apple says the Sign in with Apple button and the Tap to Pay on iPhone button should be reachable without scrolling. This matches NG-12's implication that the primary action belongs in the first screenful; it does not support the myth that people do not scroll. Apple gives no reason or data.
- **HIG-maps-18, HIG-wallet-26, -45, HIG-sign-in-with-apple-22 to -25 vs AX-01.** Apple asks for "sufficient" contrast (custom map controls, pass text over colours and images, sign-in button against its background) but gives no ratio anywhere in these pages.
- **HIG-maps-06, -30 vs AX-05.** Apple's map guidance pairs colour with a second cue (an outline for selection; icons for feature types), consistent with AX-05. Apple's stated reason is findability, not colour-vision deficiency.
- **HIG-nfc-06, HIG-shareplay-12, HIG-wallet-56 vs RT-10 and RT-09.** Apple's response to truncation risk is to keep text short; it gives no character counts and does not mention front-loading. HIG-siri-13 agrees with RT-09 on concision, with the reason that repeated spoken responses and humour become irritating (no data cited).
- **HIG-siri-20, HIG-tap-to-pay-on-iphone-34, HIG-wallet-71 vs FI-08.** Apple applies the same principle outside forms: error and problem messages should name the specific problem and what the person can do.

### Specific values Apple gives that no current entry holds
- Sign in with Apple button: minimum 140 pt wide and 30 pt high; margin at least 1/10 of button height; title font size 43% of button height (button height 233% of font size) with the system font; title-to-right-edge margin at least 8% of button width; PNG logo files only for 44 pt (or 44x44 pt) buttons; logo-only buttons 1:1.
- Maps: 7 points of padding at the sides of the Apple logo and legal link and 10 points above and below; logo and link 10 points above the lowest resting position of a pull-up card; neither is shown on maps smaller than 200x100 pixels; annotation icon strings of two to three characters.
- iMessage: icon sizes and sticker sizes as listed (300x300, 408x408, 618x618 px at @3x); sticker files 500 KB or smaller.
- Wallet pass images: logo 50 pt high and 50 to 160 pt wide; primary logo 30 pt high and 30 to 126 pt wide; secondary logo 12 pt high and 12 to 135 pt wide; icon 38x38 pt; strip 375x144 pt; thumbnail 90 pt high and 60 to 90 pt wide; background 343x503 pt; poster artwork 358x448 pt; footer 268x15 pt. Order logo and product images 300x300 pixels.
- From the skipped Mac Catalyst page (not extracted as entries): Apple refers to an iPadOS baseline font size of 17pt, which matches the 17 pt iOS figure in the RT-01 heading, and says iPad views and text scale to 77% on the Mac under the iPad idiom (17pt becomes 13pt).

### Empirical claims Apple makes without citing data
Apple cites no data, study or source for any of the following.
- People "often abandon apps" when forced to sign in before doing anything useful (HIG-sign-in-with-apple-03). No current evidence entry covers sign-in walls directly.
- If a custom Sign in with Apple button differs too much from the standard one, people may not feel comfortable using it (HIG-sign-in-with-apple-28); if not all supplied data is displayed, people are likely to wonder why it was requested (HIG-sign-in-with-apple-18).
- Several short surveys tend to work better than one long survey (HIG-researchkit-19).
- People may lose trust when asked for more data than needed (HIG-id-verifier-03, HIG-wallet-77), and can be suspicious of identity requests unrelated to their current action (HIG-wallet-74).
- People do not expect the microphone to stay on after allowing recording, and appreciate control over which apps store content in their library (HIG-shazamkit-02, -03).
- Most people expect all content to be in iCloud and do not want to manage storage per document; people expect apps to work with iCloud automatically and expect search to include iCloud content (HIG-icloud-01, -02, -13).
- People expect maps to zoom and pan in familiar ways; people can get lost when they swipe too hard on an indoor map (HIG-maps-01, -36).
- A second toolbar in a photo editing extension is confusing (HIG-photo-editing-04).
- Unnecessary words and humour in repeated Siri responses become irritating (HIG-siri-13).
- Excluding decorative images reduces cognitive load for VoiceOver users; unexpected content or layout changes confuse people because their mental map is no longer accurate (HIG-voiceover-08, -13).
- A change message interrupts people (HIG-wallet-13); product images in a "lifestyle" setting or on busy backgrounds are hard to distinguish at small sizes (HIG-wallet-55).
- NFC may be unfamiliar to some people (HIG-nfc-03); some merchants may be unfamiliar with Tap to Pay on iPhone (HIG-tap-to-pay-on-iphone-07).
- From the skipped Mac Catalyst page: placing buttons at the side and bottom edges of the iPad screen "can help people reach them". This is consistent in direction with TT-11 (keep frequent actions within reach) but Apple cites no data and gives no positions or sizes.

## Skipped
- **Mac Catalyst (`mac-catalyst`)**: the whole page is about adapting an iPad app into a Mac app (idioms, Mac navigation, menus, toolbars, Mac app icon); it contains no guidance for the iPad app itself beyond passing remarks, which are noted in the cross-check above (17pt iPadOS baseline font size, 77% scaling, edge-placed buttons on iPad, and that iPad users appreciate keyboard navigation and shortcuts).
- **Maps, "Platform considerations: watchOS"**: static map snapshots on Apple Watch, including the limit of five annotations.
- **SharePlay, "Platform considerations: visionOS"**: all visionOS subsections (designing shared activities, Personas, spatial templates, custom templates), plus the macOS half of the Picture in Picture guidance and the visionOS remarks inside the general best practices.
- **VoiceOver, "Platform considerations: visionOS"**: custom gestures and Direct Gesture mode.
- **Wallet, "Platform considerations: watchOS"**: pass layout on Apple Watch (the cross-device points that affect iPhone pass design are kept as HIG-wallet-21 and -22).
- **Live Photos, visionOS note**: viewing but not capturing in visionOS.
- **Sign in with Apple**: watchOS-only button details (single "Sign in" title, dark grey fill) and tvOS/watchOS API references.
- **Resources, developer documentation, videos and change logs** on every page: link lists only, no guidance.
