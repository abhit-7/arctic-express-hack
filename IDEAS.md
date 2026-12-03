# Ideas (3 Dec 2026)

Track: **build something people would pay for**, with creative, central use of **CREEM** and **Keenable**.
Scores are Claude's estimates, not a blind panel: official rubric /100 (Execution, Integration, Business, Creativity, Demo, 20 each), our 16 criteria /80, final = mean of both on /100. Treat ±4 as noise.

Status: **DECIDING** (add `PICKED` next to the winner). Bookmarked: THE FIXER, SPAWN, RESURRECTION, FOOTNOTES, GENESIS, MERCENARY, BLACKOUT, DRESS REHEARSAL, INDIE INSTEAD, INDIE, OPPORTUNIST, ROCKET, FIVE FOUNDERS, SECRET MENU, FREE WITH YOUR + PAID WHAT.

## BOOKMARKED (full detail)
Scores are Claude's estimates (not a blind panel), about ±4. Official = Execution / Integration / Business / Creativity / Demo, 20 each.

### THE FIXER (bookmarked 09:49): final 88
**Every answer on the internet has an author. Now you can hire them.**
- Problem: you're stuck on an exact problem (a weird bug, a visa form, a grant rule, a tax rule). One stranger already solved exactly this in a blog post or forum answer years ago. You'd pay them for 20 minutes, but you can't find or reach them, and AI read their answers for free while they earn nothing.
- What it does: (1) you describe the problem in your own words; (2) Keenable searches for people who solved it publicly (Search + Fetch with extraction: author, date, "this fixed it" replies; acquired_before = who solved it first); (3) you get a short list of real humans with proof ("Maria solved this in 2023 (link), 41 people thanked her"); (4) you book 20 minutes via CREEM: the licence key is the one-time call ticket sent to both; auto-refund if the expert declines in 24 h; (5) experts earn from answers they wrote years ago.
- Who pays: stuck people pay for expert time (GLG, Codementor prove it); we take 20% of each booking. Mentor platforms only match from their own roster; we find the actual author on the open web.
- Demo: judge types a real problem; ~10 s later "3 people on Earth have publicly solved this" with posts, dates, thanks. Best: one of them is in the room (ask a Keenable/CREEM engineer at the 11:30 workshop, with consent, or a teammate's own old post). Judge books with a test card; the expert's phone gets the ticket.
- Scores: 16 / 17 / 18 / 18 / 19 = official 88; ours 71/80; final 88. Originality Clear.
- Risks: opt-in contact only (no spam); v1 pays experts outside CREEM; author and "it worked" extraction unverified.

### SPAWN (bookmarked 09:56): final 88
**A business is born from every unanswered question.**
- What it does: Keenable finds questions many people ask that the web hasn't answered (who asked, with links). An agent builds the answer (dataset or report with a citation per cell), creates a CREEM product itself through the API, prices it from comparable products, sells it worldwide (CREEM as merchant of record handles tax), and tells everyone who asked that it exists.
- Creative CREEM: an AI agent is the seller (creates products, prices and checkouts, earns). Creative Keenable: demand detection plus SELECT building the product.
- Who pays: the askers (EUR 9-29 per answer); v2 founders pay for proven demand plus a ready product.
- Demo: judge asks something the web can't answer, "37 others asked this (links) · 0 answers exist", product builds live, judge buys; counter "products spawned today: 14 · revenue".
- Scores: 15 / 19 / 16 / 19 / 18 = official 87; final 88.

### RESURRECTION (bookmarked 09:37): final 88
**Name an app you loved that died. Agents dig up its grave, find everyone who still misses it, rebuild it, and it comes back the moment enough people pay.**
- Problem: loved software dies (Google Reader, Vine, Sunrise, the small tool your team used); users are left with petitions. Revivals happen one at a time when someone rich pays (Jack Dorsey backing the diVine Vine reboot).
- What it does: (1) anyone names a dead app; (2) Keenable digs up the grave: shutdown post and date, original feature list from the product's own pages (Fetch with extraction, acquired_before); (3) Keenable finds the mourners: every public "bring it back" post as a table with links (Search + SELECT), live counter; (4) a Claude Code fleet rebuilds the core under a new name; (5) mourners pledge EUR 5 via CREEM; at the goal every pledger's licence key is minted and unlocks the revived app; goal missed = automatic refunds; (6) an indie hacker adopts the revival with a customer list and pre-orders.
- Who pays: mourners (Kickstarter-style), revivers (we take 8% of pledges plus a cut of the subscription); CREEM gains merchants with waiting customers.
- Demo: "Name an app you miss." Grave appears, counter "Still asking for it: 1,240", rebuilt app runs (built today, said aloud), judge pledges, meter crosses 250, keys fire, "It's back. You asked for this in 2019 (your post)."
- Scores: 15 / 18 / 16 / 19 / 19 = official 87; ours 72/80; final 88. Originality Clear.
- Risks: rebuild not live in 90 s; trademarks (new names); Keenable pages from before a shutdown unverified. User verdict: "ok but not striking enough".

### FOOTNOTES (bookmarked 09:41): final 90 (range 86-91)
**Every price has footnotes.** The same product costs a different amount for every company, worked out live from public facts, every cent with a clickable source.
- Example: startup that raised EUR 20M pays EUR 412 ("raised EUR 20M in Oct (link)", "240 employees (link)"); 3-person agency in Portugal EUR 59; open-source maintainer EUR 9. A "this is wrong" button re-fetches the source and re-prices.
- Keenable: buyer profile with a citation per fact (SELECT, Fetch), acquired_before = early-believer discount. CREEM: custom_price one-time checkout per buyer, footnotes in checkout metadata (receipt with reasons), licence tier follows price. We take 10% of the uplift measured from webhooks.
- Demo: three judges type their companies; three prices side by side with footnotes; one contests a footnote and the price changes; one pays.
- Timely: New York's Algorithmic Pricing Disclosure Act (in force 10 Nov 2025) forces "THIS PRICE WAS SET BY AN ALGORITHM USING YOUR PERSONAL DATA"; ours uses public facts only, all shown, contestable.
- Scores: 17 / 19 / 17 / 19 / 19 = official 91; ours 72/80; final 90. Adjacent (Personyze personalises pricing pages by firmographics).
- Moral problem (why it's parked): still profiling; charging more because a buyer is rich; GDPR for individuals. Fair version (discounts only, opt-in, companies only) drops to ~86.

### GENESIS (added 10:02, user: "quite boring, not very original"): final 90 (range 85-91)
**Everyone in this room leaves with a business.**
- What it does: anyone scans a QR and speaks 30 seconds about something they know. Keenable runs three checks: originality gate (already free on the web = we refuse to sell it), demand (people asking for exactly this, with links), price (comparable products as a cited table). Claude packages the knowledge (guide, checklist, template, dataset). CREEM creates product, price and checkout via the API, sold worldwide with tax handled by the merchant of record, no company needed; buyers get licence keys.
- Demo: 40 phones in the room; the big screen fills with a grid of 40 newborn businesses (some grey: "already free online, not for sale"); the room buys from each other; live "EUR traded in this room · businesses with a first sale".
- Who pays: owners keep 80%, we take 20% of sales (Gumroad / Stan model, zero effort).
- Scores: 15 / 20 / 17 / 19 / 20 = official 91; ours 71/80; final 90.
- Risks: 40 live builds (fallback 10 live + 30 seeded); per-owner payouts need revenue splits (unverified); "AI slop?" answered by the originality gate.

### MERCENARY (bookmarked 10:08): final 83
**Your AI earns money while you sleep.**
- An agent uses Keenable to find people on the web publicly offering to pay for small tasks ("I'll pay someone to convert this..."), does the work with Claude Code, delivers it, and bills them with a CREEM checkout link. The owner keeps the revenue; we take a cut.
- Wow line: "my agent made EUR 140 overnight".
- Risk: reads as spam (unsolicited replies); quality of delivered work. Needs opt-in / human approval before any outreach.

### BLACKOUT (bookmarked 10:12, "half decent"): final 91
**When the internet goes down, your sales don't.**
- Crisis: Cloudflare outage 18 Nov 2025 (estimated $180-360M direct e-commerce losses); AWS us-east-1 outage 20 Oct 2025 (15+ hours).
- Demo (Aftershock anatomy): world map of 300 real indie stores, all green; we cut the payment provider (simulated, said aloud); stores go red in a wave; counter "Sales lost: EUR 4,120 a minute". BLACKOUT detects the outage on the live web in seconds (Keenable: status pages, fresh posts), reads each store's public catalogue (Keenable Fetch with extraction), CREEM spins up a standby checkout for every store (tax handled worldwide); judges' phones (subscribed as customers by QR) buzz "We're still open, buy here"; they pay with test cards; map turns green city by city; counter reverses "Revenue rescued: EUR 38,900".
- Both sides: seller crisis console + customer phone.
- Who pays: insurance against a feared disaster, EUR 29/month; every rescued seller is now set up on CREEM (sponsor's real problem).
- Scores: 16 / 19 / 18 / 17 / 20 = official 90; ours 74/80; final 91. Adjacent (enterprise payment routing).
- Risks: 300 checkouts at once (fallback 30 live + rest pre-created); cards can't move, customers re-buy.

### DRESS REHEARSAL (bookmarked 10:21, "boring as is, simulated, but I see potential; refine"): final 90
**Launch your product to 500 real people's AI twins before you launch it.**
- Built on: Mistralverse (Mistral Worldwide 2026 global winner: living AI society with money; the AI mayor crashed the economy) + Gentoo "Oracle of Delphi" (GPT-5 Hackathon 1st: digital clones of real shoppers simulate promotions).
- What it does: founder types an idea or URL. Keenable builds the market from the real web: 500 buyer agents, each one's personality a real person's public post about this problem (linked, no invented personas); competitor shops built from real competitors' pricing pages (cited table). A living city on screen: agents browse, compare, complain, defect and buy through real CREEM test checkouts (revenue from real webhooks). Emergent drama ("competitor drops price, 40 agents defect"). Judge changes the price live and the crowd reacts. The winning price and positioning go live as a real CREEM product in one click.
- Who pays: founders (EUR 99 per rehearsal, EUR 299/month teams); CREEM gains merchants with a tested launch price.
- Scores (Claude estimate): 15 / 19 / 18 / 18 / 20 = official 90; ours 72/80; final 90. Adjacent (Gentoo, Aaru, Synthetic Users).
- Weakness (user): simulated data. To refine: make more of it real.

### INDIE INSTEAD (bookmarked 10:21, "good, could be part of a larger project"): final 87
**At the moment you buy from a giant, the indie alternative appears.**
- Built on: Vom Platzl (hackaTUM 2025 overall winner: an overlay at the moment of buying pointing to local stores, "not a new app, not a marketplace") + Fan Check (Wise 2026: how much of your money reaches the creator).
- What it does: browser overlay on big SaaS checkouts: "One person in Lisbon makes this for EUR 9. Feature match 9 of 10 (sources). Buy direct in one click (CREEM)." Keenable does the live feature and price comparison with citations; CREEM sells the indie product.
- Who pays: indie makers 10% per sale; buyers save; CREEM gets volume.
- Scores: 17 / 18 / 17 / 17 / 18 = official 87; ours 70/80; final 87.

### INDIE (bookmarked 10:25, "potential: building the idea in front of them instead of buying it; not the most original; hard to demo creatively"): final 89
**Every time you're about to pay a giant, we find, or build, the indie alternative.**
- Lineage: INDIE INSTEAD (Vom Platzl, hackaTUM overall winner) + SPAWN (the Stripe Sessions 2026 keynote demo: an agent bought data, made a report, then published and priced it).
- Flow: on a big company's checkout, an overlay shows 3 indie tools that do what you need (Keenable feature-match table with sources), one-click buy via CREEM. If none exists: "214 people asked for this too (links). Nobody makes it. Making it now." An agent builds it, Keenable prices it from comparables, CREEM sells it, and you are its first customer.
- Who pays: buyers save; makers pay 10% per sale; every sale grows CREEM's merchants.
- Scores: 15 / 19 / 17 / 19 / 19 = official 89; ours 71/80; final 89.

### OPPORTUNIST (bookmarked 10:25, "somewhat interesting"): final 87
**When the web changes, your offer is live in 3 minutes.**
- Lineage: Bellhop (GPT-5 Codex Hackathon 1st: spotted a nearby conference and deployed a new page by itself) + BLACKOUT.
- What it does: Keenable watches the web for moments that create buyers (a competitor shuts down, raises prices or goes down; a new regulation lands). The agent writes the right offer, creates it in CREEM (product + discount for stranded users), publishes the page and drafts replies for the threads where those users are asking.
- Demo: a seeded "competitor sunset" is announced; 3 minutes later the rescue offer is live; a judge buys as a stranded user.
- Scores: 16 / 19 / 17 / 16 / 18 = official 86; ours 71/80; final 87.

### ROCKET (bookmarked 10:29, "somewhat interesting"; user sees potential in combining with FIVE FOUNDERS): final 89
**We automated Rocket Internet.**
- Room hook: Project A (judges Natalie Chan, Miha Pavlovic) was founded by ex-Rocket Internet managing directors (Uwe Horstmann, Florian Heinemann, Christian Weiss, Thies Sander). Rocket's playbook: spot a business that works in one country, launch it fast where it doesn't exist.
- Demo: a dark globe. Keenable searches in many languages for missing products: tools thriving in one market with no local equivalent in another, plus real local demand (e.g. 340 German forum posts asking for it, with links); each gap glows. A judge taps a gap; a beam crosses the globe; agents build the local version live (local landing page, positioning, price from local competitors, cited); CREEM launches it in EUR with VAT handled as merchant of record; the posts that asked for it appear as "your first customers"; a judge buys and the hole lights up.
- Who pays: founders and venture studios (EUR 499 per validated gap + launched MVP, or revenue share); CREEM gets a merchant in a new market. Business models are copied, never code or brands; the original is credited on screen.
- Pitch opener: "Ten years ago, Rocket Internet needed 400 people to copy a business into a new country. We need 90 seconds."
- Scores: 15 / 19 / 18 / 18 / 19 = official 89; ours 72/80; final 89.

### FIVE FOUNDERS (bookmarked 10:29, "somewhat interesting"): final 86
**Five AI startups race to build what you need. You only pay the winner.**
- The judge states a need; five agent "startups" with different strategies build competing versions live in parallel lanes (harness fleet + Ultra), each using Keenable for competitors, design references and pricing. At 90 s the judge picks one, pays it through CREEM, gets a licence key; the losers stay for sale.
- Who pays: buyers get five finished options before paying anyone.
- Weakness: can look like "Lovable with tabs". Scores: 14 / 17 / 16 / 18 / 20 = official 85; final 86.

**Combination to explore (user, 10:29): ROCKET x FIVE FOUNDERS.**

### SECRET MENU (bookmarked 10:49, "this is interesting"): final ~87
**Every subscription you pay for has a cheaper hidden price. The internet already knows it.**
- Why people buy: everyone overpays for subscriptions (millions pay apps like Rocket Money to cut bills). Companies quietly give hidden prices to people who know how to ask: retention offers on "cancel", student/regional plans, annual-switch deals, "message support for 40% off".
- Creative Keenable: thousands of people already posted what they did and got ("Cancelled Adobe, got 3 months free", Reddit, Oct 2026). Keenable turns those scattered tips into a live, cited, dated "secret menu" per service (stale offers filtered by date).
- CREEM: free to see your total; to unlock the step-by-step script per service, pay 20% of the first year's saving, computed live from the cited offers (custom_price checkout; receipt lists the offers it was based on). Or EUR 4/month alerts when a new hidden offer appears for something you pay for.
- Demo: a judge names 3 subscriptions they really pay; big number "EUR 412/year in hidden discounts other people got (links)"; the judge opens one cancel flow on their phone, follows the script and gets the retention offer live on stage (EasyInsurance-style: money saved in the room).
- Closest: Rocket Money (human bill negotiation), deal blogs. No live, cited, dated, crowd-reported secret menu priced by the saving. Adjacent to Clear.

### FREE WITH YOUR... + PAID WHAT? (bookmarked 10:51 as one idea): "The internet knows what you already own and what people really paid"
- Part 1 (FREE WITH YOUR...): your bank card, university email, library card, employer, phone contract and gym come with free extras nobody claims (LinkedIn Learning via library, cinema via bank, GitHub Pro/Figma via student email, Headspace via employer). Keenable maps perks from official pages and people's posts (links, dates). Demo: judges name their bank, university, carrier; "EUR 1,240/year you already have"; one claims a perk live.
- Part 2 (PAID WHAT?): before a big purchase (car, laptop, sofa, course, venue, phone contract) see what people actually paid recently. Keenable builds a cited table of crowd-reported deal prices with dates and the exact sentences that won discounts. Demo: "Sticker EUR 1,499. People in Finland paid EUR 1,180 this autumn (14 links)."
- CREEM: free to see the totals; unlock the personal claim list / negotiation pack priced live by value (custom_price: e.g. 10% of the sticker-vs-median gap, or EUR 5 per perk list); EUR 19/year alerts subscription.
- Who pays: consumers who want money back or to not overpay (car-pricing and bill-cutting services prove the model).

## Rejected at 09:49

### TRUE FANS: final 87 ("incredibly boring, no ambition, awful use of CREEM")
You can't fake the past. Presale passes for real fans, not bots.
- Keenable: oldest public proof of fandom (Last.fm, Reddit, blogs), acquired_before proves it existed back then.
- CREEM: EUR 3 presale pass = licence key bound to one device (no resale); auto-refund if the presale sells out.
- Pay: fans already pay EUR 30-50/yr for fan clubs to get presale; promoters EUR 0.50 per verified fan.
- Demo: judge names a band + handle, "Fan since 2011 (link)", pass at face value; bot "first trace 9 days ago", waitlist.
- Scores: 16 / 17 / 17 / 18 / 18 = 86, ours 71/80. Adjacent (Ticketmaster Verified Fan).
- Risks: X/Instagram not crawlable; ask CREEM whether a presale pass counts as a digital product.

### SECOND HAND: final 86 ("would rather watch paint dry")
In the EU you own the software you bought (UsedSoft v Oracle, 2012). Now you can sell it.
- Keenable: fair resale price with sources (new price, last update, still maintained).
- CREEM: licence key moves live (deactivated on seller, activated on buyer); developer gets a resale royalty.
- Pay: buyers save ~40%, sellers recoup, developers earn from resales; we take 10%.
- Demo: one judge sells, another buys, the licence dies on one phone and comes alive on the other.
- Scores: 17 / 16 / 17 / 18 / 18 = 86, ours 69/80. Clear for indie digital goods (UsedSoft is enterprise).
- Risk: Keenable is the weakest link here (pricing only).

## Earlier today (rejected, kept for the record)
- Impossible Trades (77-86): profit screenshots checked against that day's real prices. Boring.
- Lifeboat (79): rebuild a frozen store on CREEM in 60 s. Unoriginal (close to Pricing Lab).
- Crash Test (87): NCAP star ratings for AI shopping agents with trap CREEM stores. "Incredibly boring".
- One Key, 40 Laptops (86): shared licence keys to company upgrades. Boring.
- Objection! (89): AI trial for buyer-seller disputes. Unoriginal (chargeback tools).
- Poison Pages / Mystery Buyer (81-83 honest): merchant-of-record safety checks. Boring.
- Overnight panel pick D29 Prove It, Get It Back (74) and backup D57 Leak Lock: see the private arctic-ideas repo.

## Rejected at 09:56 ("unambitious, uncreative")
SEALED (paid predictions refunded if wrong, 85), COMMISSIONED (crowdfunded investigations, 85), ALREADY SELLING (fans become CREEM affiliates, 84), LAST 10 SEATS (agents bid for limited seats, 84).

## Rejected at 10:08
WHEN (content that unlocks when a real web event happens, 88), HUMAN MADE (originality-certified work, licence key as living certificate, 87).

## Rejected at 10:12
EVERYWHERE (launch in 40 countries in 60 s, local demand + voice, 89), UNLOCKED (room-wide unlock on a real web event, 89).

## Rejected at 10:21
SWITCHBOARD (switch SaaS to indie equivalents, 88: "generic"), REFUND RAIDERS (AI fraudsters vs your store, 87: "typical cybersec"), MACHINE HANDSHAKE (two AIs haggle and settle, 86: "nobody pays for that").

## Rejected at 10:25
HAGGLE ME (argue for a better price, lie and it goes up, 88: "boring, overused"), SEVEN STEPS (Collison's seven-step agent business, 88: "boring"), HONEST QVC (AI-hosted live shopping with fact-check banners, 87).

## Rejected at 10:29
HUSTLE (agent finds clients for your skills), AI KICKSTARTER (fund it, AI builds it same day; FablePool exists), RESURRECTION LIVE: all "boring".

## Deep pipeline 10:32-10:42 (40 ideas, blind-judged)
All 40 ideas, blind scores, top-8 rewrites: see pipeline/ folder (gen-A..E.md, scores.md, rewrites.md, rescores.md if present). Blind top before rewrite: MELT 78, SAMWER MACHINE 73, RAISE 73, BRICKED 72, UNWRAP 72, OWN IT 72, FOUNDER WRAPPED 71, OG 71.

## MASTER IDEAS (10:57)
- **MASTER 3: X-RAY** (SECRET MENU + PAID WHAT? + FREE WITH YOUR...): an X-ray of your money: every leak, hidden price and perk you already own; user: "very interesting, something I would pay for". Being upgraded toward 95.
- **MASTER 2: STORMCHASER** (BLACKOUT + OPPORTUNIST + RADAR): when the market breaks, we're there in 90 seconds; user: "keep in mind". Being upgraded toward 95.
- MASTER 1: GENESIS ENGINE (COSMOS + ROCKET + SPAWN + FIVE FOUNDERS): rejected, "no consumer or business would pay".

## PICKED DIRECTION (11:03): MASTER 3 developed → working name UNDERTOW (alt: CLAWBACK)
"Companies quietly charge loyal customers more. UNDERTOW shows the hidden currents pulling money out of your pocket, reverses them, and only charges from what you actually get back."
Features: 1 Scan (screenshot of statement/subscriptions) · 2 Hidden prices (crowd-reported retention/secret offers, last 60 days, Keenable published_after + SELECT) · 3 Real prices (what people actually paid for big purchases + "before you buy" check) · 4 Already yours (perks from bank/uni/employer/carrier, Keenable Fetch on official pages) · 5 Clawback scripts + agent-drafted messages · 6 Pay from savings (CREEM custom_price = 20% of verified saving) · 7 Guardian (EUR 4/month, family licence key for 4) · 8 Loyalty Tax Index (public cited league table of companies; Fair Price merchants on CREEM featured) · 9 Give back (share your win, feeds the crowd).
UI: money as a living particle flow field (wind-map style currents draining to companies), reversing to gold when clawed back; room view: the room's combined river.
