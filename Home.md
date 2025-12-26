# StegVault Wiki

Welcome to the StegVault documentation wiki!

## What is StegVault?

StegVault is a secure password manager that uses steganography to hide encrypted passwords within ordinary images. It combines modern cryptography (XChaCha20-Poly1305 + Argon2id) with dual steganography (PNG LSB + JPEG DCT) to create a portable, zero-knowledge backup system.

## Quick Links

### Getting Started
- [Installation Guide](https://github.com/kalashnikxvxiii-collab/StegVault/wiki/Installation-Guide)
- [Quick Start Tutorial](https://github.com/kalashnikxvxiii-collab/StegVault/wiki/Quick-Start-Tutorial)
- [Basic Usage Examples](https://github.com/kalashnikxvxiii-collab/StegVault/wiki/Basic-Usage-Examples)

### User Guides
- [CLI Commands Reference](CLI-Commands-Reference.md) - Complete command reference ✨ NEW
- [TUI User Guide](../TUI_USER_GUIDE.md) - Terminal UI keyboard shortcuts
- [Headless Mode Guide](Headless-Mode-Guide.md) - Automation & CI/CD ✨ NEW
- [Creating Backups](https://github.com/kalashnikxvxiii-collab/StegVault/wiki/Creating-Backups)
- [Restoring Passwords](https://github.com/kalashnikxvxiii-collab/StegVault/wiki/Restoring-Passwords)
- [Choosing Cover Images](https://github.com/kalashnikxvxiii-collab/StegVault/wiki/Choosing-Cover-Images)
- [Security Best Practices](https://github.com/kalashnikxvxiii-collab/StegVault/wiki/Security-Best-Practices)

### Technical Documentation
- [Architecture Overview](https://github.com/kalashnikxvxiii-collab/StegVault/wiki/Architecture-Overview)
- [Cryptography Details](https://github.com/kalashnikxvxiii-collab/StegVault/wiki/Cryptography-Details)
- [Steganography Techniques](https://github.com/kalashnikxvxiii-collab/StegVault/wiki/Steganography-Techniques)
- [Payload Format Specification](https://github.com/kalashnikxvxiii-collab/StegVault/wiki/Payload-Format-Specification)

### Development
- [Developer Guide](https://github.com/kalashnikxvxiii-collab/StegVault/wiki/Developer-Guide)
- [API Reference](https://github.com/kalashnikxvxiii-collab/StegVault/wiki/API-Reference)
- [Testing Guide](https://github.com/kalashnikxvxiii-collab/StegVault/wiki/Testing-Guide)
- [Contributing Guidelines](../CONTRIBUTING.md)

### Security
- [Security Model](https://github.com/kalashnikxvxiii-collab/StegVault/wiki/Security-Model)
- [Threat Model](https://github.com/kalashnikxvxiii-collab/StegVault/wiki/Threat-Model)
- [Known Limitations](https://github.com/kalashnikxvxiii-collab/StegVault/wiki/Known-Limitations)
- [Vulnerability Disclosure](https://github.com/kalashnikxvxiii-collab/StegVault/wiki/Vulnerability-Disclosure)

### FAQ & Troubleshooting
- [Frequently Asked Questions](https://github.com/kalashnikxvxiii-collab/StegVault/wiki/Frequently-Asked-Questions-(FAQ))
- [Troubleshooting Guide](https://github.com/kalashnikxvxiii-collab/StegVault/wiki/Troubleshooting)
- [Common Errors](https://github.com/kalashnikxvxiii-collab/StegVault/wiki/Common-Errors)

## Project Status

- **Version**: 0.7.8 (Auto-Update Critical Bug Fixes)
- **Status**: Stable - Production-ready
- **License**: MIT
- **Language**: Python 3.9+
- **Tests**: 994 passing (79% coverage)

## Key Features

- ✅ XChaCha20-Poly1305 AEAD encryption
- ✅ Argon2id key derivation
- ✅ Dual steganography (PNG LSB + JPEG DCT)
- ✅ Full vault mode with CRUD operations
- ✅ Password history tracking (v0.7.1)
- ✅ TOTP/2FA application lock (v0.7.7)
- ✅ Auto-update system with Settings screen (v0.7.8) ✨ NEW
- ✅ Detached update mechanism (fixes WinError 32)
- ✅ Dynamic "Update Now" button in Settings
- ✅ TOTP/2FA authenticator
- ✅ Gallery multi-vault management
- ✅ Terminal UI (TUI) with full keyboard navigation
- ✅ Headless mode (JSON output, automation)
- ✅ Application layer (UI-agnostic controllers)
- ✅ CLI interface
- ✅ 994 unit tests with 79% coverage
- ✅ Zero-knowledge architecture

## Coming Soon

See [ROADMAP.md](../ROADMAP.md) for planned features.

## Need Help?

- 💬 [Discussions](https://github.com/kalashnikxvxiii-collab/stegvault/discussions)
- 🐛 [Issue Tracker](https://github.com/kalashnikxvxiii-collab/stegvault/issues)

## Contributing

We welcome contributions! See [CONTRIBUTING.md](../CONTRIBUTING.md) for guidelines.
