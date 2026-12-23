# Prompt Agent Coding per Scene

Pakai prompt ini sesudah storyboard disetujui. Satu scene dikerjakan,
diuji, dan dilaporkan sebelum lanjut ke scene berikutnya. Cara ini
mencegah kesalahan kecil menumpuk sampai render akhir.

## Prompt Induk Coding

```text
Kamu agent coding untuk video penjelasan berbasis kode.
Storyboard terlampir sudah disetujui pemilik. Kerjakan SATU scene saja
pada satu waktu, mulai dari scene [nomor].

Aturan wajib:
1. Tulis kode orisinal. Jangan menyalin atau menjalankan kode asing.
2. Alat gambar: [Canvas 2D / Three.js / WebGL] sesuai storyboard.
3. Data scene (teks, angka, nama, warna) dipisah dari kode gambar.
4. Gerak dihitung dari waktu scene, bukan nomor frame acak.
5. Ukuran target: [1920x1080 / 1080x1920], fps [30].
6. Teks layar maksimal dua baris, tidak menutupi visual utama,
   tidak keluar layar, kontras kuat.
7. Angka di layar sama persis dengan data scene dan narasi.
8. Aset hanya yang berhak pakai atau buatan sendiri.

Sesudah coding scene ini:
- jalankan pratinjau satu scene dan periksa tampilannya;
- laporkan: berkas yang dibuat, cara menguji, hasil uji;
- bedakan sudah dilakukan, sudah diuji, belum diuji;
- berhenti dan tunggu perintah saya untuk scene berikutnya.
```

## Prompt Scene Peta

```text
Buat scene peta sesuai storyboard: peta dasar sederhana, penanda
[tempat] muncul saat namanya disebut narasi, garis rute digambar
bertahap mengikuti arah perjalanan, garis waktu di bawah menunjukkan
tahun [tahun]. Batas wilayah perkiraan digambar putus putus dan diberi
label perkiraan. Kamera mendekat perlahan lalu berhenti. Teks layar:
[teks persis]. Uji pratinjau dan laporkan hasilnya.
```

## Prompt Scene Grafik Data

```text
Buat scene grafik [batang/garis] dari data berikut: [data dan satuan].
Batang mulai dari nol, tumbuh mengikuti urutan narasi, satu batang
disorot pada satu waktu, label dan angka akhir terbaca jelas, sumber
dan tahun ditulis di bawah grafik: [sumber, tahun].
Angka animasi harus berhenti tepat di nilai data. Uji dan laporkan.
```

## Prompt Scene Produk 3D

```text
Buat scene produk 3D dengan Three.js: benda [nama benda] berputar
perlahan, berhenti di sisi [sisi], label bagian [nama bagian] muncul
dengan garis penunjuk, lalu benda kembali utuh. Model ini ilustrasi,
tulis label kecil "model ilustrasi". Cahaya cukup agar bentuk terbaca,
latar tidak berebut perhatian. Uji pratinjau di ukuran target.
```

## Prompt Perbaikan Scene

```text
Scene [nomor] bermasalah: [jelaskan masalah, misalnya teks menutupi
grafik atau angka berhenti di nilai salah].
Temukan penyebabnya, perbaiki hanya bagian itu, jangan mengubah scene
lain. Uji ulang scene ini dan laporkan sebelum dan sesudahnya.
Bila perbaikan mengubah naskah atau data, berhenti dan minta
persetujuan saya dulu.
```

## Daftar Periksa Laporan Agent

Laporan tiap scene minimal berisi:

- nama berkas scene dan berkas data yang diubah;
- perintah atau cara menjalankan pratinjau;
- hasil uji: tampil, teks terbaca, angka benar, gerak halus;
- hal yang belum diuji, misalnya belum dirender penuh;
- pertanyaan keputusan bila ada pilihan yang butuh persetujuan pemilik.

Agent yang melaporkan "selesai" tanpa cara uji dan hasil uji belum
menyelesaikan tugasnya.
