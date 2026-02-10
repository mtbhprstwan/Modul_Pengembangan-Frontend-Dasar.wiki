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
