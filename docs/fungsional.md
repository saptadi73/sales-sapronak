# Dokumentasi Fungsional Sales Sapronak

## Konfigurasi aplikasi

Aplikasi frontend menggunakan konfigurasi production tetap:

- URL Odoo: `https://siskab.kanjabung.com`
- Database: `odoo_prod`
- URL aplikasi: `https://sapronak.kanjabung.com`

URL Odoo dan database tidak dapat diubah dari halaman login. Pengguna hanya memasukkan login dan password Odoo.

Aplikasi juga dapat dipasang sebagai PWA dari Chrome pada perangkat mobile. Gunakan menu Chrome **Install app** atau **Tambahkan ke layar utama** setelah membuka URL aplikasi.

## Alur login

1. Pengguna membuka halaman `/login`.
2. Aplikasi menampilkan URL Odoo dan database production sebagai informasi read-only.
3. Pengguna mengisi login dan password.
4. Frontend mengirim `POST /api/sales/authenticate` ke `https://siskab.kanjabung.com` dengan payload:

   ```json
   {
     "login": "user@example.com",
     "password": "secret",
     "db": "odoo_prod"
   }
   ```

5. Jika berhasil, session Odoo disimpan di browser dan pengguna diarahkan ke halaman QR Generator.
6. Request berikutnya menggunakan URL Odoo dan database production yang sama.

## Session dan logout

- Session menyimpan data autentikasi di localStorage dengan key `sales-odoo-session`.
- Saat aplikasi memulihkan session, URL Odoo dan database selalu di-reset ke konfigurasi production.
- Logout menghapus session pengguna, tetapi tidak mengubah konfigurasi production.

## Ganti password

Menu **Ganti Password** tersedia setelah pengguna login. Form meminta password saat ini, password baru minimal 8 karakter, dan konfirmasi password baru.

Frontend mengirim `POST /api/change-password` ke proxy Nginx aplikasi. Proxy meneruskan request ke endpoint Odoo `/change_password` dengan header autentikasi yang dibutuhkan backend. Setelah berhasil, session dihapus dan pengguna harus login kembali dengan password baru.

## Endpoint fungsional utama

Frontend menggunakan endpoint sales di bawah base URL Odoo:

- `/api/sales/authenticate`
- `/api/sales/products`
- `/api/sales/customer-detail-by-qr`
- `/api/sales/customer-accounting-summary-by-qr`
- `/api/sales/orders-by-qr`
- `/api/sales/draft-order`
- `/api/sales/draft-order/bon-kering`
- `/api/sales/draft-order/bon-partus`
- `/api/sales/draft-order/bon-reguler`
- `/api/sales/draft-order/non-ongkir`
- `/api/sales/minimarket/*`
- `/api/sales/susu-olahan/*`

Endpoint selain autentikasi membutuhkan session user yang valid.

## Deployment production

Build dibuat dengan:

```sh
npm run build
```

Hasil build statis diletakkan di `/var/www/sapronak` dan dilayani Nginx pada `sapronak.kanjabung.com` dengan HTTPS.

Konfigurasi Nginx pada `deploy/nginx-sapronak.conf` perlu dipasang agar route proxy ganti password aktif. Backend Odoo lokal menyediakan endpoint `/change_password`, tetapi CORS backend saat ini belum mengizinkan header `db`, `login`, dan `password`; proxy same-origin menghindari kebutuhan membuka header tersebut ke browser.
