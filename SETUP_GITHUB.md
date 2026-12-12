# Setup GitHub Repository

Panduan untuk setup dan backup project ke GitHub.

---

## Langkah 1: Install Git

Jika belum punya Git, download dan install dari: https://git-scm.com/download/win

Cek instalasi:
```powershell
git --version
```

---

## Langkah 2: Konfigurasi Git

```powershell
git config --global user.name "Nama Anda"
git config --global user.email "email@anda.com"
```

---

## Langkah 3: Inisialisasi Git di Project

```powershell
cd "d:\!!MYDOCUMENTS2026\!!AYAH_AKUINGIN_KE_MADINAH2026"
git init
```

---

## Langkah 4: Buat Repository di GitHub

1. Buka https://github.com
2. Login ke akun GitHub Anda
3. Klik tombol **"New"** atau **"+"** > **"New repository"**
4. Isi:
   - **Repository name**: `ayah-aku-ingin-ke-madinah`
   - **Description**: `Dokumentasi perjalanan cerita keluarga sederhana - Ayah, Aku Ingin ke Madinah`
   - **Visibility**: 
     - ✅ **Private** (jika ingin privasi)
     - ❌ Public (jika ingin berbagi)
   - Jangan centang "Initialize this repository with a README"
5. Klik **"Create repository"**

---

## Langkah 5: Connect Local ke GitHub

Setelah buat repository, GitHub akan berikan perintah. Gunakan yang ini:

```powershell
# Tambahkan file ke staging
git add .

# Commit pertama
git commit -m "Initial commit - Hari pertama dokumentasi mimpi Rozan"

# Rename branch ke main
git branch -M main

# Connect ke GitHub (ganti USERNAME dengan username GitHub Anda)
git remote add origin https://github.com/USERNAME/ayah-aku-ingin-ke-madinah.git

# Push ke GitHub
git push -u origin main
```

---

## Langkah 6: Workflow Harian

Setiap kali menulis atau update file:

```powershell
# Lihat perubahan
git status

# Tambahkan file yang diubah
git add .

# Atau tambahkan file spesifik
git add cerita/2026-12-13_hari-kedua.md

# Commit dengan pesan
git commit -m "Menambahkan cerita hari kedua"

# Push ke GitHub
git push
```

---

## Tips & Best Practices

### Pesan Commit yang Baik
- ✅ "Menambahkan kebiasaan baik Rozan: shalat subuh"
- ✅ "Update profil karakter Haisyam"
- ✅ "Cerita hari ke-5: kunjungan ke masjid"
- ❌ "update"
- ❌ "fix"

### Kapan Commit?
- Setelah menulis cerita harian
- Setelah menambahkan kebiasaan baik baru
- Setelah update karakter
- Sebelum tidur (backup harian)

### Jangan Commit File Sensitif
File `.gitignore` sudah diatur untuk melindungi file pribadi:
- `*.private.md`
- `*_pribadi.md`

---

## Troubleshooting

### Jika lupa password GitHub
Gunakan Personal Access Token (PAT):
1. GitHub > Settings > Developer settings > Personal access tokens > Tokens (classic)
2. Generate new token
3. Pilih scope: `repo` (Full control of private repositories)
4. Copy token
5. Gunakan token sebagai password saat `git push`

### Jika ada conflict
```powershell
git pull origin main
# Resolve conflicts manually
git add .
git commit -m "Resolve conflicts"
git push
```

---

## Verifikasi

Cek di browser:
```
https://github.com/USERNAME/ayah-aku-ingin-ke-madinah
```

Anda harus bisa melihat semua file sudah ter-upload.

---

**Selamat! Repository GitHub Anda sudah siap! 🎉**

Setiap perubahan akan tersimpan aman dan memiliki history lengkap.
