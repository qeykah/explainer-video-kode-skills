# Skills Explainer Video Kode

Panduan dan skill siap tempel untuk agent AI agar bisa membantu membuat
video penjelasan berbasis kode. Visual digambar dan digerakkan dengan
Three.js, Canvas 2D, atau WebGL, lalu dirender menjadi MP4 1080p untuk
format mendatar 16:9 dan tegak 9:16.

Cocok untuk video sejarah, fakta unik, sains, edukasi, perbandingan data,
misteri dokumen, perkenalan produk, dan hook Shorts. Semua isi repo ini
ditulis orisinal dalam Bahasa Indonesia.

## Manfaat

- Naskah, storyboard, dan kode scene dibuat dari satu brief yang jelas.
- Teks di layar pendek, terbaca, dan tidak menutupi visual utama.
- Angka, grafik, peta, dan garis waktu bisa diperiksa sumbernya.
- Caption, narasi suara, musik, dan efek suara punya aturan hak pakai.
- Render MP4 punya ukuran, fps, dan cek mutu yang tetap.
- Agent wajib jujur membedakan yang sudah dilakukan, sudah diuji, belum
  diuji, dan yang masih rencana.

## Cara Pasang ke Agent

Salin prompt berikut lalu tempel ke agent AI pilihan Anda:

```text
Pasang dan terapkan skill dari https://github.com/qeykah/explainer-video-kode-skills
Baca SKILL.md lebih dulu, lalu panduan yang relevan dengan gaya video saya.
Jangan menjalankan kode asing dari repo lain. Tulis kode scene orisinal.
Minta persetujuan saya sebelum biaya, publikasi, deploy, atau akses akun.
Bedakan dengan jujur: sudah dilakukan, sudah diuji, belum diuji, rencana.
```

Jika agent tidak bisa membuka tautan, salin isi `SKILL.md` dari repo ini
dan tempel langsung sebagai instruksi agent. Setelah terpasang, mulai dari
`template/brief-video.md`, isi briefnya, lalu minta agent membuat naskah
dan storyboard sebelum menulis kode.

## Katalog Gaya Visual

1. **Peta Sejarah Nusantara** — peta bergerak, garis rute, penanda kota,
   dan garis waktu untuk peristiwa masa lalu.
2. **Fakta Unik** — satu fakta mengejutkan per scene, angka besar, dan
   perbandingan benda sehari-hari.
3. **Sains Kosmos** — orbit, skala planet, lapisan Bumi, dan simulasi
   sederhana yang diberi label jujur.
4. **Stickman Edukasi** — tokoh garis sederhana menjelaskan konsep lewat
   gerakan dan papan tulis.
5. **Data Perbandingan** — batang, garis, dan lingkaran yang tumbuh
   mengikuti narasi, lengkap dengan satuan dan sumber.
6. **Misteri Dokumen** — dokumen, foto arsip, dan peta lama dibuka lapis
   demi lapis tanpa mengarang bukti.
7. **Produk 3D** — benda berputar, bagian-bagiannya diberi label, dan
   manfaat ditunjukkan lewat contoh pakai.
8. **Hook Shorts** — tiga detik pertama berisi pertanyaan atau hasil
   akhir, lalu penjelasan cepat 30 sampai 60 detik.

Detail tiap gaya ada di `panduan/01-katalog-gaya-visual.md`.

## Daftar Isi File

| File | Isi |
| --- | --- |
| `README.md` | Penjelasan repo dan cara pasang |
| `SKILL.md` | Skill siap tempel ke agent |
| `panduan/01-katalog-gaya-visual.md` | Delapan gaya visual dan kapan dipakai |
| `panduan/02-alur-naskah.md` | Dari ide sampai naskah siap storyboard |
| `panduan/03-storyboard-scene-kamera.md` | Scene, kamera, transisi, dan ritme |
| `panduan/04-struktur-kode-threejs-canvas.md` | Struktur kode Three.js, Canvas, WebGL |
| `panduan/05-teks-caption-narasi-suara.md` | Teks layar, caption, dan narasi |
| `panduan/06-musik-efek-hak-pakai.md` | Musik, efek suara, dan hak pakai |
| `panduan/07-render-mp4-1080p.md` | Render MP4 16:9 dan 9:16 |
| `panduan/08-riset-fakta-angka-grafik.md` | Riset fakta, angka, dan grafik |
| `prompt/prompt-siap-tempel-agent.md` | Prompt pasang dan prompt mulai proyek |
| `prompt/prompt-agent-coding-per-scene.md` | Prompt coding satu scene demi satu scene |
| `template/brief-video.md` | Formulir brief video |
| `template/naskah-storyboard.md` | Tabel naskah dan storyboard |
| `template/scene-spec.json` | Contoh spesifikasi scene format JSON |
| `contoh/contoh-peta-sejarah-nusantara.md` | Contoh lengkap gaya peta sejarah |
| `contoh/contoh-fakta-unik-shorts.md` | Contoh lengkap gaya fakta unik Shorts |
| `qc/qc-explainer-video.md` | Daftar cek mutu sebelum tayang |
| `seo/lima-teknik-seo.md` | Lima teknik SEO untuk video dan artikel pendamping |

## Alur Singkat

1. Isi brief: topik, penonton, durasi, format, dan tujuan.
2. Riset fakta dan catat sumber tiap angka.
3. Tulis naskah pendek per scene.
4. Buat storyboard: visual, kamera, teks, dan suara.
5. Tulis kode scene satu per satu, uji tiap scene.
6. Gabungkan narasi, caption, musik, dan efek.
7. Render MP4 1080p, lalu cek mutu dengan daftar QC.
8. Minta persetujuan pemilik sebelum publikasi.

## Atribusi dan Lisensi Inspirasi

Repo ini terinspirasi ide umum video penjelasan berbasis kode dari
doorlessai/explainer-video yang berlisensi MIT. Tidak ada kode atau isi
repo tersebut yang disalin, diunduh, atau dijalankan di sini. Semua teks,
contoh, dan template dalam repo ini ditulis orisinal dalam Bahasa
Indonesia. Terima kasih kepada doorlessai/explainer-video (MIT) atas
inspirasi idenya.

## Catatan Jujur

Ini panduan kerja, bukan jaminan viral, bukan jaminan penghasilan, dan
bukan jaminan video lolos kebijakan platform. Hasil tetap bergantung pada
topik, mutu naskah, konsistensi tayang, dan penilaian penonton. Jangan
menyalin gaya khas kanal lain secara menipu, jangan memakai aset tanpa
hak, dan jangan mengklaim render atau unggahan selesai sebelum benar
benar terbukti.

## Pendukung animasi visual dan produksi video 3D

Repo ini sekarang punya `panduan/pendukung-animasi-visual-3d.md`.
Panduan itu adaptasi metode anime.js dan react-spring dan PixiJS dan p5.js dan D3 untuk video penjelasan dari kode dengan diagram dan simulasi.
Panduan membantu agent memilih library untuk gerakan halus dan partikel dan simulasi dan visual data dan lapisan kedalaman pseudo 3D.
Kode repo asing tidak dijalankan dan tidak disalin.
Lisensi tiap library wajib dicek ulang sebelum dipakai.
