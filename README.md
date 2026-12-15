# Sistem Informasi Penyewaan Peralatan Piknik (Tulip.projectt)
> **Implementasi Pengerasan Keamanan Berbasis OWASP Top 10, HTTP Security Headers, dan Arsitektur UI/UX Responsif Zero Inline Code**  
> Proyek Pengembangan & Pengamanan Sistem Informasi Web — Mata Kuliah Cyber Security.

---

## 🌐 1. Informasi Aplikasi & Deskripsi


## 🌐 Akses Live Deployment (Vercel)

Kunjungi website Tulip.projectt melalui tautan berikut:

- 🌐 [Kunjungi Dashboard Pelanggan](https://www.penyewaanpikniktulip.my.id/pelanggan/dashboard.php)
- 🔐 [Kunjungi Login Admin](https://www.penyewaanpikniktulip.my.id/auth/login_admin.php)
- **Git Repository URL:** `https://github.com/deaannd994-art/penyewaan_piknik`
- **Localhost Development URL:** `http://localhost/penyewaan_piknik`

### Deskripsi Ringkas Aplikasi
**Tulip.projectt** adalah aplikasi web penyewaan perlengkapan piknik estetik dan kegiatan rekreasi luar ruangan (*outdoor leisure*). Aplikasi ini dirancang untuk menjembatani kebutuhan pelanggan dalam memilih paket piknik (Movie Set, Birthday Set, Cheerfull Set, Kids Set, dsb.), staf admin dalam mengelola inventaris serta verifikasi pembayaran, dan pemilik (*owner*) dalam menganalisis pertumbuhan bisnis melalui visualisasi pendapatan dan log audit keamanan terintegrasi.

Seluruh arsitektur aplikasi telah diperkeras (*security hardened*) mengacu pada standar keamanan web **OWASP Top 10:2021**, menerapkan perlindungan **HTTP Security Headers**, memisahkan konfigurasi sensitif di luar kode sumber, serta mengusung antarmuka yang patuh pada kebijakan **Content-Security-Policy (CSP)**.

### 🎓 Potensi Pengembangan Skripsi & Penelitian Lanjutan
1. **Dynamic Pricing & Demand Forecasting Menggunakan Machine Learning:**  
   Pengembangan algoritma prediksi permintaan (misal: *SARIMA*, *Random Forest Regression*, atau *XGBoost*) untuk menyesuaikan tarif sewa peralatan piknik secara dinamis berdasarkan data historis pemesanan, musim liburan (*peak season*), dan akhir pekan.
2. **Sistem Deteksi Anomali Transaksi & Ancaman Siber Berbasis Log Audit (*SIEM Integration*):**  
   Pemanfaatan log aktivitas untuk mendeteksi serangan terdistribusi (*Distributed Brute-force* / *Credential Stuffing*) atau manipulasi perilaku checkout menggunakan model *unsupervised learning*.

---

## ✨ 2. Daftar Fitur Utama (Berdasarkan Hak Akses / Role)

Aplikasi menerapkan sistem kendali akses berbasis peran (**Role-Based Access Control / RBAC**) yang memisahkan hak istimewa secara tegas di tingkat server:

### A. Fitur Pelanggan (Customer)
- **Registrasi & Autentikasi Mandiri:** Pendaftaran akun dengan penegakan kebijakan password kuat (NIST SP 800-63B) dan verifikasi anti-bot.
- **Login Terproteksi:** Autentikasi dengan proteksi *brute-force rate limiting* dan isolasi sesi multi-tab.
- **Katalog Interaktif:** Eksplorasi inventaris peralatan piknik lengkap dengan pencarian langsung (*live search*) dan status ketersediaan stok realtime.
- **Keranjang Belanja Dinamis:** Tambah item, pilih item secara selektif, ubah jumlah pesanan, dan kalkulasi estimasi biaya otomatis.
- **Checkout Multi-Item Aman:** Checkout transaksi dengan validasi ulang harga barang langsung di sisi server (mencegah manipulasi harga sisi klien).
- **Unggah Bukti Pembayaran:** Upload bukti transfer dengan validasi tipe berkas aman, sanitasi nama file acak, dan isolasi direktori penyimpanan.
- **Riwayat & Detail Transaksi:** Pemantauan status pesanan (`menunggu`, `diproses`, `disetujui`, `selesai`, `dibatalkan`) dengan proteksi penuh terhadap **Insecure Direct Object Reference (IDOR)**.

### B. Fitur Admin (Staff Operasional)
- **Dashboard Ringkasan Operasional:** Pemantauan metrik pesanan masuk, stok peralatan menipis, dan grafik tren pendapatan harian.
- **CRUD Inventaris Peralatan:** Tambah, lihat, ubah, hapus (dilindungi token CSRF), dan alihkan status ketersediaan peralatan secara instan.
- **Verifikasi Transaksi Sewa:** Konfirmasi keabsahan bukti transfer pembayaran, persetujuan pesanan sewa, dan pembaruan status operasional.
- **Audit Logs Monitoring:** Pemantauan log aktivitas sistem dan potensi insiden keamanan.

### C. Fitur Owner (Pemilik Usaha)
- **Executive Dashboard:** Visualisasi grafik tren pendapatan tahunan dan ringkasan omset total bisnis.
- **Laporan Transaksi Finansial & Ekspor CSV:** Rekapitulasi riwayat transaksi dengan filter rentang tanggal serta fitur unduh laporan format CSV.
- **Pusat Pemantauan Keamanan (*Security Audit Trail*):** Pemantauan histori akses, aktivitas pengguna, dan jejak audit sistem.

---

## 💻 3. Teknologi yang Digunakan (*Tech Stack*)

| Komponen | Teknologi / Library | Keterangan & Standar Keamanan |
|---|---|---|
| **Bahasa Pemrograman** | PHP 8.2+ | Menerapkan *Strict Types*, Exception Handling, dan sanitasi input/output menyeluruh. |
| **Basis Data** | MySQL 8.0 / MariaDB 10.4 (InnoDB) | Primary Key & Foreign Key menggunakan **UUID v4**, menjaga integritas referensial antar tabel. |
| **Database Driver** | PHP Data Objects (PDO Native) | **100% Native Prepared Statements** untuk mencegah SQL Injection secara mutlak. |
| **Manajemen Dependensi** | Composer 2 | Dependensi bersih dari kerentanan yang diketahui (`composer audit`: 0 vulnerability). |
| **Tampilan (Frontend)** | HTML5 Semantik & CSS3 Modern | Tema *Aesthetic Picnic* dengan **CSS Custom Properties**, **CSS Grid**, dan **Flexbox**. |
| **Logika Frontend** | Vanilla JavaScript (ES6+) | Event listener modular eksternal, mendukung kebijakan **Content-Security-Policy (CSP)**. |
| **Visualisasi Data** | Chart.js | Visualisasi grafik operasional dan pendapatan secara responsif. |
| **Web Server & Hosting** | Apache / Nginx & Vercel Serverless | Penerapan **HTTP Security Headers** ketat (CSP, HSTS, XFO, XCTO, Referrer & Permissions Policy). |

---

## 🛠️ 4. Panduan Menjalankan Secara Lokal

Ikuti langkah-langkah berikut untuk menjalankan aplikasi pada lingkungan pengembangan lokal:

### Langkah 1: Kloning Repositori
```bash
git clone https://github.com/deaannd994-art/penyewaan_piknik.git penyewaan_piknik
cd penyewaan_piknik
```

### Langkah 2: Pemasangan Dependensi
```bash
composer install
```

### Langkah 3: Impor Basis Data & Konfigurasi Lokal
1. Pastikan servis **MySQL** lokal sudah aktif.
2. Buat database baru dan impor berkas skema SQL yang tersedia di akar proyek.
3. Atur konfigurasi koneksi basis data dan parameter keamanan melalui variabel environment server lokal Anda (jangan pernah mencantumkan kredensial sensitif ke dalam kode sumber maupun repositori publik).

### Langkah 4: Akses Aplikasi di Browser
Buka peramban web dan akses aplikasi melalui URL lokal atau URL deployment utama.

---

## 🛡️ 5. Implementasi Pengerasan Keamanan (OWASP Top 10 & Secure Coding Standards)

Arsitektur aplikasi dirancang mengacu pada kerangka kerja **OWASP Top 10:2021**:

| Kategori OWASP Top 10 | Mekanisme Teknis Implementasi |
|---|---|
| **A01: Broken Access Control** | • Middleware otorisasi memisahkan hak akses antar peran (`admin`, `owner`, `pelanggan`) dan menolak akses tidak sah dengan HTTP `403 Forbidden`.<br>• Proteksi IDOR memastikan pengguna hanya dapat mengakses data transaksi miliknya sendiri.<br>• Validasi format UUID v4 pada parameter pengenal data. |
| **A02: Cryptographic Failures** | • Penyimpanan kata sandi menggunakan kombinasi *keyed hashing* dengan secret pepper dan algoritma modern `Argon2id` (dengan opsi fallback aman).<br>• Seluruh kunci rahasia dan kredensial diisolasi di luar repositori kode sumber. |
| **A03: Injection (SQLi & XSS)** | • Pencegahan SQL Injection dengan **PDO Native Prepared Statements** (`ATTR_EMULATE_PREPARES => false`).<br>• Pencegahan XSS melalui fungsi *escaping* karakter HTML (`htmlspecialchars`) pada seluruh output dinamis. |
| **A04: Insecure Design & Automated Threats** | • Verifikasi anti-bot pada formulir autentikasi.<br>• Mekanisme *Rate Limiting* untuk menangkal serangan *brute-force* dengan pembatasan sementara (`429 Too Many Requests`). |
| **A05: Security Misconfiguration** | • Penerapan HTTP Security Headers lengkap (`Content-Security-Policy`, `Strict-Transport-Security`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`).<br>• Penghapusan header informasi server (`X-Powered-By`) dan pembatasan eksekusi skrip di direktori unggahan. |
| **A06: Vulnerable and Outdated Components** | • Pengelolaan dependensi terpusat via Composer dan audit keamanan rutin dengan hasil **0 vulnerability**. |
| **A07: Identification and Authentication Failures** | • Penerapan kebijakan kata sandi kuat sesuai standar NIST SP 800-63B (kombinasi huruf besar, huruf kecil, angka, dan simbol).<br>• Pengerasan cookie sesi (`HttpOnly`, `SameSite`, `Secure` pada HTTPS), isolasi sesi antar area peran, dan regenerasi ID sesi saat login untuk mencegah *Session Fixation*. |
| **A08: Software and Data Integrity Failures** | • Proteksi **Cross-Site Request Forgery (CSRF)** menggunakan token acak kriptografis yang divalidasi di sisi server pada setiap permintaan `POST`. |
| **A09: Security Logging and Monitoring Failures** | • Pencatatan otomatis peristiwa penting dan anomali keamanan (login sukses/gagal, pelanggaran akses, perubahan data) ke sistem audit log.<br>• Dasbor pemantauan log audit bagi pengelola untuk mendeteksi indikasi serangan. |
| **A10: Server-Side Request Forgery (SSRF)** | • Resolusi path internal terpusat tanpa menerima pemanggilan URL eksternal sembarangan dari input pengguna. |

---

## 🤖 6. Ringkasan Penggunaan AI Agent

Dalam pengerjaan, refactoring arsitektur, dan pengerasan keamanan proyek ini, pengembang memanfaatkan asisten **Google Antigravity IDE (didukung oleh model Gemini dari Google DeepMind)** untuk:
1. **Security Architecture Hardening:** Merancang modul header keamanan HTTP dan skema penyimpanan kata sandi yang kuat.
2. **Refactoring Content-Security-Policy (CSP):** Merapikan pemisahan aset CSS dan JavaScript eksternal agar patuh terhadap kebijakan CSP.
3. **Verifikasi & Pengujian Keamanan:** Membantu menyusun skenario uji mandiri terhadap parameter OWASP Top 10 serta memverifikasi hasil implementasi secara manual oleh pengembang melalui *code review*, uji coba langsung di browser, dan pemeriksaan lintas perangkat.

---

## 📊 7. Ringkasan Hasil Pengujian Keamanan Mandiri

Pengujian keamanan dilakukan terhadap 8 aspek evaluasi utama dengan hasil **100% Lolos**:

| No | Aspek Pengujian | Ekspektasi Keamanan | Status |
|:--:|---|---|:---:|
| **1** | **SQL Injection pada Login** | Sistem menolak payload injeksi dan tidak terjadi bypass autentikasi (`401 Unauthorized`). | **PASSED** |
| **2** | **Cross-Site Scripting (XSS)** | Input karakter berbahaya di-escape menjadi entitas HTML aman saat dirender. | **PASSED** |
| **3** | **Kontrol Akses (RBAC) & IDOR** | Akses lintas peran dan akses data milik pengguna lain ditolak (`403 Forbidden`). | **PASSED** |
| **4** | **Brute-Force & Rate Limiting** | Percobaan login gagal berulang diblokir sementara (`429 Too Many Requests`). | **PASSED** |
| **5** | **Kebijakan Password Lemah** | Pendaftaran kata sandi lemah ditolak di sisi server (`400 Bad Request`). | **PASSED** |
| **6** | **HTTP Security Headers** | Header keamanan lengkap aktif dan header pembocor versi server terhapus. | **PASSED** |
| **7** | **Pencegahan Secret Leak** | Berkas kredensial sensitif diabaikan oleh Git dan tidak ada *hardcoded secret* di repositori. | **PASSED** |
| **8** | **Audit Dependensi** | Tidak ditemukan celah kerentanan pada seluruh pustaka terpasang (`0 Vulnerability`). | **PASSED** |

---

## 📜 Lisensi & Hak Cipta
Dikembangkan oleh **Dea Ananda** untuk proyek akademik Tugas Besar Cyber Security. Hak Cipta dilindungi undang-undang. Diperuntukkan bagi tujuan edukasi dan pengembangan sistem informasi yang aman dan andal.
