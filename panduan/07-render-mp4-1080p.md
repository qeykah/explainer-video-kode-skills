# 07 Render MP4 1080p

Render adalah mengubah scene kode menjadi berkas video yang bisa diputar
di mana saja. Target tetap repo ini: MP4 1080p untuk 16:9 dan 9:16.

## Ukuran dan Format Target

| Format | Ukuran | Kegunaan |
| --- | --- | --- |
| 16:9 | 1920x1080 | Video panjang, TV, komputer |
| 9:16 | 1080x1920 | Shorts dan video tegak |

- Wadah: MP4. Video: H.264. Audio: AAC stereo 48 kHz.
- fps tetap: 30 fps untuk kebanyakan penjelasan, 60 fps hanya bila gerak
  cepat benar benar membutuhkannya.
- Bitrate video sekitar 12 sampai 20 Mbps agar teks dan garis peta tajam.
  Bitrate terlalu rendah membuat huruf bergerigi sesudah diunggah.
- Ruang warna sRGB. Jangan render HDR kecuali brief dan alatnya jelas.

## Dua Format, Dua Tata Letak

Versi 9:16 bukan potongan tengah versi 16:9. Atur ulang: benda utama
lebih besar, teks lebih sedikit dan lebih besar, grafik disusun menurun,
zona aman tombol platform dikosongkan. Data dan naskah boleh sama, susunan
layarnya berbeda. Render dan QC dilakukan terpisah untuk tiap format.

## Alur Render yang Stabil

1. Kunci data scene, narasi akhir, caption, dan musik.
2. Gambar frame demi frame dari kode pada ukuran target. Frame ke-n
   berarti waktu n dibagi fps, tidak bergantung kecepatan komputer.
3. Gabungkan frame dengan audio memakai pengolah video seperti FFmpeg.
4. Tulis nama berkas jelas: topik, format, versi, tanggal.
   Contoh `peta-pelabuhan-16x9-v2-2026-12-23.mp4`.
5. Periksa hasil: durasi, ukuran, fps, suara ada, gambar tidak hitam.
6. Putar awal, tengah, akhir, dan satu scene terpadat teksnya.

Contoh perintah penggabungan frame dan audio, sesuaikan nama berkasnya:

```bash
ffmpeg -framerate 30 -i frame-%05d.png -i narasi-musik.wav \
  -c:v libx264 -pix_fmt yuv420p -b:v 16M -c:a aac -b:a 192k \
  -shortest hasil-16x9-v1.mp4
```

Perintah di atas contoh umum. Uji dulu pada video pendek sebelum render
panjang, dan catat perintah yang benar benar dipakai di berkas proyek.

## Masalah Render yang Sering Terjadi

- **Teks buram:** ukuran render lebih kecil dari target atau bitrate
  terlalu rendah. Render ulang di 1080p penuh.
- **Gerak patah:** waktu scene bergantung nomor frame acak atau komputer
  pratinjau lambat. Render frame demi frame menyelesaikan ini.
- **Suara mendahului gambar:** durasi narasi berubah sesudah storyboard.
  Samakan lagi durasi scene dengan narasi akhir.
- **Gambar hitam di awal:** aset belum termuat saat frame pertama.
  Muat dan periksa semua aset sebelum render dimulai.
- **Berkas terlalu besar:** turunkan bitrate bertahap, jangan turunkan
  ukuran gambar di bawah 1080p.

## Menyimpan Hasil dan Sumber

Simpan berkas sumber proyek terpisah dari hasil render. Hasil render
besar tidak perlu masuk repo git, lihat `.gitignore`. Cadangkan berkas
final dan data scene di tempat yang disetujui pemilik. Jangan menghapus
sumber sebelum pemilik menyetujui hasil akhirnya.

## Laporan Render yang Jujur

Laporkan: nama berkas, format, ukuran, durasi, fps, dan status uji.
"Render selesai, belum diputar pemilik" berbeda dari "sudah diuji dan
siap tayang". Unggah dan publikasi menunggu persetujuan pemilik.
