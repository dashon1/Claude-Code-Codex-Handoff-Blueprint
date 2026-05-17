# Bug Report Template
## Comprehensive Format for AI Agent Issue Reporting

---

## Bug Identification

**Bug ID:**
[BUG-XXXX] (e.g., BUG-0156)

**Date Reported:**
[YYYY-MM-DD]

**Reported By:**
[Name]

**Severity:**
- [ ] Critical - System down, data loss, security breach
- [ ] High - Major feature broken, no workaround
- [ ] Medium - Feature partially working, workaround exists
- [ ] Low - Minor issue, cosmetic, low impact

**Priority:**
- [ ] P0 - Must fix before release
- [ ] P1 - Should fix in current sprint
- [ ] P2 - Fix when time permits
- [ ] P3 - Backlog for future consideration

---

## 1. Summary

**One-Line Summary:**
[Brief description - what happens and where]

**Detailed Description:**
[Comprehensive description of the bug, including background context]

---

## 2. Environment

**Environment Details:**
| Item | Value |
|------|-------|
| Operating System | [e.g., macOS Sonoma 14.2] |
| Browser | [e.g., Chrome 120.0] |
| App Version | [e.g., 2.3.1] |
| Build Number | [e.g., 20240115] |

**Browser Console:**
- [ ] Console errors present
- [ ] No console errors

**Network:**
- [ ] WiFi / [ ] Ethernet / [ ] Mobile Data
- Latency: [X]ms to [endpoint]

---

## 3. Steps to Reproduce

**Prerequisites:**
- User must be logged in: [Yes/No]
- Feature flag enabled: [Yes/No]
- Specific data/state required: [Description]

**Reproduction Steps:**

1. Navigate to [URL or location]
2. Click on [button/element]
3. Enter [data] in [field]
4. Select [option] from [dropdown]
5. Click [action button]
6. Observe: [What happens vs expected]

**Expected Behavior:**
[What should happen according to design/requirements]

**Actual Behavior:**
[What actually happens - the bug]

---

## 4. Visual Evidence

**Screenshots:**
```
[Attach screenshot 1: Overview of the bug]
[Attach screenshot 2: Close-up of error area]
[Attach screenshot 3: Browser console if relevant]
```

**Screen Recording:**
```
[Link to screen recording if available]
Duration: [X] seconds
Shows: [What the recording demonstrates]
```

**Console Output:**
```
[Copy relevant console errors or logs]
[Include timestamps for each entry]
[Include request/response payloads if API related]
```

---

## 5. Impact Analysis

**Affected Users:**
- Percentage of users impacted: [X]%
- Total affected users: [Number]
- User segment affected: [e.g., all users, premium users, etc.]

**Business Impact:**
- Revenue impact: [Yes/No, description]
- Customer support tickets: [Number] related tickets
- Churn risk: [Low/Medium/High]

**Workaround:**
| Workaround | Steps | Effectiveness |
|------------|-------|---------------|
| [Workaround 1] | [How to implement] | [Full/Partial/None] |

---

## 6. Technical Details

**Affected Component:**
- Frontend Component: [Component name and file path]
- Backend Service: [Service name and endpoint]
- Database: [Table/collection affected]

**Error Analysis:**
```
Error Type: [e.g., TypeError, NullReference, Timeout]
Error Message: [Exact error message]
Stack Trace:
[Full stack trace or relevant portion]

Line: [X], Column: [Y]
Function: [function-name]
File: [file-path]
```

**API Request (if applicable):**
```
Method: [GET/POST/PUT/DELETE]
URL: [Full URL with parameters]
Headers:
{
  "Content-Type": "application/json",
  "Authorization": "Bearer [token]"
}

Request Body:
{
  [key]: "[value]"
}

Response Status: [HTTP status code]
Response Headers:
{
  [header]: "[value]"
}

Response Body:
{
  [response data or error]
}
```

**Database Query:**
```sql
-- Query that triggered the issue
SELECT [columns]
FROM [table]
WHERE [conditions];
```

---

## 7. Root Cause Hypothesis

**Likely Cause:**
[Initial analysis of why this bug occurs]

**Evidence Supporting Hypothesis:**
- [Evidence point 1]
- [Evidence point 2]
- [Evidence point 3]

**Counter-Evidence (Why it might not be this):**
- [Point 1]
- [Point 2]

---

## 8. Suggested Fix

**Proposed Solution:**
[Description of how to fix this bug]

**Implementation Approach:**
1. [Step 1 of fix]
2. [Step 2 of fix]
3. [Step 3 of fix]

**Files to Modify:**
| File | Change Type | Description |
|------|-------------|-------------|
| [file-path] | [Add/Modify/Delete] | [What changes] |
| [file-path] | [Add/Modify/Delete] | [What changes] |

**Alternative Approaches Considered:**
| Approach | Pros | Cons | Why Rejected |
|----------|------|------|--------------|
| [Alternative 1] | [Pros] | [Cons] | [Reason] |

---

## 9. Testing Strategy

**Test Cases to Add:**
| Test ID | Description | Expected Result |
|---------|-------------|------------------|
| TC-001 | [Test scenario] | [Expected outcome] |
| TC-002 | [Test scenario] | [Expected outcome] |

**Regression Testing:**
- [ ] Test [feature A] - still works after fix
- [ ] Test [feature B] - still works after fix
- [ ] Test [integration C] - still works after fix

---

## 10. Related Issues

**Duplicate Issues:**
- [BUG-XXXX] - [Title] - [Same/Different cause]
- [BUG-XXXX] - [Title] - [Same/Different cause]

**Blocked By:**
- [Any pre-requisite fix or decision]

**Blocks:**
- [Any feature that cannot be released due to this bug]

---

## 11. Fix Verification

**Fixed In Version:**
[Version number where fix was applied]

**Verified By:**
[Name] on [Date]

**Verification Steps:**
1. [Step to verify fix]
2. [Step to verify fix]
3. [Step to verify fix]

**Fix Confirmation:**
- [ ] Issue no longer reproduces
- [ ] No side effects introduced
- [ ] Performance maintained
- [ ] All test cases passing

---

**Template Version:** 1.0
**Last Updated:** [Date]
**Author:** [Name]