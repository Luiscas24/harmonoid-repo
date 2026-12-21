# Harmonoid Repository (`harmonoid-repo`)

[Español](README.md) | [English](README.en.md) | [Português](README.pt.md)

Unofficial, automated, and GPG-signed **APT** (`.deb`) and **YUM/DNF** (`.rpm`) package repository for [Harmonoid](https://harmonoid.com), supporting both **64-bit x86 (`amd64` / `x86_64`)** and **64-bit ARM (`arm64` / `aarch64`)** architectures.

> **Disclaimer:** This is an unofficial community-maintained distribution mirror that repackages and cryptographically signs the official binaries published by the Harmonoid developer.

---

## 📦 Supported Distributions & Architectures

| Package Manager | Distributions | Supported Architectures |
| :--- | :--- | :--- |
| **APT** (`.deb`) | Debian, Ubuntu, Linux Mint, Pop!_OS | `amd64`, `arm64` |
| **DNF / YUM** (`.rpm`) | Fedora, RHEL, Rocky Linux, AlmaLinux, openSUSE | `x86_64`, `aarch64` |

*(Your system's package manager automatically selects the matching architecture).*

---

## 🚀 Installation

### 1. Debian / Ubuntu / Linux Mint (APT)

1. **Import the GPG public key and add the repository source (DEB822 format):**
   ```bash
   BASE="https://luiscas24.github.io"
   REPO="\$BASE/harmonoid-repo"

   sudo mkdir -p /etc/apt/keyrings
   curl -fsSL "\$REPO/harmonoid-archive-keyring.gpg" | sudo tee /etc/apt/keyrings/harmonoid-archive-keyring.gpg > /dev/null
   curl -fsSL "\$REPO/harmonoid.sources" | sudo tee /etc/apt/sources.list.d/harmonoid.sources > /dev/null
   ```

2. **Update package lists and install Harmonoid:**
   ```bash
   sudo apt update
   sudo apt install harmonoid
   ```

---

### 2. Fedora / RHEL / Enterprise Linux (DNF / YUM)

1. **Add the signed repository configuration:**
   ```bash
   BASE="https://luiscas24.github.io"
   REPO="\$BASE/harmonoid-repo"

   sudo curl -fsSL "\$REPO/harmonoid.repo" -o /etc/yum.repos.d/harmonoid.repo
   ```

2. **Install Harmonoid (DNF will prompt to accept the GPG key on first run):**
   ```bash
   sudo dnf install harmonoid
   ```

---

## 🌐 Direct Package & Metadata Browsing

You can inspect the repository structure, verify cryptographic signatures (`InRelease`, `repomd.xml.asc`), or download individual `.deb` and `.rpm` packages directly via browser or `curl` under `luiscas24.github.io/harmonoid-repo/`:

* **Repository Web Index (FTP-style):** root path `/harmonoid-repo/`
* **GPG Public Key (ASCII):** path `/harmonoid-repo/harmonoid-archive-keyring.asc`
* **GPG Public Key (Binary):** path `/harmonoid-repo/harmonoid-archive-keyring.gpg`

---

## ⚙️ How It Works

* **Automated Sync:** A GitHub Actions workflow checks daily for new official Harmonoid releases.
* **Multi-Arch & Multi-Format:** Automatically indexes both `.deb` and `.rpm` packages for `x86_64` and `aarch64`, fixing package architecture metadata when needed.
* **Cryptographic Integrity:** All repository metadata (`Release` / `InRelease` for APT, `repomd.xml` and `.rpm` headers for DNF) are signed with GPG before deployment.
