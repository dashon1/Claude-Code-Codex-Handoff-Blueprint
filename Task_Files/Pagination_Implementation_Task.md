# Pagination Implementation Task

**Task Type:** Feature Development  
**Priority:** Medium  
**Estimated Time:** [X] hours

---

## Task Summary
[One sentence description of the pagination feature]

## Pagination Types

**Type:**
- [ ] Offset-based (page number)
- [ ] Cursor-based (next cursor)
- [ ] Infinite scroll

## API Specification

### Offset-Based
```
GET /api/[resource]?page=1&limit=20

Response:
{
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "totalPages": 8,
    "hasNext": true,
    "hasPrev": false
  }
}
```

### Cursor-Based
```
GET /api/[resource]?cursor=abc123&limit=20

Response:
{
  "data": [...],
  "pagination": {
    "nextCursor": "def456",
    "hasMore": true
  }
}
```

## Frontend Components

### Page Number Pagination
- [ ] First page button
- [ ] Previous page button
- [ ] Page numbers (with ellipsis for large sets)
- [ ] Next page button
- [ ] Last page button

### Results Per Page
- [ ] Dropdown: [10, 20, 50, 100]
- [ ] Remember user preference

### Infinite Scroll
- [ ] Loading indicator
- [ ] Load more on scroll
- [ ] End of results message
- [ ] Scroll to top button

## Edge Cases

| Scenario | Handling |
|----------|----------|
| Empty results | Show "No results" message |
| Single page | Hide pagination controls |
| Invalid page | Redirect to valid page |
| Last page | Disable "next" button |

---

**Created:** [Date]
**Task ID:** [TASK-PAGE-XXXX]