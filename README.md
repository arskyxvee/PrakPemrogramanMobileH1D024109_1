# Praktikum Pemrograman Mobile

**Nama:** Atika Cinta Khaerunnisa  
**NIM:** H1D024109  
**Program Studi:** Informatika — Universitas Jenderal Soedirman  

---

## Modul 1 — Pengenalan Jetpack Compose & Layout Dasar

Pada Modul 1 dibuat project Android menggunakan Jetpack Compose dengan tampilan dasar halaman **Tentang Jualan** (`LayoutTentangJualan`) yang menyusun elemen vertikal menggunakan `Column`, `Box`, `Spacer`, `Text`, dan `Row`.

![Screenshot Modul 1](screenshots/modul1.png)

---

## Modul 2 — Material Design 3: Components & Forms

Pada Modul 2 dilakukan penerapan panduan visual **Material Design 3 (MD3)**, pembuatan halaman form interaktif, navigasi antar layar, dan umpan balik menggunakan `Snackbar`.

### Penjelasan Implementasi:
1. **Konfigurasi Warna (`ui/theme/Color.kt`)**
   - Mendefinisikan palet warna utama aplikasi dalam format ARGB hex: `Primary` (`#3AA34B`), `PrimaryVariant` (`#0F8B88`), `Secondary` (`#76BA43`), `Background` (`#F5F5F5`), dan `Surface` (`#FFFFFF`).
2. **Konfigurasi Tema & Dynamic Color (`ui/theme/Theme.kt`)**
   - Memetakan warna ke dalam `LightColorScheme` dan `DarkColorScheme` agar aplikasi mendukung *Light Mode* dan *Dark Mode*.
   - Mengatur `dynamicColor = false` pada `JualanTheme` agar warna aplikasi tetap konsisten mengikuti identitas brand dan tidak berubah mengikuti wallpaper perangkat.
3. **Konfigurasi Tipografi (`ui/theme/Type.kt`)**
   - Mengatur gaya teks (`headlineMedium`, `titleLarge`, `bodyLarge`, `bodyMedium`, `labelLarge`) menggunakan `FontFamily.SansSerif` dengan satuan `sp` agar konsisten di seluruh layar.
4. **Halaman Tentang Jualan (`ui/screen/BasicInfoScreen.kt`)**
   - Memindahkan tampilan informasi aplikasi dari `MainActivity` ke `BasicInfoScreen` menggunakan `Scaffold` dan `TopAppBar` (dengan `info_icon`).
   - Menampilkan logo aplikasi (`R.mipmap.ic_launcher_foreground`), dua `Card` berwarna sesuai tema (`primary` dan `tertiary`), serta tombol **Hubungi Kami** untuk berpindah ke halaman form.
5. **Halaman Form Hubungi Kami & Snackbar (`ui/screen/HubungiKamiScreen.kt`)**
   - Menggunakan `Scaffold` dengan `TopAppBar` (tombol kembali `back_icon` yang memanggil `navController?.popBackStack()`) serta `SnackbarHost`.
   - Menyediakan input `OutlinedTextField` untuk **Email Anda** (dengan `mail_icon`) dan **Pesan** yang state-nya dikelola dengan `remember { mutableStateOf("") }`.
   - Tombol **Kirim Pesan** (dengan `send_icon`) memanggil `snackbarHostState.showSnackbar("Pesan Terkirim")` secara asinkron di dalam `scope.launch { ... }` menggunakan `rememberCoroutineScope()`.
6. **Navigasi Antar Layar (`MainActivity.kt`)**
   - Menambahkan dependency `androidx.navigation:navigation-runtime-ktx` dan `androidx.navigation:navigation-compose`.
   - Menghubungkan rute `"basic_info"` (`BasicInfoScreen`) sebagai `startDestination` dengan rute `"form_screen"` (`HubungiKamiScreen`) menggunakan `rememberNavController()` dan `NavHost`.
