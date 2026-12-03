# 📘 Panduan & Dokumentasi: "My Journey" Timeline Animation

Dokumentasi ini menjelaskan secara mendalam bagaimana komponen **"My Journey" (`Qualifications.jsx`)** dibangun kembali menggunakan layout timeline orisinal Anda, lalu ditingkatkan menggunakan **Framer Motion** dan standar desain **UI/UX Pro Max (Glassmorphism + Spring Physics)**.

---

## 🎯 1. Konsep Desain & Tujuan

1. **Struktur Timeline Zigzag (Alternating)**:
   * Menampilkan milestone secara berselang-seling: baris genap di sebelah **kiri**, baris ganjil di sebelah **kanan** terhadap poros garis tengah.
2. **Glassmorphism Card**:
   * Setiap pengalaman/organisasi dibungkus dalam kartu tembus pandang yang elegan dengan efek buram (*frosted glass*), pantulan cahaya (*inset highlight*), dan bayangan lembut.
3. **Framer Motion Dynamic Animation**:
   * **Sliding & Spring Bounce**: Elemen masuk dengan fisika pegas (bukan transisi linear kaku).
   * **Timeline Line Drawing**: Garis vertikal tampak bertumbuh ke bawah saat di-scroll.
   * **Pop-in Nodes**: Titik lingkaran membal (*bounce*) saat timeline mencapainya.
   * **Micro-interactions**: Efek hover interaktif pada kartu dan gambar.

---

## 🏗️ 2. Arsitektur Komponen

File target: [`src/components/Qualifications.jsx`](file:///c:/Users/LOQ/Documents/Portofolio/Portofolio_OswinHerman/src/components/Qualifications.jsx)

```
Qualifications
 ├── Section Header ("My Journey")
 ├── Outer Glass Container
 │    ├── Tab Buttons ("Organizations" vs "WorkPlace")
 │    │    └── Animated Tab Underline (layoutId)
 │    └── AnimatePresence (Transisi antar tab)
 │         └── Timeline Rows (Mapping data)
 │              ├── Left Column  -> TimelineCard (jika index genap)
 │              ├── Center Column -> Rounder Dot + Animated Line
 │              └── Right Column -> TimelineCard (jika index ganjil)
```

---

## 🎨 3. Resep Rahasia: Kartu Glassmorphism

Untuk membuat kartu terasa premium dan modern, kami menerapkan resep CSS Glassmorphism berikut pada setiap `TimelineCard`:

```javascript
style={{
  background: 'rgba(255, 255, 255, 0.65)',          // Transparan berbasis putih
  backdropFilter: 'blur(16px) saturate(180%)',       // Mengaburkan latar & meningkatkan saturasi
  WebkitBackdropFilter: 'blur(16px) saturate(180%)', // Kompatibilitas Safari / iOS
  border: '1px solid rgba(255, 255, 255, 0.8)',      // Border tipis menyerupai pantulan kaca
  borderRadius: '18px',                              // Sudut membulat modern
  padding: '1.25rem 1.4rem',
  boxShadow: 
    '0 10px 28px rgba(140, 122, 107, 0.1), ' +       // Bayangan elevasi luar
    '0 1px 2px rgba(255, 255, 255, 0.9) inset',      // Pantulan cahaya tipis di pinggir dalam
}}
```

---

## ⚡ 4. Penerapan Framer Motion Step-by-Step

### A. Sliding & Spring Bounce pada Kartu (`TimelineCard`)

Elemen tidak sekadar muncul perlahan (*fade-in*), melainkan meluncur dari arah samping dengan fisika pegas (*spring*):

```jsx
<motion.div
  initial={{
    opacity: 0,
    x: isLeft ? -50 : 50,  // Jika di kiri meluncur dari -50px, jika di kanan dari +50px
    scale: 0.94,           // Sedikit lebih kecil saat mulai
  }}
  whileInView={{
    opacity: 1,
    x: 0,
    scale: 1,
  }}
  viewport={{ once: true, margin: '-20px' }} // Animasi jalan saat masuk layar
  transition={{
    type: 'spring',
    stiffness: 240,        // Tingkat kekakuan pegas (responsifitas)
    damping: 18,           // Redaman agar tidak bergetar berlebihan
    delay: index * 0.12,   // Stagger delay agar kartu muncul berurutan
  }}
  whileHover={{
    y: -4,                 // Kartu naik 4px ke atas saat cursor mendekat
    scale: 1.02,
    boxShadow: '0 16px 36px rgba(140, 122, 107, 0.18)',
  }}
>
  {/* Konten Kartu */}
</motion.div>
```

---

### B. Garis Vertikal yang Tumbuh ke Bawah (*Line Drawing*)

Garis timeline dianimasikan seolah-olah ditarik dari atas ke bawah menggunakan `scaleY` dengan titik acuan `transformOrigin: 'top'`:

```jsx
<motion.div
  initial={{ scaleY: 0 }}
  whileInView={{ scaleY: 1 }}
  viewport={{ once: true }}
  transition={{
    duration: 0.6,
    ease: 'easeInOut',
    delay: index * 0.15 + 0.1,
  }}
  style={{
    width: '2px',
    flex: 1,
    backgroundColor: 'var(--first-color)',
    opacity: 0.7,
    transformOrigin: 'top', // KUNCI: garis tumbuh dari atas ke bawah
    borderRadius: '1px',
  }}
/>
```

---

### C. Titik Node Membal (*Rounder Node Bounce*)

Titik simpul (*node*) membal dari ukuran 0 ke 1 dengan `type: 'spring'`:

```jsx
<motion.div
  initial={{ scale: 0 }}
  whileInView={{ scale: 1 }}
  viewport={{ once: true }}
  transition={{
    type: 'spring',
    stiffness: 350,
    damping: 16,
    delay: index * 0.15,
  }}
  style={{
    width: '14px',
    height: '14px',
    backgroundColor: 'var(--first-color)',
    borderRadius: '50%',
    boxShadow: '0 0 0 4px rgba(140, 122, 107, 0.22), 0 2px 6px rgba(0,0,0,0.15)',
  }}
/>
```

---

### D. Animated Tab Underline (`layoutId`)

Daripada menggunakan state manual untuk garis bawah tombol tab, Framer Motion menyediakan magic prop `layoutId="activeTabUnderline"`. Garis bawah akan meluncur mulus berpindah tempat saat tab diklik:

```jsx
{activeTab === 'orgs' && (
  <motion.div
    layoutId="activeTabUnderline"
    style={{
      position: 'absolute',
      bottom: 0,
      left: 0,
      width: '100%',
      height: '2.5px',
      backgroundColor: 'var(--first-color)',
      borderRadius: '2px',
    }}
  />
)}
```

---

## 📱 5. Strategi Responsif Mobile (<680px)

Pada layar desktop, grid menggunakan 3 kolom:
`grid-template-columns: 1fr 36px 1fr` (Kiri - Garis - Kanan).

Pada layar smartphone (<680px), layout 3 kolom akan membuat kartu terlalu sempit. Solusinya:
1. Kolom kiri disembunyikan (`display: none`).
2. Garis timeline dipindah ke kolom paling kiri (`grid-column: 1`).
3. Semua kartu selalu ditampilkan di sebelah kanan garis (`grid-column: 2`).

```css
@media screen and (max-width: 680px) {
  .timeline-row {
    grid-template-columns: 28px 1fr !important;
    column-gap: 1.25rem !important;
  }
  .timeline-row > div:nth-child(1) {
    display: none !important;
  }
  .timeline-row > div:nth-child(2) {
    grid-column: 1 !important;
  }
  .timeline-row > div:nth-child(3) {
    grid-column: 2 !important;
    display: flex !important;
  }
}
```

---

## 💡 Rangkuman Pelajaran Penting:

1. **Gunakan Spring alih-alih Ease Linear**: `stiffness` dan `damping` memberikan kesan organik, fisik, dan premium seperti aplikasi Apple/iOS.
2. **Viewport Triggering**: Gunakan `whileInView={{ ... }}` dengan `viewport={{ once: true }}` agar animasi berjalan tepat saat pengguna menggulir ke bagian tersebut.
3. **Glassmorphism Perlu Kontras**: Selalu kombinasikan `rgba` putih transparan dengan border semi-terang dan `backdrop-filter: blur(...)` agar tulisan tetap terbaca dengan jelas (*high accessibility*).

---

## 🔄 6. Perbandingan Lengkap: Before vs After

### 📊 Tabel Komparasi Fitur & Estetika

| Aspek | 🔴 Before (Versi Awal) | 🟢 After (Versi Sekarang) |
| :--- | :--- | :--- |
| **Bentuk Komponen** | Teks & gambar statis di dalam div polos tanpa kartu individual. | Setiap milestone dibungkus dalam **kartu Glassmorphism** tersendiri (efek kaca frosted, border tipis, bayangan kedalaman). |
| **Animasi Masuk (Entry)** | Mengandalkan CSS animasi `fadeIn` linear / statis saat di-scroll. | **Framer Motion Spring Physics**: Kartu kiri meluncur dari kiri (`x: -50`), kartu kanan meluncur dari kanan (`x: 50`) dengan efek membal (*bounce*). |
| **Garis Timeline** | Garis vertikal statis berukuran 1px tanpa interaksi. | Animasi **Line Drawing** (`scaleY: 0 ➔ 1`, `transformOrigin: top`) seolah garis sedang digambar ke bawah saat dilihat. |
| **Titik Node (Rounder)** | Lingkaran kecil statis tanpa bayangan atau animasi. | **Bouncing Node**: Membal dari `scale: 0 ➔ 1` dengan spring stiffness tinggi + aksen cincin cahaya (*glow ring*). |
| **Gambar & Media** | Tag `<img>` standar tanpa efek interaksi. | Gambar di dalam frame kaca rounded dengan **Hover Micro-interaction** (`whileHover: { scale: 1.03 }`). |
| **Sistem Tab Switcher** | Manipulasi kelas CSS `.qualification__active` manual via JavaScript DOM. | React state + Framer Motion `layoutId="activeTabUnderline"` (garis meluncur halus ke tab yang aktif). |
| **Pengalaman Mobile** | Layout grid 3 kolom bisa gepeng/berantakan di layar kecil. | Otomatis berubah rapi menjadi timeline 1 sisi yang responsif dan mudah dibaca pada smartphone (<680px). |

---

### 💻 Komparasi Kode: Struktur Item

#### 🔴 BEFORE (Kode Asli di HTML/CSS):
```html
<!-- qualification 1 -->
<div class="qualification__data">
    <div>
        <h3 class="qualification__title">Bina Nusantara Computer Club</h3>
        <span class="qualification__subtitle">Member, LnT (Learning and Training)</span>
        <img src="WhatsApp Image 2025-09-11 at 05.20.32_1e8146a5.jpg" alt="">
        <div class="qualification__calendar">
            <i class="uil uil-briefcase-alt"></i>
            2023 - 2024
        </div>
    </div>

    <div>
        <span class="qualification__rounder"></span>
        <span class="qualification__line"></span>
    </div>
</div>
```
*Keterbatasan*: Elemen teks dan gambar menempel langsung di latar belakang tanpa kontainer kartu, tidak memiliki fisika pegas, dan garis tengah bersifat kaku.

---

#### 🟢 AFTER (Kode Komponen Baru di React + Framer Motion):
```jsx
function TimelineCard({ item, isLeft, index }) {
  return (
    <motion.div
      // 1. Fisika pegas masuk dari arah berselang-seling (kiri/kanan)
      initial={{
        opacity: 0,
        x: isLeft ? -50 : 50,
        scale: 0.94,
      }}
      whileInView={{
        opacity: 1,
        x: 0,
        scale: 1,
      }}
      viewport={{ once: true, margin: '-20px' }}
      transition={{
        type: 'spring',
        stiffness: 240,
        damping: 18,
        delay: index * 0.12,
      }}
      // 2. Micro-interaction saat hover
      whileHover={{
        y: -4,
        scale: 1.02,
        boxShadow: '0 16px 36px rgba(140, 122, 107, 0.18)',
      }}
      // 3. Styling kartu Glassmorphism
      style={{
        width: '100%',
        maxWidth: '320px',
        background: 'rgba(255, 255, 255, 0.65)',
        backdropFilter: 'blur(16px) saturate(180%)',
        WebkitBackdropFilter: 'blur(16px) saturate(180%)',
        border: '1px solid rgba(255, 255, 255, 0.8)',
        borderRadius: '18px',
        padding: '1.25rem 1.4rem',
        boxShadow: '0 10px 28px rgba(140, 122, 107, 0.1), 0 1px 2px rgba(255, 255, 255, 0.9) inset',
      }}
    >
      <h3 style={{ fontSize: '1.05rem', fontWeight: 600, color: 'var(--second-color)' }}>
        {item.title}
      </h3>
      <p style={{ fontSize: '0.84rem', color: 'var(--text-color-light)' }}>
        {item.subtitle}
      </p>

      {/* Frame gambar dengan micro-zoom */}
      {item.image && (
        <motion.div
          whileHover={{ scale: 1.03 }}
          transition={{ duration: 0.25 }}
          style={{
            borderRadius: '12px',
            overflow: 'hidden',
            marginBottom: '0.75rem',
            border: '1.5px solid rgba(255, 255, 255, 0.85)',
          }}
        >
          <img src={item.image} alt={item.title} style={{ width: '100%', height: '110px', objectFit: 'cover' }} />
        </motion.div>
      )}

      {/* Badge tanggal */}
      <div style={{ display: 'inline-flex', alignItems: 'center', gap: '0.4rem', ... }}>
        <Calendar size={13} />
        <span>{item.time}</span>
      </div>
    </motion.div>
  );
}
```

---

### 🏆 Mengapa Versi After Memberikan Pengalaman UI/UX yang Jauh Lebih Baik?
1. **Depth & Hierarchy (Kedalaman Visual)**: Kartu glassmorphic menciptakan pemisahan visual yang jelas antara timeline poros, latar belakang, dan konten milestone.
2. **Kesan Hidup (Delight & Fluidity)**: Alih-alih statis, pengunjung merasakan umpan balik langsung melalui animasi pegas saat menggulir halaman ataupun mengarahkan kursor ke atas kartu.
3. **Kemudahan Pemeliharaan (Maintainability)**: Data perjalanan disimpan dalam array objek (`organizations` dan `workplaces`), sehingga jika di masa depan Anda ingin menambah pencapaian baru, cukup tambahkan 1 baris objek data saja tanpa perlu menulis ulang struktur HTML yang panjang!

