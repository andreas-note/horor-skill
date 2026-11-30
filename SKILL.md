---
name: clay_horror
description: "Clay Horror v2 — Agent Skill produksi video horor claymation AI orang pertama berbahasa Indonesia untuk YouTube Shorts/Reels (default 55–65 detik, mode panjang 120–150 detik opsional). Gunakan skill ini setiap kali pengguna meminta ide, naskah, shot list, arahan suara narator, caption, audio, audit kemiripan, paket upload, atau revisi episode horor claymation gaya Jam 3 Pagi — bahkan bila pengguna hanya menyebut 'horor Shorts', 'cerita horor AI', 'naskah EP', 'clay horror', atau 'audit naskah'. Wajib dijalankan sebelum naskah apa pun digenerate."
---

# Clay Horror v2 — Horor Claymation Orang Pertama untuk Shorts/Reels

Versi 2, 30 Nov 2026. Menggantikan v1. Dasar: bedah terukur video referensi "Toa Masjid Jam 3 Pagi" (139 dtk; teardown di `TEARDOWN.md`) **ditambah** riset praktik Shorts/Reels 2026 dan audit internal EP01/EP02 (lihat §10 dan §9).

Mesin horornya tetap sama: **horor orang pertama, tempo lambat, tanpa penjelasan** — pengulangan ritual yang makin salah sampai ancamannya menyebut nama orang di ranjang narator. Yang berubah di v2: (a) default **Shorts 55–65 detik**, (b) hook & loop dirancang untuk feed swipe, (c) audit kemiripan wajib, (d) audio, caption, dan distribusi punya standar sendiri.

## 0. Cara membaca skill ini

Aturan dibagi dua kelas:

- **GERBANG KERAS** — wajib. Melanggar = batal generate/upload: §1 (gerbang ide, termasuk sensitivitas, hak cipta audio, kebijakan platform), §4 kunci karakter & prop, §8 (originalitas + audit kemiripan).
- **PEDOMAN** — angka kalibrasi (jumlah kata, durasi shot, loudness, dll.). Semuanya berasal dari **satu video referensi (n=1) yang kinerjanya tidak tercatat** dan dari sumber blog praktik Shorts yang arahnya konsisten tetapi angkanya bukan hukum. Perlakukan sebagai titik awal, **validasi dengan metrik channel sendiri (§6)**, lalu perbarui angkanya di LESSONS.md.

## 1. Gerbang ide (semua wajib)

1. **Satu ritual/suara/benda keseharian yang dikenal semua orang Indonesia** (radio tua, ketukan pintu, lonceng sekolah, kentongan, telepon rumah) yang suatu hari berperilaku mustahil.
2. **Kejadian berulang minimal 3 kali** dengan pola yang bisa dipelajari penonton (jam sama, formula bunyi sama), dan tiap pengulangan satu variabel memburuk. Pada mode Shorts, pengulangan ke-3 boleh berupa malam terakhir (target narator).
3. **Ada bukti fisik** yang bisa ditunjukkan di layar untuk twist (baterai kosong, rekaman kosong, pintu terkunci dari dalam), **dan bukti itu sudah ditanam sebelum twist** — disebut atau terlihat di beat sebelumnya (§2.4), bukan muncul tiba-tiba.
4. **Narator orang pertama adalah warga biasa**, bukan detektif: salah menebak bersama penonton dan menjadi target terakhir.
5. **Ancaman bermigrasi mendekat:** orang jauh → orang yang dikenal → keluarga narator sendiri.
6. **Gerbang sensitivitas.** Jangan jadikan suara/ritual keagamaan (adzan, takbir, doa, pengumuman kematian dari rumah ibadah) sumber teror. Berpotensi memicu laporan massal dan reaksi negatif; ini kewaspadaan produksi, bukan nasihat hukum. Pemicu harus benda/suara sekuler.
7. **Gerbang hak cipta audio.** Lagu/musik yang diputar di dalam cerita harus orisinal atau berlisensi aman (royalty-free dengan bukti lisensi). Dilarang memakai lagu nyata. Cek status lagu rakyat/pengantar tidur sebelum dipakai.
8. **Gerbang kebijakan platform.**
   - Tulis "fiksi" di deskripsi; jangan mengklaim "kisah nyata"; tidak ada merek, orang, atau lagu nyata.
   - Claymation yang jelas tidak realistis tidak wajib memakai toggle "konten sintetis/diubah" di YouTube; tetap cantumkan "visual dibuat dengan AI" di deskripsi.
   - **Risiko monetisasi:** kebijakan YPP (diklarifikasi Juli 2026) menolak konten generik/repetitif berbasis template yang terkesan produksi massal, dinilai di level **channel**. Karena itu §2.7 (varian struktur) dan §8 (audit kemiripan) bersifat wajib. Tinjau ulang kebijakan tiap kuartal.
9. **Janji cerita yang bisa dimiliki.** Channel dan seri harus punya identitas sendiri. **Jangan memakai frasa "jam tiga pagi" sebagai nama channel/seri** (sudah dipakai banyak channel lain). Motif jam 03:00 boleh tampil sebagai prop, tetapi identitas channel harus lain (satu benda, satu bunyi, atau satu pola yang khas).

## 2. Struktur naskah

### 2.1 Pilih mode

| Mode | Durasi | Kata | Dipakai untuk |
|---|---|---|---|
| **Shorts (DEFAULT)** | 55–65 dtk | 105–120 | semua episode Shorts/Reels |
| Shorts pendek | ±45 dtk | ±85 | uji hook, spin-off, potongan |
| Mode Panjang (opsional) | 120–150 dtk | 240–270 | hanya bila data channel menunjukkan retensi panjang sehat (§6) |

Alasan default: sumber praktik Shorts 2026 menempatkan rentang cerita naratif di sekitar 35–55 dtk dan menandai retensi makin sulit di atas 45 dtk; evaluasi internal EP02 juga menilai 150 dtk kepanjangan. Shorts memang boleh sampai 3 menit, tetapi yang menentukan adalah persentase yang ditonton.

### 2.2 Peta beat — Mode Shorts (≈60 dtk, ±111 kata)

| Posisi | Beat | Aturan |
|---|---|---|
| 0–10% (0–6 dtk) | **HOOK / COLD OPEN** | ≤3 kalimat. **Kalimat pertama ≤4 kata, selesai ≤2 dtk.** Anomali atau stakes pribadi, bukan pernyataan aturan (§2.3). Gerak terlihat di detik 0–1. |
| (di dalam hook) | **FORMULA PEMICU** | Bunyi formula milik sendiri, identik tiap pengulangan (mis. "Klik. Desis. Lalu lagu."). |
| 10–20% | **KASUS 1 — masuk akal** | 1–2 kalimat, hari bernama. Penonton menurunkan pertahanan. |
| 20–38% | **KASUS 2 — mustahil + konfirmasi** | Korban yang jelas masih sehat; narator melihat sendiri; lalu konfirmasi singkat (≤1 kalimat). |
| 38–50% | **TERSANGKA RASIONAL + NARATOR SALAH TEBAK** | Satu orang dicurigai; narator mengucapkan penjelasan rasional ("Kupikir…"). **Bukti twist ditanam di sini** (§2.4). Penolakan tersangka boleh dilebur ke twist. |
| 50–68% | **TWIST BENDA FISIK** | Satu shot benda, satu kalimat penegasan. Semua penjelasan manusia mati sekaligus. |
| 68–78% | **MALAM TERAKHIR — KEHENINGAN** | Narator terbangun oleh hening yang salah (suara kecil rumah berhenti). Keheningan adalah jumpscare pendahuluan. |
| 78–85% | **PEMICU TERAKHIR + NAMA TERDEKAT** | Formula berbunyi lagi; ancaman menyebut orang terdekat narator. Satu eskalasi tunggal (mis. satu bisikan). |
| 85–94% | **CEK NAPAS** | Narator memeriksa orangnya: masih hidup. Frasa 2–4 kata. |
| 94–100% | **POTONG DI TENGAH RITUAL** | Ritual belum selesai; potong keras di kata terakhir (§2.5). Tanpa resolusi, asal-usul, moral, CTA. |

Dibuang dari v1 pada mode Shorts: kasus ke-3 terpisah, montase teror kolektif, aksi kolektif warga. Boleh dipindah ke mode panjang, versi 90 dtk, atau episode lain.

### 2.3 Aturan hook (revisi 4)

- Jendela swipe-away sekitar 2 dtk. Frame 1 sudah harus berisi wajah takut narator + prop pemicu + **jam analog 03:00 di foreground** + **gerak** (jarum dial bergerak, lampu berkedip, kamera push-in).
- **Paradoks atau stakes pribadi** lebih kuat daripada pernyataan aturan. Contoh pola (bukan kalimat siap pakai): benda yang tak mungkin berbunyi berbunyi + menyebut orang yang disayang narator.
- Kalimat hook diulang di pill caption yang lebih besar selama 2–3 dtk pertama (§4.5).
- Tanpa logo/animasi pembuka. Watermark channel tetap kecil.
- Hook selalu diuji A/B (§6.2).

### 2.4 Tanam bukti twist (revisi 6)

Bukti fisik twist harus muncul **sebelum** twist, dalam salah satu bentuk: disebut dalam satu kalimat, terlihat sebagai prop di shot sebelumnya, atau keduanya. Audit: penonton harus bisa "menebak" twist bersama narator, bukan terkejut oleh informasi baru.

### 2.5 Loop dan ending (revisi 5)

- Potong keras **di kata terakhir**. Ekor hitam **≤0,3 dtk** atau tidak ada (watermark tetap tampil).
- Hapus aturan v1 "narasi berakhir ≤3 dtk sebelum video habis" dan "ekor hitam 2–3 dtk tanpa suara". Itu membuang 4–5 dtk di akhir dan merugikan replay.
- **Rancang agar akhir menyambung ke awal.** Frame terakhir = close-up ekstrem wajah narator dengan framing sama seperti frame 1. Opsi: akhiri dengan SFX formula yang terpotong ("klik") sehingga loop terasa tanpa jeda.
- Replay yang menaikkan retensi di atas 100% adalah target, bukan kebetulan.

### 2.6 Peta beat — Mode Panjang (120–150 dtk, ±250 kata)

Struktur v1 dipertahankan, tetapi **contoh kalimat referensi dihapus** (revisi 7): semua contoh di bawah adalah deskripsi fungsi, bukan teks siap pakai.

| Posisi | Beat | Aturan |
|---|---|---|
| 0–6 dtk | COLD OPEN | Dua kalimat pendek menyatakan seluruh anomali. Frame 1 = wajah takut + prop pemicu. |
| ±5% | Suara pemicu diputar utuh | Formula ritual identik tiap pengulangan. |
| ±8% | PIVOT FLASHBACK | Penanda waktu lisan; cerita kronologis, tiap babak bernama hari. |
| Babak 1 | KASUS MASUK AKAL | Kejadian pertama bisa dijelaskan wajar. |
| Babak 2 | KASUS MUSTAHIL | Kejadian yang sama menimpa orang yang jelas masih sehat; narator melihatnya sendiri. |
| Setelah babak 2 | TERSANGKA RASIONAL | Orang yang paling masuk akal dituduh lalu terbukti bukan pelakunya. |
| ±35% | KONFIRMASI 1 | Anomali "menjadi nyata". |
| ±40% | PINTU KELUAR DITUTUP NARATOR | Narator mengucapkan penjelasan rasional terakhir. |
| ±45% | KASUS TERBURUK + KONFIRMASI 2 | Korban termuda/tersehat/terdekat; konfirmasi singkat dan visual. |
| 50–60% | MONTASE TEROR KOLEKTIF | 3–4 perilaku konkret satu kampung, bukan narasi abstrak. |
| ±62% | AKSI KOLEKTIF | Warga menuntut sumbernya dimatikan/dibongkar. |
| ±68% | TWIST BENDA FISIK | Satu shot benda, satu kalimat penegasan. |
| ±75% | MALAM TERAKHIR — KEHENINGAN | Terbangun oleh hening yang salah. |
| ±82% | PEMICU TERAKHIR + NAMA TERDEKAT | Ritual menyebut orang terdekat narator. |
| ±90% | CEK NAPAS | Frasa 2–4 kata. |
| Akhir | POTONG DI TENGAH RITUAL | Ritual belum selesai; hitam. Terapkan §2.5. |

### 2.7 Varian struktur (revisi 9)

Agar episode tidak seragam (risiko template, §1.8):

- **Varian A — Buku besar ritual** (kasus per hari; yang dipakai EP01/EP02).
- **Varian B — Hitung mundur satu malam:** satu malam real-time, tiga kali pemicu, jam analog bergerak.
- **Varian C — Pemicu adalah narator:** bukti-bukti kecil menunjukkan narator tanpa sadar yang menyalakan.

Aturan rotasi: dari 5 episode terakhir **maksimal 2 memakai varian A**; dua episode berturut-turut tidak boleh memakai varian **dan** jenis pemicu yang sama.

### 2.8 Dilarang

Menjelaskan asal-usul fenomena; hantu/jumpscare visual sebagai pengganti eskalasi; narator yang tahu lebih dari penonton; ending yang menenangkan; **menyalin kalimat, urutan hari, atau detail khas referensi (§8)**.

## 3. Standar naskah (PEDOMAN)

**Anggaran kata** pada laju referensi ±1,9 kata/detik (sudah termasuk jeda):

| Durasi | Kata |
|---|---|
| 45 dtk | ≈85 |
| 60 dtk | ≈110 (rentang 105–120) |
| 75 dtk | ≈135 |
| 140 dtk (mode panjang) | 240–270 |

- Kalimat: Shorts **1–8 kata, rata-rata 3–5**; mode panjang 2–11 kata, rata-rata ±5,5. Satu gagasan per kalimat; makin ke akhir makin pendek.
- Jeda antar-kalimat 0,3–1,0 dtk dipertahankan (alat horor); kompresi jeda hanya bila anggaran kata terlewat.
- POV orang pertama ("aku", "kami") konsisten; **hari bernama** secara lisan; formula bunyi milik sendiri, **identik** tiap pengulangan.
- Hitung kata dengan skrip, bukan perkiraan; catat deviasi posisi beat apa adanya.
- Naskah ditulis **untuk telinga**: tulis seperti diucapkan, bukan dibaca.

## 4. Standar visual

### 4.1 Gaya (GERBANG KERAS pada kunci karakter)

- **Claymation AI penuh:** tekstur tanah liat kasar (sidik jari, permukaan matte), karakter kepala besar dengan mata bulat ekspresif, set miniatur Indonesia yang bisa dikenali dalam 1 detik.
- **Satu prop hero berulang** muncul di semua beat kunci termasuk twist dan ending; **satu motif angka/waktu (jam analog 03:00)** muncul minimal dua kali sebagai prop foreground.
- **Grading dua dunia:** siang hangat cerah vs malam biru pekat + satu cahaya praktis kuning. Semua beat teror kembali ke palet malam yang sama.
- **Hindari LED digital** (digit flicker antar-frame). Pakai jam analog atau angka "03:00" tercetak statis di muka jam.
- **Satu-satunya visual mustahil:** percikan listrik kecil di prop pemicu. Tidak ada figur hantu.
- **Kunci karakter & prop (GERBANG KERAS):** character sheet dan prop sheet terkunci, deskripsi **verbatim** di setiap generate. Kunci wajah, **rambut** (sanggul ↔ terurai), pakaian, dan simbol prop. Generate **keyframe dulu**, QC identitas di semua keyframe, baru animasikan dari keyframe terkunci. Label "Ai" di referensi adalah artefak generator, jangan ditiru.

### 4.2 Shot dan kamera (revisi 13)

- **Mode Shorts: 14–16 shot per 60 dtk**, tiap shot 2–5,5 dtk (rata-rata ±3,5–4 dtk). Mode panjang: ±27 shot per 140 dtk, 3–9 dtk.
- **Gerak dalam 1 detik pertama setiap shot** (push-in, kedip cahaya, uap, gerak tangan, kedip mata). Tanpa gambar statis tanpa gerak.
- Satu beat dibangun dari **1–2 shot (Shorts)** atau 2–3 shot (panjang): wide → detail prop → reaksi.
- Cold open = satu shot ≤4,5 dtk. Semua cut keras; tanpa fade; kamera statis atau dolly sangat pelan; tanpa handheld; tanpa montase cepat.
- Frame 1: wajah takut + jam analog 03:00 foreground + prop pemicu. Frame terakhir: close-up ekstrem wajah yang sama (framing = frame 1, §2.5).

### 4.3 Gaya gerak "patah" claymation (revisi 14)

Dua pilihan, pilih sadar dan catat di audit:

- **Gaya A — halus:** 30 fps (60 fps hanya bila ada push-in sangat lambat yang terlihat patah).
- **Gaya B — patah (default uji):** retime ke ±12 fps (animate on twos), tambah sedikit "boil" tekstur tanah liat, ekspor 30 fps dengan frame diduplikasi. Efeknya: menyerupai stop-motion asli dan **menyamarkan flicker/drift generate AI**. Ini saran dari praktik umum; uji pada satu episode sebelum jadi standar.

Produksi: 1080×1920. Dengan Gaya B, 60 fps tidak diperlukan.

### 4.4 Watermark

Logo channel di pojok, tampil di seluruh durasi. **Posisikan di luar area yang biasa tertutup UI Shorts/Reels** (ikon atas, tombol kanan, judul bawah). Posisi pasti harus diverifikasi di preview UI sebelum menetapkan standar. Hindari kanan atas bila preview menunjukkan bentrok.

### 4.5 Caption (revisi 15)

- Frasa 2–5 kata dalam pill hitam membulat. **Pill menampilkan seluruh frasa sekaligus; kata yang sedang diucapkan putih terang, kata berikutnya abu-abu redup** (karaoke maju per kata). Pill berganti di batas frasa, bukan batas kalimat. Bukan kuning, bukan pop 1 kata. Ejaan informal dipertahankan.
- **Pill hook diperbesar** selama 2–3 dtk pertama (mengulang hook untuk penonton tanpa suara).
- **Zona aman:** jauhkan pill dari area bawah yang tertutup judul/tombol dan area atas yang tertutup ikon. Estimasi awal: pill di sekitar 60–70% tinggi frame; **verifikasi di preview Shorts dan Reels** (angka ini belum diukur).
- **Satu aksen warna** hanya untuk satu kata kunci (mis. nama target di klimaks) sebagai pengecualian yang disengaja.
- Pill tidak menutup wajah atau prop kunci; audit caption = 0 overlap.

## 5. Standar audio

### 5.1 Suara narator (revisi 16)

**Prinsip:** jangan mengejar suara "menyeramkan". Kejar suara **lelah, tertahan, dekat mikrofon** — orang biasa yang menahan panik.

- Tulis untuk telinga; pecah naskah menjadi **potongan per beat**, generate tiap potongan dengan arahan sendiri (tenang saat flashback, makin ketat menjelang akhir, nyaris tanpa vokal saat cek napas).
- Prompt gaya dasar (sesuaikan dengan mesin TTS; bila ada tag emosi/bisik, pakai): *suara pria dewasa yang lelah, bicara pelan dan sangat dekat ke mikrofon, menahan takut agar tidak membangunkan orang di sebelahnya; tanpa dramatisasi; kalimat pendek dengan jeda.*
- Jeda 0,3–1,0 dtk diatur **manual di editor**, bukan diserahkan ke mesin. Tambahkan napas/telan ludah halus sebelum beat teror.
- Bisikan target ("nama") memakai **suara kedua** yang berbeda dari narator: datar, serak, dekat, seperti siaran yang kehilangan sinyal.
- Opsi: rekam narasi sendiri (60 dtk mudah direkam) dan bandingkan retensi dengan TTS.
- Kata informal dieja sesuai pengucapan agar TTS tidak kaku.

### 5.2 Sound design (revisi 17)

- **Lapisan:** room tone, jam dinding berdetak, kipas pelan, anjing jauh. Detail kecil terdengar karena lantainya sunyi.
- **Formula bunyi** = satu file SFX yang dipakai ulang, identik tiap kemunculan.
- **Keheningan** (beat malam terakhir): turunkan semua lapisan hampir ke nol, lalu bunyi formula masuk.
- Narator dibuat **kering**; suara pemicu **basah** (reverb ruang kecil, band-pass sempit, sedikit gemerisik).
- Drone sub-bass sangat halus (≤ −30 dB relatif) untuk pendengar headphone; tidak mengganggu di speaker ponsel.
- Lagu di dalam cerita: orisinal/berlisensi (§1.7), diproses lewat filter radio/pemicu.
- **Tanpa lonjakan volume mendadak** (menjaga pendengar malam dan kebijakan platform).

### 5.3 Loudness (revisi 18)

Angka **−18 sampai −19 LUFS** dari v1 dicabut sebagai gerbang. Hipotesis (belum diverifikasi): platform umumnya hanya menurunkan audio yang lebih keras dan tidak menaikkan yang pelan, sehingga master pelan terdengar lebih kecil di feed dan bisikan hilang di speaker ponsel.

- **Uji A/B** pada dua upload serupa: Varian P (−16 s.d. −14 LUFS terintegrasi, TP ≤ −1,5 dBTP) vs Varian Q (−18/−19 LUFS, TP ≈ −3).
- **Wajib uji di speaker ponsel** sebelum upload: bisikan, jam berdetak, dan keheningan harus tetap terbaca.
- Ruang hening tidak diisi musik terus-menerus.

## 6. Distribusi dan metrik (revisi 19–22)

### 6.1 Paket upload

- **Jadwal tetap:** satu jam posting konsisten setiap hari/minggu (kompetitor harian memakai jam tetap).
- **Judul:** spesifik dan menyebut bahaya/anomali (mis. benda + akibat), bukan "Cerita Horor Seram". Jangan menjual "kisah nyata".
- **Deskripsi:** "Fiksi horor orisinal. Visual dibuat dengan AI." + 1–2 kalimat teka-teki tanpa spoiler.
- **Hashtag:** 1–2 saja (#shorts, #horor).
- **Cover/frame awal:** frame 1 sudah memuat hook visual.

### 6.2 Uji hook A/B (revisi 20)

Unggah cerita yang sama dengan dua kalimat pembuka berbeda (atau dua frame 1). Bandingkan "Viewed vs Swiped Away" dan retensi detik ke-3. Replikasi pemenang selama 10 video, lalu uji lagi.

### 6.3 KPI (revisi 21)

Cek 24 jam pertama:

- **Viewed vs Swiped Away ≥ 70%** (di bawah 60% distribusi cenderung runtuh).
- **Retensi detik ke-3 ≥ 75%.**
- **Persentase ditonton rata-rata (APV)** — sumber praktik menargetkan di atas 90% untuk Shorts pendek; untuk 60 dtk patokan awal ≥ 70% lalu dikalibrasi.
- **Replay** (retensi >100% di detik 1) sebagai tanda loop berhasil.
- Catat di `~/workspace/audits/` dan LESSONS.md.

### 6.4 Komentar sematan, serial, nama (revisi 22)

- **Komentar sematan** berupa satu pertanyaan pemicu teori (di luar video; CTA di dalam video tetap dilarang).
- **Serial:** akhiri tiap episode terbuka dan gunakan "Part 2" sebagai pola, dengan petunjuk di komentar sematan. Komunitas "perang teori" di komentar adalah bagian dari cerita.
- **Nama channel:** tidak memakai "jam tiga pagi" (§1.9). Keputusan nama dicatat di LESSONS.md.

## 7. Pipeline agen (revisi 23)

1. **Ide** lolos §1 → paket cerita: ritual pemicu + formula bunyi, daftar kasus per hari dengan variabel memburuk, **benda bukti + cara penanamannya**, target terakhir, **mode (§2.1) dan varian struktur (§2.7)**.
2. **Naskah** ke standar §3 → **audit pra-generasi**: kasus 1 masuk akal, hook ≤2 dtk pada kalimat pertama, tersangka rasional, bukti twist ditanam, twist berbentuk benda, malam terakhir, potong di ritual belum selesai, loop (§2.5).
3. **AUDIT KEMIRIPAN (wajib, §8)** pada naskah baru **dan** semua episode sebelumnya (EP01, EP02 v1, dst.). Gagal = tulis ulang. Simpan hasilnya.
4. **Character sheet + prop sheet** dikunci → generate keyframe → QC identitas (wajah, rambut, simbol) → animasikan (§4.3).
5. **VO**: generate per beat (§5.1) → ASR-check (gate ASR vs naskah) → rakit → caption karaoke → grading dua dunia → sound design (§5.2) → master (§5.3).
6. **QC pra-upload:** tonton penuh; cek frame 1, close-up akhir, hook ≤2 dtk, loop; cek tidak ada penjelasan/resolusi menyelinap; audit caption = 0 overlap; **uji di speaker ponsel dan preview UI Shorts/Reels** (zona aman). Simpan audit bertanggal di `~/workspace/audits/`.
7. **Upload & ukur:** paket §6.1 → jadwal tetap → KPI 24 jam (§6.3) → catat pelajaran di LESSONS.md.

## 8. Batas keras orisinalitas dan audit kemiripan (revisi 7, 8; GERBANG KERAS)

**Rumus struktur boleh dipakai; kalimat dan detail khas tidak.** Yang boleh: pola beat (cold open, eskalasi per hari bernama, twist benda fisik, ancaman mendekat, ending terputus). Yang dilarang:

- Menyalin kalimat dari naskah referensi, termasuk versi sedikit diubah (parafrase satu-dua kata tetap salinan).
- **Urutan hari yang sama dengan referensi** (Senin–Rabu–Kamis–Sabtu–Minggu–Senin) dan detail khas lain: tersangka yang bersumpah, korban muda sehat penjual keliling, "sudah seminggu" sebagai jarak waktu twist, gulungan berdebu, jangkrik berhenti, dada naik-turun masih hangat, warga mengungsi/tidur pakai headset.
- Menyalin cerita, karakter, nama, atau naskah referensi.
- Mengutip kalimat referensi di dalam SKILL.md sebagai contoh pakai; contoh pada skill harus berupa deskripsi fungsi. (Satu-satunya pengecualian: kutipan temuan audit di §8.2, yang memang mencatat kalimat bermasalah agar bisa dibuang.)

### 8.1 Prosedur audit (wajib sebelum generate, untuk SETIAP episode)

1. Siapkan file naskah narasi saja (satu kalimat/baris, tanpa penomoran/markdown).
2. Jalankan skrip di bawah terhadap `TEARDOWN.md` (dan SKILL.md/teks referensi lain bila ada).
3. **Lulus bila:** n-gram 4 kata identik = **0** dan kalimat identik (≥3 kata) = **0**. Trigram identik ditinjau manual (frasa umum seperti "tidak ada yang" boleh; frasa khas referensi tidak).
4. Audit struktural manual: urutan hari berbeda, tersangka bukan "bersumpah", twist bukan kabel/gulungan/seminggu, montase tidak meniru perilaku yang sama.
5. Simpan hasil di `~/workspace/audits/` bertanggal.

```python
#!/usr/bin/env python3
"""Audit kemiripan naskah vs referensi.
Pakai: python3 audit_kemiripan.py NASKAH.txt REF1.md [REF2.md ...]
NASKAH.txt = narasi saja, satu kalimat/baris.
Exit 1 bila ada 4-gram identik atau kalimat identik (>=3 kata).
Trigram hanya dilaporkan untuk ditinjau manual."""
import re, sys

def toks(t):
    return re.findall(r"[a-z']+", t.lower().replace('-', ' '))

def sents(t):
    return [s.strip() for s in re.split(r'(?<=[.!?…])\s+|\n', t) if len(toks(s)) >= 3]

naskah = open(sys.argv[1], encoding='utf-8').read()
ref = ' '.join(open(p, encoding='utf-8').read() for p in sys.argv[2:])
rt, nt = toks(ref), toks(naskah)
fail = False
for n in (3, 4):
    rg = {tuple(rt[i:i+n]) for i in range(len(rt) - n + 1)}
    hits = sorted({' '.join(nt[i:i+n]) for i in range(len(nt) - n + 1) if tuple(nt[i:i+n]) in rg})
    label = 'TINJAU MANUAL' if n == 3 else 'GATE'
    print(f'{n}-gram identik [{label}]: {len(hits)}')
    for h in hits:
        print('  -', h)
    if n == 4 and hits:
        fail = True
rs = {' '.join(toks(s)) for s in sents(ref)}
dup = [s for s in sents(naskah) if ' '.join(toks(s)) in rs]
print(f'kalimat identik (>=3 kata) [GATE]: {len(dup)}')
for s in dup:
    print('  -', s)
sys.exit(1 if (fail or dup) else 0)
```

### 8.2 Status audit episode (30 Nov 2026) — WAJIB DITINDAKLANJUTI

| Episode | Status | Temuan | Tindakan |
|---|---|---|---|
| **EP01 "Tiga Ketukan"** | **GAGAL — wajib tulis ulang** | Dilaporkan pengguna mengandung kalimat referensi persis: "Sampai minggu kemarin", "Kami pikir ada yang iseng jahat", "Tapi masih bisa dibilang kebetulan", "Jangkrik pun diam", "Dadanya naik-turun". Belum diaudit otomatis (file EP01 tidak tersedia di sesi ini). | Tulis ulang seluruh naskah (bukan hanya kalimat itu), jalankan §8.1, baru generate. Bila sudah terunggah: tinjau ulang dan pertimbangkan mengganti. |
| **EP02 v1 "Lagu Jam Tiga Pagi" (naskah 54 kalimat)** | **GAGAL — diganti** | Audit skrip: 47 trigram dan 32 4-gram identik dengan referensi; 2 kalimat identik ("Sampai minggu kemarin.", "Tapi masih bisa dibilang kebetulan."). Urutan hari, tersangka bersumpah, montase headset/mengungsi, "sudah seminggu", jangkrik diam, dada naik-turun juga sama. | Jangan generate/unggah v1. Gunakan EP02 v2 (60 detik). |
| **EP02 v2 (60 detik)** | **LULUS** | 0 trigram, 0 4-gram, 0 kalimat identik terhadap TEARDOWN.md + SKILL v1. | Boleh masuk produksi setelah QC §7. |

Catatan: EP02 v1 dan EP01 menyatakan frasa itu sebagai "pola beat yang dikutip skill". Itu tidak benar secara aturan: yang ditiru adalah kalimat, bukan pola. v2 menutup celah itu (§2.6, §8).

## 9. Changelog v1 → v2 (23 revisi)

| # | Revisi | Diterapkan di |
|---|---|---|
| 1 | Mode ganda Shorts (default) / Panjang + peta beat 60 dtk | §2.1, §2.2, §2.6 |
| 2 | Tabel anggaran kata per durasi | §3 |
| 3 | "Gate" → "pedoman"; tandai n=1 tanpa data kinerja | §0, §3 |
| 4 | Aturan hook: kalimat pertama ≤2 dtk, gerak detik 0–1, paradoks/stakes | §2.2, §2.3 |
| 5 | Loop: potong di kata terakhir, ekor ≤0,3 dtk, akhir menyambung awal | §2.5, §4.2 |
| 6 | Tanam bukti twist sebelum twist | §1.3, §2.4 |
| 7 | Pisahkan pola dari kalimat; hapus kutipan verbatim referensi | §2.6, §8 |
| 8 | Larangan eksplisit + audit kemiripan wajib (termasuk EP01) | §8, §8.1, §8.2, §7.3 |
| 9 | Varian struktur + aturan rotasi | §2.7 |
| 10 | Gerbang sensitivitas keagamaan | §1.6 |
| 11 | Gerbang hak cipta audio | §1.7, §5.2 |
| 12 | Kebijakan platform (fiksi, label, risiko template) | §1.8 |
| 13 | 14–16 shot/60 dtk, gerak ≤1 dtk, 2 shot/beat | §4.2 |
| 14 | Gaya patah claymation ±12 fps, ekspor 30 fps | §4.3 |
| 15 | Caption: pill hook besar, zona aman, satu aksen, watermark | §4.4, §4.5 |
| 16 | Spesifikasi suara narator + arahan per beat | §5.1 |
| 17 | Sound design (lapisan, keheningan, kering/basah) | §5.2 |
| 18 | Loudness: uji A/B, uji speaker ponsel | §5.3 |
| 19 | Jadwal tetap, judul spesifik, deskripsi fiksi, hashtag | §6.1 |
| 20 | Uji hook A/B | §6.2 |
| 21 | KPI VVSA, retensi detik 3, APV, replay | §6.3 |
| 22 | Komentar sematan, strategi Part 2, nama channel | §1.9, §6.4 |
| 23 | Pipeline: audit kemiripan, uji speaker, audit KPI | §7 |

## 10. Dasar riset (30 Nov 2026) dan batasannya

- Kinerja video referensi (view/retensi) **tidak tercatat**; semua angka dari referensi bersifat deskriptif.
- Riset tidak menemukan data view/retensi terverifikasi untuk kreator horor claymation Shorts di Indonesia; peta kompetitor di bawah hanya yang bisa dilihat publik (channel harian horor AI, horor-komedi AI, animasi horor long-form, halaman Jam 3 Pagi di Facebook dengan serial dan "perang teori" komentar).
- Sumber praktik Shorts 2026 sebagian besar blog SEO/vendor: arahnya konsisten (hook ≤2–3 dtk, VVSA ≥70%, narasi lebih baik di bawah ±55 dtk, loop menaikkan retensi), angka pastinya bukan hukum.
- Rujukan: toptal.com/creator/post/youtube-shorts-length · aibrify.com/blog/youtube-shorts-retention-curve-playbook · blitzcutai.com/blog/best-youtube-shorts-hooks-2026 · virvid.ai/blog/first-3-seconds-hook-faceless-shorts-2026 · techcrunch.com/2026/07/20/youtube-clarifies-policies-around-ai-slop-and-upsetting-videos/ · tubefilter.com/2026/07/13/youtube-inauthentic-content-monetization-policy-update/ · vidiq.com/blog/post/youtube-ai-monetization · youtube.com/@hororai_id/shorts · facebook.com/jam3pagihorror.
