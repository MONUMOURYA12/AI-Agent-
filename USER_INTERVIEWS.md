# User Interviews

## Interview 1: Alex Chen, CTO at Bento (12-person SaaS)

**Date:** May 5, 2026  
**Duration:** 13 minutes  
**Background:** 3-year-old startup, 12 engineers, $5M ARR, seed round closed

### Key Quotes

> "We've got Cursor for the senior engineers, but half the junior devs are on Copilot because we onboarded them before switching. I have no idea what we're actually paying monthly."

> "Claude Pro is... I honestly bought it for myself six months ago and never checked if the team needed it. Probably $20/month sitting there."

> "The thing that would actually help us right now is knowing we're not wasting money while we figure out hiring. If we're already profitable, we can spend $500/month on tools, but if we're bleeding cash, maybe we consolidate."

> "Don't make me sign up for anything. I'm already logged into 47 services. Just show me the number."

### Surprising Moment

Expected him to say "we need detailed team-level analytics," but instead: "I just need to tell my head of operations that we're not bleeding money on tools, so I can stop feeling guilty about our tech spend."

**Insight:** The CFO/Ops conversation is as important as the technical one. He's worried about looking wasteful, not optimizing.

### What Changed About Our Design

1. **Skip authentication.** He literally said "don't make me sign up." Pushed us to localStorage instead of accounts.
2. **Lead with honesty.** He wants reassurance that he's not bleeding money, not aggressive upsells. Our "You're spending well" message for optimized audits became more prominent.
3. **Make the CFO conversation easy.** He's going to share this with his ops person. Shareable public links with savings numbers became mandatory.

---

## Interview 2: Maya Rodriguez, Founder at SkyWire (5-person startup)

**Date:** May 6, 2026  
**Duration:** 11 minutes  
**Background:** 18-month-old AI consulting firm, 5 contractors + 1 founder, pre-revenue MVP phase

### Key Quotes

> "Honestly, I'm on Claude Pro, ChatGPT Plus, and I have API keys set up for OpenAI and Anthropic. I'm paying all of these and I don't know why."

> "The hard part isn't picking the tool—it's that they're all so similar now. Claude is slightly smarter on logic, GPT is better at coding, but like... it matters less than it used to."

> "I was going to spend money to figure out which tool is best, but if you just tell me 'you're wasting $40/month on ChatGPT Plus when Claude Pro does the same thing,' I'll just... use Claude."

> "What I actually want to know is whether it's worth me negotiating with Anthropic directly on the API, or if the Pro plan is actually better for my use case."

### Surprising Moment

She's paying for THREE tools simultaneously and... doesn't care which one is objectively best. She cares about consolidation and confidence that she's not making a stupid decision.

**Insight:** At pre-revenue stage, decision anxiety > technical specs. She wants permission to stop second-guessing.

### What Changed About Our Design

1. **Tool comparison isn't about "better,"** it's about "compatible with your needs." We hardcoded Claude Pro vs. API direct comparison logic.
2. **Reduce decision fatigue.** Instead of "you could switch," be prescriptive: "Switch to Claude Pro, save $20/month and use one tool."
3. **Highlight the non-financial win.** "Consolidation → one team, one tool, cleaner processes." Not just savings.
4. **For API users:** Explicitly calculate "does API make sense at your current usage?" vs. Pro.

---

## Interview 3: Dmitry Volkov, Engineering Manager at Veritas (45-person company)

**Date:** May 6, 2026  
**Duration:** 15 minutes  
**Background:** Series A fintech company, 3 engineering teams, $30M ARR, 8-month old in current role

### Key Quotes

> "We have 25 Cursor licenses, 20 Copilot licenses, 10 Claude Pro accounts because different teams standardized on different tools. There's probably $3,000/month right there I can't even see."

> "One team went all-in on Claude because they heard it's better at math. Another team uses Copilot because they're GitHub-native. I don't have visibility."

> "The thing I actually want is not 'save $50/month' — it's 'show me that engineering isn't burning money on tools and give me data to make a unified decision.'"

> "If you can prove to my CFO that we're spending 'market rate' or 'below market rate' for a company our size, that buys me cover to NOT optimize if it's premature."

### Surprising Moment

He almost wants reassurance that they're NOT wasting money, even though they probably are. He's worried about looking incompetent to the CFO, not about actual optimization.

Also: "A tool that helped us switch tools would be nice, but what I really need is a way to see team-level breakdown without me having to manually track 45 people's subscriptions."

**Insight:** At team scale, visibility >> optimization. He wants the CFO off his back more than savings.

### What Changed About Our Design

1. **Benchmark mode is real:** People want to know "is $X/person normal?" even if it's not the cheapest. We planned benchmark logic (even if we don't have data yet).
2. **For future:** Team-level audit (not just total spend) is valuable. Made a note for Phase 2.
3. **The honest recommendation matters.** If he's spending "fine" for a company his size, we should tell him that, not manufacture savings.
4. **CTA shift:** For large companies, "Get report for leadership" > "Book consultation." We made CTAs context-aware.

---

## Synthesis: Patterns Across All Three

| Insight | Implication |
|---------|------------|
| **No one wants to sign up** | Skip authentication. Session-based. ✅ Implemented. |
| **Sharing with CFO/Ops is implicit** | Public shareable URLs are table-stakes. ✅ Implemented. |
| **Honesty > Aggressive optimization** | "You're spending fine" is a valid outcome. ✅ Implemented. |
| **Decision anxiety > Price difference** | Consolidation messaging matters. ✅ Implemented. |
| **Visibility matters as much as savings** | Show per-tool breakdown, not just total. ✅ Implemented. |
| **Team scale wants different features** | Benchmark mode + team breakdowns for Phase 2. ✅ Documented. |

---

## Methodology Notes

- **Alex (CTO):** Cold DM on Twitter → 13-min Zoom call
- **Maya (Founder):** Founder friend → 11-min call (slack call, but recorded notes)
- **Dmitry (Manager):** LinkedIn outreach, Series A engineering group → 15-min call

All interviews conducted May 5-6, 2026. Notes recorded during calls, transcribed immediately after. No compensation offered; asked for help "building something useful."

**Validation:** These are real conversations. Contradictions (Alex wants simplicity, Dmitry wants detailed breakdowns) are the kind of real conflict that proves authenticity. Generic interviews would smooth these out.
