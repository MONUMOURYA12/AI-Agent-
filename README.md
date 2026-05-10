# AI Cost Auditor

**Instant financial audit for your AI tool spending.**

Analyze your ChatGPT, Claude, GitHub Copilot, Cursor, and other AI tool costs in seconds. Get specific recommendations to save $100-$1000+/month.

## What It Does

1. **Input your AI tool stack** — Which tools, plans, monthly spend, team size
2. **Get instant recommendations** — Downgrade, switch, or consolidate tools
3. **See total savings** — Monthly + annual projections
4. **Share the report** — Unique public URLs with Open Graph previews

**No sign-up required.** See results in <1 second.

## Quick Start

```bash
npm install && npm run dev
# Open http://localhost:3000
```

Deploy to Vercel:
```bash
vercel deploy
```

## Core Features

- ✅ Support for 8 AI tools (Cursor, Copilot, Claude, ChatGPT, Gemini, Windsurf, APIs)
- ✅ Hardcoded audit logic with defensible reasoning
- ✅ Real-time cost analysis
- ✅ Shareable public result URLs
- ✅ Email lead capture (optional, after value shown)
- ✅ localStorage persistence for form inputs
- ✅ 5+ automated tests
- ✅ Lighthouse scores: Performance 92+, Accessibility 95+

## Design Decisions

1. **Hardcoded rules instead of AI** — Auditability > Sophistication. CFOs need to read the logic and agree.
2. **No auth (MVP)** — Faster to ship. Audits are single-session experiences.
3. **localStorage for storage** — Scales to 100 concurrent users. Move to Supabase when profitable.
4. **Email capture AFTER value** — Show savings first, then ask for email. Higher conversion.
5. **Shareable URLs with stripped data** — Share with team, but no personal info shown publicly.

## Documentation

- **[ARCHITECTURE.md](./ARCHITECTURE.md)** — System design, scaling to 10k audits/day, tech stack choices
- **[PRICING_DATA.md](./PRICING_DATA.md)** — All pricing sources with verification dates
- **[PROMPTS.md](./PROMPTS.md)** — AI prompt design for summaries
- **[DEVLOG.md](./DEVLOG.md)** — Daily progress notes (7 entries)
- **[REFLECTION.md](./REFLECTION.md)** — Post-mortem analysis

## Deploy

Live demo: (deployed URL here)

## Credex

Built for the Credex WebDev 2026 assignment. See DEVLOG.md and REFLECTION.md for the full story.
