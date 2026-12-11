# SIFARM – Sistem Informasi Gudang Farmasi Terintegrasi

Prototipe web interaktif untuk UPTD Gudang Farmasi Kota Tasikmalaya (proyek capstone).
Dibuat dengan HTML, CSS, dan JavaScript murni, tanpa framework dan tanpa proses build.

## Cara menjalankan

**Cara 1, paling mudah:** buka folder ini, lalu klik dua kali `index.html` untuk membukanya di Chrome, Edge, atau Firefox.

**Cara 2, dari VS Code (disarankan):**
1. Buka VS Code, pilih **File → Open Folder…**, lalu pilih folder `sifarm`.
2. Pasang ekstensi **Live Server** (Ritwick Dey).
3. Klik kanan `index.html`, lalu pilih **Open with Live Server**.

Internet diperlukan untuk font Poppins dan untuk pustaka ekspor PDF/Excel (jsPDF, SheetJS) yang dimuat dari cdnjs saat tombol ekspor ditekan.
Fitur lain tetap berjalan tanpa internet.

## Akun demo

| Peran | Username | Password |
|---|---|---|
| Kepala UPTD (hanya melihat) | `kepala.uptd` | `Kepala2026!` |
| Staf Gudang (4 akun) | `staf.gudang1` sampai `staf.gudang4` | `Staf2026!` |
| Petugas Puskesmas (22 akun) | `pkm.<nama>`, mis. `pkm.cihideung` | `Pkm2026!` |

Daftar lengkap 22 akun puskesmas (password `Pkm2026!`): `pkm.bantar`, `pkm.bungursari`, `pkm.cibeureum`, `pkm.kersanagara`, `pkm.cihideung`, `pkm.cilembang`, `pkm.karanganyar`, `pkm.cipedes`, `pkm.cigeureung`, `pkm.panglayungan`, `pkm.indihiang`, `pkm.parakannyasag`, `pkm.kawalu`, `pkm.urug`, `pkm.mangkubumi`, `pkm.sambongpari`, `pkm.linggajaya`, `pkm.purbaratu`, `pkm.tamansari`, `pkm.sangkali`, `pkm.tawang`, `pkm.kahuripan`.

## Struktur folder

```
sifarm/
├── index.html      # kerangka halaman
├── assets/         # lambang Kota Tasikmalaya untuk halaman login
├── css/style.css   # tampilan (warna, layout, komponen)
├── js/seed.js      # data demo awal (obat, batch, lokasi, puskesmas, akun, transaksi)
└── js/app.js       # logika aplikasi: login, routing, halaman, FEFO, laporan, ekspor
```

Bagian penting di `js/app.js`:
- `seed()`, `load()`, `save()`: data demo disimpan di **localStorage** browser dengan kunci `sifarm-state-v2`.
- `fefo()`: mengurutkan batch berdasarkan tanggal kedaluwarsa terdekat.
- `MENU`: sidebar dan hak akses tiap peran.
- `V.*`: fungsi tiap halaman, mis. `V.dashboard`, `V.permintaan`, `V.penerimaan`.
- `A`: semua aksi tombol (`data-a="..."`).

Untuk mengembalikan data ke kondisi awal, hapus localStorage browser (kunci `sifarm-state-v2`).

## Catatan

Semua data adalah **data demo**. Nama item, satuan, harga, dan pola batch disusun dari file rekap Excel.
Nama petugas, akun, permintaan, dan transaksi bersifat fiktif dan bukan data operasional UPTD.
Prototipe ini belum memakai server atau database sungguhan. Analisis dan rancangan tabel (ERD) disusun di dokumen terpisah, "Analisis & ERD SIFARM".
