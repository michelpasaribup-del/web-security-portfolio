# 🛡️ SecureAI — Sistem Deteksi URL Phishing & File Berbahaya (Trojan)

## 📖 Apa Itu Proyek Ini?

Bayangkan kamu menerima pesan WhatsApp atau email berisi link aneh, misalnya:
> "Selamat! Anda menang undian. Klik link ini untuk klaim hadiah: http://klaim-hadiah.xyz"

Atau file yang dikirim temanmu:
> "Ini foto liburan kita.exe"

Link dan file seperti itu bisa jadi **phishing** (penipuan untuk mencuri data pribadi seperti password, nomor rekening, atau data kartu kredit) atau **Trojan** (program jahat yang menyamar sebagai file biasa).

Proyek ini bernama **SecureAI** — sebuah aplikasi web yang bisa **memeriksa apakah sebuah link atau file berbahaya atau tidak**, menggunakan kecerdasan buatan (Artificial Intelligence / Machine Learning).

---

## 🎯 Masalah yang Ingin Dipecahkan

Setiap hari, jutaan orang menjadi korban penipuan online:
- **Phishing**: pelaku membuat website palsu yang mirip aslinya (misalnya "klikbca-login.com") untuk mencuri username dan password.
- **Trojan**: pelaku mengirim file `.exe` atau `.bat` yang terlihat seperti file biasa, tapi sebenarnya menjalankan program jahat di komputer korban.

Banyak orang awam tidak bisa membedakan link asli dan palsu. Proyek ini hadir untuk membantu mereka.

---

## 💡 Solusi yang Ditawarkan

SecureAI adalah aplikasi web yang bisa:
1. **Memeriksa URL (link)** — apakah link itu aman, phishing, atau tidak bisa diakses.
2. **Memeriksa file** — apakah file itu berbahaya (Trojan) atau aman.
3. **Memberikan penjelasan** — kenapa sebuah link dicurigai (bukan cuma "berbahaya", tapi juga alasannya).
4. **Membuka link secara virtual** — sistem tidak hanya menebak dari pola URL, tapi juga membuka halaman aslinya untuk memeriksa apakah ada form login palsu atau teks penipuan.

---

## 🧠 Bagaimana Cara Kerjanya? (Dijelaskan Sederhana)

### 1. Pelatihan AI
Sebelum bisa mendeteksi, AI dilatih dengan **235.795 contoh URL** yang sudah diketahui aman atau phishing (dataset PhiUSIIL). AI belajar dari ciri-ciri URL, seperti:
- Panjang URL
- Apakah pakai HTTPS atau tidak
- Jumlah angka dan huruf
- Ada tanda hubung atau tidak
- Apakah domainnya berupa alamat IP
- Dan masih banyak lagi (49 ciri)

Dari data itu, AI (algoritma Random Forest) belajar membedakan URL aman dan phishing. Setelah dilatih, akurasinya mencapai **100%** pada data uji.

### 2. Saat Pengguna Memasukkan URL
Ketika kamu memasukkan URL ke aplikasi:
1. **Sistem mengecek pola URL** — apakah mencurigakan atau tidak.
2. **Sistem membuka URL secara virtual** (live scanning) — untuk melihat apakah halaman itu punya form login palsu, teks penipuan, atau tidak bisa diakses.
3. **AI memberi prediksi** — apakah URL ini phishing atau aman.
4. **Sistem memberikan hasil** — "URL AMAN", "URL BERBAHAYA", atau "URL TIDAK DAPAT DIAKSES", lengkap dengan alasannya.

### 3. Saat Pengguna Memasukkan Nama File
Sistem memeriksa ekstensi file. Jika ekstensi berbahaya (`.exe`, `.bat`, `.vbs`, `.js`, `.scr`, `.cmd`, `.ps1`), sistem langsung menandai sebagai **TERINDIKASI TROJAN/MALWARE**.

---

##

🖼️ Tampilan Aplikasi

### Halaman Login
<img width="1920" height="1034" alt="Deteksi Trojan" src="https://github.com/user-attachments/assets/fe436c13-4abb-4657-9c3e-09149989d8ce" />

### Halaman Scan URL
<img width="1920" height="1037" alt="URL Tidak Dapat Diakses" src="https://github.com/user-attachments/assets/6d0ff964-92a5-4164-9c77-bc9ffca943bc" />


### Hasil: URL Aman
<img width="1920" height="1036" alt="Hasil URL Aman" src="https://github.com/user-attachments/assets/b34112b6-1cbb-4d61-82b9-53c8d90ec69b" />

### Hasil: URL Tidak Dapat Diakses
<img width="1920" height="1031" alt="Halaman Scan URL" src="https://github.com/user-attachments/assets/9e1498b6-fa21-469c-ae0c-feab4daffef9" />

### Deteksi Trojan
<img width="1920" height="1026" alt="Halaman Login" src="https://github.com/user-attachments/assets/00586a79-e7c9-4d87-b698-a5d7a3836fdf" />


🧪 Hasil Pengujian

Berikut beberapa contoh hasil pengujian yang sudah dilakukan:

### 1. URL Aman (Legitimate)
- **Input:** `https://google.com`
- **Hasil:** URL AMAN (Legitimate)
- **Penjelasan:** Halaman berhasil dibuka. Tidak ditemukan form login palsu atau teks penipuan. Ini adalah URL yang aman.

### 2. URL Tidak Dapat Diakses
- **Input:** `http://klikbca-login-update.xyz/verifikasi`
- **Hasil:** URL TIDAK DAPAT DIAKSES (Aman)
- **Penjelasan:** Domain tidak aktif atau diblokir. Meskipun tidak berbahaya (tidak bisa diakses), pola URL seperti ini patut diwaspadai karena meniru nama bank.

### 3. Deteksi Trojan
- **Input:** `virus.exe`
- **Hasil:** TERINDIKASI TROJAN/MALWARE
- **Penjelasan:** File dengan ekstensi `.exe` sangat berisiko. Sistem mendeteksi ekstensi berbahaya seperti `.exe`, `.bat`, `.vbs`, `.js`, `.scr`, `.cmd`, `.ps1`.

### 4. Performa Model
- **Algoritma:** Random Forest Classifier
- **Dataset:** PhiUSIIL Phishing URL Dataset (235.795 data latih, 10.000 data uji)
- **Akurasi:** 100%

---

## 🛠️ Teknologi yang Digunakan (Dijelaskan Sederhana)

| Teknologi | Fungsi |
|-----------|--------|
| **Python + Flask** | Menjalankan API (otak AI) di belakang layar |
| **Scikit-Learn** | Library machine learning untuk melatih model Random Forest |
| **BeautifulSoup** | Membaca isi halaman web (untuk live scanning) |
| **Laravel 11 (PHP)** | Membangun tampilan website yang interaktif |
| **Tailwind CSS** | Membuat tampilan website lebih menarik |
| **SQLite** | Menyimpan data pengguna (login/register) |
| **Three.js** | Membuat animasi 3D di halaman login |

---

## 📊 Dataset

- **Nama:** PhiUSIIL Phishing URL Dataset
- **Jumlah Data:** 235.795 data latih, 10.000 data uji
- **Pelatihan:** Dilakukan di Google Colab (`Website_Pendeteksi_Link_URL_Phishing.ipynb`)

Dataset ini berisi ribuan contoh URL yang sudah dilabeli aman atau phishing, digunakan untuk melatih AI agar bisa mengenali pola phishing.

---

## 📁 Struktur Folder

- `/aplikasi` — Kode utama website Laravel (Controller, Model).
- `/sumber daya` — Kode tampilan (Blade/HTML/CSS).
- `/rute` — Pengaturan URL (routes).
- `Website_Pendeteksi_Link_URL_Phishing.ipynb` — Notebook pelatihan model di Google Colab.
- `app.py` — API Flask untuk live scanning.
- `model_phishing_235k.pkl` — Model Random Forest yang sudah dilatih.

---

## ⚙️ Cara Menjalankan (Untuk Pengembang)

1. Jalankan API Python: `python app.py`
2. Jalankan Laravel: `php artisan serve`
3. Buka `http://127.0.0.1:8000` di browser

---

## 📄 Lisensi

MIT License — lihat file [LISENSI](LISENSI)

---

## 👨‍💻 Tentang Proyek

Proyek ini dibuat sebagai **Tugas Portofolio AI** untuk mendeteksi URL Phishing dan file Trojan menggunakan Machine Learning (Random Forest) dan Live Scanning. Tujuannya adalah membantu orang awam mengenali link dan file berbahaya sebelum menjadi korban penipuan online.
