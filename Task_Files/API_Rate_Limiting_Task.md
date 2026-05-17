# API Rate Limiting Task

**Task Type:** API Security  
**Priority:** High  
**Estimated Time:** [X] hours

---

## Task Summary
[One sentence description of the rate limiting implementation]

## Rate Limit Configuration

**Global Limits:**
- [X] requests per [Y] seconds per IP
- [X] requests per [Y] seconds per user
- [X] requests per [Y] seconds per API key

**Endpoint-Specific Limits:**
| Endpoint | Limit | Window |
|----------|-------|--------|
| /api/search | [X] req | [Y] sec |
| /api/export | [X] req | [Y] sec |
| /api/upload | [X] req | [Y] sec |

## Implementation

### Middleware
```typescript
async function rateLimitMiddleware(req, res, next) {
  const key = req.user?.id || req.ip;
  const limit = await redis.incr(`ratelimit:${key}`);
  
  if (limit === 1) {
    await redis.expire(`ratelimit:${key}`, WINDOW_SECONDS);
  }
  
  if (limit > MAX_REQUESTS) {
    return res.status(429).json({
      error: {
        code: 'RATE_LIMIT_EXCEEDED',
        message: 'Too many requests',
        retryAfter: await redis.ttl(`ratelimit:${key}`)
      }
    });
  }
  
  res.setHeader('X-RateLimit-Limit', MAX_REQUESTS);
  res.setHeader('X-RateLimit-Remaining', MAX_REQUESTS - limit);
  next();
}
```

## Response Headers

- [ ] X-RateLimit-Limit: [max requests]
- [ ] X-RateLimit-Remaining: [remaining]
- [ ] X-RateLimit-Reset: [timestamp]
- [ ] Retry-After: [seconds] (on 429)

## Whitelist/Blacklist

- [ ] Whitelist: Trusted IPs bypass limits
- [ ] Blacklist: Blocked IPs return 403
- [ ] Admin overrides for critical operations

---

**Created:** [Date]
**Task ID:** [TASK-RATELIM-XXXX]