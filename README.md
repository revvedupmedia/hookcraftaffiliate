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

- `creditsRate` dan `tiers`: kadar komisen untuk calculator. Jadual komisen dalam HTML ditulis
  secara manual, jadi kemas kini dua-dua tempat jika terma berubah.
- `autopost.preview`: `true` memaparkan pratonton langganan Auto-post (belum dalam terma v1).
  `autopost.rate` ialah **angka contoh sementara**. Tukar `preview` kepada `false` untuk sembunyikan.

## Kod rujukan
Buka page dengan `?ref=REF-XXXXX` dan kod itu dibawa ke semua pautan `/buy-lifetime`.
Seksyen "Untuk affiliate" menjana pautan dan caption yang sedia dikongsi.

## Sebelum publish
- Sahkan pautan `/buy-lifetime`, `/app/affiliate` dan `/terms` wujud pada domain sebenar.
- Letak testimoni atau angka sebenar hanya jika pemilik beri; kini tiada.
- Nota design: `docs/superpowers/specs/2026-12-04-affiliate-landing-design.md`.
