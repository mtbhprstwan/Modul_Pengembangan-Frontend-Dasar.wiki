## Integrasi React ke TanStack Query
### Pendahuluan
Pada bab-bab sebelumnya, React telah digunakan untuk mengelola UI dan client state, sementara data dari server masih sering dikelola secara manual. Pada bab ini, kita mengintegrasikan React dengan TanStack Query untuk mengelola server state secara deklaratif, efisien, dan scalable.

TanStack Query membantu React:
* Mengelola data fetching
* Menangani loading & error
* Melakukan mutation data
* Menjaga cache tetap sinkron

***

### 1. Data Fetching dengan TanStack Query

**Konsep Dasar**
Dalam TanStack Query, data fetching dilakukan menggunakan hook useQuery. Hook ini secara otomatis mengelola:
* Status loading
* Error handling
* Caching data
* Refetching

Fokus React bergeser dari how to fetch menjadi what to render.

Struktur useQuery
`
useQuery({
  queryKey: [...],
  queryFn: async () => {}
});
`
* queryKey → identitas unik data
* queryFn → fungsi pengambil data

Contoh Integrasi di React
```
const fetchMateri = async () => {
  const res = await fetch("/api/materi");
  if (!res.ok) throw new Error("Gagal fetch data");
  return res.json();
};

function MateriList() {
  const { data, isLoading, error } = useQuery({
    queryKey: ["materi"],
    queryFn: fetchMateri
  });

  if (isLoading) return <p>Loading...</p>;
  if (error) return <p>Error mengambil data</p>;

  return (
    <ul>
      {data.map((m: any) => (
        <li key={m.id}>{m.title}</li>
      ))}
    </ul>
  );
}
```

Manfaat Integrasi
* Tidak perlu useEffect
* Cache otomatis
* Refetch transparan
* Kode lebih ringkas

***

### 2. Mutation dengan TanStack Query
Konsep Mutation

Mutation digunakan untuk mengubah data server, seperti:
* Menambah data (POST)
* Mengubah data (PUT/PATCH)
* Menghapus data (DELETE)

Mutation dikelola dengan hook useMutation.

Contoh Mutation di React
```import { useMutation, useQueryClient } from "@tanstack/react-query";

const addMateri = async (materi: any) => {
  await fetch("/api/materi", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(materi)
  });
};

function AddMateri() {
  const queryClient = useQueryClient();

  const mutation = useMutation({
    mutationFn: addMateri,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["materi"] });
    }
  });

  return (
    <button onClick={() => mutation.mutate({ title: "Materi Baru" })}>
      Tambah Materi
    </button>
  );
}
```

Keunggulan Mutation
* Status otomatis (isPending, isError, isSuccess)
* Mudah dikombinasikan dengan cache
* Sinkronisasi data terjamin


***
### 3. Invalidate Cache

Cache invalidation adalah proses menandai data cache sebagai tidak valid agar TanStack Query melakukan refetch data terbaru.

Prinsip penting:
* Setelah mutation berhasil, cache lama harus diperbarui.

invalidateQueries
`queryClient.invalidateQueries({
  queryKey: ["materi"]
});
`

Efeknya:
* Data cache dianggap stale
* Query terkait akan refetch otomatis

Strategi Umum

| Kondisi                | Strategi                    |
|------------------------|-----------------------------|
| Setelah tambah data    | Invalidate list             |
| Setelah update data    | Invalidate detail + list    |
| Setelah delete data    | Invalidate list             |

Kesimpulan
* useQuery menangani data fetching dengan rapi
* useMutation menangani perubahan data server
* Cache invalidation menjaga konsistensi data
* Integrasi React + TanStack Query menghasilkan arsitektur frontend yang bersih, scalable, dan robust

***

### Studi Kasus: Integrasi React & TanStack Query pada EduSmart

Konteks Umum
Anda membangun halaman Manajemen Materi EduSmart yang menampilkan dan mengelola data materi dari API /api/materi.

### Studi Kasus 1: Data Fetching

Tugas
* Ambil data materi menggunakan useQuery
* Tampilkan loading dan error state

Tujuan
* Memahami alur data fetching deklaratif.

### Studi Kasus 2: Menambah Data dengan Mutation

Tugas
* Buat form / tombol tambah materi
* Gunakan useMutation untuk POST data

Kriteria
* Tidak ada fetch manual di komponen
* Status mutation ditangani dengan baik

### Studi Kasus 3: Invalidate Cache

Masalah
* Setelah menambah materi, list tidak otomatis update.

Tugas
* Gunakan invalidateQueries
* Pastikan data terbaru muncul tanpa reload halaman


***

## Sumber Referensi

TanStack Query – Official Documentation
https://tanstack.com/query/latest

Queries (useQuery)
https://tanstack.com/query/latest/docs/framework/react/guides/queries

Mutations (useMutation)
https://tanstack.com/query/latest/docs/framework/react/guides/mutations

Query Invalidation
https://tanstack.com/query/latest/docs/framework/react/guides/query-invalidation

Server State Management Concepts
https://tanstack.com/query/latest/docs/framework/react/overview