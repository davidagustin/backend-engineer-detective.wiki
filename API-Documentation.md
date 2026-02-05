# API Documentation

The Backend Engineer Detective exposes a REST API for all game interactions.

**Base URL:** `https://backend-engineer-detective.davidsyagustin.workers.dev`

---

## Endpoints

### List All Cases

```http
GET /api/cases
```

Returns a summary of all 16 cases with metadata (no clues or solutions).

**Response:**
```json
[
  {
    "id": "database-disappearing-act",
    "title": "The Database Disappearing Act",
    "subtitle": "Users vanish mid-session, but the database seems fine",
    "difficulty": "mid",
    "category": "database"
  },
  ...
]
```

---

### Get Case Details

```http
GET /api/cases/:id?clues=N
```

Returns case details with progressively revealed clues.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string | Yes | Case ID (e.g., `database-disappearing-act`) |
| `clues` | number | No | Number of clues to reveal (default: 2, max: all clues) |

**Response:**
```json
{
  "id": "database-disappearing-act",
  "title": "The Database Disappearing Act",
  "subtitle": "Users vanish mid-session, but the database seems fine",
  "difficulty": "mid",
  "category": "database",
  "crisis": {
    "description": "User sessions are randomly terminating...",
    "impact": "Customer support tickets up 500%...",
    "timeline": [
      { "time": "9:00 AM", "event": "Normal traffic begins", "type": "normal" },
      { "time": "9:45 AM", "event": "First reports of disconnections", "type": "warning" },
      ...
    ]
  },
  "symptoms": {
    "working": ["Database queries return correct data", ...],
    "broken": ["Random session terminations", ...]
  },
  "clues": [
    {
      "id": 1,
      "title": "Error Logs",
      "type": "logs",
      "content": "```\n[ERROR] Connection pool exhausted...\n```",
      "hint": "Notice the timing pattern"
    },
    ...
  ],
  "totalClues": 7
}
```

**Note:** The `clues` array only contains clues up to the requested count. `totalClues` shows how many exist.

---

### Submit Diagnosis

```http
POST /api/cases/:id/check
Content-Type: application/json
```

Submit a diagnosis guess for evaluation.

**Request Body:**
```json
{
  "diagnosis": "connection pool exhaustion due to unreleased connections",
  "attemptCount": 1,
  "cluesRevealed": 4
}
```

**Response (Correct):**
```json
{
  "result": "correct",
  "matchedKeywords": ["connection pool", "exhaustion", "unreleased"],
  "message": "🎉 Case Closed! You've identified the root cause.",
  "solution": {
    "diagnosis": "Connection pool exhaustion...",
    "rootCause": "The application was acquiring connections...",
    "codeExamples": [...],
    "prevention": [...],
    "educationalInsights": [...]
  }
}
```

**Response (Partial):**
```json
{
  "result": "partial",
  "matchedKeywords": ["connection pool"],
  "message": "🔍 You're on the right track! You've identified part of the issue...",
  "hint": "Think about what happens to connections after use..."
}
```

**Response (Incorrect):**
```json
{
  "result": "incorrect",
  "matchedKeywords": [],
  "message": "Not quite. Review the clues again...",
  "hint": "Look at the error patterns in the logs..."
}
```

---

### Get Full Solution

```http
GET /api/cases/:id/solution
```

Returns the complete solution (use after solving or giving up).

**Response:**
```json
{
  "diagnosis": "Connection pool exhaustion due to unreleased connections",
  "rootCause": "The application was acquiring database connections but not releasing them...",
  "codeExamples": [
    {
      "lang": "javascript",
      "description": "Problematic code",
      "code": "async function getUser(id) {\n  const conn = await pool.acquire();\n  return conn.query('SELECT * FROM users WHERE id = ?', [id]);\n  // Connection never released!\n}"
    },
    {
      "lang": "javascript",
      "description": "Fixed code with try/finally",
      "code": "async function getUser(id) {\n  const conn = await pool.acquire();\n  try {\n    return await conn.query('SELECT * FROM users WHERE id = ?', [id]);\n  } finally {\n    conn.release(); // Always release!\n  }\n}"
    }
  ],
  "prevention": [
    "Always use try/finally or connection wrappers",
    "Set connection pool timeouts",
    "Monitor active connection counts"
  ],
  "educationalInsights": [
    "Connection pools prevent the overhead of creating new connections...",
    ...
  ]
}
```

---

### Chat with AI Detective

```http
POST /api/chat
Content-Type: application/json
```

Chat with the AI mentor. Supports Server-Sent Events (SSE) streaming.

**Request Body:**
```json
{
  "messages": [
    { "role": "user", "content": "What pattern do you see in the error logs?" }
  ],
  "caseContext": {
    "caseId": "database-disappearing-act",
    "cluesRevealed": 3
  }
}
```

**Parameters:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `messages` | array | Yes | Chat history in OpenAI format |
| `caseContext` | object | No | Current case context for focused help |
| `caseContext.caseId` | string | No | ID of the case being investigated |
| `caseContext.cluesRevealed` | number | No | How many clues the user has seen |

**Response:** Server-Sent Events stream

```
data: {"response":"Hmm, "}
data: {"response":"interesting "}
data: {"response":"pattern..."}
data: [DONE]
```

**Without Case Context:**
If `caseContext` is omitted, the AI provides general backend engineering guidance.

---

## Error Responses

All endpoints return standard error format:

```json
{
  "error": "Case not found: invalid-case-id"
}
```

**HTTP Status Codes:**

| Code | Meaning |
|------|---------|
| 200 | Success |
| 400 | Bad request (invalid parameters) |
| 404 | Case not found |
| 500 | Server error |

---

## CORS

The API allows cross-origin requests from any domain:

```
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, POST, OPTIONS
Access-Control-Allow-Headers: Content-Type
```

---

## Rate Limits

The AI chat endpoint is subject to Cloudflare Workers AI rate limits. For high-volume usage, consider implementing client-side rate limiting.

---

## Example: Full Investigation Flow

```javascript
// 1. List cases
const cases = await fetch('/api/cases').then(r => r.json());

// 2. Start investigating a case (2 clues)
let caseData = await fetch('/api/cases/database-disappearing-act?clues=2')
  .then(r => r.json());

// 3. Reveal more clues
caseData = await fetch('/api/cases/database-disappearing-act?clues=4')
  .then(r => r.json());

// 4. Chat with AI for hints
const response = await fetch('/api/chat', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    messages: [{ role: 'user', content: 'What should I look for?' }],
    caseContext: { caseId: 'database-disappearing-act', cluesRevealed: 4 }
  })
});

// 5. Submit diagnosis
const result = await fetch('/api/cases/database-disappearing-act/check', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    diagnosis: 'connection pool exhaustion',
    attemptCount: 1,
    cluesRevealed: 4
  })
}).then(r => r.json());

// 6. If correct, solution is included. Otherwise, get it explicitly:
if (result.result !== 'correct') {
  const solution = await fetch('/api/cases/database-disappearing-act/solution')
    .then(r => r.json());
}
```
