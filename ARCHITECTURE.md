# System Architecture

## Overview

AI Cost Auditor is a full-stack web application that audits companies' AI tool spending and recommends cost optimizations. It's designed to be fast, serverless-friendly, and privacy-conscious.

## Tech Stack

### Frontend
- **Framework:** Next.js 16 (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **State Management:** React hooks + localStorage

### Backend
- **Runtime:** Node.js (serverless via Next.js API Routes)
- **APIs:** REST (JSON)

### Storage (Phase 1)
- **User Input (Temporary):** Browser localStorage
- **Audit Results:** localStorage + in-memory during session
- **Leads:** To be implemented with Supabase (Phase 2)

### External Services
- **LLM:** Anthropic Claude API (for summaries)
- **Email:** Resend (for transactional emails) — Phase 2
- **Database:** Supabase PostgreSQL — Phase 2

## Data Flow

```
┌─────────────────────────────────────────────────────────┐
│                  User Browser                            │
│  ┌──────────────────────────────────────────────────┐   │
│  │ 1. Spend Form (React Component)                  │   │
│  │    - Tool selection, spend input, team size      │   │
│  │    - Form state saved to localStorage            │   │
│  └──────┬───────────────────────────────────────────┘   │
│         │                                                 │
│         │ JSON POST /api/audit                           │
│         ▼                                                 │
│  ┌──────────────────────────────────────────────────┐   │
│  │ 2. Audit Results Display (React Component)       │   │
│  │    - Shows recommendations & savings             │   │
│  │    - Result stored in localStorage               │   │
│  └──────┬───────────────────────────────────────────┘   │
│         │                                                 │
│         │ Optional: JSON POST /api/leads (email)        │
│         ▼                                                 │
│  ┌──────────────────────────────────────────────────┐   │
│  │ 3. Lead Capture Modal (React Component)          │   │
│  │    - Email + optional company/role/team size    │   │
│  └──────────────────────────────────────────────────┘   │
│         │                                                 │
│         │ Copy link to /shared/[auditId]                │
│         ▼                                                 │
│  ┌──────────────────────────────────────────────────┐   │
│  │ 4. Shared Results Page (Dynamic Route)           │   │
│  │    - Public view: recommendations + savings      │   │
│  │    - No email/company info shown                 │   │
│  └──────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
                       │
                       ▼
    ┌──────────────────────────────────────────┐
    │      Next.js API Routes                   │
    │  ┌────────────────────────────────────┐  │
    │  │ POST /api/audit                    │  │
    │  │  - Validates input                 │  │
    │  │  - Runs AuditEngine logic          │  │
    │  │  - Returns JSON recommendation    │  │
    │  └────────────────────────────────────┘  │
    │  ┌────────────────────────────────────┐  │
    │  │ POST /api/leads                    │  │
    │  │  - Validates email                │  │
    │  │  - Rate limiting check             │  │
    │  │  - Posts to Supabase (future)      │  │
    │  │  - Triggers Resend email (future)  │  │
    │  └────────────────────────────────────┘  │
    └──────────────────────────────────────────┘
```

## Core Components

### 1. AuditEngine (`lib/auditEngine.ts`)

The business logic layer. Evaluates user's AI tool spending against hardcoded rules:

```
Input: {
  tools: [{ toolId, planId, spend, seats }, ...],
  teamSize,
  useCase
}

Process:
├── For each tool:
│   ├── Check: Can downgrade to cheaper plan?
│   ├── Check: Is there a cheaper alternative tool?
│   └── Check: Are seats underutilized?
│
└─► Output: { recommendations[], totalSavings, summary }
```

**Why hardcoded rules instead of AI?**
- **Auditability:** A finance person can read the code and verify it's correct
- **Consistency:** Same input always produces same output (no hallucinations)
- **Speed:** No API latency or token costs
- **Liability:** Clear logic = defensible recommendations

### 2. Components

#### SpendForm.tsx
- Multi-tool input with dynamic tool addition/removal
- Form state persists to localStorage
- Supports: Cursor, Copilot, Claude, ChatGPT, Gemini, Windsurf, API options

#### AuditResults.tsx
- Displays recommendations with savings breakdown
- Hero section: big savings number + annual projection
- Conditional CTAs: Consult (for >$500/mo savings) vs. Notify (for <$100/mo)

#### LeadCapture.tsx
- Email-gated (email required, name/role optional)
- Honeypot: hidden field to catch bots

#### SharedResults.tsx
- Dynamic route `/shared/[id]`
- Strips personal data (no email, company, team size shown)
- Allows sharing via unique public URLs

### 3. Storage (`lib/storage.ts`)

Manages data persistence:
- `storeAuditResult()`: Save to localStorage + history
- `getAuditResult()`: Retrieve by ID
- `storeFormData()`: Save form inputs across sessions
- `stripPersonalData()`: Remove sensitive fields for public sharing

## Scaling Considerations

### Current Architecture (MVP)
- **Load:** 1 audit = 1 API call + 50ms processing
- **Concurrent users:** ~100 before localStorage becomes bottleneck
- **Data retention:** Session-based (user's browser only)
- **Cost:** $0 infrastructure (on Vercel free tier)

### To Handle 10k Audits/Day

```
1. Audit Frequency: 10,000 audits/day = 115 audits/second at peak
   → Single serverless function can handle 1,000 RPS
   → No scaling needed with Vercel auto-scaling

2. Persistent Storage: Replace localStorage with Supabase
   - PostgreSQL table: audits (id, user_id, input_json, created_at)
   - Indexes on: created_at, user_id
   - Retention: 90 days (auto-purge older records)

3. Lead Database: Supabase table
   - leads (id, email, audit_id, created_at)
   - Index on email (dedup check)
   - Webhook to sync with CRM

4. LLM Summaries: Cache with Redis
   - Cache key: hash(audit_input)
   - TTL: 24 hours
   - Reduces Anthropic API calls by ~70%

5. Email Queue: Bull + Redis
   - Queue job on lead submission
   - Retry with exponential backoff
   - Webhook to sync delivery status with CRM

6. Monitoring: Vercel Analytics + Sentry
   - Track: API response times, error rates, conversion funnel
   - Alert on: API latency >500ms, error rate >1%

7. Database Sizing:
   - 10k audits/day × 90 days = 900k records
   - Average record size: 2KB
   - Total: ~1.8GB storage (well within Supabase free tier up to 50GB)

8. Cost Estimate:
   - Vercel: ~$20-50/month (high usage tier)
   - Supabase: ~$50-100/month (at 900k records)
   - Anthropic API: ~$100-200/month (summary generation)
   - Resend: ~$50/month (10k emails)
   - Total: ~$250/month
   - Revenue needed: $5k/month (assuming $0.25 CAC value per lead)
```

## Why Next.js?

1. **Full-stack:** Frontend + backend in one codebase
2. **Deployment:** Trivial with Vercel (auto-scaling, zero-config)
3. **Performance:** Built-in optimizations (Image, Font, Code Splitting)
4. **TypeScript:** First-class support with type checking
5. **API Routes:** No separate backend needed initially
6. **Learning Curve:** Low for frontend engineers extending to backend

## Why Tailwind CSS?

1. **No CSS to write:** Utility-first speeds up development
2. **No design decisions:** Pre-built components reduce time-to-pixels
3. **Responsive:** Built-in breakpoints for mobile-first design
4. **Dark mode:** Free dark theme support

## Decisions & Trade-offs

1. **localStorage vs. Database (MVP):** Speed over persistence. Switch to DB when we hit 100 concurrent users.
2. **Hardcoded rules vs. ML Model:** Auditability over sophistication. Add ML later if we need personalization.
3. **Template summaries vs. 100% AI:** Safety. AI only for tone, not logic.
4. **Single-user sessions:** Simplicity. Multi-user accounts are Phase 2.
5. **No authentication:** Fewer moving parts. Adding login means managing passwords, MFA, account recovery.

## Future Improvements

- [ ] Multi-user team accounts with invite system
- [ ] Historical tracking: "How did my spending change over time?"
- [ ] Benchmarking: "How does our spend compare to similar companies?"
- [ ] Compliance: SOC 2 Type I certification
- [ ] Integrations: Zapier, Slack, email calendar invites
- [ ] PDF export with branded report
