# Dependency Upgrade Task

**Task Type:** Maintenance  
**Priority:** Medium  
**Estimated Time:** [X] hours

---

## Task Summary
[One sentence description of what needs to be upgraded]

## Current Dependencies

**Package:**
[package name]

**Current Version:**
[X.Y.Z]

**Latest Version:**
[X.Y.Z]

**Update Type:**
- [ ] Major (breaking changes)
- [ ] Minor (new features, backward compatible)
- [ ] Patch (bug fixes)

## Upgrade Checklist

### Phase 1: Research
- [ ] Read changelog
- [ ] Identify breaking changes
- [ ] Check migration guide
- [ ] Review deprecation notices
- [ ] Search for known issues

### Phase 2: Preparation
- [ ] Create backup branch
- [ ] Update lock file
- [ ] Run existing tests (baseline)
- [ ] Document custom usage

### Phase 3: Implementation
- [ ] Update package.json
- [ ] Update all imports
- [ ] Fix deprecated API usage
- [ ] Apply breaking changes

### Phase 4: Verification
- [ ] Run full test suite
- [ ] Update affected tests
- [ ] Manual testing
- [ ] Verify no regressions

## Breaking Changes

| Change | Impact | Mitigation |
|--------|--------|------------|
| [Breaking change 1] | [Impact] | [Fix] |
| [Breaking change 2] | [Impact] | [Fix] |

## Testing Scope

**Features to Test:**
- [ ] [Feature 1]
- [ ] [Feature 2]

**Edge Cases:**
- [ ] [Edge case 1]
- [ ] [Edge case 2]

---

**Created:** [Date]
**Task ID:** [TASK-DEPS-XXXX]