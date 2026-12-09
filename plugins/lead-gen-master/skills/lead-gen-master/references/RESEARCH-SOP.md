# D. RESEARCH SOP

Tujuan: setiap penyelidik (manusia atau AI) cari prospek dengan cara yang sama, dan setiap fakta boleh disemak semula melalui URL.

## 1. Peta sumber (Malaysia)

Status akses disemak pada 8 Dis 2026 hanya untuk sumber yang ditanda ✔. Yang lain: semak akses dan harga semasa sebelum guna.

| Sumber | Guna untuk | Kos | Status semakan |
|---|---|---|---|
| Laman rasmi syarikat | Alamat, telefon, WhatsApp, e-mel, servis, pasukan, Pixel | Percuma | ✔ digunakan dalam sampel |
| Google Business Profile (business.google.com, Google Maps) | Alamat, telefon, status operasi, bilangan ulasan, status "Verified" | Percuma | ✔ digunakan dalam sampel |
| Meta Ad Library (facebook.com/ads/library atau connector Meta rasmi) | Isyarat: iklan aktif, tarikh mula, nama Page | Percuma (connector perlu akaun iklan aktif) | ✔ digunakan dalam sampel |
| Direktori niche (contoh WhatClinic, HokuCare, seekclinic.my) | Penemuan calon; alamat silang-semak | Percuma | ✔ dalam hasil carian; WhatClinic menolak akses automatik (403) |
| SSM e-Info (Suruhanjaya Syarikat Malaysia) | Nama berdaftar, no. pendaftaran, status syarikat, pengarah | **Berbayar** setiap carian. Tanya client dulu. | Tidak digunakan |
| No. pendaftaran SSM di kaki laman rasmi | Padankan nama dagang dengan syarikat berdaftar (percuma) | Percuma | ✔ (contoh: Rns Dental Sdn Bhd di gigichun.com) |
| Direktori MATRADE | Syarikat pengeksport (B2B pengilang/pengedar) | Semak | Belum disemak |
| Direktori FMM (Federation of Malaysian Manufacturers) | Pengilang ahli FMM | Sebahagian mungkin berbayar | Belum disemak |
| SME Corp Malaysia | Program dan senarai PKS | Semak | Belum disemak; tiada direktori awam lengkap disahkan |
| Persatuan industri (contoh persatuan doktor gigi, REHDA, MAHA) | Senarai ahli | Berbeza-beza | Belum disemak |
| Senarai fasiliti swasta KKM (hq.moh.gov.my/medicalprac) | Klinik berdaftar (kesihatan) | Percuma | Muncul dalam carian; fail belum dibuka |
| JobStreet / Hiredly / LinkedIn Jobs (paparan awam) | Isyarat: pengambilan pekerja | Percuma | Belum disemak |
| LinkedIn (paparan awam sahaja) | Saiz syarikat, jawatan awam | Percuma tanpa scraping | Tiada scraping, tiada automasi log masuk |
| Apollo, Clay, Explorium (vpai), Bright Data | Pengayaan data | **Berbayar**, perlu log masuk. Liputan PKS Malaysia belum disahkan. | Tidak dipasang/disahkan dalam audit |

## 2. Sumber ikut industri (permulaan)

| Industri | Mula di sini |
|---|---|
| Klinik (gigi, estetik, perubatan) | Google Maps "klinik pergigian <kawasan>", senarai KKM, direktori klinik, Meta Ad Library |
| Hartanah | REHDA, portal hartanah (paparan awam), Meta Ad Library |
| Pengilangan / B2B industri | MATRADE, FMM, laman rasmi, kawasan perindustrian (carian ikut nama taman perindustrian) |
| F&B / runcit | Google Maps, Page rasmi, GrabFood/Foodpanda (paparan awam) untuk isyarat cawangan |
| Pendidikan / latihan | Laman rasmi, HRD Corp training provider (semak), Meta Ad Library |
| Servis profesional | Badan profesional (contoh Majlis Peguam, MIA), laman rasmi |

## 3. Aliran kerja carian

1. **Query**: tulis 5-10 query, campur BM dan English, letak nama kawasan dan seksyen. Contoh: `klinik pergigian Shah Alam`, `dental clinic Seksyen 13 Shah Alam`, `klinik gigi Setia Alam`.
2. **Kumpul calon**: nama + URL tempat dijumpai. Jangan salin data dari ringkasan enjin carian sebagai fakta; ia hanya petunjuk.
3. **Buka sumber rasmi** setiap calon. Ini satu-satunya cara medan boleh jadi "Verified".
4. **Isyarat**: semak Meta Ad Library dengan nama klinik atau kata kunci kawasan; catat ID iklan, nama Page dan tarikh mula.
5. **Isi baris** dalam template CSV, dengan Research Date hari ini.

## 4. Langkah verifikasi (wajib untuk setiap baris)

| # | Semak | Lulus bila | Jika gagal |
|---|---|---|---|
| V1 | Syarikat wujud dan beroperasi | Laman/profil ada waktu operasi semasa, hak cipta tahun semasa, ulasan atau iklan terkini | Buang, catat "tutup / tidak dapat sahkan" |
| V2 | Nama | Nama dagang sama di laman rasmi dan sumber kedua | Tulis kedua-dua nama dalam Notes |
| V3 | Lokasi | Alamat dalam kawasan ICP, sama di 2 sumber | Unverified; jika luar kawasan, buang |
| V4 | Telefon / WhatsApp | Diambil dari laman rasmi atau Google Business; format +60 | Dua nombor berbeza = tulis kedua-dua, "Unverified: bercanggah" |
| V5 | E-mel | Dipaparkan syarikat sendiri (termasuk alamat Gmail yang syarikat terbitkan sebagai rasmi) | Jangan teka pola (contoh info@domain). Not Found. |
| V6 | Media sosial | Dipautkan dari laman rasmi, atau nama Page padan dengan jelas | Unverified jika tiada pautan dari sumber rasmi |
| V7 | Orang | Nama + jawatan diterbitkan syarikat | Not Found |
| V8 | Isyarat | Ada tarikh + URL + padan dengan entiti yang betul (bukan cawangan lain) | Separuh markah + Unverified |
| V9 | Pendua | Lulus peraturan dedupe (lihat Database Template) | Gabung baris |

## 5. Etika dan undang-undang
- Kumpul minimum, untuk tujuan B2B, mengikut PDPA 2010.
- Tiada scraping yang melanggar terma (LinkedIn, Facebook, Instagram, WhatsApp). Tiada log masuk automatik.
- Halaman yang menolak akses (403, captcha, "Just a moment") = catat "Tidak dapat akses", jangan cuba memintas.
- Tiada outreach dalam projek ini. Outreach ialah tanggungjawab client selepas serahan.
