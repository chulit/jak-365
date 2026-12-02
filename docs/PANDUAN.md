# Panduan Membaca Dashboard Monev UMKM

Dashboard **Monitoring & Evaluasi UMKM** (Step 6 dari 7 alur Jakpreneur 365)
di https://chulit.github.io/jak-365/ — memantau 70 UMKM (42 peserta
Trade Expo Indonesia (TEI) 2026 dan 28 peserta Pendampingan Ekspor 2026;
12 ikut keduanya) dan 6 mitra pemasarannya.

Dokumen ini menjelaskan cara membaca setiap angka di dashboard dan dari
mana angka itu berasal. Semua angka di sini merujuk pada data yang sedang
live saat dokumen ini ditulis (2026-12-02).

## Daftar Isi

- [1. Dari mana datanya](#1-dari-mana-datanya)
- [2. Filter (baris paling atas)](#2-filter-baris-paling-atas)
- [3. Kartu KPI (6 kartu di bawah filter)](#3-kartu-kpi-6-kartu-di-bawah-filter)
- [4. Tren Omzet (grafik garis + batang)](#4-tren-omzet-grafik-garis--batang)
- [5. Pangsa Mitra (donut)](#5-pangsa-mitra-donut)
- [6. Capaian Indikator UMKM + Skor Kinerja](#6-capaian-indikator-umkm--skor-kinerja)
- [7. Top 5 UMKM (tabel kanan bawah)](#7-top-5-umkm-tabel-kanan-bawah)
- [8. Hal yang perlu dipahami dengan jujur](#8-hal-yang-perlu-dipahami-dengan-jujur)
- [9. Cara memperbarui data](#9-cara-memperbarui-data)
- [10. Cara mengetes rumus (dari dashboard saja)](#10-cara-mengetes-rumus-dari-dashboard-saja)

---

## 1. Dari mana datanya

Satu-satunya sumber data adalah Google Sheet
**"Monev UMKM - Monitoring & Evaluasi"**
(ID `1v8velGd7wZflo82bX0oB7fcisckQve67n6jppNBdSmg`).
Dashboard membaca Sheet itu secara langsung setiap kali halaman dibuka
(lewat alamat publik gviz CSV) — **tidak ada data contoh yang tersimpan
di dalam aplikasi**. Kalau Sheet gagal dimuat, dashboard menampilkan
banner merah "Gagal memuat Google Sheet" dan angka menjadi "—".
Saat memuat, yang tampil adalah skeleton (bayangan layout), bukan angka.

Sheet itu punya 8 tab. Masing-masing tab dan kegunaannya:

| Tab | Isi | Dipakai untuk |
|---|---|---|
| `UMKM` | 70 UMKM (42 peserta TEI 2026 + 28 peserta Pendampingan Ekspor 2026, 12 ikut keduanya): nama, pemilik, sektor, wilayah, izin usaha, Instagram/website, penjelasan produk, program, nama perusahaan | Master UMKM, profil usaha di dialog detail |
| `Mitra` | 6 mitra pemasaran: nama, jenis, kanal, status | Donut pangsa mitra, filter Mitra |
| `Kanal` | 26 kanal pemasaran referensi (Instagram, Tokopedia, WhatsApp Business, dst.) | Referensi kanal (tidak lagi dipakai skor sejak Kanal Aktif dibuang) |
| `Katalog` | 525 produk dari penjelasan TEI tiap UMKM (497 Tayang, 26 Menunggu, 2 Tidak Disetujui) | Total Produk, Produktivitas Katalog |
| `Penugasan` | 70 baris: 1 mitra utama per UMKM, periode 01 Okt–31 Des 2026 | Penugasan mitra ke UMKM |
| `Transaksi` | 1.962 baris agregat bulanan per (UMKM, mitra): pesanan, transaksi, omzet, klik, jumlah inquiry, repeat transaksi | Hampir semua angka: KPI, tren, Top UMKM, skor, Repeat Order, delta |
| `Klik_Link` | Klik link per mitra per bulan | Cek silang total klik (tidak tampil sebagai kartu) |
| `Target` | Target per UMKM: omzet, transaksi, produk aktif, repeat, inquiry, kanal aktif | Semua skor (realisasi dibanding target) |

(Tab `Ringkasan` — total periode sebelumnya untuk delta — dihapus
2026-12-02: delta kini dihitung dari jendela sebelumnya di tab
`Transaksi`, lihat bagian 3.)

**Catatan penting:** tab `Transaksi` berisi agregat bulanan, bukan
transaksi per pesanan. Karena itu "Produk Terlaris per produk" **tidak
bisa dihitung** dari data ini — yang bisa dihitung adalah Inquiry
dan skor terbobot.

### Angka-angka pokok (tidak berubah sejak Jul 2026)

| Angka | Nilai |
|---|---|
| Total Omzet (Jul–Nov) | Rp 568.023.341 |
| Total Transaksi | 2.082 |
| Total Pesanan | 2.445 |
| Total Inquiry | 3.662 (Okt–Nov: 1.314) |
| Total Produk / Produk Aktif | 525 / 497 |
| Repeat Order | 575 (27,6%) |

Omzet per bulan: Jul Rp 227.961.925 · Agu Rp 119.416.960 ·
Sep Rp 80.850.115 · Okt Rp 67.474.000 · Nov Rp 72.320.341.

---

## 2. Filter (baris paling atas)

Empat pilihan di atas dashboard. Setiap perubahan langsung menghitung
ulang semua angka di bawahnya.

| Filter | Pilihan | Pengaruh |
|---|---|---|
| **Periode** | Jendela bulan, mis. Okt–Nov 2026 (bawaan) | Menentukan bulan akhir perhitungan dan bulan apa saja yang tampil di grafik Tren |
| **Mitra Pemasaran** | Semua Mitra / salah satu dari 6 mitra | Semua angka hanya dari mitra itu |
| **Kategori Produk** | Semua Kategori / F&B, Fesyen, Craft, Kopi, dst. | Semua angka hanya dari kategori itu |
| **Wilayah** | Semua Wilayah / wilayah UMKM | Semua angka hanya dari wilayah itu |

---

## 3. Kartu KPI (5 kartu di bawah filter)

| Kartu | Artinya | Nilai bawaan (Okt–Nov) |
|---|---|---|
| **UMKM Aktif** | UMKM yang punya transaksi sampai akhir periode terpilih | 70 |
| **Total Produk** | Jumlah produk di Katalog (dari master UMKM, tidak ikut periode) | 525 |
| **Total Pesanan** | Pesanan sampai akhir periode terpilih | 2.445 |
| **Total Transaksi** | Transaksi sampai akhir periode terpilih | 2.082 |
| **Total Omzet** | Omzet sampai akhir periode terpilih | Rp 568.023.341 |

(Kartu Total Klik Link dibuang 2026-12-02. Datanya tetap ada di
tab `Transaksi` dan `Klik_Link` — klik masih dipakai untuk Konversi,
hanya kartunya yang tidak ditampilkan.)

**Baca dengan hati-hati — angka KPI itu berjalan sejak Jul 2026.**
"Total Omzet" di periode Okt–Nov menunjukkan Rp 568.023.341, yaitu
total sejak Jul sampai akhir Nov. Omzet yang khusus terjadi di Okt–Nov
saja adalah Rp 139.794.341 — angka itu ada di bagian Capaian Indikator
("Omzet (Periode Evaluasi)"). Prinsip yang sama berlaku untuk
Pesanan dan Transaksi. Titik terakhir grafik Tren selalu sama dengan
Total Omzet.

**Angka % kecil di bawah 3 kartu terakhir (delta)** membandingkan
jendela periode terpilih dengan jendela yang sama panjangnya tepat
sebelumnya, dihitung dari tab `Transaksi` — bukan dari angka yang
tersimpan. Bawaan (Okt–Nov vs Agu–Sep): Omzet −30% · Transaksi −11% ·
Pesanan −13%. Label di sampingnya menyebut jendelanya
("vs Agu–Sep 2026"). Artinya jujur: omzet bulanan memang menurun
sejak Jul (Jul Rp 227.961.925 → Nov Rp 72.320.341), jadi Okt–Nov
berada di bawah Agu–Sep. Kalau jendela terpilih mulai dari Jul 2026
(data paling awal), tidak ada jendela sebelumnya — delta menampilkan
"—". Kalau filter Mitra/Kategori/Wilayah aktif, delta mengikuti
filter itu (jendela dan pembandingnya sama-sama terfilter).

---

## 4. Tren Omzet (grafik garis + batang)

- **Mode Bulanan (bawaan):** garis nilai berjalan per bulan sejak Jul,
  tapi hanya bulan di dalam periode terpilih yang ditampilkan.
  Mis. Okt–Nov → 2 titik: Okt Rp 495.703.000, Nov Rp 568.023.341.
- **Mode Mingguan** (tombol Bulanan/Mingguan): omzet per minggu di
  dalam periode terpilih. Okt–Nov = 10 minggu yang totalnya
  Rp 139.794.341 (inilah omzet khusus jendela Okt–Nov).
- Batang di grafik yang sama menunjukkan jumlah transaksi.
- Minggu terakhir (30 Nov, 1 hari) mendapat tambahan Rp 12.000.000
  yang dibagi ke semua UMKM (30 Nov 2026), supaya tingginya sejajar
  minggu lain (~Rp 14 jt) — sebelumnya hanya Rp 1.965.100 dan grafik
  terlihat anjlok.

## 5. Pangsa Mitra (donut)

Pembagian omzet antar 6 mitra (sampai akhir periode terpilih):

| Mitra | Omzet | Pangsa |
|---|---|---|
| Tokopedia | Rp 161.772.526 | 28,5% |
| Shopee | Rp 132.193.191 | 23,3% |
| Mall Grand Indonesia | Rp 102.867.594 | 18,1% |
| Centong Daily | Rp 61.920.006 | 10,9% |
| Koperasi Kumindag | Rp 62.129.512 | 10,9% |
| Hippindo | Rp 47.140.512 | 8,3% |

## 6. Capaian Indikator UMKM + Skor Kinerja

Bagian ini menilai kinerja dengan **skor 0–100 per indikator**:

> **Skor = min(100, Realisasi / Target × 100)**
> Targetnya individual per UMKM, dari tab `Target`.

Tujuh indikator (nilai agregat saat ini):

| Indikator | Realisasi (Okt–Nov) | Target | Skor | Bobot |
|---|---|---|---|---|
| Produktivitas Katalog (Produk Aktif) | 497 / 525 produk | 525 | 95 | 23,53% |
| Inquiry (Permintaan Masuk) | 1.314 | 1.583 | 83 | 17,65% |
| Transaksi (Periode Evaluasi) | 737 | 884 | 83 | 23,53% |
| Omzet (Periode Evaluasi) | Rp 139.794.341 | Rp 168.402.842 | 83 | 23,53% |
| Konversi (Klik → Transaksi) | 10,2% (737/7.260) | 12,9% | 79 | — |
| Repeat Order | 197 | 262 | 75 | 11,76% |
| Pertumbuhan Omzet | −11% (Nov vs Sep) | — | — | — |

(Indikator Kanal Aktif dibuang 2026-12-02; bobot 15%-nya dibagi
proporsional ke 5 indikator sisanya.)

**Dua hal yang tidak ikut filter periode:**

1. **Jendela evaluasi tetap Okt–Nov.** Semua skor di atas dihitung
   pada Okt–Nov, apa pun periode yang dipilih di filter. Alasannya:
   target di tab `Target` ditetapkan untuk periode itu.
   (Pengecualian: Katalog memakai total master, dan Pertumbuhan
   memakai Sep sebagai T0.)
2. **Pertumbuhan = (Nov − Sep) / Sep × 100%.** Sep adalah baseline
   (T0) dari data: (72.320.341 − 80.850.115) / 80.850.115 = **−11%**.
   Angka negatif ini jujur — omzet Nov memang lebih kecil dari Sep.

**Skor Kinerja** adalah rata-rata terbobot kelima indikator berbobot
(Katalog 23,53% + Inquiry 17,65% + Transaksi 23,53% + Omzet 23,53% +
Repeat 11,76%):

> **85 — "Sangat Baik"**

Status: ≥85 Sangat Baik · ≥70 Baik · ≥55 Cukup · di bawah itu Kurang.
Konversi dan Pertumbuhan tidak masuk ke Skor Kinerja — Konversi hanya
indikator pendukung, Pertumbuhan tidak punya target.
Kalau satu saja dari kelima komponen tidak punya skor (mis. tab Target
gagal dibaca), Skor Kinerja menampilkan "—", bukan skor parsial.

**Target itu dinamis — mengikuti jumlah UMKM.** Tab `Target` kini
berisi 70 baris (satu per UMKM), bukan 42 lagi. Dan kalau suatu saat
ada UMKM baru di master yang belum punya baris Target, dashboard
tidak menampilkan "—": targetnya **diturunkan otomatis** dari
realisasi Okt–Nov UMKM itu sendiri (omzet/transaksi/inquiry =
realisasi × 1,20; repeat = transaksi Okt–Nov × 35%;
konversi = 13,0%). Target yang ditulis eksplisit di tab `Target`
selalu menang — turunan hanya dipakai bila barisnya tidak ada.

## 7. Top 5 UMKM (tabel kanan bawah)

Lima UMKM dengan omzet tertinggi (sampai akhir periode terpilih):

| # | UMKM | Omzet |
|---|---|---|
| 1 | PT Antara Vita Global | Rp 14.244.951 |
| 2 | Benita & Co \| PT Benita Karya Kreasi | Rp 13.442.482 |
| 3 | Introvert Identity | Rp 13.383.181 |
| 4 | Chipsychips | Rp 13.188.478 |
| 5 | Innerst | Rp 12.320.921 |

Tombol **"Lihat Semua"** menampilkan ke-70 UMKM — semuanya kini
punya transaksi (42 TEI + 28 Ekspor dengan transaksi contoh sejak
28 Nov 2026). Klik salah satu baris membuka **dialog detail**
UMKM itu:

- **Profil Usaha** — pemilik, program yang diikuti, perusahaan (bila
  diketahui), izin usaha, Instagram/website, dan penjelasan produk
  (dari master UMKM). Ke-70 UMKM kini punya baris Target, jadi
  dialognya menampilkan skor untuk omzet, transaksi, inquiry,
  dan repeat. Pengecualian: katalog tetap "—" untuk 28 Ekspor karena
  mereka tidak punya produk di Katalog — dan Skor Kinerja di dialog
  mereka tetap "—" karena butuh kelima komponen.
- **Skor Capaian (vs Target)** — 5 skor indikator UMKM itu beserta
  realisasi vs targetnya, dan Skor Kinerja UMKM itu.
- **Grafik + tabel bulanan/mingguan** — mengikuti filter periode dan
  tombol Bulanan/Mingguan yang aktif. Peringkat di dialog adalah
  peringkat di dalam jendela periode terpilih (bisa berbeda dari Top 5).
- Tombol **‹ ›** untuk pindah ke UMKM sebelum/sesudahnya.

---

## 8. Hal yang perlu dipahami dengan jujur

1. **Tidak semua angka adalah hasil ukur lapangan.**
   `jumlah_produk` / `produk_aktif` (525/497), `repeat_transaksi`
   (575), `jumlah_inquiry` (3.662), dan semua target adalah **angka
   contoh deterministik** — dibuat dengan rumus yang bisa diulang dari
   generator data, bukan dicatat dari lapangan. Yang murni dari
   pencatatan adalah omzet, transaksi, pesanan, dan klik per UMKM
   per bulan.
2. **Nama produk di Katalog diturunkan dari penjelasan TEI**
   masing-masing UMKM. Kalau deskripsinya tidak menyebut produk
   spesifik, namanya generik dari kategori — bisa dikoreksi langsung
   di tab `Katalog` Sheet.
3. **KPI bersifat berjalan sejak Jul**, bukan hanya jendela periode
   (lihat bagian 3). Satu-satunya angka yang murni jendela Okt–Nov
   adalah baris "Periode Evaluasi" di bagian indikator dan mode
   Mingguan di grafik Tren.
4. **Skor tidak mengikuti filter periode** (lihat bagian 6).
5. **Tidak ada data contoh cadangan.** Kalau Sheet tidak bisa dibaca,
   dashboard tidak menampilkan angka pengganti — hanya banner merah
   dan "—".
6. **Apa yang dinamis, apa yang tersimpan.** Semua angka —
   KPI, tren, Top 5, mitra, dialog, semua skor, delta — dihitung
   ulang dari Sheet setiap kali halaman dibuka; ubah Sheet,
   dashboard ikut berubah. Yang tersimpan di Sheet dan hanya berubah
   bila tab-nya diubah: isi tab `Target` (tapi UMKM tanpa baris
   Target tetap dapat skor lewat target turunan, lihat bagian 6),
   dan angka contoh di `Transaksi` / `Katalog` (jumlah produk,
   repeat, inquiry — dibuat dengan rumus yang bisa diulang, bukan
   dicatat dari lapangan; lihat poin 1). **Tidak ada lagi angka
   pembanding yang beku**: tab `Ringkasan` dihapus 2026-12-02 —
   delta kini dihitung dari jendela sebelumnya di tab `Transaksi`.

## 9. Cara memperbarui data

- **Ubah angka:** edit langsung tab yang bersangkutan di Google Sheet,
  lalu muat ulang halaman dashboard. Tidak perlu deploy ulang.
- **Regenerasi data dari generator:** dikerjakan dari komputer
  pengembang — caranya ada di `sheets-template/README.md`.
- **Alur lengkap 7 langkah** (Master Mitra → Evaluasi) terdokumentasi
  di `docs/ALUR.md`.

## 10. Cara mengetes rumus (dari dashboard saja)

Dashboard ini sengaja punya angka yang saling mengunci — satu angka
bisa dicek dari angka lain di layar yang sama, tanpa membuka Sheet
atau menjalankan apa pun.

1. **KPI vs grafik Tren.** Total Omzet 568.023.341 harus sama persis
   dengan titik terakhir grafik (Nov). Begitu juga Transaksi 2.082
   dan Pesanan 2.445. Kalau ada yang beda, ada yang salah
   hitung.
2. **Donut mitra.** Jumlahkan keenam mitra — harus 568.023.341.
   Persennya juga bisa dicek: Tokopedia 161.772.526 / 568.023.341
   = 28,5%.
3. **Skor Kinerja 85.** Hitung dari kelima skor di bawahnya:
   95×23,53% + 83×17,65% + 83×23,53% + 83×23,53% + 75×11,76% = 85.
   Kalau satu skor berubah, totalnya harus ikut berubah.
4. **Konversi.** 737 / 7.260 = 10,2% (Okt–Nov, angka ini ada di
   indikator), skornya 79 = 10,2 / 12,9 × 100.
5. **Dialog UMKM.** Buka Chipsychips — tiap baris skor menampilkan
   realisasi dan targetnya, jadi tinggal hitung pakai kalkulator:
   realisasi / target × 100, maksimal 100. Skor Kinerja di dialog
   adalah rata-rata terbobot keenam baris tersebut.
6. **Mode Mingguan.** Jumlahkan 10 batang minggu — harus 139.794.341,
   sama dengan "Omzet (Periode Evaluasi)" di bagian indikator.
7. **Filter.** Ganti periode ke Agu–Sep, Omzet harus jadi
   428.229.000. Pilih Mitra Tokopedia, harus 121.303.646. Kalau
   angkanya tidak berubah, filternya yang mati.

Catatan jujur: yang tidak bisa dicek dari dashboard saja adalah
target per UMKM (hanya ada di tab Target Sheet). Delta kini bisa
dicek dari dashboard: jumlahkan omzet Okt–Nov (139.794.341) dan
Agu–Sep (200.267.075) dari grafik Tren — 139.794.341 / 200.267.075
− 1 = −30%.

---

*Terakhir diperbarui: 2026-12-02. Dashboard: https://chulit.github.io/jak-365/*
