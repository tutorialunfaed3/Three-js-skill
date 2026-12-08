# Pola Three.js siap pakai

Resep singkat untuk kebutuhan yang paling sering muncul. Semua pola mengasumsikan fondasi dari SKILL.md sudah terpasang.

## Penampil benda (object viewer)

- Pusatkan benda di titik asal, kamera pada jarak sekitar 3 kali ukuran benda, target kontrol di tengah benda.
- Nyalakan autoRotate pelan, berhenti saat pengguna menyeret, lanjut lagi setelah 3 detik diam.
- Tambahkan alas lingkaran tipis di bawah benda dan bayangan lembut supaya benda terasa menapak.
- Sediakan tombol warna bila benda punya varian, dan panel info kecil berisi nama serta satu fakta benda.
- Cocok untuk pratinjau produk, topik Reel, dan hadiah digital.

## Benda berputar dari profil (lathe)

- Susun titik profil `Vector2(x, y)` dari pangkal (x kecil) ke bibir (x besar) dengan kurva eksponensial agar corong terlihat mulus.
- Tambahkan `TorusGeometry` di bibir untuk lis, silinder pendek untuk pangkal, dan kotak atau silinder untuk unit tambahan seperti driver.
- Material logam berwarna: `metalness 0.85`, `roughness 0.3`, warna dasar sesuai benda.
- Cocok untuk corong speaker, vas, gelas, lampu gantung, dan botol.

## Ruangan atau kantor 3D

- Bangun lantai dari bidang besar, dinding rendah dari kotak tipis, dan perabot dari kotak serta silinder sederhana per divisi atau ruangan.
- Beri tiap ruangan warna lantai berbeda dan label HTML yang mengikuti posisi ruangan.
- Batasi kamera agar tidak menembus dinding dengan `maxPolarAngle` di bawah 90 derajat dan jarak maksimum secukupnya.
- Klik ruangan membuka panel berisi anggota atau isi ruangan itu lewat Raycaster.
- Cocok untuk versi 3D Kantor Digital dan denah interaktif.

## Latar partikel dan bintang

- Buat `BufferGeometry` berisi titik acak, tampilkan dengan `PointsMaterial` ukuran kecil dan transparan.
- Gerakkan titik perlahan ke atas atau memutar kelompoknya untuk efek melayang.
- Batasi jumlah titik di bawah 2000 untuk HP.
- Cocok untuk latar ucapan, layar pembuka, dan suasana luar angkasa.

## Putaran meja putar untuk bahan video

- Matikan kontrol pengguna, putar benda tepat 360 derajat dalam durasi tetap, misalnya 8 detik, dengan kamera diam.
- Pakai latar polos satu warna dan cahaya rata supaya hasil rekaman mudah diedit.
- Rekam kanvas dengan `canvas.captureStream()` dan `MediaRecorder` bila pengguna butuh berkas video langsung dari browser.
- Cocok untuk stok footage benda berputar dan thumbnail bergerak.

## Klik bagian benda

- Simpan daftar mesh yang bisa diklik beserta data infonya di `mesh.userData`.
- Pada peristiwa klik atau sentuh, raycast dari posisi penunjuk, ambil mesh pertama yang kena, lalu tampilkan infonya di panel HTML.
- Sorot mesh terpilih dengan mengubah `emissive` materialnya sebentar.
- Cocok untuk anatomi benda, peta interaktif, dan kuis tebak bagian.
