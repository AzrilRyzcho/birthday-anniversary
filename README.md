# Web kejutan ulang tahun

Template web ucapan ulang tahun untuk pasangan: sambutan, galeri foto, 10 alasan, dan surat. HTML, CSS, dan JavaScript biasa, tanpa proses build.

## Yang perlu diganti

| Isi | Tempat |
|---|---|
| Foto galeri | `photos/photo1.jpg` sampai `photo4.jpg` |
| Keterangan foto | `galleryPhotos` di `js/script.js`; keterangan pertama juga ada di `gallery.html` |
| Foto gantung | `photos/reason1.jpg` sampai `reason6.jpg` |
| 10 alasan | `reasons.html` |
| Surat | `letterMessage` di `js/script.js` |
| GIF dan lagu | folder `assets/` |

Bagian di dalam `[kurung siku]` adalah contoh. Cari tanda `[foto` dan `[umur]` sebelum link dikirim, supaya tidak ada yang tertinggal.

## Menjalankan

```bash
python3 -m http.server 8000
```

Buka `http://localhost:8000`. Lewat server, lagu tidak putus saat pindah halaman.

Catatan yang ditulis lewat tombol "Tulis catatan" hanya tersimpan di browser penulisnya, tidak terkirim ke siapa pun.

Kalau memakai foto pribadi, simpan di repo privat.
