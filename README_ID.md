# WWM Redeem Forwarder (source project)

Aplikasi Android sederhana yang membaca notifikasi dari aplikasi Discord (`com.discord`), mencari pola kode alfanumerik 6-24 karakter yang mengandung huruf dan angka, lalu meneruskannya ke Discord webhook milik pengguna.

## Batasan penting
- Ini **bukan APK siap pasang**; ini proyek sumber Android Studio.
- Aplikasi tidak membaca server Discord secara langsung dan tidak bisa menjamin semua pengumuman tertangkap.
- Hanya notifikasi Discord yang benar-benar muncul di Android yang dapat dibaca. Aktifkan notifikasi untuk server/channel sumber dan preview isi pesan.
- Agar filter sumber bekerja, teks notifikasi harus mengandung salah satu kata penanda yang disetel (default: `where winds meet,wwm,redeem`). Jika Discord tidak menampilkan nama server/channel di notifikasi, filter mungkin perlu disesuaikan.
- Regex dapat salah mengenali kode alfanumerik lain; periksa pesan sumber sebelum menukarkan.
- Webhook adalah rahasia. Masukkan hanya di aplikasi dan jangan bagikan.
- Kode yang sudah berhasil dikirim dicatat lokal agar tidak terkirim ulang.

## Build
1. Buka folder ini di Android Studio (versi yang mendukung Android Gradle Plugin 8.7.3).
2. Biarkan Gradle sync mengunduh Android Gradle Plugin dan SDK Platform 35.
3. Pilih Build > Build APK(s).
4. Instal APK debug di Android.

## Setup
1. Buka aplikasi, tempel URL webhook Discord tujuan, lalu Simpan.
2. Tekan Tes kirim untuk memastikan webhook benar.
3. Tekan Aktifkan akses notifikasi Discord, lalu izinkan `WWM Redeem Detector`.
4. Di aplikasi Discord, aktifkan notifikasi untuk server resmi WWM dan tampilkan preview isi pesan.
5. Pastikan notifikasi dari kanal redeem/pengumuman muncul di Android.

Aplikasi hanya mendeteksi notifikasi yang memuat kata penanda sumber dan kandidat kode. Tidak ada bot atau self-bot yang masuk ke server resmi.
