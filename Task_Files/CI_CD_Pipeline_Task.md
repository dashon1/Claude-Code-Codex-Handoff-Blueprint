# CI/CD Pipeline Task

**Task Type:** DevOps/Automation  
**Priority:** High  
**Estimated Time:** [X] hours

---

## Task Summary
[One sentence description of the CI/CD pipeline to set up]

## Pipeline Requirements

**Trigger Events:**
- [ ] On push to [branch]
- [ ] On pull request
- [ ] On schedule (cron)
- [ ] Manual trigger

**Stages:**
1. [ ] Build
2. [ ] Test
3. [ ] Security Scan
4. [ ] Deploy to [environment]

## Pipeline Configuration

### Build Stage
```yaml
- name: Install dependencies
  run: npm ci
  
- name: Build application
  run: npm run build
  
- name: Upload artifacts
  uses: actions/upload-artifact@v3
```

### Test Stage
```yaml
- name: Run unit tests
  run: npm test
  
- name: Run integration tests
  run: npm run test:integration
  
- name: Upload coverage
  uses: codecov/codecov-action@v3
```

### Deploy Stage
- [ ] Environment: [dev/staging/prod]
- [ ] Approval required: [Yes/No]
- [ ] Rollback strategy: [Auto/Manual]

## Environment Variables

| Variable | Description | Secret |
|----------|-------------|--------|
| [VAR] | [Description] | [Yes/No] |

## Notifications

- [ ] Slack notification on failure
- [ ] Email notification on failure
- [ ] GitHub status checks enabled

---

**Created:** [Date]
**Task ID:** [TASK-CICD-XXXX]