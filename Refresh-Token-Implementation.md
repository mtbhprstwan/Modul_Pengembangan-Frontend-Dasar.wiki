## Refresh Token Implementation
### Pendahuluan
Refresh token implementation adalah inti dari arsitektur autentikasi modern. Tujuannya adalah menjaga user tetap login dengan aman tanpa harus menyimpan token sensitif secara berisiko atau memaksa user login ulang terlalu sering. Bab ini membahas alur refresh token, auto token renewal, logout & session handling, serta best practice arsitektur autentikasi.

***

### 1. Refresh Token Flow

Refresh token flow adalah mekanisme untuk:
* Mengganti access token yang expired
* Tanpa user login ulang
* Dengan tetap menjaga keamanan session

Alur Standar Refresh Token
* User login → backend mengirim: Access Token (short-lived) , Refresh Token (long-lived, HttpOnly cookie)
* Frontend menyimpan access token (memory)
* Frontend mengakses API protected
* Access token expired → API mengembalikan 401 Unauthorized
* Frontend memanggil endpoint /refresh
* Backend memvalidasi refresh token
* Backend mengirim access token baru
* Request awal diulang secara otomatis

Ilustrasi Alur

**Request API** → **401 Unauthorized**  
↓  
**Call `/refresh`**  
↓  
**Access Token Baru**  
↓  
**Retry Request**


***

### 2. Auto Token Renewal

Auto token renewal adalah mekanisme otomatis di frontend untuk:
* Mendeteksi access token expired
* Meminta token baru
* Mengulang request tanpa interaksi user
Pendekatan Umum
* Gunakan HTTP interceptor (Axios / Fetch wrapper)
* Tangani error 401 Unauthorized
* Gunakan single refresh request (hindari race condition)

Konsep Fetch Wrapper
```
async function fetchWithAuth(url: string, options: RequestInit = {}) {
  let res = await fetch(url, {
    ...options,
    headers: {
      ...options.headers,
      Authorization: `Bearer ${accessToken}`,
    },
  });

  if (res.status === 401) {
    await refreshToken();
    res = await fetch(url, {
      ...options,
      headers: {
        ...options.headers,
        Authorization: `Bearer ${accessToken}`,
      },
    });
  }

  return res;
}
```

***

### 3. Logout & Session Handling

Alur Logout Aman
1. Frontend memanggil /logout
2. Backend:
* Menghapus / blacklist refresh token
* Menghapus cookie
3. Frontend:
* Menghapus access token dari memory
* Redirect ke halaman login

Session Expired Handling
Jika refresh token:
* Expired
* Tidak valid
* Dicabut backend

Maka frontend harus:
* Menganggap session berakhir
* Redirect ke login
* Menampilkan pesan “Session expired”

Contoh Handling
`try {
  await refreshToken();
} catch {
  logout();
}
`

***

### 4. Best Practice Auth Architecture

Prinsip Arsitektur yang Baik
1. Short-lived Access Token
* 5–15 menit
* Membatasi dampak token bocor
2. Refresh Token di HttpOnly Cookie
* Tidak bisa diakses JavaScript
* Lebih aman dari XSS
3. Stateless Access Token
* Tidak disimpan di database
* Validasi via signature
4. Stateful Refresh Token
* Disimpan backend
* Bisa dicabut kapan saja
5. Clear Separation of Responsibility

| Komponen  | Tanggung Jawab                         |
|-----------|----------------------------------------|
| Frontend  | Simpan access token, retry request     |
| Backend   | Validasi token, refresh, revoke        |
| Browser   | Simpan cookie aman                     |

***

## Sumber Referensi

OWASP – Authentication Cheat Sheet
https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html

OWASP – Session Management Cheat Sheet
https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html

MDN – HTTP Authentication
https://developer.mozilla.org/en-US/docs/Web/HTTP/Authentication

JWT Best Current Practices (RFC 8725)
https://datatracker.ietf.org/doc/html/rfc8725

Auth Architecture Best Practices
https://auth0.com/docs/secure/tokens/refresh-tokens