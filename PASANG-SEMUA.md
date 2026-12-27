# Pasang semua skill SASS ONE

Repo ini ada 8 skill dalam marketplace `sass-one`. Tiada satu pakej yang gabung semua, jadi pasang satu per satu. Cara paling mudah: salin mesej di bawah dan tampal dalam Claude Code di laptop.

## Mesej untuk Claude Code (salin semua)

```
Tolong pasang atau kemas kini SEMUA skill dari marketplace sass-one (repo GitHub adielzainal00-pixel/sass-skills).

1. Jalankan `claude plugin marketplace list`. Kalau sass-one tiada, jalankan `claude plugin marketplace add adielzainal00-pixel/sass-skills`. Kalau dah ada, jalankan `claude plugin marketplace update sass-one`.
2. Baca senarai plugin terkini dari https://raw.githubusercontent.com/adielzainal00-pixel/sass-skills/main/.claude-plugin/marketplace.json (medan "plugins" > "name"). Jangan guna senarai lama, sebab skill baru selalu ditambah.
3. Untuk setiap plugin: kalau belum dipasang, jalankan `claude plugin install <nama>@sass-one`. Kalau dah dipasang, jalankan `claude plugin update <nama>@sass-one`. Kalau arahan `update` tiada dalam versi Claude Code ini, jalankan semula `install`.
4. Bila siap, tunjuk jadual ringkas: nama skill, versi, berjaya atau gagal. Kalau ada yang gagal, tunjuk mesej ralat penuh. Jangan teka.
5. Ingatkan saya tutup dan buka sesi Claude Code baru supaya skill aktif.
```

## Kalau nak taip sendiri

```
claude plugin marketplace add adielzainal00-pixel/sass-skills
claude plugin marketplace update sass-one
claude plugin install iklan-video-meta@sass-one
claude plugin install lead-gen-master@sass-one
claude plugin install balas-komen-kokom@sass-one
claude plugin install rakan-fikir@sass-one
claude plugin install repo-ganti-langganan@sass-one
claude plugin install skill-wajib-cuba@sass-one
claude plugin install mod-founder@sass-one
claude plugin install gaya-kerja-boris@sass-one
```
Kalau marketplace dah ada, baris pertama akan beri amaran. Itu tak apa, teruskan.

## Senarai skill dan contoh guna

| Skill | Apa dia buat | Contoh suruh |
|---|---|---|
| `iklan-video-meta` | Iklan video FB/IG dari brief hingga skrip, storyboard dan ad copy | "Saya ada kedai kek di Kajang, nak iklan video IG untuk dapat order WhatsApp." |
| `lead-gen-master` | Cari prospek B2B Malaysia, gred A/B/C, simpan dalam CSV | "Cari 10 klinik gigi di Shah Alam." |
| `balas-komen-kokom` | Balas komen Threads/IG gaya santai, plus tips edit video dengan AI | "Draf reply untuk komen ni: berapa harga setup iklan?" |
| `rakan-fikir` | 10 mod untuk uji idea, banding pilihan, rancang dan belajar | "Ruthless Critic: saya nak naikkan harga Setup Siap Meta Ads ke RM497." |
| `repo-ganti-langganan` | Cari repo GitHub percuma ganti app berbayar, semak lesen dan kos | "Saya bayar Loom tiap bulan, guna Windows. Ada repo percuma ganti?" |
| `skill-wajib-cuba` | 10 skill Claude yang berbaloi dicuba, dan 5 mod cuba terus | "Guna mod E. Jadikan cara saya balas DM pelanggan sebagai skill." |
| `mod-founder` | Claude fikir macam founder: uji model bisnes, keputusan sukar | "Mod Founder 3. Patut saya naikkan harga pakej dari RM177 ke RM247 bulan depan?" |
| `gaya-kerja-boris` | 12 tips pencipta Claude Code, audit cara anda guna Claude | "Audit cara saya guna Claude Code dan cadang 3 perubahan." |

Butiran setiap skill ada dalam [README](README.md).
