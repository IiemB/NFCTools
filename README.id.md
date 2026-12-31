<p align="center">
  <img src="content/banner.png" alt="NFCTools: baca, emulasikan, dan kelola tag NFC di iPhone Anda">
</p>

# NFCTools untuk iOS 📱⚡

<p align="center">
  <b>Rangkaian diagnostik NFC nirsentuh, emulasi kartu virtual, dan pendamping Pusat Kontrol lengkap untuk iOS.</b>
</p>

<p align="center">
  <a href="README.md">English</a> | <b>Bahasa Indonesia</b>
</p>

---

> [!NOTE]
> Beberapa rilis merupakan **versi beta** yang digunakan untuk menguji fitur baru serta mengumpulkan masukan. Versi ini ditandai dengan label *beta* pada halaman Rilis, nama berkas, dan di dalam aplikasi. Versi beta dari aplikasi dan tweak **berfungsi selama waktu terbatas sejak dibuat** (biasanya 14 hari; tanggal berakhirnya ada di catatan rilis dan di Pengaturan aplikasi). Setelah itu, aplikasi akan menampilkan layar pembaruan dan fitur emulasi pada tweak/CLI akan dinonaktifkan. Unduh versi terbaru dari **[Rilis](https://github.com/IiemB/NFCTools/releases/latest)** untuk melanjutkan. Rilis reguler (non-beta) tidak memiliki masa kedaluwarsa.

---

## 🌟 Ringkasan

**NFCTools** adalah toolkit diagnostik NFC serbaguna, emulasi kartu virtual, dan manajemen kartu yang dirancang khusus untuk iOS. Aplikasi ini memadukan antarmuka native SwiftUI dengan tweak jailbreak opsional untuk membaca tag tingkat rendah, diagnostik kartu mendalam, pengelolaan kartu yang fleksibel, emulasi kartu virtual, serta integrasi langsung ke sistem iOS.

---

## 📥 Unduh

Dapatkan versi terbaru di **[Halaman Rilis](https://github.com/IiemB/NFCTools/releases/latest)**. Berkas versi beta menyertakan kata `beta` pada nama berkasnya (`NFCTools_<version>-beta+<build>.ipa`, `NFCTools_Plus_<version>~beta+<build>_…deb`).

---

## 📱 Aplikasi NFCTools (Aplikasi Utama)

Aplikasi utama dikemas sebagai berkas `.ipa` mandiri (dipasang via TrollStore) yang memberikan akses langsung ke hardware, analisis mendalam terhadap tag, serta emulasi kartu virtual langsung dari aplikasi.

### 📡 Diagnostik & Pemindaian Tag
- **Deteksi Teknologi Universal**: Memeriksa kartu ISO 14443 Tipe A, ISO 14443 Tipe B, ISO 15693 (Vicinity), FeliCa, dan MIFARE.
- **Pemeriksaan Hardware Mendalam**: Melihat UID / PUPI (panjang 4, 7, 8, 10, dan 12 bita), ATQA, SAK, struktur memori, informasi pabrikan, dan parameter protokol. Tekan dan tahan properti mana pun untuk menyalin nilainya.
- **Pembacaan NDEF & Penguraian Payload**: Otomatis mendekode teks NDEF, URI/URL, serta rekaman payload mentah.
- **Pemeriksaan Status Tulis NDEF**: Mendeteksi status proteksi/kunci fisik tag dan kesiapan tulis langsung saat dipindai.

### ⚡ Emulasi Kartu Virtual
- **Pancarkan Kartu Virtual Tersimpan**: Emulasikan kartu NFC yang telah disimpan langsung dari iPhone sebagai kartu nirsentuh virtual.
- **Pengiriman Identitas Khusus (Custom UID)**: Memancarkan UID kustom ke pembaca kartu eksternal maupun ponsel lain.
- **Umpan Balik Haptik Interaktif**: Getaran haptik responsif akan memicu saat pembaca kartu eksternal melakukan kontak RF dengan kartu virtual Anda.
- **Applet Virtual NDEF Tipe 4**: Merespons perintah standar APDU SELECT dan READ BINARY sehingga payload NDEF dapat dibaca dengan lancar oleh perangkat lain.
- **Emulasi dengan NFCTools Plus**: Jika tweak terpasang, aplikasi dapat menyerahkan tugas emulasi ke tweak sehingga Anda mendapatkan overlay melayang kecil dengan tombol Stop alih-alih layar emulasi penuh.

> **ℹ️ Mengapa jenis kartu (ATQA/SAK) kartu yang diemulasikan tidak bisa diubah**
>
> Emulasi dapat memancarkan **UID** kustom, tetapi **tidak dapat** mengatur **ATQA** atau **SAK** kustom —
> dua byte "jenis kartu" yang pertama kali diperiksa oleh pembaca. Di iPhone, kedua nilai ini ditentukan
> oleh pengontrol NFC Apple, bukan oleh aplikasi: pengontrol menurunkannya dari layanan yang ditawarkan
> kartu yang diemulasikan. Karena aplikasi mengemulasikan kartu **ISO-DEP / Tipe 4** agar data NDEF dapat
> dibaca, pengontrol selalu menampilkan **SAK `0x20`** beserta ATQA yang sesuai — terlepas dari nilai asli
> tag tersebut.
>
> Artinya dalam praktik:
> - Pembaca yang hanya memeriksa **UID** tetap berfungsi normal.
> - Pembaca yang mewajibkan **ATQA/SAK yang persis sama**, atau jenis kartu tertentu seperti **MIFARE
>   Classic** (SAK `0x08`), akan menolak tag yang diemulasikan. MIFARE Classic juga bergantung pada
>   algoritma kepemilikan **Crypto1**, yang tidak dapat diemulasikan oleh iPhone mana pun.
>
> Ini adalah batasan perangkat keras/sistem operasi, bukan fitur yang hilang — dikonfirmasi melalui
> pengujian langsung dan rekayasa balik (reverse engineering) driver NFC iOS. **Untuk salinan yang persis
> dan diterima semua pembaca, kloning tag ke kartu "magic" Gen4 UMC** menggunakan *Kloning Tag Magic &
> Penulisan UID* di bawah.

### 🗃️ Brankas Kartu & Pengelolaan
- **Penyimpanan Lokal Terenkripsi**: Simpan tag hasil pindaian dengan nama panggilan kustom, lebih dari 50+ ikon SF Symbols, dan pilihan warna aksen.
- **Catatan Pribadi**: Tambahkan catatan teks bebas ke tag mana pun di layar Ubah. Catatan muncul di bagian atas detail tag, di atas propertinya, dan hanya saat tidak kosong.
- **Editor Data**: Buat dan ubah rekaman NDEF Teks (multi-baris) dan URL.
- **Beranda Tumpukan Kartu**: Tag tersimpan tampil sebagai tumpukan kartu dengan warna dan ikon masing-masing. Geser ke kiri atau kanan untuk berpindah (berputar terus), ketuk **▶** untuk emulasi, atau ketuk kartu untuk membuka detailnya.
- **Atur Urutan**: Ubah urutan kartu di **Pengaturan › Tag › Urutkan Tag**; ekspor seluruh koleksi dari bagian yang sama.
- **Cadangan Portabel (`.nftag`)**: Ekspor dan impor berkas tag individual dilengkapi layar verifikasi keamanan untuk berbagi atau memulihkan koleksi kartu.

### 🏷️ Kloning Tag Magic & Penulisan UID
- **Dukungan Kartu Magic**: Mengirim perintah langsung (transceive) untuk menulis dan mengkloning UID kustom ke kartu fisik yang mendukung penulisan ulang.
- **Protokol yang Didukung**: Gen3 APDU, Magic Tipe 2 (NTAG21x / MIFARE Ultralight dengan kalkulasi checksum BCC otomatis dan perlindungan bita pabrikan), serta tag Gen4 UMC.

### 🩺 Diagnostik & Laporan Masalah
- **Halaman Diagnostik**: Pemeriksaan status dalam bahasa yang mudah dipahami mencakup versi iOS, model iPhone, instalasi, pembacaan tag, emulasi, chip NFC, layanan NFC, penyimpanan, tag tersimpan, dan status NFCTools Plus. Ditampilkan saat peluncuran pertama atau kapan saja melalui **Pengaturan › Diagnostik**.
- **Kirim Laporan ke Pengembang**: Dari Pengaturan › Diagnostik, kirimkan hasil pengujian, model perangkat, versi iOS, catatan tambahan (opsional), serta log aplikasi langsung ke pengembang. Log dienkripsi di perangkat Anda sehingga hanya pengembang yang dapat membukanya. Anda akan menerima ID laporan untuk dilampirkan jika berdiskusi di GitHub.

### 🎨 Pengalaman Pengguna Native
- **100% Native SwiftUI**: Antarmuka modern dengan transisi kartu yang halus, mendukung tema gelap/terang, animasi radar kustom, serta VoiceOver dan Kurangi Gerakan.
- **Widget Layar Utama & Layar Terkunci**: Widget Layar Utama 8-slot dan 4 widget melingkar di Layar Terkunci (iOS 16+) untuk memulai emulasi dalam sekali ketuk. Pengaturan menyediakan pratinjau langsung sesuai tampilan widget aslinya.

---

## ⚙️ NFCTools Plus (Tweak Jailbreak)

Tweak ini didistribusikan sebagai paket `.deb` mandiri untuk jailbreak rootless dan RootHide (Dopamine, RootHide), menghadirkan akses cepat emulasi kartu virtual langsung dari antarmuka sistem iOS.

### 🎛️ Emulasi Cepat dari Pusat Kontrol (Control Center)
- **Tombol Pintas Khusus**: Empat tombol Pusat Kontrol ("NFC Tag 1–4") untuk memulai emulasi kartu dari mana saja di perangkat Anda, bahkan saat layar terkunci (dengan auto-stop aktif).
- **Pengaturan Tombol di Aplikasi**: Tautkan kartu tersimpan ke masing-masing slot di **NFCTools › Pengaturan**, dilengkapi pratinjau tampilan tombol. Selanjutnya, tambahkan tombol tersebut melalui **Pengaturan iOS › Pusat Kontrol**.
- **HUD Melayang Interaktif**: Status overlay di layar menampilkan nama kartu virtual yang sedang aktif, UID, animasi gelombang transmisi, dan tombol penghenti cepat (Stop).
- **Penghenti Otomatis (Auto-Stop)**: Emulasi akan selalu berhenti secara otomatis setelah 5–30 detik (standar: 10 detik).

### 💻 Antarmuka Baris Perintah / CLI (`nfctools`)
Perangkat baris perintah dengan hak akses root yang dapat diakses melalui Terminal atau SSH:
```sh
nfctools emulate <slot 1-4 | uuid | uid | nama>  # Mulai emulasi tag (tanpa perlu slot)
nfctools stop                                    # Hentikan emulasi yang sedang berjalan
nfctools list [-v]                               # Tampilkan kartu tersimpan dan penugasan slot
nfctools show <slot 1-4 | uuid | uid | nama>     # Tampilkan properti dan rekaman kartu
nfctools assign <slot 1-4> <nama|uid|uuid|none>  # Tetapkan kartu ke slot Pusat Kontrol
nfctools autostop [5-30]                         # Lihat atau ubah batas waktu auto-stop (detik)
nfctools config                                  # Tampilkan konfigurasi slot dan auto-stop
nfctools status                                  # Tampilkan status emulasi saat ini
nfctools help                                    # Bantuan (dan tanggal kedaluwarsa pada versi beta)
```

---

## 📲 Kompatibilitas & Pemasangan

### Kebutuhan Perangkat
- iPhone dengan kontroler NFC yang mendukung akses langsung hardware (misal: iPhone 12 / 13). Perangkat uji utama: **iPhone 12 mini, iOS 16.1.2**.
- Halaman Diagnostik di aplikasi akan memberi tahu apakah iPhone dan jenis instalasi Anda dapat menggunakan masing-masing fitur.

### Perangkat yang Sudah Terkonfirmasi Berfungsi
Pengguna telah mengonfirmasi bahwa semua fitur berfungsi di perangkat berikut (melalui kartu check-in di Beranda):

<!-- devices:start -->
| Perangkat | Model | iOS |
| --- | --- | --- |
| iPhone 6s | iPhone8,1 | 15.8.8 |
| iPhone 7 | iPhone9,3 | 15.8.4 |
| iPhone 7 | iPhone9,3 | 15.8.8 |
| iPhone 8 | iPhone10,4 | 16.7.16 |
| iPhone XR | iPhone11,8 | 17.2.1 |
| iPhone 11 | iPhone12,1 | 16.3 |
| iPhone 11 Pro Max | iPhone12,5 | 18.3.2 |
| iPhone SE Gen2 | iPhone12,8 | 15.4.1 |
| iPhone SE Gen2 | iPhone12,8 | 16.4.1 |
| iPhone 12 mini | iPhone13,1 | 16.1.2 |
| iPhone 12 Pro Max | iPhone13,4 | 17.0.1 |
| iPhone 13 Pro | iPhone14,2 | 17.0 |
| iPhone 14 | iPhone14,7 | 16.6 |
| iPhone 14 Pro Max | iPhone15,3 | 16.6 |
| iPhone 14 Pro Max | iPhone15,3 | 16.6.1 |
| iPhone 14 Pro Max | iPhone15,3 | 17.0 |
| iPhone 15 Pro | iPhone16,1 | 17.0 |
| iPhone 15 Pro Max | iPhone16,2 | 17.3.1 |
<!-- devices:end -->

### Aplikasi Utama (`.ipa`)
- **Kompatibilitas**: iOS 15.0 ke atas (iOS 18 ke atas masih dalam tahap pengujian)
- **Pemasangan**: Pasang berkas `NFCTools_<version>+<build>.ipa` menggunakan **TrollStore**.

> [!IMPORTANT]
> **TrollStore adalah satu-satunya cara pemasangan aplikasi yang didukung.** NFCTools membutuhkan entitlement NFC privat dan berjalan di luar sandbox aplikasi, yang hanya dapat diberikan oleh TrollStore. Sideload (AltStore, SideStore, Sideloadly, Xcode), LiveContainer, layanan signing, dan pemasang lain membuat aplikasi tetap berjalan dalam sandbox: aplikasi dapat dibuka, tetapi tidak dapat mengakses layanan NFC, sehingga pembacaan tag dan emulasi tidak berfungsi. Jika Diagnostik menampilkan **Instalasi** gagal, pasang ulang berkas `.ipa` menggunakan TrollStore.

### Tweak Pendamping (`.deb`)
- **Kompatibilitas**: iOS 15.0 – 16.5.1+ (Rootless / RootHide)
- **Pemasangan**: Pasang paket `.deb` yang sesuai via Sileo, Zebra, atau `dpkg -i`, lalu lakukan respring:
  - **Dopamine (Rootless)**: `NFCTools_Plus_<version>+<build>_iphoneos-arm64.deb`
  - **RootHide**: `NFCTools_Plus_<version>+<build>_iphoneos-arm64e.deb`
- Tweak ini mengemulasikan kartu yang telah Anda simpan di aplikasi, jadi pastikan aplikasi utama juga terpasang.

---

## 💬 Masukan & Laporan Masalah

Masukan dan laporan pengujian sangat membantu pengembangan proyek ini.

1. **Menemukan kendala/kerusakan?** Buka **Pengaturan › Diagnostik** di aplikasi, ketuk **Kirim Laporan ke Pengembang**, jelaskan apa yang terjadi di catatan, lalu kirim. Simpan ID laporan yang muncul di layar.
2. **Ingin berdiskusi atau mengusulkan fitur?** [Buka issue di GitHub](https://github.com/IiemB/NFCTools/issues) dan cantumkan ID laporan jika sebelumnya sudah mengirimkannya.
3. **Versi beta kedaluwarsa?** Unduh rilis terbaru dari [Halaman Rilis](https://github.com/IiemB/NFCTools/releases/latest).

---

## 🌍 Terjemahan

Aplikasi ini tersedia dalam bahasa Inggris dan bahasa Indonesia. Ingin menambah bahasa lain atau memperbaiki
terjemahan yang ada? Teks aplikasi ada di [`localization/`](localization/). Cara berkontribusi dijelaskan
di [panduannya](localization/README.md) (dalam bahasa Inggris).

---

## ☕ Dukungan

NFCTools gratis — tanpa iklan, akun, atau analitik. Jika aplikasi ini bermanfaat bagi Anda dan ingin mendukung pengembangannya, Anda bisa mentraktir saya kopi di Ko-fi. Sekecil apa pun sangat berarti. Anda juga bisa membantu dengan memberi bintang pada repo dan mengirim laporan. Terima kasih!

[![Dukung saya di Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/iiemb)

> **[ko-fi.com/iiemb](https://ko-fi.com/iiemb)**

---

## 📄 Ketentuan & Privasi

Ketentuan Penggunaan dan Kebijakan Privasi dapat dilihat langsung di aplikasi pada menu **Pengaturan › Ketentuan & Privasi**, dan teks sumbernya tersedia di [`content/legal/`](content/legal/). Singkatnya: aplikasi ini tidak menggunakan akun, tidak ada iklan maupun analitik/pelacakan, dan tidak mengirim data apa pun ke pengembang kecuali Anda secara sukarela memilih untuk mengirim laporan masalah.

---

## ⚖️ Penafian (Disclaimer)

- **Penggunaan Resmi**: NFCTools dikembangkan untuk keperluan pribadi, edukasi, dan diagnostik pada tag serta perangkat keras milik Anda sendiri. Selalu pastikan Anda memiliki izin resmi sebelum membaca, menulis, atau mengemulasikan kartu nirsentuh apa pun.
- **Proyek Berbantuan AI**: Proyek ini awalnya dimulai sebagai alat pribadi untuk memenuhi kebutuhan dan alur kerja saya sendiri karena alat yang ada belum sesuai dengan preferensi saya. Proyek ini dibagikan apa adanya bagi siapa saja yang membutuhkannya—masukan dan laporan perbaikan bug selalu diterima dengan senang hati!
