# Claude Code – Agentic Loop Summary

## The Agentic Loop (5 Steps)

1. **Prompt** → You enter a task
2. **Gather Context** → Claude interacts with the model; gets text or a tool call back
3. **Take Action** → Edits a file, runs a command, calls a tool
4. **Verify Results** → Did it achieve the goal?
5. **Loop or Finish** → ✅ Done → waits for next prompt | ❌ Not done → loops back and retries

> 💡 You can **interrupt, add context, or steer** Claude at any point in the loop.

---

## Context Window
- Claude's **working memory** — holds conversation, file contents, command outputs
- When limit is hit → **Auto-compacts** (summarizes/removes non-essential content)
- Keeps context at a usable size automatically — no manual intervention needed

---

## Tools — The Backbone of Agents

| Without Tools | With Tools |
|---|---|
| Text in → Text out only | Text in → Execute actions → Text out |
| Passive assistant | Active agent |

**Examples:** File-reading tool · Web search tool · Code execution tool

> Claude uses **semantic understanding** to decide *when* to call a tool and *how* to use its output.

---

## Permission Modes

| Mode | Behavior | Risk Level |
|---|---|---|
| **Default** | Asks before editing files OR running commands | 🟢 Safest |
| **Auto-accept** | Edits files without asking; commands still need approval | 🟡 Moderate |
| **Plan Mode** | Read-only first — builds a plan before any action | 🟢 Safest for big tasks |

> ⚠️ Skipping permissions = harder to catch mistakes before they happen. Use with caution.

---

## What Makes Claude Code Different from a Chat Window?

| Chat (Claude.ai) | Claude Code |
|---|---|
| Text in → Text out | Text in → Act → Verify → Loop |
| No file/terminal access | Full codebase + terminal access |
| One-shot response | Agentic loop until goal is complete |
| No tools | Tools are the core mechanism |