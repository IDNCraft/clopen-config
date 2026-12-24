---
name: find-skills
description: Use when the user asks how to do a task and may benefit from an installable skill, asks to find a skill, or wants to extend the agent's capabilities.
---

# Temukan Skills

Discover/install open agent skills.

## Gunakan Saat

- User bertanya cara melakukan X yang umum/spesifik.
- User bertanya `find a skill for X` / `is there a skill for X`.
- User menginginkan tools/templates/workflows atau ekstensi agent.

## CLI

- `npx skills find [query]` -> search.
- `npx skills add <package>` -> install.
- `npx skills check` -> cek update.
- `npx skills update` -> update semua.
- Browse -> https://skills.sh/

## Flow

1. Identifikasi domain + task persis + kemungkinan ketersediaan skill.
2. Search dengan query yang targeted:

```bash
npx skills find [query]
```

3. Sajikan nama/tujuan/perintah install/link `skills.sh`.
4. User konfirmasi -> install:

```bash
npx skills add <owner/repo@skill> -g -y
```

`-g` -> user-global; `-y` -> lewati konfirmasi.

## Query Map

| Domain | Queries |
|---|---|
| Web | react, nextjs, typescript, css, tailwind |
| Test | testing, jest, playwright, e2e |
| DevOps | deploy, docker, kubernetes, ci-cd |
| Docs | docs, readme, changelog, api-docs |
| Quality | review, lint, refactor, best-practices |
| Design | ui, ux, design-system, accessibility |

## Aturan Search

- Query spesifik > luas: `react testing` > `testing`.
- Tanpa hasil -> sinonim: deploy -> deployment/ci-cd.
- Cek sumber trusted/populer: `vercel-labs/agent-skills`, `ComposioHQ/awesome-claude-skills`.

## Tanpa Hasil

Nyatakan tidak ada match -> tawarkan bantuan langsung -> sarankan:

```bash
npx skills init my-xyz-skill
```
