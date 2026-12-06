# Prototype Sistem Peminjaman Buku Perpustakaan

**UTS InSD2 – Mini Project**  
**Nama:** Sholehudin Hekmatiar  
**NIM:** 25120400005  
**Kelas:** Profesional – Semester 3  
**Mata Kuliah:** Information Analysis and System Design (InSD2)

## 1. Deskripsi

Prototype antarmuka web untuk simulasi proses peminjaman satu buku oleh petugas perpustakaan. Pengguna memasukkan ID anggota dan kode buku, meninjau data, lalu mengonfirmasi permintaan. Sistem hanya mencatat transaksi apabila anggota valid dan buku tersedia.

Prototype ini berjalan secara lokal di browser dan **tidak menggunakan database atau backend**. Seluruh data bersifat simulasi akademik.

## 2. Empat Tahap Antarmuka

1. **Input** – memasukkan ID anggota dan kode buku.
2. **Review** – meninjau data dan status validasi.
3. **Sukses** – menampilkan nomor transaksi simulasi jika kedua validasi berhasil.
4. **Gagal** – menampilkan alasan kegagalan dan memastikan transaksi tidak disimpan.

## 3. Data Uji Simulasi

| ID Anggota | Kode Buku | Hasil yang Diharapkan |
|---|---|---|
| A001 | BK001 | Berhasil; nomor transaksi TRX-2026-001 |
| A001 | BK002 | Gagal; buku sedang dipinjam |
| A999 | BK001 | Gagal; anggota tidak valid |
| ID selain A001 | BK001 | Gagal; anggota tidak ditemukan |
| A001 | kode selain BK001 | Gagal; buku tidak ditemukan |

## 4. Cara Menjalankan

1. Unduh atau clone repository.
2. Buka file `Prototype_Peminjaman_Buku.html` menggunakan browser (Chrome, Edge, atau Firefox).
3. Uji data `A001` + `BK001` untuk jalur berhasil.
4. Uji `A001` + `BK002` atau `A999` + `BK001` untuk jalur gagal.
5. Pastikan jalur gagal menampilkan alasan dan tidak membuat nomor transaksi baru.

Tidak diperlukan instalasi, server, framework, atau koneksi internet.

## 5. Aturan Proses

- ID anggota yang valid pada data simulasi: `A001`.
- Kode buku yang tersedia: `BK001`.
- `BK002` dianggap sedang dipinjam.
- Validasi anggota dan buku harus berhasil sebelum transaksi dicatat.
- Jika salah satu validasi gagal, sistem menampilkan alasan dan tidak mencatat transaksi.

## 6. Batasan Prototype

- Data anggota dan buku hanya contoh/simulasi.
- Nomor transaksi bersifat contoh, bukan nomor dari sistem backend.
- Tidak ada autentikasi, database, penyimpanan permanen, atau integrasi dengan sistem perpustakaan.
- Prototype HTML ini bukan file Figma. Jika tugas meminta tautan Figma Design dan Present, buat/duplikasi empat frame ini di Figma dan tambahkan tautan Figma yang sebenarnya.

## 7. Keterkaitan dengan Kebutuhan

- **R01:** Sistem menyediakan input ID anggota dan kode buku.
- **R02:** Sistem memvalidasi anggota dan ketersediaan buku.
- **R03:** Transaksi hanya dicatat setelah seluruh validasi berhasil.
- **R04:** Sistem menampilkan hasil berhasil atau alasan kegagalan.

## 8. Sumber, Asumsi, dan Elisitasi

Sumber utama: Lembar Soal UTS Mini Project InSD2 Universitas Cakrawala T.A. 2026/2027.

Elisitasi dalam artefak ini menggunakan simulasi akademik, bukan wawancara atau observasi nyata. Asumsi: anggota memiliki ID, buku memiliki kode unik, dan status buku dibedakan menjadi tersedia atau dipinjam.

## 9. Penggunaan AI

Tool: ChatGPT (OpenAI). Tujuan: membantu menyusun draf narasi, kebutuhan, skenario, dan rancangan artefak berdasarkan soal. Mahasiswa wajib memeriksa, memahami, menguji, dan menyesuaikan seluruh hasil sebelum dikumpulkan.
