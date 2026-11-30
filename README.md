# GAGANATAMA - Bungkus GitHub Pages

Isi folder ini (semua file di root repo):

| File | Fungsi |
|---|---|
| index.html | Aplikasi akuntansi penuh. Memanggil web app Apps Script lewat fetch POST. Link pelanggan `?f=` dan `?b=` dialihkan ke web app. |
| booking.html | Halaman pembuka link booking (`booking.html?b=TOKEN`). Pratinjau WhatsApp berlogo, lalu diteruskan ke web app. |
| og-image.png | Gambar pratinjau link (1200x630). |
| logo.svg, favicon.png, icon-192.png, icon-512.png, apple-touch-icon.png | Logo mesin dan ikon. |
| manifest.webmanifest | Agar bisa di-"Add to Home Screen" dengan logo. |

## Langkah
1. Buat repo publik di GitHub, mis. `gaganatama`. Unggah semua file di atas ke root repo.
2. Settings > Pages > Source: Deploy from a branch > main / (root).
3. Alamat jadi `https://agungswn.github.io/gaganatama/`. Jika username/nama repo berbeda, ganti teks
   `https://agungswn.github.io/gaganatama/` di `index.html` dan `booking.html` (untuk og:image dan og:url).
4. Apps Script: tempel Code.gs terbaru, lalu Deploy > Manage deployments > Edit > New version.
   Pengaturan wajib: Execute as = Me, Who has access = Anyone. URL /exec tetap sama selama memakai "Edit > New version".
   Jika Anda membuat deployment BARU (URL berubah), ganti URL /exec di `index.html` dan `booking.html`.
5. Di aplikasi: Pengaturan POS > "Alamat halaman link (berlogo)" > isi `https://agungswn.github.io/gaganatama/`.
