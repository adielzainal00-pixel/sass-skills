# Semakan 6 perkara sebelum pasang repo GitHub

Analogi: macam beli kereta terpakai. Kereta percuma pun, anda tetap periksa enjin, geran dan siapa yang servis.

Semak di halaman repo itu sendiri pada hari ini. Laporkan setiap perkara dalam satu baris.

1. **Repo asal.** Pastikan nama pemilik dan repo betul (bukan salinan atau fork tiruan). Muat turun hanya dari repo itu, halaman Releases, atau laman rasmi yang dipautkan dalam README.
2. **Masih dijaga?** Lihat tarikh commit atau release terakhir (dari API carian GitHub, guna medan `pushed_at`), dan sama ada repo diarkibkan. Kemas kini dalam 3 bulan lepas dikira aktif. Lebih 6 bulan tanpa kemas kini, beri amaran.
3. **Lesen.** Ikut peraturan lesen dalam SKILL.md (bahagian Peraturan keselamatan): beza antara guna tool untuk hasilkan kerja dengan jadikan tool itu servis.
4. **Sistem dan keperluan.** Sokong Mac, Windows atau Linux? Perlu GPU, Python, Docker, terminal atau API key berbayar? Ada pemasang siap (.dmg, .exe) di Releases? Jika README atau Releases tidak dapat dibaca, tulis "belum disemak" dan tawarkan untuk semak, jangan teka. Jika repo sebut GPU (CUDA, MLX), beritahu bahawa laptop biasa tanpa GPU mungkin terlalu perlahan, dan tunjuk cara semak GPU (Windows: Task Manager > Performance > GPU).
5. **Privasi dan akses.** Data disimpan di mana (laptop atau awan)? Apa yang boleh ia sentuh (skrin, fail, terminal, akaun)? Untuk agent yang mengawal komputer, mula dengan mod cuba atau kebenaran terhad.
6. **Kos sebenar.** Langganan yang dijimatkan (semak harga semasa) tolak kos API key, masa pasang, dan masa menyelenggara. Jika kos masa lebih tinggi daripada langganan, katakan begitu dengan jujur.

## Format laporan

```
Repo: <pemilik>/<nama> (disemak <tarikh>)
1. Asal: ya / tidak pasti
2. Dijaga: kemas kini terakhir <tarikh>, diarkib: ya/tidak
3. Lesen: <lesen> → <boleh guna komersial? ya / baca dulu>
4. Sistem: <Mac/Windows/Linux>, perlu <GPU/API key/terminal>, pemasang siap: ya/tidak
5. Privasi: data di <laptop/awan>, akses ke <skrin/fail/terminal>
6. Kos: jimat ~<harga langganan>/bulan, kos lain <API key/masa>
Keputusan: Pasang / Cuba dulu / Elak, dengan satu sebab.
```
