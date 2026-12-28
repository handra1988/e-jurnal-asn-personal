# Product Requirements Document (PRD)
# E-Jurnal ASN Personal

- **Status:** Final — baseline MVP
- **Versi:** 1.0.0
- **Tanggal:** 28 Desember 2026
- **Produk:** E-Jurnal ASN Personal
- **Pemilik:** Handra Praditia Putra, S.Kom.
- **Peran:** Pranata Humas
- **Instansi:** Sekretariat DPRD Kabupaten Padang Pariaman
- **Target perangkat utama:** iPhone 15
- **Hosting:** GitHub Pages
- **Mode:** PWA, offline-first, single-user, local-first

> Dokumen ini adalah sumber kebenaran kebutuhan produk (single source of truth). Jika dokumen teknis lain bertentangan dengan PRD ini, tandai konflik dan minta keputusan sebelum mengubah kebutuhan produk.

## 1. Ringkasan Produk

E-Jurnal ASN Personal adalah aplikasi jurnal kegiatan kerja pribadi untuk mencatat aktivitas harian, waktu pelaksanaan, hasil pekerjaan, bukti dukung, serta keterkaitannya dengan referensi target SKP. Aplikasi dirancang mobile-first untuk iPhone 15, dapat dipasang sebagai Progressive Web App (PWA), dan tetap dapat digunakan tanpa koneksi internet setelah aplikasi berhasil dimuat dan di-cache.

Aplikasi ini merupakan alat bantu dokumentasi pribadi. Aplikasi **bukan** pengganti e-Kinerja BKN, bukan sistem penilaian kinerja resmi, bukan sistem persetujuan atasan, dan tidak mengeluarkan nilai kinerja ASN secara resmi.

## 2. Tujuan dan Ukuran Keberhasilan

### Tujuan
1. Memudahkan pencatatan aktivitas kerja secara kronologis.
2. Menyimpan hasil dan bukti kegiatan secara lokal pada perangkat.
3. Menghubungkan jurnal dengan satu atau beberapa referensi target SKP.
4. Menyediakan rekap dan laporan PDF periode tertentu.
5. Menjaga kendali data pada pengguna melalui ekspor dan pemulihan backup.

### Ukuran keberhasilan MVP
- Pengguna dapat membuat, mengubah, mencari, dan menghapus jurnal tanpa internet.
- Data dan lampiran tetap tersedia setelah aplikasi ditutup dan dibuka kembali.
- Pengguna dapat membuat laporan PDF berdasarkan periode dan filter.
- Backup terenkripsi dapat diekspor dan dipulihkan dengan kata sandi yang benar.
- Aplikasi dapat dipasang dan digunakan dari Home Screen iPhone.
- Tidak ada data jurnal, NIP, lampiran, atau backup pribadi di repository publik.

## 3. Pengguna dan Batasan

- Satu pengguna pribadi.
- Profil awal: Handra Praditia Putra, S.Kom.; Pranata Humas; Sekretariat DPRD Kabupaten Padang Pariaman.
- NIP, bila diisi, hanya disimpan lokal dan tidak boleh ditulis permanen dalam source code, konfigurasi build, log, atau repository.
- Aplikasi tidak menyediakan multi-user, kolaborasi, sinkronisasi cloud, atau persetujuan atasan pada MVP.

## 4. Keputusan Produk yang Dikunci

| Area | Keputusan |
|---|---|
| Nama | E-Jurnal ASN Personal |
| Platform | PWA frontend-only |
| Hosting | GitHub Pages |
| Repository | Publik; hanya source code dan dokumentasi generik |
| Penyimpanan | IndexedDB lokal |
| Sinkronisasi | Tidak ada sinkronisasi cloud otomatis |
| Perangkat utama | iPhone 15 |
| Desain | Modern Government Navy |
| Navigasi | Beranda, Jurnal, Kalender, Laporan, Pengaturan |
| Tampilan | Mengikuti sistem; pengguna dapat override terang/gelap |
| Timeline | Tampilan utama jurnal |
| Onboarding | Wizard saat pertama kali digunakan |
| Kunci aplikasi | PIN opsional, dapat diaktifkan dari Pengaturan |
| Data contoh | Database awal kosong; tidak ada demo data |
| Backup | JSON terenkripsi, termasuk lampiran |
| Pengingat backup | Pengingat mingguan di dalam aplikasi; bukan push notification yang dijanjikan |
| Laporan MVP | PDF formal A4 |
| SKP | Referensi saja, bukan penilaian otomatis |

### Identitas visual
- Deep Navy: `#14253D`
- Emerald: `#16866B`
- Gold: `#D4B36A`
- Background: `#F4F6F8`
- Gaya: profesional, ringkas, bersih, mudah dibaca, tanpa ornamen berlebihan.

## 5. Ruang Lingkup

### 5.1 Termasuk MVP
1. Dashboard ringkasan jurnal hari ini.
2. Input jurnal dari template.
3. Input jurnal manual.
4. Waktu mulai dan selesai serta durasi otomatis.
5. Jenis kegiatan rutin dan insidental.
6. Penyimpanan offline dengan IndexedDB.
7. Ubah, hapus, dan pencarian jurnal.
8. Kalender aktivitas.
9. Referensi satu atau beberapa target SKP.
10. Lampiran foto, dokumen, dan URL.
11. Rekap bulanan.
12. Ekspor dan impor backup JSON.
13. PWA dan instalasi Home Screen iPhone.
14. Backup terenkripsi.
15. Validasi integritas dan versi saat impor.
16. Wizard onboarding.
17. PIN aplikasi opsional.
18. Pengaturan profil, hari kerja, hari libur, tema, dan preferensi.

### 5.2 Tidak termasuk MVP
- Integrasi atau penggantian e-Kinerja BKN.
- Penilaian kinerja, prediksi nilai, atau klaim kepatuhan resmi.
- Login server, multi-user, role, approval, dan tanda tangan elektronik.
- Sinkronisasi cloud atau antarperangkat.
- Pengiriman otomatis jurnal ke atasan/instansi.
- Push notification yang dijamin berjalan pada semua kondisi iOS.
- Integrasi langsung ke sistem kepegawaian pemerintah.
- Hosting backend, PHP, Laravel, MySQL, atau API server.

## 6. Alur Pengguna

### 6.1 Penggunaan pertama
1. Aplikasi membuka wizard onboarding.
2. Pengguna mengisi profil yang diperlukan dan dapat melewati field opsional.
3. Pengguna mengatur preferensi hari kerja, jam kerja referensi, tema, dan pengingat backup.
4. Pengguna memilih apakah akan mengaktifkan PIN. PIN tidak wajib.
5. Aplikasi menyimpan konfigurasi ke IndexedDB.
6. Aplikasi membuka dashboard dengan database jurnal kosong.

Wizard harus dapat dilanjutkan kembali jika pengguna menutup aplikasi di tengah proses. Data profil dapat diubah kemudian dari Pengaturan.

### 6.2 Pencatatan jurnal
1. Pengguna memilih template atau entri manual.
2. Mengisi tanggal, waktu mulai, waktu selesai, kategori, judul, uraian, hasil, jenis kegiatan, dan field opsional.
3. Memilih satu atau beberapa referensi SKP bila relevan.
4. Menambahkan bukti dukung jika tersedia.
5. Aplikasi memvalidasi field, menghitung durasi, dan memberi peringatan bila waktu bertumpang tindih.
6. Pengguna menyimpan sebagai Draft atau Selesai.
7. Jurnal muncul pada timeline dan kalender.

### 6.3 Backup dan pemulihan
1. Pengguna memilih Buat Backup.
2. Aplikasi meminta kata sandi backup dan konfirmasi.
3. Data dan lampiran diserialisasi, dienkripsi, lalu diunduh sebagai file JSON backup.
4. Pengguna menyimpan file di lokasi pribadi yang aman, bukan repository publik.
5. Saat pemulihan, aplikasi memvalidasi format, versi, integritas, kata sandi, ukuran, dan isi.
6. Aplikasi menampilkan ringkasan data yang akan dipulihkan.
7. Pengguna mengonfirmasi strategi pemulihan.
8. Impor dijalankan secara atomik; kegagalan tidak boleh menghapus data yang sudah ada.

## 7. Kebutuhan Fungsional

| ID | Kebutuhan |
|---|---|
| FR-001 | Dashboard menampilkan jumlah jurnal, total durasi, dan ringkasan aktivitas hari ini. |
| FR-002 | Pengguna dapat membuat jurnal dari template aktivitas. |
| FR-003 | Pengguna dapat membuat jurnal manual tanpa template. |
| FR-004 | Jurnal menyimpan waktu mulai dan selesai serta menghitung durasi. |
| FR-005 | Jurnal membedakan kegiatan rutin dan insidental. |
| FR-006 | Data jurnal disimpan lokal dan dapat diakses offline. |
| FR-007 | Pengguna dapat melihat, mengubah, mengarsipkan, dan menghapus jurnal. |
| FR-008 | Pengguna dapat mencari jurnal berdasarkan kata kunci, tanggal, kategori, jenis, dan status. |
| FR-009 | Kalender menandai tanggal yang memiliki jurnal. |
| FR-010 | Jurnal dapat dihubungkan ke satu atau beberapa target SKP. |
| FR-011 | Jurnal dapat memiliki lampiran foto, dokumen, dan URL. |
| FR-012 | Aplikasi menyediakan rekap bulanan dan laporan periode tertentu. |
| FR-013 | Pengguna dapat mengekspor dan mengimpor backup JSON. |
| FR-014 | Aplikasi dapat dipasang sebagai PWA dan mendukung penggunaan offline. |
| FR-015 | Backup dienkripsi dan impor memvalidasi integritas serta versi. |
| FR-016 | Wizard onboarding mengumpulkan profil dan preferensi awal. |
| FR-017 | PIN aplikasi opsional dapat diaktifkan, diubah, atau dinonaktifkan. |
| FR-018 | Pengguna dapat mengelola template, kategori, hari libur, dan preferensi. |
| FR-019 | Aplikasi menampilkan status penyimpanan lokal dan pengingat backup. |
| FR-020 | Laporan PDF dapat difilter berdasarkan periode, kategori, dan referensi SKP. |

## 8. Data Jurnal

Field minimum:
- `id` — UUID.
- `activity_date` — tanggal aktivitas lokal.
- `start_time` dan `end_time`.
- `duration_minutes` — hasil kalkulasi, bukan input bebas.
- `category_id`.
- `title`.
- `description`.
- `result` — hasil/output pekerjaan.
- `activity_type` — `routine` atau `incidental`.
- `status` — `draft`, `completed`, atau `archived`.
- `notes` — opsional.
- `created_at`, `updated_at`.
- Referensi SKP melalui relasi many-to-many.
- Lampiran melalui store terpisah.

Banyak jurnal diperbolehkan pada satu tanggal. Bukti dukung bersifat opsional. Satu jurnal dapat terkait dengan lebih dari satu target SKP.

## 9. Aturan Bisnis

- BR-01: Satu tanggal dapat memiliki banyak jurnal.
- BR-02: Jurnal dapat dibuat dari template atau secara manual.
- BR-03: Jenis kegiatan adalah rutin atau insidental.
- BR-04: Durasi dihitung dari waktu mulai dan selesai.
- BR-05: Benturan waktu memunculkan peringatan, bukan pemblokiran.
- BR-06: Bukti dukung tidak wajib.
- BR-07: Satu jurnal dapat memiliki banyak relasi SKP.
- BR-08: Penghapusan memerlukan konfirmasi.
- BR-09: Perubahan data memperbarui `updated_at`.
- BR-10: Data tetap tersedia setelah aplikasi ditutup dan dibuka kembali.
- BR-11: Impor divalidasi sebelum mengubah database.
- BR-12: Backup tidak pernah diunggah otomatis ke repository.
- BR-13: Kegiatan pada akhir pekan, hari libur, atau di luar jam referensi tetap boleh dicatat.
- BR-14: Jam kerja dan hari kerja hanya referensi, bukan pembatas input.
- BR-15: Aktivitas lintas tengah malam harus didukung dengan aturan tanggal dan durasi yang eksplisit; waktu selesai tidak boleh dianggap lebih awal tanpa konfirmasi/representasi hari berikutnya.
- BR-16: Format tanggal dan waktu ditampilkan dalam konteks `Asia/Jakarta`.
- BR-17: Status arsip tidak menghapus data.
- BR-18: Aplikasi tidak menyimpulkan atau memberi nilai SKP resmi.

## 10. Template dan Kategori

Kategori awal yang dapat dikelola pengguna:
- Dokumentasi kegiatan.
- Publikasi dan pemberitaan.
- Pengelolaan media sosial.
- Pelayanan informasi publik.
- Produksi multimedia.
- Administrasi kehumasan.
- Koordinasi dan konsultasi.
- Pengembangan kompetensi.
- Rapat dan kegiatan kedinasan.
- Lainnya.

Template hanya memberi kerangka. Pengguna harus menyesuaikan uraian dan hasil dengan pekerjaan yang benar-benar dilakukan. Jangan mengarang hasil kegiatan.

## 11. Laporan PDF

- Kertas A4.
- Sampul/ringkasan identitas dapat portrait.
- Tabel aktivitas lebar dapat landscape.
- Isi: identitas, periode, jumlah kegiatan, total durasi, ringkasan kategori, daftar kronologis, referensi SKP, dan catatan opsional.
- Pengguna memilih periode, kategori, dan apakah referensi SKP ditampilkan.
- PDF dibuat di perangkat (client-side).
- Identitas diambil dari profil lokal pada saat laporan dibuat.
- Tidak ada identitas/NIP pribadi yang ditanam dalam source code publik.

## 12. Backup, Privasi, dan Keamanan

- Database utama disimpan pada IndexedDB.
- Lampiran disimpan sebagai Blob pada object store terpisah.
- Backup JSON terenkripsi menggunakan Web Crypto API: AES-256-GCM dengan kunci turunan dari kata sandi melalui PBKDF2 dan salt unik.
- Backup mencakup metadata, data jurnal, relasi, preferensi, dan lampiran.
- Kata sandi backup tidak disimpan.
- Backup besar harus memunculkan peringatan ukuran dan risiko memori pada iPhone Safari.
- Batas ukuran per file lampiran harus dapat dikonfigurasi; default awal 5 MB, dapat ditinjau setelah pengujian perangkat.
- IndexedDB baseline tidak otomatis terenkripsi. Enkripsi file backup **tidak** berarti database lokal ikut terenkripsi.
- PIN aplikasi opsional adalah penghalang akses kasual, bukan pengganti keamanan perangkat atau enkripsi database.
- Minta `navigator.storage.persist()` bila tersedia; tampilkan hasil dan estimasi kapasitas melalui Storage API.
- Browser dapat menghapus data situs dalam kondisi tertentu. Pengguna harus rutin membuat backup.
- Tidak ada analytics atau tracker pihak ketiga.
- Tidak ada transmisi data pribadi ke server.
- Jangan pernah memasukkan jurnal, lampiran, backup, NIP, token, atau rahasia ke Git.

## 13. Persyaratan Non-Fungsional

- NFR-01: Mobile-first dan nyaman digunakan pada iPhone 15.
- NFR-02: Fungsi pencatatan inti tersedia offline setelah asset aplikasi ter-cache.
- NFR-03: UI responsif untuk layar kecil dan desktop.
- NFR-04: Aksesibilitas dasar: label input, kontras, fokus keyboard, ukuran target sentuh memadai.
- NFR-05: Data lokal dipertahankan melalui pembaruan aplikasi dan migrasi skema.
- NFR-06: Operasi impor aman dan atomik.
- NFR-07: Tidak ada secret atau data personal dalam build publik.
- NFR-08: Pesan kesalahan harus jelas dan memberi tindakan pemulihan.
- NFR-09: Tanggal/waktu konsisten menggunakan zona tampilan `Asia/Jakarta`.
- NFR-10: Tidak mengklaim dukungan fitur iOS yang belum diuji.
- NFR-11: Kinerja tetap layak pada iPhone; proses backup/PDF menangani dataset besar dengan indikator progres atau peringatan.
- NFR-12: Kode modular, dapat diuji, dan memiliki dokumentasi.

## 14. Penerimaan MVP

- AC-01: Jurnal dapat dibuat tanpa internet setelah aplikasi siap offline.
- AC-02: Jurnal dapat dibuat dari template dan manual.
- AC-03: Durasi dihitung akurat, termasuk kasus lintas hari yang didukung.
- AC-04: Jenis rutin dan insidental tersimpan benar.
- AC-05: Data tetap ada setelah aplikasi ditutup dan dibuka ulang.
- AC-06: Pencarian tanggal dan kata kunci bekerja.
- AC-07: Lampiran dapat dibuka kembali.
- AC-08: Satu jurnal dapat memiliki beberapa relasi SKP.
- AC-09: Kalender menampilkan tanggal dengan aktivitas.
- AC-10: PDF mengikuti filter dan format A4.
- AC-11: Backup terenkripsi dapat dipulihkan.
- AC-12: Kata sandi salah ditolak tanpa mengubah data.
- AC-13: Data bertahan setelah pembaruan aplikasi dan migrasi.
- AC-14: Aplikasi dapat ditambahkan ke Home Screen iPhone.
- AC-15: Repository publik tidak berisi data pribadi.
- AC-16: Wizard onboarding dapat diselesaikan atau dilanjutkan kembali.
- AC-17: PIN dapat diaktifkan dan dinonaktifkan secara opsional.
- AC-18: Instalasi baru memiliki database kosong tanpa data contoh.

## 15. Roadmap

1. Fondasi proyek, Vite, navigasi, design system, dan layout.
2. IndexedDB, schema versioning, migrasi, validasi, dan seed kosong.
3. CRUD jurnal, template, timeline, pencarian, dan aturan waktu.
4. Referensi SKP dan lampiran.
5. Dashboard, kalender, rekap bulanan.
6. PDF report.
7. Backup terenkripsi, pemulihan, PIN opsional, dan status storage.
8. PWA, GitHub Pages, dan workflow deployment.
9. QA, audit privasi, uji regresi, dan pengujian iPhone Safari.

## 16. Risiko dan Mitigasi

| Risiko | Mitigasi |
|---|---|
| Browser menghapus IndexedDB | Backup mingguan, permintaan persistent storage, indikator status storage |
| Repository publik terekspos | Source code generik; `.gitignore`; audit sebelum commit |
| Backup terlalu besar untuk memori iPhone | Batas file, estimasi ukuran, proses bertahap bila memungkinkan, peringatan |
| PIN dianggap keamanan kuat | Jelaskan keterbatasan; sarankan passcode perangkat; jangan klaim enkripsi DB |
| PWA subpath GitHub Pages | Konfigurasi `base`, manifest `start_url`/`scope`, dan SW scope sesuai repo |
| Perubahan skema merusak data | Migrasi versi, backup sebelum migrasi besar, pengujian upgrade |
| Fitur iOS berbeda dari browser desktop | QA manual Safari dan Home Screen PWA |

## 17. Prinsip Pengembangan

1. Privacy-first dan local-first.
2. Tidak menambah backend atau sinkronisasi cloud tanpa keputusan produk baru.
3. Jangan mengarang data, hasil kegiatan, atau nilai kinerja.
4. Jangan memasukkan data contoh ke database produksi.
5. Jangan mengubah kebutuhan yang sudah dikunci tanpa persetujuan.
6. Utamakan alur jurnal yang cepat dan mudah di iPhone.
7. Setiap fitur harus disertai validasi dan pengujian yang relevan.
