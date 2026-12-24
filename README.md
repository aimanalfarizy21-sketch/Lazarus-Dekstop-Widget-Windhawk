# Lazarus Desktop Widgets 3.5.8

[English](#english) | [Bahasa Indonesia](#bahasa-indonesia)

## English

A Windows desktop widget mod for Windhawk, featuring a wallpaper-inspired glass layout.

### Features
- Clock, calendar, CPU/RAM and battery indicators.
- Seven configurable photo widgets with random rotation.
- Active media title and artist display.
- Custom identity card and rotating English quotes.
- Adjustable widget positions, size, opacity and hover effect.
- Editable laptop and GPU labels and quotes file path.

### Installation
1. Install [Windhawk](https://windhawk.net/).
2. Download `Lazarus_Widgets_3.5.8.cpp` from this repository.
3. Open Windhawk, create a new mod, and replace the editor contents with the entire C++ file.
4. Compile and enable the mod. Save a backup of your previous working version first.
5. Open the mod settings and configure your photo paths and quotes path.

### Configuration
- Photo paths accept a file or folder. Replace the placeholder `C:\Users\USER\Walpaper Dekstop` with an existing location.
- Quotes: use a UTF-8 text file, one quote per line, up to 1 MiB. Default: `Q:\Windhawk\quotes.txt`. Change this if your drive differs. Quotes rotate every five minutes.
- Laptop and GPU labels are display text, not automatic hardware detection.
- Media information uses Windows media sessions via PowerShell; availability depends on the player.
- Adjust positions and scale in settings. Keep a backup before changing versions.

### Troubleshooting
If compilation fails, copy the full compiler error and line number. If the desktop is blank, disable the mod and restart Windows Explorer through Task Manager. Check file paths and permissions if photos or quotes do not appear. Media information may be unavailable for some players.

### Testing status
Source revised from 3.5.7. Not compiled or runtime-tested in Windhawk on Windows in this environment. No guarantee of zero errors; test locally before publishing.

## Bahasa Indonesia

Mod widget desktop Windows untuk Windhawk dengan tampilan kaca yang mengikuti warna wallpaper.

### Fitur
- Jam, kalender, indikator CPU/RAM dan baterai.
- Tujuh widget foto dengan pergantian acak.
- Judul dan artis media aktif.
- Kartu identitas dan quotes bahasa Inggris bergantian.
- Posisi, ukuran, opacity, dan efek hover dapat diatur.
- Nama laptop, label GPU, dan lokasi file quotes dapat diubah.

### Cara memasang
1. Instal [Windhawk](https://windhawk.net/).
2. Unduh `Lazarus_Widgets_3.5.8.cpp` dari repositori ini.
3. Buat mod baru di Windhawk, lalu ganti seluruh isi editor dengan kode C++ tersebut.
4. Compile dan aktifkan mod. Simpan dahulu cadangan versi yang sudah berjalan.
5. Buka pengaturan mod dan sesuaikan lokasi foto serta file quotes.

### Pengaturan
- Lokasi foto dapat berupa file atau folder. Ganti `C:\Users\USER\Walpaper Dekstop` dengan lokasi yang benar-benar ada.
- Quotes: gunakan file teks UTF-8, satu quotes per baris, maksimal 1 MiB. Lokasi bawaan `Q:\Windhawk\quotes.txt`. Ubah jika drive berbeda. Quotes berganti setiap lima menit.
- Nama laptop dan GPU adalah teks tampilan, bukan deteksi perangkat otomatis.
- Informasi media menggunakan sesi media Windows melalui PowerShell; hasil bergantung pada pemutar.
- Atur posisi dan skala melalui pengaturan. Simpan cadangan sebelum mengganti versi.

### Pemecahan masalah
Jika compile gagal, salin pesan error lengkap beserta nomor baris. Jika desktop kosong, nonaktifkan mod lalu restart Windows Explorer melalui Task Manager. Periksa lokasi dan izin file jika foto atau quotes tidak muncul. Beberapa pemutar mungkin tidak menyediakan informasi media.

### Status pengujian
Kode direvisi dari versi 3.5.7. Belum diuji compile maupun dijalankan di Windhawk pada Windows dalam lingkungan ini. Tidak ada jaminan bebas error; uji di perangkat sendiri sebelum publikasi.
