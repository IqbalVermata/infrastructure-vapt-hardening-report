# External Infrastructure VAPT & Hardening Guide (189 IP Scope)

Proyek studi kasus penilaian kerentanan (*Vulnerability Assessment*) dan pengujian penetrasi eksternal (*Black-Box Penetration Testing*) terhadap 189 alamat IP pada infrastruktur penyedia akses layanan Wi-Fi, disertai lembar panduan perbaikan (*Hardening Guide*) untuk tim pengelola IT.

> **Catatan Etika & Kerahasiaan:** Seluruh alamat IP publik, nama penyedia layanan, nama domain, dan identitas host di dalam repositori ini telah disamarkan (*redacted*) sepenuhnya demi menjaga keamanan dan kerahasiaan infrastruktur.

## 📋 Ruang Lingkup & Metodologi
- **Total Target Pemindaian:** 189 Alamat IP Publik (dengan penyaringan aset *node* pihak ketiga/CDN agar ruang lingkup tetap akurat).
- **Metode Pengujian:** External Black-Box Assessment (Pemetaan layanan, audit konfigurasi kriptografi/TLS, enumerasi direktori, serta validasi pertahanan aktif).
- **Prinsip Analisis:** Memisahkan temuan yang terkonfirmasi secara teknis dari temuan indikatif (*potential false-positive* berbasis pencocokan versi) sebelum merumuskan rekomendasi.

## 🔍 Ringkasan Temuan Utama & Tools

| Kategori Temuan | Tools yang Digunakan | Dampak Keamanan |
| :--- | :--- | :--- |
| **Protokol Plaintext Terekspos** (FTP & Telnet pada perangkat MikroTik) | `nmap`, `testssl.sh` | Kredensial manajemen dikirim tanpa enkripsi dan rentan penyadapan (*sniffing*). |
| **Kelemahan Konfigurasi TLS** (Anonymous Diffie-Hellman, TLS 1.0/1.1, Sertifikat Kedaluwarsa) | `testssl.sh`, `openssl` | Klien tidak dapat memverifikasi identitas server; rentan serangan *Man-in-the-Middle* (MITM). |
| **Eksposur Database & Layanan File** (MySQL/MariaDB tanpa IP allowlist, SMB Null Session) | `nmap` (NSE), `smbclient` | Memperluas permukaan serangan dan memungkinkan enumerasi tanpa kredensial. |
| **Kebocoran File Sensitif & Directory Listing** (`.bash_history`, `web.config`, panel admin) | `nikto`, `wfuzz` | Kebocoran riwayat perintah shell, struktur direktori, dan informasi dependensi aplikasi. |
| **Validasi Pertahanan Aktif** (Uji Slow HTTP POST 150 koneksi & proteksi brute-force) | `slowhttptest`, `hydra` | Memverifikasi kemampuan mitigasi koneksi menggantung pada layanan web (Layer 7). |

## 🛡️ Ringkasan Panduan Hardening (11 Langkah Remediasi)
Dokumen laporan lengkap di repositori ini memuat panduan konfigurasi siap terap untuk:
1. Penonaktifan layanan FTP/Telnet pada MikroTik RouterOS dan pembatasan akses via ACL.
2. Aktivasi enkripsi FTPS pada server `vsftpd` serta pembaruan protokol ke TLS 1.2/1.3.
3. Penghapusan *cipher* lemah (*Anonymous DH* & 3DES/CBC) pada web server Apache/Nginx.
4. Penerbitan sertifikat TLS yang valid dan aktif (Let's Encrypt).
5. Pembatasan akses port MySQL/MariaDB menggunakan `bind-address` internal.
6. Kewajiban *SMB Message Signing* dan penonaktifan *Anonymous/Null Session* pada Samba dan Windows.
7. Pemblokiran akses publik ke file tersembunyi (*dotfiles* seperti `.bash_history`) dan penonaktifan *directory indexing*.
8. Pembaruan firmware MikroTik RouterOS (dari branch 6.4x ke versi terbaru) dan migrasi VPN PPTP ke WireGuard.

📄 **Dokumen Lengkap:** Silakan lihat file PDF laporan terlampir di repositori ini.
