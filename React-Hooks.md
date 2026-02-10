## React Hooks

Pendahuluan

React Hooks adalah fitur yang diperkenalkan sejak React 16.8 untuk memungkinkan penggunaan state, lifecycle, dan logic reuse pada functional component tanpa perlu class component. Hooks mendorong penulisan kode yang lebih declarative, modular, dan mudah dirawat.

***

### 1. useContext

Konsep Dasar
useContext digunakan untuk mengakses data global yang disediakan oleh React Context tanpa harus melakukan prop drilling (mengirim props berlapis-lapis).

Masalah yang Diselesaikan
* State global (user, theme, auth)
* Data yang digunakan banyak komponen
* Struktur komponen yang dalam

Alur Kerja
1. Membuat Context
2. Menyediakan nilai dengan Provider
3. Mengakses nilai menggunakan useContext

Contoh Implementasi
```React
import { createContext, useContext } from "react";
const ThemeContext = createContext("light");
function App() {
  return (
    <ThemeContext.Provider value="dark">
      <Navbar />
    </ThemeContext.Provider>
  );
}
function Navbar() {
  const theme = useContext(ThemeContext);
  return <div>Theme aktif: {theme}</div>;
}
```

Kapan Menggunakan useContext
* Global state sederhana
* State kompleks (lebih cocok pakai state management library)

***

### 2. Custom Hooks

Custom Hook adalah fungsi JavaScript yang:
* Menggunakan Hook lain
* Diawali dengan kata use
* Bertujuan mengekstraksi dan menggunakan ulang logic

Manfaat
* Reusability
* Separation of concerns
* Kode lebih bersih dan teruji

Contoh Kasus
Logic fetch data digunakan di banyak komponen.

Contoh Custom Hook

```React
import { useEffect, useState } from "react";

function useFetch(url: string) {
  const [data, setData] = useState(null);

  useEffect(() => {
    fetch(url)
      .then(res => res.json())
      .then(setData);
  }, [url]);

  return data;
}

Penggunaan
const users = useFetch("/api/users");
```

***

### 3. Hooks Design Pattern

Hooks Design Pattern adalah pendekatan arsitektural dalam React untuk:
* Mengorganisasi logic berbasis hook
* Menghindari fat component
* Memisahkan UI dan business logic

a. Container–Hook Pattern

Logic ditempatkan di Hook, UI di Component.
```react
function useCounter() {
  const [count, setCount] = useState(0);
  return { count, increment: () => setCount(c => c + 1) };
}

function Counter() {
  const { count, increment } = useCounter();
  return <button onClick={increment}>{count}</button>;
}
```

b. Composition Pattern

Menggabungkan beberapa hook kecil.
```react
function useAuth() {
  const user = useContext(AuthContext);
  const isLoggedIn = !!user;
  return { user, isLoggedIn };
}
```

c. Logic Reuse Pattern

Menghindari HOC dan render props dengan Custom Hooks.

***


## Studi Kasus React Hooks
Konteks Umum
Anda adalah frontend developer yang sedang membangun aplikasi Dashboard EduSmart, sebuah platform pembelajaran digital. Aplikasi ini membutuhkan state global, logic reuse, dan struktur kode yang bersih dengan memanfaatkan React Hooks.

### Studi Kasus 1: useContext – Global Theme & User
Permasalahan
Aplikasi memiliki banyak komponen (Navbar, Sidebar, Content). Data user login dan theme (light/dark) sering dikirim melalui props berlapis (prop drilling), sehingga kode sulit dirawat.

Tugas
Gunakan useContext untuk:
* Menyimpan data user
* Menyediakan theme global

Requirement
* Context AuthContext
* Context ThemeContext
* Komponen Navbar dapat mengakses user & theme

Contoh Implementasi
```AuthContext.tsx
import { createContext, useContext } from "react";
type User = {
  name: string;
};
export const AuthContext = createContext<User | null>(null);
export const useAuth = () => useContext(AuthContext);
```
```Navbar.tsx
const Navbar = () => {
  const user = useAuth();
  return <div>Welcome, {user?.name}</div>;
};
```

Tujuan Pembelajaran
* Menghilangkan prop drilling
* Memahami penggunaan context secara tepat

### Studi Kasus 2: Custom Hooks – Fetch Data Materi

Permasalahan
Beberapa halaman melakukan fetch data materi dari API dengan logic yang sama (loading, error, data).

Tugas
Buat Custom Hook useFetchMateri untuk mengambil data materi pembelajaran.

Requirement
* Menyediakan data, loading, dan error
* Bisa digunakan ulang di banyak komponen

Contoh Custom Hook
```
import { useEffect, useState } from "react";
export function useFetchMateri(url: string) {
  const [data, setData] = useState<any[]>([]);
  const [loading, setLoading] = useState(true);
  useEffect(() => {
    fetch(url)
      .then(res => res.json())
      .then(data => {
        setData(data);
        setLoading(false);
      });
  }, [url]);

  return { data, loading };
}

Penggunaan
const { data, loading } = useFetchMateri("/api/materi");
```
Tujuan Pembelajaran
* Logic reuse
* Separation of concerns


### Studi Kasus 3: Hooks Design Pattern – Counter & Auth Logic

Permasalahan
Komponen menjadi terlalu besar karena logic dan UI tercampur.

Tugas
Pisahkan logic dan UI menggunakan Hooks Design Pattern.


a. Container–Hook Pattern
```
function useCounter() {
  const [count, setCount] = useState(0);
  const increment = () => setCount(c => c + 1);
  return { count, increment };
}
function CounterView() {
  const { count, increment } = useCounter();
  return <button onClick={increment}>{count}</button>;
}
```
Tujuan
* Komponen lebih bersih
* Logic mudah diuji

b. Composition Pattern
```
function useUserStatus() {
  const user = useAuth();
  return {
    user,
    isLoggedIn: !!user
  };
}
```
Tujuan
* Menggabungkan beberapa hook
* Logic lebih deklaratif




***

## Sumber Referensi

React Official Documentation – Hooks
https://react.dev/reference/react

Using the Context API
https://react.dev/reference/react/useContext

Building Your Own Hooks
https://react.dev/learn/reusing-logic-with-custom-hooks

Rules of Hooks
https://react.dev/reference/rules/rules-of-hooks