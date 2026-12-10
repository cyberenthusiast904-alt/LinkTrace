# LinkTrace

## Isi folder
- `index.html` — aplikasi web
- `manifest.webmanifest` — konfigurasi PWA
- `sw.js` — service worker
- `icon.svg`, `icon-192.png`, `icon-512.png` — ikon aplikasi
- `supabase-setup.sql` — skema database, RLS, dan RPC Supabase

## Deploy GitHub Pages
Upload semua file ke root repository `LinkTrack`, branch `main`. Pada Settings > Pages, pilih Deploy from a branch, `main`, folder `/ (root)`.

URL aplikasi:
https://cyberenthusiast904-alt.github.io/LinkTrack/

## Setup Supabase
1. Buka Supabase > SQL Editor.
2. Jalankan isi `supabase-setup.sql` satu kali.
3. Pastikan Authentication email confirmation sudah dimatikan jika ingin akun langsung aktif.
4. Daftarkan akun admin melalui aplikasi.
5. Jika akun admin sudah terbuat, jalankan query update role di bagian komentar akhir SQL dengan email admin yang benar.

## Catatan
- Gunakan publishable key di frontend. Jangan pernah memasukkan service_role key atau database password ke file web.
- PWA membutuhkan HTTPS; GitHub Pages menyediakan HTTPS.
- Browser mungkin perlu beberapa detik setelah deploy untuk mengenali prompt install.
- GPS bersifat opsional dan hanya diminta setelah pengunjung mencentang izin.
- Statistik browser/perangkat adalah metadata teknis, bukan identitas pasti seseorang.
