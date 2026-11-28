# Kelas Kita

Folder ini berisi file aplikasi saja. Cara pasang:

1. `composer create-project laravel/laravel kelas-kita`
2. Salin isi folder `kelas/` ke dalam proyek tersebut (gabungkan, timpa jika ditanya).
3. Atur database di `.env`, lalu tambahkan `APP_TIMEZONE=Asia/Jakarta`.
4. `php artisan migrate`
5. `php artisan serve`, buka http://localhost:8000

Catatan: aplikasi belum punya login. Jika dipasang online, lindungi dengan login atau akses terbatas.
