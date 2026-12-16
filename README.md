<div align="center">  <img src="https://raw.githubusercontent.com/SansXploit/Mini-Shell-403/refs/heads/main/SansXploit.png" alt="SansXploit Logo" width="200" />  <h1>PHP OBFUSCATOR UNIVERSAL</h1>  <p><strong>Advanced PHP Source Code Obfuscation Engine</strong></p>  <p>
    Token-Based Transformation · Multi-Layer Encoding · Syntax Validation
  </p>  <img src="https://img.shields.io/badge/PHP-7.4%20%7C%208.x-777BB4?style=flat-square&logo=php&logoColor=white" />
  <img src="https://img.shields.io/badge/Architecture-Tokenizer-00ADD8?style=flat-square" />
  <img src="https://img.shields.io/badge/Encoding-5%20Modes-8A2BE2?style=flat-square" />
  <img src="https://img.shields.io/badge/Verification-SHA--256-orange?style=flat-square" />
  <img src="https://img.shields.io/badge/Dependencies-Zero-success?style=flat-square" />  <br />Developed by "SansXploit" (https://github.com/SansXploit)

  <br />"Documentation" (#-documentation) · "Features" (#-core-features) · "Installation" (#-installation) · "Usage" (#-usage)

</div>---

"01" — Overview

PHP Obfuscator Universal is a lightweight, zero-dependency PHP source code protection engine designed to transform readable PHP source code into an obfuscated representation.

Built on PHP's native "token_get_all()" tokenizer, it performs structured source-code transformation without relying on fragile regular-expression replacements.

The engine focuses on preserving PHP syntax while introducing multiple layers of obfuscation, making direct source inspection and casual code modification significantly more difficult.

«Transform your source. Preserve your logic. Protect your implementation.»

"02" — Core Features

Feature| Description
Multi-Mode Encoding| Five encoding techniques for string literals.
Protection Levels| Three configurable obfuscation levels.
Token-Based Engine| Uses PHP Native Tokenizer.
Variable Renaming| Intelligent variable name transformation with safety checks.
Syntax Validation| Automatic PHP syntax verification.
Token Verification| Structural token comparison with "--verify".
SHA-256 Fingerprint| Tamper-evident ownership fingerprint.
Zero Dependencies| No external PHP libraries required.

String Encoding Engine

Supports five encoding modes:

- "hex" — Hexadecimal representation.
- "octal" — Three-digit padded octal encoding.
- "unicode" — Unicode-based representation.
- "b64" — Base64 encoding.
- "mix" — Randomized combination of supported encoding methods.

Protection Levels

Level| Protection
"light"| Basic string obfuscation.
"medium"| String encoding and variable renaming.
"heavy"| Advanced transformation with randomized whitespace and comments.

Intelligent Safety Mechanism

The engine incorporates safety checks to reduce the risk of breaking application logic.

- Preserves PHP superglobals.
- Protects "$this" and reserved identifiers.
- Detects dynamic variable patterns.
- Handles potentially unsafe transformations.
- Validates generated output before writing.

Integrity & Ownership

Every generated build can include a unique SHA-256 ownership fingerprint associated with SansXploit.

The built-in verification mechanism helps identify modifications to generated output.

Note: A SHA-256 fingerprint is an integrity indicator, not encryption or a guarantee against tampering.

"03" — Installation

Requirements

- PHP CLI "7.4" or newer.
- PHP Tokenizer extension enabled.
- Terminal access.

Clone Repository

git clone https://github.com/SansXploit/PHP-OBFUSCATOR-UNIVERSAL.git

cd PHP-OBFUSCATOR-UNIVERSAL

Verify Installation

php phpobf.php --help

"04" — Usage

Run the obfuscator using PHP CLI:

php phpobf.php [options] <input.php> [output.php]

For available options and configuration:

php phpobf.php --help

"05" — Project Architecture

The engine follows a token-oriented transformation workflow:

PHP SOURCE
    |
    v
TOKEN EXTRACTION
    |
    v
TOKEN ANALYSIS
    |
    v
SAFETY CHECKS
    |
    v
OBFUSCATION ENGINE
    |
    v
STRING ENCODING
    |
    v
VARIABLE TRANSFORMATION
    |
    v
SYNTAX VALIDATION
    |
    v
INTEGRITY VERIFICATION
    |
    v
OBFUSCATED OUTPUT

"06" — Compatibility

Component| Support
PHP 7.4| Supported
PHP 8.x| Supported
PHP CLI| Required
Tokenizer| Required
External Dependencies| None

"07" — Disclaimer

PHP Obfuscator Universal is intended for legitimate source-code protection, intellectual property protection, and software development purposes.

Obfuscation does not provide absolute security. Determined analysts may still reverse engineer transformed code.

Always maintain an original, readable backup of your source files.

"08" — Credits

<div align="center">  <img src="https://raw.githubusercontent.com/SansXploit/Mini-Shell-403/refs/heads/main/SansXploit.png" width="100" />  <h3>SansXploit</h3>Independent Security Researcher & Developer

"GitHub Profile" (https://github.com/SansXploit)

  <br /><sub>Built with PHP. Engineered with precision.</sub>

</div>---

<div align="center">
  <sub>© SansXploit — PHP Obfuscator Universal</sub>
</div>
