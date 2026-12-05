# KantinKita

Sistem pemesanan dan pencatatan transaksi untuk kantin kampus. Repositori ini berisi dokumentasi dan perencanaan proyek untuk rilis pertama, dikelola lewat GitHub Issue dan label.

## Tujuan
KantinKita membantu kasir mencatat transaksi dengan cepat, mahasiswa memesan makanan lewat preorder, pemilik stan mengelola menu dan stok, serta pengelola memantau penjualan.

## Masalah yang Ingin Diselesaikan
- Antrean panjang saat jam istirahat karena semua pesanan dilayani di tempat.
- Pencatatan transaksi manual di kertas rentan salah hitung dan sulit direkap.
- Mahasiswa tidak tahu apakah pesanannya sudah siap atau menu sudah habis.
- Pengelola tidak punya laporan penjualan yang rapi dan cepat.

## Ruang Lingkup
Rilis pertama mencakup:
- Login kasir, daftar menu, dan pencarian menu
- Pencatatan transaksi, total otomatis, metode pembayaran, dan bukti transaksi
- Preorder mahasiswa beserta waktu pengambilan dan status pesanan
- Pengelolaan menu dan stok oleh pemilik stan
- Laporan penjualan harian untuk pengelola

Rincian lengkap ada di `docs/ruang-lingkup.md`.

## Daftar Berkas
| Berkas | Isi |
|---|---|
| `README.md` | Gambaran proyek dan panduan repositori |
| `docs/visi-produk.md` | Visi dan pengguna sasaran |
| `docs/ruang-lingkup.md` | Fitur dalam dan di luar lingkup |
| `docs/pengguna.md` | Profil pengguna |
| `docs/kebutuhan-fungsional.md` | Kebutuhan fungsional |
| `docs/kebutuhan-nonfungsional.md` | Kebutuhan nonfungsional terukur |
| `docs/user-stories.md` | User story yang merujuk Issue |
| `docs/acceptance-criteria.md` | Acceptance criteria Issue terpilih |

## Cara Menggunakan Repositori
1. Clone repositori:
   ```bash
   git clone https://github.com/<username>/<nama-repo>.git
   cd <nama-repo>
   ```
2. Baca dokumentasi di folder `docs/`, mulai dari `visi-produk.md` lalu `ruang-lingkup.md`.
3. Lihat daftar pekerjaan di tab **Issues**. Label `kk-fitur`, `kk-bug`, dan `kk-dokumentasi` menunjukkan jenis pekerjaan, label `kk-prioritas-*` menunjukkan urgensi, dan label `kk-status-*` menunjukkan progres.
4. Setiap perubahan dicatat dengan commit yang pesannya jelas, misalnya `docs: tambahkan visi produk KantinKita`, lalu di-push ke GitHub.
