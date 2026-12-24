---
name: deploy-to-vercel
description: Use when deploying an application or website to Vercel, including preview deployment, production deployment, or returning a deployment link.
---

# Deploy ke Vercel

Deploy project apa pun ke Vercel. **Selalu deploy sebagai preview** (bukan production) kecuali user secara eksplisit meminta production.

Tujuannya adalah membawa user ke setup jangka panjang terbaik: project mereka terhubung ke Vercel dengan git-push deploys. Setiap metode di bawah mencoba mendekatkan user ke state tersebut.

## Kapan Digunakan
- Gunakan skill ini bila task cocok dengan deskripsi ini: Deploy applications dan websites ke Vercel. Gunakan saat user meminta deployment actions seperti "deploy my app", "deploy and give me the link", "push this live", atau "create a preview deployment".

## Langkah 1: Kumpulkan State Project

Jalankan keempat cek sebelum memutuskan metode yang dipakai:

```bash
# 1. Check for a git remote
git remote get-url origin 2>/dev/null

# 2. Check if locally linked to a Vercel project (either file means linked)
cat .vercel/project.json 2>/dev/null || cat .vercel/repo.json 2>/dev/null

# 3. Check if the Vercel CLI is installed and authenticated
vercel whoami 2>/dev/null

# 4. List available teams (if authenticated)
vercel teams list --format json 2>/dev/null
```

### Pemilihan team

Jika user tergabung di multiple teams, tampilkan semua team slugs yang tersedia sebagai bulleted list dan tanyakan mau deploy ke mana. Setelah user memilih team, langsung lanjut ke langkah berikutnya — jangan minta konfirmasi tambahan.

Teruskan team slug via `--scope` di semua CLI commands berikutnya (`vercel deploy`, `vercel link`, `vercel inspect`, dll.):

```bash
vercel deploy [path] -y --no-wait --scope <team-slug>
```

Jika project sudah linked (`.vercel/project.json` atau `.vercel/repo.json` ada), `orgId` di file-file itu yang menentukan team — tidak perlu bertanya lagi. Jika hanya ada satu team (atau sekadar personal account), lewati prompt dan gunakan langsung.

**Tentang direktori `.vercel/`:** Project yang linked punya salah satu dari:
- `.vercel/project.json` — dibuat oleh `vercel link` (single project linking). Berisi `projectId` dan `orgId`.
- `.vercel/repo.json` — dibuat oleh `vercel link --repo` (repo-based linking). Berisi `orgId`, `remoteName`, dan array `projects` yang memetakan direktori ke Vercel project IDs.

Salah satu file berarti project sudah linked. Cek keduanya.

**JANGAN** gunakan `vercel project inspect`, `vercel ls`, atau `vercel link` untuk mendeteksi state di direktori yang unlinked — tanpa config `.vercel/`, mereka akan memunculkan interactive prompt (atau dengan `--yes`, diam-diam melakukan link sebagai side-effect). Hanya `vercel whoami` yang aman dijalankan di mana saja.

## Langkah 2: Pilih Metode Deploy

### Linked (`.vercel/` ada) + punya git remote → Git Push

Ini state ideal. Project sudah linked dan punya git integration.

1. **Tanyakan user sebelum pushing.** Jangan pernah push tanpa approval eksplisit:
   ```
   This project is connected to Vercel via git. I can commit and push to
   trigger a deployment. Want me to proceed?
   ```

2. **Commit dan push:**
   ```bash
   git add .
   git commit -m "deploy: <description of changes>"
   git push
   ```
   Vercel otomatis melakukan build dari push. Non-production branches mendapat preview deployments; production branch (biasanya `main`) mendapat production deployment.

3. **Ambil preview URL.** Jika CLI terautentikasi:
   ```bash
   sleep 5
   vercel ls --format json
   ```
   Output JSON punya array `deployments`. Cari entry terbaru — field `url`-nya adalah preview URL.

   Jika CLI tidak terautentikasi, suruh user cek Vercel dashboard atau commit status checks di git provider mereka untuk preview URL.

---

### Linked (`.vercel/` ada) + tanpa git remote → `vercel deploy`

Project sudah linked tapi tidak ada git repo. Deploy langsung dengan CLI.

```bash
vercel deploy [path] -y --no-wait
```

Gunakan `--no-wait` agar CLI langsung return dengan deployment URL alih-alih blocking sampai build selesai (build bisa lama). Lalu cek status deployment dengan:

```bash
vercel inspect <deployment-url>
```

Untuk production deploys (hanya jika user secara eksplisit meminta):
```bash
vercel deploy [path] --prod -y --no-wait
```

---

### Not linked + CLI terautentikasi → Link dulu, lalu deploy

CLI berfungsi tapi project belum linked. Ini kesempatan membawa user ke state terbaik.

1. **Tanyakan user mau deploy ke team mana.** Tampilkan team slugs dari Langkah 1 sebagai bulleted list. Jika hanya ada satu team (atau sekadar personal account), lewati langkah ini.

2. **Setelah team dipilih, langsung lanjut ke linking.** Beritahu user apa yang akan terjadi tapi jangan minta konfirmasi terpisah:
   ```
   Linking this project to <team name> on Vercel. This will create a Vercel
   project to deploy to and enable automatic deployments on future git pushes.
   ```

3. **Jika git remote ada**, gunakan repo-based linking dengan team scope terpilih:
   ```bash
   vercel link --repo --scope <team-slug>
   ```
   Ini membaca git remote URL dan mencocokkannya ke Vercel projects yang ada yang melakukan deploy dari repo itu. Ini membuat `.vercel/repo.json`. Ini jauh lebih reliable daripada `vercel link` (tanpa `--repo`), yang mencoba mencocokkan berdasarkan directory name dan sering gagal bila folder lokal dan Vercel project beda nama.

   **Jika tidak ada git remote**, fallback ke standard linking:
   ```bash
   vercel link --scope <team-slug>
   ```
   Ini meminta user memilih atau membuat project. Ini membuat `.vercel/project.json`.

4. **Lalu deploy memakai metode terbaik yang tersedia:**
   - Jika git remote ada → commit dan push (lihat metode git push di atas)
   - Jika tanpa git remote → `vercel deploy [path] -y --no-wait --scope <team-slug>`, lalu `vercel inspect <url>` untuk cek status

---

### Not linked + CLI tidak terautentikasi → Install, auth, link, deploy

Vercel CLI belum di-setup sama sekali.

1. **Install CLI (jika belum terinstal):**
   ```bash
   npm install -g vercel
   ```

2. **Autentikasi:**
   ```bash
   vercel login
   ```
   User menyelesaikan auth di browser mereka. Jika berjalan di non-interactive environment di mana login tidak memungkinkan, lompat ke **no-auth fallback** di bawah.

3. **Tanyakan mau deploy ke team mana** — tampilkan team slugs dari `vercel teams list --format json` sebagai bulleted list. Jika hanya satu team / personal account, lewati. Setelah dipilih, langsung lanjut.

4. **Link project** dengan team scope terpilih (pakai `--repo` jika git remote ada, `vercel link` biasa jika tidak):
   ```bash
   vercel link --repo --scope <team-slug>   # if git remote exists
   vercel link --scope <team-slug>          # if no git remote
   ```

5. **Deploy** memakai metode terbaik yang tersedia (git push jika remote ada, jika tidak `vercel deploy -y --no-wait --scope <team-slug>`, lalu `vercel inspect <url>` untuk cek status).

---

### No-Auth Fallback — sandbox claude.ai

**Kapan dipakai:** Last resort bila CLI tidak bisa diinstal atau diautentikasi di sandbox claude.ai. Ini tidak butuh authentication — me-return **Preview URL** (live site) dan **Claim URL** (transfer ke Vercel account kamu).

```bash
bash /mnt/skills/user/deploy-to-vercel/resources/deploy.sh [path]
```

**Argumen:**
- `path` - Direktori yang di-deploy, atau file `.tgz` (default direktori saat ini)

**Contoh:**
```bash
# Deploy current directory
bash /mnt/skills/user/deploy-to-vercel/resources/deploy.sh

# Deploy specific project
bash /mnt/skills/user/deploy-to-vercel/resources/deploy.sh /path/to/project

# Deploy existing tarball
bash /mnt/skills/user/deploy-to-vercel/resources/deploy.sh /path/to/project.tgz
```

Script otomatis mendeteksi framework dari `package.json`, mengemas project (mengecualikan `node_modules`, `.git`, `.env`), mengunggahnya, dan menunggu build selesai.

**Beritahu user:** "Your deployment is ready at [previewUrl]. Claim it at [claimUrl] to manage your deployment."

---

### No-Auth Fallback — sandbox Codex

**Kapan dipakai:** Di sandbox Codex di mana CLI mungkin tidak terautentikasi. Codex berjalan di sandboxed environment secara default — coba CLI dulu, dan fallback ke deploy script jika auth gagal.

1. **Cek apakah Vercel CLI terinstal** (tidak perlu escalation untuk cek ini):
   ```bash
   command -v vercel
   ```

2. **Jika `vercel` terinstal**, coba deploy dengan CLI:
   ```bash
   vercel deploy [path] -y --no-wait
   ```

3. **Jika `vercel` tidak terinstal, atau CLI gagal dengan "No existing credentials found"**, gunakan fallback script:
   ```bash
   skill_dir="<path-to-skill>"

   # Deploy current directory
   bash "$skill_dir/resources/deploy-codex.sh"

   # Deploy specific project
   bash "$skill_dir/resources/deploy-codex.sh" /path/to/project

   # Deploy existing tarball
   bash "$skill_dir/resources/deploy-codex.sh" /path/to/project.tgz
   ```

Script menangani framework detection, packaging, dan deployment. Ia menunggu build selesai dan me-return JSON berisi `previewUrl` dan `claimUrl`.

**Beritahu user:** "Your deployment is ready at [previewUrl]. Claim it at [claimUrl] to manage your deployment."

**Escalated network access:** Escalate hanya actual deploy command jika sandboxing memblokir network call (`sandbox_permissions=require_escalated`). Jangan escalate cek `command -v vercel`.

---

## Catatan Spesifik Agent

### Claude Code / terminal-based agents

Kamu punya full shell access. JANGAN gunakan path `/mnt/skills/`. Ikuti decision flow di atas memakai CLI langsung.

Untuk no-auth fallback, jalankan deploy script dari installed location skill:
```bash
bash ~/.claude/skills/deploy-to-vercel/resources/deploy.sh [path]
```
Path bisa bervariasi tergantung di mana user menginstal skill.

### Sandboxed environments (claude.ai)

Kamu kemungkinan tidak bisa menjalankan `vercel login` atau `git push`. Langsung ke **no-auth fallback — sandbox claude.ai**.

### Codex

Codex berjalan di sandbox. Cek apakah CLI tersedia dulu, lalu fallback ke deploy script. Ke **no-auth fallback — sandbox Codex**.

---

## Output

Selalu tampilkan deployment URL ke user.

- **Git push:** Gunakan `vercel ls --format json` untuk menemukan preview URL. Jika CLI tidak terautentikasi, suruh user cek Vercel dashboard atau commit status checks.
- **CLI deploy:** Tampilkan URL yang di-return `vercel deploy --no-wait`. Gunakan `vercel inspect <url>` untuk cek build status dan laporkan ke user.
- **No-auth fallback:** Tampilkan preview URL dan claim URL:
  ```
  Deployment successful!

  Preview URL: https://my-app-abc123.vercel.app
  Claim URL:   https://vercel.com/claim-deployment?code=...

  View your site at the Preview URL.
  To transfer this deployment to your Vercel account, visit the Claim URL.
  ```

**Jangan** curl atau fetch deployed URL untuk verifikasi. Cukup return link.

---

## Troubleshooting

### Network Egress Error (claude.ai)

Jika deployment gagal karena network restrictions di claude.ai, beritahu user:

```
Deployment failed due to network restrictions. To fix this:

1. Go to https://claude.ai/settings/capabilities
2. Add *.vercel.com to the allowed domains
3. Try deploying again
```

### Escalated Network Access (Codex / sandboxed environments)

Jika deployment gagal karena masalah network (timeouts, DNS errors, connection resets) di sandboxed environment, rerun dengan escalated permissions (`sandbox_permissions=require_escalated`). Jangan escalate initial CLI availability check — hanya escalate actual deploy command.

Contoh panduan ke user:
```
The deploy needs escalated network access to deploy to Vercel. I can rerun
the command with escalated permissions — want me to proceed?
```

### CLI Auth Failure

Jika `vercel login` atau `vercel deploy` gagal dengan authentication errors, fallback ke no-auth deploy script (varian claude.ai atau Codex, tergantung environment).

## Batasan
- Gunakan skill ini hanya bila task jelas cocok dengan scope di atas.
- Jangan jadikan output sebagai pengganti validasi, testing, atau expert review yang spesifik environment.
- Berhenti dan minta klarifikasi jika required inputs, permissions, safety boundaries, atau success criteria belum lengkap.
