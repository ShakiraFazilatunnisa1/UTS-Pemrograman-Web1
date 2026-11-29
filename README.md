# Bloomy's — Project 1 & Project 2
### Pemrograman Web 1

Repositori ini berisi dua project pengembangan aplikasi Bloomy's Flower Shop, yaitu **Project 1 (Frontend Website)** dan **Project 2 (Backend CRUD API)** yang dikembangkan sebagai satu kesatuan.

### Project 1 — Bloomy's Flower Shop

Aplikasi website toko bunga online yang menyediakan informasi produk, detail koleksi bunga, autentikasi pengguna, dan fitur pemesanan.

**Teknologi yang digunakan:**
- HTML
- CSS
- JavaScript
- Bootstrap 5
- Bootstrap Icons
- LocalStorage
- WhatsApp Integration

**Fitur utama:**
- Halaman beranda dan informasi Bloomy's.
- Menampilkan koleksi produk bunga.
- Detail produk dan informasi harga.
- Fitur Tanya Kami melalui WhatsApp.
- Registrasi dan login pengguna.
- Fitur lupa password dan reset password.
- Halaman utama setelah login.
- Form pemesanan produk.
- Pengiriman detail pesanan melalui WhatsApp.

### Project 2 — CRUD API Bloomy's

Pengembangan Backend API untuk mengelola data produk Bloomy's menggunakan Node.js dan Express.

**Teknologi yang digunakan:**
- Node.js
- Express.js
- JavaScript
- Bruno

**Fitur CRUD API:**
- **Create:** Menambahkan produk baru.
- **Read:** Menampilkan seluruh produk dan detail produk berdasarkan ID.
- **Update:** Memperbarui data produk berdasarkan ID.
- **Delete:** Menghapus produk berdasarkan ID.

Data awal produk menggunakan data dummy dari Project 1 (`data.js`). Data API disimpan sementara di memori server dan tidak menggunakan database.

---

## Struktur Folder

```text
Bloomys/
│
├── BE-P2/
│   ├── Bloomys_API/
│   │   ├── Create Product.yml
│   │   ├── Delete Product.yml
│   │   ├── Get Product.yml
│   │   ├── Get Product by ID.yml
│   │   ├── Update Product.yml
│   │   └── opencollection.yml
│   │
│   ├── server.js
│   ├── package.json
│   └── package-lock.json
│
├── FE-P1/
│   ├── CSS/
│   │   └── style.css
│   │
│   ├── JavaScript/
│   │   ├── app.js
│   │   ├── data.js
│   │   └── pemesanan.js
│   │
│   ├── image/
│   │
│   ├── index.html
│   ├── registrasi.html
│   ├── login.html
│   ├── menu-utama.html
│   ├── detail.html
│   └── pemesanan.html
│
├── Screenshot/
│   ├── Bruno/
│   │   ├── Create_product.png
│   │   ├── Delete_product.png
│   │   ├── Get_product.png
│   │   ├── Get_product_by_id.png
│   │   └── Update_product.png
│   │
│   └── Tampilan_web/
│
├── package-lock.json
└── README.md
```

---

# Dokumentasi Project 1
## Bloomy's Flower Shop

### 1. Tampilan Bloomy's

**Beranda**
![Beranda](./Screenshot/Tampilan_web/Beranda.png)

**Tentang Bloomy's**
![Tentang Bloomy's](./Screenshot/Tampilan_web/Tentang_bloomys.png)

**Koleksi Produk**
![Koleksi Produk](./Screenshot/Tampilan_web/Product_bloomys.png)

**Detail Produk**
![Detail Produk](./Screenshot/Tampilan_web/Detail-product.png)

**Footer Web**
![Footer Bloomy's](./Screenshot/Tampilan_web/Footer_bloomys.png)

**Fitur Tanya Kami melalui WhatsApp**
![Template Tanya Kami](./Screenshot/Tampilan_web/Template_tanyakami.png)

**Template Chat Tanya Kami**
![Tanya Kami](./Screenshot/Tampilan_web/Tanya_kami.png)


### 2. Autentikasi Pengguna

**NavBar**
![Navbar_login_regist](./Screenshot/Tampilan_web/Navbar_login_regist.png)

**Registrasi Akun**
![Registrasi](./Screenshot/Tampilan_web/Registrasi_akun.png)

**Login Akun**
![Login](./Screenshot/Tampilan_web/Login_akun.png)

**Reset Password**
![Reset Password](./Screenshot/Tampilan_web/Reset_password.png)

**Footer Web**
![Footer Bloomy's](./Screenshot/Tampilan_web/Footer_bloomys.png)


### 3. Halaman Utama dan Pemesanan

**Beranda Setelah Login**
![Beranda Setelah Login](./Screenshot/Tampilan_web/Beranda_login.png)

**Produk Penjualan**
![Produk Setelah Login](./Screenshot/Tampilan_web/Product_login.png)

**NavBar Pemesanan**
![Navbar_login_regist](./Screenshot/Tampilan_web/Navbar_login_regist.png)

**Form Pemesanan**
![Form Pemesanan](./Screenshot/Tampilan_web/Form_pemesanan.png)

**Footer Web**
![Footer Bloomy's](./Screenshot/Tampilan_web/Footer_bloomys.png)

**Pemesanan Melalui Whatsapp**
![Pemesanan](./Screenshot/Tampilan_web/Pemesanan.png)

**Template Chat Pemesanan**
![Template Pemesanan](./Screenshot/Tampilan_web/Template_pemesanan.png)


### 5. Integrasi Media Sosial

![Instagram](./Screenshot/Tampilan_web/Footer_ig.png)

![WhatsApp](./Screenshot/Tampilan_web/Footer_wa.png)

---

# Dokumentasi Project 2
## CRUD API Bloomy's

### 1. Persiapan dan Menjalankan API

Pastikan Node.js sudah terinstal pada perangkat.

Buka terminal pada folder project, kemudian jalankan perintah berikut:

```bash
cd BE-P2
```

Instal seluruh dependencies:

```bash
npm install
```

Jalankan server API:

```bash
npm start
```

Jika berhasil, terminal akan menampilkan:

```text
Bloomy's API berjalan di http://localhost:3000
```

### 2. Endpoint API

Base URL:

```text
http://localhost:3000/api/products
```

| Method | Endpoint | Fungsi |
|:---|:---|:---|
| GET | `/api/products` | Menampilkan seluruh produk |
| GET | `/api/products/:id` | Menampilkan produk berdasarkan ID |
| POST | `/api/products` | Menambahkan produk baru |
| PUT | `/api/products/:id` | Memperbarui produk berdasarkan ID |
| DELETE | `/api/products/:id` | Menghapus produk berdasarkan ID |

### 3. Contoh Request Body

**POST — Tambah Produk**

```json
{
  "name": "Tulip Bouquet",
  "price": 190000,
  "image": "image/tulip.JPEG",
  "description": "Buket bunga tulip yang elegan."
}
```

**PUT — Update Produk**

```json
{
  "name": "Tulip Bouquet Premium",
  "price": 220000,
  "image": "image/tulip.JPEG",
  "description": "Buket bunga tulip premium."
}
```

### 4. Hasil Pengujian API Menggunakan Bruno

Pengujian dilakukan menggunakan aplikasi Bruno untuk memastikan setiap endpoint CRUD dapat berjalan dengan baik.

#### GET — Menampilkan Seluruh Produk

![Get Product](./Screenshot/Bruno/Get_product.png)

#### GET — Menampilkan Produk Berdasarkan ID

![Get Product by ID](./Screenshot/Bruno/Get_product_by_id.png)

#### POST — Menambahkan Produk

![Create Product](./Screenshot/Bruno/Create_product.png)

#### PUT — Memperbarui Produk

![Update Product](./Screenshot/Bruno/Update_product.png)

#### DELETE — Menghapus Produk

![Delete Product](./Screenshot/Bruno/Delete_product.png)

---

## Catatan

- Project 1 dan Project 2 berada dalam satu repository GitHub.
- Project 2 menggunakan data dummy yang diambil dari file `FE-P1/JavaScript/data.js`.
- API menggunakan penyimpanan sementara di memori server, sehingga perubahan data akan kembali ke data awal ketika server dijalankan ulang.
- Pengujian endpoint API dilakukan menggunakan Bruno.
- Dokumentasi tampilan website dan hasil pengujian API tersedia di folder `Screenshot/`.

---

**Bloomy's Flower Shop**

*Flowers make every moment beautiful.*
