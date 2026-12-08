---
description: För vissa projekt kan Linux användas enbart för bakgrunds- eller underhållsuppgifter, medan Waydroids användargränssnitt i helskärmsläge är huvudgränssnittet.
---

# Konfigurera en Waydroid-session utan skrivbordsmiljö

Det här dokumentet beskriver hur du konfigurerar en Wayland-session för att köra Waydroid i helskärmsläge.

## Konfiguration

Du behöver skapa några filer. Vilka filer som behövs beror på vilken Wayland-session du använder.

Skapa filerna med innehållet nedan.

### Cage

Innehåll i `/usr/share/wayland-sessions/waydroid.desktop`:

```
[Desktop Entry]
Name=Waydroid
Comment=Android-system i en container
Exec=/usr/bin/cage waydroid show-full-ui
Type=Application
```

### Mutter

Innehåll i `/usr/bin/mutter-session.sh` (gör filen körbar):

```
#!/bin/sh
mutter --wayland &
sleep 5
export DISPLAY=:1
waydroid show-full-ui
```

Innehåll i `/usr/share/wayland-sessions/mutter.desktop`:

```
[Desktop Entry]
Name=Waydroid on Mutter
Comment=Android-system i en container
Exec=/usr/bin/mutter-session.sh
Type=Application
```

### Weston

Innehåll i `~/.config/weston.ini`:

```
[libinput]
enable-tap=true

[shell]
panel-position=none
```

Innehåll i `/usr/bin/waydroid-session.sh`:

```
#!/bin/sh
weston &
sleep 3
konsole -e waydroid show-full-ui
```

Innehåll i `/usr/share/wayland-sessions/waydroid.desktop`:

```
[Desktop Entry]
Name=Waydroid på Weston
Comment=Android-system i en container
Exec=/usr/bin/waydroid-session.sh
Type=Application
```

### Wayfire

Innehåll i `/usr/bin/wayfire-session.sh`:

```
#!/bin/sh
wayfire &
export DISPLAY=:1
sleep 5
waydroid show-full-ui
```

Innehåll i `/usr/share/wayland-sessions/wayfire.desktop`:

```
[Desktop Entry]
Name=Waydroid på Wayfire
Comment=Android-system i en container
Exec=/usr/bin/wayfire-session.sh
Type=Application
```
