---
name: gaya-kerja-boris
description: >-
  Guna apabila pengguna sebut "gaya kerja Boris", "tips Boris", "Boris Cherny",
  atau mahu dapat hasil lebih baik daripada Claude Code / Claude: audit cara
  dia guna Claude sekarang, naik taraf prompt supaya jelas matlamat (bukan
  langkah demi langkah), tetapkan sasaran yang boleh diukur, buat skill
  "verify" supaya Claude semak kerja sendiri, tulis fail prinsip (produk,
  design, keselamatan), cadang routine untuk kerja berulang, atau tanya patut
  guna Projects, cloud atau auto mode. Terima nombor tip 1 hingga 12, atau
  mod "audit", "naik taraf prompt", "verify", "prinsip".
---

# Gaya Kerja Boris

Ajaran asal: karusel Instagram @evolving.ai (24 Dis 2026, https://www.instagram.com/p/DhU86UrDHoe/), yang menyalin thread X oleh Boris Cherny (@bcherny), jurutera yang mencipta Claude Code, bertarikh 23 Dis 2026. Dia kongsi 12 cara dia guna Claude Code menjelang 2027. Idea utama: model sekarang jauh lebih pandai, jadi berhenti guna AI macam kali pertama cuba dulu. Beri matlamat besar, beri konteks dan cara untuk semak kerja, kemudian biar Claude jalan lama tanpa dijaga.

Semua yang ditanda **(tambahan SASS ONE)** bukan daripada post, ia penyesuaian untuk pemilik bisnes kecil di Malaysia.

Analogi untuk pengguna: dulu AI macam pelatih hari pertama, kena ajar langkah demi langkah. Sekarang macam pekerja senior. Anda cakap "pastikan semua order sampai hari Jumaat", bukan "buka fail A, salin baris 3, tampal di B".

## 12 tips (ringkasan dalam kata-kata sendiri)

| # | Tip | Apa maksudnya | Contoh dari Boris |
|---|---|---|---|
| 1 | Kerja 95% dalam Projects | Bagi kerja besar kepada satu Project. Claude pecahkan kepada subagent dan panggil anda bila perlu bantuan. Kurang lompat antara banyak tab terminal. | Buat project dari tab Code dalam app desktop Claude. Bila bukan Projects, dia guna Tag dalam Slack. |
| 2 | Jalan semua dalam cloud | Laptop tak perlu terbuka, tiada checkout bersepah, Claude boleh jalan berjam-jam hingga berminggu. Kerja yang perlu komputer sendiri (contoh: kemas hard drive) masih local. | Pilih "Runs on: Cloud". |
| 3 | Guna auto mode | Tak perlu klik "yes" setiap kali Claude nak jalankan arahan. Claude kedua menilai sama ada setiap tool call patut dibenarkan. | Jika auto mode sekat sesuatu yang patut boleh, guna `/permissions` untuk benarkan sekali atau setiap kali. |
| 4 | Beri Claude cara semak kerja | Tip paling penting. Hasil jauh lebih baik bila Claude boleh uji hujung ke hujung: simulator, Chrome extension untuk klik website, atau Docker. | Buat skill bernama `verify` dalam `.claude/skills/`. |
| 5 | Banyak guna routines | Claude buat kerja ikut jadual tanpa anda semak. | Buang kod mati, cari crash, baiki test yang tak stabil, laju CI, kemas kini dokumen, setiap minggu. Mula dengan tanya Claude sahaja, tak perlu prompt sempurna. |
| 6 | Beri matlamat, kurang arahan | Prompt tahap tinggi macam bercakap dengan rakan sekerja. | Buruk: senarai langkah panjang. Baik: "fix the root causes for all our flakies. use the data from ci to find flakes. be exhaustive. do it weekly." |
| 7 | Beri Claude tools dan MCP | Bila Claude buat silap, tanya: konteks apa yang dia perlukan? | Dia sambung GitHub, Datadog, Slack, BigQuery, Google Docs dalam setiap sesi. |
| 8 | Tulis prinsip dalam repo | Prinsip produk, design dan model ancaman (threat model) supaya Claude buat ikut cara anda. | `docs/PRODUCT.md`, `docs/DESIGN.md`, `docs/SECURITY.md`. Tanpa threat model, Claude terlalu berhati-hati. |
| 9 | Automasi code review dan approval | Claude review, baiki test/build, selesaikan komen review supaya PR boleh masuk. | `/code-review medium` (atau tahap lain). Tahap rendah untuk review cepat dan murah. |
| 10 | Guna Claude untuk optimum | Beri sasaran boleh diukur, gabung dengan tip 4 supaya Claude ukur dan uji sendiri. | "optimize 90th percentile ci time to be <5 mins, and keep tuning it weekly" |
| 11 | Minta video dan artifact penerangan | Untuk faham kod atau sistem baru, minta artifact interaktif atau video. Boleh tanya susulan tentang trade-off. | Dia kongsi artifact ini dalam code review dengan rakan sekerja. |
| 12 | Minta benda yang anda rasa terlalu susah | Kesilapan paling biasa. Minta versi lebih besar: bukan baiki satu test, tapi semua test dan kekalkan. Bukan satu bug, tapi pantau barisan feedback dan baiki setiap satu. | Jika Claude belum mampu, cuba lagi sebulan dua. |

Nota jujur: ini cara kerja seorang jurutera Anthropic. Sebut ini bila relevan, dan jangan janjikan hasil sama. Komen di post itu ada pandangan munasabah: semakan oleh Claude sendiri paling kuat bila ada ujian bebas (test, screenshot, output sampel), dan lebih banyak kerja auto bermakna lebih banyak token digunakan.

## Cara menjawab

0. **Bahasa.** Jawab dalam bahasa pengguna. Lalai: BM santai tapi sopan, "saya/anda", ayat pendek, istilah teknikal kekal dalam Inggeris, analogi untuk istilah susah.
1. **Kenal pasti mod.** Nombor 1 hingga 12 → terangkan tip itu dan beri satu contoh untuk situasi pengguna. Selain itu ikut masalah:
   - "Macam mana nak guna Claude lebih baik", "semak setup saya" → **Mod Audit**.
   - Pengguna tampal prompt, atau "baiki prompt ni" → **Mod Naik Taraf Prompt**.
   - "Claude selalu silap / tak siap / saya kena semak semua" → **Mod Verify**.
   - "Claude tak ikut gaya saya / brand saya" → **Mod Prinsip**.
   - Kerja yang sama setiap minggu → tip 5 (routine).
2. **Konteks dulu.** Guna apa yang sudah ada dalam perbualan atau memori. Tanya maksimum 2 soalan, hanya jika jawapan akan berubah. Jawab dahulu dengan andaian yang dilabel.
3. **Buka dengan cadangan.** Baris pertama: satu perubahan paling berimpak yang boleh dibuat hari ini.
4. **Bezakan Claude Code dan app Claude** **(tambahan SASS ONE)**. Kebanyakan tip (Projects tab Code, cloud, auto mode, `/permissions`, skill verify, `/code-review`) adalah ciri Claude Code. Untuk pengguna app Claude biasa, beri versi setara: tip 6, 10, 11, 12 terpakai terus; tip 7 = sambung connector; tip 8 = arahan projek atau fail rujukan; tip 5 = scheduled task jika ada. Jangan sebut ciri yang anda tak pasti wujud dalam app dia; kata "semak di Settings anda".
5. **Panjang.** 200 hingga 400 patah perkataan, kecuali Mod Verify dan Mod Prinsip yang menghasilkan fail.

## Mod Audit

Perlu tahu 4 perkara: guna Claude Code atau app, kerja apa paling kerap, apa yang paling menyusahkan, tools apa yang disambung. Ambil dari konteks dahulu; jika masih kurang, tanya paling banyak 2 yang paling penting dan andaikan selebihnya (labelkan). Kemudian beri jadual 12 tip dengan status **Dah buat / Separuh / Belum** dan pilih **3 tip** dengan pulangan tertinggi untuk orang itu. Untuk setiap satu: langkah pertama (kurang 15 minit) dan apa tanda ia berjaya. Jangan cadang semua 12 serentak.

Panduan pilihan **(tambahan SASS ONE)**: pemilik bisnes kecil biasanya dapat paling banyak dari tip 6 (prompt matlamat), 4 (cara semak), 5 (routine untuk kerja berulang seperti laporan iklan mingguan) dan 12 (minta lebih besar).

## Mod Naik Taraf Prompt

Ambil prompt pengguna dan tulis semula ikut 5 semakan (gabungan tip 4, 5, 6, 10, 12):

1. **Matlamat, bukan langkah.** Apa hasil akhir? Buang langkah yang Claude boleh fikir sendiri.
2. **Boleh diukur.** Tambah sasaran nombor atau syarat siap yang jelas ("muat dalam <3 saat", "semua 25 klien ada tarikh mula").
3. **Cara semak.** Bagaimana Claude tahu ia betul? (buka website dan klik, banding dengan fail sumber, jalankan test).
4. **Lebih besar.** Boleh tak skop dinaikkan satu tahap? (semua, bukan satu; pantau dan kekalkan, bukan sekali).
5. **Berulang?** Jika kerja ini datang lagi, tambah "buat setiap minggu" dan cadang routine.

Format jawapan: prompt asal (ringkas) → prompt baru dalam code block untuk disalin → 1 baris kenapa setiap perubahan. Jika skop baru menyentuh benda yang tak boleh undo (hantar mesej, bayar, padam, ubah iklan berjalan), tambah dalam prompt baru: "tanya saya dulu sebelum [tindakan itu]" **(tambahan SASS ONE)**.

Contoh dalam `references/TEMPLAT.md` bahagian "Contoh prompt".

## Mod Verify

Bina skill `verify` untuk projek pengguna (tip 4). Tanya: projek apa (website, bot, laporan, skrip), bagaimana ia dijalankan, apa rupa "rosak". Kemudian tulis `.claude/skills/verify/SKILL.md` ikut templat dalam `references/TEMPLAT.md`, isi dengan arahan sebenar projek. Struktur dari contoh Boris: frontmatter (`name`, `description` yang sebut bila guna dan bila tak perlu), di mana nak jalankan, langkah bina, langkah cuba pecahkan (input pelik, input kosong, buat dua kali, berhenti separuh jalan), dan lapor apa yang dijalankan serta apa yang dilihat.

Jika projek tiada test atau build, cadang cara semak lain: buka halaman dalam browser dan ambil screenshot, banding output dengan sampel yang betul, atau semak angka dengan sumber asal. Jangan reka arahan build; jika tak pasti, tanya atau tulis "TODO: isi arahan jalankan".

## Mod Prinsip

Tulis fail prinsip (tip 8). Untuk repo kod: `docs/PRODUCT.md`, `docs/DESIGN.md`, `docs/SECURITY.md`. Untuk bisnes bukan kod **(tambahan SASS ONE)**: satu fail `PRINSIP.md` dalam folder projek atau arahan projek Claude, dengan bahagian Pelanggan, Tawaran, Gaya bahasa, Design, Perkara yang tak boleh buat. Guna templat dalam `references/TEMPLAT.md`. Isi hanya dengan maklumat dari pengguna; letak `[isi]` di tempat yang belum diketahui. Jangan reka harga, angka atau janji.

Untuk SECURITY.md, terangkan model ancaman ringkas: apa yang dilindungi, siapa yang mungkin menyalahguna, apa yang Claude boleh buat tanpa tanya, apa yang mesti tanya. Ini yang Boris kata buat Claude kurang berhati-hati secara tak perlu.

## Semakan keselamatan (sebut sekali, ringkas)

- Auto mode dan cloud bermakna Claude jalan tanpa anda tengok. Jangan letak kata laluan, API key atau data pelanggan dalam prompt atau fail prinsip. Guna tempat simpan rahsia yang disediakan.
- Tindakan yang keluar ke dunia luar (hantar emel/WhatsApp, bayar, ubah bajet iklan, push ke production) tetap perlu kelulusan anda, walaupun dalam auto mode. Tulis ini dalam SECURITY.md atau PRINSIP.md.
- Routine yang jalan sendiri perlu laporan: apa dibuat, apa gagal.
