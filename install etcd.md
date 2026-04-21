# install etc menggunakan command

```
ETCD_VERSION=v3.2.26
wget https://github.com/etcd-io/etcd/releases/download/v3.2.26/etcd-v3.2.26-linux-amd64.tar.gz

tar -xvzf etcd-v3.2.26-linux-amd64.tar.gz
cd etcd-v3.2.26-linux-amd64

sudo mv etcd etcdctl /usr/local/bin/

etcd --version
```

![install-etcd](/img/installasi/install-etcd.png)


**buat file service**

```
sudo tee /etc/systemd/system/etcd.service <<EOF
[Unit]
Description=etcd key-value store
Documentation=https://github.com/etcd-io/etcd
After=network-online.target
Wants=network-online.target

[Service]
User=etcd
Type=notify
ExecStart=/usr/local/bin/etcd --config-file /data/etcd/etcd.conf
Restart=always
RestartSec=10s
LimitNOFILE=40000

[Install]
WantedBy=multi-user.target
EOF
```

**buat user dan directory**

```
# User & group
sudo groupadd --system etcd
sudo useradd -s /sbin/nologin --system -g etcd etcd

# Direktori data & config
sudo mkdir -p /var/lib/etcd
sudo mkdir -p /etc/etcd
sudo chown -R etcd:etcd /var/lib/etcd
```

**enable services**

```
sudo systemctl daemon-reload
sudo systemctl enable --now etcd
```

# Edit config etcd sesuai node

```
sudo systemctl status etcd

sudo mkdir -p /data/etcd
sudo nano /data/etcd/etcd.conf
sudo chown -R etcd:etcd /data/etcd
sudo chmod 644 /data/etcd/etcd.conf

# ubah path data confg
sudo sed -i 's|EnvironmentFile=/etc/etcd/etcd.conf|EnvironmentFile=/data/etcd/etcd.conf|' /etc/systemd/system/etcd.service

# restart
sudo systemctl daemon-reload
sudo systemctl restart etcd
sudo systemctl status etcd
```

**buat data dir /data/etcd/data**

```
sudo mkdir -p /data/etcd/data
sudo chown -R etcd:etcd /data/etcd
sudo restorecon -Rv /data/etcd
```

## node 1
```
name: 'hasurapgdc1'
initial-cluster-token: 'cluster123'
initial-cluster-state: 'new'
initial-cluster: 'hasurapgdc1=http://10.100.13.244:2380,hasurapgdc2=http://10.100.13.245:2380,hasurapgdc3=http://10.100.14.231:2380'
data-dir: '/data/etcd/data'
initial-advertise-peer-urls: http://10.100.13.244:2380
listen-peer-urls: http://10.100.13.244:2380
advertise-client-urls: 'http://10.100.13.244:2379,http://127.0.0.1:2379'
listen-client-urls: 'http://10.100.13.244:2379,http://127.0.0.1:2379'
heartbeat-interval: 100
election-timeout: 1000
log-level: info
auto-compaction-retention: 24
```

## node 2

```
name: 'hasurapgdc2'
initial-cluster-token: 'cluster123'
initial-cluster-state: 'new'
initial-cluster: 'hasurapgdc1=http://10.100.13.244:2380,hasurapgdc2=http://10.100.13.245:2380,hasurapgdc3=http://10.100.14.231:2380'
data-dir: '/data/etcd/data'
initial-advertise-peer-urls: 'http://10.100.13.245:2380'
listen-peer-urls: 'http://10.100.13.245:2380'
advertise-client-urls: 'http://10.100.13.245:2379,http://127.0.0.1:2379'
listen-client-urls: 'http://10.100.13.245:2379,http://127.0.0.1:2379'
heartbeat-interval: 100
election-timeout: 1000
log-level: info
auto-compaction-retention: 24
```

## node 3

```
name: 'hasurapgdc3'
initial-cluster-token: 'cluster123'
initial-cluster-state: 'new'
initial-cluster: 'hasurapgdc1=http://10.100.13.244:2380,hasurapgdc2=http://10.100.13.245:2380,hasurapgdc3=http://10.100.14.231:2380'
data-dir: '/data/etcd/data'
initial-advertise-peer-urls: http://10.100.14.231:2380
listen-peer-urls: http://10.100.14.231:2380
advertise-client-urls: 'http://10.100.14.231:2379,http://127.0.0.1:2379'
listen-client-urls: 'http://10.100.14.231:2379,http://127.0.0.1:2379'
heartbeat-interval: 100
election-timeout: 1000
log-level: info
auto-compaction-retention: 24
```

# issue 

## tidak bisa baca /data/etcd

```
# Set SELinux context yang benar untuk /data/etcd
sudo semanage fcontext -a -t etc_t "/data/etcd(/.*)?"
sudo restorecon -Rv /data/etcd

# Verifikasi context sudah berubah
ls -laZ /data/etcd/etcd.conf
# Expected: ... system_u:object_r:etc_t:s0 ... etcd.conf
```

## SElinux memblokir /usr/local/bin/etcd

```
# Cek context binary sekarang
ls -laZ /usr/local/bin/etcd

# Fix context binary etcd
sudo semanage fcontext -a -t bin_t "/usr/local/bin/etcd"
sudo restorecon -Rv /usr/local/bin/etcd

# Verifikasi
ls -laZ /usr/local/bin/etcd
# Expected: ... system_u:object_r:bin_t:s0 ... etcd
```

## ubah service file agar bisa menggunakan format yaml

```
sudo nano /etc/systemd/system/etcd.service

[Unit]
Description=etcd key-value store
Documentation=https://github.com/etcd-io/etcd
After=network-online.target
Wants=network-online.target

[Service]
User=etcd
Type=notify
ExecStart=/usr/local/bin/etcd --config-file /data/etcd/etcd.conf
Restart=always
RestartSec=10s
LimitNOFILE=40000

[Install]
WantedBy=multi-user.target
```

# cek siapa yang jadi leader

```
ETCDCTL_API=3 etcdctl \
  --endpoints=http://10.100.13.244:2379,http://10.100.13.245:2379,http://10.100.14.231:2379 \
  endpoint status -w table
```