# Acceptance Criteria Builder
## Framework for Creating Clear, Testable Requirements

---

## Purpose
This tool helps you transform vague requirements into specific, measurable acceptance criteria that AI coding agents can understand and verify. Use it before every feature implementation to ensure alignment and prevent rework.

---

## Section 1: Requirement Analysis

### 1.1 Original Requirement Statement

**Requirement:**
[Paste the original requirement or user story]

**Source:**
- [ ] User Story
- [ ] Bug Fix
- [ ] Enhancement
- [ ] Technical Debt
- [ ] Compliance Requirement

**Business Goal:**
[What business outcome does this requirement support?]

---

## Section 2: Criteria Framework

### 2.1 The SMART Criteria Method

Transform requirements using the SMART framework:

| Letter | Principle | Question to Answer |
|--------|-----------|--------------------|
| S | Specific | What exactly needs to happen? |
| M | Measurable | How will we know it succeeded? |
| A | Achievable | Is this technically feasible? |
| R | Relevant | Does this align with goals? |
| T | Time-bound | When must it be complete? |

### 2.2 Acceptance Criteria Templates

**Template A: Functional Criteria**
```
Given [precondition or context]
When [user action or system event]
Then [observable outcome that can be verified]
```

**Template B: Performance Criteria**
```
The [component or feature] shall [action]
within [specific measurable threshold]
measured by [measurement method]
```

**Template C: Error Handling Criteria**
```
When [error condition] occurs
Then [system response] within [timeframe]
And [data integrity maintained/confirmation shown]
```

---

## Section 3: Building Criteria

### 3.1 Functional Acceptance Criteria

**Criteria 1:**
- **Statement:** [Clear description of expected behavior]
- **Test Method:** [How to verify this criteria]
- **Pass Condition:** [What constitutes success]

**Criteria 2:**
- **Statement:** [Clear description of expected behavior]
- **Test Method:** [How to verify this criteria]
- **Pass Condition:** [What constitutes success]

**Criteria 3:**
- **Statement:** [Clear description of expected behavior]
- **Test Method:** [How to verify this criteria]
- **Pass Condition:** [What constitutes success]

### 3.2 Non-Functional Acceptance Criteria

**Performance Criteria:**

| Metric | Target | Measurement | Status |
|--------|--------|-------------|--------|
| Response time | < [X]ms | P95 latency | [ ] |
| Throughput | [X] req/sec | Load test | [ ] |
| Memory usage | < [X]MB | Profiling | [ ] |
| Load time | < [X]s | Lighthouse | [ ] |

**Accessibility Criteria:**

| Requirement | Standard | Verification | Status |
|-------------|----------|--------------|--------|
| Color contrast | 4.5:1 minimum | WCAG 2.1 AA | [ ] |
| Keyboard navigation | All functions | Manual test | [ ] |
| Screen reader | ARIA labels | NVDA/VoiceOver | [ ] |

**Security Criteria:**

| Requirement | Verification | Status |
|-------------|--------------|--------|
| Input validation | All inputs sanitized | [ ] |
| Authentication | Protected endpoints require auth | [ ] |
| Data encryption | HTTPS only, secrets encrypted | [ ] |

---

## Section 4: Edge Case Criteria

### 4.1 Boundary Conditions

**Large Input:**
```
Criteria: System shall handle [X] items without degradation
Test: Load test with [X + 10] items
Pass: Response time < [threshold], no crashes
```

**Small Input:**
```
Criteria: System shall handle empty/minimal input
Test: Submit with 0, 1, and minimum valid values
Pass: Appropriate handling, no errors
```

**Rapid Input:**
```
Criteria: System shall handle rapid successive inputs
Test: Submit [X] actions within [Y] seconds
Pass: All actions processed, no race conditions
```

### 4.2 Error Scenarios

| Scenario | Expected Behavior | Test Method | Status |
|----------|------------------|-------------|--------|
| Network timeout | Retry or show error | Disconnect network | [ ] |
| Invalid data | Show validation error | Submit malformed data | [ ] |
| Server error | Log error, show message | Trigger 500 error | [ ] |
| Session timeout | Redirect to login | Wait for timeout | [ ] |

---

## Section 5: Visual Checkpoints

### 5.1 UI-Specific Criteria

**Layout Criteria:**

| Checkpoint | Expected | Verified | Status |
|------------|----------|----------|--------|
| Desktop width | 1024px+ | [Screenshot] | [ ] |
| Tablet width | 768px-1023px | [Screenshot] | [ ] |
| Mobile width | <768px | [Screenshot] | [ ] |
| Component centering | Centered, no overflow | [Screenshot] | [ ] |

**Component States:**

| State | Visual | Interaction | Status |
|-------|--------|-------------|--------|
| Default | [Description] | [ ] | [ ] |
| Hover | [Description] | [ ] | [ ] |
| Active | [Description] | [ ] | [ ] |
| Disabled | [Description] | [ ] | [ ] |
| Loading | [Description] | [ ] | [ ] |
| Error | [Description] | [ ] | [ ] |

### 5.2 Animation Criteria

| Animation | Duration | Easing | Trigger | Status |
|-----------|----------|--------|---------|--------|
| Fade in | [X]ms | ease-out | On appear | [ ] |
| Button press | [X]ms | ease-in-out | On click | [ ] |
| Modal open | [X]ms | ease-out | On trigger | [ ] |
| Page transition | [X]ms | ease-in-out | On navigation | [ ] |

---

## Section 6: Integration Criteria

### 6.1 API Contract Verification

**Request Verification:**

| Field | Type | Required | Validation | Status |
|-------|------|----------|------------|--------|
| [field] | [type] | [Yes/No] | [rule] | [ ] |

**Response Verification:**

| Scenario | Expected Status | Expected Body | Status |
|----------|-----------------|---------------|--------|
| Success | 200 | [schema] | [ ] |
| Validation error | 400 | [error schema] | [ ] |
| Not found | 404 | [error schema] | [ ] |
| Server error | 500 | [error schema] | [ ] |

### 6.2 Data Flow Criteria

```
Input: [Data source]
    → Processing: [What happens]
    → Output: [Expected result]
    → Verification: [How to check]

Validation:
- [ ] Data transforms correctly
- [ ] No data loss during processing
- [ ] Timestamps/IDs generated properly
- [ ] Database records created/updated
```

---

## Section 7: Definition of Done Checklist

### 7.1 Code Completion

- [ ] All functional criteria met
- [ ] All error handling criteria met
- [ ] All performance criteria met
- [ ] Code follows style guidelines
- [ ] No linting errors
- [ ] No console warnings

### 7.2 Testing Completion

- [ ] Unit tests written for new logic
- [ ] Integration tests passing
- [ ] Manual testing completed
- [ ] Edge cases tested
- [ ] Cross-browser testing done

### 7.3 Documentation Completion

- [ ] Code commented where complex
- [ ] README updated if needed
- [ ] API documentation updated
- [ ] Migration scripts included

### 7.4 Review Completion

- [ ] Self-review completed
- [ ] Peer review approved
- [ ] Product Owner sign-off received
- [ ] No outstanding issues

---

## Section 8: Criteria Document Template

### Quick Fill Template

```
## Feature: [Feature Name]

### User Story
As a [user type], I want to [action], so that [benefit].

### Acceptance Criteria

#### Must Have
- [ ] AC-1: [Specific, testable statement]
- [ ] AC-2: [Specific, testable statement]
- [ ] AC-3: [Specific, testable statement]

#### Should Have
- [ ] AC-4: [Performance or quality criteria]

#### Nice to Have
- [ ] AC-5: [Polish or enhancement criteria]

### Visual Checkpoints
1. [Description with screenshot reference]
2. [Description with screenshot reference]

### Out of Scope
- [ ] Item explicitly not included
- [ ] Item explicitly not included

### Sign-Off
| Role | Name | Date | Signature |
|------|------|------|-----------|
| Developer | | | |
| QA | | | |
| Product Owner | | | |
```

---

## Section 9: Common Pitfalls to Avoid

### Pitfall 1: Vague Criteria
**Bad:** "The button should look good"
**Good:** "The button background color matches #3B82F6, with 8px border-radius, and 16px horizontal padding"

### Pitfall 2: Unmeasurable Criteria
**Bad:** "The system should be fast"
**Good:** "The API response time must be under 200ms at P95 load"

### Pitfall 3: Incomplete Criteria
**Bad:** "Users can log in"
**Good:** "Users can log in with email/password, receiving a JWT valid for 24 hours, and being redirected to the dashboard on success"

### Pitfall 4: Implementation vs Outcome
**Bad:** "The code must use React hooks"
**Good:** "The component must update within 100ms of user interaction"

### Pitfall 5: Missing Error Criteria
**Bad:** "The form validates input"
**Good:** "The form shows an inline error message below the field within 200ms of invalid submission, with ARIA label 'error'"

---

## Appendix: Example Criteria

### Example: Login Feature

**Criteria Set:**
```
AC-1: Given an unregistered email, when user submits login form, then system displays "Invalid credentials" message within 200ms

AC-2: Given a registered email with wrong password, when user submits login form, then system displays "Invalid credentials" message within 200ms (prevents email enumeration)

AC-3: Given valid credentials, when user submits login form, then system redirects to /dashboard within 500ms and stores JWT in httpOnly cookie

AC-4: Given valid credentials, when user submits login form, then system shows loading spinner and disables submit button during request

AC-5: The login page must score 90+ on Lighthouse accessibility audit
```

---

**Template Version:** 1.0
**Last Updated:** [Date]
**Author:** [Name]