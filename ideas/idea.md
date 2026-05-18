# Brief 1
**Project Memory** — a `.project/` folder in your repo that traces the full chain from product description down to code, so agents always know what exists and why.

```
Product Description (prose)
  → Requirements (cited to paragraphs)
    → Features → Intents → Tasks
      → Code + Tests (linked via commit tags)
```

State lives in git. Agents tag commits with intent/task refs, the map builds itself. When the description changes, drift is detected and flagged — nothing breaks silently. A Docker service materializes everything into a queryable MCP so agents can ask "what implements X?" and get file paths back instantly, without reading the entire codebase.

The gap it fills: existing tools handle either code semantics (Aura, sem) or compliance traceability (Reqflow) — nothing connects product intent to implementation in an agent-native way.

# Brief 2
Here is a brief summary of the core idea we’ve landed on:

**The Core Concept: A Git-Native Semantic Control Plane**
You are building an architecture that bridges the gap between high-level product intent and low-level code implementation, designed specifically to make AI agents highly effective within a repository. Instead of relying on disconnected documentation or LLM hallucination, the repository itself becomes a queryable, self-updating graph of intent.

**1. The Semantic Hierarchy**
Everything lives in a version-controlled `.project/` directory, following a strict top-down structure:

* **Product Description (Prose):** The human-readable vision.
* **Requirements (YAML):** Structured rules extracted from the prose.
* **Features (YAML):** Deliverable capabilities satisfying requirements.
* **Intents (YAML):** Technical or design decisions driving the features.
* **Tasks (YAML):** Concrete units of work.
* **Implementation (Code/Tests):** The actual codebase.

**2. Git as the Engine**
You do not use an external database for state. State transitions (like moving a task to `done`) happen by moving files in the repo. Links between code and intents are forged mechanically via commit metadata (e.g., an agent commit explicitly tags the intent and the touched files).

**3. The Agent Interface (MCP Layer)**
A background service reads the `.project` files and Git commit history to compile a derived, queryable index (`map.json`). This is exposed to agents via a Model Context Protocol (MCP). Agents can instantly query "what files implement this intent?" without needing to scan the entire codebase.

**4. Handling "Drift" via Semantic Diffs**
Because natural language changes fluidly, you decouple the unstructured product prose from the structured requirements. When the product description is updated, an AI agent compares the new text against the existing requirements and generates a "reconciliation diff" report. A human then reviews this report to explicitly update the structured requirements, preventing silent context breaks.


# Brief 3

## Brief Summary

A git-native project memory system that connects product intent to implementation through a structured `.project/` hierarchy.

It links:

```text id="pr0ogk"
Product Description
→ Requirements
→ Features
→ Intents
→ Tasks
→ Code & Tests
```

using versioned files, citations, and commit references instead of a database.

The system mechanically derives traceability and drift detection from git history, allowing agents and developers to understand:

* what exists
* why it exists
* where it is implemented
* what changed

A lightweight query layer exposes this context through MCP/vector search so agents can retrieve full feature and implementation context directly from the repository.

The UI is secondary: mainly for exploration, reconciliation, and visualization. The core product is the git-native memory and query system itself.
