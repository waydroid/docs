# Bygga Waydroid med Android-Generic Project

[Android-Generic Project](https://android-generic.github.io), som är känt för att tillföra PC-mål till AOSP-baserade ROM:ar, stöder även Waydroid-mål.

Det här dokumentet beskriver hur du använder AG för att bygga Waydroid.

## Kom igång

Om du vill börja arbeta med Android och LineageOS behöver du sätta dig in i [Repo](https://source.android.com/source/using-repo.html), [versionshantering med Git](https://source.android.com/source/version-control.html) och [Android-Generic Projects dokumentation](https://android-generic-project.gitbook.io/documentation/android-generic-project-getting-started).

### Initiera

Initiera ditt lokala arkiv med LineageOS-träden:

```
repo init -u https://github.com/LineageOS/android.git -b lineage-18.1 --git-lfs
```

Hämta sedan Android-Generic och Waydroid:

```
wget -O - https://raw.githubusercontent.com/waydroid/android_vendor_waydroid/lineage-18.1/manifest_scripts/generate-manifest.sh | bash
```

```
git clone https://github.com/android-generic/vendor_ag vendor/ag
```

### Synkronisera

Synkronisera källkoden:

```
repo sync
```

Konfigurera den lokala byggmiljön:

```
. build/envsetup.sh
```

### Konfigurera

#### Äldre metod

Den äldre metoden använder Bash-skriptet `vendor/ag/legacy-scripts/waydroid-build/waydroid_build.sh`.

```
bash vendor/ag/legacy-scripts/waydroid-build/waydroid_build.sh --help
Compiles and packages Waydroid for target arch

Syntax:
	waydroid_build [-a|--arch arm|arm64|x86|x86_64] [-c|--clean] [-p|--package] [-r|--rom_name Name]
options:
	-a|--arch (option) Specify arch for build (arm, arm64, x86, x86_64)
	-c|clean     Run 'make clean' before build
	-p|--package     Package build using ROM_NAME
	-r|--rom_name (ROM_NAME) Name used for package build filename (ex: Lineage-17.1)
```

Om du vill bygga Waydroid för x86_64, rensa före bygget och paketera resultatet i en zip-fil kör du:

```
bash vendor/ag/legacy-scripts/waydroid-build/waydroid_build.sh -a x86_64 -c -p
```

#### Grafiskt gränssnitt

Nu använder vi AG för följande steg. Skriv detta i terminalen:

```
ag-menu waydroid
```

En meny visas:

![](<../.gitbook/assets/image (1).png>)

Du kan hoppa över de två första stegen (`01-generate-manifest-gui` och `02-sync-project`) och gå vidare till:

#### 03-apply-base-patches

Markera steget och välj OK. Då appliceras alla Waydroid-patchar ovanpå LineageOS. Om det uppstår konflikter följer du anvisningarna i [Lösa patchkonflikter manuellt](manual-patch-resolution.md). Annars kan du fortsätta med nästa steg.

#### 10-build-options

Byggalternativen liknar i stort sett dem för vanliga PC-byggen. Här går vi igenom dem.

#### Välj produkttyp

![](<../.gitbook/assets/image (4).png>)

Här väljer du målenheten för bygget.

#### Välj varianttyp

![](<../.gitbook/assets/image (3).png>)

Här väljer du variant: `user`, `userdebug` eller `eng`. `userdebug` är vanligast vid testning.

#### Välj apptyp

![](<../.gitbook/assets/image (2).png>)

<mark style="color:orange;">!!VARNING: ALLA ARKITEKTURMÅL HAR ÄNNU INTE FULLT STÖD!!</mark>\
Här väljer du vilka apptyper Waydroid ska innehålla: FOSS, GMS, EMU-Gapps, OpenGapps eller Vanilla.

#### Välj integrering med skrivbordsläge

![](../.gitbook/assets/image.png)

Waydroid innehåller som standard ett anpassat gränssnitt för skrivbordsläge: Boringdroid. Här kan du välja att även inkludera ett alternativ.

#### Välj ytterligare alternativ

![](<../.gitbook/assets/image (6).png>)

**Rensa före bygget** – kör `make clean` före kompileringen.

**Skapa zip-paket** – skapar ett zip-paket när kompileringen är klar. <mark style="color:orange;">(Kräver att `7zz` och `simg2img` är installerade.)</mark>

#### Rensa inför bygget

Detta kör enbart `make clean`.

#### Starta bygget

Bygget startar med de alternativ du valt ovan. Om någon information saknas meddelar terminalen eller popup-fönstret det.

Därefter följer du i stort sett samma steg som för AG:s PC-bygge. Se [Android-Generic Projects dokumentation](https://android-generic-project.gitbook.io/documentation/android-generic-project-getting-started) för fortsatta anvisningar.
