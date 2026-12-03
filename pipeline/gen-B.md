# gen-B: THE JUDGES' WORLDS (8 ideas)

Angle: what each judge would want to exist and pay for. Each idea had a web search for the closest product. These were dropped as Crowded and replaced: ORPHAN PARTS (photo of a part to STL; Fiverr and photo-to-3D-print services), ENDPOINT (open model to paid API; cheapestinference, Zuplo, aggregators), AMBASSADORS (fans to affiliates; UpPromote, Social Snowball, Modash), THESIS (VC thesis smoke test; Prelaunch.com and validation tools), ERROR CODE (photo of a machine error to a fix; Error Decoder AI, iFixit FixBot), GROUND TRUTH (agent pays a local for a photo; SideQuest, Sabi, RentAHuman).

---

### COPYCAT: Would your startup survive a clone built in one afternoon? We build one, sell it, and count who switches.
- What it does: you name a company (yours or one in your portfolio). Keenable collects every public complaint about it as a table with links (Search + SELECT), grouped into "the 3 things customers hate". A Claude Code fleet builds a clone that fixes exactly those 3 things under a new name, and Keenable Fetch pulls competitor pricing so it prices itself just below. It goes live with a real CREEM checkout. The moat report shows: complaints found, clone build time, the price it undercuts, and real sign-ups or payments in the test window.
- Problem / human story: every founder and VC now asks "can AI copy this in 48 hours?" Nobody answers it with evidence. It's a fire drill for your moat.
- Who pays, price, CREEM object: VCs during due diligence and founders before a round. EUR 490 per moat test, paid as a CREEM one-time checkout. A EUR 99/month "watch" subscription reruns it when new complaints appear. The clone's own checkout is a CREEM product, so revenue stays in a sandbox or goes to the customer.
- 90-second demo: a Project A judge names a portfolio company. Counter: "412 public complaints · top 3: …". The clone builds on screen and its price appears with footnotes. The judge tries to buy the clone with a test card. Big number: "Clone ready in 07:41 · undercuts by 38%".
- Creative CREEM: the stress test ships a real, sellable product as the evidence. Creative Keenable: complaint mining becomes the clone's spec, and acquired_before shows how long each complaint has gone unfixed.
- Closest existing product: AI customer simulators (auxos at YC, BuyerTwin, "1,000 AI customers roast your startup") and essays like Entrepreneur's "AI can clone your company in 48 hours". None ships a real clone with live checkout. Verdict: **Adjacent**. Ethics: only on demand, never sold publicly against the target without consent.
- Lineage: Gentoo (simulate launches) and FIVE FOUNDERS (live builds), aimed at the Rocket Internet clone playbook.

### UNCLAIMED: The internet already wants to pay these makers. We hold the money until they claim it.
- What it does: Keenable finds public "I'd pay for this / take my money / is there a pro version?" posts about free tools, open-source repos and side projects with no payment option (Search + Fetch extraction of who asked, when and a link). For each project an agent creates a CREEM product with a checkout ("Back <project>: EUR 9"). Fans pay. The maker gets one email: "EUR 1,340 from 149 people is waiting. Claim it." Claiming connects their CREEM account, and every fan's licence key unlocks the pro build or perks.
- Problem / human story: thousands of indie makers leave money on the table because adding payments, a company and tax for one side project isn't worth it. CREEM's own pitch ("anyone can sell without a company") delivered to people who don't know it yet.
- Who pays, price, CREEM object: fans pay EUR 5-29 (one-time product or subscription). We take 10%. CREEM gains merchants who arrive with revenue already waiting. Unclaimed after 30 days = automatic CREEM refunds.
- 90-second demo: a judge names a free tool they love. "This tool has 0 ways to pay. 214 people said they would (links)." Checkout appears and the judge pays. The live meter shows money waiting for the maker. A teammate's own repo (pre-arranged) is claimed on stage and the key fires.
- Creative CREEM: the store exists before the merchant does (claim flow, refunds as the safety net, licence keys as perks). Creative Keenable: mining willingness to pay.
- Closest existing product: xscode, GitHub Sponsors, Polar, Open Collective, all opt-in by the maker first. Nothing collects demand before the maker shows up. Verdict: **Adjacent** (close to Clear). UNVERIFIED: holding funds for a third party on CREEM, so v1 refunds or pays out manually.
- Lineage: SPAWN (demand detection) plus BLACKOUT (CREEM stores spun up for others).

### OG: We can prove you loved them first. Here's your lifetime discount.
- What it does: an indie product plugs in OG. At checkout a buyer types their handle or blog. Keenable searches for their public posts about the product and uses acquired_before to check whether the index had the post before launch or before date X. Proven early fans get a CREEM discount code (single use, max_redemptions 1) sized to how early they were: "You wrote about us 412 days before launch: 60% off forever".
- Problem / human story: early believers get the same price as everyone else, and founders can't find or reward them. OG is a loyalty programme built on proof instead of points.
- Who pays, price, CREEM object: indie hackers pay EUR 29/month (or 3% of OG-attributed revenue, measured from webhooks). CREEM objects: discounts via API, checkout metadata storing the proof link, webhooks.
- 90-second demo: a judge types their own handle for a product they've used for years (pre-checked: Keenable's dev tools, CREEM, or a well-known OSS tool). "Earliest mention: 14 Mar 2021 (link) · index acquired it 3 years before launch" and their discount appears. They check out at the OG price. Leaderboard: "OGs found today".
- Creative CREEM: discount codes minted per person from evidence. Creative Keenable: acquired_before used as cryptographic-feeling proof of earliness, its most unusual verified feature.
- Closest existing product: launch coupons (Gleam, Maitre, Shopify "Superfan codeword"). None verifies earliness from a web index. Verdict: **Clear**.
- Lineage: FOOTNOTES (price from public facts, with sources).

### ORACLES: Pay the people who called it, not the people who talk about it.
- What it does: name a trend ("humanoid robots", "GLP-1 for pets", "Baltic defence tech"). Keenable finds everyone who publicly predicted it, and acquired_before proves each prediction existed before it became obvious (SELECT builds the table: person, claim, date, link). We rank by verified earliness across all their past calls. The top 3 "oracles" each get a CREEM subscription product ("Maria's next 5 calls, EUR 12/month"), and their licence key unlocks a private feed.
- Problem / human story: VCs and operators drown in confident takes. The people who were actually early earn nothing and go unseen.
- Who pays, price, CREEM object: VCs, analysts and founders subscribe at EUR 12-49/month per oracle. We take 15%. Oracles opt in to get paid. CREEM objects: subscriptions, licence keys gating the feed, affiliates.
- 90-second demo: a Transition VC judge names their thesis area. In 10 seconds: "7 people called this before 2023. Proof: index timestamps." The judge subscribes to #1. Big visual: a timeline with each oracle's call pinned years before the hype curve.
- Creative CREEM: a paid newsletter priced by proven track record. Creative Keenable: acquired_before as a track-record notary.
- Closest existing product: TipRanks (expert accuracy, stocks only), InvestorLens Proof Center, verified sports-pick services. None works across any topic with web-index proof. Verdict: **Adjacent**.
- Lineage: THE FIXER (find the real human who got it right first).

### BRICKED: Your device was killed by its maker. Its owners can bring it back together.
- What it does: you name a device whose cloud was shut down (Spotify Car Thing, Moxie robot, Insteon hub, Garadget, a smart lamp). Keenable digs up the shutdown notice and date, counts the stranded owners ("my X stopped working" posts, as a SELECT table), and finds the community firmware, repos and guides (Fetch). An agent turns these into a step-by-step "revive kit" for that exact device and region. Owners buy it via CREEM, and their licence key unlocks the kit plus updates. 70% goes to the community developers who did the reverse engineering.
- Problem / human story: you paid EUR 300 for hardware that became e-waste overnight because a server was switched off. Revivals exist but are buried in forums and the hackers who build them earn nothing.
- Who pays, price, CREEM object: owners pay EUR 9-19 per kit (one-time product plus a licence key for updates). Community devs earn the majority. Regulators and repair NGOs care about this (right to repair).
- 90-second demo: a judge names a dead gadget. "Bricked since 9 Dec 2024 · 3,800 owners still asking · revive path found (2 repos)." The kit builds live and the judge buys it. Ideal: a real dead device on stage (Car Thing) brought back to life with the kit by a teammate. Counter: "devices saved from landfill today".
- Creative CREEM: licence keys sold for a product whose original vendor no longer exists. Creative Keenable: grave plus mourners plus fix, all from the live web.
- Closest existing product: open-source revival communities (PIRG coverage, the Moxie open-source release, Engadget "undead gadgets"). No marketplace or paid kit layer. Verdict: **Clear**.
- Lineage: RESURRECTION, moved into the physical world (Transition VC, boat CTO hardware).

### DEAD MAN'S SWITCH: If the indie founder vanishes, you get the keys.
- What it does: an indie SaaS adds a continuity option at CREEM checkout. Keenable watches the founder's public "pulse": commits, changelog, status page, blog, domain (Search with published_after, Fetch). If everything goes silent past a threshold and the founder misses a heartbeat check-in, the switch fires. Every subscriber gets the escrowed self-host build and a data export unlocked by their existing CREEM licence key, and lifetime-deal holders get a refund.
- Problem / human story: "If I died tomorrow, how long would my $5K MRR app keep running?" (a real Indie Hackers thread). Customers won't trust a solo founder with their business, and this lets them.
- Who pays, price, CREEM object: customers pay EUR 2/month as a CREEM subscription add-on, or the indie hacker pays EUR 19/month because it converts enterprise buyers. CREEM objects: subscriptions, licence keys that unlock the escrow, refunds.
- 90-second demo: a judge plays the bus. They press "founder disappears" on our demo SaaS. The pulse monitor goes red signal by signal (repo silent, status page down, no check-in), the switch fires, and the judge's phone gets a licence key that unlocks the source. Big visual: an ECG line flatlining.
- Creative CREEM: a licence key that changes meaning when a web-observed condition is met. Creative Keenable: detecting life from the open web.
- Closest existing product: enterprise source-code escrow (Codekeeper, EscrowTech, escrow.com), which is manual, legal, for big vendors and costs thousands. Nothing for indie SaaS sold at checkout. Verdict: **Adjacent**. Risk: close to the "refund-if-X" pattern the user dislikes, so pitch it as continuity, not a refund.
- Lineage: none direct. Speaks to the CREEM CTO's "indie hackers" audience.

### REPRO: The paper says 92%. Pay EUR 19 and we'll prove it on real GPUs tonight.
- What it does: paste an ML paper or a model's claim. Keenable finds the paper, code, issues and "can't reproduce" threads (Search + Fetch extraction of the claimed numbers). An agent reproduces the headline result on Verda GPUs and sells the reproduction report, checkpoint and diff as a CREEM product. The first buyer funds the GPU run, later buyers get it cheaper, and the price drops as more people buy.
- Problem / human story: about half of ML results don't reproduce, and every team wastes days finding out. Inference engineers (Verda) live this.
- Who pays, price, CREEM object: ML teams and investors checking claims. EUR 19-199 depending on compute, as a CREEM one-time product with custom_price falling as sales grow. Margin = price minus GPU cost, shown live.
- 90-second demo: a Verda engineer names a paper or a small model claim. "Claimed: 92.1% · 14 open issues say 'can't reproduce' (links)." A run starts on Verda, with a live GPU-minute and EUR meter. A smaller benchmark finishes during Q&A: "Reproduced: 88.7%". The judge buys the report.
- Creative CREEM: a crowd-priced product whose price falls as each buyer arrives. Creative Keenable: claim extraction plus finding complaints.
- Closest existing product: research benchmarks only (PaperBench, RECLAIM, "coding agents can replicate ML papers"). No commercial service sells reproductions. Verdict: **Adjacent** (research exists, product doesn't). Risk: a live run must use a tiny model or result to finish.
- Lineage: SPAWN (agent builds a product and sells it).

### LIFEBOAT: When a startup sinks, its customers get a lifeboat within the hour.
- What it does: Keenable watches in real time (published_after) for shutdown announcements ("we're shutting down on Jan 31"). For each one it extracts what the product did, the shutdown date, export format and the angry or stranded user posts (Fetch + SELECT). An agent finds or builds the closest indie alternative and sets up a CREEM checkout with a "lifeboat" discount code for that product's refugees, plus an import tool for their export file. Refugees get a countdown page.
- Problem / human story: shutdowns leave users with a 30-day email and nowhere to go. Indie makers would love a ready-made audience of switchers, and the users would love a rescue.
- Who pays, price, CREEM object: refugees pay the new product (CREEM subscription, discount code limited to that refugee group). The indie maker pays us 20% of first-year revenue via CREEM affiliates. Operators (Project A) recognise it as a performance-marketing machine for any market.
- 90-second demo: the screen shows "Ships sinking this week: 6" on a sea map, each shutdown a sinking ship. A judge picks one and sees the stranded counter ("2,140 users posting 'what now?'"), the lifeboat product and the import. The judge boards with a test card and the ship's passenger count moves to the lifeboat.
- Creative CREEM: discount codes per shutdown event plus affiliates as the business model. Creative Keenable: realtime shutdown detection.
- Closest existing product: Universal Migrator (Aug 2026, helps closing startups offboard customers, from the seller's side) and shutdown trackers (flaviocopes.com/shutdowns). Nobody captures the refugees for a successor. Verdict: **Adjacent**. Overlaps with RESURRECTION and BLACKOUT, so the differentiator is realtime plus the sea-map visual.
- Lineage: BLACKOUT + OPPORTUNIST (web event becomes an offer in minutes).
