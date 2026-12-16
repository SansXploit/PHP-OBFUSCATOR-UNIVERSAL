<div align="center">
  <img src="https://raw.githubusercontent.com/SansXploit/Mini-Shell-403/refs/heads/main/SansXploit.png" alt="SansXploit Logo" width="220" />

  <h1>🔐 PHP Obfuscator Universal</h1>

  <p>
    <strong>Engine Obfuskasi & Proteksi Kode Sumber PHP Berbasis Tokenizer dengan Verifikasi Sintaks Otomatis</strong>
  </p>

  <p>
    <a href="https://github.com/SansXploit/PHP-OBFUSCATOR-UNIVERSAL">
      <img src="https://img.shields.io/badge/PHP-7.4%20%7C%208.x-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP Version" />
    </a>
    <img src="https://img.shields.io/badge/CLI-Tool-2EA44F?style=for-the-badge&logo=gnubash&logoColor=white" alt="CLI Tool" />
    <img src="https://img.shields.io/badge/Integrity-SHA--256-FF6B00?style=for-the-badge&logo=shield&logoColor=white" alt="SHA-256 Integrity" />
    <a href="https://github.com/SansXploit">
      <img src="https://img.shields.io/badge/Author-SansXploit-critical?style=for-the-badge" alt="Author" />
    </a>
  </p>
</div>

---

## 📖 Tentang Proyek

**PHP Obfuscator Universal** adalah *command-line tool* ringan tanpa dependensi eksternal (*zero-dependency*) yang dirancang untuk mengamankan kode sumber PHP dari pembacaan langsung maupun modifikasi tidak sah. 

Berbeda dari obfuscator berbasis *regex* biasa yang rentan merusak struktur kode, alat ini memanfaatkan **PHP Native Tokenizer (`token_get_all`)** untuk membedah struktur sintaks secara akurat, memastikan logika program tetap berjalan identik sebelum dan sesudah proses pengacakan.

---

## ✨ Fitur Utama

* **5 Mode Encoding String:** Mendukung pengacakan literal string (termasuk karakter *escape* seperti `\n`, `\t`, dan string pendek) ke dalam format **Hexadecimal**, **Octal (3-digit padded)**, **Unicode**, **Base64**, atau **Mix (kombinasi acak)**.
* **3 Tingkat Proteksi (`light`, `medium`, `heavy`):** Sesuaikan kebutuhan mulai dari penyamaran string dasar, pengacakan nama variabel, hingga injeksi *whitespace* dan komentar acak yang aman bagi sintaks.
* **Smart Variable Renaming & Safety Guard:** Secara otomatis melindungi variabel superglobal (`$_GET`, `$_POST`, `$_SERVER`, `$this`, dll.) serta mendeteksi pola dinamis berisiko (`assert`, `extract`, `$$var`, *variable variables*) agar skrip tidak *crash*.
* **Built-in Syntax & Token Verifier:** Menjalankan pemeriksaan `php -l` otomatis sebelum menulis file output dan membandingkan integritas struktur token melalui flag `--verify`.
* **Tamper-Evident Ownership Watermark:** Menyematkan *fingerprint* **SHA-256** unik milik **SansXploit** di akhir hasil *build* untuk mendeteksi perubahan tidak sah pada file.

---

## 🚀 Instalasi & Persyaratan

* **PHP CLI** versi `7.4` atau `8.x` dengan ekstensi `tokenizer` aktif (aktif secara default di sebagian besar instalasi PHP).

```bash
git clone [https://github.com/SansXploit/PHP-OBFUSCATOR-UNIVERSAL.git](https://github.com/SansXploit/PHP-OBFUSCATOR-UNIVERSAL.git)
cd PHP-OBFUSCATOR-UNIVERSAL
php phpobf.php --help
