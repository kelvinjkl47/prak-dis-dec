# Praktikum Minggu 10 — : Data Terdistribusi dengan YugabyteDB


**Nama:** Arsenius Kelvin Jemudin  
**NIM:** 255410015  
**Kelas:** IF-1  
**Program Studi:** Informatika  
**Universitas:** Universitas Teknologi Digital Indonesia  

## Lingkungan

| Komponen | Keterangan |
|---|---|
| Sistem operasi | Ubuntu 24.04 di WSL 2 (Windows) |
| Database | YugabyteDB 2025.2.3.0 (LTS) |
| Klaster | 3 node: 127.0.0.1, 127.0.0.2, 127.0.0.3 |
| Zona | us-east-2a, us-east-2b, us-east-2c (simulasi di satu laptop) |

---
## Struktur Folder

10/
├── README.md
└── images/                    (screenshot 01 sampai 27b)

## 1. Instalasi

### 1.1 Unduh YugabyteDB

```bash
mkdir -p ~/master/dbms/yugabytedb && cd ~/master/dbms/yugabytedb
wget https://software.yugabyte.com/releases/2025.2.3.0/yugabyte-2025.2.3.0-b149-linux-x86_64.tar.gz
```

![Unduh](screenshots/01-download.png)

**Pembahasan:** `wget` mengunduh paket server versi LTS. File berukuran 479131040 byte (sekitar 457 MB) tersimpan lengkap. Versi LTS dipilih karena menekankan stabilitas dan dukungan jangka panjang.

### 1.2 Ekstraksi

```bash
tar -xvf yugabyte-2025.2.3.0-b149-linux-x86_64.tar.gz
```

![Ekstraksi](screenshots/02-ekstraksi.png)

**Pembahasan:** Arsip `.tar.gz` diekstrak menjadi folder `yugabyte-2025.2.3.0`. Di dalamnya ada program seperti `yugabyted`, `ysqlsh`, `yb-master`, dan `yb-tserver`.

### 1.3 Memindahkan folder

```bash
mkdir -p ~/software/dbms
mv yugabyte-2025.2.3.0 ~/software/dbms/
ls -la ~/software/dbms/yugabyte-2025.2.3.0/
```

![Pindah folder](screenshots/03-pindah-folder.png)

**Pembahasan:** Program dipindahkan ke direktori khusus perangkat lunak agar terpisah dari file unduhan. `ls -la` menunjukkan folder `bin`, `lib`, `postgres`, `tools`, dan lainnya sudah ada.

### 1.4 Membuat symlink

```bash
cd ~/software/dbms
ln -s yugabyte-2025.2.3.0 yugabytedb
ls -la yugabyte*
```

![Symlink](screenshots/04-symlink.png)

**Pembahasan:** Symlink `yugabytedb` menunjuk ke folder versi yang dipakai. Jika versi diganti, cukup symlink yang diubah, sedangkan pengaturan `PATH` tetap.

### 1.5 Menjalankan post_install.sh

```bash
cd ~/software/dbms/yugabytedb/bin
./post_install.sh
```

![Post install](screenshots/05-post-install.png)

**Pembahasan:** Skrip menyiapkan instalasi dan menguji modul kriptografi (hash, cipher, tanda tangan digital). Semua uji bernilai `Pass` dan diakhiri `INSTALL PASSED`.

### 1.6 Mengubah ulimit

Isi modul ditambahkan ke `/etc/security/limits.conf`, lalu WSL di-restart. Karena `ulimit -n` masih 10240, limit dinaikkan pada shell yang dipakai:

```bash
sudo prlimit --pid $$ --nofile=1048576:1048576 --nproc=12000:12000
ulimit -a
```

![Ulimit](screenshots/06-ulimit.png)

**Pembahasan:** Database membuka banyak file dan proses sekaligus, sehingga batas bawaan perlu dinaikkan. Hasil akhirnya `open files` = 1048576 dan `max user processes` = 12000. Di WSL ini `limits.conf` tidak diterapkan penuh, sehingga dipakai `prlimit`. Pengaturan `prlimit` hanya berlaku pada shell tersebut.

### 1.7 File environment

```bash
mkdir -p ~/env/bash/dbms
echo 'export PATH="$HOME/software/dbms/yugabytedb/bin:$HOME/software/dbms/yugabytedb/postgres/bin:$HOME/software/dbms/yugabytedb/tools:$PATH"' > ~/env/bash/dbms/yugabytedb
source ~/env/bash/dbms/yugabytedb
yugabyted --help
```

![Env dan help](screenshots/07-env-help.png)

**Pembahasan:** File env menambahkan direktori YugabyteDB ke `PATH`. Munculnya bantuan `yugabyted` menandakan perintah sudah dikenali. `source` perlu dijalankan lagi di setiap terminal baru.

---

## 2. Membuat Klaster

### 2.1 Menjalankan node 1

```bash
yugabyted start --advertise_address=127.0.0.1 --base_dir=${HOME}/var/node1 --cloud_location=aws.us-east-2.us-east-2a
```

![Start node 1](screenshots/08-node1-start.png)

**Pembahasan:** Node pertama membentuk klaster baru dengan data di `~/var/node1`. Status `Running` dan `YSQL Status: Ready`. Peringatan *insecure mode* muncul karena autentikasi dan enkripsi tidak diaktifkan, yang hanya wajar untuk latihan.

### 2.2 Status node 1

```bash
yugabyted status --base_dir=${HOME}/var/node1
```

![Status node 1](screenshots/09-node1-status.png)

**Pembahasan:** Perintah `status` menampilkan keadaan node tanpa mengubah apa pun: status layanan, Replication Factor, alamat web UI, string koneksi, serta lokasi data dan log.

### 2.3 Menjalankan node 2

```bash
yugabyted start --advertise_address=127.0.0.2 --base_dir=${HOME}/var/node2 --cloud_location=aws.us-east-2.us-east-2b --join=127.0.0.1
```

![Start node 2](screenshots/10-node2-start.png)

**Pembahasan:** Opsi `--join` membuat node 2 bergabung ke klaster node 1. Universe UUID keduanya sama, artinya berada dalam satu klaster. Replication Factor masih 1.

### 2.4 Status node 2

```bash
yugabyted status --base_dir=${HOME}/var/node2
```

![Status node 2](screenshots/11-node2-status.png)

**Pembahasan:** Node 2 berstatus `Running` dengan alamat 127.0.0.2 dan data di `~/var/node2`. Setiap node punya direktori data sendiri.

### 2.5 Menjalankan node 3

```bash
yugabyted start --advertise_address=127.0.0.3 --base_dir=${HOME}/var/node3 --cloud_location=aws.us-east-2.us-east-2c --join=127.0.0.1
```

![Start node 3](screenshots/12-node3-start.png)

**Pembahasan:** Setelah node ketiga bergabung, Replication Factor menjadi **3**. Artinya setiap data disimpan dalam tiga salinan.

### 2.6 Status node 3

```bash
yugabyted status --base_dir=${HOME}/var/node3
```

![Status node 3](screenshots/13-node3-status.png)

**Pembahasan:** Status ini memastikan node 3 aktif di alamat 127.0.0.3 sebagai anggota klaster yang sama. Klaster 3 node sudah lengkap.

### 2.7 Mengatur data placement

```bash
yugabyted configure data_placement --base_dir=${HOME}/var/node1 --fault_tolerance=zone
```

![Data placement](screenshots/14-data-placement.png)

**Pembahasan:** Salinan data disebar ke zona yang berbeda. Hasilnya klaster dapat bertahan jika **satu zona gagal**. Dengan RF = 2k + 1, RF 3 mampu menoleransi k = 1 kegagalan. Perintah ini berlaku untuk seluruh klaster, meskipun dijalankan lewat node 1. Karena ketiga node ada di satu laptop, zona di sini hanya simulasi.

### 2.8 Web UI

Alamat: `http://localhost:15433`

![Web UI](screenshots/15-web-ui.png)

**Pembahasan:** Dashboard menunjukkan 3 node *running*, 0 *down*, Replication Factor 3, dan toleransi kegagalan *Availability Zone Level*. Enkripsi dan autentikasi tertulis *None* karena klaster berjalan dalam mode tidak aman.

---

## 3. Sharding

YugabyteDB memecah tabel menjadi **tablet**. Penempatan baris ditentukan oleh primary key.

### 3.1 Tabel range sharding

```sql
CREATE TABLE user_range (id INT, name VARCHAR(50), PRIMARY KEY(id ASC));
INSERT INTO user_range SELECT i, 'user range ' || i FROM generate_series(1,6) i;
SELECT * FROM user_range;
```

![Tabel range](screenshots/16-range-tabel.png)

**Pembahasan:** `ASC` pada primary key berarti *range sharding*. Baris disimpan berurutan menurut `id`.

### 3.2 Split tablet

```sql
CREATE TABLE users (user_id INT, username VARCHAR, PRIMARY KEY(user_id ASC)) SPLIT AT VALUES ((3), (6), (9));
INSERT INTO users SELECT i, 'user ' || i FROM generate_series(1,6) i;
SELECT * FROM yb_table_properties('user_range'::regclass);
SELECT * FROM yb_table_properties('users'::regclass);
```

![Split](screenshots/17-range-split.png)

**Pembahasan:** `user_range` hanya memiliki **1 tablet**, sedangkan `users` memiliki **4 tablet**. Nilai pada `SPLIT AT` adalah batas awal tablet berikutnya, sehingga pembagiannya: `user_id < 3`, 3 sampai 5, 6 sampai 8, dan `>= 9`.

### 3.3 Range: semua baris

```sql
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_range;
```

![Range semua](screenshots/18-range-explain-all.png)

**Pembahasan:** Tanpa filter, dipakai **Seq Scan**. Keenam baris dibaca dengan 1 read request.

### 3.4 Range: satu baris

```sql
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_range WHERE id=1;
```

![Range satu](screenshots/19-range-explain-satu.png)

**Pembahasan:** Dipakai **Index Scan** pada primary key, dan hanya **1 baris** yang dipindai. `Catalog Read Requests` bernilai 39 karena ini query pertama di sesi baru, sehingga metadata perlu dimuat.

### 3.5 Range: rentang nilai

```sql
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_range WHERE id>2 AND id<6;
```

![Range rentang](screenshots/20-range-explain-range.png)

**Pembahasan:** Hanya **3 baris** yang dipindai, sama dengan jumlah hasil. Karena data berurutan, database langsung membaca bagian yang sesuai.

### 3.6 Tabel split: satu baris

```sql
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM users WHERE user_id=1;
```

![Split satu](screenshots/21-split-explain-satu.png)

**Pembahasan:** Pada tabel dengan 4 tablet, **Index Scan** hanya memindai 1 baris dengan 1 read request. Primary key menentukan tablet yang perlu dituju.

### 3.7 Tabel hash sharding

```sql
CREATE TABLE user_hash (id INT, name VARCHAR, PRIMARY KEY(id HASH));
INSERT INTO user_hash SELECT i, 'user hash ' || i FROM generate_series(1,6) i;
SELECT * FROM user_hash;
```

![Tabel hash](screenshots/22-hash-tabel.png)

**Pembahasan:** Baris ditempatkan berdasarkan nilai hash dari `id`, sehingga urutan hasilnya tampak acak: 5, 1, 6, 4, 2, 3.

### 3.8 Hash: semua baris

```sql
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_hash;
```

![Hash semua](screenshots/23-hash-explain-all.png)

**Pembahasan:** Dipakai **Seq Scan** yang membaca seluruh 6 baris. `Storage Read Requests` tercatat 1.

### 3.9 Hash: satu baris

```sql
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_hash WHERE id=1;
```

![Hash satu](screenshots/24-hash-explain-satu.png)

**Pembahasan:** Dipakai **Index Scan** dan hanya 1 baris dipindai. Nilai hash dari `id` langsung menunjuk ke tablet tempat baris tersebut.

### 3.10 Hash: rentang nilai

```sql
EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_hash WHERE id>2 AND id<6;
```

![Hash rentang](screenshots/25-hash-explain-range.png)

**Pembahasan:** Hasilnya 3 baris, tetapi **6 baris** dipindai lalu disaring (`Storage Filter`). Hash tidak menjaga urutan, sehingga kurang cocok untuk query rentang.

### Perbandingan (jumlah baris yang dipindai)

| Query | Range sharding | Hash sharding |
|---|---|---|
| Semua baris | 6 | 6 |
| `id=1` | 1 | 1 |
| `id>2 AND id<6` | **3** | **6** |

Range sharding lebih efisien untuk query rentang. Untuk pencarian satu primary key, keduanya sama efisien. Waktu eksekusi tidak dibandingkan karena data hanya 6 baris.

---

## 4. Shutdown

```bash
yugabyted stop --base_dir=${HOME}/var/node3
yugabyted stop --base_dir=${HOME}/var/node2
yugabyted stop --base_dir=${HOME}/var/node1
```

![Shutdown](screenshots/26-shutdown.png)

**Pembahasan:** Setiap node dihentikan sesuai `base_dir` masing-masing. `stop` hanya mematikan proses dan tidak menghapus data. Penghapusan data memakai perintah `destroy`.

---

## 5. Sertifikasi Yugabyte University

Jalur yang diambil: **Basics of Distributed SQL**.

![Daftar kredensial](screenshots/27-sertifikat.png)

**Pembahasan:** Empat kredensial diperoleh pada 10 Desember 2026: *Introduction to Distributed SQL*, *Introduction to YugabyteDB*, *YugabyteDB Managed Basics*, dan *Basics of Distributed SQL Exam*.

![Sertifikat ujian](screenshots/27a-sertifikat-exam.png)

**Pembahasan:** Ujian *Practitioner: Basics of Distributed SQL* lulus dengan nilai 90% (18 dari 20 soal, batas lulus 80%). Kredensial berlaku sampai 9 Desember 2028.

---

## 6. Kendala dan Solusi

| Kendala | Penyebab | Solusi |
|---|---|---|
| `&&` ditolak | Perintah Linux dijalankan di Windows PowerShell 5.1 | Masuk ke Ubuntu dengan `wsl -d Ubuntu-24.04` |
| `ulimit -n` hanya 10240 | `limits.conf` tidak diterapkan penuh di WSL | Memakai `prlimit` |
| `Database failed to start` | Locale `en_US.UTF-8` belum ada sehingga `initdb` gagal | `sudo locale-gen en_US.UTF-8`, lalu `destroy` dan `start` ulang |
| `Timed out waiting kResponseSent` | Belum diketahui, ketiga node tetap sehat | Dicoba lagi dengan sesi `ysqlsh` baru dan berhasil |

## 7. Kesimpulan

Praktikum ini berhasil membangun klaster YugabyteDB 3 node dengan Replication Factor 3 dan toleransi kegagalan satu zona. Pemilihan metode sharding memengaruhi jumlah data yang dibaca: range sharding unggul untuk query rentang, sedangkan hash sharding cocok untuk pencarian berdasarkan satu kunci.![01-download](images/01-download.png)
![02-ekstraksi](images/02-ekstraksi.png)
![03-pindah-folder](images/03-pindah-folder.png)
![04-symlink](images/04-symlink.png)
![05-post-install](images/05-post-install.png)
![06-ulimit](images/06-ulimit.png)
![07-env-help](images/07-env-help.png)
![08-node1-start](images/08-node1-start.png)
![09-node1-status](images/09-node1-status.png)
![10-node2-start](images/10-node2-start.png)
![11-node2-status](images/11-node2-status.png)
![12-node3-start](images/12-node3-start.png)
![13-node3-status](images/13-node3-status.png)
![14-data-placement](images/14-data-placement.png)
![15-web-ui](images/15-web-ui.png)
![16-range-tabel](images/16-range-tabel.png)
![17-range-split](images/17-range-split.png)
![18-range-explain-all](images/18-range-explain-all.png)
![19-range-explain-satu](images/19-range-explain-satu.png)
![20-range-explain-range](images/20-range-explain-range.png)
![21-split-explain-satu](images/21-split-explain-satu.png)
![22-hash-tabel](images/22-hash-tabel.png)
![23-hash-explain-all](images/23-hash-explain-all.png)
![24-hash-explain-satu](images/24-hash-explain-satu.png)
![25-hash-explain-range](images/25-hash-explain-range.png)
![26-shutdown](images/26-shutdown.png)
![27a-sertifikat-exam](images/27a-sertifikat-exam.png)
![27b-sertifikat-associate](images/27b-sertifikat-associate.png)
