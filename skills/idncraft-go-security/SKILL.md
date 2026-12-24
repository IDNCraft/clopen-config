---
name: idncraft-go-security
description: Use when reviewing Go security, including authn/authz, IDOR, SQL injection, command injection, crypto, SSRF, path traversal, uploads, CORS/headers, DoS, concurrency, secrets, or safe errors.
---

# Keamanan Go

## Kapan Dipakai

Trust boundary, authn/authz, session, SQL/query, crypto, file/path, URL eksternal, CORS/header, upload, DoS, concurrency, secret, disclosure, security review -> pakai. Feature normal -> `go-pro`.

## Aturan

### Trust + Authz

- Req/URL/header/cookie/body/file/webhook/external res -> untrusted.
- Boundary -> validasi struktur/ukuran/format; validitas bisnis sebelum mutasi.
- Authn -> identitas; authz -> action/resource/scope; pisahkan cek.
- Fetch/edit/delete/list -> ownership/tenant/role sisi server; UI hide != authz.
- User ID/path -> scope query/mutasi; tanpa tebakan pasca-fetch.

### SQL + Command Injection

- SQL -> hanya parameter args; tanpa concat/interpolasi user.
- Table/kolom/order dinamis -> allowlist ketat; placeholder tidak bisa lindungi identifier.
- Akun DB -> least privilege; validasi != pertahanan SQLi.
- Shell/exec/template -> hindari shell; allowlist exe + args; tanpa interpolasi user.
- Err query/cmd -> hasil eksternal aman; detail teknis internal.

### Crypto + Secrets

- Password -> bcrypt/argon2id dengan cost yang direview; jangan pernah MD5/SHA1/encoding custom.
- Token/salt/key -> `crypto/rand`; tanpa PRNG waktu/matematika.
- Secret/password/PIN/token/session/payment -> jangan pernah log/res/URL/client storage.
- Secret/cfg -> env/secret manager; tanpa cred source/default; rotate/revoke eksplisit.

### Disclosure Error

- Log ctx teknis terstruktur; tanpa secret/raw body/PII tak perlu/token.
- Client -> kode/pesan aman yang stabil; tanpa hint skema/path/stack/provider/credential.
- Jangan pernah log + lanjut diam-diam; propagate/klasifikasi.

### Path + Upload

- File/body -> size limit sebelum parse; cegah exhaustion RAM/CPU.
- Path -> `filepath.Clean` + root yang disetujui; tolak traversal/symlink escape.
- Upload -> allowlist ext/MIME/magic bytes; generate nama file sisi server.
- Simpan di luar executable/public; download -> authz + content disposition aman.
- Parser/image/doc -> batas resource + scan malware bila risiko menuntut.

### SSRF + Redirect

- URL user -> tanpa fetch langsung tanpa policy.
- Allowlist scheme/host/port/path; tolak loopback/private/link-local/metadata/internal setelah resolusi.
- Redirect -> same-origin/allowlist; validasi ulang setiap hop.
- Remote call -> timeout/size limit/cancel/map err aman.

### Web/API + DoS

- Method/content type/body/kedalaman query/page/upload/op mahal -> limit eksplisit.
- Rate-limit IP/user/tenant: auth fail/login/search/upload/mutasi mahal.
- Cap concurrency/timeout/queue/backpressure/circuit breaker -> kontrol DoS app.
- DDoS volumetrik -> edge/CDN/WAF/provider; kode app saja tidak bisa hentikan.
- CORS -> origin/method/header eksplisit; jangan pernah wildcard origin + credentials.
- Header -> policy clickjacking/content-sniff spesifik deployment.

### Concurrency + Replay

- Shared map/slice/cfg -> lock/atomic/channel; tanpa mutasi cfg singleton per req.
- Lock -> `defer Unlock` setelah lock sukses; hindari deadlock urutan lock.
- Goroutine -> ctx/timeout/shutdown/resource bounded.
- Webhook/mutasi -> guard signature/timestamp-replay/idempotency/duplikat sesuai kebutuhan.

### Deps + Runtime

- Lockfile/dep transitif -> audit + patch CVE.
- Prod -> debug off, secure header on, exposure source-map/error eksplisit.
- XML/JSON/parser -> nonaktifkan feature tak aman; batasi depth/size/expansion.

## Audit

1. Petakan req -> middleware -> handler/service/repo -> sistem eksternal.
2. Identifikasi resource sensitif, identitas, action, scope, trust boundary.
3. Uji authz/ownership, input malformed, output aman, replay/duplikat.
4. Scan SQLi/cmd injection/sink XSS/SSRF/traversal/upload/CORS/header/secret/DoS.
5. Abuse-test limit body/query, timeout, rate, concurrency, failure dependensi.
6. Test terfokus + cek statis + `go vet` + lint + race.

## Output

- Finding severity.
- Jalur exploit + boundary terdampak.
- Fix minimal + residual risk.
- Bukti validasi.
