# SettleSavvy Partner Rep Program (commission only)

**What it is:** An independent, commission-only rep plugs into SettleSavvy and sells to real estate agents. They sell two things:

1. **A SettleSavvy plan.** Insider is $50 a month plus 25% at close. Network is free plus 25% at close.
2. **The Move Concierge as the agent's closing gift.** It costs $249 per client on Insider and $299 per client on Network.

SettleSavvy supplies the agent leads, the landing page, the tracker and the scripts. The rep supplies the dials.

Live tools:
- Agent landing page: https://claude.ai/artifact/Wyt4GSMLUBxmv8bnBNPwyq (rep link = page URL + `#ref-theircode`)
- Rep Hub, the shared call tracker and playbook: https://claude.ai/artifact/DtGTvB5AX3UQ3Do92QNdVT

Both pages are private until shared from the Share menu.

---

## 1. The rep offer (what you tell a rep candidate)

> Sell SettleSavvy to real estate agents in your network and from our lead list. No quota, no fee to join, no inventory. You earn on every Insider you sign and every Move Concierge your agents buy for 12 months.

### Compensation (proposed, edit before launch)

| Event | Rep earns | When paid |
|---|---|---|
| Agent signs **Insider** ($50/mo) | **$100** bonus | After the agent's 2nd monthly payment clears |
| Insider stays active | **$10/mo** residual | Months 3–12, while active |
| Rep's **Insider** agent buys a Move Concierge ($249) | **$50** each | Each sale in the agent's first 12 months |
| Rep's **Network** agent buys a Move Concierge ($299) | **$60** each | Each sale in the agent's first 12 months |
| Agent joins **Network** (free) | $0 directly | Earns through concierge sales |

- Payouts go out monthly on the 15th for the prior month, on a 1099.
- Clawback: if an Insider cancels and is refunded under the money-back guarantee, the $100 bonus comes back out of the next payout.
- Attribution: the rep gets credit when the agent signs up through the rep's `#ref-code` link, or is claimed in the Rep Hub before signing. First rep to claim wins.

**SettleSavvy's cost per Insider:** up to $200 in year one ($100 bonus plus 10 × $10). Against $600 of subscription revenue that's about 33%, before the $1,000 ad spend and before referral income. Concierge commissions are about 20% of the price.

### Illustrative month 6 for a steady rep (example, not a promise)
Assumptions: 8 Insiders signed every month, all retained, and their agents buy 15 concierges a month.
- Insider bonuses: 8 × $100 = **$800**
- Residuals: the 32 Insiders signed in months 1–4 are now in months 3–12, so 32 × $10 = **$320**
- Concierge: 15 × about $55 = **about $825**
- **Total: about $1,945 for the month, still climbing.**

### Why reps are paid nothing on referral fees
The 25% referral fee is broker-to-broker. In most states, paying part of a real estate commission or referral fee to an unlicensed person isn't allowed. Reps are paid only on the subscription and the concierge, which are not real estate commissions. If you later want licensed reps to share referral income, run that through the brokerage under a separate agreement, after a check with your broker or attorney.

## 2. What SettleSavvy provides
- **Leads:** agent contacts (name, brokerage, market, phone, email) pasted into the Rep Hub's **Lead pool**. Reps claim the leads they'll work. Prioritize markets with open Insider ZIPs and recent relocation demand.
- **Landing page** for agents, with the rep's code carried through to settlesavvy.ai/agents.
- **Rep Hub:** call and text logging, follow-up dates, stages, estimated commissions and the playbook.
- **Walkthrough support:** Brigham or a closer joins demo calls for a rep's first 5 deals.
- A monthly commission statement.

## 3. What the rep does
- Works the Rep Hub daily: clears **Due today**, then claims and dials new pool leads.
- Logs every touch with an outcome and a next follow-up date. If it isn't logged, it isn't attributed.
- Sends agents their landing page link, never a home-made one.
- Suggested pace: 40 dials a day and 5 walkthroughs a week.

## 4. Rules (put these in the rep agreement)
1. Quote only the prices and terms on the agent page. Never promise lead volume, closings or income to an agent.
2. Don't discuss, negotiate or take part of referral fees.
3. Contact only agents from the lead pool, the rep's own network, or inbound. Honor every opt-out the same day. Cold texting must follow TCPA and state rules. When in doubt, call or email.
4. Represent yourself as "with SettleSavvy, independent partner," not as an employee.
5. If a lead sits 14 days with no logged touch, SettleSavvy may return it to the pool.
6. Either side can end the agreement with 14 days' notice. Earned commissions on signed agents keep paying for the 12-month window unless the rep breaks these rules.

## 5. Tracking calls and communication
The **Rep Hub** is the system of record:
- **Due today, My leads, Lead pool, All:** views of the shared lead list. Overdue items are flagged red.
- **Log a touch:** Call, Voicemail, Text, Email or Meeting, plus outcome, stage, next follow-up date and notes. The history is visible to SettleSavvy.
- **Header stats:** due today, dials this week, conversations, demos booked.
- **Commissions:** an estimate per rep from signed stages and concierge counts. You see every rep; a rep sees only their own row.
- **Add leads** (owner only): paste rows from a spreadsheet.

Each rep must be invited to the Rep Hub with edit (Contributor) access to log activity. Commissions are estimates until checked against billing.

**When to move to GHL:** once there are more than about 3 reps, or you want real call recording, put reps on SettleSavvy's GHL as users. Give each a LeadConnector number, use the Realtor Partner Pipeline, and tag `rep-<name>`. GHL then records calls and texts automatically. The Rep Hub stays the simple starter that runs today with no setup.

## 6. Launch checklist
- [ ] Confirm the comp numbers above. They're a proposal.
- [ ] Get a rep agreement (1099 independent contractor) drafted with the rules in section 4.
- [ ] Confirm what the Move Concierge includes today. The landing page lists movers, cleaning, the toolkit, locksmith coordination and the branded report, taken from the White Glove Value Stack. Remove anything not delivered.
- [ ] Have settlesavvy.ai/agents read `?ref=` and store it on signup, so attribution is automatic. Until then, reps claim agents in the Hub.
- [ ] Share both pages from their Share menu, and invite each rep to the Rep Hub.
- [ ] Paste the first lead batch into the Hub (open Insider markets first).
- [ ] Optional: move the landing page HTML (`agent-landing.html`) into GHL or settlesavvy.ai so agents without a Claude login can open it.
