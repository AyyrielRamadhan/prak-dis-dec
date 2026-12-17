# Praktikum Minggu 12 - Teknologi P2P (Peer-to-Peer)

<p align="justify"><strong>Mata Kuliah:</strong> Praktikum Sistem Terdistribusi dan Terdesentralisasi</p>

<p align="justify"><strong>Topik:</strong> Teknologi P2P (Peer-to-Peer)</p>

---

## 🎯 Tujuan Praktikum

---

## 📚 Dasar Teori

---

## ⏩ Pembahasan Praktikum

### 0. Pengantar Teknologi P2P

Teknologi P2P terdiri atas sekumpulan nodes yang terhubung secara langsung tanpa adanya suatu server yang menjadi perantara. Jadi, node bisa berfungsi sebagai client sekaligus berfungsi sebagai server. Beberapa kemungkinan penggunaan teknologi ini adalah sebagai berikut:

1. Berbagai file / file sharing
2. Aplikasi Chat
3. Aplikasi games

---

### 1. Koneksi antar nodes

**simple_chat.py**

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

<img src="images/01_File simple chat.png" width="700">

#### Pembahasan

---

## Tugas 1

### 1. Jalankan program tersebut sehingga muncul chat antar node satu dengan node lainnya. sila bereksperimen dengan cara menjalankan program tersebut!

#### Pembahasan

Untuk menjalankan nya dapat menggunakan perintah

```bash
python3 simple_chat.py
```

Kemudian jalankan pada Terminal 1 dengan Port Lokal 5001 dan Terminal 2 dengan Port Lokal 5002. Setelah itu pada Terminal 1 isi IP Target dengan localhost dan IP Target isi dengan 5002 (agar mengarah/mengirim pesan ke IP Target nya yaitu 5002), begitu juga pada Terminal 2 isi IP Target dengan localhost dan IP Target isi dengan 5001 (agar mengarah/mengirim pesan ke IP Target nya yaitu 5001).

**_Mengirim Pesan dari Port 5001 ke Port 5002_**

_Pada Terminal 1:_

<img src="images/02_Kirim pesan dari port 5001 ke port 5002.png" width="700">

_Pada Terminal 2:_

<img src="images/03_Hasil pesan dari port 5001 ke port 5002.png" width="700">

**_Mengirim Pesan dari Port 5002 ke Port 5001_**

_Pada Terminal 2:_

<img src="images/04_Kirim pesan dari port 5002 ke port 5001.png" width="700">

_Pada Terminal 1:_

<img src="images/05_Hasil pesan dari port 5002 ke port 5001.png" width="700">

---

### 2. Jelaskan bagian dalam program tersebut!

Membuka port yang akan menerima dan mengirim pesan

#### Pembahasan

**file: simple_chat.py**

```python
# Membuka port untuk menerima pesan (di dalam fungsi terima_pesan)
server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server_socket.bind(('0.0.0.0', port_saya))
server_socket.listen(1)

# Membuka koneksi ke port peer tujuan untuk mengirim pesan (di dalam fungsi kirim_pesan)
client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
client_socket.connect((ip_tujuan, port_tujuan))
```

Program menggunakan protokol TCP (socket.SOCK_STREAM) di atas IPv4 (socket.AF_INET) untuk membuka jalur komunikasi. Pada sisi server, perintah bind(('0.0.0.0', port_saya)) mengikat socket ke seluruh alamat IP lokal pada nomor port yang dipilih, lalu listen(1) mengaktifkan port tersebut agar siap menerima koneksi masuk. Pada sisi client, connect((ip_tujuan, port_tujuan)) membuka koneksi keluar ke IP dan port server milik peer tujuan sehingga kedua node bisa saling terhubung secara langsung.

---

Menerima pesan

#### Pembahasan

**file: simple_chat.py**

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

Bagian penerimaan pesan dijalankan di dalam fungsi terima_pesan() yang dipanggil menggunakan thread terpisah (threading.Thread) supaya tidak mengganggu proses mengetik pesan. Perintah server_socket.accept() bertugas menunggu dan menerima koneksi dari peer lain. Setelah terhubung, koneksi.recv(1024) membaca data yang masuk hingga ukuran 1024 byte dalam satu kali penerimaan. Data byte tersebut kemudian diubah kembali menjadi teks menggunakan decode('utf-8') untuk ditampilkan ke layar, dan perulangan berhenti jika data kosong yang menandakan peer telah memutus koneksi.

---

Mengirim pesan

#### Pembahasan

```python
# Mengirim Pesan (di dalam fungsi kirim_pesan)
while True:
    pesan = input()
    if pesan.lower() == 'keluar':
        break
    client_socket.sendall(pesan.encode('utf-8'))
```

Bagian pengiriman pesan dijalankan di dalam fungsi kirim_pesan() pada alur utama program. Perintah input() mengambil teks pesan yang diketik pengguna melalui terminal. Jika pengguna mengetik 'keluar', perulangan dihentikan dan socket akan ditutup pada blok finally. Jika bukan 'keluar', teks diubah ke format byte dengan encode('utf-8') agar bisa melewati jaringan, lalu dikirim seluruhnya ke peer tujuan menggunakan client_socket.sendall(...).

---

### 2. DHT (Distributed Hash Table)

DHT merupakan mekanisme yang biasanya digunakan oleh teknologi P2P untuk pencarian data tanpa adanya server yang menyimpan semua data. Jika pernah menggunakan Bittorents, DHT merupakan salah satu komponen untuk pencarian dan koneksi ke node lainnya untuk keperluan mengambil file. Berikut adalah simulasi DHT menggunakan Python.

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

<img src="images/06_File dht.png" width="700">

#### Pembahasan

---

## Tugas 2

### 1. Menjalankan Program!

```bash
python3 dht.py
```

<img src="images/07_Menjalankan dht.png" width="700">

---

### 2. Penjelasan singkat, apa yang dilakukan oleh program tersebut!

#### Pembahasan

Program dht.py mensimulasikan cara kerja Distributed Hash Table (DHT) pada jaringan P2P tanpa server pusat untuk menyimpan dan mencari data. Program membuat tiga node (Node A, Node B, Node C), lalu mengubah nama masing-masing node menjadi ID unik menggunakan hash SHA-1 8-bit (rentang nilai 0 sampai 255) dan mengurutkannya dalam struktur lingkaran (ring). Saat file disimpan, nama file ikut di-hash menjadi key_data, lalu diarahkan ke node dengan ID terdekat yang lebih besar atau sama dengan key_data (jika tidak ada, memutar balik ke node ID terkecil). Saat proses pencarian dijalankan, program menghitung ulang hash nama file yang dicari, langsung menuju ke node yang bertanggung jawab atas ID tersebut, dan mengecek apakah file tersedia di penyimpanan lokal node itu.

---

### 3. Jelaskan Bagaimana DHT bisa digunakan untuk proses pencarian data yang berada pada node lainnya. Buat algoritmanya!

#### Pembahasan

Pada jaringan P2P dengan DHT, tidak ada server pusat yang mencatat di mana semua file disimpan. Setiap node dan setiap file berada di dalam ruang ID yang sama karena sama-sama dihitung menggunakan fungsi hash (hitung_hash_8bit). Dengan aturan penempatan yang konsisten (consistent hashing sederhana), setiap node mana pun di dalam jaringan bisa langsung menghitung key_data dari nama file yang dicari dan menebak dengan pasti node mana yang seharusnya menyimpan data tersebut tanpa perlu bertanya ke semua node satu per satu.

Proses pencarian data pada DHT dimulai dengan memasukkan nama_file yang ingin dicari serta menyiapkan daftar_node yang sudah diurutkan menaik berdasarkan node.id. Setelah itu, sistem menghitung nilai hash dari nama_file menggunakan fungsi hitung_hash_8bit berbasis SHA-1 dengan mengambil dua karakter heksadesimal terakhir lalu mengubahnya ke bentuk desimal untuk menghasilkan key_data. Selanjutnya, proses routing dilakukan dengan menelusuri setiap node di dalam daftar_node dari ID terkecil ke terbesar. Node pertama yang memiliki node.id lebih besar atau sama dengan key_data langsung ditetapkan sebagai node_target dan penelusuran dihentikan. Jika nilai key_data melampaui ID node terbesar sehingga tidak ada node yang memenuhi syarat tersebut, sistem akan memutar balik dan memilih node pertama (daftar_node[0]) sebagai node_target. Permintaan pencarian kemudian diarahkan ke penyimpanan lokal node_target. Apabila key_data ditemukan di dalam penyimpanan_lokal, sistem menampilkan status [SUKSES] beserta isi kontennya, sedangkan jika tidak ditemukan, sistem menampilkan status [GAGAL] yang menandakan data tidak ada di jaringan, lalu proses selesai.

---

### 3. Torrent

Torrent adalah teknologi berbagi file peer-to-peer (P2P) yang memungkinkan
pengguna mengunduh dan mengunggah file langsung antar perangkat tanpa melalui server pusat. Teknologi ini biasanya digunakan untuk mendistribusikan file berukuran sangat besar secara cepat dan efisien. Salah satu resources di Web yang menyediakan torrent untuk berbagai ISO dari Linux dan / atau berbagai sistem operasi bebas serta software bebas lainnya adalah https://fosstorrents.com/.

<img src="images/08_Web berbagai ISO.png" width="700">

#### Pembahasan

---

Karena pada praktikum ini dilakukan menggunakan operasi sistem Linux Mint, maka install file .torrent nya khusus Linux Mint Cinnamon

<img src="images/09_Install file torrent khusus linux mint.png" width="700">

#### Pembahasan

---

Kemudian pindahkan file .torrent ke direktori kerja dan cek isi nya:

```bash
mv ~/Downloads/*.torrent ~/Desktop/prak-dis-dec/12/
ls -la ~/Desktop/prak-dis-dec/12/
```

<img src="images/10_Pindahkan file torrent dan cek isi.png" width="700">

#### Pembahasan

---

Kemudian buat file read_torrent.py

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

<img src="images/11_File read torrent.png" width="700">

#### Pembahasan

---

## Tugas 3

### 1. Jalankan program!

#### Pembahasan

Untuk menjalankan dapat menggunakan perintah berikut:

```bash
source ~/venv-modul12/bin/activate
python3 read_torrent.py
```

<img src="images/12_Menjalankan file torrent.png" width="700">

Setelah dijalankan, program membaca file linuxmint-22.3-cinnamon-64bit.iso.torrent dan menampilkan metadata penting berupa URL tracker, nama file ISO, ukuran file, ukuran per potongan (piece length), nilai info hash SHA-1, serta total potongan (pieces).

---

### 2. Jelaskan mengapa program tersebut memberi output seperti saat dijalankan!

#### Pembahasan

File .torrent tidak menyimpan isi file ISO secara langsung, melainkan menyimpan metadata yang di-encode menggunakan format bencoding. Saat program read_torrent.py dijalankan, setiap baris output dihasilkan melalui proses berikut:

- bcoding.bdecode(f) membaca isi file .torrent dalam mode biner ('rb') lalu mengubahnya dari format bencoding menjadi struktur dictionary Python agar setiap atribut bisa diakses dengan mudah.

- [TRACKER URL] diambil dari kunci 'announce' yang berisi alamat server tracker. Server inilah yang nantinya digunakan oleh client untuk mencari daftar seed dan leech yang membagikan file tersebut.

- [NAMA FILE], [UKURAN FILE], dan [UKURAN PIECE] diambil dari dictionary 'info' yang masing-masing merujuk pada kunci 'name', 'length', dan 'piece length'. Ukuran total file dan ukuran setiap potongan (piece) ditampilkan dalam satuan byte.

- [INFO HASH] dihitung dengan melakukan encode ulang bagian 'info' menggunakan bcoding.bencode(info), lalu di-hash memakai algoritma hashlib.sha1(...) dalam format heksadesimal. Nilai ini berfungsi sebagai identitas unik file di dalam jaringan BitTorrent.

- [TOTAL PIECES] diperoleh dari len(info.get('pieces')) // 20. Angka 20 dipakai karena setiap potongan file memiliki satu hash SHA-1 berukuran 20 byte di dalam field 'pieces', sehingga panjang total byte dibagi 20 menghasilkan jumlah potongan file sebenarnya.

---

### 3. Ubahlah program tersebut sehingga lebih fleksibel: nama file .torrent yang akan dilihat metadata-nya menjadi argumen / parameter dari read_torrent.py!

#### Pembahasan

Agar nama file .torrent tidak perlu ditulis permanen (hardcoded) di dalam kode, kita bisa menambahkan modul bawaan Python sys dan membaca argumen baris perintah melalui sys.argv[1].

```bash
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

<img src="images/13_Update file read torrent.png" width="700">

#### Pembahasan

---

Kemudian dijalankan dengan menggunakan perintah

```bash
python3 read_torrent.py linuxmint-22.3-cinnamon-64bit.iso.torrent
```

<img src="images/14_Menjalankan file torrent update.png" width="700">

#### Pembahasan

---

## 📝 Kesimpulan

---

## 🗒️ Referensi
