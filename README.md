# HabitBaik, landing page

Halaman depan https://habitbaik.id. HTML statis tanpa proses build, diterbitkan lewat GitHub Pages dari cabang `main`.

- `index.html`: seluruh isi, gaya, gambar tanaman (SVG), dan animasi mockup.
- `gambar`: avatar contoh, thumbnail habit, dan `bagikan.png` untuk pratinjau tautan.
- `huruf`: Gabarito dan Plus Jakarta Sans (lisensi SIL OFL 1.1), disimpan sendiri supaya tidak memanggil server lain.

Setiap mockup adalah urutan tahap di akhir `index.html`: angka di daftar durasi adalah lama tiap tahap dalam milidetik. Animasi bisa dijeda, dan berhenti sendiri bila pengunjung mematikan gerak di perangkatnya.

Untuk melihatnya di komputer, jalankan `python3 -m http.server 8080` di folder ini, lalu buka http://localhost:8080.
