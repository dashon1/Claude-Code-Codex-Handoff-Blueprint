# User Onboarding Flow Task

**Task Type:** UX/Feature  
**Priority:** High  
**Estimated Time:** [X] hours

---

## Task Summary
[One sentence description of the onboarding flow]

## Onboarding Steps

### Step 1: [Name]
**Purpose:**
[What this step accomplishes]

**Fields:**
- [ ] [Field 1]
- [ ] [Field 2]

**Validation:**
- [ ] [Validation rule]

### Step 2: [Name]
**Purpose:**
[What this step accomplishes]

**Fields:**
- [ ] [Field 1]
- [ ] [Field 2]

### Step 3: [Name]
**Purpose:**
[What this step accomplishes]

**Fields:**
- [ ] [Field 1]
- [ ] [Field 2]

## User Experience

### Progress Indicator
- [ ] Step counter: "Step X of Y"
- [ ] Progress bar
- [ ] Back navigation allowed
- [ ] Save progress for later

### Validation
- [ ] Validate current step before proceeding
- [ ] Inline error messages
- [ ] Prevent proceeding with errors

### Completion
- [ ] Welcome message
- [ ] Show next recommended action
- [ ] Track completion in analytics

## Analytics Events

| Event | Trigger | Properties |
|-------|---------|------------|
| onboarding_started | Step 1 loaded | [props] |
| onboarding_step_completed | Step completed | step, time_spent |
| onboarding_abandoned | User left flow | step, time_spent |
| onboarding_completed | All steps done | time_spent |

## Edge Cases

| Scenario | Handling |
|----------|----------|
| User closes browser mid-flow | Save progress, resume later |
| Session expires | Preserve data, re-authenticate |
| Already completed onboarding | Skip to dashboard |
| Invalid invite code | Show error, allow retry |

---

**Created:** [Date]
**Task ID:** [TASK-ONBOARD-XXXX]