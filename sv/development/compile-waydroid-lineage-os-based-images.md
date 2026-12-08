# Bygga Waydroid-avbildningar baserade på LineageOS

## Kom igång

Om du vill börja arbeta med Android och LineageOS behöver du sätta dig in i [Repo](https://source.android.com/source/using-repo.html) och dess [arbetsflöde med Git](https://source.android.com/docs/setup/create/coding-tasks).

### Initiera

Initiera ditt lokala arkiv med LineageOS-träden, till exempel så här:

```text
repo init -u https://github.com/LineageOS/android.git -b lineage-20.0 --git-lfs
repo sync build/make
```

Hämta sedan Waydroids `local_manifests`:

```text
wget -O - https://raw.githubusercontent.com/waydroid/android_vendor_waydroid/lineage-20/manifest_scripts/generate-manifest.sh | bash
```

### Synkronisera

Synkronisera källkoden:

```text
repo sync
```

Konfigurera sedan den lokala byggmiljön:

```text
. build/envsetup.sh
```

### Applicera patchar

När detta är klart applicerar du Waydroid-patcharna:

```text
apply-waydroid-patches
```

## Bygga

Se [LineageOS-wikin](https://wiki.lineageos.org/) för anvisningar om byggmiljön.

### AOSP-mål för Waydroid

```text
lineage_waydroid_arm-userdebug
lineage_waydroid_arm64-userdebug
lineage_waydroid_arm64_only-userdebug
lineage_waydroid_x86-userdebug
lineage_waydroid_x86_64-userdebug
```

### Byggkommandon för Waydroid

```text
. build/envsetup.sh
lunch lineage_waydroid_arm64-userdebug
make systemimage -j$(nproc --all)
make vendorimage -j$(nproc --all)
```

### Skapa avbildningar från en gles avbildning

Utdata från AOSP:s byggsystem är en gles Android-avbildning. Den behöver omvandlas till ett rått filsystem.
Från grenen `lineage-20.0` och framåt är utdata redan en rå avbildning.

På äldre grenar kör du följande kommandon i samma terminal där du nyss byggde en system- och en leverantörsavbildning:

```text
simg2img $OUT/system.img ~/system.img
simg2img $OUT/vendor.img ~/vendor.img
```

Kommandona skapar de råa avbildningarna `~/system.img` och `~/vendor.img`.

### HALIUM-avbildningar

Waydroids officiella OTA-kanaler tillhandahåller särskilda leverantörsavbildningar för HALIUM-system. Det är vanliga leverantörsavbildningar där Mesa-grafikdrivrutinerna har tagits bort för att minska storleken.

Om du vill bygga en HALIUM-avbildning på samma sätt som de officiella avbildningarna inaktiverar du alternativet `TARGET_USE_MESA` före kompileringen:

```text
export TARGET_USE_MESA=false
```

## Felsökning

### Lokalt manifest

Du kan återskapa `local_manifests` manuellt med den tillagda funktionen:

```text
waydroid-generate-manifest
```

Synkronisera sedan igen. Detta raderar alla lokala ändringar, så spara arbetet på en annan gren först.

### Patchkonflikter

Se [Lösa patchkonflikter manuellt](manual-patch-resolution.md).
