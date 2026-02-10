## Routing & Middleware
Routing adalah mekanisme untuk mengatur navigasi antar halaman dalam aplikasi Single Page Application (SPA). Pada aplikasi modern, routing tidak hanya soal berpindah halaman, tetapi juga mencakup keamanan, kontrol akses, dan middleware logic seperti autentikasi dan otorisasi.

***

### 1. React Router Advanced
Konsep Dasar

React Router memungkinkan kita memetakan URL ke komponen React tanpa reload halaman.
```
<Routes>
  <Route path="/" element={<Home />} />
  <Route path="/login" element={<Login />} />
</Routes>
```

Nested Routes

Digunakan untuk layout bertingkat (dashboard, admin panel).
```<Route path="/dashboard" element={<DashboardLayout />}>
  <Route path="profile" element={<Profile />} />
  <Route path="materi" element={<Materi />} />
</Route>
```

📌 URL:
/dashboard/profile
/dashboard/materi



Dynamic Routes

Digunakan untuk halaman detail.
```
<Route path="/materi/:id" element={<MateriDetail />} />
const { id } = useParams();
```

Programmatic Navigation
Navigasi melalui kode.
```const navigate = useNavigate();
navigate("/dashboard");
```

***

### 2. Protected Routes

Masalahnya tidak semua halaman boleh diakses semua user:
* Dashboard
* Profile
* Admin panel

Konsep Protected Route adalah pembungkus (wrapper) yang:
* Mengecek status autentikasi
* Mengizinkan atau menolak akses

Contoh Protected Route

```import { Navigate } from "react-router-dom";
function ProtectedRoute({ isAuth, children }: any) {
  if (!isAuth) {
    return <Navigate to="/login" replace />;
  }
  return children;
}
Penggunaan
<Route
  path="/dashboard"
  element={
    <ProtectedRoute isAuth={isLoggedIn}>
      <Dashboard />
    </ProtectedRoute>
  }
/>
```

***

Ini adalah bentuk middleware sederhana di level routing.

### 3. Middleware Pattern (Frontend)
Middleware pattern adalah pola untuk menyisipkan logic di antara request dan response, atau sebelum halaman dirender.

Di frontend, middleware digunakan untuk:
* Auth check
* Role check
* Redirect logic
* Logging

Middleware sebagai Wrapper
```
function AuthMiddleware({ children }: any) {
  const isAuth = useAuthStore(state => state.isAuth);
  if (!isAuth) {
    return <Navigate to="/login" />;
  }
  return children;
}
```


Chained Middleware
<AuthMiddleware>
  <RoleMiddleware role="admin">
    <AdminPage />
  </RoleMiddleware>
</AuthMiddleware>

Pola ini membuat logic:
* Modular
* Reusable
* Mudah diuji

***

### 4. Role-Based Access Control (RBAC)
RBAC adalah mekanisme pembatasan akses berdasarkan role user.

Contoh Role
* student
* instructor
* admin

Struktur Role

type Role = "student" | "admin";

Role Middleware
```
function RoleRoute({ role, children }: any) {
  const userRole = useAuthStore(state => state.role);
  if (userRole !== role) {
    return <Navigate to="/unauthorized" />;
  }
  return children;
}
```

Penggunaan RBAC
```
<Route
  path="/admin"
  element={
    <ProtectedRoute isAuth={isLoggedIn}>
      <RoleRoute role="admin">
        <AdminDashboard />
      </RoleRoute>
    </ProtectedRoute>
  }
/>
```

Best practice:
RBAC di frontend tidak menggantikan backend, hanya lapisan tambahan UX & keamanan.




***

## Studi Kasus: Routing & Middleware pada EduSmart

Konteks Umum

Aplikasi EduSmart memiliki:
* Public pages: Home, Login
* Protected pages: Dashboard, Profile
* Admin pages: Manajemen Materi

### Studi Kasus 1: Advanced Routing
Tugas
Buat struktur routing:
* /
* /login
* /dashboard
* /dashboard/materi
* /dashboard/profile
* /materi/:id

Tujuan
* Memahami nested & dynamic routes.

***

### Studi Kasus 2: Protected Routes

Tugas
* Lindungi semua route /dashboard
* User belum login → redirect ke /login

Fokus
* Auth check
* Redirect logic

***

### Studi Kasus 3: Middleware Pattern

Masalah
* Logic auth & role tersebar di banyak komponen.

Tugas

Refactor menggunakan:
* AuthMiddleware
* RoleMiddleware

Tujuan
* Kode lebih rapi
* Mudah dikembangkan


***

## Sumber Referensi

React Router – Official Documentation
https://reactrouter.com/en/main

Protected Routes Pattern
https://reactrouter.com/en/main/start/tutorial

Role-Based Access Control (OWASP)
https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html

Frontend Middleware Patterns
https://kentcdodds.com/blog/authentication-in-react-applications

SPA Routing Concepts
https://developer.mozilla.org/en-US/docs/Web/API/History_API