# Praktikum Minggu 13 - Konsensus pada Blockchain

<p align="justify"><strong>Mata Kuliah:</strong> Praktikum Sistem Terdistribusi dan Terdesentralisasi</p>

<p align="justify"><strong>Topik:</strong> Konsensus pada Blockchain</p>

---

## 🎯 Tujuan Praktikum

---

## 📚 Dasar Teori

---

## ⏩ Pembahasan Praktikum

### 0. Pengantar

Solana merupakan platform blockchain yang dikenal mempunyai kinerja tinggi. Solana dirancang khusus untuk mengatasi masalah skalabilitas tanpa mengorbankan keamanan atau desentralisasi. Berbeda dengan blockchain tradisional seperti Bitcoin atau Ethereum yang membutuhkan waktu belasan detik hingga beberapa menit untuk memproses blok, Solana mampu memproses hingga puluhan ribu transaksi per detik (TPS) dengan biaya yang sangat murah. Keunggulan kecepatan ini membuat Solana menjadi blockchain L1 yang ideal untuk aplikasi terdesentralisasi (dApps), decentralized finance (DeFi), dan pasar NFT berskala global yang membutuhkan respons jaringan secara instan.

Solana juga mempunyai Solana Permissioned Environments (SPE). SPE adalah instan privat yang disesuaikan dari Solana Virtual Machine (SVM) dan dirancang untuk digunakan secara khusus di dalam ruang lingkup organisasi. SPE menyediakan infrastruktur blockchain Solana tetapi dengan kendali penuh atas validasi, akses jaringan, biaya transaksi, dan tata kelola. Ini hal yang menarik karena selain bisa digunakan untuk publik, Solana juga bisa digunakan untuk level enterprise.

---

### 1. Instalasi dan Persiapan

Untuk mulai menggunakan Solana, kita akan melakukan instalasi software Solana, khususnya yang digunakan untuk pengembangan aplikasi. Beberapa prasyarat yang harus diinstall terlebih
dahulu adalah:

**_1. Rust:_**

untuk menginstall nya dapat melalui https://rust-lang.org/tools/install/

<img src="images/01_Web Install Rust.png" width="700">

Kemudian Install Rust dengan perintah

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"
```

<img src="images/02_Install Rust.png" width="700">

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

---

**_2. Node.js versi LTS (24)_**

diinstall menggunakan fnm dari https://github.com/Schniz/fnm

<img src="images/03_Repositori Node_JS.png" width="700">

```bash
curl -fsSL https://fnm.vercel.app/install | bash
source ~/.bashrc
```

<img src="images/04_Install Node_JS.png" width="700">

---

Lalu install Node.js versi LTS (24) menggunakan fnm dengan perintah

```bash
fnm install 24
fnm use 24
```

<img src="images/05_Install Node Js dengan fnm.png" width="700">

#### Pembahasan

---

Setelah terinstall, install yarn dengan perintah

```bash
npm install -g yarn
```

<img src="images/06_Install Yarn.png" width="700">

#### Pembahasan

---

Setelah itu, install Solana CLI dan konfigurasikan env variable PATH dengan perintah

```bash
sh -c "$(curl -sSfL https://release.anza.xyz/stable/install)"
```

<img src="images/07_Install Solana CLI dan konfigurasi env variable PATH.png" width="700">

#### Pembahasan

---

Cek isi folder bin dengan perintah

```bash
ls -la ~/.local/share/solana/install/active_release/bin
```

<img src="images/08_Cek isi folder bin.png" width="700">

#### Pembahasan

---

Cek version Solana

```bash
solana --version
```

<img src="images/09_Cek version Solana.png" width="700">

#### Pembahasan

---

Solana juga mengembangkan framework untuk DApp berbasis Solana dengan nama Anchor (https://www.anchor-lang.com/docs - https://github.com/otter-sec/anchor). Install Anchor berikut ini:

<img src="images/10_Install Anchor.png" width="700">

#### Pembahasan

---

Cek isi folder .avm dengan perintah

```bash
tree .
```

atau

```bash
ls -la ~/.avm/bin
```

<img src="images/11_Cek isi folder avm.png" width="700">

#### Pembahasan

---

Setelah proses instalasi tersebut, Anchor telah terinstall sesuai versi terakhir. Jika ingin mengubah versi, gunakan avm.

```bash
avm
```

<img src="images/12_Verifikasi avm.png" width="700">

#### Pembahasan

---

Hasil akhir nya

<img src="images/13_Hasil akhir.png" width="700">

#### Pembahasan

---

Untuk wallet, bisa menggunakan Metamask seperti yang telah diinstall pada beberapa pertemuan sebelum ini. Selain itu, jika menginginkan, bisa menggunakan berbagai wallet seperti yang ada pada URL https://solana.com/solana-wallets.

<img src="images/14_Web Solana.png" width="700">

#### Pembahasan

---

Membuat address wallet Solana. Akan dibuat 2 address:

**_Address 1_**

```bash
solana-keygen new --outfile solana-address-01.json
```

<img src="images/15_Address 1.png" width="700">

Catat BIP39 Passphrase yang digunakan serta seed phrase (ada di bagian bawah - diblok blur),jangan sampai hilang atau lupa dan jangan sampai diketahui orang lain.

#### Pembahasan

---

**_Address 2_**

```bash
solana-keygen new --outfile solana-address-02.json
```

<img src="images/16_Address 2.png" width="700">

#### Pembahasan

---

Berikut adalah alamat yang dihasilkan

_Address 1 : F1v3.................._

_Address 2 : 6gEB.................._

#### Pembahasan

---

### 2. Konsensus pada Solana Blockchain

Solana mampu memproses hingga puluhan ribu transaksi per detik (TPS) dengan biaya yang sangat murah. Kunci utama untuk efisiensi Solana tersebut terletak pada arsitektur konsensus yang merupakan penggabungan antara Proof of Stake (PoS) dan Proof of History (PoH). PoS berfungsi sebagai lapisan keamanan untuk menentukan validator berdasarkan jumlah token yang dipertaruhkan (stake), PoH bertindak sebagai "jam digital kriptografis" yang mencatat urutan waktu dan jalannya setiap transaksi secara berurutan sebelum konsensus PoS dimulai. Dengan adanya pembuktian waktu historis yang terintegrasi ini, para validator di seluruh dunia tidak perlu lagi saling berkomunikasi secara intensif hanya untuk menyepakati kapan sebuah transaksi terjadi, sehingga proses finalisasi data dapat berjalan jauh lebih cepat dan sinkron.

---

### 3. Memperoleh SQL dari Devnet

Solana mempunya cryptocurrency SOL. SOL akan digunakan untuk keperluan semua transaksi Solana dengan akses publik. Sama halnya dengan Ethereum, Solana juga mempunyai Devnet yang merupakan jaringan untuk keperluan pengembangan dan pengujian aplikasi. Pada Devnet ini, bisa diperoleh SOL versi Devnet (tentu saja tidak laku di mainnet). Berikut adalah langkah untuk mendapatkan SOL di Devnet.

**_a. Atur akses Solana ke Devnet_**

```bash
solana config set --url devnet
cat ~/.config/solana/cli/config.yml
```

<img src="images/17_Atur akses Solana ke Devnet.png" width="700">

#### Pembahasan

---

**_b. Airdrop dan Cek Saldo_**

Pada bagian ini, sudah harus tersedia alamat wallet dari Solana (telah dibuat pada dokumen sebelumnya). Kita akan meminta 5 SOL di Devnet. Sebenarnya SOL Devnet bisa diminta dari Solana CLI, tetapi biasanya gagal. Akses ke https://faucet.solana.com/ dan login menggunakan akun GitHub. Setelah itu masukkan alamat wallet serta jumlah yang diinginkan. Pilih 5 SOL untuk jumlah yang diinginkan.

<img src="images/18_Login Faucet Solana.png" width="700">

#### Pembahasan

---

Kemudian setelah login masukkan wallet. Untuk lebih memudahkan dan memastikan proses, harus ada 1 alamat wallet default. Pada kasus ini, akan digunakan alamat wallet dari file solana-address-01.json sebagai alamat wallet default. Copy-kan file solana-address-01.json ke ~/.config/solana/id.json. Secara default, alamat tersebut akan menjadi alamat default.

<img src="images/19_Airdrop Saldo.png" width="700">

#### Pembahasan

---

Periksa hasilnya:

```bash
solana balance <Masukkan Wallet Address pertama>
```

<img src="images/20_Cek Saldo.png" width="700">

#### Pembahasan

---

### 4. Alur Konsensus pada Solana Blockchain

Konsensus di Solana merupakan kombinasi Proof of History (PoH) dan Proof of Stake (PoS). PoH berfungsi mengatur urutan transaksi dan slot secara kriptografis, sedangkan PoS menentukan validator yang menjadi leader serta memberikan mekanisme voting untuk mencapai kesepakatan. Konsensus tercapai ketika hasil urutan PoH divalidasi dan disetujui melalui voting PoS hingga status finalized.

**_1. Transfer SOL_**

Alamat wallet bisa menerima transfer. Secara default, jika alamat wallet tujuan belum ada isinya, maka Solana CLI akan menolak mengirimkan ke alamat wallet tujuan tersebut. Jika ingin tetap mengirimkan, gunakan parameter –allow-unfunded-recipient.

```bash
solana transfer <Address Wallet kedua> 0.5 --allow-unfunded-recipient
```

<img src="images/21_SOL Wallet Kedua.png" width="700">

#### Pembahasan

---

Hasilnya

```bash
solana balance <Address Wallet Kedua>
```

<img src="images/22_Cek Saldo Wallet Kedua.png" width="700">

#### Pembahasan

---

**_2. PoH_**

```bash
solana slot
```

<img src="images/23_Cek nomor slot PoH.png" width="700">

#### Pembahasan

---

**_3. Tampilkan Detail dari Slot_**

Karena menggunakan perintah solana block error, di alihkan menggunakan block.json:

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

<img src="images/24_Tampilkan Detail dari Slot.png" width="700">

#### Pembahasan

---

Hasil Detail dari Slot

<img src="images/25_Detail dari Slot.png" width="700">

#### Pembahasan

---

**_4. Menampilkan Validators_**

Untuk menampilkan validators gunakan perintah

```bash
solana validators
```

<img src="images/26_Menampilkan Validators.png" width="700">

Lihat Active Stake. Bagian tersebut menunjukkan stake yang dimiliki validator. Semakin besar stake, semakin berpengaruh validator tersebut.

#### Pembahasan

---

Tampilkan leader dari validator yang akan menuliskan blog dengan perintah

```bash
solana leader-schedule | grep 539090464
```

<img src="images/27_Tampilkan Validators.png" width="700">

#### Pembahasan

---

Pada daftar validators, terdapat kolom Vote Account. Account tersebut merupakan account yang ikut voting. Untuk mengetahui lebih detail dari account yang vote, gunakan:

```bash
curl -s https://api.devnet.solana.com -X POST -H "Content-Type: application/json" -d '{
  "jsonrpc":"2.0",
  "id":1,
  "method":"getVoteAccounts"
}' | python3 -m json.tool | head -n 45
```

<img src="images/28_Detail account yang vote.png" width="700">

#### Pembahasan

---

Jika diformat dengan baik, terdapat beberapa data yang bisa digunakan untuk membuktikan bahwa telah terjadi voting (lastVote):

<img src="images/29_Bukti telah terjadi Lastvote.png" width="700">

#### Pembahasan

---

**_5. Periksa Hasil Akhir Proses_**

Untuk memeriksa hasil akhir proses dapat menggunakan perintah

```bash
solana confirm 3i2HYB9i8WkobWrNNqT7u57frCY1KGXpVXHZ62tRF2PQmHR9DHK1ZXPPwHZJ4h8FQv2fgZiuqkecH3NG89Uyh3Rj
```

<img src="images/30_Hasil Akhir Proses.png" width="700">

#### Pembahasan

---

Hasil tersebut juga bisa dilihat dari Web pada URL https://explorer.solana.com. JIka pada posisi kanan tertulis selain Devnet, ubah ke Devnet dengan klik pada tombol tulisan tersebut dan kemudian pilih Devnet. Isikan signature dari transaksi di atas ke bagian Search. Setelah transaksi dengan signature tersebut ditemukan, tampilkan:

<img src="images/31_Cek Status Transaksi.png" width="700">

Pada Confirmation tertulis Finalized (MAX Confirmations). Hal ini menunjukkan bahwa transaksi telah selesai diproses dan dituliskan ke blok. Finalized berarti konsensus telah dicapai dan transaksi ditulis ke blok.

#### Pembahasan

---

## 📝 Kesimpulan

---

## 🗒️ Referensi
