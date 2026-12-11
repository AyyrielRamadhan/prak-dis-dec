# Praktikum Minggu 11 - Sistem Terdesentralisasi, Blockchain dan Web 3.0

<p align="justify"><strong>Mata Kuliah:</strong> Praktikum Sistem Terdistribusi dan Terdesentralisasi</p>

<p align="justify"><strong>Topik:</strong> Sistem Terdesentralisasi, Blockchain dan Web 3.0</p>

---

## 🎯 Tujuan Praktikum

---

## 📚 Dasar Teori

---

## ⏩ Pembahasan Praktikum

### 0. Pengantar

1. **Sistem terdesentralisasi** : merupakan arsitektur yang mendelegasikan kontrol dan pengambilan keputusan ke sekumpulan node yang saling terhubung, bukan ke otoritas pusat tunggal. Jadi, sistem terdesentralisasi merupakan konsep abstrak suatu domain pengetahuan tertentu.

2. **Blockchain** : merupakan salah satu teknologi yang digunakan untuk mengimplementasikan dan merealisasikan sistem terdesentralisasi. Sistem terdesentralisasi tidak identik dengan hanya blockchain. Blockchain hanya merupakan salah satu teknologi untuk merealisasikan sistem yang terdesentralisasi. Selain blockchain, masih ada lainnya lagi (misalnya: jaringan P2P, Holochain, dan lain-lain).

3. **Web 3.0** : suatu visi dalam ruang lingkup sistem terdesentralisasi untuk Internet. Pada visi Web 3.0 ini, evolusi internet sudah memasuki generasi ketiga yang berfokus pada sistem terdesentralisasi, transparansi, dan kontrol penuh pengguna atas data pribadi. Hal ini berbeda dari Web 2.0 yang dikuasai perusahaan teknologi besar, Web 3.0 memanfaatkan teknologi yang mengimplementasikan sistem terdesentralisasi untuk pencapaian visinya.

---

### 1. Cara Kerja Blockchain

```python
import hashlib
text = "UTDI"
hash_object = hashlib.sha256(text.encode('utf-8'))
hex_dig = hash_object.hexdigest()
print(f"SHA-256 Hash: {hex_dig}")
```

Kemudian dilanjutkan dengan mengetik:

```python
text = "Fakultas Teknologi Informasi"
hash_object = hashlib.sha256(text.encode('utf-8'))
hex_dig = hash_object.hexdigest()
print(f"SHA-256 Hash: {hex_dig}")
```

<img src="images/01_Membuat_Hash.png" width="700">

#### Pembahasan

---

### Tugas 1

Kerjakan potongan script di atas dan buatlah simpulan terkait dengan hasil proses hash!

#### Pembahasan

Berdasarkan hasil eksekusi kode hashing SHA-256 di atas, algoritma menghasilkan string heksadesimal sepanjang tepat 64 karakter (256 bit) untuk setiap teks masukan meskipun jumlah karakternya berbeda jauh, seperti pada kata "UTDI" (4 karakter) dan "Fakultas Teknologi Informasi" (28 karakter). Proses ini bersifat deterministik karena masukan teks yang sama persis akan selalu menghasilkan nilai hash identik setiap kali dijalankan. Selain itu, perubahan satu huruf atau spasi saja pada teks asal akan mengubah keseluruhan susunan hash secara drastis, dan nilai keluarannya tidak dapat dikembalikan ke bentuk teks semula sehingga aman untuk menjaga integritas data pada setiap blok blockchain.

---

Selanjutnya membuat blockchain kita sendiri. Blockchain ini diberi nama UtdiBlockchain. Berikut adalah source code dari UtdiBlockchain:

**CoreBlockchain.py**

```python
import hashlib
import time
class CoreBlockchain:
    def __init__(self, idx, data, previous_hash):
        self.idx = idx
        self.timestamp = time.time()
        self.data = data
        self.previous_hash = previous_hash
        self.nonce = 0
        self.hash = self.count_hash()

    def count_hash(self):
        block_contents = (
            str(self.idx) +
            str(self.timestamp) +
            str(self.data) +
            str(self.previous_hash) +
            str(self.nonce)
        )
        return hashlib.sha256(block_contents.encode()).hexdigest()
```

<img src="images/02_Source_Code_CoreBlockchain.png" width="700">

#### Pembahasan

---

**UtdiBlockchain.py**

```python
import CoreBlockchain

class UtdiBlockchain:
    def __init__(self):
        self.chain = []
        self.init_genesis_block()

    def init_genesis_block(self):
        first_block = CoreBlockchain.CoreBlockchain(0, "Blok Genesis / Awal", "0")
        self.chain.append(first_block)

    def add_block(self, new_data):
        last_block = self.chain[-1]
        new_block = CoreBlockchain.CoreBlockchain(
            idx=len(self.chain),
            data=new_data,
            previous_hash=last_block.hash
        )
        self.chain.append(new_block)
```

<img src="images/03_Source_Code_UTDIBLOCKCHAIN.png" width="700">

#### Pembahasan

---

Demo penggunaan UtdiBlockchain bisa dilihat pada blockchain_demo_01.py:

```python
import UtdiBlockchain

informatika_blockchain = UtdiBlockchain.UtdiBlockchain()

# Membuat 2 data:
informatika_blockchain.add_block("Bambang transfer ke Zaky sebesar 5 koin")
informatika_blockchain.add_block("Zaky transfer ke Didik sebesar 10 koin")

# Cetak isi Blockchain
for block in informatika_blockchain.chain:
    print(f"Blok #{block.idx}")
    print(f"Data: {block.data}")
    print(f"Hash Sebelumnya: {block.previous_hash}")
    print(f"Hash Sekarang  : {block.hash}\n" + "-"*40)
```

<img src="images/04_Source_Code_Blockchain_Demo_01.png" width="700">

#### Pembahasan

---

Jalankan demo tersebut:

```bash
python blockchain_demo_01.py
```

<img src="images/05_Menjalankan_Demo.png" width="700">

#### Pembahasan

---

### Tugas 2

Jelaskan berbagai source code di atas!

#### Pembahasan

Simulasi rantai blok pada percobaan ini dibangun melalui tiga berkas Python yang saling terhubung, yaitu CoreBlockchain.py, UtdiBlockchain.py, dan blockchain_demo_01.py.

Berkas CoreBlockchain.py mendefinisikan struktur dasar satu unit blok melalui kelas CoreBlockchain, yang mencatat nomor indeks, waktu pembuatan (timestamp), isi transaksi (data), referensi hash blok sebelumnya (previous_hash), nilai nonce, serta metode count_hash() untuk menggabungkan seluruh atribut tersebut dan mengenkripsinya dengan SHA-256.

Berkas UtdiBlockchain.py mengelola rangkaian blok tersebut ke dalam sebuah daftar (self.chain) dengan otomatis menciptakan blok awal berindeks 0 melalui init_genesis_block() dan menambahkan transaksi berikutnya lewat add_block(), yang mengunci setiap blok baru menggunakan nilai hash dari blok terakhir (last_block.hash).

Sementara itu, blockchain_demo_01.py berperan sebagai program utama untuk menjalankan simulasi dengan membuat objek informatika_blockchain, menambahkan dua data transaksi pemindahan koin, lalu mencetak rincian indeks, data, dan keterkaitan hash antarblok ke layar terminal.

---

### 2. Pengenalan Blockchain dan Ethereum

Blockchain memiliki tiga jenis utama, yaitu public, private, dan consortium. Public blockchain bersifat terbuka sehingga siapa pun dapat bergabung sebagai node. Private blockchain hanya dapat diakses oleh node dalam jaringan atau organisasi tertentu. Sementara itu, consortium blockchain dikelola oleh beberapa organisasi dengan akses terbatas bagi anggota yang diizinkan. Pada praktikum ini, Ethereum digunakan sebagai contoh public blockchain, meskipun Ethereum juga memiliki implementasi private melalui Hyperledger Besu (catatan: Ethereum juga mempunyai implementasi level private yang dikembangkan oleh tim dari Consensys. Lihat Hyperledger Besu di https://besu.hyperledger.org/private-networks).

<img src="images/06_Ethereum_Web.png" width="700">

#### Pembahasan

---

Untuk memulai menggunakan Ethereum, kita harus mempunyai account. Account ini dibuat
menggunakan wallet. Wallet yang banyak digunakan untuk Ethereum adalah MetaMask
(https://metamask.io). Metamask bisa diinstall sesuai dengan browser yang digunakan
dengan memilih pada:

<img src="images/07_Get_Metamask.png" width="700">

<img src="images/08_Get_Metamask.png" width="700">

#### Pembahasan

---

Pilih sesuai browser, karena pada praktik ini menggunakan browser Brave, pilih untuk Brave

<img src="images/09_Get_Metamask_Brave.png" width="700">

#### Pembahasan

---

Klik pada **Add to Brave**

<img src="images/10_Get_MetaMask_Brave.png" width="700">

#### Pembahasan

---

Untuk mengaktifkan, klik pada **Add Extensions**

<img src="images/11_Get_MetaMask.png" width="700">

#### Pembahasan

---

Kemudian login, karena sebelumnya sudah memiliki akun pilih "I have an existing wallet"

<img src="images/12_Get_MetaMask_Login.png" width="700">

#### Pembahasan

---

Kemudian akan menampilkan seperti berikut, lalu klik continue dan simpan **Recovery Phrase**

<img src="images/13_Get_MetaMask_Brave.png" width="700">

#### Pembahasan

---

Kemudian MetaMask akan menampilkan pemberitahuan bahwa proses pemulihan atau pembuatan akun telah selesai

<img src="images/14_Success_Login.png" width="700">

#### Pembahasan

---

Pada posisi ini, sudah bisa dilakukan transaksi menggunakan cryptocurrencies, tidak hanya ETH (dari Ethereum).

<img src="images/15_MetaMask.png" width="700">

#### Pembahasan

---

Account bisa dilihat di bagian kiri atas:

<img src="images/16_Melihat_Account.png" width="700">

#### Pembahasan

---

Pada posisi ini, wallet sudah bisa diisi dan bisa dilakukan pengiriman dan penerimaan cryptocurrencies. Nama account juga bisa diubah dengan memilih pada Account 1 dan kemudian memilih **Rename**:

<img src="images/17_Rename_Account.png" width="700">

#### Pembahasan

---

Jika ingin menggunakan public blockchain, maka kita harus membeli ETH. Jika kita ingin
mencoba menggunakan untuk menguji dan mengakrabkan diri dengan proses blockchain
dan cyptocurrencies, gunakan **testnet**. Testnet untuk Ethereum saat ini adalah Sepolia. Untuk menggunakan Sepolia, ubah **Networks** di MetaMask menjadi Sepolia, akses menu MetaMask, pilih **Networks**, kemudian aktifkan **Show test networks** dan pilih **Sepolia**:

<img src="images/18_Langkah_Menggunakan_Sepolia.png" width="700">

#### Pembahasan

---

Berikut adalah tampilan setelah memilih:

<img src="images/19_Tampilan_Sepolia.png" width="700">

#### Pembahasan

---

Untuk mengisi wallet, bisa dilakukan dengan membeli ETH secara nyata atau mencoba menggunakan ETH dari testnet. ETH dari testnet tidak mempunyai nilai apapun dan hanya digunakan untuk mencoba saja. Untuk meminta token ETH testnet, akses ke https://faucets.chain.link/ dan kemudian memilih Ethereum Sepolia:

<img src="images/20_Meminta_Token.png" width="700">

#### Pembahasan

---

Klik pada Continue dan kemudian masukkan alamat dari Ethereum anda. Klik pada **Connect**:

<img src="images/21_Connect_Wallet.png" width="700">

#### Pembahasan

---

Setelah itu, klik pada MetaMask dan Metamask akan terbuka, kemudian Klik **Connect**:

<img src="images/22_Connet_Wallet.png" width="700">

<img src="images/23_Connect_Wallet.png" width="700">

#### Pembahasan

---

Kembali ke window sebelumnya, klik pada **Get tokens**

<img src="images/24_Get_Tokens_Wallet.png" width="700">

#### Pembahasan

---

Kemudian konfirmasi **Signature Request**:

<img src="images/25_Get_Tokens.png" width="700">

#### Pembahasan

---

Setelah kembali ke window permintaan token, pilih Get Tokens. Tunggu sampai proses
pengiriman berhasil:

<img src="images/26_Success_Get_Tokens.png" width="700">

#### Pembahasan

---

### Tugas 3

#### 1. Jelaskan beberapa istilah berikut:

**_DApps_**

#### Pembahasan

DApps (Decentralized Applications) merupakan aplikasi perangkat lunak yang berjalan di atas jaringan terdesentralisasi seperti Ethereum dengan logika backend berupa smart contract. Kode programnya bersifat terbuka dan dieksekusi oleh banyak node sekaligus, sehingga tidak ada satu server atau perusahaan pun yang dapat mematikan layanan atau mengubah data pengguna secara sepihak.

---

**_NFT_**

#### Pembahasan

NFT (Non-Fungible Token) merupakan aset kriptografi unik yang tercatat di blockchain sebagai bukti kepemilikan atas barang digital maupun fisik tertentu, seperti karya seni, sertifikat akademik, atau item game. Setiap NFT memiliki identitas metadata tersendiri dan tidak dapat ditukar secara setara satu banding satu seperti mata uang kripto biasa.

---

**_DEX_**

#### Pembahasan

DEX (Decentralized Exchange) merupakan bursa pertukaran aset kripto yang beroperasi secara peer-to-peer tanpa perantara atau otoritas terpusat. Transaksi pertukaran token dieksekusi langsung dari wallet pengguna melalui smart contract menggunakan mekanisme liquidity pool, sehingga pengguna tetap memegang kendali penuh atas kunci privat asetnya.

---

**_Tokenization_**

#### Pembahasan

Tokenization merupakan proses mengubah hak kepemilikan atau nilai atas suatu aset nyata (seperti properti, emas, atau saham) maupun aset digital menjadi representasi token di atas jaringan blockchain. Proses ini memudahkan pembagian kepemilikan menjadi unit kecil, mempercepat transfer lintas wilayah, dan menjaga transparansi riwayat transaksi.

---

**_Stablecoins_**

#### Pembahasan

Stablecoins merupakan jenis mata uang kripto yang nilainya dipatok (pegged) terhadap aset yang stabil seperti mata uang fiat (misalnya Dolar AS pada USDC dan USDT) atau komoditas emas. Mekanisme patokan nilai ini meredam volatilitas harga pasar kripto sehingga cocok dipakai sebagai alat pembayaran maupun penyimpanan nilai jangka pendek di Web 3.0.

---

#### 2. Jika akan membangun DApps di Ethereum, peranti pengembangan apa yang akan di gunakan? Jelaskan mengapa memilih peranti pengembangan tersebut selengkap mungkin.

#### Pembahasan

- **Solidity (Bahasa Pemrograman Smart Contract)**: Solidity menjadi standar utama untuk menulis smart contract yang berjalan di atas Ethereum Virtual Machine (EVM). Saya memilih bahasa ini karena sintaksnya familiar bagi pengembang yang terbiasa dengan JavaScript atau C++, dukungan dokumentasinya luas, serta tersedia pustaka standar keamanan seperti OpenZeppelin untuk membangun token ERC-20 maupun ERC-721 secara aman.

- **Foundry (Forge, Anvil, dan Cast)**: Foundry adalah kerangka kerja pengembangan smart contract berbasis command line yang berjalan sangat cepat secara native di Linux. Dengan Forge, pengujian unit (unit test), fuzz testing, dan invariant testing dapat ditulis langsung dalam bahasa Solidity tanpa harus berpindah bahasa skrip. Anvil menyediakan simulasi node blockchain lokal instan untuk menguji transaksi sebelum deployment, sedangkan Cast memudahkan interaksi langsung dengan smart contract dan pembacaan data on-chain dari terminal.

- **Viem atau Ethers.js (Pustaka Penghubung Frontend)**: Untuk menghubungkan antarmuka web dengan smart contract di jaringan Ethereum, Viem atau Ethers.js menjadi pilihan utama karena ukurannya ringan, mendukung tipe data TypeScript secara ketat, dan mempermudah proses pembacaan state blockchain maupun pengiriman permintaan tanda tangan transaksi ke wallet pengguna.

- **MetaMask (Wallet dan Penyedia Provider Web3)**: MetaMask berfungsi sebagai jembatan autentikasi antara pengguna dan DApps di peramban. Selain mempermudah pengujian transaksi pada jaringan testnet seperti Sepolia, integrasi standar EIP-1193 pada MetaMask membuat aplikasi web dapat berinteraksi dengan berbagai dompet kripto lainnya secara kompatibel.

- **Visual Studio Code dengan Ekstensi Solidity**: Sebagai editor kode utama di Linux, VS Code menyediakan penyorotan sintaks, deteksi kesalahan kompilasi secara langsung, serta terminal terintegrasi untuk menjalankan perintah pengujian Foundry dan pengelolaan repositori Git dalam satu jendela kerja.

---

## 📝 Kesimpulan

---

## 🗒️ Referensi
