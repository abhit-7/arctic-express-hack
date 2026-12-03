# UNDERTOW: the full proposal (Abhi's version, 3 Dec 2026, 11:05)

> **Companies quietly charge loyal customers more. UNDERTOW shows the hidden currents pulling money out of your pocket, reverses them, and only charges you from what you get back.**

Name alternatives: CLAWBACK (punchier, about winning it back), LOYALTY TAX (names the villain).

---

## 1. Problem and villain (opens the pitch)
- **The loyalty tax:** companies give their best prices to people who threaten to leave or know the trick (retention offers, hidden student/regional/annual plans). Loyal customers pay full price for years. The UK insurance regulator considered this unfair enough to ban it for insurance.
- **Forgotten value:** most people never use the free perks their bank, university, employer, phone plan or library already gives them.
- **Overpaying on big purchases:** people pay the sticker price because they don't know what others actually paid last month.
- **The insight:** thousands of people already post exactly how they beat each company's price ("cancelled Adobe, got 3 months free", Reddit, Oct 2026). Nobody collects it, dates it, or turns it into action.

## 2. What it does (9 features)
1. **Scan.** Screenshot your bank statement or list what you pay for; Claude reads it into a list.
2. **Hidden prices.** For each subscription, the cheaper prices people actually got in the **last 60 days** (retention offers, student/regional/annual plans), each with link and date.
3. **Real prices.** For big purchases (car, laptop, phone contract, course), what people actually paid recently in your country, plus the exact sentences that won discounts. Includes a **"before you buy"** check: paste any product link first.
4. **Already yours.** Perks you already have through your bank, university, employer, phone plan or library card, checked against the official pages.
5. **Clawback.** A 3-step script per leak, and the agent drafts the exact message to send to support. You press send.
6. **Pay from savings.** Upload the new bill or confirmation; Claude confirms the new price; **CREEM charges 20% of the verified first-year saving**. No saving = no charge.
7. **Guardian.** EUR 4/month re-scans monthly and alerts you to new hidden offers for things you pay for. **Family plan = one CREEM licence key with 4 activations.**
8. **Loyalty Tax Index.** A public, cited league table of which companies charge loyal customers most. Companies with one fair price for everyone get a **Fair Price** badge and are recommended as switches; CREEM merchants can earn it.
9. **Give back.** One tap shares your win (anonymous, dated) so the next person gets it: a network effect.

## 3. Keenable (said aloud in the demo)
- **`published_after`**: only offers that worked in the last 60 days; old ones fade out (freshness is the product).
- **SELECT**: turns scattered posts into a per-company "secret menu" table, every row with a source link.
- **Fetch (with extraction)**: checks perks and official plan prices on the companies' own pages; reads product pages for "before you buy".
- **`acquired_before` (verified feature)**: how long a company has been doing it, for the Loyalty Tax Index ("people have reported this hidden price since 2021").
- **Remove Keenable and there is no product:** the intelligence *is* the web's memory, fresh and cited.

## 4. CREEM (said aloud in the demo)
- **Custom price = 20% of the verified saving**, computed at checkout; the receipt (checkout metadata) lists the sources it was based on.
- **Subscription** for Guardian (EUR 4/month).
- **Licence key with 4 activations** = the family plan.
- **Fair Price merchants**: honest sellers on CREEM get recommended, so CREEM's merchants win customers (the sponsor's own problem solved).
- **Merchant of record:** we charge users in any EU country with VAT handled from day one.
- **Remove CREEM and there is no business:** the pay-from-savings mechanic is the trust that makes people try it.

## 5. UI: "the currents of your money"
- **Main screen:** a dark ocean from above, thousands of glowing particles flowing like a live wind map. **Each subscription is a current dragging your money toward a company's logo**; stronger overcharge = faster, redder current.
- **Scan:** a sonar ring pulses from the centre; hidden prices light up as **red rips**, perks surface as **gold islands**, sources orbit each rip as small dated chips.
- **Big number** floats in the middle: "EUR 1,240 / year pulled away from you."
- **Clawback:** the current **reverses**, particles turn gold and stream back; counter flips "EUR 144 back".
- **Room view (projector):** every judge's ocean merges into one; "This room: EUR 4,870/year back."
- **Look:** Hack Design `signal` base, near-black blue, leak red, gold, cyan beam only; huge monospace numbers; slow, confident motion; one WebGL effect (react-three-fiber flow-field shader); static under reduced motion; all four states per screen; tested on the projector before 15:30.

## 6. The 90-second demo
| Time | Said | On screen |
|---|---|---|
| 0-10 s | "Raise your hand if you've ever been offered a better price only when you tried to cancel. That's the loyalty tax." | Dark ocean, still |
| 10-35 s | "Three of you: scan what you pay for. Keenable is reading what thousands of people got in the last 60 days." | Three judges' currents appear; sonar; red rips with source chips; gold perk islands |
| 35-50 s | "This room is losing..." | Room total: EUR 4,870/year |
| 50-70 s | "Follow the script." | One judge gets the retention offer live on their phone |
| 70-85 s | "Screenshot. Verified. CREEM charges exactly 20% of what you saved, never more." | Custom-price checkout, webhook; the current turns gold and flows back |
| 85-90 s | "And here's who charges loyal customers most." | Loyalty Tax Index |

Backup: a recorded run (with sound) of the same flow; cached Keenable results labelled REPLAY.

## 7. Who pays and why
- **Consumers:** 20% of verified first-year savings (zero risk; nothing saved, nothing paid). Example: EUR 144 saved -> EUR 28.80 to us.
- **Guardian:** EUR 4/month, family EUR 7/month (one licence key, 4 activations).
- **Fair Price merchants:** featured placement / badge for honest sellers (v2).
- Proof the market pays: bill-cutting apps have millions of paying users; price-comparison and "what people paid" services built large businesses.
- Margin: Keenable ~EUR 0.004 per request after 100K free; a full scan is roughly 30-60 requests plus a few Claude calls: well under EUR 0.50 per scan against EUR 20+ average fee.

## 8. Build plan (4 people, Claude Code Ultra on the DGX, harness `/hackathon:go`)
| Who | Workstream | Done when |
|---|---|---|
| Abhi | Keenable intelligence: secret-menu tables for 10 seeded services + any typed service live; freshness filter; perks; real prices | A typed service returns >= 3 dated, linked offers in < 10 s |
| Sanjiv | CREEM: custom-price checkout from verified saving, webhook, Guardian subscription, family licence key; screenshot verification with Claude | Test-card payment of exactly 20% lands and the webhook flips the UI |
| Bhavin | UI: ocean flow field, sonar scan, rips/islands, gold reversal, room view; locked by 12:00 | Runs smooth on the projector, reduced-motion fallback |
| Naman | Seed data (10 services, perks for Finnish banks/unis/carriers), Loyalty Tax Index page, pitch, Q&A sheet, 2-min video | Video with sound recorded by 17:30 |

Milestones: vertical slice (scan -> rips -> pay) 12:30 · feature-complete 15:30 · freeze 17:15 · video 17:30 · submit 18:00.
**Real:** Keenable searches, CREEM test-mode checkouts/webhooks/subscription/licence keys, Claude screenshot reading. **Seeded:** the 10 pre-researched services (still real, cited data), and the live retention offer depends on the company's flow on the day (fallback: recorded).

## 9. Risks and fallbacks
- Keenable slow on venue wifi -> cached results labelled REPLAY.
- The live retention offer doesn't appear -> show the judge's script + a recorded win from this morning.
- Old or wrong offers -> 60-day freshness filter, every row linked; we say "people reported", never "guaranteed".
- Verification gaming (fake screenshot) -> v1: Claude reads the bill and checks the service and dates; v2: email-receipt forwarding.

## 10. Hardest judge questions (answers ready)
1. **CREEM CTO: "Why would a company on CREEM like a product that cuts subscriptions?"** Because it recommends honest, fair-price sellers; CREEM's merchants are the switch destination, and the loyalty-tax players lose.
2. **VC: "Isn't this Rocket Money?"** Rocket Money negotiates bills with humans in the US. We use what thousands of people already proved works this month, cited and dated, and we only get paid from verified savings.
3. **Engineer: "How do you know an offer still works?"** Freshness from `published_after`, a link and date on every row, and the give-back loop adds fresh confirmations.
4. **"Is this legal/ethical?"** Asking for a retention offer is normal consumer behaviour; we only use public posts and official pages; nothing is sent without the user pressing send.

## 11. Scores (Claude's estimate; a blind judge will be stricter)
| Criterion (official) | /20 | Why |
|---|---|---|
| Technical execution | 18 | Real Keenable + CREEM + Claude vision; one WebGL effect; buildable with 4 + Ultra |
| CREEM + Keenable integration | 19 | Both essential and non-obvious (pay-from-verified-savings, family licence key; freshness, SELECT tables, acquired_before index) |
| Business logic | 19 | Obvious payer, zero-risk pricing, recurring Guardian, honest-merchant side |
| Creativity | 18 | Crowd's live playbook + Loyalty Tax Index + money-as-currents UI |
| Demo | 19 | Three judges, room total, a real saving on stage, money flowing back |
| **Total** | **93/100** | |

Our 16 criteria: about 74/80 (strongest: business, judge participation, live number, UI; weakest: demo safety of the live retention offer).

Gates: G1-G6, G8, G9 pass; G7: Keenable freshness on venue wifi and the CREEM custom-price checkout to be verified at the first build step.
