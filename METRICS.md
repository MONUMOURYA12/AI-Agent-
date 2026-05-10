# Metrics & Success Framework

## North Star Metric

**Audits Completed Per Month → Credex Leads Captured**

Why this is the North Star:
- **Audits completed** measures product-market fit (are people using it?)
- **Leads captured** measures commercial viability (are they willing to engage?)
- Together, they form the funnel: Tool awareness → Audit → Email capture → Credex engagement

This is not vanity. It directly ties to Credex's revenue (leads → conversions → consulting fees).

---

## Key Metrics Dashboard

### Primary Funnel

| Metric | Week 1 Target | Month 1 Target | Month 3 Target |
|--------|---------------|----------------|----------------|
| **Audits Completed** | 20-30 | 100-150 | 300-500 |
| **Leads Captured** | 4-6 | 20-30 | 60-100 |
| **Capture Rate** | 20-25% | 20-25% | 20-25% |

### Secondary Metrics (Input Drivers)

| Metric | Target | Notes |
|--------|--------|-------|
| **Bounce Rate (landing)** | <40% | People should make it past the headline |
| **Form Completion Rate** | >70% | Tool form shouldn't be friction |
| **Share Rate** | >10% | Shared results → word-of-mouth growth |
| **Return Visitors** | >5% | People come back to compare new tools |
| **Email Opt-in Rate** | 20-25% | Post-audit email capture |

### Quality Metrics

| Metric | Target | Notes |
|--------|--------|-------|
| **Avg Savings Found** | $1,200-1,500/year | High savings = valuable for Credex |
| **% Audits >$500/mo Savings** | 20-30% | "Consult with Credex" trigger |
| **% Audits Labeled "Optimized"** | 10-20% | Honesty check |
| **avg Form Filling Time** | <3 minutes | Friction indicator |

### Credex Conversion Metrics

| Metric | Assumption | Impact |
|--------|-----------|--------|
| **Lead → Credex Consultation** | 50% | Of email-captured leads book a call |
| **Consultation → Customer** | 75% | Of calls close as consulting engagement |
| **Customer Annual Value** | $720-1,200 | Blended LTV |

---

## What's Instrumented First (MVP Phase)

### Phase 1: Core Funnel (Day 1)
```javascript
// Page load
analytics.pageview({ page: 'home' })

// Form interactions
analytics.event('form_add_tool', { tool: 'cursor' })
analytics.event('form_remove_tool', { tool: 'copilot' })
analytics.event('form_submit', { num_tools: 3, team_size: 5 })

// Results page
analytics.event('audit_complete', { 
  monthly_savings: 450, 
  num_recommendations: 2,
  num_high_savings: 1
})

// Sharing
analytics.event('share_click', { audit_id: '...' })

// Email capture
analytics.event('email_submit', { 
  email_captured: true,
  company_name: boolean,
  team_size: number
})

// Tracking shared results views
analytics.pageview({ page: 'shared_result', audit_id: '...' })
```

### Phase 2: Behavior Tracking (Week 2)
- Time spent on form
- Tool selection distribution (which tools are most common?)
- Average team size
- Common use cases
- Popular shared results (which audits get shared most?)

### Phase 3: Attribution (Week 4)
- UTM tracking (where are audits coming from? Twitter, Reddit, referral, organic?)
- Device type (mobile vs. desktop completion rates)
- Browser/OS breakdown

---

## Trigger Metrics (When to Pivot or Double Down)

### Red Flags 🚩

| Metric | Red Flag Value | Action |
|--------|---|---|
| **Weekly Audits** | <10 audits/week by day 7 | Messaging is wrong. A/B test landing page. |
| **Email Capture Rate** | <10% | CTA is not compelling. Rework post-audit messaging. |
| **Bounce Rate** | >50% | Landing page copy is confusing. Test simpler headline. |
| **Form Abandonment** | >40% | Form is too long. Reduce to 3 fields, rest optional. |
| **Share Rate** | <5% | Results aren't shareable. Add simple copy-link button. |

### Green Lights 🟢

| Metric | Green Light Value | Action |
|---|---|---|
| **Weekly Audits** | >50 audits/week by day 7 | Strong product-market fit. Scale ads. |
| **Email Capture Rate** | >25% | CTAs are working. Keep messaging as-is. |
| **Share Rate** | >15% | Results are naturally viral. Amplify. |
| **Return Visitors** | >10% | Repeat usage. Consider features for tracking changes. |

---

## Weekly Reporting (For Credex)

**Report Template:**

```markdown
## Week 3 Metrics Report

### Funnel
- Audits completed: 287 (↑ from 241 week 2)
- Leads captured: 58 (↑ from 45 week 2)
- Email capture rate: 20.2%
- Share rate: 12%

### Traffic
- Visitors: 1,420
- Bounce rate: 38% (↓ from 42%)
- Avg session duration: 4:12

### Quality
- Avg savings found: $1,480/year
- Audits with >$500/mo savings: 23%
- Audits marked "optimized": 15%

### Insights
- Reddit post got 200 organic shares (highest channel)
- Mobile completion rate is 18% (vs. 28% desktop) → need mobile optimization
- Tool distribution: 40% using Claude, 25% Copilot, 20% Cursor

### Action Items
- [ ] Mobile form optimization (increase completion rate 18% → 25%)
- [ ] Test new CTA copy for leads <$100 savings
- [ ] Analyze which recommendations drive highest conversion rates
```

---

## North Star in Context

### How We Know We're Winning

**Month 1:**
- North Star: 100-150 audits completed, 20-30 leads captured
- This signals: Product works, messaging resonates, some word-of-mouth

**Month 3:**
- North Star: 300-500 audits/month, 60-100 leads/month
- This signals: Organic growth + some virality, Credex can close leads
- Revenue projection: 20-30 Credex customers × $720/year = ~$15-22k/year from leads alone

**Month 6:**
- North Star: 800-1,200 audits/month, 160-250 leads/month
- This signals: Ready to scale (add paid ads, partnerships)
- Revenue projection: 60-100 Credex customers = ~$43-72k/year

**Month 12:**
- North Star: 2,000+ audits/month, 400+ leads/month
- This signals: Sustainable business, potential to become standalone SaaS
- Revenue projection: 200+ Credex customers = ~$144k+/year

---

## Why This Metric (Not DAU, Not Page Views)

❌ **DAU (Daily Active Users)** — Wrong metric. People use this once per quarter.  
❌ **Page Views** — Vanity metric. Could have 10k page views and zero value.  
✅ **Audits Completed + Leads Captured** — Outcome metric. Directly tied to Credex revenue.

---

## Instrumentation Tools

**MVP (Month 1):**
- Google Analytics 4 (free, easy)
- Vercel Analytics (built-in, no config)
- Manual Slack notifications on key milestones

**Scaling (Month 2+):**
- Segment (data warehouse integration)
- Mixpanel (cohort analysis)
- Supabase built-in analytics (for lead data)

**Do NOT use:**
- Fancy BI tools (overkill at this stage)
- Homegrown analytics (maintenance burden)
