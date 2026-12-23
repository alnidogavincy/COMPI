<p align="center">
  <img src="docs/readme/compi-wordmark.png" alt="COMPI Computer Interactive 3D" width="310">
</p>

<h1 align="center">COMPI 3D</h1>

<p align="center">
  Media pembelajaran perangkat keras komputer melalui materi, eksplorasi 3D, dan latihan interaktif.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Dibangun dengan Flutter">
  <img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Bahasa Dart">
  <img src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Platform utama Android">
  <img src="https://img.shields.io/badge/Versi-1.0.0-0757D8?style=flat-square" alt="Versi proyek 1.0.0">
  <a href="LICENSE"><img src="https://img.shields.io/badge/Lisensi-MIT-1F9D55?style=flat-square" alt="Kode sumber berlisensi MIT"></a>
</p>

<p align="center">
  <a href="#tentang-proyek">Tentang</a> ·
  <a href="#tampilan-aplikasi">Tampilan</a> ·
  <a href="#fitur-utama">Fitur</a> ·
  <a href="#menjalankan-proyek">Jalankan</a> ·
  <a href="#dokumentasi">Dokumentasi</a>
</p>

---

## Tentang proyek

**COMPI - Computer Interactive 3D** adalah aplikasi pembelajaran berbasis Flutter yang dirancang terutama untuk siswa kelas X SMK bidang Teknik Komputer dan Jaringan. Aplikasi ini menghubungkan penjelasan materi dengan bentuk visual komponen komputer, lalu membantu siswa menguji pemahamannya melalui dua mode latihan.

Pengguna dapat mengamati model dari berbagai sudut, membaca fungsi komponen, menandai materi yang selesai, dan memantau progres belajar dalam satu aplikasi.

| Komponen hardware | Materi pembelajaran | Mode latihan |
| :---: | :---: | :---: |
| **8 model 3D** | **16 materi** | **2 mode interaktif** |

## Tampilan aplikasi

Pratinjau berikut dirender dari antarmuka Flutter aktual pada viewport ponsel, menggunakan identitas contoh. Klik gambar untuk melihat ukuran penuh.

<table>
  <tr>
    <th>Identitas siswa</th>
    <th>Beranda</th>
    <th>Praktik</th>
  </tr>
  <tr>
    <td><a href="docs/readme/screenshots/01-login.png"><img src="docs/readme/screenshots/01-login.png" alt="Halaman masuk COMPI dengan karakter penyambut dan formulir nama" width="240"></a></td>
    <td><a href="docs/readme/screenshots/02-beranda.png"><img src="docs/readme/screenshots/02-beranda.png" alt="Beranda COMPI dengan hero pembelajaran dan navigasi kaca" width="240"></a></td>
    <td><a href="docs/readme/screenshots/04-praktik.png"><img src="docs/readme/screenshots/04-praktik.png" alt="Menu Praktik COMPI dengan skor tertinggi dan pilihan mode latihan" width="240"></a></td>
  </tr>
</table>

<details>
<summary><strong>Lihat Library Materi dan Profil</strong></summary>
<br>
<table>
  <tr><th>Library Materi</th><th>Profil siswa</th></tr>
  <tr>
    <td><a href="docs/readme/screenshots/03-materi.png"><img src="docs/readme/screenshots/03-materi.png" alt="Library Materi dengan pencarian, kategori, dan kartu hardware" width="270"></a></td>
    <td><a href="docs/readme/screenshots/05-profil.png"><img src="docs/readme/screenshots/05-profil.png" alt="Profil dengan pilihan avatar, pengaturan suara, dan logout" width="270"></a></td>
  </tr>
</table>

[Galeri tambahan di Google Drive](https://drive.google.com/drive/folders/1X7_27bkN3wdltJ2-K08R9fiMUpRmeY8O?usp=drive_link)

</details>

## Fitur utama

| Fitur | Pengalaman pengguna |
| --- | --- |
| **Eksplorasi hardware 3D** | Putar model, lakukan zoom, pilih komponen lain, dan kembalikan sudut awal. Viewer dilengkapi status pemuatan dan aksi coba lagi. |
| **Library Materi** | Temukan materi melalui pencarian serta filter kategori, kemudian baca penjelasan yang terkait dengan komponen. |
| **Progres belajar** | Tandai materi selesai dan lihat ringkasan persentase serta rincian progres per komponen di Beranda. |
| **Latihan Pemahaman** | Jawab soal pilihan ganda dengan batas waktu **10 detik per soal**, umpan balik jawaban, dan hasil akhir. |
| **Match the Component** | Seret gambar ke nama komponen yang sesuai. Susunan diacak dan jawaban dinilai setelah dikirim. |
| **Identitas dan avatar lokal** | Simpan nama, pilih avatar bawaan, ubah identitas, dan gunakan kembali aplikasi tanpa mengisi nama setiap kali. |
| **Musik dan efek suara** | Atur suara melalui tombol di halaman masuk atau Profil; pilihan disimpan pada perangkat. |
| **Antarmuka COMPI** | Palet biru–cyan dengan aksen oranye, Poppins dan Acme, animasi logo reveal, serta navigasi bawah bergaya kaca. |

### Komponen yang dipelajari

**Motherboard · Processor / CPU · RAM · GPU / VGA · Storage · Power Supply · Cooling System · Casing**

Delapan model `.glb` dan teksturnya tersedia di dalam aplikasi Android. Detail sumber model dicatat dalam [kredit model 3D](assets/models/CREDITS.md).

### Alur belajar

```text
Buka aplikasi → Isi identitas → Pilih materi → Amati model 3D
                               ↓
                Baca dan tandai selesai → Kerjakan latihan → Lihat hasil
```

Identitas yang sudah tersimpan langsung membuka Beranda setelah animasi pembuka. COMPI menggunakan penyimpanan lokal: progres berada pada perangkat yang sama dan belum dipisahkan menjadi akun individual. Logout menghapus identitas dan pilihan avatar, sementara progres belajar tetap tersimpan.

## Teknologi dan arsitektur

| Bagian | Implementasi |
| --- | --- |
| Antarmuka dan platform | Flutter / Dart; Android sebagai platform utama |
| Pengelolaan state | `provider` |
| Penyimpanan lokal | `shared_preferences` |
| Viewer 3D | `model_viewer_plus` melalui WebView dan model GLB |
| Pemutaran audio | `audioplayers` |
| Navigasi | `Navigator` dan `IndexedStack` untuk tab utama |
| Pengujian | `flutter_test` dan `flutter_lints` |

Kode disusun berdasarkan fitur pada lapisan UI, dengan provider untuk state dan repository untuk akses data. Aplikasi tidak memerlukan autentikasi server untuk identitas siswa.

<details>
<summary><strong>Struktur direktori</strong></summary>

```text
lib/
├── main.dart
├── data/
│   ├── models/             Model komponen, materi, soal, dan progres
│   ├── repositories/       Akses konten dan penyimpanan progres
│   └── dummy_data.dart     Katalog dan konten pembelajaran lokal
└── ui/
    ├── core/               Tema, tipografi, dan komponen bersama
    ├── providers/          State identitas, progres, kuis, dan audio
    └── features/
        ├── auth/           Animasi pembuka dan identitas siswa
        ├── home/           Beranda dan progres belajar
        ├── library/        Pencarian dan kategori materi
        ├── learning/       Detail materi pembelajaran
        ├── explore_3d/     Viewer dan informasi komponen
        ├── games/          Latihan, pencocokan, dan hasil
        ├── profile/        Avatar, identitas, dan kredit
        └── main/           Navigasi tab utama
assets/                     Model, ilustrasi, audio, dan font
android/                    Konfigurasi aplikasi Android
web/                        Dukungan pratinjau web
test/                      Pengujian otomatis
docs/                      Panduan dan catatan proyek
```

</details>

## Menjalankan proyek

### Persiapan

- Flutter SDK yang kompatibel dengan `pubspec.yaml` dan Dart **3.7 atau lebih baru**.
- Android SDK serta perangkat Android dengan USB debugging atau emulator yang sudah berjalan.
- Android System WebView yang mendukung WebGL untuk eksplorasi 3D di HP.

Periksa lingkungan pengembangan:

```bash
flutter doctor
```

### Instalasi dan menjalankan

```bash
git clone https://github.com/alnidogavincy/COMPI.git
cd COMPI
flutter pub get
flutter devices
flutter run
```

Jika ada beberapa perangkat, pilih perangkat tujuan dengan `flutter run -d <device-id>`.

<details>
<summary><strong>Pratinjau di Chrome</strong></summary>

```bash
flutter run -d chrome
```

Versi web dapat digunakan untuk meninjau antarmuka. Pengujian Android tetap diperlukan untuk memverifikasi WebView, audio, serta performa model 3D di HP. Loader viewer pada konfigurasi web saat ini memakai CDN dan memerlukan koneksi internet.

</details>

### Membuat APK Android

```bash
flutter build apk --release
```

Hasil build berada di `build/app/outputs/flutter-apk/app-release.apk`.

Untuk distribusi publik, siapkan kunci penandatanganan rilis privat. Konfigurasi saat audit masih memakai kunci debug; lihat [catatan kesiapan rilis](docs/RELEASE_AUDIT.md) sebelum mendistribusikan aplikasi.

## Pengujian dan status verifikasi

```bash
flutter analyze
flutter test
```

Pada audit **7 November 2026**, pemeriksaan Dart bersih, **21 tes lulus**, dan build APK release berhasil. Pengujian mencakup penyimpanan progres, identitas dan logout, penilaian latihan, timer, navigasi layar kecil, serta integritas model GLB. Angka tersebut adalah hasil audit pada tanggal tersebut, bukan status CI otomatis.

Model 3D tetap memerlukan waktu pemuatan dan dukungan perangkat yang sesuai. Pengujian langsung pada Infinix Hot 50 masih menunggu koneksi perangkat saat audit. Rincian temuan serta batas pemeriksaan tersedia dalam [laporan audit](docs/RELEASE_AUDIT.md).

## Dokumentasi

| Dokumen | Isi |
| --- | --- |
| [Rencana implementasi](IMPLEMENTATION_PLAN.md) | Audit awal, pemetaan desain, tahapan, dan kriteria penerimaan |
| [Panduan desain](DESIGN.md) | Arah visual dan komponen antarmuka |
| [Audit sebelum rilis](docs/RELEASE_AUDIT.md) | Perbaikan bug, konfigurasi keamanan, pengujian, dan batas verifikasi |
| [Dokumentasi aset hardware](docs/HARDWARE_ASSETS.md) | Daftar ilustrasi dan penggunaannya |
| [Catatan audio dan profil](docs/AUDIO_PROFILE_UI.md) | Integrasi suara, interaksi tombol, dan avatar |

## Tim pengembang

Proyek pembelajaran **Pendidikan Teknologi Informasi, FKIP, Universitas Lampung**.

| Nama | NPM |
| --- | --- |
| Muhammad Alnido Gavincy | 2413025059 |
| Raehan | 2413025033 |
| Anissa Vika Anandari | 2413025005 |

## Lisensi

Kode sumber COMPI 3D dirilis di bawah [Lisensi MIT](LICENSE).

Copyright © 2026 Muhammad Alnido Gavincy, Raehan, Anissa Vika Anandari.

Lisensi MIT hanya mencakup kode sumber buatan tim, **tidak** mencakup aset pihak ketiga seperti model 3D, audio, dan font di folder `assets/`.

## Kredit dan penggunaan aset

Model 3D, audio, font, serta ilustrasi memiliki sumber dan ketentuan penggunaan masing-masing. Sebelum menggunakan ulang atau mendistribusikan aset, periksa [kredit model](assets/models/CREDITS.md), [kredit audio](assets/audio/CREDITS.md), [lisensi font](assets/fonts/OFL.txt), [lisensi Acme](assets/fonts/Acme-OFL.txt), dan dokumentasi aset terkait. Beberapa model memiliki pembatasan penggunaan nonkomersial.

---

<p align="center"><strong>COMPI 3D</strong><br>Belajar bentuknya, pahami fungsinya, uji pemahamannya.</p>
