---
name: fix
description: Use when you have lint errors, formatting issues, or before committing code to ensure it passes CI.
---

# Fix Lint + Formatting

## Trigger

Error lint/format atau cek pre-commit -> gunakan.

## Flow

1. `yarn prettier` -> format file yang berubah.
2. `yarn linc` -> inspeksi sisa lint.
3. Fix lint sebelum commit; laporkan sisa yang manual.

## Hindari

- Scope salah -> `yarn prettier` hanya menarget file yang berubah.
- Abaikan `yarn linc` -> CI gagal.
