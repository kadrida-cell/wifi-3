# KADRIDA CELL — Struktur Google Apps Script Baru

Struktur backend telah dipisah menjadi 10 file `.gs`. Desain frontend lama (`index.html`, `style.css`, `app.js`, `admin.html`, `admin.css`, `admin.js`) dipertahankan.

## File Apps Script
1. `Code.gs` — doGet/doPost dan endpoint Web App.
2. `Database.gs` — konstanta sheet, setup database, helper Spreadsheet, logging.
3. `Paket.gs` — 8 paket voucher dan pembacaan paket.
4. `Voucher.gs` — daftar stok dan impor voucher massal.
5. `Pesanan.gs` — pembuatan, pengecekan, dan daftar pesanan.
6. `Pembayaran.gs` — persetujuan/penolakan dan alokasi voucher.
7. `Admin.gs` — login, sesi admin, ringkasan dashboard.
8. `Pengaturan.gs` — pengaturan toko dan data publik.
9. `Laporan.gs` — rekap omzet bulanan.

## Instalasi Apps Script
1. Buat proyek baru di https://script.google.com.
2. Buat 10 file `.gs` sesuai nama di atas, lalu salin isi masing-masing file.
3. Pada **Project Settings > Script Properties**, tambahkan `ADMIN_PIN` dengan PIN kuat.
4. Jalankan `setup()` satu kali dari `Database.gs` dan berikan izin.
5. Buka Execution log untuk melihat URL Spreadsheet.
6. Deploy sebagai **Web app**, Execute as: Me, Who has access: Anyone.
7. Salin URL `/exec` ke `API_URL` di `config.js`.
8. Deploy sebagai versi baru setelah perubahan backend.

## Database
`setup()` membuat/memastikan tab:
- `Paket`
- `Stok_Voucer`
- `Transaksi`
- `Pengaturan`
- `Log_Aktivitas`

Delapan paket awal tetap: P1 Rp1.000, P2 Rp2.000, P3 Rp3.000, P4 Rp5.000, P5 Rp20.000, P6 Rp35.000, P7 Rp65.000, PF Rp135.000.

## Catatan pemeriksaan dari ZIP sumber
- Nama file halaman pelanggan di ZIP semula `index (1).html`; pada paket ini dinormalkan menjadi `index.html` agar sesuai tautan `index.html` di halaman Admin.
- Nama file logo di ZIP semula memiliki akhiran `(1)`, sedangkan HTML memanggil `logo-kadrida-cell.png`; nama aset dinormalkan agar logo dapat ditemukan.
- Form pengaturan Admin memiliki kontrol upload logo/favicon, tetapi `admin.js` sumber belum menghubungkan kontrol upload tersebut ke endpoint `doPost`. Fitur upload perlu disambungkan dan diuji pada tahap berikutnya.
- Alur pembayaran dalam versi ini adalah pemeriksaan manual oleh Admin; website tidak menerima unggahan bukti pembayaran dan tidak melakukan verifikasi otomatis.
- Jangan gunakan data voucher asli untuk uji coba; gunakan kode dummy.

## Frontend
File frontend dan desain visual dipertahankan dari ZIP sumber. `config.js` mempertahankan konfigurasi API yang ada pada ZIP sumber; verifikasi URL deployment sebelum digunakan.
