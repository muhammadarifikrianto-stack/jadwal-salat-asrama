🕌 Jadwal Salat Asrama

Website sederhana, responsif, dan offline-ready untuk membantu penghuni asrama melihat jadwal salat dengan cepat dan jelas.

Website ini dirancang dengan pendekatan minimalis monochrome agar informasi penting seperti waktu adzan, presensi, batas keterlambatan, lokasi, dan jadwal salat berikutnya dapat dilihat dengan mudah melalui perangkat mobile maupun desktop.

---

✨ Fitur Utama

- 🕌 Menampilkan jadwal salat asrama
- 📅 Tanggal otomatis mengikuti tanggal perangkat
- ⏰ Jam real-time
- ⏱️ Countdown menuju waktu presensi berikutnya
- 🚦 Status jadwal secara otomatis:
  - Belum waktunya
  - Waktu presensi
  - Terlambat
- 🔊 Informasi waktu adzan
- ⏱️ Informasi waktu presensi
- 🚫 Informasi batas waktu keterlambatan
- 📍 Informasi lokasi salat
- 🏢 Informasi lantai ganjil dan genap
- 🔘 Filter jadwal berdasarkan lantai
- 📱 Responsive design untuk perangkat mobile dan desktop
- 🌐 Dapat digunakan tanpa koneksi internet
- ⚡ Tidak membutuhkan framework atau library eksternal
- 📄 Seluruh website berada dalam satu file "index.html"
- 🚀 Dapat di-host secara gratis menggunakan GitHub Pages

---

🎯 Tujuan

Website ini dibuat untuk mempermudah penghuni asrama dalam mendapatkan informasi jadwal salat secara cepat.

Fokus utama desain adalah:

«Informasi yang penting harus dapat dilihat dalam beberapa detik.»

Karena itu, website menempatkan jadwal salat berikutnya, waktu presensi, countdown, lokasi, dan status keterlambatan sebagai informasi utama.

---

🧭 Informasi yang Ditampilkan

Setiap jadwal salat memiliki informasi:

Informasi| Keterangan
🕌 Salat| Nama salat
📍 Lokasi| Masjid atau lokasi pelaksanaan
🏢 Lantai| Lantai ganjil, genap, atau ALL
🔊 Adzan| Waktu adzan
⏱️ Presensi| Batas waktu presensi
🚫 Terlambat| Waktu mulai dianggap terlambat

---

🏢 Lokasi Salat

Website mendukung beberapa lokasi berdasarkan pembagian lantai asrama:

Masjid Baitul Maal (MBM)

Digunakan untuk penghuni:

«Lantai Genap»

Masjid Ash-Shiddiq

Digunakan untuk penghuni:

«Lantai Ganjil»

Maghrib

Pelaksanaan:

«Depan lift masing-masing lantai»

---

📌 Catatan Asrama

Website juga menampilkan beberapa ketentuan penting:

- 🩴 Shalat Subuh dan Isya di Masjid Baitul Maal boleh menggunakan sandal.
- 👕 Gunakan pakaian yang sopan.

---

🛠️ Teknologi

Website ini dibuat menggunakan teknologi web dasar:

- HTML5
- CSS3
- JavaScript Vanilla

Tidak menggunakan:

- React
- Vue
- Angular
- Bootstrap
- Tailwind CSS
- Library JavaScript eksternal
- API eksternal

Dengan demikian, website dapat berjalan secara mandiri tanpa membutuhkan koneksi internet.

---

📂 Struktur Project

Project ini dibuat sesederhana mungkin.

jadwal-salat-asrama/
│
└── index.html

Seluruh komponen website berada dalam satu file:

index.html

File tersebut berisi:

- Struktur HTML
- Styling CSS
- Logika JavaScript
- Data jadwal
- Sistem countdown
- Sistem status jadwal
- Sistem filter lantai

---

🚀 Menjalankan Secara Lokal

Tidak diperlukan instalasi khusus.

Cukup:

1. Download atau clone repository.
2. Buka folder project.
3. Buka file:

index.html

4. Jalankan menggunakan browser.

Website dapat berjalan langsung di:

- Google Chrome
- Microsoft Edge
- Mozilla Firefox
- Safari
- Browser modern lainnya

---

🌐 Deploy ke GitHub Pages

Website dapat dipublikasikan secara gratis menggunakan GitHub Pages.

1. Buat Repository

Buat repository baru di GitHub.

Contoh nama repository:

jadwal-salat-asrama

2. Upload File

Upload file:

index.html

ke repository.

Pastikan nama file utama adalah:

index.html

3. Aktifkan GitHub Pages

Buka:

Settings
→ Pages

Kemudian pilih:

Source: Deploy from a branch
Branch: main
Folder: / (root)

Simpan pengaturan tersebut.

Setelah proses deployment selesai, website dapat diakses melalui alamat GitHub Pages yang diberikan oleh GitHub.

---

📱 Konsep Desain

Website menggunakan pendekatan desain:

«Minimalist • Monochrome • High Contrast • Mobile First»

Tujuan desain adalah mengurangi distraksi dan membuat informasi utama lebih mudah dibaca.

Elemen visual utama menggunakan warna hitam, putih, dan abu-abu agar:

- Kontras tinggi
- Mudah dibaca
- Tidak terlalu ramai
- Ringan
- Cocok untuk penggunaan sehari-hari
- Nyaman digunakan pada layar smartphone

---

⚙️ Cara Mengubah Jadwal

Data jadwal dapat ditemukan di dalam file:

index.html

Cari bagian:

const jadwalSenin = [

Di dalam bagian tersebut terdapat data:

{
  prayer: "Subuh",
  icon: "🌅",
  location: "Masjid Baitul Maal",
  floor: "genap",
  floorLabel: "Lantai Genap",
  adzan: "04:46",
  presensi: "04:56",
  late: "04:57"
}

Keterangan:

prayer     = Nama salat
icon       = Ikon salat
location   = Lokasi pelaksanaan
floor      = Kategori lantai
floorLabel = Label lantai
adzan      = Waktu adzan
presensi   = Waktu presensi
late       = Batas waktu terlambat

---

🔮 Pengembangan Selanjutnya

Beberapa fitur yang dapat dikembangkan pada versi berikutnya:

- 📅 Jadwal berbeda untuk setiap hari Senin–Minggu
- 🔔 Notifikasi waktu salat
- 📲 Progressive Web App (PWA)
- 📥 Instalasi website sebagai aplikasi
- 🌙 Dark Mode
- 🔊 Pengingat suara
- 🗓️ Kalender jadwal mingguan
- 🕌 Integrasi jadwal salat otomatis
- ⚙️ Halaman pengaturan jadwal
- 💾 Penyimpanan jadwal menggunakan LocalStorage
- 👤 Mode personal berdasarkan lantai pengguna
- 📊 Statistik kedisiplinan presensi
- 🔄 Sinkronisasi jadwal secara online

---

📜 Lisensi

Project ini dibuat untuk keperluan pribadi dan lingkungan asrama.

Silakan gunakan, modifikasi, dan kembangkan sesuai kebutuhan.

---

🤲 Penutup

Semoga website sederhana ini dapat membantu penghuni asrama untuk lebih mudah mengetahui jadwal salat dan menjaga ketepatan waktu dalam beribadah.

«"Sesungguhnya salat itu adalah kewajiban yang ditentukan waktunya atas orang-orang yang beriman."»

— QS. An-Nisa: 103

---

Made with ❤️, HTML, CSS, and JavaScript.

🕌 Jadwal Salat Asrama
