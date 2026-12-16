# PHP OBFUSCATOR UNIVERSAL

Universal PHP Obfuscator — tool CLI untuk mengobfuscate source code PHP (rename variabel, obfuscate string, inject whitespace & komentar) dengan dukungan pengecekan sintaks dan verifikasi token.

## Requirement

- PHP CLI (tested on PHP 8.5)

## Usage

```bash
php 3.php [options] <input.php> [output.php]
```

## Options

| Option | Deskripsi |
|---|---|
| `--mode=hex\|octal\|unicode\|b64\|mix` | Mode obfuscation string (default: `hex`) |
| `--level=light\|medium\|heavy` | Level obfuscation (default: `medium`) |
| `--no-vars` | Jangan rename variabel |
| `--no-strings` | Jangan obfuscate string |
| `--no-whitespace` | Jangan inject whitespace |
| `--no-comments` | Jangan inject komentar |
| `--check` | Dry-run: cek sintaks, tidak tulis output |
| `--verify` | Bandingkan token sebelum/sesudah |
| `--backup` | Backup output ke `.bak` sebelum overwrite |
| `--help` | Tampilkan bantuan |

## Contoh

```bash
php 3.php --mode=hex --level=heavy input.php output.php
```

## License

Belum ditentukan.
