# Apple HIG extraction: technologies A (AirPlay to HomeKit)

Paraphrased extraction of every iPhone- and iPad-relevant guideline, with Apple's stated reason, from eleven Human Interface Guidelines technology pages as downloaded on 2026-12-18. Conventions: "Why: none stated" means the page gives no reason; Kind is `none` for those, except that Apple brand, trademark and legal usage rules are marked `business-policy` and asset or format specifications are marked `system-behaviour` even when no reason is given, because the rule itself is of that nature.

## AirPlay (`airplay`)
Source: https://developer.apple.com/design/human-interface-guidelines/airplay

### Best practices
- **HIG-airplay-01** Prefer the system-provided media player, and build a custom video player only if the system one cannot meet the app's needs. **Why:** The built-in player supplies standard controls plus chapter navigation, subtitles, closed captioning and AirPlay streaming, is easy to implement, and gives a "consistent and familiar playback experience across the system". **Kind:** expectation
- **HIG-airplay-02** Provide content at the highest possible resolution by including the full range of available resolutions in the HTTP Live Streaming playlist. **Why:** The system picks the resolution that suits the receiving device; without a range, content that looks fine on the phone looks low quality on a higher-resolution device. **Kind:** system-behaviour **Values:** Apple's example: 720p content on iPhone looks low quality streamed to a 4K TV
- **HIG-airplay-03** Stream only the content people expect; do not stream background loops or short video experiences. **Why:** Such content makes sense "only within the context of the app itself". **Kind:** expectation
- **HIG-airplay-04** Support both AirPlay streaming and mirroring. **Why:** Supporting both gives people "the most flexibility". **Kind:** usability
- **HIG-airplay-05** Support remote control events. **Why:** People can then play, pause and fast forward from the lock screen and through Siri or HomePod. **Kind:** usability
- **HIG-airplay-06** Do not stop playback when the app moves to the background or the device locks. **Why:** People expect a show they started streaming to continue while they check mail or put the device to sleep. **Kind:** expectation
- **HIG-airplay-07** Avoid automatic mirroring when the app is backgrounded or the device locks during streaming. **Why:** People do not want other content on their device streamed "without explicitly choosing to do so". **Kind:** privacy-trust
- **HIG-airplay-08** Do not interrupt another app's playback unless your app is starting immersive content; play launch videos and auto-playing inline videos on the local device only. **Why:** none stated (the aim given is to let current playback continue). **Kind:** none
- **HIG-airplay-09** Keep the rest of the app usable during AirPlay playback, and make sure other in-app videos do not start when people leave the playback screen. **Why:** The app has to remain functional while AirPlay is active, and other videos starting would interrupt the stream. **Kind:** usability
- **HIG-airplay-10** If you cannot use the system player, give a custom player buttons that match the system ones in look and behaviour, with distinct visual states for playback starting, playback in progress and playback unavailable. **Why:** A custom player still has to give people "an intuitive way to enter AirPlay". **Kind:** expectation
- **HIG-airplay-11** In custom controls that start AirPlay, use only Apple-provided symbols and put the AirPlay icon in the lower-right corner of the player. **Why:** none stated. **Kind:** none **Values:** lower-right corner, in iOS 16 and iPadOS 16 and later

### Using AirPlay icons
- **HIG-airplay-12** Use the black AirPlay icon on white or light backgrounds when other technology icons are also black. **Why:** none stated. **Kind:** business-policy
- **HIG-airplay-13** Use the white AirPlay icon on black or dark backgrounds when other technology icons are also white. **Why:** none stated. **Kind:** business-policy
- **HIG-airplay-14** Use a custom-colour AirPlay icon only when other technology icons appear in that same colour. **Why:** none stated. **Kind:** business-policy
- **HIG-airplay-15** Position the AirPlay icon consistently with other technology icons, placing it inside a shape if the others are shown that way. **Why:** none stated. **Kind:** business-policy
- **HIG-airplay-16** Do not use the AirPlay icon or name in custom buttons or other interactive elements; use them only noninteractively. **Why:** none stated. **Kind:** business-policy
- **HIG-airplay-17** Show the name AirPlay below or beside the icon only if other technologies are referenced the same way, set it in the font used in the rest of the layout, and never use the icon inside text or in place of the name. **Why:** none stated. **Kind:** business-policy
- **HIG-airplay-18** Make references to AirPlay less prominent than your app name or main identity. **Why:** none stated. **Kind:** business-policy

### Referring to AirPlay
- **HIG-airplay-19** Write AirPlay as one word with an uppercase A and uppercase P; use all capitals only when the layout shows all designations in capitals. **Why:** none stated. **Kind:** business-policy
- **HIG-airplay-20** Always use AirPlay as a noun, not as a verb. **Why:** none stated. **Kind:** business-policy
- **HIG-airplay-21** Describe the relationship with terms such as works with, use, supports and compatible. **Why:** none stated. **Kind:** business-policy
- **HIG-airplay-22** You may put the name Apple in front of AirPlay. **Why:** none stated. **Kind:** business-policy
- **HIG-airplay-23** Refer to AirPlay where content is specific to it, and in technical specifications. **Why:** Doing so adds clarity. **Kind:** usability

## Always On (`always-on`)
Source: https://developer.apple.com/design/human-interface-guidelines/always-on

Context Apple gives for iPhone: on iPhone 14 Pro and iPhone 14 Pro Max the system shows Lock Screen items such as Widgets and Live Activities, dimmed and with reduced motion, when the phone is set down face up and not in use; notifications still appear and a tap exits the state. Not supported on iPadOS.

### Best practices
- **HIG-always-on-01** Hide sensitive information, such as bank balances or health data, including personal information that could show in a notification. **Why:** People would not want "casual observers" to see it. **Kind:** privacy-trust
- **HIG-always-on-02** Keep other personal information glanceable where that makes sense, for example a flight arrival update or a ride-share arrival notification on iPhone. **Why:** Apple says people appreciate such glanceable updates, and anyone who wants nothing visible can turn Always On off. **Kind:** usability
- **HIG-always-on-03** Keep important content legible and dim the rest: increase dimming on secondary text, images and colour fills, and consider removing rich images and large colour areas in favour of dimmed colours. **Why:** Extra dimming of secondary content gives more prominence to the information that matters to people. **Kind:** usability
- **HIG-always-on-04** Keep the layout consistent when Always On begins, ends and while it is active: turn an interactive component to an unavailable appearance instead of removing it, and make only infrequent, subtle updates. **Why:** Interface changes are distracting, and more so on iPhone because the phone often lies face up on a surface where motion is visible "even when they're not looking directly at it". **Kind:** usability
- **HIG-always-on-05** Bring motion smoothly to a resting state instead of stopping it abruptly. **Why:** Finishing the motion communicates the transition and avoids making people think "something went wrong". **Kind:** usability

## App Clips (`app-clips`)
Source: https://developer.apple.com/design/human-interface-guidelines/app-clips

### Overview
- **HIG-app-clips-01** Consider an App Clip when the app offers an in-the-moment experience that helps people do a task over a finite time (renting a bike, ordering ahead, paying at a table, museum content). **Why:** none stated. **Kind:** none
- **HIG-app-clips-02** Consider an App Clip as a demo that lets people try the app or game before committing to a purchase or subscription, and focus it on letting people experience and understand the product. **Why:** none stated. **Kind:** none

### Designing your App Clip
- **HIG-app-clips-03** Let people finish the task, the whole demo or a game level inside the App Clip without installing the full app. **Why:** none stated. **Kind:** none
- **HIG-app-clips-04** Limit the App Clip to the features needed for the task at hand (or, for a demo, the essentials that convey the app), and keep advanced or complex features for the full app. **Why:** Interactions with App Clips are "quick and focused". **Kind:** usability
- **HIG-app-clips-05** Do not use an App Clip only for marketing, to advertise products or services, or to show ads. **Why:** App Clips must provide real value and help people accomplish tasks. **Kind:** business-policy
- **HIG-app-clips-06** Avoid web views; if only web components are available, offer a quick link to the website instead of an App Clip. **Why:** App Clips use native components and frameworks to deliver "an app-quality experience". **Kind:** expectation
- **HIG-app-clips-07** Design a linear, focused interface: no tab bars, complex navigation or settings, as few screens and entry forms as possible, and no extraneous information. **Why:** Apple says App Clips do not need those structures and that complexity should be reduced wherever possible. **Kind:** usability **Evidence:** FI-09 agrees (cut unneeded form entry); NG-03 narrower (Apple exempts App Clips from the persistent tab bar convention)
- **HIG-app-clips-08** On launch, skip unnecessary steps and take people straight to the part of the App Clip that fits their context. **Why:** That is the part most relevant to them at that moment. **Kind:** usability
- **HIG-app-clips-09** Make the App Clip usable at once: include all required assets, leave out splash screens and never make people wait at launch. **Why:** People need to be able to use it immediately (no further reason given). **Kind:** usability
- **HIG-app-clips-10** Keep the App Clip small by removing unneeded code and unused assets, and avoid downloading additional data. **Why:** A smaller App Clip launches faster, which matters most on limited bandwidth, and extra downloads "take away the feeling of immediacy". **Kind:** usability
- **HIG-app-clips-11** Make the App Clip shareable, offer links to specific points in it, and encourage sharing. **Why:** Recipients of a link in Messages can launch the App Clip from within Messages. **Kind:** system-behaviour
- **HIG-app-clips-12** Make paying easy; consider Apple Pay for express checkout and for supplying shipping details without typing. **Why:** Entering payment information "can be a long and error-prone task". **Kind:** usability **Evidence:** FI-11 agrees (typing on phones is slow and error-prone); FI-17 agrees (stored data replaces typing)
- **HIG-app-clips-13** Avoid requiring an account before people get value; ask after the task, or if an account is essential limit what people must enter, for example with Sign in with Apple. **Why:** Creating an account is "a complex task that takes time and effort". **Kind:** usability **Evidence:** FI-09 agrees (remove or defer fields people do not need yet)
- **HIG-app-clips-14** Give people who move to the full app a familiar, focused experience with no extra steps, such as having to log in again. **Why:** The installed app replaces the App Clip and takes over its invocations, and added steps slow people down. **Kind:** usability

### Preserving privacy
- **HIG-app-clips-15** Limit the data you store and handle yourself, store anything you keep securely, do not depend on data previously saved on the device, and keep login information securely off the device. **Why:** The system may remove the App Clip between launches and delete all its data. (Apple also notes the system limits App Clips for privacy; for example they cannot run background operations.) **Kind:** system-behaviour
- **HIG-app-clips-16** Consider offering Sign in with Apple. **Why:** It keeps login information securely off the device and preserves privacy. **Kind:** privacy-trust
- **HIG-app-clips-17** Offer a secure, privacy-respecting way to pay, such as Apple Pay. **Why:** none stated beyond security and privacy. **Kind:** privacy-trust

### Showcasing your app
- **HIG-app-clips-18** Do not degrade the experience by asking people to install the full app; for on-the-go App Clips consider whether the App Clip card and the system banner are incentive enough, and for demos let people finish the demo first. **Why:** The system already promotes the full app on the App Clip card and in a banner at the top of the screen on first launch, because apps remain "the best way to keep people engaged over time". **Kind:** usability **Evidence:** NG-15 agrees (banner instead of a blocking install prompt; NG-15 covers mobile web, this covers App Clips)
- **HIG-app-clips-19** Recommend the full app when someone completes a task or reaches a natural pause, using the system overlay (SKOverlay) that starts the download from within the App Clip. **Why:** none stated. **Kind:** none
- **HIG-app-clips-20** Recommend the app politely: do not ask repeatedly, do not interrupt a task, do not use push notifications for it, and state clearly what extra features the app has. **Why:** none stated. **Kind:** none **Evidence:** NG-15 agrees (non-blocking install promotion)

### Limiting notifications
- **HIG-app-clips-21** Ask for extended notification permission only when really needed, that is when the App Clip's function spans more than a day (for example a reminder to return a rental car). **Why:** App Clips can already schedule and receive notifications for a limited time after launch, which Apple says is enough to follow up and finish most common tasks. **Kind:** system-behaviour **Values:** notifications allowed for up to 8 hours after launch; request permission if functionality spans more than a day
- **HIG-app-clips-22** Keep notifications focused: none that are purely promotional, only ones that respond to an explicit user action, and possibly none at all if the task is completed without leaving the App Clip. **Why:** none stated. **Kind:** none
- **HIG-app-clips-23** Use notifications only to help people complete the task the App Clip exists for. **Why:** none stated. **Kind:** none

### Creating App Clips for businesses
- **HIG-app-clips-24** When one App Clip powers experiences for several businesses, tone down the platform provider's branding and keep the individual business's brand clearly visible. **Why:** The business's brand is "front and center" on the App Clip card, and a mismatch on entering the App Clip confuses people. **Kind:** usability
- **HIG-app-clips-25** Handle use across more than one business or location at a time: update the interface accordingly, consider a way to switch between recent businesses or locations, and verify the person's location at launch. **Why:** One App Clip may serve many businesses or a business with many locations, so people can end up using it for several at once. **Kind:** usability

### Creating content for an App Clip card
- **HIG-app-clips-26** Make the card image communicate the App Clip's features, supported tasks or content. **Why:** The system-provided card is people's first interaction with the App Clip. **Kind:** usability
- **HIG-app-clips-27** Prefer photography and graphics to a screenshot of the app's interface, for example an image that conveys the App Clip's value or a photo of the business or point of interest. **Why:** A screenshot is "unlikely to communicate the purpose" of the App Clip. **Kind:** usability
- **HIG-app-clips-28** Avoid text in the header image. **Why:** Such text cannot be localised, can be hard to read and can make the image less attractive. **Kind:** usability
- **HIG-app-clips-29** Supply the card image in the required format. **Why:** none stated. **Kind:** system-behaviour **Values:** 1800x1200 px PNG or JPEG, no transparency
- **HIG-app-clips-30** Write a concise title and subtitle (both are required) that state the App Clip's purpose within the available space. **Why:** People should be able to read and understand the card "at a glance". **Kind:** usability **Values:** title no more than 30 characters; subtitle no more than 56 characters **Evidence:** RT-09 agrees (concise copy)
- **HIG-app-clips-31** Choose the action-button verb that fits: View for media or informational and educational content, Play for games, Open for everything else. **Why:** none stated. **Kind:** none

### App Clip Codes
- **HIG-app-clips-32** Treat App Clip Codes as the preferred way for people to discover and launch the App Clip. **Why:** Apple says the distinct design is "immediately recognizable" and that people trust it as a fast, secure way to launch an App Clip. **Kind:** privacy-trust
- **HIG-app-clips-33** Always use the Apple-provided code designs and follow the size, placement and printing rules; choose the badge with the App Clip logo, or the design without it when space is tight, in a default colour pair or custom foreground and background colours. **Why:** none stated. **Kind:** business-policy

### Displaying App Clip Codes
- **HIG-app-clips-34** Use the NFC-integrated variant where people can physically reach the code (table tops, near a register, storefront windows, signage, gift cards or coupons). **Why:** none stated. **Kind:** none
- **HIG-app-clips-35** Use the scan-only variant where the code is out of reach or shown digitally (posters and printed advertising, signage behind a counter, digital displays, emails, social media images). **Why:** none stated. **Kind:** none
- **HIG-app-clips-36** Whichever variant you use, choose the placement of the code carefully. **Why:** Placement determines whether scanning is reliable. **Kind:** usability
- **HIG-app-clips-37** Include the App Clip logo when space allows; use the design without the logo if the clear-space rule cannot be met, on disposable paper or plastic items, and on items associated with gambling or drinking (playing cards, poker chips, bar coasters); never show the logo by itself. **Why:** The logo makes it clear that the code launches an App Clip; no reason is given for the exclusions. **Kind:** usability
- **HIG-app-clips-38** Put codes only on flat or cylindrical surfaces, and limit the code's width on a cylinder. **Why:** none stated. **Kind:** none **Values:** code width no more than one-sixth of the cylinder's circumference
- **HIG-app-clips-39** Keep the code as flat as possible: avoid deformable materials that fold or crumple (paper, plastic, fabric), attach a rigid card to bags or flexible boxes, and make sure stickers adhere well to flat surfaces. **Why:** A flat code is easy to scan. **Kind:** usability
- **HIG-app-clips-40** Place the code where scanning is reliable, for example with enough light for a scan-only code and without requiring a wide scanning angle. **Why:** Reliable scanning. **Kind:** usability
- **HIG-app-clips-41** Keep the code unobstructed: no text, logos or images over it, and never animate or dim it. **Why:** none stated. **Kind:** none
- **HIG-app-clips-42** Show the code upright; do not rotate the generated code or tilt the centre glyph. **Why:** none stated. **Kind:** none
- **HIG-app-clips-43** Do not make codes smaller than the stated minimums. **Why:** none stated. **Kind:** system-behaviour **Values:** printed: minimum diameter 3/4 inch (1.9 cm); digital: minimum 256×256 px, PNG or SVG; NFC-integrated: embedded tag at least 35 mm in diameter or equivalent (a 35 mm tag needs a printed code of at least 1.37 inches (3.48 cm) diameter)
- **HIG-app-clips-44** Size the code for the scanning distance. **Why:** Reliable scanning. **Kind:** usability **Values:** distance-to-size ratio no more than 20:1, 10:1 if possible; Apple's example: scanned from 40 inches (101 cm), at least 4 inches (10.16 cm) in diameter
- **HIG-app-clips-45** Near a QR code or other scannable item, make the App Clip Code at least as large as that item. **Why:** none stated. **Kind:** none
- **HIG-app-clips-46** Leave clear space between the code and neighbouring codes, graphics or materials. **Why:** Each code needs enough room to be scanned reliably. **Kind:** usability **Values:** minimum clear space equal to the gap between the centre glyph and the circular code

### Using clear messaging
- **HIG-app-clips-47** Add a simple, clear call to action beside the code telling people how to use it, especially with the logo-free design; Apple suggests wording of the form "Scan to ..." or, for NFC, "Hold your iPhone near the [object] to launch an App Clip that ...". **Why:** People need to be told how the code launches the App Clip. **Kind:** usability
- **HIG-app-clips-48** Follow Apple's trademark guidelines when naming App Clips and App Clip Codes: no Apple trademarks in the app name or images, and title case for the terms App Clips and App Clip Code. **Why:** Trademark requirement. **Kind:** business-policy

### Customizing your App Clip Code
- **HIG-app-clips-49** Always use the generated code unmodified: no self-made designs, filters, colour changes, glows, shadows, gradients or reflections; when scaling, keep the aspect ratio and scale every attribute, including stroke widths. **Why:** Modifications "negatively impact people's scanning experience". **Kind:** usability
- **HIG-app-clips-50** Choose foreground and background colours with enough contrast, from the default pairs or custom colours. **Why:** Contrast is needed for accurate scanning; the tools refuse to generate a code from a colour pair that scans poorly and can suggest a foreground colour for a chosen background. **Kind:** system-behaviour

### Printing guidelines
- **HIG-app-clips-51** Test printed codes from a variety of angles before distributing them. **Why:** Codes have to offer "a reliable scanning experience for a long time". **Kind:** usability
- **HIG-app-clips-52** Print on high-quality, non-textured material with a matte finish; avoid gloss, reflective or holographic overlays and thin laminates (use matte laminate if laminating); outdoors use UV-resistant materials or coatings; prefer flexographic printing from a print service and inkjet on a desktop printer. **Why:** Matte avoids shine and reflections, and UV resistance prevents fading from sunlight, rain and weather. **Kind:** usability
- **HIG-app-clips-53** Use high-resolution images and printer settings, calibrate and level the printer, avoid colour misalignment, wrong gamma, artefacts and distorted (for example elliptical) codes, and on receipt printers print as close to the paper's maximum bounds as possible. **Why:** Print quality. **Kind:** system-behaviour **Values:** rasterise the SVG at 600 ppi or more; print at 300 dpi minimum
- **HIG-app-clips-54** Convert the generated sRGB SVG to CMYK with the specified settings. **Why:** So printed colours match the SVG file. **Kind:** system-behaviour **Values:** relative colorimetric (media-relative) intent; "Generic CMYK ICC profile" on CMYK printers or "Gracol 2013 ICC profile" on CMYKOV printers; colour tolerance CIELab Delta E of 2.5
- **HIG-app-clips-55** On a grayscale-only printer, generate grayscale codes. **Why:** Colour codes printed in grayscale "may work less reliably". **Kind:** system-behaviour
- **HIG-app-clips-56** For NFC-integrated codes, use the specified tag type and size. **Why:** none stated. **Kind:** system-behaviour **Values:** Type 5 NFC tags; tag at least 35 mm in diameter or equivalent
- **HIG-app-clips-57** For large batches, test the print workflow with small runs, print on templates with padded regions that show each code's invocation URL and SVG filename, and keep a file mapping SVG files to URLs with careful versioning and change tracking. **Why:** A code's URL cannot be told by looking at it, and careful file management avoids faulty print runs. **Kind:** system-behaviour

### Verifying your printer's calibration
- **HIG-app-clips-58** Check the print quality of your colour pair with Apple's printer calibration test sheet that shows text boxes for each default colour pair, printed at the scale its instructions give. **Why:** Reliable scanning depends on print quality, and the sheet shows whether the printer can produce good codes. **Kind:** system-behaviour
- **HIG-app-clips-59** Check grayscale settings with the calibration sheet that shows two grayscale bars. **Why:** Light or missing grays mean the printer needs calibration or cannot print reliably scannable codes. **Kind:** system-behaviour

### Legal requirements
- **HIG-app-clips-60** Use only Apple-provided codes made in App Store Connect or with the App Clip Code Generator, and only to indicate that an App Clip is available. **Why:** Only these are approved for use; Apple may change the design at its discretion. **Kind:** business-policy
- **HIG-app-clips-61** Stop displaying a code when its App Clip is no longer active. **Why:** none stated. **Kind:** business-policy
- **HIG-app-clips-62** Do not use the code, Apple logo or App Clip mark in a company or product name, do not seek copyright or trademark registration for them, and do not use them in ways that harm Apple's goodwill, infringe third-party rights or confuse the source of products. **Why:** Apple retains all rights to the marks. **Kind:** business-policy
- **HIG-app-clips-63** Do not add a symbol to a generated App Clip Code. **Why:** none stated. **Kind:** business-policy
- **HIG-app-clips-64** Do not translate Apple trademarks; keep them in English within other-language text (legal notices and credit lines may be translated outside the U.S. with Apple's approval). **Why:** Trademark requirement. **Kind:** business-policy

## Apple In-App Purchase (`apple-in-app-purchase`)
Source: https://developer.apple.com/design/human-interface-guidelines/apple-in-app-purchase

### Overview
- **HIG-apple-in-app-purchase-01** Use Apple In-App Purchase for virtual goods and digital subscriptions, and Apple Pay for physical goods, services and donations. **Why:** They are different technologies for different use cases; App Review Guidelines govern what may be sold. **Kind:** business-policy

### Best practices
- **HIG-apple-in-app-purchase-02** Let people use the app before asking them to buy; with auto-renewable subscriptions consider limited free access. **Why:** Apple says people "may be more inclined to invest" once they have enjoyed the app and seen its value. **Kind:** business-policy
- **HIG-apple-in-app-purchase-03** Present products and handle transactions in the app's own style, as an integrated shopping experience. **Why:** People should not think they have "entered a different app". **Kind:** expectation
- **HIG-apple-in-app-purchase-04** Use simple, succinct product names and descriptions: titles that neither truncate nor wrap, in plain, direct language. **Why:** This helps people "find products quickly". **Kind:** usability **Evidence:** RT-09 agrees (concise, plain copy)
- **HIG-apple-in-app-purchase-05** Show the total billing price for every in-app purchase, whatever its type. **Why:** People need to know the total amount for each purchase they consider. **Kind:** privacy-trust
- **HIG-apple-in-app-purchase-06** Show the store only when people can make payments; otherwise hide it or explain why it is unavailable. **Why:** Some people cannot pay, for example because of parental restrictions. **Kind:** system-behaviour
- **HIG-apple-in-app-purchase-07** Use the default purchase confirmation sheet and do not modify or imitate it. **Why:** The system sheet exists "to help prevent accidental purchases". **Kind:** usability

### Supporting Family Sharing
- **HIG-apple-in-app-purchase-08** Mention Family Sharing prominently where people learn about your content, for example "Family" or "Shareable" in an item name and a reference on the sign-up screen. **Why:** It highlights the feature and helps people "make an informed choice". **Kind:** usability **Values:** Family Sharing covers up to five additional family members
- **HIG-apple-in-app-purchase-09** Help people understand the benefits of Family Sharing and how to take part. **Why:** When it is turned on, the system may notify existing subscribers (whose sharing setting is off by default) and family members about shared content. **Kind:** system-behaviour
- **HIG-apple-in-app-purchase-10** Word in-app messages so they make sense to both the purchaser and family members, for example a welcome that refers to "Your family subscription". **Why:** Both groups see the content. **Kind:** usability

### Providing help
- **HIG-apple-in-app-purchase-11** Offer a purchase-help screen people can see before requesting a refund, with a link to the system refund flow plus tailored help (missing purchases, common questions, feedback or contact options). **Why:** It makes getting help or a refund convenient. **Kind:** usability
- **HIG-apple-in-app-purchase-12** Give the refund action a simple title such as "Refund" or "Request a Refund". **Why:** The system refund flow already makes clear that the request goes to Apple. **Kind:** system-behaviour
- **HIG-apple-in-app-purchase-13** Help people find the purchase at issue by showing context for each recent purchase, such as an image, name, description and original purchase date. **Why:** It helps people identify the one they want. **Kind:** usability
- **HIG-apple-in-app-purchase-14** Consider offering alternatives (immediate fulfilment, a conciliatory item) while making clear a refund can still be requested. **Why:** none stated. **Kind:** none
- **HIG-apple-in-app-purchase-15** Keep the refund request easy to reach; do not make people scroll or open another screen to find the refund button. **Why:** Help content must not "create a barrier to requesting a refund". **Kind:** privacy-trust **Evidence:** NG-12 narrower (Apple keeps one key control above the scroll point; cites no data)
- **HIG-apple-in-app-purchase-16** Do not characterise or advise on Apple's refund policies, or speculate on whether a refund will be granted; you may link to Apple's refund page. **Why:** none stated. **Kind:** business-policy

### Auto-renewable subscriptions
- **HIG-apple-in-app-purchase-17** Show subscription benefits during onboarding, with a strong call to action and a clear summary of terms. **Why:** It teaches people how the app works and what they would gain by subscribing. **Kind:** usability
- **HIG-apple-in-app-purchase-18** Offer a range of content choices, service levels and durations. **Why:** Apple says people "appreciate the flexibility" to pick what suits them. **Kind:** usability
- **HIG-apple-in-app-purchase-19** Consider free access before signup, such as a freemium app, a metered paywall or a free trial. **Why:** People can sample the content, and it encourages those already engaged to sign up. **Kind:** business-policy
- **HIG-apple-in-app-purchase-20** Prompt people to subscribe at relevant moments, such as when they near a monthly free-content limit, and place prompts at relevant points through the app. **Why:** It makes subscribing easy at any time. **Kind:** usability
- **HIG-apple-in-app-purchase-21** Encourage a new subscription only for non-subscribers, and offer sign-in when the same subscription is sold in several apps or on the web. **Why:** Otherwise subscribers may believe their subscription has lapsed, or think they must pay more than once for the same service. **Kind:** usability

### Making signup effortless
- **HIG-apple-in-app-purchase-22** Give subscription options short, self-explanatory, distinguishable names with the price and duration of each; for an introductory price show the introductory price, how long it lasts and the standard price afterwards. **Why:** A simple, informative sign-up makes it easy for people to act on their interest. **Kind:** usability
- **HIG-apple-in-app-purchase-23** Ask only for necessary information at initial signup and defer the rest until after people have signed up. **Why:** A long sign-up process "may lower your subscription conversion rate". **Kind:** business-policy **Evidence:** FI-09 agrees (remove or defer unneeded fields); FI-10 narrower (Apple makes a hedged length-conversion claim and cites no data)
- **HIG-apple-in-app-purchase-24** Include on the in-app sign-up screen: the subscription name, duration and what each period provides; the billing amount localised for each territory and currency; a way for existing subscribers to sign in or restore purchases; and links to the Terms of Service and Privacy Policy (also in App Store metadata). **Why:** none stated (given as a requirement). **Kind:** business-policy
- **HIG-apple-in-app-purchase-25** Put the billing totals in the most prominent positions and per-period price breakdowns in subordinate positions (Apple's example layout). **Why:** People can "compare the values and make an informed choice". **Kind:** privacy-trust
- **HIG-apple-in-app-purchase-26** Describe a free trial clearly, stating its duration and the amount billed when it ends. **Why:** People must know that payment starts automatically for the next period when the trial ends. **Kind:** privacy-trust
- **HIG-apple-in-app-purchase-27** Offer a way to subscribe in the app's settings. **Why:** Apple says app and account settings are "common places for people to look" for one. **Kind:** expectation

### Supporting offer codes (iOS and iPadOS)
- **HIG-apple-in-app-purchase-28** Use one-time codes for small distributions or when access to a code must be restricted, and custom codes (such as NEWYEAR) for large campaigns with mass distribution. **Why:** none stated. **Kind:** business-policy
- **HIG-apple-in-app-purchase-29** Describe the offer plainly and briefly in marketing materials. **Why:** To help people "make an informed decision". **Kind:** privacy-trust
- **HIG-apple-in-app-purchase-30** Create custom codes from the permitted characters only. **Why:** none stated (given as a rule). **Kind:** system-behaviour **Values:** alphanumeric ASCII characters only; no special characters, including Chinese and Arabic characters
- **HIG-apple-in-app-purchase-31** Tell people that a custom code is redeemed through a redemption URL or inside the app. **Why:** Custom codes cannot be redeemed in App Store account settings. **Kind:** system-behaviour
- **HIG-apple-in-app-purchase-32** Consider supporting redemption in the app, for example a "Redeem Code" button on the paywall, onboarding screens or settings. **Why:** The system supplies the redemption screens, so the only custom interface needed is the control that starts the flow. **Kind:** system-behaviour
- **HIG-apple-in-app-purchase-33** Supply an engaging, informative promotional image (optional). **Why:** It helps people understand the content's value; without it the redemption screens show the app icon. **Kind:** usability
- **HIG-apple-in-app-purchase-34** Let people use unlocked content as soon as redemption finishes: match the experience to their new status, be ready for people who subscribe before first opening the app, and make any required account creation or sign-in smooth for them. **Why:** none stated. **Kind:** none

### Helping people manage their subscriptions
- **HIG-apple-in-app-purchase-35** Support subscription management inside the app. **Why:** People can upgrade, downgrade or cancel without leaving the app, and it gives a natural place for help and alternative offers. **Kind:** usability
- **HIG-apple-in-app-purchase-36** Show a summary of the customer's subscriptions, including the upcoming renewal date, in a settings or account screen near the management option. **Why:** Apple says people appreciate seeing the renewal date "without having to search for it". **Kind:** usability
- **HIG-apple-in-app-purchase-37** Consider the system-provided subscription-management interface. **Why:** It gives a consistent experience and lets people manage or cancel without leaving the app. **Kind:** expectation
- **HIG-apple-in-app-purchase-38** When someone tries to cancel, consider reminding them what they would lose, suggesting another plan or offering a discount, and consider a later personalised, discounted offer to resubscribe. **Why:** none stated (the aim given is to keep or win back the subscriber). **Kind:** business-policy
- **HIG-apple-in-app-purchase-39** Always make cancelling an auto-renewable subscription easy. **Why:** If the manage action is buried or hard to recognise, subscribers "can feel they're being discouraged or prevented from canceling". **Kind:** privacy-trust

## Apple Pay (`apple-pay`)
Source: https://developer.apple.com/design/human-interface-guidelines/apple-pay

### Offering Apple Pay
- **HIG-apple-pay-01** Offer Apple Pay on every device and browser that supports it, and do not show it as an option where the device does not. **Why:** none stated. **Kind:** none
- **HIG-apple-pay-02** If you use the Apple Pay APIs to check for an active card in Wallet, make Apple Pay the primary (not necessarily the only) payment option wherever you use them, for example by pre-selecting it, and do not move it into a separate step or flow. **Why:** none stated (given as a requirement). **Kind:** business-policy
- **HIG-apple-pay-03** Use Apple Pay buttons only to start a payment or, where appropriate, Apple Pay setup. **Why:** Choosing the button on a device without Apple Pay set up offers the chance to set it up; no other use is permitted. **Kind:** business-policy
- **HIG-apple-pay-04** If a custom button starts Apple Pay, it must not show "Apple Pay" or the Apple Pay logo, and the same page must show the Apple Pay mark or mention Apple Pay in text. **Why:** People need to be told that Apple Pay is accepted. **Kind:** business-policy
- **HIG-apple-pay-05** Use the Apple Pay mark only to signal acceptance, never as or in the position of a button; where the mark shows the selected method, a separate custom button in your own style can start the payment. **Why:** The mark "doesn't facilitate payment". **Kind:** business-policy
- **HIG-apple-pay-06** Do not hide the Apple Pay button or make it look unavailable; if it cannot be used yet (for example no size or colour chosen), point out the problem after the tap or click. **Why:** none stated. **Kind:** none
- **HIG-apple-pay-07** If your website gives search engines product details in semantic markup, list Apple Pay as a payment option. **Why:** none stated. **Kind:** none
- **HIG-apple-pay-08** Websites offering Apple Pay must include a privacy statement and follow the acceptable use guidelines for Apple Pay on the web. **Why:** Program requirement. **Kind:** business-policy

### Streamlining checkout
- **HIG-apple-pay-09** Keep checkout cohesive: tightly integrated with the app or site, in your branding throughout, without opening other pages or windows. **Why:** On websites, new windows "can cause confusion" and may make people think they have been passed to another site. **Kind:** usability
- **HIG-apple-pay-10** Where Apple Pay is available, assume people want to use it: consider listing its button first, showing it larger than other options or setting it apart with a line. **Why:** none stated. **Kind:** none
- **HIG-apple-pay-11** Consider Apple Pay buttons on product detail pages for single-item purchases; such a purchase covers that item only, not the cart, and if the cart holds the item remove it once the purchase completes. **Why:** People can buy an individual item quickly. **Kind:** usability
- **HIG-apple-pay-12** Offer express checkout for multi-item purchases, showing the payment sheet at once for the whole cart with a single shipping method and destination. **Why:** People can buy everything in the cart quickly. **Kind:** usability
- **HIG-apple-pay-13** Let people enter coupons and promotional codes on the payment sheet instead of in a separate step. **Why:** This matters most in express checkout, where people skip the standard checkout. **Kind:** usability
- **HIG-apple-pay-14** Collect required choices such as colour and size before the Apple Pay button; if something is missing at checkout, mark it with highlighting or warning text and move automatically to the field concerned. **Why:** People can then correct it quickly and finish the purchase. **Kind:** usability **Evidence:** FI-08 agrees (flag the specific field)
- **HIG-apple-pay-15** Collect optional information such as gift messages or delivery instructions before checkout, or after the purchase. **Why:** The payment sheet has no way to enter optional data. **Kind:** system-behaviour
- **HIG-apple-pay-16** If items in one order can have different shipping methods or destinations, collect those before showing the payment sheet. **Why:** The sheet allows one shipping method and one destination per order. **Kind:** system-behaviour
- **HIG-apple-pay-17** For in-store pickup, have people choose the pickup location before the payment sheet, then show that address on the sheet. **Why:** none stated. **Kind:** none
- **HIG-apple-pay-18** Prefer contact, shipping and payment information from Apple Pay, and consider fetching it at checkout even if you already hold such details. **Why:** Apple says to assume it is complete and current, and using it helps "reduce potential corrections". **Kind:** usability **Evidence:** FI-17 agrees (stored details instead of typing); FI-11 agrees (typing is costly on phones)
- **HIG-apple-pay-19** Do not require account creation before purchase; ask on the order confirmation page and prefill as many registration fields as possible from checkout information. **Why:** none stated. **Kind:** none **Evidence:** FI-09 agrees (defer fields not needed for the task); FI-17 agrees (prefill)
- **HIG-apple-pay-20** Report the transaction result in the payment sheet, with error messages for failures such as a bad address. **Why:** So people "can take steps to fix the problem". **Kind:** usability
- **HIG-apple-pay-21** After the sheet shows the result, show an order confirmation or thank-you page with shipping timing and how to check status; naming Apple Pay there is optional, and if named it follows the last four digits of the account or appears as a separate note. **Why:** none stated. **Kind:** none **Values:** Apple's example formats: "1234 (Apple Pay)" or "Paid with Apple Pay"

### Customizing the payment sheet
- **HIG-apple-pay-22** Show and request only essential information on the payment sheet. **Why:** Extraneous information may confuse people or raise privacy concerns; for example a shipping address on an electronically delivered gift card wrongly suggests a physical delivery. **Kind:** privacy-trust **Evidence:** FI-09 agrees (remove fields people do not need)
- **HIG-apple-pay-23** Show the active coupon or promotional code on the sheet, or let people enter one there, particularly in express checkout. **Why:** Showing a code entered earlier reassures people it was applied. **Kind:** usability
- **HIG-apple-pay-24** Let people choose the shipping method in the sheet, with a clear description, a cost and optionally an estimated delivery or pickup date or date range, as space allows; use the shipping method's calendar and time-zone support. **Why:** Delivery or pickup information stays accurate wherever the person is. **Kind:** usability
- **HIG-apple-pay-25** For in-store pickup, consider letting people pick a pickup window from a range of dates and times supplied through the shipping method. **Why:** none stated. **Kind:** none
- **HIG-apple-pay-26** Use line items (label and cost, plus frequency for recurring payments) for additional charges, discounts, pending costs, add-on donations, recurring payments and future payments, not for an itemised list of products. **Why:** none stated. **Kind:** none
- **HIG-apple-pay-27** Keep line items short and specific, on a single line where possible. **Why:** They should be understandable "at a glance". **Kind:** usability **Evidence:** RT-09 agrees (concise copy)
- **HIG-apple-pay-28** Put the business name after the word Pay on the total line, using the name that will appear on the bank or card statement. **Why:** It gives "reassurance that payment is going to the right place". **Kind:** privacy-trust
- **HIG-apple-pay-29** If you are an intermediary and not the end merchant, name both businesses in the Pay line, in the form end merchant (via your business). **Why:** People "may not realize two businesses are involved". **Kind:** privacy-trust
- **HIG-apple-pay-30** Disclose clearly when extra costs may arise after authorisation (for example a distance-based ride fare or a later tip): where local regulations allow, explain on the sheet and mark the subtotal as Amount Pending, and show any pre-authorised amount accurately. **Why:** The total may not be known at checkout. **Kind:** privacy-trust
- **HIG-apple-pay-31** Handle data entry and payment errors gracefully. **Why:** People should be able to resolve an error quickly and complete the transaction. **Kind:** usability
- **HIG-apple-pay-32** Leave progress display during payment to the payment sheet and add no spinners or progress indicators of your own. **Why:** The sheet already shows loading and progress clearly, and extra indicators "can create confusion about the state of the transaction". **Kind:** usability **Evidence:** PF-08 narrower (show progress, but only once: do not duplicate the system's indicator)

### Displaying a website icon
- **HIG-apple-pay-33** If your website supports Apple Pay, provide a website icon in the listed sizes. **Why:** The icon can appear during payment authorisation, notably during Handoff to a connected device, as "visual reassurance that payment is going to the right place", and in Wallet for subscription flows. **Kind:** privacy-trust **Values:** 60x60 pt (120x120 px @2x); 60x60 pt (180x180 px @3x)

### Handling problems
- **HIG-apple-pay-34** Give clear, actionable guidance when problems occur in checkout or payment processing. **Why:** People can resolve them quickly and complete the transaction. **Kind:** usability
- **HIG-apple-pay-35** Check for data entry problems at each point the system allows (when the sheet appears, when people change certain field values, and after they authenticate) and keep the messaging clear and consistent. **Why:** Those are the moments at which the app or site can respond to input. **Kind:** system-behaviour **Evidence:** FI-07 narrower (Apple names three validation moments for the payment sheet; none is described as mid-typing)
- **HIG-apple-pay-36** Provide customised error messages for the detail view that opens when people choose a flagged field. **Why:** The system highlights invalid fields on the sheet, and people open a field to see details and fix the problem. **Kind:** system-behaviour **Evidence:** FI-08 agrees (message attached to the field at fault)
- **HIG-apple-pay-37** Validate whatever information is available and report problems before authorisation where possible, and always show errors when authorisation fails. **Why:** For privacy, before authorisation the app or site can see only the card type and a redacted shipping address. **Kind:** system-behaviour
- **HIG-apple-pay-38** Do not force people to match your business logic: ignore irrelevant data and infer missing data, for example drop the extra digits of a Zip+4 code when a five-digit code is needed, and accept phone numbers with or without dashes and country code. **Why:** none stated beyond sparing people a correction request. **Kind:** usability **Evidence:** FI-08 broader (Apple asks for tolerant parsing, not only stated format rules)
- **HIG-apple-pay-39** Report problems to the system accurately with a custom error message and the correct status code. **Why:** The system can then show "the most relevant error" on the payment sheet. **Kind:** system-behaviour
- **HIG-apple-pay-40** When data is invalid or wrongly formatted, name the field and say exactly what is expected (Apple's examples: "Zip code doesn't match city" instead of "Address is invalid"; "Shipping not available for this state"), written as noun phrases in sentence-style capitalisation with no closing punctuation. **Why:** A specific message explains the problem; the length limit avoids truncation. **Kind:** usability **Values:** aim for 128 characters or fewer **Evidence:** FI-08 agrees (specific message that names the field and the fix)
- **HIG-apple-pay-41** Handle interruptions correctly: when a cancellation or timeout dismisses the payment sheet, cancel any in-progress payment. **Why:** After dismissal people restart by choosing the Apple Pay button again. **Kind:** system-behaviour

### Supporting subscriptions
- **HIG-apple-pay-42** Make billing frequency and other terms clear before showing the payment sheet for a recurring payment (the frequency can also be shown on the sheet). **Why:** People should "fully understand" what they are asked to authorise. **Kind:** privacy-trust
- **HIG-apple-pay-43** Include line items that repeat billing frequency, discounts and upfront fees, and if nothing is charged at authorisation state when billing will happen. **Why:** The line items remind people what they are authorising. **Kind:** privacy-trust
- **HIG-apple-pay-44** For a subscription with a trial, use line items to show the trial amount, the regular amount afterwards and the date regular billing starts. **Why:** none stated. **Kind:** none **Values:** show the trial amount "including $0 if free"
- **HIG-apple-pay-45** Make the total line show the amount being charged now. **Why:** People should know what they are billed at the time of authorisation. **Kind:** privacy-trust
- **HIG-apple-pay-46** Show the payment sheet for a subscription change only when it adds fees. **Why:** Authorisation is not needed when the cost falls or stays the same. **Kind:** system-behaviour
- **HIG-apple-pay-47** Treat the billing agreement field as a brief plain-language summary, not a substitute for formal terms; do not repeat information shown elsewhere, and leave it blank when in doubt. **Why:** To keep the payment sheet "clean, simple". **Kind:** aesthetic

### Supporting donations
- **HIG-apple-pay-48** Identify a donation with a line item on the payment sheet (Apple's example: Donation $50.00). **Why:** It reminds people they are authorising a donation. **Kind:** privacy-trust
- **HIG-apple-pay-49** Offer predefined donation amounts plus an Other Amount option. **Why:** Recommended amounts "reduce steps in the donation process", and the other option lets people set their own. **Kind:** usability **Values:** Apple's example amounts: $25, $50, $100

### Using Apple Pay buttons
- **HIG-apple-pay-50** Always create Apple Pay buttons with the Apple-provided API; do not design your own or imitate Apple's. **Why:** API buttons always have the correct, Apple-approved appearance, scale proportionally, are localised automatically, allow corner-radius changes and include VoiceOver support with automatic alternative text. **Kind:** system-behaviour **Evidence:** AX-04 agrees (the control gets an accessible name automatically)
- **HIG-apple-pay-51** Choose the button type that fits the wording and flow of the purchase: general purchase, paying bills or invoices, flows whose other buttons begin with Check Out or Continue, booking, donations by approved nonprofits, subscriptions, adding money (Reload, Add Money, Top Up), ordering, renting, giving (Support, Contribute), tipping, or the plain button where style calls for a smaller minimum width or no call to action. (The button images that name each type are not in the extracted text.) **Why:** The type should match the terms the app or site already uses; if a type is not supported by the running OS version, the system may substitute the plain button. **Kind:** expectation
- **HIG-apple-pay-52** Use the Set Up Apple Pay button, in Settings, a user profile or an interstitial page, when the device supports Apple Pay but it is not yet set up. **Why:** It shows that Apple Pay is accepted and gives people an explicit chance to set it up. **Kind:** usability

### Button styles
- **HIG-apple-pay-53** Use the automatic style to let the current system appearance set the button's look. **Why:** none stated. **Kind:** system-behaviour
- **HIG-apple-pay-54** Use the black button on white or light backgrounds that give sufficient contrast, never on black or dark backgrounds. **Why:** Contrast (no ratio given). **Kind:** usability **Evidence:** AX-01 narrower (Apple requires "sufficient contrast" but gives no ratio)
- **HIG-apple-pay-55** Use the white-with-outline button on white or light backgrounds that do not give sufficient contrast, never on dark or saturated backgrounds. **Why:** Contrast (no ratio given). **Kind:** usability
- **HIG-apple-pay-56** Use the white button on dark backgrounds that give sufficient contrast. **Why:** Contrast (no ratio given). **Kind:** usability

### Button size and position
- **HIG-apple-pay-57** Display the Apple Pay button prominently: no smaller than other payment buttons and visible without scrolling. **Why:** none stated. **Kind:** none **Evidence:** NG-12 narrower (Apple keeps one key control above the scroll point; cites no data)
- **HIG-apple-pay-58** Place the Apple Pay button to the right of an Add to Cart button in a side-by-side layout and above it in a stacked layout. **Why:** none stated. **Kind:** none
- **HIG-apple-pay-59** Adjust the button's corner radius (rounded by default; square and capsule are possible) to match your other buttons. **Why:** Visual match with the rest of the interface. **Kind:** aesthetic
- **HIG-apple-pay-60** Keep to the minimum button size and margins, allowing for titles whose length changes by locale. **Why:** If the size cannot fit the translated title, the system swaps in the plain Apple Pay button; the Set Up Apple Pay button has no automatic replacement. **Kind:** system-behaviour **Values:** Apple Pay: minimum width 100pt (100px @1x, 200px @2x), minimum height 30pt (30px @1x, 60px @2x), minimum margins 1/10 of the button's height. Book with Apple Pay: minimum width 140pt (140px @1x, 280px @2x), minimum height 30pt (30px @1x, 60px @2x), minimum margins 1/10 of the button's height. The table also lists Buy with, Check Out with, Donate with, Set Up and Subscribe with Apple Pay, with no values in the extracted text **Evidence:** TT-03 conflicts (30pt minimum height is below the 44 pt default)

### Apple Pay mark
- **HIG-apple-pay-61** Use the Apple Pay mark, wherever payment options are shown, to indicate that Apple Pay is available; it is not a button. **Why:** none stated. **Kind:** business-policy
- **HIG-apple-pay-62** Use only Apple's artwork for the mark and change nothing but its height, which must equal or exceed other payment marks in the flow: no changes to width, corner radius or aspect ratio, no trademark symbol or added content, no border removal, no shadows, glows or reflections, and no flipping, rotating or animating. **Why:** none stated. **Kind:** business-policy
- **HIG-apple-pay-63** Keep clear space around the mark and do not let it share its border with another graphic or button. **Why:** none stated. **Kind:** business-policy **Values:** minimum clear space 1/10 of the mark's height

### Referring to Apple Pay
- **HIG-apple-pay-64** Write Apple Pay exactly as in the Apple Trademark List, never plural or possessive, and follow Apple's trademark guidelines. **Why:** Trademark requirement. **Kind:** business-policy
- **HIG-apple-pay-65** Capitalise it as two words with an uppercase A and uppercase P; use all capitals only when an established all-capitals typographic style requires it. **Why:** Trademark requirement. **Kind:** business-policy
- **HIG-apple-pay-66** Never use the Apple logo to stand for the word Apple in text. **Why:** none stated. **Kind:** business-policy
- **HIG-apple-pay-67** In the United States, add the registered trademark symbol (®) the first time Apple Pay appears in body text, but not when Apple Pay is a selectable option at checkout. **Why:** none stated. **Kind:** business-policy
- **HIG-apple-pay-68** Set the name in the font face and size used in the rest of the app or site; do not imitate Apple's typography. **Why:** none stated. **Kind:** business-policy
- **HIG-apple-pay-69** Do not translate Apple Pay or any Apple trademark; keep them in English within other-language text. **Why:** none stated. **Kind:** business-policy
- **HIG-apple-pay-70** In a payment selection list, use a text-only description of Apple Pay only if every option is text-only; if any other option has an icon or logo, the Apple Pay mark must be used. **Why:** none stated. **Kind:** business-policy
- **HIG-apple-pay-71** When promoting Apple Pay in an app, follow the App Store marketing guidelines. **Why:** Program requirement. **Kind:** business-policy

## Augmented reality (`augmented-reality`)
Source: https://developer.apple.com/design/human-interface-guidelines/augmented-reality

### Overview
- **HIG-augmented-reality-01** Offer AR only on capable devices: make a primarily-AR app available only to devices that support ARKit, and where an AR feature is optional or needs specific capabilities, leave it out on unsupported devices instead of showing an error. **Why:** none stated. **Kind:** none

### Best practices
- **HIG-augmented-reality-02** Give as much of the screen as possible to the physical world and the virtual objects, and avoid cluttering it with controls and information. **Why:** Clutter can "diminish the immersive experience". **Kind:** aesthetic
- **HIG-augmented-reality-03** Aim for convincing illusions with realistic objects: detailed 3D assets with lifelike textures, correct scale, placement on detected surfaces, environmental lighting, simulated camera grain, top-down diffuse shadows, and visuals updated as the camera moves. **Why:** Objects should appear to inhabit the physical environment. **Kind:** aesthetic
- **HIG-augmented-reality-04** Update AR scenes at the stated rate. **Why:** Otherwise objects "appear to jump or flicker", which breaks the illusion. **Kind:** aesthetic **Values:** 60 times per second **Evidence:** PF-03 agrees (content that follows movement updates every frame; Apple names 60 per second for AR)
- **HIG-augmented-reality-05** Prefer small or coarse reflective surfaces on virtual objects. **Why:** ARKit reflections are approximations from what the camera captures, and small or coarse surfaces downplay that. **Kind:** system-behaviour
- **HIG-augmented-reality-06** Use audio and haptics to strengthen the experience, for example a sound or bump when a virtual object touches a surface or another object, and background music. **Why:** Sound or a bump is "a great way to confirm" contact, and music helps envelop people in the virtual world. **Kind:** usability
- **HIG-augmented-reality-07** Minimise text in the environment and show only the information people need. **Why:** none stated. **Kind:** none
- **HIG-augmented-reality-08** If more information or controls are needed, consider showing them in screen space. **Why:** Screen-space content is typically easy to find and view "because it remains stationary" while the AR environment moves with the device. **Kind:** usability
- **HIG-augmented-reality-09** For persistent controls, consider indirect (2D, screen-space) controls placed so people need not change how they hold the device to reach them, and consider making them translucent. **Why:** Reach without re-gripping, and translucency avoids blocking the scene behind. **Kind:** usability **Evidence:** TT-11 agrees (frequent controls reachable without changing grip)
- **HIG-augmented-reality-10** Expect use in many kinds of real-world places: state the app's requirements and expectations up front, and consider different feature sets for different environments. **Why:** People may be somewhere with little room to move or no large flat surface, and need to understand how their surroundings affect the experience. **Kind:** usability
- **HIG-augmented-reality-11** Look after comfort: place objects at a distance that reduces the need to move the device closer, and in games keep levels short with brief breaks between them. **Why:** Holding a device at one distance or angle for a long time "can be fatiguing". **Kind:** usability
- **HIG-augmented-reality-12** If the app encourages movement, introduce it gradually. **Why:** People need time to adapt to the AR experience. **Kind:** usability
- **HIG-augmented-reality-13** Look after safety, for example by not encouraging large or sudden movements in a game. **Why:** Immersed people are "not necessarily aware of their physical surroundings", so rapid, sweeping or expansive motions might be dangerous. **Kind:** usability

### Providing coaching
- **HIG-augmented-reality-14** Consider the built-in coaching view during initialisation and when re-initialising (relocalising) after an interruption. **Why:** People must move the device so ARKit can assess the surroundings and detect surfaces, and the coaching view shows what to do and gives feedback. **Kind:** usability
- **HIG-augmented-reality-15** Hide unrelated interface while the coaching view is shown. **Why:** It helps people concentrate on the instructions; the view appears automatically when initialisation or relocalisation starts. **Kind:** usability
- **HIG-augmented-reality-16** If you need a custom coaching experience (for more information or a different visual style), use the system coaching view as the reference. **Why:** none stated. **Kind:** none

### Helping people place objects
- **HIG-augmented-reality-17** Show when to find a surface and when an object can be placed: use the coaching view to find a horizontal or vertical surface, then a custom indicator aligned with the detected plane. **Why:** An indicator aligned with the surface helps people understand how the placed object will look. **Kind:** usability
- **HIG-augmented-reality-18** Place an object the instant people ask, using the data available, then refine its position subtly once surface detection completes (for example nudging it back onto the surface). **Why:** Surface detection improves quickly and progressively, so waiting for better data is unnecessary. **Kind:** usability **Evidence:** PF-12 narrower (respond at once and correct afterwards, here for AR placement and not server calls)
- **HIG-augmented-reality-19** Consider guiding people to offscreen virtual objects with visual or audible cues, such as an indicator on the screen edge nearest the object. **Why:** Offscreen objects can be hard to locate. **Kind:** usability
- **HIG-augmented-reality-20** Do not try to align objects precisely with the edges of detected surfaces. **Why:** Surface boundaries are approximations that may change as analysis continues. **Kind:** system-behaviour
- **HIG-augmented-reality-21** Use plane classification to constrain placement, for example furniture only on a plane classed as floor, a game board only on one classed as table. **Why:** none stated. **Kind:** none

### Designing object interactions
- **HIG-augmented-reality-22** Let people manipulate virtual objects directly by touch where possible; where people are moving around while using the app, indirect controls can work better. **Why:** Apple says touching objects directly is "more immersive and intuitive" than indirect screen-space controls. **Kind:** usability
- **HIG-augmented-reality-23** Use standard, familiar gestures for direct interaction, such as a one-finger drag to move and a two-finger rotation to spin. **Why:** The gestures are ones people already know. **Kind:** expectation **Evidence:** AX-10 narrower (Apple suggests a two-finger rotate and names no single-pointer alternative on this page)
- **HIG-augmented-reality-24** Keep interactions simple. **Why:** Touch gestures are two-dimensional while AR involves three dimensions. **Kind:** usability
- **HIG-augmented-reality-25** Respond to gestures made near an interactive virtual object, and generally assume a nearby gesture is meant for that object. **Why:** People find it hard to touch precise points on objects that are "small, thin, or placed at a distance". **Kind:** usability **Evidence:** TT-05 agrees (hit area larger than the visible object)
- **HIG-augmented-reality-26** Let people scale objects only where it suits the app: sensible in an imaginary environment, not where the app shows how a real product would look in a room. **Why:** Scaling a real product does not help people visualise it in place. **Kind:** usability
- **HIG-augmented-reality-27** Do not use scaling to change an object's apparent distance. **Why:** An enlarged distant object "still looks far away". **Kind:** usability
- **HIG-augmented-reality-28** Watch for conflicting gestures, such as two-finger pinch and two-finger rotation, and test that both are interpreted correctly. **Why:** The gestures are similar and can be confused. **Kind:** usability
- **HIG-augmented-reality-29** Make object movement consistent with the physics of the AR environment: keep moving objects attached to real surfaces and do not let them jump, vanish or reappear while being resized, rotated or moved. **Why:** People do not necessarily expect smooth movement over rough surfaces, but "they do expect objects to remain visible during movement". **Kind:** expectation
- **HIG-augmented-reality-30** Explore other interaction methods, such as motion and proximity (a character turning to look at someone approaching). **Why:** They can "bring content to life". **Kind:** aesthetic

### Offering a multiuser experience
- **HIG-augmented-reality-31** Consider letting people in the camera feed occlude virtual objects placed behind them. **Why:** It strengthens the illusion of reality. **Kind:** aesthetic
- **HIG-augmented-reality-32** Where possible, let new participants join an ongoing multiuser experience through implicit map merging, unless everyone must join before it starts. **Why:** New people can join quickly. **Kind:** usability

### Reacting to real-world objects
- **HIG-augmented-reality-33** When a detected image first disappears, consider delaying before fading out or removing virtual objects attached to it. **Why:** ARKit does not track position or orientation changes of each detected image, and the delay prevents flicker. **Kind:** system-behaviour **Values:** wait up to one second
- **HIG-augmented-reality-34** Limit the number of reference images in use at once; if more are needed, switch the active set by context (for example by museum area, with location permission). **Why:** Image detection performs best within the stated limit. **Kind:** system-behaviour **Values:** 100 or fewer distinct images
- **HIG-augmented-reality-35** Limit the number of reference images that need an accurate position; use a tracked image when the image may move or when attached content is small relative to it. **Why:** Updating an image's position "requires more resources". **Kind:** system-behaviour

### Communicating with people
- **HIG-augmented-reality-36** If instructional text is unavoidable, use friendly, conversational wording and avoid technical terms such as ARKit, world detection and tracking (for example "Try moving your phone more slowly" in place of an "excessive motion" message). **Why:** AR is an advanced concept that "may be intimidating to some people". **Kind:** usability
- **HIG-augmented-reality-37** In a 3D context prefer 3D hints, such as a rotation indicator around an object, and use text overlays only if people are not responding to contextual hints. **Why:** Apple says a 3D indicator is "more intuitive" than text instructions in a 2D overlay. **Kind:** usability
- **HIG-augmented-reality-38** Keep important text readable: show critical labels, annotations and instructions in screen space, and make any text in 3D space face people at one type size whatever its distance from the labelled object. **Why:** none stated beyond readability. **Kind:** usability
- **HIG-augmented-reality-39** If needed, offer a way to get more information, signalled by a visual indicator that fits the app and shows it can be tapped. **Why:** none stated. **Kind:** none

### Handling interruptions
- **HIG-augmented-reality-40** Consider the system coaching view to help people relocalise after an interruption. **Why:** ARKit cannot track position during an interruption, and guiding the device back to its earlier position and orientation makes new observations more useful. **Kind:** system-behaviour
- **HIG-augmented-reality-41** Consider hiding previously placed virtual objects during relocalisation and showing them again in their new positions. **Why:** It avoids "flickering or other unpleasant visual effects". **Kind:** aesthetic
- **HIG-augmented-reality-42** In apps with both AR and non-AR parts, minimise interruptions, for example by embedding a non-AR task (such as changing a sofa's upholstery) inside the AR experience. **Why:** People can do the task without leaving and re-entering AR. **Kind:** usability
- **HIG-augmented-reality-43** Let people cancel relocalisation, with a reset button or another way to restart. **Why:** If the device is not returned near its earlier position, relocalisation "continues indefinitely without success". **Kind:** system-behaviour
- **HIG-augmented-reality-44** Show a visual indicator when the front-facing camera loses track of a face for longer than the stated time, and keep any text instructions minimal. **Why:** none stated. **Kind:** none **Values:** more than about half a second

### Suggesting problem resolutions
- **HIG-augmented-reality-45** Let people reset the experience if it does not meet their expectations. **Why:** People should not be forced to wait for conditions to improve or to "struggle with object placement". **Kind:** usability
- **HIG-augmented-reality-46** When problems are reported, suggest fixes in plain, friendly language (more light, moving around, moving the phone more slowly, pointing at a more textured surface). **Why:** Environment analysis and surface detection can fail or run long because of low light, reflective or featureless surfaces, or too much camera motion. **Kind:** usability

### Icons and badges
- **HIG-augmented-reality-47** Use the AR glyph only in controls that start an ARKit-based experience; change nothing but its size and colour, and do not use it for other purposes or for non-ARKit AR. **Why:** none stated. **Kind:** business-policy
- **HIG-augmented-reality-48** Keep clear space around the AR glyph, with nothing intruding on or covering it. **Why:** none stated. **Kind:** business-policy **Values:** minimum clear space 10% of the glyph's height
- **HIG-augmented-reality-49** Use AR badges only to mark products or objects viewable in AR with ARKit; never alter them, recolour them, or use them for other purposes or non-ARKit AR. **Why:** none stated. **Kind:** business-policy
- **HIG-augmented-reality-50** Prefer the full AR badge, and use the glyph-only badge where space cannot fit it. **Why:** none stated (Apple notes both work well at default size). **Kind:** none
- **HIG-augmented-reality-51** Badge items only when the app mixes objects that can and cannot be viewed in AR. **Why:** If everything can be viewed in AR, badging "is redundant". **Kind:** usability
- **HIG-augmented-reality-52** Place the badge consistently in the same corner of each object's photo, large enough to see clearly but not covering important detail. **Why:** Apple says a badge "looks best" in one corner of the photo. **Kind:** aesthetic
- **HIG-augmented-reality-53** Keep clear space around the AR badge, with nothing intruding on or covering it. **Why:** none stated. **Kind:** business-policy **Values:** minimum clear space 10% of the badge's height

## CareKit (`carekit`)
Source: https://developer.apple.com/design/human-interface-guidelines/carekit

### Data and privacy
- **HIG-carekit-01** Protect people's privacy and safeguard the data the app collects and stores; get permission before reading data through iOS features, and protect data whether people entered it or it came from the device or system. **Why:** Apple says "Nothing is more important", because the data is extremely sensitive. **Kind:** privacy-trust
- **HIG-carekit-02** Provide a clearly stated privacy policy at a URL supplied during app submission. **Why:** People can then open the policy from the app's App Store page; it is required at submission. **Kind:** business-policy

### HealthKit integration
- **HIG-carekit-03** Request access to health data only when it is needed (weight data when people log weight, not straight after launch). **Why:** A request tied to the current context helps people "understand your app's intentions". **Kind:** privacy-trust **Evidence:** NG-16 agrees (ask in context)
- **HIG-carekit-04** Make the access request each time the app needs access. **Why:** People can change the permissions they have granted. **Kind:** system-behaviour
- **HIG-carekit-05** Add a few succinct sentences to the standard permission screen saying why the data is needed and how sharing benefits people, and do not build custom screens that copy that screen's behaviour or content. **Why:** People "expect to see the system-provided permission screen" for health data. **Kind:** expectation **Evidence:** NG-16 agrees (reason attached to the system request)
- **HIG-carekit-06** Manage health data sharing only through the system's privacy settings, with no extra in-app screens that affect the flow of health data. **Why:** People expect to manage health access globally in Settings > Privacy, and extra screens confuse them. **Kind:** expectation

### Motion data, Photos and ResearchKit
- **HIG-carekit-07** Read motion data only if it is useful for treatment and people give permission. **Why:** none stated beyond those two conditions. **Kind:** privacy-trust
- **HIG-carekit-08** Access the camera and photos only with permission, to let people share pictures with a care team. **Why:** Pictures are "a great way to communicate treatment progress". **Kind:** privacy-trust
- **HIG-carekit-09** Where appropriate, include ResearchKit surveys, tasks and charts, and use its informed consent module to ask permission to collect and share data. **Why:** none stated. **Kind:** none

### CareKit views
- **HIG-carekit-10** Use each view category for its intended purpose: tasks for prescribed actions and logging, charts for graphical data on progress, contact views for contact details and communication. **Why:** To ensure "a consistent experience". **Kind:** expectation

### Tasks
- **HIG-carekit-11** Give every task a title and a schedule; instructions and a group identifier are optional. **Why:** none stated (defined by CareKit). **Kind:** system-behaviour
- **HIG-carekit-12** Use the simple task style for a one-step task, and another style if more content must be shown. **Why:** The default simple view has only a header (title, subtitle, button) and no content stack; completion is shown by a filled button with a checkmark unless a custom image is supplied. **Kind:** system-behaviour
- **HIG-carekit-13** Use the instructions style when a simple task needs informative text, such as "Take on an empty stomach". **Why:** none stated. **Kind:** none
- **HIG-carekit-14** Use the log style to let people log events, such as a button to tap whenever they feel nauseated. **Why:** The log style can show a timestamp automatically for each logged event. **Kind:** system-behaviour
- **HIG-carekit-15** Use the checklist style to list the actions or steps of a multistep task, each with a description and a button to mark it done. **Why:** none stated. **Kind:** none
- **HIG-carekit-16** Use the grid style for a multistep task shown as a grid of buttons with succinct titles; use the checklist style if each step needs more description. **Why:** The grid is more compact, and it exposes its underlying collection view so custom interface elements can be shown. **Kind:** system-behaviour
- **HIG-carekit-17** Consider colour to reinforce the meaning of task items, for example one colour for medications and another for physical activities. **Why:** Colour helps people "understand information at a glance". **Kind:** usability
- **HIG-carekit-18** Never use colour as the only way to convey information. **Why:** none stated on this page. **Kind:** none **Evidence:** AX-05 agrees (colour never the only signal)
- **HIG-carekit-19** Describe tasks and steps accurately but simply: a medication's marketing name instead of its chemical description, and fewer words where context makes the meaning clear (no need to repeat "take"). **Why:** none stated. **Kind:** none **Evidence:** RT-09 agrees (concise copy)
- **HIG-carekit-20** Consider adding videos or images to multistep or complex tasks. **Why:** Showing how to do a task "can help people avoid mistakes". **Kind:** usability

### Charts
- **HIG-carekit-21** Consider highlighting narratives and trends that show progress, such as medication taken against pain level. **Why:** Apple says showing such data "can encourage better adherence to a care plan". **Kind:** usability
- **HIG-carekit-22** Label chart elements clearly and briefly without repetition (for example BPM once on the axis, not on every data point). **Why:** Long, detailed labels make a chart hard to read and understand. **Kind:** usability
- **HIG-carekit-23** Use distinct colours, generally not shades of one colour for different meanings, and make sure colours have sufficient contrast. **Why:** none stated. **Kind:** none **Evidence:** AX-01 narrower (Apple requires "sufficient contrast" but gives no ratio)
- **HIG-carekit-24** Consider a legend when the colours for different data types are not immediately clear. **Why:** A legend adds clarity. **Kind:** usability
- **HIG-carekit-25** State units of time clearly, in data labels, an axis label or elsewhere on the chart. **Why:** People need to know whether time-based data is in seconds, minutes, hours, days, weeks, months or years. **Kind:** usability
- **HIG-carekit-26** Group and organise large data sets. **Why:** Too much data makes a chart unreadable by shrinking data points and showing too much at once. **Kind:** usability
- **HIG-carekit-27** If values differ greatly in size, offset or restructure the data so that every point is readable. **Why:** Very small data points get lost in a chart that also has very large ones. **Kind:** usability

### Contact views
- **HIG-carekit-28** Consider colour to categorise care team members. **Why:** Colour helps people identify team members "at a glance". **Kind:** usability

### Notifications
- **HIG-carekit-29** Use notifications sparingly, and where possible combine several items into one notification. **Why:** Care plans vary and some people have long task lists; sparing use keeps people from feeling overwhelmed. **Kind:** usability
- **HIG-carekit-30** Consider a notification detail view, for example a list of pending tasks to mark complete. **Why:** It gives more information and lets people act at once without leaving their current context to open the app. **Kind:** usability

### Symbols and branding
- **HIG-carekit-31** Prefer the CareKit-provided symbols; the customisable grid-style task view is the exception. **Why:** Apple says most view styles "work best" with them. **Kind:** aesthetic
- **HIG-carekit-32** For custom items in a grid view, consider SF Symbols (for example a pill for medication tasks, a walking figure for exercise). **Why:** SF Symbols coordinate with CareKit's visual language and support custom symbols. **Kind:** aesthetic
- **HIG-carekit-33** Make any custom symbol relate closely to the app or to health and wellness; avoid purely decorative symbols and corporate logos. **Why:** none stated. **Kind:** none
- **HIG-carekit-34** Keep branding refined and unobtrusive, expressed through colour and communication style. **Why:** Apple says people using care apps "don't want to see advertising", and branding should not distract from the care plan. **Kind:** usability

## CarPlay (`carplay`)
Source: https://developer.apple.com/design/human-interface-guidelines/carplay

Only the guidance that governs the iPhone app's own behaviour is extracted; the rest of the page concerns the car display (see Skipped).

### iPhone interactions
- **HIG-carplay-01** Remove interactions with the app on iPhone while CarPlay is active, and have any setup that needs the iPhone done before the vehicle moves. **Why:** Interaction has to happen through the car's built-in controls and display. **Kind:** usability
- **HIG-carplay-02** Never block CarPlay use because the connected iPhone needs input; if a problem must be resolved on the iPhone, let people do it after the vehicle stops. **Why:** The iPhone may be inaccessible while driving, for example in a bag or the trunk. **Kind:** usability
- **HIG-carplay-03** Make the app's CarPlay features work without unlocking the iPhone. **Why:** Apple says "Most people use CarPlay while their iPhone is locked". **Kind:** usability

### Error handling
- **HIG-carplay-04** Report errors in CarPlay, not on the connected iPhone, and never tell people to pick up the iPhone to read or resolve an error. **Why:** none stated. **Kind:** none

## Game Center (`game-center`)
Source: https://developer.apple.com/design/human-interface-guidelines/game-center

### Accessing Game Center
- **HIG-game-center-01** At launch, check whether the player is signed in to Game Center on the system and, if not, initialise the player then. **Why:** Apple says this gives "the most seamless user experience" and maximises discovery, for example in the Top Played chart and friends' recommendations. **Kind:** usability

### Integrating the access point
- **HIG-game-center-02** Show the Game Center access point on menu screens, such as the main menu or settings, and not during active gameplay, splash screens, cinematic flows or tutorials before the main menu. **Why:** none stated. **Kind:** none
- **HIG-game-center-03** Keep controls away from the access point, which sits fixed in any one of the four screen corners; check both its states for overlap with important interface and adjust the layout. **Why:** The access point has a collapsed and an expanded version. **Kind:** system-behaviour
- **HIG-game-center-04** Consider pausing the game while the Game Overlay is shown (the overlay is what the access point opens on iOS and iPadOS). **Why:** Players can view their information "without feeling like the game is continuing without them". **Kind:** usability

### Using custom UI
- **HIG-game-center-05** In custom links to Game Center features, use the official artwork from Apple Design Resources unchanged in appearance, dimensions and visual effects. **Why:** none stated. **Kind:** business-policy
- **HIG-game-center-06** Use Game Center's terms in custom links: Game Center (not GameKit, GameCenter or game center), Game Center Profile (not Profile, Account or Player Info), Achievements (not Awards, Trophies or Medals), Leaderboards (not Rankings, Scores or Leaders), Challenges (not Competitions), Add Friends (not Add, Add Profiles or Include Friends); use the system translation of Game Center and localise Profile. **Why:** Correct terms "avoid confusing players". **Kind:** expectation

### Integrating achievements into your game
- **HIG-game-center-07** Map achievements to Game Center's achievement states. **Why:** It gives players a consistent experience and shows at a glance what kinds of achievement the game has; the system groups completed achievements under Completed and all others under Locked. **Kind:** expectation **Values:** four states: locked, in-progress, hidden, completed
- **HIG-game-center-08** Decide the display order before uploading achievements, for example following the commonest path through the game. **Why:** Achievements appear in the order they are uploaded. **Kind:** system-behaviour
- **HIG-game-center-09** Describe achievements succinctly, with title-style capitalisation for the title and sentence-style for the description. **Why:** The achievement card truncates text beyond its line limit. **Kind:** system-behaviour **Values:** title and description limited to two lines each **Evidence:** RT-09 agrees (concise copy)
- **HIG-game-center-10** Use progressive achievements to give players a sense of progress. **Why:** The system shows progress and encouraging messages to help motivate players to complete them. **Kind:** system-behaviour

### Creating achievement images
- **HIG-game-center-11** Design rich, high-quality achievement images and do not reuse one asset for several achievements. **Why:** Achievements are prominent in Game Center's interface, and Apple says good assets "catch the eye and encourage players to return"; a missing asset is replaced by a placeholder. **Kind:** aesthetic
- **HIG-game-center-12** Create achievement artwork at the specified size and format, with content kept centred. **Why:** The system applies a circular mask to the image. **Kind:** system-behaviour **Values:** iOS, iPadOS (also macOS, visionOS): PNG, TIF, or JPG; sRGB or P3; 72 DPI (minimum); image 512x512 pt (1024x1024 px @2x); mask diameter 512 pt (1024 px @2x)

### Leaderboards
- **HIG-game-center-13** Choose a leaderboard type: classic (best all-time score, always active, no end) or recurring (resets on an interval you set, such as daily or weekly). **Why:** Apple says recurring leaderboards "can increase engagement" by giving players more chances to lead. **Kind:** usability
- **HIG-game-center-14** Organise multiple leaderboards into sets, for example by difficulty, activity type or theme. **Why:** Sets make it easier for players to find the board they want. **Kind:** usability
- **HIG-game-center-15** Add a unique image for each leaderboard that reflects the gameplay being ranked, as a single image on iOS and iPadOS. **Why:** Artwork reinforces the game's look, and since leaderboards appear across the system Apple says compelling images help attract players. **Kind:** aesthetic **Values:** iOS, iPadOS (also macOS): JPEG, JPG, or PNG; sRGB or P3; 72 DPI (minimum); image 512x512 pt (1024x1024 px @2x); cropped area 512x312 pt (1024x624 px @2x)
- **HIG-game-center-16** Keep the primary content of leaderboard artwork comfortably inside the cropped area. **Why:** On iOS and iPadOS the system crops artwork for leaderboards that belong to a set. **Kind:** system-behaviour

### Challenges
- **HIG-game-center-17** Build challenges around short, skill-based activities with a clear measure of accomplishment that players can complete individually. **Why:** none stated beyond that challenges suit such activities. **Kind:** none **Values:** challenges that take 1-5 minutes to play
- **HIG-game-center-18** Do not base challenges on overall progress or personal best scores; track each player's most recent score after each attempt. **Why:** Cumulative measures "give regular players an unfair advantage", while a level playing field keeps the challenge motivating. **Kind:** usability
- **HIG-game-center-19** Make challenges easy to enter: deep-link to the exact mode or level where the challenge starts, and send first-time players through any needed onboarding first with interface that tells them the game then jumps to the challenge. **Why:** none stated (players arrive through invitation links, the Game Overlay or the Games app). **Kind:** none
- **HIG-game-center-20** Create high-quality challenge artwork to specification, keep primary content clear of where the title and description may sit, and supply localised versions if the image contains text. **Why:** The system shows the artwork in the Game Overlay, the Games app and invitation link previews. **Kind:** system-behaviour **Values:** JPEG, JPG, or PNG; sRGB or P3; 72 DPI (minimum); image 1920x1080 pt (3840x2160 px @2x); cropped area 1465x767 pt (2930x1534 px @2x)

### Multiplayer activities
- **HIG-game-center-21** Use party codes to invite players to multiplayer activities, and when you do, let players join late, leave early and return, show the current code in the game, and allow manual code entry. **Why:** none stated beyond "the best player experience". **Kind:** none **Values:** generated codes are alphanumeric and typically eight characters, such as "2MP4-9CMF"
- **HIG-game-center-22** Support multiplayer through in-game interface, using Game Center's default multiplayer interface or your own. **Why:** The Game Overlay helps players find others for a match "without leaving your game". **Kind:** usability
- **HIG-game-center-23** Provide engaging activity preview artwork to specification. **Why:** Players see the preview image across the system, in party codes, the Games app and in-game interface. **Kind:** system-behaviour **Values:** JPEG, JPG, or PNG; sRGB or P3; 72 DPI (minimum); image 1920x1080 pt (3840x2160 px @2x); cropped area 1465x767 pt (2930x1534 px @2x)

## HealthKit (`healthkit`)
Source: https://developer.apple.com/design/human-interface-guidelines/healthkit

### Overview
- **HIG-healthkit-01** Do not request access to health data if the app offers no health or fitness functionality. **Why:** none stated beyond the data being private. **Kind:** privacy-trust

### Privacy protection
- **HIG-healthkit-02** Request permission before accessing people's data, take all necessary steps to protect it, and afterwards show people clearly how you use it. **Why:** To "maintain people's trust". **Kind:** privacy-trust
- **HIG-healthkit-03** Provide a clearly stated privacy policy at a URL supplied during app submission. **Why:** People can open it from the app's App Store page; it is required at submission. **Kind:** business-policy
- **HIG-healthkit-04** Request access to health data only when it is needed (weight data when people log weight, not straight after launch). **Why:** A request tied to the current context helps people "understand your app's intentions". **Kind:** privacy-trust **Evidence:** NG-16 agrees (ask in context)
- **HIG-healthkit-05** Make the access request every time the app needs access. **Why:** People can change the permissions they grant. **Kind:** system-behaviour
- **HIG-healthkit-06** Add a few succinct sentences to the standard permission screen saying why the data is needed and how sharing benefits people, and do not build custom screens that copy that screen's behaviour or content. **Why:** People "expect to see the system-provided permission screen" for health data. **Kind:** expectation **Evidence:** NG-16 agrees (reason attached to the system request)
- **HIG-healthkit-07** Manage health data sharing only through the system's privacy settings, with no extra in-app screens that affect the flow of health data. **Why:** People expect to manage health access globally in Settings > Privacy, and extra screens confuse them. **Kind:** expectation

### Activity rings
- **HIG-healthkit-08** Use Activity rings only for Move, Exercise and Stand information; do not copy or modify them for other data, and never show Move, Exercise and Stand progress in another ring-like element. **Why:** The rings consistently stand for these three measures, and people know the element because the Activity app defines each ring's position and colour. **Kind:** expectation
- **HIG-healthkit-09** Show one person's progress per set of Activity rings and make clear whose it is, with a label, photo or avatar. **Why:** none stated. **Kind:** none
- **HIG-healthkit-10** Do not use Activity rings as ornament, in labels or in background graphics. **Why:** The rings convey information; they are not decoration. **Kind:** expectation
- **HIG-healthkit-11** Do not use Activity rings for branding, in the app icon or in marketing materials. **Why:** none stated (the rings are strictly for showing Activity progress in the app). **Kind:** business-policy
- **HIG-healthkit-12** Keep the rings' and background's appearance unchanged (no filters, colour changes or opacity changes); blend the surrounding interface with them, for example by enclosing them in a circle, and scale them so they do not look out of place. **Why:** For "a consistent user experience" the rings must look the same in every context. **Kind:** expectation
- **HIG-healthkit-13** Keep the required margin around the rings, let nothing crop, obstruct or encroach on it, and to show the rings in a circle adjust the enclosing view's corner radius instead of applying a circular mask. **Why:** none stated. **Kind:** business-policy **Values:** outer margin no less than the distance between rings
- **HIG-healthkit-14** Set other ring-like elements apart from Activity rings using padding, lines or labels, and colour and scale. **Why:** Mixed ring styles can make the interface "visually confusing". **Kind:** usability
- **HIG-healthkit-15** In Activity-related notifications give only app-specific information; do not repeat the system's Move, Exercise and Stand updates and never show an Activity ring element in a notification. **Why:** The system already delivers those progress updates. **Kind:** system-behaviour

### Apple Health icon
- **HIG-healthkit-16** Use only the Apple-provided Apple Health icon; do not create or imitate one. **Why:** none stated. **Kind:** business-policy
- **HIG-healthkit-17** Show the name Apple Health close to the icon. **Why:** It reminds people the icon stands for the Health app. **Kind:** usability
- **HIG-healthkit-18** Show the icon consistently with other health-related app icons, and no smaller than them. **Why:** none stated. **Kind:** business-policy
- **HIG-healthkit-19** Do not use the icon as a button; use it only to indicate compatibility with the Health app. **Why:** none stated. **Kind:** business-policy
- **HIG-healthkit-20** Do not alter the icon: no masking to change the corner radius or make it circular, and no borders, colour overlays, gradients, shadows or other effects. **Why:** none stated. **Kind:** business-policy
- **HIG-healthkit-21** Keep clear space around the icon and do not composite it onto another graphic. **Why:** none stated. **Kind:** business-policy **Values:** minimum clear space 1/10 of the icon's height
- **HIG-healthkit-22** Do not use the icon within text or in place of the terms Health, Apple Health or HealthKit. **Why:** none stated. **Kind:** business-policy
- **HIG-healthkit-23** Do not show Health app images or screenshots in the app or marketing materials. **Why:** They are copyrighted, like all Apple images. **Kind:** business-policy

### Editorial guidelines
- **HIG-healthkit-24** Refer to the Health app as Apple Health or the Apple Health app. **Why:** Using Apple Health "adds clarity". **Kind:** usability
- **HIG-healthkit-25** Do not use the term HealthKit with people; say the app works with, or uses data from, the Apple Health app. **Why:** HealthKit is a developer-facing name for the framework. **Kind:** usability
- **HIG-healthkit-26** Write Apple Health as two words with an uppercase A and uppercase H; use all capitals only to match an established all-capitals interface style. **Why:** none stated. **Kind:** business-policy
- **HIG-healthkit-27** Use the system-provided translation of Health. **Why:** It matches what people see on their device and avoids confusing them. **Kind:** expectation

## HomeKit (`homekit`)
Source: https://developer.apple.com/design/human-interface-guidelines/homekit

### Terminology and layout
- **HIG-homekit-01** Use the terminology and object model HomeKit defines (home, room, accessory, scene, automation, zone and so on). **Why:** It reinforces people's understanding and makes home automation "feel approachable". **Kind:** expectation
- **HIG-homekit-02** Refer to HomeKit's hierarchical model (homes, rooms, zones) when helping people set up or control accessories, even if the app's own interface is not organised that way. **Why:** People need to know where accessories are located to control them by voice through Siri and HomePod. **Kind:** usability
- **HIG-homekit-03** Make an accessory's HomeKit details, such as its room or zone, easy to find, for example in the accessory detail view and not in a hard-to-discover settings screen. **Why:** none stated. **Kind:** none
- **HIG-homekit-04** Allow for more than one home; even if the app does not support multiple homes, consider showing the relevant home in the accessory detail view. **Why:** One person might have multiple homes. **Kind:** usability
- **HIG-homekit-05** Do not present duplicate home settings or ask people to set up their home again; defer to the settings made in the Home app and present them in an intuitive way. **Why:** Duplicated setup confuses people. **Kind:** usability
- **HIG-homekit-06** Do not use the word "service" in the interface; use names that describe the service, such as garage door opener or ceiling fan light. **Why:** With Siri, people speak the service name, not the accessory name. **Kind:** expectation
- **HIG-homekit-07** Do not use the word "characteristic" in the interface; use terms that describe the attribute, such as speed or brightness. **Why:** none stated. **Kind:** none
- **HIG-homekit-08** Always say "scene" in the interface, not the API term "action set". **Why:** "Action set" is the API's name for what HomeKit's vocabulary calls a scene. **Kind:** expectation
- **HIG-homekit-09** Help people assign an accessory's category where needed; a switch wired to a fan or lamp takes the category of the accessory it controls. **Why:** none stated. **Kind:** none

### Setup
- **HIG-homekit-10** Use the system-provided setup flow. **Why:** It is familiar, and Apple says it "works more quickly than traditional setup flows" because naming, joining networks, pairing, assigning rooms and categories and choosing favourites take just a few steps; it also leaves you free to promote your accessory's own features. **Kind:** expectation
- **HIG-homekit-11** Write a purpose string that explains why the app is asking for access to Home data. **Why:** People need context for the permission request. **Kind:** privacy-trust **Evidence:** NG-16 agrees (reason attached to the permission request)
- **HIG-homekit-12** Do not require an account or personal information; rely on HomeKit for what you need, and if extra services such as cloud features need an account, make it optional and offer it after initial HomeKit setup. **Why:** none stated. **Kind:** none **Evidence:** FI-09 agrees (remove or defer fields people do not need)
- **HIG-homekit-13** Respect people's choice of HomeKit for setup and do not force setup of other platforms during the HomeKit flow. **Why:** A cross-platform setup "prevents people from using the accessory right away" and can confuse by presenting too many ways to control it. **Kind:** usability
- **HIG-homekit-14** Always start with the system setup flow and offer any custom experience afterwards, highlighting the accessory's unique features. **Why:** The custom experience should come once the accessory's basic functionality is available. **Kind:** usability

### Help people choose useful names
- **HIG-homekit-15** Suggest service names that suit the accessory, recommend alternatives when someone picks a name that works poorly with Siri, and never suggest company names or model numbers. **Why:** Names should be ones you know work well for voice control for most people. **Kind:** usability
- **HIG-homekit-16** If the app lets people rename services, check new names against HomeKit's naming rules, and when a name breaks a rule explain briefly and suggest alternatives. **Why:** The system setup flow checks only the original names. **Kind:** system-behaviour **Values:** only alphanumeric, space and apostrophe characters; start and end with an alphabetic or numeric character; no emojis
- **HIG-homekit-17** Help people avoid service names that contain location information, for example by removing the room or zone from the name after setup and encouraging assignment of the accessory to that room or zone. **Why:** A room name inside a service name "can lead to unpredictable results" with voice control. **Kind:** system-behaviour

### Siri interactions
- **HIG-homekit-18** Right after setup, consider showing a few example Siri phrases that use the service name the person chose, and encourage them to try them. **Why:** The examples demonstrate controlling the accessory with Siri. **Kind:** usability
- **HIG-homekit-19** After setup, teach more complex Siri commands at useful places in the app, such as a scene detail view. **Why:** Apple says people "might not be aware" of the range of natural-language phrases available. **Kind:** usability
- **HIG-homekit-20** Recommend zones and service groups where they make sense for the accessory, and help people set them up. **Why:** People may benefit from context-specific commands, such as turning off all the upstairs lights. **Kind:** usability
- **HIG-homekit-21** Offer shortcuts only for accessory-specific functions HomeKit does not support, such as ordering replacement filters. **Why:** HomeKit already handles ordinary language with no configuration, and duplicate shortcuts confuse people. **Kind:** usability
- **HIG-homekit-22** If the app supports both HomeKit and shortcuts, make the difference clear, and never encourage a shortcut for a scene or action HomeKit already supports. **Why:** People "can get confused" when offered several methods of voice control. **Kind:** usability

### Custom functionality
- **HIG-homekit-23** Be clear about what people can do in your app and when they would use the Home app, for example by building a scene with your accessory's actions and then pointing people to the Home app to add other accessories. **Why:** none stated. **Kind:** none
- **HIG-homekit-24** Defer to HomeKit when your database differs from HomeKit's: reflect changes made in the Home app or other HomeKit apps automatically, and if people must resolve a conflict show it visually (for example both names side by side). **Why:** Automatic syncing gives a seamless experience, and a visual presentation gives people "a clear picture of the choice". **Kind:** usability
- **HIG-homekit-25** Ask permission, or get a clear indication of intent, before writing to the HomeKit database, and never overwrite its settings without explicit direction. **Why:** You do not want to surprise people by changing something in the Home app. **Kind:** privacy-trust

### Cameras
- **HIG-homekit-26** Do not cover parts of a camera's image with other content; supplementary features such as an activity alert are acceptable. **Why:** none stated. **Kind:** none
- **HIG-homekit-27** Show a microphone button only if the camera supports two-way audio. **Why:** A button that does nothing wastes display space and "risks confusing people". **Kind:** usability

### Using HomeKit icons
- **HIG-homekit-28** Use the HomeKit icon in setup or instructional communications about HomeKit, and the Apple Home app icon when referring to that app or in a button that opens its App Store page. **Why:** none stated. **Kind:** business-policy
- **HIG-homekit-29** Use only Apple-provided icons; do not create or imitate HomeKit or Home app icons. **Why:** none stated. **Kind:** business-policy
- **HIG-homekit-30** Use the black HomeKit icon on white or light backgrounds when other technology icons are black, the white icon on black or dark backgrounds when the others are white, and a custom colour only when the others share it. **Why:** none stated. **Kind:** business-policy
- **HIG-homekit-31** Position the HomeKit icon consistently with other technology icons, inside a shape if they are. **Why:** none stated. **Kind:** business-policy
- **HIG-homekit-32** Use the HomeKit icon and name noninteractively, not in custom buttons or interactive elements. **Why:** none stated. **Kind:** business-policy
- **HIG-homekit-33** Do not use the HomeKit icon within text or in place of the word HomeKit. **Why:** none stated. **Kind:** business-policy
- **HIG-homekit-34** Show the name HomeKit below or beside the icon only if other technologies are shown that way, in the font used in the rest of the layout. **Why:** none stated. **Kind:** business-policy

### Referring to HomeKit
- **HIG-homekit-35** Make references to HomeKit or Apple Home less prominent than your app name or main identity. **Why:** none stated. **Kind:** business-policy
- **HIG-homekit-36** Follow Apple's trademark guidelines: no Apple trademarks in the app name or images; product names exactly as on the Apple Trademark List, singular and never possessive; no translation of Apple trademarks; no category descriptors (iPad, not tablet); no suggestion of Apple sponsorship, partnership or endorsement; correct credit lines wherever legal information appears; Apple devices and operating systems mentioned only in technical specifications or compatibility descriptions. **Why:** Trademark requirement. **Kind:** business-policy
- **HIG-homekit-37** Write HomeKit as one word with an uppercase H and K, and Apple Home as two words with an uppercase A and H; all capitals only when the layout uses all capitals throughout. **Why:** none stated. **Kind:** business-policy
- **HIG-homekit-38** Do not use HomeKit as a descriptor; use terms such as works with, use, supports or compatible. **Why:** none stated. **Kind:** business-policy
- **HIG-homekit-39** Do not suggest that HomeKit itself performs an action or function. **Why:** none stated. **Kind:** business-policy
- **HIG-homekit-40** You may put the name Apple in front of HomeKit. **Why:** none stated. **Kind:** business-policy
- **HIG-homekit-41** You may use the name HomeKit in setup, configuration and instructions. **Why:** none stated. **Kind:** business-policy
- **HIG-homekit-42** Use the name Apple Home when referring to the app: the full name at first mention in body copy, and "the Home app" afterwards. **Why:** none stated. **Kind:** business-policy

## Cross-check against the evidence base

### Conflicts and tensions
- **HIG-apple-pay-60 vs TT-03.** Apple's minimum Apple Pay button height is 30pt (30px @1x, 60px @2x), below the 44 pt default recorded in TT-03 (and well under the sizes in TT-01). The Apple Pay page covers apps and web on several platforms and gives no reason or data for the 30pt figure; it is a minimum, not a recommended size.
- **HIG-augmented-reality-23 vs AX-10.** Apple suggests a two-finger rotation gesture for spinning AR objects and, on this page, names no single-pointer alternative. AX-10 calls for a single-tap alternative to every multi-finger gesture. Apple's separate advice to consider indirect screen-space controls (HIG-augmented-reality-09, -22) is not framed as an accessibility alternative.
- **HIG-apple-in-app-purchase-23 vs FI-10.** Apple states that a long sign-up process "may lower your subscription conversion rate". This is the length-reduces-conversion claim that FI-10 grades D as a general law. Apple hedges with "may" and cites no data; the guideline itself (ask only for what is necessary, defer the rest) agrees with FI-09.
- **HIG-app-clips-07 vs NG-03.** Apple says App Clips do not need tab bars, complex navigation or settings. This is a scoped exception to the persistent tab bar convention in NG-03, not a contradiction: it applies to single-task App Clips.

### Sharpens an existing entry
- **HIG-apple-pay-32 sharpens PF-08.** Apple tells developers not to add spinners or progress indicators alongside the payment sheet's own, because duplicates "can create confusion about the state of the transaction". PF-08 says to show progress during waits; Apple adds that there should be one source of progress. No data cited.
- **HIG-apple-pay-35, -37 sharpen FI-07.** Apple names three validation moments for the payment sheet (when it appears, when certain field values change, after authentication) and asks for validation as early as the available data allows, since before authorisation only the card type and a redacted shipping address are visible. FI-07 says to validate after a field is left and again on submit; Apple's model is consistent with that but is fixed by a privacy constraint, not by usability evidence.
- **HIG-apple-pay-38 sharpens FI-08.** Beyond stating format rules, Apple asks for tolerant parsing: drop the surplus digits of a Zip+4 code, and accept phone numbers with or without dashes and country code, without raising an error. FI-08 covers stating formats up front and specific error text; it could note that accepting several formats removes the error entirely. No data cited.
- **HIG-apple-pay-40, -36, -14 agree with FI-08.** Apple wants error text that names the field and what is expected ("Zip code doesn't match city", not "Address is invalid"), attached to the flagged field, and automatic navigation to the field at fault.
- **HIG-app-clips-18, -19, -20 extend NG-15.** NG-15 covers a blocking app-install interstitial on mobile web. Apple applies the same direction inside App Clips: rely on the system card and banner, recommend the full app only after task completion or at a natural pause, never repeatedly, never mid-task and not by push notification. No data cited.
- **HIG-healthkit-04, -06 and HIG-carekit-03, -05 and HIG-homekit-11 agree with NG-16.** Apple asks for the permission request at the moment of need and for a few sentences of reason and benefit on the system permission screen. Apple adds a point NG-16 does not have: do not build custom screens that replicate the system permission screen, because people expect the system one. NG-16's design implication mentions a preceding in-app screen for Android only, so there is no conflict.
- **HIG-app-clips-12, -13, HIG-apple-pay-18, -19, -22, HIG-homekit-12 agree with FI-09, FI-11, FI-17.** Apple's reasons are that entering payment details is "a long and error-prone task", that account creation "takes time and effort", and that stored Apple Pay data reduces corrections. Apple also places account creation after the purchase (on the order confirmation page) with fields prefilled from checkout.
- **HIG-augmented-reality-25 agrees with TT-05.** Apple says to treat a gesture near a small, thin or distant virtual object as aimed at that object, which is hit-area enlargement beyond the visible bounds. No size is given.
- **HIG-augmented-reality-09 agrees with TT-11.** Apple says to place persistent AR controls so people do not have to change how they hold the device. No reach data cited.
- **HIG-carekit-18 agrees with AX-05.** Apple states the colour-not-alone rule with no reason on this page.
- **HIG-apple-pay-54 to -56 and HIG-carekit-23 vs AX-01.** Apple asks for "sufficient contrast" for button styles and chart colours but gives no ratio on these pages.
- **HIG-apple-pay-57 and HIG-apple-in-app-purchase-15 vs NG-12.** Apple asks that the Apple Pay button and the refund-request button be reachable without scrolling. This fits NG-12's supported finding (attention is weighted to the top) and does not rely on the "users don't scroll" myth, but Apple gives no data.

### Specific values Apple adds
- **Error message length (FI-08):** aim for 128 characters or fewer for Apple Pay payment-sheet error messages, to avoid truncation (HIG-apple-pay-40).
- **Touch target (TT-03):** Apple Pay button minimum 100pt wide by 30pt high; Book with Apple Pay minimum 140pt wide by 30pt high; margins 1/10 of button height (HIG-apple-pay-60).
- **Copy length (RT-09, RT-10):** App Clip card title no more than 30 characters and subtitle no more than 56 characters (HIG-app-clips-30); Game Center achievement title and description two lines each before truncation (HIG-game-center-09).
- **Frame rate (PF-03):** AR scenes updated 60 times per second so objects do not jump or flicker (HIG-augmented-reality-04).
- **Timing thresholds (PF-01 family):** wait up to one second before removing virtual objects when a detected image disappears (HIG-augmented-reality-33); indicate loss of face tracking after more than about half a second (HIG-augmented-reality-44). Apple gives no source for either figure.
- **Notification window:** App Clips may schedule and receive notifications for up to 8 hours after launch without extra permission (HIG-app-clips-21). No existing entry covers this.
- **Scanning geometry (no existing entry):** App Clip Code distance-to-size ratio no more than 20:1, ideally 10:1; printed minimum diameter 3/4 inch (1.9 cm); digital minimum 256×256 px; code width no more than one-sixth of a cylinder's circumference (HIG-app-clips-38, -43, -44).
- **Preset amounts (no existing entry):** example donation presets of $25, $50, $100 plus an Other Amount option (HIG-apple-pay-49).
- **Session length (no existing entry):** Game Center challenges of 1-5 minutes (HIG-game-center-17).

### Empirical claims about people for which Apple cites no data
Apple cites no data, study or source for any of the following.
- A long sign-up process may lower subscription conversion (HIG-apple-in-app-purchase-23).
- People may be more inclined to pay after they have enjoyed the app and found its value (HIG-apple-in-app-purchase-02); limited free access encourages engaged people to sign up (HIG-apple-in-app-purchase-19).
- People appreciate flexibility in subscription choices (HIG-apple-in-app-purchase-18) and appreciate seeing the renewal date without searching (HIG-apple-in-app-purchase-36).
- App and account settings are common places where people look for a way to subscribe (HIG-apple-in-app-purchase-27).
- Subscribers feel discouraged or prevented from cancelling when the manage action is deep or hard to recognise (HIG-apple-in-app-purchase-39).
- Entering payment information can be long and error-prone (HIG-app-clips-12); creating an account is complex and takes time and effort (HIG-app-clips-13).
- App Clip Codes are immediately recognisable and people trust them as fast and secure (HIG-app-clips-32); apps remain the best way to keep people engaged over time (HIG-app-clips-18).
- If Apple Pay is available, people want to use it (HIG-apple-pay-10).
- Opening new windows during web checkout confuses people and may make them think they are on another site (HIG-apple-pay-09); extraneous payment-sheet information confuses people or raises privacy concerns (HIG-apple-pay-22); additional spinners confuse people about transaction state (HIG-apple-pay-32); the business name on the Pay line reassures people (HIG-apple-pay-28).
- Predefined donation amounts reduce steps (HIG-apple-pay-49).
- Direct manipulation of AR objects is more immersive and intuitive than indirect controls (HIG-augmented-reality-22); 3D hints are more intuitive than 2D text overlays (HIG-augmented-reality-37); AR may intimidate some people (HIG-augmented-reality-36); holding a device at one distance or angle for long is fatiguing (HIG-augmented-reality-11); screen-space content is typically easy to find (HIG-augmented-reality-08).
- On iPhone, Always On changes are especially distracting because the phone lies face up and motion is visible in peripheral view (HIG-always-on-04); stopping motion instantly makes people think something went wrong (HIG-always-on-05); people appreciate glanceable flight and ride-arrival updates (HIG-always-on-02).
- Showing progress data can encourage better adherence to a care plan (HIG-carekit-21); visual demonstrations help people avoid mistakes (HIG-carekit-20); people using care apps do not want to see advertising (HIG-carekit-34); sparing notifications keep people from feeling overwhelmed (HIG-carekit-29).
- People expect the system-provided health permission screen and expect to manage health access in Settings (HIG-healthkit-06, -07; HIG-carekit-05, -06).
- Most people use CarPlay while their iPhone is locked (HIG-carplay-03).
- Recurring leaderboards can increase engagement (HIG-game-center-13); cumulative or personal-best challenges give regular players an unfair advantage (HIG-game-center-18); high-quality achievement images encourage players to return (HIG-game-center-11); pausing avoids players feeling the game continues without them (HIG-game-center-04).
- The HomeKit setup flow works more quickly than traditional setup flows (HIG-homekit-10); people might not be aware of the range of Siri phrases (HIG-homekit-19); several voice-control methods confuse people (HIG-homekit-22); a cross-platform setup causes confusion (HIG-homekit-13).
- People expect a streamed show to keep playing when the app is backgrounded or the device locks, and do not want other content mirrored without choosing it (HIG-airplay-06, -07).

## Skipped
- `carplay`: everything except "iPhone interactions" and "Error handling" (Audio, Layout, Color, Icons and images, including display sizes and CarPlay icon sizes) is guidance for the car's display, not a phone or tablet screen. CarPlay is not supported on iPadOS.
- `always-on`: Apple Watch behaviour and examples (wrist-down dimming, workout pace and heart rate) omitted; the five best practices are written for both devices and are kept. Not supported on iPadOS.
- `apple-in-app-purchase`: the tvOS guideline in "Making signup effortless" (sign up or authenticate using another device) and the whole watchOS subsection of "Platform considerations" (sign-up screen content, modal sheet, comparing options on a small screen).
- `game-center`: tvOS and visionOS dashboard behaviour, visionOS access point locations, tvOS achievement and leaderboard image specifications and focus-effect cropping, the tvOS dashboard image, and the watchOS note.
- `augmented-reality`: the visionOS subsection of "Platform considerations".
- `apple-pay`: nothing skipped; the page states no additional platform considerations. Its web guidance is kept because it applies to mobile web. The payment-button type names in the "Button types" table and five rows of the minimum-size table are images or blank cells in the extracted text, so those names and values are not recorded.
- `airplay`, `app-clips`, `carekit`, `healthkit`, `homekit`: nothing skipped (resource lists, video links and change logs carry no guidance).
