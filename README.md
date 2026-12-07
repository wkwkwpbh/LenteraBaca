# LenteraBaca

Website peminjaman buku perpustakaan (Laravel 13, SQLite, Blade). Ada dua peran: **admin** dan **anggota**.

## Fitur
- **Anggota:** daftar sendiri, masuk, melihat katalog, meminjam (7 hari, maks. 3 buku), mengembalikan, ubah profil, hapus akun.
- **Admin:** memantau semua peminjaman (siapa, buku apa, jatuh tempo, terlambat), CRUD buku, CRUD anggota.
- Stok berkurang otomatis saat dipinjam. Buku/anggota yang masih punya pinjaman aktif tidak bisa dihapus.

## Persyaratan
PHP 8.3+ (ekstensi `sqlite3`, `mbstring`, `openssl`, `pdo_sqlite`), [Composer](https://getcomposer.org), VS Code.
Ekstensi VS Code yang disarankan akan muncul otomatis (lihat `.vscode/extensions.json`).

## Menjalankan
Buka folder ini di VS Code, lalu di terminal (`Ctrl+``):

```bash
composer install
cp .env.example .env        # Windows PowerShell: copy .env.example .env
php artisan key:generate
php artisan migrate --seed  # jika ditanya membuat database.sqlite, jawab yes
php artisan serve
```

Buka http://127.0.0.1:8000

## Akun contoh (dari seeder)
| Peran | Email | Kata sandi |
|---|---|---|
| Admin | admin@lenterabaca.id | admin123 |
| Anggota | anggota@lenterabaca.id | anggota123 |

Ganti kata sandi admin sebelum dipakai sungguhan.

## Struktur penting
- `routes/web.php` semua route
- `app/Http/Controllers` (`Admin/` untuk panel admin), `app/Http/Middleware/AdminOnly.php`
- `app/Models` `User`, `Book`, `Loan`
- `database/migrations`, `database/seeders/DatabaseSeeder.php`
- `resources/views` tampilan Blade, `public/css/app.css` gaya
- Logo: `public/images/logo.png` (header) dan `public/images/logo-icon.png` (ikon tab browser), dipasang di `resources/views/layouts/app.blade.php`

## Ide pengembangan
Denda keterlambatan, perpanjangan pinjaman, pagination, ekspor CSV, notifikasi email jatuh tempo.
