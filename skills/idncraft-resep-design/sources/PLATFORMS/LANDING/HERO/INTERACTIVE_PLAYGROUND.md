# Hero Pattern: Interactive Playground

> **Category**: Developer Tools / Sandbox SDKs / AI Models / Component Libraries
> **Classification**: Hands-On Code & Live Preview Sandbox Hero
> **Key Signature**: Side-by-side interactive code playground allowing immediate input manipulation and live rendering directly inside the hero.

---

## 1. Overview & Ideal Use Case

### When to Use

- UI libraries, API endpoints, prompt playgrounds, and visual SDKs.
- When enabling the visitor to "touch" and execute the product instantly delivers higher conversion than any reading material.

---

## 2. Layout & Wireframe Architecture

### Desktop Layout (1280px Grid)

```text
+----------------------------------------------------------------------------------+
| Top Bar: Headline & One-Line Value Proposition                                   |
| H1: Test the agent execution engine right now.                                   |
|                                                                                  |
| +------------------------------------------------------------------------------+ |
| | [Tab: TypeScript] [Tab: Python] [Tab: cURL]            [Run Live -> Shift+Ent]| |
| +------------------------------------+-----------------------------------------+ |
| | // Interactive Code Editor         | // Live Output Terminal                 | |
| | import { AgentSwarm } from 'trylle'| > Connecting to sandbox...              | |
| | const swarm = new AgentSwarm({     | > Agent initialized in 18ms.            | |
| |   model: 'gemini-flash',           | > Generating test suite: PASS (12/12)   | |
| |   tools: ['git', 'shell']          | [Success] Pull request #89 opened.      | |
| | });                                |                                         | |
| | await swarm.ship('fix auth bug');  |                                         | |
| +------------------------------------+-----------------------------------------+ |
|                                                                                  |
| [Variant 4: Clone Sandbox Starter]              [Variant 2: View NPM Package]    |
+----------------------------------------------------------------------------------+
```

### Mobile Collapse Strategy

- Editor and preview collapse into a tabbed switcher (`Editor` / `Result`).
- Code lines wrap or scroll horizontally without distorting page width.

---

## 3. Visual Tokens & Craft

- **Editor Frame**: Background `oklch(0.141 0.005 285.823)`, radius `14px`, hairline border `1px solid rgba(255,255,255,0.08)`.
- **Specular Bevel**: `inset 0 1px 0 rgba(255,255,255,0.06)`.
- **Run Button**: Variant 4 green button with keyboard shortcut hint badge.
