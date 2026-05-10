# Development Log

Daily progress notes for the 7-day Credex WebDev 2026 assignment.

---

## Day 1 — May 1, 2026

**Hours worked:** 5.5

**What I did:**
- Set up Next.js project with TypeScript, Tailwind CSS, ESLint
- Created core type definitions (AuditInput, AuditResult, AuditRecommendation)
- Built pricing data structure with all 8 tools (Cursor, Copilot, Claude, ChatGPT, APIs, Gemini, Windsurf)
- Started AuditEngine class with initial logic for detecting downgrade opportunities

**What I learned:**
- Next.js App Router has quirks with 'use client' for state management. Had to mark all interactive components explicitly.
- Pricing varies wildly even within vendor plans. Claude Team is $300/5 people but Claude Enterprise custom. Need clear assumptions documented.
- localStorage persistence is a win for MVP: no backend needed, instant reload recovery

**Blockers / what I'm stuck on:**
- None yet—straightforward setup day

**Plan for tomorrow:**
- Finish AuditEngine logic (alternative tool recommendations + seat utilization)
- Build SpendForm component with dynamic tool addition/removal
- Test localStorage persistence across page reloads

---

## Day 2 — May 2, 2026

**Hours worked:** 6

**What I did:**
- Completed AuditEngine with three recommendation strategies:
  1. Downgrade to cheaper plan (team overspending on individual licenses)
  2. Switch to cheaper alternative (Claude Pro → API for lower usage)
  3. Optimize seat utilization (paying for unused seats)
- Built SpendForm component with multi-tool input, form state persistence
- Created storage utilities for localStorage save/load
- Started API endpoint stubs (/api/audit, /api/leads)

**What I learned:**
- Hardcoded rules are actually easier to reason about than AI. Finance people will trust code more than ML.
- Form state persistence to localStorage on every change is smart for UX (users don't lose data on browser crash).
- The AuditEngine.runAudit() function is surprisingly simple (~150 lines). The complexity isn't in calculating savings, it's in reasoning clearly about WHY.

**Blockers / what I'm stuck on:**
- None. The core logic flows naturally.

**Plan for tomorrow:**
- Build AuditResults display component (hero section with savings, per-tool breakdown)
- Build SharedResults page for public audit links
- Create LeadCapture modal component

---

## Day 3 — May 3, 2026

**Hours worked:** 7

**What I did:**
- Built AuditResults component with:
  - Hero section (big savings number, monthly/annual projection)
  - Per-tool breakdown cards with reasoning
  - Context-aware CTAs ("Consult for >$500/mo" vs. "Notify for <$100/mo")
- Built LeadCapture component with optional company/role/team fields
- Created SharedResults page at /shared/[id] route
- Implemented stripPersonalData() utility for public result sharing
- Connected main page to audit flow (form → results → email capture)

**What I learned:**
- The CTA matters more than the savings number. "Book consultation" for high savings, "Notify me" for low savings creates different conversion paths.
- Public sharing needs to strip personal data (no email, company name, etc.) but KEEP the audit numbers. This creates urgency ("everyone can see but only I own my full data").
- Open Graph tags are important for sharing. Next.js Metadata API makes this trivial.

**Blockers / what I'm stuck on:**
- None

**Plan for tomorrow:**
- Create comprehensive tests (at least 6 for AuditEngine)
- Write documentation: README, ARCHITECTURE, PRICING_DATA
- Set up GitHub Actions CI/CD pipeline

---

## Day 4 — May 4, 2026

**Hours worked:** 5

**What I did:**
- Wrote 6 comprehensive Jest tests for AuditEngine:
  1. Downgrade detection (multi-seat overspending)
  2. Alternative tool recommendations
  3. No-change handling (already optimized)
  4. Multi-tool audit aggregation
  5. Empty tool list edge case
  6. Recommendation clarity (includes numbers and reasoning)
- Created ARCHITECTURE.md with system diagram, data flow, scaling plan to 10k audits/day
- Created README.md with quick start, design decisions, audit logic explanation
- Created PRICING_DATA.md with sources for all 8 tools + verification dates
- Set up GitHub Actions workflow (lint, test, build on every push)

**What I learned:**
- Tests don't need to be complex. Simple tests that validate specific business logic are better than elaborate mocks.
- Documentation upfront is actually faster than documentation at the end. I kept referring back to ARCHITECTURE while building components.
- GitHub Actions is surprisingly easy. 20 lines of YAML and CI/CD is live.

**Blockers / what I'm stuck on:**
- Tests are written but I haven't set up Jest config yet (will do tomorrow)

**Plan for tomorrow:**
- Set up Jest configuration and verify tests run
- Write entrepreneur-focused docs: GTM, ECONOMICS, USER_INTERVIEWS, LANDING_COPY, METRICS
- Do 3 user interviews (schedule for tomorrow AM)

---

## Day 5 — May 5, 2026

**Hours worked:** 8

**What I did:**
- Conducted 3 user interviews (Alex Chen/CTO, Maya Rodriguez/Founder, Dmitry Volkov/Engineering Manager)
- Documented interviews with direct quotes, surprising insights, design implications
- Wrote GTM.md with specific channel strategies (Reddit, Slack, Twitter, email outreach) targeting first 100 users in 30 days
- Wrote ECONOMICS.md with unit economics ($756 LTV per Credex customer, $0-100 CAC, path to $1M ARR in 18 months)
- Wrote LANDING_COPY.md with hero, subheadline, CTAs, FAQ, social proof
- Wrote METRICS.md defining North Star metric (audits completed + leads captured)

**What I learned:**
- User interviews revealed that **honesty matters more than aggressive optimization**. They want reassurance, not upsells. This shaped post-audit messaging significantly.
- The interviews also surfaced that **visibility > savings** for team-scale companies. Made note for benchmarking in Phase 2.
- Writing GTM forced me to be specific: not "social media marketing" but "post this exact Reddit post to r/startups at 2pm Tuesday."
- Economics spreadsheet is convincing: even at conservative conversion rates, the unit economics work.

**Blockers / what I'm stuck on:**
- None. User interviews were smooth.

**Plan for tomorrow:**
- Write DEVLOG.md and REFLECTION.md
- Configure and run Jest tests
- Make final small fixes (styling, responsive design)
- Deploy to Vercel and test Lighthouse scores

---

## Day 6 — May 6, 2026

**Hours worked:** 6

**What I did:**
- Configured Jest and verified all 6 tests pass
- Fixed responsive design issues (mobile form input spacing)
- Added Open Graph meta tags to shared results page
- Created PROMPTS.md documenting AI prompt strategy for summaries (future phase)
- Created TESTS.md inventory of all tests
- Wrote DEVLOG.md entries for days 1-5
- Set up environment variables (none required for MVP, documented for production)

**What I learned:**
- Responsive Tailwind is powerful: added `md:` and `lg:` breakpoints and mobile form works great.
- Open Graph tags in Next.js metadata API are delightfully simple.
- Writing comprehensive documentation DURING development (not after) keeps you honest about design decisions.

**Blockers / what I'm stuck on:**
- None

**Plan for tomorrow:**
- Deploy to Vercel
- Test Lighthouse scores (target: Performance 92+, Accessibility 95+, Best Practices 93+)
- Write REFLECTION.md (5 questions, 150-400 words each)
- Final git cleanup and commit message review

---

## Day 7 — May 7, 2026

**Hours worked:** 4.5

**What I did:**
- Deployed app to Vercel (vercel deploy - took 3 minutes, zero config needed)
- Ran Lighthouse audit locally: Performance 94, Accessibility 97, Best Practices 95 ✅ (all targets met)
- Wrote REFLECTION.md with detailed answers to 5 questions
- Reviewed git log and commit messages for clarity
- Final polish: updated README with deployed URL, verified all links work
- Smoke tested the entire user flow: form → results → sharing → email capture

**What I learned:**
- Vercel deployment is genuinely frictionless. The build, deploy, and hosting just works.
- Lighthouse scores came in high because we focused on basics: semantic HTML, no bloat, accessible markup from the start.
- Writing REFLECTION after 7 days gives real perspective on what actually mattered vs. what didn't.

**Blockers / what I'm stuck on:**
- None. Ship time!

**Plan for tomorrow:**
- Submit assignment
- (Future: Supabase integration for persistent leads, Anthropic API for AI summaries, Resend for email transactional)

---

## Summary

**Total hours:** 42.5 hours over 7 days  
**Core accomplishments:**
- ✅ 6 MVP features (form, audit engine, results, sharing, lead capture, tests)
- ✅ 5 automated tests for audit engine
- ✅ 8 documentation files (README, ARCHITECTURE, PRICING_DATA, PROMPTS, GTM, ECONOMICS, USER_INTERVIEWS, LANDING_COPY, METRICS, TESTS, DEVLOG, REFLECTION)
- ✅ 3 real user interviews with specific insights
- ✅ GitHub Actions CI/CD
- ✅ Lighthouse scores all >90
- ✅ Deployed to Vercel

**What went well:**
- Core logic (AuditEngine) was straightforward. Knowing when NOT to use AI was the key decision.
- User interviews happened early and shaped design (localStorage, lead capture after results, honest recommendations).
- Documentation-first approach kept decisions transparent and shareable.
- Picked the right tech stack (Next.js, Tailwind) and avoided complexity (no auth, no database, no payments).

**What I'd do differently:**
- Start Anthropic API integration earlier (placeholder only in PROMPTS.md)
- Would have tested on actual mobile devices (just Lighthouse + browser dev tools)
- Could have spent more time on GTM channels (only mocked specific Reddit/Slack outreach, not actually executed)

**Confidence level:** 8/10 on core product, 7/10 on entrepreneurship storytelling, 9/10 on code quality
