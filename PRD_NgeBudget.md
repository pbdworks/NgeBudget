# PRD NgeBudget

**Status:** Final — disetujui setelah grilling 9 round (shared understanding tercapai)
**Platform v1:** Android (Flutter, min Android 9 / API 28, target Android terbaru)
**Platform berikutnya:** iOS setelah Android stabil — jalur manual + import + share sheet (bukan notification listener, karena iOS melarang membaca notifikasi aplikasi lain)

---

## 1. Ringkasan Produk

NgeBudget adalah aplikasi budgeting personal untuk karyawan dan freelancer Indonesia. Aplikasi membantu mencatat aset di berbagai Kantong (Cash, bank, e-wallet), mengelola hutang yang dinamis termasuk bunga yang berubah tiap bulan, mencatat transaksi secara semi-otomatis dari notifikasi bank/e-wallet, memindai struk dan bukti pembayaran QRIS secara offline, menetapkan budget dan target menabung, menulis jurnal keuangan personal, serta menerima pengingat jatuh tempo dan budget.

### 1.1 Prinsip Produk (tidak boleh dilanggar)

1. **Local-only tanpa akun** — tidak ada login, tidak ada server pengembang, data keuangan tidak pernah keluar dari device kecuali file backup yang dibuat dan dibagikan sendiri oleh user.
2. **Offline-first** — semua fitur inti berjalan tanpa internet. Satu-satunya pengecualian opsional: fetch kurs referensi ECB harian yang di-cache.
3. **Tanpa iklan, tanpa telemetri** — tidak ada SDK analytics, iklan, atau pelacak pihak ketiga.
4. **Catat cepat** — input manual selesai < 10 detik; widget "Catat Cepat" dan tombol + di semua halaman.
5. **Tidak ada angka keuangan yang masuk tanpa konfirmasi manusia** — hasil Listener, OCR, dan recurring selalu masuk sebagai draf yang wajib dikonfirmasi/dikoreksi user sebelum dihitung.
6. **Gratis total** — semua fitur gratis, tanpa paywall/subscription.

### 1.2 Target User

Karyawan bergaji tetap dan freelancer berpenghasilan tidak tetap di Indonesia. Bahasa UI: **Bahasa Indonesia + English** (default mengikuti bahasa sistem, bisa diganti manual di Settings). Format angka/tanggal mengikuti locale id_ID bila bahasa Indonesia dipilih.

---

## 2. Ruang Lingkup v1

### 2.1 Di dalam scope

- Kantong aset multi-mata-uang (Cash/Bank/E-Wallet/Kartu), user membuat sendiri
- Transaksi manual: pemasukan, pengeluaran, transfer internal, refund, split, kategori 2 level
- Budget per kategori, periode fleksibel, alert 75/90/100%, rollover opsional
- Transaksi berulang sebagai draf konfirmasi
- Hutang dinamis semua jenis di atas satu engine (jadwal simulasi + tagihan aktual yang dapat diedit)
- Goals virtual (amplop target terikat Kantong)
- Notification Listener Android → Inbox "Perlu Dicek" → konfirmasi user
- Scan OCR struk fisik 100% offline dengan preprocessing ala CamScanner, hybrid ML Kit → Tesseract
- Scan bukti pembayaran QRIS pasca-bayar dari screenshot (photo picker/share sheet), template per aplikasi + parser generik
- Journaling personal 1 entri/hari (teks, mood, tag, tautan transaksi)
- Laporan inti, search + filter, edit kategori massal
- Pengingat lokal (jatuh tempo, budget, goal, jurnal opsional)
- Keamanan: PIN/biometric, database terenkripsi SQLCipher, app lock
- Backup terenkripsi + folder pilihan user (SAF) + export CSV
- Bilingual ID/EN penuh, dark/light mode mengikuti sistem

### 2.2 Di luar scope v1

- iOS (fase berikutnya; tanpa listener — manual, import mutasi, share sheet)
- Akun, cloud sync, multi-device, multi-profil/keluarga
- Pembayaran QRIS in-app, pemindaian QRIS sebelum bayar, parser payload EMVCo
- Import CSV mutasi bank (CSV hanya export di v1)
- Foto terlampir pada transaksi/jurnal (foto struk dibuang setelah simpan)
- Batch scan banyak struk sekaligus
- Laporan akuntansi/pajak

---

## 3. Model Data Konseptual

### 3.1 Entitas utama

| Entitas | Inti field |
|---|---|
| `Pocket` (Kantong) | id, nama, tipe (Cash/Bank/E-Wallet/Kartu), mataUang (kode ISO), warna/ikon, urutan, arsip |
| `OpeningBalance` | pocketId, nominal, mataUang, tanggal efektif (bisa backdate) — dicatat sebagai saldo awal, **bukan** income |
| `Transaction` | id, tipe (income/expense/transfer/refund reversal), nominal, mataUang, pocketId, kategoriId opsional, tanggalWaktu, catatan, sumber (Manual/Listener/OCR-struk/OCR-QRIS/Recurring), `confirmed`, kurs snapshot |
| `TransactionSplit` | transactionId, kategoriId, nominal — satu transaksi dipecah ke banyak kategori |
| `Category` | id, parentId (maks. 2 level), nama, ikon, warna, preset bawaan yang bisa diedit |
| `Budget` | kategoriId, limit, mataUang dasar acuan, periode (startDay, panjang), rollover aktif |
| `RecurringTemplate` | tipe, nominal default, jadwal, pocketId, kategoriId, autoPost (default off), aktif |
| `Debt` (Hutang) | id, nama, jenis/kreditor, mataUang, skema (KartuKredit/PayLater0%/Flat/Menurun/Anuitas/Informal/manual), pokok awal, bunga %, tenor, tanggal mulai, jatuhTempo default, status (Aktif/Selesai/Lunas/Overdue) |
| `DebtScheduleEntry` (simulasi) | debtId, periode, pokokJadwal, bungaJadwal, feeJadwal, jatuhTempo |
| `DebtStatement` (tagihan aktual) | debtId, periode, pokokActual, bungaActual, feeActual, dendaActual, totalTagihan, minimumPayment, jatuhTempo, status |
| `DebtPayment` | debtId, statementId, pocketId sumber, **nominalAktualDibayar (wajib diisi user, terutama saat overdue)**, alokasi pokok/bunga/fee/denda (bisa diedit), tanggal |
| `CreditCardCycle` | statement terbit vs pemakaian berjalan — dua saldo terpisah (lihat §5.3) |
| `Goal` + `GoalAllocation` | nama, targetNominal, mataUang, deadline, pocketId sumber, alokasi virtual (bukan transaksi, tidak mengubah saldo) |
| `JournalEntry` | tanggal (unik per hari), teks, mood, tags[], linkedTransactionIds[] |
| `InboxDraft` | hasil parse listener/OCR belum dikonfirmasi: nominal, merchant, pocket kandidat, kategori kandidat, sumberApp, waktuNotifikasi, status (PerluDicek/Dikonfirmasi/Dilewati/Digabung) |
| `MerchantRule` | polaSumber/merchant → pocketId, kategoriId (pembelajaran lokal on-device, dipakai Listener & OCR) |
| `FxRate` | pasangan mata uang, rate, tanggal, sumber (ECB-cache/manual), snapshot per transaksi disimpan di transaksi |

### 3.2 Aturan perhitungan penting

- **Saldo Kantong** = opening balance + semua transaksi terkonfirmasi pada Kantong itu (income − expense ± transfer). Transfer internal bukan income/expense di laporan arus kas, tetapi fee transfer dan selisih kurs dicatat eksplisit.
- **Saldo boleh negatif** — ditampilkan merah, tetap masuk Net Worth, memicu peringatan budget. Tidak pernah di-clamp ke 0 dan tidak pernah diblokir.
- **Net Worth** = total aset semua Kantong aktif − total sisa hutang aktif, dikonversi ke mata uang dasar user memakai kurs terbaru (cache).
- **Kurs historis** — setiap konversi/transfer menyimpan snapshot kurs saat itu; laporan periode lama memakai snapshot lama sehingga angka historis tidak berubah diam-diam.
- **Refund** = transaksi reversal tertaut ke transaksi asal (kategori & Kantong sama), mengurangi expense kategori; bukan income baru. Cashback poin yang bukan pengembalian pembelian boleh ditandai income oleh user.
- **Budget kategori** bersifat global lintas Kantong: pengeluaran dari Kantong mana pun mengurangi kategori yang sama.
- **Mengedit/menghapus transaksi** selalu boleh; hapus masuk trash dengan undo; saldo/budget/laporan dihitung ulang dari data terkini.

---

## 4. Fitur: Kantong & Transaksi Manual

### 4.1 Kantong

- User bebas membuat Kantong apa pun: Cash, bank (BCA, BRI, Mandiri, …), e-wallet (DANA, OVO, GoPay, …), kartu, dompet mata uang asing. **1 Kantong = 1 mata uang** (transfer antar-mata-uang memakai kurs snapshot + catat fee/selisih).
- Kartu kredit/paylater **tidak** menjadi Kantong aset; keduanya adalah Hutang dengan liabilitas tersendiri agar limit tidak dianggap uang.
- Saldo awal dimasukkan sebagai opening balance bertanggal (bisa backdate), tidak dihitung sebagai pemasukan di laporan mana pun. Grafik Net Worth historis dimulai dari titik itu.

### 4.2 Transaksi

- Tipe: Pemasukan, Pengeluaran, Transfer antar-Kantong, Refund/reversal.
- Kategori custom 2 level (preset Indonesia: Makan & Minum, Transport, Gaji, Freelance, Kos/Rumah, dll — semua bisa diedit/diarsipkan). Satu transaksi bisa di-**split** ke banyak kategori.
- Pencarian: teks merchant/catatan, filter Kantong/kategori/tipe/rentang tanggal; **edit kategori massal** dari hasil pencarian.
- Recurring: gaji, kos, langganan, cicilan. Saat jatuh tempo app menyiapkan **draf konfirmasi** (nominal bisa diubah — penting untuk freelancer); auto-post hanya bila user menyalakan toggle per template. Draf terlewat dilewati sekali, tidak menumpuk; draf tidak pernah auto-post diam-diam.

### 4.3 Budget

- Limit per kategori per periode; periode mengikuti `startDay` pilihan user (default tanggal 1; yang gajian tanggal 25 bisa mulai di 25).
- Alert lokal di **75%, 90%, dan lewat 100%**.
- Rollover sisa ke periode berikut bersifat toggle per kategori, default mati.

---

## 5. Fitur: Hutang Dinamis

### 5.1 Prinsip engine

Satu engine untuk semua jenis hutang: **kartu kredit, paylater/cicilan 0%, KTA/KPR/KUR (bunga flat, efektif/menurun, anuitas), dan hutang informal tanpa bunga** (pinjam teman/keluarga). App membuat **jadwal simulasi**, tetapi bunga, fee, denda, dan tagihan bulan berjalan **selalu bisa diedit user** — karena hutang nyata (floating rate, kartu kredit, restrukturisasi) nominalnya berubah tiap bulan.

### 5.2 Pembayaran

- Bayar dari Kantong sumber pilihan user. Alokasi ke bunga/fee/denda vs pokok ditampilkan sebagai default yang **bisa diedit** (default alokasi: bunga/fee/denda dulu, baru pokok). Bunga & fee tercatat sebagai expense; pokok mengurangi sisa hutang. Mendukung bayar sebagian dan pembayaran melebihi minimum.
- **Overdue:** lewat jatuh tempo tanpa pembayaran penuh → status **Terlambat** menonjol di Beranda + pengingat berulang. Saat membayar hutang overdue, field **"Nominal aktual yang dibayar" wajib diisi/diubah user** sebelum simpan — tidak boleh menerima nominal jadwal apa adanya. Ini koreksi eksplisit dari user. Bila nominal aktual < total terutang, sisa tetap berstatus overdue; denda/penalti ditambahkan user sebagai komponen tagihan aktual (app tidak mengarang angka penalti bank). Nominal yang tercatat inilah yang mengurangi saldo Kantong sumber.
- **Pelunasan dipercepat:** nominal final dari bank bisa diedit/diinput, dibayar dari Kantong dengan alokasi yang sama, jadwal simulasi ditutup, status menjadi **Lunas**, tetap muncul di riwayat dan laporan.

### 5.3 Kartu kredit: dua saldo

- Transaksi kartu menaikkan **pemakaian berjalan**.
- Saat statement terbit, jumlahnya menjadi **tagihan jatuh tempo** dengan tanggal jatuh tempo dan minimum payment — pengingat dan risiko telat membaca angka yang benar, bukan limit.
- Paylater/cicilan 0% memakai jadwal cicilan tetap dengan total tagihan per periode.

### 5.4 Goals (target menabung)

- Amplop virtual tertaut ke Kantong sumber: menambah alokasi **bukan transaksi**, tidak mengubah saldo, tidak muncul di arus kas. Bisa dipindah antar-Goal atau ditarik kembali.
- Total alokasi semua Goal tidak boleh secara diam-diam melebihi saldo Kantong sumber; bila saldo sumber turun di bawah total alokasi, app memberi peringatan (tidak memotong diam-diam).

---

## 6. Fitur: Notification Listener (Android)

### 6.1 Mekanisme & privasi

- `NotificationListenerService` membaca notifikasi **on-device saja**; parsing dan penyimpanan lokal, tidak ada data ke server.
- Parser spesifik (aktif default, masing-masing bisa di-toggle user): **BCA, BRI, Mandiri, BNI, Jenius, SeaBank, Jago, DANA, OVO, GoPay, ShopeePay, LinkAja**. Aplikasi bank/e-wallet lain masuk **parser generik** (cari nominal + arah masuk/keluar).
- Notifikasi OTP, promo, info saldo saja, dan QRIS berstatus **pending tidak pernah masuk Inbox** — hanya yang settled.

### 6.2 Alur Inbox "Perlu Dicek"

1. Notifikasi ter-parse → draf di Inbox (Kantong dicocokkan otomatis dari aplikasi sumber; kategori dari aturan merchant bila ada).
2. Dua notifikasi berlawanan dalam jendela waktu singkat disarankan sebagai **satu transfer internal**, bukan dua transaksi.
3. User memeriksa/mengoreksi (Kantong, nominal, kategori, tanggal) lalu **konfirmasi** — barulah dihitung ke saldo/budget/laporan.
4. Deteksi duplikat berdasarkan sumber + nominal + waktu. Draf tidak kadaluarsa otomatis dan tidak pernah auto-post; user bisa skip/arsip massal per rentang tanggal.

### 6.3 Pembelajaran lokal & keandalan

- Koreksi user disimpan sebagai **MerchantRule** on-device (mis. notif DANA merchant kopi → Kantong DANA + kategori Makan & Minum) dan dipakai sebagai usulan pada parse berikutnya. Ikut ter-backup.
- **Halaman Kesehatan Listener:** memeriksa izin Notification Access, status battery optimization (service dibunuh OS), dan kapan parser terakhir menerima notifikasi. Panduan bergambar per merek: **Xiaomi/Redmi/Poco, Samsung, Oppo/Realme, Vivo, Pixel**. Pemeriksaan ulang diam-diam tiap buka Beranda; hanya mengganggu bila service mati.

---

## 7. Fitur: Scan OCR 100% Offline

Dua mode berbagi layar koreksi yang sama, tetapi diperlakukan berbeda karena sumber gambarnya berbeda.

### 7.1 Mode A — Foto struk fisik (pipeline ala CamScanner)

1. **Ambil gambar:** kamera in-app (izin diminta tepat saat pertama dipakai, dengan penjelasan) atau pilih dari galeri/photo picker. Tanpa izin kamera, jalur galeri tetap berfungsi penuh.
2. **Preprocessing otomatis on-device:** deteksi tepi kertas → auto-crop → koreksi perspektif → grayscale → contrast & sharpen. Tanpa AI super-resolution (berisiko mengarang angka).
3. **Koreksi crop:** auto-crop langsung lanjut; tombol **Sesuaikan** untuk geser garis crop, putar, atau pakai seluruh foto bila deteksi meleset (mis. struk panjang).
4. **Filter:** preview **Enhanced** default dengan toggle **Original/Enhanced** sebelum konfirmasi (struk termal pudar kadang rusak oleh contrast paksa).
5. **Deteksi kualitas:** blur/gelap → saran lembut "ambil ulang lebih dekat?", **tidak memblokir**; tombol Ambil Ulang selalu tersedia.
6. **OCR hybrid berurutan pada gambar yang sudah dipreprocess:**
   `ML Kit Text Recognition (enhanced) → Tesseract (traineddata ind+eng dibundel di APK) → panel teks mentah yang bisa diedit`.
   ML Kit dipakai bila total ditemukan dan confidence memadai; Tesseract dicoba bila total kosong/merchant-tanggal kosong/confidence rendah; bila keduanya gagal, user menerima teks mentah editable — **app tidak pernah menebak total**.
7. **Parse:** merchant, tanggal, dan **total bayar** menjadi 1 draf transaksi. Baris item hanya teks pendukung (bisa dipakai user untuk split manual); tidak otomatis dipecah per kategori. Format didukung: Rupiah, tanggal Indonesia/Inggris, angka titik/koma.
8. **Satu struk per scan** di v1 (batch ditunda).
9. **Draft wajib dikoreksi user** (merchant, tanggal, total, Kantong, kategori) sebelum Simpan — konsisten dengan filosofi Inbox.
10. **Foto dibuang setelah transaksi disimpan.** Backup tetap satu file terenkripsi yang ringkas; konsekuensi yang diterima sadar: bukti foto tidak bisa dibuka lagi belakangan.

### 7.2 Mode B — Screenshot bukti pembayaran QRIS pasca-bayar

> Bukan mode bayar QRIS in-app dan bukan pemindaian QR sebelum bayar (§2.2). Versi ini khusus: user sudah membayar QRIS dari aplikasi bank/e-wallet, lalu screenshot layar "Pembayaran Berhasil" di-scan menjadi draf transaksi.

1. **Sumber gambar:** photo picker Android (izin per-gambar) atau **share sheet** Android (kirim screenshot ke NgeBudget dari galeri/aplikasi bank). App **tidak** memantau folder Screenshots dan tidak meminta izin galeri penuh.
2. **Preprocessing berbeda:** screenshot digital sudah tajam dan tegak → **langsung OCR gambar asli**, tanpa deteksi tepi/perspektif/contrast pipeline Mode A (yang justru bisa memotong area nominal). Hybrid ML Kit → Tesseract tetap berlaku pada gambar aslinya.
3. **Parser:** template khusus per aplikasi bukti bayar — BCA mobile, BRImo, Livin' Mandiri, BNI Mobile, Jago, SeaBank, DANA, OVO, GoPay, ShopeePay, LinkAja — dengan **parser generik** berbasis label sebagai fallback.
4. **Field yang diekstrak (hanya 4):** merchant tujuan, nominal dibayar, tanggal/waktu, dan sumber pembayaran (Kantong kandidat dari aplikasi asal screenshot). Draft tetap melewati layar koreksi yang sama (§7.1 butir 9); MerchantRule yang sama dipakai untuk usulan kategori/Kantong.
5. **Status:** hanya layar yang jelas **Berhasil/settled**. Layar Menunggu/Diproses/gagal/dibatalkan **diabaikan**. Bila status tidak terbaca, draft tetap dibuat tetapi user wajib mengonfirmasi keberhasilan sebelum Simpan.
6. **Privasi ketat:** nomor rekening/kartu, saldo setelah transaksi, dan nomor referensi yang terlihat di layar **tidak diekstrak, tidak ditampilkan di draft, tidak disimpan, dan tidak ikut backup/CSV**. Foto screenshot dibuang setelah transaksi disimpan.
7. **Anti-duplikat vs Listener (kritis):** satu pembayaran QRIS dapat terdeteksi Listener *dan* di-scan screenshot-nya. App mencocokkan **nominal + merchant + jendela waktu (± beberapa menit)** terhadap draf Inbox yang belum dikonfirmasi dan transaksi yang sudah tercatat. Bila cocok, user memilih eksplisit: **Pakai hasil scan** (draf Inbox terkait ditandai selesai) / **Lewati scan** / **Tetap buat transaksi baru**. Tidak pernah auto-post, tidak pernah diam-diam menggandakan pengeluaran.

### 7.3 Batas yang disadari

- OCR sangat bergantung pada kualitas foto; handwriting tidak didukung.
- ML Kit model dibundel dalam APK (script Latin) sehingga tidak ada unduhan model dan dapat berjalan di mode pesawat penuh. Perilaku ML Kit di device tanpa layanan Google harus diverifikasi pada fase pengujian device (§10) — fallback Tesseract adalah jaring pengamannya.

---

## 8. Fitur: Journaling, Pengingat, Laporan & Beranda

### 8.1 Journaling personal

- Satu entri per hari: teks cerita pengeluaran, pilihan mood (mis. Tenang/Boros/Beruntung), tag bebas, tautan opsional ke transaksi hari itu ("hari ini boros kopi karena lembur").
- Pengingat jurnal malam hari bersifat toggle, **default mati**. Tanpa foto di v1.

### 8.2 Pengingat (notifikasi lokal, offline)

- Jatuh tempo hutang/tagihan: **H-3, H-1, hari-H**; overdue berulang sampai sisa terutang lunas.
- Budget di 75%, 90%, dan lewat 100%.
- Goal (progress/deadline), saldo Kantong rendah bila ambang diatur user, pengingat backup bila > 30 hari belum backup.

### 8.3 Beranda & Laporan

- **Beranda** menjawab 4 hal dalam 5 detik: Net Worth (mata uang dasar), pemasukan vs pengeluaran bulan berjalan, bar budget kategori yang kritis, tagihan jatuh tempo terdekat (+ status overdue).
- **Laporan inti:** arus kas bulanan (bisa rentang custom + bandingkan periode sebelumnya), breakdown per kategori, tren Net Worth, progres Goal, ringkasan hutang (sisa + total bunga terbayar).

### 8.4 Onboarding

Wizard 3 langkah: (1) buat Kantong pertama + saldo awal, (2) opsional Hutang/Budget — selalu bisa dilewati dan ditambah nanti, (3) izin Notification Access dengan penjelasan manfaat + pengarahan battery per merek HP. Data contoh hanya bila user mau, bisa dihapus sekali tap.

---

## 9. Keamanan, Data, Backup & Multi-Currency

### 9.1 Keamanan lokal

- Database terenkripsi **SQLCipher**; kunci aplikasi **PIN/biometric**.
- **Lupa PIN:** di HP yang sama, biometric yang sudah terdaftar boleh membuka dan mengatur ulang PIN. Tanpa PIN dan tanpa biometric: hanya restore dari file backup terenkripsi, atau reset paksa dengan peringatan keras. PIN app dan password file backup adalah dua rahasia berbeda — karena itu onboarding mendorong backup pertama dibuat segera.
- **App lock:** default terkunci segera saat app ke background/layar mati; opsi kelonggaran 1/5/30 menit di Settings. Tidak ada mode "jangan kunci" tersembunyi.
- Satu profil personal per instalasi di v1. Parsing Listener/OCR selalu on-device.

### 9.2 Backup & restore

- **Export/import file terenkripsi** (password dipilih user) melalui share sheet/file picker — jalur restore satu-satunya.
- User boleh memilih satu **folder tujuan via Storage Access Framework** (mis. folder Google Drive milik user sendiri) sebagai tujuan backup 1-tap dari dalam app; tidak ada login Google di server pengembang. Pengingat bila > 30 hari belum backup.
- **CSV hanya export** (spreadsheet/arsip/migrasi keluar). Import mutasi CSV bank ditunda ke fase iOS.

### 9.3 Multi-currency & kurs

- User memilih 1 mata uang dasar (default IDR) untuk Net Worth dan total laporan.
- Kurs referensi harian dari **ECB** (endpoint publik tanpa API key), di-fetch hanya saat online lalu **di-cache offline**; bila offline/gagal, memakai cache terakhir. User selalu bisa mengedit kurs manual per konversi. Tanpa server sendiri, tetap murni client-side.
- Snapshot kurs disimpan per transaksi (§3.2).

### 9.4 Tampilan & aksesibilitas

- Bilingual ID/EN penuh; katalog string dikelola sejak commit pertama; parser notifikasi membaca pola nominal/arah dalam Bahasa Indonesia maupun English.
- Tema terang/gelap mengikuti sistem, palet lolos kontras di kedua mode; layout tahan font sistem sampai 1.3x tanpa teks terpotong; target sentuh ≥ 48dp; status warna (negatif, overdue) selalu disertai label teks.

---

## 10. Teknis & Cara Rilis

### 10.1 Stack

- **Flutter** (satu codebase Android/iOS). Native channel Kotlin untuk `NotificationListenerService`, izin, biometric, dan widget; Swift untuk fase iOS.
- **AI yang masuk APK:** ML Kit Text Recognition on-device (model dibundel) + Tesseract dengan traineddata `ind+eng` dibundel. Tidak ada layanan cloud/OCR berbayar apa pun.

### 10.2 Milestone internal bertahap (full vision, bukan big bang)

| # | Milestone | Isi | Gerbang naik fase |
|---|---|---|---|
| M1 | Fondasi | Enkripsi lokal, PIN/biometric, Kantong, opening balance, transaksi + split + transfer + fee/kurs, kategori 2 level, budget + alert, recurring draft, backup terenkripsi + CSV, onboarding, search/mass-edit, widget Catat Cepat | Restore selalu berhasil; saldo selalu cocok dengan mutasi bank |
| M2 | Hutang & Goals | Engine jadwal + edit actual semua template, dua saldo kartu kredit, pembayaran dengan alokasi editable, overdue (nominal aktual wajib), early settlement, Goals virtual, pengingat lokal | Uji skenario: bunga berubah tiap bulan, bayar sebagian overdue, pelunasan dipercepat |
| M3 | Listener Android | NotificationListenerService, parser prioritas + generik, Inbox, anti-duplikat, saran transfer internal, MerchantRule, Kesehatan Listener per merek | Akurasi terkonfirmasi user memadai pada beta di 5 merek HP utama (Xiaomi, Samsung, Oppo, Vivo, Pixel) |
| M4 | OCR Offline + QRIS | Pipeline CamScanner foto struk, hybrid ML Kit→Tesseract, template bukti QRIS dari screenshot, anti-duplikat vs Listener, foto dibuang, OCR ID/EN | Uji struk termal pudar/kusut & screenshot tiap app prioritas; nol data sensitif tersimpan |
| M5 | Journaling & Polesan | Jurnal harian, laporan lengkap, bilingual penuh, dark mode & aksesibilitas, widget Beranda lengkap | Closed testing Play Console → production Android → iOS |

### 10.3 Aturan rilis

- **Tanpa deadline kalender.** Gerbang kualitas yang membuka kenaikan fase: akurasi parser terkonfirmasi user, **nol kehilangan data pada restore**, Listener hidup di HP nyata berbagai merek, nol data sensitif dari screenshot tersimpan.
- Distribusi: **Play Console closed testing** lalu production Android. APK sideload hanya untuk pengujian parser di berbagai HP sebelum naik.
- **Telemetri:** tidak ada analytics/pelacak. Sinyal beta hanya dari agregat Play vitals + tombol "Kirim log" manual yang dipicu user sendiri.
- **Brand:** nama **NgeBudget**; ikon dompet/kantong ramah terbaca di ukuran kecil; tone copy informal-sopan ("kamu") dalam Bahasa Indonesia, English yang hangat.

---

## 11. Kriteria Penerimaan Kunci (ringkasan QA)

1. Membuat Kantong multi-mata-uang + opening balance (termasuk backdate) tidak membengkakkan income Net Worth historis salah.
2. Transfer antar-Kantong (termasuk beda mata uang + fee) tidak muncul sebagai income/expense dan saldo kedua sisi selalu cocok dengan mutasi.
3. Split transaksi dan dua level kategori teragregasi benar di budget dan laporan; refund mengembalikan jatah budget kategori asal.
4. Hutang: skema flat/efektif/anuitas/0%/kartu kredit/informal menghasilkan jadwal; tagihan aktual yang diedit mengubah sisa dengan benar; pembayaran overdue **menolak simpan tanpa nominal aktual**, kurang bayar tetap overdue; pelunasan dipercepat menutup jadwal dan tercatat keluar dari Kantong sumber.
5. Kartu kredit: transaksi berjalan terpisah dari tagihan; statement terbit memindahkan saldo dengan benar.
6. Listener: notif prioritas ter-parse ke Inbox dan **tidak dihitung** sebelum konfirmasi; OTP/promo/pending/info-saldo tidak masuk Inbox; pasangan transfer disarankan sebagai satu transfer; Kesehatan Listener membedakan penyebab mati per merek.
7. OCR Mode A: foto miring/kusut → auto-crop/perspektif/contrast membuatnya terbaca; hasil ML Kit buruk → Tesseract; keduanya gagal → teks mentah editable; **total tidak pernah ditebak**; foto terhapus setelah simpan.
8. OCR Mode B: screenshot tiap aplikasi prioritas ter-parse (merchant, nominal, tanggal, sumber); screenshot pending/gagal diabaikan; pembayaran yang sama dari Listener + scan tidak menggandakan pengeluaran (tautkan/lewati/baru); tidak ada nomor akun/saldo/no. referensi yang tersimpan di backup maupun CSV.
9. Backup terenkripsi → restore di instalasi bersih menghasilkan data identik, termasuk MerchantRule dan snapshot kurs; CSV export terbaca di spreadsheet.
10. Lupa PIN: biometric terdaftar dapat reset; tanpa biometric tanpa backup hanya wipe berperingatan. App lock mengunci saat background sesuai pengaturan.
11. Net Worth memakai kurs cache terbaru; laporan bulan lalu tetap memakai snapshot lama setelah kurs bergerak.
12. Mode pesawat: seluruh fitur inti (kecuali fetch kurs pertama) berfungsi penuh; tidak ada satu pun request jaringan ke server pengembang.

---

## 12. Keputusan yang Dikunci & Alasan Utamanya

| Keputusan | Alasan kunci |
|---|---|
| Android dulu, iOS menyusul dengan jalur manual+import | iOS melarang membaca notifikasi app lain — "menunggu listener iOS setara" secara harfiah tidak akan terjadi |
| Local-only tanpa akun + backup terenkripsi wajib | Data keuangan paling sensitif; harga keputusan ini adalah backup adalah tanggung jawab user — app mengingatkan dan memfasilitasi |
| Full vision dengan milestone + beta tertutup | Fitur lengkap sesuai brief, tetapi tanpa risiko big-bang; gerbang kualitas, bukan kalender |
| Hutang: jadwal simulasi + tagihan aktual selalu bisa diedit | Bunga hutang nyata berubah tiap bulan; jadwal kaku akan selalu meleset dari tagihan resmi |
| Bayar overdue wajib nominal aktual dari user | Koreksi eksplisit user: angka yang tercatat harus sama dengan uang yang benar-benar bergerak |
| Listener masuk Inbox, wajib konfirmasi | Salah parse tidak boleh langsung merusak saldo/budget; tidak ada auto-post diam-diam di seluruh app |
| Kurs ECB publik + cache + snapshot per transaksi | Tanpa API key/backend, tetap akurat; laporan historis stabil dan bisa diaudit |
| OCR hybrid ML Kit→Tesseract + preprocessing CamScanner | ML Kit cepat/akurasi tinggi untuk foto bagus; Tesseract lokal sebagai jaring untuk struk sulit; preprocessing di depan keduanya |
| Screenshot QRIS tanpa pipeline foto | Screenshot sudah tajam — pipeline foto berisiko memotong/menghaluskan teks |
| Foto struk & screenshot dibuang setelah simpan | Backup ringkas satu file, restore sederhana, tidak ada arsip gambar berisi saldo/nomor akun |
| Tanpa telemetri/analytics sama sekali | Konsisten dengan janji privasi local-only; kualitas dibuktikan lewat closed beta, bukan data user |
| Bilingual ID+EN sejak v1 | Pilihan sadar user; biaya QA dua bahasa diterima, parser memang harus membaca keduanya |
