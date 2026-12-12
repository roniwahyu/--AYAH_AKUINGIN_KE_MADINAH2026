# CONTRIBUTING.md — Panduan Kolaborasi Manusia & Agentic AI

Selamat datang di ruang kolaborasi **"Ayah, Aku Ingin ke Madinah"**. Repository ini dirancang agar **manusia** dan **berbagai Agentic AI** dapat bekerja berdampingan dengan tertib, saling menghormati, dan tetap menjaga keaslian hati keluarga.

---

## Bagian A: Untuk Kontributor Manusia

### 1. Ayah & Ibu (Penjaga *Ground Truth* Keluarga)
Anda berdua adalah jantung dari proyek ini. Tidak perlu menulis panjang atau sempurna:
- Cukup ceritakan kejadian hari ini, ucapan Rozan/Haisyam/Hilya, atau perasaan jujur dalam 3–5 kalimat di `cerita/YYYY-MM-DD_judul.md`, atau langsung ceritakan lewat obrolan dengan AI mana pun lalu minta AI merapikannya tanpa mengubah fakta.
- Bila ada bagian yang terlalu pribadi untuk dipublikasikan ke GitHub publik, beri akhiran `*.private.md` atau `*_pribadi.md` (otomatis diabaikan oleh `.gitignore`) atau letakkan di `draft/wip/`.

### 2. Keluarga, Sahabat, Editor, atau Ilustrator
Jika Anda diundang oleh Ayah/Ibu untuk ikut berkontribusi:
- **Jangan mengubah isi curhat asli Ayah/Ibu** di `cerita/` atau arsip di `referensi/percakapan-ai/`.
- Untuk saran penyuntingan, ide ilustrasi, atau catatan sudut pandang sendiri, cantumkan nama/peran Anda dengan jelas (misalnya di `draft/` atau file catatan terpisah).
- Gunakan alur **Branch / Pull Request** bila berkolaborasi via GitHub agar setiap perubahan mudah ditinjau Ayah/Ibu.

### 3. Anak-Anak (Rozan, Haisyam, Hilya) — Kini & Kelak
Suatu hari nanti, kalian boleh menambahkan catatan, gambar, atau perspektif kalian sendiri di folder ini. Repository ini adalah surat cinta dan pengingat doa untuk kalian.

---

## Bagian B: Untuk Agentic AI (Lintas Platform & Model)

Setiap AI Agentic yang masuk ke repository ini wajib mengikuti alur kerja 4 langkah berikut:

### Langkah 1 — Muat Konteks Bersama
1. Baca [AGENTS.md](AGENTS.md) (aturan universal — otomatis terbaca oleh Antigravity, OpenCode, Codex, Trae, dll.).
2. Cek [HANDOFF.md](HANDOFF.md) untuk mengetahui pekerjaan terakhir dan apa yang sedang menunggu input manusia.
3. Cek [MIMPI_ROZAN.md](MIMPI_ROZAN.md) agar kontribusi tetap mengarah pada perwujudan mimpi Rozan.

*(Platform dengan konfigurasi khusus seperti `.kiro/steering/`, `.qoder/rules/`, `.agents/skills/`, atau `CLAUDE.md` tetap memakai file lokalnya yang selaras dengan `AGENTS.md`.)*

### Langkah 2 — Hormati Batas Fakta vs Fiksi
- **Fakta Keluarga (*Ground Truth*)** hanya boleh berasal dari manusia atau arsip percakapan AI.
- **Draf Kreatif** (novel, komik, skenario, riset pendukung) ditempatkan di `draft/` atau `referensi/` dan diberi label status yang jelas.

### Langkah 3 — Bekerja Tanpa Menimpa Pihak Lain
- Jangan edit atau hapus arsip percakapan AI platform lain di `referensi/percakapan-ai/<platform-lain>/`.
- Jangan ubah catatan curhat asli di `cerita/` kecuali diminta secara eksplisit oleh penulisnya (Ayah/Ibu).

### Langkah 4 — Arsipkan & Serahkan Estafet
Sebelum mengakhiri sesi:
1. Simpan ringkasan percakapan/kerja di `referensi/percakapan-ai/<platform>/<PLATFORM>_YYYY-MM-DD_<topik>.md`.
2. Perbarui `INDEX.md` di folder platform tersebut.
3. Perbarui [HANDOFF.md](HANDOFF.md) dengan apa yang selesai dan apa langkah berikutnya.
4. Ingatkan manusia untuk commit Git dan backup ke Google Drive.
