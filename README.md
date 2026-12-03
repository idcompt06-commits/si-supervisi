# Si-Supervisi v2.0 — Sistem Supervisi Akademik Digital Kurikulum Merdeka

**Si-Supervisi** adalah aplikasi web supervisi akademik digital yang dirancang selaras dengan kebijakan **Kurikulum Merdeka**, **Permendikbudristek No. 16 Tahun 2022 (Standar Proses)**, dan alur percakapan reflektif **Coaching TIRTA**.

Aplikasi ini dikembangkan untuk implementasi internal satuan pendidikan sekaligus dikemas sebagai **Uji Praktik Baik (*Best Practice*)** lintas sekolah di lingkungan KKKS/KKG.

---

## Profil Inovator & Atribusi Pengembang

* **Pengembang Utama:** Imam Syafii, S.Pd.SD., Gr.  
* **Jabatan & Unit Kerja:** Kepala UPTD SDN Moarah 1 / Ketua KKKS Guslah 4 Kec. Klampis, Kab. Bangkalan, Jawa Timur  
* **Status Antarmuka:** *Design Freeze* (Pasal 6 Nota Kesepakatan Pengembangan & Uji Praktik Baik)

---

## Fitur Utama

1. **Siklus Supervisi Akademik Utuh (4 Tahap):**  
   * **Tahap 1 — Pra-Observasi:** Penjadwalan, nomor surat berita acara otomatis, checklist kesiapan perangkat ajar Kurikulum Merdeka (ATP, Modul Ajar, LKPD, Asesmen), serta kesepakatan fokus pengembangan.  
   * **Tahap 2 — Observasi Kelas (16 Indikator):** Instrumen berbasis bukti nyata (*evidence-based*) dengan 4 aspek utama Standar Proses, rubrik skala 1–4 ramah sentuhan (*mobile-first*), dan perhitungan skor otomatis.  
   * **Tahap 3 — Coaching Pasca-Observasi (Alur TIRTA):** Panduan pertanyaan reflektif (*Tujuan, Identifikasi, Rencana Aksi, Tanggung Jawab*) serta penetapan Rencana Tindak Lanjut (RTL) terukur.  
   * **Tahap 4 — Pemantauan RTL & Pengesahan TTD Digital:** Pelacakan progres tindak lanjut (KKG/MGMP, PMM/Ruang GTK, Peer Teaching, Kombel Sekolah) dan kanvas tanda tangan digital Guru & Kepala Sekolah.  
2. **Dashboard Eksekutif & Pemetaan Kompetensi:**  
   * Visualisasi grafik Batang & Radar per aspek Standar Proses serta daftar prioritas pendampingan guru.  
3. **Laporan Resmi A4 & Ekspor Excel Multi-Sheet:**  
   * Cetak Berita Acara individu A4, Rekapitulasi Sekolah A4, dan ekspor `.xlsx` 3 sheet (*Rekapitulasi Sekolah*, *Rincian Skor Per Aspek*, *Monitoring RTL*).  
4. **Sinkronisasi Dual-Cloud & Isolasi Ruang Data:**  
   * Sinkronisasi *real-time* lintas perangkat via **Firebase Realtime Database** serta pencadangan otomatis terstruktur ke **Google Sheets** melalui **Google Apps Script**.  
   * Mendukung isolasi ruang data (`ID Ruang Data`) sehingga data asli sekolah aman terpisah dari data simulasi uji praktik baik.

---

## Struktur Repositori & Deployment (GitHub \+ Vercel)

```
si-supervisi/
├── index.html       # Aplikasi utama single-file (Design Freeze)
├── vercel.json      # Konfigurasi header keamanan & routing Vercel
└── README.md        # Dokumentasi proyek & panduan operasional (SOP)
```

### Langkah Deploy ke Vercel:

1. Unggah seluruh berkas di atas ke repositori GitHub (`main`).  
2. Masuk ke [Vercel Dashboard](https://vercel.com), pilih **Add New… → Project**, lalu impor repositori `si-supervisi`.  
3. Biarkan *Framework Preset* pada **`Other`**, lalu klik **Deploy**.

---

## Standar Operasional Prosedur (SOP) Penggunaan Singkat

### A. Untuk Kepala Sekolah / Tim Supervisi (Supervisor)

1. **Persiapan Awal (Tab Setelan & Guru):**  
   * Pastikan **ID Ruang Data** sesuai identitas sekolah (contoh: `20531184_SDN_MOARAH_1`) dan ubah PIN Admin default (`1234`) menjadi PIN rahasia sekolah.  
   * Tambahkan data guru secara manual atau melalui fitur **Impor Excel (.xlsx)** menggunakan template yang tersedia.  
2. **Tahap 1 — Jadwal & Pra-Observasi:**  
   * Klik **Jadwalkan Supervisi**, pilih guru, tanggal, topik pembelajaran, dan sepakati fokus pengamatan bersama guru.  
3. **Tahap 2 — Observasi Kelas (Bisa via HP/Tablet):**  
   * Buka menu **Siklus → ② Observasi**, pilih skor rubrik (1–4) pada 16 indikator, dan ketik fakta/bukti perilaku belajar di kelas.  
4. **Tahap 3 & 4 — Coaching TIRTA, Pengesahan & Laporan:**  
   * Lakukan diskusi reflektif di menu **③ Coaching**, tetapkan RTL, bubuhkan tanda tangan digital di **④ RTL/TTD**, lalu cetak **Berita Acara A4** atau unduh rekap **Excel Multi-Sheet**.

### B. Untuk Pendidik (Guru)

1. Pilih nama Anda pada pemilih **Peran Pengguna** di bagian kiri bawah (desktop) atau pojok kanan atas (HP).  
2. Lengkapi kesepakatan fokus dan tautan Modul Ajar pada tahap **① Pra-Observasi**.  
3. Setelah observasi dan diskusi coaching selesai, buka menu **RTL & TTD** untuk memperbarui status pelaksanaan tindak lanjut, melampirkan bukti karya, dan membubuhkan tanda tangan digital Anda.

### C. Untuk Uji Praktik Baik / Demonstrasi Lintas Sekolah (KKKS / KKG)

1. Buka tab **Setelan**, ubah sementara **ID Ruang Data** menjadi `DEMO_PRAKTIK_BAIK` (agar tidak mencampuri data asli sekolah).  
2. Klik **Muat Data Simulasi (5 Guru)** pada kartu *Paket Uji Praktik Baik* dan masukkan PIN Admin.  
3. Setelah sesi demonstrasi selesai, kembalikan **ID Ruang Data** ke kode sekolah asli Anda.