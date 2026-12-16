# External Infrastructure VAPT & Hardening Guide (189 IP Scope)

Proyek studi kasus penilaian kerentanan (*Vulnerability Assessment*) dan pengujian penetrasi eksternal (*Black-Box Penetration Testing*) terhadap 189 alamat IP pada infrastruktur penyedia akses layanan Wi-Fi, disertai lembar panduan perbaikan (*Hardening Guide*) untuk tim pengelola IT.

> **Catatan Etika & Kerahasiaan:** Seluruh alamat IP publik, nama penyedia layanan, nama domain, dan identitas host di dalam repositori ini telah disamarkan (*redacted*) sepenuhnya demi menjaga keamanan dan kerahasiaan infrastruktur.

## 📋 Ruang Lingkup & Metodologi
- **Total Target Pemindaian:** 189 Alamat IP Publik (dengan penyaringan aset *node* pihak ketiga/CDN agar ruang lingkup tetap akurat).
- **Metode Pengujian:** External Black-Box Assessment (Pemetaan layanan, audit konfigurasi kriptografi/TLS, enumerasi direktori, serta validasi pertahanan aktif).
- **Prinsip Analisis:** Memisahkan temuan yang terkonfirmasi secara teknis dari temuan indikatif (*potential false-positive* berbasis pencocokan versi) sebelum merumuskan rekomendasi (100% dari 23 temuan tervalidasi secara teknis).

## 🔍 Ringkasan Temuan Utama & Tools

| Kategori Temuan | Tools yang Digunakan | Dampak Keamanan |
| :--- | :--- | :--- |
| **Protokol Plaintext & Panel Manajemen Terekspos** (FTP/Telnet pada 11 router & Webfig HTTP pada 23 perangkat MikroTik) | `nmap`, `testssl.sh` | Kredensial manajemen dikirim tanpa enkripsi sehingga rentan penyadapan (*sniffing*) dan serangan *brute-force*. |
| **Kelemahan Konfigurasi TLS** (Anonymous Diffie-Hellman pada 9 IP, TLS 1.0/1.1 pada 7 IP, Sertifikat Kedaluwarsa) | `testssl.sh`, `openssl` | Klien tidak dapat memverifikasi identitas server; rentan serangan *Man-in-the-Middle* (MITM) dan *downgrade*. |
| **Eksposur Database, Layanan File & Windows Desktop** (MariaDB EOL tanpa IP allowlist, SMB Null Session, RDP/SMB terbuka) | `nmap` (NSE), `smbclient` | Memperluas permukaan serangan langsung ke basis data serta memungkinkan enumerasi akun tanpa kredensial. |
| **Layanan Open DNS Resolver & Kebocoran Banner** (36 IP aktif Open DNS Resolver, banner identitas jaringan & PPTP) | `nmap` | Rentan disalahgunakan sebagai reflektor serangan *DNS Amplification DDoS* dan mempermudah pemetaan topologi jaringan. |
| **Eksposur Panel Admin & File Sensitif** (phpMyAdmin `root`, CloudPanel, `web.config`, `error_log`, *directory listing*) | `nikto`, `wfuzz` | Kebocoran struktur direktori, pesan error sistem, serta risiko serangan *brute-force* pada akun superuser database. |
| **Validasi Pertahanan Aktif** (Uji Slow HTTP POST 150 koneksi & proteksi *brute-force* login FTP/SSH) | `slowhttptest`, `hydra` | Memverifikasi kemampuan mitigasi koneksi menggantung (Layer 7) serta berfungsinya *dynamic blacklist* secara otomatis. |

## 🛡️ Ringkasan Panduan Hardening (13 Langkah Remediasi)
Dokumen laporan lengkap di repositori ini memuat 13 panduan konfigurasi siap terap untuk:
1. Penonaktifan layanan FTP/Telnet pada MikroTik RouterOS dan pembatasan akses via ACL.
2. Aktivasi enkripsi FTPS pada server `vsftpd` serta pembaruan protokol ke TLS 1.2/1.3.
3. Penghapusan *cipher* lemah (*Anonymous DH* & 3DES/CBC) pada web server Apache/Nginx.
4. Penerbitan ulang sertifikat TLS yang valid dan aktif (Let's Encrypt).
5. Pembatasan akses port MySQL/MariaDB menggunakan `bind-address` internal serta *upgrade* versi EOL 10.3.39.
6. Kewajiban *SMB Message Signing* dan penonaktifan *Anonymous/Null Session* pada Samba dan Windows.
7. Penonaktifan *directory indexing* serta pemblokiran akses publik ke file konfigurasi dan log sensitif (`web.config`, `error_log`, `.json`, `.lock`).
8. Pembatasan akses panel admin (`phpMyAdmin`, aplikasi internal ISP, CloudPanel) khusus IP manajemen kantor serta penonaktifan login langsung akun `root`.
9. Pembaruan firmware MikroTik RouterOS (dari branch v6 usang ke versi terbaru) dan migrasi VPN PPTP ke WireGuard.
10. Penonaktifan antarmuka manajemen Webfig publik pada 23 perangkat MikroTik dan pemblokiran trafik *Open DNS Resolver* pada 36 IP dari antarmuka WAN.

📄 **Dokumen Lengkap:** Silakan lihat file PDF laporan terlampir (`Laporan_VAPT_ISP_Redacted_v4.pdf`) di repositori ini.
