# Installera en APK som systemapp med OverlayFS

Du kan installera en APK som systemapp utan att skaffa root-behörighet i Android eller använda en anpassad systemavbildning. Kör följande kommandon och byt ut `APKNAMN.apk` mot APK-filens namn:

```
sudo install -vpD APKNAMN.apk /var/lib/waydroid/overlay/system/priv-app/YourAPkName/APKNAMN.apk
sudo systemctl restart waydroid-container
```
Referenser:
https://github.com/waydroid/waydroid/discussions/1001
https://github.com/waydroid/waydroid/issues/1109
