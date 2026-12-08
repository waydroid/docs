# Kommandoradsalternativ för Waydroid

Waydroid har kommandon och alternativ för programmets olika delar.

## Grundläggande användning

```text
waydroid [-h] [-V] [-l LOG] [--details-to-stdout] [-v] [-q] <åtgärd> ...
```

### Allmänna alternativ

| Alternativ | Beskrivning |
| --- | --- |
| `-h`, `--help` | Visa hjälp och avsluta. |
| `-V`, `--version` | Visa programmets versionsnummer och avsluta. |
| `-l LOG`, `--log LOG` | Sökväg till loggfilen. |
| `--details-to-stdout` | Skriv detaljer, till exempel utdata från bygget, till standardutmatningen i stället för till loggen. |
| `-v`, `--verbose` | Skriv mer information till loggfilerna. Det kan försämra prestandan. |
| `-q`, `--quiet` | Skriv inga loggmeddelanden. |

### Åtgärder

| Åtgärd | Beskrivning |
| --- | --- |
| `status` | Snabb kontroll av Waydroids status. |
| `log` | Följ Waydroids loggfil. |
| `init` | Konfigurera Waydroid och installera systemavbildningar. |
| `upgrade` | Uppgradera systemavbildningarna. |
| `session` | Hantera Waydroid-sessionen. |
| `container` | Hantera containern. |
| `app` | Hantera appar. Se [Installera och köra Android-appar](install-and-run-android-applications.md). |
| `prop` | Hantera Android-egenskaper. |
| `show-full-ui` | Visa Android i ett fönster i helskärmsläge. |
| `first-launch` | Starta Waydroid och fråga om initiering vid behov. Standardåtgärd. |
| `shell` | Kör ett kommando i ett fjärrskal. |
| `logcat` | Visa Androids logcat. |
| `adb` | Hantera ADB-anslutningen. |
| `bugreport` | Skapa ett arkiv med en felrapport. |

## Initieringsalternativ

```text
waydroid init [-h] [-i IMAGES_PATH] [-f] [-c SYSTEM_CHANNEL] [-v VENDOR_CHANNEL] [-r ROM_TYPE] [-s SYSTEM_TYPE] [--client]
```

| Alternativ | Beskrivning |
| --- | --- |
| `-h`, `--help` | Visa hjälp och avsluta. |
| `-i IMAGES_PATH`, `--images_path IMAGES_PATH` | Egen sökväg till Waydroids systemavbildningar. Standard: `/var/lib/waydroid/images`. |
| `-f`, `--force` | Initiera konfiguration och avbildningar igen. |
| `-c SYSTEM_CHANNEL`, `--system_channel SYSTEM_CHANNEL` | Egen systemkanal. Ange en OTA-kanals webbadress. Standard är den officiella OTA-servern. |
| `-v VENDOR_CHANNEL`, `--vendor_channel VENDOR_CHANNEL` | Egen leverantörskanal. Ange en OTA-kanals webbadress. Standard är den officiella OTA-servern. |
| `-r ROM_TYPE`, `--rom_type ROM_TYPE` | ROM-typ: `lineage`, `bliss` eller en OTA-kanals webbadress. Standard: `LineageOS`. |
| `-s SYSTEM_TYPE`, `--system_type SYSTEM_TYPE` | Systemtyp: `VANILLA`, `FOSS` eller `GAPPS`. Standard: `VANILLA`. |
| `--client` | Kör i användarläge och anslut till fjärrtjänsten för initiering. |

## Loggalternativ

```text
waydroid log [-h] [-n LINES] [-c]
```

| Alternativ | Beskrivning |
| --- | --- |
| `-h`, `--help` | Visa hjälp och avsluta. |
| `-n LINES`, `--lines LINES` | Antal inledande rader som ska visas. |
| `-c`, `--clear` | Töm loggen. |

## Containeralternativ

```text
waydroid container [-h] {start,stop,restart,freeze,unfreeze} ...
```

| Delåtgärd | Beskrivning |
| --- | --- |
| `start` | Starta containern. |
| `stop` | Stoppa containern. |
| `restart` | Starta om containern. |
| `freeze` | Pausa containern. |
| `unfreeze` | Återuppta containern. |

## Sessionsalternativ

```text
waydroid session [-h] {start,stop} ...
```

| Delåtgärd | Beskrivning |
| --- | --- |
| `start` | Starta sessionen. |
| `stop` | Stoppa sessionen. |

## Appalternativ

```text
waydroid app [-h] {install,remove,launch,intent,list} ...
```

| Delåtgärd | Beskrivning |
| --- | --- |
| `install PACKAGE` | Installera ett paket i containern. `PACKAGE` är sökvägen till APK-filen. |
| `remove PACKAGE` | Ta bort appen med det angivna paketnamnet från containern. |
| `launch PACKAGE` | Starta en app. |
| `intent ACTION URI` | Starta en app med den angivna åtgärden och URI:n. |
| `list` | Visa installerade appar. |

Se även [Installera och köra Android-appar](install-and-run-android-applications.md).

## Egenskapsalternativ

```text
waydroid prop [-h] {get,set} ...
```

| Delåtgärd | Beskrivning |
| --- | --- |
| `get KEY` | Hämta värdet för en egenskap från containern. |
| `set KEY VALUE` | Ange värdet för en egenskap i containern. |

Se [Egenskapsalternativ för Waydroid](waydroid-prop-options.md) för tillgängliga egenskaper.

## Uppgraderingsalternativ

```text
waydroid upgrade [-h] [-o]
```

| Alternativ | Beskrivning |
| --- | --- |
| `-h`, `--help` | Visa hjälp och avsluta. |
| `-o`, `--offline` | Uppdatera endast konfigurationen. |

## ADB-alternativ

```text
waydroid adb [-h] {connect,disconnect} ...
```

| Delåtgärd | Beskrivning |
| --- | --- |
| `connect` | Anslut ADB till Android-containern. |
| `disconnect` | Koppla från ADB från Android-containern. |

## Alternativ för `shell`

```text
waydroid shell [-h] [-u UID] [-g GID] [-s CONTEXT] [-L] [-C] [-G] [COMMAND ...]
```

| Alternativ | Beskrivning |
| --- | --- |
| `-h`, `--help` | Visa hjälp och avsluta. |
| `-u UID`, `--uid UID` | UID att köra som. Om `-g` inte anges används samma värde även för GID. |
| `-g GID`, `--gid GID` | GID att köra som. |
| `-s CONTEXT`, `--context CONTEXT` | Byt till den angivna SELinux- eller AppArmor-säkerhetskontexten. Ignoreras om `-L` anges. |
| `-L`, `--nolsm` | Inaktivera LXC:s övergång mellan säkerhetsdomäner. Då tillämpar LXC inte heller något seccomp-filter för hela containern. |
| `-C`, `--allcaps` | Be LXC att inte ta bort privilegier. |
| `-G`, `--nocgroup` | Be LXC att inte byta till containerns cgroup. |

> **Varning:** `-L`, `-C` och `-G` är farliga alternativ som kan leda till att privilegier läcker in i containern.

## Exempel

Spara Waydroids logg i en fil:

```bash
waydroid log > ~/waydroid-log.txt
```

Spara Androids logcat i en fil:

```bash
sudo waydroid logcat > ~/waydroid-logcat.txt
```

### Initiera med testavbildningar

Skapa katalogen `usr/share/waydroid-extra/images` och packa upp dina anpassade avbildningar där.

Rensa först tidigare Waydroid-data. Om kommandot misslyckas startar du om datorn och försöker igen:

```bash
sudo rm -rf /var/lib/waydroid /home/.waydroid ~/waydroid
```

Kör sedan:

```bash
sudo waydroid init -f
sudo waydroid init
```

Om testavbildningarna finns på en annan plats, till exempel `~/Downloads/test_build/`, kör du i stället:

```bash
sudo waydroid init -f
sudo waydroid init -i ~/Downloads/test_build
```
