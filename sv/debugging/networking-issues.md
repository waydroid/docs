# Nätverksproblem

### Hämta nätverksinformation

Kör följande kommando för att visa information om nätverksgränssnitten:

`ip addr show`

### Konfigurera brandväggen

* **firewalld**
```bash
firewall-cmd --zone=trusted --add-interface=waydroid0 --permanent
```

* **UFW** eller **GUFW**
```bash
sudo ufw allow 53
sudo ufw allow 67
sudo ufw default allow FORWARD
```

* **IPTABLES**
Kontrollera om IPTABLES har policyn `DROP` för `FORWARD`:
```bash
iptables --list-rules | grep FORWARD
```
Om så är fallet ändrar du den till `ACCEPT`:
```bash
iptables -P FORWARD ACCEPT
```
