# GetFitGym — UAS Praktikum Mobile Programming

## Identitas

- Nama aplikasi: GetFitGym
- Nama mahasiswa: Faril Isra Albiansyah
- NIM: 240605110087
- Kelas: Praktikum Mobile Programming A

## Deskripsi

GetFitGym adalah aplikasi Flutter untuk mencari referensi latihan gym, menyusun jadwal workout, menjalankan sesi latihan, dan mencatat riwayat latihan. Katalog dan media latihan diambil dari ExerciseDB OSS API. Akun, profil dan data latihan pengguna disimpan secara lokal pada perangkat; Firebase bukan database aktif pada versi ini.

## Fitur dasar UTS yang dipertahankan

Berdasarkan modul katalog yang tersedia dalam source terbaru:

- Halaman beranda dan navigasi katalog latihan.
- Daftar latihan berdasarkan bagian tubuh atau target otot.
- Pencarian latihan berdasarkan nama.
- Detail latihan, media GIF, dan instruksi gerakan.
- Pengambilan data secara asynchronous dari API, dengan indikator loading dan pesan error.

Repository ini berisi snapshot source UAS terbaru, bukan seluruh riwayat commit UTS. Pembagian UTS/UAS di README merupakan penjelasan fungsional, bukan klaim perbandingan setiap commit lama.

## Pengembangan UAS

- Registrasi dan login akun lokal, pemulihan sesi, logout, dan indikator proses autentikasi.
- Pengisian serta pembaruan profil: nama, berat, tinggi, tujuan dan informasi latihan.
- Favorit latihan yang dipisahkan menurut akun dan penyimpanan katalog lokal.
- CRUD jadwal workout, pemilihan latihan, hari, jam, dan waktu pengingat.
- Pengingat lokal Android melalui izin notifikasi dan penjadwalan sesuai zona waktu perangkat.
- Memulai sesi workout, menyimpan progres/draft, menyelesaikan sesi dan melihat detail riwayat.
- Workout History serta Manual Log untuk pencatatan latihan.
- Loading, kondisi kosong, error jaringan, dan fallback data tersimpan. Offline tidak menjamin seluruh katalog/GIF tersedia; pengambilan data baru dan media online tetap membutuhkan internet.
- Integrasi navigasi Home, History, Profil, katalog, favorit, jadwal dan sesi workout.

## Teknologi

- Flutter dan Dart (pubspec mensyaratkan Dart ^3.10.1).
- GetX untuk navigasi dan pengelolaan state.
- ExerciseDB OSS API: https://oss.exercisedb.dev/docs.
- HTTP untuk komunikasi API.
- SQLite melalui sqflite untuk akun, profil, jadwal dan catatan lokal.
- SharedPreferences untuk sesi dan preferensi/penyimpanan ringan.
- PointyCastle untuk derivasi hash kata sandi akun lokal.
- flutter_local_notifications dan timezone untuk pengingat Android.

Akun lokal tidak tersinkron lintas perangkat dan bukan layanan autentikasi server. Menghapus data aplikasi dapat menghapus data akun serta riwayat lokal. Referensi latihan berasal dari ExerciseDB dan bukan nasihat medis.

## Struktur

```text
android/ ios/ linux/ macos/ web/ windows/
assets/images/
lib/
  controller/
  model/
  service/
  view/
  widgets/
  main.dart
test/
pubspec.yaml
pubspec.lock
analysis_options.yaml
.gitignore
README.md
```

Folder platform merupakan source scaffold Flutter. Target utama pengingat adalah Android; keberadaan scaffold tidak berarti semua platform telah diuji atau seluruh plugin mendukung web/desktop.

## Cara menjalankan

Prasyarat:

1. Flutter SDK yang menyertakan Dart sesuai pubspec.yaml (Dart ^3.10.1).
2. Android SDK dan toolchain Android yang sesuai, serta JDK yang didukung Flutter/Gradle.
3. Perangkat Android atau emulator dengan USB debugging bila memakai perangkat fisik.
4. Internet untuk mengambil dependency, katalog dan media latihan dari API.

```bash
git clone https://github.com/Farilzzz/240605110087-Faril-Isra-Albiansyah-UAS-Mobile-Programming-Practikum.git
cd 240605110087-Faril-Isra-Albiansyah-UAS-Mobile-Programming-Practikum
flutter pub get
flutter run
```

Periksa kesiapan toolchain dengan `flutter doctor`. Izinkan notifikasi ketika menggunakan pengingat. Jadwal pengingat dapat dipengaruhi izin, pengaturan baterai, dan kebijakan Android.

Versi API OSS pada source menggunakan endpoint publik. File konfigurasi lokal, kredensial, signing key, database runtime, build dan cache tidak disertakan. Tidak diperlukan setup Firebase untuk menjalankan versi lokal ini.

## Pemeriksaan source

```bash
flutter analyze
flutter test
```

Repository menyediakan pengujian teknis pada folder test. Hasil analisis saat penyiapan repository dilaporkan terpisah; pengujian UI/perangkat Android dilakukan mahasiswa, bukan diklaim dari publikasi repository.

## Riwayat Pengembangan dari UTS ke UAS

Aplikasi GetFitGym pada UAS merupakan pengembangan dari konsep aplikasi gym yang telah dibuat pada UTS Praktikum Mobile Programming.

Pada UTS, aplikasi berfokus pada penyediaan informasi latihan menggunakan ExerciseDB API. Pengguna dapat melihat daftar latihan, mencari gerakan berdasarkan nama atau bagian tubuh, serta membuka detail latihan yang dilengkapi GIF dan instruksi.

Pada UAS, aplikasi dikembangkan dengan cakupan fitur yang lebih luas. Pengguna dapat membuat akun lokal, mengelola profil, menyimpan latihan favorit, menyusun jadwal workout, menerima pengingat, menjalankan sesi latihan, serta mencatat riwayat latihan.

Dalam proses pengembangan UAS, struktur project dan pengorganisasian source code disusun kembali untuk mendukung penambahan fitur tersebut. Oleh karena itu, nama folder dan struktur program tidak sepenuhnya sama dengan versi UTS. Repository UAS juga dibuat secara terpisah sehingga riwayat commit UTS tidak tergabung secara langsung.

**Referensi project:**

- [Source Code UTS](https://github.com/Farilzzz/240605110087-Faril-Isra-Albiansyah-Praktikum-Mobile-Programming-A/tree/main/UTS/gym_app)
- [Source Code UAS](https://github.com/Farilzzz/240605110087-Faril-Isra-Albiansyah-UAS-Mobile-Programming-Practikum)

### Perbandingan Pengembangan

| Fitur | UTS | UAS |
|---|---|---|
| Katalog latihan | Tersedia | Dipertahankan |
| Integrasi ExerciseDB API | Tersedia | Dipertahankan |
| Pencarian latihan | Tersedia | Dipertahankan |
| Detail latihan dan GIF | Tersedia | Dipertahankan |
| Registrasi dan login lokal | Belum | Ditambahkan |
| Profil pengguna | Belum | Ditambahkan |
| Favorit latihan | Belum | Ditambahkan |
| Jadwal workout | Belum | Ditambahkan |
| Notifikasi pengingat | Belum | Ditambahkan |
| Sesi dan riwayat latihan | Belum | Ditambahkan |

Dengan pengembangan tersebut, aplikasi yang sebelumnya berfokus pada pencarian referensi latihan diperluas menjadi aplikasi untuk membantu pengguna merencanakan dan mencatat aktivitas workout.
