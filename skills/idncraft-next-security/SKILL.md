---
name: idncraft-next-security
description: Use when reviewing Next.js security, including authn/authz, sessions/cookies/CSRF, XSS/raw HTML, input validation, Server Actions/route handlers/middleware, SQL injection, command injection, SSRF, DoS, CSP/headers, secrets, or IDOR.
---

# Keamanan Next.js

## Kapan Dipakai

Keamanan Next.js: authn/authz, session/cookie, input untrusted, HTML/Markdown mentah, Handler/Action, middleware/proxy, SQLi, command injection, SSRF, DoS/DDoS, secrets, CSP/headers, review.

Keamanan React generik -> `security-web`.

## Aturan Keamanan

### Trust Boundary

- Req/URL/cookie/header/body/form/res API -> untrusted.
- Boundary server -> validasi + authorize.
- UI hide != authz.
- Akses resource -> scope session + ownership; blokir BOLA/IDOR.

### XSS + CSP

- HTML/Markdown mentah -> sanitasi dengan allowlist tags/attrs.
- `dangerouslySetInnerHTML` -> hanya konten tersanitasi.
- CSP -> blokir script/source unsafe; hanya domain intensional.
- Interpolasi DOM -> jangan injeksikan string untrusted.

### Auth + Session

- Authn -> siapa; authz -> aksi yang boleh; cek terpisah.
- Cookie session -> `httpOnly`, prod `secure`, `sameSite`, expiry eksplisit, `path` benar.
- Secret/JWT/token -> tanpa `localStorage`/`sessionStorage`.
- Mutasi -> pertahanan CSRF; validasi origin/token per flow.
- Login/perubahan session -> rotate ID; logout -> revoke/invalidate.
- Expiry -> ditegakkan server; kebijakan refresh/replay eksplisit.
- Password/credential -> provider tepercaya/hash kuat; jangan log/return secret.

### Matriks Authorization

- Definisikan subject x action x resource x scope sebelum query/mutasi.
- Cek ownership tenant/family/project sisi-server.
- List/detail/update/delete -> cek ulang scope per endpoint.
- Klaim role saja -> tak cukup untuk ownership resource.

### Boundary Server

- Action/Handler -> authn -> authz -> validasi -> bisnis -> res aman.
- Middleware/proxy -> hanya redirect/session/header ringan.
- DB/bisnis berat -> lapisan service/data.
- Secret/DB/fs/layanan internal -> jangan ke Client Component.

### SQL + Command Injection

- Query SQL -> API/ORM parameterized; tanpa raw query concat/interpolasi.
- Validasi -> lapisan defense, bukan pengganti SQLi.
- Akun DB -> least privilege; pisah kapabilitas read/write/admin.
- Shell/exec/template -> tanpa string user; allowlist cmd + args; tanpa interpolasi shell.
- Error query -> res client generik; log server detail tanpa secrets/dump input.

### DoS + DDoS

- DDoS volumetrik -> mitigasi edge/CDN/WAF/provider; kode app saja tak bisa hentikan.
- DoS app -> rate limit IP/user/tenant; batas body/upload/query; timeout; cap concurrency.
- Endpoint mahal -> authz/kuota/pagination/filter bounded; cache hasil publik yang aman.
- Abuse berulang -> backoff/circuit breaker/queue/blokir sementara.
- Autoscale != proteksi; monitor 4xx/5xx/latency/saturation/anomali/cost.

### API Abuse + Webhooks

- Method/content type/ukuran body -> allowlist/batas eksplisit.
- Rate limit -> failure auth/login/search/upload/mutasi mahal.
- CORS -> origin/method/header eksplisit; tanpa wildcard + credentials.
- Webhook -> signature + timestamp/replay + idempotency key.
- Mutasi -> pertahanan CSRF + duplikat/replay bila berlaku.

### SSRF + Redirect + Path

- URL user -> tanpa fetch server langsung.
- Target eksternal -> allowlist scheme/host/path; tolak network privat/internal.
- Redirect -> same-origin atau allowlist.
- File/path -> normalisasi + batasi root; blokir traversal.

### Uploads

- Upload -> validasi size/MIME/ekstensi/nama file/konten.
- Simpan di luar path executable/publik; generate nama file server yang aman.
- Parser image/dokumen -> batas resource; scan malware sesuai risiko.
- Download -> authz + content disposition; tanpa path fs arbitrer.

### Headers + Errors

- Clickjacking -> CSP `frame-ancestors` dan/atau `X-Frame-Options`.
- Security headers -> cfg per-deploy.
- Stacktrace DB/dependensi mentah -> jangan ke client.
- Log -> tanpa password/token/secret session/data payment/PII tak perlu.

### Dependensi + Config

- Lockfile/audit package -> review dep rentan/transitif.
- Prod -> debug mati; kebijakan source-map eksplisit; secure headers on.
- Laporan CSP -> monitor tanpa bocor data user.
- Halaman error/API -> kode aman stabil; detail internal hanya server.

## Alur Audit

1. Petakan trust boundaries + resource sensitif.
2. Trace req -> Server/Client -> Action/Handler -> data.
3. Validasi authn/authz/input/ownership/output.
4. Scan XSS/CSRF/SQLi/command injection/SSRF/traversal/open redirect/kebocoran secret.
5. Uji limit/timeout/replay/rate abuse/endpoint mahal.
6. Abuse-test jalur denied + input malformed.
7. Uji terfokus -> typecheck -> lint -> build.

## Output

- Severity + temuan.
- Jalur exploit + boundary terdampak.
- Perbaikan minimal + risiko residual.
- Bukti validasi.
