# Bookshelf API 📚

 **Submission Project:** Belajar Membuat Aplikasi Back-End untuk Pemula (Dicoding Indonesia).

Proyek ini adalah RESTful API untuk pengelolaan data buku yang dibangun menggunakan **Node.js** dan framework **Hapi**. Aplikasi ini menerapkan prinsip CRUD (Create, Read, Update, Delete) dan memenuhi seluruh kriteria kelulusan (Mandatory) serta kriteria opsional (Optional) dari submission.

## 🛠️ Teknologi yang Digunakan

* **Runtime Environment:** [Node.js](https://nodejs.org/)
* **Framework:** [@hapi/hapi](https://hapi.dev/)
* **ID Generator:** [Nanoid](https://github.com/ai/nanoid) (Versi 3)
* **Development Tool:** [Nodemon](https://nodemon.io/)
* **Testing:** [Postman](https://www.postman.com/)

## 📂 Struktur Proyek

```text
submission-bookshelf-api/
├── node_modules/       # Dependencies proyek
├── postman/            # Koleksi pengujian Postman
│   ├── Bookshelf API Test.postman_collection.json
│   └── Bookshelf API Test.postman_environment.json
├── src/
│   ├── books.js        # Penyimpanan data in-memory
│   ├── handler.js      # Logika kontroler (Handler)
│   ├── routes.js       # Definisi Route API
│   └── server.js       # Konfigurasi Server
├── package.json        # Manifest proyek & scripts
└── README.md           # Dokumentasi proyek

🚀 Cara Instalasi dan Menjalankan
Ikuti langkah-langkah berikut untuk menjalankan server di komputer lokal Anda (Localhost):

Clone Repository

Bash

git clone https://github.com/Adityabeckham/Bookshelf-API-.git
cd bookshelf-api
Install Dependencies

Bash

npm install
Jalankan Server

Mode Produksi (Sesuai Kriteria Submission):

Bash

npm run start
Mode Pengembangan (Auto-restart dengan Nodemon):

Bash

npm run start-dev
Cek Status Jika berhasil, terminal akan menampilkan:

Plaintext

Server berjalan pada http://localhost:9000
📖 Dokumentasi API
Base URL: http://localhost:9000

1. Menambahkan Buku (Create)
Endpoint: /books

Method: POST

Request Body (JSON):

JSON

{
    "name": "Harry Potter",      // [Wajib] String
    "year": 2010,                // [Wajib] Number
    "author": "J.K Rowling",     // [Wajib] String
    "summary": "Penyihir cilik", // [Wajib] String
    "publisher": "Bloomsbury",   // [Wajib] String
    "pageCount": 100,            // [Wajib] Number
    "readPage": 25,              // [Wajib] Number (readPage <= pageCount)
    "reading": true              // [Wajib] Boolean
}
Validasi:

Jika properti name kosong, server merespons 400 Bad Request.

Jika readPage > pageCount, server merespons 400 Bad Request.

2. Menampilkan Seluruh Buku (Read All)
Endpoint: /books

Method: GET

Query Parameters (Opsional - Fitur Pencarian):

?name=dicoding : Cari buku berdasarkan nama (case insensitive).

?reading=1 : Tampilkan buku yang sedang dibaca.

?reading=0 : Tampilkan buku yang tidak sedang dibaca.

?finished=1 : Tampilkan buku yang sudah selesai dibaca (pageCount === readPage).

?finished=0 : Tampilkan buku yang belum selesai dibaca.

Response (200 OK): Mengembalikan array buku yang berisi id, name, dan publisher.

3. Menampilkan Detail Buku (Read Detail)
Endpoint: /books/{bookId}

Method: GET

Response (200 OK): Mengembalikan seluruh detail properti buku. Jika ID tidak ditemukan, mengembalikan 404 Not Found.

4. Mengubah Data Buku (Update)
Endpoint: /books/{bookId}

Method: PUT

Request Body (JSON): Sama seperti method POST.

Response (200 OK): Berhasil memperbarui buku.

5. Menghapus Buku (Delete)
Endpoint: /books/{bookId}

Method: DELETE

Response (200 OK): Berhasil menghapus buku.

🧪 Pengujian (Testing)
Proyek ini telah lulus uji otomatis menggunakan Postman Collection yang disediakan oleh Dicoding. File konfigurasi pengujian telah disertakan dalam folder postman/.

Cara Menjalankan Test:

Pastikan server berjalan (npm run start).

Buka aplikasi Postman.

Klik Import -> Upload folder postman/ dari proyek ini.

Pada bagian Environment (pojok kanan atas), pilih "Bookshelf API Test".

Buka Collection "Bookshelf API Test", lalu klik tombol Run.

Pastikan semua Test Case (Mandatory & Optional) berwarna Hijau (PASS).

Created by Aditya Beckham 
