# Auditing 2: Analisis Perbandingan Siklus Akuntansi dan Siklus Audit

Dokumen ini menjelaskan hubungan konseptual dan metodologis antara **Siklus Akuntansi** dan **Siklus Audit** berdasarkan diagram yang diberikan, dikaitkan dengan materi perkuliahan Auditing II.

---

## 1. Pendahuluan & Ringkasan Konsep

Dalam disiplin akuntansi dan pengauditan, terdapat perbedaan mendasar pada **arah aliran informasi (flow of information)** dan **arah pengujian (direction of testing)**.

*   **Siklus Akuntansi** bergerak **maju (forward)**: Berawal dari bukti transaksi fisik/elektronik hingga menghasilkan laporan keuangan (proses pencatatan & penyusunan).
*   **Siklus Audit** bergerak **mundur (backward)**: Berawal dari angka-angka yang disajikan pada laporan keuangan menuju ke bukti pendukung awal (proses verifikasi & pembuktian).

---

## 2. Bedah Detail Komponen Diagram

```
SIKLUS AKUNTANSI (Forward / Proaktif):
[ Dokumen Sumber ] ➔ [ Jurnal ] ➔ [ Buku Besar / Buku Pembantu ] ➔ [ Laporan Keuangan ]

SIKLUS AUDIT (Backward / Retroaktif):
[ Laporan Keuangan ] ➔ [ Buku Besar ] ➔ [ Buku Pembantu ] ➔ [ Jurnal ] ➔ [ Dokumen Sumber ]
```

### A. Siklus Akuntansi (Accounting Cycle)
Siklus akuntansi menggambarkan tanggung jawab manajemen (*Management Responsibility*) dalam mencatat dan melaporkan kegiatan ekonomi perusahaan.

1.  **Dokumen Transaksi (Source Documents):** Faktur penjualan, kuitansi, bukti kas masuk, *purchase order*, surat jalan, dsb.
2.  **Jurnal (Journal):** Transaksi dianalisis dan dicatat secara kronologis (Jurnal Penjualan, Jurnal Penerimaan Kas, Jurnal Umum).
3.  **Buku Besar & Buku Pembantu (General Ledger & Sub-Ledger):** Pos-pos jurnal diposting ke ringkasan akun (Buku Besar) serta rincian individu per pelanggan/pemasok (Buku Pembantu Piutang/Utang).
4.  **Laporan Keuangan (Financial Statements):** Pengikhtisaran saldo akun menjadi Laporan Laba Rugi, Posisi Keuangan, Arus Kas, dan Catatan atas Laporan Keuangan.

### B. Siklus Audit (Audit Cycle)
Siklus audit menggambarkan alur kerja auditor independen dalam menguji kewajaran (*fairness*) angka-angka yang disajikan manajemen.

1.  **Laporan Keuangan:** Auditor memulai pengujian dari saldo akhir yang disajikan dalam Laporan Keuangan (misal: Saldo Piutang Usaha Rp 1.000.000.000).
2.  **Buku Besar & Buku Pembantu:** Auditor melakukan penelusuran balik (*rereconcile*) dari saldo akhir ke saldo-saldo akun individu di buku besar dan buku pembantu.
3.  **Jurnal:** Auditor memeriksa transaksi-transaksi individual pencatat jurnal yang membentuk saldo tersebut.
4.  **Dokumen Sumber:** Auditor menelusuri transaksi hingga ke bukti dokumen transaksi fisik/elektronik dasar untuk memastikan keabsahan transaksi.

---

## 3. Korelasi dengan Metodologi Auditing II

Dalam mata kuliah **Auditing 2**, alur balik ini dipelajari secara spesifik dalam **Pengujian Substantif Transaksi (Substantive Tests of Transactions)** dan **Pengujian Rincian Saldo (Tests of Details of Balances)** pada berbagai siklus transaksi (seperti Siklus Penjualan & Penagihan, Siklus Pengeluaran Kas, dll).

### A. Arah Pengujian (Direction of Testing) & Asersi Manajemen

Diagram ini mendemonstrasikan dua teknik pengujian dokumen kunci dalam audit:

| Dimensi | *Tracing* (Penelusuran) | *Vouching* (Pemeriksaan Bukti) |
| :--- | :--- | :--- |
| **Arah Pengujian** | Mempertanyakan dari **Dokumen ➔ Laporan Keuangan** (Mengikuti Siklus Akuntansi) | Mempertanyakan dari **Laporan Keuangan ➔ Dokumen** (Mengikuti Siklus Audit) |
| **Tujuan Utama** | Memastikan seluruh transaksi yang terjadi telah dicatat. | Memastikan angka yang dicatat di Laporan Keuangan benar-benar terjadi dan sah. |
| **Asersi Terkait** | **Kelengkapan (*Completeness*)** | **Keberadaan / Keterjadian (*Existence / Occurrence*)** |
| **Risiko Salah Saji** | *Understatement* (Pencatatan yang terlalu rendah / ada yang terlewat). | *Overstatement* (Pencatatan yang terlalu tinggi / fiktif). |

---

## 4. Implikasi Praktis dalam Audit Siklus Transaksi

Sebagai contoh konkret pada **Siklus Penjualan dan Penerimaan Kas**:

1.  **Pengujian Keberadaan Penjualan (Vouching - Alur Audit):**
    *   Auditor mengambil sampel nilai saldo Penjualan di Jurnal Penjualan/Laporan Keuangan.
    *   Mengusut balik ke Faktur Penjualan.
    *   Memeriksa Surat Jalan (*Bill of Lading*) dan Pesanan Pelanggan (*Customer Order*) untuk memastikan barang benar-benar dikirim dan disetujui.

2.  **Pengujian Kelengkapan Penjualan (Tracing - Alur Akuntansi):**
    *   Auditor mengambil sampel dokumen pengiriman (Surat Jalan) di gudang.
    *   Menelusuri ke Faktur Penjualan.
    *   Memastikan transaksi tersebut telah masuk ke Jurnal Penjualan dan Buku Besar Piutang Usaha.

---

## 5. Kesimpulan

Gambar tersebut secara ringkas menggambarkan filosofi kerja auditor: **"Auditor tidak menyusun angka, melainkan membuktikan kebenaran angka."** Oleh karena itu, siklus audit berjalan berlawanan arah dari siklus akuntansi guna memverifikasi apakah saldo akhir didukung oleh bukti transaksi yang valid, sah, dan terukur.