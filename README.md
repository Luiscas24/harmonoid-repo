# Repositorio de Harmonoid (`harmonoid-repo`)

[Español](README.md) | [English](README.en.md) | [Português](README.pt.md)

Repositorio comunitario, automatizado y firmado con GPG en formatos **APT** (`.deb`) y **YUM/DNF** (`.rpm`) para [Harmonoid](https://harmonoid.com), con soporte nativo para arquitecturas **x86 de 64 bits (`amd64` / `x86_64`)** y **ARM de 64 bits (`arm64` / `aarch64`)**.

> **Aviso:** Este es un espejo de distribución no oficial mantenido por la comunidad que reempaqueta y firma criptográficamente los binarios oficiales publicados por el desarrollador de Harmonoid.

---

## 📦 Distribuciones y arquitecturas soportadas

| Gestor de paquetes | Distribuciones | Arquitecturas soportadas |
| :--- | :--- | :--- |
| **APT** (`.deb`) | Debian, Ubuntu, Linux Mint, Pop!_OS | `amd64`, `arm64` |
| **DNF / YUM** (`.rpm`) | Fedora, RHEL, Rocky Linux, AlmaLinux, openSUSE | `x86_64`, `aarch64` |

*(El gestor de paquetes de tu sistema detecta y selecciona automáticamente la arquitectura correspondiente a tu equipo).*

---

## 🚀 Instalación

### 1. Debian / Ubuntu / Linux Mint (APT)

1. **Importar la llave pública GPG y añadir la fuente del repositorio (formato DEB822):**
   ```bash
   BASE="https://luiscas24.github.io"
   REPO="\$BASE/harmonoid-repo"

   sudo mkdir -p /etc/apt/keyrings
   curl -fsSL "\$REPO/harmonoid-archive-keyring.gpg" | sudo tee /etc/apt/keyrings/harmonoid-archive-keyring.gpg > /dev/null
   curl -fsSL "\$REPO/harmonoid.sources" | sudo tee /etc/apt/sources.list.d/harmonoid.sources > /dev/null
   ```

2. **Actualizar índices e instalar Harmonoid:**
   ```bash
   sudo apt update
   sudo apt install harmonoid
   ```

---

### 2. Fedora / RHEL / Enterprise Linux (DNF / YUM)

1. **Añadir la configuración del repositorio firmado:**
   ```bash
   BASE="https://luiscas24.github.io"
   REPO="\$BASE/harmonoid-repo"

   sudo curl -fsSL "\$REPO/harmonoid.repo" -o /etc/yum.repos.d/harmonoid.repo
   ```

2. **Instalar Harmonoid (DNF te pedirá confirmar la llave GPG en el primer uso):**
   ```bash
   sudo dnf install harmonoid
   ```

---

## 🌐 Exploración directa de paquetes y metadatos

Puedes inspeccionar la estructura del repositorio, verificar las firmas criptográficas (`InRelease`, `repomd.xml.asc`) o descargar paquetes `.deb` y `.rpm` individuales directamente desde el navegador o con `curl` usando la ruta base `luiscas24.github.io/harmonoid-repo/`:

* **Índice web del repositorio (estilo FTP):** ruta raíz `/harmonoid-repo/`
* **Llave pública GPG (ASCII):** ruta `/harmonoid-repo/harmonoid-archive-keyring.asc`
* **Llave pública GPG (Binaria):** ruta `/harmonoid-repo/harmonoid-archive-keyring.gpg`

---

## ⚙️ Funcionamiento interno

* **Sincronización automatizada:** Un flujo de GitHub Actions comprueba diariamente si existe una nueva versión oficial de Harmonoid.
* **Multi-arquitectura y multi-formato:** Indexa automáticamente los paquetes `.deb` y `.rpm` para `x86_64` y `aarch64`, corrigiendo los metadatos de arquitectura cuando es necesario.
* **Integridad criptográfica:** Todos los metadatos del repositorio (`Release` / `InRelease` para APT, `repomd.xml` y cabeceras `.rpm` para DNF) se firman con GPG antes de su despliegue.
