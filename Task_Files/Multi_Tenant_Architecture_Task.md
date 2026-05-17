# Multi-Tenant Architecture Task

**Task Type:** Architecture  
**Priority:** High  
**Estimated Time:** [X] hours

---

## Task Summary
[One sentence description of the multi-tenant system]

## Tenant Strategy

**Isolation Model:**
- [ ] Shared database, shared schema
- [ ] Shared database, separate schemas
- [ ] Separate databases per tenant
- [ ] Separate servers per tenant

**Tenant Identification:**
- [ ] Subdomain (tenant.app.com)
- [ ] Path (/app/tenant)
- [ ] Header (X-Tenant-ID)
- [ ] JWT claim

## Data Model

### Tenant Table
```sql
CREATE TABLE tenants (
  id UUID PRIMARY KEY,
  name VARCHAR(255),
  slug VARCHAR(100) UNIQUE,
  settings JSONB DEFAULT '{}',
  created_at TIMESTAMP,
  status VARCHAR(50)
);
```

### Shared vs Tenant-Specific
| Data | Scope |
|------|-------|
| Users | Tenant |
| Products | Tenant |
| Config | Tenant |
| Plans | Global |

## Middleware

```typescript
async function tenantMiddleware(req, res, next) {
  const tenantSlug = extractTenant(req);
  const tenant = await Tenant.findOne({ slug: tenantSlug });
  
  if (!tenant) {
    return res.status(404).json({ error: 'Tenant not found' });
  }
  
  req.tenant = tenant;
  req.tenantDb = getTenantConnection(tenant.id);
  next();
}
```

## Isolation Requirements

- [ ] Tenant data never leaks to others
- [ ] Query scoping by tenant ID
- [ ] Background jobs scoped to tenant
- [ ] Analytics separated by tenant

---

**Created:** [Date]
**Task ID:** [TASK-TENANT-XXXX]