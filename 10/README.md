# Praktikum Minggu 10 - Data Terdistribusi

<p align="justify"><strong>Mata Kuliah:</strong> Praktikum Sistem Terdistribusi dan Terdesentralisasi</p>

<p align="justify"><strong>Topik:</strong> Data Terdistribusi</p>

---

## 🎯 Tujuan Praktikum

- Memahami konsep data terdistribusi dan distributed database dalam konteks sistem terdistribusi.
- Mampu menginstal serta mengonfigurasi YugabyteDB pada lingkungan Linux/WSL.
- Mampu membangun kluster tiga node dengan data placement berbasis fault tolerance zone.
- Memahami mekanisme sharding, tablet, serta perbedaan range sharding dan hash sharding.
- Menganalisis pengaruh distribusi data terhadap proses eksekusi kueri melalui EXPLAIN.

---

## 📚 Dasar Teori

### Data Terdistribusi

<div align="justify">

Data terdistribusi adalah data yang disimpan dan dikelola pada lebih dari satu node dalam sebuah jaringan, tetapi tetap diakses sebagai satu kesatuan sistem. Pendekatan ini dipakai untuk meningkatkan skalabilitas, ketersediaan, dan toleransi kegagalan karena beban serta data tidak bergantung pada satu mesin. Tantangan utamanya adalah menjaga konsistensi, replikasi, dan koordinasi antar-node.

</div>

### Distributed Database

<div align="justify">

Distributed database adalah basis data yang datanya tersebar pada beberapa lokasi fisik namun dikelola oleh satu sistem manajemen basis data. Karakteristiknya meliputi fragmentasi atau sharding, replikasi, transparansi lokasi, serta kemampuan melanjutkan layanan saat sebagian node gagal. Menurut Özsu dan Valduriez (2020), perancangan basis data terdistribusi harus menyeimbangkan otonomi lokal, konsistensi, dan biaya komunikasi.

</div>

### YugabyteDB dan Arsitekturnya

<div align="justify">

YugabyteDB adalah distributed SQL database open source yang kompatibel dengan PostgreSQL pada lapisan YSQL dan Cassandra pada lapisan YCQL. Arsitekturnya memisahkan query layer dari storage layer sehingga setiap node dapat melayani kueri sekaligus menyimpan data. Data disimpan dalam DocDB, yaitu penyimpanan terdistribusi dengan replikasi berbasis Raft, dan dikelola melalui perangkat `yugabyted` untuk pembuatan serta pemantauan kluster.

</div>

### Node dan Cluster

<div align="justify">

Node adalah satu instans server yang menjalankan proses YugabyteDB dan memiliki direktori data sendiri. Cluster adalah kumpulan node yang bekerja sebagai satu sistem, saling berbagi metadata, dan menyimpan replika data. Pada `yugabyted`, node pertama menjadi titik awal kluster, sedangkan node berikutnya bergabung melalui parameter `--join` dan alamat advertise masing-masing.

</div>

### Sharding

<div align="justify">

Sharding adalah proses memecah tabel menjadi bagian-bagian lebih kecil yang disebut tablet dan mendistribusikannya ke beberapa node. Pemetaan baris ke tablet bersifat deterministik berdasarkan primary key sehingga lokasi data dapat ditentukan tanpa memindai seluruh tabel. Sharding memungkinkan kueri diproses secara paralel dan mengurangi beban pada satu node.

</div>

### Range Sharding dan Hash Sharding

<div align="justify">

Range sharding membagi data berdasarkan rentang nilai primary key, misalnya 1–3, 4–6, dan seterusnya, sehingga urutan data tetap terjaga. Hash sharding menghitung nilai hash dari primary key sebelum menentukan tablet, sehingga distribusi data lebih merata tetapi urutan kunci tidak dipertahankan. Range sharding cocok untuk kueri rentang, sedangkan hash sharding cocok untuk pencarian titik dan penyebaran beban.

</div>

### Tablet

<div align="justify">

Tablet adalah unit dasar distribusi data pada YugabyteDB dan berperan seperti partisi yang dapat dipindahkan antar-node. Satu tabel dapat terdiri atas satu atau banyak tablet, tergantung konfigurasi split dan jumlah shard. Jumlah serta kondisi tablet dapat diperiksa melalui fungsi `yb_table_properties()` dan dashboard kluster.

</div>

### Distribusi Data dan Performa Query

<div align="justify">

Distribusi data memengaruhi jumlah tablet yang harus dibaca saat kueri dijalankan. Kueri titik dapat diarahkan ke satu tablet, kueri rentang hanya membaca tablet yang mencakup rentang tersebut, sedangkan kueri tanpa filter harus membaca seluruh tablet. Karena itu, pemilihan jenis sharding dan kolom primary key perlu disesuaikan dengan pola kueri agar distribusi data benar-benar meningkatkan performa.

</div>

---

## ⏩ Pembahasan Praktikum

### 0. Pengantar

Akses ke https://download.yugabyte.com. Pilih sesuai sistem operasi yang
digunakan:

<p align="center">
  <img src="images/01_Download_yugabyteDB.png" width="700">
  <br>
  <em>Gambar 1. Halaman unduh YugabyteDB dengan pilihan platform Linux.</em>
</p>

#### Pembahasan

<div align="justify">

Halaman unduh YugabyteDB digunakan untuk memperoleh paket instalasi sesuai sistem operasi. Pada praktikum ini dipilih platform Linux karena YugabyteDB dijalankan di lingkungan Linux, dalam hal ini melalui WSL. Halaman tersebut menampilkan pilihan versi STS dan perintah unduh untuk DB Server, sehingga pengguna dapat menyalin perintah `wget` dan menjalankannya di terminal. Pemilihan platform yang tepat penting agar paket biner yang diunduh sesuai dengan arsitektur sistem.

</div>

---

Untuk keperluan praktikum ini menggunakan LTS karena lebih menekankan pada stabilitas, security, dan dukungan / support level enterprise. Pilihan LTS biasanya sudah merupakan pilihan default. Jika akan mengubah, lihat pada sisi kanan atas:

<p align="center">
  <img src="images/02_Download_yugabyteDB.png" width="700">
  <br>
  <em>Gambar 2. Pemilihan versi V2025.2 (LTS) pada halaman unduh.</em>
</p>

<p align="center">
  <img src="images/03_Download_yugabyteDB.png" width="700">
  <br>
  <em>Gambar 3. Proses unduh paket YugabyteDB 2025.2.3.0 melalui wget.</em>
</p>

#### Pembahasan

<div align="justify">

Versi yang dipilih adalah V2025.2 (LTS) karena lebih menekankan stabilitas dan dukungan jangka panjang. Perintah `wget` berhasil mengunduh berkas `yugabyte-2025.2.3.0-b149-linux-x86_64.tar.gz` berukuran 479.131.040 bita (sekitar 457 MB) dari server software.yugabyte.com. Keluaran terminal menunjukkan proses unduh selesai dalam waktu sekitar 72 detik dengan kecepatan rata-rata 6,35 MB/s. Berkas `tar.gz` tersebut kemudian siap diekstrak pada tahap instalasi.

</div>

---

### 1. Instalasi

<ins>Ekstraksi</ins>

<p align="center">
  <img src="images/04_Instalasi_Ekstraksi.png" width="700">
  <br>
  <em>Gambar 4. Ekstraksi arsip YugabyteDB.</em>
</p>

#### Pembahasan

<div align="justify">

Berkas arsip diekstrak dengan perintah `tar -xvf` sehingga terbentuk direktori `yugabyte-2025.2.3.0`. Hasil ekstraksi memperlihatkan struktur direktori `bin`, `lib`, `postgres`, `python`, `share`, `tools`, dan `www` yang berisi komponen server, klien YSQL/YCQL, serta perkakas pendukung. Keberadaan direktori tersebut menandakan paket instalasi lengkap dan siap dijalankan. Tahap ini belum mengubah konfigurasi sistem, hanya menyediakan berkas biner YugabyteDB.

</div>

---

<ins>Pindahkan ke subdirektori</ins>

<p align="center">
  <img src="images/05_Instalasi_Pindahkan_Ke_Subdirektori.png" width="700">
  <br>
  <em>Gambar 5. Perintah pemindahan direktori hasil ekstraksi.</em>
</p>

<p align="center">
  <img src="images/06_Instalasi_Pindahkan_Ke_Subdirektori.png" width="700">
  <br>
  <em>Gambar 6. Isi direktori YugabyteDB setelah dipindahkan.</em>
</p>

#### Pembahasan

<div align="justify">

Direktori hasil ekstraksi dipindahkan ke `~/software/dbms/` agar seluruh komponen YugabyteDB berada pada satu lokasi yang tetap. Perintah `mv` dipakai untuk memindahkan direktori `yugabyte-2025.2.3.0` ke subdirektori tersebut. Setelah dipindahkan, isi direktori ditampilkan dengan `ls` dan menunjukkan struktur yang sama seperti hasil ekstraksi. Lokasi yang konsisten ini penting karena akan dirujuk oleh variabel `PATH` pada tahap berikutnya.

</div>

---

<ins>Buat Symlink</ins>

<p align="center">
  <img src="images/07_Instalasi_Buat_Symlink.png" width="700">
  <br>
  <em>Gambar 7. Pembuatan symlink yugabytedb.</em>
</p>

#### Pembahasan

<div align="justify">

Symlink `yugabytedb` dibuat dengan perintah `ln -s` agar menunjuk ke direktori `yugabyte-2025.2.3.0`. Hasil `ls -la` menunjukkan entri `yugabytedb -> yugabyte-2025.2.3.0`, sehingga perintah dan konfigurasi dapat memakai nama yang stabil. Dengan cara ini, pembaruan versi cukup mengubah arah symlink tanpa mengubah `PATH` atau skrip. Symlink juga mempermudah pengelolaan beberapa versi YugabyteDB di kemudian hari.

</div>

---

<ins>Kerjakan post install.sh</ins>

<p align="center">
  <img src="images/08_Post_Install_SH.png" width="700">
  <br>
  <em>Gambar 8. Eksekusi skrip post_install.sh.</em>
</p>

#### Pembahasan

<div align="justify">

Skrip `post_install.sh` dijalankan untuk menyelesaikan proses instalasi dan memeriksa pustaka kriptografi yang dipakai YugabyteDB. Keluaran menunjukkan berbagai pengujian OpenSSL FIPS module, seperti HMAC, SHA, AES, RSA, ECDSA, dan TLS KDF, semuanya berstatus Pass. Bagian akhir menampilkan `INSTALL PASSED` yang menandakan instalasi berhasil. Pemeriksaan ini relevan karena database terdistribusi mengandalkan enkripsi untuk keamanan komunikasi dan data.

</div>

---

<ins>Ubah ulimit</ins>

Untuk mengubah ulimit dapat menggunakan perintah:

```bash
sudo nano /etc/security/limits.conf
```

<p align="center">
  <img src="images/09_Ubah_Ulimit.png" width="700">
  <br>
  <em>Gambar 9. Membuka berkas limits.conf dengan sudo nano.</em>
</p>

Lalu tambahkan parameter ulimit berikut:

```text
* soft core unlimited
* hard core unlimited
* soft data unlimited
* hard data unlimited
* soft fsize unlimited
* hard fsize unlimited
* soft sigpending 119934
* hard sigpending 119934
* soft memlock 64
* hard memlock 64
* soft rss unlimited
* hard rss unlimited
* soft nofile 1048576
* hard nofile 1048576
* soft msgqueue 819200
* hard msgqueue 819200
* soft stack 8192
* hard stack 8192
* soft cpu unlimited
* hard cpu unlimited
* soft nproc 12000
* hard nproc 12000
* soft locks unlimited
* hard locks unlimited
```

<p align="center">
  <img src="images/10_Ubah_Ulimit.png" width="700">
  <br>
  <em>Gambar 10. Konfigurasi ulimit pada limits.conf.</em>
</p>

#### Pembahasan

<div align="justify">

Batas sumber daya sistem dinaikkan melalui `/etc/security/limits.conf` agar YugabyteDB dapat membuka banyak berkas dan memakai memori sesuai kebutuhan. Nilai seperti `nofile 1048576` dan `nproc 12000` ditambahkan untuk kategori soft dan hard. Nilai lain seperti `core`, `data`, `fsize`, `rss`, `cpu`, dan `locks` diatur `unlimited` agar proses tidak mudah terhenti oleh batas sistem. Konfigurasi ini penting karena server database menangani banyak koneksi dan berkas secara bersamaan.

</div>

---

Setelah mengubah ulimit, restart OS

<p align="center">
  <img src="images/11_Restart_OS.png" width="700">
  <br>
  <em>Gambar 11. Menghentikan sesi WSL dengan wsl --shutdown.</em>
</p>

<p align="center">
  <img src="images/12_Restart_OS.png" width="700">
  <br>
  <em>Gambar 12. Membuka kembali lingkungan WSL.</em>
</p>

#### Pembahasan

<div align="justify">

Perubahan `limits.conf` baru berlaku setelah sesi Linux dimulai ulang. Pada WSL, sesi ditutup dengan `exit`, lingkungan dimatikan memakai `wsl --shutdown` dari PowerShell, lalu dibuka kembali dengan `wsl`. Langkah ini memastikan nilai `ulimit` yang baru benar-benar diterapkan pada sesi berikutnya. Tanpa restart, YugabyteDB berpotensi gagal start karena masih memakai batas lama.

</div>

---

<ins>Buat file untuk env variables</ins>

Dapat membuat dengan perintah:

```bash
cat << 'EOF' > ~/env/bash/dbms/yugabytedb
export PATH="$HOME/software/dbms/yugabytedb/bin:$HOME/software/dbms/yugabytedb/postgres/bin:$HOME/software/dbms/yugabytedb/tools:$PATH"
EOF
```

<p align="center">
  <img src="images/13_Buat_env_variables.png" width="700">
  <br>
  <em>Gambar 13. Pembuatan file env variables.</em>
</p>

#### Pembahasan

<div align="justify">

File env variables dibuat di `~/env/bash/dbms/yugabytedb` menggunakan heredoc. Isinya menambahkan direktori `bin`, `postgres/bin`, dan `tools` YugabyteDB ke variabel `PATH`. Dengan demikian, perintah seperti `yugabyted` dan `ysqlsh` dapat dipanggil dari direktori mana pun tanpa menyebutkan path lengkap. File ini menjadi konfigurasi lingkungan yang dapat dipakai ulang pada setiap sesi shell.

</div>

---

<ins>Source saat akan menggunakan pada shell tersebut </ins>

```bash
source ~/env/bash/dbms/yugabytedb
yugabyted --help
```

<p align="center">
  <img src="images/14_Mengaktifkan_environment.png" width="700">
  <br>
  <em>Gambar 14. Hasil source dan yugabyted --help.</em>
</p>

#### Pembahasan

<div align="justify">

File environment di-`source` agar variabel `PATH` berlaku pada sesi aktif. Perintah `yugabyted --help` kemudian menampilkan daftar subperintah seperti `start`, `stop`, `status`, `configure`, dan `version`. Keluaran ini menandakan CLI YugabyteDB sudah dikenali oleh shell. Tahap ini menjadi penanda bahwa instalasi dan konfigurasi lingkungan selesai serta siap dilanjutkan ke pembuatan kluster.

</div>

---

### 2. Buat Kluster

**_Node 1_**

```bash
yugabyted start --advertise_address=127.0.0.1 --base_dir=${HOME}/var/node1 --cloud_location=aws.us-east-2.us-east-2a
```

<p align="center">
  <img src="images/15_Kluster_Node_1.png" width="700">
  <br>
  <em>Gambar 15. Menjalankan node pertama.</em>
</p>

#### Pembahasan

<div align="justify">

Perintah `yugabyted start` dipakai untuk menginisialisasi node pertama dengan alamat `127.0.0.1` dan direktori data `~/var/node1`. Parameter `--cloud_location` menempatkan node pada region `aws.us-east-2` zona `us-east-2a` agar penempatan replika dapat diatur per zona. Keluaran menunjukkan `YugabyteDB Started`, `UI ready`, dan data placement constraint berhasil diverifikasi, dengan status Running, YSQL Ready, serta replication factor 1 karena kluster baru terdiri atas satu node. Antarmuka web tersedia pada `http://127.0.0.1:15433` dan direktori data tercatat di `/home/Ayyrieldev/var/node1/data`.

</div>

---

Cek status dengan perintah

```bash
yugabyted status --base_dir=${HOME}/var/node1
```

<p align="center">
  <img src="images/16_Status_Node_1.png" width="700">
  <br>
  <em>Gambar 16. Status node pertama.</em>
</p>

#### Pembahasan

<div align="justify">

Perintah `yugabyted status` menampilkan ringkasan kondisi node berdasarkan `base_dir` node1. Status dan YSQL Status bernilai Running dan Ready, sedangkan replication factor masih 1 karena node lain belum bergabung. Informasi Data Dir dan Log Dir memastikan proses memakai direktori node1, bukan node lain. Pemeriksaan status ini menjadi cara cepat memverifikasi bahwa satu node berjalan sebelum menambah node berikutnya.

</div>

---

**_Node 2_**

```bash
yugabyted start --advertise_address=127.0.0.2 --base_dir=${HOME}/var/node2 --cloud_location=aws.us-east-2.us-east-2b --join 127.0.0.1
```

<p align="center">
  <img src="images/17_Kluster_Node_2.png" width="700">
  <br>
  <em>Gambar 17. Menambahkan node kedua ke kluster.</em>
</p>

#### Pembahasan

<div align="justify">

Node kedua dijalankan dengan advertise address `127.0.0.2` dan parameter `--join 127.0.0.1` agar bergabung ke kluster node pertama. Keluaran memperlihatkan pesan `Fetching configs from join IP` dan `Node joined a running cluster` dengan Universe UUID yang sama seperti node1. Alamat advertise yang berbeda membuat setiap node dapat diakses secara terpisah meskipun berjalan pada satu mesin. Status Running dan YSQL Ready menunjukkan node2 siap melayani kueri.

</div>

---

Cek status dengan perintah

```bash
yugabyted status --base_dir=${HOME}/var/node2
```

<p align="center">
  <img src="images/18_Status_Node_2.png" width="700">
  <br>
  <em>Gambar 18. Status node kedua.</em>
</p>

#### Pembahasan

<div align="justify">

Pemeriksaan status pada node2 menunjukkan node berjalan dan YSQL siap, dengan Data Dir di `~/var/node2/data`. Replication factor masih tercatat 1 karena konfigurasi replika untuk zona belum diterapkan. Nilai Universe UUID yang sama menegaskan bahwa node2 adalah bagian dari kluster yang sama, bukan kluster terpisah. Status ini memastikan node kedua benar-benar bergabung sebelum node ketiga ditambahkan.

</div>

---

**_Node 3_**

```bash
yugabyted start --advertise_address=127.0.0.3 --base_dir=${HOME}/var/node3 --cloud_location=aws.us-east-2.us-east-2c --join 127.0.0.1
```

<p align="center">
  <img src="images/19_Kluster_Node_3.png" width="700">
  <br>
  <em>Gambar 19. Menambahkan node ketiga ke kluster.</em>
</p>

#### Pembahasan

<div align="justify">

Node ketiga dijalankan dengan alamat `127.0.0.3` dan bergabung ke node1 memakai parameter `--join`. Setelah node3 aktif, keluaran menunjukkan replication factor 3 karena kluster kini memiliki tiga node pada tiga zona yang berbeda. Ini sesuai dengan tujuan fault tolerance zone, yaitu menempatkan replika pada availability zone yang berbeda. Dengan tiga node, kluster dapat tetap berjalan meskipun satu zona mengalami gangguan.

</div>

---

Cek status dengan perintah

```bash
yugabyted status --base_dir=${HOME}/var/node3
```

<p align="center">
  <img src="images/20_Status_Node_3.png" width="700">
  <br>
  <em>Gambar 20. Status node ketiga.</em>
</p>

#### Pembahasan

<div align="justify">

Perintah status pada node3 menampilkan kondisi Running, YSQL Ready, dan replication factor 3. Data Dir berada di `/home/Ayyrieldev/var/node3/data` sehingga penyimpanan tiap node tetap terpisah. Nilai replication factor 3 menandakan data direplikasi ke tiga node. Pemeriksaan ini melengkapi verifikasi bahwa seluruh node dalam kluster berjalan dengan konfigurasi yang diharapkan.

</div>

---

Atur data_placement dengan penempatan utama di node 1:

```bash
yugabyted configure data_placement --base_dir=${HOME}/var/node1 --fault_tolerance=zone
```

<p align="center">
  <img src="images/21_Atur_Data_Placement.png" width="700">
  <br>
  <em>Gambar 21. Konfigurasi data placement fault tolerance zone.</em>
</p>

#### Pembahasan

<div align="justify">

Perintah `yugabyted configure data_placement` dengan `--fault_tolerance=zone` dipakai untuk mengatur penempatan replika pada tingkat availability zone. Keluaran `Configuration successful` dan keterangan bahwa primary cluster dapat bertahan terhadap kegagalan maksimal satu availability zone menunjukkan konfigurasi berhasil. Artinya, replika tidak ditumpuk pada satu zona, melainkan disebar ke zona `us-east-2a`, `us-east-2b`, dan `us-east-2c`. Konfigurasi ini meningkatkan ketersediaan data ketika salah satu zona tidak dapat diakses.

</div>

---

Kemudian membuka UI berupa Web yang dapat diakses pada http://localhost:15433

<p align="center">
  <img src="images/22_UI_Web_yugabyteDB.png" width="700">
  <br>
  <em>Gambar 22. Dashboard YugabyteDB pada localhost:15433.</em>
</p>

#### Pembahasan

<div align="justify">

Antarmuka web YugabyteDB pada `http://localhost:15433` menampilkan ringkasan Universe secara terpusat. Halaman tersebut memperlihatkan tiga node berstatus running, fault tolerance pada level availability zone, replication factor 3, serta 19 tablet dengan 0 tablet under-replicated dan 0 unavailable. Informasi versi v2025.2.3.0, kapasitas CPU, memori, dan disk juga tersedia, bersama grafik operasi baca-tulis dan latensi. Dashboard ini memudahkan pemantauan kondisi kluster dan distribusi data tanpa harus memeriksa setiap node satu per satu.

</div>

---

### 3. Sharding

<ins>Range Sharding</ins>

Range sharding secara default akan membentuk hanya 1 tablet untuk 1 tabel:

Masuk ke shell YSQL terlebih dahulu:

```bash
ysqlsh -h 127.0.0.1 -U yugabyte -d yugabyte
```

Untuk membuat tabel:

```sql
CREATE TABLE user_range (id INT, name VARCHAR(50), PRIMARY KEY(id ASC));
INSERT INTO user_range VALUES (1, 'user range 1'), (2, 'user range 2'), (3, 'user range 3'), (4, 'user range 4'), (5, 'user range 5'), (6, 'user range 6');
```

Untuk cek isi tabel:

```sql
SELECT * FROM user_range;
```

<p align="center">
  <img src="images/23_RangeSharding.png" width="700">
  <br>
  <em>Gambar 23. Pembuatan tabel user_range dan pengisian data.</em>
</p>

#### Pembahasan

<div align="justify">

Tabel `user_range` dibuat melalui `ysqlsh` dengan primary key `id ASC`, lalu diisi enam baris data. Primary key berurutan membuat hasil `SELECT *` tampil terurut berdasarkan id, yaitu dari 1 sampai 6. Secara default, range sharding hanya membentuk satu tablet untuk tabel tersebut sehingga seluruh baris berada pada satu tablet. Tahap ini menjadi dasar untuk membandingkan perilaku tabel sebelum dan sesudah dipecah dengan `SPLIT`.

</div>

---

Jika ingin langsung membagi menjadi beberapa shards. gunakan SPLIT pada saat membuat table:

```sql
CREATE TABLE users (
    user_id INT,
    username VARCHAR,
    PRIMARY KEY (user_id ASC)
) SPLIT AT VALUES ((3), (6), (9));
INSERT INTO users VALUES (1, 'user 1'), (2, 'user 2'), (3, 'user 3'), (4, 'user 4'), (5, 'user 5'), (6, 'user 6');
```

Untuk melihat jumlah tablets:

```sql
SELECT * FROM yb_table_properties('user_range'::regclass);
SELECT * FROM yb_table_properties('users'::regclass);
```

<p align="center">
  <img src="images/24_RangeSharding_Split.png" width="700">
  <br>
  <em>Gambar 24. Jumlah tablet user_range dan users.</em>
</p>

#### Pembahasan

<div align="justify">

Tabel `users` dibuat dengan klausa `SPLIT AT VALUES ((3), (6), (9))` untuk menentukan batas pemisahan tablet sejak tabel dibuat. Hasil `yb_table_properties` menunjukkan `user_range` memiliki 1 tablet, sedangkan `users` memiliki 4 tablet. Keempat tablet tersebut melayani rentang id 1–3, 4–6, 7–9, dan 10 ke atas. Pembagian ini memungkinkan planner mengarahkan kueri hanya ke tablet yang relevan.

</div>

---

Range sharding digunakan untuk query dengan range tertentu. Berikut perintah yang dapat digunakan:

```sql
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_range;
```

<p align="center">
  <img src="images/25_Query_Pada_RangeSharding.png" width="700">
  <br>
  <em>Gambar 25. Execution plan SELECT * FROM user_range.</em>
</p>

#### Pembahasan

<div align="justify">

`EXPLAIN (ANALYZE, DIST, COSTS OFF)` pada `SELECT * FROM user_range` memperlihatkan rencana `Seq Scan`. Seluruh tabel dibaca karena tidak ada kondisi penyaring, dengan `Storage Table Rows Scanned` sebanyak 6 baris dan satu storage read request. Waktu eksekusi tercatat 5,778 ms. Pola ini menunjukkan bahwa kueri tanpa filter memang harus membaca seluruh isi tablet.

</div>

---

```sql
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_range WHERE id=1;
```

<p align="center">
  <img src="images/26_Query_Pada_RangeSharding.png" width="700">
  <br>
  <em>Gambar 26. Execution plan kueri titik pada user_range.</em>
</p>

#### Pembahasan

<div align="justify">

Kueri dengan kondisi `id = 1` menggunakan `Index Scan` pada indeks `user_range_pkey`. `Index Cond (id = 1)` membuat storage hanya memindai satu baris, terlihat dari `Storage Table Rows Scanned` bernilai 1. Waktu eksekusi turun menjadi 4,014 ms dibanding pemindaian penuh. Ini menunjukkan bahwa primary key memungkinkan akses langsung ke baris tertentu.

</div>

---

```sql
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_range WHERE id > 2 AND id < 6;
```

<p align="center">
  <img src="images/27_Query_Pada_RangeSharding.png" width="700">
  <br>
  <em>Gambar 27. Execution plan kueri rentang pada user_range.</em>
</p>

#### Pembahasan

<div align="justify">

Kueri dengan rentang `id > 2 AND id < 6` juga memakai `Index Scan` pada `user_range_pkey`. `Storage Table Rows Scanned` bernilai 3, sesuai jumlah baris yang memenuhi rentang (id 3, 4, dan 5), sehingga tabel tidak dibaca seluruhnya. Waktu eksekusi tercatat 4,693 ms. Hasil ini memperlihatkan bahwa range sharding efektif untuk kueri berbasis rentang nilai primary key.

</div>

---

Untuk tabel yang di-split menjadi beberapa tablet, waktu eksekusi akan lebih cepat untuk query yang sudah diketahui berdasarkan kolom tertentu dan split dilakukan berdasarkan kolom tersebut:

```sql
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM users WHERE user_id=1;
```

<p align="center">
  <img src="images/28_Query_Pada_RangeSharding.png" width="700">
  <br>
  <em>Gambar 28. Execution plan kueri titik pada tabel users.</em>
</p>

#### Pembahasan

<div align="justify">

Kueri pada tabel `users` yang telah dipecah menjadi empat tablet memakai `Index Scan` pada `users_pkey` dengan `Index Cond (user_id = 1)`. Storage hanya memindai satu baris dan waktu eksekusi tercatat 1,768 ms pada pengujian ini. Angka tersebut lebih kecil dibanding kueri titik pada `user_range`, tetapi perbandingan ini hanya berlaku untuk pengujian yang dilakukan dan tidak dapat digeneralisasi. Yang dapat disimpulkan adalah planner mampu mengarahkan kueri ke tablet yang tepat pada tabel yang sudah di-split.

</div>

---

<ins>Hash Sharding</ins>

Hash sharding tidak sesuai untuk hasil pembacaan berupa range.

```sql
CREATE TABLE user_hash (id INT, name VARCHAR, PRIMARY KEY(id HASH));
INSERT INTO user_hash VALUES (1, 'user hash 1'), (2, 'user hash 2'), (3, 'user hash 3'), (4, 'user hash 4'), (5, 'user hash 5'), (6, 'user hash 6');
SELECT * FROM user_hash;
```

<p align="center">
  <img src="images/29_Hash_Sharding.png" width="700">
  <br>
  <em>Gambar 29. Pembuatan tabel user_hash dan hasil pembacaan data.</em>
</p>

#### Pembahasan

<div align="justify">

Tabel `user_hash` dibuat dengan primary key `id HASH` sehingga baris didistribusikan berdasarkan nilai hash dari id. Hasil `SELECT * FROM user_hash` menampilkan urutan 5, 1, 6, 4, 2, 3, tidak lagi berurutan seperti pada range sharding. Pola ini muncul karena posisi baris ditentukan oleh hash, bukan oleh nilai id aslinya. Hash sharding cocok untuk menyebar data secara merata, tetapi tidak mempertahankan urutan kunci.

</div>

---

```sql
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_hash;
```

<p align="center">
  <img src="images/30_Hash_Sharding.png" width="700">
  <br>
  <em>Gambar 30. Execution plan SELECT * FROM user_hash.</em>
</p>

#### Pembahasan

<div align="justify">

`EXPLAIN` pada `SELECT * FROM user_hash` menghasilkan `Seq Scan` karena seluruh baris diminta. `Storage Table Rows Scanned` menunjukkan 6 baris dengan satu storage read request, dan waktu eksekusi 2,234 ms. Sama seperti range sharding, kueri tanpa filter tetap harus membaca seluruh data. Perbedaan keduanya baru terlihat ketika kueri memakai kondisi tertentu.

</div>

---

```sql
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_hash WHERE id=1;
```

<p align="center">
  <img src="images/31_Hash_Sharding.png" width="700">
  <br>
  <em>Gambar 31. Execution plan kueri titik pada user_hash.</em>
</p>

#### Pembahasan

<div align="justify">

Kueri `id = 1` pada `user_hash` memakai `Index Scan` pada `user_hash_pkey` dengan `Index Cond (id = 1)`. Storage hanya memindai satu baris sehingga akses relatif langsung ke data yang dicari. Waktu eksekusi tercatat 3,966 ms. Artinya, hash sharding tetap efisien untuk pencarian berdasarkan kunci utama secara tepat.

</div>

---

```sql
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_hash WHERE id > 2 AND id < 6;
```

<p align="center">
  <img src="images/32_Hash_Sharding.png" width="700">
  <br>
  <em>Gambar 32. Execution plan kueri rentang pada user_hash.</em>
</p>

#### Pembahasan

<div align="justify">

Kueri `id > 2 AND id < 6` pada `user_hash` tidak memakai `Index Scan`, melainkan `Seq Scan` dengan `Storage Filter (id > 2) AND (id < 6)`. `Storage Table Rows Scanned` tetap 6, padahal hanya 3 baris yang dikembalikan, karena hash tidak menyimpan urutan nilai id. Waktu eksekusi tercatat 4,425 ms. Hasil ini menunjukkan bahwa hash sharding kurang sesuai untuk kueri rentang.

</div>

---

### 4. Shutdown YugabyteDB

Untuk men-shutdown YugabyteDB, gunakan parameter lokasi base_dir:

```bash
yugabyted stop --base_dir=${HOME}/var/node3
yugabyted stop --base_dir=${HOME}/var/node2
yugabyted stop --base_dir=${HOME}/var/node1
```

<p align="center">
  <img src="images/33_Shutdown_YugabyteDB.png" width="700">
  <br>
  <em>Gambar 33. Penghentian ketiga node YugabyteDB.</em>
</p>

#### Pembahasan

<div align="justify">

YugabyteDB dihentikan dengan perintah `yugabyted stop` pada setiap `base_dir`, dimulai dari node3, lalu node2, dan terakhir node1. Setiap perintah menghasilkan pesan `Stopped yugabyted using config` yang menunjukkan file konfigurasi node yang dihentikan. Urutan ini menghentikan node pengikut lebih dahulu sebelum node utama. Penggunaan `base_dir` memastikan hanya node yang dimaksud yang berhenti tanpa mengganggu direktori node lain.

</div>

---

## 📜 Tugas

<div align="justify">

Tugas modul ini terdiri atas dua bagian. Pertama, seluruh langkah 0 sampai 4 dikerjakan dan dijelaskan seperti pada laporan ini. Kedua, mengambil minimal satu sertifikasi dari Yugabyte University (https://university.yugabyte.com/) dan menampilkan sertifikat yang diperoleh pada GitHub. Sertifikasi tersebut tidak berbayar sehingga dapat diambil lebih dari satu.

</div>

Link Sertifikasi dapat di akses pada

github: https://github.com/AyyrielRamadhan/sertifikasi

---

## 📝 Kesimpulan

<div align="justify">

Praktikum ini membahas pengelolaan data terdistribusi menggunakan YugabyteDB, mulai dari instalasi, pembuatan kluster tiga node, konfigurasi data placement, hingga pengujian sharding. Kluster dibangun dengan tiga node pada alamat `127.0.0.1`, `127.0.0.2`, dan `127.0.0.3` yang masing-masing memiliki base directory terpisah, lalu diatur dengan fault tolerance zone sehingga kluster dapat bertahan terhadap kegagalan satu availability zone. Pada range sharding, tabel dengan primary key `ASC` dan `SPLIT AT VALUES` terbentuk menjadi empat tablet, dan EXPLAIN menunjukkan kueri titik maupun rentang hanya membaca baris yang relevan. Sebaliknya, hash sharding mendistribusikan data berdasarkan nilai hash sehingga urutan kunci tidak terjaga dan kueri rentang harus memindai seluruh baris sebelum filter diterapkan. Hasil ini menunjukkan bahwa jenis sharding dan pemilihan primary key perlu disesuaikan dengan pola kueri, dan dashboard YugabyteDB membantu memantau kondisi node serta tablet.

</div>

---

## 🗒️ Referensi

Kleppmann, M. (2017). *Designing data-intensive applications: The big ideas behind reliable, scalable, and maintainable systems*. O'Reilly Media.

Özsu, M. T., & Valduriez, P. (2020). *Principles of distributed database systems* (4th ed.). Springer. https://doi.org/10.1007/978-3-030-26253-2

Tanenbaum, A. S., & van Steen, M. (2017). *Distributed systems* (3rd ed.). Maarten van Steen. https://www.distributed-systems.net/

Yugabyte. (n.d.-a). *Architecture*. YugabyteDB Docs. https://docs.yugabyte.com/stable/architecture/

Yugabyte. (n.d.-b). *Data distribution and sharding*. YugabyteDB Docs. https://docs.yugabyte.com/stable/architecture/docdb-sharding/

Yugabyte. (n.d.-c). *yugabyted*. YugabyteDB Docs. https://docs.yugabyte.com/stable/reference/configuration/yugabyted/
