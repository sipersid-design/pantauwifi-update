# PantauWiFi Update Channel

Repo ini **khusus file rilis** untuk update aplikasi PantauWiFi.

## Isi repo ini
- `update.json` — info versi terbaru yang dibaca aplikasi.
- APK rilis (di tab **Releases**).

## Yang sengaja TIDAK ada di repo ini
- Source code aplikasi PantauWiFi.
- Keystore / file signing / password.
- Data rahasia apa pun.

Repo ini boleh public supaya pelanggan bisa mengunduh update tanpa login.
Public di sini berarti **file rilis bisa dilihat/diunduh orang**, bukan berarti source code dibuka.

## Cara rilis versi baru
1. Naikkan `versionCode` dan `versionName` di project utama.
2. Build APK release signed.
3. Buat Release baru di GitHub repo ini (tag contoh: `v1.26`).
4. Upload APK ke Release itu.
5. Edit `update.json`:
   - `versionCode` = angka versi baru
   - `versionName` = nama versi baru
   - `apkUrl` = link download APK dari Release
   - `notes` = catatan perubahan
6. Commit perubahan `update.json`.

## Catatan
- Ganti `GANTI_USERNAME_GITHUB` di `update.json` dengan username GitHub Anda.
- Jangan upload source code ke repo ini.
