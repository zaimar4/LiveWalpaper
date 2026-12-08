# LiveWalpaper — Interactive HTML5 Desktop Wallpapers

Koleksi **live wallpaper interaktif berbasis HTML5 Canvas** yang ringan, berjalan mulus pada 60+ FPS, dan langsung merespons pergerakan serta klik kursor Anda. Seluruh wallpaper bersifat *self-contained* dalam satu file `.html` tanpa library atau aset eksternal tambahan.

---

## 1. Apa Itu Live Wallpaper?

**Live Wallpaper** adalah latar belakang desktop dinamis yang tidak sekadar menampilkan gambar diam (PNG/JPG), melainkan animasi *real-time* yang dapat merespons interaksi pengguna seperti gerakan mouse, sapuan kursor, maupun klik kiri.

Berbeda dari video wallpaper biasa yang hanya memutar rekaman berulang, live wallpaper berbasis **HTML5 Canvas** di repository ini:
- **Interaktif penuh dengan kursor** (mendorong partikel, menarik, meledakkan, atau membalik kartu 3D).
- **Ringan & hemat memori** (tanpa decode video berat, berukuran puluhan KB saja).
- **Dapat dikustomisasi langsung** (teks konstelasi, tema gradasi background, warna partikel, dan warna garis).
- **Lintas sistem operasi** (berjalan di Linux via Hidamari, Windows via Lively Wallpaper / Wallpaper Engine, maupun langsung di browser).

---

## 2. Preview & Fitur Tiap Live Wallpaper

### A. Constellation Text (`interactive-wallpaper.html`)

![Preview Constellation Live Wallpaper](assets/preview-constellation.png)

Partikel-partikel bintang konstelasi yang merakit diri membentuk tulisan **`z41m`** (atau teks kustom apa pun yang Anda ketik) dan terhubung oleh garis-garis bercahaya.

**Fitur & Interaksi:**
- **Hover Kursor**: Menggerakkan kursor melewati tulisan akan memecah dan mendorong partikel menjauh sebelum perlahan kembali menyatu.
- **Klik Kiri ke-1 (Mode Tarik / Tekanan)**: Memicu ledakan awal (*burst*) sekaligus mengaktifkan mode magnet — gerakkan kursor untuk mengumpulkan dan menarik partikel menumpuk di sekitar kursor.
- **Klik Kiri ke-2 (Mega-Explode)**: Melepas seluruh tekanan yang menumpuk menjadi ledakan *shockwave* besar ke seluruh layar, lalu partikel perlahan kembali menyusun kata semula.
- **Panel Customize (`● z41m | Customize` di atas tengah)**:
  - **Constellation Text**: Ubah tulisan partikel secara *live* (maks. 20 karakter; ukuran otomatis menyesuaikan lebar layar).
  - **6 Theme Templates (1-Click)**: `Cyber Sky`, `Aurora Mint`, `Nebula Pulse`, `Solar Ember`, `Mono Ice`, dan `Deep Aqua`.
  - **Background Gradient**: 6 preset gradasi atmosferik dengan *dual ambient nebula*.
  - **Stars & Lines**: Pengaturan warna bebas untuk **Particles** dan **Lines** lengkap dengan *quick swatches*, tombol **Reset Default**, serta tombol **`H`** untuk menyembunyikan/menampilkan UI dock.

---

### B. Black Grid Cards (`grid-cards-wallpaper.html`)

![Preview Grid Cards Live Wallpaper](assets/preview-grid-cards.png)

Layar penuh berwarna hitam matte (`#000000`) yang tersusun dari ratusan kotak kartu kecil ber-border halus. Menggunakan rendering Canvas berkecepatan tinggi dengan interpolasi kursor agar tidak ada kartu yang terlewat meski kursor digeser cepat.

**Fitur & Interaksi:**
- **Hover / Sapuan Kursor**: Kartu hitam berputar membuka dengan animasi flip 3D halus menjadi kartu putih ber-border dengan angka **`1`**, lalu otomatis menutup kembali setelah ~1,2 detik.
- **Border Glow**: Kartu di sekitar posisi kursor memancarkan pencahayaan border halus mengikuti pergerakan mouse.
- **Klik Kiri (Ripple Wave)**: Memicu gelombang radial yang membuka kartu-kartu di sekitar titik klik secara berurutan.

---

## 3. Cara Penggunaan

### Persiapan File (Pilih Salah Satu)

1. **Download / Clone Repository**
   ```bash
   git clone https://github.com/zaimar4/LiveWalpaper.git
   ```
   Atau download file `interactive-wallpaper.html` / `grid-cards-wallpaper.html` secara langsung.

2. **Atau Gunakan via GitHub Pages (Tanpa Download)**
   Jika GitHub Pages diaktifkan pada repository ini, Anda cukup menyalin URL halaman live-nya dan menempelkannya di aplikasi live wallpaper.

---

### A. Cara Menggunakan di Linux (Hidamari — Zorin OS / Ubuntu / GNOME)

Di Linux dengan desktop **GNOME** (seperti **Zorin OS**, Ubuntu, atau Fedora Workstation), aplikasi paling praktis untuk menjalankan wallpaper HTML adalah **Hidamari**.

#### Langkah 1 — Pindahkan File ke Folder yang Aman dari Sandbox Flatpak
> [!IMPORTANT]
> Hidamari versi Flatpak membatasi akses ke folder tersembunyi (seperti `~/.gemini/` atau folder dotfile lainnya). Simpan file `.html` Anda di folder standar seperti **`~/Pictures/`** atau **`~/Videos/Hidamari/`**.

Contoh:
```bash
cp interactive-wallpaper.html ~/Pictures/
cp grid-cards-wallpaper.html ~/Pictures/
```

#### Langkah 2 — Install Hidamari
Jika belum terpasang, install lewat Flatpak (Flathub):
```bash
flatpak install flathub io.github.jeffshee.Hidamari
```

#### Langkah 3 — Pasang Wallpaper Mode Webpage
1. Buka aplikasi **Hidamari** dari menu aplikasi.
2. Pada bagian mode wallpaper, pilih **Webpage**.
3. Klik ikon folder / **Browse** (atau **Local Webpage**), lalu pilih file `~/Pictures/interactive-wallpaper.html` atau `~/Pictures/grid-cards-wallpaper.html`.
4. Jika menggunakan URL GitHub Pages, cukup masukkan URL-nya ke kolom **Webpage URL**.

#### Langkah 4 — Aktifkan Interaksi Kursor di Zorin OS / GNOME Wayland
> [!WARNING]
> Pada **Zorin OS** atau **GNOME**, ekstensi **Desktop Icons** (`zorin-desktop-icons@zorinos.com` / `ding`) meletakkan lapisan transparan di atas wallpaper untuk menampilkan ikon desktop. Lapisan ini akan **menahan klik & gerakan kursor** sehingga tidak sampai ke live wallpaper di belakangnya.

Agar kursor dan klik kiri bisa berinteraksi langsung dengan wallpaper:
- **Melalui GUI (Zorin OS):** Buka **Zorin Appearance** → tab **Desktop** → matikan **Desktop Icons**.
- **Melalui Terminal:**
  ```bash
  gnome-extensions disable zorin-desktop-icons@zorinos.com
  ```
*(Untuk mengembalikan ikon desktop kapan saja, jalankan `gnome-extensions enable zorin-desktop-icons@zorinos.com`.)*

#### Langkah 5 — (Opsional) Jalankan Hidamari Otomatis Saat Login
Buat file autostart di `~/.config/autostart/io.github.jeffshee.Hidamari.desktop` agar Hidamari otomatis aktif di background setiap kali menyalakan komputer:

```ini
[Desktop Entry]
Type=Application
Name=Hidamari
Comment=Live wallpaper manager running in background
Exec=flatpak run io.github.jeffshee.Hidamari --background
Icon=io.github.jeffshee.Hidamari
Terminal=false
Categories=Utility;
X-GNOME-Autostart-enabled=true
X-GNOME-Autostart-Delay=3
```

---

### B. Cara Menggunakan di Windows

Di Windows, file `.html` interaktif dapat langsung dijalankan menggunakan **Lively Wallpaper** (gratis) atau **Wallpaper Engine**.

#### Opsi 1 — Lively Wallpaper *(Gratis & Open-Source — Direkomendasikan)*
1. Download dan install **Lively Wallpaper** melalui **Microsoft Store** atau situs resminya (`rocksdanister.github.io/lively`).
2. Buka **Lively Wallpaper**, lalu klik tombol **`+` (Add Wallpaper)** di bar atas.
3. Pilih **Choose a file** → arahkan ke `interactive-wallpaper.html` atau `grid-cards-wallpaper.html` *(atau masukkan URL GitHub Pages di kolom **Enter URL**)*.
4. Klik **OK** untuk menerapkan wallpaper ke desktop.
5. **Pastikan Interaksi Kursor Aktif:**
   - Buka **Settings** (ikon roda gigi) → tab **Wallpaper**.
   - Pastikan **Wallpaper Input** disetel ke **Mouse** (atau **Mouse & Keyboard**).
   - Pada `interactive-wallpaper.html`, klik **Customize** di bagian atas layar untuk mengganti teks, tema, atau warna langsung dari desktop.

#### Opsi 2 — Wallpaper Engine *(Steam)*
1. Buka **Wallpaper Engine**.
2. Di pojok kiri bawah, klik **Open Wallpaper** → **Open Offline Wallpaper** *(atau masukkan URL lewat **Open from URL** jika memakai GitHub Pages)*.
3. Pilih file `interactive-wallpaper.html` atau `grid-cards-wallpaper.html`.
4. Terapkan ke monitor yang diinginkan—interaksi mouse dan klik kiri akan aktif otomatis di desktop.

---

### C. Quick Preview di Browser (Linux / Windows / macOS)

Jika hanya ingin mencoba atau menampilkannya dalam mode layar penuh tanpa aplikasi tambahan:
1. Klik dua kali file `interactive-wallpaper.html` atau `grid-cards-wallpaper.html` (atau buka lewat **Google Chrome / Edge / Firefox**).
2. Tekan **`F11`** untuk masuk ke mode *Fullscreen*.
3. Khusus `interactive-wallpaper.html`, tekan tombol **`H`** untuk menyembunyikan atau memunculkan kembali pill **Customize**.
