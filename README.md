# Modul Praktikum 7: Inheritance dan Overriding

Repositori ini berisi contoh-contoh Python dari Modul Praktikum 7. Materi utamanya adalah **inheritance** (pewarisan) dan **method overriding** (penggantian metode), dua konsep dalam pemrograman berorientasi objek (OOP).

README ini ditulis sebagai panduan awal. Cobalah menjalankan contoh-contohnya dan ubah sedikit kodenya untuk melihat perbedaan hasil.

## Apa yang dipelajari?

### 1. Inheritance (pewarisan)

Inheritance memungkinkan sebuah kelas baru mewarisi data dan metode dari kelas lain.

- Kelas yang diwarisi disebut **superclass** atau **kelas induk**.
- Kelas yang mewarisi disebut **subclass** atau **kelas anak**.

Contohnya, `Dog` dapat mewarisi metode dari `Animal`. Jika `Dog` tidak membuat metodenya sendiri, Python bisa menggunakan metode dari `Animal`.

### 2. Method overriding

Overriding terjadi ketika kelas anak memiliki metode dengan nama yang sama seperti metode kelas induknya. Saat metode dipanggil pada objek kelas anak, versi milik kelas anak yang dijalankan.

Misalnya, kelas induk `Animal` punya metode `sound()`, lalu `Dog` membuat `sound()` sendiri untuk menampilkan suara anjing.

### 3. Fungsi `super()`

`super()` digunakan untuk memanggil metode milik kelas induk dari dalam kelas anak. Ini berguna ketika kelas anak ingin menggunakan perilaku umum dari induk, lalu menambahkan perilaku khususnya sendiri.

Misalnya, `Student` dapat memanggil `Person.__init__()` untuk mengatur nama dan umur, kemudian menambahkan nomor mahasiswa.

### 4. Pewarisan bertingkat

Kelas dapat mewarisi kelas yang juga merupakan turunan dari kelas lain. Contoh sederhananya: `Penguin` mewarisi `Bird`, dan `Bird` mewarisi `Animal`.

### 5. Overloading di Python

Python tidak mengganti metode berdasarkan jumlah parameter seperti beberapa bahasa pemrograman lain. Jika sebuah metode didefinisikan dua kali dengan nama yang sama dalam satu kelas, definisi terakhir akan menggantikan definisi sebelumnya.

Untuk membuat parameter tambahan bersifat opsional, Python biasanya menggunakan nilai bawaan, misalnya `c=0`.

## Daftar berkas

| Berkas | Isi |
|---|---|
| `KonsepInheritance.py` | Contoh kelas anak mewarisi metode kelas induk. |
| `SingleInheritance.py` | Contoh satu kelas anak mewarisi satu kelas induk. |
| `PewarisanBertingkat.py` | Contoh inheritance berantai: `Animal`, `Bird`, dan `Penguin`. |
| `KonsepOverriding.py` | Contoh kelas anak mengganti metode kelas induk. |
| `OverridingMetode.py` | Contoh overriding metode dan pemanggilan metode induk memakai `super()`. |
| `MetodeSuper().py` | Contoh memakai `super()` untuk inisialisasi dan menampilkan informasi. |
| `SubclassdariSuperclass.py` | Contoh kelas anak menambahkan atribut dan informasi khusus. |
| `LatihanInheritance.py` | Contoh `Person`, `Student`, dan `Teacher`, termasuk `__init__()` dan `super()`. |
| `LatihanOverriding.py` | Contoh metode `greet()` yang berbeda pada `Student` dan `Teacher`. |
| `StudiKasusOverriding.py` | Contoh jenis rekening dengan suku bunga yang berbeda. |
| `TugasBankAccountOverriding.py` | Contoh menghitung bunga berdasarkan jenis rekening. |
| `TokoOnlineInheritance.py` | Contoh produk elektronik dan pakaian yang mewarisi `Product`. |
| `TugasInheritance.py` | Contoh buku dan laptop yang mewarisi kelas `Product`. |
| `OverloadingTidakDidukungPython.py` | Contoh definisi metode dengan nama sama dan alternatif memakai parameter bawaan. |

## Persiapan

Anda memerlukan Python 3. Tidak ada pustaka tambahan yang perlu dipasang untuk contoh-contoh dalam modul ini.

Periksa apakah Python tersedia dengan perintah:

```powershell
python --version
```

Jika perintah `python` tidak dikenali, coba:

```powershell
py --version
```

## Cara menjalankan contoh

1. Buka terminal di folder proyek ini.
2. Pilih salah satu berkas Python.
3. Jalankan berkas tersebut, misalnya:

```powershell
python KonsepInheritance.py
```

Di Windows, Anda juga bisa menggunakan:

```powershell
py KonsepInheritance.py
```

Setiap berkas merupakan contoh terpisah. Jalankan satu per satu agar hasil di terminal mudah dipahami.

## Istilah penting

- **Class / kelas:** cetak biru untuk membuat objek.
- **Object / objek:** sesuatu yang dibuat dari sebuah kelas.
- **Attribute / atribut:** data yang dimiliki objek, seperti `name` atau `age`.
- **Method / metode:** fungsi yang dimiliki kelas, seperti `introduce()` atau `sound()`.
- **`self`:** rujukan ke objek yang sedang menjalankan metode.
- **`__init__()`:** metode khusus yang dipanggil saat objek dibuat; biasanya untuk mengisi atribut awal.
- **`super()`:** cara untuk mengakses metode kelas induk dari kelas anak.

## Tips belajar

1. Jalankan sebuah contoh sebelum mengubah kodenya.
2. Perhatikan nama kelas induk dan kelas anak.
3. Ubah teks yang dicetak atau nilai atribut, lalu jalankan lagi.
4. Pada contoh overriding, coba hapus metode di kelas anak sementara dan amati metode mana yang dijalankan.
5. Pada contoh `super()`, amati apa yang berubah jika pemanggilan `super()` dihapus.

## Tujuan pembelajaran

Setelah mempelajari contoh-contoh ini, diharapkan Anda dapat menjelaskan cara kelas mewarisi perilaku kelas lain, membedakan inheritance dan overriding, serta menggunakan `super()` untuk memanfaatkan perilaku kelas induk.
