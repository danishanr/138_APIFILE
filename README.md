# Perpustakaan Komik API

RESTful API untuk manajemen autentikasi, genre, dan komik berbasis Node.js, Express, dan Sequelize.

## Alur Pengujian & Endpoint Utama

### 1. Autentikasi
- Registrasi akun pengguna
<img width="1470" height="956" alt="ss registrasi" src="https://github.com/user-attachments/assets/60b3ccf5-7529-4b7a-9b62-585191f27401" />

- Login dan mendapatkan token JWT 
<img width="1920" height="1080" alt="ss login" src="https://github.com/user-attachments/assets/70d22da1-308b-4c02-bf4e-b07c7cdc66ef" />
<img width="1920" height="1080" alt="ss token" src="https://github.com/user-attachments/assets/c48e163c-8e87-4a17-bcb8-7c9c8281c654" />


### 2. Genre (`/api/genre`)
- `POST /api/genre` — Tambah genre baru
<img width="1470" height="956" alt="post genre" src="https://github.com/user-attachments/assets/e48a67dd-24b8-4f9d-8782-0e546f5c5798" />

<img width="1470" height="956" alt="post genre 2" src="https://github.com/user-attachments/assets/209d8074-2c70-46b5-a2b7-55e046172eca" />

- `GET /api/genre` — Lihat daftar genre
<img width="1470" height="956" alt="get genre" src="https://github.com/user-attachments/assets/49b8000f-4ae6-449f-98a5-dd56e262301b" />

- `PUT /api/genre/:id` — Perbarui data genre untuk id 4
<img width="1470" height="956" alt="put genre" src="https://github.com/user-attachments/assets/6772f521-566e-475c-bf93-51a082bfe437" />

- `DELETE /api/genre/:id` — Hapus genre yang tidak dipakai komik
<img width="1470" height="956" alt="delete genre" src="https://github.com/user-attachments/assets/4cae0608-f5a4-408e-b579-c8813b3be38d" />

Hasilnya:
<img width="1470" height="956" alt="get final" src="https://github.com/user-attachments/assets/0fe7609f-2f9c-49ec-870c-c53672ad4086" />


### 3. Komik (`/api/komik`)
- `POST /api/komik` — Tambah komik baru menggunakan `form-data` termasuk upload field `gambar`
<img width="1470" height="956" alt="post komik" src="https://github.com/user-attachments/assets/03723848-94d7-4d18-b374-d7bc75c914ff" />

<img width="1470" height="956" alt="bukti file gambar" src="https://github.com/user-attachments/assets/bbbebba9-4e8f-429e-a899-6cbf68845015" />

- `GET /api/komik` — Lihat daftar komik beserta relasi genre & penulis 
<img width="1470" height="956" alt="get komik" src="https://github.com/user-attachments/assets/4b6ac4c0-a955-42ef-9e7c-24c893a6daff" />



- `PUT /api/komik/:id` — Perbarui data komik
<img width="1470" height="956" alt="put komik" src="https://github.com/user-attachments/assets/528a38e0-9a56-4bdd-a8df-3061159bb8cd" />

- `DELETE /api/komik/:id` — Hapus data komik 
<img width="1470" height="956" alt="delete komik" src="https://github.com/user-attachments/assets/fc1cab5c-b5db-4ffd-82bd-45948f85cfa1" />

