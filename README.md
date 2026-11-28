# Patungan untuk Android

Aplikasi split bill Patungan dalam bentuk APK Android. File APK dibangun otomatis oleh GitHub Actions, jadi kamu tidak perlu menginstal Android Studio.

## Cara mendapatkan APK (sekali saja, sekitar 10 menit)

1. **Buat repository baru di GitHub**
   - Login ke github.com, klik tombol **+** di kanan atas, lalu pilih **New repository**.
   - Isi nama, misalnya `patungan-android`.
   - Pilih **Public**. Pilihan ini penting supaya APK bisa diunduh dari HP tanpa login dan pengecek update di aplikasi bisa bekerja.
   - Klik **Create repository**.

2. **Upload semua isi folder ini**
   - Di halaman repository yang masih kosong, klik tautan **uploading an existing file**.
   - Ekstrak zip-nya, buka folder `patungan-android`, pilih **semua isinya**, termasuk folder `.github`, lalu seret ke halaman GitHub.
   - Klik **Commit changes**.

3. **Tunggu GitHub membangun APK**
   - Buka tab **Actions**. Proses **Build APK** akan berjalan sekitar 5–10 menit.
   - Kalau sudah ada centang hijau, berarti APK sudah jadi.
   - Kalau muncul tanda silang merah, klik prosesnya, buka langkah yang gagal, lalu kirim pesan error-nya ke Claude.

4. **Unduh dan pasang di HP**
   - Di HP, buka halaman repository-mu, lalu cari bagian **Releases** di sebelah kanan (atau di bawah pada tampilan HP).
   - Buka **Patungan v1**, lalu unduh file `Patungan-v1.apk`.
   - Buka file yang sudah diunduh. Kalau Android meminta izin **Instal aplikasi tidak dikenal**, izinkan untuk browser yang kamu pakai.
   - Tekan **Instal**. Ikon Patungan akan muncul di layar utama.

## Cara update

1. Ganti file `app/src/main/assets/index.html` di repository dengan versi baru. Caranya: buka file itu di GitHub, klik ikon titik tiga, pilih **Delete file**, lalu upload file baru ke folder yang sama. Bisa juga dengan **Add file → Upload files** di folder `app/src/main/assets`, karena file bernama sama akan ditimpa.
2. GitHub otomatis membangun versi baru, misalnya **Patungan v2**.
3. Saat aplikasi di HP dibuka dan tersambung ke internet, akan muncul tulisan **"Versi baru Patungan sudah tersedia"**. Tekan **Unduh update**, lalu pasang. Data tagihanmu tetap tersimpan.

## Yang perlu diketahui

- Aplikasi tetap jalan tanpa internet. Internet hanya dipakai untuk memuat font dan mengecek update.
- Fitur **foto struk** dan tombol **Pasang aplikasi** hanya ada di versi Claude, jadi tidak muncul di APK.
- Tombol **Bagikan ke WhatsApp** membuka menu bagikan Android, jadi hasilnya bisa langsung dikirim ke grup.
- File `app/patungan.keystore` adalah kunci tanda tangan aplikasi, dengan password `patungan123`. Kunci yang sama dipakai di setiap build, supaya versi baru bisa dipasang di atas versi lama tanpa menghapus data. Kunci ini cukup untuk pemakaian pribadi. Kalau suatu saat aplikasinya mau dirilis di Play Store, buat kunci baru dan simpan sebagai GitHub Secret.

## Struktur

```
patungan-android/
├── .github/workflows/build-apk.yml   proses build APK otomatis di GitHub
├── app/
│   ├── build.gradle                  pengaturan aplikasi Android
│   ├── patungan.keystore             kunci tanda tangan
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── assets/index.html         halaman Patungan
│       ├── java/id/patungan/app/MainActivity.java
│       └── res/                      ikon dan tema warna
├── build.gradle
├── settings.gradle
└── gradle.properties
```
