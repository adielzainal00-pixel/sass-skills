# Katalog 10 skill Claude

Sumber senarai: karusel TikTok @ariffgrayson, "10 Claude Skills kau kena try" (Dis 2026). Lajur "Ikut post" ialah apa yang slaid itu katakan. Repo, lesen, bintang dan arahan pasang disemak oleh SASS ONE di GitHub pada **27 Dis 2026**. Semak semula sebelum memberitahu pengguna, sebab repo berubah dan ada yang berpindah pemilik.

## Pasang di app Claude (claude.ai, desktop, Cowork)

Ada dua cara, ikut apa yang repo sokong:

1. **Marketplace:** Settings → Plugins → Add → Add marketplace → tampal `pemilik/repo` atau link GitHub → pasang plugin. Sesuai untuk repo yang ada fail `.claude-plugin/marketplace.json`.
2. **Muat naik ZIP:** muat turun folder skill (yang mengandungi `SKILL.md`), zip folder itu supaya `nama-skill/SKILL.md` berada di atas sekali, kemudian Customize → Skills → Create skill → Upload a skill. Hidupkan dulu Settings → Capabilities → code execution and file creation.

Nama menu dalam app boleh berubah. Jika pengguna tidak jumpa, minta dia cari "Skills" atau "Plugins" dalam Settings. Pengguna phone: buat pemasangan sekali di claude.ai dalam browser komputer; skill terikat pada akaun, jadi guna akaun yang sama di phone. Jika skill tidak muncul di phone, minta dia kemas kini app.

## 1. /i-have-adhd

- **Ikut post:** jawapan terus. Tiada "great question!". Langkah bernombor. Habis.
- **Repo:** `ayghri/i-have-adhd` · MIT · ~68k bintang · aktif (kemas kini Dis 2026)
- **Apa sebenarnya:** 10 peraturan output: mula dengan tindakan seterusnya, nombor setiap langkah, tamat dengan satu langkah konkrit, buang cerita sampingan, senarai maksimum 5, tiada mukadimah, tiada ringkasan semula, tiada penutup. Tak perlu ada ADHD untuk guna.
- **Claude Code:**
  ```
  claude plugin marketplace add ayghri/i-have-adhd
  claude plugin install i-have-adhd@i-have-adhd
  ```
- **App Claude:** muat naik ZIP folder `skills/i-have-adhd/`.
- **Nota bisnes kecil:** paling ringan dan kesan terus nampak. Boleh cuba terus tanpa pasang (Mod A dalam MOD-CUBA-TERUS.md).

## 2. /prompt-master

- **Ikut post:** cakap nak apa, dia tulis prompt untuk AI lain. Midjourney, Cursor. Sekali cuba terus jadi.
- **Repo:** `nidhinjs/prompt-master` · MIT · ~17k bintang · aktif
- **Apa sebenarnya:** tulis prompt yang tepat untuk tool AI tertentu (ChatGPT, Gemini, Cursor, Claude Code, Lovable, Midjourney, Stable Diffusion, Sora, Runway, ElevenLabs, Zapier, Make dan lain-lain) supaya tak perlu ulang prompt banyak kali. Prinsipnya: prompt terbaik bukan yang paling panjang, tapi yang setiap perkataannya ada fungsi.
- **App Claude (cara yang repo cadangkan):** muat turun repo sebagai ZIP, kemudian upload sebagai skill.
- **Claude Code:**
  ```
  mkdir -p ~/.claude/skills
  git clone https://github.com/nidhinjs/prompt-master.git ~/.claude/skills/prompt-master
  ```
- **Contoh guna:** "Tulis prompt Midjourney untuk gambar produk kek coklat atas meja kayu, cahaya pagi."
- **Nota bisnes kecil:** berguna untuk servis video dan design (prompt gambar dan video AI). Boleh cuba terus (Mod B).

## 3. /unslop

- **Ikut post:** design yang nampak "AI sangat" tu, dia betulkan. Jadi ada character.
- **Repo:** `heydamir/unslop` · CC-BY-4.0 · ~34k bintang · aktif
- **Apa sebenarnya:** cari dulu tanda "slop" (gradient ungu, glow, label emoji, copy menjerit, jarak tak sekata), tetapkan hala tuju ikut produk, kemudian baiki skrin satu pusingan demi satu pusingan macam designer buat semakan. Jalan pada Next.js, React, Vue, Svelte, Tailwind, HTML biasa, malah laman live dari link.
- **Claude Code:**
  ```
  claude plugin install unslop --marketplace heydamir/unslop
  ```
  Versi Claude Code lama:
  ```
  claude plugin marketplace add heydamir/unslop
  claude plugin install unslop@heydamir
  ```
  Kemudian buka sesi baru atau jalankan `/reload-plugins`.
- **Nota bisnes kecil:** sesuai untuk servis website dengan payment gateway, supaya laman klien tak nampak macam template AI. Lesen CC-BY-4.0: beri kredit jika edar semula skill itu. Boleh cuba terus (Mod C).

## 4. /obsidian-markdown

- **Ikut post:** dibuat oleh Obsidian sendiri. Claude baca, tulis, susun vault kau.
- **Repo:** `obsidianmd/obsidian-skills` · MIT · ~60k bintang · aktif. (Dahulu di `kepano/obsidian-skills`; kepano ialah CEO Obsidian.)
- **Apa sebenarnya:** set skill untuk format Obsidian: Markdown Obsidian (wikilink, callout, properties), Bases, JSON Canvas dan CLI Obsidian.
- **App Claude:** tambah "Obsidian" dari direktori plugin rasmi Claude.
- **Claude Code:**
  ```
  claude plugin marketplace add obsidianmd/obsidian-skills
  claude plugin install obsidian@obsidian-skills
  ```
- **Nota bisnes kecil:** hanya berguna jika pengguna memang simpan nota dalam Obsidian. Jika tidak, langkau.

## 5. marketingskills

- **Ikut post:** 53 skill marketing, satu kali pasang. Copywriting, SEO, ads, pricing.
- **Repo:** `coreyhaines31/marketingskills` · MIT · ~69k bintang · aktif. Oleh Corey Haines.
- **Apa sebenarnya:** koleksi skill marketing: CRO, copywriting, SEO, analytics, growth, pricing dan lain-lain. Bilangan skill bertambah dari semasa ke semasa; semak senarai dalam README dan jangan janji angka tepat.
- **Claude Code (plugin):**
  ```
  /plugin marketplace add coreyhaines31/marketingskills
  /plugin install marketing-skills
  ```
  Atau pilih skill tertentu (perlu Node.js):
  ```
  npx skills add coreyhaines31/marketingskills -a claude-code
  ```
- **Nota bisnes kecil:** contoh dan andaian dalam skill ini kebanyakannya untuk SaaS dan pasaran Barat. Untuk iklan Meta pelanggan Malaysia, guna bersama skill SASS ONE `iklan-video-meta`, dan sesuaikan bahasa serta harga ke pasaran tempatan.

## 6. /brag

- **Ikut post:** satu arahan, video. Benda yang kau build terus jadi video launch, siap muzik, siap motion.
- **Repo:** `latent-spaces/brag` · MIT · ~25k bintang · aktif. Dikuasakan oleh Hyperframes.
- **Apa sebenarnya:** jalankan `/brag` dalam folder projek, ia hasilkan video launch pendek dengan muzik, motion dan teks untuk dikongsi. Ada juga `/brag-slim`. Ada versi web (letsbrag.app) yang hanya perlukan link laman.
- **Claude Code:**
  ```
  /plugin marketplace add latent-spaces/brag
  /plugin install brag@brag
  ```
  Kemudian jalankan `/brag` dalam mana-mana projek.
- **Nota bisnes kecil:** sesuai untuk tunjuk hasil website klien atau produk digital sendiri (contoh: kit, ebook) dalam bentuk video. Guna banyak token; cuba pada projek kecil dahulu. Hanya untuk Claude Code (atau agent lain), bukan app Claude biasa.

## 7. /understand

- **Ikut post:** code berselerak? Dia jadikan peta. Kau boleh search, boleh tanya.
- **Repo:** `KnowifyLab/Understand-Anything` · MIT · ~98k bintang · aktif. (Dahulu di bawah nama lain; ikut repo ini.)
- **Apa sebenarnya:** imbas projek dan bina knowledge graph interaktif (fail, fungsi, kebergantungan) yang boleh diterokai, dicari dan ditanya. Graf disimpan dalam folder projek (`.ua/`).
- **Claude Code:**
  ```
  /plugin marketplace add KnowifyLab/Understand-Anything
  /plugin install understand-anything
  ```
  Kemudian jalankan `/understand` dalam folder projek.
- **Nota bisnes kecil:** untuk orang yang mewarisi atau membina projek kod besar (contoh: sistem AI Sales Employee). Larian pertama guna banyak token. Tidak perlu untuk pemilik bisnes bukan teknikal.

## 8. /planning-with-files

- **Ikut post:** kerja panjang selalu hilang track. Skill ni simpan plan dalam fail. /clear pun tak hilang.
- **Repo:** `OthmanAdi/planning-with-files` · MIT · ~29k bintang · aktif
- **Apa sebenarnya:** simpan kerja dalam 3 fail Markdown dalam projek: `task_plan.md` (matlamat, kekangan, langkah seterusnya), `findings.md` (keputusan dan sebabnya), `progress.md` (apa yang sudah dijalankan, gagal, dan disemak). Selepas /clear atau sesi baru, agent baca fail itu dan sambung.
- **Claude Code (perlu Node.js):**
  ```
  npx skills add OthmanAdi/planning-with-files --skill planning-with-files -g
  ```
  Selepas pasang cara ini, minta Claude "guna planning-with-files untuk tugas ini" atau taip `/planning-with-files`.
  Repo juga ada plugin Claude Code dengan arahan `/planning-with-files:plan` (mula atau sambung) dan `/planning-with-files:status` (semak). Arahan pasang plugin ada dalam README repo, bahagian pemasangan ikut host.
- **Nota bisnes kecil:** sangat sesuai untuk projek klien yang ambil beberapa hari. Boleh cuba terus (Mod D).

## 9. /mem-search

- **Ikut post:** dia ingat semua kerja kau, setiap sesi. Tak payah terang balik dari kosong.
- **Repo:** `thedotmack/claude-mem` · Apache-2.0 · ~124k bintang · aktif. `/mem-search` ialah skill di dalam plugin ini.
- **Apa sebenarnya:** rakam apa yang agent buat dalam setiap sesi, mampatkan, dan masukkan konteks itu ke sesi baru. mem-search mencari sejarah projek dalam 3 langkah (indeks, garis masa, butiran) supaya token hanya dibelanjakan pada apa yang dibuka.
- **Claude Code:**
  ```
  /plugin marketplace add thedotmack/claude-mem
  /plugin install claude-mem
  ```
  Atau pemasang penuh (perlu Node.js): `npx claude-mem install`. Mulakan semula Claude Code selepas pasang. Jangan guna `npm install -g claude-mem`; itu library sahaja.
- **Nota bisnes kecil:** berguna jika guna Claude Code setiap hari. Privasi: ia simpan rekod sesi di komputer; elak masukkan data sensitif klien, dan baca tetapan sebelum hidupkan ciri kongsi pasukan. App Claude biasa sudah ada memori sendiri, jadi skill ini untuk Claude Code.

## 10. /skill-creator

- **Ikut post:** yang ni paling gila. Skill dari Anthropic. Claude buat skill baru sendiri. Karusel tu pun dibuat guna skill dia.
- **Repo:** `anthropics/skills` (folder `skills/skill-creator`) · lesen ikut folder · ~213k bintang · repo rasmi Anthropic
- **Apa sebenarnya:** bantu Claude merancang, menulis, menguji dan memperbaiki skill baru (SKILL.md dan fail sokongan) daripada kerja yang anda terangkan.
- **App Claude:** skill contoh Anthropic sudah tersedia untuk pelan berbayar; minta Claude "guna skill-creator untuk bina skill ...". Jika tidak muncul, semak Customize → Skills.
- **Claude Code:**
  ```
  /plugin marketplace add anthropics/skills
  /plugin install example-skills@anthropic-agent-skills
  ```
- **Nota bisnes kecil:** paling berbaloi. Setiap kerja yang anda ulang (balas DM, buat proposal, laporan klien) boleh jadi skill sendiri. Repo `sass-skills` ini pun koleksi skill sebegitu. Lihat Mod E.
