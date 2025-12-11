⚡ BULAN 1: FUNDAMENTAL + MINI PROTOTYPE

Goal: kamu ngerti cara kerja engine dan bisa bikin kotak gerak + kartu klik.

Aku bagi jadi 4 minggu yang santai.

🔥 MINGGU 1: Setup & Kenalan Sama Engine

Level: bayi baru lahir tapi ambisius.

1. Install engine yang aman

Aku rekomendasi Godot 4.x.

Kenapa?
• bahasa gampang (GDScript mirip Python)
• dokumentasi bersih
• ideal buat grid/card game
• cepat bikin prototype

Yang penting: Godot tidak bikin kamu emosional seperti engine tetangga.

2. Belajar dasar dari video 5–10 menit

Cari tutorial:
• membuat scene
• membuat node
• membuat sprite
• basic script: _ready() dan _process()
• input: detect tombol keyboard

Ini 1 jam cukup.

3. Bikin “Karakter Kotak”

Buat satu kotak 32×32 (apa aja).

Kasih script:
• bisa gerak dengan arrow keys
• punya HP 100 (print ke console aja dulu)

Target minggu ini:
✔ bisa buka engine tanpa bingung
✔ ngerti scene + node
✔ bisa gerakin kotak
✔ ngerti input

Ini dasar segalanya untuk bulan depan.

🔥 MINGGU 2: Grid System Mini

Kamu bikin game tactical grid… jadi harus bisa “jalan dalam petak”.

1. Bikin grid 4×4

Setiap tile: 64×64 px.

Cara paling gampang:
• generate 16 tile pakai loop
• simpan posisi tile jadi array

2. Bikin Player pindah antar tile

Bukan bebas gerak, tapi:

from (0,0) ke (0,1)


gerak tile-by-tile.

3. Highlight tile yang kamu pilih

Saat arah ditekan:
• ubah warna border tile
• pindahin player ke tile tujuan

Target minggu ini:
✔ player bergerak tile-to-tile
✔ grid muncul
✔ bisa highlight tile

Ini bikin kamu siap bikin movement tactical.

🔥 MINGGU 3: System Kartu Dasar

Supaya berasa “Death Howl”-nya.

1. Buat UI kartu dasar

Kotak 120×160 px.

Harus punya:
• nama
• cost (misal 1 mana)
• deskripsi

Gak perlu cantik. Asal kebaca.

2. Kartu bisa diklik

Saat diklik:
• tampilkan “Attack used!” di console
• atau kurangi HP dummy enemy
• atau beri efek kecil ke player

3. Sistem draw sederhana

Bikin array:

["Attack", "Shield", "Heal"]


Saat start:
• draw 3 kartu dari array
• tampilkan di UI

Target minggu ini:
✔ kartu bisa muncul
✔ bisa diklik
✔ bisa kasih efek
✔ draw bekerja

🔥 MINGGU 4: Gabungkan Semua

Ini untuk dapet prototype kecil.

1. Player bisa jalan di grid
2. Musuh dummy muncul di grid
3. Kartu “Attack” bisa mengurangi HP musuh
4. Kartu “Shield” kasih block ke player
5. UI HP sederhana
6. Game turn-based kasar

Urutannya lebih kayak “giliran siapa aja”, tapi simple:
• Player turn
• Enemy turn (musuh cuma ngedec HP player 5 setiap turn)

Target minggu ini:
✔ punya prototype yang jelek tapi fungsional
✔ kamu ngerti movement, kartu, turn, UI
✔ siap masuk bulan 2 tanpa bingung

🎯 OUTPUT AKHIR BULAN 1

Kalau kamu selesaikan shadowing ini, kamu akan punya:

✓ grid 4×4
✓ player bisa jalan tile-by-tile
✓ enemy dummy
✓ kartu: Attack, Shield, Heal
✓ kartu bisa diklik
✓ musuh & player punya HP
✓ UI sederhana
✓ turn system pemula

Ini versi “kerangka game”, tapi sudah cukup kuat untuk lanjut bulan 2.

⚙ Opsi Tambahan (Kalau Kamu Punya Senggang Sebelum Januari)

Kalau tiba-tiba hidupmu longgar:

• belajar Node2D & Control di Godot
• coba animasi sederhana (Tween)
• cobain Panel, VBox, HBox layout buat UI
• baca dasar-dasar OOP GDScript
• belajar cara bikin script reusable
• bikin tilemap (optional)

Ini semua percepat proses bulan depan.