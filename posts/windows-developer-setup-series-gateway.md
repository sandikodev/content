---
title: "Saya Pakai Windows untuk Ngoding, dan Ini Alasannya"
description: "Ini tulisan pertama dari empat artikel soal cara saya menata lingkungan kerja di Windows — tetap memilihnya sebagai sistem utama meski bertahun-tahun pakai Linux."
date: 2026-04-05T18:29:39+07:00
author: "Sandikodev"
categories: ["DevOps"]
tags:
  [
    "windows",
    "wsl2",
    "linux",
    "developer-workflow",
    "philosophy",
    "clean-setup",
    "series",
  ]
image: "/images/blog/windows-developer-setup-series-gateway.webp"
ai_features:
  mermaid_diagrams: false
  code_snippets: false
  technical_depth: "basic"
content_type: "technical"
auto_toc: false
reading_time: true
draft: false
---

Jujur saja, kadang saya juga heran sendiri kenapa akhirnya balik lagi ke Windows.

Padahal dulu saya bertahun-tahun pakai Arch Linux dan Gentoo. Bahkan pernah iseng membangun sistem operasi dari source code lewat Linux From Scratch. Jadi ini bukan soal belum kenal sistem lain. Saya tahu rasanya menyusun sistem dari nol, dan setelah mencoba banyak hal, saya tetap memilih Windows sebagai sistem utama karena alasan yang cukup spesifik.

Tapi ada syaratnya. Windows yang saya pakai bukan yang penuh sesak — bukan yang Node.js-nya dipasang langsung di host, XAMPP terus jalan di background, Python 2 dan Python 3 bentrok di PATH, lalu registry-nya sudah berantakan sejak hari pertama dipakai. Kalau kondisinya begitu, wajar saja orang kesal dengan Windows.

Prinsip yang saya pegang sederhana saja: jaga sistem tetap bersih dan jangan dibuat rumit.

---

Awalnya semua ini mau saya tulis dalam satu artikel panjang. Tapi makin ditulis, makin terasa kalau topiknya terlalu lebar untuk disatukan. Ada soal cara pandang, teknis WSL2, urusan tiap bahasa pemrograman, ekosistem Windows bawaan, sampai soal etika digital yang menurut saya sulit dipisahkan dari cara kita bekerja sehari-hari.

Akhirnya saya pecah menjadi empat tulisan supaya lebih enak dibaca pelan-pelan, dan kamu bisa langsung loncat ke bagian yang paling pas dengan kebutuhanmu sekarang.

Kalau mau mulai dari dasarnya dulu, saya menaruh alasannya di [Bagian 1: Filosofi — Host yang Bersih, CLI, dan Etika Digital](/blog/windows-developer-setup-part1-filosofi). Bukan langsung ke langkah teknis, tapi soal kenapa host yang berantakan itu masalahnya lebih jauh dari sekadar laptop jadi lambat, dan kenapa terbiasa dengan CLI bukan soal gaya, melainkan soal tahu apa yang sebenarnya terjadi di mesin kita. Di bagian akhir, saya juga menyinggung soal etika digital, mulai dari pemikiran Richard Stallman sampai kebiasaan kita mengonsumsi konten pendek seperti TikTok.

Untuk urusan Linux di dalam Windows, semuanya saya bahas lebih rinci di [Bagian 2: WSL2 — Linux Sungguhan di Dalam Windows](/blog/windows-developer-setup-part2-wsl2). Di dalamnya ada kernel Linux sungguhan dengan systemd dan dukungan aplikasi GUI lewat WSLg, jadi bukan sekadar Linux tempelan. Saya juga tulis cara pakai lebih dari satu distro, export dan import untuk cadangan lingkungan kerja, pakai Nix supaya lingkungan kerja tetap konsisten, sampai menjalankan Docker Engine tanpa Docker Desktop. Ada juga catatan khusus soal Kali Linux di WSL — kenapa ia tersedia, dan kenapa menurut saya tidak bijak langsung memakainya tanpa paham risikonya.

Urusan bentrok dependensi antar proyek — yang biasanya berujung pada masalah klasik "di laptop saya jalan, kok di sana error" — saya pisahkan ke [Bagian 3: Ekosistem Bahasa — Beda Bahasa, Beda Cara Isolasi](/blog/windows-developer-setup-part3-language-ecosystems). Di sana saya cerita pendekatan yang saya pakai untuk tiap bahasa: Poetry untuk Python, fnm dan pnpm untuk Node, SDKMan untuk Java, pendekatan container untuk PHP, serta Nix shell untuk Rust.

Sementara hal-hal yang memang lebih enak dikerjakan langsung di Windows ada di [Bagian 4: Windows Native — .NET, Package Manager, Registry, dan AI](/blog/windows-developer-setup-part4-windows-native). Saya bahas penggunaan Visual Studio untuk .NET, Scoop dan winget supaya instalasi aplikasi tetap rapi, cara memahami registry agar tidak jadi sumber masalah, lalu soal ASP.NET yang justru banyak berjalan di Linux. Di bagian ini saya juga menuliskan pandangan saya tentang AI: ia cukup ditempatkan sebagai alat bantu kerja, bukan pengganti kita sebagai developer.

---

Selain keempat tulisan di atas, catatan yang lebih lengkap juga saya kumpulkan di repositori [ShowMyGear](https://github.com/sandikodev/showmygear). Isinya bukan cuma daftar aplikasi yang saya pasang, tapi juga catatan cara berpikir saya saat menyusun lingkungan kerja.

Silakan pilih bagian yang paling dekat dengan masalahmu sekarang, atau baca saja dari awal.
