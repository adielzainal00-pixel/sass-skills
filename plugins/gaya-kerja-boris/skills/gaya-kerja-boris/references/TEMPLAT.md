# Templat Gaya Kerja Boris

## 1. Skill verify (`.claude/skills/verify/SKILL.md`)

Struktur ikut contoh Boris dalam post (skill verify untuk Claude Code CLI). Ganti semua `[...]`.

```markdown
---
name: verify
description: "Semak perubahan pada [nama projek] dengan menjalankannya dan cuba pecahkannya. Guna sebelum siapkan apa-apa perubahan yang mengubah [apa projek buat], tapi bukan untuk perubahan dokumen sahaja."
user-invocable: true
---

Jalankan semua dari [folder].

1. Bina / mula: [arahan, contoh `npm run build` atau "buka index.html"]
2. Cuba pecahkan perubahan: input pelik atau terlalu besar, input kosong, buat perkara sama dua kali, berhenti separuh jalan, [kes khas projek ini].
3. [Untuk website: buka halaman di browser, klik butang utama, ambil screenshot telefon dan desktop.]
4. Lapor apa yang dijalankan dan apa yang dilihat. Jika tak boleh bina atau mula, beri ralat penuh.
```

Contoh isi untuk landing page jualan (tambahan SASS ONE):
- Langkah 3: buka halaman, semak harga sama dengan `PRINSIP.md`, klik butang bayar sampai halaman gateway muncul (jangan bayar), semak link WhatsApp buka nombor betul, screenshot saiz telefon.

## 2. Fail prinsip repo kod

`docs/PRODUCT.md`
```markdown
# Prinsip produk
- Untuk siapa: [pengguna]
- Masalah utama yang kita selesaikan: [...]
- Kita utamakan: [contoh: mudah difahami > banyak ciri]
- Kita tak buat: [...]
```

`docs/DESIGN.md`
```markdown
# Prinsip design
- Rupa: [warna, font, gaya]
- Telefon dahulu / desktop dahulu: [...]
- Ayat dalam UI: [bahasa, nada]
- Contoh yang kita suka: [...]
```

`docs/SECURITY.md`
```markdown
# Model ancaman
- Apa yang kita lindungi: [data pelanggan, kunci API, duit]
- Siapa yang mungkin salah guna: [...]
- Claude boleh buat tanpa tanya: [baca, uji, tulis draf, buat branch]
- Claude mesti tanya dulu: [push ke main/production, padam data, hantar mesej kepada pelanggan, ubah bayaran]
- Rahsia disimpan di: [tempat], jangan sesekali dalam kod atau prompt.
```

## 3. PRINSIP.md untuk bisnes bukan kod (tambahan SASS ONE)

```markdown
# Prinsip [nama bisnes]
## Pelanggan
- Siapa: [...]
- Masalah mereka: [...]
## Tawaran
- [Produk / pakej]: [harga] — [untuk siapa]
## Gaya bahasa
- [contoh: BM santai, "saya/anda", ayat pendek, analogi untuk istilah susah]
## Design
- [warna, logo, gaya gambar]
## Jangan buat
- [contoh: janji hasil, reka testimoni, hantar apa-apa kepada pelanggan tanpa kelulusan]
```

## 4. Contoh prompt (sebelum → selepas)

**Laporan iklan**
- Sebelum: "Buka Ads Manager, ambil CPM, CTR, CPL setiap kempen, masukkan dalam jadual, kemudian beritahu saya mana paling teruk."
- Selepas:
```
Pastikan setiap kempen Meta saya menghasilkan lead di bawah RM15 setiap satu.
Cari punca kempen yang melebihi, cadang perubahan, dan semak semula dengan
data 7 hari terakhir. Buat setiap Isnin. Tanya saya dulu sebelum ubah bajet
atau hentikan iklan.
```

**Website**
- Sebelum: "Baiki butang beli di halaman /kit."
- Selepas:
```
Pastikan semua butang beli di website saya berfungsi dan bawa ke gateway
yang betul dengan harga yang betul. Buka setiap halaman, klik setiap butang,
ambil screenshot telefon. Baiki yang rosak dan lapor apa yang diuji.
Jangan push ke main sebelum saya lulus.
```

**Kandungan**
- Sebelum: "Tulis 1 caption Threads tentang automasi."
- Selepas:
```
Rancang dan tulis kandungan Threads untuk 30 hari supaya pemilik bisnes
kecil faham kenapa automasi jimat masa. Ikut PRINSIP.md. Semak setiap post
kurang 500 aksara dan tiada janji hasil. Simpan sebagai draf, jangan terbit.
```

**Contoh Boris (asal, Inggeris)**
- "optimize 90th percentile ci time to be <5 mins, and keep tuning it weekly"
- "make it so when I click the blue button the page loads in <500ms. keep iterating and testing till you hit that"
- "fix the root causes for all our flakies. use the data from ci to find flakes. be exhaustive. do it weekly."
