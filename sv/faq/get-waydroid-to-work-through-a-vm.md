---
description: Detta gäller även GPU:er som inte stöds, till exempel från NVIDIA
---

# Köra Waydroid i en virtuell maskin

Du kan tvinga Waydroid att köras utan GPU-acceleration genom att ändra konfigurationsfilen för Waydroid:

```
nano /var/lib/waydroid/waydroid.cfg
```

Lägg till följande rader i avsnittet `[properties]`:

```
ro.hardware.gralloc=default
ro.hardware.egl=swiftshader
```

Tillämpa konfigurationen med:

```js
sudo waydroid upgrade -o
```

### QEMU
QEMU är den enda virtuella maskin som är känd för att ha fungerande 3D-acceleration. Möjligen fungerar även crosvm.

QEMU behöver vara konfigurerat med virtio-gpu och 3D-grafikacceleration aktiverad både för virtio-gpu och bildskärmen, till exempel Spice eller SDL. EGL-headless fungerar också med Waydroid och är användbart på dedikerade VM-servrar. Dessa metoder fungerar med QEMU-byggen som har stöd för 3D-acceleration.

Du kan också använda vidarekoppling av GPU till den virtuella maskinen. Det fungerar med alla virtualiseringsprogram som stöder funktionen.
