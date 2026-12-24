# Pemutar Video

Aplikasi pemutar video lokal **100% offline** untuk Android. Bersih tanpa iklan, tanpa login, dan tanpa izin internet.

## Fitur Utama

### 1. Halaman Utama & Pencarian
- **Tab Semua video / Folder**: Lihat seluruh video sekaligus atau dikelompokkan berdasarkan folder penyimpanan.
- **Pencarian langsung (`Cari video...`)**: Filter cepat berdasarkan judul, nama folder, dan codec secara *real-time*.
- **Tambah Video Lokal (`+`)**: Pilih file video langsung dari penyimpanan perangkat untuk segera diputar.
- **Navigasi Folder**: Buka isi folder dan kembali ke daftar folder dengan tombol `← Semua Folder`.
- **Indikator Resume Playback**: Garis progres di bawah item video yang belum selesai ditonton.

### 2. Menu Setelan Tampilan (Bottom Sheet)
- **Header `✕` / Setelan / `✓`**: Batalkan atau simpan perubahan tampilan secara instan.
- **Mode tampilan**: Pilih antara **Semua video** atau **Folder**.
- **Susunan**: Ganti tata letak antara **Daftar** (list) dan **Kisi** (grid 2 kolom).
- **Urut per**: Urutkan berdasarkan **Tanggal**, **Nama**, **Ukuran**, atau **Durasi**. Ketuk ulang opsi yang aktif untuk membalik urutan (*ascending/descending*).
- Semua preferensi tampilan tersimpan secara lokal di perangkat (`view_settings.json`).

### 3. Pemutar Video (Player Overlay)
- **Top Bar**: Tombol kembali (`←`), judul video, dan indikator Loop A–B saat aktif.
- **Gestur Layar**:
  - Geser vertikal sisi kiri: atur kecerahan.
  - Geser vertikal sisi kanan: atur volume.
  - Ketuk dua kali kiri/kanan: mundur/maju 10 detik.
  - Ketuk sekali: tampilkan atau sembunyikan kontrol.
- **Baris Kontrol Cepat**:
  - **PiP / Jendela Pop-up**
  - **Rasio Aspek** (`Fit`, `Fill`, `Stretch`)
  - **Audio / Mute**
  - **Loop A→B** (ketuk 1 = titik A, ketuk 2 = titik B & ulang otomatis, ketuk 3 = matikan loop)
  - **Menu Lainnya (`⋮`)** untuk membuka menu fitur pemutar
- **Baris Kontrol Bawah**:
  - **Kunci layar** (mengunci sentuhan hingga tombol buka kunci ditekan)
  - **Play / Pause**
  - **Video berikutnya**
  - **Kecepatan putar** (`0.5x`, `0.75x`, `1.0x`, `1.25x`, `1.5x`, `2.0x`)
  - **Rotasi layar** (Portrait / Landscape)
- **Resume Playback**: Posisi terakhir tontonan tersimpan otomatis secara lokal (`playback_history.json`).

### 4. Menu Fitur Pemutar (Dark Bottom Sheet)
- **Daftar putar**: Pilih dan berpindah ke video lain tanpa keluar dari pemutar.
- **Berbagi**: Bagikan atau salin informasi file video.
- **Trek audio**: Lihat/pilih trek audio yang tersedia serta kontrol bisukan/volume cepat.
- **Proyeksi**: Dukungan pemutaran jarak jauh ke perangkat eksternal (jika tersedia).
- **Info**: Detail lengkap file (nama, folder, ukuran, durasi, resolusi, codec, posisi terakhir).
- **Pemutaran di latar belakang**: Aktifkan atau matikan mode pemutaran audio di latar belakang.
- **Slider Volume & Kecerahan**: Pengaturan langsung secara *real-time*.
- **Mode pemutaran**: Ulang semua, Ulang satu, Acak (*Shuffle*), dan Putar sekali (*Sequential*).
- **Tampilkan notch**: Atur tampilan *edge-to-edge* atau area aman layar (*notch*).

### 5. Privasi & Offline
- **100% Offline**: Tidak meminta izin `INTERNET` sama sekali.
- **Tanpa Iklan & Pelacakan**: Bebas SDK iklan, analitik, dan tidak memerlukan akun/login.
- **Data Lokal**: Seluruh pengaturan dan riwayat tontonan disimpan langsung di penyimpanan perangkat.
