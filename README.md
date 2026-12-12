<div align="center">

# 📸 UltraCam

**Kamera web profesional dalam satu file HTML.**
LUT 3D asli tertanam · WebGL 2 preview real-time · Liquid Glass UI · Zero dependency.

![Single File](https://img.shields.io/badge/single--file-HTML-e34f26?style=flat-square&logo=html5&logoColor=white)
![WebGL 2](https://img.shields.io/badge/WebGL-2-990000?style=flat-square&logo=webgl&logoColor=white)
![No Build](https://img.shields.io/badge/build-none-10b981?style=flat-square)
![Offline](https://img.shields.io/badge/offline-ready-3b82f6?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-8b5cf6?style=flat-square)

</div>

---

## ✨ Tentang

**UltraCam** adalah aplikasi kamera berbasis web yang dibungkus dalam **satu file `index.html`** — tanpa framework, tanpa bundler, tanpa server, tanpa file eksternal. Semua berjalan di WebView/Web Browser modern dengan performa GPU penuh.

Cocok untuk konverter APK (WebView → Android), PWA, atau host statis apa pun. Buka file, izinkan kamera, langsung memotret.

> **Filosofi:** satu file, semua fitur. Tanpa tracker, tanpa telemetri, tanpa cloud. Foto dan video diproses **100% di perangkat**.

---

## 🚀 Fitur Unggulan

### 🎨 Render & Warna
- **LUT 3D asli tertanam permanen** — grid 33³, float32 Base64, verifikasi **CRC32** saat load. Tanpa file `.cube` eksternal, tanpa `fetch()`.
- **Preview LUT live via WebGL 2** — `sampler3D` + trilinear interpolation, akurat per piksel.
- **Jalur rekam GPU** — frame dirender sekali; tidak ada render LUT ganda saat recording (hemat CPU & baterai).
- **LUT dibakar ke JPEG** — hasil akhir sudah ber-LUT, bukan cuma preview.
- **Deteksi korupsi LUT** otomatis dengan fallback aman.

### 🎛️ Mode & Kontrol
- **6 mode**: `SINEMATIK · VIDEO · FOTO · POTRET · NIGHT · PRO`
- Pemilih **multi-lensa** + zoom digital & pinch.
- **Tap to focus**, **pinch to zoom** (bisa dimatikan).
- Rasio **3:4 · 4:3 · 1:1 · 16:9 · 9:16 · full**.
- **Timer** (off/3s/10s), **flash**, **grid**, **cermin kamera depan**.
- **Tombol volume sebagai rana** (jika WebView meneruskan keyevent).

### 🧊 Liquid Glass UI
- **5 tema**: Glassmorphism · Liquid Glass · Aurora · Gelap · Putih.
- Efek kaca berlapis (`backdrop-filter`) + kilau conic-gradient.
- **Animasi pause otomatis** saat recording atau mode ringan.
- **Skala UI** (85–115%) & **warna aksen** kustom.
- Semua animasi hanya menyentuh chrome UI — **tidak pernah menyentuh frame kamera**.

### 🖼️ Galeri & Penyimpanan
- Galeri **IndexedDB** built-in (foto + video).
- Simpan ke HP · Bagikan (Web Share API) · Hapus per item.
- **Auto-save** opsional.
- **Persistent storage** via `navigator.storage.persist()`.

### 🛠️ Utilitas Pro
- **Overlay bidik**: golden ratio · diagonal · center cross · safe area 90% · horizon level (sensor) · histogram + zebra exposure.
- **Monitor performa**: incoming FPS, LUT render, recorded frames.
- **Profil pemotretan** — simpan & panggil cepat seluruh kombinasi setting.
- **Backup / restore preferensi** via teks.
- **Laporan kemampuan perangkat** (WebView, WebGL 2, kamera, zoom, fokus, exposure).
- **Error log** lokal (40 entri terakhir).
- **Screen Wake Lock**, **haptic feedback**, **monitor penyimpanan**.

---

## 🧰 Stack Teknis

| Lapisan | Teknologi |
|---|---|
| UI | HTML + CSS murni (`@property`, `backdrop-filter`, custom properties) |
| Render LUT | **WebGL 2** (`sampler3D`, fragment shader) |
| Kamera | `MediaDevices.getUserMedia` |
| Rekaman | `MediaRecorder` + `canvas.captureStream` |
| Penyimpanan | **IndexedDB** |
| Sensor | `DeviceOrientationEvent` |
| Lainnya | Screen Wake Lock · Web Share · Haptics · WebAudio (shutter) |
| Build | **Tidak ada.** Satu file, langsung jalan. |

---

## 📦 Instalasi

### Opsi 1 — Buka langsung
```bash
git clone https://github.com/USERNAME/ultracam.git
cd ultracam
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

> ⚠️ Kamera **hanya berfungsi di `https://` atau `localhost`**. Untuk uji lokal:
> ```bash
> python3 -m http.server 8000
> # buka http://localhost:8000
> ```

### Opsi 2 — Konversi ke APK
Bungkus `index.html` dengan WebView (Android Studio / Capacitor / WebView→APK converter). Aktifkan:
- `setJavaScriptEnabled(true)`
- `setMediaPlaybackRequiresUserGesture(false)`
- Izin: `CAMERA`, `RECORD_AUDIO`, `WRITE_EXTERNAL_STORAGE`
- `onShowFileChooser` untuk dukungan simpan file.

### Opsi 3 — Host statis
Drop file ke **GitHub Pages / Netlify / Vercel / Cloudflare Pages** — selesai.

---

## 🎯 Cara Pakai Singkat

| Aksi | Hasil |
|---|---|
| **Tap preview** | Fokus kamera (jika didukung) |
| **Pinch dua jari** | Zoom in/out |
| **Geser pil lensa** | Ganti kamera |
| **Ikon ⚙ di menu 9 titik** | Buka Pengaturan lengkap |
| **Ikon filter di top bar** | Aktif / matikan LUT |
| **Tombol rana (tap)** | Foto · di mode video mulai rekam |
| **Tombol rana (tekan lama)** | Rana cepat / burst (opsional) |

---

## ⚙️ Pengaturan Inti

Semua tersimpan otomatis di `localStorage` dan bisa dicadangkan lewat **Diagnostik → Cadangan preferensi**.

- 🎨 **Style UI** — Morphism / Liquid / Aurora / Dark / White
- ⚡ **Mode ringan** & **animasi UI**
- 📷 **Kamera awal** · **zoom maks** · **zoom awal** · **rasio default** · **filter default**
- 🎥 **Kualitas video** (Hemat / Standar / Tinggi) · **batas durasi**
- 📸 **Kualitas JPEG** · **cap tanggal** · **suara rana** · **awalan nama file**
- 🧭 **Overlay** (golden / diag / safe / level / histogram)
- 🎛️ **Auto-hide kontrol** · **aksen warna** · **skala UI**
- 💾 **Persistent storage** · **peringatan ruang rendah**

---

## 🌐 Kompatibilitas

| Browser | Status |
|---|---|
| Chrome / Edge (desktop & Android) | ✅ Penuh |
| Safari (iOS 17+) | ✅ Penuh (WebGL 2 + LUT) |
| Samsung Internet | ✅ Penuh |
| Firefox (desktop) | ⚠️ LUT ok, `backdrop-filter` terbatas |
| WebView lama (Android < 8) | ❌ Tidak disarankan |

> **Cek otomatis:** Pengaturan → Diagnostik → **Buat laporan** untuk skor kompatibilitas perangkatmu.

---

## 🔒 Privasi

- ❌ Tanpa analytics, tracker, atau request jaringan.
- ✅ Kamera, LUT, dan file foto/video diproses **di perangkat**.
- ✅ File disimpan di **IndexedDB**, bukan server.
- ✅ Tidak ada izin lokasi, kontak, atau sensor di luar kebutuhan.

---

## 🗺️ Roadmap

- [ ] Multi-LUT (loader `.cube` drag & drop)
- [ ] Ekspor RAW / DNG (bila WebCodecs memungkinkan)
- [ ] Audio meter real-time
- [ ] Impor log profile
- [ ] Batch export galeri

---

## 🤝 Kontribusi

PR & issue sangat diterima!

```bash
git checkout -b feat/nama-fitur
git commit -m "feat: tambah fitur X"
git push origin feat/nama-fitur
```

Buka PR dengan deskripsi jelas. Fitur besar → diskusikan dulu lewat Issue.

---

## 📄 Lisensi

**MIT License** — bebas dipakai, dimodifikasi, didistribusikan, termasuk komersial.

```
Copyright (c) 2025 UltraCam Contributors
```

---

<div align="center">

**Dibuat dengan ☕, bukan dengan framework.**

⭐ Bintang repo ini jika membantu.

</div>
