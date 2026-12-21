# Repositório do Harmonoid (`harmonoid-repo`)

[Español](README.md) | [English](README.en.md) | [Português](README.pt.md)

Repositório comunitário, automatizado e assinado com GPG nos formatos **APT** (`.deb`) e **YUM/DNF** (`.rpm`) para o [Harmonoid](https://harmonoid.com), com suporte nativo para arquiteturas **x86 de 64 bits (`amd64` / `x86_64`)** e **ARM de 64 bits (`arm64` / `aarch64`)**.

> **Aviso:** Este é um espelho de distribuição não oficial mantido pela comunidade que reempacota e assina criptograficamente os binários oficiais publicados pelo desenvolvedor do Harmonoid.

---

## 📦 Distribuições e arquiteturas suportadas

| Gerenciador de pacotes | Distribuições | Arquiteturas suportadas |
| :--- | :--- | :--- |
| **APT** (`.deb`) | Debian, Ubuntu, Linux Mint, Pop!_OS | `amd64`, `arm64` |
| **DNF / YUM** (`.rpm`) | Fedora, RHEL, Rocky Linux, AlmaLinux, openSUSE | `x86_64`, `aarch64` |

*(O gerenciador de pacotes do seu sistema detecta e seleciona automaticamente a arquitetura correspondente ao seu computador).*

---

## 🚀 Instalação

### 1. Debian / Ubuntu / Linux Mint (APT)

1. **Importar a chave pública GPG e adicionar a fonte do repositório (formato DEB822):**
   ```bash
   BASE="https://luiscas24.github.io"
   REPO="\$BASE/harmonoid-repo"

   sudo mkdir -p /etc/apt/keyrings
   curl -fsSL "\$REPO/harmonoid-archive-keyring.gpg" | sudo tee /etc/apt/keyrings/harmonoid-archive-keyring.gpg > /dev/null
   curl -fsSL "\$REPO/harmonoid.sources" | sudo tee /etc/apt/sources.list.d/harmonoid.sources > /dev/null
   ```

2. **Atualizar os índices e instalar o Harmonoid:**
   ```bash
   sudo apt update
   sudo apt install harmonoid
   ```

---

### 2. Fedora / RHEL / Enterprise Linux (DNF / YUM)

1. **Adicionar a configuração do repositório assinado:**
   ```bash
   BASE="https://luiscas24.github.io"
   REPO="\$BASE/harmonoid-repo"

   sudo curl -fsSL "\$REPO/harmonoid.repo" -o /etc/yum.repos.d/harmonoid.repo
   ```

2. **Instalar o Harmonoid (o DNF solicitará a confirmação da chave GPG na primeira execução):**
   ```bash
   sudo dnf install harmonoid
   ```

---

## 🌐 Navegação direta de pacotes e metadados

Você pode inspecionar a estrutura do repositório, verificar as assinaturas criptográficas (`InRelease`, `repomd.xml.asc`) ou baixar pacotes `.deb` e `.rpm` individuais diretamente pelo navegador ou via `curl` usando o endereço `luiscas24.github.io/harmonoid-repo/`:

* **Índice web do repositório (estilo FTP):** caminho raiz `/harmonoid-repo/`
* **Chave pública GPG (ASCII):** caminho `/harmonoid-repo/harmonoid-archive-keyring.asc`
* **Chave pública GPG (Binária):** caminho `/harmonoid-repo/harmonoid-archive-keyring.gpg`

---

## ⚙️ Como funciona

* **Sincronização automatizada:** Um fluxo do GitHub Actions verifica diariamente se há uma nova versão oficial do Harmonoid.
* **Multi-arquitetura e multi-formato:** Indexa automaticamente os pacotes `.deb` e `.rpm` para `x86_64` e `aarch64`, corrigindo os metadados de arquitetura quando necessário.
* **Integridade criptográfica:** Todos os metadados do repositório (`Release` / `InRelease` para APT, `repomd.xml` e cabeçalhos `.rpm` para DNF) são assinados com GPG antes da publicação.
