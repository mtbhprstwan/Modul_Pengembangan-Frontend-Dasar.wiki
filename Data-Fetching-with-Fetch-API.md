## Data Fetching with Fetch API 

### Pendahuluan

Data fetching adalah proses mengambil data dari server (API) untuk ditampilkan di aplikasi frontend. Dalam ekosistem web modern, Fetch API menjadi standar bawaan browser untuk melakukan HTTP request. Pemahaman async/await, error handling, dan state loading sangat krusial sebelum beralih ke solusi yang lebih advanced seperti TanStack Query.

***

### 1. Fetch API Fundamentals
Fetch API adalah Web API bawaan browser untuk melakukan request HTTP (GET, POST, PUT, DELETE) berbasis Promise.

Sintaks Dasar
fetch("https://api.example.com/users")
  .then(response => response.json())
  .then(data => console.log(data));

Karakteristik Fetch API
* Berbasis Promise
* Tidak otomatis error saat status 4xx / 5xx
* Perlu parsing manual (response.json())

Contoh GET Request
fetch("/api/products")
  .then(res => res.json())
  .then(data => console.log(data));

***

### 2. Async / Await
Konsep

async/await adalah sintaks modern JavaScript untuk menulis kode asynchronous agar:
* Lebih mudah dibaca
* Mirip alur synchronous
* Lebih mudah di-debug

Contoh dengan Async/Await
```
async function fetchUsers() {
  const response = await fetch("/api/users");
  const data = await response.json();
  return data;
}
```

Keuntungan dibanding .then()
* Lebih readable
* Error handling lebih jelas
* Cocok untuk logic kompleks

***

### 3. Error & Loading Handling

Masalah Umum
* Data belum selesai dimuat
* Request gagal
* Server mengembalikan error

1. Loading State
```
const [loading, setLoading] = useState(true);
```

2. Error Handling
`
if (!response.ok) {
  throw new Error("Gagal mengambil data");
}
`

Contoh Lengkap (React)
```React
const [data, setData] = useState([]);
const [loading, setLoading] = useState(true);
const [error, setError] = useState<string | null>(null);

useEffect(() => {
  async function fetchData() {
    try {
      const res = await fetch("/api/data");
      if (!res.ok) throw new Error("Server error");
      const json = await res.json();
      setData(json);
    } catch (err: any) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  }

  fetchData();
}, []);
```

***

### Apa itu TanStack Query?

TanStack Query adalah library untuk mengelola server state, seperti data hasil fetch dari API, dengan fitur caching, refetching, dan lifecycle management otomatis

4.1 Server State vs Client State
| Client State                | Server State           |
|----------------------------|------------------------|
| UI state (modal, input)    | Data dari API          |
| Disimpan di `useState`     | Disimpan di cache      |
| Synchronous                | Asynchronous           |
| Mudah dikontrol            | Sulit tanpa tools      |

Masalah utama Fetch API biasa:
* Tidak ada cache
* Refetch manual
* State loading/error berulang

4.2 Query Lifecycle

Tahapan query:
* Idle – belum dijalankan
* Loading – request berjalan
* Success – data tersedia
* Error – request gagal
* Stale – data lama
* Refetching – ambil ulang data

`useQuery({
  queryKey: ["users"],
  queryFn: fetchUsers
});
`

4.3 Caching & Refetching

Caching

* Data disimpan otomatis di memory
* Request tidak diulang jika data masih valid

Refetching

Terjadi otomatis saat:
* Window focus
* Network reconnect
* Interval waktu tertentu
* Ini meningkatkan performance dan UX secara signifikan.


### Studi Kasus 1: Fetch API Fundamentals

Permasalahan
Data kursus harus diambil dari API backend.

Tugas
Lakukan fetch data kursus menggunakan Fetch API dan tampilkan di console.

Endpoint (Dummy)
GET /api/courses

Tujuan
* Memahami request GET
* Parsing response JSON

***

### Studi Kasus 2: Async/Await

Permasalahan
Kode .then() sulit dibaca saat logic bertambah.

Tugas
Refactor fetch data kursus menggunakan async/await.

Output
* Fungsi async
* Data dikembalikan sebagai return value

***

### Studi Kasus 3: Loading & Error Handling

Permasalahan
User tidak tahu apakah data sedang dimuat atau gagal.

Tugas

Implementasikan:
* Loading indicator
* Error message

Requirement
* Tampilkan teks Loading... saat fetch
* Tampilkan error jika request gagal
* Tampilkan list kursus jika berhasil

### Sumber Referensi

MDN Web Docs – Fetch API
https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API

MDN – Async / Await
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function

Handling Fetch Errors
https://developer.mozilla.org/en-US/docs/Web/API/Response/ok

TanStack Query – Official Docs
https://tanstack.com/query/latest

React Docs – Fetching Data
https://react.dev/learn/synchronizing-with-effects
