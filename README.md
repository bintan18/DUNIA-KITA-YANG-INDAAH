# عَالَمُنَا الْجَمِيلُ — Dunia Kita yang Indah

Website pembelajaran interaktif Bahasa Arab kelas VII SMP/MTs dengan tema الْبِيئَةُ (lingkungan). Paket ini menggabungkan materi pembelajaran lengkap dan halaman masuk untuk guru/siswa.

## Isi dan fitur
- Halaman login dengan pilihan peran Guru atau Siswa.
- Pendaftaran akun siswa dari tab **Daftar Siswa**.
- Akun guru demo: username `guru`, password `Guru123!` (pilih peran Guru).
- Dashboard guru untuk melihat akun siswa dan skor kuis.
- Beranda ilustratif, tujuan pembelajaran, Mufradat 65+ kata, kategori sekolah/luar kelas/pegunungan/kota/umum/sifat, pencarian dan audio Arab.
- Hiwar dengan terjemahan, highlight kalimat dan audio.
- Qira'ah dengan terjemahan dan audio per kalimat.
- Tarkib, penyusun kalimat, kuis interaktif dan penyimpanan skor.
- Musik latar opsional dan desain responsif.

## Menjalankan
Buka `index.html` di browser atau jalankan server lokal:

```bash
python -m http.server 8000
```

Kemudian buka `http://localhost:8000`.

## Upload ke GitHub dan deploy ke Vercel
1. Ekstrak ZIP ini.
2. Upload **isi folder hasil ekstrak** ke repository GitHub. Pastikan `index.html`, `style.css`, `script.js`, dan `README.md` langsung berada di root repository (bukan di dalam folder tambahan).
3. Di Vercel pilih **Add New → Project**, lalu import repository tersebut.
4. Framework Preset: **Other**.
5. Build Command: kosongkan/nonaktifkan override.
6. Output Directory: kosongkan/nonaktifkan override.
7. Install Command: kosongkan/nonaktifkan override.
8. Klik **Deploy**.

## Akun
- Guru demo: pilih peran **Guru**, username `guru`, password `Guru123!`.
- Siswa: pilih tab **Daftar Siswa**, isi nama, username/email, dan password minimal 6 karakter. Setelah terdaftar, login dengan peran **Siswa**.

## Catatan penting keamanan dan penyimpanan
Ini adalah prototipe/demo statis. Akun dan skor disimpan di `localStorage` browser, dan kata sandi demo disimpan secara lokal tanpa autentikasi server. Karena itu:
- Data hanya tersedia pada browser/perangkat yang sama; guru tidak otomatis melihat akun siswa dari HP/laptop lain.
- Jangan gunakan password pribadi atau data sensitif siswa.
- Akun guru demo bukan sistem keamanan produksi dan siapa pun yang mengetahui kredensial demo dapat masuk sebagai guru.
- Untuk penggunaan sekolah sungguhan, integrasikan layanan autentikasi dan database seperti Supabase/Firebase dengan aturan akses server-side. Jangan menyimpan password mentah di localStorage.

## Audio
Tombol pelafalan sekarang mencoba memutar audio Bahasa Arab dari layanan TTS online terlebih dahulu, sehingga tidak harus bergantung pada paket suara Arab yang terpasang di Windows/Chrome. Jika layanan online gagal, website mencoba memakai suara Arab lokal yang tersedia di browser. Koneksi internet diperlukan untuk jalur audio online.

### Jika tombol speaker tidak bersuara
1. Pastikan laptop tersambung ke internet.
2. Pastikan volume laptop dan tab Chrome tidak dibisukan.
3. Coba klik tombol speaker sekali lagi. Jika jaringan sekolah memblokir layanan audio, coba jaringan lain.
