# Modul 8: Enkapsulasi dalam Python

Folder ini berisi contoh dan latihan praktikum tentang **enkapsulasi** pada
Object-Oriented Programming (OOP) dengan Python.

## Apa itu enkapsulasi?

Enkapsulasi adalah cara mengatur data dan operasi di dalam sebuah class. Dengan
begitu, perubahan pada data bisa dilakukan melalui cara yang sudah ditentukan,
misalnya agar nilai mahasiswa tetap berada di antara 0 dan 100.

Python menggunakan nama atribut sebagai petunjuk cara pemakaiannya:

- `nama` (tanpa garis bawah) adalah atribut **public**, dan biasa diakses dari
  luar class.
- `_nilai` (satu garis bawah) adalah atribut **protected**. Ini menjadi tanda
  bahwa atribut sebaiknya dipakai di dalam class atau class turunannya, tetapi
  Python tidak melarang akses langsung.
- `__jurusan` (dua garis bawah) adalah atribut yang mengalami **name mangling**.
  Python mengubah nama internalnya agar tidak mudah diakses dengan nama semula.
  Ini bukan perlindungan keamanan yang kuat.

Decorator `@property` memungkinkan kita membaca atribut seperti atribut biasa.
Pasangannya, `@nama_atribut.setter`, dapat memeriksa data sebelum menyimpannya.

## Isi folder

| File | Materi |
| --- | --- |
| `KonsepEnkapsulasi.py` | Contoh atribut public dan protected pada class `Mahasiswa`. |
| `AccessModifiers.py` | Perbandingan atribut public, protected, dan private. |
| `SingleDoubleUnderscore.py` | Perbedaan satu dan dua garis bawah serta contoh name mangling. |
| `PropertyDecorators.py` | Getter dan setter untuk membaca serta memvalidasi nilai mahasiswa. |
| `LatihanAccessModifiers.py` | Latihan class rekening bank dengan saldo, deposit, dan penarikan. |
| `StudiKasusEnkapsulasi.py` | Contoh program rekening bank yang meminta masukan dari pengguna. |
| `TugasAccessModifiers.py` | Contoh enkapsulasi, pewarisan, dan overriding pada data mahasiswa. |

## Persiapan

1. Pasang Python 3 jika belum tersedia.
2. Buka folder ini di Visual Studio Code atau terminal.
3. Jalankan salah satu file contoh. Contohnya:

   ```bash
   python KonsepEnkapsulasi.py
   ```

   Di Windows, perintah berikut juga dapat digunakan jika `python` tidak
   dikenali:

   ```bash
   py KonsepEnkapsulasi.py
   ```

Contoh yang meminta masukan akan menunggu Anda mengetik jawaban di terminal.
File-file ini berdiri sendiri; tidak memerlukan paket Python tambahan.

## Urutan belajar yang disarankan

1. Jalankan `KonsepEnkapsulasi.py` untuk mengenal atribut.
2. Bandingkan `AccessModifiers.py` dan `SingleDoubleUnderscore.py`.
3. Pelajari `PropertyDecorators.py` untuk memahami validasi melalui setter.
4. Coba `LatihanAccessModifiers.py` dan `StudiKasusEnkapsulasi.py`.
5. Akhiri dengan `TugasAccessModifiers.py`, yang juga menggunakan pewarisan.

## Hal yang perlu diperhatikan

- Akses dengan awalan `_` atau `__` bukan mekanisme keamanan untuk data
  sensitif. Ikuti aturan penggunaan yang dimaksudkan oleh class.
- Setter pada contoh nilai mahasiswa menolak nilai di luar 0 sampai 100 dengan
  `ValueError`.
- Program rekening bank juga menggunakan `ValueError` untuk jumlah deposit,
  penarikan, atau saldo yang tidak valid. Pada latihan, saldo awal diisikan
  langsung saat objek dibuat, jadi belum diperiksa oleh setter.
- Contoh interaktif menerima angka menggunakan `int()` atau `float()`. Jika
  teks yang dimasukkan bukan angka, Python akan menampilkan kesalahan konversi.
