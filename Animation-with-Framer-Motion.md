## Animation with Framer Motion & Final Project

Animasi bukan sekadar estetika, tetapi bagian penting dari User Experience (UX). Animasi yang tepat membantu pengguna memahami perubahan state, transisi halaman, dan hierarki antarmuka.

Di React, animasi modern dan deklaratif dapat diimplementasikan dengan Framer Motion, sebuah library animasi yang terintegrasi langsung dengan komponen React.

***

### 1. Motion Components

Framer Motion menyediakan motion components, yaitu versi animasi dari elemen HTML atau React component.

`import { motion } from "framer-motion";`

Contoh:
```
<motion.div />
<motion.button />
<motion.section />
```
Properti utama motion

| Properti    | Fungsi                              |
|-------------|-------------------------------------|
| `initial`   | State awal animasi                  |
| `animate`   | State akhir                         |
| `exit`      | State saat komponen keluar          |
| `transition`| Durasi & easing                     |

Contoh Motion Component
```
<motion.div
  initial={{ opacity: 0, y: 20 }}
  animate={{ opacity: 1, y: 0 }}
  transition={{ duration: 0.4 }}
>
  Hello Motion
</motion.div>
```
catatan : Animasi bersifat declarative, bukan imperative.

***

### 2. Page Transition
Masalah UX

Tanpa animasi:
* Navigasi halaman terasa kaku
* Perubahan UI terlihat “loncat”
Solusi: Page Transition

Page transition memberi efek animasi saat berpindah halaman dalam SPA.

Konsep AnimatePresence

AnimatePresence memungkinkan animasi exit saat komponen di-unmount.

`import { AnimatePresence } from "framer-motion";`



Contoh Page Transition
```
<AnimatePresence mode="wait">
  <motion.div
    key={location.pathname}
    initial={{ opacity: 0 }}
    animate={{ opacity: 1 }}
    exit={{ opacity: 0 }}
    transition={{ duration: 0.3 }}
  >
    <Outlet />
  </motion.div>
</AnimatePresence>
```
catatan : Cocok dikombinasikan dengan React Router.

***
### 3. Layout Animation
Layout animation adalah animasi perubahan posisi atau ukuran elemen secara otomatis ketika layout berubah.

Properti layout
`<motion.div layout />`

Framer Motion akan:
* Mendeteksi perubahan layout
* Menghitung perbedaan posisi
* Menganimasikan transisinya


Contoh Layout Animation

```
<motion.ul layout>
  {items.map(item => (
    <motion.li key={item.id} layout>
      {item.title}
    </motion.li>
  ))}
</motion.ul>
```

Sangat cocok untuk:
* List filtering
* Accordion
* Sidebar collapse

***

### 4. UX Enhancement
Peran Animasi dalam UX

Animasi yang baik:
* Memberi feedback aksi user
* Mengurangi cognitive load
* Membuat UI terasa hidup

Contoh UX Enhancement: 

Hover & Tap Animation
```<motion.button
  whileHover={{ scale: 1.05 }}
  whileTap={{ scale: 0.95 }}
>
  Klik Saya
</motion.button>
Loading Feedback
<motion.div
  animate={{ rotate: 360 }}
  transition={{ repeat: Infinity, duration: 1 }}
>
  🔄
</motion.div>
```

Prinsip UX Animation:
✅ Cepat (<500ms)
✅ Konsisten
✅ Tidak mengganggu konten
❌ Hindari animasi berlebihan

***

## Sumber Referensi

Framer Motion – Official Documentation
https://www.framer.com/motion/

Motion Components
https://www.framer.com/motion/component/

AnimatePresence & Page Transitions
https://www.framer.com/motion/animate-presence/

Layout Animations
https://www.framer.com/motion/layout-animations/

UX Animation Principles
https://uxdesign.cc/the-ultimate-guide-to-ux-animation