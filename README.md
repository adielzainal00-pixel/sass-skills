# SASS ONE: skill Claude (Bahasa Melayu)

Marketplace skill Claude oleh SASS ONE. Tambah sekali, dapat semua skill, dan versi baru sampai sendiri.

| Skill | Guna untuk |
|---|---|
| `iklan-video-meta` | Iklan video Facebook + Instagram: intake, 10 angle, skrip, storyboard, prompt AI, ad copy, pelan ujian |
| `lead-gen-master` | Cari dan gred prospek B2B Malaysia, dengan sumber setiap lead, database CSV dan laporan |
| `balas-komen-kokom` | Draf balasan komen Threads/IG gaya @mrkokom: templat ikut jenis komen, tips growth, peraturan keselamatan akaun |
| [`rakan-fikir`](plugins/rakan-fikir/skills/rakan-fikir/SKILL.md) | 10 mod untuk menguji idea, membuat keputusan, merancang dan belajar |
| [`repo-ganti-langganan`](plugins/repo-ganti-langganan/skills/repo-ganti-langganan/SKILL.md) | Cari repo GitHub percuma untuk ganti langganan app berbayar, dengan semakan lesen, status dan kos |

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

Untuk gunakan dalam ChatGPT tanpa plugin Claude, muat turun [SKILL.md](https://raw.githubusercontent.com/adielzainal00-pixel/sass-skills/main/plugins/rakan-fikir/skills/rakan-fikir/SKILL.md), lampirkan dalam chat dan tulis “Ikut panduan dalam fail ini” bersama arahan di atas.

## Cara guna Repo Ganti Langganan

Jika marketplace sudah ditambah, jalankan `claude plugin marketplace update sass-one` dahulu, kemudian pasang `repo-ganti-langganan@sass-one` dan mulakan sesi baharu.

Tulis apa yang anda bayar sekarang atau kerja yang anda mahu buat. Contoh:
- "Saya bayar Loom tiap bulan untuk rakam tutorial klien. Ada repo GitHub percuma ganti?"
- "Ada alternatif percuma ElevenLabs untuk voice over iklan? Saya guna MacBook."
- "Semak repo OpenWhispr, selamat ke nak pasang di Windows?"
- "Senaraikan 10 repo ganti langganan, yang mana sesuai untuk agensi iklan kecil?"

Skill ini akan cadangkan repo, semak 6 perkara (repo asal, masih dijaga, lesen, sistem, privasi, kos sebenar), kemudian tulis langkah pasang dalam BM mudah. Senarai asal daripada post Threads @dede.wrnto (Dis 2026).

Benchmark dan contoh dalam skill adalah rujukan, bukan janji hasil. © SASS ONE · adielzainal.com
