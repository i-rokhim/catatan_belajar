# Catatan Belajar Coding

Aplikasi catatan belajar sederhana dengan Django. Setiap pengguna punya akun
sendiri dan hanya melihat catatannya sendiri.

Situs live: https://irokhim.pythonanywhere.com

## Fitur
- Tambah, lihat, edit, dan hapus catatan (judul, kategori, prioritas, isi, tanggal)
- Registrasi, login, dan logout
- Catatan dibatasi per pengguna
- Pencarian catatan berdasarkan judul
- Prioritas catatan: Rendah, Normal, atau Tinggi
- Filter daftar berdasarkan prioritas lewat dropdown. Pilihan tetap terbawa saat mencari dan tetap terlihat setelah halaman dimuat ulang

## Teknologi
- Python dan Django
- SQLite (database bawaan Django)
- PythonAnywhere (paket gratis) untuk hosting

## Menjalankan di Windows (CMD)

    cd C:\catatan_belajar
    python -m venv venv
    venv\Scripts\activate
    pip install -r requirements.txt
    python manage.py migrate
    python manage.py createsuperuser
    python manage.py runserver

Buka http://127.0.0.1:8000/ di browser.

## Menjalankan tes

    python manage.py test

Tes memastikan:
- pengguna hanya melihat catatannya sendiri
- pengguna tidak bisa mengedit atau menghapus catatan orang lain
- pengguna yang belum login dialihkan ke halaman login
- pencarian judul berjalan
- nilai bawaan prioritas adalah Normal dan prioritas dari formulir tersimpan ke database
- filter prioritas hanya menampilkan catatan yang cocok
- dropdown prioritas menampilkan pilihan yang sedang aktif

## Catatan
- `db.sqlite3` tidak ikut git, jadi database dibuat ulang lewat `migrate`.
- Halaman admin: http://127.0.0.1:8000/admin/
- Situs berjalan di paket gratis PythonAnywhere dan bisa nonaktif kalau tidak diperpanjang tiap bulan.