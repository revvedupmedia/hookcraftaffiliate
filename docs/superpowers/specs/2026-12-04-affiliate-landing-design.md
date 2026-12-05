# HookCraft Affiliate landing page: design (short)

## Intent
Satu landing page untuk Affiliate Program HookCraft. Angle: **mencari affiliate baharu** (bukan end user). Affiliate sedia ada kongsi page ini dengan kod `?ref=` mereka untuk mengajak orang sertai. Fokus affiliate sahaja; tiada bahagian pakej harga.

## Goals
- Terangkan komisen (Lifetime 20%, pakej credits 5%), cara berfungsi, penjejakan (cookie first-click 7 hari, kod jemputan manual), bayaran setiap Jumaat, peraturan ringkas, FAQ.
- Calculator contoh komisen: slider dan butang +/−. Jumlah besar di atas; satu slider setiap aliran: jemputan Lifetime (sekali), top-up credits (berulang) dan pratonton Auto-post.
- Hero ungu dan emas yang garang; kad keluar satu demi satu semasa scroll.

## Non-goals / anti-goals
- Tiada janji pendapatan, testimoni, angka pengguna, kelangkaan palsu, nama pembekal AI, atau harga pakej.
- Auto-post/langganan: BELUM dalam terma v1. Dipaparkan hanya sebagai **pratonton** (ditanda "Pratonton, belum aktif") dengan kadar contoh dalam `CONFIG.autopost`. Tukar `preview` kepada `false` untuk sembunyikan. Pemilik akan muktamadkan kadar dan terma kemudian.
- Tidak mengubah kadar atau terma; page hanya memaparkan.

## Approaches
1. Satu fail `index.html` (CSS/JS inline, fon self-host), tanpa build. **Dipilih**: repo kosong, mudah semak, mudah dipindah ke Lovable.
2. Vite + React: terlalu berat untuk satu halaman.
3. Hanya tampal ke Lovable: pemilik belum putuskan lokasi.

## Design calls (pilihan saya)
- Palet ungu malam + emas; fon Big Shoulders Display (tajuk) dan Hanken Grotesk (isi), self-host.
- Kadar komisen dalam satu objek `CONFIG` di atas skrip, supaya senang dikemas kini.
- Calculator dilabel "contoh kadar", dengan ayat wajib "Pendapatan bergantung pada usaha anda. Tiada jumlah dijamin."
- CTA utama "Sertai Affiliate Program" → `/buy-lifetime` (syarat sertai ialah Lifetime); pautan kedua "Sudah ada Lifetime?" → `/app/affiliate`.
- `?ref=KOD` pada URL page disahkan (huruf/nombor/sengkang, 3-32 aksara) lalu dibawa ke semua pautan `/buy-lifetime`; bar kecil memaklumkan pengunjung dan mengingatkan taip kod semasa checkout.
- Maklum balas pemilik (4 Dis 2026): ini landing page untuk menarik orang sertai, bukan dokumen. Struktur dipendekkan kepada hero, calculator (jumlah besar di atas, satu slider bagi setiap aliran), tawaran, tiga langkah dan CTA. FAQ, jadual bayaran, peraturan panjang dan alat jana pautan dibuang. Copywriting Helper sudah dilancarkan jadi dipaparkan tanpa label "akan datang".
- Tawaran hanya menggunakan fakta terma sedia ada; tiada bonus atau promosi rekaan.
- Dibina dalam repo GitHub ini sahaja; tidak menyentuh projek Lovable dan tidak di-deploy.
- Tujuan page (5 Dis 2026): affiliate sedia ada kongsi page ini (dengan `?ref=KOD`) untuk merekrut affiliate baharu. Bahagian "Sertai sekarang" di hujung page ada ruangan kod jemputan dan tiga pakej dengan butang beli ke `/buy-lifetime?ref=KOD`. CTA di atas skrol ke bahagian ini.
