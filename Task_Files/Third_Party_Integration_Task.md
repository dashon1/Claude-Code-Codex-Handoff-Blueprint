# Third-Party Integration Task

**Task Type:** External Service Integration  
**Priority:** [High/Medium/Low]  
**Estimated Time:** [X] hours

---

## Task Summary
[One sentence description of the integration]

## Service Details

**Service Name:**
[Name of the third-party service]

**Purpose:**
[Why this integration is needed]

**Documentation Link:**
[Link to API/service docs]

## Integration Scope

**Features:**
- [ ] Feature 1
- [ ] Feature 2

**Webhooks:**
- [ ] Webhook 1
- [ ] Webhook 2

## API Configuration

**Base URL:**
[Production API URL]

**Authentication:**
- [ ] API Key
- [ ] OAuth 2.0
- [ ] Basic Auth
- [ ] Bearer Token

**Environment Variables:**
| Variable | Description | Example |
|----------|-------------|---------|
| [VAR_NAME] | [Description] | [Example] |

## Implementation Requirements

### Service Class
```typescript
class [ServiceName]Client {
  private baseUrl: string;
  private apiKey: string;
  
  async [method](params: Params): Promise<Result> {
    const response = await fetch(`${this.baseUrl}/[endpoint]`, {
      headers: {
        'Authorization': `Bearer ${this.apiKey}`,
        'Content-Type': 'application/json'
      }
    });
    
    if (!response.ok) {
      throw new [ErrorType](response);
    }
    
    return response.json();
  }
}
```

### Webhook Handler
```typescript
app.post('/webhooks/[service]', async (req, res) => {
  const signature = req.headers['x-[service]-signature'];
  
  if (!verifySignature(req.body, signature)) {
    return res.status(401).send('Invalid signature');
  }
  
  // Handle webhook
  await processWebhook(req.body);
  
  res.status(200).send('OK');
});
```

## Error Handling

| Error Type | Handling |
|------------|----------|
| Rate Limit | Exponential backoff, queue retries |
| Auth Failure | Log error, alert admin |
| Network Error | Retry 3 times with backoff |
| Validation Error | Log details, skip processing |

## Testing

- [ ] Mock responses for all endpoints
- [ ] Error scenarios tested
- [ ] Webhook signature verification tested
- [ ] Rate limiting tested

---

**Created:** [Date]
**Task ID:** [TASK-INT-XXXX]