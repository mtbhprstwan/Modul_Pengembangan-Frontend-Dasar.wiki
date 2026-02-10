## TanStack Query

### Pendahuluan
Dalam aplikasi frontend modern, pengelolaan data dari server (API) menjadi semakin kompleks: loading, error, caching, refetching, pagination, hingga sinkronisasi data. TanStack Query hadir untuk menyederhanakan pengelolaan server state, menggantikan pola fetch manual yang berulang dan sulit dirawat.

### 1. Fetch API & Server State Concept

Server state adalah data yang:
* Berasal dari server (API)
* Bisa berubah tanpa sepengetahuan client
* Bersifat asynchronous
* Perlu sinkronisasi ulang

Perbandingan Server State vs Client State
| Client State                   | Server State                     |
|-------------------------------|----------------------------------|
| UI state (modal, form)        | Data API (users, posts)          |
| Sinkron                       | Asinkron                         |
| `useState` / `useReducer`     | TanStack Query                  |
| Mudah dikontrol               | Kompleks tanpa tools             |

***

### 2. useQuery & useMutation

2.1 useQuery

useQuery digunakan untuk mengambil (read) data dari server.

Struktur Dasar
`useQuery({
  queryKey: ["users"],
  queryFn: fetchUsers
});
`

Contoh Implementasi
```
import { useQuery } from "@tanstack/react-query";
const fetchUsers = async () => {
  const res = await fetch("/api/users");
  if (!res.ok) throw new Error("Error fetch users");
  return res.json();
};
function UserList() {
  const { data, isLoading, error } = useQuery({
    queryKey: ["users"],
    queryFn: fetchUsers
  });
  if (isLoading) return <p>Loading...</p>;
  if (error) return <p>Error</p>;
  return (
    <ul>
      {data.map((u: any) => (
        <li key={u.id}>{u.name}</li>
      ))}
    </ul>
  );
}
```

2.2 useMutation

useMutation digunakan untuk mengubah data server (POST, PUT, DELETE).

Contoh useMutation
```import { useMutation, useQueryClient } from "@tanstack/react-query";
function AddUser() {
  const queryClient = useQueryClient();
  const mutation = useMutation({
    mutationFn: (newUser: any) =>
      fetch("/api/users", {
        method: "POST",
        body: JSON.stringify(newUser)
      }),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["users"] });
    }
  });
  return (
    <button onClick={() => mutation.mutate({ name: "Budi" })}>
      Tambah User
    </button>
  );
}
```

Konsep Penting
* invalidateQueries → trigger refetch
* Sinkronisasi otomatis data setelah mutation

***

### 3. Caching & Refetching

Caching
TanStack Query menyimpan data hasil fetch di cache.

Keuntungan:
* Request tidak diulang
* UI lebih cepat
* Hemat bandwidth

Stale Time
`useQuery({
  queryKey: ["users"],
  queryFn: fetchUsers,
  staleTime: 1000 * 60 // 1 menit
});
`
Refetching Otomatis

Refetch terjadi saat:
* Window focus
* Network reconnect
* Query di-invalidasi
* Interval tertentu

***

### 4. Pagination

Masalah
API mengembalikan data dalam jumlah besar → lambat & berat.

Solusi Pagination
TanStack Query mendukung pagination dengan queryKey dinamis.

Contoh Pagination
```
const fetchPosts = async ({ pageParam = 1 }) => {
  const res = await fetch(`/api/posts?page=${pageParam}`);
  return res.json();
};
useQuery dengan Page
const [page, setPage] = useState(1);
const { data, isLoading } = useQuery({
  queryKey: ["posts", page],
  queryFn: () => fetchPosts({ pageParam: page }),
  keepPreviousData: true
});
```
Keuntungan
* UX halus
* Data lama tetap tampil saat fetch halaman baru

***


## Studi Kasus: TanStack Query pada Dashboard EduSmart

Konteks Umum
Anda membangun Dashboard EduSmart yang menampilkan data materi pembelajaran dari API /api/materi.

### Studi Kasus 1: Migrasi Fetch API ke useQuery
Masalah
* Fetch data ditulis di useEffect
* Loading & error berulang
Tugas
* Refactor ke useQuery.
Tujuan
* Menghilangkan fetch manual
* Memanfaatkan cache

### Studi Kasus 2: Menambah Data dengan useMutation

Tugas

Tambahkan fitur Tambah Materi:
* POST data ke server
* Setelah sukses, list otomatis update
Fokus
* useMutation
* invalidateQueries

### Studi Kasus 3: Caching & Refetching Strategy

Tugas
* Atur staleTime
* Aktifkan refetch saat window focus
* Amati perbedaan performa
Tujuan
* Memahami lifecycle query
* Optimasi UX

### Studi Kasus 4: Pagination Materi

Tugas
* Tampilkan materi per halaman
* Tambahkan tombol Next & Previous
* Gunakan keepPreviousData

Indikator Keberhasilan
* Tidak ada flicker UI
* Data berpindah halaman dengan halus

***

## Sumber Referensi

TanStack Query Official Docs
https://tanstack.com/query/latest

React Query – Queries
https://tanstack.com/query/latest/docs/framework/react/guides/queries

React Query – Mutations
https://tanstack.com/query/latest/docs/framework/react/guides/mutations

Caching & Invalidation
https://tanstack.com/query/latest/docs/framework/react/guides/query-invalidation

Pagination Guide
https://tanstack.com/query/latest/docs/framework/react/guides/paginated-queries
