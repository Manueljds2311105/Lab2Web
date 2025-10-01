# Lab2Web
Nama: Manuel Johansen Dolok Saribu

Kelas: TI.24.A5

Nim: 312410493

Matakuliah: Pemograman Web 1

Dosen Pengampu: Agung Nugroho, S.Kom., M.Kom.

## Penjelasan
Langkah 1: Membuat Dokumen HTML

- Kamu membuat file baru bernama lab2_css_dasar.html.
- Isi file berupa struktur dasar HTML (ada <!DOCTYPE html>, <html>, <head>, dan <body>).
- Di dalamnya sudah ada:
  - Header → menampilkan judul "CSS Internal dan Inline CSS".
  - Navigasi (nav) → berisi link ke beberapa halaman.
  - Div dengan id intro → berisi teks “Hello World”, paragraf perkenalan, dan sebuah tombol link dengan class button btn-primary.

Tujuan: Membiasakan diri membuat struktur HTML yang akan dipasangi CSS.

Langkah 2: Mendeklarasikan CSS Internal
- Tambahkan kode CSS internal di dalam tag <style> yang diletakkan pada bagian <head>.
- Contoh properti yang digunakan:
  - body → mengatur font.
  - header → memberi garis bawah (border).
  - h1 → mengatur ukuran huruf, warna, posisi teks (center), dan padding.
  - ```html
    h1 i → memberi warna berbeda untuk teks miring <i>.
    ```

Tujuan: Memahami cara kerja CSS internal dan efeknya terhadap elemen HTML.

Langkah 3: Menambahkan Inline CSS
- Tambahkan kode CSS langsung pada tag HTML dengan atribut style.
- ```html
  Misalnya, pada tag <p> diberi style:
  ```

```html
<p style="text-align: center; color: #ccd8e4;">
```
- CSS ini hanya berlaku untuk elemen tersebut saja.

Tujuan: Menunjukkan perbedaan antara CSS internal dan inline, serta kapan inline bisa dipakai.

Langkah 4: Membuat CSS Eksternal
- Buat file baru bernama style_eksternal.css.
- ```html
  Isi file dengan deklarasi CSS, misalnya untuk <nav> dan <a>.
  ```
- ```html
  Hubungkan file CSS ke HTML menggunakan tag <link> di bagian <head>.
  ```

```html
<link rel="stylesheet" href="style_eksternal.css" type="text/css">
```
Tujuan: Menunjukkan praktik terbaik dalam pengelolaan style, karena CSS eksternal memudahkan pemeliharaan kode.

Langkah 5: Menambahkan CSS Selector
- Latihan menggunakan ID selector dan Class selector.
  - ID Selector → menggunakan #, misalnya:
    ```css
    #intro { background: #418fb1; padding: 10px; }
    ```
    Digunakan hanya untuk 1 elemen.
  - Class Selector → menggunakan . , misalnya:
    ```css
    .button { padding: 15px 20px; background: #bebcbd; }
    .btn-primary { background: #E42A42; }
    ```
    Bisa dipakai berulang di banyak elemen.

Tujuan: Memahami cara membedakan penggunaan id dan class dalam styling.

## Screenshot
![foto](https://github.com/Manueljds2311105/foto/blob/a50fcd19ae548b06d623c10554b472926b043515/CSS%20Dasar%20-%20Google%20Chrome%2010_1_2025%2010_44_30%20AM.png)
![foto](https://github.com/Manueljds2311105/foto/blob/a50fcd19ae548b06d623c10554b472926b043515/CSS%20Dasar%20-%20Google%20Chrome%2010_1_2025%2010_52_49%20AM.png)
![foto](https://github.com/Manueljds2311105/foto/blob/a50fcd19ae548b06d623c10554b472926b043515/CSS%20Dasar%20-%20Google%20Chrome%2010_1_2025%2010_57_02%20AM.png)
![foto](https://github.com/Manueljds2311105/foto/blob/a50fcd19ae548b06d623c10554b472926b043515/CSS%20Dasar%20-%20Google%20Chrome%2010_1_2025%2011_05_53%20AM.png)
![foto](https://github.com/Manueljds2311105/foto/blob/a50fcd19ae548b06d623c10554b472926b043515/CSS%20Dasar%20-%20Google%20Chrome%2010_1_2025%2011_14_54%20AM.png)
