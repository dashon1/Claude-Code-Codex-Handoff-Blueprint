# Docker Configuration Task

**Task Type:** DevOps/Containerization  
**Priority:** High  
**Estimated Time:** [X] hours

---

## Task Summary
[One sentence description of the Docker configuration]

## Docker Setup

**Base Image:** [node:18-alpine/python:3.11/etc]
**Multi-stage Build:** [Yes/No]

## Dockerfile Structure

```dockerfile
# Stage 1: Build
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Production
FROM node:18-alpine AS production
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY --from=builder /app/dist ./dist

ENV NODE_ENV=production
EXPOSE 3000

CMD ["node", "dist/index.js"]
```

## Configuration

### Environment Variables
| Variable | Default | Description |
|----------|---------|-------------|
| PORT | 3000 | Server port |
| NODE_ENV | production | Environment |

### Volume Mounts
- [ ] Application data: `/app/data`
- [ ] Logs: `/app/logs`
- [ ] Config: `/app/config`

## Docker Compose

```yaml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
    depends_on:
      - db
      - redis
  
  db:
    image: postgres:15
    environment:
      POSTGRES_DB: app
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
  
  redis:
    image: redis:7-alpine
```

## Best Practices

- [ ] Use specific image tags
- [ ] Non-root user for security
- [ ] Health checks defined
- [ ] Resource limits set
- [ ] Multi-stage builds for smaller images

---

**Created:** [Date]
**Task ID:** [TASK-DOCKER-XXXX]