# HANDOFF: PIDS KA Feeder Bandung, edisi Natal

Per 24 Desember 2026. Dipindah dari chat Claude ke Claude Code (VS Code).

- Repo: https://github.com/Jaluuue/pids-feeder-natal (branch `main`)
- Live (GitHub Pages, sudah aktif): https://jaluuue.github.io/pids-feeder-natal/
- Artifact di claude.ai (salinan pratinjau): https://claude.ai/artifact/3vmh29UyUKEegnxGkvv15F

## Tujuan

Rancang ulang papan jadwal (PIDS) KA Feeder di Stasiun Bandung. Keluhan penumpang: jadwal sulit dipahami. Papan original menampilkan semua baris, termasuk yang sudah berangkat, dengan hierarki yang rata. Hasil sekarang bertema Natal ("papan kado"), dan jam gate tutup tampil di setiap baris.

## Ketentuan dari Jalu

- HTML biasa, satu file `index.html`, tanpa build step dan tanpa framework.
- Satu layar penuh tanpa scroll, **dikunci rasio 16:9**. Layar lain mendapat bingkai.
- Tema Natal, kreatif, tetap mudah dibaca penumpang.
- Setiap baris wajib menampilkan **waktu gate tutup = 5 menit sebelum feeder berangkat**.
- Gate buka punya kolom sendiri di antara Feeder berangkat dan Gate tutup, tiap menit :05 dan :35 untuk arah ke Padalarang.
- Skill desain yang dipakai: `design-taste-frontend` (MOTION_INTENSITY 3: tidak ada animasi otomatis, hanya transisi `:active`; pengecualian atas permintaan Jalu: jam gate tutup berkedip neon di 3 menit terakhir). Tanpa emoji dan tanpa font Inter.
- Semua fitur lama dipertahankan.

## Konsep desain

- Papan = kado. **Pita emas tegak** di tengah = gate tutup tiap baris. **Pita mendatar** di baris pertama = kereta berikutnya (hijau: silakan masuk, merah: hampir tutup, gelap: sudah ditutup, marun: layanan selesai).
- Kereta yang sudah berangkat dihapus dari papan. Antrean disambung jadwal besok.
- Header merah: judul tujuan, jam di tengah (di atas pita), ucapan dan jumlah kereta tersisa di kanan. Lampu di atas = satu per perjalanan hari ini.
- Panorama bawah: Bandung, Cimahi, Padalarang digambar SVG, kereta bergerak sesuai jadwal. Di bawahnya aturan gate dalam dua bahasa dan tombol.
- Bahasa: Indonesia utama, Inggris kecil (`[lang=en]`). Font Outfit, ditanam di `index.html` sebagai base64 woff2 (variable 400–800, subset latin). Mode terang dan gelap, mengikuti perangkat atau dipilih di Pengaturan.
- Acuan bentuk kolom: screenshot papan original (jam di tengah header merah, kolom nomor kereta, feeder, tiba, Whoosh, status).

## Struktur `index.html`

Satu file, urutan: `<style>` global, lalu header, `#board`, footer panorama, `<dialog id="cfg">`, `<script>` (semua dalam satu blok `{ }`), dan skrip modul kecil di akhir untuk memulihkan isian form saat artifact di-reload (boleh dibuang di luar claude.ai).

**Stage 16:9.** `html{font-size:min(100vw/120, 100dvh/67.5)}`, `body` berukuran `120rem × 67.5rem`, `html` memusatkan body dan bingkai berwarna `--dark`. Semua ukuran memakai `rem`, jadi skala otomatis. Kolom tabel: `--cols` di `html`. Baris tabel dibuat lewat CSS grid (`.r`), kolom keempat `.g` adalah pita emas.

**Data (di `<script>`).**
- `ROWS`: 31 keberangkatan 05:46–20:46 tiap 30 menit (menit sejak 00:00). Format teks `BASE.bp` tiap baris: `berangkat Cimahi tiba`.
- `WH[detik_berangkat]`: sambungan Whoosh `{go, krw, hlm, no, arr}`. `go` = berangkat Padalarang, `krw` = Karawang (hanya perjalanan selang-seling), `hlm` = Halim, `no` = nomor kereta (G1004 + 2 tiap perjalanan).
- `BASE.pb`: arah ke Bandung, 7 baris, dari cuplikan Metro TV.
- `localStorage`: `jadwal2` (jadwal hasil ubah di Pengaturan), `tampilan` (tema).
- Tiga keberangkatan pertama (05:46, 06:16, 06:46) hanya Senin–Sabtu. Filter di `list()` memakai batas `24360` detik, aktif saat hari Minggu (WIB).

**Fungsi penting.**
- `now()`: waktu WIB dari `Intl`, atau waktu simulasi (`sim`, `t0`, `spd`).
- `tick()`: dipanggil tiap 250 ms. Menghitung status (`wait → open → soon → shut`, atau `off`), merender seluruh `#board`, posisi kereta, lampu, dan pengumuman suara.
- `lamps()`: lampu per perjalanan. `setup()`: gambar panorama dan header saat ganti arah. `simAt()`: loncat ke waktu tertentu.
- Aturan gate di `tick()`: `g` = menit gate tutup sebelum berangkat (default 5), `go` = selisih gate buka ke gate tutup (default 6, jadi buka = berangkat − 11 menit, yaitu :05 dan :35 untuk perjalanan :16 dan :46). Status `soon` = 3 menit terakhir.
- Suara: Web Audio (lonceng) + `speechSynthesis` `id-ID`, diumumkan 10 menit sebelum gate tutup dan saat gate tutup.
- Pengaturan (dialog): ganti arah, suara, layar penuh, tema, tombol pratinjau tiap keadaan, simulasi waktu, aturan gate, semua jadwal, dan editor jadwal.

## Data dan sumber

- Bandung → Padalarang: Jadwal Integrasi Whoosh dan KA Feeder, update 12-03-26 (gambar yang dikirim Jalu).
- Padalarang → Bandung: cuplikan Metro TV 2 Juni 2026, **belum jadwal resmi**.
- Nomor kereta setelah G1016 hanya **meneruskan pola** dari screenshot papan lama. Perlu dicocokkan dengan data resmi.

## Cara menguji

Screenshot dengan Playwright (Chromium) di beberapa ukuran: 1920×1080, 1920×1200, 2560×1080, 3840×2160, 1024×768, 390×844, 844×390. Pastikan: tidak ada scroll, `body` selalu 16:9, tidak ada teks terpotong di kolom `#board .r>div` (bandingkan `scrollWidth` dan `offsetWidth`). Untuk melihat tiap keadaan, buka **Pengaturan → Lihat tiap keadaan**, atau ubah simulasi waktu. Setelah 20:46 papan menampilkan jadwal besok, tombol "Lihat contoh jam operasional" memakai simulasi.

## Pekerjaan berikutnya

1. ~~Tanam font Outfit ke dalam file (base64 woff2) supaya jalan tanpa internet.~~ Selesai 24 Desember 2026.
2. Tanyakan rasio dan resolusi layar PIS asli. Screenshot original berukuran 1920×1200 (16:10). Kalau layarnya 16:10, kunci rasio ke 16:10 supaya tidak ada bingkai.
3. Cocokkan nomor kereta dan jadwal dengan data resmi. Cek perubahan jadwal Natal dan Tahun Baru.
4. Cari jadwal resmi arah ke Bandung. Aturan gate buka :05/:35 hanya berlaku untuk arah ke Padalarang.
5. Pertimbangkan memisahkan data jadwal ke `schedule.json` dan menyiapkan sumber data langsung dari KCIC kalau ada API.
6. Tetap pasang catatan "Rancangan, belum papan resmi" sampai ada persetujuan KCIC.
7. Uji di layar PIS sungguhan, termasuk mode layar penuh dan kontras dari jarak jauh.

## Catatan kerja

- Gate buka 11 menit sebelum berangkat adalah aturan dari Jalu (tampil tiap :05 dan :35). Bisa diubah di Pengaturan (`#gopen`).
- Pesan awal dari Jalu: "tampilkan di setiap jadwal keberangkatan feeder WAKTU CLOSE GATE 5 MENIT SEBELUM KEBERANGKATAN". Ini jangan dihapus.
- Push dari Claude di chat sudah berjalan lewat akun Jalu. Pengaturan GitHub Pages tidak bisa diubah dari Claude, dan sudah dinyalakan Jalu.
