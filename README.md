# Three.js Skill — Adegan 3D Interaktif

Skill Muse untuk membangun adegan 3D interaktif di browser dengan [Three.js](https://threejs.org/): penampil benda yang bisa diputar, pratinjau produk atau kantor 3D, latar animasi, dan bahan video meja putar.

Dibuat bersama tuan murad dan Muse (8 Des 2026). Ini skill kedua buatan bersama setelah [Auto Clipper](https://github.com/tutorialunfaed3/Auto-clipper-skill).

## Cara pakai

1. Pasang skill ini di Muse kamu (salin folder ini ke custom skills, atau minta Muse memasangnya dari tautan repositori ini).
2. Minta Muse membuatkan adegan 3D, misalnya: "buatkan penampil 3D corong speaker biru yang bisa diputar" atau "buatkan versi 3D kantor saya".
3. Muse mengikuti panduan di `SKILL.md`: memilih permukaan tampilan (widget chat, space, atau HTML mandiri), membangun benda dari geometri bawaan atau profil lathe, mengatur cahaya dan material, lalu memeriksa hasil render sebelum mengirimnya.

## Isi paket

- `SKILL.md` — panduan kerja utama skill.
- `references/patterns.md` — pola siap pakai: penampil benda, benda lathe, ruangan 3D, latar partikel, meja putar video, klik bagian benda.
- `templates/starter-scene.html` — templat adegan awal, tinggal ganti bendanya.
- `templates/demo-corong-3d.html` — demo corong speaker 3D yang bisa diputar, hasil uji pertama skill ini.

## Kebutuhan

- Browser modern dengan WebGL. Three.js dimuat dari CDN jsdelivr (versi terpaku 0.160.0), jadi tidak ada yang perlu dipasang.
- Untuk hasil terbaik di HP, skill ini membatasi resolusi render dan bayangan secara bawaan.

## Lisensi

MIT — bebas dipakai, diubah, dan dibagikan. Lihat `LICENSE`.

skill github by: abdmurad
