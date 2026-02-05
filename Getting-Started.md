# Getting Started

## How to Play

### 1. Select a Case
Browse the case grid and pick an incident that matches your experience level:
- 🟢 **Junior** - Great starting point, common bugs
- 🔵 **Mid** - Requires deeper system understanding
- 🟡 **Senior** - Complex distributed systems issues
- 🔴 **Principal** - Expert-level debugging challenges

### 2. Examine the Evidence
Each case starts with limited clues. Click **"Investigate More"** to reveal additional evidence:
- 📊 **Metrics** - Dashboards, graphs, numbers
- 📜 **Logs** - Error messages, stack traces
- 💻 **Code** - Source code snippets
- ⚙️ **Config** - Configuration files
- 💬 **Testimony** - What engineers observed

### 3. Chat with Detective Claude
Your AI mentor is there to help:
- Ask questions about the evidence
- Get hints without spoiling the answer
- Discuss theories and approaches

**Tip:** Detective Claude uses the Socratic method—asking questions to guide your thinking rather than giving answers directly.

### 4. Submit Your Diagnosis
When you think you've figured it out:
1. Type your diagnosis in the text area
2. Click "Submit Diagnosis"
3. Get feedback on whether you're correct, partially correct, or off-track

The system uses fuzzy matching—you don't need to use exact wording.

### 5. Learn from the Solution
After solving (or giving up), you'll see:
- **Root Cause** - Full explanation of what went wrong
- **Code Examples** - How to fix and prevent the issue
- **Educational Insights** - Key takeaways

---

## Tips for Success

1. **Read everything carefully** - Clues often have subtle hints
2. **Look for patterns** - What do the symptoms have in common?
3. **Consider the timeline** - When did things start going wrong?
4. **Think about what's working** - This often narrows down the cause
5. **Use the chat** - Detective Claude can point you in the right direction

---

## Running Locally

```bash
git clone https://github.com/davidagustin/backend-engineer-detective.git
cd backend-engineer-detective
npm install
npm run dev
```

Open http://localhost:8787
