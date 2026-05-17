# Bug Fix Task

**Task Type:** Bug Resolution  
**Priority:** [Critical/High/Medium]  
**Bug ID:** [BUG-XXXX]  
**Estimated Time:** [X] hours

---

## Bug Summary
[One sentence description of the bug]

## Bug Report Reference
**Reported By:** [Name]  
**Date Reported:** [YYYY-MM-DD]  
**Environment:** [Browser, OS, App Version]

## Steps to Reproduce

1. Navigate to [URL or location]
2. [Action 1]
3. [Action 2]
4. [Action 3]
5. **Expected:** [What should happen]
6. **Actual:** [What happens instead]

## Root Cause Analysis

**Likely Cause:**
[Initial hypothesis based on investigation]

**Evidence:**
- [Evidence point 1]
- [Evidence point 2]

**Affected Code:**
- File: `src/[path]/[file].ts`
- Line: [number]
- Function: [function name]

## Fix Implementation

### Solution
[Description of how to fix the bug]

### Files to Modify
| File | Change | Description |
|------|--------|-------------|
| `src/[path]/[file].ts` | Modify | [What to change] |

### Code Changes
```typescript
// BEFORE
[original code]

// AFTER
[fixed code]
```

### Alternative Approaches Considered
| Approach | Pros | Cons | Why Rejected |
|----------|------|------|--------------|
| [Approach 1] | [Pros] | [Cons] | [Reason] |

## Testing

### Verification Steps
1. Navigate to [location]
2. Perform [action]
3. Verify [fixed behavior]

### Regression Testing
- [ ] [Feature A] still works correctly
- [ ] [Feature B] still works correctly
- [ ] No side effects introduced

### Test Cases to Add
| Test Case | Description | Expected Result |
|-----------|-------------|------------------|
| TC-BUG-[XXXX]-01 | [Test scenario] | [Expected outcome] |

## Deployment Notes

**Environment:** [Development/Staging/Production]  
**Rollback Plan:** [How to undo if needed]  
**Related Services:** [Any affected services]

---

**Created:** [Date]
**Fixed By:** [Name]