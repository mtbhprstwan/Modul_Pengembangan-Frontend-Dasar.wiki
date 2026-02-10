## Token Management
### Pendahuluan
Token management adalah bagian krusial dari authentication & authorization di aplikasi web modern. Kesalahan dalam mengelola token dapat menyebabkan kebocoran data, session hijacking, dan akses ilegal. Bab ini membahas alur autentikasi frontend, perbedaan access token & refresh token, strategi penyimpanan token, serta pertimbangan keamanan.

***

### 1. Authentication Flow (Frontend)

Authentication flow adalah alur proses login–logout dari sudut pandang frontend, mulai dari user memasukkan kredensial hingga aplikasi dapat mengakses API yang dilindungi.

Alur Umum Authentication (Frontend):
* User mengisi email & password
* Frontend mengirim request ke API /login
* Backend memvalidasi kredensial
* Backend mengirim access token (+ refresh token)
* Frontend menyimpan token
* Frontend menyertakan token saat request API
* Token expired → refresh token digunakan

Ilustrasi Sederhana:

User → Login Form → API Login
                ← Access Token
Frontend → API Protected (Authorization Header)

Contoh Request Login
```
await fetch("/api/login", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ email, password })
});
```

***

### 2. Access Token vs Refresh Token

Access Token
* Digunakan untuk mengakses API
* Umur pendek (misalnya 5–15 menit)
* Dikirim di setiap request
* Authorization: Bearer <access_token>

Refresh Token
* Digunakan untuk mendapatkan access token baru
* Umur lebih panjang (hari / minggu)
* Tidak dikirim ke setiap request API

Perbandingan
| Aspek      | Access Token             | Refresh Token          |
|------------|--------------------------|------------------------|
| Fungsi     | Akses API                | Perbarui token         |
| Umur       | Pendek                   | Panjang                |
| Frekuensi  | Setiap request           | Saat expired           |
| Risiko     | Lebih sering terekspos   | Harus lebih aman       |

***

### 3. Token Storage Strategy
Pilihan Penyimpanan Token

1. LocalStorage
* Mudah digunakan
* Rentan XSS
* Tidak aman untuk refresh token
* localStorage.setItem("token", accessToken);

2. SessionStorage
* Hilang saat tab ditutup
* rentan XSS

3. HttpOnly Cookie (Recommended)
* Tidak bisa diakses JavaScript
* Lebih aman dari XSS
* Perlu konfigurasi backend

Set-Cookie: refreshToken=xxx; HttpOnly; Secure;

Strategi yang Direkomendasikan
| Token         | Penyimpanan        |
|---------------|--------------------|
| Access Token  | Memory (state)     |
| Refresh Token | HttpOnly Cookie    |

***

### 4. Security Considerations

1. Hindari Menyimpan Token Sensitif di LocalStorage
* Rentan terhadap XSS
* Script berbahaya bisa mencuri token

2. Gunakan HTTPS
* Token bisa disadap di HTTP
* HTTPS adalah wajib

3. Implementasi Token Expiration
* Access token harus short-lived
* Batasi dampak jika token bocor

4. Logout = Hapus Token
* Hapus access token di frontend
* Invalidate refresh token di backend

5. Gunakan CSRF Protection
Jika menggunakan cookie:
* CSRF token
* SameSite cookie (Lax / Strict)

***

## Studi Kasus: Token Management pada Aplikasi EduSmart
Anda membangun Aplikasi EduSmart Dashboard dengan fitur login dan halaman yang hanya bisa diakses user terautentikasi.

## Studi Kasus 1: Merancang Authentication Flow

Tugas
Gambarkan alur:
* Login
* Akses halaman protected
* Logout

Tujuan
* Memahami peran frontend dalam autentikasi.

***

### Studi Kasus 2: Implementasi Access Token

Tugas
* Simpan access token di memory/state
* Sertakan token di header setiap request API
`
fetch("/api/profile", {
  headers: {
    Authorization: `Bearer ${accessToken}`
  }
});
`

***

## Sumber Referensi

OWASP – Authentication Cheat Sheet
https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html

OWASP – Token Storage
https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html

MDN – HTTP Authentication
https://developer.mozilla.org/en-US/docs/Web/HTTP/Authentication

JWT Best Practices
https://datatracker.ietf.org/doc/html/rfc8725

Web Security Basics (MDN)
https://developer.mozilla.org/en-US/docs/Web/Security
