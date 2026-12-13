# Stub redirect Store #3 — URL lama ke org ajirich-creator

Stub lokal (persiapan 2026-12-13, belum di-deploy) untuk menyelamatkan klik
URL lama setelah repo `creator-calculators` ditransfer ke organisasi
`ajirich-creator`. GitHub Pages tidak me-redirect URL lama saat transfer,
jadi stub ini dipasang di lokasi lama.

## Isi

- `index.html` — melayani `/creator-calculators/` di host lama.
- `404.html` — GitHub Pages melayani file ini untuk path tak dikenal di
  bawah `/creator-calculators/`, sehingga URL kalkulator lama tetap
  tertangkap.
- `robots.txt` — mengizinkan crawl dan menunjuk sitemap host baru.
- `0c424eba5abc2388a4b1d16acb1e3764.txt` — file key IndexNow yang sama
  seperti di root `SITE_FACTORY_S3/` (isi = nama key), agar verifikasi
  IndexNow host lama tidak putus selama masa transisi.

## Cara kerja redirect

JavaScript membaca `location.pathname`, membuang prefix
`/creator-calculators/`, lalu `location.replace()` ke
`https://ajirich-creator.github.io/creator-calculators/<sisa-path>`
dengan query string dan hash dipertahankan persis. Contoh:

- `/creator-calculators/` -> `https://ajirich-creator.github.io/creator-calculators/`
- `/creator-calculators/cp1k-earnings-calculator-for-skincare-brands/?utm_source=threads#faq`
  -> `https://ajirich-creator.github.io/creator-calculators/cp1k-earnings-calculator-for-skincare-brands/?utm_source=threads#faq`

Fallback tanpa JavaScript: meta refresh + link manual ke root host baru
(path spesifik tidak dipertahankan pada fallback ini). Halaman stub
`noindex, follow` dengan canonical ke root host baru.

## Deploy (setelah transfer, keputusan Umi)

1. Selesaikan transfer repo ke `ajirich-creator/creator-calculators` dan
   verifikasi situs host baru live.
2. Buat repo baru `mrzin-richest/creator-calculators`, salin isi folder
   ini ke root repo, aktifkan GitHub Pages (branch main, root).
3. Uji: root lama, satu slug kalkulator lama dengan query+hash, dan file
   key IndexNow lama.

Peringatan: membuat repo baru di lokasi lama menghapus permanen redirect
repo GitHub (`github.com/mrzin-richest/creator-calculators` -> org).
Untuk Store #3 traffic Pages lebih penting daripada link repo; keputusan
ini sadar dan tercatat di `../GITHUB_ORG_MIGRATION_S3.md`.
