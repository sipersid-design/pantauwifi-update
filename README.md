# Pantau WiFi

Aplikasi Android untuk memantau dan mengelola router WiFi rumah secara langsung dari perangkat yang terhubung ke jaringan lokal. Mendukung router **Huawei**, **ZTE**, dan **FiberHome** dengan deteksi merek otomatis serta opsi pemilihan manual.

| | |
|---|---|
| Platform | Android 7.0+ (minSdk 24) |
| Versi | 1.1.5 (versionCode 54) |
| Paket | `id.pantauwifi.app` |
| Mode koneksi | Lokal / Remote / Otomatis |
| Distribusi | APK bertanda tangan rilis (`PantauWiFi-1.1.5-release.apk`) |

## Ringkasan

Pantau WiFi berkomunikasi langsung dengan panel administrasi router untuk menyajikan status koneksi, perangkat terhubung, metrik jaringan, dan kendali dasar tanpa perantara server pusat. Data yang tidak disediakan router tidak diisi dengan perkiraan; setiap tampilan berasal dari respons perangkat yang benar-benar terbaca.

## Fitur utama

- **Monitoring koneksi:** status router, endpoint aktif (Lokal/Remote), IP WAN, uptime, dan total lalu lintas bila tersedia.
- **Diagnostik jaringan:** ping (latensi, jitter, kehilangan paket), speedtest on-demand, resolver DNS, dan pemeriksaan akses remote.
- **Manajemen perangkat:** daftar klien WiFi/LAN beserta sinyal, identifikasi perangkat baru, dan filter/penjadwalan blokir per MAC.
- **Kendali router:** pengaturan SSID & sandi WiFi per band (2.4 GHz / 5 GHz) dan restart router.
- **Optik & suhu:** pembacaan daya RX/TX dan suhu transceiver pada firmware yang menyediakannya.
- **Riwayat & notifikasi:** riwayat pemeriksaan, grafik sederhana, dan peringatan saat router tidak merespons beberapa kali berturut-turut.
- **Laporan diagnostik:** paket ZIP otomatis berisi ringkasan, log, snapshot halaman router, dan cuplikan respons mentah yang disamarkan untuk mempercepat investigasi dukungan firmware.

## Dukungan router

| Merek / Keluarga | Status | Catatan |
|---|---|---|
| Huawei HG8145V5 (IndiHome) | Teruji langsung | Login, perangkat, WiFi, filter MAC, reboot |
| Huawei HG8245H & keluarga | Best-effort | Protokol web UI serupa; tampilan halaman dapat berbeda |
| ZTE F672Y / F680 | Teruji & didukung | Login Lua/modern, perangkat, WiFi, filter MAC, reboot |
| ZTE F609 / F660 / F670L | Best-effort | Bergantung firmware ISP; fitur tak tersedia dinonaktifkan |
| FiberHome HG6145D2 & keluarga | Didukung | Perangkat, WiFi, optik, dan pembacaan suhu |

Deteksi merek dilakukan dari halaman login dan dapat diubah manual melalui **Pengaturan → Merek Router**. Fitur yang tidak tersedia pada firmware tertentu ditandai sebagai tidak didukung, bukan ditampilkan sebagai data palsu.

## Koneksi lokal dan remote

- **Lokal:** beroperasi saat HP terhubung ke WiFi router; tidak memerlukan konfigurasi tambahan.
- **Otomatis:** mencoba alamat lokal terlebih dahulu, lalu beralih ke alamat remote bila lokal gagal.
- **Remote:** memerlukan akses admin WAN yang diaktifkan pada router, alamat publik/DDNS, dan izin masuk dari ISP. Pada jaringan dengan CGNAT atau pembatasan WAN Access oleh ISP, pemantauan dari luar rumah tidak dapat diaktifkan hanya dari sisi aplikasi.

Status kegagalan koneksi dilaporkan apa adanya: respons HTTP 200 atau indikator keberhasilan dari router tidak dijadikan satu-satunya bukti bahwa perubahan konfigurasi benar-benar diterapkan.

## Privasi dan keamanan

- Kredensial admin router tersimpan lokal di perangkat dan tidak pernah dikirim ke server pihak ketiga.
- Aplikasi tidak meminta atau menyimpan password router, token, cookie, header otorisasi, username PPPoE, maupun SSID untuk keperluan pelaporan.
- Setiap paket laporan ZIP disaring otomatis: nilai sensitif (password, token, cookie, header `Authorization`/`Cookie`/`Set-Cookie`, field tersembunyi, nilai XML sensitif) diganti dengan `REDACTED`.
- Laporan menyertakan metadata versi aplikasi (`versionName`/`versionCode`), merek/model perangkat, versi Android SDK, dan tipe router terdeteksi agar masalah firmware dapat dilacak secara akurat.
- Tidak ada telemetri latar belakang maupun server pengumpul laporan; berbagi laporan sepenuhnya berdasarkan aksi pengguna.

## Rilis dan pembaruan

Rilis terbaru: **Pantau WiFi 1.1.5 (versionCode 54)** — [unduh APK](https://github.com/sipersid-design/pantauwifi-update/releases/download/v1.1.5-code54/PantauWiFi-1.1.5-release.apk).

Catatan rilis 1.1.5 (code54):

- Penyatuan pengguna pada satu kode versi 54 (mencakup perbaikan code52 dan code53).
- Pembacaan suhu optik pada FiberHome HG6145D2 dan pemulihan pembacaan optik pada ZTE F672Y.
- Kartu Speedtest hanya muncul saat tombol Speedtest ditekan, tidak lagi tampil otomatis saat beranda disegarkan.
- Audit paket laporan ZIP: metadata perangkat/aplikasi lengkap dan cuplikan respons router mentah yang disamarkan.
- Penguatan penyaringan header `Set-Cookie`, `Cookie`, dan `Authorization` pada diagnostik.

Kanal pembaruan dalam aplikasi membaca [`update.json`](https://raw.githubusercontent.com/sipersid-design/pantauwifi-update/main/update.json) dari repo `pantauwifi-update`. Riwayat perubahan lengkap ada di [`CHANGELOG.md`](CHANGELOG.md).

## Pengembangan

Build rilis memakai JDK 17, Android SDK platform 36, dan Gradle 8.13, dengan R8 minify/shrink dan penandatanganan rilis. Pemeriksaan lokal dijalankan berurutan:

```powershell
powershell -ExecutionPolicy Bypass -File .\verify-local.ps1 -Quick
powershell -ExecutionPolicy Bypass -File .\verify-local.ps1
```

Verifikasi mencakup kompilasi, unit test, `assembleRelease`, dan `lintVitalRelease`. Kunci penandatanganan dan berkas konfigurasi pribadi tidak disertakan dalam repositori.

## Lisensi dan kredit

Logika komunikasi router mengadaptasi proyek sumber terbuka berikut:

- [mtgofa/onu-app](https://github.com/mtgofa/onu-app) — Copyright (c) 2026 mtgofa (MIT)
- [onlypfachi/hg-router-script](https://github.com/onlypfachi/hg-router-script) — Copyright (c) 2026 Tadiwa Pfachi (MIT)
- [zte-f680-mcp](https://pypi.org/project/zte-f680-mcp) — Copyright (c) 2026 Alberto Diaz (login dan parser halaman ZTE)

Lihat `NOTICE` untuk teks lisensi lengkap.

## Kanal pembaruan

Repositori ini adalah kanal rilis publik untuk Pantau WiFi:

- `update.json` — metadata versi terbaru yang dibaca aplikasi untuk menawarkan pembaruan.
- **Releases** — berkas APK rilis bertanda tangan (`PantauWiFi-1.1.5-release.apk`).

Repositori ini **tidak** memuat source code aplikasi, keystore, berkas penandatanganan, atau data rahasia apa pun. Repo dipublikasikan agar pengguna dapat mengunduh pembaruan tanpa login; hal ini tidak membuka source code aplikasi.
