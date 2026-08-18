<div align="center">

# <img src="https://img.shields.io/badge/MikroTik-User%20Manager-blue?style=for-the-badge&logo=mikrotik&logoColor=white" alt="MikroTik"> <img src="https://img.shields.io/badge/Status-Stable-green?style=for-the-badge" alt="Status">

### 🎫 Template Voucher WiFi Hotspot

**Template cetak voucher modern untuk MikroTik User Manager**

_Dilengkapi QR Code Auto-Login & Konversi Masa Berlaku Otomatis_

<br>

<a href="https://github.com/raaxml01/template-voucher-by.skyline/archive/refs/heads/main.zip">
  <img src="https://img.shields.io/badge/⬇️-DOWNLOAD%20ZIP-2ea44f?style=for-the-badge&logo=github&logoColor=white" alt="Download ZIP">
</a>
<a href="https://github.com/raaxml01/template-voucher-by.skyline">
  <img src="https://img.shields.io/badge/📂-LIHAT%20DI%20GITHUB-24292e?style=for-the-badge&logo=github&logoColor=white" alt="View on GitHub">
</a>

<br>

[![Preview](https://img.shields.io/badge/📱-Buka%20Preview-orange?style=flat-square)](#-preview)
[![License](https://img.shields.io/badge/License-Free-blue?style=flat-square)](#-lisensi)
[![Platform](https://img.shields.io/badge/Platform-MikroTik%20RouterOS-lightgrey?style=flat-square)](#-kebutuhan-sistem)

</div>

---

## 📱 Preview

Buka **`preview.html`** di browser untuk melihat contoh tampilan voucher dengan data dummy.

```
┌─────────────────────────────┐
│  ████████ SKY · LINE  ████  │  ← Brand bar gradasi biru
│  USERNAME  │  PASSWORD       │
│  user001   │  abcd1234       │  ← Chip credential
│  ─────────────────────────  │
│  Paket 24 Jam    ┌──────┐  │
│  Masa: 24 Jam    │  QR  │  │  ← QR auto-login
│  Rp 10.000       └──────┘  │
│  Login: hotspot │ SSID: .. │  ← Footer info
└─────────────────────────────┘
```

---

## ✨ Fitur

| Fitur | Keterangan |
|:------|:-----------|
| 🎨 Desain Modern | Gradasi warna biru tua dengan aksen badge pill |
| 📱 QR Auto-Login | Scan → langsung login hotspot tanpa browser |
| ⏱️ Masa Berlaku Otomatis | `24h` → "24 Jam", `1d` → "1 Hari", `1m` → "1 Bulan" |
| 🖨️ Siap Cetak A4 | Format kertas A4 dengan garis potong |
| 📐 Kompak | 286px × 174px per kartu — pas untuk cetak |
| ⚡ Tanpa Framework | Murni HTML + CSS inline, tidak perlu build tool |

---

## 📂 Struktur File

```
template-voucher/
│
├── 📄 Header.html      ← Head, script jQuery + QR, style CSS, <body> pembuka
├── 📄 Row.html         ← 1 kartu voucher (placeholder MikroTik)
├── 📄 Break.html       ← Garis potong + page break
├── 📄 footer.html      ← Penutup </body></html>
├── 📄 preview.html     ← Hasil rakit final (data dummy)
└── 📄 README.md        ← Dokumentasi ini
```

---

## 🚀 Cara Pakai

### Langkah 1 — Persiapan Template

Gabungkan file snippet secara berurutan:

```
┌──────────────────┐
│   Header.html    │  ← Bagian awal (sekali)
├──────────────────┤
│    Row.html      │  ┐
│   Break.html     │  ├─ Diulang N kali
├──────────────────┤  │
│    Row.html      │  │
│   Break.html     │  ┘
├──────────────────┤
│   footer.html    │  ← Bagian akhir (sekali)
└──────────────────┘
```

> **N** = jumlah voucher yang ingin dicetak

### Langkah 2 — Upload ke MikroTik

1. Login ke **MikroTik RouterOS** via Winbox / WebFig
2. Buka **User Manager** → **Settings** → tab **Voucher**
3. **Paste** isi template yang sudah digabung ke kolom **Voucher Template**
4. **Simpan**

### Langkah 3 — Cetak Voucher

1. Di User Manager, pilih **user / batch** yang ingin dicetak
2. Klik **Print Voucher** atau **Generate**
3. Hasil cetak format **A4** siap dipotong mengikuti garis potong ✂️

---

## 📋 Placeholder MikroTik

User Manager otomatis mengganti placeholder ini saat mencetak:

| Placeholder | Fungsi | Contoh Nilai |
|:------------|:-------|:-------------|
| `%u_username%` | Username voucher | `user001` |
| `%u_password%` | Password voucher | `abcd1234` |
| `%u_actualProfileName%` | Nama paket | `Paket 24 Jam` |
| `%u_limitUptime%` | Masa berlaku (mentah) | `24h`, `1d`, `30d` |
| `%u_moneyPaid%` | Harga | `Rp 10.000` |

---

## 🎨 Kustomisasi

### Ganti Brand & WiFi Info

Buka semua file HTML, cari dan ganti:

| Cari | Ganti Dengan |
|:-----|:-------------|
| `SKY` / `LINE` | Nama brand Anda |
| `http://hotspot.skyline.net` | URL login hotspot Anda |
| `SKYLINE-WIFI` | Nama SSID WiFi Anda |
| `http://sky.com` | URL base hotspot (`data-url`) |
| `http://www.msftconnecttest.com/redirect` | URL redirect setelah login |

### Ganti Skema Warna

| Elemen | Warna Default | Kode |
|:-------|:-------------|:-----|
| 🔵 Warna utama (biru tua) | Brand bar, username, footer | `#0f3c5c` |
| 🔵 Aksen biru muda | Badge, strip aksen | `#52b9ff` |
| 🔴 Harga | Teks harga | `#e23b2e` |
| 🔴 Password | Teks password | `#c2452f` |

### QR Code Auto-Login

QR berisi URL login MikroTik otomatis:

```
http://<hotspot>/login
  ?dst=<url_redirect>
  &username=<username>
  &password=<password>
```

> Ketika dipindai HP yang sudah terhubung ke WiFi, user langsung **login otomatis** tanpa perlu buka browser manual.

---

## 🖨️ Aturan Cetak

- **Kertas**: A4 dengan margin `8mm 6mm`
- **`.noprint`**: Disembunyikan saat print (garis potong tidak ikut cetak)
- **`.pagebreak`**: Page break antar voucher
- **`.vcard`**: Margin hanya berlaku di screen (print rapat tanpa jarak)

---

## ⚙️ Kebutuhan Sistem

| Komponen | Keterangan |
|:---------|:-----------|
| **RouterOS** | MikroTik dengan User Manager aktif |
| **Browser** | Chrome / Firefox / Edge (untuk pratinjau) |
| **CDN** | jQuery 3.2.1 + plugin QR (otomatis di-load) |

---

## 📄 Lisensi

Free to use. Sesuaikan dengan kebutuhan jaringan Anda.

---

<div align="center">

**Made with ❤️ for MikroTik Community**

</div>
