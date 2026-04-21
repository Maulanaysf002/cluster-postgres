# keepalived

## cek journalctl untuk melihat history error

```
journalctl -xeu keepalived --no-pager | tail -10
```

# Patroni

## cek leader cluster postgres

```
patronictl -c /etc/patroni/16-main.yml list
```

## cek journalctl untuk melihat error

```
journalctl -xeu patroni@16-main --no-pager | tail -10
```