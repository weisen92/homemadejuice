# Panduan Pengelolaan Website Homemade Juice

Dokumen ini ditujukan untuk membantu Anda yang tidak memiliki latar belakang teknis dalam mengelola konten pada website Homemade Juice.

## Daftar Isi
1.  [Mengelola Produk Jus](#1-mengelola-produk-jus)
    *   [Struktur Data Produk](#struktur-data-produk)
    *   [Cara Menambah Produk Baru](#cara-menambah-produk-baru)
    *   [Cara Mengubah Detail Produk](#cara-mengubah-detail-produk)
    *   [Cara Mengganti Foto Produk](#cara-mengganti-foto-produk)
2.  [Mengubah Tampilan (Layout) - (Khusus Developer)](#2-mengubah-tampilan-layout---khusus-developer)

---

## 1. Mengelola Produk Jus

Semua informasi produk jus seperti nama, harga, deskripsi, dan foto diatur dalam satu file utama:

**File Lokasi**: `src/data/juices.js`

Anda hanya perlu mengedit file ini untuk memperbarui katalog produk di website.

### Struktur Data Produk

Setiap produk direpresentasikan sebagai sebuah blok kode yang terlihat seperti ini:

```javascript
{
  title: 'Nama Jus Anda',
  imgSrc: '/path/ke/foto_jus_anda.png',
  href: '/juices/slug-url-unik',
  description: 'Deskripsi singkat tentang jus Anda.',
  price: 'Rp 35.000',
  themeColor: 'green', // Warna tema untuk halaman detail
},
```

- **title**: Nama produk yang akan tampil di website.
- **imgSrc**: Lokasi file gambar produk.
- **href**: URL unik untuk halaman detail produk. Harus diawali dengan `/juices/` dan menggunakan huruf kecil tanpa spasi (ganti spasi dengan tanda hubung `-`).
- **description**: Deskripsi singkat produk.
- **price**: Harga produk.
- **themeColor**: Warna tema untuk halaman detail. Pilihan yang tersedia saat ini: `green`, `orange`, `red`.

### Cara Menambah Produk Baru

1.  Buka file `src/data/juices.js`.
2.  Salin (copy) seluruh blok kode dari salah satu produk yang sudah ada.
3.  Tempel (paste) blok kode tersebut di bawah produk terakhir, sebelum kurung siku penutup (`];`).
4.  Ubah nilai `title`, `imgSrc`, `href`, `description`, `price`, dan `themeColor` sesuai dengan produk baru Anda.
5.  Pastikan ada tanda koma (`,`) setelah setiap blok produk, kecuali yang terakhir.

**Contoh Menambah "Tropical Delight":**

```javascript
// ... produk yang sudah ada
  {
    title: 'Beet Boost',
    imgSrc: '/assets/images/placeholder-screenshot.png',
    href: '/juices/beet-boost',
    description: 'An earthy and energizing combination of beetroot, apple, and lemon.',
    price: 'Rp 30.000',
    themeColor: 'red',
  }, // <--- Pastikan ada koma di sini
  {
    title: 'Tropical Delight',
    imgSrc: '/assets/images/tropical-delight.png', // <-- Ganti foto
    href: '/juices/tropical-delight', // <-- Buat URL baru
    description: 'A sweet mix of pineapple, mango, and passion fruit.', // <-- Ganti deskripsi
    price: 'Rp 32.000', // <-- Ganti harga
    themeColor: 'orange', // <-- Pilih warna tema
  } // <--- Produk terakhir tidak perlu koma
];
```

### Cara Mengubah Detail Produk

1.  Buka file `src/data/juices.js`.
2.  Cari produk yang ingin Anda ubah berdasarkan `title`-nya.
3.  Ubah nilai pada properti yang diinginkan (misalnya, ubah `price` dari `'Rp 25.000'` menjadi `'Rp 27.000'`).
4.  Simpan file. Perubahan akan otomatis muncul di website.

### Cara Mengganti Foto Produk

1.  **Siapkan foto baru Anda.** Usahakan ukurannya tidak terlalu besar (di bawah 500KB) agar website tetap cepat.
2.  **Upload foto** ke dalam folder: `public/assets/images/`. Anda bisa membuat sub-folder baru di dalamnya jika perlu.
3.  **Buka file** `src/data/juices.js`.
4.  Cari produk yang fotonya ingin diganti.
5.  Ubah nilai `imgSrc` menjadi path lokasi foto baru Anda. Path harus diawali dengan `/assets/images/nama-file-foto-baru.png`.

---

## 2. Mengubah Tampilan (Layout) - (Khusus Developer)

**Peringatan:** Mengubah file-file di bawah ini memerlukan pengetahuan tentang HTML, CSS, dan Astro (teknologi yang digunakan website ini). Kesalahan dalam mengedit file-file ini dapat menyebabkan website rusak atau tidak tampil dengan benar.

Jika Anda ingin mengubah struktur atau tampilan (layout) di luar dari konten produk, berikut adalah beberapa file kuncinya:

-   **Layout Kartu Produk di Katalog**:
    `src/components/cards/FeatureCard.astro`
-   **Layout Halaman Detail Produk**:
    `src/pages/juices/[slug].astro`
-   **Tampilan Katalog Jus (Struktur Grid)**:
    `src/components/sections/JuiceCatalogSection.astro`
-   **Header (Bagian Atas) dan Footer (Bagian Bawah) Website**:
    -   `src/components/core/Header.astro`
    -   `src/components/core/Footer.astro`
-   **Gaya Global (Warna, Font, dll)**:
    -   `src/styles/theme.css`
    -   `src/styles/global.css`

Untuk perubahan layout, sangat disarankan untuk meminta bantuan dari developer.
