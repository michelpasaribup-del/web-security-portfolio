# Klasifikasi URL Phishing Menggunakan Random Forest pada Dataset PhiUSIIL 235K dengan Live Web Scanning Berbasis Machine Learning

Website klasifikasi URL phishing menggunakan algoritma Random Forest pada dataset PhiUSIIL 235K dengan live web scanning untuk mendeteksi halaman phishing secara langsung.

## Deskripsi Proyek

Proyek ini dibuat untuk memenuhi Tugas Portofolio AI. Aplikasi ini membantu pengguna memeriksa apakah sebuah URL (link) berpotensi phishing atau file berbahaya (Trojan) sebelum dibuka.

Cara kerja singkat:
- **URL Phishing** → sistem memeriksa pola URL menggunakan model Random Forest (49 fitur) dan membuka URL secara virtual (live scanning) untuk mendeteksi form login palsu atau teks penipuan.
- **File Trojan** → sistem memeriksa ekstensi file berbahaya seperti `.exe`, `.bat`, `.vbs`, `.js`, `.scr`, `.cmd`, `.ps1`.


🖼️ Tampilan Aplikasi

### Halaman Login
<img width="1920" height="1034" alt="Deteksi Trojan" src="https://github.com/user-attachments/assets/fe436c13-4abb-4657-9c3e-09149989d8ce" />

untuk masuk ke aplikasih nya kita perlua login terlebih dahulu

### Halaman Scan URL
<img width="1920" height="1037" alt="URL Tidak Dapat Diakses" src="https://github.com/user-attachments/assets/6d0ff964-92a5-4164-9c77-bc9ffca943bc" />

setelah login kita akan masuk ke desbord, disini kita bisa mengecek link url berbahaya seperti phishing hingga mengecek file berbahaya seperti trojan

### Hasil: URL Aman
<img width="1920" height="1036" alt="Hasil URL Aman" src="https://github.com/user-attachments/assets/b34112b6-1cbb-4d61-82b9-53c8d90ec69b" />

# tes pertama
disini saya sudah mengetes link url di aplikasih yang saya buat dan hasilnya url yang saya cek aman untuk di bukak atau di akses


### Hasil: URL Tidak Dapat Diakses
<img width="1920" height="1031" alt="Halaman Scan URL" src="https://github.com/user-attachments/assets/9e1498b6-fa21-469c-ae0c-feab4daffef9" />

# tes kedua
disini saya sudah mengetes link url di aplikasih yang saya buat dan hasinya url aman tidak mengandung phising tetapi link url yang saya tes kosong isi url nya di dalam hingga tidak bisa di akses

### Hasil: URL Berbahaya (Phishing)
<img width="1920" height="1034" alt="Hasil URL Berbahaya Phishing" src="LINK_GAMBAR_YANG_BARU.png" />

# tes ketiga
disini saya sudah mengetes link url di aplikasih yang saya buat dan hasinya  url berbahaya phising yang menandakan url yang kita tes mengandung phising 


### Deteksi Trojan
<img width="1920" height="1026" alt="Halaman Login" src="https://github.com/user-attachments/assets/00586a79-e7c9-4d87-b698-a5d7a3836fdf" />

# tes keempat
disini saya sudah mengetes file di aplikasih yang saya buat dan hasinya terdeteksi file nya berisi troja dan malware menandakan filenya berbahaya  untuk di bukak 


## Hasil Pengujian

### 1. URL Aman (Legitimate)
- Input: `https://google.com`
- Hasil: **URL AMAN (Legitimate)**
- Keterangan: Halaman berhasil dibuka, tidak ditemukan form login palsu atau teks penipuan.

### 2. URL Tidak Dapat Diakses
- Input: `http://klikbca-login-update.xyz/verifikasi`
- Hasil: **URL TIDAK DAPAT DIAKSES (Aman)**
- Keterangan: Domain tidak aktif/diblokir. Pola URL mencurigakan patut diwaspadai.

### 3. Deteksi Trojan
- Input: `virus.exe`
- Hasil: **TERINDIKASI TROJAN/MALWARE**
- Keterangan: File dengan ekstensi `.exe` sangat berisiko. Sistem mendeteksi ekstensi berbahaya.

### 4. Performa Model
- Algoritma: Random Forest Classifier
- Dataset: PhiUSIIL Phishing URL Dataset (235.795 data latih, 10.000 data uji)
- Akurasi: 100%

## Dataset

- Nama: PhiUSIIL Phishing URL Dataset
- Jumlah Data: 235.795 data latih, 10.000 data uji
- Pelatihan: Google Colab (`Website_Pendeteksi_Link_URL_Phishing.ipynb`)

## Teknologi

- Backend AI: Python (Flask, Scikit-Learn, BeautifulSoup)
- Frontend Web: Laravel 11 (PHP), Tailwind CSS
- Database: SQLite

## Struktur Folder

- `/aplikasi` — Kode utama website Laravel (Controller, Model)
- `/sumber daya` — Kode tampilan (Blade/HTML/CSS)
- `/rute` — Pengaturan URL (routes)
- `Website_Pendeteksi_Link_URL_Phishing.ipynb` — Notebook pelatihan model di Google Colab
- `app.py` — API Flask untuk live scanning
- `model_phishing_235k.pkl` — Model Random Forest yang sudah dilatih


