# API Development Task

**Task Type:** REST/GraphQL API Development  
**Priority:** High  
**Estimated Time:** [X] hours

---

## Task Summary
[One sentence description of the API to build]

## API Overview

**Purpose:**
[Why this API is needed and how it fits into the system]

**Target Users:**
- [User type 1]
- [User type 2]

## Endpoint Specifications

### Endpoint 1: [Method] /api/[resource]

**Request:**
```json
{
  "field": "value"  // type: string, required, max length 100
}
```

**Response (Success - 200):**
```json
{
  "id": "uuid",
  "status": "created",
  "data": {}
}
```

**Response (Error - 400):**
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human readable message",
    "fields": {}
  }
}
```

### Endpoint 2: [Method] /api/[resource]/{id}

[Similar structure for each endpoint]

## Data Model

**Database Schema:**
```sql
CREATE TABLE [table_name] (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

**Relationships:**
- [Model A] has many [Model B]
- [Model A] belongs to [Model C]

## Authentication

- [ ] Authentication required: [Yes/No]
- [ ] Auth method: [Bearer Token/JWT/API Key]
- [ ] Rate limiting: [X] requests per [Y] minutes

## Error Handling

| Error Type | Status Code | User Message |
|------------|-------------|--------------|
| Validation | 400 | [Message] |
| Not Found | 404 | [Message] |
| Unauthorized | 401 | [Message] |
| Server Error | 500 | [Message] |

## Testing Requirements

**Unit Tests:**
- [ ] Test validation rules
- [ ] Test success response format
- [ ] Test error response format

**Integration Tests:**
- [ ] Test full request/response cycle
- [ ] Test authentication enforcement
- [ ] Test rate limiting

---

**Created:** [Date]
**Task ID:** [TASK-API-XXXX]