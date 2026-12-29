# Analisis & Perbaikan `PRPProgramReport-main-v5.zip`
**Target:** PRD `KBS Digital Checklist — Multi-Site PWA v2.0`  
**Hasil:** `index.html` (v6 perbaikan) + `supabase_fix_site_codes.sql` + `sw.js` + `server.js`

---

## 1. Mengapa Simulasi v5 Tidak Bisa Dijalankan (Akar Masalah)

| # | Masalah | Bukti / Dampak di v5 |
|---|---|---|
| **1 (Kritis)** | **Kode site di Supabase tidak sesuai PRD**: DB menyimpan `RSFTM`, `RSMTR`, `RSHAM`, `KPPSP`, `KPPMBP`, `KPPM94`, `KPPKLP` (tanpa `-`), sedangkan PRD & frontend memakai `RS-FTM`, `RS-MTR`, `KPP-MB`, dst. | `syncFromSupabase()` menimpa `SITES` dengan kode DB, lalu filter `PILOT_SITE_CODE = 'RS-FTM'` tidak cocok dengan `q.sites.code = 'RSFTM'` → **`QR_CODES` menjadi 0**. Modal Scan menampilkan *“Belum ada QR Code aktif untuk site RS-FTM”* dan submit gagal karena `siteObj.dbId` tidak ditemukan. |
| **2 (Kritis)** | **`PILOT_SITE_CODE = 'RS-FTM'` di-hardcode** di v5 (perubahan dari v4), sementara akun simulasi default adalah **Budi (AJM)** dan Reminder meminta QR `AJM - ...`. | `renderQrOptions()` menyembunyikan semua QR AJM; tombol **Isi** di Reminder memanggil `openReminderTask('AJM - ...')` → `QR_CODES.find(...)` mengembalikan `undefined` → **tombol tidak bereaksi**. |
| **3** | **Tidak ada Mode Demo yang benar-benar terpisah.** `initSupabaseClient()` langsung menyinkronkan DB saat halaman dibuka, menimpa 5 data demo dengan 2 baris live. Tombol *“Lanjut Demo”* hanya menutup modal. | Simulasi tidak bisa dijalankan secara mandiri tanpa koneksi/akun Supabase. |
| **4** | **Data demo & jadwal reminder di-hardcode** untuk tanggal Desember 2026 dan hanya 2 site (`AJM`, `RS-FTM`). | Bulan berikutnya KPI langsung 0; 8 site lain tidak pernah muncul di Reminder; KPI kepatuhan Admin memakai angka palsu (`86 + min(12, list.length)` dan array `[94,92,...]`). |
| **5** | **Validasi `X` belum mewajibkan foto** (PRD: keterangan **& foto wajib**), dan `QHSE_ITEMS`/master form tidak diambil dari `form_items`. | Temuan `X` bisa disubmit tanpa bukti foto; form hasil Upload Excel tidak persisten ke `form_items` & `site_qr_codes`. |
| **6** | **Fallback profil memberi akses ke seluruh 10 site** bila baris `public.profiles` belum ada. | Melanggar aturan *Read-Only* (PRD §3): user tanpa akses justru bisa submit. |

---

## 2. Perbaikan yang Diterapkan di `index.html` (v6)

1. **Normalisasi kode site di batas sinkronisasi** (`normalizeSiteCode`, `normalizeQrToken`)  
   Alias DB lama (`RSFTM`, `KPPMBP`, …) otomatis dipetakan ke standar PRD (`RS-FTM`, `KPP-MB`, …) pada `sites`, `site_qr_codes`, `submissions`, dan `profiles.allowed_site_ids`. Aplikasi langsung bisa dipakai **tanpa harus menunggu migrasi DB**.
2. **Pilot mode opsional**: `PILOT_SITE_CODE` default `null` (tampilkan seluruh 10 site sesuai PRD). Untuk uji pilot: `?pilot=RS-FTM`.
3. **Mode Demo terpisah** (`?demo=1` atau tombol **Mode Demo / Supabase Live** di header; tombol *“Lanjut Demo”* kini benar-benar beralih ke demo). Storage key demo terpisah (`kbs_digital_checklist_demo_v6`) + **Reset Demo** mengembalikan data awal.
4. **QR default dibangun otomatis** dari `10 site × master form aktif` (20 QR), sehingga Reminder → **Isi** selalu membuka form yang benar untuk site mana pun.
5. **Tanggal data demo & arsip relatif terhadap hari ini** (`demoDateByDay`, `prevMonthDateISO`), termasuk `prodCode` yang ikut menyesuaikan tanggal.
6. **Reminder dinamis** untuk semua site & form aktif: per shift (`Breakfast/Lunch/Dinner`) untuk form `log`, harian untuk `checklist`, plus pengecekan susulan kemarin → status otomatis `Pending Review`.
7. **KPI nyata**: kepatuhan User & Admin serta grafik 10 site dihitung dari `submissions` + `getMissingReminders()`, tanpa angka hardcoded.
8. **Validasi lengkap**: `X` wajib keterangan **dan** foto bukti; peringatan suhu `< 65°C` tetap tampil dan tercatat sebagai temuan.
9. **Upload Form persisten**: `saveParsedForm()` / `addManualForm()` kini ikut menulis `form_items` dan `site_qr_codes` (20 token) ke Supabase saat Live, selain `forms`.
10. **Keamanan**: user tanpa baris `profiles` dan bukan Admin kini mendapat **Mode Lihat Saja** (`sites: []`), bukan akses 10 site.
11. **PWA offline**: `sw.js` (network-first untuk aset lokal, fallback cache saat offline) + `manifest.json` + ikon.
12. **Lainnya**: `approveSubmission()` mencocokkan `id` atau `dbId`; sinkronisasi saat tabel `submissions` kosong mengosongkan state lokal (tidak menyisakan data demo di mode Live); header preview form tidak lagi memaksa *RS Fatmawati*.

---

## 3. Cara Menjalankan Simulasi

### Opsi A — Mode Demo Lokal (paling cepat, tanpa Supabase / login)
```powershell
cd "PRPProgramReport-fixed"
node server.js
```
Buka **http://localhost:4173/?demo=1**  
*(atau klik tombol **Ke Mode Demo** di header pada mode Live)*

### Opsi B — Live ke Supabase (setelah `supabase_fix_permissions.sql` dijalankan)
Buka **http://localhost:4173/** → klik **Login** → masukkan akun Supabase Auth.  
Indikator header berubah hijau **Supabase Live**.

### Opsi C — Pilot 1 site
Buka **http://localhost:4173/?pilot=RS-FTM** (atau `?pilot=AJM`)

> Catatan: `server.js` memakai CommonJS (`package.json` berisi `"type": "commonjs"`) agar tetap jalan meski folder induk memakai ESM. Bisa juga langsung membuka `index.html` di browser, tetapi PWA/service worker memerlukan `http://localhost` atau HTTPS.

### Langkah Uji End-to-End
1. **Mode User** → pilih akun *Budi Santoso — Ajinomoto* → tab **Reminder** → klik **Isi** pada tugas *Cooking dan Portioning — Dinner (Terlewat)*.
2. Isi Nama Masakan, Suhu `< 65` (muncul peringatan merah), bubuhkan **Paraf Digital**, **Submit** → muncul toast *Pending Review*, jumlah Reminder berkurang.
3. Tab **Scan QR** → klik QR `AJM - Pemeriksaan Kebersihan...` → pilih **X** pada salah satu item → isi keterangan + upload foto → **Submit** (validasi menolak bila foto belum diunggah).
4. Ganti akun ke *Rina Wijaya — RS Fatmawati*, scan QR `AJM - ...` → harus muncul banner **Mode Lihat Saja** dan tombol Submit nonaktif.
5. **Mode Admin** → tab **Ringkasan** → klik **Approve** pada baris `Pending Review` → KPI & tabel terbarui.
6. Tab **Laporan & Export** → pilih form + bulan → **Export CSV** / **Cetak PDF**.
7. Tab **Upload Form** → klik **Simulasi Excel** (`Cooking` / `Kebersihan`) → preview → **Simpan & Aktifkan Form** → QR baru otomatis muncul untuk 10 site.

---

## 4. Migrasi Database yang Disarankan

Jalankan **`supabase_fix_site_codes.sql`** di *Supabase SQL Editor* setelah memastikan `supabase_fix_permissions.sql` aktif. Script ini:
- Mengubah `sites.code` ke format standar ber-hyphen (`RS-FTM`, `KPP-MB`, `KPP-KAL`, …),
- Menyesuaikan prefix `site_qr_codes.qr_token` menjadi `{Site Code} - {Judul Form}`,
- Menyesuaikan `profiles.allowed_site_ids`,
- Idempotent (aman dijalankan ulang).

**Bucket Storage:** pastikan bucket `checklist-assets` sudah ada (public) agar paraf & foto bukti `X` tersimpan di `signature_url` / `photo_url`.

**RLS:** setelah seluruh akun terdaftar, perketat policy `submissions` / `submission_details` berbasis `auth.uid()`, `role`, dan `allowed_site_ids` sesuai PRD §7.
