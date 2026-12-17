# BelajarPas — GitHub Pages

Website statis berisi landing page (3B+) dan aplikasi kuis (3A).

## Struktur

- `index.html`: landing page BelajarPas.
- `css/styles.css`, `js/main.js`: style dan interaksi landing page.
- `quiz/index.html`: aplikasi kuis BelajarPas.
- `quiz/css/styles.css`, `quiz/js/app.js`: style dan logika aplikasi kuis.
- `.nojekyll`: meminta GitHub Pages menyajikan file statis tanpa pemrosesan Jekyll.

## Deploy ke GitHub Pages

1. Buat repository GitHub bernama `BelajarPas` (Public).
2. Upload seluruh isi folder ini ke root repository, bukan folder induknya.
3. Buka Settings → Pages.
4. Pada Build and deployment, pilih `Deploy from a branch`.
5. Pilih branch `main` dan folder `/(root)`, lalu Save.
6. Tunggu workflow Pages selesai. URL biasanya `https://USERNAME.github.io/BelajarPas/`.

Landing page: `https://USERNAME.github.io/BelajarPas/`
Aplikasi kuis: `https://USERNAME.github.io/BelajarPas/quiz/`

Ganti `USERNAME` dengan username GitHub milik pemilik repository.

Catatan: Tailwind CDN, Google Fonts, dan Lucide CDN memerlukan internet. GitHub Pages hanya hosting file statis; tidak menjalankan PHP/backend atau database. Jangan masukkan password, API key, atau data sensitif ke repository publik.
