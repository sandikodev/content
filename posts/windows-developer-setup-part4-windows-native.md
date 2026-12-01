---
title: "Windows untuk Developer, Bagian 4: Windows Native — .NET, Package Manager, Registry, dan AI"
description: "Windows itu tetap valid — buat ekosistem Windows itu sendiri. Soal package manager, registry, kenapa ASP.NET lebih masuk akal di-deploy ke Linux, dan posisi AI yang sering disalahpahami."
date: 2026-04-05T18:33:00+07:00
author: "Sandikodev"
categories: ["DevOps"]
tags:
  [
    "windows",
    "dotnet",
    "csharp",
    "java",
    "winget",
    "scoop",
    "registry",
    "aspnet",
    "graalvm",
    "ai",
    "developer-workflow",
  ]
image: "/images/blog/windows-developer-setup-part4-windows-native.webp"
ai_features:
  mermaid_diagrams: false
  code_snippets: true
  technical_depth: "intermediate"
content_type: "technical"
auto_toc: true
reading_time: true
draft: false
---

_Ini adalah Bagian 4 dari seri [Windows untuk Developer](/blog/windows-developer-setup-series-gateway)._

---

## Windows Itu Valid — untuk Ekosistem Windows

Ini yang sering kelupaan tiap kali orang debat soal "Windows vs Linux untuk developer": **Windows itu tetap pilihan paling masuk akal kalau kita memang lagi bikin sesuatu yang ditujukan untuk Windows**.

Bukan krn Windows lebih unggul dari Linux secara umum. Tapi krn tool yang memang dibuat khusus untuk satu ekosistem biasanya selalu menang soal integrasi, pengalaman debugging, sama kemudahan deployment-nya (terutama buat hal-hal yg nempel ke SysAPI NT).

Kalau kamu lagi bikin aplikasi .NET, WinForms, WPF, atau MAUI — yasudah kerjakan di Windows saja, pakai Visual Studio, ikuti konvensi yang sudah diarahkan Microsoft. Melawan arus di sini (jujur) bukan tanda kreativitas, ujung-ujungnya cuma nambah gesekan yang nggak perlu dan bikin debugging jauh lebih menyakitkan.

---

## Visual Studio: Bukan VS Code

Ini beda yang penting, dan sering bikin orang baru ketukar.

**Visual Studio** (bukan VS Code) itu IDE lengkap buat ekosistem Microsoft. memang berat, makan disk space yang gede, tapi ia ngasih hal-hal yang nggak bakal bisa ditandingi VS Code + extension:

- IntelliSense yang beneran paham isi dalam .NET, bukan sekadar pewarnaan sintaks
- Debugger yang nyambung langsung sama runtime — breakpoint, watch variables, call stack, sampai memory profiler
- NuGet package manager yang jalan mulus tanpa banyak drama
- Designer visual buat WinForms, WPF, dan MAUI
- Hot Reload yang beneran kerja buat .NET

**VS Code** memang editor yang enak buat hampir semua hal — tapi kalau sudah masuk ke development .NET yang serius, Visual Studio masih menang jauh soal integrasi.

aturan simpelnya gini: **ikuti konvensi yang diarahkan Visual Studio**. kalau Visual Studio nyaranin struktur project tertentu, biasanya ada alasan arsitektural di baliknya. nggak usah ngotot bikin struktur aneh-aneh cuma biar kelihatan beda.

---

## Package Manager di Windows: Pilih yang Sesuai

Sekarang Windows sudah punya bbrp package manager, dan masing-masing punya porsinya sendiri:

```powershell
# winget — built-in sejak Windows 10/11, untuk aplikasi GUI umum
winget install wez.wezterm.nightly
winget install Git.Git
winget install Microsoft.VisualStudioCode
winget install Google.Chrome

# Scoop — untuk CLI tools developer, install ke user directory
scoop install ripgrep
scoop install fzf
scoop install neovim
scoop install bat

# Chocolatey — lebih mature, lebih banyak package, butuh admin
choco install everything
choco install sysinternals
choco install 7zip
```

```mermaid
graph TD
    A[Butuh install sesuatu di Windows] --> B{Jenis apa?}
    B -->|Aplikasi GUI umum| C[winget]
    B -->|CLI tools developer| D[Scoop]
    B -->|Tools enterprise/legacy| E[Chocolatey]
    B -->|Dev environment isolated| F[WSL2 apt/nix]

    C --> G["Built-in, no setup\nwinget install app"]
    D --> H["User-level, no admin\nNo registry pollution\nscoop install tool"]
    E --> I["Admin required\nMature ecosystem\nchoco install pkg"]
    F --> J["Fully isolated\nLinux ecosystem"]

    style D fill:#51cf66,color:#000
    style F fill:#e95420,color:#fff
```

pegangan saya sederhana: **winget buat aplikasi GUI umum, Scoop buat CLI tools developer**.

kenapa harus Scoop buat CLI? krn Scoop naruh semuanya di `~/scoop/` pada direktori user — nggak butuh hak admin, nggak nulis ke registry, dan kalau suatu saat mau dihapus bersih, yasudah tinggal hapus foldernya saja. ini pendekatan yang paling dekat dgn prinsip host yang dijaga bersih buat tool bawaan Windows.

### Winget: Lebih Berguna dari Kelihatannya

```powershell
# Export semua aplikasi yang terinstall sebagai JSON
winget export -o apps.json

# Import di mesin baru — install semua sekaligus
winget import -i apps.json

# Update semua aplikasi sekaligus
winget upgrade --all

# Cari package
winget search "terminal"
```

`winget export` + `winget import` itu cara paling rapi buat **mengulang setup Windows** di laptop atau mesin baru. tinggal simpan `apps.json` di repo Git, nanti pas pindah mesin tinggal satu perintah. nggak perlu lagi nebak-nebak "dulu saya install apa aja ya".

---

## Registry: Kenali Dulu Biar Nggak Jadi Masalah

Daripada cuma takut dan menghindar dari registry, mending kita pahami sekalian strukturnya — krn dari situ kita jadi tahu mana cara install yang aman dan mana yang bakal ninggalin jejak.

```
Registry Hive Structure:
├── HKEY_LOCAL_MACHINE (HKLM)  → System-wide, butuh admin
│   ├── SOFTWARE               → Installed applications
│   ├── SYSTEM                 → Hardware & driver config
│   └── SECURITY               → Security policies
├── HKEY_CURRENT_USER (HKCU)   → Per-user, tidak butuh admin
│   ├── SOFTWARE               → User-specific app settings
│   └── Environment            → User PATH variables
├── HKEY_CLASSES_ROOT (HKCR)   → File associations
└── HKEY_USERS (HKU)           → All user profiles
```

dampaknya ke pilihan package manager kita:

- **Scoop** install ke `HKCU` → nggak butuh admin, gampang dibersihin, dan nggak ganggu user lain di mesin yang sama
- **Chocolatey** install ke `HKLM` → butuh admin, masuk lebih "dalam" ke sistem, dan residunya lebih susah dicabut bersih
- **winget** tergantung paketnya — ada yang masuk `HKCU`, ada yang masuk `HKLM`, ikut cara si pembuat paket membungkus installer-nya

beberapa tool yang biasa saya pakai buat ngejaga registry tetap waras:

- **Autoruns** (Sysinternals) — buat lihat semua yang jalan otomatis pas startup, matiin yang nggak perlu
- **Process Monitor** (Sysinternals) — buat ngintip apa yang sebenarnya ditulis aplikasi ke registry secara real-time
- **Bulk Crap Uninstaller (BCUninstaller)** — buat uninstall yang beneran bersih sampai ke sisa-sisa registry-nya

---

## ASP.NET di Linux: Terdengar Aneh, Tapi Masuk Akal

Ini yang sering bikin kaget developer .NET lama: untuk urusan server-side ASP.NET Core, saya justru lebih milih Linux.

Lagi-lagi bukan krn Linux lebih bagus dari Windows buat segala hal. tapi ada alasan teknis dan biaya yang cukup jelas di sini:

**1. .NET Core sudah cross-platform sejak 2016.** Jadi nggak ada alasan teknis yang maksa kita harus nempel di Windows buat urusan server.

**2. Ukuran Docker image-nya beda jauh:**

```
Docker image size (ASP.NET Core 8):
├── aspnet:8.0-windowsservercore  → ~5.5 GB 😱
├── aspnet:8.0-nanoserver         → ~350 MB
└── aspnet:8.0 (Linux/Alpine)     → ~220 MB ✅
```

kalau sudah masuk production di cloud, selisih ukuran spt ini langsung kerasa di biaya storage, waktu tarik image, sama waktu nyala container-nya.

**3. Ekosistem DevOps memang lebih alami di Linux** — Kubernetes, Nginx, systemd, sampai tool monitoring dan observability, semuanya memang warga asli di Linux.

```bash
# ASP.NET Core di Ubuntu — perfectly valid
dotnet new webapi -n MyApi
cd MyApi
dotnet run
# Now listening on: http://localhost:5000
```

lucunya (tapi enak): kita bisa ngodingnya di Visual Studio Windows, lalu deploy-nya ke server Linux — masing-masing dipakai sesuai kelebihannya.

### Minimal API: .NET yang Nggak Terasa Berat

Sejak .NET 6+, ada Minimal API yang jauh lebih ringkas dibanding pola MVC lama:

```csharp
// Program.cs — tidak ada Controller, tidak ada Startup class
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/", () => "Hello from Linux!");
app.MapGet("/health", () => Results.Ok(new { status = "healthy" }));
app.MapGet("/users/{id}", async (int id, IUserService svc) =>
    await svc.GetByIdAsync(id) is User user
        ? Results.Ok(user)
        : Results.NotFound());

app.Run();
```

rasanya jadi mirip Express.js atau Fastify — ringkas, cepat, dan pas buat microservices di atas container Linux.

Kalau buat **Blazor** (frontend)? tetap ikuti konvensi Visual Studio. Blazor itu nempel erat dgn tooling Microsoft, jadi melawan arusnya di situ cuma bakal nyusahin diri sendiri.

---

## Java: NetBeans, IntelliJ, Eclipse — dan Server Tetap Linux

**IntelliJ IDEA** memang sangat nyaman dipakai untuk Java, terutama dari sisi refactoring dan navigasi kode. Cuma ya edisi Ultimate-nya berbayar, dan buat bbrp kebutuhan, alternatif gratisnya sebenarnya masih sangat layak dipakai.

**NetBeans** (Apache NetBeans) buat aplikasi desktop Java:

- GUI Designer yang sudah matang buat JavaFX dan Swing
- Integrasi Maven/Gradle-nya solid
- Gratis dan open source
- Lebih ringan dibanding IntelliJ
- Enak banget buat bikin aplikasi JavaFX

**Eclipse** buat enterprise Java:

- Dukungan Jakarta EE / Java EE yang sudah sangat matang
- Ekosistem plugin-nya luas sekali
- Gratis dan open source
- Sangat bisa dikustomisasi (meskipun kadang menunya bikin pusing di awal)

**Android Studio** buat Android:

- Satu-satunya pilihan yang masuk akal
- Berbasis IntelliJ, sudah dioptimalkan khusus untuk Android
- Nggak perlu cari-cari alternatif lain di sini

Tapi kalau sudah urusan **Java server-side** (Spring Boot, Quarkus, Micronaut) — ngodingnya mau pakai IDE apa aja terserah, yang penting **deploy-nya tetap ke Linux**:

```mermaid
flowchart LR
    A[Develop di Windows\nNetBeans / IntelliJ] --> B[Build JAR / Docker Image]
    B --> C[Deploy ke Linux Server]
    C --> D[Ubuntu / Debian\nJVM + systemd / Docker]

    style C fill:#e95420,color:#fff
    style D fill:#e95420,color:#fff
```

### GraalVM: Java yang Nggak Lagi "Lambat Panas"

Keluhan klasik soal Java di server biasanya dua: startup-nya lama dan makan memorinya gede. **GraalVM Native Image** ngubah itu cukup drastis:

```bash
# Compile Spring Boot app ke native binary
./mvnw -Pnative native:compile

# Hasilnya: binary yang startup dalam milliseconds
./target/myapp
# Started MyApplication in 0.065 seconds
# Bukan 3-5 detik seperti JVM biasa
```

dgn GraalVM, aplikasi Java di container Linux jadi bisa bersaing sama Go atau Rust soal waktu nyala dan pemakaian memori. Framework spt **Quarkus** dan **Micronaut** bahkan memang dirancang dari awal buat kompilasi native GraalVM ini.

---

## Mobile Development: Windows Masih Kepakai

Buat **Android development**, Windows jalan dgn mulus:

```powershell
# Flutter di Windows
winget install Google.Flutter
flutter doctor
# [✓] Windows Version
# [✓] Android toolchain
# [✓] Visual Studio
```

Buat **React Native** juga sama — pengembangan Android bisa dikerjain penuh dari Windows.

Cuma kalau sudah masuk **iOS development**, nggak ada jalan pintas: kita tetap butuh Mac. Xcode cuma ada di macOS, upload ke App Store juga butuh macOS, dan nggak ada akal-akalan yang beneran bersih buat gantiin itu — bukan krn Apple nggak bisa bikin versi Windows, tapi memang sengaja dikunci spt itu.

---

## Windows Sandbox: Ruang Tes Sekali Pakai

Kalau mau nyoba aplikasi atau installer yang kita belum yakin aman atau nggak, Windows punya fitur **Windows Sandbox** — semacam VM sekali pakai:

```powershell
# Enable Windows Sandbox (Windows 10/11 Pro)
Enable-WindowsOptionalFeature -FeatureName "Containers-DisposableClientVM" -Online

# Buka Windows Sandbox
WindowsSandbox
```

Tiap kali dibuka, isinya selalu Windows yang baru dan bersih — nggak ada aplikasi tambahan, nggak ada sisa setting dari sesi sebelumnya. Begitu jendelanya ditutup, semuanya langsung hilang tanpa ninggalin jejak sedikit pun di sistem utama.

---

## AI: Alat Bantu Kerja, Bukan Pengganti

Nggak lengkap rasanya bahas setup developer sekarang tanpa nyentuh posisi AI di alur kerja sehari-hari.

Saya nggak melihat AI sebagai ancaman atau pengganti developer. Saya lebih melihatnya sebagai **alat bantu kerja** — semacam penguat daya jangkau manusia, bukan yang ngambil alih kemudinya.

```mermaid
flowchart LR
    subgraph "Manusia — Arsitek"
        A[Visi & Arah]
        B[Konsekuensi Bisnis]
        C[Etika & Keputusan]
    end
    subgraph "AI — Navigator"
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

**Manusia = Arsitek & Nahkoda**: yang nentuin arah, struktur, sama konsekuensi jangka panjangnya.
**AI = Mesin & Navigator**: yang bikinin draf, nyari bug, atau ngasih alternatif solusi.

Masalahnya muncul kalau output AI langsung dipakai tanpa dicek, tanpa paham alurnya, dan tanpa tanggung jawab. Setiap baris kode hasil AI mestinya tetap kita periksa spt kita lagi me-review kerjaan junior developer.

Justru di kondisi spt ini **pemahaman dasar yang kuat** jadi makin penting, bukan malah nggak kepakai. Kita nggak bakal bisa me-review kode yang kita sendiri nggak paham cara kerjanya. Kita juga nggak bakal sadar kalau AI lagi ngarang API yang sebenarnya nggak ada, kalau kita nggak ngerti API tsb harusnya bentuknya kek mana.

> "Developer yang paham fundamental ditambah kecanggihan AI akan memiliki ambang produktivitas yang mustahil dicapai di masa lalu."

---

## Setup Akhir: Gambaran Utuhnya

Setelah empat bagian, kurang lebih begini bentuk utuh dari setup yang saya pakai:

```
Windows Host (Keep It Clean)
├── WezTerm (nightly) ──────────────── SSH ke Linux server
├── winget apps (apps.json di Git)
│   └── Hanya aplikasi GUI umum
├── Scoop (user-level, no registry chaos)
│   └── CLI tools: ripgrep, fzf, bat, dll
├── Visual Studio
│   └── .NET / C# / Blazor / WinForms
├── Laragon (isolated PHP environment)
│   └── PHP quick prototyping
├── Windows Sandbox
│   └── Testing aplikasi tidak dikenal
└── WSL2 - Debian (systemd enabled)
    ├── Node.js (via fnm)
    ├── Python (via Poetry)
    ├── Java (via SDKMan)
    ├── Docker Engine (tanpa Docker Desktop)
    ├── Nix (untuk reproducibility)
    └── Semua web development toolchain

Linux Server (via SSH / WezTerm)
├── Production environment
├── Debian / Ubuntu
├── Docker + Traefik
└── Server-side: .NET, Java, Node, PHP
```

---

## Penutup Seri

Empat bagian, tapi benang merahnya tetap satu: **tiap keputusan teknis itu ujungnya keputusan etis juga**.

Milih host yang dijaga bersih bukan cuma perkara laptop kelihatan rapi — ini soal disiplin dan tanggung jawab ke sistem yang kita pegang. Milih pakai terminal bukan soal gaya-gayaan — ini soal transparansi dan kendali. Milih tool isolasi yang tepat bukan soal ikut-ikutan tren — ini soal hasil yang bisa diulang di mesin lain dan kejelasan siapa yang bertanggung jawab.

Pada akhirnya, semua balik lagi ke satu kalimat simpel:

> **Sebaik-baik teknologi, semua kembali pada SDM itu sendiri.**

---

_Kembali ke [ringkasan seri](/blog/windows-developer-setup-series-gateway) untuk lihat gambaran lengkapnya._

_Semua catatan filosofi di balik seri ini juga ada di [ShowMyGear](https://github.com/sandikodev/showmygear)._
