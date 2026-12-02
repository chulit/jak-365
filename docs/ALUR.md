# Alur Jakpreneur 365 — dipelajari dari Mockup_J365_4_v26x.docx

Dokumen mockup berisi 7 langkah (Step 1–7). Fokus pengerjaan: **dashboard (Step 6) saja**;
modul lain dipelajari hanya untuk memahami alur/data yang masuk ke dashboard.

## 7 langkah

1. **Master Data Mitra Pemasaran** — 24 mitra (ID `MTR-001` dst). Field: nama, jenis
   (Content Creator, Influencer/KOL, Afiliator, Reseller, Distributor, Retail /
   Modern Trade, Mitra B2B, Lainnya), PIC, kontak, email, kategori produk (multi),
   wilayah, kanal pemasaran (multi, dari 26 kanal referensi), status Aktif/Tidak Aktif,
   dokumen kerja sama, catatan.
2. **Penetapan UMKM Peserta** — 128 peserta di mockup (di dashboard kita: 42 peserta
   TEI 2026). Tiap peserta punya kode (mis. `JP-03124567`) dan Grade (mis. A).
3. **Penugasan Mitra ke UMKM** — 196 penugasan. Satu UMKM bisa ditugaskan ke LEBIH
   DARI SATU mitra. Tiap penugasan: UMKM + mitra (multi) + kanal (mengikuti data
   mitra) + periode (mis. 01 Okt–31 Des 2026) + status (Aktif/Perencanaan).
4. **Katalog Digital Produk** — 486 produk, 443 tayang, 43 draf. Form produk:
   UMKM, nama, kategori, harga, stok, satuan, minimum order, deskripsi, kriteria
   (Halal, PIRT, BPOM, HAKI, Lainnya), foto (maks 5). Tiap produk punya link
   pemesanan: UMKM Langsung (WhatsApp) + tiap mitra (TikTok Shop, Shopee, dst);
   klik tercatat otomatis per link (Total Dilihat 12.630, Total Klik Link 8.945).
   - Sisi peserta ("Katalog Produk Saya"): produk sendiri + status
     (Tayang / Menunggu Verifikasi / Tidak Tayang) + klik per produk.
   - Sisi admin ("Verifikasi Katalog Produk"): Menunggu 32, Tayang 443,
     Tidak Disetujui 11; aksi Lihat / Setujui / Tolak (+ bulk).
5. **Pencatatan Transaksi & Omzet** (sisi peserta) — form "Tambah Pesanan/Transaksi":
   tanggal, sumber pesanan (UMKM Langsung vs Mitra Pemasaran), mitra, kanal
   pemesanan, nama pemesan (opsional), produk, jumlah (pcs), harga satuan,
   nilai transaksi OTOMATIS = jumlah × harga, jumlah Inquiry, status pesanan
   (Selesai/Diproses), **Repeat Order (Ya / Tidak / Tidak Diketahui)**,
   bukti transaksi (upload, opsional). Ringkasan per UMKM: Inquiry, Pesanan,
   Transaksi Selesai, Omzet, Perkembangan Omzet Okt (T1) → Nov (T2),
   Sumber Omzet (donut), Konversi (Klik → Transaksi), Repeat Order, Produk Terlaris.
6. **Dashboard & Monitoring (Monev)** — inilah yang dibangun di proyek ini
   (Vue + Space): KPI, Tren Omzet, Kinerja per Mitra, Capaian Indikator UMKM, Top 5.
7. **Evaluasi dan Perbaikan** — "Input Evaluasi & Tindak Lanjut UMKM" per UMKM
   per periode (T2 = Okt–Nov 2026): tabel Capaian Indikator (T0 Baseline,
   T1 Bulan 1, T2 Bulan 2) + Skor Kinerja Otomatis + Status (mis. 88, "Sangat Baik")
   + Catatan Evaluasi + Rencana Tindak Lanjut (checkbox).

## Model evaluasi (bagian "Rumusan Hasil evaluasi")

### 1. Bobot penilaian (total 100%)

| Indikator | Bobot | Dasar penilaian |
|---|---|---|
| Kesiapan Produk & Katalog | 23,53% | Kelengkapan dan kualitas katalog |
| Inquiry | 17,65% | Pertumbuhan permintaan |
| Transaksi | 23,53% | Pertumbuhan jumlah transaksi |
| Omzet | 23,53% | Pertumbuhan omzet |
| Repeat Order | 11,76% | Keberlanjutan pembelian |

(Bobot asli dokumen: Katalog 20%, Kanal Pemasaran Aktif 15%, Inquiry
15%, Transaksi 20%, Omzet 20%, Repeat 10%. Kanal Aktif **dibuang
2026-12-02 atas perintah user**; bobot 15%-nya dibagi proporsional
ke 5 indikator sisanya — bobot lama / 0,85.)

### 2. Rumus perhitungan

- Pertumbuhan = (T2 − T0) / T0 × 100%. T0 = Baseline, T1 = Bulan 1, T2 = Bulan 2
  (di contoh: T1 = Okt, T2 = Nov).
- Jika T0 = 0, rumus pertumbuhan tidak bisa dipakai. Gantinya, untuk scorecard
  dipakai pencapaian terhadap target individual UMKM:
  **Skor Indikator = min(100, Realisasi / Target × 100)**.
- Setiap target harus > 0 dan ditetapkan pada awal periode evaluasi.
- Kesiapan katalog dinilai dengan rubrik kelengkapan dan kualitas
  (bukan sekadar rasio produk aktif/total).
- Repeat order memakai target jumlah transaksi berulang.

### Rebase target ke Okt–Nov (keputusan user 2026-11-24)

- Target dihitung dari realisasi **periode evaluasi Okt–Nov** (bukan total
  Jul–Nov): target_omzet/transaksi = realisasi Okt–Nov × 1,15–1,25;
  target_repeat = transaksi Okt–Nov × 0,30–0,40; target_produk_aktif
  (= jumlah_produk) dan target_konversi (10–15%) tidak berbasis jendela.
- Skor (agregat maupun dialog per UMKM) dihitung pada jendela evaluasi
  Okt–Nov yang TETAP, terlepas dari filter periode yang dipilih user —
  karena target ditetapkan untuk periode itu. KPI, Tren, dan angka
  transaksi/omzet dialog tetap mengikuti filter periode. Seksi skor
  menampilkan label "Periode evaluasi Okt–Nov" beserta penjelasannya.
- Σ target setelah rebase (70 UMKM, 2026-12-02): omzet Rp 168.402.842,
  transaksi 884, produk aktif 525, repeat 262, inquiry 1.583, kanal
  aktif 181, konversi rata-rata 12,9%. UMKM tanpa baris Target
  mendapat target turunan dari realisasi Okt–Nov-nya sendiri
  (omzet/transaksi/inquiry × 1,20; repeat = transaksi Okt–Nov × 0,35;
  kanal aktif = 3; konversi = 13,0%).

### Aturan repeat order (dari keterangan dokumen)

- "Repeat order ketika isiannya lebih dari 1x anggap aja iya" — transaksi
  repeat = transaksi yang isian repeat-nya > 1x (di form: Ya).
- Kanal Pemasaran, Inquiry, Transaksi diambil dari pencatatan omset
  (tab Transaksi) — rumusan dibuat sesuai kebutuhan.

## Pemetaan ke dashboard ini (yang sudah / belum)

| Kebutuhan rumus | Status di proyek ini |
|---|---|
| Realisasi (omzet, transaksi, pesanan, klik, produk) | Ada — dari tab Transaksi + UMKM. Catatan 2026-11-24: kolom `pesanan`/`omzet` dihapus dari tab UMKM (redundan — dashboard menghitung keduanya dari tab Transaksi). |
| Repeat (jumlah transaksi berulang) | ADA — kolom `repeat_transaksi` di Transaksi (total 575 = 27,6% dari 2.082; Okt–Nov 197, angka contoh deterministik — dibagikan per UMKM proporsional transaksi, lalu per bulan) |
| Inquiry (jumlah) | ADA — kolom `jumlah_inquiry` di Transaksi (total 3.662; Okt–Nov 1.314, angka contoh deterministik) |
| Kanal aktif per UMKM (jumlah kanal) | ADA (data) — kolom `id_kanal` di Transaksi; rata-rata 2,97 kanal/UMKM (Okt–Nov). **Tidak lagi dipakai skor** sejak Kanal Aktif dibuang 2026-12-02 |
| Target per UMKM per indikator | ADA — tab Target, 70 baris (semua UMKM; diperluas dari 42 TEI pada 2026-12-02 supaya target mengikuti jumlah UMKM); direbase ke Okt–Nov (Σ omzet Rp 168.402.842, transaksi 884, repeat 262, inquiry 1.583, kanal aktif 181). UMKM tanpa baris Target tetap dapat skor lewat **target turunan** di aplikasi: dihitung dari realisasi Okt–Nov-nya sendiri (×1,20; repeat 35%) |
| T0 baseline | ADA — T0 = Sep, diturunkan dari baris Sep di Transaksi (Pertumbuhan −11%). Delta KPI (sejak 2026-12-02): jendela terpilih vs jendela sama panjang tepat sebelumnya, dihitung dari Transaksi — tab Ringkasan (total periode sebelumnya) dihapus 2026-12-02 |
| Rubrik kesiapan katalog | BELUM — butuh data checklist per UMKM |
| Skor terbobot + status (mis. 88 "Sangat Baik") | ADA — 2026-12-02: Skor Kinerja terbobot agregat 85 "Sangat Baik" (Katalog 95, Inquiry 83, Transaksi 83, Omzet 83, Repeat 75); per UMKM di dialog detail |

## Model data — ID unik (keputusan user 2026-11-24)

- Master data punya ID unik; antar-tab disambung pakai ID, bukan nama.
  Nama (`nama_umkm`, `nama_mitra`, …) tetap ada sebagai label supaya Sheet
  tetap bisa dibaca, tapi join di dashboard memakai ID.
- `id_umkm`: `UMKM-001` … `UMKM-070`. `kode_peserta` (`JP-xxxxxxxx`,
  format mockup) kolom terpisah di tab UMKM.
- `id_mitra`: `MTR-001` … `MTR-006` (format mockup).
- `id_produk`: `PRD-001` … (Katalog; jumlah = jumlah_produk).
- `id_kanal`: `KNL-01` … `KNL-26` (daftar referensi 26 kanal).
- `id_penugasan`: `PNG-001` … (tab Penugasan, bila dibuat).
- Kunci asing: Transaksi → `id_umkm`, `id_mitra`, `id_kanal` (,
  `id_produk` bila per pesanan); Katalog → `id_umkm`; Penugasan →
  `id_umkm`, `id_mitra`, `id_kanal`; Klik_Link → `id_mitra`;
  Target → `id_umkm`.
- Alasan: join pakai nama rapuh — pergantian nama (konsolidasi TEI)
  memutus sambungan; ID tidak berubah walau nama berubah.
- **Transaksi tetap agregat (keputusan user 2026-11-24)**: 1 baris =
  agregat bulanan per (`id_umkm`, `id_mitra`), ditambah kolom
  `jumlah_inquiry` dan `id_kanal` (+ label `kanal_pemesanan`).
  Konsekuensi: Produk Terlaris per produk TIDAK bisa dihitung dari
  agregat; yang bisa: Inquiry, skor terbobot.
- **Nama produk Katalog (keputusan user 2026-11-24)**: diturunkan dari
  `penjelasan_produk` TEI masing-masing UMKM; jumlah per UMKM =
  `jumlah_produk` (total 525). Bila deskripsi tidak menyebut produk
  spesifik, nama generik dari kategori — bisa dikoreksi belakangan.
- **T0 baseline (keputusan user 2026-11-24)**: Sep sebagai T0, dari
  data (Pertumbuhan = (Nov − Sep)/Sep, −11% per 2026-11-30). Per-UMKM T0
  diturunkan dari baris Sep di Transaksi (tidak perlu kolom baru).
  Delta KPI (sejak 2026-12-02): jendela terpilih vs jendela sama
  panjang tepat sebelumnya, dihitung dari Transaksi — tab Ringkasan
  (total periode sebelumnya, 5 bulan) dihapus karena delta tidak
  lagi memakai baseline yang tersimpan. (Alasan lama memakai
  Ringkasan, bukan Sep: Sep hanya 1 bulan, jadi delta 5 bulan vs
  1 bulan akan jadi +587%.)
- **Mitra + Penugasan (keputusan user 2026-11-24)**: keduanya tab
  sendiri — Mitra 6 baris (`id_mitra`, nama, jenis, kanal, status;
  PIC/kontak/email/dokumen/catatan kolomnya ada tapi kosong), Penugasan
  42 baris (1 per UMKM × mitra utamanya — data kini 1 mitra per UMKM,
  jadi bukan ~200 seperti perkiraan awal; kolom `id_penugasan`,
  `id_umkm`, `id_mitra`, `id_kanal`, periode, status).
- **Target +2 kolom** (untuk skor terbobot 6 bobot): `target_inquiry`,
  `target_kanal_aktif`.

## Kanal referensi (26)

Media Sosial: Instagram, TikTok, Facebook, YouTube. Marketplace: Shopee, Tokopedia,
Lazada, Blibli, TikTok Shop. Komunikasi Langsung: WhatsApp Business, Telegram.
Website/Toko Online: Website Mitra, Katalog Digital. Ritel Fisik: Toko, Minimarket,
Supermarket, Pusat Perbelanjaan. Penjualan B2B: Jaringan Korporasi, Hotel, Restoran,
Kafe, Pengadaan Perusahaan. Promosi Offline: Pameran, Bazar, Pop-up Store. Lainnya.
