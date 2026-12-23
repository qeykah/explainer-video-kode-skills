# 03 Storyboard, Scene, dan Kamera

Storyboard adalah kontrak antara naskah dan kode. Bila storyboard jelas,
agent coding tidak perlu menebak gambar, gerak, dan teks tiap scene.

## Isi Satu Baris Storyboard

Untuk tiap scene tulis:

- nomor dan nama scene;
- durasi dalam detik;
- narasi persis yang diucapkan;
- visual utama dan latar;
- gerak kamera: tetap, mendekat, menjauh, geser, atau orbit;
- teks layar persis, termasuk angka dan satuan;
- musik, efek suara, dan titik masuknya;
- transisi ke scene berikutnya;
- sumber fakta scene itu.

Pakai `template/naskah-storyboard.md` agar tidak ada kolom yang lupa.

## Ritme Scene

- Video panjang: scene 5 sampai 15 detik, gambar berubah tiap gagasan
  baru. Scene diam lebih dari 15 detik perlu gerak kecil yang bermakna,
  misalnya garis rute terus digambar.
- Shorts: scene 2 sampai 5 detik, hook langsung gambar terkuat.
- Beri jeda napas sesudah angka besar atau titik balik, sekitar setengah
  detik, agar penonton sempat mencerna.
- Total durasi storyboard harus sama dengan target brief. Selisih lebih
  dari 10 persen berarti naskah atau ritme perlu dipotong.

## Gerak Kamera yang Aman

- **Tetap:** untuk grafik, dokumen, dan papan stickman.
- **Mendekat perlahan:** untuk rincian peta, dokumen, dan produk.
- **Menjauh:** untuk menunjukkan skala atau kesimpulan.
- **Geser mengikuti rute:** untuk perjalanan di peta.
- **Orbit:** untuk benda 3D dan planet, kecepatan tetap dan halus.

Hindari kamera berputar cepat, zoom mendadak berulang, dan goyangan tanpa
alasan. Gerak kamera harus menjawab pertanyaan penonton, bukan sekadar
ramai. Semua gerak memakai pelunakan awal dan akhir agar tidak patah.

## Komposisi Layar

- Benda utama jangan tepat di belakang teks. Sisakan zona teks yang
  tetap, misalnya sepertiga bawah untuk 16:9.
- Untuk 9:16, jauhi tepi kanan tempat tombol platform dan tepi bawah
  tempat judul serta nama akun. Benda utama di tengah atas, teks di
  tengah bawah yang aman.
- Satu titik fokus per scene. Benda pendukung dibuat lebih redup.
- Warna sorotan hanya untuk hal yang sedang dibahas narasi.

## Transisi

Pilih dua atau tiga transisi dan pakai konsisten: potong langsung, larut
halus, geser mengikuti arah rute, atau zoom masuk ke rincian lalu scene
baru. Transisi panjang membuang waktu Shorts. Transisi juga bisa membawa
makna: garis waktu bergerak berarti tahun berganti.

## Contoh Storyboard Singkat

| Scene | Durasi | Visual | Kamera | Teks layar |
| --- | --- | --- | --- | --- |
| 1 Hook | 4 dtk | Peta kosong, satu titik menyala | Mendekat | Pelabuhan yang hilang? |
| 2 Konteks | 8 dtk | Garis angin musim bergerak | Geser | Angin menentukan jadwal |
| 3 Bukti | 10 dtk | Tiga ikon: air, gudang, pasar | Tetap | Air, gudang, pasar |
| 4 Titik balik | 8 dtk | Kota tumbuh di titik temu rute | Menjauh | Letak adalah strategi |
| 5 Kesimpulan | 6 dtk | Peta penuh dengan rute terang | Tetap | Cari angin, air, pasar |

## Storyboard untuk Dua Format

Jangan membuat storyboard 16:9 lalu memotongnya jadi 9:16. Buat catatan
tata letak tegak sejak awal: benda utama lebih besar, teks lebih sedikit,
grafik disusun menurun. Materi sama, susunan layar berbeda. Bila waktu
sempit, buat format utama dulu dan format kedua sebagai pekerjaan terpisah
yang dilaporkan jujur statusnya.

## Persetujuan Sebelum Coding

Tunjukkan storyboard ke pemilik untuk video penting atau panjang.
Perubahan naskah di tahap storyboard murah. Perubahan sesudah render
berarti coding, narasi, dan render ulang.
