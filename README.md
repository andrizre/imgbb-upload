# imgup — Minimalist IMGBB Image Uploader

Sebuah website pengunggah gambar minimalis dan profesional ke layanan **IMGBB** melalui API publik, dirancang dengan estetika bersih terinspirasi dari galeri karya seni fotografi (Unsplash, 500px).

Dibuat oleh [**andrizre**](https://github.com/andrizre).

---

## ✨ Fitur Utama

- 🗜️ **Kompresi Gambar Otomatis & Kustom (Client-Side Canvas)**:
  - Opsi kompres ukuran MB/KB langsung di browser sebelum diunggah ke server.
  - **Preset Cepat**:
    - *Recommended* (75% Quality, Maks 1920px Full HD)
    - *High Quality* (85% Quality, Maks 2560px 2K)
    - *Small File* (50% Quality, Maks 1280px HD)
    - *Extreme Small* (30% Quality, Maks 800px)
  - **Kustomisasi Penuh**: Pengatur slider kualitas (10%–100%) dan pembatas dimensi resolusi maksimal.
  - **Konversi Format**: Auto / JPEG / WEBP (rasio kompresi terbaik).
  - **Live Size Estimator**: Menampilkan estimasi ukuran sebelum dan sesudah kompresi beserta persentase penghematan (misal: `4.2 MB → 450 KB (-89%)`).
- 📁 **Upload File Lokal** — Dukungan *Drag & Drop*, file picker, hingga 32 MB (PNG, JPG, GIF, WEBP, SVG, BMP).
- 🔗 **Upload dari URL** — Cukup tempel tautan gambar publik untuk diunggah langsung ke IMGBB.
- 📋 **Paste Clipboard (`Ctrl+V`)** — Langsung tempel tangkapan layar (screenshot) dari clipboard tanpa perlu menyimpan file terlebih dahulu.
- 🔗 **Format Tautan Lengkap**:
  - Direct Link URL
  - HTML Embed (`<img>`)
  - Markdown Embed (`![]()`)
  - BBCode (`[img][/img]`)
- 🌙 **Mode Gelap Default & Theme Switcher** — Dark mode sebagai bawaan, dilengkapi toggle ke Light mode (preferensi tersimpan di `localStorage`).
- 📚 **Riwayat Unggahan Interaktif**:
  - Tersimpan lokal di peramban (`localStorage`) hingga 30 item.
  - Klik thumbnail riwayat untuk membuka modal detail, salin link, atau hapus per item.
  - *Auto-cleanup*: Gambar yang tautannya rusak/dihapus server otomatis dibersihkan dari penyimpanan lokal.
- 📱 **Desain Responsif Penuh** — Tampilan optimal di perangkat Mobile (<480px), Tablet (481–768px), maupun Desktop (>768px).
- ⚡ **Zero Dependency & Single File** — Berjalan mandiri dalam satu file `index.html` murni (Vanilla HTML, CSS, JavaScript) tanpa butuh Node.js, framework, atau build tool.

---

## 🔌 API yang Digunakan

Website ini terintegrasi dengan endpoint API alat unggah IMGBB:

```
https://api.saipulanuar.eu.org/api/tools/upload
```

### Metode Request:
1. **POST (Multipart Form)**
   - Header: `Content-Type: multipart/form-data`
   - Body field: `image` (File binary / Compressed Blob)
2. **GET (URL Parameter)**
   - Endpoint: `https://api.saipulanuar.eu.org/api/tools/upload?url=<IMAGE_URL>`
   - Mendukung URL gambar publik maupun Base64 Data URI sebagai fallback.

### Format Respons Sukses:
```json
{
  "status": true,
  "creator": "King Of Bear",
  "result": {
    "url": "https://i.ibb.co.com/BHFFW6Pk/image.jpg",
    "kode_url": "BHFFW6Pk/image.jpg",
    "type": "image/jpeg",
    "filename": "image.jpeg"
  }
}
```

---

## 🚀 Cara Menjalankan

Karena dibuat murni dengan **Vanilla Web Standards**, Anda tidak memerlukan instalasi tambahan:

### Opsi 1: Langsung Buka di Browser
Cukup klik ganda file `index.html` atau buka melalui peramban:
```bash
# Di Windows PowerShell
Start-Process index.html
```

### Opsi 2: Menggunakan Local Web Server (Opsional)
Jika ingin menggunakan local server (misal dengan Python, Bun, atau Node.js):
```bash
# Menggunakan Python
python -m http.server 8080

# Menggunakan Node (npx serve)
npx serve .

# Menggunakan Bun
bun x serve
```
Kemudian buka `http://localhost:8080` di browser.

### Opsi 3: Deploy ke Layanan Hosting Statis Gratis
Website ini siap di-deploy secara instan ke:
- **GitHub Pages** (Upload repositori ke GitHub -> Aktifkan GitHub Pages dari branch `main`)
- **Vercel** (`vercel deploy`)
- **Netlify** (Drag & drop folder proyek)
- **Cloudflare Pages**

---

## 📂 Struktur File

```text
imgbb-upload/
├── index.html   # Seluruh UI, Styling, Engine Kompresi, dan Logika Aplikasi (Single File)
└── README.md    # Dokumentasi proyek
```

---

## 🛠️ Arsitektur Logika Kode

```
┌────────────────────────────────────────────────────────────────────────┐
│                               App (Core)                               │
│  ├─ switchMode()        ├─ handleSelectedFile()                        │
│  ├─ uploadFile() (Compress Engine ➔ POST Multipart ➔ Base64 Fallback) │
│  ├─ uploadUrl()         ├─ showResult() / reset()                      │
│  └─ openModal() / deleteModalItem()                                    │
└──────────────┬──────────────────────────────┬──────────────────────────┘
               │                              │
┌──────────────▼──────────────┐┌──────────────▼──────────────────────────┐
│     ThemeManager (Tema)     ││          ImageCompressor (Engine)       │
│  ├─ init() / toggle()       ││  ├─ process(file, options) (Canvas API) │
│  └─ Storage('theme')        ││  ├─ Scale dimensions & Quality Slider   │
└──────────────┬──────────────┘│  └─ Live Size Estimation Pill           │
               │               └──────────────┬──────────────────────────┘
┌──────────────▼──────────────────────────────▼──────────────────────────┐
│                         HistoryStore (Riwayat)                         │
│  ├─ getAll() / add()  ├─ remove() / clear()                            │
│  ├─ handleBroken() (Auto-cleanup dead links) ├─ render()               │
└──────────────────────────────┬─────────────────────────────────────────┘
                               │
┌──────────────────────────────▼─────────────────────────────────────────┐
│                   Storage Layer (Safe Storage Wrapper)                 │
│  ├─ get(key, fallback) — try/catch & JSON parse validasi                │
│  ├─ set(key, val)      — anti-quota error & serialize                   │
│  └─ remove(key)        — pembersihan kunci aman                        │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 👤 Pembuat & Kredit

- **Author**: [andrizre](https://github.com/andrizre)
- **Image Hosting Provider**: [ImgBB](https://imgbb.com)
- **API Provider**: [SaipulAnuar API](https://api.saipulanuar.eu.org)

---

## 📄 Lisensi

Proyek ini dirilis di bawah lisensi [MIT License](https://opensource.org/licenses/MIT). Silakan gunakan dan kembangkan secara bebas.
