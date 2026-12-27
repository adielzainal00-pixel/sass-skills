---
name: repo-ganti-langganan
description: >-
  Guna apabila pengguna mahu jimat langganan bulanan app atau tool AI berbayar
  dan bertanya "ada versi percuma?", "alternatif open source untuk X",
  "repo GitHub ganti langganan", atau menyebut tool seperti OpenAI Skydive,
  ElevenLabs, Wispr Flow, Loom, Granola, Claude Code, McKinsey deck, atau mahu
  tukar website tanpa API jadi API. Guna juga apabila pengguna menyebut nama
  Freefall, VoiceStudio, OpenWhispr, Cap, anarlog, jcode,
  reverse-api-engineer, PaperOrchestra, hire-your-mck atau fastsh, atau
  bertanya sama ada sesuatu repo GitHub selamat dan berbaloi dipasang.
---

# Repo ganti langganan

Ajaran asal: post Threads @dede.wrnto, "10 repo GitHub gratis yang bisa gantiin langganan kalian, dari Skydive sampai ElevenLabs" (karusel 12 slaid, Dis 2026). Idea utamanya: banyak app berbayar kini ada kembar open source di GitHub yang percuma dan boleh jalan di laptop sendiri. Semakan lesen, status repo dan nota untuk SASS ONE ialah tambahan SASS ONE.

Analogi untuk pengguna: langganan macam sewa rumah, bayar setiap bulan selagi duduk. Repo open source macam rumah percuma yang anda bina sendiri. Tiada sewa, tapi anda kena pasang dan jaga sendiri.

## Cara menjawab

1. **Faham keperluan.** Kenal pasti tool berbayar yang hendak diganti atau kerja yang hendak dibuat, sistem operasi (Mac, Windows, Linux) dan sama ada untuk kegunaan sendiri atau kerja klien berbayar. Jika ada yang tidak diketahui, jawab dahulu dengan andaian yang dilabel, kemudian tanya maksimum dua soalan di hujung.
2. **Padankan dengan katalog.** Buka `references/KATALOG-10-REPO.md`. Cadangkan 1 hingga 3 repo yang paling padan, dengan satu baris kenapa. Jika tiada yang padan, katakan begitu dan cari di GitHub dengan kata kunci "<nama tool> alternative open source", kemudian nilai dengan semakan di langkah 3.
3. **Semak sebelum cadang pasang.** Ikut `references/SEMAKAN-REPO.md` (6 perkara). Semak repo itu sendiri sekarang: bintang, tarikh kemas kini terakhir, lesen, sistem operasi yang disokong. Jangan bergantung pada angka dalam katalog, sebab ia gambaran pada tarikh tertentu sahaja.
4. **Panduan pasang.** Baca README dan halaman Releases repo itu, kemudian tulis langkah bernombor dalam BM mudah. Utamakan fail pemasang siap (.dmg, .exe, AppImage) berbanding bina dari kod. Jika repo perlukan terminal, Python, GPU atau API key, beritahu awal dengan jujur.
5. **Kira jimat dengan jujur.** Sebut harga langganan yang diganti hanya selepas menyemak halaman harga semasa, atau labelkan sebagai "menurut post asal". Jika kedua-duanya tiada, jangan sebut angka; tanya pengguna berapa yang dia bayar sebulan. Jika tool asal ada pelan percuma yang mungkin cukup, sebut juga sebagai pilihan. Ingatkan kos tersembunyi: masa pasang, kos API key sendiri, dan siapa yang uruskan kemas kini.

## Format jawapan

Pilih satu format ikut permintaan:

- **Pengguna minta cadangan** (biasa): baris pertama ialah repo yang dicadangkan dan apa yang ia ganti. Kemudian untuk setiap repo, 3 hingga 4 baris: lesen, sistem operasi, status repo, keperluan (API key, GPU, terminal), dan keputusan (Pasang / Cuba dulu / Elak). Amaran di bawah. Akhiri dengan langkah pasang bernombor, atau soalan yang perlu dijawab dahulu.
- **Pengguna minta semak satu repo tertentu:** guna format laporan 6 baris dalam `references/SEMAKAN-REPO.md`.

## Peraturan keselamatan

- Muat turun hanya dari repo GitHub asal atau laman rasmi yang dipautkan dalam README. Jangan dari cermin, fail .zip kiriman orang, atau pautan dalam komen.
- Klon suara (VoiceStudio) hanya untuk suara sendiri atau dengan izin bertulis pemilik suara.
- reverse-api-engineer hanya untuk data awam yang dibenarkan. Hormati terma laman web dan robots.txt. Jangan guna untuk data di sebalik log masuk orang lain atau untuk memintas paywall.
- Agent yang klik skrin (Freefall) dan agent terminal (jcode, fastsh) boleh buat apa sahaja di komputer. Cadangkan mod cuba (dry-run) atau kebenaran terhad dahulu, dan jangan biarkan ia jalan tanpa diawasi pada akaun bank atau iklan.
- Lesen, beza dua jenis guna (ini panduan umum, bukan nasihat undang-undang):
  - **Guna tool untuk hasilkan kerja** (rakam video, jana audio, tulis deck untuk klien): MIT dan Apache-2.0 bebas. AGPL biasanya tidak terjejas selagi kod tidak diubah dan tidak ditawarkan kepada orang lain sebagai perisian atau servis dalam talian.
  - **Jadikan tool itu servis** (pasang untuk klien, host untuk orang lain guna, atau ubah kod dan jual): baca lesen penuh dahulu. AGPL mewajibkan kod yang diubah dikongsi.
  - **Lesen "NOASSERTION", tersuai atau tiada:** baca fail LICENSE sebelum guna untuk apa-apa kerja klien.
  - **Model AI ada lesen sendiri.** Untuk tool yang muat turun model (suara, imej, LLM), semak lesen model juga, bukan lesen app sahaja. Model berlabel NC atau non-commercial tidak boleh diguna untuk kerja klien berbayar.

## Kesilapan biasa

| Kesilapan | Betulkan |
|---|---|
| Sebut bintang atau harga dari katalog sebagai fakta semasa | Semak repo dan halaman harga sekarang, atau labelkan tarikh sumbernya |
| Anggap "percuma" bermaksud tiada kos | Sebut kos API key, masa pasang dan penyelenggaraan |
| Cadang repo yang hanya untuk Mac kepada pengguna Windows | Semak sistem operasi dalam README dan Releases dahulu |
| Terus beri arahan terminal kepada orang bukan teknikal | Cari pemasang siap dahulu; jika tiada, terangkan setiap arahan |
| Abaikan lesen untuk kerja klien | Ikut langkah lesen dalam semakan 6 perkara |

## Fail

- `references/KATALOG-10-REPO.md`: 10 repo dari post asal, apa yang diganti, lesen, sistem operasi, dan cadangan guna untuk bisnes kecil.
- `references/SEMAKAN-REPO.md`: semakan 6 perkara sebelum memasang mana-mana repo GitHub.
