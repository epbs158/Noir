NOIR MUSIC — project siap dibangun menjadi APK Android

Cara build cloud:
1. Buat repository GitHub baru dan upload semua file/folder dari proyek ini ke root repository (termasuk folder .github/workflows).
2. Buka tab Actions pada repository, pilih workflow “Build NOIR MUSIC APK”.
3. Tekan Run workflow dan tunggu sampai selesai.
4. Buka hasil workflow yang sukses dan unduh artifact “NOIR-MUSIC-debug-apk”.
5. Ekstrak artifact ZIP, lalu instal app-debug.apk di Android. Jika Android meminta izin, izinkan instalasi aplikasi dari sumber tersebut hanya untuk file APK yang kamu unduh sendiri.

Workflow juga otomatis berjalan saat commit/push ke branch main.
Catatan: APK debug untuk uji/install pribadi, belum merupakan APK rilis yang ditandatangani.
