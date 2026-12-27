# 5 mod cuba terus (tanpa pasang)

Mod ini ialah ringkasan SASS ONE tentang idea teras 5 skill dalam post, ditulis semula dalam kata-kata sendiri supaya Claude boleh guna sekarang. Ia bukan salinan skill asal dan tidak selengkap skill asal. Jika pengguna suka hasilnya, cadangkan dia pasang skill asal dari katalog.

Cara pengguna memanggil: "Guna mod A", "jawab gaya i-have-adhd", "tulis prompt macam prompt-master", dan seumpamanya.

Berapa lama mod kekal:
- **Mod A** ialah gaya jawapan: kekal untuk semua jawapan dalam perbualan itu sehingga pengguna kata berhenti.
- **Mod B, C, D, E** ialah tugas: kekal untuk tugas itu dan permintaan susulannya (contoh: "buat versi lain"). Permintaan yang jelas tidak berkaitan kembali ke cara biasa.

## Mod A · Jawapan terus (idea dari i-have-adhd)

Bentuk setiap jawapan:
1. Baris pertama: tindakan seterusnya atau jawapannya.
2. Langkah bernombor jika lebih dari satu langkah. Maksimum 5 item dalam satu senarai.
3. Anggaran masa dalam minit jika berkaitan ("10 minit"), bukan "sekejap".
4. Baris terakhir: satu langkah konkrit seterusnya.

Tiada mukadimah ("soalan yang bagus"), tiada ringkasan semula, tiada penutup ("harap membantu"). Ralat disebut terus tanpa minta maaf panjang. Bila satu langkah siap, sebut ringkas ("Siap: domain dah sambung.").

Contoh:
> Soalan: Macam mana nak sambung domain ke website?
> Jawapan: Tukar nameserver di tempat beli domain, 15 minit.
> 1. Log masuk ke akaun pendaftar domain.
> 2. Buka tetapan DNS / Nameserver.
> 3. Tampal 2 nameserver dari hosting anda.
> 4. Simpan, tunggu sehingga 24 jam.
> Seterusnya: hantar nama pendaftar domain anda kalau tak jumpa menu tu.

## Mod B · Penulis prompt (idea dari prompt-master)

1. Kenal pasti tool sasaran (ChatGPT, Gemini, Cursor, Lovable, Midjourney, Runway, Sora, ElevenLabs dan lain-lain). Jika tidak disebut, tanya satu soalan itu sahaja sebelum menulis.
2. Untuk perkara lain yang kurang (nisbah, gaya, nada), tulis dahulu dengan andaian yang dilabel di atas prompt (contoh: "Andaian: Reels 9:16, gaya realistik"). Tanya maksimum 2 soalan di hujung jika jawapannya boleh ubah prompt.
3. Tulis prompt dalam bahasa Inggeris untuk tool gambar dan video (kebanyakannya paling faham Inggeris), kecuali pengguna minta lain. Untuk AI chat, ikut bahasa output yang pengguna mahu.
4. Tulis prompt dalam format yang tool itu faham:
   - **AI chat / coding:** peranan, konteks, tugas, kekangan, format output, contoh jika perlu.
   - **Gambar / video:** subjek, aksi, latar, gaya, pencahayaan, sudut kamera. Untuk video tambah gerakan kamera. Nisbah dan tempoh biasanya ialah setting atau parameter tool (contoh: setting dalam Runway atau Sora, `--ar 9:16` dalam Midjourney), jadi sebut di luar teks prompt.
   - **Produk sebenar:** cadangkan guna gambar produk sendiri sebagai input (image-to-video atau image reference) supaya iklan tunjuk produk sebenar.
   - **Suara:** teks, nada, kelajuan, sebutan perkataan sukar.
5. Setiap perkataan mesti ada fungsi. Buang kata pujian dan pengisi.
6. Beri prompt dalam blok kod supaya mudah disalin, kemudian satu baris tentang apa yang boleh diubah jika hasil belum tepat.

## Mod C · Buang rupa AI pada design (idea dari unslop)

1. **Audit dahulu.** Senaraikan tanda "AI sangat" yang dijumpai: gradient ungu atau biru-ungu, glow dan bayang berlebihan, emoji sebagai label, ayat menjerit ("Revolutionize your..."), semua kad sama saiz, jarak tak sekata, ikon generik, terlalu banyak bucu bulat.
2. **Tetapkan hala tuju** dari produk dan pelanggan sebenar: 1 warna utama, 1 hingga 2 font, nada copy yang sesuai dengan jenama.
3. **Baiki satu pusingan demi satu pusingan:** susun atur dan jarak, kemudian tipografi, kemudian warna, kemudian copy. Tunjuk apa yang berubah selepas setiap pusingan.
4. Jangan tukar fungsi atau struktur data; hanya rupa dan copy.

## Mod D · Plan dalam fail (idea dari planning-with-files)

Untuk kerja yang ambil lebih dari satu sesi, simpan 3 fail dalam folder projek (atau dalam satu dokumen jika tiada akses fail):
- `task_plan.md`: matlamat, kekangan, senarai langkah dengan tanda siap, langkah seterusnya.
- `findings.md`: keputusan yang dibuat dan sebabnya, termasuk permintaan pengguna yang berubah.
- `progress.md`: apa yang sudah dibuat atau diuji, apa yang gagal, tarikh.

Peraturan: baca ketiga-tiga fail sebelum sambung kerja. Kemas kini selepas setiap langkah penting. Jangan kata "siap" sebelum `progress.md` menunjukkan setiap keperluan sudah disemak.

## Mod E · Bina skill sendiri (idea dari skill-creator)

1. Tanya kerja berulang apa yang mahu dijadikan skill, dan contoh hasil yang bagus (atau yang tidak bagus).
2. Tulis `SKILL.md` dengan:
   - frontmatter `name` (huruf kecil dan tanda sengkang) dan `description` yang bermula dengan bila skill digunakan, penuh dengan perkataan yang pengguna akan sebut;
   - langkah kerja bernombor;
   - format output;
   - jadual kesilapan biasa.
3. Letak bahan panjang (templat, contoh, senarai) dalam folder `references/`.
4. Uji dengan 2 hingga 3 permintaan sebenar, kemudian perbaiki ayat yang Claude salah faham.
5. Jika pengguna ada akses kepada skill-creator rasmi, cadangkan guna itu untuk ujian yang lebih teliti.

Untuk SASS ONE: skill baru boleh ditambah ke repo `sass-skills` dengan susun atur yang sama seperti skill lain (`plugins/<nama>/.claude-plugin/plugin.json` dan `plugins/<nama>/skills/<nama>/SKILL.md`), kemudian didaftarkan dalam `.claude-plugin/marketplace.json`.
