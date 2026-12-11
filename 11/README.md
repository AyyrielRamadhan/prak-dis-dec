# Praktikum Minggu 11 - Sistem Terdesentralisasi, Blockchain dan Web 3.0

<p align="justify"><strong>Mata Kuliah:</strong> Praktikum Sistem Terdistribusi dan Terdesentralisasi</p>

<p align="justify"><strong>Topik:</strong> Sistem Terdesentralisasi, Blockchain dan Web 3.0</p>

---

## 🎯 Tujuan Praktikum

1. Memahami keterkaitan antara sistem terdesentralisasi, blockchain, dan Web 3.0 sebagai konsep dan teknologi yang saling mendukung.
2. Menjelaskan cara kerja fungsi hash SHA-256 serta membuktikan sifat deterministik, panjang tetap, dan satu arah dari nilai hash.
3. Membangun simulasi blockchain sederhana menggunakan Python melalui kelas `CoreBlockchain` dan `UtdiBlockchain`.
4. Mengoperasikan wallet MetaMask sebagai akun Ethereum, termasuk pembuatan akun, penyimpanan recovery phrase, dan penggantian nama akun.
5. Mengaktifkan jaringan testnet Sepolia dan memperoleh token uji melalui faucet Chainlink sebagai persiapan praktikum smart contract.

---

## 📚 Dasar Teori

### Sistem Terdesentralisasi

<p align="justify">Sistem terdesentralisasi adalah arsitektur yang menyerahkan kontrol dan pengambilan keputusan kepada sekumpulan node yang saling terhubung, bukan kepada satu otoritas pusat. Karena tidak bergantung pada satu titik kendali, sistem ini lebih tahan terhadap kegagalan dan penyalahgunaan oleh pihak tunggal. Blockchain merupakan salah satu teknologi yang dipakai untuk mewujudkan sistem terdesentralisasi, di samping jaringan peer-to-peer dan Holochain. Web 3.0 adalah visi lanjutan internet yang memanfaatkan teknologi tersebut agar pengguna memegang kendali penuh atas data dan asetnya.</p>

### Blockchain dan Fungsi Hash

<p align="justify">Blockchain adalah rantai blok data yang saling terhubung dan dikunci dengan hash. Fungsi hash kriptografi menerima masukan berupa teks atau data dan menghasilkan keluaran dengan panjang tetap; SHA-256 selalu menghasilkan 256 bit atau 64 karakter heksadesimal. Sifat penting fungsi hash adalah deterministik (masukan sama menghasilkan hash sama), satu arah (hash tidak dapat dikembalikan menjadi teks asal), dan memiliki efek longsor (perubahan kecil pada masukan mengubah hash secara menyeluruh). Sifat inilah yang membuat hash dipakai untuk menjaga integritas data pada setiap blok.</p>

### Struktur Blok dan Rantai Blok

<p align="justify">Satu blok pada simulasi ini menyimpan <code>idx</code> (nomor urut), <code>timestamp</code> (waktu pembuatan), <code>data</code> (isi transaksi), <code>previous_hash</code> (hash blok sebelumnya), <code>nonce</code>, dan <code>hash</code> blok itu sendiri. Nilai <code>hash</code> dihitung dari penggabungan seluruh atribut tersebut menggunakan SHA-256. Blok pertama disebut genesis block dan tidak memiliki pendahulu, sehingga <code>previous_hash</code>-nya diisi <code>"0"</code>. Setiap blok baru mengunci dirinya pada hash blok terakhir, sehingga perubahan satu blok akan memutus rantai dan mudah dideteksi.</p>

### Jenis-Jenis Blockchain

<p align="justify">Berdasarkan hak aksesnya, blockchain dibagi menjadi tiga jenis. Public blockchain terbuka bagi siapa pun yang ingin bergabung sebagai node, seperti Ethereum dan Bitcoin. Private blockchain hanya digunakan pada lingkungan atau organisasi tertentu meskipun infrastrukturnya serupa. Consortium blockchain dikelola bersama oleh beberapa organisasi dengan anggota yang dibatasi. Ethereum sendiri memiliki implementasi private melalui Hyperledger Besu.</p>

### Ethereum, Wallet, dan Testnet

<p align="justify">Ethereum adalah public blockchain yang menjalankan smart contract di atas Ethereum Virtual Machine (EVM). Untuk berinteraksi dengan Ethereum, pengguna memerlukan akun yang dibuat dan dikelola melalui wallet seperti MetaMask. Akun Ethereum terdiri atas pasangan kunci publik dan privat; alamat akun diturunkan dari kunci publik, sedangkan kunci privat diamankan melalui recovery phrase (seed phrase) yang harus disimpan secara rahasia. Testnet seperti Sepolia menyediakan salinan jaringan Ethereum untuk pengujian tanpa uang nyata, dan token ujinya diperoleh secara gratis melalui faucet.</p>

### Smart Contract, DApps, dan Web 3.0

<p align="justify">Smart contract adalah program yang disimpan dan dieksekusi di blockchain sehingga hasilnya tidak dapat diubah secara sepihak. Aplikasi yang dibangun di atas smart contract disebut DApps (Decentralized Applications) dan umumnya memakai wallet sebagai penghubung identitas pengguna. Ekosistem ini menjadi fondasi Web 3.0 yang menekankan transparansi, keterbukaan kode, dan kepemilikan data oleh pengguna. Praktikum ini berhenti pada tahap penyiapan akun dan testnet, sedangkan pembuatan smart contract dibahas pada praktikum berikutnya.</p>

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

<p align="justify">Kemudian dilanjutkan dengan mengetik:</p>

```python
text = "Fakultas Teknologi Informasi"
hash_object = hashlib.sha256(text.encode('utf-8'))
hex_dig = hash_object.hexdigest()
print(f"SHA-256 Hash: {hex_dig}")
```

<p align="center">
  <img src="images/01_Membuat_Hash.png" width="700" alt="Hasil perhitungan hash SHA-256">
  <br>
  <em>Gambar 1. Hasil perhitungan hash SHA-256 teks "UTDI" dan "Fakultas Teknologi Informasi"</em>
</p>

#### Pembahasan

<p align="justify">Pada tahap ini dilakukan perhitungan hash terhadap dua teks yang berbeda menggunakan modul <code>hashlib</code> dengan algoritma SHA-256. Teks diubah menjadi byte UTF-8 melalui <code>encode('utf-8')</code>, di-hash dengan <code>hashlib.sha256()</code>, lalu ditampilkan dalam bentuk heksadesimal melalui <code>hexdigest()</code>. Hasil yang terlihat pada screenshot adalah hash <code>e26d7d...127e64</code> untuk teks "UTDI" dan <code>557633...f608fa</code> untuk teks "Fakultas Teknologi Informasi". Kedua teks panjangnya berbeda, tetapi panjang hash yang dihasilkan sama, yaitu 64 karakter, sehingga terbukti bahwa SHA-256 selalu menghasilkan keluaran berukuran tetap.</p>

---

### Tugas 1

<p align="justify">Kerjakan potongan script di atas dan buatlah simpulan terkait dengan hasil proses hash!</p>

#### Pembahasan

<p align="justify">Berdasarkan hasil eksekusi kode hashing SHA-256 di atas, algoritma menghasilkan string heksadesimal sepanjang tepat 64 karakter (256 bit) untuk setiap teks masukan meskipun jumlah karakternya berbeda jauh, seperti pada kata "UTDI" (4 karakter) dan "Fakultas Teknologi Informasi" (28 karakter). Proses ini bersifat deterministik karena masukan teks yang sama persis akan selalu menghasilkan nilai hash identik setiap kali dijalankan. Selain itu, perubahan satu huruf atau spasi saja pada teks asal akan mengubah keseluruhan susunan hash secara drastis, dan nilai keluarannya tidak dapat dikembalikan ke bentuk teks semula sehingga aman untuk menjaga integritas data pada setiap blok blockchain.</p>

---

<p align="justify">Selanjutnya membuat blockchain kita sendiri. Blockchain ini diberi nama UtdiBlockchain. Berikut adalah source code dari UtdiBlockchain:</p>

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

<p align="center">
  <img src="images/02_Source_Code_CoreBlockchain.png" width="700" alt="Source code CoreBlockchain">
  <br>
  <em>Gambar 2. Source code kelas CoreBlockchain</em>
</p>

#### Pembahasan

<p align="justify">Berkas <code>CoreBlockchain.py</code> mendefinisikan kelas <code>CoreBlockchain</code> sebagai cetak biru satu blok data. Konstruktor <code>__init__</code> menyimpan <code>idx</code>, <code>timestamp</code> dari <code>time.time()</code>, <code>data</code>, <code>previous_hash</code>, dan <code>nonce</code> yang dimulai dari nol, kemudian langsung memanggil <code>count_hash()</code>. Metode <code>count_hash()</code> menggabungkan seluruh atribut menjadi satu string melalui <code>str()</code> lalu menghitungnya dengan SHA-256 menggunakan <code>hashlib.sha256(...).hexdigest()</code>. Karena <code>self.hash</code> dihitung sekali saat objek dibuat, nilai hash tersebut merepresentasikan isi blok pada saat itu dan akan berubah bila salah satu atributnya diubah.</p>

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

<p align="center">
  <img src="images/03_Source_Code_UTDIBLOCKCHAIN.png" width="700" alt="Source code UtdiBlockchain">
  <br>
  <em>Gambar 3. Source code kelas UtdiBlockchain</em>
</p>

#### Pembahasan

<p align="justify">Berkas <code>UtdiBlockchain.py</code> berperan sebagai pengelola rantai blok dengan menyimpan daftar blok pada atribut <code>self.chain</code>. Saat objek dibuat, <code>init_genesis_block()</code> langsung menambahkan blok pertama berindeks 0 dengan data "Blok Genesis / Awal" dan <code>previous_hash</code> bernilai <code>"0"</code> karena tidak memiliki pendahulu. Metode <code>add_block()</code> mengambil blok terakhir melalui <code>self.chain[-1]</code>, membuat blok baru dengan <code>idx</code> sebesar <code>len(self.chain)</code>, lalu mengisi <code>previous_hash</code> dengan hash blok terakhir tersebut. Mekanisme ini memastikan setiap blok baru terikat pada blok sebelumnya sehingga rantai tidak dapat disisipi blok lain tanpa mengubah hash berikutnya.</p>

---

<p align="justify">Demo penggunaan UtdiBlockchain bisa dilihat pada blockchain_demo_01.py:</p>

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

<p align="center">
  <img src="images/04_Source_Code_Blockchain_Demo_01.png" width="700" alt="Source code blockchain_demo_01">
  <br>
  <em>Gambar 4. Source code program blockchain_demo_01.py</em>
</p>

#### Pembahasan

<p align="justify">Berkas <code>blockchain_demo_01.py</code> merupakan program utama yang memanfaatkan kelas <code>UtdiBlockchain</code>. Program membuat objek <code>informatika_blockchain</code>, lalu menambahkan dua transaksi, yaitu pemindahan 5 koin dari Bambang ke Zaky dan 10 koin dari Zaky ke Didik. Setelah itu, perulangan <code>for block in informatika_blockchain.chain</code> mencetak indeks, data, hash sebelumnya, dan hash blok saat ini menggunakan f-string. Hasil cetak diberi garis pemisah <code>"-"*40</code> agar setiap blok mudah dibaca, sehingga program ini berfungsi sebagai alat verifikasi isi rantai blok.</p>

---

<p align="justify">Jalankan demo tersebut:</p>

```bash
python blockchain_demo_01.py
```

<p align="center">
  <img src="images/05_Menjalankan_Demo.png" width="700" alt="Hasil eksekusi blockchain_demo_01">
  <br>
  <em>Gambar 5. Hasil eksekusi blockchain_demo_01.py</em>
</p>

#### Pembahasan

<p align="justify">Perintah <code>python blockchain_demo_01.py</code> dijalankan dari terminal pada direktori <code>11</code> untuk mengeksekusi simulasi blockchain. Keluaran menampilkan tiga blok, yaitu Blok #0 berisi "Blok Genesis / Awal" dengan hash sebelumnya <code>0</code>, Blok #1 berisi transaksi Bambang ke Zaky, dan Blok #2 berisi transaksi Zaky ke Didik. Terlihat bahwa hash sebelumnya pada Blok #1 sama dengan hash Blok #0 (<code>c81a86...5891</code>), begitu pula hash sebelumnya pada Blok #2 sama dengan hash Blok #1 (<code>1d8dc6...283ec</code>). Keterkaitan hash tersebut membuktikan bahwa rantai blok tersusun benar dan setiap blok terikat pada blok sebelumnya.</p>

---

### Tugas 2

<p align="justify">Jelaskan berbagai source code di atas!</p>

#### Pembahasan

<p align="justify">Simulasi rantai blok pada percobaan ini dibangun melalui tiga berkas Python yang saling terhubung, yaitu <code>CoreBlockchain.py</code>, <code>UtdiBlockchain.py</code>, dan <code>blockchain_demo_01.py</code>. Berkas <code>CoreBlockchain.py</code> mendefinisikan struktur dasar satu blok melalui kelas <code>CoreBlockchain</code> yang mencatat indeks, timestamp, data, hash blok sebelumnya, dan nonce, lalu menghitung hash SHA-256 dari seluruh atribut tersebut melalui metode <code>count_hash()</code>. Berkas <code>UtdiBlockchain.py</code> mengelola kumpulan blok pada <code>self.chain</code>, membuat genesis block melalui <code>init_genesis_block()</code>, dan menambahkan blok baru melalui <code>add_block()</code> dengan mengunci <code>previous_hash</code> pada hash blok terakhir. Sementara itu, <code>blockchain_demo_01.py</code> menjadi program utama yang membuat objek blockchain, menambahkan dua transaksi, lalu mencetak indeks, data, dan keterkaitan hash setiap blok sebagai bukti bahwa rantai tersusun dengan benar.</p>

---

### 2. Pengenalan Blockchain dan Ethereum

<p align="justify">Blockchain memiliki tiga jenis utama, yaitu public, private, dan consortium. Public blockchain bersifat terbuka sehingga siapa pun dapat bergabung sebagai node. Private blockchain hanya dapat diakses oleh node dalam jaringan atau organisasi tertentu. Sementara itu, consortium blockchain dikelola oleh beberapa organisasi dengan akses terbatas bagi anggota yang diizinkan. Pada praktikum ini, Ethereum digunakan sebagai contoh public blockchain, meskipun Ethereum juga memiliki implementasi private melalui Hyperledger Besu (catatan: Ethereum juga mempunyai implementasi level private yang dikembangkan oleh tim dari Consensys. Lihat Hyperledger Besu di https://besu.hyperledger.org/private-networks).</p>

<p align="center">
  <img src="images/06_Ethereum_Web.png" width="700" alt="Halaman utama ethereum.org">
  <br>
  <em>Gambar 6. Halaman utama situs ethereum.org</em>
</p>

#### Pembahasan

<p align="justify">Halaman utama ethereum.org menampilkan slogan "The internet that belongs to you" yang menegaskan posisi Ethereum sebagai jaringan global tempat pengguna mengendalikan aset, data, dan identitasnya. Tampilan tersebut menjadi pengantar bahwa Ethereum bukan sekadar mata uang kripto, melainkan platform yang menjalankan aplikasi dan smart contract secara terdesentralisasi. Pada konteks praktikum, Ethereum dipilih sebagai contoh public blockchain karena siapa pun dapat bergabung tanpa izin dan seluruh transaksi tercatat terbuka. Hal ini memperlihatkan perbedaan mendasar antara public blockchain dan private atau consortium blockchain yang aksesnya dibatasi.</p>

---

<p align="justify">Untuk memulai menggunakan Ethereum, kita harus mempunyai account. Account ini dibuat menggunakan wallet. Wallet yang banyak digunakan untuk Ethereum adalah MetaMask (https://metamask.io). Metamask bisa diinstall sesuai dengan browser yang digunakan dengan memilih pada:</p>

<p align="center">
  <img src="images/07_Get_Metamask.png" width="700" alt="Halaman unduh MetaMask">
  <br>
  <em>Gambar 7. Halaman unduh MetaMask</em>
</p>

<p align="center">
  <img src="images/08_Get_Metamask.png" width="700" alt="Pilihan browser instalasi MetaMask">
  <br>
  <em>Gambar 8. Pilihan browser untuk instalasi MetaMask</em>
</p>

#### Pembahasan

<p align="justify">Halaman unduh MetaMask mendeteksi browser yang sedang dipakai dan menawarkan beberapa pilihan instalasi, seperti ekstensi untuk Chrome, Firefox, Brave, dan Edge. Langkah ini dilakukan karena MetaMask berjalan sebagai ekstensi peramban yang menyediakan akun Ethereum sekaligus menjadi penghubung antara pengguna dan aplikasi Web 3.0. Tanpa wallet, pengguna tidak memiliki pasangan kunci untuk menandatangani transaksi atau berinteraksi dengan jaringan Ethereum. Pemilihan versi yang sesuai browser penting agar ekstensi dapat terpasang dan berfungsi dengan benar.</p>

---

<p align="justify">Pilih sesuai browser, karena pada praktik ini menggunakan browser Brave, pilih untuk Brave</p>

<p align="center">
  <img src="images/09_Get_Metamask_Brave.png" width="700" alt="Instalasi MetaMask untuk Brave">
  <br>
  <em>Gambar 9. Pilihan instalasi MetaMask untuk Brave</em>
</p>

#### Pembahasan

<p align="justify">Pada tahap ini dipilih opsi Brave karena praktikum dijalankan menggunakan peramban tersebut. MetaMask menyediakan paket terpisah untuk setiap peramban agar kompatibilitas dan proses pembaruannya terjaga. Pemilihan yang tepat akan mengarahkan pengguna ke halaman toko ekstensi resmi Brave. Langkah ini merupakan bagian dari penyiapan lingkungan agar wallet dapat diakses langsung dari toolbar peramban.</p>

---

<p align="justify">Klik pada <strong>Add to Brave</strong></p>

<p align="center">
  <img src="images/10_Get_MetaMask_Brave.png" width="700" alt="Tombol Add to Brave">
  <br>
  <em>Gambar 10. Tombol Add to Brave pada halaman ekstensi</em>
</p>

#### Pembahasan

<p align="justify">Tombol <strong>Add to Brave</strong> digunakan untuk memulai pemasangan ekstensi MetaMask pada peramban Brave. Setelah tombol ditekan, peramban menampilkan konfirmasi izin yang menjelaskan bahwa ekstensi akan membaca dan mengubah data pada situs yang dikunjungi. Izin tersebut diperlukan agar MetaMask dapat menyuntikkan penyedia Web3 dan menampilkan dialog transaksi pada aplikasi terdesentralisasi. Setelah disetujui, ekstensi terpasang dan siap diaktifkan.</p>

---

<p align="justify">Untuk mengaktifkan, klik pada <strong>Add Extensions</strong></p>

<p align="center">
  <img src="images/11_Get_MetaMask.png" width="700" alt="Tombol Add Extensions">
  <br>
  <em>Gambar 11. Tombol Add Extensions untuk mengaktifkan MetaMask</em>
</p>

#### Pembahasan

<p align="justify">Langkah ini menyelesaikan proses pemasangan dengan menekan <strong>Add Extensions</strong> pada dialog konfirmasi peramban. Setelah diaktifkan, ikon MetaMask muncul di area ekstensi dan dapat disematkan agar selalu terlihat. Ekstensi yang aktif akan menyediakan akses ke akun, jaringan, dan fitur tanda tangan transaksi. Dengan demikian, pengguna dapat langsung membuka wallet tanpa berpindah aplikasi.</p>

---

<p align="justify">Kemudian login, karena sebelumnya sudah memiliki akun pilih "I have an existing wallet"</p>

<p align="center">
  <img src="images/12_Get_MetaMask_Login.png" width="700" alt="Login wallet MetaMask">
  <br>
  <em>Gambar 12. Pilihan "I have an existing wallet" pada MetaMask</em>
</p>

#### Pembahasan

<p align="justify">Pada layar awal MetaMask dipilih opsi <strong>I have an existing wallet</strong> karena akun sudah pernah dibuat sebelumnya. Opsi ini memulihkan akun menggunakan recovery phrase atau memasukkan wallet yang sudah ada, bukan membuat akun baru. Proses login bertujuan membuka akses ke kunci privat yang tersimpan secara terenkripsi di peramban. Setelah kata sandi dimasukkan, wallet siap digunakan untuk bertransaksi.</p>

---

<p align="justify">Kemudian akan menampilkan seperti berikut, lalu klik continue dan simpan <strong>Recovery Phrase</strong></p>

<p align="center">
  <img src="images/13_Get_MetaMask_Brave.png" width="700" alt="Halaman recovery phrase MetaMask">
  <br>
  <em>Gambar 13. Halaman recovery phrase MetaMask</em>
</p>

#### Pembahasan

<p align="justify">Halaman ini menampilkan recovery phrase yang terdiri atas rangkaian kata dan berfungsi sebagai cadangan utama akun Ethereum. Recovery phrase harus disimpan di tempat aman dan tidak boleh dibagikan kepada siapa pun karena siapa yang memilikinya dapat menguasai seluruh aset pada akun tersebut. MetaMask meminta pengguna memahami risiko ini sebelum tombol continue ditekan. Penyimpanan yang benar akan memudahkan pemulihan akun jika perangkat hilang atau ekstensi terpasang ulang.</p>

---

<p align="justify">Kemudian MetaMask akan menampilkan pemberitahuan bahwa proses pemulihan atau pembuatan akun telah selesai</p>

<p align="center">
  <img src="images/14_Success_Login.png" width="700" alt="Akun MetaMask berhasil dipulihkan">
  <br>
  <em>Gambar 14. Pemberitahuan akun MetaMask berhasil dipulihkan</em>
</p>

#### Pembahasan

<p align="justify">MetaMask menampilkan pemberitahuan bahwa proses pemulihan akun telah selesai dan wallet siap dipakai. Layar ini menandakan bahwa pasangan kunci telah berhasil dimuat dan akun Ethereum dapat diakses kembali. Setelah tahap ini, pengguna dapat melihat alamat akun, saldo, serta daftar token yang terdeteksi. Keberhasilan pemulihan menjadi syarat sebelum akun dihubungkan ke jaringan dan faucet.</p>

---

<p align="justify">Pada posisi ini, sudah bisa dilakukan transaksi menggunakan cryptocurrencies, tidak hanya ETH (dari Ethereum).</p>

<p align="center">
  <img src="images/15_MetaMask.png" width="700" alt="Tampilan utama wallet MetaMask">
  <br>
  <em>Gambar 15. Tampilan utama wallet MetaMask akun HCC-UTDI</em>
</p>

#### Pembahasan

<p align="justify">Tampilan utama MetaMask memperlihatkan akun bernama <code>HCC-UTDI</code> dengan alamat <code>0x2a6c2...a891a</code>, saldo <code>$0.00</code>, dan daftar token lintas jaringan seperti Ethereum, BNB, Solana, Bitcoin, dan TRON. Saldo nol wajar karena akun baru belum diisi aset, sedangkan pilihan <strong>All default networks</strong> menunjukkan bahwa wallet dapat menangani beberapa jaringan sekaligus. Tombol <strong>Buy</strong>, <strong>Swap</strong>, <strong>Send</strong>, dan <strong>Receive</strong> menjadi pintu masuk untuk mengelola aset kripto. Tampilan ini membuktikan bahwa akun Ethereum telah aktif dan siap menerima token.</p>

---

<p align="justify">Account bisa dilihat di bagian kiri atas:</p>

<p align="center">
  <img src="images/16_Melihat_Account.png" width="700" alt="Alamat akun Ethereum">
  <br>
  <em>Gambar 16. Alamat akun Ethereum pada MetaMask</em>
</p>

#### Pembahasan

<p align="justify">Alamat akun ditampilkan di bagian kiri atas wallet dan dapat disalin dengan menekan tombol salin di sampingnya. Alamat inilah yang diberikan kepada pengirim ketika menerima aset, sehingga tidak boleh tertukar dengan akun lain. Pada screenshot terlihat alamat <code>0x2a6c2...a891a</code> beserta nama akun yang sedang aktif. Bagian ini menjadi identitas publik pengguna di jaringan Ethereum tanpa mengungkap kunci privat.</p>

---

<p align="justify">Pada posisi ini, wallet sudah bisa diisi dan bisa dilakukan pengiriman dan penerimaan cryptocurrencies. Nama account juga bisa diubah dengan memilih pada Account 1 dan kemudian memilih <strong>Rename</strong>:</p>

<p align="center">
  <img src="images/17_Rename_Account.png" width="700" alt="Menu Rename akun">
  <br>
  <em>Gambar 17. Menu Rename untuk mengubah nama akun</em>
</p>

#### Pembahasan

<p align="justify">Fitur <strong>Rename</strong> digunakan untuk mengganti label akun agar mudah dikenali, misalnya dari "Account 1" menjadi nama yang sesuai dengan pemiliknya. Perubahan ini hanya memengaruhi tampilan nama di wallet dan tidak mengubah alamat maupun pasangan kunci akun. Langkah ini penting ketika pengguna memiliki beberapa akun sekaligus. Dengan penamaan yang jelas, kesalahan saat memilih akun tujuan transaksi dapat dikurangi.</p>

---

<p align="justify">Jika ingin menggunakan public blockchain, maka kita harus membeli ETH. Jika kita ingin mencoba menggunakan untuk menguji dan mengakrabkan diri dengan proses blockchain dan cyptocurrencies, gunakan <strong>testnet</strong>. Testnet untuk Ethereum saat ini adalah Sepolia. Untuk menggunakan Sepolia, ubah <strong>Networks</strong> di MetaMask menjadi Sepolia, akses menu MetaMask, pilih <strong>Networks</strong>, kemudian aktifkan <strong>Show test networks</strong> dan pilih <strong>Sepolia</strong>:</p>

<p align="center">
  <img src="images/18_Langkah_Menggunakan_Sepolia.png" width="700" alt="Menu Networks dan Show test networks">
  <br>
  <em>Gambar 18. Menu Networks dan opsi Show test networks</em>
</p>

#### Pembahasan

<p align="justify">Menu <strong>Networks</strong> pada MetaMask digunakan untuk berpindah jaringan, dan opsi <strong>Show test networks</strong> perlu diaktifkan agar jaringan uji seperti Sepolia muncul. Sepolia dipilih karena merupakan testnet Ethereum yang aktif dan dapat dipakai tanpa membeli ETH asli. Perpindahan jaringan mengubah tampilan saldo dan token sesuai jaringan yang dipilih. Langkah ini penting agar seluruh pengujian berikutnya tidak melibatkan aset bernilai nyata.</p>

---

<p align="justify">Berikut adalah tampilan setelah memilih:</p>

<p align="center">
  <img src="images/19_Tampilan_Sepolia.png" width="700" alt="Tampilan wallet pada jaringan Sepolia">
  <br>
  <em>Gambar 19. Tampilan wallet setelah beralih ke jaringan Sepolia</em>
</p>

#### Pembahasan

<p align="justify">Setelah Sepolia dipilih, wallet menampilkan akun <code>PRAK SISTEM TERDISTRIBUSI</code> dengan label jaringan <strong>Sepolia</strong> dan saldo <code>0 SepoliaETH</code>. Saldo nol menunjukkan akun belum menerima token uji, sehingga tahap berikutnya adalah meminta token melalui faucet. Perbedaan nama akun dan tampilan jaringan menegaskan bahwa MetaMask dapat mengelola beberapa akun pada jaringan yang berbeda. Pada kondisi ini wallet sudah terhubung ke testnet yang benar dan siap diisi.</p>

---

<p align="justify">Untuk mengisi wallet, bisa dilakukan dengan membeli ETH secara nyata atau mencoba menggunakan ETH dari testnet. ETH dari testnet tidak mempunyai nilai apapun dan hanya digunakan untuk mencoba saja. Untuk meminta token ETH testnet, akses ke https://faucets.chain.link/ dan kemudian memilih Ethereum Sepolia:</p>

<p align="center">
  <img src="images/20_Meminta_Token.png" width="700" alt="Halaman faucet Chainlink">
  <br>
  <em>Gambar 20. Halaman faucet Chainlink dengan pilihan Ethereum Sepolia</em>
</p>

#### Pembahasan

<p align="justify">Faucet Chainlink diakses melalui <code>https://faucets.chain.link/</code> untuk memperoleh token uji secara gratis. Pada halaman tersebut dipilih jaringan <strong>Ethereum Sepolia</strong> agar token dikirim ke jaringan yang sama dengan wallet. Faucet hanya memberikan token testnet yang tidak memiliki nilai ekonomi, sehingga aman digunakan untuk eksperimen. Langkah ini menjadi cara praktis mengisi saldo tanpa harus membeli ETH asli.</p>

---

<p align="justify">Klik pada Continue dan kemudian masukkan alamat dari Ethereum anda. Klik pada <strong>Connect</strong>:</p>

<p align="center">
  <img src="images/21_Connect_Wallet.png" width="700" alt="Kolom alamat dan tombol Connect">
  <br>
  <em>Gambar 21. Kolom alamat Ethereum dan tombol Connect pada faucet</em>
</p>

#### Pembahasan

<p align="justify">Setelah menekan <strong>Continue</strong>, faucet meminta alamat Ethereum tujuan agar token dikirim ke akun yang tepat. Alamat <code>0x2a6c2...a891a</code> dimasukkan pada kolom yang tersedia, lalu tombol <strong>Connect</strong> ditekan untuk menghubungkan wallet. Proses ini tidak mengirim kunci privat karena faucet hanya memerlukan alamat publik. Dengan demikian, pengguna tetap aman meskipun berinteraksi dengan layanan pihak ketiga.</p>

---

<p align="justify">Setelah itu, klik pada MetaMask dan Metamask akan terbuka, kemudian Klik <strong>Connect</strong>:</p>

<p align="center">
  <img src="images/22_Connet_Wallet.png" width="700" alt="Permintaan koneksi wallet">
  <br>
  <em>Gambar 22. Permintaan koneksi wallet pada MetaMask</em>
</p>

<p align="center">
  <img src="images/23_Connect_Wallet.png" width="700" alt="Konfirmasi Connect pada MetaMask">
  <br>
  <em>Gambar 23. Konfirmasi Connect pada ekstensi MetaMask</em>
</p>

#### Pembahasan

<p align="justify">MetaMask terbuka dan menampilkan permintaan koneksi dari situs faucet, lalu tombol <strong>Connect</strong> ditekan untuk memberikan izin. Izin ini hanya membolehkan situs melihat alamat akun dan meminta tanda tangan, bukan mengambil aset secara langsung. Setelah terhubung, faucet dapat mengetahui akun mana yang akan menerima token. Tampilan konfirmasi pada MetaMask memastikan bahwa koneksi memang dilakukan oleh pengguna.</p>

---

<p align="justify">Kembali ke window sebelumnya, klik pada <strong>Get tokens</strong></p>

<p align="center">
  <img src="images/24_Get_Tokens_Wallet.png" width="700" alt="Tombol Get tokens">
  <br>
  <em>Gambar 24. Tombol Get tokens pada halaman faucet</em>
</p>

#### Pembahasan

<p align="justify">Tombol <strong>Get tokens</strong> digunakan untuk mengirim permintaan token uji ke alamat yang sudah terhubung. Sebelum permintaan diproses, faucet biasanya meminta verifikasi tambahan untuk mencegah penyalahgunaan layanan. Pada tahap ini belum ada token yang berpindah karena permintaan masih menunggu konfirmasi. Setelah permintaan dikirim, pengguna tinggal menunggu proses dari faucet selesai.</p>

---

<p align="justify">Kemudian konfirmasi <strong>Signature Request</strong>:</p>

<p align="center">
  <img src="images/25_Get_Tokens.png" width="700" alt="Konfirmasi Signature Request">
  <br>
  <em>Gambar 25. Konfirmasi Signature Request pada MetaMask</em>
</p>

#### Pembahasan

<p align="justify">MetaMask menampilkan <strong>Signature Request</strong> yang harus dikonfirmasi untuk membuktikan bahwa pengguna benar-benar memiliki akun tersebut. Tanda tangan digital dibuat menggunakan kunci privat tanpa pernah mengirimkan kunci itu ke situs faucet. Konfirmasi ini juga mencegah orang lain meminta token atas nama alamat yang bukan miliknya. Setelah ditandatangani, faucet dapat memproses pengiriman token ke akun tujuan.</p>

---

<p align="justify">Setelah kembali ke window permintaan token, pilih Get Tokens. Tunggu sampai proses pengiriman berhasil:</p>

<p align="center">
  <img src="images/26_Success_Get_Tokens.png" width="700" alt="Status Success pengiriman token">
  <br>
  <em>Gambar 26. Status Success pengiriman 25 LINK ke jaringan Sepolia</em>
</p>

#### Pembahasan

<p align="justify">Halaman <strong>Finished</strong> menampilkan status <strong>Success</strong> dengan keterangan <strong>Drips 25 LINK</strong> untuk jaringan Ethereum Sepolia dan transaction hash <code>0xe5c0...c33c</code>. Status ini menandakan bahwa permintaan token telah diproses dan transaksi tercatat di testnet. Sesuai hasil yang terlihat pada screenshot, token yang diterima adalah 25 LINK, bukan ETH, sehingga laporan ini mengikuti bukti yang ada. Token tersebut tidak bernilai nyata dan hanya dipakai untuk keperluan praktikum berikutnya, terutama pengujian smart contract.</p>

---

### Tugas 3

#### 1. Jelaskan beberapa istilah berikut!

**_DApps_**

#### Pembahasan

<p align="justify">DApps (Decentralized Applications) merupakan aplikasi perangkat lunak yang berjalan di atas jaringan terdesentralisasi seperti Ethereum dengan logika backend berupa smart contract. Kode programnya bersifat terbuka dan dieksekusi oleh banyak node sekaligus, sehingga tidak ada satu server atau perusahaan pun yang dapat mematikan layanan atau mengubah data pengguna secara sepihak. Karena itu, DApps memberikan tingkat transparansi dan ketahanan yang lebih tinggi dibanding aplikasi terpusat.</p>

---

**_NFT_**

#### Pembahasan

<p align="justify">NFT (Non-Fungible Token) merupakan aset kriptografi unik yang tercatat di blockchain sebagai bukti kepemilikan atas barang digital maupun fisik tertentu, seperti karya seni, sertifikat akademik, atau item game. Setiap NFT memiliki identitas metadata tersendiri dan tidak dapat ditukar secara setara satu banding satu seperti mata uang kripto biasa. Keunikan tersebut membuat NFT cocok digunakan untuk menandai kepemilikan aset yang tidak identik.</p>

---

**_DEX_**

#### Pembahasan

<p align="justify">DEX (Decentralized Exchange) merupakan bursa pertukaran aset kripto yang beroperasi secara peer-to-peer tanpa perantara atau otoritas terpusat. Transaksi pertukaran token dieksekusi langsung dari wallet pengguna melalui smart contract menggunakan mekanisme liquidity pool, sehingga pengguna tetap memegang kendali penuh atas kunci privat asetnya. Dengan demikian, DEX mengurangi risiko dana terkonsentrasi pada satu pihak seperti pada bursa terpusat.</p>

---

**_Tokenization_**

#### Pembahasan

<p align="justify">Tokenization merupakan proses mengubah hak kepemilikan atau nilai atas suatu aset nyata (seperti properti, emas, atau saham) maupun aset digital menjadi representasi token di atas jaringan blockchain. Proses ini memudahkan pembagian kepemilikan menjadi unit kecil, mempercepat transfer lintas wilayah, dan menjaga transparansi riwayat transaksi. Karena setiap token dapat dilacak di blockchain, kepemilikan aset menjadi lebih mudah diverifikasi.</p>

---

**_Stablecoins_**

#### Pembahasan

<p align="justify">Stablecoins merupakan jenis mata uang kripto yang nilainya dipatok (pegged) terhadap aset yang stabil seperti mata uang fiat (misalnya Dolar AS pada USDC dan USDT) atau komoditas emas. Mekanisme patokan nilai ini meredam volatilitas harga pasar kripto sehingga cocok dipakai sebagai alat pembayaran maupun penyimpanan nilai jangka pendek di Web 3.0. Stabilitas nilai tersebut membuat stablecoin banyak digunakan dalam transaksi dan likuiditas di aplikasi keuangan terdesentralisasi.</p>

---

#### 2. Jika akan membangun DApps di Ethereum, peranti pengembangan apa yang akan di gunakan? Jelaskan mengapa memilih peranti pengembangan tersebut selengkap mungkin!

#### Pembahasan

<p align="justify">Untuk membangun DApps di Ethereum, saya memilih kombinasi Solidity, Foundry, Viem atau Ethers.js, MetaMask, dan Visual Studio Code karena masing-masing menutupi satu lapisan pengembangan yang berbeda. Solidity dipakai sebagai bahasa utama smart contract yang berjalan di EVM dan didukung pustaka keamanan seperti OpenZeppelin untuk standar ERC-20 maupun ERC-721. Foundry dipilih karena menyediakan Forge untuk pengujian unit dan fuzz testing langsung dalam Solidity, Anvil untuk node lokal, serta Cast untuk interaksi dengan kontrak dari terminal, sehingga siklus pengembangan menjadi cepat. Viem atau Ethers.js digunakan pada sisi frontend untuk membaca state blockchain dan mengirim transaksi bertipe TypeScript yang ketat, sedangkan MetaMask menjadi wallet sekaligus penyedia provider Web3 melalui standar EIP-1193. Visual Studio Code melengkapi rangkaian ini sebagai editor dengan ekstensi Solidity, penyorotan sintaks, dan terminal terintegrasi untuk menjalankan perintah Foundry serta Git.</p>

---

## 📝 Kesimpulan

<p align="justify">Praktikum ini dimulai dengan menghitung hash dua teks menggunakan SHA-256, lalu dilanjutkan dengan membangun simulasi blockchain sederhana melalui kelas <code>CoreBlockchain</code> dan <code>UtdiBlockchain</code> hingga menjalankan demo transaksi. Dari kegiatan tersebut dipelajari bahwa hash menjaga integritas data dan setiap blok terikat pada blok sebelumnya melalui <code>previous_hash</code>, sehingga rantai blok menjadi sulit diubah. Selanjutnya dilakukan penyiapan akun Ethereum menggunakan MetaMask, pengamanan recovery phrase, penggantian nama akun, serta pengaktifan testnet Sepolia. Token uji diperoleh melalui faucet Chainlink, dan berdasarkan screenshot hasilnya berupa 25 LINK pada jaringan Sepolia dengan status sukses. Keseluruhan aktivitas memperlihatkan bagaimana prinsip desentralisasi diterapkan secara nyata, yaitu kontrol dipegang pengguna melalui kunci privat, sementara transaksi diverifikasi bersama oleh jaringan, bukan oleh satu server pusat.</p>

---

## 🗒️ Referensi

<p align="justify">Antonopoulos, A. M., & Wood, G. (2018). <em>Mastering Ethereum: Building smart contracts and DApps</em>. O'Reilly Media.</p>

<p align="justify">Buterin, V. (2014). <em>Ethereum white paper: A next-generation smart contract and decentralized application platform</em>. Ethereum Foundation. https://ethereum.org/en/whitepaper/</p>

<p align="justify">Chainlink. (n.d.). <em>Chainlink faucets</em>. https://faucets.chain.link/</p>

<p align="justify">Ethereum Foundation. (2025). <em>Ethereum developer documentation</em>. https://ethereum.org/en/developers/docs/</p>

<p align="justify">Foundry. (2025). <em>Foundry book</em>. https://book.getfoundry.sh/</p>

<p align="justify">MetaMask. (2025). <em>MetaMask developer documentation</em>. https://docs.metamask.io/</p>

<p align="justify">National Institute of Standards and Technology. (2015). <em>Secure hash standard (FIPS PUB 180-4)</em>. https://doi.org/10.6028/NIST.FIPS.180-4</p>

<p align="justify">OpenZeppelin. (2025). <em>OpenZeppelin contracts documentation</em>. https://docs.openzeppelin.com/contracts/</p>

<p align="justify">Solidity Team. (2025). <em>Solidity documentation</em>. https://docs.soliditylang.org/</p>
