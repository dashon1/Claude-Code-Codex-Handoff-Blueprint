# Microservices Architecture Task

**Task Type:** Architecture  
**Priority:** High  
**Estimated Time:** [X] hours

---

## Task Summary
[One sentence description of the microservices architecture]

## Service Inventory

| Service | Responsibility | Language | Database |
|---------|---------------|----------|----------|
| [service] | [responsibility] | [language] | [db] |
| [service] | [responsibility] | [language] | [db] |

## Communication Patterns

**Synchronous:**
- [ ] REST APIs between services
- [ ] gRPC for high-performance calls

**Asynchronous:**
- [ ] Message queue (RabbitMQ/Kafka)
- [ ] Event-driven architecture

## Service Boundaries

### Auth Service
- User management
- Authentication
- Authorization
- Token management

### [Service Name]
- [Responsibility 1]
- [Responsibility 2]

## Infrastructure

### Docker Compose
```yaml
services:
  [service]:
    build: ./services/[service]
    ports:
      - "[port]:[port]"
    environment:
      - DATABASE_URL=postgres://db/[service]
      - REDIS_URL=redis://redis:6379
    depends_on:
      - db
      - redis
```

## Deployment

- [ ] Kubernetes manifests
- [ ] Service mesh (Istio/Linkerd)
- [ ] API Gateway
- [ ] Service discovery

---

**Created:** [Date]
**Task ID:** [TASK-MICRO-XXXX]