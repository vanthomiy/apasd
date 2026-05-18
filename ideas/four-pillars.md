Clean four-pillar structure. This is a solid product scope.

---

## APASD — Four Pillars

### Design
Define and structure product intent formally.
- Product description → requirements → features → intents → tasks
- Formal document schemas with enforced syntax
- Citation and reference system (paragraph IDs, cross-links)
- CLI tooling to create, validate, and link artifacts
- Drift detection when documents change
- Scope rules: what a valid intent looks like, what a task must contain

### Observe
Make everything instantly queryable.
- Full index of the graph (Qdrant / vector store)
- Local LLM integration — ask "what is the current state of auth?" and get a grounded answer from the graph, not hallucination
- MCP tools for: feature briefs, task context, implementation lookup, test coverage status
- Onboarding queries: "what should I know to work on billing?"
- Always derived from live graph, never stale docs

### Implement
Agent execution layer.
- Agents receive tasks with full context (intent, constraints, related files, existing coverage)
- Enforced commit convention so code auto-links back to tasks/intents
- MCP tools for reading task scope, writing implementation status
- Works like Copilot / Claude Code but scoped and structured by APASD context

### Manage
Orchestration and automation. *(future)*
- Schedule and trigger agent runs
- Define automation rules: "when task T-xx is merged, trigger T-xy"
- Improvement cycles: detect gaps, propose next actions
- Policy layer: what agents are allowed to touch, in what order

---

## How they connect

```
Design  →  defines the graph
Observe →  indexes and serves the graph
Implement → executes against the graph, writes back
Manage  →  orchestrates when and how execution happens
```

Each pillar has its own MCP surface but shares one underlying `.project/` graph. The CLI is the entry point for Design. The local LLM is the interface for Observe. Agents are the interface for Implement. Manage is the scheduler on top of all three.