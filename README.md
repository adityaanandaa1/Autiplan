<div align="center">

# AutiPlan

**Aplikasi Penjadwalan Visual Ramah Sensorik untuk Anak dengan *Autism Spectrum Disorder* (ASD) dan Pengasuh**

[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.12+-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![Firebase](https://img.shields.io/badge/Firebase-Auth%20%7C%20Firestore%20%7C%20FCM-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com)
[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers%20%26%20KV-F38020?logo=cloudflare&logoColor=white)](https://workers.cloudflare.com)
[![Accessibility](https://img.shields.io/badge/Accessibility-WCAG%20%26%20TalkBack%20Audited-4F8F6A)](#kualitas-kode--aksesibilitas)

[Tentang](#-latar-belakang--solusi) •
[Fitur Utama](#-fitur-utama) •
[Prinsip Desain](#-prinsip-desain-ramah-sensorik) •
[Arsitektur](#-arsitektur--teknologi) •
[Instalasi](#-memulai-getting-started) •
[Hasil Uji Coba](#-evaluasi--uji-kelayakan) •
[Tim Pengembang](#-tim-pengembang)

</div>

---

## Latar Belakang & Solusi

Anak dengan spektrum autisme (*Autism Spectrum Disorder* / ASD) memiliki kebutuhan tinggi terhadap prediktabilitas dan keteraturan rutinitas harian. Perubahan jadwal yang terjadi secara mendadak sering kali memicu beban kognitif berlebih, kebingungan, kecemasan (*anxiety*), hingga tantrum. Di sisi lain, orang tua atau pengasuh (*caregiver*) kerap kesulitan mengomunikasikan perubahan rencana harian secara tenang dan terstruktur.

**AutiPlan** dirancang menggunakan pendekatan *Design Thinking* dan prinsip *Human-Computer Interaction* untuk menjembatani komunikasi rutinitas antara pengasuh dan anak. Aplikasi ini mengintegrasikan ekosistem **dua peran (*dual-role*)** secara *real-time* dan memberikan kendali penjadwalan cerdas bagi orang tua sekaligus menghadirkan antarmuka visual yang tenang, terprediksi, dan bebas distraksi sensorik bagi anak.

---

## Fitur Utama

### 1. Sisi Orang Tua / Pengasuh (*Caregiver*)
* **Manajemen Jadwal Multi-Anak:** Mengelola jadwal harian dan mingguan secara terpisah untuk setiap profil anak lengkap dengan preferensi sensorik (*hal yang disukai & dihindari*).
* **Katalog Template Rutinitas Cepat:** Tersedia **23 template aktivitas terstruktur** dan **4 paket rutinitas siap pakai** (*Pagi, Sekolah & Siang, Sore & Olahraga, Malam & Spiritual*) dengan validasi bentrok otomatis.
* **Kegiatan Berulang (*Recurring Activities*):** Pengaturan jadwal rutin mingguan (Senin–Minggu) yang diperluas secara otomatis setiap pergantian hari.
* **Deteksi Bentrok & Rekomendasi Slot Kosong:** Mencegah jadwal bertumpukan secara *real-time* melalui peringatan bernada tenang serta rekomendasi jam kosong terdekat.
* **Mesin Saran Cerdas (*Rule-Based Suggestion Engine*):**
  * *Waktu Tenang (Quiet Time):* Mengingatkan jeda bebas layar minimal 30 menit sebelum waktu tidur.
  * *Jeda Transisi:* Menjaga jeda antar-aktivitas (minimal 10 menit) agar anak tidak kewalahan saat berpindah kegiatan.
  * *Latihan Mandiri:* Merekomendasikan penyederhanaan instruksi saat anak konsisten menyelesaikan kegiatan tepat waktu selama 5 hari berturut-turut.
  * *Pengisian Hari Kosong:* Menyarankan aktivitas positif berdasarkan minat anak pada hari tanpa jadwal.
* **Pratinjau & Pengiriman Perubahan ("Dulu ➔ Sekarang"):** Setiap perubahan jam, ikon, atau nama kegiatan wajib disertai alasan singkat dan dapat dipratinjau sebelum dikirim ke perangkat anak.
* **Penautan Perangkat 6 Digit & Notifikasi Push (FCM):** Menghubungkan ponsel anak cukup dengan kode pasang (*pairing code*) 6 digit berbatas waktu tanpa perlu login email di perangkat anak, dilengkapi notifikasi *push* instan saat anak melihat perubahan jadwal atau menekan tombol darurat.
* **Panduan Interaktif (*Live Tutor*) & Pemulihan Akun:** Dilengkapi panduan awal 5 langkah di dalam aplikasi serta pemulihan kata sandi terintegrasi melalui *Android App Links*.

### 2. Sisi Anak (*Child*)
* **Antarmuka Ramah Sensorik (*Calm Sensory UI*):** Dirancang tanpa warna merah tajam, tanpa hitam pekat (`#000000`), tanpa gradien mencolok, serta bebas dari animasi memantul (*bounce*), suara kejut, atau getaran berlebih.
* **Mode Hanya-Lihat (*Read-Only Protection*):** Bebas dari tombol tambah, ubah, atau hapus jadwal untuk mencegah salah tekan dan menurunkan beban kognitif anak.
* **Pemberitahuan Perubahan Tenang ("Dulu ➔ Sekarang"):** Perubahan jadwal ditampilkan melalui banner lembut di bagian atas daftar dan halaman komparatif visual beserta pesan penenang dari orang tua bukan *pop-up* mendadak.
* **Ceklis Langkah Terurai & Mode Mandiri:** Memecah aktivitas menjadi langkah-langkah konkret yang dapat dicentang satu per satu hingga tuntas, atau diringkas otomatis ketika *Mode Mandiri* aktif.
* **Pengingat Jadwal Lokal (*Silent/Calm Local Reminders*):** Pengingat otomatis di perangkat anak sebelum kegiatan dimulai menggunakan kanal notifikasi yang tenang.
* **Tombol Darurat Satu Sentuhan (*Emergency Call*):** Tombol bantuan cepat untuk menghubungi nomor telepon utama pengasuh (beserta eskalasi ke kontak cadangan setelah 30 detik) ketika anak merasa cemas.
* **Personalisasi 3 Tema Pastel:** Pilihan palet warna menenangkan (*Laut Tenang*, *Padang Hijau*, dan *Pagi Hangat*) yang dapat dipilih sendiri oleh anak.

---

## Tangkapan Layar Aplikasi

### Antarmuka Pengasuh (*Caregiver*)
| Pemilihan Peran | Beranda Pengasuh | Manajemen Jadwal | Profil & Pengaturan |
| :---: | :---: | :---: | :---: |
| <img src="screenshots/01_pilih_peran.jpg" width="210" alt="Pemilihan Peran" /> | <img src="screenshots/02_beranda_orang_tua.jpg" width="210" alt="Beranda Pengasuh" /> | <img src="screenshots/03_jadwal_orang_tua.jpg" width="210" alt="Manajemen Jadwal" /> | <img src="screenshots/04_akun_orang_tua.jpg" width="210" alt="Profil dan Pengaturan" /> |

### Antarmuka Anak (*Sensory-Friendly View*)
| Jadwal Hari Ini | Ceklis Langkah | Apresiasi Selesai | Panggilan Darurat | Pilihan Tema |
| :---: | :---: | :---: | :---: | :---: |
| <img src="screenshots/05_jadwal_anak.jpg" width="180" alt="Jadwal Hari Ini" /> | <img src="screenshots/06_ceklis_langkah_anak.jpg" width="180" alt="Ceklis Langkah Kegiatan" /> | <img src="screenshots/07_selesai_maskot.jpg" width="180" alt="Apresiasi Maskot" /> | <img src="screenshots/08_panggilan_darurat.jpg" width="180" alt="Panggilan Darurat" /> | <img src="screenshots/09_pilih_tema_anak.jpg" width="180" alt="Pilihan Tema Warna" /> |

---

## Prinsip Desain Ramah Sensorik

Seluruh komponen antarmuka AutiPlan dibangun di atas token desain terpusat (`lib/core/theme/`) yang mengacu pada pedoman aksesibilitas neurodivergensi:

1. **Prediktabilitas Tata Letak:** Struktur kartu dan urutan informasi konsisten di setiap layar sehingga mudah dipindai tanpa kejutan visual.
2. **Satu Aksi Utama per Layar:** Meminimalkan kebingungan pengambilan keputusan (*decision fatigue*) pada anak.
3. **Transisi Halus & Terkendali:** Hanya menggunakan transisi *fade* atau *slide* singkat (`150–200 ms`, `Curves.easeOut`) tanpa efek pegas, *shimmer*, atau *confetti*.
4. **Tipografi Inklusif & Responsif:** Menggunakan font **Lexend** (tinggi baris 140% untuk keterbacaan optimal bagi anak) dan **Inter** (untuk kepadatan informasi sisi pengasuh), serta menghormati skala ukuran teks sistem (*dynamic text scaling*).
5. **Bahasa Non-Menghakimi:** Kegiatan yang terlewat tidak pernah diberi label merah atau kata *"Terlambat"* demi menjaga regulasi emosi anak.

---

## Arsitektur & Teknologi

```mermaid
flowchart LR
    P["Perangkat Pengasuh<br/>(Flutter App)"]
    C["Perangkat Anak<br/>(Flutter App)"]
    FA["Firebase Auth<br/>& App Links"]
    FS[("Cloud Firestore<br/>Offline-First & Rules")]
    CW["Cloudflare Worker<br/>(Pairing & Notify API)"]
    KV[("Cloudflare KV<br/>Rate Limiter")]
    FCM["Firebase Cloud<br/>Messaging (HTTP v1)"]

    P <-->|"Email Auth"| FA
    C <-->|"Anon Session"| FA
    P <-->|"Real-time Sync"| FS
    C <-->|"Read / Check-in"| FS
    P -->|"Buat Kode 6 Digit"| CW
    C -->|"Klaim Kode & Trigger Push"| CW
    CW <-->|"Batas Percobaan"| KV
    CW <-->|"Verifikasi JWT & Baca Dokumen"| FS
    CW -->|"Kirim Push Darurat / Dilihat"| FCM
    FCM -->|"Notifikasi Instan"| P
```

### Tech Stack

| Lapisan | Teknologi | Peran dalam Sistem |
|---|---|---|
| **Mobile Client** | Flutter 3 & Dart 3.12+ | Aplikasi lintas platform (fokus utama Android, `minSdk 23`) |
| **State & Routing** | Riverpod 2 & GoRouter 15 | Manajemen state reaktif, *session redirect guard*, & *deep linking* |
| **UI & Notifikasi Lokal** | Lucide Icons & `flutter_local_notifications` | Ikonografi bersih & pengingat jadwal berbasis zona waktu lokal |
| **Auth & Database** | Firebase Auth & Cloud Firestore | Autentikasi pengasuh, sesi anonim anak, sinkronisasi *offline-first*, & *family-scoped security rules* |
| **Edge Backend** | Cloudflare Workers (TypeScript) & `jose` | Verifikasi token JWT RS256, pembuatan/klaim kode pasang 6 digit, & pengiriman FCM HTTP v1 |
| **Proteksi & Hosting** | Cloudflare KV & Firebase Hosting | *Rate limiting* klaim kode pasang (per UID & per IP/IPv6 `/64`) serta verifikasi *Android App Links* (`assetlinks.json`) |

### Kualitas Kode & Aksesibilitas
* **460+ Pengujian Otomatis Flutter (`test/`):** Mencakup *unit test* aturan jadwal, *recurrence*, mesin saran, repositori Firestore, hingga *widget test* alur pengasuh dan anak.
* **Audit Aksesibilitas Otomatis (`test/accessibility_test.dart`):** Memvalidasi ukuran target sentuh minimal `48×48 dp`, kelengkapan label pembaca layar (*Semantics / TalkBack*), dan rasio kontras teks WCAG hingga skala teks `1.3x` di ketiga tema warna anak.
* **77 Pengujian Edge Worker (`worker/test/`) & 10 Pengujian Firestore Rules (`firebase/tests/`):** Memastikan keamanan isolasi data antar-keluarga, pembatasan hak tulis perangkat anak, serta ketahanan *rate limiter*.

---

## Struktur Direktori

```text
Autiplan/
├── assets/fonts/                # Bundel font lokal Inter & Lexend (tanpa fetch internet)
├── lib/
│   ├── core/                    # Token desain (warna, tipografi, radius), clock, router, & reusable widgets
│   ├── data/                    # Models, repository Firestore, diff sync, sesi, push FCM, & local reminder
│   ├── domain/                  # Pure Dart business rules: jadwal, bentrok, recurrence, template, & suggestion engine
│   ├── features/
│   │   ├── onboarding/          # Sambutan peran, daftar/masuk, lupa sandi (App Links), profil awal, & tautan kode 6 digit
│   │   ├── caregiver/           # Beranda, kalender jadwal, template rutinitas, Live Tutor, saran, notifikasi, & akun
│   │   ├── child/               # Jadwal anak, komparasi perubahan, ceklis langkah, layar berhasil, darurat, & tema
│   │   └── common/              # Pemetaan pesan galat yang tenang & konsisten
│   ├── firebase_options.dart    # Konfigurasi platform Firebase (FlutterFire)
│   ├── app.dart                 # Konfigurasi MaterialApp.router, lokalisasi id_ID, & tema dinamis
│   └── main.dart                # Entry point aplikasi & injeksi provider
├── worker/                      # Serverless API Cloudflare Worker (TypeScript + Vitest)
│   ├── src/                     # Verifikasi JWT Firebase, endpoint /pairing/*, /notify, & klien REST Firestore/FCM
│   └── test/                    # Unit test backend Worker
├── firebase/
│   ├── firestore.rules          # Aturan keamanan Firestore berbasis anggota keluarga & peran perangkat
│   └── tests/                   # Pengujian aturan keamanan dengan Firebase Emulator & Vitest
├── public/                      # Halaman fallback reset kata sandi & .well-known/assetlinks.json (App Links)
├── test/                        # Unit, widget, dan accessibility test suite Flutter
└── screenshots/                 # Dokumentasi tangkapan layar antarmuka aplikasi
```

---

## Memulai (*Getting Started*)

### Prasyarat
* **Flutter SDK** (versi *stable* terbaru dengan Dart `^3.12.2`)
* **Node.js 20+** & **npm** (opsional, untuk menjalankan atau menguji Cloudflare Worker dan Firestore Rules)
* Perangkat Android atau Emulator (`minSdk 23` / Android 6.0+)

### 1. Menjalankan Aplikasi Mobile (Flutter)

```bash
# 1. Clone repositori
git clone https://github.com/adityaanandaa1/Autiplan.git
cd Autiplan

# 2. Pasang dependensi paket Dart/Flutter
flutter pub get

# 3. Jalankan aplikasi (tanpa Worker URL akan otomatis memakai mode fallback lokal untuk endpoint pairing/push)
flutter run

# Opsional: Jalankan dengan endpoint Cloudflare Worker aktif
flutter run --dart-define=WORKER_URL=https://<nama-worker-anda>.workers.dev
```

> **Catatan Konfigurasi Firebase:** Proyek ini menyertakan konfigurasi klien proyek pengembangan agar siap diuji. Jika Anda ingin menghubungkan ke proyek Firebase milik sendiri, jalankan `flutterfire configure` untuk memperbarui `lib/firebase_options.dart` dan `android/app/google-services.json`, lalu terapkan aturan keamanan di `firebase/firestore.rules`.

### 2. Menjalankan Analisis & Pengujian

```bash
# Analisis statis kode Flutter/Dart
flutter analyze

# Jalankan seluruh unit, widget, dan accessibility test Flutter
flutter test

# Jalankan unit test backend Cloudflare Worker
cd worker
npm install
npm test
```

*(Opsional)* Untuk menguji aturan keamanan Firestore secara lokal dengan Firebase Emulator:
```bash
cd firebase/tests
npm install
npx firebase emulators:exec --only firestore "npm test"
```

### 3. Menjalankan / Men-deploy Cloudflare Worker *(Opsional)*

1. Salin berkas `worker/.dev.vars.example` menjadi `worker/.dev.vars` (berkas ini sudah diabaikan oleh Git).
2. Isi `FIREBASE_PROJECT_ID` dan JSON *Service Account* Firebase pada `worker/.dev.vars` untuk pengembangan lokal (`npx wrangler dev`), atau simpan sebagai *secret* terenkripsi saat produksi:
   ```bash
   cd worker
   npx wrangler secret put FIREBASE_SERVICE_ACCOUNT
   npx wrangler deploy
   ```

---