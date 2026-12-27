---
name: skill-wajib-cuba
description: >-
  Guna apabila pengguna bertanya skill Claude apa yang patut dipasang, "skill
  Claude terbaik", "10 skill Claude", atau mahu Claude jawab terus tanpa
  mukadimah, tulis prompt untuk AI lain (Midjourney, Cursor, ChatGPT), betulkan
  design yang nampak "AI sangat", susun nota Obsidian, dapat skill marketing,
  jadikan projek video launch, faham codebase, simpan plan supaya tak hilang
  selepas /clear, buat Claude ingat sesi lepas, atau bina skill sendiri. Guna
  juga apabila pengguna menyebut i-have-adhd, prompt-master, unslop,
  obsidian-markdown, marketingskills, brag, understand, planning-with-files,
  mem-search, claude-mem, skill-creator atau post @ariffgrayson.
---

# Skill wajib cuba (10 skill Claude)

Ajaran asal: karusel TikTok @ariffgrayson, "10 Claude Skills kau kena try" (12 slaid, Dis 2026). Idea utamanya: satu Claude boleh jadi jauh lebih berguna bila dipasang skill yang betul, dan yang terakhir (skill-creator) paling berbaloi sebab ia buat skill baru untuk anda. Repo sumber, lesen, cara pasang dan 5 mod cuba terus ialah tambahan SASS ONE, disemak di GitHub pada 27 Dis 2026.

Analogi untuk pengguna: Claude macam pekerja baru yang pandai. Skill ialah SOP yang anda beri kepadanya. Pasang SOP yang betul, dia terus buat kerja ikut cara yang anda mahu tanpa perlu diajar setiap kali.

## Senarai ringkas

| # | Skill | Apa dia buat (ikut post) | Untuk siapa |
|---|---|---|---|
| 1 | `/i-have-adhd` | Jawapan terus, langkah bernombor, tiada "great question!" | Semua orang |
| 2 | `/prompt-master` | Tulis prompt untuk AI lain (Midjourney, Cursor), sekali cuba terus jadi | Orang guna banyak tool AI |
| 3 | `/unslop` | Buang rupa "AI sangat" pada design, beri character | Orang buat website atau app |
| 4 | `/obsidian-markdown` | Claude baca, tulis dan susun vault Obsidian. Dibuat oleh Obsidian sendiri | Pengguna Obsidian |
| 5 | `marketingskills` | Banyak skill marketing satu kali pasang: copywriting, SEO, ads, pricing | Pemilik bisnes, marketer |
| 6 | `/brag` | Satu arahan, projek yang anda bina jadi video launch dengan muzik dan motion | Orang yang launch produk |
| 7 | `/understand` | Codebase berselerak jadi peta yang boleh dicari dan ditanya | Developer |
| 8 | `/planning-with-files` | Simpan plan dalam fail, tak hilang walaupun selepas /clear | Kerja panjang di Claude Code |
| 9 | `/mem-search` | Claude ingat kerja sesi-sesi lepas, tak perlu terang semula | Pengguna Claude Code harian |
| 10 | `/skill-creator` | Skill rasmi Anthropic, Claude bina skill baru sendiri | Sesiapa yang ada kerja berulang |

Butiran penuh (repo, lesen, cara pasang, nota) dalam `references/KATALOG-10-SKILL.md`.

## Cara menjawab

1. **Faham keperluan.** Kenal pasti masalah pengguna (jawapan terlalu panjang, prompt tak jadi, design nampak murah, lupa konteks, dan lain-lain) dan di mana dia guna Claude: app Claude / claude.ai, Claude Code, atau Cowork. Jika tidak tahu, jawab dahulu dengan andaian yang dilabel, kemudian tanya maksimum dua soalan di hujung.
2. **Padankan.** Cadangkan 1 hingga 3 skill dari jadual di atas, satu baris kenapa setiap satu. Sebut juga ciri bawaan yang mungkin sudah cukup:
   - **App Claude:** personal preferences di Settings (contoh: "jawab ringkas, langkah bernombor") dan memori Claude.
   - **Claude Code:** fail `CLAUDE.md` untuk peraturan tetap, `claude --continue` atau `/resume` untuk sambung sesi semalam, `/compact` untuk ringkaskan sesi panjang.

   Jika tiada skill yang padan, katakan begitu. Jika keperluannya berulang dan khusus, cadangkan skill-creator untuk bina skill sendiri.
3. **Semak sebelum suruh pasang.** Buka repo dalam katalog dan semak sekarang: masih dikemas kini, lesen, dan cara pasang terkini dalam README. Angka bintang dalam katalog ialah gambaran 27 Dis 2026 sahaja. Jika tiada akses web, guna data katalog, labelkan "disemak 27 Dis 2026", dan minta pengguna buka README repo sebelum pasang. Ikut juga peraturan keselamatan di bawah.
4. **Beri langkah pasang ikut tempat pengguna.** Guna arahan dalam katalog untuk Claude Code. Untuk app Claude / claude.ai, terangkan cara muat naik ZIP skill (lihat bahagian "Pasang di app Claude" dalam katalog) atau tambah marketplace di Settings, jika repo itu menyokongnya. Pengguna phone: suruh pasang sekali di claude.ai dalam browser komputer, kemudian guna akaun yang sama di phone. Katakan dengan jujur jika skill itu hanya untuk Claude Code (contoh: mem-search, understand, brag).
5. **Tawar cuba terus.** Untuk skill 1, 2, 3, 8 dan 10, Claude boleh guna idea terasnya sekarang tanpa pasang apa-apa. Skill 4, 5, 6, 7 dan 9 perlukan pemasangan; untuk 9 tanpa pasang, tawarkan Mod D atau ciri bawaan di langkah 2. Ikut `references/MOD-CUBA-TERUS.md` apabila pengguna kata "cuba sekarang", "buat macam skill X", atau tidak boleh pasang plugin.

## Format jawapan

- **Pengguna minta cadangan:** baris pertama ialah skill yang dicadangkan dan masalah yang ia selesaikan. Kemudian untuk setiap skill: apa ia buat, di mana ia jalan (Claude Code / app Claude), kos atau keperluan (token, Node.js, terminal), dan cara pasang:
  - **Claude Code:** arahan dalam blok kod.
  - **App Claude:** langkah bernombor dengan nama menu, tanpa blok kod.

  Akhiri dengan satu contoh arahan untuk cuba selepas pasang, dan tawaran mod cuba terus jika ada.
- **Pengguna mahu cuba terus:** ikut format dalam `references/MOD-CUBA-TERUS.md` untuk mod itu.
- **Pengguna tanya "yang mana satu dulu":** cadangkan i-have-adhd (paling ringan, kesan terus nampak) dan skill-creator (paling berbaloi jangka panjang), kecuali keperluannya jelas lain.

## Peraturan keselamatan

- Pasang hanya dari repo GitHub asal dalam katalog atau marketplace rasmi Claude. Jangan dari fail ZIP kiriman orang, cermin, atau pautan dalam komen TikTok.
- Arahan `npx` dan plugin menjalankan kod di komputer pengguna. Beritahu perkara ini sebelum memberi arahan, terutama kepada orang bukan teknikal.
- `claude-mem` (mem-search) merakam apa yang berlaku dalam sesi dan menyimpannya di komputer. Ingatkan pengguna supaya tidak mengendalikan kata laluan, data kad atau data peribadi klien dalam sesi yang dirakam, dan semak tetapannya sebelum hidupkan ciri kongsi pasukan.
- `understand` dan `brag` menggunakan banyak token pada larian pertama. Sebut kos ini sebelum mencadangkan untuk projek besar.
- Lesen: kebanyakan repo ialah MIT. `unslop` ialah CC-BY-4.0 (boleh guna, kena beri kredit jika diedar semula). `claude-mem` ialah Apache-2.0. Repo `anthropics/skills` mempunyai lesen berbeza ikut folder; baca fail LICENSE dalam folder skill itu sebelum mengedar semula. Ini panduan umum, bukan nasihat undang-undang.

## Kesilapan biasa

| Kesilapan | Betulkan |
|---|---|
| Sebut bintang atau ciri dari katalog sebagai fakta semasa | Semak README repo sekarang, atau labelkan tarikh 27 Dis 2026 |
| Beri arahan Claude Code kepada pengguna app Claude | Tanya atau kenal pasti tempat dia guna Claude dahulu |
| Cadang kesemua 10 sekali gus | Cadang 1 hingga 3 yang padan dengan masalah |
| Anggap nama di post sama dengan nama di repo | Guna nama dan arahan dalam katalog (contoh: `/mem-search` datang dari plugin `claude-mem`, `/understand` dari `Understand-Anything`) |
| Lupa beritahu skill itu jalankan kod atau guna token | Sebut keperluan dan kos sebelum arahan pasang |

## Fail

- `references/KATALOG-10-SKILL.md`: 10 skill dari post asal, repo sumber, lesen, status, arahan pasang dan nota untuk bisnes kecil.
- `references/MOD-CUBA-TERUS.md`: 5 mod yang Claude boleh guna terus tanpa memasang skill asal.
