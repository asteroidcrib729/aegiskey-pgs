# AegisKey · Secure Password Generator Studio (v2.0)

[![CI](https://github.com/asteroidcrib729/aegiskey-pgs/actions/workflows/ci.yml/badge.svg)](https://github.com/asteroidcrib729/aegiskey-pgs/actions/workflows/ci.yml)
[![Release Windows Installers](https://github.com/asteroidcrib729/aegiskey-pgs/actions/workflows/release-windows.yml/badge.svg)](https://github.com/asteroidcrib729/aegiskey-pgs/actions/workflows/release-windows.yml)
[![CodeQL](https://github.com/asteroidcrib729/aegiskey-pgs/actions/workflows/codeql.yml/badge.svg)](https://github.com/asteroidcrib729/aegiskey-pgs/actions/workflows/codeql.yml)
[![Code Scanning](https://github.com/asteroidcrib729/aegiskey-pgs/actions/workflows/code-scanning.yml/badge.svg)](https://github.com/asteroidcrib729/aegiskey-pgs/actions/workflows/code-scanning.yml)
[![Dependency Security](https://github.com/asteroidcrib729/aegiskey-pgs/actions/workflows/dependency-security.yml/badge.svg)](https://github.com/asteroidcrib729/aegiskey-pgs/actions/workflows/dependency-security.yml)
[![Secret Scanning](https://github.com/asteroidcrib729/aegiskey-pgs/actions/workflows/secret-scanning.yml/badge.svg)](https://github.com/asteroidcrib729/aegiskey-pgs/actions/workflows/secret-scanning.yml)
[![Security Review](https://github.com/asteroidcrib729/aegiskey-pgs/actions/workflows/security.yml/badge.svg)](https://github.com/asteroidcrib729/aegiskey-pgs/actions/workflows/security.yml)
[![Python 3.14.7](https://img.shields.io/badge/Python-3.14.7-3776AB?logo=python&logoColor=white)](pyproject.toml)
[![Tests](https://img.shields.io/badge/Tests-35%20passed-2ea44f)](tests/)
[![Runtime Deps](https://img.shields.io/badge/Runtime%20Deps-0%20third--party-0ea5e9)](pyproject.toml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A high-DPI Tkinter desktop workstation for generating and auditing cryptographically strong passwords, Diceware passphrases, developer API tokens, and hardened PINs — built with **Python 3.14.7**, **Astral `uv`**, **Ruff**, and **Pyrefly**.

> **Security Guarantees:**
>
> - **CSPRNG-Only Generation (`secrets`):** Backed by `os.urandom` / `BCryptGenRandom` (`getrandom` on Linux). No `random` module imports exist anywhere in `src/` (enforced by Ruff `S311` and AST CI gates).
> - **Zero Disk Persistence for Secrets:** Generated secrets stay strictly in volatile RAM (`SessionVaultService`) and never touch disk, logs, or temporary files.
> - **Ownership-Verified Clipboard Hygiene:** Auto-clear timers compare clipboard ownership before wiping so unrelated copies are never lost.
> - **Zero Third-Party Runtime Dependencies & `35` Verified Tests:** Enforced by CI lockfile, `pip-audit`, CodeQL, Trivy, Gitleaks, Ruff, Pyrefly, and cross-platform `pytest` suites.

---

## Desktop Interface Preview

| Obsidian Dark (Password & Entropy Studio) | Studio Light (Diceware Passphrase & Session Vault) |
| :---: | :---: |
| ![AegisKey Obsidian Dark UI](docs/screenshot-dark.png) | ![AegisKey Studio Light UI](docs/screenshot-light.png) |

---

## Cryptographic RNG & Entropy Architecture

```mermaid
flowchart LR
    OS["OS CSPRNG<br/>BCryptGenRandom / os.urandom"] --> SEC["Python secrets<br/>Generator Engine"]
    POL["Validated Policy<br/>Password · Diceware · Token · PIN"] --> SEC
    SEC --> AUD["Real-Time Entropy Auditor<br/>Shannon / Effective Bits · 2026 Crack Estimates"]
    SEC --> RAM["Session Vault (RAM-Only)<br/>Masked · Wiped on Exit"]
    SEC --> CLP["Clipboard Service<br/>Auto-Clear Ownership Guard"]
    PREF["Non-Secret UI Prefs<br/>Theme · Preset · Timeout"] -.->|No Secrets Saved| DISK["preferences.json"]
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the full 2022 notebook audit and module boundaries.

---

## Key Capabilities

- **Cryptographically Secure Generation (`secrets` CSPRNG):**
  - **Random Passwords (4–128 chars):** Guaranteed class coverage across Uppercase, Lowercase, Digits, and Symbols, uniform filling, Fisher-Yates CSPRNG shuffle, ambiguous glyph exclusion (`0O1lI|\`'"`), no-adjacent-repeat option, start-with-letter option, custom symbols, and character exclusions.
  - **Diceware Passphrases (4–12 words):** Curated **4,096-word** A–Z dictionary (`12.00` bits/word), customizable separators, casing (`Title Case`, `lowercase`, `UPPERCASE`, `Random Word Case`), and optional digit/symbol suffixes.
  - **Developer API Tokens (128 / 192 / 256 / 384 / 512-bit):** URL-Safe Base64, Hexadecimal, and Base62 encodings with optional key prefixes (e.g. `ak_live_`).
  - **Hardened PINs (4–16 digits):** Rejects ascending/descending sequences (`123`, `987`) and repeated digits.
  - **4x Batch Generator:** Generate and inspect 4 distinct candidates in one click.
- **Real-Time Entropy & Brute-Force Auditor:**
  - Evaluates both generated secrets and manually typed/pasted inputs in real time.
  - Computes effective entropy bits, 0–100 security score, 6-tier classification (`Critical` → `Quantum-Resistant`), pattern warnings (repeats, monotonic runs, keyboard walks), and crack-time estimates across online throttled, offline Argon2id GPU, and offline SHA-256 ASIC models.
- **High-DPI Tkinter Workstation UI:**
  - Windows Per-Monitor v2 DPI awareness (`SetProcessDpiAwarenessContext`), synchronized `tk scaling`, DPI-proportional spacing, native DWM dark/light titlebar support, and flicker-free resize/startup.
  - Anti-aliased Tk 9.0 SVG vector app icon, button icons, pill toggle switches, rounded segmented strength meter, and smooth two-finger laptop touchpad scrolling (`<TouchpadScroll>`).
  - Switchable **Obsidian Dark** and **Studio Light** themes.
- **Zero-Persistence Secret Hygiene:**
  - **Auto-Clearing Clipboard:** Configurable countdown (`15s` / `30s` / `60s` / `120s` / `Manual`) that verifies clipboard ownership before wiping.
  - **RAM-Only Session Vault:** Masked-by-default history stored exclusively in memory and wiped on exit or on demand.

---

## Tech Stack & Tooling

| Tool | Purpose |
| :--- | :--- |
| **Python 3.14.7** | Runtime & Tcl/Tk 9.0 GUI (`tkinter` / `ttk`), zero third-party runtime dependencies |
| **Astral `uv`** | Virtual environment (`.venv`), `pyproject.toml`, and deterministic `uv.lock` |
| **Ruff** | Strict linting (incl. Bandit `S` security rules & `ANN` annotations) and formatting |
| **Pyrefly** | Static/dynamic type checking and Python syntax/semantic validation |
| **Pytest** | Automated unit, service, installer, and Tkinter UI tests (`35` tests) |
| **Security CI** | CodeQL, Ruff SARIF, Trivy, `pip-audit`, Dependency Review, Gitleaks, and `zizmor` |

---

## Getting Started

```powershell
# 1. Create/sync the Python 3.14.7 environment
uv sync

# 2. Launch the GUI application
uv run password-generator
# or:
uv run python -m password_generator
```

---

## Quality & Compliance Checks

```powershell
# Lint, security rules, and formatting (Ruff)
uv run ruff check .
uv run ruff format --check .

# Type and syntax validation (Pyrefly)
uv run pyrefly check

# YAML and Markdown validation
uvx yamllint -c .yamllint.yml .
npx markdownlint-cli2 "**/*.md" "#.venv"

# Test suite (Pytest)
uv run pytest -v
```

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl+G` | Generate a new secret |
| `Ctrl+Shift+C` | Copy active secret & start auto-clear timer |
| `Ctrl+B` | Refresh 4x batch candidates |
| `Ctrl+M` | Toggle secret masking (Show / Hide) |
| `Ctrl+L` | Clear OS clipboard immediately |
| `Ctrl+T` | Toggle Obsidian Dark / Studio Light theme |
| `F1` | Open Shortcuts & Security Reference modal |

---

## Installers & CI/CD Workflows (GitHub Ready)

### Windows Installer Formats

1. **Portable EXE (`AegisKey-<version>-win64-portable.exe`):** Standalone zero-install PyInstaller single-file Windows binary.
2. **Setup Installer EXE (`AegisKey-<version>-win64-setup.exe`):** Inno Setup 6 installer with Start Menu/Desktop shortcuts and native uninstaller.
3. **Signed MSIX (`AegisKey-<version>-win64.msix`):** Windows App Package packed with Windows SDK `makeappx.exe` and signed with `signtool.exe`.

> **Signing Notes:** When `WINDOWS_CERT_PFX_BASE64` and `WINDOWS_CERT_PASSWORD` repository secrets are configured on GitHub, releases sign and RFC-3161 timestamp with your Authenticode certificate. Otherwise, CI signs the `.msix` with an ephemeral test certificate and exports `AegisKey-CI-Signing.cer` alongside `SHA256SUMS.txt`.

Build installers locally on Windows (requires `--all-groups` dev/packaging tools):

```powershell
uv sync --all-groups
uv run python -m installers.windows.build_windows --format all --smoke-test
```

### Automated GitHub Actions Workflows

- **[`ci.yml`](.github/workflows/ci.yml):** Enforces `uv lock --check`, Ruff, Pyrefly, `yamllint`, `markdownlint-cli2`, cross-platform Pytest (`windows-latest` and headless `ubuntu-latest` under `Xvfb`), and Windows EXE & MSIX build + live smoke tests.
- **[`release-windows.yml`](.github/workflows/release-windows.yml):** Triggered by `v*.*.*` tags or manual dispatch; builds Portable EXE, Setup EXE, signed MSIX, wheel/sdist, and `SHA256SUMS.txt` into a GitHub Release.
- **[`codeql.yml`](.github/workflows/codeql.yml):** Dedicated GitHub CodeQL (`+security-extended`) static analysis for Python.
- **[`code-scanning.yml`](.github/workflows/code-scanning.yml):** Uploads Ruff SARIF and Trivy vulnerability/misconfiguration SARIF reports to GitHub Code Scanning.
- **[`dependency-security.yml`](.github/workflows/dependency-security.yml):** Runs PR Dependency Review (`actions/dependency-review-action`), `pip-audit` advisory checks, lockfile verification, and zero-runtime-dependency enforcement.
- **[`secret-scanning.yml`](.github/workflows/secret-scanning.yml):** Scans full git history and working tree with Gitleaks and uploads SARIF alerts.
- **[`security.yml`](.github/workflows/security.yml):** Security Review suite running Bandit (`S`) checks, AST CSPRNG verification, and `zizmor` GitHub Actions workflow audits.
- **[`python-package.yml`](.github/workflows/python-package.yml):** Builds and validates `.whl`/`.tar.gz` packages and CLI entry points.

---

## Releases & Repository Links

- **GitHub Repository:** [asteroidcrib729/aegiskey-pgs](https://github.com/asteroidcrib729/aegiskey-pgs)
- **Prebuilt Windows Installers (`.exe` & `.msix`):** [GitHub Releases](https://github.com/asteroidcrib729/aegiskey-pgs/releases)

---

## Project Layout

```text
aegiskey-pgs/
├── .github/
│   ├── CODEOWNERS               # Default code owners
│   ├── ISSUE_TEMPLATE/          # Bug report & feature request forms
│   ├── workflows/               # CI, EXE/MSIX Release, CodeQL, Code/Secret/Dep Security, Wheel
│   ├── dependabot.yml           # Weekly uv & GitHub Actions dependency updates
│   └── pull_request_template.md
├── .vscode/                     # Synchronized Python 3.14.7 IDE settings, tasks & launch configs
├── docs/
│   ├── ARCHITECTURE.md          # 2022 -> 2026 transformation & security architecture
│   ├── screenshot-dark.png      # Obsidian Dark main studio screenshot
│   └── screenshot-light.png     # Studio Light Diceware passphrase screenshot
├── installers/
│   └── windows/                 # PyInstaller spec, Inno Setup .iss, MSIX manifest & build scripts
├── src/password_generator/
│   ├── __main__.py              # CLI / module entry point
│   ├── app.py                   # Bootstrapper (DPI awareness + Tk root)
│   ├── py.typed                 # PEP 561 typing marker
│   ├── core/                    # Pure CSPRNG generators, charset, entropy & presets
│   ├── data/                    # Packaged 4,096-word Diceware dictionary
│   ├── services/                # Clipboard auto-wipe, RAM vault & non-secret prefs
│   └── ui/                      # HiDPI Tkinter workstation, themes & canvas widgets
├── tests/                       # Unit, service, installer & UI integration tests
├── .editorconfig                # Cross-editor indentation & encoding rules
├── .gitattributes               # Cross-platform LF / CRLF / binary Git rules
├── .markdownlint-cli2.jsonc     # Markdownlint configuration
├── .python-version              # Pinned to 3.14.7
├── .yamllint.yml                # Project-wide YAML linting rules
├── CHANGELOG.md                 # Keep a Changelog release history
├── CONTRIBUTING.md
├── LICENSE
├── SECURITY.md
├── pyproject.toml               # uv, Ruff, Pyrefly & Pytest configuration
└── uv.lock                      # Reproducible lockfile
```
