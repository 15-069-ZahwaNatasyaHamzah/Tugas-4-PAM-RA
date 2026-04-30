# MyProfileApp - Kotlin Multiplatform (Tugas Pengembangan Aplikasi Mobile)

Aplikasi profil interaktif yang dibangun menggunakan **Compose Multiplatform (Kotlin Multiplatform)** dengan penerapan arsitektur **MVVM (Model-View-ViewModel)**. Proyek ini menunjukkan implementasi desain modern Android dengan pengelolaan state reaktif dan fitur tema dinamis.

## Fitur Utama

### 1. Tampilan Profil Interaktif
Menampilkan informasi profil secara modern dan responsif menggunakan Material 3:
- Informasi nama dan bio pengguna.
- Tampilan UI yang bersih dan adaptif di berbagai ukuran layar.
- Layout yang dioptimalkan agar elemen interaktif tetap nyaman digunakan.

### 2. Fitur Edit Profile (State Hoisting)
Pengguna dapat mengubah Nama dan Bio secara langsung:
- Menggunakan *state hoisting* untuk mengelola input sementara.
- Validasi state lokal sebelum data diperbarui.
- Perubahan langsung direfleksikan ke UI secara reaktif.

### 3. Dark Mode Toggle
Mendukung tema terang dan gelap:
- Pergantian tema secara instan.
- Seluruh komponen UI menyesuaikan warna secara otomatis.

### 4. Interactive Dialog
Menampilkan informasi tambahan menggunakan:
- Komponen `AlertDialog` dari Material 3.
- Interaksi sederhana namun informatif bagi pengguna.

---

## Implementasi MVVM Pattern

Aplikasi ini menggunakan pola arsitektur MVVM untuk memisahkan logika dan tampilan:

### 1. Model (UI State)
Terletak pada `ProfileUiState.kt`, menyimpan seluruh data dan status UI:
```kotlin
data class ProfileUiState(
    val name: String,
    val bio: String,
    val isDarkMode: Boolean,
    val isEditing: Boolean
)
```
### 2. ViewModel (`ProfileViewModel`)
Bertindak sebagai perantara yang mengelola logika dan aliran data:
- Menggunakan **`StateFlow`** dari Kotlin Coroutines untuk memancarkan perubahan status secara reaktif.
- Menyediakan fungsi-fungsi aksi seperti `toggleDarkMode()`, `setEditing()`, dan `updateProfile()`.
- Menjamin data tetap konsisten meskipun terjadi perubahan konfigurasi.

### 3. View (Jetpack Compose UI)
Layer tampilan yang hanya bertugas merender UI berdasarkan state dari ViewModel:
- Menggunakan **`collectAsState()`** untuk mengamati perubahan data secara real-time.
- Menerapkan komponen reusable seperti `ProfileHeader`, `ProfileCard`, dan `InfoItem`.

---
## Cara Menjalankan Project

1. **Persiapan Resource**: Pastikan file `profile_user.png` berada di folder `composeApp/src/commonMain/composeResources/drawable/`.
2. **Sync Project**: Lakukan *Gradle Sync* di Android Studio.
3. **Run**:
   - Untuk Android: Pilih modul `composeApp` lalu klik **Run**.
   - Untuk Desktop: Jalankan perintah `./gradlew :composeApp:run` di terminal.

## Dokumentasi Visual

|Dark Mode | Edit Mode |
| :---: | :---: |
| <img width="475" height="860" alt="image" src="https://github.com/user-attachments/assets/d71b1bd1-2e9d-4cef-ba24-386366e0d007" /> | <img width="485" height="859" alt="image" src="https://github.com/user-attachments/assets/ebbe407d-dc59-4315-a127-5e3872e23229" /> |


