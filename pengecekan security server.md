# Server 1 (confluent-4)
## cek user & hak akses

```bash
sudo getent group wheel
cat /etc/passwd
```
hasilnya:

![server1-pengecekan-user-dan-hak-akses](../img/server1-pengecekan-user-dan-hak-akses.png)

## Firewall Status

```bash
sudo systemctl status firewalld
sudo firewall-cmd --list-all
```
hasilnya:

![server1-pengecekan-firewall-status](../img/server1-pengecekan-firewall-status.png)

## Update & Patch System

```bash
sudo dnf check-update
```

hasilnya:

![server1-pengecekan-update-patch-system](../img/server1-pengecekan-update-patch-system.png)

dnf belum terupdate dengan patch yang terbaru, yaitu tanggal 24 maret 2026.

# Server 2 (confluent-5)

## cek user & hak akses

```bash
sudo getent group wheel
cat /etc/passwd
```
hasilnya:


## Firewall Status

```bash
sudo systemctl status firewalld
sudo firewall-cmd --list-all
```
hasilnya:


## Update & Patch System

```bash
sudo dnf check-update
```

hasilnya:



dnf belum terupdate dengan patch yang terbaru, yaitu tanggal 24 maret 2026.

# Server 3 (confluent-6)
## cek user & hak akses

```bash
sudo getent group wheel
cat /etc/passwd
```
hasilnya:


## Firewall Status

```bash
sudo systemctl status firewalld
sudo firewall-cmd --list-all
```
hasilnya:


## Update & Patch System

```bash
sudo dnf check-update
```

hasilnya:



dnf belum terupdate dengan patch yang terbaru, yaitu tanggal 24 maret 2026.
