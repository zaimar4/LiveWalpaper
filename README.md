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

### C. Gravity Solar / Orbital Rings (`orbital-wallpaper.html`)

![Preview Orbital Gravity Live Wallpaper](assets/preview-orbital.png)

Sistem tata surya mini dengan 5 cincin orbit miring 3D, satelit beserta jejak cahaya, sabuk debu asteroid, serta **jam digital minimalis** di inti bintang pusat.

**Fitur & Interaksi:**
- **Hover Kursor (Lensa Gravitasi & Parallax 3D)**: Kursor bertindak sebagai bintang kedua yang memiringkan sudut pandang orbit secara halus dan menarik/membelokkan partikel debu serta satelit di sekitarnya.
- **Klik Kiri Cepat (Supernova Shockwave)**: Memicu gelombang kejut yang melemparkan satelit ke lintasan elips melebar sebelum gravitasi pusat menariknya kembali ke orbit stabil.
- **Tekan & Tahan (Singularity Accretion)**: Membentuk pusaran lubang hitam di posisi kursor yang menyedot debu dan satelit menjadi spiral bercahaya, lalu melepaskan ledakan supernova saat dilepas.
- **Panel Customize (Atas Tengah)**: Pilih mode inti (`Clock 24H` / `Clock 12H` / `Pure Star`), 6 tema luar angkasa (`Solar Gold`, `Pulsar Cyan`, `Nebula Violet`, `Red Giant`, `Aurora Mint`, `Event Horizon`), atur **Orbit Speed** & **Ring Tilt**, atau ubah warna kustom (`H` sembunyikan UI, `Space` jeda orbit).

---

### D. Black Hole Accretion (`blackhole-wallpaper.html`)

![Preview Black Hole Live Wallpaper](assets/preview-blackhole.png)

Simulasi lubang hitam **Gargantua-style** yang memadukan aliran partikel & pita spiral penuh layar dengan estetika lensa gravitasi realistis: piringan tipis miring (`11°`, roll `-12°`) membentang diagonal dari ekor kiri bawah hingga keluar tepi kanan, lengkungan cahaya (*hat arc*) di atas bayangan hitam, *secondary under-ring*, dan *hairline photon ring* berpalet *filmic* krem-amber tanpa warna neon berlebih.

**Fitur & Interaksi:**
- **Aliran Filamen Penuh Layar & Doppler Beaming**: Ratusan goresan filamen konsentris (`520` di desktop, `240` di mobile) + 14 pita aliran spiral berputar lebih cepat di dekat *event horizon* ($\omega \propto r^{-1.38}$), dengan sisi kanan lebih terang/putih-krem (*relativistic Doppler beaming*) dan latar belakang bintang yang membengkok di dekat lubang hitam.
- **Hover Kursor (Tidal Flow & Parallax)**: Kursor menciptakan *tidal wake* yang membelokkan pita aliran plasma, memiringkan sudut pandang kamera secara halus, serta menarik partikel ke dalam pusaran orbit sementara.
- **Tekan & Tahan (`>= 180ms` — Mass-Transfer Bridge)**: Memunculkan *micro-singularity* gelap di kursor yang menarik aliran filamen nyata dari piringan utama ke dalam orbit di sekitar kursor.
- **Klik Kiri / Lepas (Quasar Shockwave)**: Melepaskan gelombang kejut relativistik yang menyebarkan filamen ke seluruh layar sebelum kembali ditarik ke pusaran.
- **Panel Customize (Atas Tengah)**: Atur **Spacetime Field** (`Pure Void` default / `Warped Grid`), **Horizon Anchor** (`Centered` / `Roaming`), 6 tema *filmic* (*Gargantua*, *Cygnus Ice*, *Quasar Dusk*, *Red Horizon*, *Teal Pulsar*, *Silver Film*), slider **Inclination** (`4°–38°`), **Doppler Beaming** (`0–1`), **Flow Speed**, **FPS Cap** (`30` / `60`), palet warna kustom, serta tombol **`H`** (sembunyikan UI) dan **`Space`** (jeda aliran).

---

### E. 3D Depth Parallax Terrain (`terrain-wallpaper.html`)

![Preview 3D Depth Parallax Terrain](assets/preview-terrain.png)

Permukaan kontur topografi dan jaring wireframe 3D bergelombang pelan dengan oklusi bukit (*painter's occlusion*), titik puncak bercahaya, serta kabut kedalaman (*depth fog*) yang menyatu dengan cakrawala langit berbintang.

**Fitur & Interaksi:**
- **Parallax Kamera 3D**: Menggeser kursor memiringkan sudut pandang kamera (*yaw* & *pitch*) dan menggeser paralaks bintang secara halus.
- **Permukaan Kain Elastis**: Menggunakan proyeksi sinar kursor (*ray-plane intersection*) ke permukaan 3D untuk mengangkat (*Lift Peak*) atau menekan (*Press Dent*) kontur tanah secara elastis tepat di bawah kursor.
- **Klik Kiri (3D Ripple Wave)**: Mengirim gelombang riak sinusoidal 3D melingkar dari titik koordinat di bawah kursor melintasi bukit dan lembah.
- **Panel Customize (Atas Tengah)**: Pilih **Surface Style** (`Hybrid` / `Mesh` / `Contour`), **Cursor Force** (`Lift Peak` / `Press Dent`), 6 tema (*Cyber Cyan*, *Emerald Topo*, *Amber Dune*, *Ultraviolet*, *Crimson LiDAR*, *Obsidian Mono*), slider **Wave Speed**, **Terrain Height**, **Parallax Tilt**, **FPS Cap** (`30` / `60`), palet elevasi kustom, `H` (sembunyikan UI), dan `Space` (jeda).

---

### F. Cozy Cat Garden (`cat-garden-wallpaper.html`)

![Preview Cozy Cat Garden Live Wallpaper](assets/preview-cat-garden.png)

Taman pastel bernuansa hangat dan menggemaskan (*picture-book cozy*) berisi **2 kucing awal (`Mochi` & `Boba`)** beserta rumah kucing (**Kitty Home**), mangkuk makan, bola benang, tikar piknik, kupu-kupu, serta kelopak sakura / kunang-kunang yang berjatuhan lembut.

**Fitur & Interaksi:**
- **Elus, Bermain & Memberi Makan (`🐾 Pet` / `🐟 Feed`)**: Klik atau usap kursor di atas kucing untuk mengelus dan memunculkan hati (`♥`) + *purr*, lempar bola benang agar dikejar kucing, atau jatuhkan *treat* kue ikan di taman agar kucing datang makan.
- **Breeding & Pewarisan Sifat**: Saat 2 kucing dewasa sama-sama memiliki **Love ≥ 85** dan sehat, mereka berdekatan di teras **Kitty Home** lalu melahirkan anak kucing baru yang mewarisi perpaduan warna bulu, corak, dan mata kedua induknya (tumbuh bertahap hingga dewasa, maks. 4/6/8 ekor).
- **Kebersihan Taman & Kesehatan (`🧹 Clean` / `💊 Care`)**: Seiring waktu muncul kotoran lucu di taman (daun kering, jejak kaki, remah makanan, *litter*). Sapu dengan tool **Clean** (atau klik langsung) untuk menjaga **Cleanliness**; jika taman terlalu kotor dan kucing terkena flu ringan, bersihkan taman (`✨ ≥ 60%`) lalu berikan **Care (`💊`)** agar sehat kembali.
- **Kustomisasi Lengkap (`⚙ Customize`)**: Ubah nama, warna bulu, warna corak, 6 pola (**Solid**, **Tabby**, **Calico**, **Tuxedo**, **Siamese**, **Spotted**), warna mata, serta 5 aksesori (*Ribbon Bow*, *Collar & Bell*, *Flower Crown*, *Knitted Scarf*, *Strawberry Hat*) lengkap dengan live preview, 4 tema taman (**Spring Blossom**, **Peach Sunset**, **Lavender Meadow**, **Cozy Starlight** + **Auto Time**), tombol **Refill Bowl**, efek suara opsional, `FPS Cap`, dan penyimpanan otomatis (`localStorage`). Tombol cepat: `1–4` ganti tool, `H` sembunyikan HUD, `C` buka Customize.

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
cp orbital-wallpaper.html ~/Pictures/
cp blackhole-wallpaper.html ~/Pictures/
cp terrain-wallpaper.html ~/Pictures/
cp cat-garden-wallpaper.html ~/Pictures/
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
