# API Documentation Task

**Task Type:** Documentation  
**Priority:** High  
**Estimated Time:** [X] hours

---

## Task Summary
[One sentence description of the API documentation project]

## Documentation Structure

### OpenAPI/Swagger Specification
```yaml
openapi: 3.0.0
info:
  title: [API Name]
  version: 1.0.0
  description: [Description]

paths:
  /[endpoint]:
    [method]:
      summary: [Operation summary]
      parameters:
        - name: [param]
          in: [path/query/header]
          schema:
            type: [string/number/boolean]
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/[Schema]'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/[Response]'
```

## Endpoints to Document

| Method | Path | Description |
|--------|------|-------------|
| GET | /api/[resource] | List resources |
| POST | /api/[resource] | Create resource |
| GET | /api/[resource]/{id} | Get resource |
| PUT | /api/[resource]/{id} | Update resource |
| DELETE | /api/[resource]/{id} | Delete resource |

## Schema Definitions

### [Schema Name]
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| [field] | [type] | [Yes/No] | [description] |

## Examples

### Request
```bash
curl -X POST https://api.example.com/[endpoint] \
  -H "Authorization: Bearer [token]" \
  -H "Content-Type: application/json" \
  -d '{"field": "value"}'
```

### Response
```json
{
  "data": {},
  "meta": {}
}
```

## Error Codes

| Code | Message | Resolution |
|------|---------|------------|
| 400 | Bad Request | Fix request payload |
| 401 | Unauthorized | Add valid auth token |
| 404 | Not Found | Check resource ID |
| 429 | Rate Limited | Wait and retry |
| 500 | Server Error | Contact support |

---

**Created:** [Date]
**Task ID:** [TASK-APIDOC-XXXX]