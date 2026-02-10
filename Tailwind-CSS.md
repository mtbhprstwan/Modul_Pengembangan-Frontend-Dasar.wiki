# Bab 2: Tailwind CSS

## Pendahuluan
Tailwind CSS adalah framework CSS modern yang mengusung pendekatan **utility-first**.
Alih-alih menulis CSS kustom dalam jumlah besar, Tailwind menyediakan class utilitas
kecil yang dapat langsung digunakan di HTML atau JSX/TSX untuk membangun UI
dengan cepat, konsisten, dan mudah dipelihara.

Pendekatan ini sangat cocok untuk pengembangan frontend modern berbasis komponen
seperti React, Next.js, dan Vue.

---

## Tujuan Pembelajaran
Setelah mempelajari bab ini, mahasiswa diharapkan mampu:
- Memahami konsep utility-first CSS
- Menggunakan Tailwind CSS untuk styling UI
- Membangun tampilan responsif dengan pendekatan mobile-first
- Menerapkan component-based styling
- Mengikuti best practices dalam penggunaan Tailwind CSS

---

## 1. Utility-first CSS

### Konsep Dasar
Utility-first CSS adalah pendekatan styling di mana setiap class memiliki satu
tanggung jawab spesifik, seperti mengatur:
* Spacing (margin, padding)
* Warna
* Typography
* Layout

Pendekatan ini berbeda dengan CSS konvensional yang mengandalkan class kustom
dan file CSS terpisah.

### Contoh Penggunaan

```html
<div class="p-4 bg-blue-500 text-white rounded-lg">
  Hello Tailwind
</div>
```

### Perbandingan dengan CSS Konvensional :

| CSS Konvensional | Tailwind CSS |
|------------------|--------------|
| Banyak file CSS | Hampir tanpa file CSS |
| Naming class manual | Class utilitas siap pakai |
| Sulit refactor | Mudah refactor |

***


## 2. Responsive Design
### Tailwind CSS menyediakan responsive utilities berbasis mobile-first dengan breakpoint bawaan:

| Prefix | Ukuran Layar |
|--------|--------------|
| sm:    | ≥ 640px      |
| md:    | ≥ 768px      |
| lg:    | ≥ 1024px     |
| xl:    | ≥ 1280px     |
| 2xl:   | ≥ 1536px     |


### Contoh : 
```html
<div class="text-sm md:text-base lg:text-lg">
  Teks responsif
</div>
```

Kelebihan Pendekatan Ini : 
* Tidak perlu media query manual
* Responsivitas langsung terlihat di markup
* Mudah dibaca dan dirawat


***

## 3. Component Styling
Pendekatan Styling Komponen
Dalam pengembangan modern (React, Next.js, Vue), Tailwind sering digunakan langsung di level komponen.

Contoh komponen tombol:
```html
<button class="px-4 py-2 bg-green-600 text-white rounded hover:bg-green-700">
  Submit
</button>
```

Reuse dengan @apply
Untuk menghindari pengulangan class yang panjang, Tailwind menyediakan @apply
```html
.btn-primary {
  @apply px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700;
}
```

### 

### Studi Kasus Tailwind CSS

Studi Kasus Umum
Anda tergabung dalam tim pengembang frontend yang bertugas membuat website landing page untuk platform edukasi digital bernama EduSmart. Website ini harus responsif, mudah dikembangkan, dan konsisten secara desain dengan memanfaatkan Tailwind CSS.

### Studi Kasus 1: Utility-first CSS

Permasalahan
Tim sebelumnya menggunakan CSS konvensional dengan banyak class custom sehingga sulit dirawat dan sering terjadi konflik styling.

Tugas
Buatlah sebuah Hero Section menggunakan pendekatan utility-first tanpa menulis CSS kustom.

Kebutuhan UI
* Background warna biru
* Judul besar berwarna putih
* Deskripsi singkat
* Tombol “Mulai Belajar”

Contoh Implementasi
```html
<section class="bg-blue-600 text-white p-10 text-center">
  <h1 class="text-4xl font-bold mb-4">
    Belajar Lebih Mudah dengan EduSmart
  </h1>
  <p class="mb-6 text-lg">
    Platform pembelajaran digital yang interaktif dan modern
  </p>
  <button class="bg-white text-blue-600 px-6 py-3 rounded font-semibold">
    Mulai Belajar
  </button>
</section>
```

Tujuan Pembelajaran
* Memahami konsep utility-first
* Mengurangi ketergantungan pada CSS konvensional


### Studi Kasus 2: Responsive Design

Permasalahan
Landing page terlihat baik di desktop, tetapi tampilan mobile kurang optimal.

Tugas
Buat Card Section yang:

* kolom di mobile
* kolom di tablet
* kolom di desktop

Contoh Implementasi
```html
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 p-6">
  <div class="bg-white shadow rounded p-4">Materi Interaktif</div>
  <div class="bg-white shadow rounded p-4">Mentor Profesional</div>
  <div class="bg-white shadow rounded p-4">Sertifikat Resmi</div>
</div>
```
Tujuan Pembelajaran
* Menggunakan breakpoint Tailwind
* Memahami mobile-first design


### Studi Kasus 3: Component Styling

Permasalahan
Terdapat banyak tombol dengan gaya yang sama di berbagai halaman, tetapi class Tailwind terlalu panjang dan berulang.

Tugas
Refactor styling tombol menggunakan pendekatan komponen reusable.

Solusi 1 – Reusable Component (React / TSX)
```html
type ButtonProps = {
  label: string;
};
export default function Button({ label }: ButtonProps) {
  return (
    <button className="px-4 py-2 bg-green-600 text-white rounded hover:bg-green-700 transition">
      {label}
    </button>
  );
}
```
```html
Solusi 2 – Menggunakan @apply
.btn-success {
  @apply px-4 py-2 bg-green-600 text-white rounded hover:bg-green-700 transition;
}
```

Tujuan Pembelajaran
* Menerapkan component-based styling
* Mengurangi duplikasi class


### Studi Kasus 4: Best Practices

Permasalahan
Ukuran file CSS membengkak dan warna tidak konsisten antar halaman.

Tugas
Definisikan warna utama aplikasi di tailwind.config.js
Gunakan warna tersebut secara konsisten

Contoh Konfigurasi
```tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        primary: '#2563EB',
      },
    },
  },
};
```
Penggunaan
```html
<button class="bg-primary text-white px-4 py-2 rounded">
  Daftar Sekarang
</button>
```


***

### Sumber Referensi

Dokumentasi Resmi Tailwind CSS
https://tailwindcss.com/docs

Utility-First Fundamentals
https://tailwindcss.com/docs/utility-first

Responsive Design in Tailwind
https://tailwindcss.com/docs/responsive-design

Reusing Styles with @apply
https://tailwindcss.com/docs/reusing-styles

Best Practices Tailwind CSS
https://tailwindcss.com/docs/editor-setup