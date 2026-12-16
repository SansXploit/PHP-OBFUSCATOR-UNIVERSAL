<div align="center">
  <img src="https://raw.githubusercontent.com/SansXploit/Mini-Shell-403/refs/heads/main/SansXploit.png" alt="SansXploit Logo" width="200" />

  <h1>PHP Obfuscator Universal</h1>

  <p><strong>🔒 Enterprise-Grade PHP Source Code Protection Engine</strong></p>
  <p><em>Token-based transformation. Zero dependencies. Built for developers who protect what they ship.</em></p>

  <img src="https://img.shields.io/badge/PHP-7.4%20%7C%208.x-777BB4?style=for-the-badge&logo=php&logoColor=white" />
  <img src="https://img.shields.io/badge/Architecture-Tokenizer-00ADD8?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Encoding-5%20Modes-8A2BE2?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Watermark-SHA--256-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Dependencies-Zero-success?style=for-the-badge" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" />

  <br /><br />

  <sub>Crafted by <a href="https://github.com/SansXploit"><strong>SansXploit</strong></a></sub>

  <br /><br />

  <a href="#-documentation">Documentation</a> •
  <a href="#-core-features">Features</a> •
  <a href="#-installation">Installation</a> •
  <a href="#-usage">Usage</a>
</div>

---

## ✨ Why PHP Obfuscator Universal?

Most obfuscators lean on fragile regex hacks that break on edge cases. This engine is different — it's built directly on PHP's native `token_get_all()` tokenizer, meaning every transformation respects the real structure of your code instead of guessing at it with string matching.

> *"Transform your source. Preserve your logic. Protect your implementation."*

---

## 🚀 Core Features

| Feature | Description |
|---|---|
| 🧩 **Multi-Mode Encoding** | Five distinct encoding techniques for string literals |
| 🛡️ **Protection Levels** | Three configurable obfuscation tiers — light to heavy |
| ⚙️ **Token-Based Engine** | Powered by PHP's native tokenizer, not regex |
| 🔁 **Variable Renaming** | Smart renaming with built-in safety checks |
| ✅ **Syntax Validation** | Automatic verification post-transformation |
| 🔍 **Token Verification** | Structural comparison via `--verify` |
| 🏷️ **SHA-256 Watermark** | Embeds a unique signature in generated output |
| 📦 **Zero Dependencies** | Pure PHP, nothing else required |

### 🔤 String Encoding Modes
- `hex` — Hexadecimal representation
- `octal` — Three-digit padded octal encoding
- `unicode` — Unicode escape representation
- `b64` — Base64 encoding
- `mix` — Randomized combination of all methods

### 🎚️ Protection Levels
| Level | What it does |
|---|---|
| `light` | Basic string obfuscation |
| `medium` | String encoding + variable renaming |
| `heavy` | Full transformation with randomized whitespace & comments |

### 🧠 Intelligent Safety Mechanism
- Preserves PHP superglobals
- Protects `$this` and reserved identifiers
- Detects dynamic variable patterns
- Handles unsafe transformations gracefully
- Validates output before writing to disk

---

## 📥 Installation

**Requirements**
- PHP CLI `7.4+`
- PHP Tokenizer extension enabled
- Terminal access

```bash
git clone https://github.com/SansXploit/PHP-OBFUSCATOR-UNIVERSAL.git
cd PHP-OBFUSCATOR-UNIVERSAL
php phpobf.php --help
