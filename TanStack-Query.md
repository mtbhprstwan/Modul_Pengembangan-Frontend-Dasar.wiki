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
