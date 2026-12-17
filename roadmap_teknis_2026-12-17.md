# Roadmap Teknis Desember 2026 – Mei 2027

**Tanggal**: 17 Desember 2026
**Cakupan**: kode, dependensi, infrastruktur, dan alur kerja di repo ini. Konten, ulasan, dan backlink ada di `gsc_seo_strategy_2026-12-08.md`. Item SEO yang butuh pekerjaan kode dirujuk dengan kodenya (misalnya "SEO P1-2").

**Sumber data** (semua dicek 17 Des):
- `npm run lint`, `npx tsc --noEmit`, `npm audit`, `npm outdated`.
- Pembacaan kode: API booking dan PayPal, form booking, layout, sitemap, analytics, config, middleware.
- Crawl live: 122 URL di `sitemap.xml`, redirect trek 3 hari, DNS `www`.
- Bundle JavaScript live halaman `/booking`, untuk mengetahui mode PayPal yang aktif di produksi.

---

## 1. Ringkasan

1. **Kondisi dasar sehat.** Lint dan typecheck bersih. Ke-122 URL sitemap live mengembalikan 200. Redirect `/treks/3-day-jungle-trek` (SEO P0-3) sudah live sebagai 308.
2. **Ada patch keamanan yang mendesak.** `next@15.5.26` terkena 7 advisory, termasuk satu kritis: remote code execution di Image Optimization API. Patch-nya `15.5.31` (bukan upgrade major). `nodemailer@10.0.12` juga terkena advisory tingkat moderate.
3. **Alur DP PayPal punya dua masalah.**
   - Mode checkout rusak sejak 15 Okt (commit `f3901a2`). Saat ini masalahnya laten: checkout PayPal masih rencana dan belum menjadi metode pembayaran, DP tetap manual.
   - `/api/booking` menulis data DP dari browser ke email tanpa verifikasi, sehingga orang bisa mengirim email booking palsu yang tampak sudah membayar DP. Masalah ini berlaku sekarang.
4. **Tenggat 1 Januari.** Sekitar 70 baris kode memuat "2026" di title, H1, dan label harga dalam 6 bahasa (SEO P1-2). Saat ini semuanya harus diganti manual satu per satu.
5. **Belum ada pengaman otomatis.** Repo ini tidak punya CI, `scripts/seo-check.mjs` hanya dijalankan manual, dan logika harga belum punya test.

**Strategi:** Desember untuk keamanan dan alur uang. Januari untuk pengaman otomatis (CI) dan pekerjaan kode yang dibutuhkan rencana SEO. Februari–Maret untuk template halaman trek dan perbaikan `lang`. April–Mei untuk upgrade besar (Next 16), sebelum musim puncak perjalanan Juni–Agustus.

### Keputusan pemilik (17 Des 2026)

1. **PayPal checkout otomatis: masih rencana, belum dipakai.** DP saat ini manual. Kode checkout dipertahankan dan diperbaiki sebelum dinyalakan (T0-3).

### Keputusan yang masih dibutuhkan dari pemilik

2. **Harga 2027:** apakah harga berubah? Label tahun di title hanya boleh berganti ke 2027 setelah harga dikonfirmasi (T1-1).
3. **`/blog/2-week-sumatra-itinerary-europe-travelers`:** ditulis ulang atau diberi `noindex`? (SEO P0-2, T1-2.)
4. **Folder skill AI (`.claude/skills/impeccable`, `.cursor/skills/impeccable`):** tetap disimpan di repo atau dikeluarkan? (T2-6.)

---

## 2. Temuan audit

### 2.1 Keamanan dependensi

| Paket | Versi | Tingkat | Ringkasan | Perbaikan |
|---|---|---|---|---|
| `next` | 15.5.26 | **Kritis** | 7 advisory: RCE tanpa autentikasi di Image Optimization API lewat SVG, cache poisoning SSG/ISR, DoS di Server Actions, kebocoran cookie HttpOnly di Edge runtime, dan lain-lain | `15.5.31` |
| `nodemailer` | 10.0.12 | Moderate | Parser alamat bisa menambah penerima tak terduga; DoS pra-autentikasi lewat regex SMTP AUTH | `10.6.7` |
| `cross-spawn` (dev, transitif) | 7.0.x | Kritis | Command injection di Windows | `npm audit fix` |
| `source-map-js` (transitif) | <1.2.2 | High | DoS lewat source map | `npm audit fix` |
| `semver`, `minimatch` (dev, transitif) | — | Moderate | ReDoS | `npm audit fix` |

Catatan eksposur: situs di-host di Vercel, dan logo SVG memakai `unoptimized`, jadi tidak lewat Image Optimization. Beberapa advisory juga hanya berlaku untuk self-hosting. Risiko nyatanya lebih rendah daripada label "kritis". Tetap patch sekarang: perubahannya non-major, murah, dan menutup semua celah sekaligus.

### 2.2 Alur booking dan PayPal

**a. Mode checkout PayPal rusak (laten).**
- Commit `f3901a2` (15 Okt) mengubah request di `app/booking/booking-form.tsx:727` menjadi hanya `{ orderId }`.
- Server `app/api/paypal/capture-order/route.ts` masih mewajibkan `packageId` dan `groupSize`, lalu menolak dengan 400 "Please choose a valid package."
- Akibatnya: tamu menyetujui pembayaran di PayPal, tetapi capture selalu gagal, sehingga DP tidak pernah masuk.
- Produksi saat ini memakai mode manual (kode `capture-order` tidak ada di bundle live). Bug ini langsung aktif begitu `NEXT_PUBLIC_PAYPAL_PAYMENT_MODE=checkout` dinyalakan.

**b. Data DP di email booking tidak diverifikasi (aktif sekarang).**
- `app/api/booking/route.ts` menerima `paypalStatus`, `paypalCaptureId`, `paypalDepositAmount`, dan field PayPal lain dari browser, lalu menuliskannya ke email sebagai "Deposit paid".
- Siapa pun bisa mengirim POST langsung ke endpoint ini. Cek origin lolos kalau header `Origin` tidak ada, dan `formAgeMs` diisi sendiri oleh pengirim.
- Akibatnya: bisa masuk email booking palsu yang tampak sudah membayar DP.
- **Mitigasi tanpa kode, berlaku mulai sekarang:** sebelum mengonfirmasi booking, selalu cocokkan capture ID dengan dashboard PayPal.

**c. Celah kecil lainnya.**
- Kalau capture berhasil tetapi pengiriman email gagal (SMTP down), tamu sudah membayar tetapi tidak ada email masuk. Form memang menampilkan error, tetapi tidak meminta tamu mengirim nomor referensi lewat WhatsApp.
- Rate limit booking disimpan di memori (`Map`) per instance serverless. Di Vercel, setiap instance punya hitungan sendiri, jadi batasnya lemah. Ini belum perlu diperbaiki selama spam tidak muncul.

### 2.3 SEO teknis (sisi kode)

| Temuan | Lokasi | Dampak |
|---|---|---|
| `<html lang>` di HTML server selalu `en`. Bahasa lain baru dipasang oleh script di browser | `app/layout.tsx` | Crawler yang tidak menjalankan JavaScript (sebagian Bing dan crawler AI) membaca `/de`, `/fr`, dan lainnya sebagai bahasa Inggris. Header `Content-Language` sudah benar, jadi dampaknya sedikit teredam |
| `lastModified` di sitemap memakai konstanta global (15 Okt untuk semua halaman trek, booking, dan homepage) | `app/sitemap.ts` | Saat halaman trek diperdalam di Januari (SEO P1-1), tanggalnya tidak berubah. Google juga belajar mengabaikan `lastmod` yang tidak akurat |
| IndexNow belum dipasang | `public/` | SEO P1-5 |
| SEO P0-2 belum dikerjakan: artikel PayPal deposit belum di-301, artikel 2 minggu belum di-`noindex` | `app/travel-content.ts:489`, `:3989`, `:4045` | Dua halaman yang ditolak Google masih aktif. Tipe `BlogPost` juga belum punya field `noindex` |
| "2026" tertulis langsung di sekitar 70 baris (title trek 6 bahasa, landing tour, cost guide, label harga) | `app/content/trek-details-i18n.ts`, `app/seo-landing-pages.tsx`, `app/travel-content.ts` | Tenggat 1 Jan (SEO P1-2) |
| Redirect `/en` diatur di dua tempat, begitu juga header `Content-Language` | `next.config.mjs`, `middleware.ts` | Bukan bug, tetapi ada dua tempat yang harus dirawat |
| `www` belum punya DNS | Vercel/DNS | SEO P0-5, pekerjaan infrastruktur, bukan kode |

### 2.4 Pengaman kualitas

- Tidak ada folder `.github/`, jadi tidak ada CI. Vercel langsung men-deploy dari `main`.
- `scripts/seo-check.mjs` (201 baris assertion SEO) hanya dijalankan manual terhadap server lokal.
- `app/booking/pricing.ts` menghitung total dan DP 30%, tetapi belum punya test. Ini satu-satunya logika uang di situs.

### 2.5 Struktur kode dan kebersihan repo

- **Konten tersimpan di file TypeScript yang sangat besar:** `travel-content.ts` 4.619 baris, `trek-details-i18n.ts` 2.248 baris, dan `globals.css` 4.411 baris. Ada juga komponen besar: `home-content.tsx` 1.769 baris dan `booking-form.tsx` 1.098 baris.
- **File yang seharusnya tidak di-commit:** `.claude/settings.local.json` berisi pengaturan lokal dengan path Windows. Folder skill `impeccable` juga tersimpan dua kali di `.claude/` dan `.cursor/` (148 file masing-masing).
- **Root repo berantakan:** ada 4 dokumen strategi GSC, 2 dokumen rencana, `google_sheet_export.csv`/`.xlsx`, dan `READ.ME`. Nama `READ.ME` tidak dikenali GitHub sebagai README.
- **Sisa workaround:**
  - `lucide-react.d.ts` adalah deklarasi tipe manual. Setiap ikon baru harus ditambahkan ke sini, padahal paket `lucide-react` sudah membawa tipenya sendiri.
  - `scripts/fix-next-static-assets.mjs` berjalan di setiap build. Script ini menyalin chunk ke nama tetap dan menulis file placeholder. Kemungkinan besar ini sisa alat preview lama, dan akan bermasalah saat pindah ke Turbopack.
- **Gambar:** folder `public/` berukuran 14 MB, dengan file terbesar 945 KB (`sumatra-forest-fires-orangutan-threat.jpg`). Karena `next/image` dipakai, pengunjung menerima versi yang sudah dioptimasi, jadi prioritasnya rendah.

### 2.6 Versi major yang tertinggal

| Paket | Sekarang | Terbaru | Catatan |
|---|---|---|---|
| `next` / `eslint-config-next` | 15.5 | 16.5 | Next 15.5 masih menerima patch keamanan |
| `react` / `react-dom` | 19.2.6 | 19.3.1 | Naik bersama Next 16 |
| `lucide-react` | 0.511 | 1.94 | Ada ikon yang diganti nama; sekalian buang `lucide-react.d.ts` |
| `eslint` | 9 | 10 | Tunggu dukungan `eslint-config-next` |
| `typescript` | 5.9 | 7.0 | Tunggu dukungan resmi Next |

---

## 3. Prinsip kerja

1. **Keamanan dan alur uang lebih dulu** daripada perbaikan lain.
2. **Jangan ganggu sinyal SEO yang sedang pulih.** Perubahan URL, title, canonical, hreflang, atau sitemap hanya dilakukan kalau ada di rencana SEO. Setiap perubahan pada `app/seo.ts`, `app/sitemap.ts`, `app/layout.tsx`, `next.config.mjs`, atau `middleware.ts` wajib lolos `seo-check`.
3. **Pasang pengaman otomatis sebelum refactor besar.** CI dibangun dulu, baru kemudian refactor.
4. **Perubahan berisiko dikerjakan di branch** dan dicek di Vercel Preview sebelum di-merge ke `main`. Perubahan kecil boleh langsung ke `main` setelah CI aktif.
5. **Upgrade major tidak dilakukan selama Januari–Maret.** Itu musim orang Eropa merencanakan liburan, sekaligus masa pemulihan SEO.

---

## 4. Roadmap

Estimasi waktu adalah perkiraan kasar untuk satu developer yang dibantu agen AI.

### Fase 0. Minggu ini (17–24 Des): keamanan dan alur booking

**T0-1. Patch dependensi** (±1 jam) — *selesai di kode 17 Des, belum di-deploy*
- Hasil: `next` dan `eslint-config-next` 15.5.31, `nodemailer` 10.6.7, ditambah `npm audit fix`. `npm audit` 0 temuan; lint, typecheck, build, dan `seo-check` lolos.
- Jalankan `npm install next@15.5.31 eslint-config-next@15.5.31 nodemailer@^10.6.7`, lalu `npm audit fix`.
- Verifikasi: `npm audit` 0 temuan, lint, `npm run build`, dan `seo-check` lolos.
- Cek di Vercel Preview: kirim satu booking uji, lalu pastikan email masuk.

**T0-2. Jangan percaya data DP dari browser** (±2–3 jam)
- Di `/api/booking`, kalau ada `paypalOrderId`, server mengambil order dari PayPal (`GET /v2/checkout/orders/{id}`). Status, capture ID, dan nominal diisi dari respons PayPal, bukan dari payload.
- Kalau mode PayPal manual atau verifikasi gagal, buang field PayPal dan beri label "DP belum terverifikasi" di email.
- Bisa memakai ulang `paypalRequest` dari `app/api/paypal/paypal.ts`.

**T0-3. PayPal checkout: perbaiki sebelum dinyalakan** (diputuskan 17 Des: checkout masih rencana, kode dipertahankan)
- Tidak mendesak selama DP manual. Kerjakan opsi A sebelum `NEXT_PUBLIC_PAYPAL_PAYMENT_MODE=checkout` diaktifkan.
- **Opsi A, perbaiki** (±2 jam plus uji sandbox):
  - Kirim lagi `packageId` dan `groupSize` dari `booking-form.tsx:727`.
  - Pindahkan pengiriman email ke dalam route capture, supaya pembayaran dan notifikasi tidak bergantung pada browser tamu.
  - Kalau email gagal setelah capture, tampilkan nomor referensi dan minta tamu mengirimnya lewat WhatsApp.
  - Uji end-to-end di sandbox sebelum mengubah `NEXT_PUBLIC_PAYPAL_PAYMENT_MODE`.
- **Opsi B, hapus** (±1 jam): buang route `create-order` dan `capture-order`, SDK loader, serta state checkout di form. Kodenya jadi lebih sederhana, dan DP tetap manual lewat PayPal atau Wise.
- Opsi B tidak dipilih, karena checkout PayPal masih direncanakan.

**T0-4. Keluarkan `.claude/settings.local.json` dari git** (±10 menit)
- Tambahkan file itu ke `.gitignore`, lalu jalankan `git rm --cached` (filenya tetap ada di disk).

### Fase 1. Sebelum 1 Januari: tenggat SEO

**T1-1. Satu konstanta untuk tahun harga** (±2 jam, selesai paling lambat 30 Des) — *selesai di kode 17 Des, belum di-deploy*
- Hasil: `app/content/price-year.ts` berisi dua konstanta, keduanya masih bernilai 2026, sehingga tampilan situs belum berubah.
  - `priceYear` dipakai di 37 baris: title trek 6 bahasa, `/sumatra-orangutan-tour`, cost guide 6 bahasa, dan panduan weekend.
  - `permitFeeYear` dipakai di 4 baris panduan izin Gunung Leuser. Konstanta ini terpisah karena isinya tarif resmi pemerintah, jadi ganti hanya setelah tarif TNGL dicek.
- Buat satu konstanta, misalnya `priceYear`, lalu ganti "2026" yang berarti "tahun harga berlaku" di title, H1, dan label dengan konstanta itu.
- Periksa setiap kemunculan secara manual. Fakta yang memang terikat pada tahun tertentu (kejadian atau data tahun 2026) tetap ditulis "2026".
- **Slug URL tidak diubah**, termasuk `sumatra-orangutan-trekking-cost-price-guide-2026`.
- Pada 1 Jan cukup ubah satu baris, bersamaan dengan update harga di `public/llms.txt` (SEO P1-2).
- Konstanta ini sengaja tidak memakai `new Date().getFullYear()`. Tahun di title hanya boleh berganti setelah harga tahun itu dikonfirmasi.

**T1-2. Kode untuk SEO P0-2** (±2–3 jam)
- Pindahkan isi `/blog/paypal-deposit-bukit-lawang-trek` yang masih berguna ke `/payment-and-deposit`.
- Pasang redirect 301 dari artikel itu, lalu hapus artikelnya dari `blogPosts`, related links (`travel-content.ts:489`), dan sitemap.
- Tambahkan field opsional `noindex` ke tipe `BlogPost` dan dukung di metadata blog dan sitemap. Field ini dipakai untuk artikel 2 minggu kalau pemilik memilih `noindex`.
- Tambahkan assertion untuk keduanya di `seo-check.mjs`.

**Pengingat infrastruktur (bukan kode):** DNS `www` (SEO P0-5) belum dikerjakan. Pada 17 Des, `www.orangutanadventuresumatra.com` masih tidak resolve.

### Fase 2. Januari: pengaman otomatis dan kebersihan

**T2-1. CI di GitHub Actions** (±3 jam)
- Workflow berjalan pada setiap push dan PR: `npm ci`, `npm run lint`, `npx tsc --noEmit`, `npm run build`, menyalakan server, lalu `node scripts/seo-check.mjs`.
- Tambahkan langkah `npm audit --omit=dev --audit-level=high` supaya patch keamanan seperti T0-1 tidak terlewat lagi.

**T2-2. Dependabot** (±30 menit)
- Update keamanan dikirim mingguan dan dikelompokkan dalam satu PR.
- Versi major `next`, `react`, `eslint`, dan `typescript` diabaikan sampai jadwal Fase 4.

**T2-3. Test untuk harga** (±2 jam)
- Pakai `node:test` untuk `calculateBookingPayment`. Node 24 bisa langsung menjalankan `pricing.ts`, karena file itu hanya meng-import tipe.
- Kasus yang diuji: ukuran grup batas, pembulatan DP 30%, dan input tidak valid, memakai data paket tiruan di dalam test.
- Untuk menguji harga paket yang sebenarnya, test perlu meng-import `booking-data.ts`. File itu memakai import tanpa ekstensi yang tidak bisa dibaca Node biasa, jadi perlu dev dependency `tsx`.
- Test ini ikut dijalankan di CI.

**T2-4. IndexNow (SEO P1-5)** (±2 jam)
- Simpan file key di `public/`.
- Buat `scripts/indexnow.mjs` yang mengirim URL dengan `lastmod` berubah sejak pengiriman terakhir. Script ini dijalankan manual setelah deploy, atau lewat GitHub Action setelah deploy Vercel sukses.

**T2-5. `lastModified` sitemap per halaman** (±2 jam, harus selesai sebelum SEO P1-1)
- Tambahkan `dateModified` ke data trek (`app/trek-details.ts`), landing page, dan halaman inti, lalu hapus konstanta global di `app/sitemap.ts`.
- Dengan begitu, saat halaman trek diperdalam di Januari, Google dan Bing melihat tanggal yang benar.

**T2-6. Bersih-bersih repo** (±1–2 jam)
- Ganti nama `READ.ME` menjadi `README.md`.
- Pindahkan dokumen strategi dan rencana ke `docs/`, dan perbarui rujukan antar-dokumen.
- Hapus `google_sheet_export.*` kalau sudah tidak dipakai.
- Hapus `lucide-react.d.ts` kalau typecheck tetap lolos tanpa file itu.
- Uji build tanpa `scripts/fix-next-static-assets.mjs` di Vercel Preview. Kalau hasilnya identik, hapus script itu dari `npm run build`.
- Folder skill AI: keputusan pemilik. Kalau tetap disimpan, cukup satu salinan.

### Fase 3. Februari–Maret: template trek dan `lang` di server

**T3-1. Template halaman trek yang mendukung isi unik (SEO P1-1)** (±1 hari kode; isinya diisi pemilik)
- Perluas tipe trek di `app/trek-details.ts` dan `app/content/trek-details-i18n.ts` dengan field opsional:
  - untuk siapa trek ini dan tingkat kesulitannya;
  - jadwal per jam atau per hari;
  - camp dan makanan;
  - satwa yang *mungkin* terlihat (tanpa janji);
  - FAQ khusus trek (dengan schema `FAQPage`);
  - trek pembanding;
  - artikel terkait.
- `trek-detail-view.tsx` hanya menampilkan bagian yang terisi. Dengan begitu, halaman bisa diperdalam satu per satu tanpa ada bagian kosong.
- Urutan pengerjaan: EN dulu, lalu DE.

**T3-2. `<html lang>` yang benar dari server** (±1 hari, di branch)
- Pecah menjadi dua root layout: `app/(en)/layout.tsx` dengan `lang="en"` untuk route Inggris, dan `app/[locale]/layout.tsx` dengan `lang={locale}`.
- Hapus script `set-document-language`, lalu ubah assertion di `seo-check.mjs` yang sekarang justru mewajibkan script itu.
- Efek samping yang bisa diterima: pindah antar root layout memicu reload halaman penuh. Ini hanya terjadi saat pengunjung mengganti bahasa.
- **Risiko:** perubahan ini menyentuh semua route. Sebelum merge, bandingkan HTML ke-122 URL sitemap sebelum dan sesudah perubahan (canonical, hreflang, JSON-LD, title) dengan sebuah script diff.

**T3-3. Satu tempat untuk redirect dan header bahasa** (±1 jam)
- Redirect `/en` cukup di `next.config.mjs`. `Content-Language` cukup di satu tempat. Kerjakan bersama T3-2.

**T3-4. Rate limit booking yang benar** (bersyarat)
- Kerjakan hanya kalau spam booking mulai lolos. Pakai aturan rate limit Vercel Firewall, tanpa menambah layanan baru.

### Fase 4. April–Mei: upgrade besar (sebelum puncak Juni–Agustus)

**T4-1. Next 16 dan React 19.3** (±1–2 hari, di branch)
- Ikuti panduan upgrade dan codemod resmi Next.js.
- Perubahan yang sudah pasti menyentuh repo ini: `middleware.ts` diganti nama menjadi `proxy.ts`, dan Turbopack menjadi bundler default. Karena itu, T2-6 (menghapus `fix-next-static-assets.mjs`) harus beres lebih dulu.
- Syarat merge: CI hijau, diff HTML 122 URL bersih (memakai script dari T3-2), dan booking uji berhasil di Preview.
- Kalau ada masalah yang belum terselesaikan sampai akhir Mei, tunda upgrade ke September. Next 15.5 masih aman selama tetap di-patch lewat Dependabot.

**T4-2. `lucide-react` 1.x** (±1 jam)
- Sesuaikan nama ikon yang berubah.

**Ditunda:** ESLint 10 dan TypeScript 7 sampai didukung resmi oleh `eslint-config-next` dan Next.

### Dipertimbangkan, belum dijadwalkan

- **Memindahkan blog dari `travel-content.ts` ke file Markdown/MDX per artikel.** Mengedit dan membaca diff jadi jauh lebih mudah, tetapi migrasinya menyentuh semua URL blog dan schema. Kerjakan hanya kalau menambah atau mengedit artikel mulai terasa menyulitkan, dan jangan sebelum rasio index Google ≥ 50%.
- **Memecah `globals.css`** per komponen. Kerjakan hanya bersamaan dengan pekerjaan desain.
- **Fitur add-on UMKM** (`plan_umkm_community_shop.md`). Menunggu keputusan bisnis. Secara teknis, fitur ini menambah pilihan produk di form booking dan baris di email.

### Yang sengaja tidak dikerjakan

- Pindah hosting, framework, atau ke CMS headless. Tidak sebanding untuk operasi satu orang.
- Menambah bahasa atau locale.
- Upgrade major selama Januari–Maret.
- Membuat tahun di title berganti otomatis (alasannya ada di T1-1).

---

## 5. Indikator dan jadwal cek

| Indikator | 17 Des | 31 Jan | 31 Mar | 31 Mei |
|---|---|---|---|---|
| Advisory high/critical di dependensi produksi | 1 kritis (`next`) | 0 | 0 | 0 |
| CI | Tidak ada | Lint, typecheck, build, `seo-check`, audit | + test harga | Sama |
| Field PayPal di email diverifikasi server | Tidak | Ya | Ya | Ya |
| Tempat "2026" ditulis langsung sebagai tahun harga | ±70 baris | 1 konstanta | 1 konstanta | 1 konstanta |
| URL sitemap non-200 | 0 dari 122 | 0 | 0 | 0 |
| `lastModified` sitemap per halaman | Konstanta global | Per halaman | Per halaman | Per halaman |
| Locale dengan `<html lang>` benar di HTML server | 1 dari 6 (en) | 1 dari 6 | 6 dari 6 | 6 dari 6 |
| Versi Next | 15.5.26 | 15.5.31+ | 15.5.x | 16.x |

Jadwal cek:
- **24 Des**: Fase 0 selesai dan ter-deploy.
- **30 Des**: T1-1 siap. Pada 1 Jan, ganti konstanta tahun dan harga di `llms.txt`.
- **15 Jan** (bersamaan dengan cek SEO): CI aktif dan T2-5 selesai sebelum halaman trek mulai diperdalam.
- **31 Mar** (bersamaan dengan review SEO kuartalan): T3-1 dan T3-2 selesai. Putuskan jadi tidaknya upgrade Next 16 di April.
- **31 Mei**: Fase 4 selesai atau ditunda ke September. Jangan ada upgrade major selama Juni–Agustus.
