# Katalog 10 repo ganti langganan

Senarai dan huraian ikut post Threads @dede.wrnto (Dis 2026). Bintang, lesen dan tarikh kemas kini disemak oleh SASS ONE di GitHub pada **27 Dis 2026**. Angka ini cepat berubah, jadi semak semula sebelum menyebutnya kepada pengguna.

## Jadual ringkas

| # | Repo | Ganti apa | Lesen (GitHub) | Bintang (27 Dis 2026) |
|---|---|---|---|---|
| 1 | Freefall | OpenAI Skydive (agent suara yang klik dan taip di skrin) | MIT | ~44.7rb |
| 2 | VoiceStudio | ElevenLabs (klon suara, dubbing, audiobook) | App AGPL-3.0; model lalai bukan komersial | ~136rb |
| 3 | OpenWhispr | Wispr Flow (cakap jadi teks) | MIT | ~14.2rb |
| 4 | Cap | Loom (rakam skrin + kamera, kongsi link) | Tidak jelas (NOASSERTION), baca fail lesen | ~27.2rb |
| 5 | anarlog | Granola (nota mesyuarat AI tanpa bot) | MIT | ~14.7rb |
| 6 | jcode | Claude Code (agent coding di terminal) | MIT | ~24.2rb |
| 7 | reverse-api-engineer | API rasmi yang tiada (tukar website jadi API) | MIT | ~13.2rb |
| 8 | PaperOrchestra | Penulis kertas kajian (5 agent tulis paper LaTeX) | Apache-2.0 | ~8.4rb |
| 9 | hire-your-mck | Perunding gaya McKinsey (deck PowerPoint) | MIT | ~2.2rb |
| 10 | fastsh | Penjimat token Claude Code di Windows | MIT | ~2.9rb |

Semua 10 repo aktif (ada kemas kini dalam minggu 20 hingga 27 Dis 2026) dan tiada yang diarkibkan.

## Butiran

### 1. Freefall
- **Repo:** github.com/walidboulanouar/freefall · laman: freefall.run
- **Apa:** Anda bercakap, ia klik dan menaip di skrin untuk anda. Boleh guna Claude, GPT, Gemini atau model lokal.
- **Ganti:** OpenAI Skydive. Menurut post, Skydive perlukan ChatGPT Pro $100 sebulan. Semak harga semasa sebelum sebut.
- **Sistem:** Post sebut Mac, Windows, Linux. Deskripsi repo menekankan macOS. Semak Releases untuk sistem anda.
- **Untuk bisnes kecil:** kerja admin berulang di skrin (isi borang, salin data). Uji dalam mod cuba dahulu.

### 2. VoiceStudio
- **Repo:** github.com/debpalash/VoiceStudio · laman: voicestudio.sh
- **Apa:** Klon suara, reka suara, dubbing video, transkripsi dan audiobook dalam 646 bahasa. Semua jalan di laptop sendiri, jadi rakaman suara tidak dimuat naik.
- **Ganti:** ElevenLabs.
- **Amaran lesen (penting untuk kerja klien):** App berlesen AGPL-3.0, tapi model suara ada lesen sendiri. Menurut README dan inventori model repo (disemak 27 Dis 2026), model lalai OmniVoice ialah CC-BY-NC (bukan komersial), dan tiada model dalam senarai yang disahkan untuk kegunaan komersial lagi. Jadi untuk voice over iklan klien berbayar, VoiceStudio belum sesuai; guna perkhidmatan berbayar yang beri lesen komersial (contoh ElevenLabs Starter ke atas). Untuk ujian dalaman atau projek bukan komersial, boleh cuba. Klon suara hanya dengan izin.
- **Cloud:** Ada imej Docker (CPU, NVIDIA CUDA, AMD ROCm). Tanpa GPU ia boleh jalan, tapi menurut docs repo 10 hingga 50 kali lebih lambat. Mesin rujukan mereka ada RAM 16 GB.
- **Perlu:** sebaiknya GPU Nvidia atau cip Apple. Boleh jalan dengan CPU sahaja, tapi sangat perlahan.
- **Untuk bisnes kecil:** suara latar video iklan dan konten, dubbing ke bahasa lain.

### 3. OpenWhispr
- **Repo:** github.com/OpenWhispr/openwhispr · laman: openwhispr.com
- **Apa:** Cakap, terus jadi teks dalam mana-mana app. Model Whisper atau Parakeet jalan tanpa internet, jadi suara tidak dimuat naik. Boleh juga guna model awan dengan API key sendiri.
- **Ganti:** Wispr Flow. Menurut post, Wispr Flow Pro $15 sebulan.
- **Sistem:** Mac, Windows, Linux.
- **Untuk bisnes kecil:** taip mesej pelanggan, caption dan draf email dengan suara.

### 4. Cap
- **Repo:** github.com/CapSoftware/Cap · laman: cap.so
- **Apa:** Rakam skrin dan kamera, link terus boleh dikongsi. Boleh self-host supaya video disimpan di server sendiri.
- **Ganti:** Loom.
- **Sistem:** Mac dan Windows.
- **Amaran:** GitHub tidak dapat kenal pasti lesennya (NOASSERTION). Baca fail LICENSE dalam repo sebelum guna untuk kerja klien.
- **Untuk bisnes kecil:** video tutorial untuk klien, laporan iklan bulanan dalam bentuk video.

### 5. anarlog
- **Repo:** github.com/fastrepl/anarlog · laman: anarlog.so
- **Apa:** Catat mesyuarat tanpa bot masuk ke call. Audio dan nota disimpan di laptop. AI boleh guna model lokal atau API key sendiri.
- **Ganti:** Granola.
- **Untuk bisnes kecil:** nota dan langkah seterusnya selepas call dengan klien. Beritahu peserta bahawa mesyuarat dirakam.

### 6. jcode
- **Repo:** github.com/1jehuang/jcode · laman: jcode.sh
- **Apa:** Agent coding di terminal, ditulis dalam Rust. Pasukan jcode mendakwa 20x lebih jimat RAM berbanding Claude Code (dakwaan mereka, belum diuji bebas), jadi banyak agent boleh jalan serentak di satu laptop.
- **Ganti:** Claude Code sebagai "harness". Anda masih perlukan model AI (API key atau langganan model).
- **Untuk bisnes kecil:** hanya jika anda sudah selesa dengan terminal.

### 7. reverse-api-engineer
- **Repo:** github.com/kalil0321/reverse-api-engineer · laman: reverseapi.dev
- **Apa:** Buka laman web, ia rekod semua permintaan di belakang tabir, kemudian tulis klien API siap guna. Berguna untuk ambil data dari laman yang tiada API rasmi. Berfungsi bersama Claude Code, Codex, Cursor dan OpenCode.
- **Amaran:** Hanya data awam yang dibenarkan. Hormati terma laman, jangan guna pada data di sebalik log masuk orang lain atau untuk memintas paywall.
- **Untuk bisnes kecil:** pantau harga pesaing atau senarai produk awam.

### 8. PaperOrchestra
- **Repo:** github.com/google-research/paper-orchestra
- **Apa:** Projek open source Google Cloud AI Research. Beri idea kasar dan catatan eksperimen, lima agent AI tulis kertas kajian lengkap dalam LaTeX. Setiap sitasi disemak dengan Semantic Scholar supaya tidak direka.
- **Untuk bisnes kecil:** jarang perlu. Lebih sesuai untuk penyelidik dan pelajar pasca siswazah. Penulis tetap bertanggungjawab menyemak isi.

### 9. hire-your-mck
- **Repo:** github.com/brianlee0113/hire-your-mck
- **Apa:** Skill Claude oleh bekas perunding McKinsey (tiada kaitan rasmi dengan McKinsey & Company). Beri soalan bisnes, keluar deck PowerPoint gaya McKinsey. Carta boleh diedit, sumber setiap angka dalam Excel, data kosong ditandakan "?".
- **Untuk bisnes kecil:** deck cadangan untuk klien, laporan suku tahun. Semak semua angka sebelum hantar.

### 10. fastsh
- **Repo:** github.com/QwinkleTee/fastsh
- **Apa:** Untuk pengguna Claude Code di Windows. Satu fail .exe untuk agent jalankan arahan, lengkap dengan MCP server dan papan pemuka token yang dijimatkan.
- **Sistem:** Windows 10 dan 11 sahaja.
- **Untuk bisnes kecil:** hanya jika anda guna Claude Code di Windows dan mahu kurangkan penggunaan token.

## Padanan pantas ikut keperluan

| Pengguna kata | Cadang |
|---|---|
| "Nak taip guna suara" | OpenWhispr |
| "Nak voice over / dubbing video" | VoiceStudio |
| "Nak rakam skrin untuk klien" | Cap |
| "Nak nota meeting automatik" | anarlog |
| "Nak AI buat kerja klik-klik di komputer" | Freefall |
| "Nak buat deck pembentangan" | hire-your-mck |
| "Nak ambil data dari website" | reverse-api-engineer |
| "Nak jimat token Claude Code di Windows" | fastsh |
| "Nak agent coding yang ringan" | jcode |
| "Nak tulis kertas kajian" | PaperOrchestra |
