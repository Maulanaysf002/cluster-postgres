# install postgres

```
# 1. Install repo PGDG
sudo dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-9-x86_64/pgdg-redhat-repo-latest.noarch.rpm

# 2. Disable modul postgresql bawaan Rocky
sudo dnf -qy module disable postgresql

# 3. Install PostgreSQL 16
sudo dnf install -y postgresql16-server postgresql16-contrib postgresql16

# 4. Verifikasi
ls /usr/pgsql-16/bin/postgres
# Expected: /usr/pgsql-16/bin/postgres

# 5. Verifikasi versi
/usr/pgsql-16/bin/postgres --version
# Expected: postgres (PostgreSQL) 16.x
```


# install patroni

```
sudo dnf install -y python3 python3-pip python3-devel libpq-devel gcc --nobest
sudo pip3 install --upgrade pip
sudo pip3 install patroni==3.3.2 python-etcd psycopg2-binary

patroni --version

sudo mkdir -p /etc/patroni
```

## buat service patroni

```
sudo tee /etc/systemd/system/patroni@.service <<EOF
[Unit]
Description=Patroni PostgreSQL HA - %i
Documentation=https://patroni.readthedocs.io
After=syslog.target network.target etcd.service

[Service]
Type=simple
User=postgres
Group=postgres
ExecStart=/usr/local/bin/patroni /etc/patroni/%i.yml
ExecReload=/bin/kill -s HUP \$MAINPID
KillMode=process
TimeoutSec=0
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF
```

**buat directory data postgres**

```
# Buat direktori
sudo mkdir -p /database/postgresql/16/main
sudo mkdir -p /database/log/postgresql

# Set ownership ke postgres
sudo chown -R postgres:postgres /database
sudo chmod -R 755 /database
sudo chmod 700 /database/postgresql/16/main
```



**hasil node 1**
![install-patroni-nodeq](img/installasi/image-1.png)

# config node 1

```
sudo tee /etc/patroni/16-main.yml <<'EOF'
scope: "16-main"
namespace: "/postgresql-common/"
name: hasurapgdc1

etcd3:
  hosts:
    - 10.100.13.244:2379
    - 10.100.13.245:2379
    - 10.100.14.231:2379

restapi:
  listen: 10.100.13.244:8008
  connect_address: 10.100.13.244:8008

bootstrap:
  dcs:
    ttl: 10
    loop_wait: 10
    retry_timeout: 10
    maximum_lag_on_failover: 67108864
    check_timeline: true
    postgresql:
      use_pg_rewind: true
      remove_data_directory_on_rewind_failure: false
      remove_data_directory_on_diverged_timelines: true
      use_slots: true
      parameters:
        wal_level: replica
        hot_standby: "on"
        wal_keep_size: 512MB
        max_wal_senders: 20
        max_replication_slots: 20
        wal_log_hints: "on"
        track_commit_timestamp: "off"
  initdb:
    - encoding: UTF8
    - data-checksums
  pg_hba:
    - local all all peer
    - host all all 127.0.0.1/32 md5
    - host all all ::1/128 md5
    - host all all 10.100.13.244/24 md5
    - host all all 10.100.13.245/24 md5
    - host all all 10.100.14.231/24 md5
    - host all all 10.100.14.239/32 md5
    - local replication all peer
    - host replication all 127.0.0.1/32 md5
    - host replication all ::1/128 md5
    - host replication all 10.100.13.244/24 md5
    - host replication all 10.100.13.245/24 md5
    - host replication all 10.100.14.231/24 md5
    - host replication all 10.100.14.239/32 md5
    - host all all 0.0.0.0/0 md5
    - host replication all 0.0.0.0/0 md5

postgresql:
  listen: "*:15432"
  connect_address: 10.100.13.244:5432
  use_unix_socket: true
  data_dir: /database/postgresql/16/main
  bin_dir: /usr/pgsql-16/bin
  config_dir: /database/postgresql/16/main
  pgpass: /var/lib/pgsql/.pgpass
  authentication:
    replication:
      username: "replicator"
      password: "rep-pass"
    superuser:
      username: "postgres"
      password: "your-password"
  parameters:
    unix_socket_directories: '/var/run/postgresql/'
    logging_collector: 'on'
    log_directory: '/database/log/postgresql'
    log_filename: 'postgresql-16-main.log'
    log_rotation_age: '1d'
    log_rotation_size: '100MB'
EOF
```



# config node 2

```
sudo tee /etc/patroni/16-main.yml <<'EOF'
scope: "16-main"
namespace: "/postgresql-common/"
name: hasurapgdc2

etcd3:
  hosts:
    - 10.100.13.244:2379
    - 10.100.13.245:2379
    - 10.100.14.231:2379

restapi:
  listen: 10.100.13.245:8008
  connect_address: 10.100.13.245:8008

bootstrap:
  dcs:
    ttl: 10
    loop_wait: 10
    retry_timeout: 10
    maximum_lag_on_failover: 67108864
    check_timeline: true
    postgresql:
      use_pg_rewind: true
      remove_data_directory_on_rewind_failure: false
      remove_data_directory_on_diverged_timelines: true
      use_slots: true
      parameters:
        wal_level: replica
        hot_standby: "on"
        wal_keep_size: 512MB
        max_wal_senders: 20
        max_replication_slots: 20
        wal_log_hints: "on"
        track_commit_timestamp: "off"
  initdb:
    - encoding: UTF8
    - data-checksums
  pg_hba:
    - local all all peer
    - host all all 127.0.0.1/32 md5
    - host all all ::1/128 md5
    - host all all 10.100.13.244/24 md5
    - host all all 10.100.13.245/24 md5
    - host all all 10.100.14.231/24 md5
    - host all all 10.100.14.239/32 md5
    - local replication all peer
    - host replication all 127.0.0.1/32 md5
    - host replication all ::1/128 md5
    - host replication all 10.100.13.244/24 md5
    - host replication all 10.100.13.245/24 md5
    - host replication all 10.100.14.231/24 md5
    - host replication all 10.100.14.239/32 md5
    - host all all 0.0.0.0/0 md5
    - host replication all 0.0.0.0/0 md5

postgresql:
  listen: "*:15432"
  connect_address: 10.100.13.245:15432
  use_unix_socket: true
  data_dir: /database/postgresql/16/main
  bin_dir: /usr/pgsql-16/bin
  config_dir: /database/postgresql/16/main
  pgpass: /var/lib/pgsql/.pgpass
  authentication:
    replication:
      username: "replicator"
      password: "rep-pass"
    superuser:
      username: "postgres"
      password: "password"
  parameters:
    unix_socket_directories: '/var/run/postgresql/'
    logging_collector: 'on'
    log_directory: '/database/log/postgresql'
    log_filename: 'postgresql-16-main.log'
    log_rotation_age: '1d'
    log_rotation_size: '100MB'
EOF
```

# config node 3

```
sudo tee /etc/patroni/16-main.yml <<'EOF'
scope: "16-main"
namespace: "/postgresql-common/"
name: hasurapgdc3

etcd3:
  hosts:
    - 10.100.13.244:2379
    - 10.100.13.245:2379
    - 10.100.14.231:2379

restapi:
  listen: 10.100.14.231:8008
  connect_address: 10.100.14.231:8008

bootstrap:
  dcs:
    ttl: 10
    loop_wait: 10
    retry_timeout: 10
    maximum_lag_on_failover: 67108864
    check_timeline: true
    postgresql:
      use_pg_rewind: true
      remove_data_directory_on_rewind_failure: false
      remove_data_directory_on_diverged_timelines: true
      use_slots: true
      parameters:
        wal_level: replica
        hot_standby: "on"
        wal_keep_size: 512MB
        max_wal_senders: 20
        max_replication_slots: 20
        wal_log_hints: "on"
        track_commit_timestamp: "off"
  initdb:
    - encoding: UTF8
    - data-checksums
  pg_hba:
    - local all all peer
    - host all all 127.0.0.1/32 md5
    - host all all ::1/128 md5
    - host all all 10.100.13.244/24 md5
    - host all all 10.100.13.245/24 md5
    - host all all 10.100.14.231/24 md5
    - host all all 10.100.14.239/32 md5
    - local replication all peer
    - host replication all 127.0.0.1/32 md5
    - host replication all ::1/128 md5
    - host replication all 10.100.13.244/24 md5
    - host replication all 10.100.13.245/24 md5
    - host replication all 10.100.14.231/24 md5
    - host replication all 10.100.14.239/32 md5
    - host all all 0.0.0.0/0 md5
    - host replication all 0.0.0.0/0 md5

postgresql:
  listen: "*:15432"
  connect_address: 10.100.14.231:15432
  use_unix_socket: true
  data_dir: /database/postgresql/16/main
  bin_dir: /usr/pgsql-16/bin
  config_dir: /database/postgresql/16/main
  pgpass: /var/lib/pgsql/.pgpass
  authentication:
    replication:
      username: "replicator"
      password: "rep-pass"
    superuser:
      username: "postgres"
      password: "password"
  parameters:
    unix_socket_directories: '/var/run/postgresql/'
    logging_collector: 'on'
    log_directory: '/database/log/postgresql'
    log_filename: 'postgresql-16-main.log'
    log_rotation_age: '1d'
    log_rotation_size: '100MB'
EOF
```

# jalankan service patroni

```
sudo systemctl daemon-reload
sudo systemctl enable patroni@16-main
sudo systemctl start patroni@16-main
```

# cek apakah partoni sudah berjalan

```
sudo systemctl status patroni@16-main
```

**hasilnya**
![patroni running di node 1](img/installasi/image-2.png)

**cek postgres running di node1**
![postgres running di node 1](img/installasi/image-3.png)


# cek siapa yang jadi leader

```
patronictl -c /etc/patroni/16-main.yml list
```

# cek postgres

```
# Cek proses postgres
ps aux | grep postgres | grep -v grep

# Cek port 5432 listen
ss -tlnp | grep 5432

# Cek via Patroni
patronictl -c /etc/patroni/16-main.yml list

# Cek koneksi ke postgres
sudo -u postgres psql -c "SELECT version();"
```