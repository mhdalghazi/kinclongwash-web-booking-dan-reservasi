# KinclongWash: Website Booking & Pembayaran Online Car Wash

> *"clean and fast seperti kilat"*

KinclongWash adalah website pemesanan layanan cuci mobil dan motor secara online. Pelanggan dapat memilih layanan, jenis kendaraan, petugas, jadwal, lalu membayar tanpa antre. Website dibangun dengan **HTML, CSS, dan JavaScript** (tanpa framework) dan memakai **Supabase** untuk autentikasi, database, dan penyimpanan berkas.

Project ini dibuat untuk memenuhi tugas Ujian Akhir Semester mata kuliah **Desain Web**, Program Studi Bisnis Digital, Universitas Syiah Kuala.

| | |
|---|---|
| **Video demonstrasi** | https://drive.google.com/file/d/1ghb0YSN2TgjwgC4Xroptf17GEEl-UZo9/view?usp=sharing |
| **Repository** (https://github.com/mhdalghazi/kinclongwash-web-booking-dan-reservasi.git) 

---

## Latar Belakang Singkat

Car wash konvensional menghadapi masalah yang sama: antrean panjang saat jam ramai, tidak ada sistem reservasi, harga yang berbeda-beda tiap kendaraan, serta pencatatan pesanan yang masih manual. KinclongWash menjawabnya dengan reservasi online, harga transparan per jenis kendaraan, pembayaran non-tunai (simulasi), dan riwayat pesanan yang tersimpan di database.

---

## Fitur

| No | Fitur | Deskripsi |
|---|---|---|
| 1 | **Beranda** | Hero, tagline, layanan unggulan, cara kerja, testimoni, FAQ, dan kontak. |
| 2 | **Daftar Layanan** | 5 layanan (Cuci Reguler, Cuci + Wax, Detailing Interior, Poles Body, Cuci Motor) dengan harga per jenis kendaraan, diambil dari database. |
| 3 | **Pilih Jenis Kendaraan** | Motor, Mobil Kecil, Mobil Sedang/SUV, atau Mobil Besar. Harga menyesuaikan otomatis. |
| 4 | **Pilih Petugas (opsional)** | Daftar petugas beserta foto, spesialisasi, rating, dan ketersediaan, atau pilih bebas. |
| 5 | **Booking Jadwal** | Pilih tanggal dan jam (08:00 sampai 17:00). Tanggal lampau dan slot penuh dinonaktifkan. |
| 6 | **Ringkasan Pesanan** | Rincian layanan, kendaraan, plat nomor, petugas, jadwal, dan total harga. |
| 7 | **Pembayaran (simulasi)** | Transfer Bank, QRIS, atau Bayar di Tempat, dengan unggah bukti bayar. Hasilnya berupa kode booking. |
| 8 | **Login dan Akun** | Daftar, login, lupa password, serta ubah profil dan foto. |
| 9 | **Riwayat Booking** | Daftar pesanan, filter status, detail pesanan, dan pembatalan saat status *Menunggu*. |

---

## Alur Penggunaan

```
Pilih layanan → Pilih kendaraan → Pilih petugas → Pilih tanggal & jam
      → Ringkasan pesanan → Pembayaran → Konfirmasi (kode booking)
```

Kode booking berformat `CW-YYYYMMDD-XXXX`. Status booking: *Menunggu, Dikonfirmasi, Diproses, Selesai, Dibatalkan*. Status pembayaran: *Menunggu, Dibayar, Gagal*.

---

## Teknologi

- **Frontend:** HTML5, CSS3, JavaScript ES6+ (vanilla, tanpa framework)
- **Backend as a Service:** [Supabase](https://supabase.com) (PostgreSQL, Auth, Storage, Row Level Security)
- **Pustaka klien:** `@supabase/supabase-js` (CDN)
- **Ikon dan font:** Lucide Icons, Poppins, dan Inter
- **Hosting:** Netlify
- **Desain:** Figma

## Arsitektur

Website berupa halaman statis. Tidak ada server sendiri: JavaScript di browser memanggil Supabase untuk login, menyimpan, dan mengambil data.

```
Browser (halaman statis) ──► Supabase (Auth + PostgreSQL + Storage)
```

---

## Struktur Proyek

```text
carwash-booking/
├── index.html                 # Beranda
├── README.md
├── assets/                    # Logo, ilustrasi hero, QRIS simulasi, avatar petugas (SVG)
├── css/
│   ├── styles.css             # Design system, navbar, komponen UI, toast, modal, footer
│   ├── home.css               # Tata letak beranda
│   └── pages.css              # Booking bertahap, pembayaran, auth, riwayat, akun
├── js/
│   ├── config.js              # URL & key Supabase, jam operasional, rekening simulasi
│   ├── supabase.js            # Inisialisasi klien & terjemahan error ke Bahasa Indonesia
│   ├── demo-client.js         # Mode simulasi lokal bila Supabase belum dikonfigurasi
│   ├── utils.js               # Format Rupiah/tanggal, validasi, toast, navbar/footer
│   ├── auth.js                # Daftar, login, lupa password, auth guard
│   ├── home.js                # Daftar layanan & FAQ
│   ├── booking.js             # Wizard 4 langkah, cek slot, harga, kirim booking
│   ├── payment.js             # Metode pembayaran, unggah bukti, layar sukses
│   ├── history.js             # Riwayat, filter, detail, pembatalan
│   └── account.js             # Profil & foto akun
├── pages/                     # login, register, forgot-password, booking, payment, history, account
└── database/
    └── schema.sql             # Tabel, indeks, trigger, RLS, Storage, data awal
```

---

## Database

Database memiliki **7 tabel** (ditambah tabel bawaan `auth.users` dari Supabase Auth):

| Tabel | Fungsi |
|---|---|
| `profiles` | Profil pelanggan (nama, telepon, foto). Dibuat otomatis saat pendaftaran. |
| `services` | Katalog layanan. |
| `vehicle_types` | Jenis kendaraan. |
| `service_prices` | Harga layanan per jenis kendaraan. |
| `staff` | Data petugas. |
| `bookings` | Pesanan pelanggan. |
| `payments` | Pembayaran tiap booking. |

> Tambahkan gambar ERD di sini, misalnya `docs/erd.png`:
> `![ERD KinclongWash](docs/erd.png)`

### Keamanan dan Integritas Data

- **Row Level Security (RLS)** aktif di semua tabel. Pelanggan hanya dapat melihat dan membuat booking serta pembayaran miliknya sendiri. Katalog layanan, harga, jenis kendaraan, dan petugas dapat dibaca publik.
- **Anti booking ganda.** Kombinasi petugas, tanggal, dan jam dibuat unik di database, dan trigger memvalidasi tanggal, harga, serta kuota slot sebelum booking disimpan.
- **Harga dikunci di server.** Total harga booking dipaksa mengikuti harga resmi di database, bukan nilai dari browser.
- **Pembatalan terbatas.** Pelanggan hanya dapat mengubah status dari *Menunggu* menjadi *Dibatalkan*.
- **Fungsi RPC `get_booked_slots`** menampilkan jam yang sudah terisi tanpa membuka data pelanggan lain.
- **Kunci publik** (publishable/anon key) memang berada di JavaScript, sehingga keamanan bergantung pada RLS. **Jangan pernah** menaruh `service_role` atau secret key di frontend atau repository.

---

## Cara Menjalankan

### 1. Siapkan Supabase
1. Buat project di [supabase.com](https://supabase.com) (**New project**).
2. Buka **SQL Editor → New query**, tempel seluruh isi `database/schema.sql`, lalu klik **Run**.
3. Buka **Storage** dan pastikan bucket `payment-proofs` dan `avatars` sudah terbuat dan berstatus **Public**.
4. *(Opsional, untuk pengujian cepat)* buka **Authentication → Providers → Email** dan matikan **Confirm email**.

### 2. Isi konfigurasi
Buka **Project Settings → API**, salin **Project URL** dan **Publishable key**, lalu isi `js/config.js`:

```js
window.APP_CONFIG = {
  SUPABASE_URL: 'https://xxxxxxxxxxxx.supabase.co',
  SUPABASE_ANON_KEY: 'sb_publishable_xxxxxxxxxxxx',
  // ...
};
```

### 3. Jalankan website
Gunakan server lokal, jangan membuka file lewat `file://`.

- **Live Server (VS Code):** klik kanan `index.html`, lalu **Open with Live Server** (`http://127.0.0.1:5500`).
- **Python:** `python -m http.server 8080`, lalu buka `http://localhost:8080`.
- **Node.js:** `npx serve .`

### Mode Simulasi Lokal
Bila `js/config.js` masih berisi nilai placeholder, aplikasi otomatis berjalan dalam **mode simulasi** memakai `localStorage`, sehingga seluruh alur tetap bisa dicoba tanpa Supabase. Mode ini nonaktif otomatis setelah URL dan key diisi.

---

## Keputusan Desain (UI/UX)

| Keputusan Desain | Alasan | Prinsip UX |
|---|---|---|
| Layanan dibatasi 5 pilihan utama | Pelanggan tidak kewalahan memilih | Hick's Law |
| Booking berurutan dalam 4 langkah | Proses jelas dan tidak membingungkan | Progressive Disclosure |
| Tata letak dan ikon mengikuti situs booking umum | Pengguna sudah terbiasa dengan pola serupa | Jakob's Law |
| Tombol "Booking Sekarang" besar dan konsisten | Mudah ditekan di ponsel | Fitts's Law |
| Harga berubah otomatis sesuai jenis kendaraan | Transparan, tanpa kejutan biaya | Visibility of System Status |
| Slot jam penuh dinonaktifkan | Mencegah pilihan yang tidak tersedia | Error Prevention |

Tema visual: **Clean & Fresh**, dengan palet biru dan cyan yang melambangkan air dan kebersihan, tipografi Poppins dan Inter, serta ikon Lucide.

## Keterbatasan

- Pembayaran masih **simulasi**. Pembayaran sungguhan lewat payment gateway memerlukan server untuk menyimpan kunci rahasia, sehingga di luar lingkup tugas ini.
- Belum ada dasbor admin untuk mengubah status booking dan memverifikasi pembayaran.
- Satu booking memuat satu layanan.
- Pelanggan hanya dapat membatalkan booking, belum dapat mengubah jadwal.

## Pengembangan Selanjutnya

- Dasbor admin (kelola booking, petugas, layanan, dan verifikasi pembayaran).
- Integrasi payment gateway.
- Notifikasi email atau WhatsApp.
- Beberapa layanan dalam satu booking dan fitur ubah jadwal.
- Promo dan membership.

---

## Tim Pengembang (Kelompok 5)

| Anggota | Peran | Tugas |
|---|---|---|
| Ghazi | Project Manager dan UI Designer | Koordinasi tim dan timeline, desain visual, dan presentasi. |
| Almas | Front-end Developer (tampilan) | HTML dan CSS seluruh halaman, responsivitas, dan penerapan desain Figma. |
| Akhyaru | Front-end Developer (logika) | JavaScript pilih layanan, kendaraan, dan jadwal, hitung harga, validasi slot, serta simulasi pembayaran. |
| Furqan | Back-end, Database, dan QA | Setup Supabase (tabel, Auth, RLS), ERD, login dan riwayat booking, pengujian, serta laporan. |

Dosen pengampu: Maulyanda, S.Tr.Kom., M.Kom
