# Changelog

All notable changes to **AegisKey · Secure Password Generator Studio** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.1] - 2026-12-20

### Added

- Desktop UI screenshots (`docs/screenshot-dark.png`, `docs/screenshot-light.png`) and security guarantees overview in `README.md`.
- `.gitattributes`, `.editorconfig`, `.yamllint.yml`, `.markdownlint-cli2.jsonc`, `.github/CODEOWNERS`, `src/password_generator/py.typed`, `.gitleaksignore`, and `CHANGELOG.md`.
- Dedicated GitHub Actions workflows for CodeQL, Code Scanning (SARIF), Dependency Security (`pip-audit` + Dependency Review), Secret Scanning (Gitleaks), and Security Review.

### Changed

- Updated development and packaging toolchain bounds (`ruff >= 0.17.8`, `pyrefly >= 1.5.3`, `hatchling >= 1.33.0`) and `astral-sh/setup-uv` actions to `v10.4.2`, with commit-SHA pinning across workflows.
- Fixed `README.md` Project Layout directory name (`aegiskey-pgs/`).

### Fixed

- Resolved Dependabot PRs (`#2`, `#4`) and enabled GitHub Dependency Graph / Vulnerability Alerts so PR Dependency Review checks succeed.
- Removed unconfigured optional secret context references from `.github/workflows/release-windows.yml` to eliminate IDE workflow warnings.

## [2.0.0] - 2026-11-20

### Added

- Modular `src/password_generator/` architecture (`core/`, `data/`, `services/`, `ui/`) on Python 3.14.7 with zero third-party runtime dependencies.
- Cryptographically secure generation via `secrets` across 4 modes: Password (4–128 chars), Diceware Passphrase (4,096-word list, 12 bits/word), Developer API Token, and Hardened PIN.
- Real-time entropy and 2026 brute-force resistance estimator (`evaluate_secret`).
- High-DPI Tkinter 9.0 workstation GUI with Obsidian Dark and Studio Light themes, vector SVG icons, pill toggle switches, rounded strength meter, and smooth two-finger touchpad scrolling.
- Ownership-verified clipboard auto-clear (`ClipboardService`) and memory-only session vault (`SessionVaultService`).
- Windows Portable EXE, Inno Setup 6 EXE, and signed MSIX build pipeline (`installers/windows/`).
