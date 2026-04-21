# install paket haproxy

```
# 1. Install dependensi build
sudo dnf install -y gcc make openssl-devel pcre-devel systemd-devel wget tar
sudo dnf install -y zlib-devel

# 2. Download source HAProxy 2.0.33
cd /tmp
wget https://www.haproxy.org/download/2.0/src/haproxy-2.0.33.tar.gz

# 3. Ekstrak
tar xzvf haproxy-2.0.33.tar.gz
cd haproxy-2.0.33

# 4. Compile dan install
make TARGET=linux-glibc \
     USE_OPENSSL=1 \
     USE_PCRE=1 \
     USE_SYSTEMD=1 \
     USE_ZLIB=1
sudo make install

# 5. Verifikasi
haproxy -v
# Expected: HAProxy version 2.0.33
```

# buat service haproxy

```
sudo tee /etc/systemd/system/haproxy.service <<EOF
[Unit]
Description=HAProxy Load Balancer
After=network-online.target
Wants=network-online.target

[Service]
Type=notify
ExecStartPre=/usr/local/sbin/haproxy -f /etc/haproxy/haproxy.cfg -c -q
ExecStart=/usr/local/sbin/haproxy -Ws -f /etc/haproxy/haproxy.cfg -p /run/haproxy.pid
ExecReload=/bin/kill -USR2 \$MAINPID
KillMode=mixed
Restart=always
RestartSec=5s
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
EOF
```

# konfigurasi ha proxy

## node 1,2,3

```
# Buat direktori config
sudo mkdir -p /etc/haproxy

sudo tee /etc/haproxy/haproxy.cfg <<'EOF'
global
    nbthread 4
    maxconn 20000

defaults
    log global
    mode tcp
    option tcplog
    option tcpka
    retries 3
    timeout client 1h
    timeout connect 10s
    timeout server 1h
    timeout check 10s

listen stats
    mode http
    bind *:7000
    stats enable
    stats uri /

listen primary
    bind *:5432
    option httpchk /primary
    http-check expect status 200
    default-server inter 2s fall 2 rise 3 on-marked-down shutdown-sessions
    server node1 10.100.13.244:15432 maxconn 5000 check port 8008
    server node2 10.100.13.245:15432 maxconn 5000 check port 8008
    server node3 10.100.14.231:15432 maxconn 5000 check port 8008

listen standbys
    balance leastconn
    bind *:5433
    option httpchk /replica
    http-check expect status 200
    default-server inter 2s fall 2 rise 3 on-marked-down shutdown-sessions
    server node1 10.100.13.244:15432 maxconn 5000 check port 8008
    server node2 10.100.13.245:15432 maxconn 5000 check port 8008
    server node3 10.100.14.231:15432 maxconn 5000 check port 8008
EOF
```

# enable dan start haproxy

```
sudo systemctl daemon-reload
sudo systemctl enable --now haproxy
sudo systemctl status haproxy
```