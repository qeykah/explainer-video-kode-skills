# Prompt Siap Tempel ke Agent

Salin prompt yang dibutuhkan, ganti bagian dalam kurung siku, lalu tempel
ke agent AI. Semua prompt ini orisinal dan siap pakai.

## Prompt 1: Pasang Skill

```text
Pasang dan terapkan skill dari https://github.com/qeykah/explainer-video-kode-skills
Baca SKILL.md lebih dulu, lalu panduan yang relevan dengan gaya video saya.
Jangan menjalankan atau menyalin kode asing dari repo lain.
Tulis semua kode scene orisinal.
Minta persetujuan saya sebelum biaya, publikasi, deploy, atau akses akun.
Bedakan dengan jujur: sudah dilakukan, sudah diuji, belum diuji, rencana.
Sesudah membaca, ringkas aturan utamanya dalam Bahasa Indonesia sederhana.
```

## Prompt 2: Mulai Proyek Video Baru

```text
Buatkan video penjelasan berbasis kode dengan brief berikut.
Topik: [topik]
Pertanyaan utama: [satu pertanyaan yang dijawab video]
Penonton: [siapa]
Gaya visual: [peta sejarah / fakta unik / sains kosmos / stickman /
data perbandingan / misteri dokumen / produk 3D / hook Shorts]
Format: [16:9 / 9:16 / keduanya]
Durasi target: [detik atau menit]
Bahasa: Bahasa Indonesia

Kerjakan berurutan dan berhenti di tiap gerbang persetujuan:
1. Riset fakta, catat sumber tiap angka.
2. Naskah per scene, hook jujur di awal.
3. Storyboard: visual, kamera, teks layar, narasi, transisi.
Tunjukkan tiga hasil itu dulu. Jangan menulis kode sebelum saya setuju.
```

## Prompt 3: Lanjut ke Kode dan Render

```text
Storyboard sudah saya setujui. Lanjutkan:
1. Tulis kode scene orisinal satu per satu, uji tiap scene.
2. Siapkan teks layar, caption, narasi, dan musik berhak pakai.
3. Render MP4 1080p sesuai format brief.
4. Jalankan QC: teks tumpang tindih, angka grafik, caption, audio, render.
Laporkan nama berkas, ukuran, durasi, dan status uji apa adanya.
Jangan mengunggah atau publikasi sebelum saya menyetujui hasil akhir.
```

## Prompt 4: Ubah Materi Jadi Shorts

```text
Ubah materi berikut menjadi Shorts 9:16 berdurasi [30/45/60] detik.
Materi: [tempel naskah, data, atau ringkasan]
Aturan: hook pertanyaan atau hasil akhir di tiga detik pertama,
satu gagasan per scene, teks layar maksimal dua baris,
angka besar dengan satuan dan sumber, caption mengikuti ucapan.
Buat naskah dan storyboard dulu, tunjukkan ke saya sebelum coding.
```

## Prompt 5: Periksa Video yang Sudah Ada

```text
Periksa draf video penjelasan saya dengan daftar QC explainer video.
Fokus pada: teks tumpang tindih atau keluar layar, angka grafik yang
tidak cocok dengan narasi, caption tidak sinkron, musik menutupi narasi,
dan mutu render 1080p.
Laporkan temuan per menit dan detik beserta perbaikan yang disarankan.
Bedakan temuan pasti dan dugaan. Jangan mengubah berkas tanpa izin saya.
```

## Catatan Pemakaian

- Satu prompt untuk satu tahap membuat hasil mudah diperiksa.
- Bila agent melompat ke publikasi atau biaya, ingatkan gerbang
  persetujuan di SKILL.md.
- Simpan brief, sumber fakta, dan storyboard bersama berkas proyek agar
  seri berikutnya konsisten.
