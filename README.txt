CARGOMII VEHICLE MANAGEMENT | SAR 2

LOKAL (tanpa database / backend)
1. Ekstrak semua file; buka index.html di Chrome/Edge atau upload folder ke hosting HTTPS.
2. Upload WO Excel di menu Work Order & Barcode, periksa nomor WO dan filter.
3. Label Word menyertakan barcode Code 128; Cetak Label Barcode memberi alternatif cetak A4 landscape dari browser. Surat Jalan memakai template asli. SAR 2 tetap.
4. Klik Kirim ke Stock Yard. Unit baru berstatus MASTER, bukan otomatis IN. Pilih Inbound/Outbound dan scan nomor chassis menggunakan scanner USB/Bluetooth yang mengirim Enter, atau kamera pada HTTPS/localhost. Jangan scan outbound sebelum inbound. Masukkan nama petugas.
5. Export Excel/Backup JSON secara rutin. Data lokal hanya ada pada browser tersebut.

GOOGLE SHEETS (opsional, terpusat untuk Stock Yard; bukan database MySQL)
1. Buat Google Sheets kosong milik perusahaan. Extensions > Apps Script.
2. Salin Code.gs ke editor. Tambahkan file HTML bernama Yard, salin isi Yard_AppsScript.html.
3. Jalankan setup() sekali, beri izin. Jangan mengedit tab YardState manual.
4. Deploy > New deployment > Web app. Execute as Me; batasi akses pada akun/organisasi terpercaya, jangan publish untuk semua orang. Bagikan URL /exec kepada petugas berwenang.
5. Dari WO Generator klik Export Master Excel; di web app Stock Yard pusat, import hasilnya. Semua petugas harus memakai URL yang sama; jangan campur dengan mode lokal. Integrasi transfer satu klik hanya untuk mode lokal. Data pusat direfresh 15 detik, penyimpanan menggunakan lock dan pemeriksaan revisi; konflik harus diulang.
6. Jangan simpan informasi rahasia di sheet yang dibagikan publik. Apps Script ini prototipe internal: tidak ada audit identitas server per petugas, role akses khusus, atau pengamanan terhadap pengguna berwenang yang sengaja mengubah data melalui client. Gunakan hanya dengan petugas terpercaya, lakukan backup.

Internet dibutuhkan untuk library CDN. Kamera memerlukan HTTPS/localhost dan izin kamera; scanner fisik dapat digunakan sebagai keyboard. Periksa hasil Word/Excel dan test scan barcode cetak sebelum operasional. Sinkronisasi Apps Script belum dideploy atau diuji pada akun Google sebenarnya.
