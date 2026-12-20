# Notifications and interruptions: evidence base

Scope: push and local notifications, badges and the permission to send them on phones (iOS, Android; mobile web where it behaves the same), and what the research says about their cost to attention and wellbeing. The interruption literature is dominated by small Android field studies (the only platform that lets researchers log notifications), self-reported outcomes, and vendor benchmark reports that do not publish their method in full; each entry says which kind of evidence it rests on. Permission-request wording in general is covered by NG-16 and is cross-referenced rather than repeated. Grades: A = replicated controlled studies, B = one peer-reviewed controlled study or large systematic study with published method, C = guideline/standard/expert consensus without public data, D = folklore, F = contradicted by evidence. Compiled December 2026.

## NT-01: Treat every notification as an interruption with an attention cost, and send fewer of them
- **Claim:** In controlled field studies, people report more inattention and distraction, and less productivity, when notification alerts are on than when they are off or reduced. The direction is consistent across studies, but the outcomes are almost all self-reported, participants knew which condition they were in, and removing notifications entirely did not reduce inattention in the one randomised trial.
- **Grade:** B. Three independent controlled field studies agree in direction, but all rely on self-report with unblinded participants, and one of them (Fitz et al.) found no attention benefit from removing notifications altogether, so this is not graded as replicated.
- **Sources:**
  - Kushlev, K., Proulx, J., & Dunn, E. W. (2016). "Silence Your Phones": Smartphone notifications increase inattention and hyperactivity symptoms. CHI 2016, pp. 1011-1020. DOI 10.1145/2858036.2858359. https://www.interruptions.net/literature/Kushlev-CHI16.pdf
  - Pielot, M., & Rello, L. (2017). Productive, anxious, lonely: 24 hours without push notifications. MobileHCI 2017. DOI 10.1145/3098279.3098526. https://arxiv.org/abs/1612.02314
  - Fitz, N., Kushlev, K., Jagannathan, R., Lewis, T., Paliwal, D., & Ariely, D. (2019). Batching smartphone notifications can improve well-being. Computers in Human Behavior 101, 84-94. DOI 10.1016/j.chb.2019.07.016
  - Mark, G., Gudith, D., & Klocke, U. (2008). The cost of interrupted work: more speed and stress. CHI 2008. https://www.ics.uci.edu/~gmark/chi08-mark.pdf
  - Stothart, C., Mitchum, A., & Yehnert, C. (2015). The attentional cost of receiving a cell phone notification. Journal of Experimental Psychology: Human Perception and Performance 41(4), 893-897. DOI 10.1037/xhp0000100 (not opened; see Verification)
- **What the source actually found:**
  - Kushlev et al.: 221 undergraduates at the University of British Columbia (mean age 19.89, 73.76% female; the abstract says "general population", the method section says the university's general participant pool). Within-subjects, one week with alerts on and the phone within reach, one week with alerts off and the phone away. Inattention 2.38 vs 2.27 (t(189) = 3.02, p = .003, d = .44); hyperactivity 2.11 vs 2.01 (d = .45). The raw differences are about a tenth of a scale point. The authors note participants were aware of the two conditions and may have reported what they expected to feel.
  - Pielot & Rello: 30 volunteers (14 female, 16 male, ages 19-56) disabled notifications on all devices for 24 hours, compared with a baseline day. Lower agreement with "I felt distracted" (p = .020, effect size -0.32, "low practical significance"); higher "I felt productive" (p = .011, d = 0.333).
  - Fitz et al.: randomised, see NT-02. Batching three times a day lowered inattention (d = -0.65) and raised concentration (d = 0.54) against control; receiving no notifications at all did not reduce inattention or improve concentration. There was no omnibus effect on the single-item "distraction" measure (p > .25).
  - Mark et al. (lab, desktop): 48 participants (81% German university students) answered emails while a "supervisor" interrupted them by phone or instant message every two minutes. Interrupted tasks were completed faster with no difference in quality, at the price of higher reported stress, frustration, time pressure and effort.
- **Boundary conditions:** Outcomes are self-reported symptoms and moods over days, not measured task performance on phones. Samples are students, volunteers or crowd workers. Mark et al. is desktop office work. The size of the effect per notification is unknown.
- **Design implication:** Default to sending a notification only when the person would choose to be interrupted for it. For each notification type, write down why it cannot wait for the next time the user opens the app; if there is no answer, do not send it (or send it as Passive / low importance, NT-07). Do not claim that a specific number of notifications causes a specific performance loss.
- **Verification:** Kushlev et al.: full text (PDF converted to text), method and main effects read. Pielot & Rello: full text (arXiv). Fitz et al.: full text (author-hosted PDF). Mark et al. 2008: full text. Stothart et al.: primary not accessible (publisher and PubMed pages blocked); only an Association for Psychological Science news summary was read, which reports 166 students, the SART task, and "three times the probability of making a mistake". A search-engine snippet gave 212 participants. These figures are not used in this entry.
- **Apple HIG:** Apple frames notifications as something people "like" but "do not always want to be interrupted" by, and builds Focus and scheduled delivery around that (HIG-managing-notifications-02). It cites no data.
- **Material:** Android asks for notifications only for "brief, timely and relevant information" and to know why each one is sent (MDA-notifications-01). No study cited.

## NT-02: Deliver non-urgent notifications in a few predictable batches, not one by one as they arrive
- **Claim:** In a randomised field trial, delivering notifications in three predictable batches a day improved reported attention, productivity, mood, stress and sense of control compared with normal delivery. Hourly batching did not differ from normal delivery.
- **Grade:** B. One randomised controlled field experiment, read in full.
- **Sources:** Fitz, N., et al. (2019). Batching smartphone notifications can improve well-being. Computers in Human Behavior 101, 84-94. DOI 10.1016/j.chb.2019.07.016. Author-hosted PDF: https://static1.squarespace.com/static/57a40c19414fb54f51f8095f/t/614a55faa7b89e25f4e48ad1/1632261627146/2019+Fitz+Batching.pdf
- **What the source actually found:** 237 Android users in India recruited via Mechanical Turk (mean age 30.3, 19% female, 85% employed), plus 108 (31%) who did not complete and were excluded; completion did not differ by condition (p = .67). One baseline week, then two weeks randomised to: notifications as usual; batched every hour on the hour; batched three times a day at 9am, 3pm and 9pm; or none. A custom app controlled lock-screen delivery; any app could still be opened to see its messages. Daily diary surveys after 7pm. Against control, the three-times-a-day group unlocked their phones fewer times (d = -0.60), felt more control over the phone (d = 0.58), lower inattention (d = -0.65), higher concentration (d = 0.54), marginally better mood (d = 0.49), less negative affect (d = -0.49), a stress difference of d = 0.56 (lower stress, per the abstract and discussion; see Boundary conditions) and higher end-of-day productivity (d = 0.57), but also more feeling of missing notifications (d = 0.68). "The hourly batching condition did not differ from the control". Tests were not adjusted for multiple comparisons. The paper also found that people want about half the notifications they think they receive, and underestimate how many they actually receive.
- **Boundary conditions:** One country, a mostly male crowd-worker sample, two weeks, Android only. The batching was blanket and paternalistic (participants could not change it), which the authors suggest may have raised anxiety. The paper's text has sign slips: the abstract says the batched group reported "lower productivity" and the results text says "greater stress (d = 0.56)", while the figures, discussion and the rest of the abstract describe higher productivity and lower stress; this entry follows the discussion.
- **Design implication:** For informational and promotional notifications, offer (or default to) a digest delivered at a few fixed, predictable times a day, roughly two to three, rather than immediate delivery. Do not assume an hourly digest helps. Keep real-time delivery for time-sensitive items (NT-07) and let people choose the schedule.
- **Verification:** Full text read (author-hosted PDF converted to text): abstract, method, results, discussion and limitations.
- **Apple HIG:** iOS already offers this through Scheduled Summary; Apple tells apps to design for people receiving alerts in a scheduled summary (HIG-managing-notifications-02) and says Passive and Active alerts do not override it (HIG-managing-notifications-06, HIG-managing-notifications-07). Apple gives no data; this entry supplies some.
- **Material:** Android's guidance groups several notifications under a summarising parent (MDA-notifications-27), which reduces alert count but is not timed batching. No Material ID found on scheduled delivery.

## NT-03: Do not equate "no notifications" with wellbeing; removing them altogether raises anxiety and fear of missing out
- **Claim:** Turning all notifications off removes the feeling of interruption but brings new costs: worry about missing information, feeling less responsive, feeling less connected and, in one trial, higher anxiety. Reduced or batched delivery came out better than none.
- **Grade:** B. One randomised field trial and one within-subjects field study, both read in full, agree.
- **Sources:**
  - Fitz, N., et al. (2019), as NT-02.
  - Pielot, M., & Rello, L. (2017), as NT-01.
- **What the source actually found:**
  - Fitz et al.: the no-notification group felt less interrupted (d = -0.74) but showed no gain in control, inattention or concentration, and had more phone-related fear of missing out (d = 0.59), more feeling of missing important notifications (d = 0.53) and more anxiety (d = 0.56) than controls. The authors' heading: "Never receiving notifications backfires."
  - Pielot & Rello: without notifications, participants agreed less that they were "as responsive as usual" (p = .001, effect size -0.542), worried more about missing notifications (p = .001, 0.421), felt less connected with their social group (p = .002, -0.342) and reported checking the phone more for missed notifications (p = .031). Stress did not rise systematically. Three people approached for recruitment declined because work expected constant availability.
- **Boundary conditions:** Small or single-country samples; one day (Pielot) or two weeks (Fitz). Social expectations of responsiveness differ by culture and job.
- **Design implication:** In "focus", "digital wellbeing" or quiet features, reduce and defer rather than block everything: let messages from chosen people and genuinely time-sensitive items through, and tell people what was held back and when it will arrive. Never silently drop notifications.
- **Verification:** Both full text, results sections read.
- **Apple HIG:** Focus lets people choose which contacts and apps break through (HIG-managing-notifications-02), which matches this finding. No data cited.

## NT-04: Time deferrable notifications for natural breaks: the end of a phone session, between tasks, not mid-task
- **Claim:** Notifications delivered at the end of an episode of phone use are attended to faster and ignored less than those sent at random times, and notifications are perceived as most disruptive when they arrive in the middle of, or near the end of, a task. A large production deployment of breakpoint-based scheduling reported higher click rates. Users did not rate the timing as more appropriate, so the benefit is in response, not in perceived intrusion.
- **Grade:** B. One controlled field experiment and one in-situ study read in full, plus a large deployment read as abstract only.
- **Sources:**
  - Fischer, J. E., Greenhalgh, C., & Benford, S. (2011). Investigating episodes of mobile phone activity as indicators of opportune moments to deliver notifications. MobileHCI 2011. DOI 10.1145/2037373.2037402. https://interruptions.net/literature/Fischer-MobileHCI11.pdf
  - Mehrotra, A., Pejovic, V., Vermeulen, J., Hendley, R., & Musolesi, M. (2016). My phone and me: understanding people's receptivity to mobile notifications. CHI 2016, pp. 1021-1032. DOI 10.1145/2858036.2858566. https://discovery.ucl.ac.uk/1502364/1/CHI16.pdf
  - Okoshi, T., Tsubouchi, K., & Tokuda, H. (2019). Real-world product deployment of adaptive push notification scheduling on smartphones. KDD 2019, pp. 2792-2800. DOI 10.1145/3292500.3330732
  - Pielot, M., Vradi, A., & Park, S. (2018). Dismissed! A detailed exploration of how mobile phone users handle push notifications. MobileHCI 2018. DOI 10.1145/3229434.3229445. https://www.interruptions.net/literature/Pielot-MobileHCI18.pdf
- **What the source actually found:**
  - Fischer et al.: 20 participants (10 male, 10 female, ages 21-48), two weeks, within-subjects. About six notifications a day between 9am and 9pm, sent either at pseudo-random times or just after the user finished a call or received an SMS. 2,002 notifications, 1,380 tasks completed (68.9%). Acceptance time was significantly shorter at opportune times and participants were significantly more likely not to respond at random times. Self-reported appropriateness of timing did not differ (p = .068) and timing did not change perceived burden.
  - Mehrotra et al.: 20 Android users, 10,372 notifications, 474 experience-sampling responses. Perceived disruption rose with task complexity, and notifications were "most disruptive if they arrive when the user is in the middle of or finishing a task, and least disruptive if the user is idle or starting a new task".
  - Pielot et al. 2018: 20-35% of notifications arrived while the phone was already unlocked, and 21-23% of message notifications while the phone was in use; the authors suggest holding a notification until a breakpoint such as closing the current app.
  - Okoshi et al. (abstract only): breakpoint-based scheduling deployed in the Yahoo! JAPAN Android app, evaluated with 382,518 users over 28 days; click rate increased by up to 60.7%.
- **Boundary conditions:** Fischer used 2011 Android phones and calls/SMS as the only breakpoint signal. Okoshi's design and baselines could not be checked. Faster response is not the same as less annoyance.
- **Design implication:** For anything that can wait, prefer delivery when the user is between activities: on app close, after a session ends, or at the next app open as an in-app message. Do not post a heads-up banner over a task the user is in the middle of (for example during checkout, typing or a call). When your own app is in the foreground, update the view or badge instead of posting a notification (see Apple HIG below).
- **Verification:** Fischer et al.: full text. Mehrotra et al. 2016: full text. Pielot et al. 2018: full text. Okoshi et al.: abstract only, via the Semantic Scholar record (ACM page returned 403; no open PDF).
- **Apple HIG:** When the app is in the foreground, Apple asks for discoverable, non-distracting updates such as a badge increment or inserting new data quietly (HIG-notifications-08). Apple's Focus and interruption levels move timing decisions to the system (HIG-managing-notifications-05). No data cited.

## NT-05: Make every notification worth opening: content and sender decide whether it is acted on
- **Claim:** People decide what to do with a notification mainly on whether its sender and content are important, urgent or useful. Outside personal messaging, most notifications are never opened: in a large Android log study, only about 15-27% of email, social and other app notifications led to the app being opened.
- **Grade:** B. Two peer-reviewed field studies read in full, one of them large (278 users, 794,525 notifications).
- **Sources:**
  - Pielot, M., Vradi, A., & Park, S. (2018), as NT-04.
  - Mehrotra, A., et al. (2016), as NT-04.
  - Mehrotra, A., Musolesi, M., Hendley, R., & Pejovic, V. (2015). Designing content-driven intelligent notification mechanisms for mobile applications. UbiComp 2015, pp. 813-824. DOI 10.1145/2750858.2807544
- **What the source actually found:**
  - Pielot et al. 2018: 278 Android users in Spain (sample matched to Spanish smartphone users by age and gender), about four weeks in April-July 2016. Conversion (notification followed by opening the app): messaging 63.67%, group messaging 65.81%, email 15.47%, social 26.55%, other ("non-social") apps 16.19%.
  - Mehrotra et al. 2016: reasons given for clicking centred on the sender or content being important, urgent or useful; "users avoid attending to notifications that do not contain important, urgent or useful content." Likelihood of accepting a notification fell as perceived disruption rose (logistic model significant, R² = 0.1434), but disruptive notifications were still accepted when they contained useful information.
  - Mehrotra et al. 2015 (abstract only): about 70,000 notifications from 35 users; content and sender were used to predict when a notification would be accepted.
- **Boundary conditions:** Spanish and UK Android users, 2015-2016. "Conversion" counts only opening the app, so a notification read in full in the shade counts as not converted.
- **Design implication:** Put the specific, useful fact in the notification itself (who, what, how much, when) so it can be judged at a glance. Track open rate per notification type and stop sending types whose conversion stays near the 15% floor seen for non-messaging apps unless they are read-in-place by design.
- **Verification:** Pielot et al. 2018: full text. Mehrotra et al. 2016: full text. Mehrotra et al. 2015: abstract only (Semantic Scholar record; no open PDF; a core.ac.uk copy returned 403).
- **Apple HIG:** Keep notifications "concise and informative" (HIG-notifications-04) and use the title for useful information such as a headline or event name (HIG-notifications-12). No data cited.
- **Material:** Header for a brief headline or source, content text to preview (MDA-notifications-03). No data cited.

## NT-06: Let people act from the notification, and open the exact related content when tapped
- **Claim:** Both platforms ask for notification actions that do the common task in place and for a tap to land on the content the notification is about. In one field log, most notifications viewed in the shade were never followed into the app, which is consistent with people handling them where they are. No controlled study of action buttons was found.
- **Grade:** C. Platform guidance; the supporting field observation is descriptive.
- **Sources:**
  - Apple Human Interface Guidelines, Notifications (paraphrased in `apple-hig/system-and-inputs.md`).
  - Android mobile design guides, Notifications (paraphrased in `material/android-guides.md`).
  - Pielot, M., Church, K., & de Oliveira, R. (2014). An in-situ study of mobile phone notifications. MobileHCI 2014, pp. 233-242. DOI 10.1145/2628363.2628364. https://ic.unicamp.br/~oliveira/doc/MHCI2014_An-in-situ-study-of-mobile-phone-notifications.pdf
- **What the source actually found:** Pielot et al. 2014: 70.6% of notifications were first viewed through the notification drawer; after viewing in the drawer, participants went on to the app in 41.1% of cases and did not in 58.9%. The platform guidance is summarised in the fields below.
- **Boundary conditions:** 15 participants, 2013 Android. The guidance numbers (up to four actions on iOS, three on Android) are platform limits, not tested optima.
- **Design implication:** Offer one to three actions that finish the job (Reply, Mark as done, Snooze, Pause) and never a button that only opens the app. Deep-link the tap to the specific item (the message, the order, the game turn), not to the home screen. Avoid destructive actions in notifications; if unavoidable, say exactly what will happen.
- **Verification:** Pielot et al. 2014: full text. Platform guidance read in the repository's reference layers.
- **Apple HIG:** Offer beneficial, time-saving actions (HIG-notifications-24); no action that merely opens the app (HIG-notifications-26); prefer nondestructive actions (HIG-notifications-27); do not send notifications that tell people to go and do tasks in the app (HIG-notifications-06).
- **Material:** Let people act in place (MDA-notifications-08); no text action duplicating a tap on the body (MDA-notifications-07); a tap opens UI directly related to the notification (MDA-notifications-25).

## NT-07: Give each notification an honest urgency level; never use high urgency for marketing
- **Claim:** Both platforms provide urgency tiers (iOS interruption levels, Android channel importance) and ask apps to classify accurately, because the system and the user use them to decide what breaks through. Apple forbids Time Sensitive for marketing. These are platform rules without published data.
- **Grade:** C. Platform guidance and policy.
- **Sources:** Apple Human Interface Guidelines, Managing notifications; Android mobile design guides, Notifications (both paraphrased in this repository's reference layers).
- **What the source actually found:** Apple defines four levels (Passive, Active, Time Sensitive, Critical); Time Sensitive is for things happening now or within an hour and breaks through Focus; Critical needs an entitlement. Android defines HIGH, DEFAULT, LOW and MIN importance per channel, which the user can change.
- **Boundary conditions:** Rules, not research. Users can downgrade a channel or switch off Time Sensitive for an app, so over-classifying can cost the whole channel.
- **Design implication:** Map every notification type to a level before shipping: direct messages and calls as communication notifications; security issues and deliveries due within the hour as Time Sensitive / HIGH; most content updates as Active / DEFAULT; recommendations and promotions as Passive / LOW or MIN. Give each Android type its own channel so users can turn off one kind without losing all.
- **Verification:** Platform text as paraphrased in `apple-hig/patterns.md` and `material/android-guides.md`.
- **Apple HIG:** HIG-managing-notifications-05 to -11 (levels and their use), HIG-managing-notifications-14 (never send marketing as Time Sensitive), HIG-managing-notifications-10 (represent urgency accurately to keep trust).
- **Material:** MDA-notifications-28 (a channel for every notification; choose importance mindfully, because "fake urgency alarms people"); MDA-notifications-29 (assign the right category).

## NT-08: Ask for notification permission in context, after the user has seen why, not at first launch
- **Claim:** Apple and Google both tell developers to request notification permission at a moment that makes the purpose obvious, such as after the user schedules a first task or follows an account, rather than on first launch. Since Android 13 notifications are off by default for new installs, so the request now matters on both platforms. No controlled study of notification-permission timing was found; the evidence that explaining a permission raises approval in general is in NG-16.
- **Grade:** C. Platform guidance. (The general effect of giving a reason is B; see NG-16.)
- **Sources:**
  - Apple Developer Documentation. Asking permission to use notifications. https://developer.apple.com/documentation/usernotifications/asking-permission-to-use-notifications (read via its JSON data source)
  - Android Developers. Notification runtime permission. https://developer.android.com/develop/ui/views/notifications/notification-permission
  - Cross-reference NG-16 (Tan et al. 2014; Elbitar et al. 2021).
- **What the source actually found:** Apple: "Make the request in a context that helps people understand why your app needs authorization", with the example of asking "after the person schedules a first task", which "provides a better experience than automatically requesting authorization on first launch". Android: on Android 13 (API 33) and higher, a newly installed app's "notifications are off by default"; apps targeting 13+ control when the dialog appears; Google suggests triggering it from a user action (tapping an alert bell, following someone, placing a food order) or waiting "until the third or fourth time the user launches your app"; requesting in context makes users "more likely to grant" it (no data given). Apps targeting 12L or lower get the dialog at first activity, and one "Don't allow" blocks re-prompting until reinstall.
- **Boundary conditions:** Guidance only; the "more likely to grant" claims are unsupported by published numbers.
- **Design implication:** Do not call the system notification prompt on first launch. Trigger it from the first action whose value depends on notifications (saving an alert, booking, following), with a sentence on screen saying what will be sent and how often. On Android, target API 33 or later so you control the timing.
- **Verification:** Apple page read via developer.apple.com JSON (the HTML page body was empty to the fetch tool). Android page read in full.
- **Apple HIG:** Request only when needed and not at launch unless essential (HIG-privacy-09, HIG-privacy-10); get consent before sending any notification (HIG-notifications-01, HIG-managing-notifications-01).
- **Material:** Prompt for opt-in but wait, first describing the benefit with dismissible priming UI (MDA-notifications-16); Google's claim that opted-in users find notifications "more useful and less intrusive" cites no study.

## NT-09: Use a priming screen only to explain, follow each platform's rules for it, and consider iOS provisional authorisation
- **Claim:** A pre-permission ("soft ask") screen is platform-sanctioned on Android and allowed with constraints on iOS. iOS also offers provisional authorisation, which delivers notifications quietly to Notification Center with Keep and Turn Off buttons instead of asking up front. Vendor claims about how much priming raises opt-in could not be traced to a published method.
- **Grade:** C for the platform rules; D for any specific uplift figure from priming (vendor claims, method unpublished).
- **Sources:**
  - Apple Developer Documentation, Asking permission to use notifications (as NT-08).
  - Airship (2025). 2025 Mobile App Push Notification Benchmarks. https://growth.airship.com/rs/313-QPJ-195/images/Airship-2025-Push-Notification-Benchmarks-EN.pdf
- **What the source actually found:** Apple: provisional notifications "don't interrupt the person with a sound or banner, or appear on the lock screen" and "only appear in the notification center's history" with buttons to keep or turn them off; Keep offers Deliver Immediately (still quiet unless settings change) or Deliver in Scheduled Summary. Airship: "apps running onboarding campaigns see increased opt-in rates, as high as 40% above their category average", with no comparison method given.
- **Boundary conditions:** Provisional delivery is quiet by design, so it trades reach for consent. Apple's pre-alert rules in the HIG are written for camera, microphone, location and similar permissions; whether they bind notification priming is not stated.
- **Design implication:** If you show a priming screen, make it explain what will be sent and how often. On iOS give it one button that leads to the system alert, labelled "Continue" or "Next" (HIG rules); on Android you may let a dismissal skip the system dialog. For content apps whose value is easy to judge from samples (news, deals), consider provisional authorisation rather than an up-front prompt. Do not cite "+40% opt-in from priming" as a fact.
- **Verification:** Apple documentation read (JSON source). Airship 2025 report: full PDF converted to text and read.
- **Apple HIG:** Pre-alert screen with exactly one button that opens the system alert (HIG-privacy-13) and no cancel route (HIG-privacy-14); rely on context and use a custom screen only when essential (HIG-privacy-12).
- **Material:** Prime with dismissible UI (MDA-notifications-16); if the person dismisses it, do not show the system dialog (MDA-notifications-17). This conflicts with Apple's one-button rule; follow each platform's own rule.

## NT-10: MYTH: "Push opt-in rates are about 50% on iOS and 80-90% on Android"
- **Claim:** The commonly quoted iOS/Android pairs are vendor benchmarks of each vendor's own customers' apps, change year to year, and describe a world before Android 13. The historical Android advantage came from Android apps being opted in by default, not from Android users choosing to opt in. Airship now reports near parity.
- **Grade:** D for quoting any fixed iOS or Android opt-in percentage as a general fact (vendor data, method partly published, sample is the vendor's customers). C for the direction that Android rates were higher because of default opt-in (stated by the vendors and consistent with Android's documented pre-13 behaviour).
- **Sources:**
  - Urban Airship (2015). New Urban Airship study finds massive difference in notification opt-in rates. https://www.airship.com/newsroom/New-Urban-Airship-Study-Finds-Massive-Difference-in-Opt-In-Rates/
  - Airship (2025). 2025 Mobile App Push Notification Benchmarks (as NT-09).
  - Airship (2026). Your guide to Airship's mobile app push notification benchmarks for 2026. https://www.airship.com/blog/your-guide-to-airships-mobile-app-push-notification-benchmarks-for-2026/
  - Android Developers, Notification runtime permission (as NT-08).
- **What the source actually found:**
  - 2015 study: iOS only, because "Android users are automatically opted in to notifications on app download". 2,946 iOS apps in 2014 with at least 5,000 downloads; average iOS opt-in 43%, down from 45%.
  - 2025 report: data from January-December 2024, apps with at least 1,000 active users that sent at least 1,000 pushes in a month; opt-in is "monthly opt-in rates averaged over 12 months", reported at the 90th, 50th and 10th percentiles. Its year-over-year chart reads (as extracted from the PDF): iOS median 49.1% (2023) and 49.4% (2024); Android median 71.3% (2023) and 59.5% (2024). The report says Android rates "dropped significantly" because Android 13+ requires consent.
  - 2026 blog: Android 13+ adoption has brought "Android and iOS opt-in rates to near parity"; no numbers on the public page.
  - The widely repeated "51% iOS / 81% Android" pair is attributed by third-party sites to Airship's 2021 benchmarks; that report could not be opened (the host did not resolve) and the figure is not verified here.
- **Boundary conditions:** Opt-in here is the share of an app's audience with permission at a point in time, not the acceptance rate of a prompt. Benchmarks vary by vertical by tens of percentage points.
- **Design implication:** Do not set or defend targets from a quoted platform percentage. Measure your own prompt acceptance rate (prompts shown versus granted, per platform, per trigger point) and your installed-base opt-in separately. Plan Android as opt-in, like iOS.
- **Verification:** 2015 press release: full page. 2025 report: full PDF converted to text; the chart values were read from a layout extraction and may be mislabelled. 2026 blog: full page. 2021 report: not accessible.

## NT-11: MYTH: "Push notifications increase retention by 190% (or 3x to 10x)"
- **Claim:** The multiplier comes from a vendor's observational comparison of users who did and did not receive notifications. It cannot separate the effect of notifications from the fact that engaged users opt in and get sent more. The one micro-randomised trial found, in a health app, that sending a notification raised the chance of using the app in the next 24 hours by about 4%.
- **Grade:** D for the multiplier as a causal effect (vendor correlation, no controls). B that a relevant notification causes a small short-term lift in engagement (one micro-randomised trial, one app).
- **Sources:**
  - Urban Airship (2017). New Urban Airship mobile app retention study. https://www.airship.com/newsroom/new-urban-airship-mobile-app-retention-study/
  - Bidargaddi, N., Almirall, D., Murphy, S., Nahum-Shani, I., Kovalcik, M., Pituch, T., Maaieh, H., & Strecher, V. (2018). To prompt or not to prompt? A microrandomized trial of time-varying push notifications to increase proximal engagement with a mobile health app. JMIR mHealth and uHealth 6(11), e10123. DOI 10.2196/10123. https://pmc.ncbi.nlm.nih.gov/articles/PMC6293241
- **What the source actually found:**
  - Airship 2017: more than 63 million new users who first opened an app in September 2016, followed to December 2016; "App users who receive any amount of notifications in their first 90-days have 190 percent higher retention rates" than those who received none; weekly versus zero "doubles 90-day app retention on iOS". The baseline is users who received zero pushes; the method is aggregate customer data; no randomisation or adjustment is described.
  - Bidargaddi et al.: 1,255 users of a workplace wellbeing app (JOOL) over 89 days; at up to six time points a day, available users were randomised with 50% probability to receive a tailored message or not. Risk ratio for self-monitoring in the next 24 hours 1.039 (95% CI 1.01-1.08), "3.9% more likely to engage". Weekend 8.7%, weekday 2.5% (difference p = .18); largest at 12:30 pm. The effect showed a non-significant decline over the study. Of 3,300 installers, 61.96% were excluded for not enabling notifications. Some authors held shares in the company.
- **Boundary conditions:** Bidargaddi is one app, one outcome window (24 hours), no long-term retention outcome. Airship's figures are from 2016 and from its own clients.
- **Design implication:** Do not justify notification volume with "190% retention". Test notifications with a randomised hold-out group (users eligible but not sent) and measure both short-term opens and longer-term outcomes, including opt-outs and uninstalls (NT-18). Expect lifts in the single-digit percent range for a relevant message.
- **Verification:** Airship 2017 press release: full page. Bidargaddi et al.: full text on PMC read via fetch tool (results, discussion and limitations).

## NT-12: Use badges only for real unread counts and clear them as soon as the item is seen; they pull the first tap strongly
- **Claim:** In a large online experiment, a single badge on an app icon substantially increased the share of people who chose that app as their first tap, for every app tested. This is evidence that badges capture attention; it says nothing about wellbeing or long-term use. Rules about what a badge may show are platform guidance.
- **Grade:** B for "a badge strongly attracts the first click" (one peer-reviewed between-subjects experiment, N = 1,009); C for the platform rules on badge content.
- **Sources:** Bartoli, N., & Benedetto, S. (2022). Driven by notifications: exploring the effects of badge notifications on user experience. PLoS ONE 17(6), e0270888. DOI 10.1371/journal.pone.0270888. https://pmc.ncbi.nlm.nih.gov/articles/PMC9246170/
- **What the source actually found:** 1,095 online-panel participants (55% women, mean age 38), 86 excluded, N = 1,009, 15 between-subjects groups of about 73. Each saw a static simulated Android home screen of 15 icons with a badge on one app and was asked "Where would you click first on this screen?" First clicks with versus without a badge: WhatsApp 79.7% vs 38.2%, Facebook 44.1% vs 10.0%, Amazon 39.1% vs 8.5%, Telephone 26.8% vs 1.4%, YouTube 23.9% vs 7.9%; all planned contrasts p < .001. No effect sizes, no measure of annoyance or experience despite the title.
- **Boundary conditions:** One static screenshot, one badge with the number 1, Italian app mix, a hypothetical click rather than real use.
- **Design implication:** Because a badge reliably draws the eye and the tap, reserve it for real unread items the user will want, clear it the moment the item is seen, and never use it for promotion or as the only way to signal something important. Do not fake a badge in your own UI.
- **Verification:** Full text on PMC read via fetch tool (method and results table).
- **Apple HIG:** Badges only for unread-notification counts, never other numbers (HIG-notifications-29); not the only channel for essential information (HIG-notifications-30); keep them current (HIG-notifications-31); do not imitate a badge (HIG-notifications-33).
- **Material:** Small badge for an unread status, large for a count (MD-badges-07); hide a navigation badge once its destination is selected (MD-badges-08); Android shows notification dots automatically (MDA-notifications-24).

## NT-13: MYTH: "People check their phones 150 / 96 / 2,617 times a day"
- **Claim:** The three famous figures measure different things and none is a reliable count of "checks". 2,617 is touches (taps, swipes and clicks) logged on 94 Android phones in 2016; 150 comes from a 2013 investor slide deck whose underlying method could not be found; 96 is from a 2019 commissioned survey that does not state how it was measured. Measured studies report uses in the tens per day, with very wide variation between people.
- **Grade:** F for citing 2,617 as phone checks (the source counts touches, and reports 76 sessions a day). D for 150 and 96 (no traceable measurement). The measured range (about 75-85 uses or sessions a day in small Android samples) is B.
- **Sources:**
  - dscout (2016). Mobile touches: dscout's inaugural study on humans and their tech. https://pages.dscout.com/hubfs/downloads/dscout_mobile_touches_study_2016.pdf
  - Asurion (2019). Americans check their phones 96 times a day (press release). https://www.asurion.com/about/press-releases/americans-check-their-phones-96-times-a-day/
  - ABC News (2013). Cellphone users check phones 150x/day and other internet fun facts. https://abcnews.com/blogs/technology/2013/05/cellphone-users-check-phones-150xday-and-other-internet-fun-facts/
  - Andrews, S., Ellis, D. A., Shaw, H., & Piwek, L. (2015). Beyond self-report: tools to compare estimated and real-world smartphone use. PLoS ONE 10(10), e0139004. DOI 10.1371/journal.pone.0139004. https://pmc.ncbi.nlm.nih.gov/articles/PMC4625000/
- **What the source actually found:**
  - dscout: 94 Android users, a custom logger, 5 days, 24 hours (about two-thirds completed all five days). "Users tapped, swiped and clicked a whopping 2,617 times each day, on average." "Average users engaged in 76 separate phone sessions a day"; heavy users (top 10%) 132. 47% of sessions were on locked phones, where touches could not be measured.
  - Asurion: survey by Solidea Solutions, 18-20 August 2019, 1,998 US smartphone users. "Americans now check their phones 96 times a day". The release does not say whether the count was self-reported or logged, nor the question wording.
  - ABC News attributes 150 to Kleiner Perkins Caufield & Byers's 2013 Internet Trends report (Mary Meeker). Secondary sources trace it further to Tomi Ahonen and Nokia around 2010-2011; that trail was not verified.
  - Andrews et al.: 23 Android users, 14 days of logging; "Participants used their phones a mean of 84.68 times each day (SD = 55.23)", 5.05 hours a day. They defined "checks" as uses of up to 15 seconds.
- **Boundary conditions:** All measured figures here are small Android samples from 2015-2016; usage has changed since. Fitz et al. (NT-02) repeat the dscout figure correctly as touches.
- **Design implication:** Do not put any of these numbers in a design rationale. If phone-checking frequency matters to a decision, cite a logged study with its definition of a check or session, or measure your own app's session starts.
- **Verification:** dscout PDF: full text converted and read. Asurion release: full page. ABC News: page read; the Meeker deck itself was not opened. Andrews et al.: full text on PMC.

## NT-14: Assume your notifications compete with roughly 55-65 others a day, most of them personal messages
- **Claim:** Logged Android studies put the typical volume at around 56-65 notifications per person per day, with messaging apps producing most of them. People do not let them pile up: about half are viewed within minutes.
- **Grade:** B. Two peer-reviewed logging studies with published methods (one small, one large), read in full.
- **Sources:**
  - Pielot, M., Church, K., & de Oliveira, R. (2014), as NT-06.
  - Pielot, M., Vradi, A., & Park, S. (2018), as NT-04.
- **What the source actually found:**
  - Pielot et al. 2014: 15 Android users (27 started, 12 excluded for compliance), one week in February-March 2013, 6,854 notifications after filtering. The abstract says "63.5 notifications on average per day"; the results section computes 65.3. Half were viewed within a few minutes; messenger and social notifications in 3.5-7 minutes. More email was correlated with feeling stressed, interrupted and annoyed (for example ρ = 0.356 for stress), while more messages correlated with feeling connected (ρ = 0.291).
  - Pielot et al. 2018: 278 users, 794,525 notifications; "a median number of 56 notifications per day, which does not indicate that the number of notifications has increased over the past years"; messaging apps created most notifications.
- **Boundary conditions:** Android only, 2013-2016; the 2018 sample is from Spain, and the 2014 paper's 15 participants were recruited through social networks and forums (country not recorded here). iOS cannot be logged this way.
- **Design implication:** Write each notification to be distinguishable in a stack of dozens: lead with the specific content (NT-20), avoid repeating content (NT-18), and do not count on being noticed in isolation. Email-like and social updates are the categories associated with stress in these data; treat volume in those categories as the first to cut.
- **Verification:** Both full text, method and results read.

## NT-15: Measure notification and phone-use behaviour from logs; do not trust what users estimate
- **Claim:** People's estimates of how often they use their phone did not correlate with logged use, and people underestimate how many notifications they receive. Self-report is still usable for total time, roughly.
- **Grade:** B. Two peer-reviewed studies with logged comparisons, read in full.
- **Sources:**
  - Andrews, S., et al. (2015), as NT-13.
  - Fitz, N., et al. (2019), as NT-02.
- **What the source actually found:** Andrews et al.: participants estimated 37.20 uses a day against 84.68 logged (t(23) = 3.93, p < .001), and estimates did not correlate with actual uses (r(21) = .11, p = .610). Estimated time (4.12 h) did not differ significantly from logged (5.05 h) and correlated moderately (r = .47). Fitz et al.: people "dramatically underestimate how many notifications they actually receive", and want about half of what they think they get.
- **Boundary conditions:** Andrews: 23 Android users; the sensor counted an interactive state that includes calls and music with the screen off.
- **Design implication:** In research and product reviews of notifications, collect logged sends, deliveries, opens and opt-outs per user per day. Treat survey answers such as "I get too many notifications" as attitudes, not counts.
- **Verification:** Andrews et al.: full text on PMC. Fitz et al.: full text.

## NT-16: MYTH: "Notifications are what make people pick up their phones"
- **Claim:** In the one study that filmed real-world phone use from the user's point of view, 89% of phone interactions were started by the user, not by a notification. Notifications do reliably pull attention when noticed, but most checking is habitual. Removing notifications therefore does not by itself remove checking; in one study it increased it.
- **Grade:** F for "most phone pickups are triggered by notifications" (contradicted by direct observation). B that a noticed notification usually draws immediate attention (NT-14, and the same study's video).
- **Sources:**
  - Heitmayer, M., & Lahlou, S. (2021). Why are smartphones disruptive? An empirical study of smartphone use in real-life contexts. Computers in Human Behavior 116, 106637. DOI 10.1016/j.chb.2020.106637. Accepted manuscript: https://ualresearchonline.arts.ac.uk/id/eprint/21660/1/Why%20Are%20Smartphones%20Disruptive_compressed_Final_Submission.pdf
  - Pielot, M., & Rello, L. (2017), as NT-01.
- **What the source actually found:** Heitmayer & Lahlou: 37 users wore first-person video cameras; about 200 hours of footage with 1,130 smartphone interactions, followed by interviews in which participants watched their own footage. "We find that 89% of smartphone interactions are initiated by users, not by notifications." Participants described pick-ups as automatic, and almost all "fidgeted" with the phone with no prompt. When a notification was noticed it "nearly always" led to an immediate interruption. Pielot & Rello: 12 of 30 participants reported checking the phone more often during the day without notifications.
- **Boundary conditions:** 37 participants (ethics approval from the London School of Economics; recruitment location not checked); video only captures what the camera sees; the 89% figure is from one study.
- **Design implication:** Do not present "turn off notifications" as the whole answer to compulsive use, and do not assume reducing your app's notifications will reduce its sessions much. Conversely, do not add notifications to "trigger" use; habitual opening is driven by the app being worth opening.
- **Verification:** Heitmayer & Lahlou: accepted manuscript, full text converted and read; journal details confirmed via Crossref. Pielot & Rello: full text.

## NT-17: MYTH: "It takes 23 minutes to refocus after an interruption (or a notification)"
- **Claim:** The figure comes from Gloria Mark's observation of office workers, and it is the average time before people returned to an interrupted project on the same day, during which they worked on about two other things. It is not a time to regain focus, it was not about phone notifications, and the paper's own number is 25 minutes 26 seconds with a standard deviation over twice that.
- **Grade:** F. The source measures something different from what the claim says.
- **Sources:**
  - Mark, G., González, V. M., & Harris, J. (2005). No task left behind? Examining the nature of fragmented work. CHI 2005, pp. 321-330. DOI 10.1145/1054972.1055017. https://www.interruptions.net/literature/Mark-CHI05-p321-mark.pdf
  - Gallup Business Journal (2006, 8 June). Too many interruptions at work? (interview with Gloria Mark). https://news.gallup.com/businessjournal/23146/too-many-interruptions-work.aspx
- **What the source actually found:** Mark et al.: 24 information workers (7 managers, 9 analysts, 8 developers) at one outsourcing company shadowed over a 13-month period; 57% of "working spheres" were interrupted; 77.2% of interrupted work was resumed the same day, and "it took an average length of time of 25 min. 26 sec (sd=54 min. 48 sec.)", with an average of 2.26 other working spheres in between. The Gallup interview gives different numbers for what appears to be an expanded data set (36 people, 81.9% resumed the same day): "it was resumed, on average, in 23 minutes and 15 seconds".
- **Boundary conditions:** Desktop-era office work (2004-2005), observational. Interruptions included colleagues, phone calls and self-interruptions.
- **Design implication:** Do not cite "23 minutes" as the cost of a notification. If a design decision needs an interruption cost, use the phone-specific evidence in NT-01 and NT-04, which supports "fewer and better-timed" but gives no per-notification minute figure.
- **Verification:** Mark et al. 2005: full text (PDF converted). Gallup interview: full page read via fetch tool; the byline and exact headline were not recorded, so the citation gives the URL and date.

## NT-18: Cap repeat and low-value notifications and give in-app controls by type; treat uninstall statistics as vendor folklore
- **Claim:** It is plausible and widely assumed that too many notifications drive people to disable them or delete apps, and one field study showed that a single day without notifications led most participants to switch some off for good. But the uninstall percentages in circulation come from vendor surveys with unclear or inconsistent methods.
- **Grade:** C for "excess or repeated notifications lead users to disable them or uninstall" (platform guidance, consistent with the field study). D for any specific uninstall percentage.
- **Sources:**
  - Pielot, M., & Rello, L. (2017), as NT-01.
  - CleverTap (2019, updated 2025). Uninstall apps. https://clevertap.com/blog/uninstall-apps/
- **What the source actually found:** Pielot & Rello: two years after the study, 13 of the 22 participants who had planned to disable some notifications or use Do Not Disturb more (59.1%) had followed through and 4 (18.2%) partly; the authors note that phone users otherwise "rarely change notification settings". CleverTap: a survey of "over 2,000 mobile app users", no dates or sampling described; a heading says "28% of People Uninstalled Apps Because of Too Many Ads and Notifications", while the body says "over 15% of respondents specifically cited too many advertisements".
- **Boundary conditions:** No controlled study linking notification volume to uninstalls was opened for this entry. Large platforms' volume-control systems (for example Pinterest, KDD 2018) were found only through secondary descriptions and are not used.
- **Design implication:** Send at most one notification per event and do not repeat an unanswered one; collapse updates to the same thread or item. Provide an in-app notification settings screen with per-type switches and frequency choices. Monitor opt-out and disable rates per notification type as a guardrail metric alongside opens.
- **Verification:** Pielot & Rello: full text. CleverTap: full page. Fast Company's report of a Leanplum survey: not accessible (403).
- **Apple HIG:** Do not send several notifications for the same thing; repeats may make people "turn off all notifications from your app" (HIG-notifications-05); provide in-app settings (HIG-managing-notifications-16).
- **Material:** Provide in-app notification settings (MDA-notifications-15); dismiss stale notifications (MDA-notifications-23); no cross-promotion, no "haven't seen you" re-engagement without value, no notifications to people who never opened the app (MDA-notifications-20).

## NT-19: Respect Focus, Do Not Disturb and quiet hours; schedule non-urgent sends for daytime in the user's time zone
- **Claim:** The platforms give users system-level control over when notifications interrupt (Focus, scheduled summary, Do Not Disturb), and ask apps to work with it rather than around it. No controlled study of night-time app notifications and sleep was opened for this review; the only randomised timing evidence (NT-11) is that midday sends worked best in one app, as an exploratory finding.
- **Grade:** C. Platform guidance; timing evidence is exploratory.
- **Sources:**
  - Apple Human Interface Guidelines, Managing notifications (paraphrased in `apple-hig/patterns.md`).
  - Bidargaddi, N., et al. (2018), as NT-11.
- **What the source actually found:** Bidargaddi et al.: among six send times from 8:30 am to 8:30 pm, 12:30 pm showed the largest effect on next-day engagement, largest on weekends; the authors call the subgroup results exploratory. Apple: Passive and Active notifications do not break through Focus or scheduled delivery; Time Sensitive does; Critical needs an entitlement.
- **Boundary conditions:** One app; no night-time arm. Sleep and wellbeing outcomes of night notifications were not studied in any source read here.
- **Design implication:** Use the user's local time zone. Do not send promotional or digest notifications during the user's night (a window such as 21:00 to 08:00 local time is a judgement call: no study sets these hours) unless the user asked for them; queue them for the next batch window (NT-02). Never escalate the urgency level to get around Focus (NT-07).
- **Verification:** Bidargaddi et al.: full text on PMC. Apple guidance as paraphrased in the reference layer.
- **Apple HIG:** HIG-managing-notifications-02, -03, -06 to -09 (Focus, scheduled delivery and which levels break through).

## NT-20: Keep notification text short, front-loaded, free of the app name, and private on the lock screen
- **Claim:** Both platforms ask for a short title carrying the key information first, body text that does not repeat the title, no app name (the system shows it), and no sensitive content visible on a locked screen. These are platform rules; the readability evidence behind front-loading is in RT-10.
- **Grade:** C. Platform guidance with specific limits but no published data.
- **Sources:** Apple Human Interface Guidelines, Notifications; Android mobile design guides, Notifications (both paraphrased in this repository's reference layers). Cross-reference RT-09 and RT-10.
- **What the source actually found:** Android: content title 30 characters or fewer with the most important information first, content text 40 characters or fewer, no app name; public, private or secret visibility per notification. Apple: concise and informative, a useful title, no app name or icon in the content, no sensitive information.
- **Boundary conditions:** The 30/40-character limits are Android's; truncation depends on device and font size.
- **Design implication:** Title of 30 characters or fewer that names the specific thing ("Your order has shipped", "Sam: Running 10 min late"); body of 40 characters or fewer adding one fact; no brand name; for health, finance and private messages, set private visibility on Android and a generic preview ("New message") on iOS unless the user opts in to previews.
- **Verification:** Platform text as paraphrased in `apple-hig/system-and-inputs.md` and `material/android-guides.md`.
- **Apple HIG:** HIG-notifications-04 (concise), HIG-notifications-09 (no sensitive information), HIG-notifications-11 and -12 (short, useful title), HIG-notifications-16 (let the system truncate), HIG-notifications-18 (no app name or icon).
- **Material:** MDA-notifications-30 (visibility), MDA-notifications-31 (title of 30 characters or fewer, important information first, no app name), MDA-notifications-32 (content of 40 characters or fewer, no repeat of the title).

## NT-21: Do not assume sound decides whether a notification interrupts; people notice silent-mode notifications too
- **Claim:** In two field studies, putting the phone on silent did not stop people noticing or quickly viewing notifications: alerts were missed about as often (or less often) in silent mode as with sound, and notifications were viewed fastest in vibrate mode. The visual presence of a notification is enough to interrupt.
- **Grade:** B. Two peer-reviewed field studies with logged data, read in full.
- **Sources:**
  - Mehrotra, A., et al. (2016), as NT-04.
  - Pielot, M., Church, K., & de Oliveira, R. (2014), as NT-06.
- **What the source actually found:** Mehrotra et al.: users reported missing the alert for 14.63% (silent), 15.38% (vibrate), 23.75% (sound) and 21.05% (sound and vibrate) of notifications; "when the phone is in silent mode users are still aware of the notification alerts", and silent mode "does not help in escaping interruptions". Pielot et al. 2014: notifications were viewed significantly faster in vibrate mode than in silent or normal mode, and "the data does not contain any evidence that putting the phone into silent mode ... leads to slower response times".
- **Boundary conditions:** Small Android samples (20 and 15 users), 2013-2015; miss rates are self-reported. Silent-mode users may check more often by habit (NT-16).
- **Design implication:** Do not treat "no sound" as non-interruptive. Use the system's quiet delivery mechanisms (Passive level or scheduled summary on iOS, LOW or MIN importance on Android) for anything that should not draw attention, and choose whether to post at all (NT-01), rather than only removing the sound.
- **Verification:** Both full text, results sections read.
- **Apple HIG:** Consider a sound, but never rely on sound for important information (HIG-notifications-19, HIG-notifications-21).
- **Material:** LOW importance means no sound and MIN no sound or visual (MDA-notifications-28).
