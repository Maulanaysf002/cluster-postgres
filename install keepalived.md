# installasi

```
sudo dnf install -y keepalived
```

# buat script check haproxy

```
sudo nano /etc/keepalived/chk_haproxy.sh
```

```
#!/bin/bash
PGPORT=5432
nc -z 127.0.0.1 $PGPORT >/dev/null 2>&1
if [ $? -eq 0 ]; then
 exit 0
else
 exit 1
fi
```

# Buat user keepalived_script

```
sudo useradd -r -s /sbin/nologin keepalived_script
```

# konfigurasi keepalived

## node 1

```
sudo tee /etc/keepalived/keepalived.conf <<'EOF'
global_defs {
    router_id hasurapgdc1
}

vrrp_script chk_haproxy {
    script "/etc/keepalived/chk_haproxy.sh"
    interval 2
    weight -50
    fall 2
    rise 1
}

vrrp_instance VI_1 {
    state BACKUP
    interface ens32
    virtual_router_id 51
    priority 130
    advert_int 1
    unicast_src_ip 10.100.13.244
    unicast_peer {
        10.100.13.245
        10.100.14.231
    }
    virtual_ipaddress {
        10.100.14.239/32 dev ens32
    }
    track_script {
        chk_haproxy
    }
}
EOF
```

## node 2

```
sudo tee /etc/keepalived/keepalived.conf <<'EOF'
global_defs {
    router_id hasurapgdc2
}

vrrp_script chk_haproxy {
    script "/etc/keepalived/chk_haproxy.sh"
    interval 2
    weight -50
    fall 2
    rise 1
}

vrrp_instance VI_1 {
    state BACKUP
    interface ens32
    virtual_router_id 51
    priority 130
    advert_int 1
    unicast_src_ip 10.100.13.245
    unicast_peer {
        10.100.13.244
        10.100.14.231
    }
    virtual_ipaddress {
        10.100.14.239/32 dev ens32
    }
    track_script {
        chk_haproxy
    }
}
EOF
```

## node 3

```
sudo tee /etc/keepalived/keepalived.conf <<'EOF'
global_defs {
    router_id hasurapgdc3
}

vrrp_script chk_haproxy {
    script "/etc/keepalived/chk_haproxy.sh"
    interval 2
    weight -50
    fall 2
    rise 1
}

vrrp_instance VI_1 {
    state BACKUP
    interface ens32
    virtual_router_id 51
    priority 130
    advert_int 1
    unicast_src_ip 10.100.14.231
    unicast_peer {
        10.100.13.244
        10.100.13.245
    }
    virtual_ipaddress {
        10.100.14.239/32 dev ens32
    }
    track_script {
        chk_haproxy
    }
}
EOF
```

# jalankan keepalived

```
sudo systemctl daemon-reload
sudo systemctl enable --now keepalived
sudo systemctl status keepalived

sudo systemctl restart keepalived
```

# testing login postgres

# Test primary
psql -h 10.100.14.239 -p 5432 -U postgres -c "SELECT inet_server_addr(), pg_is_in_recovery();"

# Test replica
psql -h 10.100.14.239 -p 5433 -U postgres -c "SELECT inet_server_addr(), pg_is_in_recovery();"


![hasil-installasi-cluster-postgres](/img/installasi/hasil-installasi-cluster-postgres.png)


# issue

## SEalinux memblokir penggunaan nc sehingga script tidak bisa dibaca

```
sudo ausearch -m avc -ts recent | audit2allow -M keepalived_nc
sudo semodule -i keepalived_nc.pp
```