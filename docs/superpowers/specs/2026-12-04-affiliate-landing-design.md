# HookCraft Affiliate landing page: design (short)

## Intent
Satu landing page untuk Affiliate Program HookCraft. Tujuan: menarik pengguna Lifetime sedia ada supaya sertai dan promosikan. Fokus affiliate sahaja; tiada bahagian pakej harga.

## Goals
- Terangkan komisen (Lifetime 20%, pakej credits 5%), cara berfungsi, penjejakan (cookie first-click 7 hari, kod jemputan manual), bayaran setiap Jumaat, peraturan ringkas, FAQ.
- Calculator contoh komisen: slider dan butang +/−. Dua aliran: jemputan Lifetime (sekali) dan top-up credits (berulang setiap bulan).
- Hero ungu dan emas yang garang; kad keluar satu demi satu semasa scroll.

## Non-goals / anti-goals
- Tiada janji pendapatan, testimoni, angka pengguna, kelangkaan palsu, nama pembekal AI, atau harga pakej.
- Tiada komisen Auto-post/langganan (terma v1 tiada). Calculator ikut terma, bukan sebaliknya.
- Tidak mengubah kadar atau terma; page hanya memaparkan.

## Approaches
1. Satu fail `index.html` (CSS/JS inline, fon self-host), tanpa build. **Dipilih**: repo kosong, mudah semak, mudah dipindah ke Lovable.
2. Vite + React: terlalu berat untuk satu halaman.
3. Hanya tampal ke Lovable: pemilik belum putuskan lokasi.

## Design calls (pilihan saya)
- Palet ungu malam + emas; fon Big Shoulders Display (tajuk) dan Hanken Grotesk (isi), self-host.
- Kadar komisen dalam satu objek `CONFIG` di atas skrip, supaya senang dikemas kini.
- Calculator dilabel "contoh kadar", dengan ayat wajib "Pendapatan bergantung pada usaha anda. Tiada jumlah dijamin."
- CTA: sudah Lifetime → `/app/affiliate`; belum → `/buy-lifetime`.
