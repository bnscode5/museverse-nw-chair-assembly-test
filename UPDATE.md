# UPDATE — MUSEVERSE NW Chair Assembly Test v1

Tanggal: 8 Desember 2026

## Tujuan
Menguji perakitan kursi NW dari aset modular secara terpisah, sebelum integrasi ke project utama.

## Perubahan
- Menyusun Chair Base, Chair Seat, Chair Back, Armrest Rear, Armrest Front, dan karakter duduk NW sebagai layer HTML terpisah.
- Menyediakan kontrol tampil/sembunyi per layer.
- Menyediakan debug bounds dan zoom untuk inspeksi visual.
- Menggunakan WebP RGBA untuk aset runtime.
- Menghapus matte putih yang tersambung ke tepi pada base, seat, dan back untuk uji transparansi.

## Status
Prototype visual. Posisi awal layer telah disusun untuk uji proporsi dan depth.
Belum terintegrasi ke Movement v2 dan belum dianggap layout kursi final.

## Hal yang harus diperiksa
1. Apakah posisi sandaran tepat di belakang punggung.
2. Apakah dudukan sejajar dengan pinggul.
3. Apakah armrest rear/front tidak menembus tangan atau badan.
4. Apakah base dan roda tepat di bawah dudukan.
5. Apakah orientasi NW sesuai dengan karakter dan standar kamera Museverse.
