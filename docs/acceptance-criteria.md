# Acceptance Criteria

## Issue #5 - Kasir dapat mencatat transaksi
- Kasir dapat menambah beberapa menu beserta jumlahnya ke satu transaksi.
- Transaksi tersimpan dengan nomor unik, waktu, dan nama kasir.
- Stok menu berkurang otomatis setelah transaksi disimpan.

## Issue #9 - Mahasiswa dapat membuat preorder
- Mahasiswa dapat memilih menu dan jumlah lalu mengirim preorder.
- Preorder yang berhasil mendapat nomor pesanan.
- Preorder untuk menu yang stoknya tidak cukup ditolak dengan pesan jelas.

## Issue #11 - Mahasiswa dapat melihat status pesanan
- Status tampil: Diterima, Diproses, Siap Diambil, Selesai, atau Dibatalkan.
- Status yang tampil selalu sesuai pembaruan terakhir dari kasir.
- Mahasiswa hanya dapat melihat status pesanannya sendiri.

## Issue #15 - Menu habis tidak dapat dipesan
- Menu dengan stok 0 ditandai "Habis" dan tombol pesan dinonaktifkan.
- Percobaan memesan menu habis lewat jalur apa pun ditolak sistem.
- Menu kembali dapat dipesan setelah stok diisi ulang.
