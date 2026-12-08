# Installationsanvisningar

## Arch Linux

Arch Linux-gemenskapen har samlat installationsanvisningar för Arch på Arch Wiki:

{% embed url="https://wiki.archlinux.org/title/Waydroid" %}

## postmarketOS

postmarketOS-gemenskapens wiki innehåller installationsanvisningar och felsökningstips:

{% embed url="https://wiki.postmarketos.org/wiki/Waydroid" %}

## Zorin OS

Användaren @Aman9das har skrivit en utförlig guide för att installera Waydroid på Zorin OS:

{% embed url="https://github.com/Aman9das/Waydroid_Setup_Guide" %}

## Sailfish OS

Några bidragsgivare till sailfishos-open har sammanställt en resurs för installation av Waydroid på Sailfish OS:

{% embed url="https://github.com/sailfishos-open/waydroid" %}

## Fedora

Waydroid finns i det officiella paketförrådet. Installera det med:

```bash
sudo dnf install waydroid
```

Starta sedan Waydroid från programmenyn och klistra in följande webbadresser i OTA-fälten när du initierar systemet:

Systemets OTA-kanal: `https://ota.waydro.id/system`

Leverantörens OTA-kanal: `https://ota.waydro.id/vendor`

### Silverblue, Kinoite med flera

Samma anvisningar gäller för Fedoras oföränderliga varianter, men använd `rpm-ostree` i stället för `dnf`:

```bash
rpm-ostree install waydroid
```

## openSUSE Tumbleweed och Slowroll

Användaren @runa-chin har skrivit en utförlig guide för installation av Waydroid på openSUSE Tumbleweed och openSUSE Slowroll:

{% embed url="https://github.com/waydroid/waydroid/discussions/1463" %}

## KISS Linux

Användaren Mederim har skrivit en guide för att installera Waydroid på KISS Linux:

{% embed url="https://github.com/Mederim/kiss-waydroid" %}

## Void Linux

Waydroid finns i det officiella paketförrådet. Läs även `/usr/share/doc/waydroid/README.voidlinux` efter installationen för ytterligare anvisningar.

```bash
sudo xbps-install -S waydroid
```

## Debian, Ubuntu och närbesläktade distributioner

{% hint style="info" %}
Kontrollera att Wayland-sessionen är aktiverad (Ubuntu 22.04 eller senare).
{% endhint %}

{% embed url="https://linuxconfig.org/how-to-enable-disable-wayland-on-ubuntu-22-04-desktop" %}

### Kontrollera att Waydroid finns i distributionens paketförråd

- **Debian 14+, Ubuntu 26.10+ och distributioner som bygger på dessa**

  Waydroid finns i de officiella paketförråden.
  → Hoppa över konfigurationen av paketförrådet och gå direkt till [Installera Waydroid](#installera-waydroid).

- **Debian 13 (Trixie)**

  Waydroid finns i paketförrådet `backports`. Aktivera backports genom att redigera källfilen för APT och uppdatera sedan paketlistorna.
  → Hoppa över tredjepartsförrådet och gå direkt till [Installera Waydroid](#installera-waydroid).

- **Äldre Debian- och Ubuntu-versioner**

  Aktivera Waydroids externa paketförråd. Installera först förutsättningarna och lägg till det officiella Waydroid-förrådet:

  ```bash
  sudo apt install curl ca-certificates -y
  curl -s https://repo.waydro.id | sudo bash
  ```

  > Om skriptet inte kan identifiera distributionen lägger du till `-s <DISTRO>`.
  > Värden som stöds: **mantic**, **focal**, **jammy**, **kinetic**, **lunar**, **noble**, **plucky**, **questing**, **bookworm**, **bullseye**, **trixie**, **sid**

- **Droidian**

  Hoppa över stegen ovan och gå direkt till [Installera Waydroid](#installera-waydroid) (eller följ de särskilda anvisningarna för Droidian).

- **Ubuntu Touch**

  Waydroid är redan installerat. Du behöver inte göra något mer.

### Installera Waydroid

```bash
sudo apt update
sudo apt install waydroid -y
```

Starta sedan Waydroid från programmenyn.

## NixOS

NixOS-gemenskapen har en wiki-sida om Waydroid:

{% embed url="https://wiki.nixos.org/wiki/Waydroid" %}

# Felsökning

## Starta Waydroid manuellt

Om du vill starta Waydroid utan `systemctl` följer du stegen nedan.

**Starta containern först:**

```bash
sudo waydroid container start
```

**Öppna en ny terminalflik och starta Waydroid-sessionen utan** _**sudo**_**:**

```bash
waydroid session start
```

När sessionen har startat och meddelandet ”Android with user 0 is ready” visas kan du starta en app från programmenyn eller fortsätta med något av lägena nedan.

## Starta Waydroid i helskärmsläge

_(Du kan köra kommandot medan Waydroid är igång eller använda det för att starta Waydroid i helskärmsläge.)_

```bash
waydroid show-full-ui
```

## Starta Waydroid i flerfönsterläge

Ange först egenskapen medan en Waydroid-session är igång:

```bash
waydroid prop set persist.waydroid.multi_windows true
```

Starta sedan om sessionen:

```bash
waydroid session stop
```

Nu kan du starta en app. Den öppnas då i ett eget fönster.

## Installera om Waydroid

Om något inte fungerar som det ska och du behöver börja om från början följer du stegen nedan.

Kontrollera först att sessionen och containern har stoppats:

```bash
waydroid session stop
sudo waydroid container stop
```

Ta sedan bort Waydroid. På Debian och Ubuntu kan du till exempel köra:

```bash
sudo apt remove waydroid
```

Starta om datorn när Waydroid har tagits bort.

När du har loggat in igen rensar du kvarvarande filer:

```bash
sudo rm -rf /var/lib/waydroid /home/.waydroid ~/waydroid ~/.share/waydroid ~/.local/share/applications/*aydroid* ~/.local/share/waydroid
```

Därefter kan du följa installationsanvisningarna igen.
