# Repository Audit Prompt
## Comprehensive Analysis Framework for AI Coding Agents

---

## Purpose
This prompt enables AI coding agents to perform a systematic audit of code repositories. Use this framework when onboarding to a new project, conducting code reviews, or preparing for major feature implementation.

---

## Audit Scope

**Repository URL:**
[Insert repository URL or local path]

**Branch Under Review:**
[Default: main, or specify feature branch]

**Audit Focus Areas:**
- [ ] Security and vulnerabilities
- [ ] Code quality and maintainability
- [ ] Architecture and design patterns
- [ ] Testing coverage and quality
- [ ] Documentation completeness
- [ ] Performance optimization opportunities
- [ ] Dependency management
- [ ] Git workflow and branching strategy

---

## Section 1: Repository Overview

### 1.1 Basic Information

**Project Name:**
[Extracted from package.json, README, or repo metadata]

**Project Type:**
- [ ] Web Application (Frontend)
- [ ] Web Application (Backend/API)
- [ ] Full-Stack Application
- [ ] Library/Package
- [ ] Microservice
- [ ] CLI Tool
- [ ] Mobile Application
- [ ] Desktop Application
- [ ] Other: [Specify]

**Technology Stack Summary:**

| Category | Technology | Version |
|----------|------------|---------|
| Language | [e.g., TypeScript] | [version] |
| Framework | [e.g., React] | [version] |
| Runtime | [e.g., Node.js] | [version] |
| Package Manager | [e.g., npm/yarn/pnpm] | [version] |
| Build Tool | [e.g., Vite/Webpack] | [version] |

### 1.2 Repository Structure

```
[Project Root]
├── [Directory/]        [Description and purpose]
├── [Directory/]        [Description and purpose]
├── [Directory/]        [Description and purpose]
├── [Directory/]        [Description and purpose]
└── [File]              [Description and purpose]
```

**Key Observations:**
- [Observation 1 about structure organization]
- [Observation 2 about structure organization]
- [Observation 3 about structure organization]

---

## Section 2: Code Quality Analysis

### 2.1 Code Organization

**Architecture Pattern:**
- [ ] Layered Architecture
- [ ] MVC/MVVM Pattern
- [ ] Clean Architecture
- [ ] Domain-Driven Design
- [ ] Microservices
- [ ] Event-Driven Architecture
- [ ] Monolithic (single module)
- [ ] Not clearly defined

**Modularity Assessment:**

| Component | Cohesion | Coupling | Files |
|-----------|----------|----------|-------|
| [Component 1] | [High/Medium/Low] | [High/Medium/Low] | [count] |
| [Component 2] | [High/Medium/Low] | [High/Medium/Low] | [count] |
| [Component 3] | [High/Medium/Low] | [High/Medium/Low] | [count] |

**Code Organization Issues:**
- [Issue 1 with description]
- [Issue 2 with description]
- [Issue 3 with description]

### 2.2 Code Complexity Metrics

**File Statistics:**

| Metric | Value | Assessment |
|--------|-------|------------|
| Total Lines of Code | [number] | [Good/Concerning/Problematic] |
| Average File Size | [number] lines | [Optimal/>300/>500] |
| Largest File | [file] ([lines] lines) | [Requires refactor] |
| Files > 500 lines | [count] | [Needs attention] |

**Cyclomatic Complexity:**
- [ ] Run static analysis with ESLint or equivalent
- [ ] Identify functions with complexity > 10
- [ ] Flag functions requiring refactoring

**Component Analysis:**

| File/Module | Lines | Complexity | Issues |
|-------------|-------|------------|--------|
| [file-path] | [count] | [score] | [Issue type] |
| [file-path] | [count] | [score] | [Issue type] |

### 2.3 Code Style Compliance

**Style Guide Adherence:**
- [ ] ESLint/Prettier configured: [Yes/No]
- [ ] Configuration file present: [Yes/No - location]
- [ ] Consistent formatting across codebase: [Percentage]%
- [ ] Pre-commit hooks configured: [Yes/No]

**Violations Found:**
- [ ] Critical violations: [count]
- [ ] Warnings: [count]
- [ ] Convention violations: [count]

---

## Section 3: Security Assessment

### 3.1 Vulnerability Scan

**Dependencies Check:**
```bash
# Run security audit commands
npm audit / yarn audit / pip audit
```

**Results:**

| Severity | Count | Critical Vulnerabilities |
|----------|-------|------------------------|
| Critical | [number] | [List CVE identifiers] |
| High | [number] | [List CVE identifiers] |
| Medium | [number] | [Count only] |
| Low | [number] | [Count only] |

### 3.2 Security Best Practices

**Authentication & Authorization:**
- [ ] Authentication mechanism present: [Type]
- [ ] Authorization implemented: [Yes/No]
- [ ] Secrets management: [How handled]
- [ ] Environment variables used correctly: [Yes/No]

**Data Protection:**
- [ ] User input validation: [Yes/No]
- [ ] SQL injection prevention: [Yes/No]
- [ ] XSS protection: [Yes/No]
- [ ] CSRF tokens: [Yes/No]
- [ ] Sensitive data encryption: [Yes/No]

**Security Issues Identified:**

| Issue | Location | Severity | Recommendation |
|-------|----------|----------|----------------|
| [Issue 1] | [file/path] | [High] | [Fix recommendation] |
| [Issue 2] | [file/path] | [Medium] | [Fix recommendation] |

---

## Section 4: Testing Analysis

### 4.1 Test Coverage

**Test Infrastructure:**
| Component | Status | Coverage |
|-----------|--------|----------|
| Unit Tests | [Yes/No] | [Percentage]% |
| Integration Tests | [Yes/No] | [Percentage]% |
| E2E Tests | [Yes/No] | [Count] tests |
| Mock/Stub Usage | [Yes/No] | [Adequate/Insufficient] |

**Coverage Report:**
```
Lines: [percentage]%
Functions: [percentage]%
Branches: [percentage]%
Statements: [percentage]%
```

**Critical Paths Testing:**
- [ ] [Critical feature] covered: [Yes/No]
- [ ] [Critical feature] covered: [Yes/No]
- [ ] [Critical feature] covered: [Yes/No]

### 4.2 Test Quality Assessment

**Test Maintainability:**
- [ ] Test files organized logically: [Yes/No]
- [ ] Test naming conventions consistent: [Yes/No]
- [ ] Setup/teardown patterns used: [Yes/No]
- [ ] Test data management approach: [Inline/Factory/Fixture]

**Test Reliability:**
- [ ] Flaky tests identified: [count]
- [ ] Test isolation verified: [Yes/No]
- [ ] External dependencies mocked: [Yes/No]

---

## Section 5: Documentation Assessment

### 5.1 Documentation Completeness

**README Quality:**
- [ ] Project description clear: [Yes/No]
- [ ] Setup instructions present: [Yes/No]
- [ ] Features documented: [Yes/No]
- [ ] Contributing guidelines: [Yes/No]
- [ ] License included: [Yes/No]

**Code Documentation:**
- [ ] Public APIs documented: [Percentage]%
- [ ] Complex logic explained: [Yes/No]
- [ ] JSDoc/TSDoc comments: [Present/Missing]
- [ ] Changelog maintained: [Yes/No]

### 5.2 API Documentation

**API Specs:**
- [ ] OpenAPI/Swagger spec: [Yes/No]
- [ ] Postman collection: [Yes/No]
- [ ] API examples: [Yes/No]
- [ ] Authentication docs: [Yes/No]

---

## Section 6: Performance Assessment

### 6.1 Bundle/Build Analysis

**Build Output:**
| Metric | Value | Target |
|--------|-------|--------|
| Bundle Size | [MB] | [<500KB] |
| Initial Load | [seconds] | [<3s] |
| Time to Interactive | [seconds] | [<5s] |
| Lighthouse Score | [score] | [>90] |

### 6.2 Dependency Analysis

**Outdated Packages:**

| Package | Current | Latest | Risk |
|---------|---------|--------|------|
| [package] | [version] | [version] | [High/Medium/Low] |

**Unnecessary Dependencies:**
- [ ] [Package] - [Reason for flagging]
- [ ] [Package] - [Reason for flagging]

---

## Section 7: Git Workflow Analysis

### 7.1 Repository Health

**Branch Strategy:**
- [ ] Main branch protected: [Yes/No]
- [ ] Feature branch workflow: [GitFlow/Trunk-based/Other]
- [ ] Commit message convention: [Conventional Commits/Other]

**Code Review Process:**
- [ ] PR requirements enforced: [Yes/No]
- [ ] CI checks required: [Yes/No]
- [ ] Approval count: [number]

### 7.2 Technical Debt

**Identified Technical Debt:**

| Issue | Location | Est. Hours | Priority |
|-------|----------|------------|----------|
| [Debt 1] | [file] | [hours] | [High/Medium/Low] |
| [Debt 2] | [file] | [hours] | [High/Medium/Low] |

---

## Section 8: Recommendations Summary

### High Priority Actions
1. [Recommendation 1 with justification]
2. [Recommendation 2 with justification]
3. [Recommendation 3 with justification]

### Medium Priority Actions
1. [Recommendation 1]
2. [Recommendation 2]

### Low Priority / Nice to Have
1. [Recommendation 1]
2. [Recommendation 2]

---

## Section 9: Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| [Risk 1] | [High/Medium/Low] | [High/Medium/Low] | [Strategy] |
| [Risk 2] | [High/Medium/Low] | [High/Medium/Low] | [Strategy] |

---

## Section 10: Next Steps

**For AI Agent Onboarding:**
1. Set up local development environment per README
2. Run full test suite to establish baseline
3. Identify critical paths for initial feature work
4. Review architecture documentation before implementation

**Recommended First Tasks:**
1. [Task 1 based on audit findings]
2. [Task 2 based on audit findings]
3. [Task 3 based on audit findings]

---

**Audit Completed:** [Date]
**Auditor:** [AI Agent Name/Version]
**Next Audit Scheduled:** [Date or Trigger Event]