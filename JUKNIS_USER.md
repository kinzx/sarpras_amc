# Juknis Pengguna SIM-SARPRAS RS AMC

**Versi:** 1.0  
**Tanggal:** 2026-11-12  
**Aplikasi:** SIM-SARPRAS (Sistem Informasi Manajemen Sarana & Prasarana)  
**Target Pengguna:** Admin Sarpras, Teknisi Pemeliharaan, Petugas Inventaris, Manajemen RS

---

## 1. Pendahuluan

### 1.1 Tujuan
Dokumen ini merupakan panduan operasional standar bagi pengguna SIM-SARPRAS RS AMC dalam mengelola data aset/inventaris, jadwal pemeliharaan (maintenance), perbaikan kerusakan, kalibrasi alat, serta pencetakan label QR Code/Barcode.

### 1.2 Ruang Lingkup
- **Modul Inventaris (Barang/Kategori/Ruang)**
- **Modul Pemeliharaan Rutin (Maintenance)**
- **Modul Perbaikan Kerusakan**
- **Modul Kalibrasi Alat**
- **Modul Guest Scan (QR Code Publik)**
- **Modul Manajemen Pengguna (khusus Admin)**
- **Dashboard & Laporan**

### 1.3 Hak Akses per Role
| Role | Akses |
|------|-------|
| **Superadmin** | Full akses: Semua modul + Manajemen Pengguna & Role |
| **Admin Sarpras** | Full akses operasional + Manajemen Pengguna (`/pengguna`) |
| **Teknisi** | Barang, Maintenance, Perbaikan, Kalibrasi, Scan |
| **Petugas Inventaris** | Barang (CRUD), Kategori, Ruang, Scan, Cetak QR/Barcode |

---

## 2. Akses & Login

### 2.1 URL Aplikasi
- **Produksi:** `https://sarpras.rs-amc.go.id/`
- **Development/Staging:** `http://<ip-server>:8080/`

### 2.2 Login
1. Buka URL aplikasi di browser (Chrome/Firefox/Edge terbaru)
2. Masukkan **Username atau Email** terdaftar
3. Masukkan **Password**
4. Klik **Masuk**

> ⚠️ **Catatan:** Registrasi akun **dinyalakan hanya oleh Admin**. Hubungi Admin Sarpras / IT untuk pembuatan akun baru.

### 2.3 Lupa Password
1. Klik tautan "Lupa password?" di halaman login (jika aktif)
2. Masukkan email terdaftar
3. Cek email untuk tautan reset password
4. Ikuti instruksi di email

---

## 3. Dashboard

Setelah login, pengguna diarahkan ke **Dashboard** yang menampilkan:
- **Ringkasan Statistik**: Total Aset, Aset Aktif, Maintenance Jatuh Tempo, Perbaikan Pending
- **Grafik**: Distribusi aset per kategori, kondisi barang, status maintenance
- **Quick Action**: Tombol cepat ke Tambah Barang, Jadwal Maintenance, Input Perbaikan
- **Notifikasi**: Maintenance mendekati jatuh tempo (≤ 7 hari), Perbaikan belum ditindaklanjuti

---

## 4. Modul Inventaris (Barang / Aset)

### 4.1 Daftar Barang (`/barang`)
- **Filter & Pencarian**: Berdasarkan kategori, sub-kategori, ruang, kondisi, status aktif
- **Aksi Cepat**: Edit, Hapus (Soft Delete), Detail, Cetak QR/Barcode
- **Export**: Laporan rekap tersedia di menu **Laporan** (`/laporan`) via tombol **Cetak / PDF**

### 4.2 Tambah Barang Baru (`/barang/tambah`)
**Field Wajib (*)**:
| Field | Deskripsi | Validasi |
|-------|-----------|----------|
| **Kode Aset** * | Auto-generate `AMC-YYYYMMDD-XXXX` (bisa diubah manual) | Unik, max 50 char |
| **Nama Barang** * | Nama lengkap aset | Min 3 char |
| **Kategori** * | Pilih dari dropdown (hanya kategori aktif) | Required |
| **Sub Kategori** | Pilih sub-kategori (muncul setelah kategori dipilih) | Optional |
| **Ruangan** * | Lokasi fisik barang | Required |
| **Merek / Tipe** | Spesifikasi merk & tipe alat | Optional |
| **No. Seri** | Nomor seri pabrik (unik per barang aktif) | Unique jika diisi |
| **Daya (Watt)** | Konsumsi daya listrik | Numeric, optional |
| **Tahun Pembelian** | Tahun beli (format YYYY) | 4 digit angka |
| **Interval Maintenance (Hari)** * | Siklus maintenance berkala (default 90) | Integer > 0 |
| **Tgl Perbaikan Terakhir** | Tanggal terakhir diperbaiki | Date, optional |
| **Kepemilikan** | RS / Pinjaman / Hibah / Lainnya | Default: RS |
| **Kondisi Barang** | Baik / Rusak Ringan / Rusak Berat / Perbaikan | Default: Baik |
| **Foto Barang** | Upload via **FilePond** (drag & drop) | Max 5MB, JPG/PNG/WebP |
| **Keterangan** | Catatan tambahan | Textarea |

**Proses Simpan**:
1. Isi form lengkap
2. Upload foto (opsional, max 5MB)
3. Klik **Simpan**
4. Sistem redirect ke **Detail Barang** → cetak QR/Barcode

### 4.3 Edit Barang (`/barang/edit/{id}`)
- Sama dengan form tambah, data terisi otomatis
- Foto lama bisa diganti (file lama terhapus otomatis)
- **Kode Aset** tidak bisa diubah jika sudah dipakai QR Code

### 4.4 Detail Barang (`/barang/detail/{id}`)
Menampilkan:
- Foto, Spesifikasi lengkap, Lokasi ruang & lantai
- **Riwayat Maintenance** (tabel: tanggal, petugas, keterangan)
- **Riwayat Perbaikan** (tabel: tanggal, jenis kerusakan, status)
- **Riwayat Kalibrasi**
- Tombol **Cetak QR Code**, **Cetak Barcode**, **Cetak Label Aset**

### 4.5 Cetak QR Code & Barcode
- **QR Code**: Mengandung URL scan publik `https://domain/scan/{kode_aset}`
- **Barcode**: Format CODE128, nilai = `kode_aset`
- **Label Aset**: Format kartu cetak (A6/Landscape) dengan logo RS, kode aset, nama barang, QR code, lokasi
- Gunakan kertas sticker/label ukuran 50×30mm atau A4 (multiple label)

---

## 5. Modul Kategori & Ruangan

### 5.1 Kategori (`/kategori`)
- **Hierarki**: Kategori Induk → Sub Kategori (max 2 level)
- **Ikon**: Pilih ikon Boxicons untuk representasi visual
- **Status Aktif**: Non-aktifkan kategori yang tidak dipakai (tidak hapus)

### 5.2 Ruangan (`/ruang`)
- **Field**: Nama Ruang, Lantai, Keterangan
- Digunakan untuk filter lokasi barang & laporan per ruangan

---

## 6. Modul Pemeliharaan Rutin (Maintenance)

### 6.1 Daftar Maintenance (`/maintenance`)
- **Filter**: Berdasarkan bulan, kategori, ruang, status
- **Status**: `Belum` / `Selesai` / `Tertunda`
- **Indikator Warna**:
  - 🔴 Merah: Jatuh tempo (overdue)
  - 🟠 Orange: ≤ 7 hari lagi
  - 🟢 Hijau: > 7 hari

### 6.2 Input Maintenance Baru (`/maintenance/create`)
**Field**:
| Field | Keterangan |
|-------|------------|
| **Barang** * | Pilih dari dropdown (hanya barang aktif) |
| **Tanggal Maintenance** * | Tanggal pelaksanaan |
| **Petugas** | Auto: user login (bisa diganti) |
| **Keterangan** * | Hasil inspeksi, temuan, tindakan |
| **Biaya** | Biaya maintenance (opsional) |
| **File Bukti** | Upload foto/hasil cek (FilePond, max 5MB) |

**Otomatisasi**:
- Saat disimpan status **Selesai**, sistem update `tanggal_perbaikan_terakhir` di master barang
- **Jadwal Berikutnya** dihitung otomatis: `tanggal_maintenance + interval_maintenance_hari`

### 6.3 Update Maintenance
- Bisa diubah oleh petugas yang buat atau Admin
- Log perubahan tersimpan di Activity Log

---

## 7. Modul Perbaikan Kerusakan

### 7.1 Daftar Perbaikan (`/perbaikan`)
- **Filter**: Status (Baru/Diproses/Selesai/Dibatalkan), Jenis Kerusakan, Bulan
- **Badge Status**:
  - 🔵 Baru
  - 🟡 Diproses
  - 🟢 Selesai
  - ⚫ Dibatalkan

### 7.2 Input Perbaikan Baru (`/perbaikan/create`)
**Field Wajib**:
| Field | Deskripsi |
|-------|-----------|
| **Barang** * | Pilih aset yang rusak |
| **Tanggal Kerusakan** * | Kapan rusak ditemukan |
| **Jenis Kerusakan** * | Ringan / Berat / Total |
| **Deskripsi Kerusakan** * | Detail gejala & lokasi kerusakan |
| **Foto Bukti** * | **Wajib** upload minimal 1 foto (FilePond, max 5MB) |
| **Prioritas** | Rendah / Sedang / Tinggi / Darurat |

### 7.3 Tindak Lanjut Perbaikan
1. Buka detail perbaikan → klik **Tindak Lanjut**
2. Isi:
   - **Tanggal Perbaikan**
   - **Teknisi/Penyedia** (Internal / Vendor Eksternal)
   - **Sparepart Digunakan** & Biaya
   - **Hasil Perbaikan** (Selesai / Butuh Sparepart / Ruji / Ganti Baru)
   - **Foto Hasil Perbaikan**
3. Simpan → Status otomatis jadi **Selesai**
4. Sistem update **Kondisi Barang** di master data:
   - Jika "Selesai" → Kondisi = "Baik"
   - Jika "Ruji" → Kondisi = "Rusak Ringan"
   - Jika "Ganti Baru" → Kondisi = "Baik" (catat di keterangan)

---

## 8. Modul Kalibrasi Alat

### 8.1 Daftar Kalibrasi (`/kalibrasi`)
- Filter: Bulan, Status, Vendor
- Status: `Belum` / `Selesai` / `Gagal`

### 8.2 Input Kalibrasi (`/kalibrasi/simpan`)
**Field**:
| Field | Keterangan |
|-------|------------|
| **Barang** * | Alat yang dikalibrasi (hanya yang butuh kalibrasi) |
| **Tanggal Kalibrasi** * | Tgl pelaksanaan |
| **Vendor / Lab** * | Nama laboratorium kalibrasi (internal/eksternal) |
| **No. Sertifikat** * | Nomor sertifikat hasil kalibrasi |
| **Tgl Berlaku Sampai** * | Masa berlaku sertifikat |
| **Hasil** * | Lulus / Tidak Lulus |
| **File Sertifikat** * | **Wajib** upload file PDF/JPG sertifikat (FilePond) |
| **Catatan** | Temuan khusus, koreksi, dll. |

> ⚠️ **Peringatan**: Sistem menampilkan notifikasi di Dashboard jika sertifikat kalibrasi akan expired ≤ 30 hari.

---

## 9. Guest Scan (QR Code Publik)

### 9.1 Cara Kerja
1. **Via Kamera HP / Browser:** Setiap barang yang dicetak QR Code memiliki label fisik. Siapa saja (tamu, auditor, staf non-Sarpras) bisa scan pakai kamera HP untuk membuka `https://domain/scan/{KODE_ASET}` (tanpa login).
2. **Via Scanner Kamera Internal (`/scan`):** Buka halaman `/scan` langsung dari web atau aplikasi mobile Capacitor untuk memindai QR Code/Barcode menggunakan kamera perangkat.

### 9.2 Informasi yang Ditampilkan
- Foto barang
- Kode Aset, Nama Barang, Merek, Tipe, No. Seri
- Kategori & Sub Kategori
- Lokasi: Ruangan + Lantai
- Kepemilikan (RS/Pinjaman/Hibah)
- Kondisi terkini
- **TIDAK ditampilkan**: Riwayat maintenance/perbaikan/kalibrasi, biaya, data internal

### 9.3 Cetak Ulang QR Code
- Admin/Petugas Inventaris: Buka **Detail Barang** → **Cetak QR Code**
- Pastikan label fisik tidak rusak/terkelupas

---

## 10. Manajemen Pengguna (Khusus Superadmin/Admin)

### 10.1 Akses: `/pengguna` (Filter: group:superadmin,admin)

### 10.2 Tambah User Baru
1. Klik **Tambah Pengguna**
2. Isi:
   - **Username** (unik, alphanumeric + spasi, 3-30 char)
   - **Email** (unik, valid format)
   - **Password** (min 6 char, dikirim ke user via channel aman)
   - **Role/Grup**: `superadmin` / `admin` / `teknisi` / `petugas`
3. Simpan → User otomatis `active = 1`

### 10.3 Edit User
- Ganti username, email, role
- **Password**: Kosongkan jika tidak ingin ganti
- Non-aktifkan user (soft delete) → `active = 0`

### 10.4 Role Default
| Role | Deskripsi |
|------|-----------|
| `superadmin` | Full akses + kelola user |
| `admin` | Semua modul operasi + kelola user (`/pengguna`) |
| `teknisi` | Maintenance, Perbaikan, Kalibrasi, Scan |
| `petugas` | Barang (CRUD), Kategori, Ruang, Scan, Cetak QR |

---

## 11. Log Aktivitas (`/log-activity`)

### 11.1 Yang Tercatat
- Login / Logout
- Create / Update / Delete: Barang, Kategori, Ruang, Maintenance, Perbaikan, Kalibrasi, User
- Cetak QR/Barcode
- Import/Export data (jika fitur ada)

### 11.2 Filter Log
- Rentang tanggal
- Modul (Barang, Maintenance, dll.)
- User pelaku
- Aksi (CREATE, UPDATE, DELETE, PRINT, LOGIN)

---

## 12. Modul Laporan (`/laporan`)

### 12.1 Ringkasan & Kompilasi Data
Halaman **Pusat Laporan Sarpras** (`/laporan`) menyajikan:
- **Kartu Statistik**: Total Aset Aktif, Kondisi Baik, dan ringkasan status aset/pemeliharaan.
- **Kompilasi Audit**: Inventaris aset, jadwal pemeliharaan rutin, dan riwayat perbaikan fasilitas RS.

### 12.2 Cetak / PDF
- Klik tombol **Cetak / PDF** di pojok kanan atas halaman `/laporan` untuk mencetak langsung atau menyimpan sebagai file PDF melalui dialog print browser.

---

## 13. Aturan Umum & Best Practice

### 13.1 Integritas Data
- **Jangan hapus data** (gunakan Soft Delete / Non-aktifkan)
- **Kode Aset** bersifat unik & permanen (jangan diubah setelah dicetak QR)
- **No. Seri** harus unik per barang aktif
- Selalu upload **foto bukti** untuk Perbaikan & Kalibrasi

### 13.2 Keamanan
- Jangan bagikan password
- Logout setelah selesai (terutama komputer bersama)
- Laporkan ke IT jika akun mencurigakan
- Gunakan password minimal 8 karakter, kombinasi huruf/angka/simbol

### 13.3 File Upload (FilePond)
- **Max size**: 5 MB per file
- **Format**: JPG, JPEG, PNG, WebP (foto) / PDF (sertifikat kalibrasi)
- Nama file di-randomisasi otomatis oleh sistem
- File lama terhapus otomatis saat diganti

### 13.4 Backup & Recovery
- Database di-backup otomatis harian (jam 03:00)
- File upload (`public/uploads/`) wajib include dalam backup server
- Restore hanya oleh Admin IT / DBA

---

## 14. Troubleshooting Umum

| Masalah | Penyebab & Solusi |
|---------|-------------------|
| **Tidak bisa login** | Cek username/email & password. CapsLock? Akun non-aktif? Hubungi Admin. |
| **QR Code tidak scan** | Pastikan label tidak kusut/tertutup. Cek kamera HP. Coba URL manual `/scan/{kode}`. |
| **Upload foto gagal** | Ukuran > 5MB? Format bukan JPG/PNG/WebP? Cek koneksi internet. |
| **Jadwal maintenance tidak otomatis** | Pastikan `interval_maintenance_hari` terisi > 0. Cek `tanggal_perbaikan_terakhir`. |
| **Tidak bisa akses /pengguna** | Hanya role `superadmin` & `admin`. Hubungi Superadmin. |
| **Error 500 / Halaman putih** | Cek log: `writable/logs/log-YYYY-MM-DD.log`. Hubungi IT dengan screenshot error. |
| **Session cepat logout** | Cek `app.sessionExpiration` di `.env` (default 7200 detik = 2 jam). |

---

## 15. Kontak Bantuan (Helpdesk)

| Keperluan | Kontak |
|-----------|--------|
| **Teknis Aplikasi / Error / Bug** | Tim IT RS AMC — `it@rs-amc.go.id` / Ext. 1234 |
| **Pembuatan Akun / Reset Password / Hak Akses** | Admin Sarpras — `sarpras@rs-amc.go.id` |
| **Data Master / Kategori / Ruang Baru** | Koordinator Sarpras |
| **Infrastruktur Server / Database / Backup** | DBA / SysAdmin — `infra@rs-amc.go.id` |
| **Pengembangan Fitur Baru / Change Request** | Project Owner / Tim Pengembang |

---

## 16. Revisi Dokumen

| Versi | Tanggal | Penulis | Perubahan |
|-------|---------|---------|-----------|
| 1.0 | 2026-11-12 | Tim IT RS AMC | Dokumen pertama |

---

**Catatan:** Dokumen ini bersifat **LIVE** — setiap perubahan fitur/alur wajib di-update di sini dan disosialisasikan ke seluruh pengguna via email/WA Group Sarpras.
