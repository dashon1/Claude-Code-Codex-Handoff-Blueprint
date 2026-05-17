# Performance Optimization Task

**Task Type:** Performance Enhancement  
**Priority:** [High/Medium/Low]  
**Estimated Time:** [X] hours

---

## Task Summary
[One sentence description of what needs to be optimized]

## Current Performance Metrics

**Load Times:**
| Metric | Current | Target | Status |
|--------|---------|--------|--------|
| First Contentful Paint | [X]ms | <1500ms | [ ] |
| Largest Contentful Paint | [X]ms | <2500ms | [ ] |
| Time to Interactive | [X]ms | <5000ms | [ ] |
| Cumulative Layout Shift | [X] | <0.1 | [ ] |

**Bundle Analysis:**
| Metric | Current | Target |
|--------|---------|--------|
| Total bundle size | [X]KB | <[Y]KB |
| Initial JS | [X]KB | <[Y]KB |
| CSS | [X]KB | <[Y]KB |

## Optimization Targets

### Critical Rendering Path
- [ ] Minimize critical CSS
- [ ] Defer non-critical JS
- [ ] Preload key resources

### Bundle Optimization
- [ ] Code splitting implemented
- [ ] Tree shaking enabled
- [ ] Unused code removed
- [ ] Compression enabled

### Caching Strategy
- [ ] Cache-Control headers set
- [ ] ETag implementation
- [ ] CDN configured
- [ ] Service worker added

### Database Optimization
- [ ] Slow queries identified
- [ ] Indexes added
- [ ] Query caching enabled
- [ ] Connection pooling configured

## Implementation Plan

### Phase 1: Analysis
1. Run Lighthouse audit
2. Analyze bundle with webpack-bundle-analyzer
3. Identify slow database queries
4. Check network waterfall

### Phase 2: Implementation
1. [ ] [Optimization 1]
2. [ ] [Optimization 2]
3. [ ] [Optimization 3]

### Phase 3: Verification
1. Re-run performance audits
2. Compare metrics before/after
3. Load testing with k6/LoadRunner
4. User experience testing

## Performance Budget

| Resource Type | Limit | Enforcement |
|--------------|-------|-------------|
| JS | [X]KB | CI gate |
| CSS | [X]KB | CI gate |
| Images | [X]KB | CI gate |
| Fonts | [X]KB | CI gate |

---

**Created:** [Date]
**Task ID:** [TASK-PERF-XXXX]