# Cache Invalidation Task

**Task Type:** Performance/Caching  
**Priority:** Medium  
**Estimated Time:** [X] hours

---

## Task Summary
[One sentence description of the cache invalidation strategy]

## Cache Strategy

**Cached Data:**
| Data Type | TTL | Invalidation Trigger |
|-----------|-----|---------------------|
| [data] | [X] min | [trigger] |
| [data] | [X] min | [trigger] |

## Invalidation Patterns

### Event-Based
```typescript
// When entity is updated
async function onEntityUpdated(entity: Entity) {
  await cache.invalidate(`entity:${entity.id}`);
  await cache.invalidatePattern('entity:list:*');
}
```

### Time-Based
- [ ] TTL per cache key
- [ ] Scheduled full cache clear (if needed)
- [ ] Automatic expiration

### Manual
- [ ] Admin cache clear button
- [ ] API endpoint for cache reset
- [ ] Deployment-triggered invalidation

## Implementation

### Invalidation Service
```typescript
class CacheInvalidation {
  async invalidate(key: string): Promise<void> {
    await this.redis.del(key);
  }
  
  async invalidatePattern(pattern: string): Promise<void> {
    const keys = await this.redis.keys(pattern);
    if (keys.length > 0) {
      await this.redis.del(...keys);
    }
  }
  
  async invalidateByTags(tags: string[]): Promise<void> {
    for (const tag of tags) {
      const keys = await this.redis.smembers(`tag:${tag}`);
      await this.redis.del(...keys);
    }
  }
}
```

## Edge Cases

| Scenario | Handling |
|----------|----------|
| Stale cache during update | Event-based invalidation |
| Cache stampede | Lock mechanism |
| Partial failure | Retry queue |

---

**Created:** [Date]
**Task ID:** [TASK-CACHEINV-XXXX]