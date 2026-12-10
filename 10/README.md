# Praktikum Minggu 10 — Data Terdistribusi
 
**Nama:** Arsenius Kelvin Jemudin  
**NIM:** 255410015  
**Kelas:** IF-1  
**Program Studi:** Informatika  
**Universitas:** Universitas Teknologi Digital Indonesia  
**Sistem Operasi:** Windows (WSL 2, Ubuntu-24.04)
 
## 1. Tujuan Praktikum
 
1. Memahami data terdistribusi sebagai cara mengelola skalabilitas dan *high availability*.
2. Memasang YugabyteDB 2025.2.3.0 di Linux (WSL 2).
3. Membangun klaster 3 node dengan Replication Factor 3 dan toleransi kegagalan antar-zona.
4. Membandingkan *range sharding* dan *hash sharding* menggunakan `EXPLAIN`.
5. Mengambil sertifikasi di Yugabyte University.
 
## 2. Struktur Folder
 
```
10/
├── README.md
└── images/                    (screenshot hasil praktikum, 01 sampai 27b)
```
 
## 3. Dasar Teori
 
### 3.1 Distributed SQL
 
Distributed SQL adalah basis data yang tetap memakai SQL tetapi menyimpan dan memproses data di banyak node. Cirinya: SQL API, penyimpanan terdistribusi, replikasi yang *strongly consistent*, eksekusi query terdistribusi, dan transaksi ACID terdistribusi. Berbeda dengan basis data monolitik yang diperbesar dengan menambah CPU dan memori (*scale up*), basis data terdistribusi diperbesar dengan menambah node (*scale out*).
 
### 3.2 Arsitektur YugabyteDB
 
**YB-TServer** menyimpan dan melayani data. **YB-Master** mengelola metadata (tabel, user, hak akses) serta mengoordinasi pekerjaan seperti *load balancing* dan replikasi ulang. **yugabyted** adalah alat untuk menjalankan dan mengatur node. **YSQL** adalah antarmuka SQL yang kompatibel dengan PostgreSQL.
 
### 3.3 Tablet, Replikasi, dan Raft
 
Tabel dipecah menjadi **tablet**. Setiap tablet disalin sebanyak *replication factor* (RF), dan salinannya membentuk satu grup **Raft** yang terdiri atas *leader* dan *follower*. Tulisan dianggap berhasil setelah diterima mayoritas. Untuk menoleransi k kegagalan dibutuhkan RF = 2k + 1, sehingga RF 3 menoleransi 1 kegagalan.
 
### 3.4 Sharding
 
*Sharding* menentukan tablet tempat sebuah baris disimpan berdasarkan primary key. **Range sharding** (`ASC`) menyimpan data berurutan. **Hash sharding** (`HASH`) menempatkan data berdasarkan nilai hash sehingga urutan kunci tidak terjaga.
 
### 3.5 Teorema CAP
 
Saat terjadi *network partition*, sistem harus memilih antara *consistency* dan *availability*. YugabyteDB mengutamakan *consistency*.
 
## 4. Implementasi dan Hasil Pengujian
 
### 4.0 Persiapan Lingkungan
 
Praktikum dikerjakan di Windows, sedangkan modul meminta Linux, sehingga digunakan WSL 2 dengan distro Ubuntu-24.04 yang sudah terpasang. Keberadaannya diperiksa dari PowerShell dengan `wsl -l -v`, yang menampilkan `Ubuntu-24.04` dengan `VERSION` 2. Setiap klaster node memakai alamat loopback sendiri (127.0.0.1 sampai 127.0.0.3) dan direktori data sendiri di `~/var`.
 
### 4.1 Instalasi YugabyteDB
 
#### 4.1.1 Mengunduh YugabyteDB
 
Paket server versi LTS diunduh di Ubuntu pada WSL.
 
Perintah `&&` sempat ditolak Windows PowerShell, sehingga pekerjaan dipindahkan ke Ubuntu.
 
```
wsl -d Ubuntu-24.04
mkdir -p ~/master/dbms/yugabytedb && cd ~/master/dbms/yugabytedb
wget https://software.yugabyte.com/releases/2025.2.3.0/yugabyte-2025.2.3.0-b149-linux-x86_64.tar.gz
```
 
![01 - Mengunduh YugabyteDB](images/01-download.png)
 
**Pembahasan:** Gambar diawali `wsl -d Ubuntu-24.04` dari PowerShell, lalu prompt berubah menjadi `lenovo@LAPTOP-MK8HTRHM`, tanda sudah berada di Linux. `wget` terhubung ke `software.yugabyte.com`, menerima `307 Temporary Redirect`, lalu mengikuti pengalihan ke `downloads.yugabyte.com` hingga mendapat `200 OK`. Panjang file 479131040 byte (457 MB) dan selesai dalam 90 detik dengan kecepatan rata-rata 5,10 MB/s. Keterangan `[479131040/479131040]` menunjukkan seluruh byte diterima, sehingga arsip tidak terpotong.
 
#### 4.1.2 Ekstraksi Arsip
 
Arsip yang sudah diunduh dibuka.
 
```
tar -xvf yugabyte-2025.2.3.0-b149-linux-x86_64.tar.gz
```
 
![02 - Ekstraksi arsip](images/02-ekstraksi.png)
 
**Pembahasan:** `tar -xvf` mengekstrak arsip sambil menampilkan setiap file. Yang terlihat adalah folder `yugabyte-2025.2.3.0/` dan isi `bin/`, antara lain `ysqlsh` (shell SQL), `yb-master` dan `yb-tserver` (layanan inti), `yb-admin` (administrasi), `yugabyted` (pengelola node), dan `post_install.sh`. Kehadiran file-file ini menandakan paket berisi seluruh program yang dibutuhkan, sehingga tidak perlu dipasang lewat package manager.
 
#### 4.1.3 Memindahkan Folder
 
Folder hasil ekstraksi diletakkan di direktori khusus perangkat lunak.
 
```
mkdir -p ~/software/dbms
mv yugabyte-2025.2.3.0 ~/software/dbms/
ls -la ~/software/dbms/yugabyte-2025.2.3.0/
```
 
![03 - Memindahkan folder](images/03-pindah-folder.png)
 
**Pembahasan:** Folder dipindahkan ke `~/software/dbms` agar terpisah dari file unduhan. Hasil `ls -la` menampilkan `total 816` dengan direktori `bin`, `lib`, `postgres`, `pylib`, `python`, `share`, `tools`, dan `www`, serta file seperti `master_flags.xml` dan `tserver_flags.xml`. Semuanya dimiliki user `lenovo`, sehingga program dapat dijalankan tanpa `sudo`.
 
#### 4.1.4 Membuat Symlink
 
Symlink dibuat sebagai nama tetap untuk folder YugabyteDB.
 
```
cd ~/software/dbms
ln -s yugabyte-2025.2.3.0 yugabytedb
ls -la yugabyte*
```
 
![04 - Membuat symlink](images/04-symlink.png)
 
**Pembahasan:** Baris `lrwxrwxrwx ... yugabytedb -> yugabyte-2025.2.3.0` menunjukkan symlink berhasil dibuat: huruf `l` di awal berarti *link*, dan tanda panah menunjuk ke folder asli. Konfigurasi `PATH` nantinya memakai nama `yugabytedb`, sehingga saat ganti versi cukup symlink yang diarahkan ulang.
 
#### 4.1.5 Menjalankan post_install.sh
 
Skrip pasca-instalasi dijalankan dari folder `bin`.
 
```
cd ~/software/dbms/yugabytedb/bin
./post_install.sh
```
 
![05 - post_install.sh](images/05-post-install.png)
 
**Pembahasan:** Skrip memakai `openssl` bawaan dan modul `fips.so`, lalu menguji integritas modul, fungsi hash (`SHA1`, `SHA2`, `SHA3`), cipher (`AES_GCM`, `TDES`), tanda tangan (`RSA`, `ECDSA`, `DSA`), penurunan kunci (`PBKDF2`, `HKDF`), dan pembangkit bilangan acak (`DRBG`). Seluruh pengujian yang tampak bernilai `Pass`. Gambar berhenti sebelum baris terakhir, sedangkan output di terminal diakhiri `INSTALL PASSED`.
 
#### 4.1.6 Mengubah ulimit
 
Batas sumber daya sistem dinaikkan sesuai modul.
 
```
printf '%s\n' '* - core unlimited' '* - data unlimited' '* - fsize unlimited' '* - sigpending 119934' '* - memlock 64' '* - rss unlimited' '* - nofile 1048576' '* - msgqueue 819200' '* - stack 8192' '* - cpu unlimited' '* - nproc 12000' '* - locks unlimited' | sudo tee -a /etc/security/limits.conf
sudo prlimit --pid $$ --nofile=1048576:1048576 --nproc=12000:12000
tail -n 12 /etc/security/limits.conf
ulimit -a
```
 
![06 - ulimit](images/06-ulimit.png)
 
**Pembahasan:** Bagian atas gambar menampilkan 12 aturan yang sudah masuk ke `limits.conf`, dan bagian bawah menampilkan batas yang aktif. `open files` bernilai **1048576** dan `max user processes` **12000**, sesuai modul. Setelah restart WSL, `ulimit -n` hanya 10240, sehingga `prlimit` dipakai untuk menaikkannya pada shell aktif. `pending signals` (27373) dan `max locked memory` (65536 KB) berbeda dari isi file, tanda `limits.conf` tidak diterapkan penuh di sesi WSL ini.
 
#### 4.1.7 Membuat File Environment
 
File env dibuat agar perintah YugabyteDB dapat dipanggil dari mana saja.
 
```
mkdir -p ~/env/bash/dbms
echo 'export PATH="$HOME/software/dbms/yugabytedb/bin:$HOME/software/dbms/yugabytedb/postgres/bin:$HOME/software/dbms/yugabytedb/tools:$PATH"' > ~/env/bash/dbms/yugabytedb
cat ~/env/bash/dbms/yugabytedb
source ~/env/bash/dbms/yugabytedb
yugabyted --help
```
 
![07 - File env dan bantuan yugabyted](images/07-env-help.png)
 
**Pembahasan:** Baris pertama adalah isi file env hasil `cat`, yaitu penambahan direktori `bin`, `postgres/bin`, dan `tools` ke `PATH`. Setelah `source`, `yugabyted --help` menampilkan daftar perintah seperti `start`, `stop`, `destroy`, `status`, dan `configure`. Munculnya bantuan ini membuktikan shell sudah menemukan program `yugabyted`.
 
### 4.2 Membuat Klaster 3 Node
 
#### 4.2.1 Node 1
 
Percobaan pertama gagal (`Failed to start tserver`) karena log mencatat `invalid locale name "en_US.UTF-8"`. Locale dibuat, sisa node dihapus, lalu node dijalankan ulang.
 
```
sudo apt update && sudo apt install -y locales
sudo locale-gen en_US.UTF-8
yugabyted destroy --base_dir=${HOME}/var/node1
yugabyted start --advertise_address=127.0.0.1 --base_dir=${HOME}/var/node1 --cloud_location=aws.us-east-2.us-east-2a
```
 
![08 - Menjalankan node 1](images/08-node1-start.png)
 
**Pembahasan:** Tiga tanda centang menunjukkan YugabyteDB berjalan, UI siap, dan aturan penempatan data terverifikasi. Tabel menampilkan `Status: Running`, `YSQL Status: Ready`, `Replication Factor: 1`, dan UI di `http://127.0.0.1:15433`. Ada peringatan soal *transparent hugepages*, ntp/chrony, dan mode tidak aman (tanpa autentikasi dan enkripsi). Peringatan itu tidak menghentikan node, tetapi perlu ditangani pada lingkungan produksi.
 
#### 4.2.2 Status Node 1
 
Keadaan node 1 diperiksa.
 
```
yugabyted status --base_dir=${HOME}/var/node1
```
 
![09 - Status node 1](images/09-node1-status.png)
 
**Pembahasan:** Node 1 berstatus `Running` dan `Ready` dengan `Replication Factor: 1` karena belum ada node lain. YSQL tersedia di port 5433, data di `/home/lenovo/var/node1/data`, dan log di `/home/lenovo/var/node1/logs`. Universe UUID `774b9154-f627-4e53-bd7c-6fbaa603ac11` menjadi identitas klaster yang akan dibandingkan dengan node berikutnya.
 
#### 4.2.3 Node 2
 
Node kedua digabungkan ke klaster node 1 dengan `--join`.
 
```
yugabyted start --advertise_address=127.0.0.2 --base_dir=${HOME}/var/node2 --cloud_location=aws.us-east-2.us-east-2b --join=127.0.0.1
```
 
![10 - Menjalankan node 2](images/10-node2-start.png)
 
**Pembahasan:** Terlihat pesan `Node joined a running cluster` dengan UUID yang sama dengan node 1. Artinya opsi `--join` berhasil, dan node 2 tidak membentuk klaster sendiri. Node memakai alamat 127.0.0.2 dan zona `us-east-2b`. `Replication Factor` masih 1 karena dua node belum cukup untuk tiga salinan.
 
#### 4.2.4 Status Node 2
 
Keadaan node 2 diperiksa.
 
```
yugabyted status --base_dir=${HOME}/var/node2
```
 
![11 - Status node 2](images/11-node2-status.png)
 
**Pembahasan:** Node 2 berstatus `Running` dan `Ready` dengan UI di `127.0.0.2:15433` dan data di `/home/lenovo/var/node2/data`. Perintah YSQL dan YCQL pada tabel menyertakan alamat 127.0.0.2. Alamat serta direktori yang berbeda membuat beberapa node bisa berjalan di satu mesin.
 
#### 4.2.5 Node 3
 
Node ketiga digabungkan ke klaster.
 
```
yugabyted start --advertise_address=127.0.0.3 --base_dir=${HOME}/var/node3 --cloud_location=aws.us-east-2.us-east-2c --join=127.0.0.1
```
 
![12 - Menjalankan node 3](images/12-node3-start.png)
 
**Pembahasan:** Node 3 mengambil konfigurasi dari node yang dituju (`Fetching configs from join IP`) lalu bergabung dengan UUID yang sama. Perubahan terpenting ada pada `Replication Factor` yang kini **3**: setiap data memiliki tiga salinan, sehingga klaster tetap punya mayoritas (2 dari 3) jika satu node mati.
 
#### 4.2.6 Status Node 3
 
Keadaan node 3 diperiksa.
 
```
yugabyted status --base_dir=${HOME}/var/node3
```
 
![13 - Status node 3](images/13-node3-status.png)
 
**Pembahasan:** Node 3 berstatus `Running` dan `Ready`, `Replication Factor: 3`, alamat 127.0.0.3, dan data di `/home/lenovo/var/node3/data`. Ini mengonfirmasi klaster 3 node sudah lengkap.
 
#### 4.2.7 Data Placement
 
Salinan data diatur agar tersebar antar-zona.
 
```
yugabyted configure data_placement --base_dir=${HOME}/var/node1 --fault_tolerance=zone
```
 
![14 - Data placement](images/14-data-placement.png)
 
**Pembahasan:** Hasilnya `Status: Configuration successful` dengan keterangan `Primary Cluster can survive at most any 1 availability zone failure`. Salinan data disebar ke tiga zona, sehingga hilangnya satu zona masih menyisakan dua salinan. Perintah ini berlaku untuk seluruh klaster walaupun dijalankan lewat node 1. Zona di sini hanya simulasi karena semua node ada di satu laptop.
 
#### 4.2.8 Web UI
 
Web UI dibuka di `http://localhost:15433`.
 
![15 - Web UI](images/15-web-ui.png)
 
**Pembahasan:** Tab **Overview** menampilkan `Fault Tolerance: Availability Zone Level`, `Replication Factor: 3`, versi `v2025.2.3.0`, 12 vCPU, memori 4.22 GB, dan disk 1006.85 GB. Pada bagian Nodes terlihat **3 total, 3 running, 0 down, 0 bootstrapping**. `Encryption` dan `Authentication` bernilai `None`, sesuai peringatan mode tidak aman.
 
### 4.3 Range Sharding
 
#### 4.3.1 Membuat Tabel
 
Tabel `user_range` dibuat dengan primary key `ASC` lalu diisi enam baris.
 
```
ysqlsh -h 127.0.0.1 -U yugabyte -d yugabyte
CREATE TABLE user_range (id INT, name VARCHAR(50), PRIMARY KEY(id ASC));
INSERT INTO user_range SELECT i, 'user range ' || i FROM generate_series(1,6) i;
SELECT * FROM user_range;
```
 
![16 - Tabel user_range](images/16-range-tabel.png)
 
**Pembahasan:** `ysqlsh` versi `15.12-YB-2025.2.3.0-b0` tersambung ke node 1. Muncul `CREATE TABLE` dan `INSERT 0 6`, lalu `SELECT` menampilkan 6 baris berurutan dari id 1 sampai 6. Urutan ini sesuai dengan `PRIMARY KEY(id ASC)`, yaitu data disimpan menurut urutan kunci.
 
#### 4.3.2 Split Tablet
 
Tabel `users` dibuat dengan tiga titik potong, kemudian jumlah tablet kedua tabel dibandingkan.
 
```
CREATE TABLE users (user_id INT, username VARCHAR, PRIMARY KEY(user_id ASC)) SPLIT AT VALUES ((3), (6), (9));
INSERT INTO users SELECT i, 'user ' || i FROM generate_series(1,6) i;
SELECT * FROM yb_table_properties('user_range'::regclass);
SELECT * FROM yb_table_properties('users'::regclass);
```
 
![17 - Jumlah tablet](images/17-range-split.png)
 
**Pembahasan:** `user_range` memiliki `num_tablets` **1**, sedangkan `users` **4**. Keduanya bernilai `num_hash_key_columns` 0 (tanpa hash) dan `is_colocated` f. Tiga titik potong menghasilkan empat tablet: id kurang dari 3, 3–5, 6–8, dan 9 ke atas. Nilai titik potong menjadi awal tablet berikutnya, sedikit berbeda dengan penjelasan di modul.
 
#### 4.3.3 EXPLAIN Semua Baris
 
**Semua baris.** Query tanpa filter pada `user_range`.
 
```
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_range;
```
 
![18 - EXPLAIN semua baris](images/18-range-explain-all.png)
 
**Pembahasan:** Rencana yang dipakai adalah `Seq Scan` dengan `rows=6`. `Storage Table Read Requests` 1, `Rows Scanned` 6, dan `Execution Time` 1.468 ms. Tanpa `WHERE`, seluruh baris memang harus dibaca, dan satu request cukup karena tabel hanya punya 1 tablet.
 
#### 4.3.4 EXPLAIN Satu Baris
 
**Satu baris.** Query berdasarkan primary key.
 
```
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_range WHERE id=1;
```
 
![19 - EXPLAIN satu baris](images/19-range-explain-satu.png)
 
**Pembahasan:** Rencana berubah menjadi `Index Scan using user_range_pkey` dengan `Index Cond: (id = 1)`, dan hanya **1 baris** dipindai. `Catalog Read Requests` mencapai 39 (39,527 ms) karena sesi `ysqlsh` baru harus memuat metadata, jauh lebih lama daripada `Execution Time` 3,188 ms. Sebelumnya query ini dua kali mengalami `Timed out waiting kResponseSent`. Node masih sehat, dan query berhasil pada sesi baru. Penyebab pastinya belum diketahui.
 
#### 4.3.5 EXPLAIN Rentang
 
**Rentang nilai.** Query untuk id di antara 2 dan 6.
 
```
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_range WHERE id>2 AND id<6;
```
 
![20 - EXPLAIN rentang](images/20-range-explain-range.png)
 
**Pembahasan:** `Index Scan` dengan `Index Cond: ((id > 2) AND (id < 6))` menghasilkan `rows=3` dan `Rows Scanned` **3**. Jumlah yang dibaca sama dengan jumlah yang dibutuhkan, karena data berurutan sehingga database langsung membaca rentang id 3 sampai 5.
 
#### 4.3.6 EXPLAIN Tabel Split
 
**Tabel split.** Query satu baris pada tabel dengan 4 tablet.
 
```
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM users WHERE user_id=1;
```
 
![21 - EXPLAIN tabel split](images/21-split-explain-satu.png)
 
**Pembahasan:** `Index Scan using users_pkey` membaca 1 baris dengan 1 read request dan `Execution Time` 2,142 ms. Walaupun tabel punya 4 tablet, hanya tablet pemilik `user_id = 1` yang perlu dibaca. Data 6 baris terlalu kecil untuk menyimpulkan bahwa split mempercepat query.
 
### 4.4 Hash Sharding
 
#### 4.4.1 Membuat Tabel
 
Tabel `user_hash` dibuat dengan primary key `HASH`.
 
```
CREATE TABLE user_hash (id INT, name VARCHAR, PRIMARY KEY(id HASH));
INSERT INTO user_hash SELECT i, 'user hash ' || i FROM generate_series(1,6) i;
SELECT * FROM user_hash;
```
 
![22 - Tabel user_hash](images/22-hash-tabel.png)
 
**Pembahasan:** Data dimasukkan berurutan 1 sampai 6, tetapi hasil `SELECT` tampil dengan urutan **5, 1, 6, 4, 2, 3**. Urutan ini mengikuti nilai hash dari `id`, bukan nilai `id`.
 
#### 4.4.2 EXPLAIN Semua Baris
 
**Semua baris.** Query tanpa filter pada `user_hash`.
 
```
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_hash;
```
 
![23 - EXPLAIN hash semua](images/23-hash-explain-all.png)
 
**Pembahasan:** `Seq Scan` membaca `rows=6` dengan `Rows Scanned` 6 dan `Execution Time` 1,822 ms. `Storage Table Read Requests` tercatat 1, sehingga pada hasil ini tidak terlihat bahwa jumlah request sama dengan jumlah tablet seperti simpulan di modul.
 
#### 4.4.3 EXPLAIN Satu Baris
 
**Satu baris.** Query berdasarkan primary key.
 
```
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_hash WHERE id=1;
```
 
![24 - EXPLAIN hash satu](images/24-hash-explain-satu.png)
 
**Pembahasan:** `Index Scan using user_hash_pkey` memindai hanya 1 baris, dengan `Execution Time` 2,040 ms. Hash dari `id = 1` langsung menunjuk ke tablet tempat baris tersebut, sehingga pencarian satu kunci tetap efisien.
 
#### 4.4.4 EXPLAIN Rentang
 
**Rentang nilai.** Query yang sama dengan pengujian pada range sharding.
 
```
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_hash WHERE id>2 AND id<6;
```
 
![25 - EXPLAIN hash rentang](images/25-hash-explain-range.png)
 
**Pembahasan:** Rencananya `Seq Scan` dengan `Storage Filter: ((id > 2) AND (id < 6))`. Hasilnya `rows=3`, tetapi `Rows Scanned` **6** dan `Execution Time` 4,159 ms. Semua baris dibaca lalu disaring, karena hash tidak menjaga urutan sehingga rentang id tidak bisa dicari langsung.
 
#### 4.4.5 Perbandingan Range dan Hash Sharding
 
| Query | Baris dipindai (range) | Baris dipindai (hash) |
|---|---|---|
| Semua baris | 6 | 6 |
| `id=1` | 1 | 1 |
| `id>2 AND id<6` | **3** | **6** |
 
Perbedaan hanya muncul pada query rentang. Range sharding cocok untuk query berdasarkan rentang, sedangkan hash sharding cocok untuk pencarian kunci tertentu dan cenderung menyebarkan data lebih merata.
 
### 4.5 Shutdown YugabyteDB
 
Ketiga node dihentikan, dimulai dari node 3.
 
```
yugabyted stop --base_dir=${HOME}/var/node3
yugabyted stop --base_dir=${HOME}/var/node2
yugabyted stop --base_dir=${HOME}/var/node1
```
 
![26 - Shutdown](images/26-shutdown.png)
 
**Pembahasan:** Tiga baris `Stopped yugabyted using config ...` menunjukkan node 3, 2, dan 1 berhenti berurutan, masing-masing sesuai file `yugabyted.conf` di `base_dir`-nya. Perintah `stop` tidak menghapus data, berbeda dengan `destroy`.
 
### 4.6 Sertifikasi Yugabyte University
 
Jalur **Basics of Distributed SQL** (tiga course dan satu ujian) diselesaikan.
 
![27a - Sertifikat ujian](images/27a-sertifikat-exam.png)
 
**Pembahasan:** Kredensial *Practitioner: Basics of Distributed SQL Exam* diterbitkan Yugabyte University atas nama **ARSENIUS KELVIN JEMUDIN** pada 10 Desember 2026 dan berlaku sampai 9 Desember 2028. Keterangannya menyatakan penerima lulus ujian, dengan cakupan *Distributed SQL*, *YugabyteDB*, dan *YugabyteDB Managed*. Nilai ujian 90% (18 dari 20 soal, batas lulus 80%).
 
![27b - Daftar kredensial](images/27b-sertifikat-associate.png)
 
**Pembahasan:** Halaman profil menampilkan **4 kredensial** tertanggal 10 Desember 2026: tiga berlabel *Skills* (*Introduction to Distributed SQL*, *Introduction to YugabyteDB*, *YugabyteDB Managed Basics*) dan satu berlabel *Exam* (*Basics of Distributed SQL*). Tiga yang pertama diperoleh dengan menyelesaikan course, sedangkan yang terakhir dengan lulus ujian.
 
## 5. Kendala dan Solusi
 
**1. Perintah Linux ditolak PowerShell.** Muncul `The token '&&' is not a valid statement separator in this version`. Penyebabnya, perintah modul dijalankan di Windows PowerShell 5.1. Solusinya: masuk ke Ubuntu dengan `wsl -d Ubuntu-24.04`.
 
**2. `ulimit -n` tidak sesuai setelah restart WSL.** Aturan sudah masuk ke `/etc/security/limits.conf`, tetapi nilai yang aktif hanya 10240. Solusinya: menaikkan batas shell yang dipakai dengan `prlimit`, sehingga menjadi 1048576.
 
**3. Node 1 gagal dijalankan** (`Database failed to start`, `Failed to start tserver`). Log mencatat `initdb: error: invalid locale name "en_US.UTF-8"`, dan `locale -a` hanya menampilkan `C`, `C.utf8`, dan `POSIX`. Solusinya: memasang paket `locales`, menjalankan `locale-gen en_US.UTF-8`, menghapus sisa node dengan `yugabyted destroy`, lalu menjalankannya kembali.
 
**4. `EXPLAIN` mengalami timeout** (`Timed out waiting kResponseSent`) dua kali. Ketiga node diperiksa dan berstatus `Running`, dengan memori tersedia 4,8 GB. Query berhasil setelah dijalankan pada sesi `ysqlsh` baru. Penyebab pastinya belum diketahui.
 
**5. Perintah `stop` tidak berjalan.** Perintah terketik di dalam SQL shell (prompt `yugabyte-#`). Solusinya: keluar dengan `\q`, lalu menjalankan perintah di terminal Ubuntu.
 
## 6. Kesimpulan
 
1. YugabyteDB dapat dijalankan sebagai klaster 3 node di satu komputer dengan memakai alamat loopback dan direktori data yang berbeda.
2. Setelah node ketiga bergabung, Replication Factor menjadi 3, dan data placement tingkat zona membuat klaster dikonfigurasi tahan terhadap kegagalan satu zona. Kegagalan node tidak diuji secara langsung.
3. Primary key menentukan tablet tempat baris disimpan, baik pada range maupun hash sharding.
4. Range sharding hanya memindai 3 baris pada query rentang, sedangkan hash sharding memindai seluruh 6 baris. Untuk pencarian satu kunci, keduanya memindai 1 baris.
5. Sebagian besar kendala berasal dari lingkungan WSL, sehingga persiapan sistem operasi perlu diperiksa sebelum membangun klaster.
 
## 7. Referensi
 
1. Materi Praktikum Sistem Terdistribusi dan Terdesentralisasi, Modul 10: Data Terdistribusi.
2. Unduhan YugabyteDB. https://download.yugabyte.com
3. Dokumentasi yugabyted. https://docs.yugabyte.com/preview/reference/configuration/yugabyted/
4. Quick start Linux. https://docs.yugabyte.com/preview/quick-start/linux/
5. Yugabyte University. https://university.yugabyte.com/
 
