# Kända problem

### Containern startar inte: dnsmasq kan inte öppna sin PID-fil

#### En möjlig orsak är AppArmor. Så här åtgärdar du problemet:

Redigera `/etc/apparmor.d/usr.sbin.dnsmasq` eller `/etc/apparmor.d/local/usr.sbin.dnsmasq` och lägg till följande rader:

```
@{run}/waydroid-lxc/ r,
@{run}/waydroid-lxc/* rw,
```

### Grafikproblem

Datorer med två grafikkort kan få en förvrängd eller flimrande bild. Prova [det här skriptet](https://github.com/Quackdoc/waydroid-scripts/blob/main/waydroid-choose-gpu.sh) för att välja vilket grafikkort Waydroid ska använda.

### Containern startar inte efter uppgradering till Android 13 (LineageOS 20)

Från och med Android 13 måste filsystemet i din hemkatalog ha stöd för ACL. Om du till exempel använder BTRFS med en krypterad `systemd-homed`-katalog kontrollerar du att den inte monteras med alternativet `noacl`.

Om du använder `systemd-homed` skapar du filen `/etc/systemd/system/systemd-homed.service.d/btrfs-acl.conf` med följande innehåll:

```
[Service]
Environment=SYSTEMD_HOME_MOUNT_OPTIONS_BTRFS=acl,compress=zstd:1,user_subvol_rm_allowed
```
