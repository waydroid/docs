---
description: Säkerhetskopiera och återställ appar och data med Seedvault
---

# Säkerhetskopiera och återställa appar och data

Du kan använda [Seedvault](https://github.com/seedvault-app/seedvault) för att säkerhetskopiera och återställa data. Seedvault är förinstallerat i Waydroid.

## Säkerhetskopiera

### 1. Välj Seedvault som säkerhetskopieringsleverantör

Öppna **Inställningar > System > Säkerhetskopiering > Byt leverantör** och välj Seedvault.

![](../.gitbook/assets/backup-provider.png)

### 2. Skriv ned lösenfrasen

En lösenfras visas. Den används för kryptering och behövs när du återställer säkerhetskopian.

![](../.gitbook/assets/backup-passphrase-copy.png)

### 3. Skapa en säkerhetskopia

Välj **Säkerhetskopiera** i menyn med tre punkter.

![](../.gitbook/assets/backup-backup-now.png)

När säkerhetskopieringen är klar finns data i `~/.local/share/waydroid/data/media/0/.SeedVaultAndroidBackup`.

## Återställa

### 1. Kopiera säkerhetskopian

Kopiera `.SeedVaultAndroidBackup` till `~/.local/share/waydroid/data/media/0/`.

### 2. Starta återställningen

Kör `am start com.stevesoltys.seedvault/.restore.RestoreActivity` i ett skal för att starta återställningen. Du kan använda antingen `waydroid shell` eller `adb shell`.

![](../.gitbook/assets/backup-restore-storage.png)

Du ombeds välja lagringsplats.

### 3. Ange lösenfrasen

Ange lösenfrasen som visades när du konfigurerade Seedvault.

![](../.gitbook/assets/backup-restore-passphrase.png)

### 4. Återställ

Tryck på **Återställ**.
