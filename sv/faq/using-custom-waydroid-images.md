# Använda egna Waydroid-avbildningar

För att använda egna avbildningar i Waydroid behöver du göra några extra saker.

Hämta först avbildningarna manuellt, till exempel `x86_64`-avbildningen med gapps som systemavbildning och mainline som leverantörsavbildning, [från SourceForge](https://sourceforge.net/projects/waydroid/files/images/). Du kan också använda egna `system.img`- och `vendor.img`-filer som du byggt enligt [bygganvisningarna](../development/compile-waydroid-lineage-os-based-images.md#how-to-build).

Kopiera eller flytta sedan filerna till följande katalog:

```
/etc/waydroid-extra/images/
```

Fram till Waydroid 1.3.3 var `/usr/share/waydroid-extra/images/` den rekommenderade sökvägen. Den fungerar fortfarande. Versionsnumret visas med `waydroid --version`.

Så här installerar du avbildningar från hämtade SourceForge-arkiv. Förutsättningen är att terminalen är öppen i katalogen där arkiven hämtades:

```sh
sudo mkdir -p /etc/waydroid-extra/images
sudo unzip lineage-*-system.zip -d /etc/waydroid-extra/images
sudo unzip lineage-*-vendor.zip -d /etc/waydroid-extra/images
rm lineage-*-system.zip lineage-*-vendor.zip
```

Initiera sedan om Waydroid så att den använder de egna avbildningarna:

```sh
sudo waydroid init -f
```
