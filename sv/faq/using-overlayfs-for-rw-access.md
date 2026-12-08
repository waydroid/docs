# Skrivåtkomst med OverlayFS

Om din distribution stöder OverlayFS kan du återmontera Waydroids rotfilsystem med skrivåtkomst så här:

  ```
  mount -o rw,remount /var/lib/waydroid/rootfs
  ```
