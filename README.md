<div align="center">
  <img src="https://raw.githubusercontent.com/SansXploit/Mini-Shell-403/refs/heads/main/SansXploit.png" alt="SansXploit Logo" width="240" />

  <h1>🔐 PHP Obfuscator Universal</h1>

  <p>
    <strong>Engine Obfuskasi & Proteksi Kode Sumber PHP Berbasis Native AST/Tokenizer dengan Validasi Sintaks & Integritas SHA-256</strong>
  </p>

  <p>
    <a href="https://github.com/SansXploit/PHP-OBFUSCATOR-UNIVERSAL">
      <img src="https://img.shields.io/badge/PHP-7.4%20%7C%208.x-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP Version" />
    </a>
    <img src="https://img.shields.io/badge/Architecture-Tokenizer%20Engine-00ADD8?style=for-the-badge&logo=gear&logoColor=white" alt="Tokenizer Engine" />
    <img src="https://img.shields.io/badge/Dependencies-Zero-2EA44F?style=for-the-badge&logo=checkmarx&logoColor=white" alt="Zero Dependencies" />
    <img src="https://img.shields.io/badge/Integrity-SHA--256%20Tamper--Evident-FF6B00?style=for-the-badge&logo=shield&logoColor=white" alt="SHA-256 Integrity" />
    <a href="https://github.com/SansXploit">
      <img src="https://img.shields.io/badge/Author-SansXploit-critical?style=for-the-badge" alt="Author" />
    </a>
  </p>

  <p>
    <a href="#-tentang-proyek">Tentang Proyek</a> •
    <a href="#-arsitektur--cara-kerja">Arsitektur</a> •
    <a href="#-fitur-unggulan">Fitur Unggulan</a> •
    <a href="#-instalasi--persyaratan">Instalasi</a> •
    <a href="#-panduan-penggunaan">Penggunaan</a> •
    <a href="#-matriks-level-obfuskasi">Matriks Level</a>
  </p>
</div>

---

## 📖 Tentang Proyek

**PHP Obfuscator Universal** adalah *command-line interface (CLI) tool* mandiri (*standalone & zero-dependency*) yang dirancang untuk mengaburkan (*obfuscate*) dan mengunci kode sumber PHP dari analisis statis, *reverse engineering* cepat, maupun modifikasi tidak sah oleh pihak ketiga.

Berbeda dengan obfuscator konvensional berbasis *Regular Expression (Regex)* yang sering memotong operator, merusak string *escape*, atau memicu *fatal error* saat dieksekusi, proyek ini menggunakan **PHP Native Tokenizer (`token_get_all`)**. Engine ini membedah skrip PHP menjadi aliran token leksikal resmi sebelum melakukan transformasi, sehingga semantik dan alur eksekusi kode tetap identik 100% dengan kode aslinya.

---

## ⚙️ Arsitektur & Cara Kerja

Setiap file PHP yang diproses melewati **5 tahap pipeline proteksi otomatis**:

```text
[Source Code] 
      │
      ▼
(1) Lexical Tokenization (token_get_all) ──► Identifikasi literal string, variabel & delimiter
      │
      ▼
(2) String Unescape & Multi-Mode Encoding ─► Hex / 3-Digit Octal / Unicode / Base64 / Mix
      │
      ▼
(3) Context-Aware Variable Renaming ───────► Cek pola berisiko & proteksi superglobal
      │
      ▼
(4) Safe Noise & Layout Mutation (Heavy) ──► Injeksi whitespace & komentar hex acak
      │
      ▼
(5) SHA-256 Watermark + Linter (`php -l`) ─► Verifikasi sintaks & token sebelum output ditulis
