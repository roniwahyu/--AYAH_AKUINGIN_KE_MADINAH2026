---
name: sinkronisasi-mimpi-rozan
description: >-
  Use when checking consistency across karakter/, cerita/, kebiasaan-baik/,
  timeline/, MIMPI_ROZAN.md, and HANDOFF.md after multiple human or AI sessions,
  or when onboarding a new AI agent to see what is missing or out of sync.
---

# Sinkronisasi Universe & Mimpi Rozan

Prosedur audit ringan untuk menjaga konsistensi data keluarga dan kemajuan ikhtiar mewujudkan mimpi Rozan di tengah kolaborasi banyak AI dan manusia.

## Langkah Kerja

1. **Baca Dokumen Koordinasi Utama**:
   - `AGENTS.md`
   - `HANDOFF.md`
   - `MIMPI_ROZAN.md`
2. **Audit Konsistensi Lintas Folder**:
   - `karakter/`: Pastikan lima tokoh kanonik (Ayah, Ibu, Rozan, Haisyam, Hilya) konsisten dan tidak ada data fiktif yang ditulis seolah fakta nyata.
   - `cerita/` & `kebiasaan-baik/`: Cek apakah ada catatan harian atau kebiasaan baik baru yang belum tertaut di `timeline/` atau `MIMPI_ROZAN.md`.
   - `draft/`: Pastikan draf kreatif memiliki penanda jelas `[STATUS: DRAF FIKSI / INSPIRASI]` agar tidak tertukar dengan dokumen fakta.
   - `referensi/percakapan-ai/`: Cek apakah ada platform aktif yang belum memiliki `INDEX.md` atau belum tercatat di `AI_COLLABORATION.md`.
3. **Laporkan Temuan Secara Ringkas**:
   - Daftar hal yang sudah selaras.
   - Daftar bagian kosong yang hanya boleh diisi oleh manusia (*ground truth* seperti usia, cerita harian, nominal rencana tabungan).
   - Daftar tugas teknis/dokumentasi yang siap dikerjakan oleh AI mana pun.

## Verifikasi

- Tidak ada fakta keluarga yang dikarang atau diubah sepihak.
- Setiap ketidaksinkronan dilaporkan jelas ke manusia dan/atau dicatat di `HANDOFF.md`.
