# siapkan data untuk testing

isikan database 10.100.14.239 db hasura dengan script

```
-- =========================================
-- DROP TABLE (BIAR AMAN RE-RUN)
-- =========================================
DROP TABLE IF EXISTS transaksi;
DROP TABLE IF EXISTS rekening;
DROP TABLE IF EXISTS nasabah;

-- =========================================
-- TABLE NASABAH (MASTER)
-- =========================================
CREATE TABLE nasabah (
    nasabah_id SERIAL PRIMARY KEY,
    nama VARCHAR(100),
    nik VARCHAR(20) UNIQUE,
    alamat VARCHAR(255),
    no_hp VARCHAR(20),
    created_at TIMESTAMP DEFAULT NOW()
);

-- =========================================
-- TABLE REKENING
-- =========================================
CREATE TABLE rekening (
    rekening_id SERIAL PRIMARY KEY,
    nasabah_id INT,
    no_rekening VARCHAR(20) UNIQUE,
    jenis_rekening VARCHAR(50),
    saldo NUMERIC(18,2),
    created_at TIMESTAMP DEFAULT NOW(),

    FOREIGN KEY (nasabah_id) REFERENCES nasabah(nasabah_id)
);

-- =========================================
-- TABLE TRANSAKSI
-- =========================================
CREATE TABLE transaksi (
    transaksi_id SERIAL PRIMARY KEY,
    rekening_id INT,
    tipe_transaksi VARCHAR(20),
    jumlah NUMERIC(18,2),
    keterangan VARCHAR(255),
    tanggal TIMESTAMP DEFAULT NOW(),

    FOREIGN KEY (rekening_id) REFERENCES rekening(rekening_id)
);

-- =========================================
-- INSERT NASABAH (10 DATA)
-- =========================================
INSERT INTO nasabah (nama, nik, alamat, no_hp) VALUES
('Budi Santoso', '1111111111', 'Jakarta', '0811111111'),
('Siti Aminah', '2222222222', 'Bandung', '0822222222'),
('Andi Wijaya', '3333333333', 'Surabaya', '0833333333'),
('Dewi Lestari', '4444444444', 'Yogyakarta', '0844444444'),
('Rudi Hartono', '5555555555', 'Semarang', '0855555555'),
('Maya Putri', '6666666666', 'Medan', '0866666666'),
('Agus Salim', '7777777777', 'Makassar', '0877777777'),
('Lina Marlina', '8888888888', 'Depok', '0888888888'),
('Joko Susilo', '9999999999', 'Bekasi', '0899999999'),
('Tono Saputra', '1010101010', 'Tangerang', '0810101010');

-- =========================================
-- INSERT REKENING (10 DATA)
-- =========================================
INSERT INTO rekening (nasabah_id, no_rekening, jenis_rekening, saldo) VALUES
(1, '10000001', 'Tabungan', 1000000),
(2, '10000002', 'Tabungan', 1500000),
(3, '10000003', 'Giro', 2000000),
(4, '10000004', 'Tabungan', 2500000),
(5, '10000005', 'Giro', 3000000),
(6, '10000006', 'Tabungan', 3500000),
(7, '10000007', 'Tabungan', 4000000),
(8, '10000008', 'Giro', 4500000),
(9, '10000009', 'Tabungan', 5000000),
(10,'10000010', 'Tabungan', 5500000);

-- =========================================
-- INSERT TRANSAKSI (20 DATA)
-- =========================================
INSERT INTO transaksi (rekening_id, tipe_transaksi, jumlah, keterangan) VALUES
(1, 'debit', 100000, 'Tarik tunai'),
(1, 'kredit', 200000, 'Transfer masuk'),
(2, 'debit', 150000, 'Belanja'),
(2, 'kredit', 300000, 'Gaji'),
(3, 'debit', 500000, 'Bayar listrik'),
(3, 'kredit', 1000000, 'Transfer'),
(4, 'debit', 250000, 'Top up ewallet'),
(4, 'kredit', 400000, 'Transfer masuk'),
(5, 'debit', 300000, 'Bayar internet'),
(5, 'kredit', 600000, 'Transfer'),
(6, 'debit', 350000, 'Belanja'),
(6, 'kredit', 700000, 'Gaji'),
(7, 'debit', 400000, 'Tarik tunai'),
(7, 'kredit', 800000, 'Transfer'),
(8, 'debit', 450000, 'Bayar tagihan'),
(8, 'kredit', 900000, 'Transfer masuk'),
(9, 'debit', 500000, 'Belanja'),
(9, 'kredit', 1000000, 'Gaji'),
(10,'debit', 550000, 'Tarik tunai'),
(10,'kredit', 1100000, 'Transfer masuk');

-- =========================================
-- TEST QUERY
-- =========================================
SELECT * FROM nasabah;
SELECT * FROM rekening;
SELECT * FROM transaksi;
```

**lalu track di hasura**

![testing-track-databank-hasura](/img/testing/testing-track-databank-has.png)

# install apache jmeter di wsl

## 1. periksa java

```
java -version
```

maulanaysf@INFDPO-70001474:~$ java -version
openjdk version "17.0.17" 2025-10-21
OpenJDK Runtime Environment (build 17.0.17+10-Ubuntu-124.04)
OpenJDK 64-Bit Server VM (build 17.0.17+10-Ubuntu-124.04, mixed mode, sharing)

## 2. Download Apache Jmeter

### Buat direktori
mkdir -p ~/tools && cd ~/tools

### Download JMeter versi terbaru (cek versi terbaru di https://jmeter.apache.org)
wget https://downloads.apache.org/jmeter/binaries/apache-jmeter-5.6.3.tgz

### Ekstrak
tar -xzf apache-jmeter-5.6.3.tgz

### Masuk ke direktori JMeter
cd apache-jmeter-5.6.3

## 3. set env

### Tambahkan ke .bashrc
echo 'export JMETER_HOME=~/tools/apache-jmeter-5.6.3' >> ~/.bashrc
echo 'export PATH=$JMETER_HOME/bin:$PATH' >> ~/.bashrc

### Apply perubahan
source ~/.bashrc

### Verifikasi
jmeter --version