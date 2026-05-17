# Database Migration Task

**Task Type:** Database Schema Change  
**Priority:** High  
**Estimated Time:** [X] hours

---

## Task Summary
[One sentence description of the migration]

## Current State

**Existing Schema:**
```sql
-- Current table structure
CREATE TABLE [table] (
    id UUID PRIMARY KEY,
    [existing_column] VARCHAR(255)
);
```

**Data Volume:**
- Current records: [X]
- Expected growth: [X% per month]

## Migration Requirements

### Changes to Apply

| Change | From | To | Type |
|--------|------|-----|------|
| [Column change] | [Old] | [New] | [ADD/MODIFY/DROP] |

### Migration Script

```sql
-- Step 1: Backup existing data
CREATE TABLE [table]_backup AS SELECT * FROM [table];

-- Step 2: Apply migration
ALTER TABLE [table] ADD COLUMN [column] [type];

-- Step 3: Backfill data
UPDATE [table] SET [column] = [default_value] WHERE [column] IS NULL;

-- Step 4: Add constraints
ALTER TABLE [table] ALTER COLUMN [column] SET NOT NULL;
```

### Rollback Script

```sql
-- Rollback to previous state
ALTER TABLE [table] DROP COLUMN [column];
```

## Data Integrity

- [ ] Backups created before migration
- [ ] Transaction wrapping applied
- [ ] Indexes updated after migration
- [ ] Foreign key constraints verified

## Testing

**Pre-Migration Checks:**
- [ ] Verify current data integrity
- [ ] Document any data transformations needed
- [ ] Identify affected queries/applications

**Post-Migration Checks:**
- [ ] Verify all data migrated correctly
- [ ] Check application functionality
- [ ] Monitor query performance
- [ ] Verify backup restore works

**Manual Test Cases:**
1. Read existing records - should work
2. Create new records - should work with new schema
3. Update existing records - should work
4. Delete records - should work

## Deployment Plan

**Phase 1: Preparation**
- [ ] Schedule maintenance window
- [ ] Notify affected teams
- [ ] Prepare rollback plan

**Phase 2: Execution**
- [ ] Run backup
- [ ] Execute migration
- [ ] Verify data
- [ ] Monitor applications

**Phase 3: Validation**
- [ ] Run automated tests
- [ ] Manual verification
- [ ] Performance monitoring

---

**Created:** [Date]
**Task ID:** [TASK-MIGR-XXXX]