# HookCraft Affiliate Program: landing page

Landing page satu fail untuk Affiliate Program HookCraft. Angle: mencari affiliate baharu.
Dibina di luar Lovable (belum dipindah, belum di-deploy).

## Cara lihat
Buka `index.html` dalam browser, atau dalam folder ini:

```bash
python3 -m http.server 8000   # kemudian buka http://localhost:8000
```

Fail: `index.html` (HTML, CSS dan JS dalam satu fail) dan `assets/fonts/` (fon self-host).
Tiada build dan tiada dependency.

## Tetapan yang boleh diubah
Dalam `index.html`, cari `const CONFIG`:

- `lifetimeCommission`, `creditsRate`, `creditsAvgTopup`: andaian calculator. Kadar dalam bahagian
  Tawaran ditulis dalam HTML, jadi kemas kini dua-dua tempat jika terma berubah.
- Banner pakej (Pro, Founder, Founder+) ditulis terus dalam HTML bahagian Tawaran. Harga dan credits ikut jadual tier sebenar; kemas kini jika berubah.
- `autopost.preview`: `true` memaparkan slider pratonton langganan Auto-post (belum dalam terma v1).
  `autopost.rate` dan `autopost.fee` ialah **angka contoh sementara**. Tukar `preview` kepada `false` untuk sembunyikan.

## Angka permintaan
Bahagian "Kenapa perlu jadi affiliate" memaparkan 6,000+ pengguna dan 20–30 pengguna baharu sehari. Angka ini diberi pemilik (Dis 2026, berbayar dan percuma);
kemas kini dalam HTML apabila berubah. Jangan ganti dengan angka jualan.

## Logo
Logo dalam header ialah logo sementara (`assets/logo.png`, `assets/favicon.png`). Untuk guna logo sebenar HookCraft,
ganti dua fail itu dengan nama yang sama. Kalau logo baharu sudah ada nama jenama, buang teks "HookCraft" dalam `.brand`.

## Kod rujukan dan bahagian beli
Page ini dikongsi oleh affiliate untuk mencari affiliate baharu. Pautan yang dikongsi ialah alamat page ini dengan kod affiliate,
contohnya `https://<domain>/affiliate?ref=REF-XXXXX`.

- Kod daripada `?ref=` dimasukkan automatik dalam ruangan "Kod jemputan" di bahagian "Sertai sekarang" (hujung page).
  Pengunjung juga boleh menaip kod sendiri. Kod disahkan (huruf, nombor, sengkang, 3 hingga 32 aksara).
- Semua butang beli ("Lihat butiran dan beli" pada Pro, Founder, Founder+; Founder+ berlabel "Paling berbaloi") menuju ke `/buy-lifetime?ref=KOD` (`CONFIG.buyPath`).
  Tiada parameter pilihan pakej dihantar kerana saya tak tahu halaman beli menyokongnya; pengunjung memilih pakej di sana.
- Butang "Sertai Affiliate Program" di atas hanya skrol ke bahagian beli ini supaya kod sentiasa dibawa.
- Pengajak dimaklumkan kepada pembeli: "Pengajak anda mungkin dapat komisen jika anda beli Lifetime."

## Sebelum publish
- Sahkan pautan `/buy-lifetime`, `/app/affiliate` dan `/terms` wujud pada domain sebenar.
- Letak testimoni atau angka sebenar hanya jika pemilik beri; kini tiada.
- Nota design: `docs/superpowers/specs/2026-12-04-affiliate-landing-design.md`.
