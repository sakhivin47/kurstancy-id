# Kurstancy.id

Konverter 142 mata uang dengan antarmuka berbahasa Indonesia. Ketik nominal di salah satu kolom untuk langsung melihat hasilnya di kolom lain.

![Tampilan Kurstancy.id dengan konversi dolar AS ke rupiah dan grafik kurs](preview.png)

## Fitur

- Cari mata uang berdasarkan nama atau kode, lalu tukar arah konversi dengan satu klik.
- Masukkan angka dalam format Indonesia, misalnya `1.250,50`.
- Bandingkan tren kurs dari 7 hari hingga 1 tahun.
- Salin hasil dan buka kembali lima konversi terakhir.
- Gunakan mode terang atau gelap di ponsel dan desktop.

## Cara menjalankan

Buka [index.html](index.html) di browser. Seluruh HTML, CSS, JavaScript, font, dan ikon tersedia dalam satu file. Tidak diperlukan instalasi atau API key.

## Data dan privasi

Saat tab aktif, aplikasi memeriksa [FXAPI](https://fxapi.app/) setiap menit. Penyedia memperbarui kurs sekitar setiap lima menit. [Frankfurter](https://frankfurter.dev/) menyediakan riwayat harian dan kurs cadangan. Jika kedua layanan tidak dapat diakses, aplikasi menampilkan kurs tersimpan beserta tanggalnya.

Perhitungan dilakukan di browser. Nominal yang diketik tidak dikirim ke penyedia kurs. Riwayat konversi, preferensi tema, dan cache kurs disimpan di perangkat melalui `localStorage`.

Kurs bersifat indikatif. Nilai transaksi dapat berbeda karena biaya dan selisih kurs jual beli.

## Kredit

Dibuat oleh **Sakhi Alvin Syaputra** menggunakan HTML, CSS, dan JavaScript murni.

Tipografi [Plus Jakarta Sans](https://github.com/tokotype/PlusJakartaSans) dan ikon [Circle Flags](https://github.com/HatScripts/circle-flags) disertakan dengan lisensinya di dalam `index.html`.

© 2026 Sakhi Alvin Syaputra
