# Dark patterns, manipulation and ethical design on mobile: evidence base

Scope: interface designs that steer, pressure or deceive people into choices they would not otherwise make, in iOS apps, Android apps and mobile web: taxonomies, prevalence, measured effects, consent banners, subscriptions and cancellation, urgency and scarcity, nagging, hidden costs, disguised ads, data defaults, and the regulation and store policy that now covers them. Every number below was seen in the source named in the entry's Verification line; where only an abstract or a secondary host was readable, the entry says so. Grades: A = replicated controlled studies, B = one peer-reviewed controlled study or large systematic study with published method, C = guideline/standard/regulation/expert consensus without public data, D = folklore, F = contradicted by evidence. Regulation texts, court decisions and enforcement actions are graded C: they say what is required or alleged, not what works. Much of the effect evidence is from desktop web or online panels; the prevalence evidence is the most mobile-specific. Nothing here is legal advice; laws change, and the status of each rule is given as of December 2026. Compiled December 2026.

## DP-01: Audit every flow against a named taxonomy, and expect dark patterns to be the norm in popular apps rather than the exception
- **Claim:** Three independent systematic audits found dark patterns in most popular shopping sites, apps and services they examined. 95% of 240 popular Android apps contained at least one, averaging 7.4 per app. A shared vocabulary (Brignull's types, Gray et al.'s five strategies, Mathur et al.'s seven categories) makes them auditable.
- **Grade:** B. Large systematic audits with published methods; they measure presence, not harm.
- **Sources:**
  - Brignull, H. Deceptive patterns: types. https://www.deceptive.design/types
  - Gray, C. M., Kou, Y., Battles, B., Hoggatt, J., & Toombs, A. L. (2018). The Dark (Patterns) Side of UX Design. CHI 2018, pp. 1-14. DOI 10.1145/3173574.3174108. Full text: https://par.nsf.gov/servlets/purl/10057203
  - Mathur, A., Acar, G., Friedman, M. J., Lucherini, E., Mayer, J., Chetty, M., & Narayanan, A. (2019). Dark Patterns at Scale: Findings from a Crawl of 11K Shopping Websites. Proc. ACM HCI 3 (CSCW), Article 81. DOI 10.1145/3359183. https://arxiv.org/abs/1907.07032
  - Di Geronimo, L., Braz, L., Fregnan, E., Palomba, F., & Bacchelli, A. (2020). UI Dark Patterns and Where to Find Them: A Study on Mobile Applications and User Perception. CHI 2020, pp. 1-14. DOI 10.1145/3313831.3376600. Full text: https://fpalomba.github.io/pdf/Conferencs/C45.pdf
- **What the source actually found:**
  - Brignull's current list has 18 types, including sneaking, obstruction, hidden costs, hidden subscription, preselection, visual interference, hard to cancel, fake social proof, trick wording, fake urgency, disguised ads, fake scarcity, nagging, confirmshaming and currency confusion. "Privacy zuckering", Brignull's older term, is no longer on the page.
  - Gray et al. collected 118 practitioner-shared artefacts (45 from social media, 40 from practitioner blogs, 19 from news, 10 from their own use, 4 from darkpatterns.org) and derived five strategies: nagging ("a minor redirection of expected functionality that may persist over one or more interactions"), obstruction, sneaking, interface interference and forced action. Brignull's types are nested under these.
  - Mathur et al. crawled about 53,000 product pages on about 11,000 shopping websites and found 1,818 instances of 15 types in 7 categories; 234 instances on 183 sites were outright deceptive; 22 third-party companies sold dark patterns as a ready-made service. The authors call the count a lower bound.
  - Di Geronimo et al. recorded use of 240 trending free apps (30 in each of 8 Google Play categories, US store) and classified them with Gray's taxonomy. 95% had at least one dark pattern; 1,787 in total, mean 7.4 per app (SD 5); 49% had 7 or more. The most frequent were nagging, false hierarchy and preselection. They did not buy or subscribe, so forced continuity was not measured.
- **Boundary conditions:** Coding is by researchers' judgement of intent and effect, and the categories overlap. Mathur crawled websites, not apps. Di Geronimo covered Android only, trending apps only, and a pre-2020 Play Store. Presence is not proof of harm: see DP-04 for measured effects.
- **Design implication:** Before release, walk every sign-up, purchase, consent, permission, upsell, cancellation and account-deletion flow on a phone and log each screen against a named taxonomy (Gray's five strategies as headings, Brignull's types as items). Record each finding by type and screen, and treat any instance as a defect to justify or remove.
- **Verification:** Brignull types page: read via fetch tool. Gray et al.: full text PDF (NSF repository). Mathur et al.: arXiv abstract and full text PDF. Di Geronimo et al.: full text PDF (author's site). DOIs checked against Crossref.

## DP-02: Audit the app, the mobile website and the desktop website separately; the app is usually the worst
- **Claim:** The same service often uses different dark patterns in its app, its mobile site and its desktop site, and the mobile versions usually have the most. Account deletion is missing more often in apps.
- **Grade:** B. One systematic comparative audit with published method and open data.
- **Sources:**
  - Gunawan, J., Pradeep, A., Choffnes, D., Hartzog, W., & Wilson, C. (2021). A Comparative Study of Dark Patterns Across Web and Mobile Modalities. Proc. ACM HCI 5 (CSCW2), Article 377. DOI 10.1145/3479521. https://cbw.sh/publications/gunawan-2021-pacmhci.pdf
  - Secondary: Federal Trade Commission (2022). Bringing Dark Patterns to Light (staff report). https://www.ftc.gov/reports/bringing-dark-patterns-light
- **What the source actually found:**
  - Gunawan et al. tested the Android app, mobile browser and desktop browser versions of 105 popular services, using each for about five to six minutes and then attempting set tasks such as logging out and deleting the account. They found 2,320 instances: 834 in apps, 756 on mobile web, 730 on desktop. "Mobile modalities contain the most dark patterns for 85% of the services." Of 46 dark patterns observed, 30 appeared more often in the app. "No account deletion" appeared in 77% of services, and in more than 65% of apps versus 58% of websites. Match Dating and Wish apps had 18 and 17 distinct dark patterns.
  - The FTC report says "some dark patterns are more common in mobile apps than on websites" and that "some design techniques are more effective on smaller screens", giving a LendingClub example in which mobile users had to scroll about four times before the upfront fee appeared.
- **Boundary conditions:** Android only; one coder did the first pass; services chosen for popularity, not at random. The differences between modalities are often small (more than 70% of service pairs differed by three or fewer distinct patterns).
- **Design implication:** Give every channel its own dark-pattern audit (DP-01), and check feature parity: if a person can sign up, cancel, delete an account or change a privacy setting on one channel, they must be able to do it with no more steps in the app. Treat "the website has the cancel button" as a failure for the app.
- **Verification:** Gunawan et al.: full text PDF (author's site). FTC report: full text PDF via fetch tool.
- **Apple HIG:** Apple asks for account deletion to be consistent between app and website, with neither flow "longer or more complicated" (HIG-managing-accounts-15), and for deletion to start inside the app (HIG-managing-accounts-13).

## DP-03: MYTH: "People recognise dark patterns, so they are not really fooled by them"
- **Claim:** Most people shown real app recordings did not spot the dark pattern, and recognising a pattern did not reliably protect against it. Less-educated people were more affected in one experiment, but mild patterns moved people at every level.
- **Grade:** F. Contradicted by two studies of recognition and by measured effects (DP-04); each is B-level evidence.
- **Sources:**
  - Di Geronimo et al. (2020), as DP-01. DOI 10.1145/3313831.3376600
  - Bongard-Blanchy, K., Rossi, A., Rivas, S., Doublet, S., Koenig, V., & Lenzini, G. (2021). "I am Definitely Manipulated, Even When I am Aware of it. It's Ridiculous!" - Dark Patterns from the End-User Perspective. DIS 2021, pp. 763-776. DOI 10.1145/3461778.3462086. https://arxiv.org/abs/2104.12653
  - Luguri, J., & Strahilevitz, L. J. (2021). Shining a Light on Dark Patterns. Journal of Legal Analysis 13(1), 43-109. DOI 10.1093/jla/laaa006
- **What the source actually found:**
  - Di Geronimo: 589 people from 46 countries watched 30-second app recordings, two with dark patterns and one control (Lego, none). Asked afterwards, 55% did not spot a malicious design, 20% were unsure and 25% said they did; 86% correctly said the control had none. Before being primed, only 7% of 366 who wrote comments mentioned a dark pattern. Of those who said they spotted one, only 24% judged that it matched the one the researchers showed them.
  - Bongard-Blanchy: 406 UK adults (Prolific, sample balanced to the UK population on age, gender and ethnicity) rated awareness and then looked at ten interfaces, nine with a dark pattern. 59% identified five or more of nine. Trick questions, preselection, loss-gain framing, hidden information and bundled or forced consent were recognised by half or fewer; high-demand or limited-time messages and confirmshaming by most. Younger people and those with at least a bachelor's degree or vocational training detected more. General awareness made "no difference" to self-reported likelihood of being influenced.
  - Luguri: less education predicted acceptance of a dark-pattern offer overall (b = -0.15, p < 0.001), but the mild dark patterns more than doubled acceptance in the sample as a whole (DP-04).
- **Boundary conditions:** Di Geronimo's participants watched videos rather than used the apps. Bongard-Blanchy measured self-reported susceptibility, not behaviour, on static screenshots. Neither tested children.
- **Design implication:** Do not justify a pattern with "users can see what's going on" or "it's obvious". Assume most people will not notice preselection, hidden information or trick wording, and remove them. Do not count low complaint volume as evidence of no harm.
- **Verification:** Di Geronimo: full text PDF. Bongard-Blanchy: full text PDF (arXiv v2). Luguri & Strahilevitz: full text via fetch tool (about the first 200,000 of 235,000 characters).

## DP-04: Never hide terms, add steps to decline, or use trick questions; in a controlled test these were the strongest manipulations
- **Claim:** In two large US experiments, mild dark patterns more than doubled acceptance of a dubious paid service, and aggressive ones nearly quadrupled it. Hidden information, obstruction and trick questions worked best; scarcity timers and a "recommended" label did not work significantly.
- **Grade:** B. One peer-reviewed article with two large controlled experiments; not replicated on mobile.
- **Sources:** Luguri, J., & Strahilevitz, L. J. (2021). Shining a Light on Dark Patterns. Journal of Legal Analysis 13(1), 43-109. DOI 10.1093/jla/laaa006. https://academic.oup.com/jla/article/13/1/43/6180579
- **What the source actually found:**
  - Study 1: 1,963 US adults (census-weighted, recruited by Dynata) were offered an identity-theft protection plan after a survey. Acceptance: control 11.3%, mild dark patterns 25.8%, aggressive 41.9%. Tripling the price ($2.99 vs $8.99 a month) "had no effect on uptake" (p = 0.38).
  - Study 2: 3,777 participants, factorial design. Against a 14.8% control: hidden information 30.1%, social proof 22.1%, confirmshaming 19.6%, scarcity ("ACT FAST" countdown) 14.3% (not significant, p = 0.78). Against a 16.7% control for form: "recommended" 18.1% (not significant), default preselection 20.1% (p = 0.045), obstruction 23.6% (p < 0.001). A trick question raised acceptance from 19.2% to 33.4%. Stakes ($8.99 vs $38.99) again made no significant difference.
- **Boundary conditions:** Online panel, one product type, likely viewed on mixed devices (device not reported). Participants were told they would pay nothing for the first six months, so the choice may have felt cheaper than a real one. One article, one research team.
- **Design implication:** Show price, renewal and key terms in the main body of the offer, never in small grey print or behind a link. Give "No thanks" the same number of taps as "Yes" (one). Write every consent and opt-out question so that "yes" means yes, with no double negatives. If a test shows a flow converts better only after adding friction to declining or hiding a term, treat the gain as manipulation, not optimisation.
- **Verification:** Full text via fetch tool (about the first 200,000 of 235,000 characters; the final section and some later tables not read).

## DP-05: MYTH: "Dark patterns always backfire on the business, so ethical design and the metrics always agree"
- **Claim:** The evidence does not support "always". Mild dark patterns raised acceptance without measurable backlash in a controlled experiment, and hidden fees raised revenue in a large field experiment with little consumer learning. Aggressive patterns did produce anger and drop-out, and one long field experiment found an inertia-exploiting contract cost subscribers over 20 months while its revenue advantage faded (DP-06).
- **Grade:** F, split. F for "always backfire" (contradicted by B-level evidence on mild patterns and drip pricing); B for "aggressive patterns produce backlash" and for long-run subscriber losses in one subscription setting.
- **Sources:**
  - Luguri & Strahilevitz (2021), as DP-04. DOI 10.1093/jla/laaa006
  - Blake, T., Moshary, S., Sweeney, K., & Tadelis, S. (2021). Price Salience and Product Choice. Marketing Science 40(4), 619-636. DOI 10.1287/mksc.2020.1261. https://faculty.haas.berkeley.edu/stadelis/AIP.pdf
  - Miller, K. M., Sahni, N. S., & Strulov-Shlain, A. (2026, January 22). Sophisticated Consumers with Inertia: Long-Term Implications from a Large-Scale Field Experiment. Working paper; AEA RCT Registry AEARCTR-0011311. https://marketing.wharton.upenn.edu/wp-content/uploads/2026/02/Strulov-Shlain-Avner-PAPER-Subscriptions.pdf
- **What the source actually found:**
  - Luguri Study 1: the mild condition more than doubled acceptance "without alienating customers". Negative mood: control 2.96, mild 3.05, aggressive 3.94 (1-7 scale); only aggressive differed. Drop-outs: 9 in mild, 65 in aggressive. Anger: 5.70% control, 6.09% mild, 12.82% aggressive. In Study 2, people in the hidden-information condition were in a better mood than controls. The authors: dark patterns do "not necessarily lead to backlash", and trick-question backlash is "limited to users who recognize the manipulation".
  - Blake et al.: in a StubHub field experiment (19-31 August 2015, several million users), people shown fees only at checkout spent almost 21% more than those shown all-in prices; at least 28% of the revenue effect came from buying more expensive seats. Effects remained large for the most experienced 6% of users, "which indicates only limited consumer learning".
  - Miller et al.: see DP-06. Auto-renewal earned more revenue early but cut total subscribers by 23% over 20 months.
- **Boundary conditions:** None of these measured brand reputation, app-store ratings, complaints, chargebacks, regulatory cost or uninstalls directly. Luguri measured mood within one session. Blake is ticketing on the web (2015). No mobile app field study of long-run effects of dark patterns was found.
- **Design implication:** Do not argue against a dark pattern with "it will hurt our numbers"; a short test may show the opposite. Argue from harm to users and from law and store policy (DP-16, DP-21, DP-22), and where you do argue from metrics, use long-run measures (DP-06). Expect the most aggressive patterns to show their cost soonest.
- **Verification:** Luguri: full text via fetch tool (partial, as DP-04). Blake et al.: full published article PDF (author-hosted copy). Miller et al.: full working paper PDF.

## DP-06: Judge defaults and friction on long-run outcomes (subscribers, re-subscription, usage), never on the first A/B readout
- **Claim:** In the one large randomised field experiment found, an auto-renewing trial produced more paying days and more revenue in the first months than an auto-cancelling one, but fewer people took the offer, fewer ever became paying subscribers, and the advantage reversed after about a year. Many retained subscribers barely used the product.
- **Grade:** B. One large pre-registered field experiment with a published method; it is a working paper, not yet peer reviewed.
- **Sources:**
  - Miller, K. M., Sahni, N. S., & Strulov-Shlain, A. (2026), as DP-05.
  - Supporting: Luguri & Strahilevitz (2021), as DP-04.
- **What the source actually found:**
  - Miller et al.: 1,389,869 readers who hit a large European newspaper's paywall (May-August 2018, follow-up to April 2020) were randomised in a 2 x 2 x 2 design: auto-renew vs auto-cancel, two vs four weeks, EUR 0.99 vs free. Auto-renewal offers cut take-up of any subscription during the promotion by 35%. The post-trial subscription rate was 20%-38% higher for auto-renewal at first, but the difference "flips sign to become lower for auto-renew after a year". Auto-renewal groups were 23% less likely ever to become paid subscribers. Retained auto-renewal subscribers "engage minimally". The authors estimate an 85% monthly chance that an inert subscriber does not cancel a subscription they would rather not have, and conclude that "auto-cancellation may better serve both the firm and its consumers in the long run", while noting that auto-renewal "resulted in higher revenue" in the short term.
  - Luguri: among people who accepted the dark-pattern offer in Study 2, 21.1% gave the top rating to "definitely will cancel", so measured "conversions" included people planning to leave.
- **Boundary conditions:** One newspaper, web paywall, European readers, 2018-2020. Auto-renewal is legal and normal for app-store subscriptions; this tests a contract default, not a deceptive screen. Not yet peer reviewed.
- **Design implication:** For any test that changes a default, a trial's renewal terms, or the friction of cancelling, pre-register the long-run outcomes before launch: unique paying subscribers, re-subscription, active use among payers, refunds and cancellations, tracked for at least 12 months (the reversal point in this study). Do not ship a variant on revenue in the first billing cycle alone.
- **Verification:** Miller et al.: full working paper PDF (January 2026 version). Luguri: full text via fetch tool (partial).

## DP-07: Show the full price, the billing period, the trial length and what happens at renewal before the first tap on "Subscribe" or "Buy"; never add mandatory fees at the end
- **Claim:** Hiding mandatory fees until checkout makes people spend more and buy pricier items, an effect that persists even for frequent buyers. Mobile layouts make late disclosure easier, because terms fall below several screens of scrolling. Both app stores require subscription terms to be stated clearly up front.
- **Grade:** B for the effect of fee salience (one large field experiment, peer reviewed); C for the store and FTC requirements.
- **Sources:**
  - Blake et al. (2021), as DP-05. DOI 10.1287/mksc.2020.1261
  - Mathur et al. (2019), as DP-01.
  - Federal Trade Commission (2022). Bringing Dark Patterns to Light. https://www.ftc.gov/system/files/ftc_gov/pdf/P214800%20Dark%20Patterns%20Report%209.14.2022%20-%20FINAL.pdf
  - Google Play Console Help. Subscriptions policy. https://support.google.com/googleplay/android-developer/answer/9900533
  - Apple. App Review Guidelines, 3.1.2. https://developer.apple.com/app-store/review/guidelines/
- **What the source actually found:**
  - Blake et al.: fees were about 15% of list price; with back-end fees, users spent almost 21% more (DP-05).
  - Mathur et al.: hidden costs on 5 sites and hidden subscriptions on 13 (14 instances), for example a one-time-looking $89 service that "renews annually".
  - FTC report: drip pricing "interferes with consumers' ability to price-compare"; companies "should include any unavoidable and mandatory fees in the upfront, advertised price". It cites LendingClub's mobile flow, where fee information appeared only after about four scrolls.
  - Google Play: developers must disclose "the cost of your subscription, the frequency of your billing cycle", "let your users know how and when a free trial will convert to a paid subscription", and "Users should not have to perform any additional action to review the information." Listed violations include "Annual subscriptions that most prominently display their pricing in terms of monthly cost" and monthly subscriptions that do not say they renew.
  - Apple 3.1.2(c): "Before asking a customer to subscribe, you should clearly describe what the user will get for the price."
- **Boundary conditions:** Blake is a web ticket market, 2015. App-store purchase sheets show the price at confirmation, so the main mobile risk is the paywall screen before the sheet, plus fees in mobile commerce flows.
- **Design implication:** On the paywall or product screen, without scrolling at the default text size: the amount billed each period as the largest price; the billing period; for a trial, its length, the date it converts and the amount charged then; any mandatory fee included in the shown price. Show a monthly equivalent only below the billed amount, never instead of it. Re-check at the largest Dynamic Type or font size.
- **Verification:** Blake: full article PDF. Mathur: full text PDF. FTC report: full text PDF. Google Play policy: page read via fetch tool. Apple guidelines: page read via fetch tool.
- **Apple HIG:** Apple asks for the total billing price on every in-app purchase (HIG-apple-in-app-purchase-05), billing totals in the most prominent position with per-period breakdowns subordinate (HIG-apple-in-app-purchase-25), and free trials described with their duration and the amount billed when they end (HIG-apple-in-app-purchase-26, HIG-apple-in-app-purchase-22).

## DP-08: Do not pre-select consent, marketing opt-ins, add-ons or upgrades
- **Claim:** Pre-selected options raise acceptance in both a large field experiment on consent notices and a controlled online experiment on a paid offer. The size varies widely: from a few percentage points for a paid service to the difference between under 0.1% and about 30% for "accept all third parties" on mobile.
- **Grade:** A for direction (two independent controlled experiments, one in the field, agree, and prevalence studies find preselection common); B for any specific effect size.
- **Sources:**
  - Utz, C., Degeling, M., Fahl, S., Schaub, F., & Holz, T. (2019). (Un)informed Consent: Studying GDPR Consent Notices in the Field. CCS '19, pp. 973-990. DOI 10.1145/3319535.3354212. https://arxiv.org/abs/1909.02638
  - Luguri & Strahilevitz (2021), as DP-04.
  - Di Geronimo et al. (2020), as DP-01.
  - Mathur et al. (2019), as DP-01.
- **What the source actually found:**
  - Utz et al.: field experiments on a German website with 82,890 unique visitors, 78.28% on mobile devices. In Experiment 2 (n = 36,530), when all category or vendor checkboxes were pre-selected, "around 30 % of mobile users and 10 % of desktop users" accepted all third parties; when none were pre-selected, "< 0.1 %" allowed all. Cookiebot data from 2,000 sites (3 million logs) gave 5.6% acceptance with nothing pre-selected and 1.16% declining with everything pre-selected.
  - Luguri Study 2: default preselection 20.1% vs 16.7% control (p = 0.045).
  - Di Geronimo: 60% of apps used preselection; the most common was pre-selected push, email and SMS notifications (121 instances); 81 of those apps pre-selected more than two.
  - Mathur: "Sneak into Basket" (adding products without consent) on 7 sites and "Pressured Selling" (pre-selecting more expensive variants) on 62.
- **Boundary conditions:** Utz tested one website; the effect will differ by audience and purpose. Luguri's effect is small and only just significant.
- **Design implication:** Every optional box, toggle or add-on starts off: marketing email, SMS and push opt-ins, data-sharing toggles, insurance, gift wrap, donations and premium tiers. Only the option the person explicitly chose is selected. Where a recommended plan is highlighted, do not pre-select it on the purchase sheet.
- **Verification:** Utz et al.: full text PDF (arXiv). Luguri: full text via fetch tool (partial). Di Geronimo: full text PDF. Mathur: full text PDF.
- **Apple HIG:** Apple says not to send marketing notifications unless people "explicitly agreed" and to ask with a clear way to opt in or out (HIG-managing-notifications-13, HIG-managing-notifications-15).
- **Material:** Material asks for defaults most people would choose, "neutral, low risk", interrupting only when important (MDA-settings-05). It does not mention consent or add-ons.

## DP-09: MYTH: "A pre-ticked box, scrolling on, or 'by continuing you agree' counts as consent"
- **Claim:** Under the GDPR and the ePrivacy rules as interpreted by the EU's Court of Justice, it does not. Consent must be an active, specific choice, and withdrawing must be as easy as giving it. In 2019 nearly a third of UK sites using the main consent platforms still relied on implied consent.
- **Grade:** F. The claim is contradicted by the regulation text and a Court of Justice judgment (both grade C sources, but they settle the legal question).
- **Sources:**
  - Regulation (EU) 2016/679 (GDPR), Recital 32 and Article 7. Read at https://gdpr-info.eu/recitals/no-32/ and https://gdpr-info.eu/art-7-gdpr/
  - Court of Justice of the EU (2019, 1 October). Press release No 125/19, Judgment in Case C-673/17, Planet49. https://curia.europa.eu/jcms/upload/docs/application/pdf/2019-10/cp190125en.pdf
  - Nouwens, M., Liccardi, I., Veale, M., Karger, D., & Kagal, L. (2020). Dark Patterns after the GDPR: Scraping Consent Pop-ups and Demonstrating their Influence. CHI 2020, pp. 1-13. DOI 10.1145/3313831.3376321. https://arxiv.org/abs/2001.02479
- **What the source actually found:**
  - Recital 32: "Silence, pre-ticked boxes or inactivity should not therefore constitute consent", and a request must be "clear, concise and not unnecessarily disruptive to the use of the service". Article 7(3): "It shall be as easy to withdraw as to give consent."
  - Planet49: consent to cookies "is not validly constituted by way of a prechecked checkbox which that user must deselect to refuse his or her consent", whether or not the data are personal data; clicking to take part in a lottery is not consent to cookies, because consent "must be specific".
  - Nouwens et al.: of 680 sites in the UK top 10,000 using the five most common consent platforms, 32.5% used implied consent, counting as consent visiting the site (16.8%), navigating (6.2%), reloading (7.6%), scrolling or clicking (5.3%) or closing the banner (1.6%); 56.2% pre-ticked optional vendors or purposes.
- **Boundary conditions:** EU and UK law. Other jurisdictions differ; US privacy law generally has no equivalent opt-in rule. Strictly necessary storage does not need consent.
- **Design implication:** For EU and UK users, record consent only from an affirmative tap on an unticked control that names the purpose. Do not set tracking SDKs or non-essential cookies before that tap. Put "withdraw consent" in settings, reachable in no more taps than giving it took.
- **Verification:** GDPR text read on gdpr-info.eu (a secondary host of the official text; EUR-Lex itself was not fetched). Planet49: full press release PDF; the judgment itself was not opened. Nouwens et al.: full text PDF (arXiv).

## DP-10: In consent banners, put "Reject all" on the first layer, with the same prominence and the same number of taps as "Accept all"
- **Claim:** Removing "Reject all" from a consent pop-up's first page raised consent by 22-23 percentage points, and showing granular controls on the first page lowered it by 8-20 points. Half of sites in the 2019 scrape had no "Reject all" button at all.
- **Grade:** B. One controlled field experiment (small n) plus a large scrape with published method.
- **Sources:**
  - Nouwens et al. (2020), as DP-09.
  - Utz et al. (2019), as DP-08.
  - GDPR Article 7(3), as DP-09.
- **What the source actually found:**
  - Nouwens scrape: 50.1% of sites had no "reject all"; only 12.6% had one reachable in as few clicks as "accept all"; 74.3% of reject-all buttons were one layer deep. Only 11.8% of sites met three minimal requirements: explicit consent, rejection as easy as acceptance, no pre-ticked optional boxes.
  - Nouwens field experiment: 40 participants used a Chrome extension that injected eight consent designs into the sites they visited, for four days to three weeks. Removing "reject all" from the first page raised the accept rate by 22.0 points (95% CI 14.9 to 29.0) for the barrier design. Banner versus barrier made no difference. Participants clicked "more options" only 88 times (6.9%).
  - Utz: in the field, highlighting "Accept" in a confirmation-only notice raised clicks on it from 39.2% to 50.8% on mobile and from 21.1% to 26.9% on desktop.
- **Boundary conditions:** Nouwens is desktop Chrome with 40 participants, UK, 2019. Utz's data are mostly mobile but from one German site. Banners in native apps (consent SDKs) were not studied directly.
- **Design implication:** First screen of any consent prompt: "Accept all" and "Reject all" as buttons of the same size, colour weight and style, side by side or stacked with equal width, plus a "Choose" or "Settings" link. Rejecting takes one tap. No "X" that silently means accept. Re-test at narrow widths, where a second button is often pushed off-screen.
- **Verification:** Nouwens: full text PDF (arXiv). Utz: full text PDF (arXiv).
- **Material:** Material dialogs must never disable the dismissive action (MD-dialogs-14), which is consistent with equal access to "Reject". Material gives no consent-specific guidance.

## DP-11: Read your consent or opt-in rate as a measurement of your design, not of what users want
- **Claim:** The same visitors' "acceptance" ranged from under 0.1% to about 30% depending only on the defaults and emphasis of the notice. Most people accept the default or ignore the notice.
- **Grade:** B. Large field experiments with published method, replicated against an industry dataset.
- **Sources:**
  - Utz et al. (2019), as DP-08.
  - Nouwens et al. (2020), as DP-09.
- **What the source actually found:** Utz: interaction rates differed by position (bottom-left notices got the most interaction, 37.1% across devices); mobile visitors interacted more than desktop ones (the highest interaction rate, 55%, was for binary notices on mobile); defaults decided most outcomes (DP-08); the authors conclude "opt-out consent banners are unlikely to produce intentional/meaningful consent expression". Nouwens: granular choices on the first page reduced consent by 8-20 points.
- **Boundary conditions:** Web consent notices, Europe, 2018-2019. App permission prompts are different system dialogs (see NG-16).
- **Design implication:** Do not cite a high consent or opt-in rate as user preference in product decisions or to a regulator. If the business needs a measure of real preference, test a neutral design (nothing pre-selected, equal buttons) and use that rate.
- **Verification:** Utz: full text PDF. Nouwens: full text PDF.

## DP-12: Give "yes" and "no" equal visual weight in every prompt; do not use false hierarchy to steer the choice
- **Claim:** Making the option the business prefers bigger, coloured or a button while the alternative is a grey link (false hierarchy, visual interference) is the second most common dark pattern in popular Android apps and measurably shifts choices.
- **Grade:** B. Prevalence from a systematic audit; effect from a field experiment (Utz) on consent notices.
- **Sources:**
  - Di Geronimo et al. (2020), as DP-01.
  - Utz et al. (2019), as DP-08.
  - Mathur et al. (2019), as DP-01.
  - Regulation (EU) 2022/2065 (Digital Services Act), Article 25(3)(a). Read at https://www.eu-digital-services-act.com/Digital_Services_Act_Article_25.html
- **What the source actually found:** Di Geronimo: false hierarchy in 61% of apps, often in pop-ups where "the alternative that benefited the app was aesthetically favored" (for example a rating prompt favouring 5 stars). Utz: highlighting "Accept" raised acceptance by 11.6 points on mobile (DP-10). Mathur: visual interference on 24 sites. DSA Article 25(3)(a) names "giving more prominence to certain choices when asking the recipient of the service for a decision" as a practice the Commission may issue guidance on.
- **Boundary conditions:** Visual emphasis of a primary action is normal and useful when the person's own goal is that action. The problem is emphasis on the option that serves the business when the person is being asked for a decision.
- **Design implication:** In any prompt that asks for a decision (consent, upsell, rating, notification opt-in, plan choice), both options are buttons of equal size and contrast. A text link for the decline option, a decline label in grey under 4.5:1 contrast, or a decline placed where the thumb does not reach first are all defects.
- **Verification:** Di Geronimo, Utz, Mathur: full text PDFs. DSA Article 25: read on a secondary host of the regulation text; EUR-Lex blocked automated access.
- **Material:** Material forbids disabling a dialog's dismissive action (MD-dialogs-14) and limits dialogs to one confirming and one dismissing action (MD-dialogs-16); it does not address relative emphasis between them.

## DP-13: Write decline options in neutral words; never shame people for saying no (confirmshaming)
- **Claim:** Confirmshaming ("No thanks, I like paying full price") is common and raised acceptance modestly in a controlled experiment. Most people recognise it, unlike subtler patterns.
- **Grade:** B. One controlled experiment for the effect; a large crawl for prevalence; a survey for recognition.
- **Sources:**
  - Mathur et al. (2019), as DP-01.
  - Luguri & Strahilevitz (2021), as DP-04.
  - Bongard-Blanchy et al. (2021), as DP-03.
- **What the source actually found:** Mathur: 169 instances on 164 sites, mostly in email-for-discount pop-ups, with examples "No thanks, I hate saving money" and "No thanks, I hate fun & games". Luguri Study 2: confirmshaming 19.6% vs 14.8% control (p = 0.008), an effect the authors call "more modest" than hidden information. Bongard-Blanchy: confirmshaming was among the patterns most participants recognised.
- **Boundary conditions:** Web pop-ups and an online panel; no mobile-specific test. The effect is small, so the main reasons to avoid it are the user's experience and regulatory exposure rather than its power.
- **Design implication:** Label the decline option with a neutral verb phrase of the same form as the accept option ("Not now", "No thanks", "Skip"). No guilt, no sarcasm, no "Are you sure you want to miss out?" second step.
- **Verification:** Mathur: full text PDF. Luguri: full text via fetch tool (partial). Bongard-Blanchy: full text PDF.

## DP-14: Show countdowns, low-stock and "people are viewing" messages only when they are true and verifiable
- **Claim:** A crawl of 11,000 shopping sites found countdown timers that reset or offers that stayed after the timer expired, stock counts that fell on a schedule, and activity messages generated at random. US and EU regulators treat false urgency and scarcity as deception.
- **Grade:** B for the prevalence of fake urgency and scarcity (large systematic crawl with published method); C for the regulatory position.
- **Sources:**
  - Mathur et al. (2019), as DP-01.
  - Federal Trade Commission (2022), as DP-07.
  - Brignull, deceptive.design types, as DP-01.
- **What the source actually found:** Mathur: countdown timers on 361 sites (393 instances), of which 157 instances on 140 sites were deceptive (for example an offer "available even after the timer expires"); low-stock messages on 581 sites (632 instances), with 17 deceptive instances, 16 of which "decremented stock amounts in a recurring, deterministic pattern"; activity notifications on 264 sites, with 29 deceptive instances on 20 sites, most generated "in a random fashion". Brignull defines fake urgency as "a fake time limitation" and fake scarcity as "a fake indication of limited supply or popularity". The FTC report's first category is "Design Elements that Induce False Beliefs".
- **Boundary conditions:** Detection of deception needed repeat visits, so the deceptive counts are lower bounds. Websites, not apps.
- **Design implication:** A countdown must end the offer when it reaches zero, and must show the same deadline to every user and on every visit. A stock count must come from live inventory. A "12 people are looking at this" message must come from real session data. If you cannot show the data source for the message in code review, remove the message.
- **Verification:** Mathur: full text PDF. FTC report: full text PDF. Brignull page: read via fetch tool.

## DP-15: MYTH: "Countdown timers and scarcity messages reliably increase conversion"
- **Claim:** In the only controlled test found that isolated it, an "ACT FAST" countdown had no effect on acceptance of a paid offer, while social proof, hidden information and obstruction did. Their widespread use is not evidence that they work.
- **Grade:** F, split. F for "reliably increase conversion" in the one controlled test (B-level evidence, null result); D for other contexts such as retail sales, where no controlled test was found.
- **Sources:** Luguri & Strahilevitz (2021), as DP-04. Prevalence: Mathur et al. (2019), as DP-01.
- **What the source actually found:** Luguri Study 2: scarcity condition 14.3% vs 14.8% control, p = 0.78. The authors list countdown timers and the "recommended" label as the patterns that "did not significantly increase purchases". In the same study social proof gave 22.1% vs 14.8%. Mathur found countdowns on 361 of about 11,000 sites, showing how common they are, not that they work.
- **Boundary conditions:** One study, one product (a data-protection plan), one countdown design. A timer tied to a real sale on a product people already want could behave differently; that was not tested.
- **Design implication:** Do not add a countdown or scarcity banner on the claim that "urgency converts". If a real deadline exists, state the date in plain text (DP-14). If a team wants a timer, require a test that measures long-run outcomes (DP-06), not first-session conversion.
- **Verification:** Luguri: full text via fetch tool (partial). Mathur: full text PDF.

## DP-16: Make cancelling a subscription and deleting an account as easy as signing up, from inside the app
- **Claim:** Obstruction raised acceptance of an unwanted plan in a controlled experiment, hard-to-cancel flows and missing account deletion are common, and they are the subject of the largest dark-pattern enforcement actions to date. EU law, both app stores and Apple's HIG now require or ask for easy cancellation.
- **Grade:** B for the effect of obstruction (one controlled experiment) and its prevalence (systematic audits); C for the specific requirements (regulation, store policy, enforcement allegations).
- **Sources:**
  - Luguri & Strahilevitz (2021), as DP-04.
  - Gunawan et al. (2021), as DP-02.
  - Mathur et al. (2019), as DP-01.
  - Di Geronimo et al. (2020), as DP-01.
  - Federal Trade Commission (2025, 25 September). FTC Secures Historic $2.5 Billion Settlement Against Amazon. https://www.ftc.gov/news-events/news/press-releases/2025/09/ftc-secures-historic-25-billion-settlement-against-amazon
  - Federal Trade Commission (2023, June). FTC Takes Action Against Amazon for Enrolling Consumers in Amazon Prime Without Consent and Sabotaging Their Attempts to Cancel. https://www.ftc.gov/news-events/news/press-releases/2023/06/ftc-takes-action-against-amazon-enrolling-consumers-amazon-prime-without-consent-sabotaging-their
  - Digital Services Act Article 25(3)(c), as DP-12.
  - Google Play subscriptions policy, as DP-07.
- **What the source actually found:**
  - Luguri: obstruction 23.6% vs 16.7% control (p < 0.001).
  - Gunawan: "no account deletion" in 77% of services, more in apps (DP-02). Di Geronimo: no logout or no account deletion in 41% of apps. Mathur: "Hard to Cancel" on 31 sites, for example cancellation only by calling customer service, disclosed only in a terms PDF.
  - FTC v. Amazon: the FTC alleged non-consensual Prime enrolment and a cancellation flow that sent people through several pages of offers before "Only after clicking through these pages could consumers finally cancel". Settlement: $1 billion civil penalty and $1.5 billion in refunds to about 35 million consumers; Amazon must give a "clear and conspicuous button" to decline Prime and let people cancel by the same method they used to sign up. Amazon admitted no wrongdoing. The "Iliad" name for the flow is attributed by the FTC page to media reporting.
  - DSA 25(3)(c): "making the procedure for terminating a service more difficult than subscribing to it".
  - Google Play: apps must "clearly disclose how a user can manage or cancel their subscription" and include "an easy-to-use, online method to cancel"; a missing manage-and-cancel link in account settings is a listed violation.
- **Boundary conditions:** App-store subscriptions can always be cancelled in the system's subscription settings, but users often look inside the app first. Enforcement actions are allegations settled without admission, not findings.
- **Design implication:** Put "Manage subscription" in the app's account or settings screen, one level deep, opening the system subscription sheet (iOS) or Play subscription centre (Android) or your own one-screen flow. Cancellation takes no more taps than subscribing did. At most one retention screen, with "Cancel subscription" as an equal-weight button on it. Never require a call, chat or email to cancel something bought in an app. If an account can be created in the app, it can be deleted in the app.
- **Verification:** Luguri: full text via fetch tool (partial). Gunawan, Mathur, Di Geronimo: full text PDFs. FTC press releases (2023, 2025): read via fetch tool; the complaint itself was not opened. DSA: secondary host. Google Play policy: read via fetch tool.
- **Apple HIG:** Apple says to "always make cancelling an auto-renewable subscription easy" because a buried manage action makes subscribers "feel they're being discouraged or prevented from canceling" (HIG-apple-in-app-purchase-39), to support management in the app with a summary and renewal date (HIG-apple-in-app-purchase-35, -36), and to support real account deletion, not deactivation, started in the app (HIG-managing-accounts-11, -13). Apple also suggests reminding cancelling users what they lose and offering a discount (HIG-apple-in-app-purchase-38), with no reason stated; keep that to one screen with an equal-weight cancel button, or it becomes the obstruction this entry describes.

## DP-17: MYTH: "US federal law now requires 'click to cancel' for subscriptions"
- **Claim:** The FTC's 2024 "Click-to-Cancel" amendment to the Negative Option Rule was vacated by a federal appeals court in July 2025, days before it took effect, on procedural grounds. As of December 2026 the FTC has only published an advance notice of new rulemaking. Easy cancellation is still required in many cases by other law: ROSCA, the FTC Act, state auto-renewal laws, EU law (DP-16) and store policy.
- **Grade:** F. The claim is contradicted by the court decision and the FTC's own rule page (grade C sources).
- **Sources:**
  - Federal Trade Commission (2024, 16 October). Federal Trade Commission Announces Final "Click-to-Cancel" Rule. https://www.ftc.gov/news-events/news/press-releases/2024/10/federal-trade-commission-announces-final-click-cancel-rule-making-it-easier-consumers-end-recurring
  - Federal Trade Commission. Negative Option Rule (rulemaking timeline). https://www.ftc.gov/legal-library/browse/rules/negative-option-rule
  - Greenberg Traurig (2025, July). Eighth Circuit Vacates FTC's Click-to-Cancel Rule. https://www.gtlaw.com/en/insights/2025/7/eighth-circuit-vacates-ftcs-click-to-cancel-rule
  - Jones Day (2026, May). FTC Revives Click-to-Cancel Rule: New Risks for Subscription Businesses. https://www.jonesday.com/en/insights/2026/05/ftc-revives-clicktocancel-rule-new-risks-for-subscription-businesses
- **What the source actually found:** The final rule was announced on 16 October 2024 (published as 16 CFR Part 425 on 15 November 2024) and would have required cancellation as easy as sign-up. The Eighth Circuit vacated it on 8 July 2025, holding that the FTC "failed to comply with procedural requirements governing its rulemaking"; it "would have become effective as of July 14, 2025". The FTC's rule page lists a February 2026 notice revising the rule to conform to court decisions and an advance notice of proposed rulemaking published on 13 March 2026; no proposed or final rule is listed after it. Jones Day reports comments closed on 13 April 2026 and calls the vacatur "not on the merits". Both law firms note that ROSCA, Section 5 of the FTC Act and state automatic-renewal laws (more than half the states) still apply.
- **Boundary conditions:** Status as of December 2026; check the FTC rule page before relying on it. This is about the US federal rule only.
- **Design implication:** Do not cite "the FTC click-to-cancel rule" as a current requirement. Build easy cancellation anyway (DP-16): it is required by Google Play, asked for by Apple, required by the DSA for EU online platforms, and expected under ROSCA and state laws.
- **Verification:** FTC 2024 press release: search summary of the FTC page only (page not opened directly). FTC rule page: read via fetch tool. Greenberg Traurig and Jones Day: read via fetch tool. The Eighth Circuit opinion itself was not opened.

## DP-18: Ask once, accept "no", and do not ask again for the same thing on a schedule (nagging)
- **Claim:** Nagging, repeated interruptions asking for ratings, permissions, sign-up or upgrades, is the most common dark pattern found in popular Android apps. EU law now names repeat requests for a choice already made. No controlled study of nagging's effect on behaviour was found.
- **Grade:** C, split. B for prevalence (systematic audit); C for the harm and the rule (regulation, platform guidance, expert consensus; no controlled effect data found).
- **Sources:**
  - Di Geronimo et al. (2020), as DP-01.
  - Gray et al. (2018), as DP-01.
  - Digital Services Act Article 25(3)(b), as DP-12.
  - Apple. App Review Guidelines 3.2.2(x), as DP-07.
- **What the source actually found:** Di Geronimo: nagging was the most frequent subcategory; "Most apps (55%) interrupted the users in some way, to ask permissions, rate their product, or to show Ads". Gray et al. give an Instagram example where a notification prompt offered "no opportunity to permanently dismiss the message". DSA 25(3)(b): "repeatedly requesting that the recipient of the service make a choice where that choice has already been made". Apple 3.2.2(x): apps "must not force users to rate the app, review the app, download other apps" to get functionality.
- **Boundary conditions:** A single, well-timed reminder is not nagging. The line between a reminder and a nag is a judgement; the DSA applies only to online platforms (DP-21).
- **Design implication:** Every prompt that can be declined has a permanent "No" (or "Don't ask again") honoured for at least the life of the install, unless the person changes context (for example opens the feature that needs the permission). No re-ask on next launch or on a timer. Cap upgrade prompts to points where the person hits a real limit. See NG-19 for rating prompts and NG-21 for tips.
- **Verification:** Di Geronimo, Gray: full text PDFs. DSA: secondary host. Apple guidelines: read via fetch tool.
- **Apple HIG:** Apple says not to interrupt a task to ask for a rating (HIG-ratings-and-reviews-03) and to use alerts sparingly because they interrupt (HIG-alerts-01).
- **Material:** If someone dismisses the notification priming screen, do not show the system permission dialog (MDA-notifications-17); do not interrupt a task to ask "are we doing a good job" or send re-engagement notifications with no value (MDA-notifications-21, MDA-notifications-20).

## DP-19: Label ads and sponsored content with the word "Advertisement" or "Sponsored", placed where the eye lands, not as a faint tag at the top
- **Claim:** In two controlled experiments, few readers recognised native advertising as advertising; the words "advertising" or "sponsored" and a disclosure in the middle or bottom of the content raised recognition compared with vaguer labels such as "brand voice" or "presented by", and with a top position. Disguised ads are a recognised dark pattern and an FTC enforcement category.
- **Grade:** B. One peer-reviewed article with two controlled experiments; abstract read, numbers from the university's press release.
- **Sources:**
  - Wojdynski, B. W., & Evans, N. J. (2016). Going Native: Effects of Disclosure Position and Language on the Recognition and Evaluation of Online Native Advertising. Journal of Advertising 45(2), 157-168. DOI 10.1080/00913367.2015.1115380
  - University of Georgia News (2015). Despite growth, native advertising is still difficult for consumers to recognize. https://news.uga.edu/native-advertising-research-2015/
  - Federal Trade Commission (2022), as DP-07.
  - Di Geronimo et al. (2020), as DP-01.
- **What the source actually found:** Abstract: "middle or bottom positioning and wording using 'advertising' or 'sponsored' increased advertising recognition compared to other conditions, and ad recognition generally led to more negative evaluations"; visual attention mediated the position effect. Press release: Study 1, 242 participants, 12 versions of the ad varying wording and position; 17 of 242 (7%) identified it as advertising. In Study 2 (eye tracking) 17% did; 40% looked at a top label, 90% at a middle label, 60% at a bottom label; "advertising" or "sponsored content" made identification seven times more likely than "brand voice" or "presented by". FTC: disguised ads are "deceptive when they mislead consumers into believing they are independent, impartial, or not from" the advertiser. Di Geronimo lists disguised ads as a class found in apps.
- **Boundary conditions:** News articles on desktop, US participants, 2015. Not tested in app feeds, games or mobile ad units such as fake close buttons.
- **Design implication:** In feeds and search results, label each paid item with the word "Ad", "Advertisement" or "Sponsored" in text at body size and at least 4.5:1 contrast, adjacent to the item's title, not only an icon or a top-corner tag. Ads must not use the same card style, buttons or system-like dialogs as organic content; an ad's close control must close it.
- **Verification:** Wojdynski & Evans: abstract only (via OpenAlex; Taylor & Francis returned 403); per-condition numbers from the UGA press release, cross-checked with ScienceDaily's report. FTC report: full text PDF. Di Geronimo: full text PDF.

## DP-20: Default data collection and sharing to off, and never put a persuasion screen in front of the system permission or tracking prompt (privacy zuckering)
- **Claim:** Tricking people into sharing more data than they intend ("privacy zuckering", now Brignull's "forced action" and related types) is common in apps, and defaults drive what people end up sharing (DP-08). Apple and Google prohibit or restrict screens that steer the system tracking and permission prompts.
- **Grade:** C. Platform rules and a regulator's staff report; the underlying effect of defaults is graded in DP-08.
- **Sources:**
  - Di Geronimo et al. (2020), as DP-01.
  - Federal Trade Commission (2022), as DP-07.
  - Apple. App Review Guidelines 5.6, as DP-07.
- **What the source actually found:** Di Geronimo: the most common cause of privacy zuckering was privacy conditions accepted on tapping a button or continuing registration, with the terms in small, hard-to-find labels. FTC report Section IV, "Design Elements that Obscure or Subvert Privacy Choices", covers default settings that make data collection "difficult to avoid" (the Vizio smart-TV case). Apple 5.6: apps should never "force them to share unnecessary data" or "engage in any other manipulative practices".
- **Boundary conditions:** Some data are needed to provide the service; this entry is about optional collection and sharing. The rules on pre-prompt screens are Apple's and apply to iOS.
- **Design implication:** Optional data sharing (analytics beyond the essential, ad personalisation, contact upload, location history) starts off and is offered at the point of use with a plain reason. A pre-prompt before the system dialog has one button labelled "Continue", no incentive, and no image that imitates the system alert. Never ask for contacts, location or tracking at first launch unless the core function needs it (see NG-16 and FI-20).
- **Verification:** Di Geronimo: full text PDF. FTC report: full text PDF. Apple guidelines: read via fetch tool.
- **Apple HIG:** Apple says a pre-alert screen must have one button titled "Continue" or "Next" rather than "Allow" (HIG-privacy-13), no custom screen that could "confuse or mislead" may precede the tracking alert (HIG-privacy-16), and incentives or images of the alert cause rejection (HIG-privacy-17). It asks for access only to data actually needed (HIG-privacy-02).
- **Material:** Android notification opt-in should come after dismissible priming that explains the benefit and what declining means (MDA-notifications-16); settings defaults should be neutral and low-risk (MDA-settings-05).

## DP-21: In the EU, treat deceptive or manipulative interface design on an online platform as unlawful under DSA Article 25
- **Claim:** The Digital Services Act bars providers of online platforms from designing interfaces that deceive or manipulate users or otherwise undermine their ability to make free and informed choices, and lets the Commission issue guidance on prominence, repeated requests and cancellation. The Commission's first DSA fine, in December 2025, found X's paid blue checkmark to be deceptive design.
- **Grade:** C. Regulation text and an enforcement decision; no data on effects.
- **Sources:**
  - Regulation (EU) 2022/2065 (Digital Services Act), Article 25. Read at https://www.eu-digital-services-act.com/Digital_Services_Act_Article_25.html
  - European Commission (2025, 5 December). Commission fines X EUR 120 million under the Digital Services Act. https://digital-strategy.ec.europa.eu/en/news/commission-fines-x-eu120-million-under-digital-services-act
- **What the source actually found:** Article 25(1): "Providers of online platforms shall not design, organise or operate their online interfaces in a way that deceives or manipulates" recipients of the service, or that otherwise undermines their ability to make free and informed decisions (paraphrased; the full sentence was not quoted by the host). 25(2): it does not apply to practices covered by the Unfair Commercial Practices Directive or the GDPR. 25(3) lists (a) prominence of choices, (b) repeated requests for a choice already made, (c) "making the procedure for terminating a service more difficult than subscribing to it". The Commission found that "X's use of the 'blue checkmark' for 'verified accounts' deceives users" and that this "violates the DSA obligation for online platforms to prohibit deceptive design practices"; the press release does not name the article.
- **Boundary conditions:** Applies to providers of online platforms as the DSA defines them, not to every app; the definitions article and the application date were not read for this entry, so check whether your service is in scope. Practices covered by consumer law or the GDPR are dealt with under those laws instead, which still prohibit many of the same designs (DP-09).
- **Design implication:** If the service is an online platform under the DSA and serves EU users, review DP-10, DP-12, DP-16 and DP-18 as legal requirements, not only design advice. Labels that imply verification, safety or endorsement (badges, ticks, "verified") must reflect a real check.
- **Verification:** DSA text: read on a secondary host of the regulation text; EUR-Lex blocked automated access, and Recital 67 was not read. Commission press release: read via fetch tool; the decision itself was not opened.

## DP-22: Follow App Store and Google Play subscription rules, and guard every charge with an explicit confirmation that cannot be triggered by accident
- **Claim:** Both stores remove apps that trick users into subscriptions or purchases, require clear terms, and Google lists specific UI violations. The FTC's $245 million Fortnite order shows the cost of purchase buttons that charge on a single, mistimed press.
- **Grade:** C. Store policy and an enforcement order based on allegations.
- **Sources:**
  - Apple. App Review Guidelines 3.1.2 and 5.6, as DP-07.
  - Google Play subscriptions policy, as DP-07.
  - Federal Trade Commission (2022, December). Fortnite Video Game Maker Epic Games to Pay More Than Half a Billion Dollars over FTC Allegations of Privacy Violations and Unwanted Charges. https://www.ftc.gov/news-events/news/press-releases/2022/12/fortnite-video-game-maker-epic-games-pay-more-half-billion-dollars-over-ftc-allegations
- **What the source actually found:** Apple 3.1.2(a): "Apps that attempt to scam users will be removed", including apps that "trick users into purchasing a subscription under false pretenses or engage in bait-and-switch"; subscriptions must last at least seven days. Apple 5.6: apps should never "trick them into making unwanted purchases". Google Play does not allow "deceptive or manipulative purchase experiences", and lists "Multiple screens in the purchase flow that lead users into accidentally clicking the subscribe button" and promotions that do not show content is available without a subscription. FTC on Epic: "counterintuitive, inconsistent, and confusing button configuration" charged players "based on the press of a single button", including while waking the game from sleep, during loading screens and when pressing a button next to "preview"; the order requires $245 million in refunds, bars charging "through the use of dark patterns" or "without obtaining their affirmative consent", and bars locking accounts of people who dispute charges.
- **Boundary conditions:** Store policies are enforced at review and change often; check the current text. The Epic case concerned a console and mobile game with many child players.
- **Design implication:** Use the platform purchase sheet unmodified for every charge. Never place a purchase button where a navigation, preview or dismiss button was a moment earlier, or where a press that wakes or advances the app could land. A paywall that blocks use must show how to continue without paying if free use exists, and must have a visible close control. Keep the purchase flow to the screens needed; no step that moves "Subscribe" under the thumb's last tap position.
- **Verification:** Apple guidelines: read via fetch tool (whole page in two parts). Google Play policy: read via fetch tool. FTC Epic press release: read via fetch tool; the complaint and order were not opened.
- **Apple HIG:** Apple says to use the default purchase confirmation sheet "to help prevent accidental purchases" and not to modify or imitate it (HIG-apple-in-app-purchase-07), and to put the subscription name, duration, billing amount and terms on the sign-up screen (HIG-apple-in-app-purchase-24).
