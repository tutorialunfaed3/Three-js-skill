---
name: three_js
description: Build interactive 3D scenes with Three.js for object viewers, 3D office or product previews, animated backgrounds, and small browser games, delivered as an in-chat widget or a Muse space.
---

# Three.js — Adegan 3D Interaktif

Skill buatan bersama tuan murad dan Muse (8 Des 2026). Pakai skill ini untuk membangun adegan 3D interaktif di browser dengan Three.js, seperti penampil benda 3D yang bisa diputar, pratinjau produk atau kantor 3D, latar animasi, dan game kecil.

## Pilih permukaan tampilannya

- Pakai widget HTML di chat (`widget.create_html_widget`) untuk demo cepat satu benda atau satu adegan kecil yang cukup dilihat dan diputar di tempat.

- Pakai space Muse lewat skill artifact untuk pengalaman yang disimpan dan dibuka lagi, seperti kantor 3D, katalog produk 3D, atau game dengan skor dan data tersimpan.

- Pakai berkas HTML mandiri di folder project bila hasilnya akan diunggah ke hosting lain atau digabung ke situs yang sudah ada.

- Tanyakan satu hal sebelum membangun bila belum jelas, yaitu benda atau adegan apa yang mau ditampilkan dan apakah pengguna perlu memutar, mengklik, atau hanya menonton animasinya.

## Siapkan fondasi adegannya

- Muat Three.js lewat import map dengan versi terpaku dari CDN jsdelivr, misalnya `three` ke `https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js` dan `three/addons/` ke `https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/`, supaya `OrbitControls` dan loader lain bisa diimpor dengan nama pendek.

- Buat renderer dengan `antialias: true`, batasi `devicePixelRatio` maksimal 2, dan aktifkan `outputColorSpace = THREE.SRGBColorSpace` agar warna tidak pucat.

- Pasang kamera perspektif 40 sampai 50 derajat, arahkan ke pusat benda dengan `controls.target`, dan batasi jarak zoom `minDistance` dan `maxDistance` supaya pengguna tidak masuk ke dalam benda atau tersesat jauh.

- Tangani resize dengan memperbarui `camera.aspect`, `camera.updateProjectionMatrix()`, dan `renderer.setSize()` setiap ukuran wadah berubah, termasuk saat widget berubah lebar di HP.

- Nyalakan putaran otomatis yang pelan lewat `controls.autoRotate` dan matikan putaran itu begitu pengguna mulai menyeret, supaya benda tidak melawan tangan pengguna.

## Bangun bendanya

- Bentuk benda dari geometri bawaan sebelum mencari model luar, misalnya `BoxGeometry` dan `CylinderGeometry` untuk perabot, `SphereGeometry` untuk bola dan planet, `TubeGeometry` untuk pipa dan kabel melengkung.

- Pakai `LatheGeometry` untuk benda berputar seperti corong, vas, gelas, dan lampu, dengan titik profil dari pangkal ke bibir dan kurva membesar yang halus, lalu tambahkan cincin `TorusGeometry` untuk bibir atau lis karetnya.

- Pakai `ExtrudeGeometry` untuk bentuk datar berketebalan seperti logo, huruf, dan denah ruangan.

- Muat berkas GLTF atau GLB dengan `GLTFLoader` hanya bila pengguna menyediakan modelnya atau model bebas lisensi yang jelas sumbernya, lalu skala dan pusatkan model itu dengan `Box3` supaya selalu muat di kamera.

- Kelompokkan bagian benda dalam `THREE.Group` dan beri nama tiap bagian, supaya bagian itu mudah dianimasikan, disembunyikan, atau diklik terpisah.

## Atur cahaya dan material

- Pasang tiga lapis cahaya, yaitu `AmbientLight` atau `HemisphereLight` sebagai dasar, satu `DirectionalLight` utama dengan bayangan, dan satu cahaya pengisi dari arah berlawanan dengan intensitas lebih kecil.

- Pakai `MeshStandardMaterial` sebagai bawaan, dengan `metalness` tinggi dan `roughness` rendah untuk logam, `roughness` tinggi untuk plastik dan kayu, dan `transparent` hanya bila memang perlu tembus pandang.

- Tambahkan lingkungan pantulan sederhana dengan `RoomEnvironment` dari `three/addons/environments/RoomEnvironment.js` dan `PMREMGenerator` bila benda logam terlihat hitam atau datar.

- Batasi bayangan pada satu cahaya utama dan ukuran peta bayangan 1024 atau 2048, karena bayangan besar adalah penyebab paling umum adegan 3D tersendat di HP.

## Gerak dan interaksi

- Jalankan animasi dengan `requestAnimationFrame` dan `THREE.Clock`, dan gerakkan benda berdasarkan waktu berlalu, bukan berdasarkan jumlah frame, supaya kecepatan sama di layar 60 Hz dan 120 Hz.

- Pakai `OrbitControls` dengan `enableDamping` untuk putaran yang halus, dan panggil `controls.update()` di tiap frame.

- Pakai `Raycaster` untuk klik dan sentuh pada bagian benda, lalu tampilkan label atau info bagian itu di panel HTML di luar kanvas, bukan teks melayang yang sulit dibaca.

- Tampilkan label dengan elemen HTML yang diposisikan mengikuti proyeksi titik 3D ke layar, dan sembunyikan label yang berada di belakang benda.

- Beri tombol HTML sederhana untuk aksi yang sering diminta, misalnya putar otomatis, ganti warna, dan reset kamera.

## Jaga performa dan kerapian

- Pakai ulang geometri dan material yang sama untuk benda berulang, dan pakai `InstancedMesh` bila benda yang sama muncul puluhan kali, seperti kursi, pohon, atau bintang.

- Panggil `dispose()` pada geometri, material, dan tekstur saat adegan diganti atau ditutup, supaya memori GPU tidak bocor.

- Muat tekstur dengan ukuran seperlunya, umumnya maksimal 1024 piksel untuk benda kecil, dan pakai `texture.colorSpace = THREE.SRGBColorSpace` untuk tekstur warna.

- Sediakan teks cadangan dan pesan ramah bila WebGL tidak tersedia atau CDN gagal dimuat, supaya pengguna tidak menatap kotak kosong.

## Periksa dan kirim hasilnya

- Render adegan secara lokal lebih dulu dan ambil tangkapan layar untuk memeriksa benda benar-benar tampil, tidak hitam, tidak terpotong kamera, dan teks label terbaca.

- Periksa konsol browser untuk error impor atau tekstur yang gagal, lalu perbaiki sebelum hasil dikirim.

- Kirim widget dengan token sematnya di pesan yang sama, atau kirim space dengan tautannya, dan jelaskan cara memutar dan memperbesar adegannya dalam satu kalimat.

- Sebutkan batas yang masih ada dengan jujur, misalnya model masih bentuk dasar atau tekstur belum memakai foto asli.

## Pola siap pakai

- Baca `references/patterns.md` untuk resep penampil benda, kantor atau ruangan 3D, latar partikel, dan benda berputar untuk bahan video.

- Salin `templates/starter-scene.html` sebagai titik awal adegan baru, lalu ganti bagian pembangunan bendanya.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Three.js](https://threejs.org/) for the official documentation, examples, and API reference. Open the matching example page through `browser.browse` when a loader or control behaves unexpectedly, and verify the exact option names there before changing code.

- [Three.js examples](https://threejs.org/examples/) for runnable reference scenes. Carry the scene idea into the browser task, run the closest example, and note which geometry, material, and control settings produce the effect the user wants.

## Alternatives for better results

- Model the object from primitives and lathe profiles first when no model file exists. A clean stylized object that loads instantly beats a heavy downloaded model with unclear licensing.

- Render a short turntable capture of the 3D scene when the user needs video material. A slow full rotation with a plain background gives clean stock footage for editing.

- Drop to a 2.5D canvas or CSS transform scene when the device is very weak or the scene is mostly flat. It keeps the playful feel without WebGL cost.

skill github by: abdmurad
