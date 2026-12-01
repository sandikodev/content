---
title: "Windows untuk Developer, Bagian 1: Host Bersih, CLI, dan Etika Digital"
description: "Saya menjaga Windows tetap rapi bukan sekadar biar enak dilihat. Ini soal jejak instalasi, kebiasaan pakai terminal, dan kenapa akhirnya nyambung ke etika."
date: 2026-04-05T18:30:00+07:00
author: "Sandikodev"
categories: ["DevOps"]
tags:
  [
    "windows",
    "linux",
    "philosophy",
    "cli",
    "ethics",
    "developer-workflow",
    "clean-setup",
    "richard-stallman",
  ]
image: "/images/blog/windows-developer-setup-part1-filosofi.webp"
ai_features:
  mermaid_diagrams: false
  code_snippets: true
  technical_depth: "intermediate"
content_type: "technical"
auto_toc: true
reading_time: true
draft: false
---

_Ini adalah Bagian 1 dari seri [Windows untuk Developer](/blog/windows-developer-setup-series-gateway). Belum baca artikel pembukanya juga tidak apa-apa — tulisan ini bisa dibaca sendiri._

---

## Dari Arch Linux ke Windows

Sebelum bicara Windows, saya mau sedikit menjelaskan latar belakangnya. Ini penting supaya jelas kenapa cara pandang saya (mungkin) agaknya cukup beda dari kebanyakan tulisan tentang "setup Windows untuk developer".

Saya pakai Windows bukan karena belum pernah coba sistem lain. Saya datang lagi ke sini (jujur) malah setelah lama pakai Linux, dan lewat beberapa sistem yang bikin saya paham komputer dari bawah(namun itupun tetap dgn bbrp syarat spesifikasi tertentu dan memang kebutuhan lingkungan yang memaksa saya kembali untuk bergulat dengan apps/system yang berkaitan dengan SysAPI dari NT - Windows):

- **Arch Linux** — distro yang bikin saya mengerti tiap lapisan sistem. Waktu saya pakai, dulu instalasinya masih manual: partisi disk, bootloader, dan pilihan paket saya atur sendiri. Sekarang ada `archinstall`, tapi pelajaran utamanya tetap dari cara lama tsb.
- **Gentoo** — lebih jauh lagi. kita disini tidak cuma perkara pilih-memilih paket, tapi juga (terkadang) menyusun semuanya dari source code dengan USE flags, jika kita memang membutuhkan spesifikasi tertentu untuk program yang ingin kita jalankan/kelola di lingkungan yg kita gunakan.
- **Linux From Scratch (LFS)** — disini kita menjadi sangat jauh lebih aware tentang *membangun sistem operasi* tapi dari nol, meskipun intinya bukan secara harafiah dari nol. tapi setidaknya mulai dari menyusun batu-bata untuk dinding, mengelola bagaimana cara tiap bata diletakan... semuanya kita tentukan sendiri, Bukan sekedar install binary asal tempel langsung jadi, bukan sekadar setting (ricing), tapi literely bikin paket demi paket dari kernel sampai userspace.

```
Timeline OS:
2015 → Arch Linux (belajar internal OS)
2018 → Ubuntu / Debian (produktivitas)
2020 → CentOS (enterprise server)
2022 → Windows 10/11 + WSL2 (era stabilitas)
```

Dari pengembaraan itulah menjadikan diri saya kini punya dasar yang cukup kuat untuk kembali memilih Windows (meskipun tetap dengan term of condition-nya spt diatas tadi looh ya..) tentu bukan karena saya akhirnya menyerah, tapi justru karena saya tahu kenapa saya memilihnya dan apa konsekuensi atas pilihan tersebut. Bukan sekedar program/aplikasi asal jalan.

Mungkin bagi sebagian besar orang terdengar rumit. Tapi bagi saya yang pada dasarnya memang tumbuh dari mentalitas seorang engineer (Software - Perangkat Lunak); Perjalanan itu secara alami membawa saya pada perhatian-perhatian yang mungkin sering terlewat: seperti bagaimana filosofi perangkat lunak bermula yang justru menjadi pondasi bagaimana sebuah program nantinya akan di kembangkan/dikelola, lingkungan kerja, dan budaya komunitas di balik setiap sistem... dst. Dari luar, FreeBSD, GNU/Linux, Arch, dan Gentoo mungkin terlihat mirip. Tapi.. begitu kita ikut mempelajari detail cara kerja dan keputusan di baliknya, disini bedanya akan mulai nampak. FreeBSD punya pendekatan komunitas yang cukup berbeda dari GNU/Linux. Gentoo, meski sama-sama Linux, mengelola paket dan sistem dengan cara yang tidak sama dengan Arch.

Tentu akhirnya semua kembali ke kebebasan pengguna. Cuma, tiap proyek punya ideasi sendiri soal keterbukaan, dan mekanisme untuk mewujudkannya. Poin itulah yang pada akhirnya kemudian saya bawa waktu memutuskan (kembali) pakai Windows (terpaksa krn tuntutan dukungan SysAPI_NT): tapi tetap dengan sanitasi khusus, menentukan pendekatan, sekaligus konsekuensinya.

jadi krn sudah lama di lingkungan low-level (eg: linux), kini saya jadi lebih mudah untuk melihat dua hal sekaligus: bagian Windows yang memang enak dipakai, atau bagian yang sebaiknya (mungkin) memang tidak perlu saya sentuh untuk keamanan/kebersihan lingkungan.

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

Registry itu warisan era DOS yang tetap dipakai karena kompatibilitas dijaga mati-matian di Windows. Tiap aplikasi yang dipasang ikut menulis konfigurasi ke sana: lokasi binary, lisensi, preferensi, sampai hal-hal sensitif yang tidak pernah kita minta. Waktu aplikasi dihapus, entri itu sering tertinggal. Lama-lama registry penuh entri mati, dan tidak ada yang berani membereskannya — (Termasuk) si Microsoft sendiri awsowkskwk.

Tapi jangan salah, meski begitu kini Windows tetap bertahan... bahkan mendominasi. Tentu ini bukan karena kebetulan, (meskipun sebagian memang ada yg dibiarkan begitu saja) tapi maksud saya di pasar massal, yang bisa dipakai banyak orang biasanya justru malah menang dari yang paling rapi secara arsitektur (kasus lain, kapan kapan mungkin kita bisa bahas juga tentang javascript - karena kasusnya mirip). Meskipun secara menyeluruh untuk banyak kasus itu bukan serta-merta pembenaran; apalagi kita memegang tanggungjawab teknis yang cukup vital dan perlu pengelolaan etis, tapi setidaknya kita dapet lah yaa poin pembelajarannya kek mana.

singkat kata saja, saya kira disini kita tidak perlu memilih antara mengagumi BSD, Linux atau secara pragmatis menggunakan Windows. semua itu bisa jalan bareng (sesuai jangkauan pandang, kebutuhan dan scope) asal tahu kapan dan untuk apa.

---

## Host Berantakan vs Host yang Dijaga Bersih

kita akan mulai bicara untuk paten dasarnya yang paling sederhana yang mungkin bisa di jangkau untuk temen-temen (awam sekalipun) jadi... inti dari cara saya bekerja.. (kurleb) Tiap kali mau pasang sesuatu di Windows, saya tanyakan dulu:

**"Apakah ini akan mengotori host saya?"**

| Aspek            | Host Berantakan                               | Host Dijaga Bersih                              |
| ---------------- | --------------------------------------------- | ----------------------------------------------- |
| Cara install     | `.exe` installer global, `pip install` tanpa venv | WSL2, Docker, atau Nix Shell                    |
| Dampak ke sistem | Registry kotor, PATH membengkak               | Sistem induk tetap bersih dan cepat             |
| Versioning       | Sulit jalankan dua versi DB sekaligus         | Mudah — setiap proyek punya container sendiri   |
| Uninstall        | Selalu meninggalkan residu di `AppData`       | Hapus container/folder, laptop kembali seperti baru |

Bedanya bukan sekadar rapi atau tidak. Ini soal dampak jangka panjang.

Laptop dengan banyak instalasi global perlahan jadi berat. Bukan karena hardware-nya melemah, tapi karena ratusan keputusan instalasi yang tiap kali meninggalkan sedikit jejak. Ada scheduled task yang lupa dihapus, service yang nyala otomatis padahal tidak dipakai, dan PATH yang panjangnya tidak masuk akal. Hari pertama tidak terasa. Baru setelah enam bulan, laptop yang dulu kencang mulai terasa berat.

Host yang dijaga bersih kebalikannya. Tool development saya taruh di container atau ruang kerja yang terpisah. Kalau sudah tidak dipakai, yasudah saya hapus. Selesai, tanpa residu.

tahukah kamu bahwa **Software pada dasarnya adalah teks.** (meskipun tidak literely teks sih, intinya byte) Teks yang baik itu teratur, bisa dilacak versinya, dan bisa dibuang bersih. Prinsip ini sebenarnya juga berlaku untuk kode yang saya tulis. Termasuk semestinya juga berlaku untuk tempat dimana kode itu akan dijalankan (meskipun tidak memulu secara ideal harus demikian, lagi-lagi tergantung tradeoff).

---

## Pakai CLI Bukan Buat Keren

saya mungkin juga akan menyinggung terkait stigma khusus di benak masyarakat yang beranggapan bahwa pakai CLI cuma buat keren-kerenan, tentu kekeliruan seperti: developer yang pakai terminal itu cuma ingin pamer, kangen komputer jadul, atau biar kelihatan jago.

terus terang justru Alasan sebenarnya malah jauh lebih sederhana dan praktis, penjelasannya gini; tanpa kita sadar UI (secara sederhana sebenarnya hanyalah abstraksi) untuk apa ? jawaban jujurnya, untuk kemudahan dari segi fokus pada yang umum, tapi dibalik itu...

**GUI menyembunyikan apa yang terjadi.**

TRADE-OFFnya adalah ada banyak sekali bagian yang otomatis tentu akan disembunyikan, bayangkan Satu klik tombol "Install" di Windows bisa menjalankan puluhan hal sekaligus: menulis registry, membuat scheduled task, memasang service, mengubah PATH, menambah entri startup. Semua itu jalan di belakang layar. Ini lah akar masalahnya... bagi kita yang hidup di lingkungan mesin, Kita tidak melihat apa yang sebenarnya berubah/dikerjakan.

**CLI memberi kejelasan.**

Sebagaimana GUI, CLI sebenarnya juga sama-sama abstraktor (untuk antarmuka pengguna), seperti halnya TUI, CLI berbasis perintah... memiliki kedalaman antarmuka yang jauh lebih verbosee, lihat saja contoh script berikut (menggunakan shell sejenis bash, sh, zsh, dash, fish)

```bash
# Kamu bisa baca script ini sebelum menjalankannya
curl -fsSL https://get.docker.com | sh

# Kamu lihat persis apa yang terjadi
# Tidak ada yang tersembunyi
```

Setiap perintah yang kita ketik itu eksplisit. Disana kita bisa melihat argumennya, izin yang ditolak, dan exit code-nya. (untuk konteks taraf ini) tidak ada lapisan yang menyembunyikan proses di balik layar.

Soal keamanan juga sama. Aplikasi GUI bisa menjalankan script di latar belakang tanpa saya tahu. Baru ketahuan kalau ada yang aneh, atau kalau kita buka Process Monitor dan menemukan proses yang tidak saya kenal. Di terminal, saya yang operator. Proses jalan karena saya yang meminta.

Intinya: **software bukan sekadar tampilan, tapi apa yang tertulis di dalamnya.** GUI memudahkan pengguna awam, tapi ikut menutupi detail teknis. Kalau hanya nyaman dengan GUI, kita tahu tombolnya, tapi belum tentu tahu apa yang terjadi setelah tombol itu ditekan.

---

## Git Hygiene: Identitas di Era AI

Topik ini mungkin terasa melompat dari setup Windows. Namun sebenarnya tidak. Keduanya berangkat dari nilai yang sama, apakah itu? *tanggung jawab*.

Sekarang kode dari AI mudah dibuat. Siapa saja bisa menghasilkan kode, lalu membuat commit dengan nama dan email orang lain. Pertanyaan "siapa yang menulis ini?" jadi penting lagi.

Di sinilah GPG signing masuk.

```bash
# Setup GPG signing untuk semua commit
git config --global user.signingkey YOUR_GPG_KEY_ID
git config --global commit.gpgsign true

# Setiap commit sekarang punya tanda tangan digital
git log --show-signature
# commit abc123...
# gpg: Good signature from "Sandikodev <dev@sandikodev.com>"
```

Centang "Verified" di GitHub bukan sekadar stempel cantik. ini bukti kriptografis kalau commit itu benar-benar dari saya, bukan tiruan identitas, bukan bot, bukan juga sistem otomatis yang kebetulan memakai nama orang lain.

waktu AI bisa bikin dan ngirim commit atas nama siapa pun, GPG signing jadi cara saya bilang: _"Ini saya. Saya bertanggung jawab atas baris ini."_

soal pesan commit juga sebenarnya bukan urusan estetika, tapi soal jejak yang bisa dibaca lagi nanti:

```bash
# ❌ Tidak berguna
git commit -m "fix stuff"
git commit -m "update"

# ✅ Atomic commits yang bermakna
git commit -m "feat(auth): add JWT refresh token rotation"
git commit -m "fix(api): handle null response from payment gateway"
```

atomic commits itu bikin rollback jadi jauh lebih enak. kalau satu perubahan bermasalah, saya tinggal tarik perubahan itu saja. nggak perlu mengulang seluruh pekerjaan hari itu, dan nggak perlu juga menebak-nebak bagian mana yang bikin rusak.

---

## Etika Digital: Ujung-Ujungnya Kembali ke Manusia

Sejauh ini bahasannya teknis: host yang rapi, terminal, dan kerapian Git. tapi (lagi-lagi) ada satu hal yang mengikat semuanya, dan itu bukan teknis: etika.

Richard Stallman, pendiri GNU, sudah lama mengangkat ini. pertanyaannya buat dia bukan cuma "apakah software ini jalan?", tapi "apakah software ini menghormati penggunanya?" apakah ia terbuka soal apa yang dilakukannya? apakah bisa diaudit? apakah kasih kendali ke pengguna, atau diam-diam mengambilnya?

saya nggak harus sepakat dengan semua posisi Stallman, yang kadang memang ekstrem. tapi intinya tetap relevan: software yang kita pakai ikut membentuk cara kita bekerja dan berpikir. software yang tertutup, diam-diam mengambil data, dan nggak jelas aturannya bukan cuma soal privasi teknis. ini soal kendali atas cara kita berpikir.

di ujung spektrum ada **Terry Davis** dengan **TempleOS**-nya. Davis membangun sistem operasi seorang diri, bertahun-tahun, karena dia percaya komputer seharusnya bisa dipahami dan dikendalikan sepenuhnya oleh penggunanya. kisahnya tragis dan rumit. tapi ada bagian yang masuk akal buat kita yang serius memikirkan hubungan manusia dan mesin. _(kalau penasaran, [Palladium Magazine punya ulasan yang menarik](https://www.palladiummag.com/2022/04/01/palladium-is-now-templeos/) soal warisan Davis.)_

kita nggak perlu sampai sejauh itu buat mengambil pelajarannya: ada nilainya memahami sistem yang dipakai sehari-hari, bukan cuma memakainya.

### Mental adalah Software

ada satu analogi yang selalu saya pegang:

> **Mental manusia adalah software. Tubuh adalah hardware-nya.**

software yang jalan di atas hardware yang rusak pasti bermasalah. sebaliknya juga berlaku. hardware yang terus dipaksa menjalankan software yang rusak, lama-lama ikut rusak.

seperti virus di komputer, software yang terjangkit nggak berhenti di situ. ia menyebar, mengubah proses lain, dan akhirnya merusak seluruh sistem yang bersentuhan dengannya.

contoh paling jelas ada di **konten brainrot di TikTok dan platform sejenis**. ini bukan tontonan yang "kurang berguna" saja. algoritmanya sengaja dibuat buat mengejar durasi tonton dengan cara termudah: rangsangan instan, tanpa konteks, tanpa makna, tanpa konsekuensi. daya fokus terkikis. kesabaran membaca hal yang kompleks turun. kemampuan memilah informasi ikut melemah.

ini bukan kebetulan, tapi desain yang memang disengaja. metrik keterlibatan dikejar tanpa memedulikan dampaknya pada "hardware" si pengguna.

ujungnya sama: kualitas berpikir yang menurun. orang makin sulit membaca tulisan panjang, makin nggak sabar dengan penjelasan yang butuh konteks, makin mudah terpancing rangsangan pendek, dan makin bingung membedakan informasi yang benar.

software yang rusak menyebar, lalu merusak hardware-nya sendiri.

### Tanggung Jawab Kita sebagai Developer

jadi pertanyaannya nggak berhenti di "bagaimana cara menata lingkungan kerja yang bersih?" pertanyaannya lanjut:

- software yang kamu buat — apakah ia menghormati penggunanya?
- data yang kamu kumpulkan — apakah pengguna benar-benar paham konsekuensinya?
- sistem yang kamu deploy — apakah jelas dan transparan soal apa yang ia lakukan?

pengguna biasa juga perlu paham batas privasi di dunia digital. bukan karena mereka harus jadi programmer, tapi karena setiap hari mereka memakai sistem yang memengaruhi hidupnya.

kita yang bikin sistemnya tentu punya tanggung jawab lebih besar.

> **Sebaik-baik teknologi, semua kembali pada SDM itu sendiri.**

setup yang bersih, ruang kerja yang terpisah, commit yang ditandatangani — semuanya berangkat dari kesadaran yang sama: tiap keputusan teknis juga keputusan etis.

---

_lanjut ke [Bagian 2: WSL2 Lebih Rinci](/blog/windows-developer-setup-part2-wsl2) buat lihat sisi teknisnya — gimana prinsip ini saya terapkan di setup WSL2 sehari-hari._

_atau kembali ke [ringkasan seri](/blog/windows-developer-setup-series-gateway) buat milih bagian lain._
