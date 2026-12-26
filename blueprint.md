# Blueprint: Sistem Informasi Pemesanan dan Persediaan Bahan Baku Kedai Kopi Nusa

Penyusun: Benediktus Ignas Tuyu (25209019), Bisnis Digital, Institut Media Digital Emtek

> Status: **rencana tahap lanjutan**. Belum ada kode yang dibuat atau diuji. Laporan UTS tetap berhenti di perancangan.
> Acuan utama: laporan UTS (kode kebutuhan F1–F13, N1–N6; masalah M1–M5).

---

## 1. Ringkasan produk

| Peran | Hak akses | Kebutuhan |
|---|---|---|
| Kasir | Input pesanan, pembayaran, struk | F1, F5, F7 |
| Barista | Antrean pesanan, ubah status | F1, F6 |
| Pemilik/Admin | Menu, resep, bahan, barang masuk, opname, laporan, riwayat, notifikasi, pengguna | F1–F4, F8, F10–F13 |

Di luar cakupan: akuntansi, penggajian, pemesanan oleh pelanggan, multi-cabang, integrasi pembayaran digital.

## 2. Teknologi

| Lapisan | Pilihan |
|---|---|
| Backend | PHP 8.3+, Laravel 13 |
| Tampilan | Blade, Tailwind CSS, Alpine.js (keranjang pesanan) |
| Basis data | MySQL (`db_kedai_kopi_nusa`) |
| Grafik | Chart.js |
| Ekspor | `barryvdh/laravel-dompdf` (PDF), `maatwebsite/excel` (Excel). Cek dukungannya untuk Laravel 13 saat instalasi; cadangan: ekspor CSV |
| Antrean barista | Muat ulang otomatis tiap 5 detik (polling), tanpa WebSocket |
| Lokal | Laragon (Windows) atau setara, Composer, Node.js, Git |

Arsitektur: Peramban → Route + Middleware peran → Controller → Service → Model → MySQL; View Blade mengembalikan HTML.

## 3. Basis data

`*` = foreign key. Uang `DECIMAL(12,2)`, jumlah bahan `DECIMAL(12,3)`.

| Tabel | Kolom |
|---|---|
| pengguna | id_pengguna, nama, username (unik), password_hash, peran (kasir, barista, pemilik) |
| menu | id_menu, nama_menu, kategori, harga, status_aktif |
| bahan | id_bahan, nama_bahan, satuan, stok_saat_ini, stok_minimum |
| resep | id_resep, id_menu*, id_bahan*, jumlah_pakai |
| pesanan | id_pesanan, id_pengguna*, tanggal_waktu, status (menunggu, diproses, siap, dibayar, batal), total |
| detail_pesanan | id_detail, id_pesanan*, id_menu*, jumlah, subtotal |
| pembayaran | id_bayar, id_pesanan*, metode, jumlah_bayar, waktu_bayar |
| pemasok | id_pemasok, nama_pemasok, kontak |
| barang_masuk | id_masuk, id_bahan*, id_pemasok*, id_pengguna*, tanggal, jumlah |
| mutasi_stok | id_mutasi, id_bahan*, id_pengguna*, jenis (pesanan, masuk, opname), jumlah (+/-), stok_akhir, id_pesanan* (boleh kosong), id_masuk* (boleh kosong), waktu, keterangan |

## 4. Aturan bisnis

Aturan bertanda (+) adalah keputusan teknis tambahan yang belum tertulis di laporan.

1. Alur status: `menunggu → diproses → siap → dibayar`. `batal` hanya dari `menunggu` (+).
2. Saat pesanan disimpan, kebutuhan bahan seluruh item dijumlahkan. Jika melebihi stok, pesanan ditolak dan kasir menawarkan menu lain.
3. Menu tanpa resep tidak dapat dijual (+).
4. Harga dan subtotal dihitung di server, bukan dari peramban (+).
5. Pembayaran hanya untuk pesanan berstatus `siap`. Dalam **satu transaksi basis data**: kunci baris bahan (`lockForUpdate`), simpan pembayaran, kurangi stok, tulis `mutasi_stok`, ubah status.
6. Pesanan yang sudah `dibayar` tidak dapat dibayar lagi atau dihapus (+).
7. Jika stok saat pembayaran kurang (pesanan bersamaan), pembayaran tetap diproses, stok boleh negatif, dan pemilik diberi tanda untuk stok opname (+).
8. Notifikasi muncul bila `stok_saat_ini <= stok_minimum`.
9. Setiap perubahan stok (pesanan, barang masuk, opname) wajib tercatat di `mutasi_stok`. Riwayat tidak dapat diubah dari aplikasi.
10. Satuan di resep sama dengan satuan bahan. Contoh: bila susu dicatat dalam liter, 150 ml ditulis 0,150.

## 5. Halaman dan route

| Halaman | Route | Peran |
|---|---|---|
| Login | `GET/POST /login`, `POST /logout` | semua |
| Dashboard | `GET /dashboard` | pemilik |
| Input pesanan | `GET /pesanan/buat`, `POST /pesanan` | kasir |
| Pembayaran dan struk | `POST /pesanan/{id}/bayar`, `GET /pesanan/{id}/struk` | kasir |
| Antrean barista | `GET /antrean`, `PATCH /pesanan/{id}/status` | barista |
| Menu dan resep | `/menu`, `/menu/{id}/resep` | pemilik |
| Bahan dan barang masuk | `/bahan`, `/barang-masuk`, `/pemasok` | pemilik |
| Stok opname dan riwayat | `/opname`, `/riwayat` | pemilik |
| Laporan | `GET /laporan`, `GET /laporan/ekspor` | pemilik |
| Pengguna | `/pengguna` | pemilik |

Struktur inti: `app/Http/Controllers`, `app/Http/Middleware/CekPeran.php`, `app/Services/{PesananService,StokService,LaporanService}.php`, `app/Models`, `database/{migrations,seeders}`, `resources/views`, `tests/Feature`.

## 6. Rekomendasi hosting

Harga diambil dari halaman penyedia atau ulasan pada Desember 2026 dan bisa berubah. Penyedia belum saya uji.

| Kebutuhan | Rekomendasi | Perkiraan biaya |
|---|---|---|
| Belajar dan demo kuliah | Jalankan lokal di Laragon | Rp0 |
| **Operasional (sesuai laporan)** | **VPS 2 core, RAM 2 GB, NVMe 50 GB** + domain .com | ± Rp423.500 tahun pertama, ± Rp541.500 berikutnya (VPSHosting.id) |
| Tidak ingin mengurus server | Shared hosting cPanel yang menyediakan SSH dan Composer | Bervariasi; cek harga perpanjangan |

- VPS memberi kendali penuh, tetapi keamanan, pembaruan, dan backup menjadi tanggung jawab sendiri.
- Untuk shared hosting, pastikan sebelum membeli: PHP 8.3+, SSH, Composer, cron, MySQL, SSL, dan document root bisa diarahkan ke folder `public/`. Paket termurah sering tidak memenuhi semuanya.
- Harga promo bisa jauh di bawah harga perpanjangan. Contoh: paket Single Hostinger Rp12.900/bulan dengan bayar 48 bulan, lalu Rp54.900/bulan.
- Vercel (bawaan v0) tidak dipakai karena stack laporan adalah PHP/Laravel dengan MySQL.

## 7. Langkah pembuatan aplikasi

| Tahap | Pekerjaan | Selesai bila |
|---|---|---|
| 0 | Validasi rancangan dengan pemilik, kasir, barista; kumpulkan daftar menu, resep, bahan, stok awal | Data disetujui |
| 1 | Pasang Laragon, Composer, Node, Git; `composer create-project laravel/laravel kedai-kopi-nusa "^13.0"`; atur `.env` | Halaman awal tampil |
| 2 | Migration, model, relasi, seeder data contoh | `php artisan migrate:fresh --seed` berhasil |
| 3 | Login username, middleware peran, kelola pengguna (F1, F2, N1) | Kasir ditolak di halaman pemilik |
| 4 | Menu, resep, bahan, pemasok, barang masuk (F3, F4, F8) | Barang masuk menambah stok dan tercatat |
| 5 | Input pesanan dan antrean barista (F5, F6) | Pesanan muncul di layar barista |
| 6 | Pembayaran, struk, pengurangan stok, notifikasi (F7, F9, F10) | Stok berkurang sesuai resep |
| 7 | Opname, riwayat, laporan, ekspor, dashboard (F11–F13) | Total laporan cocok dengan transaksi |
| 8 | Tes otomatis, 13 skenario black-box laporan, UAT | Semua lulus atau temuan diperbaiki |
| 9 | Deploy, backup, pelatihan, uji coba berdampingan dengan catatan lama | Kedai setuju beralih |

Lakukan `git commit` di akhir tiap tahap.

### Deploy ke VPS (Ubuntu 24.04)

1. Buat pengguna non-root, pakai kunci SSH, aktifkan `ufw` (port 22, 80, 443).
2. Pasang paket: `nginx mysql-server php8.3-fpm php8.3-mysql php8.3-mbstring php8.3-xml php8.3-curl php8.3-zip php8.3-gd php8.3-bcmath composer git`.
3. Buat database dan pengguna MySQL khusus aplikasi.
4. `git clone` ke `/var/www/kedai`, lalu `composer install --no-dev --optimize-autoloader`.
5. Aset: `npm ci && npm run build` (perlu Node di server, atau build di laptop lalu unggah `public/build`).
6. `.env`: `APP_ENV=production`, `APP_DEBUG=false`, `APP_URL=https://domainanda.com`, kredensial database.
7. `php artisan key:generate` (sekali saja), `php artisan migrate --force`, `php artisan config:cache route:cache view:cache` (jalankan satu per satu).
8. Beri `www-data` hak tulis pada `storage/` dan `bootstrap/cache/`.
9. Nginx: `root /var/www/kedai/public;`, `try_files $uri $uri/ /index.php?$query_string;`, teruskan `.php` ke `php8.3-fpm`.
10. Arahkan DNS domain ke IP server, lalu pasang SSL dengan `certbot --nginx`.
11. Backup harian via cron (`mysqldump`), salin ke luar server, dan uji pemulihannya.
12. Buat akun pemilik dengan kata sandi kuat; jangan jalankan seeder contoh di server produksi.

## 8. Prompt untuk AI coding

### Cara pakai
- **Antigravity**: untuk membangun aplikasi. Simpan blok 8.1 sebagai `AGENTS.md` di root proyek dan salin file ini sebagai `blueprint.md`. Paket gratisnya memakai kuota mingguan.
- **v0**: hanya untuk contoh tampilan. Keluarannya Next.js/React, bukan Laravel. Paket gratis dibatasi 7 pesan per hari.
- Jalankan satu prompt per tahap, baca perubahannya, uji, lalu commit. Pastikan Anda bisa menjelaskan kodenya, dan cek aturan dosen soal penggunaan AI.
- Jangan memasukkan kata sandi, `.env` produksi, atau data pribadi ke prompt.

### 8.1 AGENTS.md
```
Proyek: Sistem pemesanan dan persediaan bahan baku "Kedai Kopi Nusa".
Acuan tunggal: blueprint.md. Jika ada yang tidak jelas atau bertentangan, tanyakan dulu.
Stack: Laravel 13, PHP 8.3, MySQL, Blade, Tailwind, Alpine.js. Jangan ganti stack.
Penamaan tabel dan kolom berbahasa Indonesia persis seperti blueprint bagian 3.
Model: set $table, $primaryKey, $timestamps = false. Pengguna login dengan username;
kolom kata sandi password_hash (override getAuthPasswordName), tanpa remember me.
Aturan bisnis bagian 4 wajib dipatuhi. Logika stok hanya di app/Services.
Keamanan: Form Request untuk validasi, middleware peran, CSRF aktif, tanpa kredensial di kode.
Antarmuka berbahasa Indonesia, responsif untuk laptop, tablet, ponsel.
Kerjakan hanya tahap yang diminta. Tulis rencana singkat dulu, lalu kode, lalu tes,
lalu jalankan tes dan laporkan hasil apa adanya.
Jangan menjalankan perintah yang menghapus data tanpa persetujuan.
```

### 8.2 Prompt Antigravity per tahap

**Tahap 1–2 (fondasi dan database)**
```
Baca AGENTS.md dan blueprint.md. Siapkan proyek Laravel 13 dengan MySQL dan Tailwind.
Buat migration, model, dan relasi untuk 10 tabel di bagian 3, lengkap dengan foreign key.
Buat seeder data contoh (fiktif): 3 pengguna sesuai peran, 6 menu, 8 bahan, resep tiap menu.
Selesai bila "php artisan migrate:fresh --seed" berjalan tanpa error.
```

**Tahap 3 (login dan peran)**
```
Buat login/logout dengan username, middleware CekPeran (kasir, barista, pemilik),
layout dengan menu samping sesuai peran, dan CRUD pengguna khusus pemilik.
Tulis feature test: login benar, password salah, kasir membuka /pengguna (harus 403).
```

**Tahap 4 (data master)**
```
Buat CRUD menu, resep, bahan, dan pemasok, serta form barang masuk. Barang masuk menambah
stok dan menulis mutasi_stok dalam satu transaksi. Tambahkan feature test-nya.
```

**Tahap 5 (pesanan)**
```
Buat halaman input pesanan (kartu menu, keranjang Alpine.js, total) sesuai aturan 2-4,
dan halaman antrean barista dengan polling 5 detik serta tombol Proses dan Tandai Siap.
Test: stok cukup tersimpan; stok kurang ditolak; urutan status tidak bisa dilompati.
```

**Tahap 6 (pembayaran dan stok)**
```
Implementasikan PesananService::bayar() dan StokService sesuai aturan 5-9, struk ukuran 58 mm,
dan notifikasi stok minimum. Test: stok berkurang tepat sesuai resep x jumlah; bayar dua kali
ditolak; jika satu langkah gagal seluruh transaksi dibatalkan; mutasi_stok tercatat.
```

**Tahap 7 (opname, riwayat, laporan)**
```
Buat stok opname, halaman riwayat dengan filter periode, laporan penjualan dan stok dengan
filter periode, ekspor PDF dan Excel, serta dashboard (penjualan hari ini, jumlah pesanan,
bahan menipis, grafik 7 hari). Test: total laporan sama dengan jumlah pembayaran pada periode.
```

**Tahap 8 (pemeriksaan)**
```
Jangan menambah fitur. Periksa kode terhadap blueprint.md: hak akses tiap route, validasi,
transaksi stok, query N+1, dan tampilan di lebar 375px, 768px, 1366px. Jalankan semua tes.
Buat tabel F1-F13 dan N1-N6 berisi status (terpenuhi/sebagian/belum) beserta buktinya.
```

### 8.3 Prompt v0 (contoh tampilan)

**Dasar (kirim pertama)**
```
Desain UI aplikasi internal kedai kopi "Kedai Kopi Nusa", berbahasa Indonesia, data dummy,
tanpa backend. Warna navy #1f3a5f, aksen kuning #ffe08a, latar putih. Sidebar: Dashboard,
Pesanan, Menu & Resep, Stok Bahan, Laporan, Pengguna. Responsif untuk tablet.
Buat halaman Dashboard: penjualan hari ini, jumlah pesanan, bahan menipis,
grafik 7 hari, daftar peringatan stok minimum.
```

**Halaman lain (satu per pesan)**
```
Dengan gaya yang sama, buat Input Pesanan untuk kasir: grid kartu menu, keranjang di kanan
(item, jumlah, total), tombol Simpan dan Bayar, peringatan bila stok bahan tidak cukup.
```
```
Dengan gaya yang sama, buat Antrean Barista: kartu pesanan besar ramah sentuh, status
Menunggu/Diproses/Siap, tombol Proses dan Tandai Siap.
```
```
Dengan gaya yang sama, buat Daftar Stok Bahan: pencarian, tabel nama, satuan, stok, minimum,
status Aman/Menipis, tombol Tambah Bahan dan Barang Masuk.
```

### 8.4 Memindahkan desain v0 ke Laravel (Antigravity)
```
Folder /referensi-v0 berisi desain React. Gunakan hanya sebagai referensi visual.
Tulis ulang menjadi Blade + Tailwind + Alpine.js di resources/views. Jangan menambahkan
React atau Next.js, dan jangan mengubah controller, route, atau logika bisnis.
```
