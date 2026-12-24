---
name: design-ux
description: Use when an interactive UI feels difficult, confusing, or awkward to use, needs a usability audit, or is being prepared for release. Evaluate the rendered interface against usability heuristics; focus on behavior and usability, not visual polish alone.
---

# design-ux — audit usability (heuristic evaluation)
## Kapan Dipakai

Pakai skill ini saat butuh audit UX / usability — heuristic evaluation untuk UI INTERAKTIF (bukan sekadar poles visual). Load bersama desain saat UI terasa "nggak enak", "susah dipakai", sulit dipelajari, butuh tembok instruksi, atau sebelum ship tool/editor/app interaktif. Nilai UI HASIL RENDER terhadap Nielsen's 10 +...


Usability ≠ estetika. design-system/design-spatial bikin *tampil* benar; skill ini mengecek apakah first-timer bisa menyelesaikan task **tanpa diberi tahu caranya**. Pakai kapan pun UI "susah dipakai," butuh paragraf instruksi, atau sebelum ship apa pun yang interaktif.

## Rule 0 — fresh eyes, di artifact hasil render (warisan dari design-spatial §1)

**Jangan nilai sendiri.** Builder merasionalisasi UI-nya sendiri. Render UI *live* dalam **state first-load default** (bukan screenshot yang diatur manual), tangkap **interaction trace** dari task primer, dan minta **judge terpisah** (subagent/VLM yang TIDAK ikut membangun) untuk menilai. Daftar perubahan yang dideskripsikan bukan audit — audit adalah judge segar yang memburu apa yang *salah* di layar nyata.

## Prosedur

1. **Namai task primer** yang jadi alasan UI ada (mis. "trim klip lalu atur speed, lalu export"). Audit relatif terhadap ini, bukan terhadap keindahan abstrak.
2. **Render default state + trace task.** Screenshot UI first-load (lebar DAN sempit — overflow gate dari design-spatial §2). Lalu benar-benar jalankan task primer dan screenshot tiap langkah.
3. **Nilai setiap heuristic** (tabel di bawah) pada artifact: pass / violation, **severity** (blocker / major / minor), temuan yang *dilokasi spesifik*, dan fix konkret. Judge terpisah yang mengerjakan.
4. **Prioritaskan**: blocker → major → minor; kelompokkan fix yang menyentuh surface sama.
5. **Fix, lalu RE-RENDER dan RE-SCORE.** Jangan klaim fixed tanpa re-audit artifact baru (verify-outputs-rule).

## Heuristic — nilai tiap item (Nielsen's 10, 1994) + interaction add-ons

| # | Heuristic (Nielsen) | Yang dicek di UI INI |
|---|---|---|
| 1 | **Visibility of system status** | Setiap action ada feedback terlihat; state/selection/mode saat ini selalu legible; progres untuk op lambat. |
| 2 | **Match the real world** | Metafora & konvensi dikenal (mis. NLE: clips, trim handles, playhead) — bukan gesture bespoke yang harus dipelajari user. |
| 3 | **User control & freedom** | Undo/redo, cancel, jalan keluar jelas dari state mana pun; reversible by default. |
| 4 | **Consistency & standards** | Hal sama tampil/berperilaku sama; konvensi platform (⌘Z, Delete, drag-to-move) dihormati. |
| 5 | **Error prevention** | Invalid state dibuat mustahil; aksi destruktif dikonfirmasi atau trivially undoable. |
| 6 | **Recognition over recall** | Opsi/affordance **terlihat** — tanpa menghafal. *Tembok instruksi adalah kegagalan heuristic ini: jika harus menjelaskan scroll-to-zoom / drag-edge / double-click lewat prosa, affordance-nya hilang.* |
| 7 | **Flexibility & efficiency** | Default menggendong novice; shortcut/accelerator untuk expert; first-run wajar tanpa konfigurasi apa pun. |
| 8 | **Aesthetic & minimalist** | Signal di atas chrome; tanpa elemen irelevan bersaing; *primary surface* memikul bobot visual terbesar. |
| 9 | **Recognize/diagnose/recover from errors** | Error bahasa polos (bukan raw stderr), plus jalan keluar. |
| 10 | **Help & documentation** | Jarang dibutuhkan jika 1–9 terpenuhi; berorientasi task, in-context, bukan kuliah di atas halaman. |

**Interaction add-ons (compose, jangan restate):**
- **Don't-make-me-think (Krug):** affordance self-evident; UI mengajari dirinya sendiri. Paragraf instruksi ⇒ affordance debt (terikat ke #6).
- **Fitts / transit time (design-spatial §3):** kontrol duduk dekat tempat task meninggalkan kursor. Property objek terpilih miliknya **adjacent ke objek** (dock/popover), bukan di panel jauh — setiap edit tak boleh jadi round-trip.
- **Discoverability of gestures:** gesture non-obvious apa pun (wheel, edge-drag, dbl-click) butuh **affordance terlihat** (handle, hover cue, icon) atau dianggap tak ada bagi kebanyakan user.
- **Visual-weight match (design-spatial):** surface yang user *operasikan* (timeline, canvas, editor) harus jadi hero visual — bukan strip tipis di bawah preview pasif besar.
- **Progressive disclosure (design-thinking UX):** esensial dulu; lanjutan on demand. Tapi disclosure ≠ menyembunyikan tool primer.
- **Tooltip timing:** tunda tooltip *pertama* dalam grup (~300–700ms hover-intent) agar sapuan kursor di atas kontrol tak mem-flash tips; setelah satu terbuka, **peer tampil instan** (tanpa re-delay per tooltip) selagi user memindai baris. Fire-on-every-hover = noise; re-delay tiap tetangga = lelet.
- **Scroll-position restore:** Back/Forward mengembalikan user ke posisi semula, bukan ke atas — kehilangan tempat setelah trip detail→back adalah pajak diam-diam yang berulang. Browser melakukan ini by default; bug-nya adalah *merusaknya* dengan reset scroll manual atau client routing yang lupa.
- **Idempotency on submit:** aksi mutasi membawa idempotency key agar double-click, retry, atau resend network flaky tak bisa menduplikasi efek (charge ganda, post ganda). Pasangan "disable submit selama request in-flight + spinner" — key adalah garansi server-side, disable adalah kesopanan client-side.

*(Tooltip / scroll-restore / idempotency from the Web Interface Guidelines, `vercel-labs/web-interface-guidelines` @ `4e799d4`, 2026-04-06.)*

## Format output

Tabel bernilai — `Heuristic | Finding (located) | Severity | Fix` — lalu daftar fix terprioritas (blocker dulu). Severity: **blocker** = task tak bisa selesai / aktif menyesatkan; **major** = melambat atau membingungkan; **minor** = poles.

## Relasi dengan desain lain

- **design-spatial** memegang mekanisme render-then-critique + Fitts/transit + overflow gate; skill ini menerapkan lensa itu ke *usability* spesifik plus scorecard heuristic.
- **design-thinking** memegang *prinsip* UX (goals/tasks, IA, feedback, accessibility, progressive disclosure); skill ini mengubahnya jadi *scored audit + fix loop*.
- Jalankan audit usability **sebelum** menyatakan UI interaktif "done" — berdampingan dengan kritik visual, bukan pengganti.

## Batasan

- Pakai skill ini hanya saat task jelas cocok dengan upstream source dan konteks proyek lokal.
- Verifikasi commands, generated code, dependencies, credentials, dan perilaku external service sebelum menerapkan perubahan.
- Jangan jadikan contoh sebagai pengganti environment-specific tests, security review, atau approval user untuk aksi destruktif atau berbiaya.
