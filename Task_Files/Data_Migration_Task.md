# Data Migration Task

**Task Type:** Data Management  
**Priority:** High  
**Estimated Time:** [X] hours

---

## Task Summary
[One sentence description of the data migration]

## Source and Target

**Source:**
- Database: [name]
- Schema: [version]

**Target:**
- Database: [name]
- Schema: [version]

## Migration Scope

**Tables:**
| Source Table | Target Table | Transformation |
|--------------|---------------|-----------------|
| [table] | [table] | [transform] |
| [table] | [table] | [transform] |

**Records:**
- Total to migrate: [X]
- Batch size: [Y]

## Migration Script

### Phase 1: Validation
- [ ] Source data quality check
- [ ] Target schema ready
- [ ] Backup completed

### Phase 2: Migration
```bash
# Run migration in batches
node migrate.js --batch-size=1000 --start-from=0

# Monitor progress
tail -f migration.log
```

### Phase 3: Verification
- [ ] Row count match
- [ ] Data integrity check
- [ ] Application smoke test

## Rollback Plan

- [ ] Previous data backed up
- [ ] Rollback script ready
- [ ] Tested in staging

---

**Created:** [Date]
**Task ID:** [TASK-DMIG-XXXX]