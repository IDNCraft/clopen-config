# Hero Pattern: Agent Orchestration

> **Category**: Multi-Agent Systems / AI Workflows / Distributed Pipelines
> **Classification**: Interactive Node Graph & Pipeline Hero
> **Key Signature**: Visual DAG (Directed Acyclic Graph) showing autonomous agent nodes collaborating in real-time with pulsing connection lines and status badges.

---

## 1. Overview & Ideal Use Case

### When to Use

- Multi-agent platforms, autonomous swarms, workflow automation engines, and event-driven AI pipelines.
- Products where the primary differentiator is how multiple specialized agents communicate and hand off tasks.

---

## 2. Layout & Wireframe Architecture

### Desktop Layout (1280px Grid)

```text
+----------------------------------------------------------------------------------+
| LEFT (5/12 cols):                           | RIGHT (7/12 cols):                 |
|                                             |                                    |
| H1: Coordinate swarms of                    | +--------------------------------+ |
| agents with deterministic                   | | PIPELINE: #pipeline-8821       | |
| precision.                                  | | SYNCHRONIZED (0.04s)           | |
|                                             | +--------------------------------+ |
| Body: Orchestrate research, code editing,   | +--------------------------------+ |
| and testing agents in synchronized parallel | | [P1: Task Router & Planner]    | |
| Git worktrees without race conditions       | | dispatching subtasks...        | |
| or hallucinated drifts.                     | | [DISPATCHED]                   | |
|                                             | +--------------------------------+ |
| [Launch Agent Swarm] [Architecture Specs]   |        │ (gradient connector)      |
|                                             |        ▼                         |
| ● 34,120 active worker nodes                | +----------------+ +-----------+ |
|   processing tasks                          | | [C1: Coder TS] | | [T1: Test]| |
|                                             | | feat/ast-index | | 24/24 pass| |
+----------------------------------------------------------------------------------+
|        │                                     |        │                         |
|        ▼                                     |        ▼                         |
|                                             +--------------------------------+ |
|                                             | [D1: CI/CD Deployer]            | |
|                                             | Ready to merge into origin/main | |
|                                             | [Merge PR]                      | |
|                                             +--------------------------------+ |
+----------------------------------------------------------------------------------+
```

### Mobile Collapse Strategy

- Left column copy remains priority.
- Right DAG collapses into an animated vertical node progression timeline with active step highlight.

---

## 3. Visual Tokens & Craft

- **Background**: `aurora-veil` CSS class (`ASSETS/CSS/aurora-veil.css`).
- **Node Cards**: Background `oklch(0.141 0.005 285.823)`, radius `10px`, border `1px solid rgba(255,255,255,0.08)`.
- **Connector Lines**: Gradient div connectors (`from-blue-500 to-white/20`, `from-white/20 to-emerald-500`).
- **Live Node Badge**: `oklch(0.627 0.194 149.214)` pulsing dot (`animate-pulse`) on active processing nodes.
- **Node ID Badges**: 32×32px rounded squares with colored backgrounds (blue-500/20, purple-500/20, amber-500/20, emerald-500/20).
