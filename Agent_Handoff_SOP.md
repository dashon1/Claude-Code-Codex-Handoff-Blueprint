# Agent Handoff SOP
## Standard Operating Procedure for AI Coding Agent Transitions

---

## Purpose
This document establishes a standardized process for transferring work between AI coding agents or between human developers and AI agents. Following this procedure ensures continuity, prevents knowledge loss, and maintains code quality throughout the handoff process.

---

## Section 1: Handoff Types and Triggers

### 1.1 Handoff Categories

**Type A: Contextual Handoff**
- Trigger: Agent completed work, new agent continues
- Purpose: Continue work on same project, new agent needs context
- Frequency: Common during long projects

**Type B: Specialization Handoff**
- Trigger: Work requires different expertise
- Purpose: Transfer to agent with specific skills (frontend/backend/QA)
- Frequency: Moderate, for complex features

**Type C: Review Handoff**
- Trigger: After code review or testing
- Purpose: Pass findings to author for fixes
- Frequency: Common in quality assurance

**Type D: Emergency Handoff**
- Trigger: Original agent unavailable, deadline pressure
- Purpose: Minimize downtime, continue work
- Frequency: Rare but critical

### 1.2 When to Initiate Handoff

**Automatic Triggers:**
- Task completion (agent finished assigned work)
- Context limit reached (token window full)
- New sprint/phase begins
- Human intervention requested

**Manual Triggers:**
- Developer requests agent assistance
- Bug discovered requiring different expertise
- Performance issue needs optimization specialist
- Security audit requires specialized review

---

## Section 2: Pre-Handoff Preparation

### 2.1 Document Creation Requirements

**Before initiating handoff, prepare:**

1. **Context Summary** (Required)
   - Project name and current state
   - Active issues and branch status
   - Recent commits and work in progress

2. **Task Status Report** (Required)
   - Completed tasks and deliverables
   - In-progress tasks with current status
   - Blocked tasks and blockers

3. **Knowledge Transfer Document** (Required)
   - Key decisions made and rationale
   - Architecture choices and trade-offs
   - Known issues and workarounds

4. **Environment Details** (Required)
   - Dependencies and versions
   - Local setup requirements
   - Environment variables needed

### 2.2 Code Repository Preparation

**Ensure repository is ready:**

- [ ] All work committed to appropriate branch
- [ ] Branch naming follows convention: `[type]/[ticket]-[brief-description]`
- [ ] Commit messages are descriptive
- [ ] No uncommitted changes remain
- [ ] CI/CD pipeline status: [Passing/Failing/Unknown]
- [ ] Test coverage report available
- [ ] Build artifacts available if needed

---

## Section 3: Handoff Communication Protocol

### 3.1 Handoff Document Template

```markdown
# Handoff Document
**Project:** [Project Name]
**From Agent:** [Agent Name/Version]
**To Agent:** [New Agent Name]
**Date:** [YYYY-MM-DD HH:MM]
**Handoff Type:** [Contextual/Specialization/Review/Emergency]

## Current State
[Where we are in the project]

## Completed Work
- [Deliverable 1]
- [Deliverable 2]

## Active Work
- [Task 1] - [Status: X%, Blocker: None/Description]
- [Task 2] - [Status: X%, Blocker: None/Description]

## Next Steps (Priority Order)
1. [Task to do first]
2. [Task to do second]
3. [Task to do third]

## Critical Context
[Architecture decisions, key dependencies, important notes]

## Open Questions
- [Question 1 - answer unknown]
- [Question 2 - answer unknown]

## Blockers
- [Blocker 1 - waiting on X]
- [Blocker 2 - blocked by Y]

## Environment Info
- Node: [version]
- Package Manager: [npm/yarn/pnpm]
- Key Env Vars: [VAR_NAME, VAR_NAME]
- Local Ports: [3000, 5432]

## Quick Reference
[Links to relevant docs, tickets, PRs]
```

### 3.2 Communication Templates

**Initial Handoff Message:**
```
Handoff initiated for [Project Name]
Priority: [Critical/High/Medium]
Deadline: [Date/Time]

Summary: [2-3 sentence overview]
Status: [Current project state]

Immediate next steps:
1. [First action]
2. [Second action]

Key context: [Critical information needed immediately]
```

**Progress Update:**
```
Handoff progress update
Agent: [Name]
Time: [Timestamp]

Completed:
- [Item 1]
- [Item 2]

In Progress:
- [Item] - [X]% complete

Blockers:
- [None/Description]

Next update: [Time]
```

**Completion Notice:**
```
Handoff complete
Project: [Name]
Duration: [X hours]

Final status:
- [Deliverable 1] - Complete
- [Deliverable 2] - Complete

Outstanding issues:
- [Issue 1]
- [Issue 2]

Handoff summary attached.
```

---

## Section 4: Handoff Execution Process

### 4.1 Step-by-Step Protocol

**Step 1: Preparation (Before Handoff)**
1. Complete current task to logical checkpoint
2. Commit all changes with descriptive messages
3. Create/update handoff document
4. Verify build passes locally
5. Ensure tests are passing

**Step 2: Documentation (During Handoff)**
1. Generate code review summary
2. Document pending decisions
3. List known issues and mitigations
4. Provide links to relevant resources
5. Note environment requirements

**Step 3: Transfer (Communication)**
1. Send handoff document to receiving agent
2. Confirm receipt and understanding
3. Answer any clarifying questions
4. Set expectations for next steps
5. Define communication cadence

**Step 4: Verification (After Handoff)**
1. Receiving agent confirms context understanding
2. Receiving agent verifies environment setup
3. Receiving agent runs test suite
4. Initial validation of state
5. Confirm continued work begins

### 4.2 Receiving Agent Checklist

**On receiving handoff, immediately:**

- [ ] Read handoff document completely
- [ ] Verify environment matches specifications
- [ ] Run test suite to verify current state
- [ ] Review recent commits to understand history
- [ ] Check CI/CD status
- [ ] Identify any gaps requiring clarification
- [ ] Confirm understanding with sending agent

---

## Section 5: Context Preservation

### 5.1 Critical Information to Capture

**Technical Context:**
- Architecture decisions and rationale
- Trade-offs considered and rejected options
- Dependencies and their purposes
- Code organization structure
- Testing approach and coverage

**Project Context:**
- Business goals driving decisions
- User stories and requirements
- Success metrics and targets
- Constraints and limitations
- Timeline and milestones

**Process Context:**
- Workflow and conventions used
- Review requirements and standards
- Communication channels and frequency
- Escalation procedures
- Documentation locations

### 5.2 Context Transfer Methods

| Method | Use Case | Format |
|--------|----------|--------|
| README.md | Project overview | Markdown |
| Handoff Doc | Task continuity | Template |
| Architecture Doc | Technical decisions | Markdown/Diagram |
| Inline Comments | Code explanation | JSDoc/TSDoc |
| Commit Messages | Change rationale | Git messages |
| Ticket Comments | Work history | Issue tracker |
| Video/Recording | Complex demos | Loom/Recording |

---

## Section 6: Quality Assurance at Handoff

### 6.1 Pre-Handoff Quality Check

**Code Quality Gate:**
- [ ] Linting passes with no errors
- [ ] Type checking passes (TypeScript projects)
- [ ] Build completes without errors
- [ ] All tests pass
- [ ] No console.log/debug statements
- [ ] No commented-out code left

**Documentation Gate:**
- [ ] README updated if needed
- [ ] API documentation current
- [ ] Complex code has comments
- [ ] Environment setup documented

**Process Gate:**
- [ ] PR created or updated
- [ ] Code review requested
- [ ] Relevant parties notified
- [ ] Handoff document complete

### 6.2 Post-Handoff Verification

**Receiving Agent Validates:**
- Environment setup successful
- Build passes
- Tests run and pass
- Can reproduce reported behavior
- Understands context and next steps

**Escalation Triggers:**
- Build fails
- Tests fail
- Cannot reproduce expected behavior
- Missing critical context
- Environment differences

---

## Section 7: Special Scenarios

### 7.1 Partial Work Handoff

**When only part of the work is complete:**

1. Clearly mark incomplete items
2. Provide clear next action for each item
3. Include partial solutions if available
4. Document dependencies between items
5. Set realistic expectations for completion

**Template for Partial Handoff:**
```markdown
## Completed Items
- [Item 1] - Ready for review
- [Item 2] - Complete

## In Progress
- [Item 3] - 60% complete
  - Done: [What is complete]
  - Todo: [What remains]
  - Files: [Relevant file list]

## Dependencies
- [Item 3] depends on [external dependency]
- Expected to resolve by [date]
```

### 7.2 Emergency Handoff

**When rapid transfer is needed:**

1. Prioritize critical information only
2. Use simplified handoff document
3. Conduct synchronous communication
4. Plan for follow-up documentation
5. Include workarounds for known issues

**Emergency Handoff Template:**
```markdown
# EMERGENCY HANDOFF
**Priority:** CRITICAL
**Time Constraint:** [Deadline/urgency]

## Quick Summary (3 sentences max)
[One paragraph overview]

## Critical Path
- [ ] [Immediate action 1]
- [ ] [Immediate action 2]
- [ ] [Immediate action 3]

## Just Done
- [Last action taken]
- [Why it was necessary]

## Justify Don't Know
- [What you did not have time to do]
- [What should be done first]

## Contact
[Original agent/developer for questions]
```

### 7.3 Multi-Agent Handoff

**When multiple agents work simultaneously:**

1. Define clear ownership boundaries
2. Establish communication protocol
3. Create shared context document
4. Set synchronization points
5. Document interfaces between agents

**Multi-Agent Coordination Template:**
```markdown
## Agent Responsibilities

**Agent A:** [Name/Role]
- Responsible for: [Scope]
- Outputs to: [Where results go]
- Inputs from: [What it needs]

**Agent B:** [Name/Role]
- Responsible for: [Scope]
- Outputs to: [Where results go]
- Inputs from: [What it needs]

## Coordination Points
- [Time/condition 1]: [What happens]
- [Time/condition 2]: [What happens]

## Shared Resources
- [Resource 1]: [How to access]
- [Resource 2]: [How to access]

## Conflict Resolution
- [Who has final say on X]
- [Who has final say on Y]
```

---

## Section 8: Handoff Metrics and Improvement

### 8.1 Handoff Quality Metrics

**Track these metrics per handoff:**

| Metric | Target | Measurement |
|--------|--------|-------------|
| Time to productivity | < 30 minutes | From handoff to first contribution |
| Knowledge gaps discovered | 0 critical | Post-handoff issues |
| Re-work required | < 10% of tasks | Tasks needing revision |
| Communication cycles | < 3 rounds | Clarification rounds needed |

### 8.2 Continuous Improvement

**After each handoff:**

1. Identify what worked well
2. Identify friction points
3. Update templates as needed
4. Document lessons learned
5. Share improvements with team

**Improvement Log:**
```markdown
## Handoff Improvement Log

**Date:** [YYYY-MM-DD]
**Handoff:** [Project/Task reference]

**What went well:**
- [Item 1]
- [Item 2]

**What caused friction:**
- [Issue 1]
- [Issue 2]

**Improvements to implement:**
- [Change 1]
- [Change 2]

**Assigned to:** [Name]
**Due date:** [Date]
```

---

## Section 9: Quick Reference

### Handoff Checklist Summary

**Before Handoff (Sending Agent):**
- [ ] Work committed to branch
- [ ] Handoff document created
- [ ] Tests passing
- [ ] Build passing
- [ ] Context documented
- [ ] Open questions listed

**During Handoff (Both Agents):**
- [ ] Document delivered
- [ ] Receipt confirmed
- [ ] Questions answered
- [ ] Next steps agreed
- [ ] Timeline set

**After Handoff (Receiving Agent):**
- [ ] Document read completely
- [ ] Environment verified
- [ ] Tests run
- [ ] Initial validation done
- [ ] Work commenced

### Emergency Contacts

| Scenario | Contact | Channel |
|----------|---------|---------|
| Code review needed | [Name] | [Channel] |
| Architecture question | [Name] | [Channel] |
| Blocked on dependencies | [Name] | [Channel] |
| Process questions | [Name] | [Channel] |

---

**SOP Version:** 1.0
**Last Updated:** [Date]
**Maintained By:** [Team/Name]