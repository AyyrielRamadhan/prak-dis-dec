# Praktikum Minggu 10 - Data Terdistribusi

<p align="justify"><strong>Mata Kuliah:</strong> Praktikum Sistem Terdistribusi dan Terdesentralisasi</p>

<p align="justify"><strong>Topik:</strong> Data Terdistribusi</p>

---

## 🎯 Tujuan Praktikum

---

## 📚 Dasar Teori

---

## ⏩ Pembahasan Praktikum

### 0. Pengantar

Akses ke https://download.yugabyte.com. Pilih sesuai sistem operasi yang
digunakan:

<img src="images/01_Download_yugabyteDB.png" width="700">

#### Pembahasan:

---

Untuk keperluan praktikum ini menggunakan LTS karena lebih menekankan pada stabilitas, security, dan dukungan / support level enterprise. Pilihan LTS biasanya sudah merupakan pilihan default. Jika akan mengubah, lihat pada sisi kanan atas:

<img src="images/02_Download_yugabyteDB.png" width="700">

<img src="images/03_Download_yugabyteDB.png" width="700">

#### Pembahasan

---

### 1. Instalasi

<ins>Ekstraksi</ins>

<img src="images/04_Instalasi_Ekstraksi.png" width="700">

#### Pembahasan

---

<ins>Pindahkan ke subdirektori</ins>

<img src="images/05_Instalasi_Pindahkan_Ke_Subdirektori.png" width="700">

<img src="images/06_Instalasi_Pindahkan_Ke_Subdirektori.png" width="700">

#### Pembahasan

---

<ins>Buat Symlink</ins>

<img src="images/07_Instalasi_Buat_Symlink.png" width="700">

#### Pembahasan

---

<ins>Kerjakan post install.sh</ins>

<img src="images/08_Post_Install_SH.png" width="700">

#### Pembahasan

---

<ins>Ubah ulimit</ins>

Untuk mengubah ulimit dapat menggunakan perintah:

```bash
sudo nano /etc/security/limits.conf
```

<img src="images/09_Ubah_Ulimit.png" width="700">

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

<img src="images/10_Ubah_Ulimit.png" width="700">

#### Pembahasan

---

Setelah mengubah ulimit, restart OS

<img src="images/11_Restart_OS.png" width="700">

<img src="images/12_Restart_OS.png" width="700">

#### Pembahasan

---

<ins>Buat file untuk env variables</ins>

Dapat membuat dengan perintah:

```bash
cat << 'EOF' > ~/env/bash/dbms/yugabytedb
export PATH="$HOME/software/dbms/yugabytedb/bin:$HOME/software/dbms/yugabytedb/postgres/bin:$HOME/software/dbms/yugabytedb/tools:$PATH"
EOF
```

<img src="images/13_Buat_env_variables.png" width="700">

#### Pembahasan

---

<ins>Source saat akan menggunakan pada shell tersebut </ins>

```bash
source ~/env/bash/dbms/yugabytedb
yugabyted --help
```

<img src="images/14_Mengaktifkan_environment.png" width="700">

#### Pembahasan

---

### 2. Buat Kluster

**_Node 1_**

```bash
yugabyted start --advertise_address=127.0.0.1 --base_dir=${HOME}/var/node1 --cloud_location=aws.us-east-2.us-east-2a
```

<img src="images/15_Kluster_Node_1.png" width="700">

#### Pembahasan

---

Cek status dengan perintah

```bash
yugabyted status --base_dir=${HOME}/var/node1
```

<img src="images/16_Status_Node_1.png" width="700">

#### Pembahasan

---

**_Node 2_**

```bash
yugabyted start --advertise_address=127.0.0.2 --base_dir=${HOME}/var/node2 --cloud_location=aws.us-east-2.us-east-2b --join 127.0.0.1
```

<img src="images/17_Kluster_Node_2.png" width="700">

#### Pembahasan

---

Cek status dengan perintah

```bash
yugabyted status --base_dir=${HOME}/var/node2
```

<img src="images/18_Status_Node_2.png" width="700">

#### Pembahasan

---

**_Node 3_**

```bash
yugabyted start --advertise_address=127.0.0.3 --base_dir=${HOME}/var/node3 --cloud_location=aws.us-east-2.us-east-2c --join 127.0.0.1
```

<img src="images/19_Kluster_Node_3.png" width="700">

#### Pembahasan

---

Cek status dengan perintah

```bash
yugabyted status --base_dir=${HOME}/var/node3
```

<img src="images/20_Status_Node_3.png" width="700">

#### Pembahasan

---

Atur data_placement dengan penempatan utama di node 1:

```bash
yugabyted configure data_placement --base_dir=${HOME}/var/node1 --fault_tolerance=zone
```

<img src="images/21_Atur_Data_Placement.png" width="700">

#### Pembahasan

---

Kemudian membuka UI berupa Web yang dapat diakses pada http://localhost:15433

<img src="images/22_UI_Web_yugabyteDB.png" width="700">

#### Pembahasan

---

### 3. Sharding

<ins>Range Sharding</ins>

Range sharding secara default akan membentuk hanya 1 tablet untuk 1 tabel:

Masuk ke shell YSQL terlebih dahulu:

```bash
ysqlsh -h 127.0.0.1 -U yugabyte -d yugabyte
```

Untuk membuat tabel:

```bash
CREATE TABLE user_range (id INT, name VARCHAR(50), PRIMARY KEY(id ASC));
INSERT INTO user_range VALUES (1, 'user range 1'), (2, 'user range 2'), (3, 'user range 3'), (4, 'user range 4'), (5, 'user range 5'), (6, 'user range 6');
```

Untuk cek isi tabel:

```bash
SELECT * FROM user_range;
```

<img src="images/23_RangeSharding.png" width="700">

#### Pembahasan

---

Jika ingin langsung membagi menjadi beberapa shards. gunakan SPLIT pada saat membuat table:

```bash
CREATE TABLE users (
    user_id INT,
    username VARCHAR,
    PRIMARY KEY (user_id ASC)
) SPLIT AT VALUES ((3), (6), (9));
INSERT INTO users VALUES (1, 'user 1'), (2, 'user 2'), (3, 'user 3'), (4, 'user 4'), (5, 'user 5'), (6, 'user 6');
```

Untuk melihat jumlah tablets:

```bash
SELECT * FROM yb_table_properties('user_range'::regclass);
SELECT * FROM yb_table_properties('users'::regclass);
```

<img src="images/24_RangeSharding_Split.png" width="700">

#### Pembahasan

---

Range sharding digunakan untuk query dengan range tertentu. Berikut perintah yang dapat digunakan:

```bash
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_range;
```

<img src="images/25_Query_Pada_RangeSharding.png" width="700">

#### Pembahasan

---

```bash
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_range WHERE id=1;
```

<img src="images/26_Query_Pada_RangeSharding.png" width="700">

#### Pembahasan

---

```bash
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_range WHERE id > 2 AND id < 6;
```

<img src="images/27_Query_Pada_RangeSharding.png" width="700">

#### Pembahasan

---

Untuk tabel yang di-split menjadi beberapa tablet, waktu eksekusi akan lebih cepat untuk query yang sudah diketahui berdasarkan kolom tertentu dan split dilakukan berdasarkan kolom tersebut:

```bash
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM users WHERE user_id=1;
```

<img src="images/28_Query_Pada_RangeSharding.png" width="700">

#### Pembahasan

---

<ins>Hash Sharding</ins>

Hash sharding tidak sesuai untuk hasil pembacaan berupa range.

```bash
CREATE TABLE user_hash (id INT, name VARCHAR, PRIMARY KEY(id HASH));
INSERT INTO user_hash VALUES (1, 'user hash 1'), (2, 'user hash 2'), (3, 'user hash 3'), (4, 'user hash 4'), (5, 'user hash 5'), (6, 'user hash 6');
SELECT * FROM user_hash;
```

<img src="images/29_Hash_Sharding.png" width="700">

#### Pembahasan

---

```bash
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_hash;
```

<img src="images/30_Hash_Sharding.png" width="700">

#### Pembahasan

---

```bash
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_hash WHERE id=1;
```

<img src="images/31_Hash_Sharding.png" width="700">

#### Pembahasan

---

```bash
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_hash WHERE id > 2 AND id < 6;
```

<img src="images/32_Hash_Sharding.png" width="700">

#### Pembahasan

---

### 4. Shutdown YugabyteDB

Untuk men-shutdown YugabyteDB, gunakan parameter lokasi base_dir:

```bash
yugabyted stop --base_dir=${HOME}/var/node3
yugabyted stop --base_dir=${HOME}/var/node2
yugabyted stop --base_dir=${HOME}/var/node1
```

<img src="images/33_Shutdown_YugabyteDB.png" width="700">

#### Pembahasan

---

## 📜 Tugas

Link Sertifikasi dapat di akses pada

github: https://github.com/AyyrielRamadhan/sertifikasi

---

## 📝 Kesimpulan

---

## 🗒️ Referensi
