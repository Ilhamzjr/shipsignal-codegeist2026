# ShipSignal — paket submit final Codegeist 2026
Tenggat: 23 Des 2026 03:00 WIB (22 Des 12:00 PT). Pool $120.000/33 pemenang.
Status 22 Des 2026 siang: kode jadi, 6/6 test lolos, Forge CLI 16.1.0 terinstall
lokal (node_modules), video demo tanpa wajah + caption jadi di demo/.
Akun SUDAH ada (12 Des): Atlassian ff87burek@gmail.com, situs
ff87burek.atlassian.net (Jira Free, Rovo aktif, proyek KAN), Devpost
hbakunpes (Google hbakunpes@gmail.com) sudah register Codegeist 2026.
Satu-satunya blokir: API token Atlassian bos untuk Forge CLI.

## Langkah browser (parent + bos, urutan persis)
1. Bos buat token: login Google ff87burek@gmail.com di
   id.atlassian.com/manage-profile/security/api-tokens -> Create API token
   (label: forge-codegeist). Token JANGAN lewat chat.
2. Deploy via terminal browser (GitHub Codespaces repo baru / terminal
   yang bisa bos takeover): upload folder codegeist/ (tanpa node_modules),
   lalu di terminal itu bos sendiri ketik:
     npm install
     export FORGE_EMAIL=ff87burek@gmail.com
     export FORGE_API_TOKEN=<token dari langkah 1, bos ketik sendiri>
     npx forge register        (tulis app id asli ke manifest.yml)
     npx forge deploy -e production
     npx forge install -e production   (pilih Jira, situs ff87burek.atlassian.net)
   Alternatif: bos masukkan token lewat kartu aman/takeover ke prompt
   `forge login` di terminal yang sama. Agen tidak pernah melihat token.
3. Installation link juri: developer.atlassian.com/console/myapps ->
   app ShipSignal -> Distribution -> Edit -> Sharing (BUKAN sharing dalam
   organisasi) -> isi detail app -> produk Jira -> salin installation link.
4. Verifikasi live di Jira ff87burek.atlassian.net proyek KAN: Ask Rovo ->
   ShipSignal -> "Is project KAN ready to ship?" + 3 prompt lain.
   Bila Rovo agent tidak muncul di Free plan, tetap submit: installation
   link + video + repo adalah syarat form; catat di Access instructions.
5. Upload demo/shipsignal-demo.mp4 ke YouTube (akun bos, PUBLIC, judul:
   "ShipSignal — Rovo release-readiness agent for Jira (Codegeist 2026)").
   Bila sempat rekam layar Rovo asli <5 mnt, itu lebih kuat; video slide
   ini cadangan sah (caption, tanpa wajah, angka dari scoring engine asli).
6. Repo publik GitHub Ilhamzjr (mis. shipsignal-codegeist2026): push folder
   codegeist/ tanpa node_modules + demo/*.mp4 boleh ikut. README sudah siap.
7. Devpost codegeist2026.devpost.com login Google hbakunpes@gmail.com ->
   Create project -> isi dari SUBMISSION.md:
   - Name: ShipSignal — Is it safe to ship?
   - Tagline + About: persis SUBMISSION.md
   - Category: Apps for Software Teams
   - Bonus: Best Agents (Rovo) + Best app with Atlassian MCP
   - Access: installation link langkah 3 + instruksi: install ke Jira,
     buka Ask Rovo, pilih ShipSignal, tanya "Is project <KEY> ready to
     ship?"; MCP: Rovo Studio -> Tools -> Connected apps -> ShipSignal.
   - Video: URL YouTube langkah 5. Thumbnail: demo/thumbnail.png.
   - Built with: Atlassian Forge (rovo:agent, rovo:mcp, action), Jira
     REST via @forge/api, Node.js 24.
   - Deklarasi: solo, 18+, Indonesia, setuju Official Rules.
   - Submit sebelum 23 Des 03:00 WIB, screenshot bukti "submitted".

## Catatan jujur
- Entry lama ContextPulse MCP (19 Des, repo publik + draf Devpost) adalah
  konsep kedua; JANGAN submit dua-duanya. ShipSignal yang dipilih bos
  22 Des ("gasss lah pake nanya"). Bila deploy ShipSignal gagal total
  malam ini, fallback: selesaikan ContextPulse dengan token yang sama.
- Modal nol: Jira Free, Forge gratis, tidak ada kartu/upgrade.
- Video slide bukan rekaman Rovo live; jangan klaim sebaliknya di form.
