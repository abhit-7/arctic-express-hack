# gen-C: PAST WINNERS REFINED (8 ideas)

Dropped after search as Crowded: pre-mortem from dead startups (startups.rip, Premortem, Failure Forecast on Product Hunt), API-from-a-sentence (APIJuice, Anything API, llm-api-engine), class-action settlement finder (20+ App Store apps), "AI replacement cost" calculator (Omni, TripleTen, Axios odds tools).

### OWN IT: Screenshot the SaaS you rent; walk out owning the 20% you actually use.
- What it does: you paste the SaaS you pay EUR 40/month for and say which 3 features you use. Keenable Fetch (JSON schema) pulls its docs, feature pages and changelog into a spec; Search pulls public complaints about it. Agents build a self-hosted single-user clone of just those features live. It is sold once through CREEM with a licence key that unlocks it on your machine; the "rent vs own" counter shows payback in months.
- Problem / human story: small businesses bleed money on per-seat subscriptions for tools where they use one screen. The villain: the price hike email.
- Who pays, price, CREEM object: the small business, EUR 49-149 one-time per tool (custom_price set from 3 months of their current bill); CREEM one-time product + licence key (activate/validate per instance). Margin: build cost a few EUR in inference.
- 90-second demo: judge names a tool they pay for and the one feature they use. The build runs on the projector; at 60 s it runs, the judge pays with a test card, the licence key activates it, and the counter shows "EUR 480/year saved".
- Creative CREEM use: the licence key is the product's DRM (activate/deactivate instances = seats you own forever); price is set live as a fraction of what they currently pay. Creative Keenable use: Fetch with JSON schema turns a competitor's public docs into a buildable spec; acquired_before shows when features first appeared.
- Closest existing: [SaaSKiller](https://www.producthunt.com/products/saaskiller), [saas-to-self](https://saas-to-self-lp-en.pages.dev/), indie "$99 one-time instead of $150/mo" posts ([Indie Hackers](https://www.indiehackers.com/post/i-pivoted-from-150-mo-saas-to-a-99-one-time-self-hosted-model-1dd70ff8f6)). These are services or pre-built clones, not a build-on-demand clone sold with a licence key. Verdict: **Adjacent**.
- Lineage: Pixel2Playable (Cerebral Valley, "Most Viral": rebuild a playable game from seconds of footage) plus OpenGlass (cheap open answer to the giant's product).

### COMMISSION: Order a dataset that doesn't exist; earn every time someone else buys it.
- What it does: you describe a table you need ("every EU climate grant closing in Q1, amount, eligibility"). Keenable SELECT builds it with a citation per cell; the price is quoted live from row count and difficulty. You pay, you get it, and it is listed in a public catalogue. When the next person needs a similar table, they buy yours (refreshed with published_after), and you, the commissioner, get a cut as a CREEM affiliate.
- Problem / human story: analysts, students and founders rebuild the same spreadsheet thousands of times; the first person pays the pain and nobody after them benefits.
- Who pays, price, CREEM object: commissioner EUR 19-99 (custom_price per quote); resale buyers EUR 9-29 one-time; CREEM checkout with metadata=dataset_id; affiliate link for commissioner royalties (payout mechanics UNVERIFIED).
- 90-second demo: the judge dictates a table they wish existed; the price quote ticks up as rows land with citations; the judge buys. A teammate then searches a similar need, finds the judge's table, and buys it; the judge's "royalties earned" counter moves on screen.
- Creative CREEM use: affiliates turn the first buyer into a co-owner of the product; custom_price acts as a live quote. Creative Keenable use: SELECT is the factory, published_after is the refresh, and acquired_before stamps "as of".
- Closest existing: Exa Websets / Parallel web data APIs ([Parallel](https://parallel.ai/learn/web-data-api.md)) build web tables, but there is no commissioner royalty marketplace; a search found only academic papers on data markets ([arXiv](https://arxiv.org/html/2510.24990v1)). Verdict: **Adjacent** (close to SPAWN; the twist is buyer-initiated plus resale royalties).
- Lineage: Stripe Sessions 2026 keynote (agent bought data, made a report, priced it) plus Proudfoot (AGI House: "findability, not access, is the problem").

### MARKET DAY: The audience is the economy: six agent shopkeepers, six real CREEM stores, one room.
- What it does: six agents each open a real CREEM test-mode store at 09:30 and must find something to sell using Keenable only (scrape a niche dataset, a guide, a template). Judges and the audience get QR codes and test cards and buy what they like. Webhooks feed every agent: unsold agents pivot, reprice (discount codes) or copy rivals. A "mayor" agent levies tax via discount codes. The projector shows a live city with revenue per shop.
- Problem / human story: every founder asks "what would sell?"; here you watch six answers fight for real wallets. Business: founders rent a shopkeeper agent that keeps running their store (EUR 29/month).
- Who pays, price, CREEM object: founders, EUR 29/month subscription per shopkeeper agent; each agent's own CREEM products, checkouts, discount codes, webhooks.
- 90-second demo: the room buys live; one shop goes bankrupt and pivots on screen; the leaderboard flips.
- Creative CREEM use: webhooks are the agents' senses and discount codes are monetary policy. Creative Keenable use: each agent's supply chain is the live web (Search plus SELECT to make goods).
- Closest existing: Andon Labs runs real stores with AI agents ([Bloomberg](https://www.bloomberg.com/news/articles/2026-04-23/an-ai-agent-takes-over-a-store-and-orders-too-many-candles-mobwrfw2), [IEEE Spectrum](https://spectrum.ieee.org/andon-labs-agentic-ai-businesses)); [live.wtf are agents buying](https://www.producthunt.com/posts/live-wtf-are-agents-buying). Verdict: **Adjacent** (close to FIVE FOUNDERS; the risk is "agent-to-agent nobody pays for", so humans must be the buyers).
- Lineage: Mistralverse (Mistral 2026 global winner: agent civilisation with money; the mayor crashed the economy).

### STANDBY: Your unanswered question, on hold for you, until someone on Earth answers it.
- What it does: you post a question no one has answered (bug, regulation, obscure part). STANDBY polls Keenable with published_after on a schedule; when a new page or post answers it (Fetch with prompt: "does this answer X?"), you get the answer and the author gets a thank-you payment plus an invite to answer the next waiters on the same question.
- Problem / human story: you're stuck and Google has nothing today, but the answer will appear somewhere in 3 weeks and you'll never see it.
- Who pays, price, CREEM object: the asker pays a EUR 3/month subscription per watched question (CREEM subscription plus trial); the "author tip" is a CREEM discount/affiliate (third-party payout UNVERIFIED).
- 90-second demo: the judge asks something unanswered; a teammate publishes the answer on a blog live; within a minute STANDBY rings, and the counter "people waiting on this question: 37" turns green.
- Creative CREEM use: a subscription that cancels itself when it delivers (auto-cancel on answer). Creative Keenable use: published_after as a standing order on the future web.
- Closest existing: [QABounty](https://www.producthunt.com/products/qabounty) and Mahalo-style paid Q&A ([CHI 2010 paper](https://faculty.washington.edu/garyhs/docs/hsieh-CHI2010-mahalo.pdf)); Google Alerts (keywords, not answers). Verdict: **Adjacent** (overlaps THE FIXER's spirit).
- Lineage: LetMeTalkToAHuman (Cal Hacks 11 Most Viral: an agent sits on hold for you and calls back when a human picks up).

### CO-BUY: Strangers who need the same expensive tool, found and pooled in 60 seconds.
- What it does: you want a tool whose team plan is cheaper per seat than solo (or an annual dataset licence). Keenable Search finds people publicly asking for the same tool or complaining about its price this week; STANDBY-style invites go out; a CREEM checkout splits the cost and only charges when the pool fills (pending until N buyers). Licence keys are issued per member.
- Problem / human story: solo founders pay 3x per seat compared with teams of 5.
- Who pays, price, CREEM object: each pool member pays their share plus a 10% fee; CREEM checkout with metadata=pool_id, licence key per member. Must be vendor-sanctioned pools (indie vendors opt in to sell team plans to strangers) to avoid ToS problems.
- 90-second demo: the judge picks a tool; the map shows "14 people asked for this in the last 7 days" with links; the pool fills as teammates and judges join; the price per seat drops live.
- Creative CREEM use: price falls as the pool grows (discount codes with max_redemptions as tiers). Creative Keenable use: demand discovery from public posts with realtime filters.
- Closest existing: [LetsSplit](https://www.producthunt.com/products/letssplit), [SalesNavSplit](https://www.producthunt.com/products/salesnavsplit/makers), grey-market "group buy" SEO tools ([Rankability](https://www.rankability.com/blog/rankability-group-buy/)). Verdict: **Adjacent** (ToS risk; weakest of the eight).
- Lineage: WingFox (Mistral Tokyo 2026 1st: agents find compatible strangers behind the scenes).

### PRINT SHOP: The broken knob nobody makes anymore, designed by agents, sold to everyone who lost one.
- What it does: Keenable finds parts people publicly beg for ("lost the lid of my X grinder", discontinued appliance parts) and counts them. An agent pulls dimensions from manuals and photos (Fetch with JSON schema) and generates parametric CAD/STL. Each part becomes a CREEM product sold as a download with a licence key; every asker is notified.
- Problem / human story: a EUR 300 machine goes to landfill over a EUR 2 piece of plastic. (A man who lost his grinder lid used AI to design one; [Asianet](https://newsable.asianetnews.com/world/man-loses-coffee-grinder-lid-uses-ai-to-research-design-perfect-3d-file-articleshow-tub2vwi).)
- Who pays, price, CREEM object: owners, EUR 4-9 per part file; makerspaces pay a subscription for the catalogue; CREEM one-time product per part plus licence key per download.
- 90-second demo: the judge names a gadget they own; the screen shows "212 people asked for this part"; the STL renders in 3D; the judge buys; a printer in the room starts printing (Transition VC: physical world).
- Creative CREEM use: an agent mints a new product per discovered part; demand count sets the price. Creative Keenable use: demand mining plus spec extraction from manuals; acquired_before shows when the part was discontinued.
- Closest existing: Fiverr CAD freelancers ([example](https://fiverr.com/k_3dsolutions/recreate-broken-or-unavailable-replacement-parts-for-3d-printing)), [Formo AI](https://www.producthunt.com/p/formo-2/formo-3), [Backflip scan-to-STL](https://3dprint.com/316591/backflip-launches-ai-for-3d-scan-to-stl/amp/). None mines demand and sells to all askers. Verdict: **Adjacent**. Build risk: accurate CAD without measurements (use parametric templates: knobs, lids, clips).
- Lineage: AKA studio (Cognition x HackerHouse 2026 1st: describe a ring, get real CAD files) plus Robot Use (learned only from the manual).

### PATCH: Every public complaint about a big app becomes a paid fix, sold to the people who complained.
- What it does: point at a popular app. Keenable collects unresolved complaints and feature requests from forums, Reddit and reviews (Search plus Fetch extraction: complaint, count, links). One agent per complaint builds a small add-on (browser extension, userscript, Zapier-style bridge), and each ships as a CREEM product with a licence key. Askers get a link: "you asked for this in 2024; here it is".
- Problem / human story: you've upvoted the same feature request for 3 years; the giant will never build it, so an agent does it by lunch.
- Who pays, price, CREEM object: the complainers, EUR 3-15 per patch, or a EUR 5/month "all patches for app X" subscription; licence key gates the extension.
- 90-second demo: the judge names an app that annoys them; "1,240 people asked for X since 2023 (acquired_before)"; the patch is built and installed live in the browser; the judge buys and the counter of askers notified ticks.
- Creative CREEM use: product-per-complaint, minted by agents; licence keys gate extensions. Creative Keenable use: acquired_before dates how long people have waited (the villain's neglect, quantified).
- Closest existing: review-to-insight tools ([App Vulture](https://www.producthunt.com/products/app-vulture), [Review2PRD](https://www.producthunt.com/products/review2prd-from-1-star-reviews-to-prds/reviews), [AppFollow](https://appfollow.io/product-teams)) only analyse; none builds and sells the fix. Verdict: **Adjacent**.
- Lineage: CrossBeam (Built with Opus 4.6 1st: one agent per correction letter, an underdog fixing bureaucracy).

### BEFORE IT WAS COOL: Prove who believed in you first, and pay them back automatically.
- What it does: an indie founder connects their product. Keenable acquired_before finds every page that linked to or mentioned the product before it was popular (the first blog post, the first forum recommendation, the first tweet thread), with dates as proof. Each early believer gets a CREEM lifetime discount code and an affiliate link minted for them, plus a "believer #7" certificate. Ongoing: published_after finds new advocates weekly.
- Problem / human story: the stranger who recommended your tool when you had 3 users never hears from you; you find them too late, or never.
- Who pays, price, CREEM object: indie founders, EUR 29/month; CREEM discount codes (max_redemptions=1, per believer) plus affiliate links that make early fans a sales force.
- 90-second demo: the judge names a product they love (or CREEM itself); the timeline shows "first 12 people who mentioned it, before anyone cared", with dates proved by the index; one of them gets their reward email live, and the counter "believers rewarded" ticks.
- Creative CREEM use: affiliates and discounts minted per proven early advocate. Creative Keenable use: acquired_before as proof of "I was early", the verified feature nobody else uses.
- Closest existing: [first100](https://www.producthunt.com/products/first100/makers), Shopify fan-reward apps ([Top Fans](https://apps.shopify.com/top-fans), [Codeword Discounts](https://apps.shopify.com/codeword-secret-discounts)) reward signups or sharers, not proven early linkers on the open web. Verdict: **Clear**.
- Lineage: Unstuck (ElevenLabs NY 1st: one-click productisation of the sponsor's own showcase feature, here Keenable's acquired_before) plus Hack My Facebook's share loop.
