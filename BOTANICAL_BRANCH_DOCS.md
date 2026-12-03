# 🌿 Panduan & Dokumentasi: Rekonstruksi Vektor SVG Ranting Daun (*Botanical Branch*)

Dokumentasi ini menjelaskan secara mendalam bagaimana ilustrasi sketsa tinta ranting daun (*botanical ink sketch*) direkonstruksi menjadi **Vektor SVG Murni** dengan kurva Bézier yang presisi dan dianimasikan menggunakan **Framer Motion** untuk latar belakang portofolio yang hidup dan berkelas.

---

## 🎯 1. Konsep & Tujuan Desain

1. **Rekonstruksi Presisi dari Sketsa Referensi**:
   * Meniru bentuk alami ranting pohon zaitun/willow (*olive/willow branch*) yang ramping, elegan, dan organik.
   * Lengkungan batang utama berbentuk *S-curve* diagonal dari kanan-bawah menuju kiri-atas.
   * Ekor batang bercabang dua (*twin tendrils*) di pangkal bawah.
2. **Efek Shading Tinta Tangan (*Hand-inked Depth*)**:
   * Setiap daun memiliki garis tulang tengah (*central vein*) dan gradien bayangan lembut (*semi-transparent ink wash*) sehingga tidak terlihat datar seperti kartun.
3. **Gerakan Halus Organik (*Gentle Breeze Animation*)**:
   * Ayunan angin sepoi-sepoi dengan interval panjang (15–19 detik) agar tidak mengalihkan perhatian dari konten utama.
   * Efek paralaks vertikal seiring pengguna menggulir halaman (*scroll-linked depth*).
4. **Aksesibilitas & Keterbacaan**:
   * Diberi opasitas lembut (**16% – 22%**) dan `pointer-events: none` agar berfungsi murni sebagai *watermark background* estetis tanpa menghalangi klik pada tombol atau keterbacaan teks.

---

## 🏗️ 2. Arsitektur Komponen

File target: [`src/components/BotanicalBranch.jsx`](file:///c:/Users/LOQ/Documents/Portofolio/Portofolio_OswinHerman/src/components/BotanicalBranch.jsx)

```
BotanicalBranch (Fixed Fullscreen Overlay)
 ├── useScroll & useTransform (Scroll Parallax Hooks)
 ├── Branch 1: Top-Left (Skala 100%, mengarah ke dalam Hero)
 │    └── motion.div (Sway rotate: [-1.2°, 1.8°], Parallax Y)
 │         └── BotanicalBranchSVG (Lengkungan Asli)
 └── Branch 2: Mid-Right (Refleksi & Rotasi Terbalik untuk Keseimbangan)
      └── motion.div (scaleX: -1, rotate: [23°, 27°], Parallax Y)
           └── BotanicalBranchSVG (Cerminan Simetris)
```

---

## 📐 3. Dekonstruksi Geometri Vektor SVG (`viewBox="0 0 950 820"`)

Kanvas SVG diatur dengan proporsi **950 × 820 unit koordinat**.

### A. Lengkungan Batang Utama (*Main Arching Stem*)
Batang digambar menggunakan kurva kubik Bézier (`C`) untuk menghasilkan kelenturan alami:

```xml
<!-- Batang Utama yang melengkung dari (885, 680) ke (92, 88) -->
<path 
  d="M 885 680 C 800 730, 680 730, 560 645 C 440 560, 350 450, 255 335 C 190 255, 140 180, 92 88" 
  strokeWidth="2.4" 
/>

<!-- Ekor Cabang Ganda di Pangkal Bawah -->
<path 
  d="M 855 670 C 785 735, 695 735, 605 685" 
  strokeWidth="1.8" 
  opacity="0.8" 
/>
```

### B. Anatomi 18 Helai Daun

Ilustrasi referensi memuat **18 helai daun unik** yang dikelompokkan menjadi 4 zona:

| Zona | Jumlah Daun | Posisi & Karakteristik |
| :--- | :--- | :--- |
| **1. Klaster Ujung (Top-Left)** | 4 Daun | Daun nomor 1 (puncak runcing), daun 2 (tegak lurus ramping), daun 3 (horizontal ke kiri), daun 4 (daun kecil pelengkap). |
| **2. Tajuk Atas (Upper Canopy)** | 5 Daun | Daun 5, 6, 7, 8, dan 9 mengarah diagonal ke atas mengikuti lengkungan cembung batang. |
| **3. Tajuk Bawah (Lower Draping)** | 7 Daun | Daun 10 hingga 16 menjuntai ke bawah dan kiri dengan sudut kemiringan bervariasi. |
| **4. Pangkal Ekor (Base Leaflets)** | 2 Daun | Daun 17 dan 18 berukuran mungil di dekat ekor batang bawah. |

---

### C. Anatomi Setiap Daun: Kontur, Shading, dan Tulang Daun

Setiap daun dibangun dengan formula 3 lapis:

```xml
<!-- 1. Kontur Daun Lengkap dengan Shading Gradien Tinta -->
<path
  d="M 120 160 C 100 130, 85 95, 92 88 C 115 105, 140 140, 140 170 C 135 185, 128 175, 120 160 Z"
  fill="url(#leafGrad)"
  stroke="var(--first-color, #8C7A6B)"
  strokeWidth="1.7"
/>

<!-- 2. Garis Tulang Tengah Daun (Central Vein) -->
<path 
  d="M 120 160 Q 106 125, 92 88" 
  stroke="var(--first-color, #8C7A6B)" 
  strokeWidth="1.1" 
  opacity="0.75" 
/>
```

#### Gradien Halus Khusus (*Ink Wash Shader*):
```xml
<defs>
  <linearGradient id="leafGrad" x1="0%" y1="0%" x2="100%" y2="100%">
    <stop offset="0%" stopColor="var(--first-color, #8C7A6B)" stopOpacity="0.28" />
    <stop offset="100%" stopColor="var(--first-color, #8C7A6B)" stopOpacity="0.08" />
  </linearGradient>
</defs>
```
*Hasil*: Sisi daun yang dekat pangkal terlihat sedikit lebih pekat, menyerupai gradasi arsir pensil/tinta sketsa asli.

---

## 🍃 4. Sistem Animasi Fisika: Framer Motion

Animasi dirancang agar memberikan kesan atmosferik alami tanpa membebani browser:

### A. Ayunan Angin Sepoi-Sepoi (*Gentle Breeze Swaying*)
Menggunakan loop harmonik berdurasi **15 detik** dengan variasi rotasi kecil (`-1.2°` hingga `1.8°`):

```jsx
<motion.div
  initial={{ opacity: 0, rotate: -4 }}
  animate={{
    opacity: 0.22,
    rotate: [-1.2, 1.8, -1.2], // Berayun maju-mundur perlahan
    x: [0, 5, 0],              // Sedikit pergeseran horizontal organik
  }}
  transition={{
    opacity: { duration: 1.5, ease: 'easeOut' },
    rotate: { repeat: Infinity, duration: 15, ease: 'easeInOut' },
    x: { repeat: Infinity, duration: 15, ease: 'easeInOut' },
  }}
  style={{
    transformOrigin: 'top left', // Titik poros ayunan di sudut kiri atas
  }}
>
  <BotanicalBranchSVG />
</motion.div>
```

### B. Kedalaman Bidang Paralaks (*Scroll Parallax*)
Saat pengguna menggulir halaman, ranting atas bergeser ke atas (`0 ➔ -70px`), sedangkan ranting kanan bergeser berlawanan arah (`0 ➔ +90px`):

```jsx
const { scrollY } = useScroll();
const branch1Y = useTransform(scrollY, [0, 1000], [0, -70]);
const branch2Y = useTransform(scrollY, [0, 1000], [0, 90]);
```
*Hasil*: Tercipta ilusi 3D bahwa dedaunan melayang di lapisan latar belakang yang berbeda dengan konten teks portofolio.

---

## 💡 5. Keunggulan Teknis: SVG vs Video / Gambar Raster

| Metrik | 🖼️ Gambar / Video (PNG/MP4) | ⚡ Vektor SVG Murni (Versi Kami) |
| :--- | :--- | :--- |
| **Ukuran Berkas** | 2 MB – 15 MB | **Hanya ~3.5 KB** (99.9% lebih ringan) |
| **Ketajaman** | Rentan pecah / buram di layar 4K Retina | **Resolusi tak terbatas** (selalu tajam sempurna) |
| **Penyesuaian Warna** | Terkunci pada warna bitmap asli | Dinamis mengikuti CSS variable `--first-color` (`#8C7A6B`) |
| **Konsumsi Baterai/CPU** | Cukup berat saat video looping terus | Sangat hemat daya karena diakselerasi GPU |
| **Interaktivitas** | Statis / kaku | Dapat diatur rotasi, skala, dan posisi secara real-time via Framer Motion |

---

## 🚀 Kesimpulan & Tips Review:

1. **Titik Poros (*Transform Origin*)**: Menentukan di mana engsel ayunan berada. Untuk sudut kiri atas, selalu gunakan `transformOrigin: 'top left'`.
2. **Keseimbangan Visual**: Ranting kedua di sisi kanan dibalik menggunakan `scaleX(-1)` agar mengalir seimbang menyambut mata pembaca saat membaca dari kiri ke kanan.
3. **Layering**: Berada pada `zIndex: 0` dan di dalam wadah `fixed` dengan `pointerEvents: 'none'` agar tidak mengganggu interaksi mouse pengguna pada tombol dan formulir.
