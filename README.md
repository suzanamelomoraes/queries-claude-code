# Queries — Claude Code

E-commerce data utilities project that exposes query functions over a SQLite database. Written in TypeScript, with all queries living under `src/queries/`.

This repository is part of the **Claude Code Action** course and is used as a hands-on playground for learning **Claude Code hooks** — what they are, what problems they solve, and how to build them.

## Project Structure

```
.
├── .claude/
│   ├── settings.example.json   # Reference hook configuration
│   └── settings.local.json     # Active local hook configuration
├── hooks/
│   ├── read_hook.js            # PreToolUse  → guards Read on sensitive files
│   ├── query_hook.js           # PreToolUse  → detects duplicate queries
│   └── tsc.js                  # PostToolUse → runs TypeScript type-check
├── src/
│   ├── main.ts                 # Entry point
│   ├── schema.ts               # SQLite schema definitions
│   └── queries/                # All query modules live here
└── scripts/
    └── init-claude.js
```

## Database Schema

The SQLite database backs a complete e-commerce system:

- `customers`, `addresses`, `customer_segments`, `customer_activity_log`
- `products`, `categories`, `inventory`, `warehouses`
- `orders`, `order_items`
- `reviews`
- `promotions`

See `src/schema.ts` for the full definition.

## Getting Started

### Prerequisites

- Node.js (project uses ESM, `"type": "module"`)
- `npm`
- `jq` available on `PATH` (used by some hooks for JSON logging)

### Install

```bash
npm run setup
```

This runs `npm install` and the `scripts/init-claude.js` initialization script.

### Run the SDK example

```bash
npm run sdk
```

## Working with Queries

All query functions return Promises and follow the same patterns:

- Single-record reads use `db.get()`
- Multi-record reads use `db.all()`
- Always use parameterized queries to prevent SQL injection
- Errors are surfaced by rejecting the Promise

```ts
export function getCustomerByEmail(db: Database, email: string): Promise<any> {
  const query = `SELECT * FROM customers WHERE email = ?`;
  return new Promise((resolve, reject) => {
    db.get(query, [email], (err, row) => {
      if (err) reject(err);
      else resolve(row);
    });
  });
}
```

> All database query functions must live under `./src/queries`.

---

## About this project — Claude Code Action course

This repo accompanies the **Claude Code Action** course. The focus is learning **hooks** in Claude Code: small scripts the Claude Code harness runs around tool calls so you can observe, validate, transform, or block what the assistant is about to do (or has just done).

### What are hooks?

A hook is a shell command configured in `.claude/settings*.json` that the harness invokes at a defined lifecycle point. Each hook receives the tool invocation as JSON on `stdin`, and signals back through:

- **exit code `0`** — allow / continue
- **exit code `2`** — block the tool call and return `stderr` to Claude as feedback
- any other non-zero — surface an error

The lifecycle points used in this project are:

- **`PreToolUse`** — runs _before_ a tool executes. Ideal for permission checks and policy enforcement (you can stop the call entirely).
- **`PostToolUse`** — runs _after_ a tool executes. Ideal for validation, formatting, and logging based on the tool's actual result.

### What problem do hooks solve?

LLM-driven coding agents are powerful but non-deterministic. Hooks are the deterministic guardrails around them: they let you express rules ("never read secrets", "don't duplicate query functions", "the code must type-check after every edit") as code rather than as prompt instructions you hope the model will follow. Hooks run every time, regardless of how the model is feeling that turn.

### Hooks included in this project

#### 1. `hooks/read_hook.js` — block reads of `.env` (PreToolUse on `Read`)

Reads the tool input from `stdin`, extracts the target path, and exits with code `2` if it contains `.env`. The error message is shown to Claude, which then knows to back off.

**Problem it solves:** the model can be easily prompted — directly or indirectly — into reading sensitive files. A prompt-only rule ("don't read secrets") is best-effort. A hook makes it impossible.

#### 2. `hooks/query_hook.js` — prevent duplicate queries (PreToolUse on `Write`/`Edit`/`MultiEdit`)

When Claude tries to write or edit a file inside `src/queries/`, this hook spawns a sub-agent via the **Claude Agent SDK** (`@anthropic-ai/claude-agent-sdk`) to review the proposed change against the existing query files. If the sub-agent finds that the new function duplicates or could be expressed via an existing one, the hook exits with code `2` and returns the reviewer's feedback, blocking the write.

**Problem it solves:** as a codebase grows, agents tend to add near-duplicate helpers because they don't fully scan existing utilities. This hook offloads "is there already a function that does this?" to a deterministic pre-write review, keeping the query layer DRY.

#### 3. `hooks/tsc.js` — type-check after every edit (PostToolUse on `Write`/`Edit`/`MultiEdit`)

After any write/edit to a `.ts`/`.tsx` file, this hook runs the TypeScript compiler in `noEmit` mode against `tsconfig.json`. If diagnostics are found, it exits `2` and returns the formatted errors so Claude can fix them in the next turn.

**Problem it solves:** the model sometimes writes code that _looks_ right but doesn't compile. Running `tsc` automatically after each edit closes the loop — Claude finds out immediately and self-corrects, without the user playing compiler.

#### 4. JSON logging hooks (Pre/PostToolUse, matcher `*`)

Two inline hooks pipe every tool invocation through `jq` into `pre-log.json` and `post-log.json`. They aren't blocking — they're observability.

**Problem it solves:** when something goes wrong (or when you're learning what hook payloads even look like), you need a record. These give you the exact JSON the harness handed each hook.

### Configuration

Hooks are wired up in `.claude/settings.local.json`. A clean reference version is checked in as `.claude/settings.example.json` — copy it to `settings.local.json` and adjust paths if you fork the project.

---

## The Claude Agent SDK

Alongside hooks, this project also explores the **Claude Agent SDK** (`@anthropic-ai/claude-agent-sdk`, formerly published as `@anthropic-ai/claude-code`). The SDK is the programmatic counterpart to the Claude Code CLI: it lets you spawn a Claude agent from your own code, hand it a prompt, and stream back the messages it produces — including tool calls, tool results, and the final answer.

### What it solves

The CLI is great when a human is at the keyboard. The SDK is what you use when you want Claude to be one step inside _another_ program — for example, a script, a test harness, a CI job, or, as in this repo, a **hook** that needs Claude's judgment to make a decision. It gives you:

- a `query({ prompt, options })` function that returns an async iterator of messages
- fine-grained control over `allowedTools`, working directory, model, and other agent options
- the same tool ecosystem the CLI uses (Read, Edit, Bash, etc.), gated by permission

By default the SDK runs with **read-only** permissions — you must opt in to anything that mutates state, either by passing `allowedTools` to the call or by configuring `.claude/settings.json`.

### `sdk.ts` in this project

`sdk.ts` is a minimal example showing how to invoke the SDK directly:

```ts
import { query } from "@anthropic-ai/claude-agent-sdk";

const prompt = "";

for await (const message of query({
  prompt,
  options: {
    allowedTools: ["Edit"],
  },
})) {
  console.log(JSON.stringify(message, null, 2));
}
```

It calls `query()` with an (empty) prompt and explicitly grants the `Edit` tool, then iterates over every message the agent emits and prints it as JSON. Fill in `prompt` with whatever task you want the agent to perform.

Run it with:

```bash
npm run sdk
```

This is the same primitive used inside `hooks/query_hook.js`, where the SDK is called from a hook to launch a sub-agent that reviews proposed query changes for duplication — a good example of hooks and the SDK composing together.
