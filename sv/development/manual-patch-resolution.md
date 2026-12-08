# Lösa patchkonflikter manuellt

När skriptet `apply-waydroid-patches` är klart visas resultatet för varje patch. Kopiera hela resultatet från terminalen till en textfil så att du kan gå igenom det. Varje patch anges som `Applying`, `Already applied` eller `Conflicts`. Det är bara vissa av posterna med `Conflicts` som behöver åtgärdas.

Vissa patchar finns i flera varianter för olika leverantörskonfigurationer. Därför kan resultatet se ut så här:

```text
Conflicts          system/core/0015-init-don-t-bail-out-even-no-SELinux-domain-defined.patch
Applying          system/core/0015-init-don-t-bail-out-even-no-SELinux-domain-defined.patch 0
```

Här misslyckades patchen som börjar med `0015-`, men en alternativ tillämpning av patchen lyckades. Om din leverantörskonfiguration ger samma resultat kan du ignorera den patchen. Om endast en patch anges med `Conflicts` behöver du däremot åtgärda konflikten.

Applicera först patchen manuellt:

```text
git am "<SOURCES_ROOT>/vendor/extra/waydroid-patches/base-patches-<AOSP_SDK_VERSION>/<PATCH_PATH>"
```

Det är väntat att kommandot misslyckas, men det behövs inför nästa steg. Försök sedan applicera filen med kommandot `patch`:

```text
patch -p1 < "<SOURCES_ROOT>/vendor/extra/waydroid-patches/base-patches-<AOSP_SDK_VERSION>/<PATCH_PATH>"
```

Då skapas filerna `.orig` och `.rej`, som hjälper dig att hitta det som behöver rättas. När du har löst konflikterna (innehållet i `.rej`-filerna) tar du bort `.rej`- och `.orig`-filerna och lägger till filerna i indexet:

```text
git add -A
```

Fortsätt sedan med den väntande `git am`-åtgärden från det första steget:

```text
git am --continue
```

När du har applicerat patcharna i det lokala projektet skapar du patchen som behövs för att lösa konflikten:

```text
git format-patch -1
```

Kopiera sedan patchen till rätt leverantörskatalog för konflikten. Konflikter i grundpatcharna ska placeras i katalogen `vendor/extra/waydroid-patches/roms-patches/your-rom-name/`. Exempel:

```text
cp system/core/0001-init-don-t-bail-out-even-no-SELinux-domain-defined.patch vendor/extra/waydroid-patches/roms-patches/__YourRomName__/system/core/0015-init-don-t-bail-out-even-no-SELinux-domain-defined.patch
```
