# gen-E: the sponsors' least-used features (acquired_before as proof of time, absence detection, SELECT as live DB; CREEM custom_price, moving/expiring licence keys, trials, agent as seller)

Searches were run 3 Dec 2026. Dropped as Crowded and replaced: CALLED IT (sealed, timestamped predictions with a paid track record: Nostradamus Intellect, NeuPortal and OpenTimestamps guides already do it) and LIVING TABLE (subscribe to a live cited web table: that is Keenable SELECT itself, and Tabstack too).

### MELT: Information whose price falls as the web finds out
- What it does: a seller (or our own scout agent watching Keenable realtime/published_after) lists a fresh, legal, public-source insight: "City of Espoo opened a EUR 2M grant call 40 min ago", "Competitor X posted 6 job ads for a payments team". Every hour Keenable counts how many indexed pages now contain it. Price = f(pages that know): 0 pages EUR 49, 5 pages EUR 19, 40 pages EUR 3, 200 pages free. Each checkout is a CREEM custom_price computed at that moment. The buyer's licence key opens the full brief.
- Problem / human story: an early tip is worth something only until everyone knows it, but nobody prices it that way. Scouts and analysts give tips away or sell them at one flat price that is wrong a day later.
- Who pays, price, CREEM object: traders, grant writers, sales teams, VCs, EUR 3-49 per tip; sellers keep 80% (the payout split is UNVERIFIED in CREEM, so v1 sells only what our own agent finds). CREEM objects: one-time checkout with custom_price, licence key, checkout metadata storing "pages that knew at purchase: 3".
- 90-second demo: big projector number "Pages that know this: 3, price EUR 41.20" falling in steps as Keenable re-queries. A judge buys at EUR 41; then we post the tip on a page we control, Keenable picks it up, the counter jumps and the price crashes live. "You paid for being early. Here is the receipt that shows how early."
- Creative CREEM / Keenable: the price is an API call, so custom_price is computed from the web for each buyer. Keenable is used for absence: the product is how much the web does not yet contain, measured, with published_after and realtime as the clock.
- Closest existing product: only economics papers on information pricing (Bank of England working paper on price formation; "Theory of Information Pricing", arXiv 1106.5706). No product prices a tip by how much of the web already has it. Verdict: **Clear**.
- Lineage: OPPORTUNIST (web event, then an offer) plus the Stripe Sessions keynote (agent makes and prices a report); the new part is a price that falls as the web catches up.

### CARBON DATE: Who said it first, proven to the day, and paid
- What it does: paste any phrase, startup idea, meme, recipe or slogan. The agent binary-searches Keenable acquired_before (2026, then 2023, then 2021...) to find the oldest indexed document that contains it, and Fetch extracts the author and context. Output: a dated "first seen" certificate with the chain of earlier/later sightings. Brands about to use a viral phrase in an ad buy the report to know whose it is; originators buy it to prove it is theirs.
- Problem / human story: a teenager's joke becomes a brand's billboard and nobody can prove where it came from. "Who Tweeted It First" did this for Twitter only and is dead.
- Who pays, price, CREEM object: brand and agency legal teams, journalists, creators. EUR 19 per certificate, EUR 99/month watch subscription that alerts you when your phrase appears in an ad. CREEM: one-time product, subscription with trial, certificate number = licence key (validate endpoint lets anyone check that a certificate is real).
- 90-second demo: a judge says a phrase they believe they invented. Timeline animation scrolls backwards year by year on the projector, sightings dropping off, until it lands on the oldest: "First seen: 14 Mar 2019, this forum post." The judge buys the certificate; anyone in the room validates the key on their phone.
- Creative CREEM / Keenable: acquired_before used as a time machine through bisection, not as a filter. A licence key's validate call works as a public check that a certificate is real.
- Closest existing product: "Who Tweeted It First" (Twitter only, defunct); Know Your Meme research done by hand. Verdict: **Adjacent** (the idea is known; a cross-web, paid, verifiable version is not).
- Lineage: refines FOOTNOTES' "every claim has a source" into one claim: when.

### BEFORE IT WAS COOL: Your price is the date you first believed
- What it does: an indie maker, band or open-source project launches a paid tier. Fans paste a link to their oldest public post about it. Keenable acquired_before checks that the post existed before date X, the agent reads it (Fetch: is it really about this project?), and the fan's price is set by how early they were: believed in 2021 = EUR 5 lifetime, 2024 = EUR 19, today = EUR 49. Each fan gets a numbered "first-edition" licence key (No. 7 of the early believers).
- Problem / human story: the people who backed you when nobody cared pay the same as latecomers, and makers can't tell real early fans from people who say they were.
- Who pays, price, CREEM object: fans pay the maker; makers pay us 5% of launch revenue or EUR 29/launch. CREEM: custom_price checkout per fan, licence key with an edition number in metadata, discount with max_redemptions=1 for the No. 1 believer.
- 90-second demo: judges paste their oldest post about anything (Keenable, Python, a band). A leaderboard ranks the room by proven earliness, prices update live, and the earliest judge buys at the lowest price with a projector-sized "No. 1" key.
- Creative CREEM / Keenable: the price is a function of a proven date; acquired_before is the proof, so a fan cannot fake it by backdating a post.
- Closest existing product: loyalty apps (Yotpo, Rivo, Joy) reward a follow or a share today; "early adopter" badges on Discourse. None verifies that public belief came before a date. Verdict: **Adjacent** (risk: close to TRUE FANS, which the user rejected; the new part is the proven date setting the price).
- Lineage: TRUE FANS (rejected) made provable and priced by time.

### UNCLAIMED: Names the web has never seen, owned one holder at a time
- What it does: an agent invents brand names, then uses Keenable to prove absence: zero indexed documents, zero companies, zero products. It builds an identity kit (logo, landing page, domain check) and sells exclusive rights as a CREEM licence key under a Harberger rule: the holder states a price, pays 2%/month on it as a subscription, and anyone can buy the name out at that price. On buyout the old key is deactivated and a new one is activated for the buyer, so the right moves live. Keenable keeps watching; if the name shows up somewhere else on the web, the holder is told.
- Problem / human story: every good name is taken by a squatter sitting on it for years. Here no name can be hoarded: whoever values it most holds it.
- Who pays, price, CREEM object: founders and indie hackers, EUR 29 kit plus 2%/month of their stated value; buyouts pay the previous holder (that payout is UNVERIFIED in CREEM: v1 refunds the old holder the unused tax and we keep the buyout). CREEM: subscription (the tax), licence key deactivate/activate (the right moving), custom_price (stated value).
- 90-second demo: "Web mentions: 0" next to each generated name. Judge A claims "Velquor" at EUR 200. Judge B buys it out on stage: A's key goes red, B's goes green, the ownership history line grows. Keenable re-checks absence live.
- Creative CREEM / Keenable: licence keys used as a property title that moves; Keenable used to prove something does not exist.
- Closest existing product: Harberger tax exists only as a crypto/mechanism design idea (Gitcoin, 1Hive, gwern); name marketplaces (BrandBucket, Squadhelp) sell names outright. Verdict: **Clear** for the mechanism (Adjacent for "sell brand names").
- Lineage: none direct; Mistralverse-style economy mechanics.

### VOID BOUNTY: A pot that grows every hour the internet has no answer
- What it does: someone funds a question the web can't answer ("Is there any study on X?", "Who makes Y in Finland?"). Keenable proves the void (no answering document). Others can add to the pot (custom_price chip-ins). Every hour Keenable searches published_after the bounty start; the first public page that answers it (earliest acquired, judged by Fetch with an extraction schema) wins the pot. Anyone on Earth can answer by publishing anywhere, not on our site.
- Problem / human story: Stack Overflow bounties work only inside Stack Overflow; real gaps are web-wide, and the person who fills them earns nothing.
- Who pays, price, CREEM object: askers EUR 10-500 per bounty, we take 15%; payout to the winner UNVERIFIED in CREEM (v1: refund to backers if unanswered, the winner is paid via the CREEM affiliate/discount route or outside CREEM, said honestly). CREEM: custom_price one-time checkouts, webhooks feeding the pot, refunds.
- 90-second demo: pot ticker "EUR 340, unanswered for 3 h 12 m". A judge chips in, the pot jumps. A teammate publishes an answer to a gist, Keenable realtime finds it, Fetch validates, the winner banner fires.
- Creative CREEM / Keenable: published_after + realtime as a race clock; the absence check opens the bounty.
- Closest existing product: Stack Overflow / Atlassian Answers bounties (inside one site, reputation not cash). Verdict: **Adjacent**. Overlaps SPAWN (absence detection); the difference is that humans race, not our agent.
- Lineage: SPAWN, FIXER.

### FIRST DIBS: Proof you used the name first, for when the lawyer letter arrives
- What it does: a small business gets a trademark opposition or cease-and-desist. Type your brand name and the other party's filing date. The agent pulls every Keenable document mentioning your brand acquired_before that date (Search + SELECT into a table: date, URL, what it shows: sales, customers, press), and Fetch captures each page as markdown. Output: an evidence-of-prior-use pack, ordered by date, ready for the lawyer. A watch subscription alerts you when a newcomer starts using your name.
- Problem / human story: a 3-person bakery called "X" gets a letter from a funded startup that filed "X" last year. Proving you were first takes days of a lawyer's time (Wayback Machine screenshots at EUR 300/h).
- Who pays, price, CREEM object: SMBs EUR 79 per pack; lawyers EUR 49/month seat. CREEM: one-time product, subscription with a 14-day trial, licence key per lawyer seat (deactivate when the associate leaves).
- 90-second demo: a judge names their company (or the CREEM brand); the timeline fills with dated proof before a chosen date, "Earliest proof: 412 days before the filing". Download the pack; pay.
- Creative CREEM / Keenable: acquired_before as legal evidence of time; SELECT as an evidence table with a citation per row.
- Closest existing product: prior-use evidence done by law firms (Sprintlaw service pages); TTAB accepts Wayback pages, collected by hand. Verdict: **Adjacent** (a legal service exists; nothing automated). Risk: legal topic, admissibility of Keenable dates unproven.
- Lineage: none.

### SUSPENDED: Pay-it-forward software, delivered by an agent to the people who asked
- What it does: like a caffe sospeso for software. At checkout a buyer adds "+1 suspended copy" (any amount via custom_price). Keenable finds people who have publicly said they need it and can't pay ("student, can't afford X", "my nonprofit needs a tool for Y"), SELECT builds the list with links. The agent gifts each a licence key. If a gifted key stays inactive for 14 days, it is deactivated and moves to the next person in the queue.
- Problem / human story: indie makers want to give to students and NGOs but can't find them; buyers want to give but have no way to.
- Who pays, price, CREEM object: buyers EUR 3-20 on top of their purchase; makers pay us 5% (more revenue, goodwill). CREEM: custom_price add-on, licence keys that move by activate/deactivate, webhooks.
- 90-second demo: the judge buys a tool plus 2 suspended copies. The map shows the 2 recipients found on the public web (their post on screen), keys sent; one unused key on the board "expires" and visibly jumps to the next person.
- Creative CREEM / Keenable: licence keys as gifts that move until they are used; Keenable finds demand from people who will never search for you.
- Closest existing product: itch.io "community copies" (the dev sets a pool, people claim on itch); suspended coffee apps (Nack). Verdict: **Adjacent**. Risk: contacting strangers needs opt-in and wording care.
- Lineage: none.

### LIBRARY CARD: A public lending library for paid indie software
- What it does: libraries lend e-books one copy, one borrower at a time; we do it for indie paid tools. The library buys N copies of a tool via CREEM. Borrowers get a 14-day licence key; on return or expiry the key is deactivated and goes to the next person on the waitlist. Borrowers who keep it buy their own copy (we earn affiliate commission). Keenable picks what to stock: SELECT tables of "best paid tool for X" threads ranked by how often real people recommend them, and checks for each tool that it still exists and is still sold.
- Problem / human story: you can't try a EUR 79 indie tool for longer than a 3-day trial; makers lose buyers who would have converted after two weeks.
- Who pays, price, CREEM object: members EUR 5/month (CREEM subscription); makers paid per copy bought plus 30% affiliate on conversions (CREEM affiliates). Licence keys move between borrowers.
- 90-second demo: the shelf shows "3 copies, 2 out, waitlist 4". A judge borrows; key activates; another judge "returns" and the key visibly moves to the waitlist head.
- Creative CREEM / Keenable: a licence key as a lent copy, moved by deactivate/activate; Keenable SELECT as the library's buyer.
- Closest existing product: enterprise license borrowing (Graphisoft/FlexLM floating licences, Wikipedia "License borrowing"); Libby for e-books. No consumer lending library for indie software. Verdict: **Clear**. Weakness: Keenable is less central here (it curates, it is not the core), and makers must opt in.
- Lineage: none.
