# Adding New Cases

Want to contribute a new detective case? This guide walks you through creating a case from real-world incident experience.

---

## Case Structure

Each case is a TypeScript file in `src/cases/data/` that exports a `DetectiveCase` object.

### Required Fields

```typescript
import { DetectiveCase } from '../../types';

export const myNewCase: DetectiveCase = {
  id: 'my-case-id',           // URL-safe slug
  title: 'The Case Title',     // Dramatic title
  subtitle: 'Brief teaser',    // One-line hook
  difficulty: 'mid',           // junior | mid | senior | principal
  category: 'database',        // database | caching | networking | auth | memory | distributed

  crisis: { ... },
  symptoms: { ... },
  clues: [ ... ],
  solution: { ... }
};
```

---

## Crafting the Crisis

The crisis sets the scene. Make it feel like a real incident.

```typescript
crisis: {
  description: `
    It's Monday morning and your monitoring is lighting up. Users are reporting
    that their shopping carts are empty when they return to checkout. The
    e-commerce team is panicking—Black Friday is in 3 days.
  `,
  impact: `
    Cart abandonment up 400%, potential revenue loss of $2M/day,
    customer support overwhelmed with tickets.
  `,
  timeline: [
    { time: '6:00 AM', event: 'Deployment of cart service v2.3', type: 'normal' },
    { time: '6:15 AM', event: 'First cart loss reports', type: 'warning' },
    { time: '6:45 AM', event: 'Reports escalate to 50/minute', type: 'critical' },
    { time: '7:00 AM', event: 'Emergency war room opened', type: 'critical' },
  ]
}
```

**Timeline Types:**
- `normal` - Routine events (deployments, traffic patterns)
- `warning` - First signs of trouble
- `critical` - Major impact events

---

## Defining Symptoms

Symptoms guide investigation. Include both **working** and **broken** aspects.

```typescript
symptoms: {
  working: [
    'Adding items to cart works',
    'Database shows cart data exists',
    'API responses are fast',
    'No errors in application logs'
  ],
  broken: [
    'Cart appears empty on page refresh',
    'Only affects some users',
    'Problem started after deployment',
    'Mobile app unaffected'
  ]
}
```

**Pro Tip:** "What's working" is often the biggest clue. If the database is fine but users see empty carts, the problem is likely in the caching or session layer.

---

## Creating Clues

Clues are revealed progressively. Order them from general to specific.

### Clue Types

| Type | Icon | Best For |
|------|------|----------|
| `metrics` | 📊 | Dashboards, graphs, numbers |
| `logs` | 📜 | Error messages, stack traces |
| `code` | 💻 | Source code snippets |
| `config` | ⚙️ | Configuration files |
| `testimony` | 💬 | What engineers observed |

### Example Clues

```typescript
clues: [
  {
    id: 1,
    title: 'Error Dashboard',
    type: 'metrics',
    content: `
## Error Rate by Service

| Service | Before | After |
|---------|--------|-------|
| cart-api | 0.1% | 0.1% |
| session-svc | 0.1% | 2.3% |
| db-cluster | 0.0% | 0.0% |
    `,
    hint: 'One service stands out...'
  },
  {
    id: 2,
    title: 'Session Service Logs',
    type: 'logs',
    content: `
\`\`\`
[WARN] Session cache miss for user_id=8472
[WARN] Falling back to database lookup
[ERROR] Session data schema mismatch: expected v2, got v1
[WARN] Session cache miss for user_id=9123
\`\`\`
    `,
    hint: 'Schema versions are mentioned...'
  },
  {
    id: 3,
    title: 'Recent Deployment Diff',
    type: 'code',
    content: `
\`\`\`diff
// session-serializer.js
- const SESSION_VERSION = 1;
+ const SESSION_VERSION = 2;

  function serialize(session) {
-   return JSON.stringify({ v: SESSION_VERSION, data: session });
+   return JSON.stringify({ v: SESSION_VERSION, data: session, ts: Date.now() });
  }
\`\`\`
    `,
    hint: 'What happens to sessions created before this change?'
  },
  {
    id: 4,
    title: 'DevOps Engineer Testimony',
    type: 'testimony',
    content: `
> "We use Redis for session caching with a 24-hour TTL. The deployment
> went smoothly—zero errors during rollout. We did a rolling deploy
> across 20 pods over 10 minutes."
>
> — Jamie, DevOps Lead
    `,
    hint: 'What about sessions cached before the rollout?'
  }
]
```

### Clue Guidelines

1. **First 2 clues** should establish the problem without revealing the answer
2. **Middle clues** should narrow down the cause
3. **Final clues** should make the answer clear to an attentive reader
4. **Hints** should nudge without spoiling (optional)

---

## Writing the Solution

The solution explains everything and provides educational value.

```typescript
solution: {
  diagnosis: 'Session schema version mismatch after deployment',

  keywords: [
    'session', 'schema', 'version', 'mismatch',
    'cache', 'serialization', 'rolling deploy',
    'backward compatibility', 'TTL'
  ],

  rootCause: `
    The deployment changed the session serialization format from v1 to v2,
    but existing cached sessions still used v1 format. When the new code
    tried to deserialize old sessions, it failed silently and returned empty
    session data, causing carts to appear empty.

    The rolling deployment meant some pods were serving v2 while others served v1,
    creating a 10-minute window where session data could be written in either format.
  `,

  codeExamples: [
    {
      lang: 'javascript',
      description: 'Problematic deserializer',
      code: `function deserialize(data) {
  const parsed = JSON.parse(data);
  if (parsed.v !== SESSION_VERSION) {
    return {}; // Silent failure!
  }
  return parsed.data;
}`
    },
    {
      lang: 'javascript',
      description: 'Fixed with backward compatibility',
      code: `function deserialize(data) {
  const parsed = JSON.parse(data);

  // Handle all known versions
  switch (parsed.v) {
    case 2:
      return parsed.data;
    case 1:
      return migrateV1ToV2(parsed.data);
    default:
      logger.warn('Unknown session version', { version: parsed.v });
      return {};
  }
}`
    }
  ],

  prevention: [
    'Always maintain backward compatibility for cached data',
    'Use explicit version migration functions',
    'Consider cache invalidation during schema changes',
    'Test deployments with mixed-version traffic',
    'Add metrics for schema version mismatches'
  ],

  educationalInsights: [
    'Rolling deployments create temporary version heterogeneity',
    'Caches outlive deployments—24h TTL means 24h of old data',
    'Silent failures are debugging nightmares—fail loudly or migrate gracefully',
    'Mobile apps often use different session storage, explaining why they worked'
  ]
}
```

### Keywords for Matching

The `keywords` array enables fuzzy diagnosis matching. Include:
- Technical terms (cache, pool, connection)
- Symptoms (exhaustion, timeout, mismatch)
- Root causes (leak, race condition, TTL)
- Related concepts (rolling deploy, backward compatibility)

---

## Registering the Case

Add your case to `src/cases/index.ts`:

```typescript
import { myNewCase } from './data/17-my-new-case';

export const cases: Record<string, DetectiveCase> = {
  // ... existing cases
  [myNewCase.id]: myNewCase,
};
```

---

## Testing Your Case

1. Start dev server: `npm run dev`
2. List cases: `curl http://localhost:8787/api/cases`
3. View your case: `curl http://localhost:8787/api/cases/my-case-id?clues=3`
4. Test diagnosis matching:
   ```bash
   curl -X POST http://localhost:8787/api/cases/my-case-id/check \
     -H "Content-Type: application/json" \
     -d '{"diagnosis":"your expected answer keywords"}'
   ```
5. Verify solution: `curl http://localhost:8787/api/cases/my-case-id/solution`

---

## Case Quality Checklist

- [ ] **Realistic:** Based on actual production incidents
- [ ] **Educational:** Teaches a specific concept or pattern
- [ ] **Solvable:** Clues lead logically to the answer
- [ ] **Not Obvious:** Requires investigation, not just reading
- [ ] **Complete:** All fields filled, no placeholder text
- [ ] **Tested:** All API endpoints work correctly

---

## Difficulty Guidelines

| Level | Audience | Clue Count | Expected Time |
|-------|----------|------------|---------------|
| 🟢 Junior | 0-2 years exp | 5-6 | 5-10 min |
| 🔵 Mid | 2-5 years exp | 6-7 | 10-20 min |
| 🟡 Senior | 5-8 years exp | 7-8 | 20-30 min |
| 🔴 Principal | 8+ years exp | 8-10 | 30+ min |

---

## Submitting Your Case

1. Fork the repository
2. Create your case file in `src/cases/data/`
3. Register it in `src/cases/index.ts`
4. Update `README.md` case table
5. Submit a pull request

We'll review for quality, accuracy, and educational value. Thank you for contributing!
