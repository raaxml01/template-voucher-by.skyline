<div align="center">

# <img src="https://img.shields.io/badge/MikroTik-User%20Manager-blue?style=for-the-badge&logo=mikrotik&logoColor=white" alt="MikroTik"> <img src="https://img.shields.io/badge/Version-6-orange?style=for-the-badge" alt="v6"> <img src="https://img.shields.io/badge/Status-Stable-green?style=for-the-badge" alt="Stable">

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

Hanya **4 file** yang dibutuhkan untuk Merakit Template:

```
template-voucher/
│
├── 📄 Header.html   ← Head, jQuery, QR script, CSS, pembuka <body>
├── 📄 Row.html      ← 1 kartu voucher (placeholder MikroTik)
├── 📄 Break.html    ← Garis potong + page break
├── 📄 footer.html   ← Penutup </body></html>
└── 📄 preview.html  ← Hasil rakit final (data dummy, untuk pratinjau)
```

> `preview.html` hanya untuk **pratinjau di browser** — tidak di-upload ke MikroTik.

---

## 🚀 Cara Pakai

### Langkah 1 — Persiapan Template

Gabungkan **4 file snippet** secara berurutan menjadi **1 file HTML**:

```
┌──────────────────┐
│   Header.html    │  ← Bagian awal (sekali)
├──────────────────┤
│    Row.html      │  ┐
│   Break.html     │  ├─ Diulang N kali (N = jumlah voucher)
├──────────────────┤  │
│    Row.html      │  │
│   Break.html     │  ┘
├──────────────────┤
│   footer.html    │  ← Bagian akhir (sekali)
└──────────────────┘
```

**Cara menggabungkan (manual):**

1. Buka **Notepad** / text editor
2. Copy isi `Header.html` → paste ke file baru
3. Copy isi `Row.html` → paste **setelah** Header
4. Copy isi `Break.html` → paste **setelah** Row
5. Ulangi step 3-4 untuk setiap voucher tambahan
6. Copy isi `footer.html` → paste **paling akhir**
7. Simpan sebagai **`voucher.html`**

### Langkah 2 — Upload ke MikroTik

1. Login ke **MikroTik RouterOS** via Winbox / WebFig
2. Buka **User Manager** → menu **Settings** → tab **Voucher**
3. **Paste** isi `voucher.html` ke kolom **Voucher Template**
4. Klik **Simpan**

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

> **Jangan hapus atau ubah placeholder** — MikroTik akan menggantinya otomatis.

---

## 🎨 Kustomisasi (Panduan Lengkap)

### 1. Ganti Nama Brand

**File yang perlu diedit:** `Row.html` (baris 7) & `Header.html` (baris 4 untuk title)

**Di `Row.html`, cari:**

```html
SKY<span style="color:#52b9ff;">LINE</span>
```

**Ganti dengan nama brand Anda, contoh:**

```html
WARUNG<span style="color:#52b9ff;">NET</span>
```

> Ganti `WARUNG` dan `NET` sesuai keinginan. Bagian `<span>` = warna aksen (biru muda).

---

### 2. Ganti Label "Hotspot WiFi"

**File:** `Row.html` (baris 10)

**Cari:**

```html
Hotspot WiFi
```

**Ganti dengan label lain, contoh:**

```html
Internet Cepat
```

---

### 3. Ganti URL Login Hotspot

**File:** `Row.html` (baris 41) & `Row.html` (baris 30 untuk QR `data-url`)

**Cari (footer kartu):**

```html
Login di <b style="color:#ffffff;">http://hotspot.skyline.net</b>
```

**Ganti URL hotspot Anda:**

```html
Login di <b style="color:#ffffff;">http://hotspot.namawarung.com</b>
```

---

### 4. Ganti Nama SSID WiFi

**File:** `Row.html` (baris 41)

**Cari:**

```html
SSID <b style="color:#ffffff;">SKYLINE-WIFI</b>
```

**Ganti dengan nama SSID Anda:**

```html
SSID <b style="color:#ffffff;">WARUNG-NET</b>
```

---

### 5. Ganti URL Base QR Code

**File:** `Row.html` (baris 30, atribut `data-url`)

**Cari:**

```html
data-url="http://sky.com"
```

**Ganti dengan domain hotspot Anda:**

```html
data-url="http://hotspot.namawarung.com"
```

> Ini adalah URL yang QR code gunakan untuk auto-login. Harus sesuai dengan IP/domain hotspot MikroTik.

---

### 6. Ganti URL Redirect Setelah Login

**File:** `Row.html` (baris 30, atribut `data-dst`)

**Cari:**

```html
data-dst="http://www.msftconnecttest.com/redirect"
```

**Ganti dengan halaman tujuan setelah login:**

```html
data-dst="http://www.google.com"
```

---

### 7. Ganti Skema Warna

**File:** `Row.html` (semua bagian)

| Elemen | Cari | Ganti Dengan |
|:-------|:-----|:-------------|
| Warna utama (biru tua) | `#0f3c5c` | Warna brand Anda |
| Aksen biru muda | `#52b9ff` | Warna aksen Anda |
| Harga (merah) | `#e23b2e` | Warna harga Anda |
| Password text (merah) | `#c2452f` | Warna password Anda |
| Background halaman | `#f5f6f7` (di Header.html) | Warna latar Anda |

**Contoh — ganti ke tema hijau:**

```
#0f3c5c → #1a6b3c   (hijau tua)
#52b9ff → #7cd9a0   (hijau muda)
#e23b2e → #e8a92e   (kuning untuk harga)
```

---

### 8. Ganti Title Dokumen

**File:** `Header.html` (baris 4)

**Cari:**

```html
<title>Voucher - SKYLINE</title>
```

**Ganti:**

```html
<title>Voucher - WARUNG NET</title>
```

---

## 🖨️ Aturan Cetak

| Aturan | Keterangan |
|:-------|:-----------|
| **Kertas** | A4 dengan margin `8mm 6mm` |
| **`.noprint`** | Disembunyikan saat print (garis potong tidak ikut cetak) |
| **`.pagebreak`** | Page break otomatis antar voucher |
| **`.vcard`** | Margin hanya berlaku di screen (print rapat tanpa jarak) |
| **Print Color** | Warna background cetak diaktifkan otomatis (`print-color-adjust: exact`) |

---

## 📱 Cara Kerja QR Auto-Login

QR code berisi URL login MikroTik otomatis:

```
http://<hotspot>/login
  ?dst=<url_redirect>
  &username=<username>
  &password=<password>
```

**Alur kerja:**

```
1. User scan QR dari HP
         │
         ▼
2. HP buka URL login MikroTik
         │
         ▼
3. MikroTik proses login otomatis
   (username + password dari QR)
         │
         ▼
4. User langsung terkoneksi internet
   (redirect ke halaman tujuan)
```

> HP harus sudah **terhubung ke WiFi hotspot** sebelum scan QR.

---

## ⚙️ Kebutuhan Sistem

| Komponen | Keterangan |
|:---------|:-----------|
| **RouterOS** | MikroTik dengan User Manager aktif |
| **Browser** | Chrome / Firefox / Edge (untuk pratinjau `preview.html`) |
| **CDN** | jQuery 3.2.1 + plugin QR (otomatis di-load dari CDN) |
| **Kertas** | A4 (untuk cetak voucher) |

---

## 📄 Lisensi

Free to use. Sesuaikan dengan kebutuhan jaringan Anda.

---

<div align="center">

**Made with ❤️ for MikroTik Community**

`v6` · Template Voucher WiFi Hotspot

</div>
