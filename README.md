# Projek Android: Aplikasi Doa Harian

Membuat Aplikasi Doa Harian sebagai bagian dari tugas Ujian Tengah Semester (UTS).

## Anggota Kelompok

* **Silviatul Munawaroh** (NIM: 2221400039)
* **Dian Wahdini** (NIM: 2221400024)

---

## Modul Aplikasi Doa Harian

Struktur proyek Aplikasi Doa Harian dirancang dengan modularitas untuk memisahkan berbagai aspek aplikasi seperti Antarmuka Pengguna (UI), logika bisnis, dan komunikasi jaringan. Berikut adalah gambaran umum modul dan komponen kuncinya:

- DoaHarian (root project folder)
  - app (module folder)
    - src
      - main
        - AndroidManifest.xml
        - kotlin + java
          - com.dianwahdini25.doaharian (base package)
            - adapter
              - DoaAdapter.kt
            - models
              - DoaResponse.kt
            - network
              - ApiService.kt
              - RetrofitClient.kt
            - DetailDoaActivity.kt
            - MainActivity.kt
        - res
          - drawable
            - ic_arrow_back.xml
            - ic_arrow_right.xml
            - ic_search.xml
            - ic_launcher_background.xml
            - ic_launcher_foreground.xml
            - ic_logo_doa_harian.xml
          - font
            - lpmq_isep_misbah.ttf
          - layout
            - activity_detail_doa2.xml
            - activity_main.xml
            - item_doa.xml
          - mipmap
            - ic_launcher.xml
            - ic_launcher_round.xml
          - values
            - colors.xml
            - strings.xml
          - themes
            - themes.xml
            - themes.xml (night)
          - xml
            - backup_rules.xml
            - data_extraction_rules.xml
  - build.gradle.kts (Project :DoaHarian)
  - build.gradle.kts (Module :app)
  - settings.gradle.kts
 

---

### **Penjelasan Detail Modul dan Direktori**

#### **`DoaHarian`** (Root Project Folder)
Ini adalah folder utama proyek Android Studio Anda, yang berisi semua modul dan file konfigurasi Gradle level proyek secara keseluruhan.

#### **`app`** (Module Folder)
Ini adalah modul aplikasi utama yang berisi semua kode sumber, *resource*, dan konfigurasi spesifik untuk aplikasi Doa Harian.

##### **`src/main`**
Direktori ini menampung kode sumber utama dan *resource* aplikasi.

* **`AndroidManifest.xml`**:
    * File manifest utama aplikasi.
    * Mendefinisikan komponen aplikasi (Activities), izin yang diperlukan (misalnya `android.permission.INTERNET`), dan fitur-fitur perangkat keras yang dibutuhkan.
    * Mengatur **`MainActivity`** sebagai *launcher activity* utama aplikasi.

* **`kotlin + java/com.dianwahdini25.doaharian`** (Base Package):
    * Direktori ini berisi semua kode sumber Kotlin/Java aplikasi yang terorganisir berdasarkan fungsionalitas.
    * **`adapter/`**:
        * `DoaAdapter.kt`: Implementasi `RecyclerView.Adapter` yang bertanggung jawab untuk menampilkan daftar doa di `MainActivity`. Menggunakan `ListAdapter` dan `DiffUtil` untuk efisiensi pembaruan daftar.
    * **`models/`**:
        * `DoaResponse.kt`: Data class yang merepresentasikan struktur respons keseluruhan dari API, biasanya berisi daftar objek doa.
        * `DoaResponseItem.kt`: Data class yang merepresentasikan struktur data dari satu item doa individual. Penting, kelas ini **WAJIB** mengimplementasikan `Parcelable` agar objeknya dapat dikirim antar *activity* melalui `Intent`.
    * **`network/`**:
        * `ApiService.kt`: *Interface* Retrofit yang mendefinisikan *endpoint* API untuk melakukan permintaan HTTP (GET) seperti mengambil semua doa, mencari doa berdasarkan nama, dan mengambil doa berdasarkan ID. Menggunakan *suspending functions* untuk operasi asinkron dengan Kotlin Coroutines.
        * `RetrofitClient.kt`: Objek *singleton* yang bertanggung jawab untuk menginisialisasi *instance* Retrofit dan menyediakan `ApiService` yang telah dikonfigurasi. **URL dasar API yang digunakan adalah `http://doa-doa-api-ghfraditya.fly.dev/`**.
    * **`DetailDoaActivity.kt`**:
        * *Activity* yang menampilkan detail lengkap dari doa yang dipilih dari `MainActivity`.
        * Menerima objek `DoaResponseItem` melalui `Intent` yang dikirim dari `MainActivity`.
        * Menggunakan *View Binding* (`ActivityDetailDoa2Binding`) untuk mengikat dan mengakses elemen-elemen UI dari layout XML.
    * **`MainActivity.kt`**:
        * *Activity* utama aplikasi yang pertama kali diluncurkan.
        * Bertanggung jawab untuk menampilkan daftar doa yang dapat dicari dan diperbarui.
        * Menggunakan *View Binding* (`ActivityMainBinding`) untuk berinteraksi dengan UI dan `RetrofitClient` untuk mengambil data doa dari API.
        * Mengimplementasikan fungsi pencarian dengan *debounce* (penundaan pencarian) dan fungsionalitas *swipe-to-refresh* untuk memperbarui daftar.

* **`res`** (Resources):
    * Direktori ini menyimpan semua *resource* non-kode yang digunakan oleh aplikasi Android Anda.
    * **`drawable/`**: Berisi aset gambar dan XML *drawable* seperti `ic_arrow_back.xml` (ikon panah kembali), `ic_arrow_right.xml`, `ic_search.xml` (ikon pencarian), serta aset *launcher icon* seperti `ic_launcher_background.xml`, `ic_launcher_foreground.xml`, dan `ic_logo_doa_harian.xml`.
    * **`font/`**: Berisi file font kustom, seperti `lpmq_isep_misbah.ttf` yang digunakan untuk tampilan teks Arab.
    * **`layout/`**: Berisi definisi *layout* XML untuk antarmuka pengguna aplikasi:
        * `activity_detail_doa2.xml`: Layout untuk tampilan detail doa.
        * `activity_main.xml`: Layout untuk tampilan daftar doa utama.
        * `item_doa.xml`: Layout untuk tampilan setiap item doa individual dalam `RecyclerView`.
    * **`mipmap/`**: Berisi ikon peluncur aplikasi (`ic_launcher.xml`, `ic_launcher_round.xml`) dalam berbagai resolusi yang dioptimalkan untuk berbagai kepadatan layar.
    * **`values/`**: Berisi file XML untuk mendefinisikan nilai-nilai dasar aplikasi:
        * `colors.xml`: Definisi semua warna yang digunakan di seluruh aplikasi (misalnya, `colorPrimary`, `colorOnPrimary`).
        * `strings.xml`: Definisi semua *string* teks yang digunakan di UI aplikasi (misalnya, nama aplikasi, label tombol, *placeholder*).
    * **`themes/`**: Berisi definisi tema aplikasi untuk mode terang dan gelap.
        * `themes.xml`: Tema dasar untuk mode terang (`Theme.DoaHarian`).
        * `themes.xml (night)`: Tema khusus untuk mode gelap, menyesuaikan elemen UI agar cocok dengan tema gelap.
    * **`xml/`**: Berisi file XML konfigurasi Android, seperti `backup_rules.xml` dan `data_extraction_rules.xml` yang mengatur fungsionalitas pencadangan data aplikasi.

#### **`build.gradle.kts`** (Project `:DoaHarian`)
File konfigurasi Gradle level proyek. Mengatur repositori (misalnya Google's Maven repository, Maven Central) dan dependensi Gradle secara global yang berlaku untuk semua modul dalam proyek.

#### **`build.gradle.kts`** (Module `:app`)
File konfigurasi Gradle level modul `app`. Ini adalah file Gradle yang paling sering diubah. Mengatur konfigurasi spesifik untuk modul aplikasi, termasuk `compileSdk`, `minSdk` (Android 5.0 Lollipop), `targetSdk`, dependensi library (misalnya Retrofit, Kotlin Coroutines, RecyclerView, dll.), dan mengaktifkan fitur-fitur *build* Android seperti *View Binding*.

#### **`settings.gradle.kts`**
File konfigurasi Gradle yang mendeklarasikan modul mana yang akan disertakan dalam proyek Gradle. Dalam kasus ini, ia menginstruksikan Gradle untuk menyertakan modul `:app`.
