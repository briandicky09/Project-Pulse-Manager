<div align="center">

<h3>Pulse Manager — Aplikasi Manajemen Inventaris &amp; Pemasok F&amp;B</h3>

[![HTML5](https://img.shields.io/badge/HTML5-App-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-CDN-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Storage](https://img.shields.io/badge/Persistence-localStorage-0F766E?style=for-the-badge)](https://developer.mozilla.org/docs/Web/API/Window/localStorage)

<p>
  <a href="#fitur-utama">Fitur Utama</a> •
  <a href="#alur-operasional">Alur Operasional</a> •
  <a href="#tech-stack--struktur">Tech Stack</a> •
  <a href="#cara-menjalankan">Cara Menjalankan</a>
</p>

</div>

---

## Tentang Pulse Manager

**Pulse Manager** adalah aplikasi manajemen inventaris operasional untuk restoran dan usaha F&amp;B—mencakup pemantauan stok bahan baku, manajemen pemasok, pencatatan stok masuk, penggunaan harian, serta pencatatan limbah (*waste*).  
Seluruh state berjalan mandiri di sisi klien melalui `localStorage` (`pulse-manager:v1`) dan `sessionStorage` tanpa membutuhkan backend server.

---

## Fitur Utama

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Dashboard, Gudang &amp; Pergerakan Stok</h3>
      <ul>
        <li><b>Dashboard Kesehatan Stok</b>: Skor kesehatan inventaris, tren biaya pokok mingguan (HPP), aksi cepat, serta daftar peringatan prioritas.</li>
        <li><b>Gudang (Inventory)</b>: Tabel stok yang dapat dicari, difilter, diurutkan (nama, jumlah, status), diedit, dan dihapus dengan dialog konfirmasi aman.</li>
        <li><b>Input Stok, Penggunaan &amp; Waste</b>: Tambah stok dari pemasok beserta tanggal kedaluwarsa (auto-merge stok), catat pemakaian harian, dan log bahan terbuang (<i>waste</i>) dengan riwayat lengkap ber-timestamp.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>Pemasok, Notifikasi &amp; Demo Offline</h3>
      <ul>
        <li><b>Direktori Pemasok</b>: Filter kategori, statistik performa pemasok, tambah/hapus pemasok, detail kontak &amp; riwayat transaksi, serta ekspor <b>CSV</b>.</li>
        <li><b>Pusat Notifikasi &amp; Validasi Form</b>: Lencana notifikasi belum dibaca otomatis dari kejadian stok, validasi input ketat, dan <i>empty states</i> informatif.</li>
        <li><b>Persistensi &amp; Reset Data Demo</b>: Data tersimpan otomatis di <code>localStorage</code> serta tersedia fitur satu klik <i>Menu → Reset Data Demo</i>.</li>
      </ul>
    </td>
  </tr>
</table>

---

## Alur Operasional

```mermaid
flowchart LR
    A["Login Demo\nsessionStorage"] --> B["Dashboard Stok &amp; HPP\nAlert Prioritas"]
    B --> C["Input Stok Masuk\nMerge Otomatis + Kedaluwarsa"]
    B --> D["Catat Penggunaan / Waste\nUpdate Real-time"]
    B --> E["Manajemen Pemasok\nRiwayat &amp; Ekspor CSV"]
    C --> F["localStorage Persist\npulse-manager:v1"]
    D --> F
```

---

## Tech Stack &amp; Struktur

| Lapisan | Teknologi |
| :--- | :--- |
| **Antarmuka &amp; Styling** | HTML5 • Tailwind CSS (CDN custom theme) • Custom CSS (`styles.css`) • Material Symbols |
| **Logika &amp; State** | Vanilla JavaScript (`app.js`) |
| **Penyimpanan Klien** | `localStorage` (`pulse-manager:v1`) &amp; `sessionStorage` (sesi demo) |

<details>
<summary><b>Struktur Berkas Proyek</b></summary>

```text
pulsemanager/
├── index.html                   # Seluruh view: login, dashboard, gudang, pemasok, form & modal
├── app.js                       # State management, rendering, validasi & persistensi lokal
├── styles.css                   # Custom styling tambahan
├── assets/                      # Gambar produk bahan baku lokal
└── LICENSE                      # MIT License
```

</details>

---

## Cara Menjalankan

```powershell
git clone https://github.com/briandicky09/pulsemanager.git
cd pulsemanager
npx serve .
# atau buka index.html langsung di browser (disarankan lewat static server agar path aset rapi)
```
> **Akun Demo:** Autentikasi bersifat simulasi *frontend-only* — masukkan **email/username dan kata sandi apa saja yang tidak kosong** untuk masuk ke dashboard.

<div align="center">
  <br />
  <sub>Built with HTML5, Tailwind CSS &amp; Vanilla JavaScript — Pulse Manager F&amp;B Inventory</sub>
</div>
