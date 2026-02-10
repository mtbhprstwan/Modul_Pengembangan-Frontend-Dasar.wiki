## State Management

### Pendahuluan
Seiring bertambahnya kompleksitas aplikasi frontend, pengelolaan state menjadi tantangan utama. Tanpa strategi yang tepat, aplikasi akan mengalami masalah seperti prop drilling, state tidak sinkron, dan kode sulit dirawat. Bab ini membahas konsep client state vs server state, serta dua solusi populer: Redux Toolkit dan Zustand.

### 1. Client State vs Server State
Client State

Client state adalah state yang:
* Hanya relevan di sisi UI
* Tidak berasal dari server
* Bersifat sinkron

Contoh:
* Status modal (open/close)
* Input form
* Tema UI (dark/light)
* Tab aktif

Biasanya dikelola dengan:
* useState
* useReducer
* Context API
* Zustand / Redux (jika lintas halaman)

Server State

Server state adalah state yang:
* Berasal dari API / backend
* Bersifat asynchronous
* Bisa berubah tanpa diketahui client

Contoh:
* Data user
* List produk
* Data materi pembelajaran

Biasanya dikelola dengan:
* Fetch API
* TanStack Query
* Redux (dengan middleware)

Perbandingan
| Aspek        | Client State            | Server State                 |
|--------------|-------------------------|------------------------------|
| Sumber       | Frontend                | Backend                      |
| Sifat        | Sinkron                 | Asinkron                     |
| Perubahan    | Dikontrol UI            | Bisa berubah eksternal       |
| Tools Umum   | `useState`, Zustand     | TanStack Query               |

***

### 2. Redux Toolkit

Redux Toolkit adalah cara resmi dan direkomendasikan untuk menggunakan Redux dengan konfigurasi yang lebih sederhana, minim boilerplate, dan aman.

Masalah Redux Klasik
* Banyak file
* Banyak boilerplate
* Sulit dipelajari

Solusi Redux Toolkit
* configureStore
* createSlice
* Immutability otomatis (Immer)

Contoh createSlice
```
import { createSlice } from "@reduxjs/toolkit";
const counterSlice = createSlice({
  name: "counter",
  initialState: { value: 0 },
  reducers: {
    increment: state => {
      state.value += 1;
    }
  }
});
export const { increment } = counterSlice.actions;
export default counterSlice.reducer;
```
Kapan Menggunakan Redux Toolkit
* Global client state kompleks
* Banyak fitur saling berbagi state
* Kebutuhan debugging & predictability tinggi

***

### 3. Zustand
Zustand adalah state management ringan dan minimalis untuk React.

Karakteristik:
* Tanpa boilerplate
* Tidak perlu Provider
* API sederhana
* Cocok untuk client state

Contoh Store Zustand
```import { create } from "zustand";
type Store = {
  count: number;
  increment: () => void;
};
export const useCounterStore = create<Store>(set => ({
  count: 0,
  increment: () => set(state => ({ count: state.count + 1 }))
}));
Penggunaan
const { count, increment } = useCounterStore();
```

Kapan Menggunakan Zustand
* Aplikasi kecil–menengah
* Global UI state
* Ingin cepat & simpel


***

### 4. State Management Strategy

Prinsip Strategi yang Baik
* Gunakan state sesederhana mungkin
* Local state > Global state
* Pisahkan client state dan server state
* Gunakan tools sesuai masalah

Strategi Umum
| Kebutuhan              | Solusi                          |
|------------------------|---------------------------------|
| State lokal komponen   | `useState`                      |
| Client state global    | Zustand / Redux Toolkit         |
| Server state           | TanStack Query                  |
| Aplikasi besar         | Kombinasi                       |

Contoh Kombinasi Ideal
* UI State → Zustand
* Auth State → Redux Toolkit
* Data API → TanStack Query

Kesimpulan
* Tidak semua state perlu Redux
* Client state dan server state harus dipisahkan
* Redux Toolkit cocok untuk state kompleks & besar
* Zustand cocok untuk solusi cepat & ringan
* Strategi state management menentukan kualitas arsitektur aplikasi

***

## Studi Kasus: State Management pada Aplikasi EduSmart

Anda membangun Aplikasi EduSmart Dashboard dengan fitur:
* Login user
* Tema UI
* Daftar materi dari API

### Studi Kasus 1: Identifikasi Jenis State

Klasifikasikan state berikut:
* Status login user
* Tema aplikasi
* Data materi dari API
* Status modal tambah materi

Tujuan
* Memahami perbedaan client vs server state.

### Studi Kasus 2: Client State dengan Zustand

Kelola:
* Tema (dark/light)
* Sidebar (open/close)
* Menggunakan Zustand.

Fokus
* Global UI state
* Tanpa prop drilling

Studi Kasus 3: Global Auth State dengan Redux Toolkit

Buat auth slice:
* Login
* Logout
* Simpan user info

Fokus
* createSlice
* Predictable state


***

## Sumber Referensi

Redux Toolkit Official Docs
https://redux-toolkit.js.org/

Zustand Documentation
https://zustand.docs.pmnd.rs/getting-started/introduction

Redux Style Guide
https://redux.js.org/style-guide

Client vs Server State (TanStack)
https://tanstack.com/query/latest/docs/framework/react/overview

State Management in React
https://react.dev/learn/managing-state