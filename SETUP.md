# 🚀 Panduan Pasang Desain Profil GitHub `luwes-it`

Folder ini berisi desain profil GitHub **Luwes IT (`luwes-it`)** yang memadukan seluruh konsep pilihan Anda secara harmonis:
- **✦ Fantasy RPG ala Genshin Impact**: Bingkai emas *Celestial*, kristal *Primogem* melayang, bintang 4-sudut (`✦`), *Constellation* di kartu lab, HUD `AR 60 · WL 8 · ★★★★★ · BLOOM RESONANCE` (**Dendro 🌱 × Hydro 💧**), 4 *Elemental Domains* (Hydro, Anemo, Geo, Dendro × Electro), *Archon Quests & Commissions*, serta penutup **"Ad Astra Abyssosque!"**
- **⚡ Pixel Office Diorama & 🌱 Cozy Digital Garden**: Maskot chibi bertunas, meja coding + kopi berasap, rak server ber-LED kedip, pot tunas, dan tanaman gantung
- **💻 Cozy Lo-Fi Terminal (`neofetch`)**: Kartu *Adventurer Handbook* bergaya Catppuccin (`neofetch --adventurer-handbook`) + heading CLI
- **🍱 Modern Bento Grid**: 4 kartu *Elemental Domain* modern + ikon `skillicons.dev`
- **🌿 Botanical Soft Waves**: Gelombang lembut organik di banner & footer, otomatis mendukung **GitHub Dark & Light Mode**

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
git commit -m "feat: Genshin-inspired fantasy RPG + pixel office, terminal & bento GitHub profile"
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
- **Archon Quests & Commissions**: Setelah Anda mempublikasikan repository proyek, ubah link, deskripsi, dan bar `AR EXP` pada bagian `## ✦ $ git log --commissions` di `README.md`.
- **Battle Chronicle & Top Elements**: Statistik bahasa pemrograman akan otomatis terisi setelah Anda mempublikasikan repository publik pertama.
- **Dark Mode & Light Mode**: Semua 10 aset SVG (`banner`, `neofetch`, `bento-lab`, `divider`, `footer`) serta Contribution Snake sudah mendukung perpindahan tema GitHub secara otomatis.
