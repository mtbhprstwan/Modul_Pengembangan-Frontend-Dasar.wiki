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
* User login → backend mengirim:
 * Access Token (short-lived)
 * Refresh Token (long-lived, HttpOnly cookie)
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

