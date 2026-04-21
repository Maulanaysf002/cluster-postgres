# buat user hasura_core

```
# install postgresclient
sudo apt install -y postgresql-client

# masuk ke db postgres
psql -h 10.100.14.239 -p 5432 -U postgres

# buat db hasura
CREATE DATABASE hasura;

# buat user hasura_core
CREATE USER hasura_core WITH PASSWORD 'hasura123';

# grand access hasura_core ke db hasura
GRANT ALL PRIVILEGES ON DATABASE hasura TO hasura_core;
```

**hasilnya**
![testing-buatdb-dan-user-untuk-hasura](/img/testing/testing-buatdb-dan-user-untuk-hasura.png)

# testing koneksi dari wsl

```
nc -zv 10.100.14.239 5432
```
![testing-koneksi-dari-wsl](/img/testing/testing-koneksi-dari-wsl.png)

# Load testing menggunakan pgbench

```
# buat db benchmarkdb lalu grand access ke hasura_core

# inisialisasi pgbench di db tersebut
pgbench -i -U postgres -h 10.100.14.239 -d benchmarkdb

# testing 10 client
pgbench -S -M prepared -c 10 -j 10 -T 60 -U hasura_core -h 10.100.14.239 -d benchmarkdb
```

**hasil testing**
![testing-dengan-10-client](/img/testing/testing-dengan-10-client.png)

Hasil ini cukup baik untuk cluster 3 node dengan konfigurasi HA. Beberapa catatan:
1. 1.232 TPS dengan 10 client simultant artinya setiap client rata-rata mengeksekusi ~123 query SELECT per detik
2. Latency 8.114 ms tergolong wajar untuk koneksi yang melewati HAProxy → Keepalived → PostgreSQL (ada overhead routing)
3. Selisih TPS with conn vs without conn sangat kecil (hanya 0.9) artinya connection overhead sangat minimal — HAProxy connection pooling berjalan efisien

## testing read-write dengan pgbench

```
pgbench -M prepared -c 10 -j 10 -T 60 -U hasura_core -h 10.100.14.239 -d benchmarkdb
```

**hasilnya**
![testing-read-write-dengan-pgbenchmark](/img/testing/testing-read-write-dengan-pgbenchmark.png)

Kesimpulan:
Penurunan performa dari Read-Only ke Read-Write adalah normal dan wajar karena:
1. Write transaction lebih berat — setiap transaksi TPC-B melibatkan 3x UPDATE + 1x INSERT + 1x SELECT, bukan hanya SELECT
2. WAL overhead — setiap write harus ditulis ke Write-Ahead Log dulu sebelum commit
3. Lock contention — 10 client berebut update row yang sama di pgbench_branches dan pgbench_tellers (tabel kecil = sering lock)
Replication overhead — karena ini cluster HA, setiap write di primary harus direplay ke 2 replica (hasurapgdc2 dan hasurapgdc3)

# Testing High Availability Postgres

## Skenario ke-1 (mematikan satu server node)

**kondisi node-1 sebelum dimatikan** terlihat floating ip masih berada di ens32 di node 1 (10.100.13.244)

![testing-status-haproxy-dinode1-sebelum-dimatikan](/img/testing/testing-status-haproxy-dinode1-sebelum-dimatikan.png)

**kondisi node-1 sebagai pemegang vip ketika haproxy mati** maka vip akan berpindah ke node-2 atau node-3 tergantung dari priority yang ditetapkan

![testing-node1-setelah-haproxy-dimatikan](/img/testing/testing-node1-setelah-haproxy-dimatikan.png)

**ip berpindah pada node-2 (priority 120)**:

![testing-vip-berpindah-ke-node2](/img/testing/testing-vip-berpindah-ke-node2.png)


**testing query postgres setelah haproxy node-1 mati**

![testing-query-pg-skenario1](/img/testing/testing-query-pg-skenario1.png)

## Skenario ke-2 (mematikan dua server node)

**selanjutnya adalah testing mematikan service haproxy dari node-1 dan node-2** gambar dibawah ini merupakan list ip dari node-3 setelah node-1 dan node-2 dimatikan service haproxynya.

![testing-vip-dinode3](/img/testing/testing-vip-dinode3.png)

terlihat digambar ip 10.100.14.239 sudah berpindah ke node-3.

**testing query**

![testing-pg-setelah-2node-haproxynya-mati](/img/testing/testing-pg-setelah-2node-haproxynya-mati.png)

## Skenario ke-3 (mematikan semua haproxy disemua node)

![testing-query-ketika-semua-node-mati](/img/testing/testing-query-ketika-semua-node-mati.png)

berdasarkan dari hasil query, ketika semua service haproxy mati di semua node maka tidak bisa connect.