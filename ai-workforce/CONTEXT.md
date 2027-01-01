# AI Workforce — Living Context

> **Purpose of this file:** persistent memory for Meredith's AI workforce project.
> Any Claude session working on the workforce should read this first and update it
> before finishing (add a changelog entry at the bottom). The org chart itself is
> `org-chart.html` in this folder, published as a private artifact:
> https://claude.ai/code/artifact/bb683075-62b0-40bb-8872-990d9ca4a0ea

## Who / what this serves

- **Meredith Bledsoe** (bledsml@gmail.com; secondary: meredithbledsoesf@gmail.com);
  birthday **Aug 14**. Landlord insurance for the TN cabin: **Obie**.
- Works at **Google** (compensation/refresher analysis done Aug 2026; open to
  watching roles at target companies — list not yet defined, ask her).
- **Properties:** Tennessee cabin "**Firefly Cottage**" at 4325 New Pioneer Trail
  (refinance loan #265502580 researched Jul 2026), Kentucky house "**The Old
  Kentucky Estate**" (closed ~May 2026; live on Airbnb as of Aug 2026 — first
  three bookings landed Aug 16–17 totaling ~$6.7k), family stays at "Mom's
  cabin" (arrival checklist built Jul 2026). Uses **Hospitable** ($59/mo) for
  short-term-rental management.
- **Dog:** George. Grooming-slot watcher already built (`grooming-watcher/` in
  this repo). Chewy Autoship for his supplies.
- **Health goals:** daily protein target with effortless logging; wants Oura ring
  + Apple Watch data incorporated; supplements/skincare on an intentional schedule.
- **Ventures:** full portfolio in `ventures/README.md` — **Confetti Confessions**
  (the confetti brand for Etsy); **Haven** (pitch deck + app prototype artifacts
  built); Becky's workstream (mini-workforce for her business, unscoped);
  **skills to sell to companies** (brainstorm in `ventures/skill-ideas.md`);
  Etsy invite auto-poster (built, PR #22); Penny name retired (taken; the name
  conversation resurfaced when naming the CoS — Jamal won); shoe-sanitizer patent
  scan done; time-tracking app (PR #21).

## The workforce (v2, Aug 12 2026)

Chief-of-staff routes six departments. Full detail in `org-chart.html`.

| Dept | Agents |
|---|---|
| Properties | refi-watcher, maintenance-scout, guest-prep |
| Finance | goal-watcher, expense-tracker, tax-strategist, receipt-filer |
| Career | comp-analyst, job-scout, application-drafter |
| Health | protein-tracker, wearable-sync, supplement-planner |
| Ventures | listing-poster (built), confetti-studio, becky-ops, skill-forge, market-researcher, pitch-builder |
| Home & Admin | grooming-watcher (built), appointment-scheduler, subscription-manager, calendar-auditor, inbox-triager, deal-hunter |

**Status:** chief of staff is HIRED and named **Jamal** (Meredith's choice,
Aug 12 2026). Routine `trig_01GiRiodoPt2ExUdXLcFEFh2`, weekdays 12:00 UTC
(7am Nashville during CDT; shifts to 6am when CST returns — ask Meredith if
she wants it moved to `0 13 * * 1-5` in November). It fires into session
"AI workforce setup proposal" (session_01TwEy1519jPm3u89hDAJmoe), which holds
the Gmail + Google Calendar connectors; the brief folds in inbox-triager,
calendar-auditor, and a Monday subscription-manager pass. If a fired run finds
Gmail tools unavailable, tell Meredith to recreate the routine from the
claude.ai Routines UI with connectors attached (org blocks storing connectors
on triggers created in-session).

Next hires: protein-tracker + goal-watcher (Week 2–3), then refi-watcher and
job-scout; ventures run as scoped projects.

## Subscription audit (Gmail, ~6 months, run Aug 12 2026)

Active: Chewy Autoship (monthly, George), Dermstore EltaMD SPF + cleanser (new
Aug 6), LMNT (~bimonthly), Apple News+ ($12.99/mo), Bloomberg, Marina Run Club
($20/mo), Ring Protect (trial started Jul 22 → converts ~Aug 21), Amazon
Unlimited Grocery Delivery, Hospitable, Bumble Premium (on sf@ address).
New Aug 12: **ChatGPT Plus** ($20/mo, subscribed overnight — flagged in the
Aug 12 brief to confirm intentional).
New Aug 16–17 (Monday watch): **NYT subscription** (welcome email Aug 16),
**Hospitable invoice $59 "Payment Due"** (verify autopay), **Target Circle 360**
membership observed. PG&E on autopay ($95.84 due 9/4, no action).
Aug 24 (Monday watch): **Starlink $140/mo** (cabin internet, autopay, renews
20th). **Ring trial presumed converted Aug 21** — no cancellation seen; verify
the charge and decide keep/cancel. Chewy card fix still unconfirmed (order
ships Aug 26 — watch for ship/fail email).
Aug 25: Sevier Electric RESOLVED — autopaid $240.09 (it does have autopay).
Open items: Elite Cabin Care $585 (invoice 3842-2, re-issued, open since
Aug 12); Goosehead DocuSign unsigned; TN Dept of Revenue correspondence for
**MGB INVESTMENTS LLC** (her TN entity — sales & use tax, read via TNTAP);
Maui unwind unconfirmed (UA1750/A3QEP4 + Hertz L680E9885C7).
Canceled/ending: Sephora Same-Day Unlimited (Feb), Tractive (cancel requested
June — confirm it ended).

**Action flags raised:** Ring presumed converted Aug 21 (verify charge/decide).
Chewy RESOLVED Aug 26 — order shipped, card working.
Sep 21 (Monday watch): **Elatia Abate LLC 2nd-round coaching** — Stripe invoice
#D102YKEL-0002, paid in 3 installments (now / by Oct 5 / by Nov 1) + NDA
DocuSign to sign. **Cymbiotika** supplement order CYM3037382 (check if
autoship). Hospitable $59 + PriceLabs $34.98 recurring as known. No failed
payments seen this week; Chewy Autoship still unresolved since Sep 17 cancel.
Sep 28 (Monday watch): **Netflix $19.99/mo via PayPal** observed (add to
inventory). Target Circle 360 monthly renewed; iCloud+ receipt; Bumble
Premium notice. Apple News+ still expiring Oct 8; Raya decision outcome
unknown (expired ~Sep 27). SF Chronicle confirmed gone. No failed payments.
Chewy STILL unresolved — George's supplies gap ~2 weeks now.
Oct 5 (Monday watch): NEW — **Peloton membership** ("You're in!" Oct 4) +
monthly highlights; **Audible active** (3 unused credits — use or pause);
**UCSF payment plan $193.62/mo** autopay (Visa …3996); AppleCare+ monthly.
Apple News+ decision window closes Oct 8. No failed payments this week.
Oct 12 (Monday watch): NEW — **Snapchat+ Lens+ $5.99/mo** (confirmed
Oct 10, trial converts monthly). PriceLabs $34.98 charges Oct 13 (normal).
No failed payments this week.
Dec 28 (Monday watch): **OpenSnow $49.99 FAILED Dec 24** (dying-card
cluster: Liberty Mutual, Economist, OpenSnow). Liberty Mutual's
fix-by date (Dec 26) has now PASSED with no confirmation either way —
verify George's coverage didn't lapse. Netflix $19.99 via PayPal Dec
28 (normal). Target Circle 360 monthly renewed + "renews again soon"
notice. Apple iCloud receipt Dec 27. Eight Sleep renews Jan 18.
Coming up: PG&E $373.54 Jan 4, Nelnet $345.99 Jan 5, GEICO renters
Jan 11, Tesla FSD cancel-by Jan 13. One-offs: Hertz final charges
in; Zelle $1,297.50 to Charles Wells (Firefly plumbing). Airbnb
payouts $1,661.27 + $2,490.05 landed this week.
Dec 21 (Monday watch): **Starlink charged $166.00 on Dec 20 (was
$140/mo)** — statement 12/20–1/19; check what pushed it up (Mini
service?). **Google One flag CLOSED, replaced: she UPGRADED to Google
AI Pro (5 TB)** — Google Play charge Dec 19; cancellation is moot,
new recurring cost in the inventory. Eight Sleep Autopilot renews
Jan 18 (reminder received). **Economist payment method STILL failing**
("action needed" again Dec 18). Liberty Mutual fix-by date Dec 26
unchanged. New one-off bills (not subscriptions): Blessed Cleaning
invoice 26377011 **$850** (Dec 1–15 cleans), Above All Mechanical
invoice i6185 (KY, amount in attachment), SFAMC vet invoice 1894361
(George). Airbnb payout $1,281.02 → MGB checking. No other new
trials/renewals or failed payments.
Dec 14 (Monday watch): **Tesla FSD mystery CLOSED — subscription
auto-RENEWED Dec 13–Jan 13** (it is active and billing; cancel before
Jan 13 if unwanted). Premium Connectivity converts from trial today
as she arranged. Tesla lease $539.27 initiated. TWO NEW subscriptions
for the inventory: **PriceLabs Dynamic Pricing $34.98/mo** (recurring
payment succeeded) and **Lovable Labs** (receipt #2883-6504-3375).
Wells Fargo hid 13-month-inactive Bill Pay payees. No failed
payments. Still open: Google One cancellation + Capital One's flagged
recurring charge (possibly the PriceLabs or Lovable charge — one
statement look settles it).
Dec 7 (Monday watch): another quiet subscription week — no new
recurring charges, trials converting, or failed payments in 72h.
One-offs: Costco refunded order 1327654617 (the Kindle-era return);
Fullscript supplement orders; **Blessed Cleaning invoice reminder —
payment DUE** (QuickBooks). Vendors circling Firefly: pest-control
rate question (Jimmie the Bug Man), a POOL PROPOSAL from STR Revenue
Builders, Marque Media marketing pitch — all awaiting her call.
Still unverified: Google One cancellation, Tesla FSD charge, Capital
One's flagged recurring charge.
Nov 30 (Monday watch): quiet week for subscriptions — no new
recurring charges, trials, or failed payments seen in 72h. Money
movement is all one-off: Costco refunded two orders (1302064337,
1300492027), Amazon issued a wave of advance refunds on returned KY
decor (neon signs, frames, serving ware), United refunded the
canceled JAX/DEN/RNO itinerary (received Nov 27). Still unverified:
Google One cancellation, Tesla FSD charge, Capital One's flagged
recurring charge — one statement review clears all three.
Nov 23 (Monday watch): NEW charge: **AirDNA LLC subscription** (Stripe
receipt #2911-3677) — add to inventory (STR data tool). Starlink
$140.00 autopaid Nov 20 (TN cabin). Hospitable $59 paid Nov 17.
Barefaced $40/3-mo renewal date (Nov 18) passed — assume charged.
**Sevier Electric "Due Date Alert"** — bill due, check autopay went
through. No failed payments seen. Still unverified: Google One
cancellation (deadline passed Nov 8) and Tesla FSD charge — one card
check clears both.
Nov 16 (Monday watch): TESLA RESOLVED — **Premium Connectivity trial
EXPIRED uncharged Nov 14, then she re-subscribed deliberately (new cycle
starts Dec 14)**; no FSD charge email seen (check card once). NEW/renews:
**Barefaced toning pads $40/3-mo renews Nov 18**; AppleCare+ MacBook
ANNUAL renewal notice; **Homesite Insurance renewal payment needed**
(home policy — ties to the insurance-restart flag, act before lapse);
PG&E $173.88 autopay 12/4; Recology $290.48 was due Nov 15; Chewy
Autoship review notice (Chewy working again). No failed payments.
Nov 9 (Monday watch): AppleCare+ monthly renewed; **Zepbound ordered via
Amazon Pharmacy (NEW recurring med — note cost when visible)**; Vevye +
Bupropion refills due; Nordic Naturals order shipped (supplement).
**Google One Basic deadline (Nov 8) PASSED with no cancellation email
seen — verify she canceled or flag the double-charge.** Tesla FSD +
Premium Connectivity bill THIS FRIDAY Nov 13. Airbnb: Norway trip booked
(Sylte, May 3–7 2027) with one canceled res + refund in the same hour
(rebooking churn, watch the refund lands). No failed payments.
Nov 2 (Monday watch): NEW — **Build STR Wealth** paid via Stripe
(#1661-8529 — course/membership, amount TBD); **Ring 24/7 Continuous
Recording add-on** active + trial converted ~Oct 31; Fullscript autoship
charged; Helpmyze recurring order OUT OF STOCK (supplement gap — find
alternative). **DEADLINES THIS WEEK: Google One Basic cancel by Nov 8;
Tesla FSD paid sub + Premium Connectivity both bill Nov 13.** No failed
payments. DST note: brief now lands 4am PT — offer to move cron to
`0 14 * * 1-5` (6am PT) or `0 15` (7am PT) stands.
Oct 26 (Monday watch): NEW — **Anthropic (Claude) subscription receipt**
#2642-3963-8277 (amount TBD — add to inventory); **Sonic internet** autopay
scheduled; Google AI Pro active (Basic 100 GB still needs canceling by
Nov 8). Sevier Electric AUTOPAID $221.67 ✅ (Oct-25 due-date scare closed).
No failed payments this week.
Oct 19 (Monday watch): NEW — **Facetune $77.99/yr** auto-renews soon (her
own Day Ahead brief flagged it — decide keep/cancel); **Allie's AI Agent
Mastermind** enrollment (Wk1 session Oct 20 — likely a paid cohort, add
price when seen); **Amazon Pharmacy Vevye** (dry-eye Rx; ships Oct 20 —
likely the iVIZIA substitute); Bay City Paws August invoice paid via
Venmo ($352, Amber Perez). PG&E $127.97 autopay 11/5. No failed payments.

## Recurring appointments to systematize

House cleaning, eyebrows, car detailing, George's grooming cadence. No vendors/
cadences captured yet — appointment-scheduler's first task is to collect them.

## Constraints & preferences

- Meredith approves anything outward-facing: purchases, cancellations,
  applications, bookings. Agents draft/watch/flag only.
- Protein logging must be genuinely easy (message me → I do the math).
- Oura has a personal-token API; Apple Watch data comes via Apple Health export
  (no direct connector) — wearable-sync should start with whatever is lowest
  friction.
- Claude Code sessions history is visible only as titles/summaries, not full
  transcripts; claude.ai app chats aren't accessible from here. This file is the
  substitute — keep it current.

## Where things live

- This repo (`bledsml/file-Users-meredithbledsoe-Downloads-org_chart.html`):
  grooming-watcher (root `grooming-watcher/`), ride-compare app (`index.html`),
  this folder.
- Branches carry past outputs: Etsy auto-poster (PR #22), time tracker (PR #21),
  Haven deck, cabin checklist, etc.
- Artifacts: org chart (link above), Haven deck + prototype.

## Notes from Jamal's runs

- **Meredith is San Francisco-based** (calendar TZ America/Los_Angeles; Olympic
  Club, Marina Run Club). The TN cabin is named **Firefly Cottage** (Elite Cabin
  Care cleans it; Plumber In A Box services it; guest turnovers appear as
  "Departure Clean" calendar events). Brief currently fires 12:00 UTC = 5am PT —
  offered to move to 7am PT (`0 14 * * 1-5`); awaiting her word.
- GitHub "Run failed: grooming-watcher.yml — No jobs were run" emails on branch
  pushes are expected noise (cloud cron disabled); ignore.

## Changelog

- **2026-12-28 (Mon):** PLOT TWIST weekend: she did NOT fly home Dec
  26 — a **plumbing emergency at Firefly** pulled her to Tennessee.
  Trail: Hertz returned Dec 27 (statement + receipt in); Courtyard
  Kodak-Sevierville Dec 26 + Courtyard Louisville Airport Dec 27
  folios; **Zelle $1,297.50 to Charles Wells "Plumbing maintenance
  at 4325 New Pioneer"** — the drain issue is FIXED and paid. United
  issued flight credits for the unused Dec 26 legs; new ticket
  TODAY: **UA 3520 Louisville → Chicago, UA 638 ORD → SFO, lands
  3:35pm PT**. Then **UCSF video visit 4:15pm PT (Lindsay Orbeta,
  Sports Med) — she lands 40 min before; join from the car (must be
  in CA — she will be)**. TN Tax Return reminder event fired today —
  file on TNTAP. George still with Amber (planned return was the
  26th) — confirm pickup. Liberty Mutual Dec 26 deadline PASSED, no
  confirmation — verify coverage. Monday watch updated (OpenSnow
  failed; Netflix/Target/Apple normal). STR: Misty 5-star; Stacy in
  Firefly thru Dec 31 (same-day turnover w/ Marshall Williams);
  Donna → Distiller's Dec 30; payout $1,661.27. Andrew Quillen
  recovering, re-engaging. Smilin Dogs warns of WhatsApp phishing in
  their name — don't confirm bookings via WhatsApp. Airbnb new-
  device login (Chrome/macOS) — hers to confirm.
- **2026-12-25 (Fri, Christmas):** Return trip CHANGED — new United
  receipt Dec 25: now **JAX → Washington-IAD (UA 1304, 11:43am ET) →
  SFO (UA 2862), landing ~5:50pm PT Sat Dec 26** (was a direct-ish
  11:43am routing; Hertz return 9:45am ET unchanged). NEW failed
  payment on the dying card: **OpenSnow $49.99** — joins Liberty
  Mutual (due TOMORROW Dec 26) and Economist. **Plumbing problem in
  Jacksonville**: she posted a Thumbtack drain-repair request; Rooter
  Express of Jax (4.5★) and Superior Plumbing (4.8★) both replied —
  pick one. Second Zelle to Iurii Navozov ($75 Dec 24, after $80 Dec
  22) — looks like a regular vendor, treating as hers. Today: 1:1s
  8:30/9:00 PT (holiday-optional), **COVID vaccine 7:30pm ET CVS
  1190 Dunn Ave**. STR: Candace → Distiller's Dec 26–29; Stacy →
  Firefly Dec 27–31; Shane Jan 3–5. SR Electric autopay $245.43
  posted; Sonic autopay scheduled; bupropion delivered to SF home;
  Walmart return pickup Mon Dec 28 (forwarded to Jen). George: Amber
  has him through Dec 25 — pickup on return. Flags: Liberty Mutual
  Dec 26, TN tax unconfirmed, demand letter Dec 31, DeJoy $2,650,
  Lawn Barber $200, Blessed $850, Above All i6185, Homesite renewal
  (call before paying).
- **2026-12-24 (Thu, Christmas Eve):** **Heather Price (Rate
  Insurance) sent the Homesite RENEWAL INVOICE** — her email offers
  to process a cancellation if the property was sold; this is the
  opening to resolve the duplicate-TN-policy question (reply to
  Heather / call Homesite 1-844-621-1035 BEFORE paying). Sedgwick
  calls today 8:00am PT / 11am ET. Work calls 1:15 + 2:45pm PT, Memo
  to LT 4:30pm PT. NEW: **COVID vaccine booked Fri Dec 25 7:30pm ET,
  CVS 1190 Dunn Ave Jacksonville** (bring insurance card + ID). One
  Medical sent an Rx to Walgreens #03930; Amazon Pharmacy bupropion
  +2 arrive at home TODAY while she's away (package will sit till
  the 26th); fluconazole order cancelled at her request. Hertz
  return on reservation reads Dec 26 10:30pm ET but her plan is
  9:45am before the 11:43am flight — early return may reprice.
  Airbnb payout **$2,490.05**; Autumn left 5 stars; 2 reviews owed;
  Candace at Distiller's Dec 26–29. Firefly turn inspection done.
  STILL nothing from Anthropic post-screen. Flags: **Liberty Mutual
  by TOMORROW-ish (Fri Dec 26)**, TN tax unconfirmed, demand letter
  Dec 31, DeJoy $2,650, Lawn Barber $200, Blessed $850, Above All
  i6185, Economist card.
- **2026-12-23 (Wed):** She made it to Jacksonville — **Hertz rental
  agreement received (record 160455212), pickup flag CLOSED**. Zelle
  $80 to Iurii Navozov from ...5470 Dec 22 evening (flag once: confirm
  it was hers, likely a vendor). Late-night Etsy gift spree (~9
  orders; TheNeonDistrict one cancelled, $13.25 refunded). Still NO
  Anthropic word after Monday's screen. Working remotely today: QBR
  WorkUp 9:15am PT, 1:1 3pm, CLOSE OUT 4pm (declined). Tomorrow
  (Christmas Eve): **Sedgwick calls her 8:00am PT / 11am ET**, 1:1s
  1:15 + 2:45, "Memo Updates Send to LT" 4:30pm PT. North Nelson
  Water invoice on autopay (no action). Google asking if Inn Shop is
  open New Year's Day (listing update). Misty settled at Firefly.
  Flags repeated: **Liberty Mutual by FRI Dec 26**, TN tax (due Dec
  20 — still no filing confirmation), demand letter Dec 31, DeJoy
  $2,650, Lawn Barber $200, Blessed $850, Above All i6185, Economist
  card.
- **2026-12-22 (Tue):** TRAVEL DAY — Jacksonville for Christmas. George
  to Amber (time unset), leave 11am, UA1387 SFO 1:05pm → IAH (54-min
  connection) → UA2293 lands JAX 11:14pm ET; no seat yet on leg 2.
  **She contacted Hertz about the late pickup — case ref 37976103
  opened Dec 21 evening**; reservation still shows 10:30pm ET, so
  confirm at the Gold counter. No Anthropic word yet after yesterday's
  Trevor Schauer screen (nothing in 24h scan). Health: UCSF appt
  scheduled Jan 20 2:20pm; NEW Sutter ENT consult Feb 23 9:20am (Dr.
  Kambridge Hribar) + unread MHO message. Her "Thanks Dr Chu!" reply
  BOUNCED (sent to ezyVet no-reply) — clinic never saw it; use
  clientcare@sfamc.com. STR: Firefly turn complete, Misty in Dec
  22–27; Autumn + 2 more guests awaiting reviews. Ralph Lauren return
  credited $140.66; meds delivered before the trip. Two paid expert-
  consult pitches pending (True North x3, Gaoyi InMail) — her call.
  Wed Dec 23 (from JAX): QBR WorkUp 9:15am PT, 1:1 3pm, CLOSE OUT
  4pm (declined). Flags repeated: Liberty Mutual card by FRI Dec 26
  (mid-trip!), TN tax (due Dec 20 — no filing confirmation seen),
  demand letter Dec 31, DeJoy $2,650, Lawn Barber $200, Blessed $850,
  Above All Mechanical i6185, Economist card.
- **2026-12-21 (Mon):** Big day: **Anthropic Team Screen w/ Trevor
  Schauer 2:00–2:45pm PT** (meet link in invite; no-show protocol
  applies). 9:30am Andrew Quillen sync is AT RISK — his 3:24am reply
  says he's still unwell; Netflix debrief doc requested either way.
  Weekend recap: attorney call HAPPENED — Justin confirmed LegalEASE
  coverage; she sent photo exhibits of garage conditions Dec 20 for
  the demand letter (Dec 31 deadline, on track). **Homesite sent
  "past due / cancellation" notice Dec 18** — per Dec 17 checklist
  this is the likely-duplicate TN policy: call 1-844-621-1035, do
  NOT pay blind. New bills: Blessed Cleaning $850 (inv 26377011),
  Above All Mechanical i6185 (KY), SFAMC vet inv 1894361; George
  also has an upcoming appt w/ Dr. Richard Chu (confirmation Dec 18).
  Travel tomorrow (Dec 22): SFO 1:05pm UA1387 → IAH → JAX lands
  11:14pm ET (conf H5PNJV, no seat on leg 2); **Hertz pickup on file
  is 10:30pm ET — before landing; add flight/call 904-741-2151**.
  George → Amber Dec 22–25 (drop-off time unset). STR: Mandi checked
  out (Turno clean done + paid); Autumn out of Firefly today, Jessie
  in tonight, Misty Dec 22–27; NEW booking Keith Moyer Mar 21.
  Monday watch updated (Starlink $166, Google AI Pro upgrade, Eight
  Sleep Jan 18, Economist still failing). TN tax was due Sun Dec 20 —
  FILE TODAY. Starlink Mini claim window (Dec 20) has passed. DMV
  account password/paperless changes Dec 20 — hers to confirm.
  Meds (propranolol, escitalopram) arrive today before the trip.
- **2026-12-18:** BOTH interviews from yesterday were RESCHEDULED, neither
  happened: **Anthropic team screen (Trevor Schauer) → Mon Dec 21
  2:00–2:45pm PT** (Makayla's updated invite, 7:18am Dec 17); **Netflix
  final (Peter Hughes) → "circle back first week of January"** — Peter
  cancelled shortly before the 4pm slot with a dog emergency; Meredith
  replied graciously same day. Offer timeline slips to January. Today:
  8:30+9:00 1:1s, 10:30 cleaner + drive to Burlingame, 11:00 George
  grooming (Pawsitively reminder arrived, LJWZ25), **11:30 attorney call
  Justin Hsiang (she calls 650-933-8285) — still overlaps grooming**,
  6:30pm Atlas Club party at Bar Darling. New bookings Dec 17: United
  flights conf H5PNJV (+ eTicket receipt) and Hertz Nissan Rogue conf
  L803EEB8077 — looks like the Jacksonville Christmas trip firming up
  (Priceline rental Dec 21 may now be redundant — verify/cancel one).
  STR: Taylor checked out of Firefly (departure clean done, review
  prompt); cabin inspection today; Mandi Page in-house at Distiller's
  thru Dec 20; Jessie Harteis arrives Firefly Dec 21. $$: Nordstrom
  $82.61 + Costco $29.31 refunds; ~4 Amazon advance refunds; Bay Area
  Foot Care $250 paid, receipt in. Apple Business Connect brand
  rejected (Alternative Names) — resubmit when convenient. PM notice:
  Christmas tree pickup Jan 4–15. Standing flags unchanged: Liberty
  Mutual by Dec 26 + MetLife duplication decision, TN tax due Sun Dec
  20 (file by Mon), Starlink Mini claim by Dec 20, DeJoy $2,650, Lawn
  Barber $200, demand letter Dec 31.
- **2026-12-17:** BIG DAY: **Anthropic team screen 12:30–1:15 (Trevor
  Schauer) + Netflix FINAL conversation 4:00–4:30 (Peter Hughes,
  rescheduled from yesterday; agenda confirmed)**. She booked an
  11:15 "Bills with Claude" block with a checklist that CORRECTS the
  Homesite flag: **the $1,833 Homesite bill is likely a DUPLICATE —
  TN cabin already insured w/ Obie (escrow paid $3,169.95); do NOT
  pay, call Homesite 1-844-621-1035 first** (ties to Heather Price /
  Rate Insurance email). Also on the list: DeJoy $2,650; 865 Lawn
  Barber $200 (3rd reminder); Liberty Mutual declined payment AND
  George is double-insured (MetLife $260.29/mo) — decide which;
  verify Bay City Paws $96 + Nov SF Water; Ridge Valley PAID; PG&E
  $373.54 Jan 4, Nelnet $345.99 Jan 5, GEICO renters Jan 11 (auto).
  VWF black-tie tonight = NOT GOING (told Mike; Saturday still on).
  Labcorp results ready + provider notes (strep follow-up). Grooming
  moved AGAIN: Fri 11:00 Burlingame (LJWZ25) — **overlaps Fri 11:30
  attorney call (Justin Hsiang; demand-letter deadline Dec 31)**.
  New Firefly booking: Jessie Harteis arrives Dec 21. Dr. Cook moved
  to Jan 6. Wells Fargo ...5470 statement posted (the card-check
  moment). Fri night: Atlas Club holiday party, Bar Darling.
- **2026-12-16:** **She has STREP THROAT** — emailed Anthropic urgently;
  Makayla moved the Trevor Schauer screen to **THU Dec 17 12:30–1:15**.
  Netflix finals also reshuffled to TODAY: **Michelle Resnick 12:00 +
  Peter Hughes 3:30** (new invites; her HOLD event is now redundant).
  **REAL FAILED PAYMENT: Liberty Mutual pet insurance — final attempt,
  act by Dec 26 or George's coverage lapses**; The Economist also
  wants a payment-method update — same dying card pattern; one card
  sweep fixes both + the Capital One/Google One mysteries. **Homesite
  payment due TOMORROW.** DeJoy & Co invoice #87325: **$2,650 due on
  receipt**. Attorney Justin confirmed a call "11:30 Friday" (wrote
  11/18 — means Dec 18): call him at 650-933-8285. Vision therapy
  TODAY 1:30 CONFIRMED San Rafael (Dr. Cook canceled her overlapping
  1:30). George's 4pm Burlingame grooming still collides with Peter's
  3:30 call. Thursday is heavy: 8:15 foot care, 10:50 PT (bring new
  orthotics), **12:30 Anthropic screen**, 2:30 One Medical, Mandi →
  Distiller's 4pm ET, **6:30 VWF black-tie at French Club** (leave
  ~6:10; Mike asked what wine to bring — reply). Jacksonville
  Christmas trip forming: Priceline rental car Dec 21. AppleCare+
  annual renewed. Claude CA sales tax starts Jan 1 (exemption cert by
  Dec 18 if applicable).
- **2026-12-15:** NETFLIX FINALS TODAY: **2:00 Peter Hughes + 3:00
  Michelle Resnick** (links on calendar); day also holds 10:45 Anthony
  Mefford, 4:15 chiro, 6:00 dinner w/ Emma. **LegalEASE matched her
  with attorney Justin Hsiang (Case #474753, tenant dispute, 1931
  Filbert) — he proposes WED 9AM call**; Wed 9:15 QBR conflicts.
  **Anthropic team screen tomorrow Wed 3:00–3:45 w/ Trevor Schauer**
  (take-home reviewer; coordinator Makayla Dorsey) — and George's
  4pm Burlingame grooming right after is a ~40-min drive: impossible;
  move one. Wed Rising Star slot still unsettled (office offered
  "later Wednesday"; noon event on calendar; Beth Cook 1:30 also
  booked). **Anthem denial #3: claim …H1379 (Nov 20)** — three
  denials now pending appeal review. One Medical: Mon visit canceled,
  rebooked Thu 2:30. STR: Mandi → Distiller's Estate Dec 17–20
  (auto-message went out via Hospitable); guest "Donut" checked out —
  review owed; cabin inspection scheduled at Firefly. Nelnet
  student-loan statement posted. Starlink Mini freebie claimable by
  12/20 (Residential Max perk). Her self-note: chiro findings
  (pelvic rotation, psoas/hip-flexor tightness, talus/calcaneus) —
  kept minimal here.
- **2026-12-14 (Monday watch):** Interview-week Monday: **Netflix w/
  Akanksha Mansukhani 10:30–11:00** (Meet on calendar), then 11:30
  Emma Lutz (2330 Post — tight after), 2:00 One Medical video visit,
  4:30 **Dr. Woodrow first visit, Corte Madera** (portal forms need
  ~45 min BEFOREHAND; comfy clothes, bring orthotics/glasses, no
  scents), and **Foulkes' VWF black-tie dinner tonight — he says
  leave the club by ~6**, which collides with Woodrow ending 5:30 in
  Corte Madera; she must square that. Tomorrow: 10:45 Anthony
  Mefford, **Netflix finals 2:00 Peter Hughes + 3:00 Michelle
  Resnick**, 4:15 chiro, 6:00 dinner w/ Emma. Monday watch: FSD
  renewed (flag closed), Premium Connectivity converts today,
  PriceLabs $34.98/mo + Lovable = new subscriptions (appendix
  updated). Regis left a 4-STAR Firefly review w/ mild feedback —
  consider a host reply. George's grooming REBOOKED: Wed Dec 16 4pm,
  Burlingame (LNQY7D). Vita Brevis closed till Jan 12 except NYE
  (extra tickets possible). New Firefly guest stay Dec 14–18 on
  calendar. She forwarded Sephora/lululemon orders to Jen V.
- **2026-12-11 (Netflix day):** Panel today: **2:00 Tim Anderson, 4:30
  Anjali Norwood** (Meet links on calendar); brows/nails 2:30–3:30
  sits between them; David's party 7:30. Morning: 9:30 drive to
  Burlingame, 11:00 Beth Cook Zoom, note-to-self to move Dr. Cook to
  Wed/Thu next week. **Rising Star urgently requests Dr. Shumaker's
  note from Wednesday's visit** — reply. **LegalEASE case submitted**
  (attorney-matching portal — likely the Filbert tenancy-change
  notice; watch for attorney match). **Homesite clarified: it's her
  RENTERS policy renewing soon** — review/pay (closes the ambiguity in
  the old flag). Real-estate interest widening: jmsahlman email re
  8040 S Virginia St + Stefanie/Tahoe Property Group checking in on
  her condo search. New photos of 980 Colonel Cox delivered. Dr.
  Woodrow portal registered; Monday 4:30 appt confirmed. GHOST EVENT:
  "Flight to Toronto (UA 8405)" tomorrow 1:35am from Vienna — auto-
  parsed from a forwarded email, not her trip; safe to delete.
  Tomorrow: Ho-Ho-Holiday Party 6:30pm, Hi Dive Bar (Paperless Post
  update received). Pawington pitching holiday daycare — George's
  Christmas boarding still unbooked.
- **2026-12-10:** She blocked 9–10am TODAY to **review the Anthropic
  take-home** + add a payment card in Dr. Laura Woodrow's portal
  (confirms MONDAY 4:30pm appt; Woodrow's office also messaged via
  Spruce). Today is wall-to-wall: 10am Andrew Quillen, 11:30
  acupuncture (Drake, Telegraph Hill), 12:30 chiro (Shah, Waterfront —
  time corrected, back-to-back), 1:40 Renew PT (squeezes the 1:15
  call), 3–5 errands (spray tan, brows, Corte Madera Abercrombie
  pickup + Tempur-Pedic return + Costco UPS drop), 5pm dinner to
  Brooks & kids. **TOMORROW IS NETFLIX DAY: 2:00 Tim Anderson + 4:30
  Anjali Norwood (both confirmed w/ Meet links)**; also 8am Grok-bot
  webinar, 11am Beth Cook, 7:30 David's holiday party — prep window is
  12–2. New Firefly booking on calendar Dec 11–15. TN vendors: Ridge
  Valley HVAC asked a question on invoice 73100034 — reply; 865 Lawn
  Barber payment reminder (still unpaid); Sevier Electric e-bill.
  Elizabeth Goodwin messaged on LinkedIn. Foulkes supper-club booking
  confirmed + Season III finale invite.
- **2026-12-09:** Today double-booked at 9am: **dental cleaning (Marina
  Tooth Fairy 9–10) vs Claude Code Workshop 9–12 (Convene 100
  Stockton, 40 O'Farrell — Jamie/Tenex sent logistics)**; QBR dropped
  off today's calendar. Then 1:30 Dr. Shumaker (office STILL
  unconfirmed), 6pm Founder/VC Dinner @ Pilot (invite unanswered).
  **Jen (Kelleher) sent "Quick heads-up before our Tuesday meeting"**
  — pre-read for yesterday's call; check it. Andrew Quillen sent
  "Update." **Airbnb: Jade inquiry Dec 31–Jan 3 (NYE!)** — respond
  fast, premium dates. KY/TN vendor invoices: Reliable Pest Control
  (Dec) + Ridge Valley Heat & Air. **Groomeer booking LKDPJE
  CANCELED** — George's grooming needs rebooking. Her note: "Move
  Beverly Hills appt; book acupuncture next week" (acupuncture done —
  Dr. Drake Thu). Tomorrow stacked + conflicted: 10:00 Andrew call vs
  10:45 chiro (Supreet Shah, Truspine Waterfront), then 11:30
  acupuncture Telegraph Hill. Netflix final round starts FRIDAY (2pm
  Tim, 4:30 second slot); **Anthropic take-home still needs a work
  block**. Abercrombie password-reset email — hers or phishing, worth
  a glance. Walmart refunded $38.42; UCSF visit summary posted.
- **2026-12-08:** **ANTHROPIC SENT A TAKE-HOME TEST** (Holden, cc T.
  Schauer) — find the deadline and schedule time; yesterday's recruiter
  screen had moved to 3:00–3:25pm. **Netflix OFFICIAL INVITES landed**:
  Fri Dec 11 2:00 (Tim) + Fri Dec 11 4:30 (likely Anjali Norwood —
  NEW), Mon Dec 14 10:30 (Akanksha), Tue Dec 15 2:00 (Peter) + 3:00
  (Michelle Resnick) — plus a "please confirm" email; accept all +
  book Peter's prep call. **Airbnb guest-side PAYMENT FAILED: "The
  Verdant | 6BR Pool Escape near Design District" — action required**
  or the reservation drops (likely the LA Jan 27 trip). **Homesite
  home-insurance payment due soon** (standing flag — pay). Capital One
  flagged the recurring charge AGAIN. Berkeley: Dec 16 binocular-
  vision appt cancellation email. Today is procedure day: pain meds
  7am/12pm, 8:30 acupuncture, **1:45 IPL at Berkeley (no eye makeup,
  $45 late-cancel)** — the 2:30 Costco/HomeGoods + 3:30 Corte Madera
  returns can't fit around it; 4:00 Kelleher Zoom from the car, 4:45
  Botox touch-up Larkspur, 6:00 book club. Tomorrow TRIPLE-BOOKED 9am:
  dental (Marina Tooth Fairy) vs Tenex Claude Code workshop 9–12 vs
  9:15 QBR; 1:30 Dr. Shumaker (office?); 6pm Founder/VC dinner.
  Groomeer booking LKDPJE; Tesla loaner rental agreement; Enrich Nov
  report ready.
- **2026-12-07 (Monday watch):** **ANTHROPIC RECRUITER SCREEN TODAY
  2:30–2:55pm PT — Holden Bubar, Google Meet** (invite on calendar;
  NDA signed and acknowledged; ModernLoop reminder sent; no-show
  protocol in invite). **HARD CONFLICT at 11am: Tesla Collision San
  Rafael appt (rescheduled from Nov 11, VIN …051864) vs 11:15 Wafa
  Malik in Emeryville** — opposite sides of the Bay; one must move.
  Day also holds 8:15 George walk + practice, 9:00 Andrew Quillen
  call, 10:30 drive. Netflix: Peter replied again (Diana Chavez
  thread) — read/reply. STR vendor stack: pest-control rate question,
  **pool proposal (STR Revenue Builders)**, Marque Media pitch,
  Blessed Cleaning invoice DUE, Enrich messages. Tomorrow Tue: 8:30
  acupuncture, 10:50 Renew PT, 1:30 UC Berkeley Optometry (clinic
  unconfirmed — check MyChart), **4:00 Kelleher call**, 6:00 book
  club (HoF Game Room). Monday watch: quiet week, appendix updated.
- **2026-12-04:** **1931 Filbert: property manager served a "Notice of
  Change — Terms of Tenancy"** for 1929–1931 Filbert (bcc'd to her) —
  read it, likely rent/rules change; respond within any stated window.
  **Netflix: NEW coordinator Diana Chavez emailed** on the thread (cc
  Peter) — likely rebooking Tim Anderson; reply today. **Kelleher call
  MOVED to Tue Dec 8, 4–4:45pm** (Emily's "Confirming Zoom" + updated
  invite). Dr. Cook session converted to Zoom TODAY 10:45–11:45 (Beth
  Cook fwd "Bledsoe" — tuition/consult doc?). It squeezes the 11:55
  drive to 12:30 vision therapy w/ Natalie — **office STILL
  unconfirmed** (San Rafael vs Ocean Ave). Airbnb: Tammy checked out —
  **2 guest reviews now owed**. Wayfair refund issued (chair saga
  nearly closed). Andrew Quillen: 4th "Our Next Steps" nudge + call
  booked SAT 12pm PT. John Summit tonight 7pm Oakland — ticket still
  listed; decide go vs sell. HealthEquity card transaction posted;
  WSJ renewal paid via Amazon.
- **2026-12-03:** Return settled: **UA 3653 SDF→ORD (9am ET, conf
  J6J028, seat 9B) → UA 2425 ORD→SFO, lands 1:15pm PT** (40-min ORD
  connection; last night at Fairfield Louisville Airport). Landing
  collides with the 1:15 M/M call; afternoon runs 2:00 Dan Shipper
  webinar → 3:30 **Kelleher call (Emily + Jen)** → 4:30 Memo → 5:30
  **Opera Night black tie w/ Amy, U Club**. **Alex left a 5-star
  Firefly review** (both Thanksgiving guests now 5 stars). Vision
  therapy rebooked: Natalie FRIDAY 12:30 — office still unconfirmed
  (San Rafael vs Ocean Ave; drive event 11:55). Friday also: 10:45
  Dr. Cook, **John Summit at Oakland Arena 7pm** (ticket was listed
  on Ticketmaster — check if it sold before planning to go), UCSF
  card charge + PG&E $173.88 autopay hit Dec 4. Costco refunded
  1336766829; Lowe's KY order delayed; decor-return refunds still
  streaming in. Netflix/Anthropic threads: no new mail in 24h —
  Tim Anderson confirm + ModernLoop slots still open flags.
- **2026-12-02:** TWO return itineraries on calendar again: tonight
  SDF→ORD (UA 5252, 5:40pm ET) → ORD→SFO (UA 215) AND a Thursday-
  morning routing SDF→ORD (UA 3653, 9am ET) → ORD→SFO (UA 2425,
  arrives ~1:15pm PT) added/updated overnight — confirm in the United
  app which one is live. Peter Hughes wrote AGAIN on the Netflix
  thread (Dec 2) — read + reply; Tim Anderson meeting status still
  unconfirmed in inbox. Vision therapy: today's Wafa Malik + Rising
  Star sessions are off the calendar, and BOTH providers sent urgent
  reschedule emails ("URGENT PT RESCHEDULE NEEDED," "RESCHEDULE VISION
  PT") — she owes both new times. Dr. Shumaker requested the Vevye Rx.
  UCSF MyChart: card will be charged Dec 4. Venmo $682.50 to Lori
  Yates. QEEQ rental car in Louisville confirmed (#72314431). Andrew
  Quillen's "Our Next Steps" now sent 3x — awaiting her reply.
  Thursday is stacked: possible 1:15pm landing, 3:30 **Kelleher call
  (Emily H + Jen)**, Dan Shipper webinar 2pm, Memo 4:30, **Opera Night
  black tie at U Club w/ Amy 5:30** ($190, champagne 6pm). Firefly
  departure clean runs today.
- **2026-12-01:** **ANTHROPIC IS RECRUITING HER**: hjbubar@anthropic.com
  sent "Interview with Anthropic" + "Next Steps with Anthropic," and
  ModernLoop issued a candidate-portal access code — a second live
  process alongside Netflix (explains her "anthropic resumes" note).
  Travel resolved: TODAY she flies **UA 1479 SFO→Denver, then
  Denver→Louisville landing 2:17pm ET** (United conf I8ND0D, Chase
  Trip 1032806788); back WEDNESDAY via SDF→ORD (UA 5252) → ORD→SFO
  (UA 215). Stale itineraries (Sun red-eye ORD leg, 1pm UA 540/281)
  still litter the calendar — ignore/delete. ORPHANED SF OBLIGATIONS
  TODAY while she's in transit: Tempur-Pedic mattress delivery 8am–8pm
  at 1931 Filbert, George's heartworm pill 9am (helper declined),
  **George's 2pm vet w/ Dr. Pyo (cancel window passed — fee likely)**,
  9am Andrew Quillen call (she's mid-flight). Wednesday also clashes:
  11:15 Wafa Malik (Emeryville) + 1:30 Rising Star vs being in
  Louisville until evening. Paid: Andrew Quillen coaching (Stripe
  #1409-6631), Botox invoice 00849813. GEICO scheduled auto-policy
  payment (insurance restart progressing). Natalie sent "Flipper Lens"
  vision-therapy info. Her note: print Wayfair chair/delta-box returns
  from Chris + golf-simulator returns. Claude Dispatch retires Dec 7.
- **2026-11-30 (Monday watch):** CALENDAR CONTRADICTION needs her:
  **two Louisville itineraries coexist** — a red-eye SFO→ORD (UA 368,
  Sun 11:30pm) + ORD→Louisville (UA 3477, this morning) AND a Tue
  itinerary SFO→DEN (UA 540, 1pm) + DEN→Louisville (UA 281, 4:45pm),
  both updated this morning (likely a rebooking after a cancel). They
  collide with a FULL SF Monday: 9:40 Spring Fertility ultrasound
  (Dr. Julia Kim, arrive 9:35, Uber), 10:45 Berkeley Dry Eye w/ Meng
  Lin at MINOR HALL (so the clinic's reschedule ask apparently kept
  Nov 30), 11:15 Therapy (overlaps dry-eye), **2pm Valued negotiation
  call w/ Andrew Smith** (her reschedule note: "in bed with a cold"),
  3:45 Botox (Larkspur). And with Tuesday SF obligations: Tempur-Pedic
  mattress delivery at 1931 Filbert (8am–8pm, order B26327E01139),
  George's heartworm pill 9am (helper declined the invite), **George
  vet w/ Dr. Pyo Tue 2pm — 48h cancel window already passed**. She
  must pick a city and cancel the rest. STR: Thomas Karadimas at
  Firefly thru Dec 1, departure clean booked. KY decor purge: mass
  Amazon returns refunded; Costco refunded 2 orders. Monday watch:
  no new subscriptions or failed payments (appendix updated).
- **2026-11-27:** Travel plan RESOLVED: the UA Jacksonville/Denver/Reno
  itinerary was refunded (United refund email) — actual plan is
  **Breeze MX 229 SFO → Louisville today 11:54am (conf Z4MJHV, check-in
  open), Avis pickup at Louisville airport 7pm ET (Chase Travel ID
  1032699838), Fairfield Inn Bardstown Nov 27–29, return flight Sun
  3:24pm ET** — KY property weekend. Her 8am packing event lists both
  computers, Radda, supplements, NyQuil, exercise bands, back brace +
  "move the Tesla clear of trash cans" and "text Emma dates."
  **Valued negotiation call: Pierre's Thanksgiving slot CANCELED,
  rebooked w/ Andrew Smith Mon Nov 30 2–2:30pm PT.** Heather left a
  5-STAR Firefly review. Bryce reviewed Inn Shop on Google — read it.
  **Norton dark-web alert** — review which credential leaked. Wayfair
  FedEx return pickup Mon Nov 30 (breaking game-room chairs going
  back). Target Louisville Jefferson Pavilion pickups ready (2 orders
  staged for the KY trip). 8:30/9:00 M/M calls vs airport run — tight.
  Netflix Tim Anderson slot STILL unconfirmed. Rising Star + Berkeley
  dry-eye reschedules still open.
- **2026-11-26 (Thanksgiving):** Heavy travel day: **JAX → Denver (UA
  671) early am, then Denver → Reno (UA 2167) 10:15am–12:40pm PT** —
  Tahoe for the holiday. **Negotiation intro call booked w/ Valued
  (Pierre Taylor-Deschamps) TODAY 1:00pm PT** — form says she expects a
  Netflix offer "very soon" (role: Head of Cloud Infra Finance &
  Strategy); call lands 20 min after her Reno flight — tight, and
  1:15 M/M overlaps. **Tomorrow Fri: Breeze flight SFO → Louisville
  (MX 229) 11:54am** — KY trip right after Tahoe; routing (Reno today,
  SFO departure tomorrow) worth double-checking. Rising Star sent a
  Doxy telehealth link (vision therapy moved online — travel conflict
  solved). Andrew Quillen (andmaverick.com) sent "Our Next Steps"
  post-Leland-intro. Airbnb payout $2,641.86 received (Lafley/
  Firefly). PG&E tree-safety work notice for 1931 Filbert. George
  boarding: no Smilin Dogs confirmation ever seen — presumably with
  her or family (flag fades unless something arrives).
- **2026-11-25:** **Wayfair escalation live: "Urgent Safety Concern —
  Game Room Chairs Keep Breaking and Pose a Fall Risk"** (her complaint
  re: Firefly game-loft chairs; Wayfair's C. Bresnahan replied, cc
  Rebecca Jones photo) — follow through, guests in-house. **Peter
  Hughes replied on the Netflix thread** — rescheduled Tim Anderson
  slot still needs her confirmation. **865 Lawn Barber invoice #3306**
  payment request (TN lawn). Leland: intro call w/ Andrew Quillen
  TODAY 7:30am PT + Robert/Leland "AI coaching" outreach. Superradiant
  meeting moved to TODAY 12–12:50 ("per Joel"). **1:30 double-book:
  Email Close Out vs Rising Star vision therapy (Natalie)** — and the
  session presumes she's back in SF; verify travel. Tenex Claude Code
  event Dec 9 confirmed. Tahoe: new listing at $585K. Costco shipment
  delayed; emergency radios/supplies still arriving. Thanksgiving
  tomorrow: Smilin Dogs boarding/dinner still unbooked (flag stands);
  Bay City Paws no walks Thu/Fri.
- **2026-11-24:** Travel wake: she's in Jacksonville (flew yesterday;
  Breeze Airways "important details about your upcoming flight" =
  likely the return leg). **Rising Star sent "URGENT — vision therapy
  appt for Monday Nov 23"** (missed/needs response) and **Berkeley Dry
  Eye Clinic urgently asks to RESCHEDULE the Nov 30 appointment** —
  both need replies; Wed 1:30 Rising Star (Natalie) session likely
  also conflicts with travel. **Leland coaching intro call booked:
  Andrew Quillen, Wed 7:30am PT** — she's prepping offer negotiation
  (self-emailed Maven negotiation courses; Kathryn Valentine
  "Thank you" note). Capital One flagged a recurring charge — identify
  it (pairs w/ Google One/FSD card check). Today: CRAB FEED signup
  10am; Superradiant 12–12:50 (Meet available; she's remote); BOTH
  guests check in 4pm ET (Pat Kinney/Distiller's, Alex Lafley/
  Firefly); Firefly departure clean runs today. Truspine waitlist slot
  opened (she canceled Nov 24 session). Heavy emergency-supply orders
  (glow sticks, lighting, portable power) — storm prep, likely fine.
  Netflix new time still unconfirmed in inbox — keep watching.
- **2026-11-23 (Monday watch):** **Netflix meeting with Tim Anderson
  was RESCHEDULED** (Clau's "Rescheduled: please confirm" Nov 20 +
  reminder since) — she must confirm the new slot. **She flies to
  Jacksonville TODAY (UA 1485, conf L228SG**, calendar shows 3:10pm
  leg via Denver; Hertz rental was CANCELED — ground transport open;
  Hertz also wants email verification). Today before the flight: 10am
  Jeff Seagraves (Movement Mortgage) call — new appraisal on KY house
  post-renovation w/ added bathroom; 12–12:50 Superradiant in person
  at 630 8th St (First Amendment to her advisor agreement also sent —
  review/sign). **Tomorrow BOTH properties turn over: Pat Kinney →
  Distiller's Estate Nov 24–28 ($2,529.08) and Alex Lafley → Firefly
  Nov 24–29 ($2,641.86)** — send check-in info; Firefly departure
  clean booked. **Truspine acupuncture Nov 24 3:30 conflicts with the
  trip — cancel today to beat the 24h fee.** Kelleher sent an
  INTRODUCTION (Emily H, cc Jen) — first candidate from John Berg's
  firm. New Sedgwick "[Important]" leave update. Sevier Electric due
  alert. AirDNA subscription charge (new). Amazon 31-item furniture/
  lighting order (KY furnishing?). Her notes: confirm Beth Cook next
  week, call dry-eye clinic, Home Depot dryer water barrier (flood
  fix). TN tax: all-day reminder today — confirm Friday's filing went
  through. Monday-watch appendix updated.
- **2026-11-20:** **Netflix CONFIRMED for TODAY 3:00pm PT — Tim
  Anderson, Head of Cloud Infra Finance & Strategy role** (Meet link on
  calendar; Clau's morning reminder asks her to click "Confirm agenda"
  and accept claudiah@netflix.com's invite; Peter had offered to
  reschedule, she kept it). **Second Anthem denial: claim …M6691 (Oct
  27) partly not approved** + new EOB posted — two denials open (w/
  …V3883). George: vet visit done, bloodwork drawn; NEW follow-up appt
  confirmed w/ Dr. Jonah Pyo, SFAMC. One Medical: labs reviewed,
  provider note added. Rising Star: consult for HER MOM w/ Dr.
  Shumaker offered at 30% off ($385 eval). **John Summit ticket listed
  on Ticketmaster** (P5C1EB03) — to-do closed. Lowe's pickup order
  auto-canceled (not picked up, no charge) — check if items still
  needed. GEICO quote transaction saved (policy 4323460461) — insurance
  restart in motion. Starlink $140 autopays today. Enrich Revenue
  Management (STR rev-mgmt vendor) replied to her inquiry. Apartment
  inspection window today 9–noon (overlaps 10:45 Monika appt — entry
  notice doesn't need her present). Apple Business case open. Muse app
  granted Google-account access (watch if unexpected).
- **2026-11-19:** Netflix: she asked Clau to adjust the schedule;
  calendar now holds **TENTATIVE Tim Anderson meeting Fri Nov 20
  3:00pm PT** (Clau to confirm + send link; text her 310-590-3157).
  **George vet booked for TODAY 4pm** — Dr. Kathy Gervais, SFAMC,
  lump on nose + bloodwork (vaccine flag in motion) — but it collides
  with the 4:30 Memo Updates call and follows 3:00 Renew PT tightly.
  Today also stacks: 1:15 M/M call vs 1:30 One Medical video visit.
  **Apartment inspection TOMORROW Fri 9am–noon** (landlord + PM, smoke
  alarms + flood follow-up; formal 24-hr notice). **LA trip rebooked:
  one reservation canceled w/ refund, new receipt RCHZNXFNND Jan 27–
  Feb 1.** Heather checks into Firefly today 4pm ET; mom inspected
  clean this morning; Blessed Cleaning paid $680 (QuickBooks);
  ISOneedphotos #1051 paid; All About Bugs serviced TN. GEICO/Homesite
  posted new policy docs online (renewal flag — review/pay). Bay Area
  Foot Care $250 paid. Fri Nov 20 is dense: TN Sales & Use Tax DUE,
  10:45 Monika P (earlier slot than Dec 10!), 12:30 Beth Cook, 1:30
  vision therapy, 3:00 Netflix, 5:00 Kellogg/Booth mixer at Gott's.
  Tahoe watch: Granlibakken #69 → $845K. Nordstrom/Reformation
  refunds flowing. Her to-dos: John's summit ticket, Mike's stuff,
  "anthropic resumes."
- **2026-11-18:** NETFLIX: **Clau Hernandez sent her tentative interview
  schedule — meetings start Fri Nov 20** (agenda in thread "Hello from
  Netflix!"). **Anthem denied part of claim …V3883** (care Oct 2) —
  review/appeal. **George's vaccines due: Pawington flags temp test
  needed, Smilin Dogs DHLPP expires Dec 18** — vet visit needed before
  Thanksgiving boarding (her own note: "George blood work"). Heather
  arrives at Firefly Cottage TOMORROW (Nov 19, 4pm ET); mom checks the
  clean that morning. **Book club tonight moved: 5:30pm social at
  Lakeside Champions Bar** (not 6pm Game Room) — still head-to-head with
  Frontier Research Club dinner 5:30 at Array. Hot tub: she replied to
  Samantha (12-inch footprint limit) — in motion; pics-to-Shannon to-do
  repeated. Stephanie left a 5-STAR review (hers still owed). Bay City
  Paws September invoice arrived; no walks Thanksgiving/Xmas. Truspine
  suggests next acupuncture Nov 24. Tahoe watch: 810 Ward Creek cut to
  $1.1M. LifeLock: Expedia data breach notice. TN cleans queued 12/3 +
  12/27 (two future Firefly bookings). Thu Nov 19 overlaps: 1:15
  Meredith/Meredith vs 1:30 One Medical remote visit; 2:45
  Meredith/Meredith vs 3:00 Renew PT; Friendsgiving 7pm.
- **2026-11-17:** BIG: **Micah (Frontier Research Fund) invited her to
  join as FOUNDING GENERAL PARTNER** — letter attached w/ role +
  economics. Netflix advanced: coordinator Clau Hernandez reached out
  ("Hello from Netflix!"), she replied warmly (cc Peter Hughes) — next
  round being scheduled. **Erin Wegrzyn sent 5 dotloop docs to review
  for 980 Colonel Cox Rd S** (KY). **France: host Flo never responded —
  Villa Belle Époque request lapsed**, Airbnb suggesting alternates in
  Nice. NEW booking confirmed: **Los Angeles Jan 27–Feb 1**. UCSF appt
  scheduled **Dec 10 9:15am** (she'd wanted Dec 3 w/ Monika back).
  TempurSealy mattress delivery for 1931 Filbert needs scheduling.
  Flood update (1931 Filbert): garage/outside drain inspected, water
  under washer <3mm — looks minor. Hospitable $59 paid. TN cabin: turn
  completed Nov 11; departure clean booked 12/27–12/30 (implies
  Christmas TN stay). Kristopher Floyd intro'd Chad Cook re 250kW+ colo
  (Models-vs-Markets reg). Andrew Keller photo expectations form
  submitted (to-do closed). **Wed Nov 18 is overbooked** — flagged
  conflicts: 8:45–10a Emeryville optometry vs 9:15a QBR WorkUp; 5:30p
  Frontier Research Club dinner vs 6p OC Book Club; 7:30a Fort Mason
  run invite still unaccepted; foot care 4:15 (arrive 3:45) tight after
  3–3:45 call. Barefaced renews tomorrow.
- **2026-11-16 (Monday watch):** Netflix thread revived — she followed up
  post-vacation offering Thu 11–1 PT; Peter Hughes: "We'll reach out with
  an update asap." Tesla Premium Connectivity trial expired UNCHARGED Nov
  14 and she re-subscribed (starts Dec 14, order SBSVTBVJQBAAK6A3K) — FSD
  charge still unverified. Airbnb booking REQUEST pending: Villa Belle
  Époque, Villefranche, France (24h host window). STR: Antonio Carnevale
  in at Distiller's Estate Nov 16–20 (4 adults); Stephanie checked out Nov
  15 (review owed); Frontier Research Club #32 approved Nov 18. Monday
  watch: Barefaced $40/3-mo renews Nov 18; AppleCare+ MacBook annual;
  **Homesite renewal payment needed**; PG&E $173.88 12/4; Recology
  $290.48 was due Nov 15; no failed payments; Google One cancellation
  still unconfirmed. Recruiter Victoria Willis followed up (AI-cloud GPU
  supply role). Her self-emailed to-dos: vestibular/treadmill PT, call
  Erin + tax office, tell Andrew re pics, send Mike product feedback.
  Today: 9:00 UCSF call (reclaim Dec 3 Monika appt) + STR tax true-up
  block (KY cost-seg, §461(l) cap, Dan/DeJoy grouping Q), steamsweep
  cleaning 5–7pm. Tue: acupuncture 4pm, dinner w/ Brad at Terzo 7pm.
  Paperless Post holiday party Dec 12 confirmed.
- **2026-11-13:** Tesla billing day arrived with NO cancellation emails
  seen — assume FSD + Premium Connectivity charged (verify on the card);
  also learned she holds **Tesla Insurance** (policy …9995FPSZ, payment
  received today — add to inventory). Dr. Cook engagement is ON: sent
  exercises + weekly yin-yoga homework, next session **Fri Nov 20
  12:30**. Matchmaker double-header today: **Kelleher (John Berg) 11:00**
  + **Shannon reconnect 1:00** (duplicate events at 1:00 — hers +
  Shannon's invite). **Tempur-Pedic delivers TODAY 9:30–11:30** (click
  the confirm link; driver texts her cell) — overlaps the 11:00 Berg
  call, phone-friendly. NEW home service: **sf.steamsweep Sat 2pm** —
  rug/headboard/couch cleaning $304, prepaid, 48-hr no-cancel. Sat also:
  Atlas Club workout 9:45, Gals Giving dinner at Lisa's 6:00. Verizon
  $114.82 autopaid. GitHub "Claude app requesting updated permissions"
  email x2 — her own tooling; review/approve when convenient. Jen's
  Costco family-cart on her Instacart recurred again (2nd time — confirm
  intended). Heather reply + Smilin Dogs boarding still open.

- **2026-11-12:** TODAY IS QUADRUPLE-BOOKED at 8–11:30: **Anthropic
  Agents Forum (The Aviary, new)** vs Cerebral Valley Summit (all-day) vs
  "Review Mike's agent" 9:30 vs Mastermind Wk4 10:00 — she's presumably
  choosing the Anthropic forum; then Posh blow-out 1:30 (**still needs the
  confirm-link click**), **Dr. Beth Cook Zoom 3–4** (first session — the
  Oct 13 flag finally closes), SF Opera Ball 7pm. Kelleher call MOVED to
  Fri 11:00. **TESLA FSD + PREMIUM CONNECTIVITY BILL TOMORROW (Nov 13)**
  + PriceLabs $34.98 same day. STR: **Heather messaged about bringing
  children (Nov 19–24) — reply**; **Thomas Karadimas booked, arrives
  Nov 29** (clean already scheduled Nov 29→Dec 1). Inn Shop access
  COMPLETE: GTM invite arrived (roisamurai); note a pending request from
  webmaster@sdbxstudio for access to a GA account she owns — review
  before granting. Tempur-Pedic mattress DELIVERED (Costco); second
  mattress hold Fri–Sat. 1931 Filbert: painting/security-light removal,
  handyman Fri (Robert Hunter thread). Renew PT waitlist offered today
  4:10 (tight after Cook). Nordstrom pickup by 11/16. Smilin Dogs
  Thanksgiving boarding still unbooked.

- **2026-11-11:** Matchmaker roster hits SIX: she cold-emailed **Linx
  Dating (Amy Andersen)** — intake form requested — and booked a
  **Kelleher International intro call (John Berg) Thu 3:30**; Shannon
  countered her 3:30 ask with **today 11–12 or 2:15–3** (11–12 is the
  open slot; 2:15 collides with Rising Star) — reply needed. Berkeley
  dry-eye PROGRESS: **evaluation Nov 30 11am accepted + Dec 14 2:30
  follow-up held** (flag nearly closed). STR: **Ryan inquiry for Bourbon
  Trail Nov 20–22 — respond**; Stacy left 5 stars (review back);
  Stephanie checks in today; Firefly cabin inspection today. Inn Shop:
  GA + Cloudflare access granted by sdbx (Craig Tran — legit, matches
  Maja's thread; GTM still pending). Vevye now on AUTO-REFILL (add to
  inventory). Thu is huge: Cerebral Valley AI Summit (all day), Posh
  blow-out 1:30 (confirm link!), Kelleher 3:30, **SF Opera Ball Buffet
  Soirée 7pm ($400, City Hall)**. Tesla FSD + Connectivity bill FRIDAY —
  last call; Google One cancellation still unconfirmed. Rising Star
  1:30 today — location StILL unconfirmed (SR vs Ocean Ave).

- **2026-11-10:** Tuesday's 2:00 collision SURVIVED the reshuffle:
  Marathon Fusion moved only to 1:50–2:45, still against **Wafa Malik
  arrive-1:45 in Emeryville**; and the rebooked **acupuncture (Dr. Drake)
  landed at 10:00, on top of Mastermind office hours** (her note says
  she knows — office hours skippable). Dr. Cook 11:00 holds. STR WINS:
  **Autumn Venable booked Firefly Dec 18–21 ($1,516 — Christmas!)**;
  Heather confirmed Nov 19–24; Stephanie arrives TOMORROW. Flight churn:
  **United H4KVJQ + H4P45M both CANCELED + a Chase Travel trip canceled**
  — verify intentional and watch for credits/refunds (one credit email
  seen for L228SG earlier). New provider portal: Balance Health. Stripe
  will hide secret API keys Nov 20 (note for her Etsy/listing tooling).
  WF delivery-preferences change — hers presumably. Meds arrive today.
  Tomorrow (Wed): Stephanie check-in, QBR 9:15, **Rising Star w/ Dr.
  Shumaker 1:30 — location STILL unconfirmed (SR vs Ocean Ave)**. Tesla
  FSD + Connectivity bill FRIDAY; Google One cancellation still
  unconfirmed.

- **2026-11-09 (Monday watch):** **EMERGENCY DOOR REPAIR needed at the
  Bourbon Trail / Distiller's Estate for a current guest** (her own Day
  Ahead flagged coordinating it — confirm a handyman is booked). Tuesday
  DOUBLE-BOOK: **Wafa Malik 2:00 in Emeryville vs Superradiant visit to
  Marathon Fusion 2:00 at 150 Mississippi St SF** (fusion-materials
  meeting w/ Micah, Alejandro remote, Kyle Schiller) — one must move;
  also Tue: Mastermind office hours 10am, **Dr. Cook FINALLY booked 11am**
  (old flag closes), Firefly departure clean, dinner w/ Peter 3:15.
  Stephanie checks in at Firefly Wed Nov 11–15. Katharine checked out of
  Bourbon Trail — write review; Turno: a Lori project again NOT started.
  NEW TRIP: **Norway (Sylte) booked for May 3–7, 2027** (one canceled res
  + refund same hour — rebooking; watch refund). Career: another
  recruiter ping (US Supply lead, AI cloud GPU capacity + financing).
  Subscriptions: see Nov 9 Monday watch — **verify Google One Basic got
  canceled (deadline passed, no confirmation seen); Tesla bills Friday.**

- **2026-11-06:** Auburn day wrinkle: **Auburn Admissions sent a "Campus
  Visit Cancellation" confirmation addressed to "Jen"** — someone's
  registration got canceled; Leighton's 10:30 CT tour + 1:00 CADC session
  should still stand but VERIFY at check-in (Admissions 334-844-6425).
  Flights: United L228SG CANCELED → rebooked **EZ03EF, returns SFO Nov 8**
  ($393.40 + flight credit issued); a Delta ticket for **Ann Bledsoe**
  (Nov 5) was booked and forwarded to Quinn. **StubHub/Tixr parking-pass
  sale COMPLETE — transfers accepted ✅ (flag closed)**; AXS account churn
  (phone/login/verify) matches her ticket activity — expected. **WF
  Direct Pay payees added/changed — verify she initiated** (likely
  vendor bill-pay setup). Bourbon City Cleaning re-sent invoice 2480
  (standing flag). Firefly got a Cabin Inspection scheduled today.
  Hospitable pre-arrival message went to Imani (Nov 15–17). Tomorrow:
  **Arkansas @ Auburn, Jordan-Hare** (duplicate calendar entries 9:45 &
  11:00 PT — kickoff per tickets). **GOOGLE ONE BASIC DEADLINE IS
  SUNDAY Nov 8** — final reminder before she's home.

- **2026-11-05:** **Financial advisors (Team DeJoy — Daniel Nitschke,
  Luke Lupisella) sent "Kentucky rental: 2026 vs 2027 sale and 1031
  scenarios"** — she's weighing SELLING the Frankfort KY rental (519 W
  2nd St, the one Zillow tracks) with 1031 analysis; review on the
  plane. Travel day: UA 2131 SFO→ATL 8:45am; Mastermind Wk3 "Build
  Something You Can Sell" + Bootcamp Day 2 both hit mid-flight (replays
  planned). Leighton lands ATL 7:03pm (Nanny Q pickup, conf HOYN69).
  Friday: Auburn tour 10:30 CT → CADC Graphic Design 1:00 CT (tight —
  tour ends ~12:30); Bootcamp Day 3 = replay. Expert-network pipeline
  keeps growing: Officehours (AI data-center networking) + Arbolus paid
  advisory pinged. United purchase receipt (today's flight); Delta
  check-in email. Netflix screen outcome not yet visible in email.
  Standing: Google One Basic by SUNDAY; Tesla FSD/Connectivity Nov 13;
  Shannon proposal reply; Elite $620; Smilin Dogs Thanksgiving boarding.

- **2026-11-04:** **TN SALES-TAX FLAG CLOSED** — TNTAP confirmed "MGB
  INVESTMENTS LLC: Return Processed" ✅. **The KY house is now listed as
  "The Bourbon Trail | Hot Tub | Game Room | Fire Pit"** (explains the
  Bardstown trip) and already has a **Nov 13–15 booking**. **Netflix
  phone screen CONFIRMED for TODAY 3:30 PM PT** (Peter calls her).
  Tomorrow she flies **SFO→ATL (UA 2131, 8:45am)** for Leighton's Auburn
  weekend (Leighton lands ATL 7:03pm, Nanny Q collects; itinerary doc on
  file); Bootcamp Day 2 will be replay. Today's known conflict stands:
  Bootcamp Day 1 11:00 vs Truspine re-exam 11:30. Cognitive FX sent a
  "checking in one last time" (she went the Rising Star/Berkeley route —
  politely close it). Berkeley Dry Eye Clinic thread progressing. Turno:
  someone asked for a customer-service rep (cleaner friction again) +
  an open Airbnb Support message. Shannon NUDGED on her proposal (2nd
  send). Smilin Dogs posted holiday hours/deposits — **book George's
  Thanksgiving boarding before it fills**. UCSF earlier-slot offer again
  + test-result digest. Alchemy Springs sauna booked (new Stripe charge).

- **2026-11-03:** **NETFLIX CAME CALLING** — recruiter Peter Hughes
  (Talent Acquisition) re: **Director of Strategy, Cloud & GenAI / Head
  of Cloud Infrastructure Finance & Strategy**; she accepted the message
  and penciled a TENTATIVE phone screen **Wed 3:30pm PT** (he calls her;
  time zone unconfirmed — confirm PT vs ET!). Career dept is live.
  Medical choreography: UCSF↔Sutter CPMC **breast imaging + bloodwork
  transfer** requests sent both ways (mammogram follow-up — watch);
  Berkeley offered **Dr. Malik slots weeks of Nov 15 & Dec 7** (reply);
  UC Eye Center DRY EYE CLINIC reached out (the iVIZIA/dry-eye thread
  gets a clinic); Rising Star sent her upcoming-appointments list.
  Calendar muddle: she flew to Louisville yesterday, yet **Truspine acu
  sits at noon PT TODAY** and tomorrow is stacked in SF (QBR 9:15,
  **Direct Booking Bootcamp Day 1 11:00 — her own note says it overlaps
  the 11:30 Truspine re-exam**, Netflix 3:30) — confirm she flew back or
  these need moving. Bardstown code-enforcement call 7am today. Blessed
  Cleaning invoice 26376814; Enrich October report ready; StubHub order
  655832283 needs a ticket check (delivery type changed). Tesla Mobile
  Connector delivered. Quinn's $134 paid ✅.

- **2026-11-02 (Monday watch):** Mystery trip SOLVED — **she flies to
  LOUISVILLE today** (Breeze M27MHL, calendar "MX 229" 11:54am SFO) with
  **Avis pickup 7pm at SDF**; Tue 7am she calls **Vanessa at Bardstown
  Code Enforcement** re the code inspector — a KY-property work trip,
  likely rolling into **Leighton's Auburn visit Fri Nov 6**. ⚠️ **Tesla
  Collision San Rafael appt Nov 3 12:30 conflicts — she's in KY;
  reschedule it.** Anthropic Virtual Claude Workshop 8:30–10am today
  butts against the flight. Matchmaker candidate agreement (Brandan
  Rader) SIGNED via DocuSign ✅. Bryan checked out (write review);
  Danielle checked in. Sedgwick sent yet another leave update (Oct 30).
  Quinn requests $134 on Venmo. WF: MGB …7904 statement + new FICO.
  Subscriptions: see Nov 2 Monday watch (Build STR Wealth NEW, Ring
  add-on, Helpmyze out-of-stock; **Google One Nov 8 + Tesla Nov 13
  deadlines this week**).

- **2026-10-30:** **The mystery trip is TOMORROW** — Hertz says "check in
  for tomorrow's trip" (pairs with the Breeze flight; still not on her
  calendar — confirm destination/dates, Provo/Cognitive FX suspected).
  **Shannon sent her private matchmaking PROPOSAL** (post-consult paid
  engagement — review terms) and a **DocuSign "candidate_agreement 2.pdf"**
  arrived (via Brandan Rader = "Brandon the Matchmaker"; matchmaker
  candidate agreement — read before signing). Sedgwick sent ANOTHER
  leave update. Subscriptions: **Ring 24/7 Continuous Recording add-on
  SUBSCRIBED + a Ring trial converts TOMORROW** (decide); **Plaid
  connection to "Stronghold" + WF data-share alert** — verify she
  initiated. STR: **Imani Hamilton booked, arrives Nov 15**; Bryan
  checks out Nov 1, Danielle arrives Nov 1. Tenant rent came in via
  AppFolio (Marian Lim) ✅. UCSF new statement (bill). Do Not Call
  registration incomplete (click the verify link). Reddit developer
  account created (her Mastermind tinkering). Today is light: 1:30
  acupuncture w/ Gabi; Sadie's bday. Sat: possible WNBA GAME 7 at Chase
  Center 5pm + Halloween.

- **2026-10-29:** **Sedgwick sent another "[Important] Update to your
  leave"** (day after office hours — read the PDF; leave saga continues).
  **Travel signals: Breeze Airways "details about your upcoming flight" +
  Hertz check-in** — an unlogged trip is coming (Breeze serves Provo —
  possibly the Cognitive FX treatment week; confirm dates & add to
  calendar). Amazon Pharmacy STILL waiting on Dr. Quintana for the
  syringe Rx. New advisor-ish call today: **Courtney, Grey Letter
  Advisory 1:00** (right before One Medical 1:30). Today: TikTok+Claude
  webinar 9:00 overlaps Mastermind Wk2 10:00; Shannon's $400 consult
  3:30; **Asian Art Museum Gala tonight**. StubHub sent an event update
  on the Auburn game (parking-pass sale — check transfer went through).
  Rushmore payment received ✅. Shopify order #1859776 (unknown store).
  Tomorrow: Sadie's bday, acupuncture w/ Gabi 1:30. Standing: Rising
  Star location (did last night's 5:45 visit settle it?), UCSF earlier
  slot, Google One Basic by Nov 8, Elite $620, Kindle return dispute.

- **2026-10-28:** Shannon's $400 consult RESOLVED — rescheduled to Thu
  Oct 29 3:30–4:15 Zoom ("conflict with work"); money safe. Today:
  Peloton treadmill FINALLY delivers 8–12 (QBR 9:15 overlaps — stay
  reachable), **Rising Star VT 5:45 with location STILL unconfirmed**
  (San Rafael vs 2369 Ocean Ave — 4th repeat), dinner w/ Jane & Eleanor
  7:00. Thursday stacks: TikTok+Claude webinar 9:00 overlaps Mastermind
  Wk2 10:00 (Allie); One Medical remote visit w/ Lartily 1:30; Shannon
  3:30; **Asian Art Museum Gala** that evening; WNBA Game 6 9:30am if
  needed. Inbox: **Elite re-sent invoice 3983-4 (the $620 remainder)**;
  **Berkeley binocular-vision clinic requests her Oct 19 visit notes** —
  send Rising Star notes; **Capital One card payment due**; Anthem new
  EOB; UCSF earlier-slot offer STILL unclaimed; Dental Intelligence
  class-action notice (maybe file a claim); Epione consultation
  confirmed (new); Rushmore Servicing scheduled a mortgage payment
  (autopay OK); x.ai/Grok reminders fired re: health-insurance benefits
  due — looks like her own Grok reminder for open enrollment, verify.
  Tahoe stay closed out (Hauserman thank-you).

- **2026-10-27:** Tuesday untangled itself partly: **Shannon's $400
  consult is OFF today's calendar** (canceled/moved — confirm she
  rescheduled, it was prepaid) and a new **acupuncture re-exam w/ Gabi
  Curbelo 12:00 Truspine** was booked. REMAINING conflict: **Sedgwick
  Office Hours 1:45 (Zoom, 15 min) vs Wafa Malik arrive-by 1:45 in
  Emeryville** — take the Zoom from the car or move one. NEW: **dinner
  w/ Micah at Bon Délire 7pm Pier 3** (Superradiant). Amazon return
  problem: **they received MORE items than expected in the Kindle return
  and marked part refund-INELIGIBLE** — chase support to recover the
  extra item/refund. Kokkari deposit refunded (last night's res dropped
  for Game 5). Blessed Cleaning completed both Firefly cleans ✅ (new
  cleaner solid). Bryan guest thread handled by Norayne (co-host).
  Peloton treadmill delivery RESCHEDULED to Wed 8–12 window; Wed also:
  QBR 9:15, Rising Star VT 5:45 (location STILL unconfirmed), dinner w/
  Jane & Eleanor 7:00. Amazon Pharmacy requesting syringe Rx renewal from
  Carlos Quintana MD. Experian alert = Tesla loan balance (expected).
  Zara refund ✅. Sedgwick docs deadline was yesterday — confirm the APS
  went in; office hours today is the checkpoint.

- **2026-10-26 (Monday watch):** **SEDGWICK MEDICAL DOCUMENTATION DUE
  TODAY (Oct 26) — her own calendar note says the leave claim could be
  DENIED (no pay) without it; Sedgwick 844-888-9393 opt 2.** Tuesday is
  TRIPLE-BOOKED: Sedgwick Office Hours 1:45 (Zoom) vs Wafa Malik arrive
  1:45/appt 2:00 in EMERYVILLE vs **Shannon Lundgren $400 strategy consult
  2:00–2:45 (Zoom, paid)** — plus PT #3 at 10:50 and Mastermind Wk2 at
  10:00. Tonight: WNBA **Game 5 (if necessary) at Chase Center 5:00**
  collides with the 5:30 Kokkari reservation (second Kokkari res also sits
  on Tue 5:45). Tahoe wrap: checkout 11, Mary Kate dropped in Truckee
  (2:26 flight), trash to bear hut; Brandon's group checked out at Firefly
  — write review. "Brandon the Matchmaker" call 11:30 (a 4th matchmaker
  channel). Superradiant: admin created/reset her **@superradiant.ai
  Google Workspace account** — advisor role live. Inn Shop: Search
  Console reports 5xx + noindex + sitemap indexing failures — fix when
  back. StubHub: Auburn parking pass SOLD — transfer the ticket to the
  buyer. Subscriptions: see Oct 26 Monday watch (Anthropic, Sonic;
  Sevier autopaid). TN tax confirmation STILL unseen.

- **2026-10-23:** **Superradiant end-game: she sent a revised/redlined
  agreement Wed night; Micah replied "looks good overall" + offered a call
  (202-642-5695) — deadline is TODAY 5pm PT.** Dr. Cook finally replied to
  the intake: "When are you available to meet?" — send availability (old
  flag nearly closed). Sedgwick: she emailed the leave team AND booked
  **Sedgwick Office Hours Tue Oct 27 1:45pm** (leave flag in motion).
  Auburn: niece Leighton's Graphic Design info session confirmed Nov 6
  1pm CT (she fixed the email on file). STR strong: **Bryan in-house
  Oct 23–Nov 1 (9 nights), Danielle booked Nov 1–5**; clean scheduled
  Nov 19→24 turnaround. UCSF: Dec 3 9:15 booked + an EARLIER waitlist
  slot offered in MyChart. Venmo: $570 to Quinn for "G's teeth" — vet
  dental; add receipt to MetLife claims. Tesla: first Supercharger
  congestion fee waived (don't charge past 80% at busy stalls). Tahoe
  day: Alejandro call 10:00 overlaps the 10:30 Reno haircut; then RNO
  pickup 12:45 (Kelly/Mary Kate), Everline, 4pm check-in, Camille at
  dinner. Inn Shop work formally paused until Monday.

- **2026-10-22:** **Elite Cabin Care PARTIALLY PAID — $550 toward invoice
  3983-4 ($1,170); $620 still outstanding** (plus older 3842-2 $585 if
  unpaid — flag continues at reduced size). **Superradiant offer now has a
  deadline: sign by Fri Oct 23, 5pm PT** (Micah extended it). The Thursday
  triple-book (dental 1:30 / UCSF video 2:30 / acupuncture 2:30) was
  STILL live this morning. TAHOE WEEKEND is on: Courtyard Reno tonight →
  Fri: haircut+keratin 10:30 Reno (must end 12:15) → RNO pickup (Kelly
  12:57, Mary Kate 1:17) → Whole Foods/Target → Everline → check in 271
  Tahoe Woods 4pm; Camille arrives ~dinner Fri, leaves Mon 8am. All About
  Bugs completed TN pest service (acct 10389); Zelle to Marleny
  Salvatierra $120+$15; Clindamycin Rx being prepared; Altais MyChart new
  test result; WP Engine account must be ACTIVATED within 7 days (Inn
  Shop). Autolab×Shepherd intro landed — joint event Nov 1, she's
  attending. Watch: TN tax filing confirmation not yet seen (was due
  Oct 20); Google One Basic cancel-by-Nov-8 stands.

- **2026-10-21:** **THURSDAY TRIPLE-BOOK: dental 1:30–2:30, UCSF video
  visit w/ Orbeta 2:15 join/2:30 appt, acupuncture 2:30–3:30** — all
  three on Oct 22; one must move (UCSF rescheduled to Thu after Tuesday's
  in-person). TODAY: Micah (Superradiant) call 3:00–3:30 runs into the
  3:30 skin check in Greenbrae — travel impossible; take the call from
  the car or move one. Bills landed: **Norwood Heating & Cooling $302**
  (invoice 1240), **Litwin Kach LLP $748 due in ~15 days**, Sevier
  Electric due Oct 25 (has autopay — verify), SFPUC water bill. **Liberty
  Mutual pet policy renewal notice for George** — review (she also holds
  MetLife; two pet policies?). STR: Keqi AND Neavy both left 5 stars —
  write reviews back; Women's Collective slipped to Oct 27+. Inn Shop
  work deepening: WP Engine access requested, Apple Business "Marketing
  Administrator" invite, Bing Places invite, and she sent a progress
  update (Google indexing fixed). Superradiant: her site feedback
  appreciated; Micah intro'd to Jeffrey Drake (Litwin Kach). One Medical:
  reply from care team + open Action Item. Maven AI PM Bootcamp
  COMPLETED. Credit score improved (Capital One). Home Depot order lands
  Sat. Claire confirmed next step w/ Shannon.

- **2026-10-20:** **Google One upgraded to AI Pro (5 TB, via Google Play,
  renews Nov 19) — the old Basic 100 GB plan must be CANCELED by Nov 8 or
  she's double-charged** (Google's own email says so). **MetLife RECEIVED
  the vet claims on policy #1562804** — the blocked-claims flag moves to
  "awaiting review" (vet-receipt saga nearly closed). Reliable Pest
  Control (KY) sent the invoice + offered **$135/mo recurring BNB service,
  no contract** — decide one-off vs monthly. Blessed Cleaning $170 paid
  via QuickBooks (new TN cleaner in action); Turno: Lori completed a
  project (old Turno flag closing). Red Cross CPR/AED certificates issued
  ✅. ResortCleaning scheduled the Nov 11–15 departure clean (Stephanie's
  stay). SPS mortgage statement available. Calendar notes: **Renew PT #2
  (4:10 today) vanished from the calendar** — confirm she canceled by
  phone (24h policy, $100 fee); Mastermind Wk1 at 10:00 PT; UCSF
  new-patient 1:15 (arrive 12:45, bring imaging); squash rebooked to
  6:30–7:30 Court 3. Wed Oct 21: QBR WorkUp 9:15, Rising Star VT 1:30
  (location STILL unconfirmed SR vs 2369 Ocean Ave), skin check 3:30
  Greenbrae, **WNBA Gm 3 5:00 vs SHACK15 Live & Unwine'd 5:30 CONFLICT**,
  and Laura Moore + Brandon Grady BOTH arrive — verify turnover.

- **2026-10-19 (Monday watch):** **SUPERRADIANT ADVISOR INVITE — Micah sent
  the advisor agreement for her signature** (Oct 17; new superradiant.ai
  design she picked is live — she's advising this startup). **TN Sales &
  Use Tax return DUE Oct 20** (monthly, MGB Investments LLC, TNTAP — the
  one she fell behind on in Sept). **Dental Oct 22 1:30 still
  UNCONFIRMED** (Marina Tooth Fairy nudged twice). **Wells Fargo alert:
  data shared with "JPMorganChase Pay and Transfer"** — verify she
  initiated it. STR: Keqi's stay went smoothly (❤️ reaction); review
  requested for Otziel (Oct 16–17 guest); **Stephanie confirmed Firefly
  Nov 11–15** (the gap got booked); $1,003.40 payout → MGB checking 7904;
  Ethan's Nov 20–24 request outcome unseen — confirm it didn't expire.
  Tue Oct 20 is heavy: Mastermind Wk1 10am PT (calendar label says ET but
  instant is 10:00 PT), UCSF NEW-PATIENT visit w/ Lindsay Orbeta 1:15
  (arrive 12:45, bring external images — replaced the video visit), Renew
  PT #2 4:10, squash w/ Rahul 6:00. Her Day Ahead also flagged ServiceMac
  mortgage-insurance doc resubmission (loan …0053) — ties to the
  insurance-restart flag. Norton Equifax alert = Tesla financing again
  (expected). Subscriptions: see Oct 19 Monday watch (Facetune, Mastermind,
  Vevye).

- **2026-10-16:** **Airbnb reservation REQUEST pending — Ethan, Firefly
  Nov 20–24** ("me and my gf… time alone") — accept/decline before it
  expires. SF house cleaning (Women's Collective / Mission Action): her
  requested dates unavailable; they offered **Oct 24 or later, 1 cleaner
  4 hrs $190** — needs her reply (recurring-appointments goal finally in
  motion). UCSF: an appointment was RESCHEDULED to **Oct 20 1:15pm
  (arrive 12:45)** + new After Visit Summary, letter, and MyChart msg.
  Anthem: ANOTHER out-of-network notice (claim …V3687). Nordstrom pickup
  expires — last day. Tablesweep: Resy's reseller crackdown restricted
  some members' accounts; check hers still works before the weekend's
  reservations (Chase date Sat). Enrich/Cherry weekly update; earlier in
  thread Franchesco explained Hospitable shows base rate (channel markup
  + cleaning fee roll into Airbnb's nightly). ResortCleaning: one Turn
  rescheduled off 10/16. Dental reminder: Marina Tooth Fairy **Oct 22
  1:30pm**. Chase date now on calendar: Sat 7pm, Indigo, 3321 Steiner,
  res #10589. Sat also: Nick's bday, MRC Spritz Run (not RSVP'd), WNBA
  Finals Gm 1 (Valkyries!). GLG + LinkedIn pinged paid data-center
  consults (3rd/4th expert-network channels). Peloton delivery call today
  (treadmill lands Oct 19).

- **2026-10-15:** **Sedgwick sent an "[Important] Update to your leave" —
  attached PDF, "action may be required"** (new: she has a leave on file;
  keep details minimal, she should read the PDF). Anthem PROGRESS: two
  claims SUBMITTED Oct 14 (4–6 wk processing) + one draft still open —
  claim-filing flag largely closing. Elite Cabin Care re-sent invoice
  3983-4 $1,170 (payment request; running total ~$1,755 — reconcile flag
  stands). Rising Star sent a Vision Science Labs VT assignment invite
  (code bpaDb4) and Cognitive FX's Megan sent the post-consult info
  packet. Innshop: Matt sent Google Ads + Analytics admin invites — accept
  both (Meta invite earlier). CSSI (Angela Lipsey) followed up on study
  RESULTS #204857-01 — any questions? UCSF MyChart new message. Amazon
  Pharmacy auto-refill (syringes) ships ~Oct 19, edit by 4pm today.
  Calendar: the **duplicate UCSF/Orbeta entry was deleted** (one remains,
  3:30 join/3:45 appt) and the **9:00 Wells Fargo block is gone** — WF
  follow-up draft still sits in Gmail Drafts, unresolved. Today's
  overlaps: acupuncture 1:30–2:30 vs ARK Live 2:00; "Close Out" 3:45 vs
  UCSF visit; 7pm VT log vs Dominos & Dice 6–8. Firefly: Departure Clean
  Oct 16 (service 10/17); Keqi stays Oct 17–20 (check-in msg auto-sent);
  Emmy reply STILL unconfirmed before her Oct 16 arrival. NEW: Peloton
  TREADMILL — they call Oct 16 to schedule Oct 19 delivery.

- **2026-10-14:** Tesla post-delivery dates: FSD Supervised trial active now,
  paid FSD subscription starts **Nov 13** (order SBSYHJA0I4CE0I138) and
  Premium Connectivity trial also ends **Nov 13** — two new charges land the
  same day unless she cancels; plus a **Tesla Collision San Rafael service
  appt Nov 3, 12:30** already on the books (VIN 7SAYGDEE9RF051864). STR:
  **Emmy (Firefly, arrives Oct 16–17) sent a message that's UNANSWERED** —
  reply before check-in; Lauren left 5 stars despite the refund (write her
  review back); Laura Moore AND Brandon Grady both arrive Oct 21 (check for
  double-book vs turnover). Elite Private Search CONFIRMED the Chase date:
  **Sat Oct 17, 7pm**, reservation under first names. Claire Wexler sent her
  consultation recap. Anthem: out-of-network notice on claim K9584 + new EOB.
  Norton flagged a new TransUnion account = Tesla financing (expected, file
  was frozen after). Propranolol refill due; WSJ renewal reminder. Her own
  Thu 9:00 block: follow up with Wells Fargo on MGB Delaware LLC (draft
  saved in Gmail Drafts; Dan 628-237-4642, Dyanna 415-738-1060). Thu 3:30 +
  3:45 UCSF video visits w/ Lindsay Orbeta are DUPLICATES — delete one.
  Cognitive FX consult firmed at 10:00 PT today (event updated Oct 13).

- **2026-10-13:** TESLA DELIVERY DAY — Model Y Express Pickup 4:30pm at
  Tesla Colma (plate BZS2242, bring license). Credit activity matches the
  purchase: new TransUnion inquiry + Experian new account + she FROZE her
  TransUnion file Oct 12 (smart). Matchmakers: she shortened Bonnie to
  1:00–1:30, Claire follows 1:30–2:00 (stale "Shannon" 1:00 placeholder
  still on calendar). Dr. Cook 3:30 appt PENDING — intake form must go to
  blesleycook@gmail.com to confirm, and it collides with the 4:30 Colma
  pickup. iVIZIA dry-eye drops subscription OUT OF STOCK (she depends on
  these — needs an alternate source). Cognitive FX consult Wed (calendar
  says 10:00 PT; confirm vs Amanda's "11am" email). NEW: she's now a
  Google Business Profile manager of "Inn Shop Ski & Board Rentals at
  Palisades Tahoe" (Tahoe thread: listings watch + Oct 23–26 trip). Jen
  sent a "JV Logo" (helping Jen's brand?). Anthem denied part of claim
  O5676. Verizon $117.68 autopaid.

- **2026-10-12 (Monday watch):** TUESDAY MATCHMAKER TRIPLE-BOOK: Shannon
  call 1:00–1:30 vs Bonnie Winston Zoom 1:00–2:00 vs Claire Wexler
  1:30–2:00 — Bonnie overlaps BOTH; must reshuffle. Tesla: password reset +
  new passkey + Model Y config UPDATED (2024 LR AWD, Stealth Grey) Oct 11 —
  presume her, confirm. Becky left 5 STARS at Distiller's (4th straight
  5-star). Turno: one Lori project completed, another not started. Mercor
  expert-network pinged (she's already in their network — a 3rd paid-
  consult channel). Subscriptions: Snapchat+ $5.99/mo NEW; PriceLabs
  charges Oct 13. Nordstrom pickup by Oct 16; Sephora pickup waiting.

- **2026-10-09:** NEW ENTITY observed: Wells Fargo account opening is for
  **MGB INVESTMENTS DELAWARE LLC** (3rd entity after TN + KY LLCs) —
  DocuSigns signed last night, banker Dyanna Jenkins confirming. Lauren's
  $189 refund explained: she reported issues at check-in + a loft window
  left open (thread resolved politely — relay to Kaitey/Shawyne). She
  booked a **Tahoe City Airbnb Oct 23–26** (guest trip — matches the Tahoe
  listing alerts; scouting market?). Puppies & Yoga Sat 9am w/ Kate (moved
  to 633 Vallejo). Self-made to-do today: flu shot, email both
  matchmakers, Dr. Cook forms → Huron. CPR/AED course Oct 18 1–5:30
  confirmed. Berkeley encrypted receipt thread continued. Alissa + Becky
  check in today.

- **2026-10-08:** SHE ORDERED A TESLA MODEL Y 🚗 (order RN129949153,
  delivery tasks pending in the app; Tesla passkey added). SUPERHOST
  renewed for another quarter. Sent Lauren (Firefly Oct 7–9) a $189
  partial refund via Airbnb — reason unknown. UCSF appt moved to Oct 21
  2:30. VT backup appt added Feb 17. TODAY'S CONFLICT: One Medical Zoom
  w/ Lartily 2:00 vs Wafa Malik in Emeryville (arrive 2:30) — can't do
  both. Keqi booked Firefly Oct 17–20. Google AI Studio spend-capped her
  idle Gemini project (harmless).

- **2026-10-07:** Elite invoice now 3983-4 = **$1,170** (4th weekly bump;
  + $585 = ~$1,755 — likely accumulating turnover cleans; reconcile with
  Shawyne). George receipts: Quinn says Animal Medical Clinic emailed them
  to Meredith but they never arrived — she must CALL the clinic to fix her
  email on file (MetLife claims #1562804 in review await receipts). TWO
  United bookings ticketed this morning (H4KVJQ + H4P45M) + flight credit
  DQKJY7 — verify intentional. Berkeley wants **$230** to fill out
  medical-leave paperwork — decide pay vs. ask another provider. PG&E gas
  smart-meter replacement at 1931 Filbert is TENANT's to schedule (landlord
  confirmed). VT schedule reshaped (Nov 4→11, Nov 25 dropped; asked about
  partial prepay). Mammogram screening tonight 7:15 CPMC. Spring Fertility
  app message waiting. EyeBuyDirect glasses ordered.

- **2026-10-06:** She self-organized the Turno problem into a 9am "STR
  follow-ups" block: Kaitey (NEW TN cleaner), Shawyne (French-fry clean
  credit), Wes (KY: pink cushion, loose upstairs toilet, AC Freon), Enrich
  Zoom. NOTE: her task calls the KY house "**White Oak Estate**" — new
  name observed alongside The Distiller's Estate. Airbnb will charge HER
  $952.82 in 3 days (guest-side trip). Amazon advance refunds: $119.44 +
  $32.58 + $9.65; Steve Madden return shipped. proSapient expert-network
  outreach (2nd network). Tonight TRIPLE-booked: Kate walk/dinner 4–6:30 vs
  Portugal @ Shack15 5:30–8 vs Catarina dinner 7. Tomorrow: John Mayer
  Sphere presale 10am, "Dr Colvin 12:15" vs recurring block, Emma Lutz
  video 1:30, Alison Lacey 3:00, Peter's housewarming RSVP deadline.

- **2026-10-05 (Monday watch):** Turno: Lori REPORTED A PROBLEM at a
  property Oct 4 (details in Turno) — review. Avis account: password reset
  → locked → changed within minutes Oct 4, plus a Labcorp password change
  same day — likely her own cleanup (Avis rental 27712723US3 canceled, no
  charge), confirm it was her. Nick left 5 STARS at Bourbon Trail. Today =
  her meticulously planned double vision day (San Rafael 11am → UC Berkeley
  1:30, drive blocks self-built). Mike Hostetler call Tue 1pm; Catarina
  dinner Tue 7pm; acu Tue 2:30. Anthropologie 2nd return processed. Home
  Depot pickup ready (by Oct 12). Subscriptions: Peloton NEW, Audible 3
  idle credits, UCSF plan $193.62/mo — see watch section.

- **2026-10-02:** Vrbo says the Firefly listing "will be visible to
  travelers soon" — the unlisted-Vrbo flag is resolving. Openly homeowners
  insurance application (BQ01-PMADVNP) DocuSign VOIDED — likely the lapsed
  Goosehead quote; restart if coverage still wanted. Wells Fargo BUSINESS
  CHECKING appointment today 10:30 (Cow Hollow, bring 2 IDs) — KY LLC
  banking finally moving. New invoice: Bourbon City Cleaning #2480 (KY).
  PT home program received from Nicole. Olympic Club FY2027 dues INCREASE
  letter + statement. Delta flights booked for Leighton Vihrachoff (Nov
  5 + 8, forwarded to family); Auburn visit registered. Labcorp results
  ready; Anthem EOB posted. Monday Oct 5 = double vision day: Dr.
  Schumacher 11am + UC Berkeley Opt 1:30pm.

- **2026-10-01:** GEORGE'S MEDS SOLVED — Venmo'd Quinn $248 for a 6-month
  Simparica Trio supply; Chewy Autoship payment still broken but urgency
  gone (downgrade flag). Bourbon Trail Nov 12–16 reservation HMRM8N2ZPK
  CANCELED — the Clayton/Jen double-book resolved itself, but those dates
  are now open inventory. Stephanie (Thanksgiving guest, Nov 24–28) asked a
  question in Airbnb ("we have 2 little…") — reply needed. Vision: Berkeley
  test results sent to Rising Star; Dr. Schumacher follow-up Mon Oct 5 11am;
  acu shuffled (Oct 2 canceled, Oct 8 11:30, Nov 6 added). First Renew PT
  session today 4:10. GitHub App "Claude" requested updated permissions
  (her call to approve). AppleCare+ monthly receipt.

- **2026-09-30:** Global Entry: passport on file EXPIRED — update in TTP
  (PASSID 984453573). Elite invoice grew AGAIN: 3983-3 now **$975** (+ old
  $585 = ~$1,560 outstanding). 4th United refund processed. October is
  filling: Nick (Bourbon Trail Oct 1–4), Lara (Firefly Oct 2–6), Lauren
  (Oct 7–9), Becky (Distiller's Oct 9–11), Alissa (Firefly Oct 9–16) — all
  pre-arrival messages auto-sent. Escitalopram DELIVERED; Bupropion +
  Propranolol being prepared. Matchmaking: Shannon → book Claire Wexler
  next; Bonnie Winston call today 3pm PT (NOT on calendar — conflicts with
  3pm recurring block). Filbert parking $622 autopaid (Marian Lim). New
  session branch observed: claude/exercise-progress-tracker (her vision-PT
  tracker work) — grooming-watcher CI noise on it is expected.

- **2026-09-29:** X/Twitter says account MeredithB26801 SUSPENDED for
  "inauthentic activity" — advised to verify directly at x.com, not via
  email links (possible phish). NEW BOOKING: Becky Smith (Berea, KY) at The
  Distiller's Estate arriving Oct 9. Enrich answered pricing: TN October has
  only orphan gaps, rates adjusting through Nov, 31-day booking window.
  Matchmaking double-track: Shannon calls today 4pm; Bonnie Winston call
  Wed 3pm PT. Brain Health lecture is VIRTUAL (link emailed) — eases today's
  stack. Escitalopram delayed a 3rd time → Sep 30. Tonight: dinner w/
  Camille (Sausalito 6:30) CONFLICTS with improv Session 3 (7pm, Sutter).
  Magnum bike order shipped; West Village 1BR off-market follow-up.

- **2026-09-28 (Monday watch):** Sharon left 5 STARS; two Airbnb payouts in
  flight ($1,637.17 + $533.58 → MGB …7904). Elite completed the Firefly
  turnover; Turno's Lori finished her project — cleaning flags clear. Ryan
  Kotarba arrives at The Distiller's Estate today; Lauren at Firefly Oct
  7–9. Meredith built her OWN vision-therapy tracker artifact + daily 7pm
  "log exercises" calendar block (Hart chart, Brock string, pursuits,
  saccades) — health dept self-started. Venmo: $164 George allergy shot +
  $62 camping to Quinn. Escitalopram delayed to Sep 29. Abyssusnet followed
  up 3x (pushy — vet before engaging). Tue Sep 29 is over-stacked: AI
  Conference Day Zero (Pier 48) vs 11am acu vs noon Brain Health talk vs
  2:30 UCSF Indigo Leon vs 7pm improv. Subscription watch: Netflix
  $19.99/mo via PayPal newly observed; Target 360 renewed; Apple News+
  expires Oct 8.

- **2026-09-25:** Berkeley itemized receipt received (Virtru encrypted —
  she got the flow working and replied); with the VT codes she now has
  everything for the Anthem claim (drafts still pending). Acupuncture
  rescheduled to today 10:30 w/ Gabi Curbelo (150 Lombard); further changes
  Sep 29 11am + Oct 1 2:30pm. REI bike PICKED UP (Salsa Journeyer) — flag
  closed. Anthropologie return processed, refund pending. **Raya+ $49.99/mo
  expiring ~Sep 27** — renewal decision. Abyssusnet expert-network
  consultation request re: AI agents (possible paid-expert-call opportunity;
  vet legitimacy). Vita Brevis Club application link received. Rachel at
  Firefly Sat–Mon; departure clean scheduled.

- **2026-09-24:** Elatia round-2 coaching PAUSED at Meredith's request —
  she's starting **6 weeks of vision physical therapy** (concussion
  follow-up); Elatia responded graciously; today's 9am session removed.
  Renew PT BOOKED: 3 appointments, first Oct 1 4:10pm w/ Nicole Sabes (659
  Commercial St) — waitlist flag closed. Truspine acu re-booked today
  10:30am. TWO more United refunds processed — United duplicates fully
  closed. North Nelson Water (KY): autopay + paperless enrolled, invoice
  paid. Rachel arrives at Firefly Sep 26–28. Enrich: asked Franchesco about
  dropping Oct/Nov prices to fill two open KY October weekends. Oura
  sign-in code observed (possibly connecting Oura data — wearable-sync
  opportunity). Danielle Martino moved to Fri 1:00pm. Friday: Claude
  Meetup "AI Back Office" at Mox 2–4pm (setup-instructions email received).

- **2026-09-23:** Wednesday triple-book RESOLVED — Truspine acu canceled,
  Well Woman + Emma Lutz video off today's calendar; Danielle Martino 1:30
  (Embarcadero) stands. Elite Cabin Care invoice 3983-2 GREW to **$780**
  (was $390) — with the standing $585 (3842-2) that's ~$1,365 outstanding.
  Vision-therapy billing codes received from Rising Star Vision (92066 $260 /
  92065 $330); Anthem claim-submission draft awaiting completion; VSP benefit
  details received. Cucalon Ortho reported an email breach — treat mail from
  info@cucalonortho.com with caution. Subscriptions: Apple News+ expires
  Oct 8; SF Chronicle CANCELED; new Amazon Subscribe&Save (Rodial concealer);
  Escitalopram on Amazon Pharmacy auto-refill; LMNT + Cymbiotika orders.
  Serge (Autolab) replied to her Mo/Shepherd intro. Kindle refund issued.

- **2026-09-22:** KY PERMIT APPROVED — Karen Nanney issued the change-of-use +
  interior-alterations permit for 980 Colonel Cox Rd (receipt attached, copy
  to code enforcement); Lori/Two Bees will sign+file the Local Responsible
  Contact form (CUP #3328). P&Z flag CLOSED. United refund processed (ticket
  …5905) — duplicate-booking flag CLOSED. Berkeley binocular-vision clinic
  replied twice via Virtru ENCRYPTED email (billing codes + waitlist) —
  Meredith must verify identity to read. Renew PT waitlist slots offered.
  Wayfair (Chris Bresnahan) calling today re: $795 pink chairs refund +
  outstanding balance (Becky-related). WEDNESDAY TRIPLE-BOOK: One Medical
  Danielle Martino 1:30 (Embarcadero) vs Truspine acu re-exam 1:30 (Telegraph
  Hill) vs Well Woman 1:45 (San Bruno). Shannon's Circle matchmaking intro via
  Cassindy — Shannon awaiting scheduling reply. Elatia Thu 9am confirmed.

- **2026-09-21 (Monday watch):** DIRECT BOOKING WON — a guest also named
  Meredith Bledsoe booked Firefly direct **Feb 16–24, 2027, $2,454**
  (HOST-MBNNGJ, paid) — but Hospitable flagged guest verification for manual
  review. Miles left 5 STARS at Distiller's; Airbnb payout **$1,637.17** sent
  (arrives ~Sep 25); Ryan Kotarba arrives Sep 28. Turno: cleaner Lori has NOT
  started a turnover project — flagged. THIRD United booking (NH0ZG4) in a
  week. Elatia round 2: NDA DocuSign + Stripe invoice (3 installments),
  Thursdays 9am recurring. Anthropologie return label issued (concussion
  accommodation). Pest control serviced the TN cabin. Her Tue Sep 22 is
  5-appointment medical day + OCWC workshop 6–8pm OVERLAPS Improv 7–9pm.
  Also observed: a separate "Your Day Ahead" self-email automation
  (meredithbledsoesf+cc@gmail.com) is now running — not one of ours.

- **2026-09-18:** ANOTHER BOOKING — Alex Schreiber at Firefly **Mar 29–Apr 2,
  $2,855** (turnover clean auto-scheduled). But a Vrbo reservation Feb 11–14,
  2027 was "canceled by the host" — likely Quinn retrying via Vrbo and hitting
  the unlisted/sync issue; verify. TWO United bookings within an hour
  (IZYPJE + IPST48, eTicket issued for IPST48) — flagged possible duplicate.
  Larry Friedberg engagement PAUSED at Meredith's request (health first —
  gracious response). Sedgwick faxed STD medical-documents request to Lartily
  Mateo (One Medical PA); One Medical video visit with Lartily TODAY 2pm —
  NOT on her Google Calendar. Costco refunded $1,737.99. Jason Hoopet arrives
  at Firefly Sat Sep 19. Amazon recruiter InMail (Principal Finance, Amazon
  Ads). Bank flag CLOSED (Airbnb payout verified Sep 16).

- **2026-09-17:** WINS — Airbnb payout method now VERIFIED/ready (MGB KY
  Checking …5413); bank flag mostly resolved (confirm Hospitable side shows
  verified too). NEW BOOKING: Pat Kinney at The Distiller's Estate
  **Nov 24–28 (Thanksgiving), $2,993**. Chewy: Autoship order started prepping
  then order #5217935807 was CANCELED 10 min later — payment issue suspected,
  George's supply gap continues. Anthem DENIED part of a claim (svc Sep 9,
  ending E5418). Hospitable $59 monthly invoice due. Elatia sent "Next Steps +
  Pricing" proposal. Maui Westside pre-arrival email for Konea 1019 (3
  nights). REI bike ready at Corte Madera. Cost-seg 1245/1250 answer arrived
  from Chelsea. Miles arrives at Distiller's Estate today.

- **2026-09-16:** Quinn Lovingood's Firefly direct-booking request (Feb 10–14,
  2027) EXPIRED unactioned — booking lost (ResortCleaning auto-cancelled the
  Feb turnover). Elite Cabin Care sent a SECOND invoice: **$390 (3983-2)** on
  top of the standing $585 (3842-2). Karen Nanney (Bardstown P&Z) asked for
  floor plans for the permit application — reply needed. Miles arrives at The
  Distiller's Estate Thu Sep 17. Spray-tan appt (Sep 15) cancelled by the
  salon. Google/Sedgwick payroll case open — pay breakdown received, Meredith
  disputing STD amounts on the Sep 11 paycheck. Capital One: credit score
  improved. Bank-verification saga continues (third Plaid connection Sep 15).

- **2026-09-15:** Firefly direct-booking request from Quinn Lovingood
  (Feb 10–14, 2027) expiring same-morning — flagged urgent. Hospitable payout
  bank: PROGRESS — Wells Fargo connected via Plaid (twice) and Airbnb sent a
  $0.01 test deposit to MGB Investments KY Checking …5413, but Hospitable
  still shows unverified (micro-deposit confirmation likely pending). Airbnb
  passkey added + payout method changed Sep 14 (flagged for her to confirm it
  was her). Franchesco (Enrich): Firefly **Vrbo listing appears UNLISTED** —
  she must verify on Vrbo directly. New UCSF MyChart message. Nelnet student
  loan statement posted. Cassindy call mixup Mon resolved (rescheduled).

- **2026-09-14 (Monday watch):** DIRECT-BOOKING PUSH — KY property rebranding as
  **"The Distiller's Estate"** (Lovable site live, first visitor; Bardstown KY
  P&Z work: garage sq-footage petition, STR permit $100 mailed, pool permit
  question). **fireflycottagetn.com** registered ($20/yr Squarespace) but
  hello@ forwarding BOUNCES (MX misconfigured) and its ICANN verification is
  pending; mgbkids verification apparently never done (deadline passed —
  check status). Hospitable payout bank flipped to UNVERIFIED. Subscriptions:
  added **PriceLabs $34.98/mo** (dynamic pricing). TN sales-tax payment
  processed — TNTAP fully closed. Mortgage servicer SPS account created.
  Amanda left Firefly 4 stars (first non-5). Elatia weekly Tue/Thu; improv
  Foundations starts Sep 15.

- **2026-09-07 (Monday watch):** First Airbnb payout landed in MGB Investments
  LLC checking (…7904): $1,172.82. KY Certificate of Existence obtained (for
  Wells Fargo business account — appts Sep 8, conflicting confirmations vs
  Sep 9, flagged). mgbkids has Google Workspace now (meredith@mgbkids.com) but
  domain verification STILL pending — 4th notice, suspends ~Sep 13. Goosehead
  DocuSign still unsigned (re-reminded). Guest trip booked: Vegas Airbnb
  Dec 28–Jan 2 (11 beds; prior reservation canceled/refunded). Larry Friedberg
  advisory call Sep 8. No new subscriptions this week.
- **2026-09-03:** RESOLVED — TN sales & use tax returns for MGB Investments LLC
  filed (Jun/Jul/Aug) and processed by TNTAP. Starlink price dropped to
  $130/mo. Squarespace mgbkids verification still pending (3rd notice —
  suspends ~Sep 13). Still open: Elite Cabin Care $585, Goosehead DocuSign,
  KY LLC compliance. Stephen Crosby arrives at The Old Kentucky Estate Sep 4–7.
- **2026-09-02:** Anthropic passed on the Finance & Strategy Manager role
  (gracious close; recruiter Lynda wants to keep in touch — comp-analyst should
  log this). Meredith is on medical leave this week (told Larry Friedberg;
  Sedgwick office hours booked) — keep briefs gentle, deprioritize work blocks.
  KY listing watch: Clayton confirmed Nov 12–16 AND Jen pre-approved Nov 13–16
  at The Bourbon Trail — flagged possible double-book. New subscription via
  phone: myze/iVIZIA eye care (needs email confirm). Laura booked Firefly
  Oct 21–23. She's attending "Build Advanced Agents with Claude" Sep 3.
- **2026-08-31 (Monday watch):** 🎉 FIRST ETSY SALE — KidsColoringBonanza sold
  "Friendly Not Scary Halloween" for $4.99 (Aug 29, order 4159407528). Domain
  **mgbkids** bought on Squarespace (ICANN verification pending — 15-day
  window). Second LLC surfaced: **MGB INVESTMENTS KENTUCKY LLC** (LegalZoom
  compliance steps pending) — TN entity is MGB Investments LLC. Career: coach
  **Elatia Abate** engaged (NDA signed, paid via Stripe; strategy call Aug 31);
  interview coach Larry Friedberg pending scheduling. Health: Cognitive FX
  exit packet received (concussion follow-up to book). George's meds reminder
  is a recurring Tue 9am event ("Give Jorge his heartworm and flea pill").
  Subscriptions added: Netflix $19.99/mo (PayPal), UCSF payment plan $193.62
  autopay (Sep 4), Filbert St parking $622/mo (AppFolio autopay), Elatia Abate
  coaching (recurring Stripe invoices), Squarespace domain (annual).
- **2026-08-28:** NEW VENTURE — Etsy shop **"KidsColoringBonanza"** opened
  overnight ($29 setup fee paid, identity verified, 2FA on; listings not yet
  live — listing-poster/PR #22 is the natural next tool). George booked at
  **Pawsitively Groomed Pet Salon**, Sep 1 12pm, 1427 Broadway Burlingame
  (booking 64XXZE) — new groomer for the roster. **Netflix $19.99/mo via
  PayPal** spotted — add to subscription inventory Monday. OpenAI call moved
  30 min earlier (10:30am PT Aug 28).
- **2026-08-27:** OpenAI intro call scheduled too (Aug 28, 11am, Vanessa King)
  — two AI labs in two days. A "claude/hackathon-rsi-idea" branch appeared in
  the repo (from Sunday's RSI hack — she's building something; ask her about
  it). UCSF Neuro Recovery follow-up Aug 28 9am (concussion care continuing).
- **2026-08-26:** CAREER MILESTONE — Anthropic interview scheduled (Hiring
  Manager Screen, Aug 27 10:30am PT, Daniel Feeney). Allie K. Miller replied to
  Meredith's InMail. Chewy card issue resolved (order shipped). Tahoe trip
  Aug 27+ (she's also getting Tahoe/Olympic Valley listing alerts — possible
  property #3 hunt; ask before assuming).
- **2026-08-24 (Monday watch):** Maui trip canceled Aug 23 (minor head injury —
  Four Seasons refunded; United return A3QEP4 + Hertz still to unwind). KY
  house's Airbnb listing is titled "The Bourbon Trail"; first KY guests
  (Melissa) left 5 stars. Becky's Cowork onboarding started organically
  (expense-reconciliation prompt sent; she's connecting Gmail) — becky-ops is
  live in practice. Subscriptions: added Starlink $140/mo; Ring presumed
  converted. Note: a separate "Your Day Ahead" daily-brief email (from
  meredithbledsoesf+cc@gmail.com) also runs — avoid duplicating it.
- **2026-08-17 (Monday watch):** Old Kentucky Estate live on Airbnb — 3 bookings
  (~$6.7k). Subscription inventory: added NYT, Hospitable $59/mo, Target Circle
  360. Standing flags still open: Ring (converts ~Aug 21), Chewy card.
- **2026-08-14:** Jamal's Friday run: noted birthday (Aug 14) and Obie as the
  cabin's landlord insurer (inspection notice received).
- **2026-08-12 (v3.1):** Added `ventures/` folder: README.md portfolio naming
  **Confetti Confessions** and **Haven** explicitly, plus `skill-ideas.md` — a
  brainstorm area for skills to sell to companies, seeded with 8 ideas traced
  to things already built.
- **2026-08-12 (v3):** Meredith hired the chief of staff and named him
  **Jamal**. Weekday 7am CT morning-brief routine created (self-bound to the
  workforce session for connector access). Org chart updated to v3.

- **2026-08-12 (v2):** Added Health dept, subscription-manager + first Gmail
  audit, appointment-scheduler, goal-watcher, confetti-studio, becky-ops,
  skill-forge. Created `ai-workforce/` folder; moved org chart here; started
  this context file. (Session: "AI workforce setup proposal", PR #23.)
- **2026-08-12 (v1):** Initial 5-dept / 16-agent proposal from session history.
