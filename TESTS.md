# Automated Tests

All tests use Jest and React Testing Library. Run with `npm test`.

## Test Inventory

### 1. Audit Engine Tests (`__tests__/auditEngine.test.ts`)

**File:** `__tests__/auditEngine.test.ts`
**Command:** `npm test -- auditEngine.test.ts`
**Coverage:** Core business logic for AI tool cost optimization

#### Test Cases:

1. **test_downgrade_overspending_on_individual_plans**
   - Input: 3 people paying $10/user/mo for GitHub Copilot Individual
   - Expected: Recommend downgrade to Business plan, calculate savings
   - Validates: Multi-seat overspending detection

2. **test_recommend_cheaper_alternative_tool**
   - Input: Single user paying $10/mo for Copilot
   - Expected: Suggest cheaper alternatives, calculate potential savings
   - Validates: Tool comparison logic

3. **test_no_changes_when_already_optimal**
   - Input: Single user on Cursor Pro ($20/mo)
   - Expected: No-change recommendation, $0 savings
   - Validates: Don't over-recommend

4. **test_multi_tool_audit_calculations**
   - Input: Mix of Copilot + ChatGPT with various plans
   - Expected: Total savings = sum of individual tool savings
   - Validates: Multi-tool aggregation accuracy

5. **test_empty_tool_list**
   - Input: Zero tools
   - Expected: Empty recommendations, no errors
   - Validates: Graceful edge case handling

6. **test_recommendation_reasons_contain_numbers**
   - Input: Any audit
   - Expected: Each recommendation includes $$$ and numbers
   - Validates: Finance-friendly output clarity

---

## Future Test Coverage

### Phase 2 Tests (Backend Integration)
- [ ] Supabase lead storage (`__tests__/api/leads.test.ts`)
- [ ] Email sending via Resend (`__tests__/email.test.ts`)
- [ ] Rate limiting middleware (`__tests__/rateLimit.test.ts`)
- [ ] Honeypot form validation (`__tests__/honeypot.test.ts`)

### Phase 3 Tests (UI/E2E)
- [ ] SpendForm input validation (`__tests__/components/SpendForm.test.tsx`)
- [ ] Shareable URL generation (`__tests__/sharedResults.test.ts`)
- [ ] Lighthouse performance scores (`__tests__/lighthouse.test.ts`)

---

## Running Tests

### All tests:
```bash
npm test
```

### Watch mode (re-run on file changes):
```bash
npm test -- --watch
```

### Specific test file:
```bash
npm test -- auditEngine
```

### With coverage report:
```bash
npm test -- --coverage
```

---

## Test Philosophy

1. **Focus on business logic, not UI** — Test the audit engine thoroughly. UI tests are fragile.
2. **Test edge cases** — Empty lists, zero savings, invalid inputs.
3. **Validate output format** — Ensure recommendations include reasoning and numbers.
4. **Don't test libraries** — We trust Next.js and React work. Test our code.
5. **Keep tests simple** — Read each test in 10 seconds, understand what it validates.

---

## CI/CD

Tests run automatically on every push via `.github/workflows/ci.yml`:

```yaml
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: 18
      - run: npm ci
      - run: npm test
      - run: npm run lint
```

Green checkmark on GitHub means:
- ✅ Tests passed
- ✅ No lint errors
- ✅ Code compiles
