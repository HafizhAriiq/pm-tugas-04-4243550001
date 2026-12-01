# SISTEM PARKIR KAMPUS FMIPA

## 1. Identitas

- Nama: Hafizh Ariiq
- NIM: 4243550001
- Program Studi: Ilmu Komputer
- Universitas: Universitas Negeri Medan
- Mata Kuliah: Pemrograman Mobile
- Pertemuan: 4
- Tugas: Tugas Rutin 4

## 2. Deskripsi Proyek

Sistem Parkir Kampus FMIPA merupakan aplikasi berbasis Dart Console yang digunakan untuk menyimulasikan proses kendaraan masuk dan keluar pada area parkir kampus.

Aplikasi ini memiliki kapasitas parkir maksimal, tarif berbeda berdasarkan jenis kendaraan, serta diskon sebesar 50% untuk kendaraan member. Proses palang parkir disimulasikan menggunakan Future.delayed, sedangkan setiap aktivitas kendaraan dikirimkan menggunakan StreamController.broadcast() untuk ditampilkan pada layar pos jaga.

## 3. Fitur Aplikasi

1. Mencatat kendaraan masuk dan keluar.
2. Mendukung kendaraan Motor, Mobil, dan Truk.
3. Memberikan diskon 50% untuk kendaraan member.
4. Membatasi kapasitas parkir.
5. Menghitung biaya parkir berdasarkan durasi.
6. Menghitung total pendapatan parkir.
7. Menampilkan notifikasi aktivitas menggunakan Stream.

## 4. Diagram Kelas

```text
          Kendaraan (Abstract)
                  |
       +----------+----------+
       |          |          |
     Motor      Mobil      Truk
                  |
             MobilMember
                  |
          Berlangganan
              (Mixin)

             Parkiran
                |
       Mengelola Kendaraan
       dan Pendapatan
```

## 5. Penerapan Konsep Pemrograman

**Enkapsulasi**

Enkapsulasi diterapkan pada class Parkiran menggunakan variabel privat `_kendaraan` dan `_pendapatan`. Data tersebut tidak diakses secara langsung dari luar class, tetapi melalui getter seperti `sisa` dan `pendapatan`.

**Polimorfisme**

Polimorfisme diterapkan melalui abstract class Kendaraan yang memiliki beberapa subclass, yaitu Motor, Mobil, Truk, dan MobilMember. Setiap subclass memiliki tarif dan jenis kendaraan yang berbeda. Semua objek dapat dimasukkan ke dalam List<Kendaraan>.

**Async Programming**

Async programming diterapkan menggunakan Future, async, await, dan Future.delayed untuk menyimulasikan proses palang parkir otomatis. StreamController.broadcast() digunakan untuk mengirimkan informasi kendaraan masuk dan keluar kepada listener.

## 6. Screenshot Hasil Program

[bukti bekerjanya perogarm](/gambar/hasil.png)

## 7. Pernyataan Penggunaan AI

Dalam pengerjaan tugas ini, AI digunakan sebagai alat bantu untuk memahami konsep pemrograman Dart, menyusun struktur kode, dan membantu proses pemeriksaan kesalahan. Seluruh kode dipelajari dan diuji kembali sebelum dikumpulkan.

## 8. Kesimpulan

Melalui proyek ini, konsep Object-Oriented Programming dan asynchronous programming pada Dart dapat diterapkan dalam sebuah simulasi sistem parkir kampus. Aplikasi ini menunjukkan penerapan class, inheritance, encapsulation, polymorphism, mixin, Future, async/await, dan Stream.
