**DESKRIPSI**
Repository ini berisi analisis praktikum kerentanan web application yang mencakup empat jenis serangan utama:

SQL Injection - Manipulasi query database
Cross-Site Scripting (XSS) - Injeksi script berbahaya
Upload Vulnerability - Eksploitasi fitur upload file
Broken Access Control - Bypass otorisasi akses

Setiap kerentanan memiliki dua versi: VULNERABLE (Rentan) dan SAFE (Aman) untuk mendemonstrasikan perbedaan implementasi keamanan.
TEKNIK MITIGASI UMUM
Input Validation

Gunakan whitelist, bukan blacklist
Validasi tipe data (string, integer, email, dll)
Batasi panjang input
Strip karakter berbahaya

Database Security

Selalu gunakan prepared statements
Implementasi principle of least privilege
Hash password dengan algoritma kuat
Hindari error message yang expose struktur DB

Output Encoding

Encode semua output ke HTML
Gunakan htmlspecialchars() atau library sanitizer
Implementasi CSP (Content Security Policy)
Set proper HTTP headers

File Upload Security

Whitelist ekstensi file
Validasi MIME type
Rename file dengan random string
Simpan di luar web root
Scan dengan antivirus
Batasi ukuran file

Access Control

Implementasi RBAC
Validasi authorization di setiap request
Gunakan UUID/hash untuk identifier
Generate token untuk aksi sensitif
Session validation (IP, expire time)
Rate limiting untuk prevent brute force
