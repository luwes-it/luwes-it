# 🚀 Panduan Pasang Desain Profil GitHub `luwes-it`

Desain manga profil **Luwes IT** menampilkan engineer Indonesia dan Stand bernama *Bloom*. Ilustrasi sampul dan penutup berada di `assets/luwes-stand-cover.webp` dan `assets/luwes-stand-epilogue.webp`. Panel informasi menggunakan SVG dengan versi terang dan gelap.

## 1. Buat Special Profile Repository di GitHub
1. Login ke GitHub dengan akun **`luwes-it`**.
2. Klik **New repository** (`+` di pojok kanan atas).
3. Isi **Repository name** persis sama dengan username GitHub: **`luwes-it`**
   - GitHub akan menampilkan kotak hijau bertuliskan *"luwes-it/luwes-it is a ✨special✨ repository"*.
4. Pastikan visibilitas diset ke **Public** (jangan centang *Add a README file* supaya tidak konflik saat push).
5. Klik **Create repository**.

## 2. Push Folder Ini ke GitHub
Jalankan perintah berikut di terminal dari dalam folder proyek ini:

```bash
git init
git branch -M main
git add .
git commit -m "feat: Bloom manga profile"
git remote add origin https://github.com/luwes-it/luwes-it.git
git push -u origin main
```

## 3. Aktifkan Animasi Contribution Snake (GitHub Actions)
Agar animasi ular kontribusi (*Contribution Snake*) muncul dan ter-update otomatis setiap hari:
1. Buka repository `https://github.com/luwes-it/luwes-it`.
2. Masuk ke **Settings → Actions → General**.
3. Scroll ke bagian **Workflow permissions**, pilih **Read and write permissions**, lalu klik **Save**.
4. Masuk ke tab **Actions** → pilih workflow **Generate Contribution Snake** → klik **Run workflow**.
5. Tunggu sekitar 30–60 detik hingga selesai (centang hijau). Branch `output` akan otomatis dibuat dan animasi Snake langsung tampil di profil!

## 4. Kustomisasi Lanjutan
- **Project Files**: Setelah Anda mempublikasikan repository proyek, ubah link, deskripsi, dan bar `Progress` pada bagian `## Project Files` di `README.md`.
- **Contribution Record**: Statistik bahasa pemrograman akan otomatis terisi setelah Anda mempublikasikan repository publik pertama.
- **Dark Mode & Light Mode**: Panel `neofetch`, `bento-lab`, `divider`, serta Contribution Snake sudah mendukung perpindahan tema GitHub secara otomatis.
