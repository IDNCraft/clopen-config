---
name: code-consistency
description: Use when writing or reviewing code to maintain project-wide consistency in naming, imports, file structure, and implementation patterns.
---

# Konsistensi Kode

## Inti

- Repo yang sudah ada -> cerminkan style lokal; jangan memaksakan pattern.
- Repo baru -> default framework + best practice.
- Bahasa campuran -> konvensi per ekstensi file.

## Naming + Layout

### Go

- Exported -> PascalCase; unexported -> camelCase.
- Tanpa classes -> structs/interfaces.
- Caps akronim: `HTTP`, `URL`, `ID`; fields: `httpClient`, `urlParser`.
- File -> `snake_case.go`; packages -> lowercase satu kata.
- Imports -> std, external, internal; grup dipisah blank-line.

### TypeScript / JavaScript

- Class/type -> PascalCase; fn/var -> camelCase.
- Konstanta sejati saja -> `UPPER_SNAKE_CASE`.
- Component -> kebab-case; util -> camelCase.
- Imports -> external, internal, relative; tanpa unused.
- File/fn React -> PascalCase.

### Python

- Class -> PascalCase; fn/var -> `snake_case`; private -> `_internal`.
- Konstanta -> `UPPER_SNAKE_CASE`.
- File -> `snake_case.py`; imports -> stdlib, third-party, local; utamakan absolute.

### Rust

- Type/trait -> PascalCase; fn/var/file -> `snake_case`.
- Konstanta/static -> `UPPER_SNAKE_CASE`.
- Imports -> std, external, crate; group + sort.

## Patterns

- DRY -> ekstrak fn/util/helper bersama.
- Satu fn/unit -> satu concern.
- Operasi fallible -> handle err.
- Debug -> repro -> isolate -> understand -> hypothesize -> verify -> fix.
- Refactor -> satu perubahan -> lint/typecheck -> behavior tidak berubah.
- Trigger refactor -> DRY, 200+ baris, logic oversized, type longgar/hilang.

## Security

- Input -> validasi server-side.
- Secrets -> jangan pernah hardcode.
- Logs -> jangan pernah password/token/PII.
