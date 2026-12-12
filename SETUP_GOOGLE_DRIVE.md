# Setup Google Drive Backup

Panduan untuk setup backup otomatis ke Google Drive.

---

## Metode 1: Google Drive Desktop (Recommended)

### Download & Install
1. Download dari: https://www.google.com/drive/download/
2. Pilih **"Download Drive for desktop"**
3. Install aplikasi
4. Login dengan akun Google Anda

### Setup Sync
1. Buka aplikasi **Google Drive** dari system tray (pojok kanan bawah)
2. Klik icon ⚙️ (Settings) > **Preferences**
3. Pilih tab **"My Computer"**
4. Klik **"Add folder"**
5. Browse dan pilih folder:
   ```
   d:\!!MYDOCUMENTS2026\!!AYAH_AKUINGIN_KE_MADINAH2026
   ```
6. Pilih opsi:
   - ✅ **"Sync with Google Drive"** (Mirror files)
   - Atau **"Backup to Google Drive"** (Stream)
7. Klik **"Done"**

### Verifikasi
1. Buka https://drive.google.com
2. Cek folder **"My Computer"** atau **"Computers"**
3. Harus ada folder **"!!AYAH_AKUINGIN_KE_MADINAH2026"**

---

## Metode 2: Manual Upload (Alternative)

Jika tidak ingin install aplikasi:

1. Buka https://drive.google.com
2. Buat folder baru: **"Ayah Aku Ingin ke Madinah"**
3. Upload folder secara manual
4. Ulangi setiap kali ada perubahan besar

**Kekurangan**: Harus manual, tidak real-time

---

## Metode 3: Google Backup and Sync (Legacy)

Jika sudah punya Backup and Sync:

1. Buka aplikasi **Backup and Sync**
2. Klik ⚙️ > **Preferences**
3. Tab **"My Computer"**
4. Klik **"Choose Folder"**
5. Pilih folder project
6. ✅ **Sync continuously**
7. Klik **"OK"**

---

## Struktur di Google Drive

Setelah sync, struktur di Google Drive:

```
Google Drive/
└── My Computer/
    └── [Nama Komputer Anda]/
        └── !!AYAH_AKUINGIN_KE_MADINAH2026/
            ├── cerita/
            ├── karakter/
            ├── kebiasaan-baik/
            ├── referensi/
            ├── README.md
            └── ...
```

---

## Sharing dengan Keluarga (Opsional)

Jika ingin berbagi dengan Ibu atau keluarga:

1. Buka Google Drive web
2. Klik kanan pada folder **"!!AYAH_AKUINGIN_KE_MADINAH2026"**
3. Pilih **"Share"**
4. Masukkan email Ibu atau anggota keluarga
5. Set permission:
   - **Viewer** - Hanya bisa lihat
   - **Commenter** - Bisa komen
   - **Editor** - Bisa edit
6. Klik **"Send"**

---

## Tips & Best Practices

### Keamanan
- ⚠️ Jangan share link publik
- ✅ Gunakan **Private** atau **Restricted access**
- ✅ Share hanya ke orang terdekat

### Organisasi
- Buat folder terpisah untuk backup PDF percakapan AI
- Gunakan Google Docs untuk draft yang ingin dikomentari keluarga
- Simpan foto/video dokumentasi di subfolder

### Storage
- Cek storage: https://one.google.com/storage
- Google Drive gratis: 15 GB
- Upgrade ke Google One jika butuh lebih banyak

---

## Verifikasi Backup

Untuk memastikan backup berjalan:

1. Edit file di local (misalnya `README.md`)
2. Save
3. Tunggu beberapa detik
4. Cek di Google Drive web
5. File harus ter-update otomatis

---

## Kombinasi GitHub + Google Drive

**Rekomendasi**: Gunakan keduanya!

| Aspek | GitHub | Google Drive |
|-------|--------|--------------|
| Version Control | ✅ Sangat Baik | ❌ Terbatas |
| Cloud Backup | ✅ Ya | ✅ Ya |
| Kolaborasi | ✅ Untuk Developer | ✅ Untuk Umum |
| Privasi | ✅ Private Repo | ✅ Private Folder |
| Kapasitas | ✅ Unlimited | 15 GB (gratis) |

**Workflow Ideal**:
- GitHub untuk version control dan history lengkap
- Google Drive untuk backup cloud dan sharing keluarga

---

## Troubleshooting

### File tidak sync
1. Cek koneksi internet
2. Restart Google Drive app
3. Cek storage quota

### Konflik file
Google Drive akan buat copy jika ada konflik:
- `file.md`
- `file (1).md`

Pilih versi yang benar, hapus yang lain.

---

**Selamat! Backup Google Drive Anda sudah siap! ☁️**

Semua file akan otomatis ter-backup ke cloud.
