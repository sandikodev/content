---
title: "Windows untuk Developer: Host Bersih, CLI, dan Etika Kerja"
description: "Dari Arch Linux ke Windows dengan aturan yang jelas. WSL2, Nix, Poetry, fnm, GPG signing, dan cara menjaga host tetap bersih."
date: 2026-04-05T18:29:39+07:00
author: "Sandikodev"
categories: ["DevOps"]
tags:
  [
    "windows",
    "wsl2",
    "linux",
    "developer-workflow",
    "laragon",
    "docker",
    "nix",
    "dotnet",
    "java",
    "philosophy",
    "productivity",
    "clean-setup",
    "scoop",
    "winget",
    "graalvm",
  ]
image: "/images/blog/windows-clean-developer-philosophy.webp"
ai_features:
  mermaid_diagrams: false
  code_snippets: true
  technical_depth: "intermediate"
content_type: "technical"
auto_toc: true
reading_time: true
draft: true
---

## Saya Pakai Windows, Tapi...

Saya pakai Windows untuk ngoding sehari-hari, tapi ada syaratnya.

Bukan Windows yang penuh dengan Node.js terinstall langsung di host, XAMPP terus jalan di background, Python 2 dan Python 3 saling tabrakan di PATH, lalu registry-nya sudah berantakan sejak hari pertama dipakai. Kalau kondisinya begitu, wajar aja orang kesal dengan Windows.

Yang saya maksud adalah Windows dengan satu prinsip sederhana: **Keep It Clean, Keep It Simple.**

Prinsip ini datang dari pengalaman bertahun-tahun — dari Arch Linux, Gentoo, sampai Linux From Scratch — yang akhirnya bikin saya paham satu hal: **setiap platform punya batasnya sendiri, dan kita tinggal kerja sesuai batas itu.**

---

## Dari Arch Linux ke Windows

Sebelum bicara Windows, saya mau sedikit jelasin latar belakangnya. Ini penting supaya jelas kenapa cara pandang saya (mungkin) agaknya cukup beda dari kebanyakan tulisan tentang "setup Windows untuk developer".

Saya pakai Windows bukan krn belum pernah coba sistem lain. Saya datang lagi ke sini (jujur) malah setelah lama pakai Linux, dan lewat beberapa sistem yang bikin saya paham komputer dari bawah (namun itupun tetap dgn bbrp syarat spesifikasi tertentu dan memang kebutuhan lingkungan yang memaksa saya kembali untuk bergulat dengan apps/system yang berkaitan dengan SysAPI dari NT - Windows):

- **Arch Linux** — distro yang bikin saya mengerti tiap lapisan sistem. Waktu saya pakai, dulu instalasinya masih manual: partisi disk, bootloader, dan pilihan paket saya atur sendiri. Sekarang ada `archinstall`, tapi pelajaran utamanya tetap dari cara lama tsb.
- **Gentoo** — lebih jauh lagi. kita disini tidak cuma perkara pilih-memilih paket, tapi juga (terkadang) menyusun semuanya dari source code dengan USE flags, jika kita memang membutuhkan spesifikasi tertentu untuk program yang ingin kita jalankan/kelola di lingkungan yg kita gunakan.
- **Linux From Scratch (LFS)** — disini kita menjadi sangat jauh lebih aware tentang *membangun sistem operasi* tapi dari nol, meskipun intinya bukan secara harafiah dari nol. tapi setidaknya mulai dari menyusun batu-bata untuk dinding, mengelola bagaimana cara tiap bata diletakan... semuanya kita tentukan sendiri, bukan sekedar install binary asal tempel langsung jadi, bukan sekadar ricing, tapi literely bikin paket demi paket dari kernel sampai userspace.

```
Timeline OS:
2015 → Arch Linux (belajar internal OS)
2018 → Ubuntu / Debian (produktivitas)
2020 → CentOS (enterprise server)
2022 → Windows 10/11 + WSL2 (era stabilitas)
```

Dari pengalaman itulah saya punya dasar yang cukup kuat untuk kembali memilih Windows (meskipun tetap dengan term of condition-nya spt diatas tadi looh ya..) krn saya tahu alasan memakainya dan apa konsekuensi atas pilihan tsb. Bukan sekedar program/aplikasi asal jalan.

Mungkin bagi sebagian orang terdengar rumit. Tapi bagi saya yang tumbuh dari mentalitas seorang engineer (Software - Perangkat Lunak), perjalanan itu secara alami membawa saya ke perhatian yang sering terlewat: gimana filosofi perangkat lunak bermula, lingkungan kerja, dan budaya komunitas di balik tiap sistem... dst. Dari luar, FreeBSD, GNU/Linux, Arch, dan Gentoo mungkin terlihat mirip. Tapi begitu kita ikut pelajari detail cara kerja dan keputusan di baliknya, bedanya mulai nampak. FreeBSD punya pendekatan komunitas yang cukup berbeda dari GNU/Linux. Gentoo, meski sama-sama Linux, mengelola paket dan sistem dengan cara yang tidak sama dengan Arch.

jadi krn sudah lama di lingkungan low-level (eg: linux), kini saya jadi lebih mudah untuk melihat dua hal sekaligus: bagian Windows yang memang enak dipakai, dan bagian yang sebaiknya (mungkin) memang tidak perlu saya sentuh demi kebersihan sistem.

---

## Masalah Windows, Terus Terang

Sebelum cari solusi, saya mau jujur dulu soal akar masalahnya.

Linux dan Unix punya prinsip yang rapi: **everything is a file**. Konfigurasi ada di `/etc`. Proses muncul di `/proc`. Socket di `/var/run`. Semuanya berupa teks, mudah dibuka, dan mudah dilacak di Git.

dan kita semua tahu bahwa Windows tumbuh dari latar yang beda. DOS dulu dibuat untuk menyaingi pasar multimedia era 80–90an, bukan untuk kerapian arsitektur. Warisannya masih terasa sampai sekarang:

```
Linux/Unix                    Windows
─────────────────────         ─────────────────────
/etc/nginx/nginx.conf    vs   HKEY_LOCAL_MACHINE\SOFTWARE\...
~/.bashrc                vs   %APPDATA%\...\settings.json
/usr/bin/python3         vs   C:\Python311\python.exe (+ PATH chaos)
systemd unit files       vs   Windows Services + Task Scheduler
```

Registry itu warisan era DOS yang tetap dipakai karena kompatibilitas dijaga mati-matian di Windows. Tiap aplikasi yang dipasang ikut menulis konfigurasi ke sana: lokasi binary, lisensi, preferensi, sampai hal-hal yang tidak pernah kita minta. Waktu aplikasi dihapus, entri itu sering tertinggal. Lama-lama registry penuh entri mati, dan tidak ada yang berani membereskannya — (termasuk) si Microsoft sendiri awsowkskwk.

Meski begitu, Windows tetap dipakai luas di pasar massal. Yang bisa dipakai banyak orang biasanya memang lebih unggul dari yang paling rapi secara arsitektur.

### Host Berantakan vs Host yang Dijaga Bersih

Konsep ini inti dari seluruh cara kerja saya. Tiap kali mau pasang sesuatu di Windows, saya tanyakan dulu: _"Apakah ini akan mengotori host saya?"_

| Aspek            | Host Berantakan                               | Host Dijaga Bersih                            |
| ---------------- | --------------------------------------------- | --------------------------------------------- |
| Cara install     | `.exe` installer global, `pip install` global | WSL2, Docker, atau Nix Shell                  |
| Dampak ke sistem | Registry kotor, PATH membengkak               | Sistem induk tetap bersih dan cepat           |
| Versioning       | Sulit jalankan dua versi DB sekaligus         | Mudah — setiap proyek punya container sendiri |
| Uninstall        | Selalu meninggalkan residu di `AppData`       | Hapus container/folder, laptop kembali baru   |

**Software pada dasarnya adalah teks.** (meskipun tidak literely teks sih, intinya byte) Teks yang baik itu teratur, bisa dilacak versinya, dan bisa dibuang bersih. Prinsip ini berlaku untuk kode yang saya tulis, dan semestinya berlaku juga untuk ruang kerja tempat kode itu jalan (meskipun tidak melulu harus ideal, lagi-lagi tergantung tradeoff).

> [!CAUTION]
> Membiarkan host berantakan bukan cuma soal estetika. Satu instalasi global yang rusak bisa merusak registry Windows secara permanen, sampai-sampai kita terpaksa install ulang OS total cuma buat membereskan error PATH atau DLL yang meleset.

---

## Prinsip Saya: Windows Hanya untuk Windows

Ini aturan yang saya pegang keras:

> **Windows adalah untuk ekosistem Windows. Development lainnya? Isolasi.**

```mermaid
flowchart TD
    A[Windows Host] --> B{Jenis Development?}
    B -->|Ekosistem Windows| C[.NET / C# / VB / Blazor]
    B -->|Web / Backend Umum| D[WSL2 atau Docker]
    B -->|PHP Development| E[Laragon]
    B -->|Server-side| F[SSH ke Linux Server]

    C --> G[Visual Studio IDE - ikuti konvensi]
    D --> H[Linux environment yang clean & isolated]
    E --> I[Toolkit lengkap, plug and play]
    F --> J[WezTerm + SSH = Linux experience penuh]

    style A fill:#0078d4,color:#fff
    style H fill:#e95420,color:#fff
    style J fill:#e95420,color:#fff
```

**Larangan keras di host Windows saya:**

- ❌ Node.js langsung di Windows host
- ❌ Python langsung di Windows host (kecuali untuk tool khusus Windows)
- ❌ XAMPP atau stack PHP manual
- ❌ Git bash sebagai terminal utama (pakai WezTerm + WSL)

---

## WSL2: Linux di Dalam Windows, Bukan Kompromi

WSL2 bukan emulasi. Ini **Linux kernel sungguhan** yang jalan di Hyper-V lightweight VM. Artinya:

```bash
# Di dalam WSL2 — ini Linux asli
uname -r
# 5.15.167.4-microsoft-standard-WSL2

# File system Linux yang proper
ls /etc/
# apt  bash.bashrc  environment  fstab  hosts  ...

# Package manager Linux yang sesungguhnya
sudo apt install ripgrep fzf tmux neovim
```

Prinsip "everything is a file" tetap berlaku di dalam WSL2. Kita dapat semua enaknya Linux, tapi tetap bisa buka browser Windows, pakai aplikasi GUI Windows, dan file Windows bisa diakses dari `/mnt/c/`.

```mermaid
graph LR
    subgraph Windows Host
        A[WezTerm] --> B[WSL2]
        C[VS Code] --> B
        D[Browser]
        E[winget apps]
    end
    subgraph WSL2 - Linux
        B --> F[Node.js via nvm]
        B --> G[Python via pyenv]
        B --> H[Docker Engine]
        B --> I[Git + SSH keys]
        B --> J[Dev tools]
    end
    subgraph Remote
        K[SSH Server Linux]
    end
    A --> K
```

**Aturan saya untuk WSL2:**

- Semua toolchain development ada di sini
- Pakai `nvm` (atau `fnm` kalau mau lebih cepat) untuk versioning Node.js
- Pakai `pyenv` untuk versioning Python
- Docker Engine langsung di WSL2, bukan Docker Desktop di Windows (lebih ringan)

---

## Kelola Distro WSL2: Lebih dari Sekadar Ubuntu

Kebanyakan tutorial WSL2 cuma ngajarin install Ubuntu lalu selesai. Padahal WSL2 bisa jauh lebih fleksibel dari itu.

### Banyak Distro, Beda Keperluan

```powershell
# Lihat semua distro yang tersedia
wsl --list --online

# Install distro spesifik
wsl --install -d Debian
wsl --install -d Ubuntu-24.04
wsl --install -d openSUSE-Leap-15.6

# Lihat distro yang terinstall
wsl --list --verbose
# NAME              STATE           VERSION
# Ubuntu-24.04      Running         2
# Debian            Stopped         2
# docker-desktop    Running         2
```

Saya pribadi pakai **Debian** untuk development — lebih minimal dari Ubuntu, nggak ada snap packages yang nggak diminta, dan lebih dekat ke production server yang biasanya juga pakai Debian.

### Kali Linux di WSL: Ada, Tapi Bukan untuk Sembarangan

Tim Kali Linux sudah bikin porting resmi ke WSL — kita bisa `wsl --install -d kali-linux` dan dalam hitungan menit punya akses ke ratusan tool penetration testing langsung dari Windows.

Tapi ada catatan penting: **Kali Linux lebih tepat jalan di mesin virtual (VM) yang benar-benar terisolasi**, bukan di WSL yang berbagi kernel dengan host Windows.

> [!WARNING]
> Menjalankan tool pentest di WSL yang terhubung ke host meningkatkan risiko "kecelakaan" yang kena ke sistem utama. Isolasi yang memadai itu bentuk tanggung jawab etis seorang security professional, bukan sekadar paranoia teknis.

| Hypervisor         | Lisensi                       | Performa | Catatan                                           |
| ------------------ | ----------------------------- | -------- | ------------------------------------------------- |
| Hyper-V            | Gratis (built-in Windows Pro) | Baik     | Enable via "Turn Windows features on or off"      |
| VMware Workstation | Berbayar                      | Terbaik  | Paling mature untuk enterprise                    |
| VirtualBox         | Open source, gratis           | Laggy    | Cocok untuk belajar, kurang ideal untuk daily use |

Pilih sesuai kebutuhan dan tradeoff yang kita pahami sepenuhnya.

---

## Etika Digital: Ujung-Ujungnya Kembali ke Manusia

Di sinilah obrolan soal setup developer naik ke level yang lebih mendasar.

Semua yang kita bahas — WSL2, ruang kerja terisolasi, host yang dijaga bersih, GPG signing — bukan cuma soal efisiensi teknis. Ada satu hal yang mengikat semuanya: **etika dan tanggung jawab**.

Ini yang sejak lama disuarakan oleh **Richard Stallman** — pendiri GNU. Buat Stallman, pertanyaannya bukan cuma "apakah software ini jalan?" tapi "apakah software ini menghormati penggunanya?" Apakah ia terbuka soal apa yang dilakukannya? Apakah bisa diaudit? Apakah ia kasih kendali ke pengguna, atau diam-diam mengambilnya?

Kita nggak harus sepakat dengan semua posisi Stallman yang kadang memang ekstrem. Tapi intinya tetap relevan: **software yang kita pakai ikut membentuk cara kita berpikir dan bekerja**. Software yang tertutup, diam-diam mengambil data tanpa izin, dan nggak jelas aturannya bukan cuma masalah privasi teknis. Itu masalah kendali atas cara kita berpikir.

Contoh lain ada **Terry Davis** dengan **TempleOS**-nya. Davis membangun sistem operasi seorang diri, bertahun-tahun, krn dia percaya komputer seharusnya bisa dipahami dan dikendalikan sepenuhnya oleh penggunanya. Kondisinya memang rumit, tapi ada bagian yang masuk akal buat kita yang serius memikirkan hubungan manusia dan mesin. _(Kalau penasaran: [Palladium Magazine punya ulasan yang menarik](https://www.palladiummag.com/2022/04/01/palladium-is-now-templeos/) soal warisan Davis.)_

Kita nggak perlu sampai sejauh itu buat mengambil pelajarannya.

### Mental adalah Software

Ada satu analogi yang selalu saya pegang:

> **Mental manusia adalah software. Tubuh adalah hardware-nya.**

Software yang jalan di atas hardware yang rusak pasti bermasalah. Sebaliknya juga berlaku: **hardware yang terus-menerus dipaksa menjalankan software yang rusak, lama-lama ikut rusak.**

Seperti virus di komputer — software yang terjangkit nggak berhenti di situ. Ia **menyebar**, mengubah proses lain, dan akhirnya merusak seluruh sistem yang bersentuhan dengannya.

Contoh paling jelas ada di **konten brainrot di TikTok dan platform sejenis**. Ini bukan tontonan yang "kurang berguna" saja. Algoritmanya sengaja dibuat buat mengejar durasi tonton dengan cara termudah: rangsangan instan, tanpa konteks, tanpa makna, tanpa konsekuensi. Daya fokus terkikis, kesabaran membaca hal yang kompleks turun, dan kemampuan berpikir kritis ikut melemah.

Ini bukan kebetulan, tapi **desain yang memang disengaja** — metrik keterlibatan dikejar tanpa memedulikan dampaknya pada "hardware" si pengguna.

Ujungnya sama: **kualitas berpikir yang menurun**. Orang makin sulit membaca tulisan panjang, makin nggak sabar dengan penjelasan yang butuh konteks, makin mudah terpancing rangsangan pendek, dan makin bingung membedakan informasi yang benar.

Software yang rusak, menyebar, dan merusak hardware-nya sendiri.

### Tanggung Jawab Developer

Jadi pertanyaannya nggak berhenti di "gimana cara menata ruang kerja yang bersih?" tapi lanjut ke:

- Software yang kamu buat — apakah ia menghormati penggunanya?
- Data yang kamu kumpulkan — apakah pengguna benar-benar paham konsekuensinya?
- Sistem yang kamu deploy — apakah jelas dan transparan soal apa yang ia lakukan?

Pengguna biasa juga perlu paham batas privasi di dunia digital. Bukan krn mereka harus jadi programmer, tapi krn tiap hari mereka memakai sistem yang memengaruhi hidupnya.

Dan kita, sebagai developer, punya tanggung jawab yang lebih besar lagi.

> **Sebaik-baik teknologi, semua kembali pada SDM itu sendiri.**

Setup yang bersih, ruang kerja yang terisolasi, commit yang ditandatangani — semuanya berangkat dari kesadaran yang sama: **tiap keputusan teknis juga keputusan etis.**

---

### Export/Import: Backup dan Replikasi Ruang Kerja

Ini fitur WSL2 yang jarang dibahas tapi kepake banget:

```powershell
# Export WSL instance sebagai backup
wsl --export Ubuntu-24.04 D:\backups\ubuntu-dev.tar

# Import di mesin lain atau restore
wsl --import Ubuntu-dev C:\WSL\Ubuntu-dev D:\backups\ubuntu-dev.tar

# Hasilnya: environment yang identik, termasuk semua tools yang sudah diinstall
```

Ini replikasi ruang kerja yang sesungguhnya. Kita bisa setup WSL2 sekali, export, lalu import di laptop baru dalam hitungan menit. Nggak perlu setup ulang dari nol.

### WSL2 + systemd: Linux yang Lebih "Linux"

Sejak WSL2 versi terbaru, `systemd` sudah didukung secara bawaan:

```bash
# /etc/wsl.conf
[boot]
systemd=true
```

Artinya kita bisa jalankan service spt di Linux sungguhan:

```bash
sudo systemctl start postgresql
sudo systemctl enable redis-server
sudo systemctl status nginx
```

Ini bikin WSL2 berubah dari sekadar "mirip Linux" jadi Linux yang hampir setara server produksi.

### WSLg: Aplikasi GUI Linux di Windows

WSL2 sekarang mendukung aplikasi GUI Linux langsung lewat **WSLg** (WSL GUI):

```bash
# Install aplikasi GUI Linux
sudo apt install gedit gimp inkscape

# Jalankan — muncul sebagai window Windows biasa
gedit &
```

Ini bukan X11 forwarding yang lambat. WSLg pakai Wayland + RDP supaya tampilannya mulus. Artinya kita bisa pakai **Neovim dengan GUI frontend** (spt Neovide) atau **aplikasi GTK** langsung dari WSL2.

---

## Nix di Dalam WSL2: Setup yang Selalu Sama

Kalau peduli soal reproducibility, ini salah satu topik yang layak dipelajari lebih dalam.

**Nix** adalah package manager yang beda dari semua yang pernah kita kenal. Bukan apt, bukan brew, bukan winget. Nix itu **functional package manager** — tiap package di-hash berdasarkan semua dependency-nya, jadi dua instalasi yang sama _selalu_ menghasilkan kondisi ruang kerja yang identik.

```bash
# Install Nix di WSL2
curl -L https://nixos.org/nix/install | sh

# Install package tanpa "mengotori" system
nix-shell -p nodejs_20 python311 rustc cargo
# Kamu masuk ke shell dengan semua tools tersedia
# Keluar dari shell → tools hilang, system bersih

# Atau pakai nix-env untuk permanent install
nix-env -iA nixpkgs.ripgrep nixpkgs.fzf nixpkgs.bat
```

### Home Manager: Dotfiles sebagai Kode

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
  };
}
```

Jalankan `home-manager switch` dan seluruh setup kita langsung terkonfigurasi. Commit `home.nix` ke Git, dan kita punya **dotfiles yang benar-benar reproducible** — bukan cuma symlink ke file config.

Ini level tertinggi dari bersih dan terisolasi: bukan cuma ruang kerja yang bersih, tapi ruang kerja yang **deklaratif dan reproducible**.

---

## Docker di WSL2: Tanpa Docker Desktop

Docker Desktop untuk Windows itu aplikasi yang berat, butuh lisensi untuk penggunaan komersial (sejak 2022), dan nambah overhead yang nggak perlu. Ada cara yang lebih bersih:

```bash
# Install Docker Engine langsung di WSL2 (tanpa Docker Desktop)
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list
sudo apt install docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Tambahkan user ke group docker
sudo usermod -aG docker $USER
```

Hasilnya: Docker Engine jalan langsung di dalam WSL2, tanpa Docker Desktop, tanpa biaya lisensi, tanpa overhead GUI. Dan krn WSL2 sudah punya Linux kernel sungguhan, performa Docker-nya hampir sama dgn Linux native.

```mermaid
graph TD
    subgraph "❌ Docker Desktop (Berat)"
        A[Windows Host] --> B[Docker Desktop GUI]
        B --> C[Hyper-V VM]
        C --> D[Docker Engine]
    end
    subgraph "✅ Docker di WSL2 (Clean)"
        E[Windows Host] --> F[WSL2 - Debian]
        F --> G[Docker Engine langsung]
        G --> H[Containers]
    end
    style B fill:#ff6b6b,color:#fff
    style G fill:#51cf66,color:#fff
```

---

## Laragon: Pengecualian yang Masuk Akal

Ada satu pengecualian untuk aturan "jangan install tool development di Windows host": **Laragon**.

Alasannya cukup jelas.

XAMPP itu produk jamannya. Ia lahir waktu developer PHP butuh cara cepat buat setup Apache + MySQL + PHP di Windows. Tapi XAMPP bawa banyak masalah:

- Versi PHP terkunci, susah diganti
- Ekstensi PHP? Edit `php.ini` manual
- Mau init project Laravel? Copy-paste manual
- Banyak versi PHP sekaligus? Susah diatur

Laragon mengubah semua itu:

```
Laragon Features:
├── PHP versioning    → klik, pilih versi, selesai
├── Node.js           → terintegrasi, tidak polusi PATH Windows
├── MySQL / MariaDB   → isolated, tidak konflik dengan instalasi lain
├── Pretty URLs       → myproject.test otomatis, tanpa edit hosts file
├── Quick App         → init Laravel, WordPress, Symfony dalam 1 klik
└── Extensions        → enable/disable ekstensi PHP via GUI
```

Laragon itu **toolkit yang punya opini dengan cara yang benar** — ia tahu developer PHP di Windows butuh sesuatu yang langsung jalan tanpa mengorbankan fleksibilitas. Yang paling penting: ia terisolasi. Uninstall Laragon, semuanya bersih.

### Laragon vs Herd vs Docker untuk PHP

Ada beberapa alternatif modern yang layak dibandingin:

```
Laragon (Windows)
├── ✅ Gratis
├── ✅ GUI yang intuitif
├── ✅ Pretty URLs otomatis (*.test)
├── ✅ Multiple PHP version
├── ✅ Tidak butuh WSL
└── ⚠️  Windows-only

Laravel Herd (Windows/Mac)
├── ✅ Dari tim Laravel sendiri
├── ✅ Sangat cepat (native binary)
├── ✅ Terintegrasi dengan Laravel ecosystem
├── 💰 Versi Pro berbayar
└── ⚠️  Lebih opinionated (Laravel-centric)

PHP di WSL2 + Docker
├── ✅ Paling flexible
├── ✅ Production-identical
├── ✅ Bisa pakai docker-compose
└── ⚠️  Setup lebih kompleks
```

Untuk **quick prototyping dan kerjaan klien PHP**, Laragon masih praktis. Untuk **proyek serius yang butuh kesamaan dengan server produksi**, Docker di WSL2 pilihan yang lebih tepat.

---

## Ekosistem Bahasa: Beda Bahasa, Beda Cara Isolasi

Ini yang sering dilewatkan developer: **tiap ekosistem bahasa punya cara isolasi sendiri**, dan salah pilih di sini sering jadi akar masalah "di laptop saya jalan".

### Python: Poetry, Bukan pip Biasa

`pip install` global itu berisiko. Tanpa venv yang memadai, semua proyek Python kita berbagi ruang kerja yang sama — dan satu upgrade library bisa bikin proyek lain error.

```bash
# ❌ Cara lama yang berbahaya
pip install django
pip install flask
# Sekarang django dan flask berbagi environment yang sama

# ✅ Poetry: deterministic builds
poetry new my-project
cd my-project
poetry add django
# Setiap proyek punya .venv sendiri, terisolasi sempurna
```

**Keunggulan Poetry**: `poetry.lock` menjamin apa yang jalan di mesin kita bakal **identik** di mesin orang lain, sampai ke hash file-nya. Ini bukan sekadar nyaman — ini soal hasil build yang konsisten.

### Node.js: fnm + pnpm, Bukan nvm + npm

`nvm` ditulis dalam bash script. Tiap kali terminal dibuka, ia menjalankan script yang nambah ~1 detik ke waktu startup shell. Kecil? Mungkin. Tapi kalikan dengan ratusan kali sehari.

**fnm** (Fast Node Manager) ditulis dengan Rust. Startup-nya instan.

```bash
# Install fnm
curl -fsSL https://fnm.vercel.app/install | bash

# Ganti versi Node dalam milliseconds
fnm use 20
fnm use 18
fnm use lts/iron
```

Dan untuk package manager: **pnpm** pakai content-addressable store. Versi library yang sama cuma disimpan **satu kali** di disk, dihubungkan lewat hard link ke tiap proyek. Kalau kita punya 10 proyek yang semua pakai React 18, pnpm cuma nyimpan React 18 sekali — bukan 10 kali spt npm.

```bash
# pnpm: hemat disk, strict hoisting mencegah phantom dependencies
pnpm install
pnpm add react
```

"Phantom dependencies" itu bug yang seringnya baru muncul di produksi: library yang nggak ada di `package.json` tapi bisa di-import krn npm/yarn naruhnya di `node_modules` root. pnpm mencegah ini dengan strict hoisting.

### Java: SDKMan untuk Versioning

```bash
# Install SDKMan di WSL2
curl -s "https://get.sdkman.io" | bash

# Install dan switch Java version dengan mudah
sdk install java 21-tem
sdk install java 8.0.392-amzn
sdk use java 21-tem

# Juga bisa manage Gradle, Maven, Kotlin, Scala
sdk install gradle 8.5
```

### PHP: Container Dulu, Laragon sebagai Pengecualian

Prinsip untuk PHP modern adalah **utamakan container**. Pasang ekstensi PHP langsung di host, atau pakai XAMPP, itu berat dan susah direplikasi.

```yaml
# docker-compose.yml untuk PHP project modern
services:
  app:
    image: php:8.3-fpm
    volumes:
      - .:/var/www/html
    environment:
      - APP_ENV=local

  nginx:
    image: nginx:alpine
    ports:
      - "8080:80"

  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: secret
```

Tapi untuk **shared hosting lama** atau prototyping cepat? Laragon tetap valid — asal ia terisolasi dan nggak mengotori PATH Windows.

### Rust & Systems: Nix Shell

```nix
# shell.nix untuk Rust project
{ pkgs ? import <nixpkgs> {} }:
pkgs.mkShell {
  buildInputs = with pkgs; [
    rustc
    cargo
    openssl
    pkg-config
    # Semua system library yang dibutuhkan
  ];
}
```

```bash
nix-shell  # Masuk ke environment dengan semua dependency
cargo build  # Build dengan library yang tepat
exit  # Keluar, sistem bersih kembali
```

Ini menyelesaikan masalah klasik Rust: `cargo build` gagal krn `libssl-dev` nggak ada, atau versinya beda. Dengan Nix, kondisi ruang kerja didefinisikan secara deklaratif dan bisa diulang persis sama.

---

## Pakai CLI Bukan Buat Keren

Ada alasan yang lebih praktis kenapa developer serius memilih CLI dibanding GUI — dan ini bukan soal kelihatan keren.

**GUI menyembunyikan apa yang terjadi.** Satu klik tombol "Install" di installer Windows bisa menjalankan puluhan hal sekaligus: menulis registry, bikin scheduled tasks, pasang service, dan ubah PATH — semua tanpa kita tahu. Kita nggak melihat apa yang sebenarnya berubah di balik layar.

**CLI memberi kejelasan.** Tiap perintah yang kita ketik itu eksplisit. Di sana kita lihat argumen yang dikirim, izin yang ditolak, dan exit code yang jujur.

```bash
# GUI: klik tombol, tidak tahu apa yang terjadi
# CLI: kamu tahu persis apa yang dieksekusi
curl -fsSL https://get.docker.com | sh
# Kamu bisa baca script-nya sebelum menjalankan
```

Soal keamanan juga sama: aplikasi GUI bisa menjalankan script di latar belakang tanpa kita tahu. Di terminal, kita operatornya — tiap proses yang jalan itu krn kita yang minta.

**Intinya**: software bukanlah apa yang terlihat (GUI), melainkan apa yang tertulis di dalamnya. Kalau cuma nyaman dengan GUI, kita tahu tombolnya, tapi belum tentu tahu apa yang terjadi setelah tombol itu ditekan.

---

## Git Hygiene: Identitas di Era AI

Di tengah banjir kode dari AI, **integritas commit** jadi makin penting.

### GPG Signing: Bukti Tanggung Jawab Pribadi

```bash
# Setup GPG signing untuk semua commit
git config --global user.signingkey YOUR_GPG_KEY_ID
git config --global commit.gpgsign true
git config --global tag.gpgsign true

# Setiap commit sekarang punya tanda tangan digital
git log --show-signature
# commit abc123...
# gpg: Good signature from "Sandikodev <dev@sandikodev.com>"
```

Centang "Verified" di GitHub bukan sekadar stempel cantik. Ini **bukti kriptografis kalau commit itu benar-benar dari saya** — bukan dari orang yang memalsukan nama/email, bukan dari bot, bukan dari AI yang jalan atas nama orang lain.

Waktu AI bisa bikin kode dan kirim commit atas nama siapa pun, GPG signing jadi cara saya bilang: _"Ini saya. Saya bertanggung jawab atas baris ini."_

### Atomic Commits: Satu Perubahan, Satu Maksud

```bash
# ❌ Commit yang tidak berguna
git commit -m "fix stuff"
git commit -m "update"
git commit -m "changes"

# ✅ Atomic commits yang bermakna
git commit -m "feat(auth): add JWT refresh token rotation"
git commit -m "fix(api): handle null response from payment gateway"
git commit -m "refactor(db): extract connection pool to separate module"
```

Atomic commits bukan soal estetika. Ini soal kemampuan buat **rollback dengan presisi** — nggak perlu mengulang seluruh pekerjaan hari itu, cukup tarik satu perubahan yang bermasalah.

---

## Ekosistem Windows untuk Developer Windows

Ini yang sering dilupakan: Windows adalah platform yang _valid_ untuk bikin sesuatu yang memang ditujukan buat ekosistem Windows itu sendiri.

### .NET / C# / VB

Untuk ini, saya pakai **Visual Studio** (bukan VS Code) krn tooling yang dibuat khusus untuk ekosistemnya sendiri punya integrasi yang lebih lengkap:

- IntelliSense yang benar-benar paham .NET internals
- Debugger yang terintegrasi sempurna dengan runtime
- NuGet package manager yang mulus
- Designer untuk WinForms / WPF / MAUI

**Ikuti konvensi yang Visual Studio arahkan.** Jangan melawan arus di sini. Kalau Visual Studio menyarankan struktur project tertentu, ada alasan arsitektural di baliknya.

### Scoop, winget, dan Chocolatey: Package Manager di Windows

Windows dulu nggak punya package manager yang layak. Sekarang ada beberapa pilihan:

```powershell
# winget — built-in, untuk aplikasi umum
winget install wez.wezterm.nightly
winget install Git.Git
winget install Microsoft.VisualStudioCode

# Scoop — untuk developer tools, install ke user directory (tidak polusi system)
scoop install ripgrep
scoop install fzf
scoop install neovim

# Chocolatey — lebih mature, lebih banyak package
choco install everything
choco install sysinternals
```

Aturan saya: **winget untuk aplikasi GUI umum, Scoop untuk CLI tools developer** krn Scoop install ke `~/scoop/` tanpa butuh admin dan nggak menulis ke registry.

```mermaid
graph TD
    A[Butuh install sesuatu di Windows] --> B{Jenis apa?}
    B -->|Aplikasi GUI umum| C[winget]
    B -->|CLI tools developer| D[Scoop]
    B -->|Tools enterprise/legacy| E[Chocolatey]
    B -->|Dev environment isolated| F[WSL2 apt/nix]

    C --> G["winget install app\nBuilt-in, no setup"]
    D --> H["scoop install tool\nUser-level, no admin\nNo registry pollution"]
    E --> I["choco install pkg\nAdmin required\nMature ecosystem"]
    F --> J["apt install / nix-env\nFully isolated\nLinux ecosystem"]

    style D fill:#51cf66,color:#000
    style F fill:#e95420,color:#fff
```

### Winget: Lebih Berguna dari yang Kita Kira

```powershell
# Export semua aplikasi yang terinstall
winget export -o apps.json

# Import di mesin baru — install semua sekaligus
winget import -i apps.json

# Update semua aplikasi sekaligus
winget upgrade --all

# Search package
winget search "terminal"
```

`winget export` + `winget import` itu cara paling rapi untuk **replikasi setup Windows** di mesin baru. Simpan `apps.json` di Git, dan setup Windows baru bisa selesai dalam satu perintah.

### Kapan Windows Host Jadi Pilihan yang Lebih Masuk Akal

Meskipun WSL2 sangat fleksibel, ada kalanya **Windows Host langsung** jadi pilihan yang lebih tepat:

- **Pengembangan .NET / VB**: Dukungan bawaan terbaik tetap di OS asalnya
- **Inisiasi Java desktop (NetBeans/IntelliJ)**: Untuk proyek desktop GUI berat, performa rendering Windows lebih andal daripada X11 forwarding
- **Instalasi "Global Driver"**: Git, Docker Desktop (jika diperlukan), VS Code, WezTerm — cuma tool yang sifatnya global driver yang diizinkan di Windows host

---

## ASP.NET Core di Linux

Ini yang menarik — dan mungkin mengejutkan buat developer .NET tradisional.

Untuk **server-side ASP.NET Core**, saya lebih memilih deploy dan develop di Linux. Kenapa?

1. **.NET Core sudah cross-platform** sejak 2016. Nggak ada alasan teknis untuk terikat Windows di server.
2. **Linux server lebih murah** — nggak ada biaya lisensi Windows Server.
3. **Utamakan container** — Docker image .NET di Linux jauh lebih kecil dari Windows container.
4. **Ekosistem DevOps** — Kubernetes, Nginx, systemd — semua lebih natural di Linux.

```bash
# ASP.NET Core di Ubuntu — ini perfectly valid
dotnet new webapi -n MyApi
cd MyApi
dotnet run
# Now listening on: http://localhost:5000
```

Kita bisa develop ASP.NET di Visual Studio Windows, lalu deploy ke Linux server. Keduanya bisa dipakai sesuai kebutuhannya masing-masing.

### Ukuran Container .NET: Windows vs Linux

Ini angka yang berbicara sendiri:

```
Docker image size (ASP.NET Core 8):
├── mcr.microsoft.com/dotnet/aspnet:8.0-windowsservercore  → ~5.5 GB 😱
├── mcr.microsoft.com/dotnet/aspnet:8.0-nanoserver         → ~350 MB
└── mcr.microsoft.com/dotnet/aspnet:8.0                    → ~220 MB ✅
    (Linux-based, Alpine variant)
```

Untuk produksi di cloud, beda ukuran ini langsung kena ke biaya storage, transfer, dan waktu startup.

### Minimal API: .NET Modern yang Lebih "Linux-Friendly"

.NET 6+ memperkenalkan **Minimal API** yang jauh lebih ringan dari MVC tradisional:

```csharp
// Program.cs — tidak ada Controller, tidak ada Startup class
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/", () => "Hello from Linux!");
app.MapGet("/health", () => Results.Ok(new { status = "healthy" }));

app.Run();
```

Ini .NET yang terasa spt Express.js atau Fastify — minimal, cepat, dan cocok banget untuk microservices di Linux container.

Untuk **Blazor** (frontend)? Ikuti konvensi Visual Studio. Blazor itu UI framework yang sangat terikat dengan tooling Microsoft, dan melawan itu cuma bakal menyusahkan diri sendiri.

---

## Java: NetBeans vs IntelliJ, dan Kenapa Server Tetap Linux

**IntelliJ IDEA** memang sangat lengkap untuk Java, tapi edisi Ultimate-nya berbayar. Untuk banyak kasus, **NetBeans** adalah alternatif gratis yang layak.

Untuk desktop app Java (JavaFX, Swing):

```
NetBeans Advantages:
├── GUI Designer yang mature
├── Maven/Gradle integration yang solid
├── Gratis dan open source (Apache)
├── Ringan dibanding IntelliJ
└── Perfect untuk JavaFX development
```

Tapi untuk **Java server-side** (Spring Boot, Quarkus, Micronaut)?

```mermaid
flowchart LR
    A[Develop di Windows/Mac\nNetBeans atau IntelliJ] --> B[Build JAR/Docker Image]
    B --> C[Deploy ke Linux Server]
    C --> D[Ubuntu / Debian\nJVM + systemd]

    style C fill:#e95420,color:#fff
    style D fill:#e95420,color:#fff
```

Linux tetap nomor satu untuk server Java. Alasannya sama dengan ASP.NET: lebih murah, lebih bersih, lebih ramah container, dan ekosistem DevOps yang lebih matang.

### GraalVM Native Image: Java yang Nggak Lagi "Berat"

Salah satu kritik terbesar Java untuk server adalah waktu startup dan pemakaian memori. **GraalVM Native Image** mengubah itu:

```bash
# Compile Spring Boot app ke native binary
./mvnw -Pnative native:compile

# Hasilnya: binary yang startup dalam milliseconds
./target/myapp
# Started MyApplication in 0.065 seconds (process running for 0.08)
# Bukan 3-5 detik seperti JVM biasa
```

Dengan GraalVM, Java server-side di Linux container jadi sangat kompetitif dengan Go atau Rust soal startup time dan memory usage. Framework spt **Quarkus** dan **Micronaut** memang didesain dari awal untuk kompilasi native GraalVM.

### Eclipse IDE: Alternatif yang Sering Dilupakan

Selain NetBeans dan IntelliJ, **Eclipse** masih relevan untuk:

- Enterprise Java (Jakarta EE / Java EE)
- Ekosistem plugin yang sangat matang
- Gratis dan open source
- Sangat bisa dikustomisasi

Untuk Android development? **Android Studio** (berbasis IntelliJ) satu-satunya pilihan yang masuk akal — nggak ada kompromi di sini.

---

## Mobile Development: Satu Lagi Alasan Windows Tetap Relevan

Ini yang sering kelupaan di debat "Windows vs Linux untuk developer":

**React Native / Flutter di Windows** jalan dengan baik untuk Android development. Tapi untuk **iOS development**, kita tetap butuh Mac. Nggak ada jalan lain — Xcode cuma ada di macOS, dan App Store submission butuh macOS.

Tapi untuk **Android-only atau cross-platform yang nggak butuh iOS build lokal**:

```powershell
# Flutter di Windows
winget install Google.Flutter
flutter doctor
# [✓] Windows Version (Installed version of Windows is version 10 or higher)
# [✓] Android toolchain
# [✓] Visual Studio - develop Windows apps
```

WSL2 juga bisa dipakai untuk Flutter/React Native development dengan Android emulator yang jalan di Windows host — kombinasi yang lumayan enak.

---

## Windows Sandbox dan Hyper-V: Isolasi Level Berikutnya

Untuk ngetes aplikasi yang nggak kita percaya sepenuhnya, Windows punya **Windows Sandbox** — VM sekali pakai:

```powershell
# Enable Windows Sandbox (Windows 10/11 Pro)
Enable-WindowsOptionalFeature -FeatureName "Containers-DisposableClientVM" -Online

# Buka Windows Sandbox
WindowsSandbox
```

Tiap kali dibuka, Windows Sandbox itu Windows yang segar dan bersih. Tutup, semua hilang. Nggak ada sisa di host.

Untuk ruang kerja development yang lebih permanen, **Hyper-V** (yang juga mentenagai WSL2) bisa dipakai buat VM Windows atau Linux yang terpisah penuh dari host.

---

## Memahami Struktur Registry Windows

Daripada cuma menghindari registry, lebih baik kita pahami strukturnya:

```
Registry Hive Structure:
├── HKEY_LOCAL_MACHINE (HKLM)  → System-wide settings, butuh admin
│   ├── SOFTWARE               → Installed applications
│   ├── SYSTEM                 → Hardware & driver config
│   └── SECURITY               → Security policies
├── HKEY_CURRENT_USER (HKCU)   → Per-user settings, tidak butuh admin
│   ├── SOFTWARE               → User-specific app settings
│   └── Environment            → User PATH variables
├── HKEY_CLASSES_ROOT (HKCR)   → File associations
└── HKEY_USERS (HKU)           → All user profiles
```

**Aturan praktis:**

- Scoop install ke `HKCU` → nggak butuh admin, gampang dibersihkan
- Chocolatey install ke `HKLM` → butuh admin, lebih "dalam" ke sistem
- winget bervariasi tergantung package-nya

Tool buat menjaga registry tetap bersih:

- **Autoruns** (Sysinternals) — lihat semua yang autostart
- **Process Monitor** (Sysinternals) — lihat apa yang ditulis ke registry secara real-time
- **Bulk Crap Uninstaller (BCUninstaller)** — uninstall yang benar-benar bersih

---

## AI di Era Ini: Alat Bantu, Bukan Pengganti

Satu hal yang nggak bisa dipisahkan dari obrolan soal setup developer modern adalah posisi AI di alur kerja.

Saya nggak melihat AI sebagai ancaman atau pengganti. Saya melihatnya sebagai **alat bantu yang memperkuat kemampuan manusia** — bukan menggantikannya.

```mermaid
flowchart LR
    subgraph "Manusia (Arsitek)"
        A[Visi & Arah]
        B[Konsekuensi Bisnis]
        C[Etika & Keputusan]
    end
    subgraph "AI (Navigator)"
        D[Generate Draf Kode]
        E[Cari Bug & Alternatif]
        F[Eksekusi Repetitif]
    end
    A --> D
    B --> E
    C --> F
    D --> G[Output]
    E --> G
    F --> G
    G -->|Review & Validasi| A
```

**Manusia = Arsitek & Nahkoda**: Menentukan arah, struktur, dan konsekuensi jangka panjang.
**AI = Mesin & Navigator**: Bikin draf, cari bug, kasih alternatif.

Masalahnya muncul kalau developer langsung pakai output AI tanpa review dan tanpa paham cara kerjanya. Tiap baris kode yang dibuat AI tetap harus di-review seolah-olah kita lagi me-review kerjaan junior developer.

Justru di sinilah **fundamental yang kuat** jadi makin penting, bukan makin nggak relevan. Kita nggak bisa me-review kode yang kita sendiri nggak paham. Kita nggak bisa mendeteksi halusinasi AI soal API yang nggak ada kalau kita nggak tahu API itu seharusnya kayak gimana.

> "Developer yang paham fundamental ditambah kecanggihan AI akan memiliki ambang produktivitas yang mustahil dicapai di masa lalu."

---

## Setup Akhir: Gambaran Besar

Begini kira-kira bentuk setup saya:

```
Windows Host (Keep It Clean)
├── WezTerm (nightly) ──────────────────── SSH ke Linux server
│   └── imgcat, GPU rendering, Lua config
├── winget apps (apps.json di Git)
│   ├── WezTerm, VS Code, Git, browsers
│   └── Hanya aplikasi GUI umum
├── Scoop (user-level, no registry chaos)
│   └── CLI tools: ripgrep, fzf, dll
├── Visual Studio
│   └── .NET / C# / Blazor development
├── Laragon (isolated PHP environment)
│   └── PHP projects, WordPress, Laravel
├── Windows Sandbox
│   └── Testing aplikasi tidak dikenal
└── WSL2 - Debian (systemd enabled)
    ├── Node.js (via nvm)
    ├── Python (via pyenv)
    ├── Docker Engine (tanpa Docker Desktop)
    ├── Nix (optional, untuk reproducibility)
    └── Semua web development toolchain

Linux Server (via SSH / WezTerm)
├── Production-like environment
├── Debian / Ubuntu
├── Docker + Traefik
└── Semua server-side development
```

```mermaid
graph TD
    subgraph "Windows Host - Clean"
        WT[WezTerm Nightly]
        VS[Visual Studio]
        LG[Laragon]
        WG[winget / Scoop]
    end

    subgraph "WSL2 - Debian"
        NVM[Node via nvm]
        PY[Python via pyenv]
        DK[Docker Engine]
        NIX[Nix optional]
        GIT[Git + SSH]
    end

    subgraph "Remote Linux Server"
        SSH[SSH Target]
        PROD[Production Environment]
    end

    WT -->|SSH| SSH
    WT -->|WSL integration| NVM
    VS -->|Windows ecosystem| VS
    LG -->|PHP isolated| LG
    WG -->|GUI apps only| WG
    NVM --> DK
    DK --> PROD

    style SSH fill:#e95420,color:#fff
    style PROD fill:#e95420,color:#fff
    style DK fill:#0db7ed,color:#fff
```

---

## Kesimpulan: Bukan Soal Windows vs Linux

Debat "Windows vs Linux untuk developer" itu pertanyaan yang keliru.

Pertanyaan yang lebih relevan: **"Apa yang lagi kamu bangun, dan setup mana yang paling bersih buat ngerjainnya?"**

| Kebutuhan                          | Solusi                          |
| ---------------------------------- | ------------------------------- |
| Ekosistem Windows (.NET, WinForms) | Windows + Visual Studio         |
| Web / backend development          | WSL2 atau SSH ke Linux          |
| PHP development cepat              | Laragon                         |
| Server-side .NET atau Java         | Deploy ke Linux                 |
| Setup yang reproducible            | Nix di WSL2                     |
| Terminal sophisticated             | WezTerm nightly                 |
| CLI tools tanpa registry chaos     | Scoop                           |
| Isolasi testing                    | Windows Sandbox                 |
| Mobile (Android)                   | Flutter/RN di Windows           |
| Mobile (iOS)                       | Butuh Mac, tidak ada jalan lain |

Windows tetap bisa dipakai sebagai host yang rapi selama kita nggak memaksanya menjalankan hal-hal yang bukan tempatnya. Registry yang penuh, PATH yang berantakan, atau Node.js versi 14 dan 18 yang saling tabrakan muncul krn kita menginstall semuanya langsung di host.

Makin kita paham keterbatasan Windows, makin gampang juga memanfaatkan kelebihannya. Adanya WSL2 menunjukkan Microsoft sendiri menyediakan Linux langsung _di dalam_ Windows untuk kebutuhan development.

Keep it clean. Keep it simple. Dan kalau butuh Linux — WSL2 ada di sana, satu perintah jauhnya.

**Langkah Selanjutnya:**

- Setup WSL2: `wsl --install -d Debian` di PowerShell (admin)
- Export apps list: `winget export -o apps.json` lalu simpan di Git
- Install Laragon: [laragon.org](https://laragon.org)
- Install WezTerm nightly: `winget install wez.wezterm.nightly`
- Explore Nix: [nixos.org/download](https://nixos.org/download) untuk setup yang reproducible
- Baca [WezTerm: Terminal Paling Sophisticated yang Dibangun dengan Rust](/blog/wezterm-sophisticated-terminal-rust-ssh) untuk setup alur kerja SSH yang memadai
- Explore [ShowMyGear](https://github.com/sandikodev/showmygear) — dokumentasi lengkap filosofi, tools, dan cara berpikir di balik semua ini
