# Game Tembak AR

Game tembak-tembakan di browser HP. Kamera belakang jadi layar permainan, dan orang yang terlihat di kamera otomatis ditandai sebagai musuh.

## Fitur

- Scope di tengah layar, tombol tembak di kiri dan kanan
- Empat senjata yang bisa dipilih
- Deteksi orang otomatis dengan COCO-SSD (TensorFlow.js)
- Bar darah, skor, suara tembakan, dan getar (jika HP mendukung)
- Isi ulang otomatis saat peluru habis, atau lewat tombol **Isi ulang**

## Yang dibutuhkan

- HP dengan kamera dan browser baru (Chrome atau Safari)
- Koneksi internet untuk memuat pendeteksi orang
- Halaman dibuka lewat `https`

## Cara menjalankan

1. Ganti nama `game-tembak-ar.html` menjadi `index.html`.
2. Unggah ke hosting `https`, misalnya Netlify atau GitHub Pages.
3. Buka link-nya di HP, lalu putar ke posisi mendatar.
4. Tekan **Mulai main** dan izinkan akses kamera.

## Cara bermain

1. Arahkan scope ke pemain lain.
2. Tekan **Tembak**. Untuk AK, M4, dan SMG, tahan tombol agar menembak terus. Sniper menembak sekali tiap ditekan.
3. Ganti senjata lewat tombol di bagian bawah.

Musuh yang tumbang memberi 100 poin, atau 150 poin jika tembakan terakhir kena kepala. Kena kepala juga menggandakan damage. Musuh yang tumbang bisa hidup lagi setelah 3 detik.

## Senjata

| Senjata | Damage | Jeda tembak | Isi magasin |
|---|---|---|---|
| AK | 34 | 140 ms | 30 |
| M4 | 26 | 100 ms | 30 |
| SMG | 17 | 65 ms | 40 |
| Sniper | 100 | 1100 ms | 5 |

Darah musuh 100. Nilai senjata bisa diubah di bagian `GUNS` dalam kode.

## Keterbatasan

- Belum dites di perangkat HP.
- Belum bisa membedakan kawan dan lawan.
- Nomor musuh bisa berganti, dan darahnya penuh lagi, jika orangnya hilang dari kamera atau bergerak cepat.
- Di HP lama deteksi mungkin lambat.

## Keamanan dan etika

- Mainkan hanya dengan orang yang setuju jadi target.
- Pilih tempat tertutup atau halaman sendiri, jauh dari jalan dan tangga.
- Perhatikan langkah saat melihat layar.
- Kode ini tidak menyimpan atau mengirim gambar kamera; deteksi berjalan di HP.
