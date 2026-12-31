# Praktikum Minggu 13 - Konsensus pada Blockchain

<p align="justify"><strong>Mata Kuliah:</strong> Praktikum Sistem Terdistribusi dan Terdesentralisasi</p>

<p align="justify"><strong>Topik:</strong> Konsensus pada Blockchain</p>

---

## 🎯 Tujuan Praktikum

<ol>
  <li><p align="justify">Menyiapkan lingkungan pengembangan Solana dengan Rust, Node.js LTS 24, Yarn, Solana CLI, dan Anchor.</p></li>
  <li><p align="justify">Membuat dua wallet Solana serta memahami fungsi public key, seed phrase, dan berkas keypair.</p></li>
  <li><p align="justify">Mengonfigurasi Solana CLI ke jaringan Devnet dan memperoleh SOL melalui faucet.</p></li>
  <li><p align="justify">Melakukan transfer SOL antrawallet dan memverifikasi saldo serta status finalisasi transaksi.</p></li>
  <li><p align="justify">Mengamati proses konsensus melalui slot, detail blok, daftar validator, leader schedule, vote account, dan Solana Explorer.</p></li>
</ol>

---

## 📚 Dasar Teori

### Blockchain dan Konsensus Terdesentralisasi

<p align="justify">Blockchain adalah buku besar terdistribusi yang mencatat transaksi dalam blok berurutan dan disalin ke banyak node. Karena tidak ada pihak pusat yang menentukan urutan transaksi, jaringan memerlukan mekanisme konsensus agar setiap node menyepakati isi blok yang sama. Konsensus menentukan pihak yang berhak mengusulkan blok, cara usulan divalidasi, dan kapan sebuah transaksi dianggap final. Dalam sistem terdistribusi, proses ini harus tetap berjalan ketika terjadi keterlambatan jaringan, kegagalan node, atau upaya memalsukan data.</p>

### Solana dan Arsitektur Konsensusnya

<p align="justify">Solana adalah blockchain lapis pertama yang dirancang untuk memproses transaksi dalam jumlah besar dengan biaya rendah. Modul menjelaskan bahwa efisiensi Solana berasal dari penggabungan Proof of History (PoH) dan Proof of Stake (PoS), dengan PoH mengatur urutan waktu dan PoS mengamankan jaringan melalui stake validator. Pada implementasi Solana, voting validator juga melibatkan mekanisme berbasis stake yang disebut Tower BFT (Yakovenko, 2019). Selain jaringan publik, modul menyebut Solana Permissioned Environments (SPE) sebagai instance privat yang dapat dikelola oleh organisasi.</p>

### Proof of History, Slot, dan Finality

<p align="justify">Proof of History adalah rangkaian hash kriptografis yang membuktikan bahwa sejumlah waktu telah berlalu antara dua kejadian. Karena urutannya dapat diverifikasi, validator tidak perlu berkomunikasi berulang hanya untuk menyepakati waktu transaksi. Hasil pengurutan PoH dibagi ke dalam slot, yaitu interval yang dipakai untuk mencatat blok dan menentukan leader. Status transaksi berkembang dari confirmed menjadi finalized setelah validator memberikan suara dan konsensus tercapai.</p>

### Proof of Stake, Validator, dan Vote Account

<p align="justify">Proof of Stake memilih validator berdasarkan jumlah SOL yang dipertaruhkan atau stake. Stake yang lebih besar memberikan bobot pengaruh yang lebih besar dalam voting dan peluang menjadi leader pada slot tertentu. Leader schedule menentukan validator yang bertugas membuat blok, sedangkan vote account menyimpan catatan suara, epoch credits, root slot, dan last vote. Data pada vote account menjadi bukti partisipasi validator dalam mencapai kesepakatan.</p>

### Wallet, Keypair, dan Jaringan Devnet

<p align="justify">Wallet Solana menyimpan pasangan kunci privat dan publik. Alamat wallet diturunkan dari kunci publik dan dapat dibagikan untuk menerima dana, sedangkan kunci privat dipakai untuk menandatangani transaksi. Seed phrase dan passphrase BIP39 diperlukan untuk memulihkan keypair, sehingga keduanya harus disimpan secara rahasia. Devnet adalah cluster pengujian dengan SOL yang tidak bernilai di mainnet, dan faucet menyediakan token tersebut untuk keperluan pengembangan (Solana Foundation, n.d.-a).</p>

### Solana CLI, Anchor, RPC, dan Explorer

<p align="justify">Solana CLI menyediakan perintah untuk mengelola konfigurasi, wallet, saldo, transfer, slot, validator, dan konfirmasi transaksi (Solana Foundation, n.d.-b). Anchor adalah framework pengembangan program Solana yang membutuhkan Rust, Node.js, dan Yarn pada lingkungan kerja. Data jaringan juga dapat diakses melalui JSON-RPC, misalnya <code>getBlock</code> untuk detail blok dan <code>getVoteAccounts</code> untuk data voting validator. Solana Explorer menampilkan status transaksi dalam bentuk yang lebih mudah dibaca dan dapat dipakai untuk memverifikasi hasil perintah CLI.</p>

---

## ⏩ Pembahasan Praktikum

### 0. Pengantar

<p align="justify">Solana merupakan platform blockchain yang dikenal mempunyai kinerja tinggi. Solana dirancang khusus untuk mengatasi masalah skalabilitas tanpa mengorbankan keamanan atau desentralisasi. Berbeda dengan blockchain tradisional seperti Bitcoin atau Ethereum yang membutuhkan waktu belasan detik hingga beberapa menit untuk memproses blok, Solana mampu memproses hingga puluhan ribu transaksi per detik (TPS) dengan biaya yang sangat murah. Keunggulan kecepatan ini membuat Solana menjadi blockchain L1 yang ideal untuk aplikasi terdesentralisasi (dApps), decentralized finance (DeFi), dan pasar NFT berskala global yang membutuhkan respons jaringan secara instan.</p>

<p align="justify">Solana juga mempunyai Solana Permissioned Environments (SPE). SPE adalah instan privat yang disesuaikan dari Solana Virtual Machine (SVM) dan dirancang untuk digunakan secara khusus di dalam ruang lingkup organisasi. SPE menyediakan infrastruktur blockchain Solana tetapi dengan kendali penuh atas validasi, akses jaringan, biaya transaksi, dan tata kelola. Ini hal yang menarik karena selain bisa digunakan untuk publik, Solana juga bisa digunakan untuk level enterprise.</p>

---

### 1. Instalasi dan Persiapan

<p align="justify">Untuk mulai menggunakan Solana, kita akan melakukan instalasi software Solana, khususnya yang digunakan untuk pengembangan aplikasi. Beberapa prasyarat yang harus diinstall terlebih dahulu adalah:</p>

<p align="justify"><strong><em>1. Rust:</em></strong></p>

<p align="justify">untuk menginstall nya dapat melalui <a href="https://rust-lang.org/tools/install/">https://rust-lang.org/tools/install/</a></p>

<p align="center">
  <img src="images/01_Web Install Rust.png" width="700">
  <br>
  <em>Gambar 1. Halaman unduhan dan instalasi Rust.</em>
</p>

<p align="justify">Kemudian Install Rust dengan perintah</p>

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"
```

<p align="center">
  <img src="images/02_Install Rust.png" width="700">
  <br>
  <em>Gambar 2. Proses instalasi Rust melalui rustup di terminal.</em>
</p>

```console
ayyriel@ayyriel-dev:~$ curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
info: downloading installer

Welcome to Rust!

This will download and install the official compiler for the Rust
programming language, and its package manager, Cargo.

Rustup metadata and toolchains will be installed into the Rustup
home directory, located at:

  /home/ayyriel/.rustup

This can be modified with the RUSTUP_HOME environment variable.

The Cargo home directory is located at:

  /home/ayyriel/.cargo

This can be modified with the CARGO_HOME environment variable.

The cargo, rustc, rustup and other commands will be added to
Cargo's bin directory, located at:

  /home/ayyriel/.cargo/bin

This path will then be added to your PATH environment variable by
modifying the profile files located at:

  /home/ayyriel/.profile
  /home/ayyriel/.bashrc

You can uninstall at any time with rustup self uninstall and
these changes will be reverted.

Current installation options:


    default host tuple: x86_64-unknown-linux-gnu
     default toolchain: stable (default)
               profile: default
  modify PATH variable: yes

1) Proceed with standard installation (default - just press enter)
2) Customize installation
3) Cancel installation
>

info: profile set to default
info: default host tuple is x86_64-unknown-linux-gnu
info: syncing channel updates for stable-x86_64-unknown-linux-gnu
info: latest update on 2026-12-24 for version 1.101.0 (4fe83d837 2026-12-22)
info: downloading 6 components
        cargo installed                       10.32 MiB                                                                      clippy installed                        5.05 MiB                                                                   rust-docs installed                       24.01 MiB                                                                    rust-std installed                       30.37 MiB                                                                       rustc installed                       80.59 MiB                                                                     rustfmt installed                        2.41 MiB                                                               info: default toolchain set to stable-x86_64-unknown-linux-gnu

  stable-x86_64-unknown-linux-gnu installed - rustc 1.101.0 (4fe83d837 2026-12-22)


Rust is installed now. Great!

To get started you may need to restart your current shell.
This would reload your PATH environment variable to include
Cargo's bin directory ($HOME/.cargo/bin).

To configure your current shell, you need to source the
corresponding env file under $HOME/.cargo.

Consider running the right command for your shell (note the leading DOT):
. "$HOME/.cargo/env" # For sh/ash/dash/pdksh/bash
cargo:rerun-if-env-changed=CC_x86_64-unknown-linux-gnu
CC_x86_64-unknown-linux-gnu = None
cargo:rerun-if-env-changed=CC_x86_64_unknown_linux_gnu
CC_x86_64_unknown_linux_gnu = None
cargo:rerun-if-env-changed=HOST_CC
HOST_CC = None
cargo:rerun-if-env-changed=CC
CC = None
cargo:rerun-if-env-changed=CC_ENABLE_DEBUG_OUTPUT
cargo:rerun-if-env-changed=CPATH
cargo:rerun-if-env-changed=C_INCLUDE_PATH
cargo:rerun-if-env-changed=CPLUS_INCLUDE_PATH
cargo:rerun-if-env-changed=OBJC_INCLUDE_PATH
cargo:rerun-if-env-changed=OBJCPLUS_INCLUDE_PATH
cargo:rerun-if-env-changed=COMPILER_PATH
cargo:rerun-if-env-changed=SOURCE_DATE_EPOCH
cargo:rerun-if-env-changed=GCC_EXEC_PREFIX
cargo:rerun-if-env-changed=CRATE_CC_NO_DEFAULTS
CRATE_CC_NO_DEFAULTS = None
cargo:rerun-if-env-changed=CPPFLAGS
CPPFLAGS = None
cargo:rerun-if-env-changed=HOST_CPPFLAGS
HOST_CPPFLAGS = None
cargo:rerun-if-env-changed=CPPFLAGS_x86_64_unknown_linux_gnu
CPPFLAGS_x86_64_unknown_linux_gnu = None
cargo:rerun-if-env-changed=CPPFLAGS_x86_64-unknown-linux-gnu
CPPFLAGS_x86_64-unknown-linux-gnu = None
cargo:rerun-if-env-changed=CFLAGS
CFLAGS = None
cargo:rerun-if-env-changed=HOST_CFLAGS
HOST_CFLAGS = None
cargo:rerun-if-env-changed=CFLAGS_x86_64_unknown_linux_gnu
CFLAGS_x86_64_unknown_linux_gnu = None
cargo:rerun-if-env-changed=CFLAGS_x86_64-unknown-linux-gnu
CFLAGS_x86_64-unknown-linux-gnu = None
ayyriel@ayyriel-dev:~$ source "$HOME/.cargo/env"
```

#### Pembahasan

<p align="justify">Pada tahap ini Rust dipasang melalui skrip rustup untuk menyediakan kompilator dan Cargo yang dibutuhkan dalam pengembangan program Solana. Skrip tersebut menambahkan berkas eksekusi ke direktori <code>~/.cargo/bin</code> dan memperbarui konfigurasi shell agar perintah <code>cargo</code>, <code>rustc</code>, dan <code>rustup</code> dapat dipanggil dari terminal. Setelah proses selesai, perintah <code>source "$HOME/.cargo/env"</code> dimuat untuk mengaktifkan perubahan <code>PATH</code> pada sesi yang sedang berjalan. Keluaran installer yang menyatakan Rust berhasil dipasang menjadi bukti bahwa prasyarat bahasa pemrograman untuk toolchain Solana sudah tersedia.</p>

---

<p align="justify"><strong><em>2. Node.js versi LTS (24)</em></strong></p>

<p align="justify">diinstall menggunakan fnm dari <a href="https://github.com/Schniz/fnm">https://github.com/Schniz/fnm</a></p>

<p align="center">
  <img src="images/03_Repositori Node_JS.png" width="700">
  <br>
  <em>Gambar 3. Repositori resmi fnm sebagai pengelola versi Node.js.</em>
</p>

```bash
curl -fsSL https://fnm.vercel.app/install | bash
source ~/.bashrc
```

<p align="center">
  <img src="images/04_Install Node_JS.png" width="700">
  <br>
  <em>Gambar 4. Proses instalasi fnm dan pemuatan ulang konfigurasi shell.</em>
</p>

---

<p align="justify">Lalu install Node.js versi LTS (24) menggunakan fnm dengan perintah</p>

```bash
fnm install 24
fnm use 24
```

<p align="center">
  <img src="images/05_Install Node Js dengan fnm.png" width="700">
  <br>
  <em>Gambar 5. Instalasi dan aktivasi Node.js versi 24.24.0 dengan fnm.</em>
</p>

#### Pembahasan

<p align="justify">Node.js versi LTS 24 dipasang melalui <code>fnm</code> setelah pengelola versi tersebut diunduh dan dimuat ke shell. Perintah <code>fnm install 24</code> memasang Node.js <code>v24.24.0</code>, lalu <code>fnm use 24</code> mengaktifkan versi itu untuk sesi terminal yang sedang berjalan. Pemakaian <code>fnm</code> memudahkan pengaturan versi Node.js tanpa mengubah paket sistem, sedangkan Node.js sendiri dibutuhkan oleh alat pengembangan seperti Anchor dan Yarn. Keluaran <code>Using Node v24.24.0</code> menunjukkan bahwa runtime sudah siap dipakai.</p>

---

<p align="justify">Setelah terinstall, install yarn dengan perintah</p>

```bash
npm install -g yarn
```

<p align="center">
  <img src="images/06_Install Yarn.png" width="700">
  <br>
  <em>Gambar 6. Instalasi Yarn secara global menggunakan npm.</em>
</p>

#### Pembahasan

<p align="justify">Yarn dipasang secara global melalui <code>npm install -g yarn</code> untuk menyediakan pengelola paket yang umum digunakan pada proyek JavaScript dan Anchor. Pesan instalasi menunjukkan paket <code>yarn@1.22.22</code> berhasil ditambahkan, meskipun npm menampilkan peringatan mengenai skrip <code>allow-scripts</code>. Peringatan itu tidak menghalangi pemakaian Yarn, tetapi menunjukkan bahwa kebijakan eksekusi skrip instalasi perlu diperhatikan jika dependensi membutuhkannya. Keberadaan Yarn melengkapi kesiapan lingkungan Node.js sebelum masuk ke instalasi Solana.</p>

---

<p align="justify">Setelah itu, install Solana CLI dan konfigurasikan env variable PATH dengan perintah</p>

```bash
sh -c "$(curl -sSfL https://release.anza.xyz/stable/install)"
```

<p align="center">
  <img src="images/07_Install Solana CLI dan konfigurasi env variable PATH.png" width="700">
  <br>
  <em>Gambar 7. Instalasi Solana CLI dan konfigurasi PATH.</em>
</p>

#### Pembahasan

<p align="justify">Solana CLI dipasang dengan skrip instalasi resmi dari Anza yang mengunduh rilis stabil beserta komponen pendukungnya. Skrip tersebut menambahkan jalur biner Solana ke <code>PATH</code>, sehingga perintah seperti <code>solana</code> dan <code>solana-keygen</code> dapat dijalankan langsung dari shell. Proses ini penting karena seluruh interaksi praktikum dengan jaringan Solana, seperti pembuatan wallet dan pengiriman transaksi, dilakukan melalui CLI. Setelah instalasi selesai, versi dan lokasi biner diperiksa untuk memastikan perkakas dapat dipanggil.</p>

---

<p align="justify">Cek isi folder bin dengan perintah</p>

```bash
ls -la ~/.local/share/solana/install/active_release/bin
```

<p align="center">
  <img src="images/08_Cek isi folder bin.png" width="700">
  <br>
  <em>Gambar 8. Daftar biner dalam direktori instalasi Solana CLI.</em>
</p>

#### Pembahasan

<p align="justify">Direktori <code>~/.local/share/solana/install/active_release/bin</code> diperiksa untuk melihat komponen yang terpasang dalam rilis Solana CLI. Daftar berkas memperlihatkan biner utama seperti <code>solana</code>, <code>solana-keygen</code>, <code>solana-test-validator</code>, <code>solana-tokens</code>, <code>cargo-build-sbf</code>, dan <code>agave-install</code>. Keberadaan berkas tersebut menunjukkan bahwa instalasi tidak hanya menyediakan klien, tetapi juga alat untuk membuat keypair, menjalankan validator lokal, dan membangun program on-chain. Pemeriksaan direktori ini menjadi verifikasi tambahan bahwa paket Solana terpasang lengkap.</p>

---

<p align="justify">Cek version Solana</p>

```bash
solana --version
```

<p align="center">
  <img src="images/09_Cek version Solana.png" width="700">
  <br>
  <em>Gambar 9. Hasil pemeriksaan versi Solana CLI.</em>
</p>

#### Pembahasan

<p align="justify">Perintah <code>solana --version</code> dijalankan untuk memastikan Solana CLI dapat dieksekusi dan mengenali versi yang terpasang. Hasilnya menunjukkan <code>solana-cli 4.4.2</code> dengan sumber dan fitur tertentu serta klien <code>Agave</code>. Informasi versi ini penting karena perilaku perintah dan dukungan fitur dapat berbeda antarrilis. Dengan demikian, lingkungan praktikum tercatat menggunakan versi CLI yang spesifik, bukan sekadar anggapan bahwa instalasi berhasil.</p>

---

<p align="justify">Solana juga mengembangkan framework untuk DApp berbasis Solana dengan nama Anchor (<a href="https://www.anchor-lang.com/docs">https://www.anchor-lang.com/docs</a> - <a href="https://github.com/otter-sec/anchor">https://github.com/otter-sec/anchor</a>). Install Anchor berikut ini:</p>

<p align="center">
  <img src="images/10_Install Anchor.png" width="700">
  <br>
  <em>Gambar 10. Instalasi Anchor dan pengelola versi avm.</em>
</p>

#### Pembahasan

<p align="justify">Anchor dipasang menggunakan skrip resmi yang terlebih dahulu mengunduh manifes, kemudian mengambil <code>avm</code> dan rilis Anchor nightly. Installer menempatkan kedua alat di <code>~/.avm/bin</code> dan menambahkan direktori tersebut ke <code>PATH</code> melalui <code>~/.bashrc</code>. Anchor berfungsi sebagai framework untuk membangun dan menguji program Solana, sehingga pemasangannya melengkapi toolchain pengembangan yang akan digunakan pada tahap berikutnya. Keluaran installer yang menampilkan lokasi <code>avm</code> dan <code>anchor</code> menandakan proses pemasangan selesai.</p>

---

<p align="justify">Cek isi folder .avm dengan perintah</p>

```bash
tree .
```

<p align="justify">atau</p>

```bash
ls -la ~/.avm/bin
```

<p align="center">
  <img src="images/11_Cek isi folder avm.png" width="700">
  <br>
  <em>Gambar 11. Struktur direktori dan berkas di dalam ~/.avm.</em>
</p>

#### Pembahasan

<p align="justify">Direktori <code>~/.avm</code> diperiksa untuk mengetahui struktur berkas yang dibuat oleh installer Anchor. Perintah <code>tree .</code> menampilkan folder <code>bin</code> yang berisi <code>anchor</code>, <code>anchor-nightly</code>, <code>avm</code>, dan <code>avm-nightly</code>. Keempat berkas tersebut merupakan biner dan tautan yang dipakai untuk menjalankan Anchor serta mengelola versinya. Struktur ini menunjukkan bahwa <code>avm</code> bertindak sebagai pengelola versi Anchor yang terpisah dari biner Anchor itu sendiri.</p>

---

<p align="justify">Setelah proses instalasi tersebut, Anchor telah terinstall sesuai versi terakhir. Jika ingin mengubah versi, gunakan avm.</p>

```bash
avm
```

<p align="center">
  <img src="images/12_Verifikasi avm.png" width="700">
  <br>
  <em>Gambar 12. Daftar subperintah avm untuk mengelola versi Anchor.</em>
</p>

#### Pembahasan

<p align="justify">Perintah <code>avm</code> dijalankan tanpa argumen untuk memverifikasi bahwa pengelola versi Anchor dapat digunakan. Keluaran yang muncul berupa daftar subperintah seperti <code>use</code>, <code>install</code>, <code>uninstall</code>, <code>list</code>, dan <code>update</code> beserta penjelasan fungsinya. Daftar tersebut memperlihatkan bahwa versi Anchor dapat dipasang, dipilih, atau diperbarui tanpa mengubah alat lain di sistem. Verifikasi ini memastikan penyesuaian versi Anchor dapat dilakukan jika proyek membutuhkan rilis tertentu.</p>

---

<p align="justify">Hasil akhir nya</p>

<p align="center">
  <img src="images/13_Hasil akhir.png" width="700">
  <br>
  <em>Gambar 13. Pemeriksaan versi akhir seluruh komponen toolchain.</em>
</p>

#### Pembahasan

<p align="justify">Beberapa perintah versi dijalankan sekaligus untuk memeriksa kondisi akhir toolchain pengembangan. Hasilnya mencatat <code>rustc 1.101.0</code>, <code>solana-cli 4.1.2</code>, <code>anchor-cli 1.2.2</code>, Node.js <code>v24.24.0</code>, dan Yarn <code>1.22.22</code>. Perbedaan versi Solana CLI dengan pemeriksaan sebelumnya perlu dicatat sebagai kondisi lingkungan saat perintah dijalankan, karena rilis dapat berubah mengikuti pembaruan. Secara keseluruhan, keluaran tersebut menunjukkan bahwa komponen utama telah terpasang dan dapat dipanggil dari terminal.</p>

---

<p align="justify">Untuk wallet, bisa menggunakan Metamask seperti yang telah diinstall pada beberapa pertemuan sebelum ini. Selain itu, jika menginginkan, bisa menggunakan berbagai wallet seperti yang ada pada URL <a href="https://solana.com/solana-wallets">https://solana.com/solana-wallets</a>.</p>

<p align="center">
  <img src="images/14_Web Solana.png" width="700">
  <br>
  <em>Gambar 14. Halaman resmi pilihan wallet Solana.</em>
</p>

#### Pembahasan

<p align="justify">Halaman resmi Solana digunakan untuk melihat pilihan wallet yang dapat dipakai bersama jaringan Solana. Wallet berfungsi menyimpan pasangan kunci kriptografis dan menandatangani transaksi atas nama pengguna tanpa perlu menyerahkan private key kepada pihak lain. Pada praktikum ini, wallet yang dibuat melalui CLI tetap menjadi objek utama, sedangkan halaman web memberi gambaran tentang ekosistem wallet yang tersedia. Pemahaman ini penting karena alamat wallet merupakan identitas publik yang dipakai untuk menerima SOL dan berinteraksi dengan blockchain.</p>

---

<p align="justify">Membuat address wallet Solana. Akan dibuat 2 address:</p>

<p align="justify"><strong><em>Address 1</em></strong></p>

```bash
solana-keygen new --outfile solana-address-01.json
```

<p align="center">
  <img src="images/15_Address 1.png" width="700">
  <br>
  <em>Gambar 15. Pembuatan wallet pertama dan public key yang dihasilkan.</em>
</p>

<p align="justify">Catat BIP39 Passphrase yang digunakan serta seed phrase (ada di bagian bawah - diblok blur),jangan sampai hilang atau lupa dan jangan sampai diketahui orang lain.</p>

#### Pembahasan

<p align="justify">Wallet pertama dibuat dengan <code>solana-keygen new --outfile solana-address-01.json</code>, yang menghasilkan pasangan kunci dan menyimpannya dalam berkas JSON. Keluaran perintah menampilkan public key yang diawali <code>F1v3</code> serta meminta passphrase BIP39, dan pada screenshot passphrase dibiarkan kosong. Seed phrase ditampilkan dalam keadaan tersamar dan harus dicatat karena menjadi cadangan pemulihan wallet. Berkas keypair ini bersifat sensitif, sehingga keberadaannya tidak boleh dibagikan atau dimasukkan ke repositori publik.</p>

---

<p align="justify"><strong><em>Address 2</em></strong></p>

```bash
solana-keygen new --outfile solana-address-02.json
```

<p align="center">
  <img src="images/16_Address 2.png" width="700">
  <br>
  <em>Gambar 16. Pembuatan wallet kedua dan public key yang dihasilkan.</em>
</p>

#### Pembahasan

<p align="justify">Wallet kedua dibuat dengan perintah yang sama dan disimpan pada <code>solana-address-02.json</code>. Hasilnya memperlihatkan public key yang diawali <code>6gEB</code> serta seed phrase yang terpisah dari wallet pertama. Masing-masing wallet memiliki pasangan kunci sendiri, sehingga alamat publik dan kendali atas dana tidak saling bergantung. Dua alamat ini nantinya dipakai untuk menguji transfer dari wallet pertama ke wallet kedua di jaringan Devnet.</p>

---

<p align="justify">Berikut adalah alamat yang dihasilkan</p>

<p align="justify"><em>Address 1 : F1v3..................</em></p>

<p align="justify"><em>Address 2 : 6gEB..................</em></p>

#### Pembahasan

<p align="justify">Alamat publik kedua wallet ditampilkan untuk memastikan pasangan kunci yang dibuat dapat dibaca kembali. README mencatat alamat pertama diawali <code>F1v3</code> dan alamat kedua diawali <code>6gEB</code> dengan bentuk yang disingkat agar tidak menampilkan seluruh nilai. Pemeriksaan ini penting sebelum melanjutkan ke faucet dan transfer, karena alamat yang salah akan mengirim dana ke pihak yang tidak dikenal. Dengan alamat yang sudah terverifikasi, wallet dapat dipakai untuk menerima dan mengirim SOL di Devnet.</p>

---

### 2. Konsensus pada Solana Blockchain

<p align="justify">Solana mampu memproses hingga puluhan ribu transaksi per detik (TPS) dengan biaya yang sangat murah. Kunci utama untuk efisiensi Solana tersebut terletak pada arsitektur konsensus yang merupakan penggabungan antara Proof of Stake (PoS) dan Proof of History (PoH). PoS berfungsi sebagai lapisan keamanan untuk menentukan validator berdasarkan jumlah token yang dipertaruhkan (stake), PoH bertindak sebagai "jam digital kriptografis" yang mencatat urutan waktu dan jalannya setiap transaksi secara berurutan sebelum konsensus PoS dimulai. Dengan adanya pembuktian waktu historis yang terintegrasi ini, para validator di seluruh dunia tidak perlu lagi saling berkomunikasi secara intensif hanya untuk menyepakati kapan sebuah transaksi terjadi, sehingga proses finalisasi data dapat berjalan jauh lebih cepat dan sinkron.</p>

---

### 3. Memperoleh SOL dari Devnet

<p align="justify">Solana mempunya cryptocurrency SOL. SOL akan digunakan untuk keperluan semua transaksi Solana dengan akses publik. Sama halnya dengan Ethereum, Solana juga mempunyai Devnet yang merupakan jaringan untuk keperluan pengembangan dan pengujian aplikasi. Pada Devnet ini, bisa diperoleh SOL versi Devnet (tentu saja tidak laku di mainnet). Berikut adalah langkah untuk mendapatkan SOL di Devnet.</p>

<p align="justify"><strong><em>a. Atur akses Solana ke Devnet</em></strong></p>

```bash
solana config set --url devnet
cat ~/.config/solana/cli/config.yml
```

<p align="center">
  <img src="images/17_Atur akses Solana ke Devnet.png" width="700">
  <br>
  <em>Gambar 17. Konfigurasi Solana CLI untuk mengakses Devnet.</em>
</p>

#### Pembahasan

<p align="justify">Perintah <code>solana config set --url devnet</code> mengarahkan Solana CLI ke endpoint RPC <code>https://api.devnet.solana.com</code>. Berkas konfigurasi di <code>~/.config/solana/cli/config.yml</code> kemudian dibaca dan menunjukkan <code>json_rpc_url</code> serta <code>commitment</code> bernilai <code>confirmed</code>. Pengaturan ini memisahkan pekerjaan pengembangan dari mainnet sehingga transaksi tidak melibatkan aset sungguhan. Konfigurasi juga menunjuk <code>keypair_path</code> ke <code>~/.config/solana/id.json</code>, yang akan dipakai sebagai wallet default.</p>

---

<p align="justify"><strong><em>b. Airdrop dan Cek Saldo</em></strong></p>

<p align="justify">Pada bagian ini, sudah harus tersedia alamat wallet dari Solana (telah dibuat pada dokumen sebelumnya). Kita akan meminta 5 SOL di Devnet. Sebenarnya SOL Devnet bisa diminta dari Solana CLI, tetapi biasanya gagal. Akses ke <a href="https://faucet.solana.com/">https://faucet.solana.com/</a> dan login menggunakan akun GitHub. Setelah itu masukkan alamat wallet serta jumlah yang diinginkan. Pilih 5 SOL untuk jumlah yang diinginkan.</p>

<p align="center">
  <img src="images/18_Login Faucet Solana.png" width="700">
  <br>
  <em>Gambar 18. Halaman login faucet Solana Devnet.</em>
</p>

#### Pembahasan

<p align="justify">Halaman <code>https://faucet.solana.com/</code> dibuka dan pengguna diminta login dengan akun GitHub untuk memperoleh SOL Devnet. Pada halaman airdrop, alamat wallet pertama yang diawali <code>F1v3</code> diisi pada kolom permintaan dengan jumlah 5 SOL. Faucet menampilkan keterangan bahwa akun GitHub telah terhubung dan batas airdrop dinaikkan. Layanan ini dipakai karena permintaan SOL Devnet melalui CLI disebut sering gagal, sehingga faucet web menjadi jalur yang lebih dapat diandalkan.</p>

---

<p align="justify">Kemudian setelah login masukkan wallet. Untuk lebih memudahkan dan memastikan proses, harus ada 1 alamat wallet default. Pada kasus ini, akan digunakan alamat wallet dari file solana-address-01.json sebagai alamat wallet default. Copy-kan file solana-address-01.json ke ~/.config/solana/id.json. Secara default, alamat tersebut akan menjadi alamat default.</p>

<p align="center">
  <img src="images/19_Airdrop Saldo.png" width="700">
  <br>
  <em>Gambar 19. Formulir permintaan airdrop 5 SOL untuk wallet pertama.</em>
</p>

#### Pembahasan

<p align="justify">Wallet pertama dijadikan wallet default dengan menyalin <code>solana-address-01.json</code> ke <code>~/.config/solana/id.json</code>. Langkah ini membuat perintah Solana CLI yang membutuhkan signer memakai alamat pertama secara otomatis. Setelah itu, halaman faucet menampilkan alamat pertama terisi pada formulir permintaan airdrop. Penyalinan berkas dilakukan di lingkungan lokal pengguna, sehingga private key tetap berada di mesin sendiri.</p>

---

<p align="justify">Periksa hasilnya:</p>

```bash
solana balance <Masukkan Wallet Address pertama>
```

<p align="center">
  <img src="images/20_Cek Saldo.png" width="700">
  <br>
  <em>Gambar 20. Hasil pemeriksaan saldo wallet pertama sebesar 10 SOL.</em>
</p>

#### Pembahasan

<p align="justify">Saldo wallet pertama diperiksa menggunakan <code>solana balance</code> dengan alamat wallet pertama sebagai target. Keluaran perintah menunjukkan <code>10 SOL</code>, yang berarti saldo Devnet sudah tersedia dan wallet dapat dipakai untuk transaksi. Jumlah ini lebih besar dari satu permintaan 5 SOL pada formulir faucet, sehingga pencatatan saldo aktual lebih penting daripada berpegang pada angka permintaan saja. Ketersediaan saldo memastikan tahap transfer tidak akan gagal karena kekurangan dana untuk nilai transfer dan biaya transaksi.</p>

---

### 4. Alur Konsensus pada Solana Blockchain

<p align="justify">Konsensus di Solana merupakan kombinasi Proof of History (PoH) dan Proof of Stake (PoS). PoH berfungsi mengatur urutan transaksi dan slot secara kriptografis, sedangkan PoS menentukan validator yang menjadi leader serta memberikan mekanisme voting untuk mencapai kesepakatan. Konsensus tercapai ketika hasil urutan PoH divalidasi dan disetujui melalui voting PoS hingga status finalized.</p>

<p align="justify"><strong><em>1. Transfer SOL</em></strong></p>

<p align="justify">Alamat wallet bisa menerima transfer. Secara default, jika alamat wallet tujuan belum ada isinya, maka Solana CLI akan menolak mengirimkan ke alamat wallet tujuan tersebut. Jika ingin tetap mengirimkan, gunakan parameter <code>--allow-unfunded-recipient</code>.</p>

```bash
solana transfer <Address Wallet kedua> 0.5 --allow-unfunded-recipient
```

<p align="center">
  <img src="images/21_SOL Wallet Kedua.png" width="700">
  <br>
  <em>Gambar 21. Perintah transfer 0,5 SOL dan signature transaksi.</em>
</p>

#### Pembahasan

<p align="justify">Transfer dilakukan dengan <code>solana transfer &lt;alamat-wallet-kedua&gt; 0.5 --allow-unfunded-recipient</code> untuk mengirim 0,5 SOL dari wallet default ke wallet kedua. Opsi <code>--allow-unfunded-recipient</code> diperlukan karena alamat tujuan belum memiliki saldo atau data akun, sehingga tanpa opsi itu CLI dapat menolak transaksi. Perintah menghasilkan signature transaksi yang diawali <code>3i2HYB</code> dan menjadi identitas transaksi di jaringan. Signature tersebut kemudian dipakai untuk memeriksa saldo tujuan dan status finalisasi transaksi.</p>

---

<p align="justify">Hasilnya</p>

```bash
solana balance <Address Wallet Kedua>
```

<p align="center">
  <img src="images/22_Cek Saldo Wallet Kedua.png" width="700">
  <br>
  <em>Gambar 22. Hasil pemeriksaan saldo wallet kedua sebesar 0,5 SOL.</em>
</p>

#### Pembahasan

<p align="justify">Saldo wallet kedua diperiksa setelah transfer untuk memastikan dana benar-benar diterima. Hasil <code>solana balance</code> pada alamat tujuan menunjukkan <code>0.5 SOL</code>, sesuai nilai yang dikirim dari wallet pertama. Kesesuaian ini memperlihatkan bahwa transaksi berhasil mengubah state akun di Devnet. Pemeriksaan saldo menjadi bukti sederhana sebelum status transaksi diverifikasi lebih lanjut melalui slot dan explorer.</p>

---

<p align="justify"><strong><em>2. PoH</em></strong></p>

```bash
solana slot
```

<p align="center">
  <img src="images/23_Cek nomor slot PoH.png" width="700">
  <br>
  <em>Gambar 23. Nomor slot PoH terkini dari perintah solana slot.</em>
</p>

#### Pembahasan

<p align="justify">Perintah <code>solana slot</code> menampilkan nomor slot terkini pada jaringan Devnet, yaitu <code>539090464</code>. Slot merupakan interval waktu yang dipakai untuk mengurutkan transaksi dan menjadi dasar penentuan leader pada Solana. Nomor ini kemudian dijadikan acuan untuk mengambil detail blok pada tahap berikutnya. Dengan membaca slot dari CLI, pengguna dapat melihat posisi jaringan pada saat praktikum tanpa harus membuka explorer.</p>

---

<p align="justify"><strong><em>3. Tampilkan Detail dari Slot</em></strong></p>

<p align="justify">Karena menggunakan perintah solana block error, di alihkan menggunakan block.json:</p>

```bash
curl -s https://api.devnet.solana.com -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","id":1,"method":"getBlock","params":[539090464,{"encoding":"json","maxSupportedTransactionVersion":1}]}' -o block.json
python3 - << 'EOF'
import json, datetime
d = json.load(open("block.json"))["result"]
print("Slot: 539090464")
print("Parent Slot:", d["parentSlot"])
print("Blockhash:", d["blockhash"])
print("Previous Blockhash:", d["previousBlockhash"])
t = datetime.datetime.fromtimestamp(d["blockTime"], datetime.timezone(datetime.timedelta(hours=7)))
print("Block Time:", t.isoformat())
print("Block Height:", d["blockHeight"])
print("Rewards:")
print(f"  {'Address':<44} {'Type':<8} Amount")
tot = 0
for r in d.get("rewards", []):
    sol = r["lamports"] / 1e9
    tot += sol
    print(f"  {r['pubkey']:<44} {r['rewardType'].lower():<8} ◎{sol:.7f}")
print(f"Total Rewards: ◎{tot:.7f}")
if d.get("transactions"):
    tx = d["transactions"][0]
    m = tx["transaction"]["message"]
    print("Transaction 0:")
    print("  Version:", tx.get("version", "legacy"))
    print("  Recent Blockhash:", m["recentBlockhash"])
    print("  Signature 0:", tx["transaction"]["signatures"][0])
    for i, k in enumerate(m["accountKeys"][:3]):
        print(f"  Account {i}: {k}")
    status = "Ok" if tx["meta"]["err"] is None else tx["meta"]["err"]
    print("  Status:", status)
    print(f"  Fee: ◎{tx['meta']['fee']/1e9:.6f}")
EOF
```

<p align="center">
  <img src="images/24_Tampilkan Detail dari Slot.png" width="700">
  <br>
  <em>Gambar 24. Pengambilan detail slot melalui RPC getBlock dan pengolahan block.json.</em>
</p>

#### Pembahasan

<p align="justify">Karena perintah <code>solana block</code> mengalami kendala, detail blok diambil melalui RPC <code>getBlock</code> dengan parameter slot <code>539090464</code> dan hasilnya disimpan ke <code>block.json</code>. Skrip Python membuka berkas JSON tersebut, lalu mencetak nomor slot, parent slot, hash blok, waktu blok, tinggi blok, reward, dan transaksi pertama. Langkah ini menunjukkan cara mengakses data blok mentah melalui endpoint JSON-RPC ketika perintah CLI tidak memberikan hasil yang diharapkan. Berkas <code>block.json</code> menjadi bukti data yang dianalisis pada pembahasan berikutnya.</p>

---

<p align="justify">Hasil Detail dari Slot</p>

<p align="center">
  <img src="images/25_Detail dari Slot.png" width="700">
  <br>
  <em>Gambar 25. Detail slot 539090464, reward, dan transaksi pertama.</em>
</p>

#### Pembahasan

<p align="justify">Keluaran pengolahan <code>block.json</code> menampilkan slot <code>539090464</code>, parent slot <code>539090463</code>, blockhash <code>HAXe3F61dFS1psnXHT829oS8Nq2yY2HesszkRm6USQRZ</code>, dan previous blockhash <code>2DikHZnmYA8LVVMmpfxU9v9cNY3pQx1bVi9DTGTxsjP5</code> yang menghubungkan blok dengan blok sebelumnya. Waktu blok tercatat <code>2026-12-31T18:12:31+07:00</code> dengan tinggi blok <code>526015319</code>, sedangkan reward blok sebesar <code>0.0000938 SOL</code> diberikan kepada alamat validator. Transaksi pertama yang ditampilkan memiliki status <code>Ok</code>, fee <code>0.000005 SOL</code>, dan signature tersendiri. Data ini menunjukkan bahwa satu slot dapat memuat transaksi yang sudah dieksekusi dan tercatat dalam blok.</p>

---

<p align="justify"><strong><em>4. Menampilkan Validators</em></strong></p>

<p align="justify">Untuk menampilkan validators gunakan perintah</p>

```bash
solana validators
```

<p align="center">
  <img src="images/26_Menampilkan Validators.png" width="700">
  <br>
  <em>Gambar 26. Daftar validator aktif dan ringkasan stake pada Devnet.</em>
</p>

<p align="justify">Lihat Active Stake. Bagian tersebut menunjukkan stake yang dimiliki validator. Semakin besar stake, semakin berpengaruh validator tersebut.</p>

#### Pembahasan

<p align="justify">Perintah <code>solana validators</code> menampilkan daftar validator yang aktif beserta vote account, commission, last vote, root slot, skip rate, credits, versi klien, dan active stake. Ringkasan di bagian bawah menunjukkan active stake sekitar 166,1 juta SOL atau 99,86 persen, sementara delinquent stake tercatat sekitar 240,8 ribu SOL atau 0,14 persen. Data tersebut memperlihatkan bahwa sebagian besar stake berada pada validator yang aktif mengikuti konsensus. Semakin besar active stake, semakin besar pengaruh validator dalam pemilihan leader dan voting.</p>

---

<p align="justify">Tampilkan leader dari validator yang akan menuliskan blok dengan perintah</p>

```bash
solana leader-schedule | grep 539090464
```

<p align="center">
  <img src="images/27_Tampilkan Validators.png" width="700">
  <br>
  <em>Gambar 27. Leader untuk slot 539090464 berdasarkan leader schedule.</em>
</p>

#### Pembahasan

<p align="justify">Leader schedule difilter dengan <code>grep 539090464</code> untuk mengetahui validator yang bertugas membuat blok pada slot yang sedang diamati. Hasilnya memasangkan slot <code>539090464</code> dengan alamat <code>dv4ACNkpYPcE3aKmYDqZm9G5EB3J4MRoeE7WNDRBVJB</code>. Alamat ini juga muncul pada data reward blok, sehingga dapat dipastikan validator tersebut memang menerima reward untuk slot tersebut. Pencocokan ini memperlihatkan bahwa jadwal leader menentukan pihak yang berwenang mengusulkan blok pada slot tertentu.</p>

---

<p align="justify">Pada daftar validators, terdapat kolom Vote Account. Account tersebut merupakan account yang ikut voting. Untuk mengetahui lebih detail dari account yang vote, gunakan:</p>

```bash
curl -s https://api.devnet.solana.com -X POST -H "Content-Type: application/json" -d '{
  "jsonrpc":"2.0",
  "id":1,
  "method":"getVoteAccounts"
}' | python3 -m json.tool | head -n 45
```

<p align="center">
  <img src="images/28_Detail account yang vote.png" width="700">
  <br>
  <em>Gambar 28. Permintaan data vote account melalui RPC getVoteAccounts.</em>
</p>

#### Pembahasan

<p align="justify">Data voting diambil melalui RPC <code>getVoteAccounts</code> ke endpoint Devnet, lalu keluaran JSON diformat dengan <code>python3 -m json.tool</code> dan dibatasi 45 baris pertama. Respons berisi objek <code>current</code> dengan informasi <code>activatedStake</code>, <code>commission</code>, <code>epochCredits</code>, <code>lastVote</code>, <code>nodePubkey</code>, <code>rootSlot</code>, dan <code>votePubkey</code>. Kolom-kolom tersebut menunjukkan bahwa vote account menyimpan bukti partisipasi validator dalam pemungutan suara. Dengan cara ini, pengguna dapat memeriksa aktivitas voting tanpa bergantung pada tampilan ringkas <code>solana validators</code>.</p>

---

<p align="justify">Jika diformat dengan baik, terdapat beberapa data yang bisa digunakan untuk membuktikan bahwa telah terjadi voting (lastVote):</p>

<p align="center">
  <img src="images/29_Bukti telah terjadi Lastvote.png" width="700">
  <br>
  <em>Gambar 29. Data lastVote, rootSlot, dan epochCredits sebagai bukti voting.</em>
</p>

#### Pembahasan

<p align="justify">Screenshot respons JSON memperlihatkan <code>lastVote: 539096459</code> dan <code>rootSlot: 539096459</code> untuk vote account yang ditampilkan. Nilai <code>epochCredits</code> juga memuat beberapa pasangan epoch dan credits, yang menandakan validator telah memberikan suara pada epoch sebelumnya. Data ini menjadi bukti bahwa voting benar-benar terjadi dan menjadi dasar penentuan kesepakatan pada jaringan. <code>lastVote</code> dan <code>rootSlot</code> yang sama menunjukkan posisi vote terakhir sekaligus akar yang dianggap sudah final oleh validator tersebut.</p>

---

<p align="justify"><strong><em>5. Periksa Hasil Akhir Proses</em></strong></p>

<p align="justify">Untuk memeriksa hasil akhir proses dapat menggunakan perintah</p>

```bash
solana confirm 3i2HYB9i8WkobWrNNqT7u57frCY1KGXpVXHZ62tRF2PQmHR9DHK1ZXPPwHZJ4h8FQv2fgZiuqkecH3NG89Uyh3Rj
```

<p align="center">
  <img src="images/30_Hasil Akhir Proses.png" width="700">
  <br>
  <em>Gambar 30. Status transaksi Finalized dari perintah solana confirm.</em>
</p>

#### Pembahasan

<p align="justify">Signature transaksi transfer diverifikasi dengan <code>solana confirm</code> untuk mengetahui apakah transaksi sudah mencapai status final. Keluaran yang muncul adalah <code>Finalized</code>, yang berarti transaksi telah melewati proses voting dan tidak lagi berada pada tahap konfirmasi awal. Status ini menunjukkan konsensus Solana telah menerima transaksi dan menuliskannya ke dalam blok. Dengan demikian, transfer 0,5 SOL dapat dianggap selesai dari sisi jaringan.</p>

---

<p align="justify">Hasil tersebut juga bisa dilihat dari Web pada URL <a href="https://explorer.solana.com">https://explorer.solana.com</a>. Jika pada posisi kanan tertulis selain Devnet, ubah ke Devnet dengan klik pada tombol tulisan tersebut dan kemudian pilih Devnet. Isikan signature dari transaksi di atas ke bagian Search. Setelah transaksi dengan signature tersebut ditemukan, tampilkan:</p>

<p align="center">
  <img src="images/31_Cek Status Transaksi.png" width="700">
  <br>
  <em>Gambar 31. Status transaksi Finalized (MAX Confirmations) di Solana Explorer.</em>
</p>

<p align="justify">Pada Confirmation tertulis Finalized (MAX Confirmations). Hal ini menunjukkan bahwa transaksi telah selesai diproses dan dituliskan ke blok. Finalized berarti konsensus telah dicapai dan transaksi ditulis ke blok.</p>

#### Pembahasan

<p align="justify">Transaksi yang sama diperiksa melalui Solana Explorer pada jaringan Devnet untuk memperoleh tampilan status yang lebih lengkap. Halaman explorer menampilkan status <code>Success</code>, konfirmasi <code>Finalized (MAX Confirmations)</code>, fee sebesar <code>0.000005 SOL</code>, slot <code>539,066,095</code>, dan signature transaksi yang sesuai. Waktu transaksi tercatat <code>Dec 31, 2026 at 09:35:18 UTC</code>, sementara biaya transaksi dan konsumsi compute unit juga ditampilkan. Hasil ini memperkuat bukti dari CLI bahwa transaksi telah finalized dan tercatat secara permanen di blockchain.</p>

---

## 📋 Tugas

<p align="justify">Modul Praktikum Minggu 13 tidak memuat pertanyaan tugas terpisah. Seluruh instruksi praktikum mengarah pada instalasi lingkungan, pembuatan wallet, transfer SOL di Devnet, dan pengamatan konsensus melalui slot serta validator. Karena itu, tidak ada jawaban tambahan yang disusun di luar tahapan tersebut.</p>

---

## 📝 Kesimpulan

<p align="justify">Praktikum Minggu 13 membahas penyiapan lingkungan pengembangan Solana, pembuatan dua wallet, penggunaan Devnet, transfer SOL, serta pengamatan proses konsensus melalui CLI, RPC, dan explorer. Lingkungan kerja disiapkan dengan Rust, Node.js, Yarn, Solana CLI, dan Anchor, lalu wallet pertama diisi SOL melalui faucet dan dipakai untuk mengirim 0,5 SOL ke wallet kedua. Transaksi tersebut menghasilkan signature yang dapat diperiksa hingga berstatus <code>Finalized</code>, baik melalui <code>solana confirm</code> maupun Solana Explorer. Dari pengamatan slot, blok, validator, leader schedule, dan vote account, praktikum memperlihatkan bagaimana PoH mengurutkan transaksi dan PoS menentukan validator serta voting. Aktivitas ini menunjukkan penerapan konsep sistem terdistribusi terdesentralisasi, yaitu node mencapai kesepakatan atas urutan dan keabsahan transaksi tanpa otoritas pusat.</p>

---

## 🗒️ Referensi

<p align="justify">Anchor. (n.d.). <em>Anchor documentation</em>. <a href="https://www.anchor-lang.com/docs">https://www.anchor-lang.com/docs</a></p>

<p align="justify">OpenJS Foundation. (n.d.). <em>Node.js</em>. <a href="https://nodejs.org/en">https://nodejs.org/en</a></p>

<p align="justify">Rust Foundation. (n.d.). <em>Install Rust</em>. <a href="https://www.rust-lang.org/tools/install">https://www.rust-lang.org/tools/install</a></p>

<p align="justify">Schniz, G. (n.d.). <em>fnm: Fast Node Manager</em> [Computer software]. GitHub. <a href="https://github.com/Schniz/fnm">https://github.com/Schniz/fnm</a></p>

<p align="justify">Solana Foundation. (n.d.-a). <em>Clusters</em>. <a href="https://solana.com/docs/core/clusters">https://solana.com/docs/core/clusters</a></p>

<p align="justify">Solana Foundation. (n.d.-b). <em>Solana documentation</em>. <a href="https://solana.com/docs/intro">https://solana.com/docs/intro</a></p>

<p align="justify">Solana Foundation. (n.d.-c). <em>Solana Explorer</em>. <a href="https://explorer.solana.com/">https://explorer.solana.com/</a></p>

<p align="justify">Solana Foundation. (n.d.-d). <em>Solana faucet</em>. <a href="https://faucet.solana.com/">https://faucet.solana.com/</a></p>

<p align="justify">Yakovenko, A. (2019). <em>Solana: A new architecture for a high performance blockchain v0.8.13</em>. Solana Labs. <a href="https://solana.com/solana-whitepaper.pdf">https://solana.com/solana-whitepaper.pdf</a></p>

<p align="justify">Yarn. (n.d.). <em>Yarn</em>. <a href="https://yarnpkg.com/">https://yarnpkg.com/</a></p>
