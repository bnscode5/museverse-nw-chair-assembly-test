# UPDATE — MUSEVERSE NW Chair Assembly Test v2

Tanggal: 8 Desember 2026

## Perubahan
- Mengganti Chair Seat lama dengan `chair_seat_NW_v2.webp`.
- Mengganti Chair Back lama dengan `chair_back_NW_v2.webp`.
- Mempertahankan Chair Base, Armrest Front/Rear, dan karakter NW yang sudah ada.
- Menambahkan kontrol X/Y/W/H untuk setiap layer.
- Menambahkan kontrol tampil/sembunyi dan debug bounds.

## Status
Prototype pengujian terpisah. Belum terintegrasi ke Movement v2 atau Boardroom utama.
Koordinat awal masih perlu dikalibrasi melalui browser.

## Pemeriksaan
- Seat harus menopang area pinggul.
- Back harus mengikuti punggung, tidak muncul di belakang kepala.
- Armrest harus berada di sisi tangan, tidak menutup tangan.
- Base dan roda harus berada di bawah seat.


## UPDATE V3 — Uji urutan depth layer NW
Perubahan hanya pada z-index, tidak mengubah aset atau koordinat:
1. Chair Base — z1
2. Armrest Rear — z2
3. Character — z4
4. Chair Back V2 — z6 (di depan karakter)
5. Chair Seat V2 — z7 (di depan karakter)
6. Armrest Front — z8 (paling depan)

Tujuan: memeriksa apakah kesan karakter duduk membaik ketika sandaran dan dudukan berada di foreground. Ini eksperimen depth order, bukan keputusan final. Jika seat/back menutupi tubuh secara berlebihan, perlu dipisah menjadi bagian rear/front.
