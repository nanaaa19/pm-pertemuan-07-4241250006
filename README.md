# Tugas Rutin 7: Planner Tugas Kuliah

- **Nama:** Ananda Syafika
- **NIM:** 4241250006
- **Tugas individu** — dikerjakan sebelum Pertemuan 9 (Pertemuan 8: UTS).

Aplikasi Flutter Planner Tugas Kuliah berada di folder [`1_provider_dasar/`](1_provider_dasar/). README khusus proyek juga tersedia di [`1_provider_dasar/README.md`](1_provider_dasar/README.md).

## Persyaratan dan implementasi

| Persyaratan | Implementasi |
|---|---|
| Model tugas kuliah | `TugasKuliah` menyimpan judul, mata kuliah (MK), tenggat, dan status selesai di `1_provider_dasar/lib/tugas_model.dart`. |
| State lokal | Filter Semua/Aktif/Selesai memakai `setState` di halaman daftar. Form memakai `TextEditingController` yang dibuat di `initState` dan dibersihkan di `dispose`. |
| State bersama | `TugasModel` dengan Provider mengelola daftar dan operasi `tambah`, `tandaiSelesai`, serta `hapus`. Badge memakai `select` agar hanya bereaksi pada jumlah tugas aktif. |
| Navigasi | `go_router` menghubungkan halaman daftar, tambah, dan statistik. |
| Unit test logika | `1_provider_dasar/test/tugas_test.dart` menguji model dan fungsi logika (lebih dari tiga kasus). |
| README | Dokumen ini menjelaskan fitur, pembagian state, dan alasan pemilihan Provider. |

## Fitur aplikasi

- Melihat tugas yang diurutkan menurut tenggat dan menandai tugas selesai.
- Menambah tugas dengan judul, mata kuliah, dan tanggal tenggat.
- Menghapus tugas dengan menggeser kartu.
- Memfilter tugas berdasarkan status.
- Melihat jumlah tugas aktif pada badge navigasi serta ringkasan statistik.
- Menandai tugas yang tenggatnya sudah lewat.

## Halaman dan rute

| Rute | Halaman | Keterangan |
|---|---|---|
| `/` | Daftar Tugas | Daftar, filter, dan tombol tambah. |
| `/tambah` | Form Tambah | Formulir tugas yang dibuka di atas navigasi utama. |
| `/statistik` | Statistik | Total tugas, tugas selesai, dan persentase kemajuan. |

## Diagram letak state

```text
ChangeNotifierProvider<TugasModel>
└── PlannerApp (MaterialApp.router)
    ├── KerangkaPlanner (navigasi)
    │   └── IkonTugas: select(jumlahAktif) untuk badge
    ├── DaftarTugas
    │   ├── Filter: state lokal dengan setState
    │   ├── Daftar: watch<TugasModel>
    │   └── Aksi kartu: read<TugasModel> untuk selesai/hapus
    ├── FormTambah
    │   ├── Controller judul dan MK: initState/dispose
    │   ├── Tenggat: state lokal
    │   └── Simpan: read<TugasModel>.tambah(...)
    └── Statistik: watch<TugasModel>
```

## Alasan memilih Provider

Daftar tugas digunakan bersama oleh tiga bagian yang berbeda: halaman daftar, halaman statistik, dan badge navigasi. Karena itu, state daftar diletakkan pada satu `ChangeNotifier` di atas `MaterialApp.router`, sehingga tersedia di semua halaman. Provider cocok untuk kebutuhan ini karena model dan operasi state-nya sederhana, perubahan dapat disiarkan dengan `notifyListeners()`, dan logikanya dapat diuji tanpa menjalankan UI.

Filter, nilai input, dan tanggal yang sedang dipilih tetap menjadi state lokal karena hanya digunakan di widget masing-masing. Pemisahan ini menghindari pemindahan state lokal yang tidak diperlukan ke model bersama.

## Menjalankan dan menguji

Jalankan perintah berikut dari root repositori:

```powershell
cd 1_provider_dasar
flutter pub get
flutter run
flutter test
flutter analyze
```
