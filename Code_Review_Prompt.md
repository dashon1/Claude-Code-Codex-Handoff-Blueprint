# Code Review Prompt
## Framework for AI Agent Code Evaluation and Quality Assurance

---

## Purpose
This prompt enables AI coding agents to perform thorough code reviews that catch issues, enforce standards, and provide actionable feedback. Use it before merging any code changes or during regular quality audits.

---

## Section 1: Review Scope

### 1.1 Pull Request Information

**PR Title:**
[Insert PR title]

**PR Description:**
[Insert PR description or link]

**Branch:**
- Source: [branch-name]
- Target: [branch-name]

**Files Changed:**
| Category | Files | Lines Changed |
|----------|-------|---------------|
| Added | [count] | [+X] |
| Modified | [count] | [±X] |
| Deleted | [count] | [-X] |

**Review Type:**
- [ ] Pre-merge review
- [ ] Post-commit review
- [ ] Security audit
- [ ] Performance review
- [ ] General quality review

### 1.2 Context Assessment

**What Changed:**
[Brief summary of the primary changes in this PR]

**Why It Changed:**
[Link to issue, ticket, or justification for the change]

**Risk Level:**
- [ ] Low - Minor changes, isolated impact
- [ ] Medium - Feature changes, moderate impact
- [ ] High - Architecture changes, critical impact
- [ ] Critical - Security, infrastructure, data migration

---

## Section 2: Code Quality Review

### 2.1 Design and Architecture

**Architecture Alignment:**
- [ ] Changes follow established architecture
- [ ] No anti-patterns introduced
- [ ] Modularity maintained
- [ ] Separation of concerns respected

**Design Principles:**
| Principle | Status | Evidence |
|-----------|--------|----------|
| DRY (Don't Repeat Yourself) | [Pass/Fail] | [Example from code] |
| Single Responsibility | [Pass/Fail] | [Example from code] |
| Open/Closed Principle | [Pass/Fail] | [Example from code] |
| Dependency Injection | [Pass/Fail] | [Example from code] |

**Architecture Issues:**
| Issue | File | Line | Severity | Recommendation |
|-------|------|------|----------|----------------|
| [Issue 1] | [path] | [n] | [High] | [Recommendation] |

### 2.2 Code Standards Compliance

**Style Guide Adherence:**
- [ ] Naming conventions followed
- [ ] Formatting consistent (whitespace, brackets)
- [ ] Comment style appropriate
- [ ] Documentation present where needed

**Language Best Practices:**
- [ ] Proper error handling
- [ ] Appropriate use of language features
- [ ] No deprecated APIs used
- [ ] Type safety maintained (if applicable)

**Violations Found:**

| File | Line | Issue | Severity | Suggested Fix |
|------|------|-------|----------|---------------|
| [path] | [n] | [Issue description] | [High/Medium/Low] | [Fix suggestion] |
| [path] | [n] | [Issue description] | [High/Medium/Low] | [Fix suggestion] |

---

## Section 3: Functionality Review

### 3.1 Logic Verification

**Implementation Correctness:**
- [ ] Code implements described functionality
- [ ] Edge cases handled
- [ ] Error paths tested
- [ ] Business logic correct

**Flow Analysis:**
```
Input: [What the code receives]
    → Processing: [Step-by-step what happens]
    → Output: [What the code produces]

Verification:
- [ ] All branches tested
- [ ] Loop termination guaranteed
- [ ] No infinite recursion
- [ ] Resource cleanup handled
```

**Functional Issues:**

| Issue | File | Line | Description | Impact |
|-------|------|------|-------------|--------|
| [Issue] | [path] | [n] | [What it does wrong] | [User impact] |

### 3.2 Test Coverage Review

**Test Quality:**
- [ ] New code has corresponding tests
- [ ] Tests cover happy path
- [ ] Tests cover edge cases
- [ ] Tests are maintainable

**Coverage Analysis:**
| Metric | Current | Required | Status |
|--------|---------|----------|--------|
| Line coverage | [X]% | [X]% | [Pass/Fail] |
| Function coverage | [X]% | [X]% | [Pass/Fail] |
| Branch coverage | [X]% | [X]% | [Pass/Fail] |

**Missing Tests:**

| File | Function | Recommended Test |
|------|----------|------------------|
| [path] | [function] | [Test description] |

---

## Section 4: Security Review

### 4.1 Vulnerability Assessment

**Common Vulnerabilities:**

| Vulnerability | Status | Location | Remediation |
|--------------|--------|----------|-------------|
| SQL Injection | [Found/Not Found] | [path:line] | [Fix description] |
| XSS | [Found/Not Found] | [path:line] | [Fix description] |
| CSRF | [Found/Not Found] | [path:line] | [Fix description] |
| IDOR | [Found/Not Found] | [path:line] | [Fix description] |
| Secrets Exposure | [Found/Not Found] | [path:line] | [Fix description] |

### 4.2 Input Validation

**Validation Checkpoints:**
- [ ] All user inputs validated
- [ ] Type checking enforced
- [ ] Length limits enforced
- [ ] Format validation present
- [ ] Sanitization applied before storage/display

**Validation Gaps:**

| Input | Location | Current Handling | Required Handling |
|-------|----------|------------------|-------------------|
| [input] | [path] | [Current] | [Required] |

### 4.3 Authentication & Authorization

**Access Control:**
- [ ] Authentication checks present
- [ ] Authorization verified per action
- [ ] Role-based access correct
- [ ] Session management secure

**Security Findings:**

| Finding | Severity | Location | Recommendation |
|---------|----------|----------|----------------|
| [Finding] | [Critical] | [path] | [Recommendation] |

---

## Section 5: Performance Review

### 5.1 Algorithm Efficiency

**Complexity Analysis:**

| Function | Current Complexity | Optimal Complexity | Status |
|----------|-------------------|---------------------|--------|
| [function] | O([complexity]) | O([optimal]) | [Pass/Fail] |

**Performance Issues:**

| Issue | Location | Impact | Recommendation |
|-------|----------|--------|----------------|
| [Issue] | [path:line] | [Description] | [Fix suggestion] |

### 5.2 Resource Management

**Resource Handling:**
- [ ] Database connections properly managed
- [ ] File handles closed
- [ ] Memory leaks avoided
- [ ] External API calls optimized

**Resource Issues:**

| Issue | Location | Description | Fix |
|-------|----------|-------------|-----|
| [Issue] | [path] | [Description] | [Fix] |

### 5.3 Caching and Optimization

**Optimization Opportunities:**
- [ ] Expensive operations cached
- [ ] Lazy loading implemented
- [ ] Pagination used for large datasets
- [ ] Batch operations used where applicable

---

## Section 6: Maintainability Review

### 6.1 Code Complexity

**Complexity Metrics:**

| File | Lines | Cyclomatic Complexity | Halstead Volume | Status |
|------|-------|----------------------|-----------------|--------|
| [file] | [n] | [score] | [value] | [Pass/Fail] |

**Refactoring Candidates:**

| File | Reason | Priority | Estimated Effort |
|------|--------|----------|-------------------|
| [file] | [Complex/Nested/Long] | [High] | [X hours] |

### 6.2 Documentation Quality

**Code Documentation:**
- [ ] Public APIs documented
- [ ] Complex logic explained
- [ ] JSDoc/TSDoc present
- [ ] TODO/FIXME addressed

**Documentation Gaps:**

| File | Missing | Priority |
|------|---------|----------|
| [file] | [Documentation type] | [High] |

### 6.3 Technical Debt

**New Debt Introduced:**

| Issue | Location | Debt Type | Estimated Cost |
|-------|----------|-----------|----------------|
| [Issue] | [path] | [Messy/Hard to test/Duplicated] | [X hours] |

**Existing Debt Exacerbated:**
- [ ] [Debt item and how this PR affects it]

---

## Section 7: Dependency Review

### 7.1 Dependency Changes

**New Dependencies:**
| Package | Version | Purpose | Reviewed |
|---------|---------|---------|----------|
| [package] | [version] | [purpose] | [Yes/No] |

**Updated Dependencies:**
| Package | Old Version | New Version | Risk |
|---------|-------------|-------------|------|
| [package] | [old] | [new] | [Low/Medium/High] |

### 7.2 Compatibility

**Breaking Changes:**
- [ ] No breaking changes introduced
- [ ] Migration path documented
- [ ] Backward compatible if possible

---

## Section 8: Review Summary

### 8.1 Findings Summary

**Critical Issues:**
- [ ] [Issue 1]
- [ ] [Issue 2]

**Must Fix (Before Merge):**
1. [Issue 1 with specific file:line reference]
2. [Issue 2 with specific file:line reference]

**Should Fix (Recommended):**
1. [Improvement 1]
2. [Improvement 2]

**Nice to Have:**
1. [Enhancement 1]

### 8.2 Approval Decision

**Overall Assessment:**
- [ ] Approve - Ready to merge
- [ ] Approve with Comments - Minor suggestions, merge allowed
- [ ] Request Changes - Significant issues must be addressed
- [ ] Reject - Fundamental problems prevent merge

**Review Summary:**
```
[One paragraph summary of the review, including overall quality,
main concerns, and recommendation]
```

---

## Section 9: Detailed Comments

### Code Comment Template

```
File: [path]:[line]
Type: [Issue/Question/Suggestion/Praise]
Severity: [Critical/High/Medium/Low]

Comment:
[Your detailed comment here]

Recommendation:
[Specific fix or alternative approach]
```

### Example Comments

**Issue Comment:**
```
File: src/services/userService.ts:45
Type: Issue
Severity: High

Comment: This query uses SELECT * which returns all columns.
This could expose sensitive fields and impacts performance.

Recommendation:
Replace with specific columns needed:
SELECT id, name, email, created_at FROM users WHERE id = ?
```

**Suggestion Comment:**
```
File: src/utils/formatDate.ts:12
Type: Suggestion
Severity: Low

Comment: Consider extracting this date formatting logic into
a shared utility since it's used in multiple places.

Recommendation:
Create src/utils/formatDate.ts with this function and import
where needed to follow DRY principle.
```

---

## Section 10: Post-Review Actions

### 10.1 For Author

**Action Items:**
- [ ] Address all critical issues
- [ ] Address all must-fix items
- [ ] Consider should-fix suggestions
- [ ] Update tests as needed
- [ ] Add documentation where missing

**Follow-up Review Required:**
- [ ] Yes - Resubmit after fixes
- [ ] No - Ready to merge

### 10.2 For Reviewer

**Monitoring:**
- [ ] Will verify fixes in follow-up review
- [ ] Will monitor in staging environment
- [ ] Will monitor in production

---

**Review Completed:** [Date]
**Reviewer:** [AI Agent Name/Version]
**PR Link:** [URL]