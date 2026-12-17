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

<img src="images/01_file_simple_chat.png" width="700">

#### Pembahasan

---

## Tugas 1

### 1. Jalankan program tersebut sehingga muncul chat antar node satu dengan node lainnya. sila bereksperimen dengan cara menjalankan program tersebut.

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

### 2. Jelaskan bagian dalam program tersebut yang digunakan untuk:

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

---

Mengirim pesan

#### Pembahasan

---

### 2. DHT (Distributed Hash Table)

---

## 📝 Kesimpulan

---

## 🗒️ Referensi
