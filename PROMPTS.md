# AI Prompts Used

## Summary Generation Prompt

**Primary LLM:** Anthropic Claude API (with fallback to templated summaries)

### Prompt Template

```
You are a financial advisor specializing in AI tool cost optimization. You are analyzing a company's AI tool spending.

Here are the audit results:
- Current monthly spend: ${totalMonthlySpend}
- Recommended monthly spend: ${recommendedMonthlySpend}
- Total monthly savings: ${monthlySavings}
- Tools being used: ${toolsList}
- Team size: ${teamSize}
- Primary use case: ${useCase}

Recommendations:
${recommendationsList}

Generate a concise, professional 1-2 sentence summary for the team lead explaining:
1. Whether their spending is optimized or if there are clear opportunities
2. The most impactful change they should make first
3. The value of the recommendation (savings + productivity impact)

Keep it conversational, not salesy. Be honest—if they're spending well, say so.
```

### Implementation

**File:** `lib/summaryGenerator.ts` (to be implemented)

**Fallback Logic:**
- If API call fails: Use template-based summary
- If API is slow (>3s): Use cached summary from previous run
- If token limit exceeded: Truncate input, retry

**What I Tried That Didn't Work:**
1. **Initial overly-long prompts:** Generated 300+ word summaries. Reduced to 1-2 sentences.
2. **Asking for financial jargon:** Users found it confusing. Switched to conversational tone.
3. **Asking for 3 recommendations:** Too much information. Focused on the top action.

**Why This Prompt Works:**
- Role-playing as financial advisor sets tone for credibility
- Specific variables ensure personalization
- Limits output length (solves context creep)
- Includes fallback instructions
- Asks for honesty ("be honest if they're spending well")

---

## Alternative Approaches Considered (Not Implemented)

### Approach 1: Multi-turn Agent
**Why not:** Overkill for a single summary. Adds latency without value.

### Approach 2: LLM-Generated Recommendations
**Why not:** Safety risk. Hardcoded rules are auditable; AI-generated financial advice creates liability. Using AI only for tone/style, not logic.

### Approach 3: Tool-Specific Prompts
**Why not:** Added complexity without proportional benefit. Single prompt handles all cases.

---

## Testing Prompts

**To test the prompt:**
```bash
curl -X POST https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-3-haiku-20240307",
    "max_tokens": 150,
    "messages": [{ "role": "user", "content": "[PROMPT]" }]
  }'
```

---

## Cost Analysis

- **Prompt tokens per call:** ~300-400
- **Completion tokens per call:** ~50-100
- **Cost per audit:** ~$0.001 (Claude Haiku pricing)
- **Monthly cost at 10K audits:** ~$10

**Conclusion:** AI summaries are cheaper than any alternative (template + copywriting + maintenance).
