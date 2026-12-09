# G. SAMPLE PROJECT: Klinik pergigian di Shah Alam (prospek untuk agensi iklan Meta)

Dijalankan sebenar pada **8 Dis 2026** dengan WebSearch, pembukaan halaman rasmi (HTTP fetch) dan Meta Ad Library (connector Meta rasmi, baca sahaja). Mod: **A (Full)**, skala kecil. Fail data: [`sample-leads.csv`](sample-leads.csv).

## 1. ICP (Fasa 1)
- **Industri:** klinik pergigian swasta.
- **Lokasi:** Shah Alam, poskod 40000-40470, termasuk Setia Alam, Bukit Jelutong dan Alam Impian.
- **Saiz:** klinik bebas atau rangkaian kecil (1-5 cawangan).
- **Keperluan (Hipotesis):** tempahan pesakit untuk rawatan bernilai tinggi (braces, implan, Invisalign).
- **Buying signals:** iklan Meta aktif, Meta Pixel dipasang, cawangan baru.
- **Decision maker:** pemilik, Principal Dentist atau CEO kumpulan.
- **Bukan ICP:** klinik kerajaan, klinik universiti, rangkaian nasional besar.

## 2. Strategi (Fasa 2)
Query yang dijalankan:
1. `klinik pergigian Shah Alam`
2. `dental clinic Shah Alam Seksyen 7 OR Seksyen 13 OR Setia Alam official website`
3. `best dental clinic in Shah Alam 2026`
4. `klinik gigi Shah Alam Seksyen 13 OR "Seksyen 7" OR "i-City" dental clinic website .my`
5. Carian nama khusus: Redha, Stellar Dental, Subang Orthodontic, Zahida, Dentalpro.

Kemudian Ad Library: kata kunci `klinik pergigian Shah Alam`, negara MY, iklan aktif (50 hasil daripada anggaran 110).

## 3. Discovery (Fasa 3)
22 calon ditemui. 8 lulus pengesahan. 14 tidak masuk database:

| Calon | Sebab tidak masuk |
|---|---|
| Stellar Dental Setia Alam | Tiada laman rasmi dijumpai; nombor hanya dari blog pihak ketiga |
| Subang Orthodontic & Dental Specialist Centre | Direktori sahaja; WhatClinic menolak akses automatik (403) |
| Zahida Dental, Azila Dental, Empire Dental, Klinik Pergigian T3, 1st Dental Clinic, Foo & Co Dental, Ooi and Khor | Direktori sahaja (WhatClinic 403); tidak dapat sahkan dari sumber rasmi dalam masa sampel |
| Dentalpro | Tiada cawangan Shah Alam dijumpai (cawangan KL sahaja) |
| Dental Station Shah Alam, Dental Republik Shah Alam, Dr Feeliz Sek 23, Budiman Dental | Ada iklan Meta aktif (isyarat kuat) tetapi laman rasmi belum dibuka. **Calon pusingan 2.** |

## 4. Hasil (Fasa 4-6)
**Sasaran: 10. Sebenar: 8.** Kurang 2 kerana direktori utama (WhatClinic) menolak akses automatik, dan calon tanpa sumber rasmi tidak dimasukkan.

| # | Gred | Skor | Klinik | Kawasan | Isyarat utama |
|---|---|---|---|---|---|
| 1 | A | 70 | Klinik Pergigian Aidentist | Seksyen 13 | Iklan Meta aktif sejak 24 Nov 2026 |
| 2 | B | 67 | Dental District (HQ) | Seksyen 13 | 5 cawangan sejak 2021 (tiada tarikh tepat) |
| 3 | B | 62 | Klinik Pergigian Alam Impian | Alam Impian | Tiada |
| 4 | B | 59 | Yes Dental Clinic | Setia Alam | Ulasan sebut iklan IG (Unverified) |
| 5 | B | 57 | Klinik Pergigian DLima | Seksyen 7 | Meta Pixel dipasang |
| 6 | B | 57 | U.N.I Dental | Seksyen 7 | Tiada (jurang: tiada domain sendiri) |
| 7 | B | 52 | Klinik Gigi Chun | Seksyen 7 | Tiada |
| 8 | C | 49 | Klinik Pergigian Redha Shah Alam | Seksyen 13 | Iklan Page Redha (cawangan belum disahkan) |

**Taburan gred:** A 1 · B 6 · C 1.

**Medan yang tidak lengkap:**
- **E-mel Not Found:** Yes Dental, Chun, Redha.
- **Telefon bercanggah:** Aidentist.
- **Laman rasmi Not Found:** Redha.

## 5. Sales intelligence (Fasa 7), gred A dan B teratas

**Aidentist (A, 70)**
- **Kenapa sekarang:** iklan Meta aktif sejak 24 Nov 2026, dengan teks "Almost 10,000 patients satisfied" ([Ad Library](https://www.facebook.com/ads/library/?id=1453807510226717)).
- **Hipotesis:** belanja iklan sudah berjalan. Persoalannya ialah berapa ramai yang klik akhirnya menempah.
- **Sudut pembuka:** audit percuma corong iklan ke WhatsApp.
- **Soalan discovery pertama:** "Daripada mesej yang masuk dari iklan bulan ini, berapa peratus jadi temujanji?"
- **Risiko:** mungkin sudah ada agensi. Telefon bercanggah di laman, jadi guna WhatsApp atau e-mel rasmi dulu.

**Dental District (B, 67)**
- **Kenapa sekarang:** rangkaian 5 cawangan, tetapi tiada Meta Pixel dikesan di laman utama.
- **Hipotesis:** iklan, jika ada, tidak dapat diukur hingga ke tempahan.
- **Sudut pembuka:** satu sistem ukur tempahan untuk semua cawangan.
- **Soalan:** "Cawangan mana yang paling sukar diisi slotnya?"

**Alam Impian (B, 62)**
- **Kenapa sekarang:** tiada isyarat bertarikh. Ini lead untuk nurture.
- **Hipotesis:** 2 cawangan dan 4 doktor, tetapi tiada Meta Pixel. Kapasiti mungkin lebih besar daripada permintaan.
- **Soalan:** "Hari mana dalam seminggu yang slot paling banyak kosong?"

## 6. Pengajaran dari sampel (sudah dimasukkan ke SOP)
1. Ringkasan enjin carian kadang-kadang tersilap, contohnya bilangan ulasan Redha: carian kata 723, profil sebenar kata 956. Ambil fakta dari halaman yang dibuka sendiri.
2. Satu laman boleh memaparkan dua nombor berbeza (Aidentist). Tulis kedua-duanya dan tanda bercanggah.
3. Nama Page dalam Ad Library tidak semestinya cawangan yang dikaji (Redha). Isyarat itu diberi separuh markah sehingga disahkan.
4. Direktori klinik popular menolak akses automatik. Laman rasmi dan Google Business lebih boleh dipercayai.
