---
name: webnovel-serial-storyboard
description: >-
  Use when turning family ground-truth material in this repo into a web novel,
  then deriving it into an episodic serial and a YouTube video storyboard.
  Covers chapter planning, web-novel formatting, serial adaptation, and
  scene-by-scene storyboard production while respecting AGENTS.md (fact vs fiction).
---

# Skill: Web Novel → Serial → Storyboard YouTube

Skill ini memandu proses kreatif **turunan bertahap** dari bahan nyata repo "Ayah, Aku Ingin ke Madinah" menjadi tiga bentuk konten yang saling terhubung:

1. **Web novel** (cerita panjang, bab per bab, nyaman dibaca di ponsel)
2. **Serial** (turunan episode pendek untuk pembacaan berkala / serialisasi)
3. **Storyboard video YouTube** (rencana visual + audio per adegan)

> **Prinsip wajib (warisan AGENTS.md):** bahan nyata keluarga adalah *ground truth* dan tidak boleh dikarang. Setiap keluaran kreatif yang mengandung imajinasi **wajib** diberi label `[STATUS: DRAF FIKSI / INSPIRASI]` di bagian atas file. Prestasi anak ditulis sebagai fakta dan rasa syukur (Masya Allah, Alhamdulillah), bukan pujian berlebihan.

---

## Kapan Skill Ini Dipakai

- Ayah/kolaborator meminta mengubah catatan `cerita/`, `timeline/`, `karakter/`, atau `draft/` menjadi naskah web novel.
- Memecah novel/bab menjadi episode serial (web series / bacaan bersambung).
- Menyiapkan rencana produksi video YouTube (narasi, slideshow, animasi sederhana, atau vlog baca cerita) dari bab/episode yang sudah ada.
- Membuat paket konten lintas-format dari satu sumber cerita yang sama.

Jangan pakai skill ini untuk:
- Mengarang fakta keluarga sebagai kebenaran (gunakan `catat-curhat-dan-kebiasaan` untuk mencatat fakta).
- Mengubah arsip AI lain di `referensi/percakapan-ai/`.

---

## Input yang Harus Dibaca Dulu

Sebelum menulis, baca (sesuai kebutuhan):

1. `AGENTS.md` — batasan fakta vs fiksi, etika, penamaan.
2. `HANDOFF.md` — status terbaru, agar tidak menabrak kerja orang lain.
3. `MIMPI_ROZAN.md` — peta mimpi & prinsip.
4. Sumber ground truth yang relevan:
   - `cerita/*.md` (momen nyata)
   - `timeline/README.md` (urutan peristiwa)
   - `karakter/*.md` (karakter kanonik)
   - `kebiasaan-baik/*.md` (kebiasaan nyata)
   - `referensi/` (riset, arsip percakapan)
5. Kerangka/draf yang sudah ada:
   - `draft/NOVEL_jejak-langkah-menuju-madinah_v1.md` (kerangka 3 babak, Bab 1–8)
   - `referensi/percakapan-ai/gemini/` (cetak biru/prolog awal, bila relevan)

**Aturan sumber:** setiap adegan fiksi harus bisa ditelusuri ke sumber ground truth-nya (tulis rujukan sumber di catatan penulis). Bagian yang belum ada faktanya ditandai `[TERBUKA]` dan **tidak diisi imajinasi**.

---

## Output & Penempatan File

| Bentuk | Lokasi | Pola nama | Catatan |
|---|---|---|---|
| Kerangka/outline web novel | `draft/` | `WEBNOVEL_<judul-singkat>_outline_v<N>.md` | Wajib label status |
| Bab web novel | `draft/` (atau `draft/wip/` bila belum siap) | `WEBNOVEL_<judul-singkat>_bab-<NN>_v<N>.md` | 1 file per bab |
| Naskah serial (episode) | `draft/` | `SERIAL_<judul-singkat>_ep-<NN>_v<N>.md` | Turunan dari bab |
| Storyboard YouTube | `draft/` | `STORYBOARD_YT_<judul-singkat>_ep-<NN>_v<N>.md` | 1 file per episode video |
| Paket rilis (siap tayang) | `draft/` | `PAKET_<judul-singkat>_ep-<NN>_v<N>.md` | Opsional: gabungan ringkas |

Semua file draf kreatif: awali dengan `> **[STATUS: DRAF FIKSI / INSPIRASI]**` bila mengandung unsur imajinatif/adegan rekaan.

---

## Pipeline 3 Tahap

```
Ground truth (cerita/timeline/karakter)
        │
        ▼
[1] WEB NOVEL (bab)  ──► naskah panjang, emosi & refleksi utuh
        │
        ▼
[2] SERIAL (episode) ──► potongan pendek, cliffhanger, ritme terbit
        │
        ▼
[3] STORYBOARD YT   ──► adegan visual+audio siap diproduksi
```

Kerjakan berurutan. Jangan langsung lompat ke storyboard tanpa naskah episode yang jelas.

---

## Tahap 1 — Web Novel

### 1.1 Tentukan Fondasi

Isi blok ini di bagian atas outline (bukan fiksi, ini metadata kerja):

```md
## Fondasi
- Judul kerja: ...
- Logline (1–2 kalimat): ...
- Premis: ... (rujuk draft/NOVEL_jejak-langkah-menuju-madinah_v1.md bila relevan)
- POV: orang pertama ("Aku" = Ayah) / orang ketiga terbatas — pilih satu, konsisten
- Tone: hangat, jujur, sinematik, rendah hati, religius (tidak menggurui)
- Audiens: keluarga Muslim Indonesia; pembaca web/ponsel
- Target panjang per bab: 800–1.500 kata (web-friendly)
- Sumber ground truth: [daftar file cerita/timeline/karakter]
- Bagian [TERBUKA] yang tidak boleh dikarang: [daftar]
```

### 1.2 Struktur Bab Web Novel

Gunakan struktur ramah ponsel:

```md
# Bab <NN> — <Judul Bab>

> **[STATUS: DRAF FIKSI / INSPIRASI]**
> Sumber ground truth: `cerita/...`, `timeline/...`
> Catatan: bagian yang diimajinasikan hanya [adegan/transisi/perasaan yang ditandai].

## Hook Pembuka (1–3 paragraf)
<!-- Tarik pembaca: pertanyaan, gambar momen, atau kalimat yang menggantung -->

## Isi Bab
<!-- Adegan demi adegan. Paragraf pendek (2–4 kalimat). Satu ide per paragraf. -->
<!-- Sisipkan dialog apa adanya bila bersumber dari ground truth; tandai kutipan nyata. -->
<!-- Gunakan detail sensorik seperlunya (suara adzan, sejuk sajadah, cahaya layar HP). -->

## Penutup / Gantung (1–2 paragraf)
<!-- Resonan emosi atau pertanyaan yang membuat pembaca ingin lanjut -->

## Catatan Penulis (opsional, di luar cerita)
- Sumber fakta: ...
- Yang fiksi/diimajinasikan: ...
- [TERBUKA] untuk Ayah/Ibu: ...
```

### 1.3 Aturan Penulisan Web Novel

- **Paragraf pendek.** Maks 4 kalimat per paragraf; satu baris kosong antar paragraf.
- **Hook di awal bab.** Kalimat pertama harus memberi alasan untuk terus membaca.
- **Satu adegan inti per bab.** Jangan memadatkan terlalu banyak peristiwa.
- **Dialog bernapas.** Dialog pendek, diselingi aksi/perasaan.
- **Tampilkan, jangan khotbah.** Refleksi spiritual hadir lewat tindakan dan momen, bukan ceramah panjang.
- **Kutipan ayat/hadits:** hanya yang sahih dan benar; tulis sumber (surah:ayat / periwayat). Jika ragu, jangan tulis kutipannya — tandai `[PERLU VERIFIKASI AYAT/HADITS]`.
- **Jangan memamerkan prestasi anak.** Tulis prestasi sebagai fakta + rasa syukur.
- **Akhiri dengan resonansi.** Bukan selalu cliffhanger dramatis; boleh berupa doa, pertanyaan sunyi, atau gambar yang tertinggal.

### 1.4 Checklist Bab Web Novel

- [ ] Label status ada di atas.
- [ ] Sumber ground truth dicantumkan.
- [ ] Tidak ada fakta keluarga yang dikarang.
- [ ] Bagian [TERBUKA] tidak diisi fiksi.
- [ ] Kutipan ayat/hadits (jika ada) terverifikasi/sahih atau ditandai verifikasi.
- [ ] Panjang nyaman dibaca di ponsel (±800–1.500 kata).
- [ ] Hook pembuka dan penutup/gantung ada.
- [ ] Tone hangat, jujur, tidak menggurui.

---

## Tahap 2 — Turunan ke Serial

Serial adalah versi **terpotong-ritmis** dari web novel untuk pembacaan berkala (mis. WhatsApp/Telegram channel, blog series, Medium, Karyakarsa, atau thread). Satu bab web novel bisa menjadi 1–3 episode serial.

### 2.1 Aturan Pemotongan

- **Panjang episode serial:** 300–700 kata (1–3 menit baca).
- **Satu episode = satu momen/emosi inti.** Jika bab punya 2 momen besar, pecah.
- **Setiap episode punya:** (a) kalimat pembuka yang mengikat, (b) inti momen, (c) penutup menggantung/meresonansi.
- **Cliffhanger yang etis:** boleh menggantung rasa penasaran, tapi jangan memanipulasi fakta atau membuat konflik palsu antar anggota keluarga.
- **Episode pertama** harus bisa dipahami pembaca baru (beri konteks 1–2 kalimat).

### 2.2 Template Episode Serial

```md
# <Judul Serial> — Ep. <NN>: <Judul Episode>

> **[STATUS: DRAF FIKSI / INSPIRASI]**
> Turunan dari: `draft/WEBNOVEL_<...>_bab-<NN>_v<N>.md`
> Sumber ground truth: `...`

**Episode sebelumnya:** <1 kalimat recap, atau "—" jika episode 1>

---

<!-- 300–700 kata -->
<!-- Paragraf pendek, ramah ponsel -->

---

**Bersambung ke Ep. <NN+1>:** <teaser 1 kalimat>
**Catatan sumber:** <fakta dari mana / bagian mana yang fiksi>
```

### 2.3 Peta Serial (Episode Map)

Buat tabel pemetaan di file outline atau di bagian atas episode pertama:

```md
| Episode | Judul | Sumber Bab | Momen inti | Hook/Cliffhanger | Status |
|---:|---|---|---|---|---|
| 01 | ... | Bab 1 | ... | ... | draf |
```

### 2.4 Checklist Episode Serial

- [ ] Bisa dibaca mandiri (ada konteks minimal).
- [ ] Panjang 300–700 kata.
- [ ] Recap + teaser bersambung ada.
- [ ] Tidak ada spoiler berlebihan di teaser.
- [ ] Rujukan ke bab sumber dan ground truth jelas.

---

## Tahap 3 — Storyboard Video YouTube

Storyboard ini adalah rencana produksi, bukan naskah final shoot. Gunakan untuk video format: narasi + teks/ilustrasi/foto stok, slideshow sinematik, animasi sederhana, atau pembacaan cerita.

### 3.1 Tentukan Format Video

Isi blok ini di awal storyboard:

```md
## Format Video
- Judul video: ...
- Judul seri/playlist: "Ayah, Aku Ingin ke Madinah"
- Episode: <NN> dari <total rencana>
- Format: narasi + ilustrasi/foto stok / slideshow / animasi / bacaan cerita
- Target durasi: 3–6 menit (YouTube friendly; Shorts terpisah jika perlu)
- Rasio: 16:9 (YouTube utama) / 9:16 (Shorts, opsional turunan)
- Audiens: orang tua, keluarga Muslim, pembaca cerita inspiratif
- Tone: hangat, reflektif, sinematik, tidak berlebihan
- CTA halus: ajak mendoakan, merenung, / lanjut episode berikutnya (bukan clickbait)
- Sumber episode serial: `draft/SERIAL_<...>_ep-<NN>_v<N>.md`
```

### 3.2 Struktur Video (Beat)

| Bagian | Durasi | Fungsi |
|---|---:|---|
| **Hook** | 0:00–0:15 | Kalimat/visual pembuka yang menahan perhatian (tanpa clickbait) |
| **Judul/Intro** | 0:15–0:25 | Judul episode + identitas seri singkat |
| **Konteks** | 0:25–0:45 | Recap 1–2 kalimat (episode lanjutan) atau konteks tokoh |
| **Adegan 1–3** | inti | Momen cerita utama, naikkan emosi perlahan |
| **Puncak/Resonansi** | 0:45 akhir | Kalimat/doa/gambar yang tertinggal |
| **Outro/CTA** | 10–20 dtk | Lanjut episode berikutnya + doa/refleksi singkat |

### 3.3 Template Storyboard (Tabel Scene-by-Scene)

```md
# Storyboard YouTube — Ep. <NN>: <Judul>

> **[STATUS: DRAF FIKSI / INSPIRASI]**
> Turunan dari: `draft/SERIAL_<...>_ep-<NN>_v<N>.md`
> Sumber ground truth: `...`

## Format Video
- Durasi target: ...
- Format: ...
- Rasio: 16:9
- Narator: Ayah (suara tenang, hangat) / teks on-screen

## Hook (0:00–0:15)
- Teks layar / kalimat pembuka: "..."
- Visual: ...
- Audio: ...

## Storyboard

| Scene | Waktu | Visual (apa yang terlihat) | Teks Layar | Narasi / VO (yang diucapkan) | Audio/Musik | Catatan |
|---:|---:|---|---|---|---|---|
| 1 | 0:00–0:05 | ... | ... | ... | ... | hook |
| 2 | 0:05–0:15 | ... | ... | ... | ... | konteks |
| 3 | ... | ... | ... | ... | ... | adegan inti |
```

### 3.4 Panduan Isi Kolom Storyboard

- **Visual:** deskripsikan komposisi secara sederhana (mis. "close-up tangan di atas sajadah, cahaya lampu redup"; "ilustrasi siluet ayah-anak di masjid"). Hindari instruksi yang butuh wajah nyata anak jika privasi dijaga.
- **Teks layar:** pendek (maks 8–10 kata per layar). Gunakan untuk kutipan kunci, bukan seluruh narasi.
- **Narasi/VO:** kalimat tutur, alami, tidak seperti membaca berita. Satu scene = 1–3 kalimat.
- **Audio/Musik:** mood saja (mis. "musik ambient lembut, tanpa lirik"; "hening, suara malam"). Hindari musik yang bertabrakan dengan nuansa religius/sakral; beri catatan "pilih musik bebas royalti yang sesuai".
- **Catatan:** transisi, penanda emosi, atau peringatan privasi.

### 3.5 Aturan Produksi & Etika Video

- **Privasi anak adalah utama.** Jangan tampilkan wajah/nama lengkap/data sekolah anak tanpa izin eksplisit Ayah/Ibu. Default: gunakan ilustrasi, siluet, foto non-identifikasi, atau teks.
- **Jangan clickbait.** Judul/thumbnail harus jujur dan hangat, bukan sensasional.
- **Tidak memamerkan prestasi anak.** Hindari judul/thumbnail seperti "ANAK HAFAL 8 JUZZ!!" atau framing pamer. Gunakan framing syukur/proses.
- **Kutipan ayat/hadits:** verifikasi sahih; tampilkan sumber di layar/deskripsi.
- **Musik & aset:** catat kebutuhan lisensi (bebas royalti / buatan sendiri). Jangan asumsi aset bebas pakai.
- **Deskripsi video:** sertakan ringkasan singkat, sumber cerita (repo/proyek), dan penafian bila ada bagian fiksi: "Sebagian adegan digambarkan ulang untuk keperluan cerita; fakta keluarga tetap dijaga."
- **Thumbnail (opsional):** usulkan 2–3 opsi teks thumbnail yang jujur dan lembut; hindari wajah anak.

### 3.6 Paket Output YouTube (Opsional)

Jika diminta "paket produksi", tambahkan:

```md
## Paket Produksi
- Judul: ...
- Judul alternatif (2): ...
- Deskripsi YouTube: ...
- Tag/topik: ...
- Chapter timestamp: 0:00 Hook, 0:15 Judul, ...
- Teks thumbnail (2–3 opsi): ...
- Pin comment: ...
- Catatan aset: musik, font, ilustrasi, footage
- Status verifikasi ayat/hadits: ...
```

### 3.7 Checklist Storyboard

- [ ] Sumber serial/bab/ground truth dicantumkan.
- [ ] Hook 15 detik pertama kuat tapi jujur.
- [ ] Setiap scene punya visual, narasi/VO, dan audio.
- [ ] Privasi anak aman (tanpa identitas sensitif).
- [ ] Tidak ada klaim fakta yang dikarang.
- [ ] Kutipan ayat/hadits diverifikasi atau ditandai.
- [ ] CTA halus, tidak clickbait.
- [ ] Durasi total realistis.

---

## Contoh Pemetaan (Repo Ini)

Contoh turunan yang selaras dengan kerangka yang sudah ada:

| Web Novel | Serial | YouTube |
|---|---|---|
| Bab 1 — Empat Kata di Suatu Malam (GT: timeline/arsip Gemini) | Ep. 01 "Empat Kata Itu" (hook: kalimat Rozan) | YT Ep. 01: narasi malam sajadah + teks kutipan + visual lampu redup |
| Bab 4 — Kabar dari Grup Wali Santri (GT: cerita 2026-12-12_hari-pertama-liburan-kelas-a-pondok) | Ep. 04 "Kabar dari Pondok" | YT Ep. 04: visual chat grup (fiktif/ilustrasi), VO Ayah, doa syukur |
| Bab 6 — Cita-Cita Ayah & Bayang-Bayang SMK (GT: cerita/dialog Habibie) | Ep. 06a "Siapa Habibie-mu?" / Ep. 06b "Nilai Jeblok" | YT Ep. 06: dua part, refleksi kebiasaan > mimpi |

*Catatan: pemetaan di atas hanya contoh arah. Bab nyata harus mengikuti `draft/NOVEL_jejak-langkah-menuju-madinah_v1.md` dan persetujuan Ayah.*

---

## Definisi Selesai (Definition of Done)

Sebuah paket konten dianggap selesai bila:

1. Ada file web novel / serial / storyboard di `draft/` dengan nama sesuai konvensi.
2. Semua file kreatif punya label status.
3. Semua file mencantumkan sumber ground truth.
4. Tidak ada fakta keluarga yang dikarang.
5. `[TERBUKA]` tetap terbuka.
6. `HANDOFF.md` diperbarui (ringkas: apa yang dibuat, apa yang menunggu persetujuan Ayah).
7. Arsip sesi dicatat di `referensi/percakapan-ai/<platform>/` + `INDEX.md` (jika ini bagian dari sesi kerja AI).

---

## Penutup

Skill ini bukan mesin pengarang fakta. Ia adalah jembatan: dari catatan hidup yang jujur → menjadi cerita yang bisa dibaca, didengar, dan dirasakan — tanpa kehilangan amanah kebenarannya.
