# 🏪 KantinSehat — Kantin Kejujuran Sekolah

<img width="957" height="536" alt="Screenshot 2027-01-01 223755" src="https://github.com/user-attachments/assets/6c51bd8f-a071-44ad-bf06-e41452e28e3e" />

> Aplikasi web manajemen kantin kejujuran sekolah: kasir (POS), stok harian, rekonsiliasi kas, rekap & restock — dalam satu dasbor terpadu.

🔗 **Live Demo:** https://novri3h.github.io/KantinSehat/
📦 **Repo:** https://github.com/novri3h/KantinSehat

## 📌 Tentang Proyek

**KantinSehat** adalah web app manajemen kantin sekolah berbasis konsep **"Kantin Kejujuran"** — di mana siswa berbelanja mandiri dan mencatat transaksi secara jujur. Aplikasi ini membantu administrator kantin mengelola kasir (POS), stok produk, rekonsiliasi kas harian, rekap penjualan, dan restock — semua dalam satu dasbor yang mudah dipantau.

- **Nama Aplikasi:** KantinSehat
- **Subtitle:** Kantin Kejujuran Sekolah
- **Tagline:** *"Dasbor Ringkasan Hari Ini — SMPN 1 Nusantara Surakarta • Jumat, 1 Januari 2027"*
- **Target:** Administrator kantin sekolah, guru piket, koperasi sekolah
- **Prinsip:** Offline-first, auto-save, transparansi keuangan, siap cetak untuk laporan.

## Usser Login
| 👥 | User admin: admin - Password: admin123
| 👥 | User pengawas: pengawas - Password: pengawas123
| 👥 | User Kasir: kasir - Password: kasir123
## 🧭 Navigasi Aplikasi (Sidebar)

### Profil Pengguna
| Elemen | Keterangan |
|---|---|
| Avatar | Lingkaran hijau dengan inisial **A** |
| Nama | **Administrator Kantin** |
| Role | Badge `Admin` (hijau) |

### Menu Utama
| Ikon | Menu | Fungsi |
|---|---|---|
| 🏠 | **Dasbor Hari Ini** | Ringkasan aktivitas kantin hari ini (aktif) |
| 🛒 | **Kasir (POS)** | Point of Sale untuk transaksi penjualan |
| 📦 | **Produk & Stok Harian** | Kelola produk dan stok harian |
| 🧮 | **Rekonsiliasi Kas** | Cocokkan kas fisik dengan catatan |
| 📊 | **Rekap & Restock** | Rekap penjualan & pengajuan restock (badge `4`) |
| 👥 | **Manajemen Pengguna** | Kelola admin & petugas kantin |
| ⚙️ | **Pengaturan & Cetak** | Konfigurasi & cetak laporan |

### Panel Bawah Sidebar
| Elemen | Fungsi |
|---|---|
| 🟢 **Simpan 22.37** — 3.0 KB | Indikator auto-save dengan timestamp & progress bar |
| ☀️ **Terang** | Toggle dark/light mode |
| 🚪 **Keluar** | Logout dari sesi admin |
| 🔄 **Reset Data Dummy** | Kembalikan ke data contoh |

## 📊 Dasbor Ringkasan Hari Ini (Dashboard)

### 🔝 Header
- **Judul:** "Dasbor Ringkasan Hari Ini"
- **Subjudul:** "SMPN 1 Nusantara Surakarta • Jumat, 1 Januari 2027"

### ⚡ Tombol Aksi Cepat (kanan atas)
| Tombol | Ikon | Fungsi |
|---|---|---|
| **Buka Kasir** | ➕ | Mulai sesi kasir/POS baru |
| **Cek Stok Akhir** | 📦 | Periksa stok akhir hari |
| **Rekonsiliasi Kas** | 🧮 | Cocokkan kas fisik dengan catatan |
| **Cetak Rekap** | 🖨️ | Cetak rekap harian |

### 📈 Kartu Metrik (4 KPI)

| Kartu | Nilai | Keterangan |
|---|---|---|
| **Estimasi Pendapatan Hari Ini** | **Rp 425.000** | Dari stok awal − sisa akhir |
| **Transaksi Kasir Hari Ini** | **2** (Rp 26.000) | Tunai Rp 10.000 • QRIS Rp 16.000 |
| **Item Stok Menipis** | **4 produk** | Sisa ≤ batas minimum restock |
| **Status Rekonsiliasi** | **−Rp 40.000** | 🔴 Kurang (Defisit) |

### 📦 Produk Menipis

Header: "Produk Menipis" + link `Lihat Semua →`

| No | Produk | Kategori | Stok Saat Ini | Minimum | Status |
|---|---|---|---|---|---|
| 1 | **Air Mineral 600ml** | Minuman | Sisa 6 | Min 10 | ⚠️ Perlu restock |
| 2 | **Buah Potong Semangka** | Buah & Makanan Sehat | Sisa 3 | Min 5 | ⚠️ Perlu restock |
| 3 | **Onigiri Ayam** | Buah & Makanan Sehat | Sisa 4 | Min 5 | ⚠️ Perlu restock |
| 4 | **Buku Tulis 38 Lembar** | Alat Tulis | Sisa 2 | Min 4 | ⚠️ Perlu restock |

> Setiap item ditampilkan dalam kartu dengan border oranye (peringatan) dan badge kuning "Sisa X (Min Y)".

### 💳 Aktivitas Transaksi Kasir Terbaru

Header: "Aktivitas Transaksi Kasir Terbaru" + link `Buka Kasir →`

#### Transaksi 1: TRX-001
| Elemen | Nilai |
|---|---|
| **ID Transaksi** | TRX-001 |
| **Waktu** | 09:15 |
| **Pembeli** | Budi Santoso (VIII-A) |
| **Item** | Air Mineral 600ml (2x), Roti Cokelat Gandum (1x) |
| **Total** | **Rp 10.000** |
| **Metode** | 💵 Tunai (badge hijau) |

#### Transaksi 2: TRX-002
| Elemen | Nilai |
|---|---|
| **ID Transaksi** | TRX-002 |
| **Waktu** | 09:42 |
| **Pembeli** | Budi Santoso (VIII-A) |
| **Item** | Buah Potong Semangka (2x), Onigiri Ayam (1x) |
| **Total** | **Rp 16.000** |
| **Metode** | 📱 QRIS (badge teal) |

## ✨ Fitur Unggulan

1. **Dasbor Real-time** — Pantau pendapatan, transaksi, stok menipis, dan rekonsiliasi dalam satu layar.
2. **Kasir (POS)** — Point of Sale untuk transaksi tunai & QRIS.
3. **Manajemen Stok** — Pantau stok harian dengan batas minimum restock otomatis.
4. **Rekonsiliasi Kas** — Cocokkan kas fisik dengan catatan sistem, deteksi defisit/surplus.
5. **Rekap & Restock** — Rekap penjualan harian + notifikasi produk perlu restock (badge `4`).
6. **Multi-Metode Pembayaran** — Tunai & QRIS tercatat terpisah.
7. **Identitas Pembeli** — Catat nama & kelas siswa untuk transparansi kantin kejujuran.
8. **Auto-Save** — Setiap perubahan tersimpan otomatis dengan timestamp.
9. **Cetak Rekap** — Export laporan harian untuk arsip sekolah.
10. **Dark Mode Default** — Nyaman untuk mata, dengan toggle ke Mode Terang.
11. **Reset Data Dummy** — Kembalikan ke data contoh untuk eksplorasi.
12. **Offline-First** — Data tersimpan di `localStorage`, tidak butuh server.

## 🎨 Desain UI/UX

### Palet Warna (Dark Mode)
| Elemen | Warna |
|---|---|
| Background utama | `#020617` (slate-950, sangat gelap) |
| Sidebar | `#0f172a` (slate-900) |
| Panel/kartu | `#0f172a` dengan border `#1e293b` |
| Aksen primer | `#10b981` (emerald hijau) |
| Pendapatan | Putih (`#f1f5f9`) |
| Transaksi | Hijau (`#10b981`) |
| Stok menipis | Oranye (`#f59e0b`) |
| Defisit | Merah (`#ef4444`) |
| Badge Tunai | Hijau (`#10b981`) |
| Badge QRIS | Teal (`#14b8a6`) |
| Teks primer | `#f1f5f9` (slate-100) |
| Teks sekunder | `#94a3b8` (slate-400) |

### Gaya Visual
- **Tema:** Dark mode profesional, mirip dashboard SaaS modern
- **Layout:** Sidebar kiri (240px) + konten utama fleksibel
- **Kartu:** Rounded corners (~12px), border tipis, shadow halus
- **Tipografi:** Sans-serif modern (Inter / system-ui)
- **Ikon:** Outline icons (Lucide/Feather style) + emoji
- **Responsif:** Sidebar bisa di-collapse di mobile

## 🛠️ Tech Stack
- **HTML5** + **CSS3** (custom properties untuk theming)
- **JavaScript** vanilla atau framework (React/Vue)
- **Penyimpanan:** `localStorage` / `IndexedDB`
- **Cetak:** `window.print()` + CSS print media
- **QRIS:** Integrasi dengan payment gateway (opsional)
- **Ikon:** Lucide Icons / Feather Icons
- **Hosting:** GitHub Pages


## 🚀 Cara Menggunakan

1. Buka aplikasi di browser
2. Login sebagai **Administrator Kantin**
3. Lihat **Dasbor Hari Ini** untuk ringkasan aktivitas
4. Klik **Buka Kasir** untuk mulai transaksi POS
5. Kelola **Produk & Stok Harian** — tambah/kurangi stok
6. Lakukan **Rekonsiliasi Kas** di akhir hari
7. Pantau **Rekap & Restock** untuk produk yang perlu ditambah
8. **Cetak Rekap** untuk arsip sekolah
9. Rutin **Reset Data Dummy** untuk eksplorasi fitur

## 🎯 Target Pengguna

- 👨‍💼 Administrator kantin sekolah
- 👩‍🏫 Guru piket yang mengawasi kantin kejujuran
- 👨‍🎓 Siswa (pembeli) — transparansi transaksi
- 🏫 Kepala sekolah untuk monitoring keuangan kantin

## 📋 Konsep Kantin Kejujuran

Aplikasi ini mendukung konsep **Kantin Kejujuran** yang populer di sekolah Indonesia:
- Siswa berbelanja mandiri tanpa kasir
- Siswa mencatat transaksi sendiri (atau via POS)
- Siswa memasukkan uang ke kotak kejujuran
- Administrator melakukan rekonsiliasi kas harian
- Transparansi membangun karakter jujur pada siswa

## 📄 Lisensi

[![MIT license](https://img.shields.io/badge/License-MIT-blue.svg)](https://lbesson.mit-license.org/) [![GitHub](https://badgen.net/badge/icon/github?icon=github&label)](https://github.com)

## Credit
> 𝕋𝕣𝕚 𝕙𝕒𝕣𝕥𝕠𝕟𝕠


[![My Blogs](https://img.shields.io/badge/Blogger-FF5722?style=for-the-badge&logo=blogger&logoColor=white)](https://bit.ly/M-UMKM) [![Tik Tok](https://img.shields.io/badge/TikTok-000000?style=for-the-badge&logo=tiktok&logoColor=white)](https://www.tiktok.com/@_.n.a.d_) [![Facebook](https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/semut.nunggings/) [![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/nadhif.studio/) [![Twitter](https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white)](https://www.twitter.com/@ThE_dUduLs/)
