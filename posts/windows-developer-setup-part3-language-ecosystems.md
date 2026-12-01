---
title: "Windows untuk Developer, Bagian 3: Ekosistem Bahasa dan Strategi Isolasinya"
description: "Hampir semua kasus 'works on my machine' itu akarnya satu: salah pilih cara isolasi. Ini pendekatan saya buat Python, Node, Java, PHP, sampai Rust supaya nggak saling tabrakan."
date: 2026-04-05T18:32:00+07:00
author: "Sandikodev"
categories: ["DevOps"]
tags:
  [
    "python",
    "nodejs",
    "java",
    "php",
    "rust",
    "poetry",
    "pnpm",
    "fnm",
    "docker",
    "nix",
    "developer-workflow",
    "dependency-management",
  ]
image: "/images/blog/windows-developer-setup-part3-language-ecosystems.webp"
ai_features:
  mermaid_diagrams: false
  code_snippets: true
  technical_depth: "intermediate"
content_type: "technical"
auto_toc: true
reading_time: true
draft: false
---

_Ini adalah Bagian 3 dari seri [Windows untuk Developer](/blog/windows-developer-setup-series-gateway). Belum baca artikel pembukanya juga nggak apa-apa — tulisan ini bisa dibaca sendiri._

---

## Akar dari "Works on My Machine"

Hampir setiap kasus "works on my machine" yang pernah saya temui (jujur, sering banget kejadian pas lagi mepet) akarnya cuma satu: **salah pilih strategi isolasi untuk ekosistem bahasa yang dipakai**.

Bukan krn developernya nggak bisa ngoding. Masalahnya, tiap bahasa punya cara isolasi sendiri-sendiri. Kalau kita pakai cara yang salah — atau malah nggak diisolasi sama sekali — dampaknya nggak langsung kelihatan hari itu juga. Ia numpuk pelan-pelan di balik layar, lalu baru muncul berbulan-bulan kemudian. Biasanya di waktu yang paling nggak enak: menjelang deadline, atau pas ada developer baru onboarding dengan laptop yang kondisinya beda.

```mermaid
flowchart TD
    A[Masalah: Works on My Machine] --> B{Akar masalah?}
    B --> C[Python: pip global tanpa venv]
    B --> D[Node: nvm yang lambat + npm hoisting]
    B --> E[Java: JAVA_HOME yang salah]
    B --> F[PHP: ekstensi di host, bukan container]
    B --> G[Rust: system library yang berbeda versi]

    C --> H[Solusi: Poetry]
    D --> I[Solusi: fnm + pnpm]
    E --> J[Solusi: SDKMan]
    F --> K[Solusi: Docker Compose]
    G --> L[Solusi: Nix Shell]
```

Mari kita bahas satu per satu.

---

## Python: Poetry, Bukan pip Biasa

`pip install` langsung secara global awalnya memang praktis, tapi efeknya baru kerasa nanti.

Tanpa virtual env yang memadai, semua proyek Python kita bakal berbagi satu ruang kerja yang sama. Django 3.2 dan Django 4.2 jelas nggak bisa dipasang bareng di situ. Begitu kita upgrade satu library buat proyek A, proyek B yang masih butuh versi lama bisa langsung rusak. Masalahnya, error-nya nggak selalu jelas di awal, kadang munculnya belakangan pas fitur tertentu baru dipanggil.

```bash
# ❌ Cara yang akan menyusahkan kita nanti
pip install django
pip install flask
pip install requests
# Semua berbagi environment yang sama
# Satu upgrade = potensi kerusakan di semua proyek
```

buat ngatasin ini, saya lebih suka pakai **Poetry**:

```bash
# Install Poetry
curl -sSL https://install.python-poetry.org | python3 -

# Buat project baru
poetry new my-project
cd my-project

# Tambah dependency
poetry add django
poetry add --group dev pytest black

# Jalankan dalam environment yang terisolasi
poetry run python manage.py runserver

# Atau masuk ke shell environment-nya
poetry shell
```

tapi yang sebenarnya bikin Poetry kepake banget bukan cuma auto-venv-nya, melainkan `poetry.lock`. File ini bukan sekadar daftar dependency — isinya **snapshot kriptografis** dari seluruh dependency tree, sampai ke hash file tiap package-nya. Artinya begini:

```bash
# Di mesin kamu
poetry install
# Menginstall persis versi yang sama dengan yang ada di poetry.lock

# Di mesin rekan kerja kamu, seminggu kemudian
poetry install
# Menginstall persis versi yang sama
# Tidak ada "oh di mesin saya versinya beda"
```

Ini bukan cuma soal enak atau praktis. Ini soal **deterministic builds** — kita punya jaminan kalau apa yang jalan di laptop saya bakal identik di mesin rekan kerja, di CI/CD, sampai ke server production (meskipun kadang resolver-nya memang kerasa lebih lambat dibanding `uv`, tergantung tradeoff yang mau diambil).

---

## Node.js: fnm + pnpm, Bukan nvm + npm

`nvm` itu tool yang bagus, cuma ada satu hal yang lama-lama bikin geregetan: ia ditulis pakai bash script. Tiap kali terminal dibuka, `nvm` ikut menjalankan script yang nambah sekitar 0.5–1 detik ke waktu startup shell.

Kedengarannya kecil? Mungkin. Tapi kalau dalam sehari kita buka tutup tab terminal ratusan kali, jeda segitu kerasa juga ganggunya.

makanya saya pindah ke **fnm** (Fast Node Manager). Karena ditulis pakai Rust, startup-nya instan — nggak ada jeda yang kerasa pas buka shell.

```bash
# Install fnm
curl -fsSL https://fnm.vercel.app/install | bash

# Tambahkan ke shell config (~/.zshrc atau ~/.bashrc)
eval "$(fnm env --use-on-cd)"

# Ganti versi Node dalam milliseconds
fnm install 20
fnm install 18
fnm use 20

# .nvmrc juga didukung — fnm otomatis switch versi saat masuk direktori
echo "20" > .nvmrc
cd my-project  # fnm otomatis switch ke Node 20
```

Terus buat package manager, **pnpm** jauh lebih masuk akal dibanding npm atau yarn. Alasannya simpel dan konkret (apalagi kalau SSD laptop mulai sesak awsowkskwk):

```bash
# npm: setiap proyek punya node_modules sendiri
# 10 proyek dengan React 18 = React 18 tersimpan 10 kali di disk

# pnpm: content-addressable store
# 10 proyek dengan React 18 = React 18 tersimpan 1 kali
# Setiap proyek dihubungkan via hard link

pnpm install  # Jauh lebih cepat dari npm install
pnpm add react
pnpm add -D typescript
```

tapi ada satu hal dari pnpm yang sebenarnya lebih penting daripada sekadar hemat disk: **strict hoisting**. npm dan yarn naruh semua dependency di root `node_modules`. Efeknya, kode kita bisa saja meng-import library yang padahal nggak tertulis di `package.json` kita sendiri — cuma kebetulan numpang ada krn dipakai oleh dependency lain.

Ini yang sering disebut **phantom dependencies**. Bug model begini masalahnya biasanya baru muncul di production waktu ada update minor di dependency lain, terus library yang diam-diam kita "pinjam" tadi tiba-tiba hilang. pnpm nutup celah ini lewat strict hoisting: kalau nggak ditulis di `package.json` sendiri, ya nggak bisa di-import.

---

## Java: SDKMan untuk Versioning

Java punya masalah versioning yang cukup khas: ekosistemnya luas, dan beda proyek sering kali minta versi Java yang beda juga. Proyek legacy mungkin masih bertahan di Java 8. Spring Boot yang baru maunya Java 21. Android lagi-lagi minta versi tertentu. Kalau ngatur `JAVA_HOME` manual di Windows atau Linux, gampang banget ketukar.

**SDKMan** ngeberesin ini dengan cara yang mirip `nvm` di Node:

```bash
# Install SDKMan di WSL2
curl -s "https://get.sdkman.io" | bash
source ~/.sdkman/bin/sdkman-init.sh

# Install berbagai versi Java
sdk install java 21.0.2-tem    # Temurin 21 (LTS)
sdk install java 17.0.9-tem    # Temurin 17 (LTS)
sdk install java 8.0.392-amzn  # Amazon Corretto 8 (untuk legacy)

# Switch versi
sdk use java 21.0.2-tem

# Set default
sdk default java 21.0.2-tem

# SDKMan juga manage Gradle, Maven, Kotlin, Scala
sdk install gradle 8.5
sdk install maven 3.9.6
sdk install kotlin 1.9.22
```

soal IDE, nanti saya bahas lebih rinci di Bagian 4 — tapi singkatnya: buat aplikasi desktop Java (JavaFX, Swing), **NetBeans** itu alternatif gratis yang beneran layak dibanding IntelliJ IDEA Ultimate yang berbayar. Kalau buat server-side (spt Spring Boot atau Quarkus), pakai IDE apa saja bebas, yang penting ruang kerja eksekusinya ada di Linux.

---

## PHP: Container-First, Laragon sebagai Pengecualian

Untuk PHP modern, prinsip yang saya pegang itu **container-first**. Pasang ekstensi PHP langsung di host, atau pakai XAMPP, itu pola lama yang ujung-ujungnya bawa masalah lama juga.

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
    volumes:
      - .:/var/www/html
      - ./nginx.conf:/etc/nginx/conf.d/default.conf

  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: secret
      MYSQL_DATABASE: myapp

  redis:
    image: redis:alpine
```

```bash
docker compose up -d
# Semua service berjalan, terisolasi, tidak mengotori host
```

tapi (lagi-lagi, tergantung konteks) ada satu pengecualian yang masih masuk akal buat saya di Windows: **Laragon**.

XAMPP itu produk zamannya — dulu ia lahir waktu developer PHP butuh cara cepat buat nyalain Apache + MySQL + PHP di Windows, dan di era itu memang sangat membantu. Cuma sekarang kekurangannya kerasa banget: versi PHP terkunci, ngatur ekstensi harus edit `php.ini` manual, dan kalau harus gonta-ganti beberapa versi PHP sekaligus itu repot banget.

Laragon ngeberesin hampir semua kerepotan itu:

```
Laragon Features:
├── PHP versioning    → klik, pilih versi, selesai
├── Node.js           → terintegrasi, tidak polusi PATH Windows
├── MySQL / MariaDB   → isolated, tidak konflik dengan instalasi lain
├── Pretty URLs       → myproject.test otomatis, tanpa edit hosts file
├── Quick App         → init Laravel, WordPress, Symfony dalam 1 klik
└── Extensions        → enable/disable ekstensi PHP via GUI
```

Buat **quick prototyping atau kerjaan client PHP** yang butuh cepat jalan, Laragon termasuk yang paling praktis. Tapi kalau untuk **proyek serius yang butuh kesamaan kondisi dengan production**, Docker di WSL2 tetap pilihan yang lebih tepat.

Perbandingan lengkapnya kurleb begini:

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

---

## Rust & Systems: Nix Shell

Rust punya tantangan yang agak beda: ia sering butuh system library di level OS — spt `openssl`, `pkg-config`, `gcc`, atau `libssl-dev` — yang versinya bisa beda-beda antar mesin. Jadi bukan hal aneh kalau `cargo build` lancar di laptop kita, tapi gagal total di mesin orang lain cuma krn versi `openssl`-nya beda.

Di sini **Nix Shell** kepake banget:

```nix
# shell.nix di root project
{ pkgs ? import <nixpkgs> {} }:
pkgs.mkShell {
  buildInputs = with pkgs; [
    rustc
    cargo
    rust-analyzer
    openssl
    pkg-config
    # Semua system library yang dibutuhkan, versi yang tepat
  ];

  # Environment variables yang dibutuhkan
  PKG_CONFIG_PATH = "${pkgs.openssl.dev}/lib/pkgconfig";
}
```

```bash
# Masuk ke environment dengan semua dependency
nix-shell

# Build dengan library yang tepat, versi yang tepat
cargo build

# Keluar dari shell
exit
# Sistem kembali bersih, tidak ada sisa
```

Kalau digabung sama `direnv`, prosesnya bisa otomatis jalan tiap kali kita masuk folder proyek:

```bash
# .envrc di root project
use nix

# Setiap kali masuk direktori, environment otomatis aktif
# Keluar direktori, environment otomatis nonaktif
```

Ini solusi yang paling langsung buat keluhan klasik developer Rust: "di laptop saya `cargo build` aman, tapi di CI gagal terus krn library-nya beda". Pakai Nix, ruang kerja build-nya didefinisikan secara deklaratif dan reproducible — di mesin mana pun yang sudah ada Nix-nya, hasilnya bakal sama. (meskipun ya, kurva belajar Nix di awal memang lumayan bikin mikir.)

---

## Ringkasan Trade-off

Sebelum ditutup, ini rangkuman trade-off dari semua tool yang barusan kita bahas:

| Ekosistem    | Tool           | Pro                                         | Kontra                         |
| ------------ | -------------- | ------------------------------------------- | ------------------------------ |
| Python       | Poetry         | Deterministic, auto venv                    | Resolver lebih lambat dari uv  |
| Node         | fnm + pnpm     | Cepat, hemat disk, strict hoisting          | Dokumentasi fnm kurang lengkap |
| Java         | SDKMan         | Multi-version mudah, manage semua JVM tools | Bash-based, sedikit lambat     |
| PHP          | Docker Compose | Production-identical, flexible              | Setup lebih kompleks           |
| PHP (quick)  | Laragon        | Cepat, GUI intuitif                         | Windows-only                   |
| Rust/Systems | Nix Shell      | Reproducible, bersih                        | Kurva belajar Nix cukup curam  |

Nggak ada satu tool yang sempurna buat semua kondisi — masing-masing punya konsekuensi yang perlu kita pahami dulu sebelum dipakai. Yang penting bukan ikut-ikutan pilih tool yang lagi ramai dibahas di Twitter, tapi **memilih dengan sadar**: paham kenapa kita pakai itu, tahu risikonya apa, dan konsisten menjaganya.

---

_Lanjut ke [Bagian 4: Windows Native](/blog/windows-developer-setup-part4-windows-native) buat bahas ekosistem .NET, package manager di Windows, registry, sampai posisi AI dalam workflow kerja._

_Atau kembali ke [ringkasan seri](/blog/windows-developer-setup-series-gateway)._
