# SASS ONE: skill Claude (Bahasa Melayu)

Marketplace skill Claude oleh SASS ONE. Tambah sekali, dapat semua skill, dan versi baru sampai sendiri.

| Skill | Guna untuk |
|---|---|
| `iklan-video-meta` | Iklan video Facebook + Instagram: intake, 10 angle, skrip, storyboard, prompt AI, ad copy, pelan ujian |
| `lead-gen-master` | Cari dan gred prospek B2B Malaysia, dengan sumber setiap lead, database CSV dan laporan |
| `balas-komen-kokom` | Draf balasan komen Threads/IG gaya @mrkokom: templat ikut jenis komen, tips growth, peraturan keselamatan akaun |
| [`rakan-fikir`](plugins/rakan-fikir/skills/rakan-fikir/SKILL.md) | 10 mod untuk menguji idea, membuat keputusan, merancang dan belajar |
| [`repo-ganti-langganan`](plugins/repo-ganti-langganan/skills/repo-ganti-langganan/SKILL.md) | Cari repo GitHub percuma untuk ganti langganan app berbayar, dengan semakan lesen, status dan kos |
| [`mod-founder`](plugins/mod-founder/skills/mod-founder/SKILL.md) | Claude berfikir macam founder berpengalaman: uji model bisnes, celah pesaing, keputusan sukar, duit yang terlepas, tapis calon pekerja |
| [`skill-wajib-cuba`](plugins/skill-wajib-cuba/skills/skill-wajib-cuba/SKILL.md) | 10 skill Claude yang berbaloi dicuba: apa ia buat, cara pasang, semakan keselamatan, dan 5 mod cuba terus tanpa pasang |
| [`gaya-kerja-boris`](plugins/gaya-kerja-boris/skills/gaya-kerja-boris/SKILL.md) | 12 tips pencipta Claude Code: audit cara anda guna Claude, naik taraf prompt, skill verify, fail prinsip, routine |

## Pasang semua sekali gus
Salin mesej dalam [PASANG-SEMUA.md](PASANG-SEMUA.md) dan tampal dalam Claude Code. Ia akan tambah marketplace, pasang atau kemas kini setiap skill, dan tunjuk apa yang berjaya.

## Pasang (app Claude / claude.ai)
1. Settings → **Capabilities**: hidupkan **Create and edit files**. Untuk lead-gen, hidupkan juga **Web search**.
2. Settings → **Plugins** → **Add** → **Add marketplace**.
3. Tampal link repo ini, kemudian pasang skill yang anda mahu.

## Pasang (Claude Code)
```
claude plugin marketplace add adielzainal00-pixel/sass-skills
claude plugin install iklan-video-meta@sass-one
claude plugin install lead-gen-master@sass-one
claude plugin install balas-komen-kokom@sass-one
claude plugin install rakan-fikir@sass-one
claude plugin install repo-ganti-langganan@sass-one
claude plugin install skill-wajib-cuba@sass-one
claude plugin install mod-founder@sass-one
claude plugin install gaya-kerja-boris@sass-one
```

## Cuba
- "Saya ada kedai kek di Kajang, nak buat iklan video IG untuk dapat order WhatsApp."
- "Cari 10 klinik gigi di Shah Alam."

## Cara guna Rakan Fikir

Jika marketplace sudah ditambah, jalankan `claude plugin marketplace update sass-one` sebelum memasang `rakan-fikir@sass-one`. Mulakan sesi Claude Code baharu selepas memasang plugin.

Tulis **Guna Rakan Fikir, mod [nombor]. [Situasi aku]. [Hasil yang aku mahu]. [Had masa atau bajet].** Jika tak pasti mod mana, abaikan nombor dan terangkan masalah.

| Mod | Contoh arahan selepas “Guna Rakan Fikir” |
|---|---|
| 1 · Rakan soal | Mod 1. Jualan kedai aku jatuh. Tanya aku tiga soalan dulu. |
| 2 · Pengkritik tegas | Mod 2. Aku kerja solo dan nak jual 12 video sebulan pada RM600 setiap pelanggan. Cari lima kelemahan dan cara mengujinya. |
| 3 · Pelan undur | Mod 3. Aku nak dapat lima pelanggan pertama dalam 30 hari dengan bajet RM300. |
| 4 · Semakan pakar | Mod 4. Semak skrip jualan yang aku lampirkan dan tunjuk cara baiki pembukaannya. |
| 5 · Matriks keputusan | Mod 5. Bandingkan ambil editor sambilan dengan sunting sendiri. Aku utamakan aliran tunai dan masa siap. |
| 6 · Pencari peluang | Mod 6. Cari 10 peluang servis video untuk ejen hartanah di Kajang. |
| 7 · Pelan belajar | Mod 7. Ajar aku sunting video produk dalam 14 hari, 30 minit sehari. |
| 8 · Sistem rutin | Mod 8. Bina rutin supaya aku boleh terbitkan tiga video setiap minggu. |
| 9 · Pengajaran daripada bahan | Mod 9. Daripada transkrip yang aku lampirkan, apa yang boleh aku cuba di kedai esok? |
| 10 · Penasihat strategi | Mod 10. Aku ada 20 pertanyaan seminggu tapi satu jualan sahaja. Pilih tiga tindakan seterusnya. |

Nama asal Inggeris dari post @longliveai pun boleh, contoh “Ruthless Critic: aku nak naikkan harga Setup Siap Meta Ads ke RM497.” Prompt asal yang anda tampal dari post itu akan dipadankan dengan mod yang sama dan dijawab dalam BM.

Untuk gunakan dalam ChatGPT tanpa plugin Claude, muat turun [SKILL.md](https://raw.githubusercontent.com/adielzainal00-pixel/sass-skills/main/plugins/rakan-fikir/skills/rakan-fikir/SKILL.md), lampirkan dalam chat dan tulis “Ikut panduan dalam fail ini” bersama arahan di atas.

## Cara guna Repo Ganti Langganan

Jika marketplace sudah ditambah, jalankan `claude plugin marketplace update sass-one` dahulu, kemudian pasang `repo-ganti-langganan@sass-one` dan mulakan sesi baharu.

Tulis apa yang anda bayar sekarang atau kerja yang anda mahu buat. Contoh:
- "Saya bayar Loom tiap bulan untuk rakam tutorial klien. Ada repo GitHub percuma ganti?"
- "Ada alternatif percuma ElevenLabs untuk voice over iklan? Saya guna MacBook."
- "Semak repo OpenWhispr, selamat ke nak pasang di Windows?"
- "Senaraikan 10 repo ganti langganan, yang mana sesuai untuk agensi iklan kecil?"

Skill ini akan cadangkan repo, semak 6 perkara (repo asal, masih dijaga, lesen, sistem, privasi, kos sebenar), kemudian tulis langkah pasang dalam BM mudah. Senarai asal daripada post Threads @dede.wrnto (Dis 2026).

## Cara guna Skill Wajib Cuba

Jika marketplace sudah ditambah, jalankan `claude plugin marketplace update sass-one` dahulu, kemudian pasang `skill-wajib-cuba@sass-one` dan mulakan sesi baharu. Dalam app Claude, kemas kini marketplace sass-one di Settings → Plugins dan pasang skill ini.

Tanya ikut masalah anda. Contoh:
- "Skill Claude apa yang patut saya pasang? Saya guna app Claude untuk bisnes, bukan coding."
- "Jawapan Claude selalu panjang sangat. Ada skill untuk jawab terus?"
- "Guna mod B. Tulis prompt Midjourney untuk gambar produk kek coklat."
- "Guna mod C. Website klien saya nampak macam template AI, tolong audit."
- "Guna mod E. Saya nak jadikan cara saya balas DM pelanggan sebagai skill."

Skill ini akan cadangkan 1 hingga 3 skill, semak repo asal, dan beri arahan pasang ikut tempat anda guna Claude. Untuk 5 skill (i-have-adhd, prompt-master, unslop, planning-with-files, skill-creator), Claude boleh terus guna idea terasnya sebagai mod A hingga E tanpa pasang apa-apa. Senarai asal daripada karusel TikTok @ariffgrayson (Dis 2026).

## Cara guna Mod Founder

Jika marketplace sudah ditambah, jalankan `claude plugin marketplace update sass-one` dahulu, kemudian pasang `mod-founder@sass-one` dan mulakan sesi baharu. Dalam app Claude, kemas kini marketplace sass-one di Settings → Plugins dan pasang skill ini.

Tulis **Mod Founder [nombor]. [Situasi anda].** Jika tak pasti nombor, terangkan masalah sahaja.

| Mod | Contoh arahan |
|---|---|
| 1 · Uji model bisnes | Mod Founder 1. Saya buat setup Meta Ads RM297 sekali bayar untuk kedai kecil, pelanggan dari Threads. |
| 2 · Celah pesaing | Mod Founder 2. Pesaing utama saya agensi X di Shah Alam. Pasaran saya kedai makan di Selangor. |
| 3 · Keputusan sukar | Mod Founder 3. Patut saya naikkan harga pakej dari RM177 ke RM247 bulan depan? |
| 4 · Duit yang terlepas | Mod Founder 4. Saya jual ebook RM97 dan pakej RM177 kepada pemilik bisnes kecil. |
| 5 · Tapis calon pekerja | Mod Founder 5. Saya nak ambil editor video sambilan untuk agensi. |

Setiap jawapan bermula dengan "Ini yang saya betul-betul akan buat:", diikuti trade-off, risiko dan satu ujian untuk minggu ini. Nak Claude sentiasa berfikir begini? Tanya "Mod Founder aktivasi" dan simpan teks yang diberi dalam tetapan keutamaan peribadi atau arahan projek. Untuk ChatGPT atau Gemini, salin prompt dari [PROMPT-SALIN.md](plugins/mod-founder/skills/mod-founder/references/PROMPT-SALIN.md).

"Founder Thinking Mode" bukan butang dalam Claude, cuma gaya prompt. Asal daripada karusel Instagram @bizschool.id (Dis 2026).

## Cara guna Gaya Kerja Boris

Jika marketplace sudah ditambah, jalankan `claude plugin marketplace update sass-one` dahulu, kemudian pasang `gaya-kerja-boris@sass-one` dan mulakan sesi baharu. Dalam app Claude, kemas kini marketplace sass-one di Settings → Plugins dan pasang skill ini.

| Mod | Contoh arahan |
|---|---|
| Audit | Guna gaya kerja Boris, audit cara saya guna Claude Code. Saya buat laporan iklan dan website klien. |
| Naik taraf prompt | Gaya kerja Boris, baiki prompt ni: "tulis caption Threads tentang automasi". |
| Verify | Gaya kerja Boris mod verify. Buat skill verify untuk repo website adielzainal.com. |
| Prinsip | Gaya kerja Boris mod prinsip. Tulis PRINSIP.md untuk SASS ONE. |
| Satu tip | Terangkan tip Boris nombor 12 untuk bisnes saya. |

Kebanyakan tip ialah ciri Claude Code (Projects, cloud, auto mode, `/code-review`). Skill ini beri versi setara untuk app Claude biasa. Asal daripada karusel Instagram @evolving.ai yang menyalin thread X @bcherny (Dis 2026).

Benchmark dan contoh dalam skill adalah rujukan, bukan janji hasil. © SASS ONE · adielzainal.com
