# BIT Test Management

Aplikasi web untuk mengelola pekerjaan QA dalam satu tempat: dari requirement, test case, eksekusi, evidence, sampai bug dan laporan. Saya membangunnya sendiri karena ingin satu alat yang mengikuti cara kerja tim QA sehari-hari, bukan sebaliknya.

Repo ini hanya etalase. Kode sumbernya disimpan di repo private.

**Coba aplikasinya:** https://btm-bitgroup-staging.vercel.app (lingkungan staging, daftar dengan email lalu masukkan kode OTP)

## Tampilan

Data pada gambar sudah disamarkan.

**Dashboard**: ringkasan status dan progres eksekusi per project

![Dashboard](screenshots/1-dashboard.jpg)

**Test Cycle**: daftar test, status, jumlah langkah, bug, dan tombol eksekusi

![Test Cycle](screenshots/2-test-cycle.jpg)

**Roles & permissions**: hak Create/Update/Delete per fitur untuk setiap peran

![Roles & permissions](screenshots/3-roles-permissions.jpg)

**Automation**: export TC ID, impor hasil automation, dan konvensi nama test

![Automation](screenshots/4-automation.jpg)

**Halaman masuk**: password, kode OTP email, atau Google

![Halaman masuk](screenshots/0-login.jpg)

## Fitur

**Planning**
- Requirement, release, sprint, fase, dan test plan
- Requirement Traceability Matrix (RTM) yang menghubungkan requirement ke test case dan hasil eksekusi

**Repository test case dan Test Cycle**
- Test case tersusun per folder, lengkap dengan langkah dan expected result
- Test cycle untuk eksekusi: status per langkah, evidence gambar, dan riwayat run
- Evidence tersimpan di storage privat dan hanya bisa dibuka lewat link bertanda tangan

**Bug dan ticket**
- Epic, Kanban, daftar, dan kalender
- Bug terhubung langsung ke langkah test yang gagal

**Dashboard dan laporan**
- Ringkasan progres per project dan per cycle
- Laporan harian, mingguan, bulanan, log eksekusi, dan log defect dalam format Excel
- Export test cycle ke PDF dengan gambar evidence, dan arsip export

**Otomasi dan integrasi**
- Hasil automation dari pipeline CI/CD bisa dikirim langsung ke test cycle (Playwright JSON, JUnit, atau TestNG XML) dengan token per project
- Webhook GitHub dan GitLab: commit atau pull request yang menyebut key ticket otomatis tertaut ke ticket itu
- Notifikasi email untuk tugas baru, mention, dan jatuh tempo

**Akses dan keamanan**
- Peran dan hak Create/Update/Delete per fitur, diatur Superadmin lewat matriks akses
- Hak akses ditegakkan di database lewat Row Level Security, bukan hanya disembunyikan di tampilan
- Masuk dengan password atau kode OTP email, login Google, 2FA, dan CAPTCHA
- Kode bantuan verifikasi untuk Superadmin bila user tidak bisa membuka email
- Log aktivitas dan tempat sampah untuk memulihkan data yang terhapus

**Lainnya**
- Bahasa Indonesia dan Inggris
- Tema terang dan gelap
- Pencarian di semua project (Ctrl+K)

## Teknologi

- Next.js (App Router), React, TypeScript, Tailwind CSS
- Supabase: Postgres, Auth, Storage, Realtime, Edge Functions, pg_cron
- Vercel untuk hosting, dengan fungsi Python untuk membuat laporan Excel
- Cloudflare Turnstile untuk CAPTCHA, Brevo untuk email

## Cara saya mengembangkannya

Setiap perubahan melewati tiga lingkungan dengan data yang terpisah:

1. **Local**: Supabase berjalan di Docker, email OTP ditangkap server email lokal
2. **Staging**: branch `staging`, diuji dulu di sini
3. **Production**: branch `main`, hanya menerima perubahan yang sudah lolos di staging

Perubahan skema database ditulis sebagai file migrasi, dicoba di Local, lalu dijalankan ke Staging sebelum Production.

## Hak cipta

Copyright © 2026 [tommorowsunday](https://github.com/tommorowsunday). All rights reserved.

Dilarang memakai, menyalin, atau membuat ulang aplikasi ini tanpa izin tertulis. Lihat [LICENSE](LICENSE). Untuk pertanyaan atau izin: tomorrowsunday.business@gmail.com
