---
title: "Windows untuk Developer, Bagian 2: WSL2 Lebih Rinci — Linux Sungguhan di Dalam Windows"
description: "Kebanyakan orang install Ubuntu di WSL2 lalu berhenti di situ. Padahal bisa jauh lebih dalam — systemd, Nix, Docker tanpa Docker Desktop, sampai backup ruang kerja yang bisa di-restore dalam satu perintah."
date: 2026-04-05T18:31:00+07:00
author: "Sandikodev"
categories: ["DevOps"]
tags:
  [
    "wsl2",
    "linux",
    "windows",
    "docker",
    "nix",
    "debian",
    "kali-linux",
    "developer-workflow",
    "reproducibility",
  ]
image: "/images/blog/windows-developer-setup-part2-wsl2.webp"
ai_features:
  mermaid_diagrams: false
  code_snippets: true
  technical_depth: "intermediate"
content_type: "technical"
auto_toc: true
reading_time: true
draft: false
---

_Ini adalah Bagian 2 dari seri [Windows untuk Developer](/blog/windows-developer-setup-series-gateway). Belum baca bagian pertamanya juga nggak apa-apa, tapi kalau mau lihat konteks filosofinya bisa mampir ke sana dulu._

---

## WSL2 Bukan Emulasi

Ini hal pertama yang perlu diluruskan, krn (jujur) masih banyak yg salah paham soal ini.

WSL1 memang emulasi — ia menerjemahkan syscall Linux ke syscall Windows, yg artinya ada overhead dan ada beberapa hal yg memang nggak bisa jalan dgn benar. **WSL2 beda secara mendasar**: ia menjalankan kernel Linux sungguhan di dalam Hyper-V lightweight VM. Bukan compatibility layer, bukan terjemahan syscall — tapi kernel Linux asli yg jalan di sebelah Windows.

artinya apa? kurang lebih ya seperti ini:

```bash
# Di dalam WSL2 — ini Linux asli, bukan simulasi
uname -r
# 5.15.167.4-microsoft-standard-WSL2

# File system Linux yang proper
ls /etc/
# apt  bash.bashrc  environment  fstab  hosts  passwd  ...

# Package manager Linux yang sesungguhnya
sudo apt install ripgrep fzf tmux neovim
```

Filosofi "everything is a file" yg kita bahas di Bagian 1 tetap berlaku penuh di dalam WSL2. Kita dapat semua enaknya Linux — tapi di saat yg sama tetap bisa buka browser Windows, pakai aplikasi GUI Windows, dan file Windows juga bisa diakses langsung dari `/mnt/c/`.

```mermaid
graph LR
    subgraph "Windows Host"
        A[WezTerm]
        C[VS Code]
        D[Browser]
    end
    subgraph "WSL2 — Linux Kernel Asli"
        B[Shell / Terminal]
        F[Node.js via fnm]
        G[Python via pyenv]
        H[Docker Engine]
        I[Git + SSH keys]
    end
    subgraph "Remote Server"
        K[SSH Target]
    end
    A --> B
    C --> B
    A -->|SSH langsung| K
    B --> F
    B --> G
    B --> H
```

---

## Pilih Distro yang Tepat

kebanyakan tutorial WSL2 di luar sana cuma bilang "install Ubuntu" lalu selesai. Padahal WSL2 itu mendukung banyak distro, dan pilihan distro ini (menurut saya) lumayan penting.

```powershell
# Lihat semua distro yang tersedia
wsl --list --online

# Install distro spesifik
wsl --install -d Debian
wsl --install -d Ubuntu-24.04
wsl --install -d openSUSE-Leap-15.6

# Lihat yang sudah terinstall
wsl --list --verbose
# NAME              STATE           VERSION
# Debian            Running         2
# Ubuntu-24.04      Stopped         2
```

Saya pribadi pakai **Debian** untuk development, bukan Ubuntu. Alasannya sederhana saja: Debian lebih minimal — nggak ada snap packages yg nggak diminta, nggak ada telemetry Ubuntu yg diam-diam jalan di background. dan yg paling penting buat saya, Debian itu distro yg paling dekat sama production server yg rata-rata juga Debian atau Ubuntu LTS. Jadi kesamaan antara ruang kerja development dgn server production itu ngurangin kejutan waktu deploy.

kita juga bisa punya beberapa distro sekaligus untuk tujuan berbeda — nggak ada yg melarang kok (asal disk cukup saja awsowkskwk).

---

## Export/Import: Backup dan Replikasi Ruang Kerja

Ini fitur WSL2 yg paling jarang dibahas, padahal (jujur) berguna banget.

```powershell
# Export WSL instance sebagai file tar
wsl --export Debian D:\backups\debian-dev-2026.tar

# Import di mesin lain atau restore setelah reinstall Windows
wsl --import Debian-restored C:\WSL\Debian D:\backups\debian-dev-2026.tar
```

coba bayangkan skenario ini: kita sudah capek-capek setup WSL2 dgn semua tool yg dibutuhkan — neovim dgn semua plugin, tmux dgn konfigurasi yg sudah kita rapikan berbulan-bulan, semua CLI tools, semua SSH keys. Terus tiba-tiba ganti laptop (atau Windows-nya harus install ulang).

Tanpa export/import: ya setup ulang dari nol, berjam-jam, sambil coba ingat-ingat "dulu install apa saja ya dan konfigurasinya kek mana".

Dengan export/import: tinggal copy file tar ke mesin baru, satu perintah, dan ruang kerja yg identik sudah siap pakai — termasuk semua konfigurasi yg sudah kita tuning berbulan-bulan.

Dengan cara ini, kita punya **"replikasi ruang kerja"** yang praktis. Simpan file tar-nya di external drive atau cloud storage, dan kita punya backup yg bisa di-restore kapan pun.

---

## systemd: WSL2 yang Lebih Terasa "Linux"

Sejak WSL2 versi terbaru, `systemd` sudah didukung langsung. Ini (menurut saya) mengubah banyak hal.

```bash
# /etc/wsl.conf — aktifkan systemd
[boot]
systemd=true
```

Restart WSL2, dan sekarang kita bisa:

```bash
# Jalankan service seperti di Linux sungguhan
sudo systemctl start postgresql
sudo systemctl enable redis-server
sudo systemctl status nginx

# Lihat semua service yang berjalan
systemctl list-units --type=service --state=running
```

Sebelum ada dukungan systemd, WSL2 itu rasanya agak "setengah-setengah" — kita bisa install nginx, tapi nggak bisa `systemctl start nginx`, jadi harus jalanin binary-nya langsung dgn cara yg kurang natural. Sekarang batasan itu sudah nggak ada. WSL2 dgn systemd itu sudah hampir setara sama Linux di production.

---

## WSLg: Aplikasi GUI Linux di Windows

WSL2 sekarang sudah mendukung aplikasi GUI Linux secara langsung lewat **WSLg** (WSL GUI). Bukan X11 forwarding yg lambat dan patah-patah — WSLg pakai Wayland + RDP jadi rendering-nya jauh lebih mulus.

```bash
# Install aplikasi GUI Linux
sudo apt install gedit gimp inkscape

# Jalankan — muncul sebagai window Windows biasa
gedit &
# Window gedit muncul di taskbar Windows, berjalan smooth
```

Artinya kita bisa pakai **Neovide** (Neovim dgn GPU rendering) langsung dari WSL2, atau bahkan aplikasi GTK/Qt Linux lainnya, tanpa perlu repot setup X server terpisah.

---

## Kali Linux di WSL: Ada, Tapi Bukan untuk Sembarangan

Tim Kali Linux sudah melakukan porting resmi ke WSL. Kita bisa `wsl --install -d kali-linux` dan dalam hitungan menit punya akses ke ratusan tool penetration testing langsung dari Windows.

**Kali Linux lebih tepat jalan di mesin virtual yang benar-benar terisolasi**, bukan di WSL yg berbagi kernel dgn host Windows. Ini bukan soal teknis semata — ini soal **etika dan konsekuensi**:

Tool di Kali dirancang untuk pengujian keamanan yg _authorized_ — artinya ada asumsi bahwa penggunanya tahu apa yg mereka lakukan dan punya izin untuk melakukannya. Menjalankannya di WSL yg terhubung erat dgn host Windows menaikkan risiko "kecelakaan" yg merembet ke sistem utama, krn batas antara ruang pengujian dan sistem kerja sehari-hari jadi kabur. Isolasi yg memadai bukan paranoia — itu bentuk tanggung jawab.

Untuk VM yg benar-benar terisolasi, ada beberapa pilihan:

| Hypervisor         | Lisensi                       | Performa | Catatan                                           |
| ------------------ | ----------------------------- | -------- | ------------------------------------------------- |
| Hyper-V            | Gratis (built-in Windows Pro) | Baik     | Enable via "Turn Windows features on or off"      |
| VMware Workstation | Berbayar                      | Terbaik  | Paling mature untuk enterprise                    |
| VirtualBox         | Open source, gratis           | Laggy    | Cocok untuk belajar, kurang ideal untuk daily use |

Pilih saja sesuai kebutuhan dan tradeoff-nya. Ini bukan cuma soal praktis atau nggak, tapi juga soal paham konsekuensi dan tanggung jawab waktu pakai tool keamanan.

---

## Nix di WSL2: Setup yang Reproducible

Kalau peduli soal reproducibility, Nix layak dicoba (meskipun kurva belajarnya lumayan juga).

**Nix** itu package manager yg beda dari semua yg pernah kita kenal. Bukan apt, bukan brew, bukan winget. Nix adalah **functional package manager** — tiap paket di-hash berdasarkan semua dependensinya, jadi dua instalasi yg sama _selalu_ menghasilkan kondisi sistem yg identik, di mesin mana pun.

```bash
# Install Nix di WSL2
curl -L https://nixos.org/nix/install | sh

# Install package tanpa "mengotori" system
nix-shell -p nodejs_20 python311 rustc cargo
# Kamu masuk ke shell dengan semua tools tersedia
# Keluar dari shell → tools hilang, system bersih kembali
```

Selain itu ada **Home Manager** — cara mendefinisikan seluruh setup ruang kerja kita sebagai kode:

```nix
# ~/.config/home-manager/home.nix
{ config, pkgs, ... }:
{
  home.packages = with pkgs; [
    ripgrep
    fzf
    bat
    eza
    tmux
    neovim
  ];

  programs.git = {
    enable = true;
    userName = "Sandikodev";
    userEmail = "dev@sandikodev.com";
    extraConfig.commit.gpgsign = true;
  };

  programs.zsh = {
    enable = true;
    autosuggestions.enable = true;
  };
}
```

Jalankan `home-manager switch` dan seluruh setup kita langsung terkonfigurasi. Commit `home.nix` ke Git, dan kita punya **dotfiles yg benar-benar reproducible** — bukan cuma symlink ke file config, tapi deklarasi penuh tentang spt apa ruang kerja kita seharusnya.

Ini (menurut saya) bentuk paling rapi dari prinsip bersih dan terisolasi: bukan cuma ruang kerja yg terpisah, tapi setup yg **deklaratif, reproducible, dan bisa dilacak versinya di Git**.

### Nix untuk Kebutuhan yang Lebih Dalam

Kebanyakan orang kenal Nix cuma buat mengelola dotfiles atau menggantikan `apt`. Padahal manfaatnya justru paling kerasa di kasus yg lebih spesifik — tempat di mana "works on my machine" bukan cuma bikin kesal, tapi bisa berarti berjam-jam debugging yg sia-sia atau firmware yg nggak bisa diulang build-nya.

**Reverse Engineering dan Security Research**

Reverse engineering butuh toolchain yg sangat spesifik — versi tertentu dari `radare2`, `ghidra`, `gdb` dgn patch tertentu, `pwndbg` atau `peda` sebagai ekstensi GDB, `pwntools`, `ROPgadget`, dst. Masalahnya, versi yg berbeda dari tool-tool ini sering nggak cocok satu sama lain, dan kondisi sistem yg "kotor" bisa memicu hasil analisis yg meleset.

```nix
# shell.nix untuk reverse engineering environment
{ pkgs ? import <nixpkgs> {} }:
pkgs.mkShell {
  buildInputs = with pkgs; [
    radare2
    ghidra
    gdb
    pwndbg
    python3
    python3Packages.pwntools
    python3Packages.capstone
    binutils
    file
    xxd
    strace
    ltrace
  ];

  # Pastikan environment bersih dari variabel yang bisa mempengaruhi analisis
  shellHook = ''
    echo "RE environment ready"
    export PYTHONDONTWRITEBYTECODE=1
  '';
}
```

Setiap sesi analisis dimulai dari kondisi yg identik. Nggak ada lagi cerita "kemarin bisa, sekarang nggak bisa" cuma gara-gara ada update library yg nggak sengaja ikut ke-install.

**Low-Level Programming: OS Development dan Memory Management**

Kalau lagi nulis kernel module, ngoprek OS dari nol, atau eksperimen sama memory allocator, kita butuh toolchain yg presisi — versi GCC atau Clang yg spesifik, linker script yg pas, QEMU untuk emulasi, dan cross-compiler untuk target arsitektur yg beda.

```nix
# shell.nix untuk OS/kernel development
{ pkgs ? import <nixpkgs> {} }:
pkgs.mkShell {
  buildInputs = with pkgs; [
    # Cross-compiler untuk x86_64 bare metal
    pkgsCross.x86_64-embedded.buildPackages.gcc
    pkgsCross.x86_64-embedded.buildPackages.binutils

    # Emulasi
    qemu

    # Debugging
    gdb

    # Build tools
    gnumake
    nasm
    grub2

    # Analisis binary
    binutils
    objdump
  ];

  # Pastikan tidak ada library host yang "bocor" ke build environment
  hardeningDisable = [ "all" ];
}
```

Yg penting di sini bukan cuma tool-nya, tapi juga **isolasi dari library host**. Waktu bangun bare-metal binary, kita tentu nggak mau ada header atau library dari sistem host yg diam-diam ikut ter-link. Nix shell memastikan ruang build benar-benar bersih dari kontaminasi semacam itu.

**IoT dan Embedded: ESP-IDF, RTOS, dan SDK Management**

Ini kasus yg sering bikin pusing kalau nggak ditangani dgn benar. Development untuk ESP32 dgn ESP-IDF, STM32 dgn ARM toolchain, atau RTOS spt Zephyr atau FreeRTOS itu butuh:

- Versi toolchain yg sangat spesifik (ESP-IDF v5.x butuh Python versi tertentu, xtensa-gcc versi tertentu)
- Variabel sistem yg tepat (`IDF_PATH`, `IDF_TOOLS_PATH`, dll)
- Python virtual setup yg terisolasi untuk tool ESP-IDF
- Akses USB device yg benar dan stabil

Tanpa Nix, setup begini biasanya berujung ke script `install.sh` yg harus dijalanin manual, variabel sistem yg harus di-export tiap kali buka sesi baru, dan bentrok antara proyek ESP32 dgn proyek Python lain yg kebetulan butuh versi Python beda.

```nix
# shell.nix untuk ESP32 development dengan ESP-IDF
{ pkgs ? import <nixpkgs> {} }:
let
  # Pin versi ESP-IDF yang spesifik
  esp-idf = pkgs.esp-idf-full;
in
pkgs.mkShell {
  buildInputs = with pkgs; [
    esp-idf
    python3
    python3Packages.pip
    cmake
    ninja
    ccache
    # USB flashing
    esptool
  ];

  shellHook = ''
    export IDF_PATH=${esp-idf}
    export IDF_TOOLS_PATH=$HOME/.espressif
    source ${esp-idf}/export.sh 2>/dev/null
    echo "ESP-IDF environment ready: $(idf.py --version)"
  '';
}
```

Setiap developer di tim dapat kondisi ruang kerja yg identik. Nggak ada lagi "di laptop saya bisa flash, di laptop kamu gagal" cuma krn versi xtensa-gcc-nya beda.

**Cross-Compilation untuk Berbagai Target**

Nix punya `pkgsCross` — kumpulan toolchain buat cross-compilation ke berbagai arsitektur yg sudah dikonfigurasi dgn rapi:

```nix
{ pkgs ? import <nixpkgs> {} }:
{
  # Build untuk ARM (Raspberry Pi)
  armBuild = pkgs.pkgsCross.raspberryPi.buildPackages.gcc;

  # Build untuk RISC-V
  riscvBuild = pkgs.pkgsCross.riscv64.buildPackages.gcc;

  # Build untuk AVR (Arduino)
  avrBuild = pkgs.pkgsCross.avr.buildPackages.gcc;

  # Build untuk WebAssembly
  wasmBuild = pkgs.pkgsCross.wasi32.buildPackages.clang;
}
```

Ini hal yg di luar Nix biasanya makan waktu berjam-jam buat setup manual — download toolchain, extract, atur PATH, pastikan nggak bentrok sama toolchain lain. Dgn Nix, semuanya jadi deklaratif.

**Riset dan Eksperimen yang Bisa Diulang**

Untuk riset yg butuh hasil yg bisa diulang — benchmark performa, eksperimen compiler, atau analisis binary — Nix bikin kita bisa mendefinisikan kondisi eksperimen secara eksplisit dan menyimpannya bareng kode:

```nix
# flake.nix — environment yang di-pin ke commit nixpkgs tertentu
{
  inputs.nixpkgs.url = "github:NixOS/nixpkgs/23.11";

  outputs = { self, nixpkgs }: {
    devShells.x86_64-linux.default = nixpkgs.legacyPackages.x86_64-linux.mkShell {
      buildInputs = with nixpkgs.legacyPackages.x86_64-linux; [
        # Versi compiler yang di-pin, tidak akan berubah
        gcc13
        clang_17
        valgrind
        perf-tools
        hyperfine  # benchmarking tool
      ];
    };
  };
}
```

Dengan `flake.nix`, setup-nya di-pin ke commit nixpkgs yg spesifik. Artinya enam bulan lagi, atau di mesin orang lain, `nix develop` bakal menghasilkan kondisi yg **byte-for-byte identik** — termasuk versi compiler yg sama, versi library yg sama, bahkan versi linker yg sama.

---

## Docker di WSL2: Tanpa Docker Desktop

Docker Desktop untuk Windows itu aplikasi yg berat. Sejak 2022, ia juga butuh lisensi untuk penggunaan komersial. dan sebenernya, kita nggak membutuhkannya.

Docker Engine bisa dipasang langsung di dalam WSL2:

```bash
# Install Docker Engine di WSL2 Debian
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg \
  -o /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) \
  signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list
sudo apt install docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Tambahkan user ke group docker
sudo usermod -aG docker $USER
```

Hasilnya: Docker Engine jalan langsung di dalam WSL2, tanpa Docker Desktop, tanpa biaya lisensi, tanpa beban GUI yg makan RAM bahkan waktu kita lagi nggak pakai. Krn WSL2 sudah punya kernel Linux sungguhan, Docker jalan dgn performa yg hampir sama dgn Linux native — nggak ada lapisan virtualisasi tambahan yg harus dilewati.

meskipun belakangan WSL Windows menyediakan integrasinya dengan Docker Desktop. Docker Desktop di sini cuma antarmuka GUI; system API-nya tetap pakai docker.io yang jalan di dalam WSL, dan di bawah kernel tetap hypervisor. Untuk setup yg sudah matang, ini cukup efektif — nggak banyak kabel yang berserakan, semuanya mulai dikelola lebih rapi oleh Windows. Tapi tentu, performa Docker di Linux langsung tanpa lewat hypervisor host Windows jauh lebih baik. Ya, lagi-lagi tradeoff bagi yang masih butuh SystemAPI NT milik Windows. (Dan kebanyakan yang mempertanyakan cuma mau paham dari segi GUI, bukan dari segi aplikasi sistem dan pemanggilan fungsi untuk sumber daya yang benar-benar dibutuhkan. That's the whole point.)

```mermaid

graph TD
    subgraph "❌ Docker Desktop"
        A[Windows Host] --> B[Docker Desktop GUI\n+ lisensi komersial]
        B --> C[Hyper-V VM terpisah]
        C --> D[Docker Engine]
    end
    subgraph "✅ Docker di WSL2"
        E[Windows Host] --> F[WSL2 — Debian]
        F --> G[Docker Engine langsung]
        G --> H[Containers]
    end
    style B fill:#ff6b6b,color:#fff
    style G fill:#51cf66,color:#fff
```

---

## Interoperabilitas: Akses Localhost Lintas Sistem

Salah satu hal yg sering bikin bingung: gimana caranya dev server yg jalan di WSL2 bisa diakses dari browser Windows?

Jawabannya sederhana: **WSL2 melakukan localhost mirroring secara otomatis**. Dev server yg jalan di `0.0.0.0:3000` di dalam WSL2 bisa langsung dibuka lewat `localhost:3000` di browser Windows.

Untuk remote server lewat SSH, ada **SSH Local Port Forwarding**:

```bash
# Akses port 3000 di remote server seolah-olah berjalan di localhost
ssh -L 8080:localhost:3000 user@remote-server

# Sekarang buka browser Windows: http://localhost:8080
# Traffic diteruskan melalui tunnel SSH ke remote:3000
```

Keuntungannya: kita nggak perlu buka port firewall di server publik, krn semua traffic lewat jalur SSH yg sudah aman.

Kebanyakan IDE modern dgn fitur Remote SSH (VS Code, JetBrains) sudah melakukan port forwarding ini secara otomatis — jadi kita nggak perlu setup manual lagi.

---

## Setup WSL2 Minimal dari Nol

Ini urutan yg saya sarankan kalau mau setup WSL2 dari nol:

```powershell
# 1. Install WSL2 dengan Debian
wsl --install -d Debian

# 2. Masuk ke Debian
wsl -d Debian
```

```bash
# 3. Update dan install essentials
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl wget build-essential

# 4. Aktifkan systemd
echo "[boot]
systemd=true" | sudo tee /etc/wsl.conf

# 5. Install tools yang sering dipakai
sudo apt install -y ripgrep fzf bat tmux neovim

# 6. Setup Git dengan GPG signing
git config --global user.name "Namamu"
git config --global user.email "email@kamu.com"
git config --global commit.gpgsign true
```

```powershell
# 7. Export sebagai backup awal
wsl --export Debian D:\backups\debian-fresh.tar
```

Dari titik ini, kita tinggal pilih mau tambah Nix untuk reproducibility, atau langsung install Docker Engine buat alur kerja container.

---

_Lanjut ke [Bagian 3: Ekosistem Bahasa](/blog/windows-developer-setup-part3-language-ecosystems) untuk strategi isolasi tiap bahasa pemrograman._

_Atau kembali ke [ringkasan seri](/blog/windows-developer-setup-series-gateway)._
