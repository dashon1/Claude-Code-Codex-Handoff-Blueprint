# GraphQL API Implementation Task

**Task Type:** API Development  
**Priority:** High  
**Estimated Time:** [X] hours

---

## Task Summary
[One sentence description of the GraphQL API]

## Schema Design

### Types
```graphql
type [Entity] {
  id: ID!
  name: String!
  createdAt: DateTime!
  updatedAt: DateTime!
  # Relationships
  [relation]: [RelatedType]
}

type Query {
  [entity](id: ID!): [Entity]
  [entities](limit: Int, offset: Int): [EntityConnection]
}

type Mutation {
  create[Entity](input: [EntityInput]!): [Entity]
  update[Entity](id: ID!, input: [EntityInput]!): [Entity]
  delete[Entity](id: ID!): Boolean
}
```

## Resolver Implementation

```typescript
const resolvers = {
  Query: {
    [entity]: async (_, { id }, context) => {
      return context.db.[entity].findById(id);
    }
  },
  Mutation: {
    create[Entity]: async (_, { input }, context) => {
      return context.db.[entity].create(input);
    }
  },
  [Entity]: {
    [relation]: async (parent, _, context) => {
      return context.db.[related].findByParentId(parent.id);
    }
  }
};
```

## Authentication & Authorization

- [ ] Auth middleware for all queries/mutations
- [ ] Role-based access control per field
- [ ] Field-level permission checks

## Performance

- [ ] DataLoader for N+1 prevention
- [ ] Query complexity limits
- [ ] Query depth limits
- [ ] Caching strategies

---

**Created:** [Date]
**Task ID:** [TASK-GRAPHQL-XXXX]