# 04 Struktur Kode Three.js, Canvas, dan WebGL

Tujuan struktur ini: scene mudah diubah, angka mudah diperiksa, dan
render stabil. Kode ditulis orisinal untuk tiap proyek. Jangan menyalin
kode repo asing tanpa memeriksa lisensi dan keamanannya.

## Memilih Alat Gambar

- **Canvas 2D:** peta datar, grafik, stickman, dokumen, teks, dan ikon.
  Paling ringan dan paling mudah dikendalikan.
- **Three.js:** benda 3D, planet, ruangan, dan kamera orbit. Pakai bila
  kedalaman benar benar membantu penjelasan.
- **WebGL langsung:** efek khusus yang tidak disediakan alat di atas.
  Lebih rumit, pakai hanya bila perlu dan uji lebih teliti.

Campuran yang umum: Three.js untuk benda utama, Canvas atau HTML untuk
teks dan label agar huruf tetap tajam.

## Susunan Berkas Proyek Video

```text
proyek-video/
  brief.md
  naskah-storyboard.md
  data/
    scene-spec.json
    sumber-fakta.md
  src/
    main.js
    scene-01-hook.js
    scene-02-konteks.js
    teks.js
    kamera.js
  aset/
    font/
    gambar/
    suara/
  render/
```

Data scene dipisah dari kode gambar. Angka, nama tempat, dan teks layar
tinggal di data, sehingga pemeriksa fakta tidak perlu membaca kode.

## Pola Satu Scene

Tiap scene punya tiga fungsi yang jelas:

```js
export function buatScene01(data) {
  // Siapkan benda, label, dan keadaan awal scene.
  return { benda: [], mulaiPada: 0 };
}

export function perbaruiScene01(scene, waktuScene, durasi) {
  const t = Math.min(Math.max(waktuScene / durasi, 0), 1);
  // Gerak dihitung dari t agar sama di fps berapa pun.
  return t;
}

export function gambarScene01(ctx, scene, t) {
  // Gambar keadaan scene pada kemajuan t dari 0 sampai 1.
}
```

Kode contoh di atas adalah pola orisinal sederhana. Sesuaikan namanya
dengan proyek, tetapi pertahankan pemisahan buat, perbarui, dan gambar.

## Waktu dan Pelunakan Gerak

- Acuan gerak adalah waktu scene dalam detik, bukan nomor frame.
- Kemajuan `t` selalu 0 sampai 1. Gerak masuk memakai 0 sampai 0,2,
  gerak utama 0,2 sampai 0,8, gerak keluar 0,8 sampai 1.
- Pelunakan sederhana: `t * t * (3 - 2 * t)` membuat awal dan akhir
  gerak halus.
- Angka menghitung naik memakai nilai akhir dikali kemajuan yang sudah
  dilunakkan, lalu dibulatkan sesuai satuan tampil.

## Teks di Kode

- Ukuran huruf dihitung dari tinggi layar, bukan angka tetap, agar sama
  terbaca di 1080p dan pratinjau kecil.
- Ukur lebar teks sebelum menggambar. Bila terlalu lebar, perkecil huruf
  atau pecah dua baris, jangan biarkan keluar layar.
- Beri bayangan atau latar setengah tembus di belakang teks di atas
  gambar ramai.
- Font hanya yang berhak pakai dan sudah diuji tampil di render.

## Kamera Three.js

- Tentukan posisi awal, posisi akhir, dan titik pandang tiap scene di
  data scene.
- Interpolasi posisi dengan pelunakan yang sama seperti gerak benda.
- Batasi jarak terdekat agar benda tidak terpotong tanpa sengaja.
- Label 3D yang sulit dibaca lebih baik digambar sebagai teks layar dua
  dimensi yang mengikuti posisi benda.

## Pratinjau dan Render

Sediakan dua mode:

1. **Pratinjau:** putar satu scene berulang di peramban untuk memeriksa
   gerak dan teks dengan cepat.
2. **Render:** gambar frame demi frame pada ukuran dan fps target, lalu
   gabungkan dengan audio menjadi MP4. Lihat panduan 07.

Mode render tidak boleh bergantung pada kecepatan komputer. Frame ke-n
selalu berarti waktu n dibagi fps.

## Kinerja dan Keamanan

- Pakai ulang benda dan bahan yang sama, jangan membuat ribuan benda
  baru tiap frame.
- Gambar aset dimuat dan diperiksa sebelum render dimulai.
- Jangan memuat skrip asing dari jaringan saat render. Semua dependensi
  dicatat versinya di proyek.
- Kunci API dan kata sandi tidak pernah ditulis di kode scene.

## Uji Tiap Scene

Sebelum lanjut ke scene berikutnya, periksa: scene tampil, teks terbaca,
angka benar, gerak halus, tidak ada benda hilang, dan durasi sesuai
storyboard. Catat hasil uji per scene agar laporan status jujur.
