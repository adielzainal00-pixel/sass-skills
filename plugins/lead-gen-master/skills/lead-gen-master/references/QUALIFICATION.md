# F. LEAD QUALIFICATION SYSTEM

Setiap lead diberi skor 0-100 daripada 5 dimensi. Setiap markah mesti boleh ditunjuk dengan URL. Skor ditulis dalam lajur `Grade Reason`.

## Pintu mati (semak dulu, sebelum skor)
Lead **tidak digred dan tidak masuk database** jika:
- tiada Source URL yang dibuka sendiri;
- syarikat tutup atau tidak dapat disahkan beroperasi;
- di luar kawasan ICP, atau dalam senarai "Bukan ICP" / pelanggan sedia ada / pesaing client.

## Rubrik skor (100)

### 1. Fit ICP (0-30)
| Kriteria | Markah |
|---|---|
| Industri + lokasi tepat dalam ICP | 15 (kawasan sempadan: 10) |
| Tawar servis/produk bernilai tinggi yang client boleh bantu jual (disebut di laman rasmi) | 10 |
| Saiz cukup: ≥2 cawangan, atau ≥3 staf utama (contoh doktor), atau ≥300 ulasan Google | 5 |

### 2. Isyarat beli (0-25, had 25)
| Isyarat (mesti ada tarikh + URL) | Markah |
|---|---|
| Iklan Meta aktif dalam 30 hari (Ad Library) | 15 |
| Pertumbuhan: cawangan baru, pengambilan pekerja, pelaburan | 10 |
| Meta Pixel dipasang, tiada iklan aktif dijumpai | 5 |
| Promosi bermusim / servis baru | 5 |
| Isyarat tanpa tarikh, atau tidak pasti entiti yang betul | separuh markah + Unverified |

### 3. Jurang yang client boleh isi (0-15) — Hipotesis, mesti ditanda begitu
| Jurang yang dilihat | Markah |
|---|---|
| Tiada domain sendiri (contoh hanya Google Sites / Page) | 5 |
| Tiada Meta Pixel di laman | 5 |
| Tiada tempahan dalam talian (hanya telefon) | 5 |

### 4. Boleh dihubungi (0-20)
| Saluran rasmi yang disahkan | Markah |
|---|---|
| Telefon / WhatsApp rasmi | 10 |
| E-mel rasmi | 5 |
| Media sosial rasmi (dipautkan dari laman rasmi) | 5 |
| Percanggahan data hubungan | −5 |

### 5. Kualiti bukti (0-10)
| Bukti | Markah |
|---|---|
| ≥2 sumber bebas setuju (contoh laman rasmi + Google Business/direktori) | 10 |
| 1 sumber rasmi sahaja | 7 |
| Direktori pihak ketiga sahaja | 3 |

## Gred

| Gred | Skor | Maksud | Tindakan jualan |
|---|---|---|---|
| **A** | 70-100 | Padan ICP, ada isyarat bertarikh, boleh dihubungi melalui saluran rasmi, bukti kukuh | Hubungi minggu ini. Sediakan sales intelligence penuh. |
| **B** | 50-69 | Padan ICP dan boleh dihubungi, tetapi isyarat lemah atau tiada | Masuk urutan nurture. Semak isyarat semula dalam 30 hari. |
| **C** | 35-49 | Padan sebahagian, atau data hubungan/entiti belum lengkap | Lengkapkan data dulu. Jangan hubungi sebelum naik ke B. |
| Buang | < 35 | Tidak cukup bukti atau tidak padan | Catat dalam laporan sahaja, bukan database. |

**Peraturan skor rata:** jika beza skor tertinggi dan terendah < 10, jangan susun ikut skor sahaja. Susun ikut isyarat bertarikh paling baru, kemudian kebolehcapaian.

**Seri:** pecahkan dengan isyarat bertarikh paling baru, kemudian markah Boleh dihubungi.

## Selepas hubungan pertama (untuk pasukan jualan)
Gred di atas menilai *syarikat*. Selepas perbualan pertama, nilai *peluang* dengan PACT: Pain, Authority, Consequence, Timeline, setiap satu 1-3. Jumlah ≥8 = layak; <6 = jangan kejar.

## Peraturan dedupe
Jalankan sebelum serah dan setiap kali menggabungkan senarai.

1. **Normalkan dulu**
   - Domain: buang `https://`, `www.`, laluan dan parameter; huruf kecil. `https://www.Gigichun.com/find-us/` → `gigichun.com`.
   - Telefon: format E.164. `011-2339 0065` → `+601123390065`. `03-5524 1377` → `+60355241377`.
   - Nama: huruf kecil, buang `klinik pergigian`, `klinik gigi`, `dental clinic`, `sdn bhd`, `plt`, tanda baca.
2. **Kunci padanan, ikut keutamaan**
   1. No. pendaftaran SSM sama → pendua pasti.
   2. Domain sama → syarikat sama (semak sama ada cawangan berbeza).
   3. Telefon/WhatsApp sama → pendua.
   4. Nama ternormal + poskod sama → pendua.
   5. Nama ternormal sama, poskod berbeza → **bukan pendua automatik**: mungkin cawangan. Semak manusia.
3. **Cawangan**: satu baris setiap cawangan jika cawangan buat keputusan sendiri; jika HQ yang kawal pemasaran, satu baris HQ dan senarai cawangan dalam Notes.
4. **Gabung, jangan padam**: simpan baris dengan Verification Status paling tinggi, satukan URL sumber lain dalam Notes, kekalkan Research Date paling baru.
5. **Semak silang** dengan senarai pelanggan sedia ada client dan senarai yang pernah diserahkan.
