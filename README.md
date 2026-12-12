# SparkPOS (v2.6.7)

**SparkPOS** adalah aplikasi kasir (*Point of Sale*) & manajemen servis perangkat keras (*offline-first*) yang cepat, ringan, dan modern untuk kebutuhan retail maupun toko komputer/servis.

> [!IMPORTANT]
> **Rilis Resmi:** Versi aktif dan resmi SparkPOS adalah **Rust + Tauri (`sparkpos-app/`)**.
> Versi **.NET** sebelumnya telah **dihentikan (discontinued)** dan diarsipkan di [`archive/dotnet-legacy/`](archive/dotnet-legacy/).

---

## Fitur Utama

- **POS Terminal** — Transaksi cepat, *hold cart*, diskon, multi-metode pembayaran (Tunai, Transfer, QRIS), serta kalkulasi kembalian otomatis.
- **Manajemen Servis & Perbaikan** — Pencatatan order servis, status pengerjaan, opsi pembayaran servis (Tunai / Transfer Bank), serta integrasi pesan **WhatsApp** (konfirmasi servis, tanda terima, siap ambil, dan ulasan Google Maps).
- **Manajemen Stok & Supplier** — Kelola produk, riwayat stok, *stock opname*, dan data supplier.
- **Laporan & Keuangan** — Riwayat transaksi, arus kas (*cash flow*), modal harian (*daily opening cash*), serta ekspor **Excel (`.xlsx`)** dan buku besar (*ledger*).
- **Cetak Struk & Dokumen** — Dukungan printer thermal ESC/POS & cetak standar melalui backend Rust (`printing.rs`).
- **Tema & UX** — Mendukung mode **Light / Dark / System**, *keyboard shortcuts*, dan penyimpanan lokal *offline-first* menggunakan **Dexie (IndexedDB)**.

---

## Struktur Direktori

```text
SparkPOS/
├── .github/workflows/       # CI & Release automation (GitHub Actions)
├── sparkpos-app/            # Aplikasi resmi SparkPOS (Rust + Tauri + React)
│   ├── src/                 # Frontend React + TypeScript + Tailwind CSS v4
│   ├── src-tauri/           # Backend Rust + Tauri v2 (printing, native APIs)
│   ├── package.json         # Dependencies & scripts
│   └── README.md            # Dokumentasi teknis sparkpos-app
├── archive/
│   └── dotnet-legacy/       # Arsip versi .NET lama (tidak dilanjutkan)
└── README.md                # Dokumentasi utama repository
```

---

## Tech Stack (Rilis Resmi)

- **Desktop Runtime:** Rust + Tauri v2 (`@tauri-apps/api`, `@tauri-apps/cli`)
- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS v4, Lucide Icons
- **Database Lokal:** Dexie (IndexedDB)
- **Ekspor:** `@e965/xlsx` & `xlsx-js-style`

---

## Cara Menjalankan (Development & Build)

### Prasyarat
- **Node.js** (v18+ atau v20+) & **npm**
- **Rust & Cargo** (`rustup`)
- Dependensi sistem Tauri sesuai OS (Linux: `webkit2gtk`, `libappindicator`, dll.; Windows: WebView2 & MSVC Build Tools)

### Langkah-langkah

```bash
cd sparkpos-app
npm install

# Jalankan mode development (Vite + Tauri)
npm run tauri:dev

# Build installer / binary rilis produksi
npm run tauri:build
```

Untuk dokumentasi lebih rinci mengenai modul internal aplikasi, lihat [`sparkpos-app/README.md`](sparkpos-app/README.md).
