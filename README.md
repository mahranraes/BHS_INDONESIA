# Bahasa Indonesia SMP (Fase D, Kelas VII–IX)

Aplikasi administrasi guru Bahasa Indonesia: 18 modul ajar (6 per kelas) lengkap dengan teks model, naskah menyimak, LKPD, skenario pembelajaran rinci, asesmen dan rubrik, remedial/pengayaan; LKPD, prota/prosem/ATP/kalender, soal + kunci (108 soal) dan rubrik, jurnal, presensi, nilai, kelas, MGMP, peran tambahan, dokumen tersimpan, cadangan data. Semua dokumen A4, bisa diunduh PDF/Word/Excel dan diedit ulang. Struktur sama dengan proyek Pendidikan Pancasila.

## Cara pakai di GitHub
1. Buat repositori baru, unggah seluruh isi folder ini (termasuk `.github`).
2. Tab **Actions** > workflow **Build APK** berjalan otomatis (atau *Run workflow*).
3. Unduh artifact `BahasaIndonesia-Guru-SMP-debug-apk`, ekstrak, pasang `app-debug.apk`.

## Struktur
- `www/index.html` antarmuka dan generator dokumen
- `www/data-bi.js` katalog modul, ATP/TP, rubrik, bank soal, kelengkapan modul, prota/prosem/kalender
- `www/master-data.js` isi dokumen master (bab) + 18 modul lengkap dari dokumen sumber
- `www/skenario.js` 8 model skenario pembelajaran alternatif, kelengkapan modul, prompt visual
- `assets/` sumber ikon; ikon Android dibuat otomatis saat build

## Catatan
- Sumber isi: MASTER FINAL BAHASA INDONESIA FASE D (18 modul A4). Alokasi contoh: 3 pertemuan x 2 JP per modul; sesuaikan KOSP dan kalender sekolah.
- Bank soal (108 soal), glosarium, dan miskonsepsi ditulis tambahan; guru perlu menelaah sebelum dipakai.
- Data tersimpan di perangkat (localStorage); gunakan menu Cadangan Data sebelum mencopot aplikasi.
