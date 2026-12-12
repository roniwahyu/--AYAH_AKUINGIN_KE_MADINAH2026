---
name: arsip-dan-estafet-ai
description: >-
  Use at the end of a collaborative AI work session or when handing off tasks
  between AI agents and human contributors. Archives the session summary in
  referensi/percakapan-ai/, updates INDEX.md, and records a handoff note in HANDOFF.md.
---

# Arsip Sesi & Estafet Multi-AI

Prosedur standar agar setiap sesi kerja Agentic AI terdokumentasi sebagai *ground truth* proses kolaborasi dan mudah dilanjutkan oleh AI lain maupun manusia.

## Langkah Kerja

1. **Identifikasi Platform & Tanggal**:
   - Tentukan nama folder platform di `referensi/percakapan-ai/` (misal: `antigravity`, `kiro`, `qoder`, `claude`, `gemini`, `chatgpt`, `opencode`, `trae`, `arena-ai`, `zcode`).
   - Gunakan format file: `<PLATFORM>_YYYY-MM-DD_<topik-singkat>.md`.
2. **Tulis Arsip Sesi**:
   - Catat tanggal, platform & model AI, konteks permintaan user, keputusan/file yang dibuat atau diubah, kutipan *ground truth* penting dari user (jika ada), serta langkah lanjutan yang masih terbuka.
   - Jangan menyentuh atau mengubah file arsip milik platform AI lain.
3. **Perbarui `INDEX.md` Platform**:
   - Buka `referensi/percakapan-ai/<platform>/INDEX.md` (buat jika belum ada) dan tambahkan baris baru untuk arsip sesi ini.
4. **Perbarui `HANDOFF.md`**:
   - Tambahkan entri terbaru di bagian atas log estafet pada `HANDOFF.md`:
     - Siapa yang bekerja (AI + Model / Manusia)
     - Apa yang selesai dilakukan
     - Apa yang menunggu input manusia (*ground truth*)
     - Tugas berikutnya yang aman diambil AI atau manusia lain
5. **Pengingat Backup**:
   - Ingatkan user (Ayah/kolaborator) untuk melakukan `git status`, `git commit`, dan sinkronisasi Google Drive bila perlu.

## Verifikasi

- File arsip baru ada di `referensi/percakapan-ai/<platform>/` dengan format nama sesuai konvensi.
- `INDEX.md` di folder platform tersebut memuat entri terbaru.
- `HANDOFF.md` mencerminkan status terkini proyek.
