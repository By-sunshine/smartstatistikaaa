# Smart Statistik

Repository `smart statistik` adalah situs pembelajaran statistika dasar untuk siswa SMP.

## Ringkasan Fungsi

- `index.html`
  - Halaman utama website.
  - Menampilkan pengantar, menu navigasi, informasi materi, tombol akses ke materi lanjutan, dan bagian video pembelajaran.
  - Termasuk bagian latihan soal dengan formulir kuis sederhana.
  - Menggunakan `assets/style.css` untuk seluruh gaya tampilan.

- `assets/style.css`
  - File stylesheet utama yang mengatur tampilan semua halaman.
  - Mencakup desain header, navigasi, layout konten, animasi bunga, tombol, kartu materi, dan tampilan responsive dasar.
  - Menentukan variabel warna, efek hover, animasi, dan gaya elemen visual seperti tabel, diagram, dan kartu.

- `pages/statistika.html`
  - Halaman materi dasar statistika.
  - Menjelaskan pengertian statistika, jenis data kualitatif dan kuantitatif, serta metode pengumpulan data.
  - Berisi navigasi internal ke halaman utama dan materi sendiri.
  - Menggunakan kembali `assets/style.css` untuk styling.

- `pages/statistika-smp.html`
  - Halaman materi lanjutan statistika SMP.
  - Menjelaskan penyajian data (tabel, diagram batang, diagram garis, diagram lingkaran).
  - Menyajikan contoh visual seperti tabel dan grafik sederhana.
  - Menggunakan kembali `assets/style.css` untuk styling.

- `assets/images/`
  - Folder berisi aset gambar pendukung yang kemungkinan digunakan di konten atau dapat dipakai untuk ilustrasi.
  - File yang ada:
    - `mean.png`
    - `median.png`
    - `modus.png`
    - `range.png`
    - `tabel.png`

## Struktur Direktori

```
index.html
assets/
  style.css
  images/
    mean.png
    median.png
    modus.png
    range.png
    tabel.png
pages/
  statistika.html
  statistika-smp.html
```

## Cara Menjalankan

1. Buka `index.html` di browser.
2. Jelajahi halaman utama untuk melihat pengantar dan link materi.
3. Klik link `Pilih Materi Awal` untuk membuka `pages/statistika.html`.
4. Klik link `Lanjut ke Materi SMP` untuk membuka `pages/statistika-smp.html`.

## Catatan

- Tidak ada file JavaScript terpisah dalam struktur ini, sehingga interaksi seperti tombol `Kerjakan Latihan` kemungkinan hanya bersifat tampilan kecuali terdapat skrip inline yang tidak tercantum.
- Semua styling berada di `assets/style.css`, sehingga perubahan visual dapat dilakukan di satu tempat.
- Halaman materi menggunakan font `Poppins` dari Google Fonts.
