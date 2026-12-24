# Hero Pattern: Terminal Intro

> **Category**: Developer CLI / SDK / APIs / Open Source
> **Classification**: Code-First Interactive Terminal Hero
> **Key Signature**: Central command-line interface with one-click copy install command, real-time typing output, and zero marketing fluff.

---

## 1. Overview & Ideal Use Case

### When to Use

- Developer tools, CLI libraries, npm/cargo packages, database engines, and headless APIs.
- Products where the primary conversion is running an install command (`npx`, `curl`, `brew`, `cargo`).
- Audiences of senior software engineers who trust code over marketing copy.

---

## 2. Layout & Wireframe Architecture

### Desktop Layout (1280px Grid)

```text
+----------------------------------------------------------------------------------+
|                                    CENTERED                                      |
|                                                                                  |
| H1: The command line for agentic workflows.                                      |
| Subhead: A single binary to scaffold, isolate, test, and ship autonomous         |
|          coding agents straight from your local terminal.                        |
|                                                                                  |
| +------------------------------------------------------------------------------+ |
| | Terminal Header: ● ● ●  bash — trylle ship                    [Copy]         | |
| +------------------------------------------------------------------------------+ |
| | $ curl -fsSL https://trylle.sh/install | bash                                | |
| | > Downloading trylle v2.4.0 (darwin-arm64)... 100%                           | |
| | > Verifying sha256 checksum: 8f1a...c93b [OK]                                | |
| | $ trylle init --agent swarm-lead                                             | |
| | > Git repository recognized: git@github.com:acme/core.git                    | |
| | > Branch isolated: trylle/swarm-lead-sandbox                                 | |
| | [OK] Agent swarm ready. Run `trylle prompt "fix memory leak"` to ship.       | |
| +------------------------------------------------------------------------------+ |
|                                                                                  |
| Works on macOS, Linux, and WSL2 • Read 2-minute quickstart →                     |
+----------------------------------------------------------------------------------+
```

### Mobile Collapse Strategy

- Terminal container scales to 100% width with `overflow-x-auto`.
- Monospace font size steps down to 12px for small mobile screens.
- Copy button remains anchored on the top right with text label.

---

## 3. Visual Tokens & Craft

- **Terminal Surface**: `oklch(0.141 0.005 285.823)` with 1px border `rgba(255,255,255,0.1)`, radius `14px`, specular card shadow.
- **Accent Syntax**:
  - Prompt `$`: `#0071e3` (Blue).
  - Success `[OK]`: `oklch(0.627 0.194 149.214)` (Green/emerald-400).
  - Output lines: `text-white/40` to `text-white/60`.
- **Header Bar**: 3 dot circles `bg-white/20`, title "bash — trylle ship" in mono `text-white/50`, Copy button with text label and instant "Copied!" feedback state.
- **Footer Pills**: Mono text `text-white/50`, quickstart link in `#0071e3`.

---

## 4. Runnable HTML Demo Component

The actual HTML demo implements:

- Background: `holographic-wave` CSS class (`ASSETS/CSS/holographic-wave.css`)
- No open source pill badge at top
- H1: "The command line for agentic workflows."
- Subhead about single binary to scaffold, isolate, test, and ship
- Terminal window with:
  - Header: 3 dots + "bash — trylle ship" + Copy button (text only)
  - Two command sequences: curl install + trylle init
  - Output showing download, checksum verification, git recognition, branch isolation
  - Success message with emerald color
- Footer with platform support text and quickstart linkection>

```
