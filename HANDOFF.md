# HANDOFF: PIDS KA Feeder Bandung, edisi Natal

Per 25 Desember 2026. Papan selesai dan live. Tidak ada pekerjaan yang menunggu.

- **Alamat singkat (untuk TV):** https://jaluuue.github.io, hanya mengarahkan ke papan. Repo: https://github.com/Jaluuue/jaluuue.github.io
- **Papan live:** https://jaluuue.github.io/pids-feeder-natal/ (GitHub Pages dari `main`). Repo: https://github.com/Jaluuue/pids-feeder-natal
- **Artifact** (salinan `index.html`, privat, diperbarui manual kalau Jalu minta): https://claude.ai/artifact/3vmh29UyUKEegnxGkvv15F

## Cara kerja dengan Jalu

Ubah lokal, uji, tunjukkan gambar before/after, dan **push hanya setelah Jalu bilang**. Balas dalam bahasa yang ia pakai. Commit memakai email noreply GitHub (sudah diatur di git config lokal), karena repo ini publik.

## Keputusan final

- Satu file `index.html`, tanpa build, framework, atau permintaan jaringan. Font Outfit ditanam sebagai base64. Semua fitur lama dipertahankan.
- Satu layar tanpa scroll, dikunci 16:9 (TV 54 inci). Mode terang dan gelap. Tanpa emoji dan tanpa Inter.
- **Jam gate tutup, 5 menit sebelum berangkat, wajib tampil di setiap baris. Jangan dihapus.** Gate buka 11 menit sebelum berangkat.
- Tanpa animasi otomatis, kecuali jam gate tutup baris pertama yang berkedip neon di 3 menit terakhir.
- Tujuh kolom: nomor kereta, feeder berangkat, gate buka, gate tutup (pita emas), tiba, Whoosh, status.
- Gate buka: angka neon kuning tanpa kotak, kecil, dengan tulisan "Gate buka" di tiap baris dan tanpa judul kolom.
- Jam tiba dan jam Whoosh sama besar dan tebal. Jam Whoosh berbentuk label kado merah.
- Aturan gate di tengah bawah, bergantian Indonesia dan Inggris tiap 6 detik.
- Catatan "Rancangan, belum papan resmi" tetap ada sampai KCIC menyetujui.

## Sudah ditolak, jangan diusulkan lagi

- Gate buka neon hijau dalam kotak gelap: tidak perlu border. Warna emas dan hijau polos: kurang enak dilihat.
- Aturan gate dua bahasa berdampingan: terlalu ramai.
- Kode KF-xxxx dan judul kolom "Gate buka / Gate opens": tidak perlu.
- Feeder berangkat diperkecil dan rata kanan: Jalu memilih versi live yang ada.
- Mengingatkan soal pencocokan data resmi dan uji di TV: sudah ditutup Jalu.

## Peta kode (`index.html`)

- Semua ukuran `rem`; `html{font-size:min(100vw/120,100dvh/67.5)}`, `body` 120 × 67.5rem. Lebar kolom di `--cols`, baris `.r`, baris pertama `.n`.
- Kelas sel: `.f` jam feeder, `.bk` gate buka, `.g` pita emas, `.a` tiba, `.w`/`.wh` Whoosh, `.s` status. Kedip: `@keyframes kedip`.
- `tick()` tiap 250 ms menghitung status (`wait`, `open`, `soon`, `shut`, `off`) dan merender `#board`. `setup()` saat ganti arah, `simAt()` untuk simulasi waktu.
- Data: `ROWS` dan `WH` (ke Padalarang, 31 perjalanan 05:46–20:46; tiga pertama Senin–Sabtu), `BASE.pb` (ke Bandung, 7 perjalanan). Sumbernya tercantum di `setup()`.
- `localStorage`: `jadwal2` (jadwal yang diubah di Pengaturan) dan `tampilan` (tema).

## Perilaku offline

Setelah terbuka, jam dan jadwal tetap jalan tanpa internet, termasuk ganti hari. Memuat ulang saat offline gagal karena tidak ada service worker. Jam mengikuti jam perangkat.

## Cara menguji

Playwright dengan Edge (`channel:'msedge'`) di 1920×1080, 3840×2160, 1024×768, dan 390×844, kedua arah, terang dan gelap, semua status (**Pengaturan → Lihat tiap keadaan**). Pastikan rasio 16:9, tanpa scroll, teks tidak terpotong atau bertumpuk, dan gate buka/tutup tepat 11/5 menit sebelum berangkat. Setelah push, cocokkan hash situs live dengan `git show HEAD:index.html`.
