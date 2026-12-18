# Praktikum Minggu 12 - Teknologi P2P (Peer-to-Peer)

<p align="justify"><strong>Mata Kuliah:</strong> Praktikum Sistem Terdistribusi dan Terdesentralisasi</p>

<p align="justify"><strong>Topik:</strong> Teknologi P2P (Peer-to-Peer)</p>

---

## 🎯 Tujuan Praktikum

1. Memahami konsep dasar Peer-to-Peer (P2P) serta peran node yang dapat berfungsi sebagai client sekaligus server.
2. Membangun komunikasi dua arah antar node menggunakan socket TCP dan threading pada Python.
3. Memahami cara kerja Distributed Hash Table (DHT) untuk menyimpan dan mencari data pada jaringan P2P.
4. Memahami struktur metadata file `.torrent` dan cara membacanya menggunakan Python.
5. Memodifikasi program pembaca metadata torrent agar dapat menerima nama file `.torrent` melalui argumen baris perintah.

---

## 📚 Dasar Teori

<p align="justify"><strong>Peer-to-Peer (P2P).</strong> Jaringan P2P adalah arsitektur terdistribusi yang menghubungkan sejumlah node secara langsung tanpa bergantung pada satu server pusat. Setiap node berperan sebagai client sekaligus server sehingga dapat meminta maupun menyediakan layanan atau data kepada node lain. Teknologi ini umum digunakan untuk berbagi file, aplikasi chat, dan game karena tidak memiliki titik kegagalan tunggal pada satu server pusat.</p>

<p align="justify"><strong>Socket TCP dan Multithreading.</strong> Komunikasi antar node pada praktikum ini menggunakan socket TCP (<code>socket.AF_INET</code> dan <code>socket.SOCK_STREAM</code>) yang menyediakan aliran data andal dan berurutan melalui alamat IP dan port. Sisi penerima melakukan <code>bind</code>, <code>listen</code>, dan <code>accept</code>, sedangkan sisi pengirim melakukan <code>connect</code> lalu mengirim data dengan <code>sendall</code> dan menerima data dengan <code>recv</code>. Data teks dikonversi ke byte menggunakan <code>encode('utf-8')</code> sebelum dikirim dan dikembalikan menjadi teks menggunakan <code>decode('utf-8')</code>. Thread daemon digunakan agar proses menerima pesan dapat berjalan bersamaan dengan proses mengetik dan mengirim pesan.</p>

<p align="justify"><strong>Distributed Hash Table (DHT).</strong> DHT adalah struktur data terdistribusi berbentuk tabel pasangan key-value yang tersebar di seluruh node tanpa indeks terpusat. Setiap node dan setiap data dipetakan ke ruang ID yang sama menggunakan fungsi hash, lalu ditempatkan pada ring berdasarkan aturan consistent hashing, yaitu data disimpan pada node pertama yang ID-nya lebih besar atau sama dengan key data. Jika tidak ada node yang memenuhi, pencarian berputar kembali ke node dengan ID terkecil. Mekanisme routing semacam ini membuat setiap node dapat menentukan lokasi data secara langsung tanpa menanyakannya ke semua node, seperti pada sistem Chord dan Kademlia.</p>

<p align="justify"><strong>BitTorrent dan File Torrent.</strong> Torrent adalah teknologi berbagi file P2P yang mendistribusikan file langsung antar peer. File <code>.torrent</code> tidak memuat isi file sebenarnya, melainkan metadata berformat bencoding yang berisi alamat tracker (<code>announce</code>) dan dictionary <code>info</code> yang memuat nama file, ukuran file, ukuran piece, serta kumpulan hash SHA-1 setiap piece. Karena setiap hash piece berukuran 20 byte, jumlah piece dihitung dengan membagi panjang field <code>pieces</code> dengan 20. Nilai <strong>info hash</strong> diperoleh dari hash SHA-1 terhadap bagian <code>info</code> yang di-bencode ulang dan berfungsi sebagai identitas unik torrent di jaringan. Pada Python, pembacaan metadata dilakukan dengan pustaka <code>bcoding</code> dan <code>hashlib</code>, sedangkan <code>sys.argv</code> digunakan untuk mengambil argumen dari baris perintah.</p>

---

## ⏩ Pembahasan Praktikum

### 0. Pengantar Teknologi P2P

<p align="justify">Teknologi P2P terdiri atas sekumpulan nodes yang terhubung secara langsung tanpa adanya suatu server yang menjadi perantara. Jadi, node bisa berfungsi sebagai client sekaligus berfungsi sebagai server. Beberapa kemungkinan penggunaan teknologi ini adalah sebagai berikut:</p>

1. Berbagai file / file sharing
2. Aplikasi Chat
3. Aplikasi games

---

### 1. Koneksi antar nodes

<p align="justify"><strong>simple_chat.py</strong></p>

```python
import socket
import threading
import sys
import time

def terima_pesan(port_saya):
    server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    try:
        server_socket.bind(('0.0.0.0', port_saya))
        server_socket.listen(1)
        print(f"\n[SERVER] Mendengarkan di port {port_saya}...", file=sys.stderr)
        koneksi, alamat_peer = server_socket.accept()
        print(f"\n[SERVER] Terhubung dengan peer: {alamat_peer}", file=sys.stderr)
        while True:
            data = koneksi.recv(1024)
            if not data:
                print("\n[SERVER] Peer memutuskan koneksi.", file=sys.stderr)
                break
            print(f"\n[Peer]: {data.decode('utf-8')}")
    except Exception as e:
        print(f"[SERVER] Error: {e}", file=sys.stderr)
    finally:
        server_socket.close()

def kirim_pesan(ip_tujuan, port_tujuan):
    client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    print(f"[CLIENT] Mencoba terhubung ke {ip_tujuan}:{port_tujuan}...", file=sys.stderr)
    try:
        client_socket.connect((ip_tujuan, port_tujuan))
        print("[CLIENT] Sukses terhubung!", file=sys.stderr)
        print("Silakan ketik pesan dan tekan Enter (Ketik 'keluar' untuk berhenti):")
        while True:
            pesan = input()
            if pesan.lower() == 'keluar':
                break
            client_socket.sendall(pesan.encode('utf-8'))
    except Exception as e:
        print(f"[CLIENT] Gagal terhubung atau mengirim pesan: {e}", file=sys.stderr)
    finally:
        client_socket.close()

if __name__ == "__main__":
    print("=== Praktikum Modul 12 Sub 01 ===")
    port_lokal = int(input("Masukkan PORT LOKAL untuk server Anda (contoh: 5001): "))
    thread_server = threading.Thread(target=terima_pesan, args=(port_lokal,))
    thread_server.daemon = True
    thread_server.start()

    time.sleep(1)

    print("\n--- Konfigurasi Hubungan ke Peer Lain ---")
    ip_target = input("Masukkan IP TARGET (Peer tujuan, contoh: 192.168.1.10 atau localhost): ")
    port_target = int(input("Masukkan PORT TARGET (Port server peer tujuan): "))
    kirim_pesan(ip_target, port_target)
    print("\nProgram Selesai.")
```

<p align="center">
  <img src="images/01_File simple chat.png" width="700" alt="Kode program simple_chat.py">
</p>
<p align="center"><em>Gambar 1. Kode program simple_chat.py</em></p>

#### Pembahasan

<p align="justify">Program <code>simple_chat.py</code> membangun komunikasi chat dua arah antar dua node tanpa server perantara dengan memanfaatkan socket TCP dan threading. Fungsi <code>terima_pesan()</code> membuka port lokal pada alamat <code>0.0.0.0</code>, menunggu koneksi peer, lalu membaca dan menampilkan pesan yang masuk, sedangkan fungsi <code>kirim_pesan()</code> terhubung ke IP dan port peer tujuan kemudian mengirim pesan yang diketik pengguna. Penerimaan pesan dijalankan pada thread daemon terpisah agar proses membaca pesan tidak menghalangi pengguna saat mengetik pesan balasan. Dengan struktur ini setiap program dapat menerima dan mengirim pesan sekaligus, sehingga node berperan sebagai client dan server seperti konsep dasar jaringan P2P.</p>

---

## Tugas 1

### 1. Jalankan program tersebut sehingga muncul chat antar node satu dengan node lainnya. sila bereksperimen dengan cara menjalankan program tersebut!

#### Pembahasan

```bash
python3 simple_chat.py
```

<p align="justify">Program dijalankan pada dua terminal dengan port lokal yang berbeda, yaitu Terminal 1 menggunakan port 5001 dan Terminal 2 menggunakan port 5002. Setelah server pada masing-masing terminal aktif, Terminal 1 diarahkan ke <code>localhost</code> port 5002 sedangkan Terminal 2 diarahkan ke <code>localhost</code> port 5001 agar keduanya saling terhubung sebagai peer. Pada percobaan pertama Terminal 1 mengirim pesan dan Terminal 2 menampilkannya, lalu pada percobaan kedua Terminal 2 mengirim balasan dan Terminal 1 menerimanya. Kemunculan alamat peer <code>('127.0.0.1', ...)</code> dan pesan <code>[Peer]</code> pada kedua terminal membuktikan komunikasi TCP dua arah berhasil dilakukan secara langsung antar node.</p>

<p align="center"><strong><em>Mengirim Pesan dari Port 5001 ke Port 5002</em></strong></p>

<p align="center">
  <img src="images/02_Kirim pesan dari port 5001 ke port 5002.png" width="700" alt="Pengiriman pesan dari port 5001 ke port 5002 pada Terminal 1">
</p>
<p align="center"><em>Gambar 2. Pengiriman pesan dari port 5001 ke port 5002 pada Terminal 1</em></p>

<p align="center">
  <img src="images/03_Hasil pesan dari port 5001 ke port 5002.png" width="700" alt="Pesan dari port 5001 ke port 5002 yang diterima pada Terminal 2">
</p>
<p align="center"><em>Gambar 3. Pesan dari port 5001 ke port 5002 yang diterima pada Terminal 2</em></p>

<p align="center"><strong><em>Mengirim Pesan dari Port 5002 ke Port 5001</em></strong></p>

<p align="center">
  <img src="images/04_Kirim pesan dari port 5002 ke port 5001.png" width="700" alt="Pengiriman pesan dari port 5002 ke port 5001 pada Terminal 2">
</p>
<p align="center"><em>Gambar 4. Pengiriman pesan dari port 5002 ke port 5001 pada Terminal 2</em></p>

<p align="center">
  <img src="images/05_Hasil pesan dari port 5002 ke port 5001.png" width="700" alt="Pesan dari port 5002 ke port 5001 yang diterima pada Terminal 1">
</p>
<p align="center"><em>Gambar 5. Pesan dari port 5002 ke port 5001 yang diterima pada Terminal 1</em></p>

---

### 2. Jelaskan bagian dalam program tersebut!

<p align="justify">Membuka port yang akan menerima dan mengirim pesan</p>

#### Pembahasan

<p align="justify"><strong>file: simple_chat.py</strong></p>

```python
# Membuka port untuk menerima pesan (di dalam fungsi terima_pesan)
server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server_socket.bind(('0.0.0.0', port_saya))
server_socket.listen(1)

# Membuka koneksi ke port peer tujuan untuk mengirim pesan (di dalam fungsi kirim_pesan)
client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
client_socket.connect((ip_tujuan, port_tujuan))
```

<p align="justify">Program menggunakan protokol TCP (<code>socket.SOCK_STREAM</code>) di atas IPv4 (<code>socket.AF_INET</code>) untuk membuka jalur komunikasi. Pada sisi server, <code>bind(('0.0.0.0', port_saya))</code> mengikat socket ke seluruh alamat IP lokal pada port yang dipilih, lalu <code>listen(1)</code> mengaktifkan port tersebut agar siap menerima koneksi masuk. Pada sisi client, <code>connect((ip_tujuan, port_tujuan))</code> membuka koneksi keluar ke IP dan port server milik peer tujuan sehingga kedua node dapat saling terhubung secara langsung.</p>

---

<p align="justify">Menerima pesan</p>

#### Pembahasan

<p align="justify"><strong>file: simple_chat.py</strong></p>

```python
# Menerima Pesan (di dalam fungsi terima_pesan)
koneksi, alamat_peer = server_socket.accept()
while True:
    data = koneksi.recv(1024)
    if not data:
        print("\n[SERVER] Peer memutuskan koneksi.", file=sys.stderr)
        break
    print(f"\n[Peer]: {data.decode('utf-8')}")
```

<p align="justify">Bagian penerimaan pesan dijalankan di dalam fungsi <code>terima_pesan()</code> yang dipanggil menggunakan thread terpisah (<code>threading.Thread</code>) supaya tidak mengganggu proses mengetik pesan. Perintah <code>server_socket.accept()</code> menunggu dan menerima koneksi dari peer lain, kemudian <code>koneksi.recv(1024)</code> membaca data yang masuk hingga ukuran 1024 byte. Data byte tersebut diubah kembali menjadi teks menggunakan <code>decode('utf-8')</code> untuk ditampilkan ke layar. Perulangan berhenti ketika data kosong karena peer telah memutus koneksi.</p>

---

<p align="justify">Mengirim pesan</p>

#### Pembahasan

<p align="justify"><strong>file: simple_chat.py</strong></p>

```python
# Mengirim Pesan (di dalam fungsi kirim_pesan)
while True:
    pesan = input()
    if pesan.lower() == 'keluar':
        break
    client_socket.sendall(pesan.encode('utf-8'))
```

<p align="justify">Bagian pengiriman pesan dijalankan di dalam fungsi <code>kirim_pesan()</code> pada alur utama program. Perintah <code>input()</code> mengambil teks pesan yang diketik pengguna melalui terminal, sedangkan <code>pesan.lower() == 'keluar'</code> menjadi kondisi untuk menghentikan perulangan. Jika bukan <code>keluar</code>, teks diubah ke format byte dengan <code>encode('utf-8')</code> agar dapat melewati jaringan, lalu dikirim seluruhnya ke peer tujuan menggunakan <code>client_socket.sendall(...)</code>. Setelah perulangan selesai, blok <code>finally</code> menutup socket agar koneksi dibersihkan.</p>

---

### 2. DHT (Distributed Hash Table)

<p align="justify">DHT merupakan mekanisme yang biasanya digunakan oleh teknologi P2P untuk pencarian data tanpa adanya server yang menyimpan semua data. Jika pernah menggunakan Bittorents, DHT merupakan salah satu komponen untuk pencarian dan koneksi ke node lainnya untuk keperluan mengambil file. Berikut adalah simulasi DHT menggunakan Python.</p>

```python
import hashlib

def hitung_hash_8bit(teks):
    sha1 = hashlib.sha1(teks.encode('utf-8')).hexdigest()
    return int(sha1[-2:], 16)

class NodeP2P:
    def __init__(self, nama_node):
        self.nama = nama_node
        self.id = hitung_hash_8bit(nama_node)
        self.penyimpanan_lokal = {}
        print(f"Node '{self.nama}' berhasil dibuat dengan ID: {self.id}")

class LingkaranDHT:
    def __init__(self):
        self.daftar_node = []

    def tambah_node(self, node):
        self.daftar_node.append(node)
        self.daftar_node.sort(key=lambda x: x.id)

    def cari_node_terdekat(self, key_data):
        for node in self.daftar_node:
            if node.id >= key_data:
                return node
        return self.daftar_node[0]

    def simpan_data(self, nama_file, isi_konten):
        key_data = hitung_hash_8bit(nama_file)
        node_target = self.cari_node_terdekat(key_data)
        node_target.penyimpanan_lokal[key_data] = (nama_file, isi_konten)
        print(f"[SIMPAN] File '{nama_file}' (Key ID: {key_data}) disimpan di Node '{node_target.nama}' (Node ID: {node_target.id})")

    def cari_data(self, nama_file):
        key_data = hitung_hash_8bit(nama_file)
        node_target = self.cari_node_terdekat(key_data)
        print(f"\n[PENCARIAN] Mencari file '{nama_file}' dengan Key ID: {key_data}...")
        print(f"[ROUTING] Request diarahkan ke Node terdekat: '{node_target.nama}' (Node ID: {node_target.id})")
        if key_data in node_target.penyimpanan_lokal:
            nama, konten = node_target.penyimpanan_lokal[key_data]
            print(f"[SUKSES] Data ditemukan! Isi konten: '{konten}'")
        else:
            print("[GAGAL] Data tidak ditemukan di jaringan.")

if __name__ == "__main__":
    print("=== Praktikum Modul 12 Teknologi P2P Simulasi Distributed Hash Table (DHT) ===")
    dht = LingkaranDHT()
    node_a = NodeP2P("Node A")
    node_b = NodeP2P("Node B")
    node_c = NodeP2P("Node C")

    dht.tambah_node(node_a)
    dht.tambah_node(node_b)
    dht.tambah_node(node_c)

    print("\nUrutan Node dalam Lingkaran DHT (Ring):")
    for n in dht.daftar_node:
        print(f" -> Node ID: {n.id} ({n.nama})")

    dht.simpan_data("tugas_jaringan.pdf", "Konten: Laporan Praktikum Modul 1")
    dht.simpan_data("foto_makrab.jpg", "Konten: Data biner gambar makrab angkatan")
    dht.simpan_data("source_code.py", "Konten: print('Hello P2P')")

    dht.cari_data("tugas_jaringan.pdf")
    dht.cari_data("source_code.py")
    dht.cari_data("praktikum.py")
```

<p align="center">
  <img src="images/06_File dht.png" width="700" alt="Kode program dht.py">
</p>
<p align="center"><em>Gambar 6. Kode program dht.py</em></p>

#### Pembahasan

<p align="justify">Program <code>dht.py</code> menyimulasikan penyimpanan dan pencarian data terdistribusi pada jaringan P2P menggunakan fakta bahwa nama node dan nama file di-hash ke ruang ID yang sama. Fungsi <code>hitung_hash_8bit()</code> mengambil dua karakter heksadesimal terakhir dari hash SHA-1 sehingga menghasilkan ID 0 sampai 255, lalu <code>NodeP2P</code> menyimpan nama, ID, dan <code>penyimpanan_lokal</code> milik setiap node. Kelas <code>LingkaranDHT</code> mengurutkan node berdasarkan ID untuk membentuk ring, kemudian <code>cari_node_terdekat()</code> memilih node penerus pertama dengan <code>id &gt;= key_data</code> atau kembali ke node pertama jika key melewati node terbesar. Melalui <code>simpan_data()</code> dan <code>cari_data()</code>, program menunjukkan bahwa routing DHT dapat menentukan node tujuan hanya dari hash nama file tanpa perlu memeriksa seluruh node.</p>

---

## Tugas 2

### 1. Menjalankan Program!

#### Pembahasan

```bash
python3 dht.py
```

<p align="center">
  <img src="images/07_Menjalankan dht.png" width="700" alt="Hasil menjalankan program dht.py">
</p>
<p align="center"><em>Gambar 7. Hasil menjalankan program dht.py</em></p>

<p align="justify">Program dijalankan dengan perintah <code>python3 dht.py</code> dan menghasilkan ID Node A sebesar 129, Node B sebesar 217, dan Node C sebesar 92. Urutan ring menjadi Node C (92), Node A (129), lalu Node B (217) karena daftar node diurutkan menaik berdasarkan ID. File <code>tugas_jaringan.pdf</code> (key 115) dan <code>foto_makrab.jpg</code> (key 124) disimpan pada Node A, sedangkan <code>source_code.py</code> (key 159) disimpan pada Node B. Pencarian <code>praktikum.py</code> dengan key 68 diarahkan ke Node C karena key lebih kecil dari ID terkecil sehingga ring berputar kembali, dan hasilnya <code>[GAGAL]</code> karena data tersebut memang tidak pernah disimpan.</p>

---

### 2. Penjelasan singkat, apa yang dilakukan oleh program tersebut!

#### Pembahasan

<p align="justify">Program <code>dht.py</code> mensimulasikan cara kerja Distributed Hash Table pada jaringan P2P tanpa server pusat untuk menyimpan dan mencari data. Program membuat tiga node (Node A, Node B, Node C), mengubah nama masing-masing node menjadi ID unik menggunakan hash SHA-1 8-bit pada rentang 0 sampai 255, lalu mengurutkannya dalam struktur ring. Saat file disimpan, nama file ikut di-hash menjadi <code>key_data</code> dan diarahkan ke node dengan ID terdekat yang lebih besar atau sama dengan key tersebut, atau memutar balik ke node ID terkecil jika tidak ada. Saat pencarian dijalankan, program menghitung ulang hash nama file, menuju node yang bertanggung jawab atas ID tersebut, lalu memeriksa apakah file tersedia di <code>penyimpanan_lokal</code> node itu.</p>

---

### 3. Jelaskan Bagaimana DHT bisa digunakan untuk proses pencarian data yang berada pada node lainnya. Buat algoritmanya!

#### Pembahasan

<p align="justify">Pada jaringan P2P dengan DHT, setiap node dan setiap file dipetakan ke ruang ID yang sama menggunakan fungsi hash sehingga node mana pun dapat menghitung sendiri lokasi data tanpa indeks terpusat. Algoritma pencariannya adalah: (1) hitung <code>key_data = hitung_hash_8bit(nama_file)</code> menggunakan SHA-1 dua digit heksadesimal terakhir; (2) gunakan <code>daftar_node</code> yang sudah diurutkan menaik berdasarkan <code>node.id</code>; (3) telusuri node dari ID terkecil dan pilih node pertama yang memenuhi <code>node.id &gt;= key_data</code> sebagai <code>node_target</code>; (4) jika tidak ada node yang memenuhi, putar balik dan pilih <code>daftar_node[0]</code>; (5) arahkan permintaan ke <code>penyimpanan_lokal</code> milik <code>node_target</code>, lalu tampilkan <code>[SUKSES]</code> beserta konten jika <code>key_data</code> ditemukan atau <code>[GAGAL]</code> jika tidak. Karena penempatan dan pencarian memakai aturan hash yang sama, permintaan dapat langsung diarahkan ke node yang tepat tanpa harus menanyakan semua node satu per satu.</p>

---

### 3. Torrent

<p align="justify">Torrent adalah teknologi berbagi file peer-to-peer (P2P) yang memungkinkan pengguna mengunduh dan mengunggah file langsung antar perangkat tanpa melalui server pusat. Teknologi ini biasanya digunakan untuk mendistribusikan file berukuran sangat besar secara cepat dan efisien. Salah satu resources di Web yang menyediakan torrent untuk berbagai ISO dari Linux dan / atau berbagai sistem operasi bebas serta software bebas lainnya adalah https://fosstorrents.com/.</p>

<p align="center">
  <img src="images/08_Web berbagai ISO.png" width="700" alt="Halaman FOSS Torrents yang menyediakan torrent berbagai ISO Linux">
</p>
<p align="center"><em>Gambar 8. Halaman FOSS Torrents yang menyediakan torrent berbagai ISO Linux</em></p>

#### Pembahasan

<p align="justify">Torrent bekerja dengan mendistribusikan file langsung antar peer melalui metadata yang tersimpan dalam file <code>.torrent</code>, bukan melalui satu server pusat. Pada praktikum ini halaman FOSS Torrents ditampilkan sebagai sumber file torrent resmi untuk berbagai distribusi Linux, termasuk Linux Mint. Halaman tersebut menunjukkan bahwa setiap distribusi memiliki tombol unduh torrent yang nantinya menghasilkan file <code>.torrent</code> berisi alamat tracker dan informasi file. Dengan memahami metadata tersebut, client torrent dapat menemukan peer lain dan memverifikasi potongan file yang diunduh.</p>

---

<p align="justify">Karena pada praktikum ini dilakukan menggunakan operasi sistem Linux Mint, maka install file .torrent nya khusus Linux Mint Cinnamon</p>

<p align="center">
  <img src="images/09_Install file torrent khusus linux mint.png" width="700" alt="Halaman unduh torrent Linux Mint 22.3 Cinnamon">
</p>
<p align="center"><em>Gambar 9. Halaman unduh torrent Linux Mint 22.3 Cinnamon</em></p>

#### Pembahasan

<p align="justify">Karena sistem operasi yang digunakan adalah Linux Mint, file torrent yang dipilih adalah Linux Mint 22.3 Cinnamon (Zena) untuk arsitektur amd64 dengan ukuran sekitar 2.9 GiB. Halaman FOSS Torrents menampilkan bahwa torrent tersebut merupakan torrent resmi yang dibuat oleh Linux Mint dan menyediakan tombol <code>torrent</code> untuk mengunduhnya. File <code>.torrent</code> hasil unduhan inilah yang selanjutnya diletakkan di direktori kerja untuk dianalisis metadatanya menggunakan program Python.</p>

---

<p align="justify">Kemudian pindahkan file .torrent ke direktori kerja dan cek isi nya:</p>

```bash
mv ~/Downloads/*.torrent ~/Desktop/prak-dis-dec/12/
ls -la ~/Desktop/prak-dis-dec/12/
```

<p align="center">
  <img src="images/10_Pindahkan file torrent dan cek isi.png" width="700" alt="Memindahkan file torrent dan mengecek isi direktori kerja">
</p>
<p align="center"><em>Gambar 10. Memindahkan file torrent dan mengecek isi direktori kerja</em></p>

#### Pembahasan

<p align="justify">Perintah <code>mv ~/Downloads/*.torrent ~/Desktop/prak-dis-dec/12/</code> memindahkan file torrent hasil unduhan dari folder <code>Downloads</code> ke direktori kerja praktikum. Perintah <code>ls -la</code> kemudian menampilkan isi direktori tersebut, termasuk file <code>linuxmint-22.3-cinnamon-64bit.iso.torrent</code> berukuran 29757 byte. Keberadaan file ini memastikan program <code>read_torrent.py</code> dapat membuka file torrent menggunakan path relatif di direktori yang sama.</p>

---

<p align="justify">Kemudian buat file read_torrent.py</p>

```python
import bcoding
import hashlib

def baca_metadata_torrent(path_file_torrent):
    print(f"=== ANALISIS METADATA TORRENT: {path_file_torrent} ===")
    try:
        with open(path_file_torrent, 'rb') as f:
            data_torrent = bcoding.bdecode(f)

        print(f"[TRACKER URL]: {data_torrent.get('announce')}")
        info = data_torrent.get('info')

        if info:
            print(f"[NAMA FILE]   : {info.get('name')}")
            print(f"[UKURAN FILE] : {info.get('length')} bytes")
            print(f"[UKURAN PIECE]: {info.get('piece length')} bytes")

            info_bencoded = bcoding.bencode(info)
            info_hash = hashlib.sha1(info_bencoded).hexdigest()
            print(f"[INFO HASH]   : {info_hash}")

            jumlah_pieces = len(info.get('pieces')) // 20
            print(f"[TOTAL PIECES]: {jumlah_pieces} potongan")
    except FileNotFoundError:
        print("Gagal: File .torrent tidak ditemukan. Pastikan path benar.")
    except Exception as e:
        print(f"Error saat membaca torrent: {e}")

if __name__ == "__main__":
    baca_metadata_torrent("linuxmint-22.3-cinnamon-64bit.iso.torrent")
```

<p align="center">
  <img src="images/11_File read torrent.png" width="700" alt="Kode program read_torrent.py versi awal">
</p>
<p align="center"><em>Gambar 11. Kode program read_torrent.py versi awal</em></p>

#### Pembahasan

<p align="justify">Program <code>read_torrent.py</code> dibuat untuk membuka file <code>.torrent</code> dalam mode biner lalu mengubah isinya dari format bencoding menjadi dictionary Python menggunakan <code>bcoding.bdecode(f)</code>. Program mengambil alamat tracker dari kunci <code>announce</code> dan objek <code>info</code> untuk menampilkan nama file, ukuran file, serta ukuran piece. Bagian <code>info</code> kemudian di-bencode ulang dengan <code>bcoding.bencode(info)</code> dan di-hash menggunakan SHA-1 untuk menghasilkan info hash sebagai identitas unik torrent. Jumlah piece dihitung dengan <code>len(info.get('pieces')) // 20</code> karena setiap hash piece di dalam field <code>pieces</code> berukuran 20 byte, dan blok <code>try-except</code> disediakan untuk menangani file yang tidak ditemukan atau kesalahan pembacaan.</p>

---

## Tugas 3

### 1. Jalankan program!

#### Pembahasan

```bash
source ~/venv-modul12/bin/activate
python3 read_torrent.py
```

<p align="center">
  <img src="images/12_Menjalankan file torrent.png" width="700" alt="Hasil menjalankan read_torrent.py versi awal">
</p>
<p align="center"><em>Gambar 12. Hasil menjalankan read_torrent.py versi awal</em></p>

<p align="justify">Program dijalankan di dalam virtual environment <code>venv-modul12</code> menggunakan perintah <code>source ~/venv-modul12/bin/activate</code> agar pustaka <code>bcoding</code> tersedia, kemudian dijalankan dengan <code>python3 read_torrent.py</code>. Hasilnya program menampilkan tracker URL <code>udp://tracker.opentrackr.org:1337/announce</code>, nama file <code>linuxmint-22.3-cinnamon-64bit.iso</code>, ukuran file 3091660800 bytes, dan ukuran piece 2097152 bytes. Nilai info hash yang dihasilkan adalah <code>2fee37827d0b6dc81372a7affcd1e3dcb4110e64</code> dengan total 1475 potongan. Angka 1475 sesuai dengan perhitungan panjang field <code>pieces</code> dibagi 20 dan perkiraan jumlah piece yang diperlukan untuk file berukuran sekitar 3,09 GB.</p>

---

### 2. Jelaskan mengapa program tersebut memberi output seperti saat dijalankan!

#### Pembahasan

<p align="justify">File <code>.torrent</code> tidak menyimpan isi file ISO secara langsung, melainkan metadata yang di-encode menggunakan format bencoding sehingga <code>bcoding.bdecode(f)</code> mengubahnya menjadi dictionary Python. Nilai <code>[TRACKER URL]</code> diambil dari kunci <code>announce</code>, sedangkan <code>[NAMA FILE]</code>, <code>[UKURAN FILE]</code>, dan <code>[UKURAN PIECE]</code> diambil dari dictionary <code>info</code> pada kunci <code>name</code>, <code>length</code>, dan <code>piece length</code> yang ditampilkan dalam satuan byte. Nilai <code>[INFO HASH]</code> dihasilkan dengan meng-encode ulang bagian <code>info</code> menggunakan <code>bcoding.bencode(info)</code> lalu menghashnya dengan <code>hashlib.sha1(...)</code> dalam format heksadesimal sebagai identitas unik file di jaringan BitTorrent. Nilai <code>[TOTAL PIECES]</code> diperoleh dari <code>len(info.get('pieces')) // 20</code> karena field <code>pieces</code> menyimpan satu hash SHA-1 berukuran 20 byte untuk setiap potongan file. Dengan demikian seluruh baris output merupakan hasil pembacaan langsung dari metadata torrent, bukan hasil pengunduhan file ISO.</p>

---

### 3. Ubahlah program tersebut sehingga lebih fleksibel: nama file .torrent yang akan dilihat metadata-nya menjadi argumen / parameter dari read_torrent.py!

#### Pembahasan

<p align="justify">Agar nama file <code>.torrent</code> tidak perlu ditulis permanen (hardcoded) di dalam kode, program ditambahkan modul bawaan Python <code>sys</code> dan membaca argumen baris perintah melalui <code>sys.argv[1]</code>. Pada blok utama program diperiksa <code>len(sys.argv) &lt; 2</code>; jika argumen tidak tersedia, program menampilkan cara penggunaan, sedangkan jika tersedia, argumen pertama langsung dikirim ke fungsi <code>baca_metadata_torrent()</code>. Perubahan ini membuat program dapat menganalisis file torrent lain hanya dengan mengganti argumen saat menjalankan perintah tanpa mengubah kode sumber.</p>

```python
import sys
import bcoding
import hashlib

def baca_metadata_torrent(path_file_torrent):
    print(f"=== ANALISIS METADATA TORRENT: {path_file_torrent} ===")
    try:
        with open(path_file_torrent, 'rb') as f:
            data_torrent = bcoding.bdecode(f)

        print(f"[TRACKER URL]: {data_torrent.get('announce')}")
        info = data_torrent.get('info')

        if info:
            print(f"[NAMA FILE]   : {info.get('name')}")
            print(f"[UKURAN FILE] : {info.get('length')} bytes")
            print(f"[UKURAN PIECE]: {info.get('piece length')} bytes")

            info_bencoded = bcoding.bencode(info)
            info_hash = hashlib.sha1(info_bencoded).hexdigest()
            print(f"[INFO HASH]   : {info_hash}")

            jumlah_pieces = len(info.get('pieces')) // 20
            print(f"[TOTAL PIECES]: {jumlah_pieces} potongan")
    except FileNotFoundError:
        print("Gagal: File .torrent tidak ditemukan. Pastikan path benar.")
    except Exception as e:
        print(f"Error saat membaca torrent: {e}")

if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("Cara penggunaan: python3 read_torrent.py <namafile.torrent>")
    else:
        baca_metadata_torrent(sys.argv[1])
```

<p align="center">
  <img src="images/13_Update file read torrent.png" width="700" alt="Kode program read_torrent.py setelah diperbarui dengan argumen">
</p>
<p align="center"><em>Gambar 13. Kode program read_torrent.py setelah diperbarui dengan argumen</em></p>

#### Pembahasan

<p align="justify">Tangkapan layar file <code>read_torrent.py</code> yang diperbarui menunjukkan tambahan <code>import sys</code> serta pemeriksaan jumlah argumen pada blok <code>if __name__ == "__main__"</code>. Program kini memeriksa <code>len(sys.argv) &lt; 2</code> untuk menampilkan pesan cara penggunaan jika nama file tidak diberikan, dan memanggil <code>baca_metadata_torrent(sys.argv[1])</code> jika argumen tersedia. Nama file torrent yang sebelumnya ditulis langsung di dalam kode diganti dengan nilai argumen sehingga fungsi <code>baca_metadata_torrent()</code> tetap sama dan hanya sumber path-nya yang berubah. Perubahan ini menjadikan program lebih fleksibel untuk membaca metadata file <code>.torrent</code> apa pun.</p>

---

<p align="justify">Kemudian dijalankan dengan menggunakan perintah</p>

```bash
python3 read_torrent.py linuxmint-22.3-cinnamon-64bit.iso.torrent
```

<p align="center">
  <img src="images/14_Menjalankan file torrent update.png" width="700" alt="Hasil menjalankan read_torrent.py dengan argumen nama file">
</p>
<p align="center"><em>Gambar 14. Hasil menjalankan read_torrent.py dengan argumen nama file</em></p>

#### Pembahasan

<p align="justify">Program versi baru dijalankan di dalam virtual environment <code>venv-modul12</code> dengan menyertakan nama file <code>linuxmint-22.3-cinnamon-64bit.iso.torrent</code> sebagai argumen setelah <code>read_torrent.py</code>. Argumen tersebut diterima oleh <code>sys.argv[1]</code> dan diteruskan ke fungsi <code>baca_metadata_torrent()</code> sehingga judul analisis menampilkan nama file yang sama. Output yang muncul tetap sama dengan percobaan sebelumnya, yaitu tracker URL, nama file ISO, ukuran file 3091660800 bytes, ukuran piece 2097152 bytes, info hash <code>2fee37827d0b6dc81372a7affcd1e3dcb4110e64</code>, dan total 1475 potongan. Hasil ini membuktikan bahwa parameter nama file dari baris perintah berhasil digunakan tanpa perlu mengubah isi kode program.</p>

---

## 📝 Kesimpulan

<p align="justify">Praktikum Minggu 12 membahas teknologi Peer-to-Peer melalui tiga aktivitas utama, yaitu komunikasi chat antar node dengan socket TCP, simulasi Distributed Hash Table, dan pembacaan metadata file <code>.torrent</code>. Program <code>simple_chat.py</code> menunjukkan bahwa setiap node dapat berperan sebagai client sekaligus server dengan memanfaatkan <code>socket</code>, <code>threading</code>, serta mekanisme <code>bind</code>, <code>listen</code>, <code>accept</code>, <code>connect</code>, <code>sendall</code>, dan <code>recv</code>. Simulasi <code>dht.py</code> memperlihatkan cara consistent hashing pada ring DHT memetakan nama node dan nama file ke ruang ID yang sama sehingga pencarian data dapat diarahkan langsung ke node yang bertanggung jawab. Program <code>read_torrent.py</code> menunjukkan bahwa file <code>.torrent</code> berisi metadata bencoding yang dapat diuraikan untuk memperoleh tracker URL, informasi file, info hash SHA-1, dan jumlah piece, serta dapat dibuat fleksibel dengan memanfaatkan <code>sys.argv</code>. Secara keseluruhan praktikum ini memperkuat pemahaman tentang arsitektur terdesentralisasi, routing data, dan verifikasi integritas file pada sistem P2P.</p>

---

## 🗒️ Referensi

<p align="justify">Cohen, B. (2008). <em>BEP 3: The BitTorrent protocol specification</em>. BitTorrent.org. https://www.bittorrent.org/beps/bep_0003.html</p>

<p align="justify">FOSS Torrents. (n.d.). <em>Linux Mint downloads</em>. https://fosstorrents.com/distributions/linux-mint/</p>

<p align="justify">Maymounkov, P., &amp; Mazières, D. (2002). Kademlia: A peer-to-peer information system based on the XOR metric. In P. Druschel, F. Kaashoek, &amp; A. Rowstron (Eds.), <em>Peer-to-Peer Systems (IPTPS 2002)</em> (pp. 53–65). Springer. https://doi.org/10.1007/3-540-45748-8_5</p>

<p align="justify">Python Software Foundation. (n.d.-a). <em>hashlib — Secure hashes and message digests</em>. Python 3 documentation. https://docs.python.org/3/library/hashlib.html</p>

<p align="justify">Python Software Foundation. (n.d.-b). <em>socket — Low-level networking interface</em>. Python 3 documentation. https://docs.python.org/3/library/socket.html</p>

<p align="justify">Python Software Foundation. (n.d.-c). <em>sys — System-specific parameters and functions</em>. Python 3 documentation. https://docs.python.org/3/library/sys.html</p>

<p align="justify">Python Software Foundation. (n.d.-d). <em>threading — Thread-based parallelism</em>. Python 3 documentation. https://docs.python.org/3/library/threading.html</p>

<p align="justify">Stoica, I., Morris, R., Karger, D., Kaashoek, M. F., &amp; Balakrishnan, H. (2001). Chord: A scalable peer-to-peer lookup service for internet applications. <em>ACM SIGCOMM Computer Communication Review, 31</em>(4), 149–160. https://doi.org/10.1145/964723.383071</p>

<p align="justify">van Steen, M., &amp; Tanenbaum, A. S. (2023). <em>Distributed systems</em> (4th ed.). https://www.distributed-systems.net/index.php/books/ds4/</p>
