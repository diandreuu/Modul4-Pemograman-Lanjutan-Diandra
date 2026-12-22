# Modul 4 - Pemrograman Lanjutan

Project ini berisi contoh dan latihan Python tentang **modul, paket, dan penggunaan pustaka**. README ini ditulis untuk membantu pemula memahami tujuan setiap berkas dan mencoba programnya sendiri.

## Materi yang dipelajari

- Mengimpor modul dengan `import`.
- Menggunakan modul bawaan Python seperti `math` dan `datetime`.
- Membuat modul sendiri dan menggunakannya dari berkas lain.
- Mengelompokkan modul ke dalam sebuah paket.
- Memasang paket pihak ketiga menggunakan `pip`.
- Mengirim permintaan sederhana ke situs menggunakan paket `requests`.

## Persiapan

1. Pasang Python di komputer.
2. Buka folder project ini di terminal atau Visual Studio Code.
3. Untuk menjalankan program, gunakan perintah `python` diikuti nama berkas. Contoh di PowerShell:

   ```powershell
   python .\ImportModul_math.py
   ```

   Jika perintah `python` tidak dikenali, coba `py`:

   ```powershell
   py .\ImportModul_math.py
   ```

Sebagian program meminta masukan melalui terminal. Ketik nilai yang diminta, lalu tekan Enter.

## Daftar berkas

| Berkas/folder | Kegunaan |
| --- | --- |
| `ContohTipeData.py` | Contoh tipe data dasar: bilangan bulat, desimal, teks, dan boolean. |
| `ImportModul_math.py` | Mengimpor `math` dan menghitung akar kuadrat. |
| `ImportModul_BuiltIn.py` | Contoh menggunakan modul `math` untuk menghitung beberapa nilai. |
| `PaketModulBawaan.py` | Contoh menggunakan `math` dan `datetime` dalam satu program. |
| `LatihanImportMath.py` | Latihan akar kuadrat, sinus, konversi derajat ke radian, dan faktorial. |
| `LatihanImportDateTime.py` | Menampilkan tanggal/waktu dan menghitung selisih hari dari tanggal yang dimasukkan. |
| `matematika.py` | Modul buatan sendiri yang berisi fungsi tambah, kurang, kali, dan bagi. |
| `AliasingModul.py` | Contoh memberi nama singkat `m` untuk modul `matematika`. |
| `main.py` | Kalkulator sederhana yang menggunakan fungsi dari `matematika.py`. |
| `my_package/` | Paket Python contoh yang berisi `modul1.py`. |
| `main_package.py` | Mengimpor modul dari paket `my_package`. |
| `my_package/modul1.py` | Berisi fungsi `halo()` sebagai contoh modul di dalam paket. |
| `my_package/__init__.py` | Berkas penanda paket; saat ini isinya belum memiliki kode. |
| `expl.py` | Contoh menghitung akar kuadrat dengan metode Newton-Raphson. |
| `InstalPaketPIP.py` | Contoh memakai `requests` untuk mengirim permintaan ke API GitHub. |
| `TestRequest.py` | Contoh mengirim permintaan ke situs dan membaca responsnya. |

## Cara mencoba

Jalankan setiap contoh secara terpisah dari folder project, misalnya:

```powershell
python .\AliasingModul.py
python .\main.py
python .\main_package.py
```

`main.py` meminta pilihan operasi dan dua angka. `LatihanImportMath.py` meminta angka untuk dihitung. `LatihanImportDateTime.py` meminta tahun, bulan, dan hari. Ikuti petunjuk yang tampil di terminal.

## Tentang modul dan paket

Modul adalah berkas Python yang dapat dipakai ulang. Contohnya, `matematika.py` menyediakan fungsi-fungsi hitung yang digunakan oleh `main.py`. Perintah `import matematika` memuat modul tersebut; penulisan `matematika.tambah(...)` memanggil fungsi `tambah` di dalamnya.

Paket adalah folder yang mengelompokkan modul. Di project ini, folder `my_package` berisi `modul1.py`, yang digunakan dengan `from my_package import modul1`.

`math` dan `datetime` termasuk **standard library** Python sehingga umumnya tidak perlu dipasang lagi. Istilah “modul bawaan” kadang dipakai dalam materi untuk menyebut modul yang sudah tersedia bersama Python.

## Memasang `requests`

Contoh `InstalPaketPIP.py` dan `TestRequest.py` memerlukan paket pihak ketiga bernama `requests`. Jika belum tersedia, pasang melalui terminal:

```powershell
python -m pip install requests
```

Sesudah instalasi, jalankan salah satu contoh:

```powershell
python .\InstalPaketPIP.py
```

Program yang menggunakan `requests` memerlukan koneksi internet. Situs tujuan juga harus dapat diakses; karena itu, hasilnya dapat berbeda atau gagal jika koneksi maupun situs sedang bermasalah.

## Catatan untuk latihan

- Fungsi sinus di `math` menggunakan radian. Contoh latihan mengubah sudut dari derajat ke radian dengan `math.radians()`.
- Akar kuadrat bilangan negatif dan faktorial bilangan negatif tidak didukung oleh fungsi `math` yang digunakan.
- Masukkan tanggal yang benar pada latihan `datetime`, misalnya bulan 1 sampai 12 dan tanggal yang sesuai dengan bulan tersebut.
- `expl.py` dibuat untuk menunjukkan cara kerja algoritme Newton-Raphson. Untuk menghitung akar kuadrat secara praktis, gunakan `math.sqrt()`.
