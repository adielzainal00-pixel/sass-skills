# SOP Produksi: dari intake hingga iklan PAUSED

Aliran kerja untuk agensi, freelancer, pemilik bisnes atau pelajar yang menghasilkan iklan video Meta. Setiap pintu (🔒) mesti lulus sebelum langkah seterusnya. Tujuan pintu: elak membazir masa render dan bajet iklan pada benda yang client belum setuju.

## Ringkasan aliran

| # | Langkah | Siapa | Hasil | Pintu |
|---|---|---|---|---|
| 1 | Intake | Client + anda | Borang intake lengkap | 🔒 semua [WAJIB] berjawab |
| 2 | Research + 10 angle | Claude | Output 1-2 | 🔒 client pilih 3 angle |
| 3 | Skrip | Claude | Output 3 (+ versi baca) | 🔒 skrip diluluskan |
| 4 | Storyboard | Claude | Output 4-7 | 🔒 storyboard diluluskan, belum render |
| 5 | Rakam / jana aset | Client, talent atau AI | footage, imej, suara | 🔒 semakan rakaman |
| 6 | Edit DRAF | Editor | HQ + versi telefon < 20 MB | 🔒 semakan kualiti LULUS |
| 7 | Semakan client | Client | komen → baiki → ulang | 🔒 "ok" bertulis |
| 8 | Ad copy + pelan ujian | Claude | Output 8-10 | |
| 9 | Bina iklan PAUSED | Anda / pemilik akaun | draf iklan + pratonton | 🔒 client luluskan pratonton + bajet |
| 10 | Aktif + pantau | Pemilik akaun | semakan hari 3 + 7 | |

## Langkah terperinci

### 1. Intake
- Hantar `borang-intake.md` kepada client. Bukti (5.1, 5.2) dan larangan dakwaan (6.1) paling penting.
- Testimoni tanpa izin bertulis = tidak diguna. Angka tanpa sumber = tidak diguna.
- Jangan minta kata laluan, OTP atau nombor kad. Akses Meta hanya melalui partner dalam Meta Business.

### 2. Research + angle
- Claude semak intake, tanya apa yang kurang dalam satu mesej, kemudian hasilkan Output 1 dan 2.
- Client pilih 3 angle untuk diuji.

### 3. Skrip
- Jadual `# | Bahagian | Masa | Cakap | Teks skrin`, satu baris satu nafas (≤ 12 perkataan).
- Hook: tulis 6-9 calon dari jenis berbeza, skor dengan rubrik hook dalam SKILL.md, ambil yang tertinggi yang pembukanya tidak mengulang iklan lepas.
- Talking head: beri versi baca bernombor kepada talent.
- Teks pelanggan: saya/anda. Elak tanda tulisan AI: "bukan X, tapi Y", em dash, senarai tiga yang dipaksa, pembuka kosong.

### 4. Storyboard dulu, bukan video
- Hasil: jadual storyboard (Output 4) + visual bible + prompt pack + edit brief.
- Jika anda render sendiri: buat still sebenar setiap scene dalam satu lembaran (3 scene setiap halaman) dan hantar kepada client bersama pratonton muzik.
- **Jangan render video penuh sebelum storyboard diluluskan.** Komen dibaiki pada still dahulu. Render semula video jauh lebih mahal daripada ubah satu still.
- Jika client beri iklan rujukan: DRAF 1 ikut susunan dan gerakan rujukan scene demi scene, dinaik taraf, bukan gaya lain.

### 5. Rakam atau jana aset
- **Talking head:** pandang kamera, satu baris satu take, ulang baris yang silap. Dengar semula audio sebelum talent balik; audio rosak = rakam semula sekarang, bukan masa edit.
- **AI image/video:** jana imej rujukan watak dulu, kemudian image-to-video dari imej itu. Salin ayat visual bible yang sama ke setiap prompt.
- **Produk fizikal:** guna gambar/video produk SEBENAR. AI boleh ubah label dan bentuk, dan itu jadi dakwaan palsu.
- Watak AI realistik tidak boleh didakwa pelanggan sebenar atau memberi testimoni.
- Muzik: bebas royalti untuk iklan berbayar (contoh: Mixkit, YouTube Audio Library, Pixabay Music, Uppbeat free, Incompetech). Catat tajuk, artis, URL dan lesen. Tiada audio trending.

### 6. Edit DRAF
- Potong: buang senyap, nafas, take silap; ambil take bersih terakhir. Bahagian talent jeling skrip dipotong, bukan ditutup dengan grafik. Perkataan terakhir tidak terpotong.
- Warna kulit semula jadi: jangan angkat gamma (gambar jadi kabur), jangan sharpen muka.
- Subtitle bawah dagu, tidak tutup mulut, tiada kotak hitam. Zon selamat 1080x1920: y 230-1440, 230 px kanan kosong.
- Muzik berubah ikut bahagian; setiap animasi ada SFX; audio akhir **-14 LUFS**, true peak bawah -1 dBFS.
- Eksport HQ 1080x1920 30 fps + **versi telefon bawah 20 MB** (fail besar kadang-kadang gagal disimpan di telefon dan jadi fail kosong). Semak saiz fail sebelum hantar.
- Jalankan `semakan-kualiti.md`. Namakan satu perkara yang lebih baik daripada iklan lepas.
- Panggil ia DRAF N, bukan "siap" atau "final", sehingga client kata ok.

### 7. Semakan client
- Hantar DRAF (2-3 pilihan muzik jika berkaitan). Komen dibaiki, kemudian hantar semula.
- Simpan setiap komen umum client sebagai peraturan untuk projek seterusnya.
- Hanya "ok" bertulis menutup langkah ini.

### 8. Ad copy + pelan ujian
- Output 8-10. Primary text: 125 aksara pertama ada hook/tawaran. Headline ≤ 40 aksara.
- Iklan WhatsApp: guna butang Send WhatsApp message; jangan letak pautan wa.me dalam teks.

### 9. Bina iklan (PAUSED)
- Tunjuk ringkasan pelan kepada client dulu: akaun iklan, Page, nombor WhatsApp, bajet, lokasi, umur, kreatif, teks, anggaran belanja 7 hari. Tunggu "ok".
- Semua kempen, ad set dan iklan dicipta **PAUSED**. Diaktifkan hanya bila pemilik akaun meminta dengan jelas.
- Guna akaun iklan client untuk kempen client.

### 10. Aktif dan pantau
- Pemilik akaun aktifkan selepas luluskan pratonton dan bajet.
- Fasa pembelajaran: elak ubah besar 3-7 hari pertama; naik bajet ≤ 20% setiap kali.
- Semak kos setiap hasil pada hari ke-3 dan ke-7. Lebih 2× sasaran selepas cukup data = tukar kreatif dahulu (hook baru), kekalkan iklan lama.
- Benchmark rujukan (data SASS ONE, 90 hari, 10 akaun, 9 industri, bukan janji): purata RM7.60 setiap perbualan WhatsApp; kempen mesej RM6.93-12.66; boost post teks RM80.83. Ganti dengan data akaun anda sendiri bila ada.

## Alat AI dan harga (disemak di laman rasmi, 8 Dis 2026)

Utamakan percuma. Harga berubah: semak semula laman rasmi sebelum guna, dan semak terma komersial pelan percuma sebelum guna dalam iklan berbayar.

| Kegunaan | Alat | Pelan percuma | Pelan berbayar termurah | Nota |
|---|---|---|---|---|
| Edit video | CapCut | Ya | Pro MYR 48.90/bulan atau MYR 314.90/tahun | Semak had watermark/resolusi percuma sendiri |
| Reka + edit ringkas | Canva | Ya | Pro US$144/tahun seorang | Semak sama ada editor video ada dalam Free |
| Animasi kod | Remotion | Percuma untuk individu dan syarikat ≤ 3 orang | Creators US$25/bulan seorang | Untuk yang biasa dengan kod |
| Imej AI | Ideogram | Ya, imej percuma jadi awam | Plus US$16/bulan (tahunan) atau US$20/bulan | Semak terma komersial |
| Video AI | Runway | Ya, 125 kredit sekali sahaja | Standard US$12/bulan (tahunan) | Bukan kredit bulanan |
| Video AI | Google AI (Flow/Gemini) | Tiada video dalam Free | AI Plus MYR 23.99/bulan; AI Pro MYR 97.99/bulan | Model video per pelan tidak jelas |
| Video AI | Pika | Ya, tetapi **tiada lesen komersial** | Starter US$8/bulan (tahunan) atau US$10 | Jangan guna pelan percuma untuk iklan |
| Suara AI (VO) | ElevenLabs | Ya, 10,000 kredit/bulan | Starter US$6/bulan | Lesen komersial disenarai pada Starter |
| Kreatif dalam Ads Manager | Meta Advantage+ creative | Nampaknya percuma kepada pengiklan | Tiada yuran berasingan ditemui | Semak dalam Ads Manager sendiri |
| Video/imej AI | Kling AI, Hailuo, Leonardo.ai, Meta AI | Tidak disahkan | Tidak disahkan | Semak laman rasmi sendiri |

**Set percuma yang disyorkan:** suara sebenar pemilik/talent (paling dipercayai dan percuma) + CapCut Free untuk edit + gambar/video produk sebenar + Ideogram Free untuk imej latar (semak terma) + Runway Free untuk 1-2 klip AI. Bila perlu suara AI untuk iklan berbayar: ElevenLabs Starter.
