# Database Indexing Task

**Task Type:** Database Optimization  
**Priority:** High  
**Estimated Time:** [X] hours

---

## Task Summary
[One sentence description of the indexing strategy]

## Current Performance Issues

**Slow Queries:**
| Query | Current Time | Target Time | Frequency |
|-------|-------------|-------------|-----------|
| [query] | [X]ms | [Y]ms | [count/day] |

## Index Requirements

### Table: [table_name]

**Current Indexes:**
```sql
-- Existing indexes
SHOW INDEX FROM [table_name];
```

**Required Indexes:**
| Column(s) | Type | Purpose |
|-----------|------|---------|
| [columns] | BTREE/HASH | [purpose] |
| [columns] | BTREE/HASH | [purpose] |

### Index Creation
```sql
-- New index for query optimization
CREATE INDEX idx_[name] ON [table] ([columns]);

-- Composite index for multi-column queries
CREATE INDEX idx_[name] ON [table] ([col1], [col2]);

-- Partial index for filtered queries
CREATE INDEX idx_[name] ON [table] ([column]) 
WHERE [condition];
```

## Migration Plan

1. Create index concurrently (PostgreSQL)
2. Monitor write performance during creation
3. Verify query improvements
4. Remove unused indexes

## Verification

- [ ] Query times reduced to target
- [ ] No significant write performance impact
- [ ] Indexes used in query plans

---

**Created:** [Date]
**Task ID:** [TASK-INDEX-XXXX]