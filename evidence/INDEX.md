# Evidence index

Generated from the entry headings. One line per entry: ID, headline grade, rule. Open the domain file for the claim, sources, boundary conditions, design implication, and the Apple HIG, Impeccable and Material fields (where present) before citing anything.

## touch-targets.md

- `TT-01` [A, split] Size finger and thumb targets at roughly 9-10 mm or more; treat anything under about 7 mm as error-prone
- `TT-02` [C] Treat WCAG 2.5.8 (24 CSS px) as a legal/accessibility floor, not an ergonomic target
- `TT-03` [C] Use 44 pt (iOS), 48 dp (Android) and 44 CSS px (WCAG AAA) as defaults, knowing they are platform conventions
- `TT-04` [F] MYTH: "An MIT Touch Lab study of touchscreen use found fingertips are 8-10 mm (or finger pads 10-14 mm), which is why targets should be about 10 mm"
- `TT-05` [B, split] Enlarge the hit area before adding gaps; evidence that spacing between targets reduces errors on phones is weak
- `TT-06` [B] Expect a systematic offset between where users aim and where the screen registers the touch; it is not just "fat fingers"
- `TT-07` [B] Use measured touch distributions, not visible bounds, to place hit areas; touches are systematically skewed in the wild
- `TT-08` [B] Do not use plain Fitts's law to reason about small touch targets; finger input has an absolute precision floor
- `TT-09` [B] Design for three grips, not one: people use one-handed thumb, cradled, and two-thumb holds and switch between them
- `TT-10` [F, split] MYTH: "The thumb zone map (green/yellow/red areas of the screen) is an empirically measured map of where users can and cannot tap"
- `TT-11` [B] Keep frequent one-handed actions within the natural thumb arc; larger phones put more of the screen out of reach
- `TT-12` [B] Give edge and corner targets more size than centre targets, and expect location effects to vary by device
- `TT-13` [B] For older adults, raise the minimum: at least 8 mm, and 14 mm where the audience is 65+
- `TT-14` [B] Increase target size for use while walking; 8 mm that works standing still fails on the move
- `TT-15` [D, split] MYTH (unsupported): "Research proves bottom navigation outperforms top navigation"
- `TT-16` [C] Do not assume the standard target size is enough for users with motor impairments; provide larger targets and alternatives to precise taps
- `TT-17` [C] Treat Apple's 30 pt minimum height for Sign in with Apple and Apple Pay buttons as a branding floor, not a touch size; build them at 44 pt
- `TT-18` [C] Lay out virtual game controls by frequency and thumb position: frequent buttons near the thumb at 44 pt or more, menus at the top, movement left and camera right

## forms-input.md

- `FI-01` [B] Give every field a persistent visible label; never use placeholder text as the only label
- `FI-02` [B] On phones in portrait, put labels above the field, not to the left
- `FI-03` [D, split] MYTH: "Eye tracking proved top-aligned labels are far faster to complete"
- `FI-04` [D] MYTH: "Floating labels are research-backed as the best label pattern"
- `FI-05` [B] Use a single-column form; keep only tightly related short inputs on one row
- `FI-06` [B] Invoke the keyboard that matches the field, and switch off autocorrect and autocapitalisation where they corrupt input
- `FI-07` [B, split] Validate a field after the user leaves it, never while they are still typing; clear the error as soon as it is fixed
- `FI-08` [B] State format rules before input and put a specific error message next to the field
- `FI-09` [B] Remove fields users do not need, but treat field count as a means, not the goal
- `FI-10` [D] MYTH: "Every field you remove raises conversion" (the Expedia $12 million story)
- `FI-11` [B] Treat every typed character on a phone as expensive: typing is slower and leaves more uncorrected errors than on a physical keyboard
- `FI-12` [B] Do not count on word prediction to make text entry fast; autocorrect is the feature associated with higher speed
- `FI-13` [C] Let users see the password they are typing (show/hide toggle), especially on mobile
- `FI-14` [D] MYTH: "Removing the confirm-password field is proven to raise conversion by 56%"
- `FI-15` [B] Do not use a drop-down for very short or very long option lists; use visible options or a type-ahead field instead
- `FI-16` [B, split] For dates far from today (for example date of birth), avoid scroll-wheel/spinner pickers; let users type or use simple selects, and reserve calendar pickers for near dates
- `FI-17` [B] Make forms autofill-compatible and offer address lookup; both cut typing, and autofill use is associated with faster, less-abandoned forms
- `FI-18` [B] Mark both required and optional fields explicitly
- `FI-19` [D, unverified] UNVERIFIED: "iOS Safari zooms into focused inputs whose text is under 16 px"
- `FI-20` [C] Do not require an account before people get value; defer sign-up, prefill it, and offer a password-free sign-in
- `FI-21` [C] On iOS, follow the native text-field conventions: Clear button, field sized to its content, meaningful Return key, logical focus order, fields kept above the keyboard

## navigation-gestures.md

- `NG-01` [B] Keep the main navigation visible; do not hide all of it behind a menu icon
- `NG-02` [D] MYTH: "A/B tests prove that a hamburger menu halves engagement"
- `NG-03` [C] Use a persistent bar with three to five labelled top-level destinations (platform convention, not a measured optimum)
- `NG-04` [F] MYTH: "Hick's law shows that fewer navigation options are faster"
- `NG-05` [C] Do not apply a universal "broad beats deep" (or the reverse) rule to phone menu hierarchies
- `NG-06` [F] MYTH: "Everything must be reachable within three taps/clicks"
- `NG-07` [B] Put a text label on every navigation icon
- `NG-08` [B] Never make a swipe or other unsignified gesture the only way to do something
- `NG-09` [C] Make Back undo the last thing the user perceives as a step, including closing overlays and sheets
- `NG-10` [C] Do not rely on an edge swipe to open a navigation drawer on Android
- `NG-11` [C] Treat carousels as low-visibility: put the most important item first, never auto-advance on mobile, and never put critical content only in a carousel
- `NG-12` [F, split] MYTH: "Users don't scroll, so everything important must be above the fold"
- `NG-13` [B] For long lists on mobile, prefer an explicit "Load more" over paging links; avoid endless auto-loading for search results and goal-directed tasks
- `NG-14` [C] If search is a main route, show an open search field rather than only a magnifying-glass icon (expert guidance; published sources disagree)
- `NG-15` [C] Do not block entry to mobile web content with a full-screen "get the app" interstitial
- `NG-16` [B] Attach a reason to permission requests, and do not over-claim what wording can do
- `NG-17` [B] Do not rely on a swipe-through tutorial at first launch to teach the interface
- `NG-18` [C] Give every bottom sheet a visible close control, let system or browser Back dismiss it, and do not stack sheets
- `NG-19` [C] Ask for an App Store rating only after engagement, at a natural pause, through the system prompt (platform rule)
- `NG-20` [C] Keep menus shallow and short: one submenu level, split long submenus, and do not use a menu for one or two items (platform rule)
- `NG-21` [C] Keep in-app tips short, simple and rationed (platform rule)
- `NG-22` [C] Reserve alerts for problems and uncommon irreversible actions; prefer undo for common deletions; keep action sheets short (platform rule)

## performance-feedback.md

- `PF-01` [C] Treat 0.1 s, 1 s and 10 s as rough response-time bands, not measured thresholds
- `PF-02` [F, split] MYTH: "Doherty and Thadani (1982) established a 400 ms threshold"
- `PF-03` [B] Keep direct-manipulation (drag, scroll, draw) latency as low as the platform allows; tens of milliseconds are visible
- `PF-04` [B] Show tap feedback fast: aim for visual acknowledgement within about 30-85 ms and never later than 100 ms
- `PF-05` [C] MYTH (overstated): "53% of mobile users abandon a site that takes longer than 3 seconds to load"
- `PF-06` [C] Faster mobile pages are associated with better conversion, but the published numbers are vendor-commissioned correlations
- `PF-07` [C] On mobile web, meet Core Web Vitals at the 75th percentile: LCP <= 2.5 s, INP <= 200 ms, CLS <= 0.1
- `PF-08` [B] Show progress during waits of several seconds; users prefer it
- `PF-09` [B] Make determinate progress speed up toward the end and never stall near the end
- `PF-10` [D] MYTH: "Skeleton screens are proven to feel faster than spinners"
- `PF-11` [C] Fill, explain and bound waits (Maister's propositions), but treat them as hypotheses
- `PF-12` [D, split] Optimistic UI: apply the result immediately for high-success actions (no direct study found)
- `PF-13` [C] Keep UI transitions short (roughly 150-400 ms on phones); the specific numbers are platform convention
- `PF-14` [B] Animate changes of view or layout so users can track what moved
- `PF-15` [B] Add crisp haptic key feedback to touchscreen typing where the hardware supports it
- `PF-16` [C] Remove the 300-350 ms tap delay on mobile web with a device-width viewport
- `PF-17` [C] Prevent layout shift so targets do not move under the finger
- `PF-18` [D] MYTH: "Humans now have an 8-second attention span, shorter than a goldfish"
- `PF-19` [C] Make the iOS launch screen a near-copy of the first screen, not a splash screen
- `PF-20` [C] Keep widget and Live Activity animations within the system limits and move elements rather than replace them
- `PF-21` [C] Use haptics sparingly, with consistent meanings, as a complement, and never during camera, microphone or motion-sensor use
- `PF-22` [D, split] Impeccable's ban on bounce, elastic and spring easing is taste; on iOS springs are standard system motion
- `PF-23` [C] Present progress consistently: one indicator, one style, one place

## readability-typography.md

- `RT-01` [C] Use the platform default body size (17 pt iOS, 16 sp Android, 16 CSS px web) and treat 11 pt / 11-12 sp / 12 px as the floor for any text
- `RT-02` [A] Keep text meant for sustained reading above the critical print size of about 0.2 degrees x-height
- `RT-03` [B] For long-form reading, err larger than the default and let users scale; but do not assume bigger is always better on a phone
- `RT-04` [B, split] Do not treat "45 to 75 characters per line" as an empirical optimum; on phones avoid very short lines, and on wide layouts cap lines for comfort rather than speed
- `RT-05` [B] Use default-to-moderate line spacing (about 1.2 to 1.5 times font size); avoid tight and very loose leading
- `RT-06` [B] Do not tighten letter spacing in body text; offer extra spacing as a user option, and widen word spacing with it
- `RT-07` [F] MYTH: Special "dyslexia fonts" (OpenDyslexic, Dyslexie) improve reading for people with dyslexia
- `RT-08` [B, split] MYTH: "Mobile content is twice as difficult" to comprehend; a larger later study found no comprehension penalty on phones for ordinary content
- `RT-09` [B] Write concise, scannable, objective copy
- `RT-10` [B] Front-load the important words: first lines of a screen, first words of a line, first 11 characters of anything that may truncate
- `RT-11` [D] MYTH: "Users only read 20% of the text" / "users don't read"
- `RT-12` [B] Do not choose between serif and sans-serif on legibility grounds
- `RT-13` [A] Do not use stated preference as a proxy for reading performance
- `RT-14` [B, split] Use all caps only for short labels; the "word shape" argument against capitals is wrong, but paragraphs in capitals still read slower
- `RT-15` [A] Default to dark text on a light background for text-heavy screens; in dark mode, make small text larger and heavier
- `RT-16` [F, split] MYTH: Dark mode substantially extends battery life in everyday use
- `RT-17` [B] Text read at a glance needs to be bigger, regular-width, sturdy and open in design
- `RT-18` [B] Expect about a fifth slower reading while walking, and do not rely on bigger text alone to fix it
- `RT-19` [C, split] Build type hierarchy from the platform text styles and few typefaces, and keep it intact at every text size
- `RT-20` [C] Label actions with a specific verb, and keep terms and capitalisation consistent
- `RT-21` [C] Keep one voice but match tone to the situation; be plain and serious for errors, money, privacy and deletion

## accessibility.md

- `AX-01` [C] Meet 4.5:1 contrast for body text and 3:1 for large text and UI components, and know that the figure is a derived threshold, not a measured one
- `AX-02` [F] MYTH: "APCA is the WCAG 3 contrast algorithm, so you can design to APCA instead of WCAG 2"
- `AX-03` [B] Expect low text contrast to be the most frequent machine-detectable failure, on mobile web and in apps
- `AX-04` [B] Give every icon button and image control an accessible name
- `AX-05` [C, split] Never use colour as the only signal
- `AX-06` [C, split] Support system text scaling to at least 200% without clipping, overlap or lost controls
- `AX-07` [C] Treat non-default accessibility settings as mainstream, but quote usage figures with their source and limits
- `AX-08` [B] Assume mobile screen reader users are mostly on VoiceOver, navigate by headings, and often prefer apps; structure screens accordingly
- `AX-09` [B] Design touch interaction for blind users around exploration and forgiving gestures, not precise location
- `AX-10` [C] Give every multi-finger, path-based or drag interaction a single-tap alternative
- `AX-11` [C] Do not lock orientation, and back every shake or tilt feature with an on-screen control
- `AX-12` [C] Warn before any session timeout and allow extension; the specific numbers are consensus, not measurement
- `AX-13` [C] Honour Reduce Motion, while being honest that the evidence is clinical plausibility and user reports, not controlled studies of UI animation
- `AX-14` [B] Never flash more than three times per second
- `AX-15` [B] For older adults, touch is easier than a mouse, small targets are the main failure, and gestures need visible cues rather than avoidance
- `AX-16` [D] MYTH: "85% of Facebook video is watched without sound"
- `AX-17` [D, unverified] MYTH (unverified origin): "80% of people who use captions are not deaf or hard of hearing"
- `AX-18` [B] Use automated accessibility checks, but assume they find well under half of real problems
- `AX-19` [C] Do not rely on an accessibility overlay widget
- `AX-20` [F] MYTH: "Popular, highly rated or big-company apps are accessible, and apps get more accessible as they grow"
- `AX-21` [C] Apply WCAG to native apps deliberately: it is a web standard, and the mapping to apps is informative guidance
- `AX-22` [C] Honour the display accommodations (Increase Contrast, Reduce Transparency, Bold Text, Dark Mode) by building on adaptive system colours and fonts
- `AX-23` [C] Make every function work with Switch Control, Voice Control, Full Keyboard Access and AssistiveTouch, not only touch and VoiceOver
- `AX-24` [C] Optimise for Assistive Access: core tasks only, one step per screen, and a double confirmation before hard-to-undo actions
- `AX-25` [C] Make charts usable without sight: labels per mark or group with context first, an overview or Audio Graph, and non-colour encoding
- `AX-26` [C] Never convey important information by sound alone; pair audio cues with haptics and visual cues
- `AX-27` [D] Impeccable heuristic: "Use white text on saturated mid-luminance fills even where WCAG says dark text passes"

## cognition.md

- `CG-01` [A, split] Do not make people hold more than three or four new items in mind; keep the information on screen instead
- `CG-02` [F] MYTH: "Miller's 7±2 means a menu or navigation bar should have no more than about seven items"
- `CG-03` [B] Expect choice time to grow with the logarithm of the number of options only for practised users with stable layouts; for newcomers, each extra item adds scanning time
- `CG-04` [F, split] MYTH: "The jam study proves that offering fewer choices increases conversion"
- `CG-05` [B, split] When a choice set is large, make choosing easier (sort, filter, group, recommend, default) before cutting options
- `CG-06` [A, split] Put information people must combine in one place, do not show the same information twice in two forms, and fade guidance as people gain skill
- `CG-07` [B, split] Show options, recent items and history so people can recognise rather than recall
- `CG-08` [A, split] Make the worst moment and the final step of a flow as good as possible, but do not expect a good ending to cancel a bad experience
- `CG-09` [B, split] Run heuristic evaluation with three to five independent evaluators, preferably with domain expertise; one reviewer's list is a sample, not an audit
- `CG-10` [A] Do not treat any single evaluator's or team's problem list, or their severity ratings, as the true set of problems
- `CG-11` [F, split] MYTH: "Testing with five users finds 85% of usability problems"
- `CG-12` [B, split] MYTH (overstated): "The aesthetic-usability effect means attractive interfaces are easier to use"
- `CG-13` [A, split] Choose every default deliberately: most people keep it, so the default is a decision you make for them
- `CG-14` [B, split] Preserve state across interruptions and app switches, and return people to exactly where they were
- `CG-15` [B] Treat every notification as a cost to whatever the person is doing, even if they never open it
- `CG-16` [B] Design mobile tasks to survive attention that comes in bursts of a few seconds
- `CG-17` [A] Do not design phone interactions to be used while driving; hands-free does not remove the distraction
- `CG-18` [B] Expect people using a phone while walking to notice less around them and walk less steadily; keep on-the-move tasks short

## onboarding-empty-states.md

- `OB-01` [B] Build a tutorial only when the interface is complex or unconventional; for familiar patterns let people learn by doing
- `OB-02` [B] When teaching is needed, present each concept at the moment it is first needed, not in an upfront manual
- `OB-03` [B] Do not lock the interface during tutorial steps; forced "tap here now" sequences did not improve learning
- `OB-04` [B] Measure the effect of an on-demand help button before assuming it is harmless
- `OB-05` [C] Show coach marks one at a time, at the point of use, in a few words, and styled so they cannot be mistaken for controls
- `OB-06` [B, split] Start new users on the core functions and reveal advanced ones on request (progressive disclosure)
- `OB-07` [B] Let people reach the core task without an account, and make the guest path the most prominent choice in the first screenful
- `OB-08` [D] MYTH: "Replacing the Register button with Continue earned a retailer $300 million a year"
- `OB-09` [C] Report retention as defined cohorts (day 1, day 7, day 30, by platform), and do not treat industry averages as targets
- `OB-10` [C, split] MYTH: "25% of users abandon an app after one use"
- `OB-11` [D] MYTH: "Good onboarding raises retention by 50%" and "80% of users have deleted an app because they didn't know how to use it"
- `OB-12` [F, split] MYTH: "Users never read onboarding"
- `OB-13` [C] If you use a guided tour, keep it to a few steps and let people start it themselves
- `OB-14` [B] If onboarding asks for preferences, ask about things most people can answer, adapt as they answer, and allow defaults
- `OB-15` [C] Make every empty state say why it is empty and what to do next, with a direct action; never show "no items" before loading has finished
- `OB-16` [C] Design first-use, no-results and error states differently; give a no-results screen recovery paths, not search tips
- `OB-17` [D, split] Offer a labelled example or template as an option, but treat "sample data beats a blank slate" as untested
- `OB-18` [D] MYTH: "Every product has an aha-moment number (7 friends in 10 days, 2,000 messages); get new users to it and retention follows"
- `OB-19` [B] Recommend features people have not used, in context and based on what similar users do, and measure adoption

## notifications.md

- `NT-01` [B] Treat every notification as an interruption with an attention cost, and send fewer of them
- `NT-02` [B] Deliver non-urgent notifications in a few predictable batches, not one by one as they arrive
- `NT-03` [B] Do not equate "no notifications" with wellbeing; removing them altogether raises anxiety and fear of missing out
- `NT-04` [B] Time deferrable notifications for natural breaks: the end of a phone session, between tasks, not mid-task
- `NT-05` [B] Make every notification worth opening: content and sender decide whether it is acted on
- `NT-06` [C] Let people act from the notification, and open the exact related content when tapped
- `NT-07` [C] Give each notification an honest urgency level; never use high urgency for marketing
- `NT-08` [C] Ask for notification permission in context, after the user has seen why, not at first launch
- `NT-09` [C, split] Use a priming screen only to explain, follow each platform's rules for it, and consider iOS provisional authorisation
- `NT-10` [D, split] MYTH: "Push opt-in rates are about 50% on iOS and 80-90% on Android"
- `NT-11` [D] MYTH: "Push notifications increase retention by 190% (or 3x to 10x)"
- `NT-12` [B, split] Use badges only for real unread counts and clear them as soon as the item is seen; they pull the first tap strongly
- `NT-13` [F, split] MYTH: "People check their phones 150 / 96 / 2,617 times a day"
- `NT-14` [B] Assume your notifications compete with roughly 55-65 others a day, most of them personal messages
- `NT-15` [B] Measure notification and phone-use behaviour from logs; do not trust what users estimate
- `NT-16` [F] MYTH: "Notifications are what make people pick up their phones"
- `NT-17` [F] MYTH: "It takes 23 minutes to refocus after an interruption (or a notification)"
- `NT-18` [C, split] Cap repeat and low-value notifications and give in-app controls by type; treat uninstall statistics as vendor folklore
- `NT-19` [C] Respect Focus, Do Not Disturb and quiet hours; schedule non-urgent sends for daytime in the user's time zone
- `NT-20` [C] Keep notification text short, front-loaded, free of the app name, and private on the lock screen
- `NT-21` [B] Do not assume sound decides whether a notification interrupts; people notice silent-mode notifications too

## dark-patterns.md

- `DP-01` [B] Audit every flow against a named taxonomy, and expect dark patterns to be the norm in popular apps rather than the exception
- `DP-02` [B] Audit the app, the mobile website and the desktop website separately; the app is usually the worst
- `DP-03` [F] MYTH: "People recognise dark patterns, so they are not really fooled by them"
- `DP-04` [B] Never hide terms, add steps to decline, or use trick questions; in a controlled test these were the strongest manipulations
- `DP-05` [F, split] MYTH: "Dark patterns always backfire on the business, so ethical design and the metrics always agree"
- `DP-06` [B] Judge defaults and friction on long-run outcomes (subscribers, re-subscription, usage), never on the first A/B readout
- `DP-07` [B, split] Show the full price, the billing period, the trial length and what happens at renewal before the first tap on "Subscribe" or "Buy"; never add mandatory fees at the end
- `DP-08` [A, split] Do not pre-select consent, marketing opt-ins, add-ons or upgrades
- `DP-09` [F] MYTH: "A pre-ticked box, scrolling on, or 'by continuing you agree' counts as consent"
- `DP-10` [B] In consent banners, put "Reject all" on the first layer, with the same prominence and the same number of taps as "Accept all"
- `DP-11` [B] Read your consent or opt-in rate as a measurement of your design, not of what users want
- `DP-12` [B] Give "yes" and "no" equal visual weight in every prompt; do not use false hierarchy to steer the choice
- `DP-13` [B] Write decline options in neutral words; never shame people for saying no (confirmshaming)
- `DP-14` [B, split] Show countdowns, low-stock and "people are viewing" messages only when they are true and verifiable
- `DP-15` [F, split] MYTH: "Countdown timers and scarcity messages reliably increase conversion"
- `DP-16` [B, split] Make cancelling a subscription and deleting an account as easy as signing up, from inside the app
- `DP-17` [F] MYTH: "US federal law now requires 'click to cancel' for subscriptions"
- `DP-18` [C, split] Ask once, accept "no", and do not ask again for the same thing on a schedule (nagging)
- `DP-19` [B] Label ads and sponsored content with the word "Advertisement" or "Sponsored", placed where the eye lands, not as a faint tag at the top
- `DP-20` [C] Default data collection and sharing to off, and never put a persuasion screen in front of the system permission or tracking prompt (privacy zuckering)
- `DP-21` [C] In the EU, treat deceptive or manipulative interface design on an online platform as unlawful under DSA Article 25
- `DP-22` [C] Follow App Store and Google Play subscription rules, and guard every charge with an explicit confirmation that cannot be triggered by accident

## trust-privacy.md

- `TP-01` [B] Do not rely on an install-time or bulk list of permissions; people mostly do not read or understand it
- `TP-02` [F] MYTH: "Users always click through permission dialogs"
- `TP-03` [B] Request access while the user can see why; requests from invisible or background contexts are the least expected and the most often unwanted
- `TP-04` [C] Treat a denial as final: design the denied state first, and never nag
- `TP-05` [C] Ask for the least access the feature needs: approximate before precise, one-time before always, a picker before the whole library
- `TP-06` [B] Do not count on store privacy labels being read or understood; put the key fact at the moment of decision
- `TP-07` [B, split] Make the privacy label match what the app actually transmits, including its SDKs
- `TP-08` [D, split] MYTH: "Users judge a site in 50 ms" (taken to mean they decide whether to trust it, or to stay, in 50 ms)
- `TP-09` [B] Treat visual quality as one input to credibility, never as a substitute for content people can check
- `TP-10` [D, split] MYTH: "Trust badges raise conversion by 42%" (or any other fixed percentage)
- `TP-11` [C] MYTH (overstated): "Five reviews raise sales by 270%"
- `TP-12` [B, split] Remove password composition rules and forced changes, allow paste and password managers, and set length rather than complexity
- `TP-13` [B, split] Offer passkeys as the default sign-in, and design recovery and multi-device use before launch
- `TP-14` [B] Choose second factors by measured friction: prefer device prompts or passkeys to typed codes, and plan for users without their phone
- `TP-15` [B] Use biometric unlock to remove repeated authentication, always with a fallback, and name the method on the control
- `TP-16` [C] If the app lets people create an account, let them delete it from inside the app, fully and without a support call
- `TP-17` [B] Expect attention to repeated warnings to drop after the first exposures; show fewer warnings, and vary the appearance of those that must repeat
- `TP-18` [B] Show interruptive security messages at a natural break, not in the middle of a task
- `TP-19` [B] Make the safe choice the visually dominant default on a warning; wording alone changes little
- `TP-20` [B, split] Default to the privacy-protective setting; defaults move choices strongly in general, but the classic privacy-default study did not replicate

## charts-data.md

- `CH-01` [A, split] Encode the values people must compare as position on a common scale; use length next, and keep angle, area and colour for coarse reading
- `CH-02` [F, split] MYTH: "Pie charts are always bad"
- `CH-03` [B] If you use a pie, keep it a plain circle: donuts are fine, but exploded, enlarged-slice, elliptical, square, 3D and nested variants add error
- `CH-04` [B] Avoid 3D depth effects on bar charts, but expect the neighbouring bars to bias reading far more than the 3D effect
- `CH-05` [B] On phones, lay out ranges over time on a linear axis, not a radial one
- `CH-06` [B] For glanceable charts on watches and widgets, use simple bars or donuts with few values; avoid radial bar charts
- `CH-07` [A, split] Expect the y-axis range to change how big an effect looks; truncation exaggerates differences in bar and line charts alike, and break symbols do not undo it
- `CH-08` [F, split] MYTH: "Never truncate the y-axis"
- `CH-09` [F, split] MYTH: "Banking to 45 degrees gives the aspect ratio that minimises slope-reading error"
- `CH-10` [B] Give comparison charts enough height and gridline spacing: accuracy stops improving above about 80 px, falls at 40 px, and gridlines closer than about 8 px hurt
- `CH-11` [B] Small line charts and sparklines can work for value comparisons at about 24 px; below that, mirror and layer them rather than shrink further
- `CH-12` [B] Use small multiples when comparing many series across the whole time span; overlay series only for a few series and local comparisons
- `CH-13` [B, split] Prefer side-by-side panels to superimposed scales; on dual-axis charts, do not let line crossings carry meaning
- `CH-14` [B, split] For ordered values, use a colour scale that ramps in lightness (single-hue or a perceptually uniform multi-hue map such as viridis), not a rainbow
- `CH-15` [C] Do not hide essential values behind hover or tooltips on touch; label key values directly and show scrubbed values in a fixed readout
- `CH-16` [B, split] Use a chart to show a pattern or proportion and a table or list when people need exact values; on a chart that must also be precise, print the numbers
- `CH-17` [C] Use familiar tick steps, short axis labels, and spelled-out units and dates
- `CH-18` [C] Adapt charts for small screens rather than shrinking them, and check that the message survives each change
- `CH-19` [D] MYTH: "People process visuals 60,000 times faster than text"

Total: 251 entries across 12 domains; 50 myth entries. Headline grades: A=13, B=113, C=75, D=24, F=26.
