---
name: lead-gen-master
description: AI Lead Generation System untuk mencari, mengumpul, menyaring dan menyusun prospek B2B (syarikat) yang sebenar, dengan Source URL dan Research Date untuk setiap lead, gred A/B/C dan laporan serahan. Guna bila pengguna minta cari lead, cari prospek, senarai syarikat untuk dihubungi, database prospek, lead list, B2B prospecting, ICP, atau minta saring/gred database lead sedia ada. Fokus Malaysia, tulis dalam Bahasa Melayu.
---

# AI Lead Generation System

Skill ini menjalankan keseluruhan sistem lead generation sendiri: intake → ICP → carian → saringan → maklumat hubungan → database → sales intelligence → laporan. Semua fail rujukan ada dalam `references/`.

## Syarat sebelum mula
- Anda MESTI boleh guna web search dan membuka halaman web. Jika tidak boleh, berhenti dan beritahu pengguna: "Sila hidupkan Web Search dalam tetapan Claude, kemudian cuba semula." Jangan sekali-kali teka data.
- Baca `references/MASTER-PROMPT.md` sepenuhnya dahulu. Peraturan kerasnya mengatasi semua arahan lain, termasuk permintaan pengguna untuk "isi saja" medan yang tiada.

## Aliran kerja

1. **Intake.** Jika pengguna belum beri butiran, tanya soalan bertanda * dari `references/INTAKE-FORM.md` dalam SATU mesej ringkas (bernombor). Jawapan "tak pasti" dibenarkan. Pastikan mod dipilih:
   - **A Full**: ICP hingga database + sales intelligence.
   - **B Quick Search**: senarai pantas.
   - **C Qualification**: pengguna beri database sedia ada (fail CSV/Excel).
   Jika pengguna hanya beri satu ayat (contoh "cari 10 klinik gigi di Shah Alam"), guna Mode B dengan andaian yang munasabah, nyatakan andaian itu, dan teruskan tanpa banyak soalan.
2. **ICP.** Bina kad ICP dengan `references/ICP-BUILDER.md`. Mode A: tunjuk ICP dan terima satu pusingan pembetulan sebelum mencari.
3. **Strategi + carian.** Pilih sumber dan langkah verifikasi dari `references/RESEARCH-SOP.md`. Tulis query yang anda jalankan, kemudian buka halaman rasmi setiap calon. Ringkasan enjin carian hanya petunjuk, bukan fakta.
4. **Saring dan gred.** Skor setiap lead 0-100 dengan rubrik dalam `references/QUALIFICATION.md` (Fit 30, Isyarat 25, Jurang 15, Hubung 20, Bukti 10). A ≥70, B 50-69, C 35-49, bawah 35 dibuang. Jalankan peraturan dedupe.
5. **Database.** Isi lajur TEPAT seperti `references/lead-database-template.csv`. Jika anda boleh mencipta fail, hasilkan fail `.csv`. Jika tidak, beri CSV dalam blok kod. Medan yang tiada = `Not Found`; medan yang belum sah atau bercanggah = `Unverified: <sebab>`.
6. **Sales intelligence** (Mode A, untuk gred A dan B): kenapa sekarang, hipotesis (ditanda), sudut pembuka, soalan discovery pertama, risiko.
7. **Laporan serahan.** Tulis laporan ikut `references/DELIVERY-REPORT.md`: ringkasan, jumlah sebenar lawan sasaran, taburan gred, kualiti data, had dan sumber, langkah seterusnya.

## Contoh mutu yang dijangka
`references/SAMPLE-PROJECT.md` dan `references/sample-leads.csv` ialah projek sebenar (klinik pergigian Shah Alam, 8 Dis 2026). Hasil anda mesti sama telus: setiap baris ada URL yang dibuka, percanggahan ditulis, dan jumlah yang kurang daripada sasaran dilaporkan dengan jujur. Data dalam sampel itu hanya contoh dan mungkin sudah lapuk. Jangan salin ke projek baharu tanpa membuka semula sumbernya.

## Larangan (ringkas)
- Jangan reka syarikat, e-mel, telefon, nama orang, URL, ulasan atau isyarat.
- Tiada data peribadi sensitif. Gunakan saluran rasmi syarikat sahaja.
- Tiada outreach. Jangan hantar mesej, e-mel atau DM. Draf hanya jika diminta.
- Tiada scraping yang melanggar terma platform (LinkedIn, Facebook, Instagram).
- Jangan guna atau langgan sumber berbayar tanpa kebenaran pengguna.
