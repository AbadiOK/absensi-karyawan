# HRMS - Human Resource Management System (People)

Aplikasi web **Sistem Informasi Absensi & Manajemen Karyawan** berbasis HTML, CSS, Vanilla JavaScript, dan server Python sederhana dengan penyimpanan data berformat JSON.

## Fitur Utama

- **Autentikasi & Hak Akses Berbasis Role (RBAC)**:
  - **User**: Dashboard pribadi, absensi Check-In/Check-Out, riwayat absensi pribadi, dan pengajuan ketidakhadiran.
  - **Manager**: Semua fitur karyawan untuk lingkup divisinya, KPI tim divisi, approval pengajuan divisi, dan rekapitulasi laporan divisi.
  - **Admin**: Akses penuh seluruh perusahaan, manajemen data karyawan (Master Data), CRUD absensi, override approval, dan rekapitulasi seluruh divisi.
- **Dashboard Utama**: Ringkasan KPI kehadiran (Tepat Waktu, Terlambat, Izin, Sakit, Cuti, Alpa, Pulang Cepat), grafik batang keterlambatan 7 hari terakhir, serta tabel persentase per divisi (Admin).
- **Absensi Karyawan (Check-In & Check-Out)**: Pencatatan jam masuk (`08:00`) dan jam pulang (`17:00`) dengan dukungan verifikasi foto kamera dan perhitungan keterlambatan / pulang cepat otomatis.
- **History / Data Absensi**: Daftar riwayat absensi dengan filter nama, tanggal, status, dan divisi, pratinjau bukti foto, serta fitur tambah/ubah/hapus data oleh Admin.
- **Pengajuan & Approval Ketidakhadiran**: Pengajuan Cuti, Izin, dan Sakit (menghitung hari kerja Senin–Jumat, validasi bentrok jadwal, serta pemotongan kuota cuti otomatis saat disetujui).
- **Report / Rekapitulasi**: Rekapitulasi statistik kehadiran dan persentase kehadiran per karyawan.
- **Cetak & Ekspor**: Dukungan Cetak langsung (`window.print`), unduh **PDF** (`jsPDF` + `autoTable`), dan unduh **Excel (`.xlsx`)** (`SheetJS`) sesuai menu dan filter yang aktif.

## Struktur Proyek

```text
absensi-karyawan/
├── index.html              # Antarmuka utama aplikasi (Login, Dashboard, Modul HRMS)
├── server.py               # Server HTTP lokal Python & endpoint API penyimpanan JSON
├── css/
│   └── style.css           # Styling kustom aplikasi
├── js/
│   └── app.js              # Logika aplikasi, RBAC, perhitungan absensi, dan ekspor
└── data/
    ├── karyawan.json       # Data master karyawan
    ├── absensi.json        # Data catatan absensi
    ├── pengajuan.json      # Data pengajuan cuti/izin/sakit
    └── seed/               # Cadangan data awal untuk reset
        ├── karyawan.json
        ├── absensi.json
        └── pengajuan.json
```

## Cara Menjalankan

### 1. Menggunakan Server Python (Direkomendasikan)

Mode ini mengaktifkan penyimpanan permanen ke file `data/*.json` serta unggah foto absensi ke folder `uploads/`.

1. Pastikan Python 3 sudah terpasang.
2. Jalankan perintah berikut di direktori root proyek:
   ```bash
   python server.py
   ```
3. Buka browser dan akses `http://localhost:8000`.

### 2. Menggunakan Web Server Statis (mis. XAMPP / Apache)

Letakkan folder proyek di `htdocs` lalu akses melalui browser (mis. `http://localhost/absensi-karyawan`).
Jika dijalankan tanpa `server.py`, perubahan data akan disimpan sementara di `localStorage` browser (`absensi_db_v2`).

## Akun Demo

Semua akun demo menggunakan password **`123456`**:

| Role | Nama | Divisi | Email |
| :--- | :--- | :--- | :--- |
| **User** | Andi Pratama | IT | `andi@perusahaan.id` |
| **Manager** | Rizky Maulana | IT | `rizky@perusahaan.id` |
| **Admin** | Siti Rahma | HRD | `siti@perusahaan.id` |

## Endpoint API (`server.py`)

| Method | Endpoint | Keterangan |
| :--- | :--- | :--- |
| `GET` | `/api/ping` | Mengecek ketersediaan server backend |
| `POST` | `/api/simpan` | Menyimpan data `karyawan`, `absensi`, dan `pengajuan` ke `data/*.json` |
| `POST` | `/api/upload-foto` | Menyimpan foto check-in/check-out (base64 JPEG) ke direktori `uploads/` |
| `POST` | `/api/reset` | Mengembalikan file `data/*.json` ke kondisi awal dari `data/seed/*.json` |

## Teknologi yang Digunakan

- **Frontend**: HTML5, CSS3, Bootstrap 5.3.3, Vanilla JavaScript
- **Library Ekspor (CDN)**: jsPDF 2.5.1, jsPDF-AutoTable 3.8.2, SheetJS (`xlsx` 0.18.5)
- **Backend**: Python 3 (`http.server`, `socketserver`)
- **Penyimpanan**: JSON files / Browser `localStorage`