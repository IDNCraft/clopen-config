---
name: plannotator-review
description: Use when reviewing current worktree changes or a pull request in Plannotator's browser-based code review UI and acting on the returned feedback.
disable-model-invocation: true
---

# Plannotator Review

Gunakan skill ini bila user ingin me-review current code changes di Plannotator alih-alih membaca diff inline.

Jalankan:

```bash
plannotator review [optional-pr-url]
```

Perilaku:

1. Luncurkan command dengan Bash.
2. Tunggu hingga selesai.
3. Bila mengembalikan feedback atau annotations, tanggapi di conversation yang sama.
4. Bila mengembalikan approval/message gaya LGTM, akui review passed dan lanjutkan.

Jangan minta user copy shell commands ke chat. Jalankan command sendiri.
