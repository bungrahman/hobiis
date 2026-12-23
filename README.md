# Website Rumah Sehat Hobiis

Website konsultasi AI + booking ketemu dokter untuk Rumah Sehat Hobiis (@hobiis.id).
Situs statis murni (HTML/CSS/JS), tanpa build step.

## Struktur

```
index.html                  Halaman utama: widget konsultasi AI, layanan, artikel, form booking
artikel/                    Halaman artikel (satu file HTML per artikel)
  cemas-dan-susah-tidur.html
  mitos-vs-fakta-hypnotherapy.html
  badan-pegal-dan-tegang.html
assets/                     Gambar website (JPG teroptimasi)
  hero-konsultasi.jpg
  hypnotherapy.jpg
  konseling.jpg
  acupressure.jpg
  kop-cakra.jpg
.nojekyll                   Agar GitHub Pages menyajikan file apa adanya
```

Gambar saat ini tertanam sebagai data URI di dalam file HTML (hasil kompres
JPG), karena jalur push yang dipakai hanya menerima file teks. File JPG
aslinya ada di paket lokal `assets/`. Nanti kalau gambarnya sudah banyak,
upload folder `assets/` ke repo dan ganti data URI menjadi path file, atau
pindahkan ke object storage (Cloudflare R2 / Supabase Storage).

## Konfigurasi webhook n8n

Di bagian atas `<script>` pada `index.html` ada objek `CONFIG`:

- `BOOKING_WEBHOOK_URL` — URL webhook n8n penerima data booking (POST JSON).
- `AI_WEBHOOK_URL` — URL webhook n8n untuk jawaban AI. Kosong = AI demo lokal.
  Webhook menerima `{ "pesan": "...", "riwayat": [...] }` dan membalas JSON
  `{ "balasan": "..." }`.

PENTING: karena ini situs statis, URL webhook akan terlihat oleh siapa pun yang
membuka source halaman. Itu normal untuk webhook form, tapi lindungi workflow
n8n-nya: validasi isi payload, batasi rate, dan jangan pernah menaruh API key
AI / kredensial database di file HTML. API key hanya boleh ada di n8n.

## Deploy ke GitHub Pages + subdomain

1. Buat repo publik baru di GitHub, misalnya `hobiis-website`.
2. Upload isi folder ini ke repo (atau beri akses repo ke Muse lewat
   GitHub App, nanti Muse yang push).
3. Di repo: **Settings → Pages → Build and deployment → Deploy from a branch**,
   pilih branch `main`, folder `/ (root)`, Save.
4. Situs live di `https://<username>.github.io/hobiis-website/`.
5. Untuk subdomain sendiri (mis. `booking.hobiis.id`):
   - Di pengelola DNS domain, buat record **CNAME**: host `booking`,
     target `<username>.github.io`.
   - Di repo: **Settings → Pages → Custom domain**, isi `booking.hobiis.id`,
     Save. GitHub otomatis membuat file `CNAME` di repo.
   - Tunggu DNS menyebar, lalu centang **Enforce HTTPS**.

Alternatif: import repo yang sama ke Vercel (seperti project Batam Tiny Planet
BMX sebelumnya) lalu pasang subdomain di Vercel. Hasil akhirnya sama-sama
gratis; GitHub Pages lebih simpel karena tidak ada build.

## Database booking

Website ini tidak butuh database untuk tampil. Database hanya untuk menyimpan
data booking yang masuk lewat n8n. Rekomendasi bertahap:

1. **Mulai: Google Sheets lewat n8n.** Webhook booking → append row ke Sheets
   + notifikasi WhatsApp/Telegram ke admin. Gratis, admin gampang melihat dan
   mengubah status (baru / terkonfirmasi / selesai) langsung di tabel.
2. **Naik kelas: Supabase (Postgres).** Kalau booking sudah ramai dan butuh
   dashboard, filter, riwayat pasien, atau laporan. n8n menulis ke Supabase
   memakai service key yang hanya ada di n8n, bukan di website.
3. Artikel tidak perlu database: cukup file HTML di folder `artikel/`
   (versioning-nya ikut Git). Pindah ke CMS hanya kalau admin non-teknis
   harus menulis artikel sendiri setiap hari.

Data keluhan dan riwayat konsultasi AI adalah data kesehatan yang sensitif:
batasi siapa yang bisa membuka Sheets/database-nya, dan jangan simpan lebih
lama dari yang diperlukan.
