# 🌐 Data Siswa — Local REST API

**Activity 9 & 10 — Pemrograman Aplikasi Mobile**

Aplikasi Android untuk **menampilkan, menambah, melihat detail, mengubah, dan menghapus** data siswa melalui **REST API lokal (PHP + MySQL)** menggunakan **Retrofit**, **Jetpack Compose**, dan arsitektur **MVVM**.

---

## 📱 Bukti Pengerjaan

### Activity 9 — Local REST API (Tampil & Tambah)

| Tambah Siswa | Daftar Siswa |
|:---:|:---:|
| <img width="250" src="https://github.com/user-attachments/assets/88e57d8e-dc2a-4800-bee3-ea8d062e70e1" /> | <img width="250" src="https://github.com/user-attachments/assets/92c6a5c7-3650-4a02-ba49-486065ab62a7" /> |
| Data dikirim ke `insertTM.php` | Data diambil dari `bacaTeman.php` |

**Data tersimpan di database (HeidiSQL):**

<img width="800" src="https://github.com/user-attachments/assets/f0bcf605-2b1f-4d52-b9ac-0d5e48118ede" />

### Activity 10 — Local REST API 2 (Edit & Hapus)

| Edit Siswa | Konfirmasi Hapus | Setelah Dihapus |
|:---:|:---:|:---:|
| <img width="250" src="https://github.com/user-attachments/assets/c1430fa5-0126-4119-a439-641b70942ff3" /> | <img width="250" src="https://github.com/user-attachments/assets/a251b1b3-86bc-4c4b-bf58-58e1511b75b3" /> | <img width="250" src="https://github.com/user-attachments/assets/b6ea2455-a0ea-4ae3-99c4-8d38cb4498e7" /> |
| Data diubah lewat `editTM.php` | Dialog konfirmasi sebelum menghapus | Data dihapus lewat `deleteTM.php` |

---

## ✨ Fitur

| Fitur | Method | Endpoint |
|---|:---:|---|
| 📋 Menampilkan daftar siswa | `GET` | `bacaTeman.php` |
| ➕ Menambah data siswa | `POST` | `insertTM.php` |
| 🔍 Melihat detail satu siswa | `GET` | `baca1Teman.php?id=` |
| ✏️ Mengubah data siswa | `PUT` | `editTM.php?id=` |
| 🗑️ Menghapus data siswa (dengan konfirmasi) | `DELETE` | `deleteTM.php?id=` |

Aplikasi juga menampilkan tampilan **loading** dan **error** dengan tombol *Coba Lagi*.

---

## 🧭 Alur Aplikasi

```
Home ──(klik siswa)──► Detail ──(tombol ✏️)──► Edit ──(Submit)──► Home
  │                      │
  └──(tombol +)──► Tambah └──(Hapus → Ya)──► Home
```

---

## 🗂️ Struktur Project

```
com.example.mydatasiswa
├── apiservice/     → ServiceApiSiswa (endpoint Retrofit)
├── modeldata/      → DataSiswa
├── repositori/     → RepositoryDataSiswa, ContainerApp
├── uicontroller/   → PetaNavigasi + route (Home, Entry, Detail, Edit)
├── view/           → HalamanHome, HalamanEntry, HalamanDetail, HalamanEdit
└── viewmodel/      → Home, Entry, Detail, Edit ViewModel + PenyediaViewModel
```

---

## 🚀 Cara Menjalankan

1. Jalankan **Laragon** → **Start All**
2. Jalankan `backend/database.sql` di HeidiSQL
3. Salin file PHP ke `C:\laragon\www\umyTI\`:
   `koneks.php`, `bacaTeman.php`, `insertTM.php`, `baca1Teman.php`, `editTM.php`, `deleteTM.php`
4. Jalankan aplikasi di emulator (base URL: `http://10.0.2.2/umyTI/`)
