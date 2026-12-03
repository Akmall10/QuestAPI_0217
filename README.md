# QuestAPI - Android REST API & PHP MySQL (CRUD Siswa)

Aplikasi Android berbasis Jetpack Compose yang terhubung ke backend PHP dan database MySQL menggunakan Retrofit untuk melakukan operasi CRUD (Create, Read, Update, Delete) data siswa/teman.

## 📱 Fitur Aplikasi
1. **Read (Menampilkan Data):** Menampilkan daftar siswa dari database melalui endpoint `bacateman.php`.
2. **Create (Tambah Data):** Menambahkan data siswa baru melalui form dan endpoint `insertTM.php`.
3. **Detail (Baca 1 Data):** Menampilkan rincian data siswa berdasarkan `id` melalui endpoint `baca1Teman.php`.
4. **Update (Ubah Data):** Mengubah data siswa yang sudah ada melalui endpoint `editTM.php`.
5. **Delete (Hapus Data):** Menghapus data siswa berdasarkan `id` melalui endpoint `deleteTM.php` dengan dialog konfirmasi.

---

## 📸 Dokumentasi Screenshot Operasi

### 1. Tampilan Utama (Home / Read Data)
Menampilkan seluruh daftar data siswa dari database.
![Home Screen](screenshots/1_read_home.png)

### 2. Tampilan Detail Siswa
Menampilkan rincian data siswa yang dipilih.
![Detail Screen](screenshots/2_detail.png)

### 3. Tampilan Form Edit Data
Mengubah data siswa yang sudah ada.
![Edit Screen](screenshots/3_edit_form.png)

### 4. Hasil Setelah Diperbarui
Data siswa berhasil diperbarui di database.
![Update Result](screenshots/4_update_result.png)

### 5. Dialog Konfirmasi Hapus
Konfirmasi sebelum menghapus data siswa.
![Delete Dialog](screenshots/5_delete_dialog.png)

### 6. Hasil Setelah Dihapus
Data berhasil dihapus dari database.
![Delete Result](screenshots/6_delete_result.png)

### 7. Respon JSON REST API
Respon data JSON dari endpoint PHP.
![JSON Response](screenshots/JSON.png)

### 8. Konfigurasi XAMPP & Database MySQL
Struktur tabel database `teman` di phpMyAdmin.
![XAMPP MySQL](screenshots/XAMPP.png)

### 9. Tampilan Android Studio
Struktur proyek di Android Studio.
![Android Studio](screenshots/TampilanAndroStudio.png)
