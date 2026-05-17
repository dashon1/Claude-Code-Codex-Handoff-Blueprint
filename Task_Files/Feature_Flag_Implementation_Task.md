# Feature Flag Implementation Task

**Task Type:** Feature Management  
**Priority:** High  
**Estimated Time:** [X] hours

---

## Task Summary
[One sentence description of the feature flag system]

## Feature Flag Types

| Type | Use Case | Evaluation |
|------|----------|------------|
| Release | Enable/disable features | Boolean |
| Experiment | A/B testing | Percentage |
| Operational | Kill switches | Boolean |
| Permission | User-specific | Rule-based |

## Implementation

### Flag Structure
```typescript
interface FeatureFlag {
  key: string;           // Flag identifier
  enabled: boolean;       // Global toggle
  rules: Rule[];         // Targeting rules
  rollout: number;       // Percentage (0-100)
  variants: string[];   // Multi-variant support
}
```

### Evaluation
```typescript
async function isEnabled(
  flagKey: string, 
  userId: string
): Promise<boolean> {
  const flag = await getFlag(flagKey);
  
  if (!flag.enabled) return false;
  if (flag.rollout < 100 && !isInRollout(userId, flag.rollout)) {
    return false;
  }
  
  return evaluateRules(flag.rules, userId);
}
```

## SDK Integration

- [ ] Backend SDK: [LaunchDarkly/Split/Flagsmith]
- [ ] Frontend SDK: [SDK name]
- [ ] Edge/CDN: [Integration method]

## Best Practices

- [ ] Meaningful flag names
- [ ] Description for each flag
- [ ] Owner assigned
- [ ] Rollout plan documented
- [ ] Cleanup old flags

---

**Created:** [Date]
**Task ID:** [TASK-FLAG-XXXX]