# Waydroid

Waydroid använder en containerbaserad metod för att starta ett komplett Android-system på ett vanligt GNU/Linux-system.

## Översikt

Waydroid använder Linux-namnrymder (user, pid, uts, net, mount, ipc) för att köra ett komplett Android-system i en container och tillhandahålla Android-appar på alla GNU/Linux-baserade plattformar.

Android-systemet i containern har direkt åtkomst till maskinvaran det behöver.

Android-miljön levereras med en anpassad, minimal systemavbildning baserad på [LineageOS](https://lineageos.org). Den aktuella avbildningen bygger på Android 13.

## Innehåll

### Användning

{% content-ref url="usage/install-on-desktops.md" %}
[Installationsanvisningar](usage/install-on-desktops.md)
{% endcontent-ref %}

{% content-ref url="usage/install-and-run-android-applications.md" %}
[Installera och köra Android-appar](usage/install-and-run-android-applications.md)
{% endcontent-ref %}

{% content-ref url="usage/waydroid-command-line-options.md" %}
[Kommandoradsalternativ för Waydroid](usage/waydroid-command-line-options.md)
{% endcontent-ref %}

{% content-ref url="usage/waydroid-prop-options.md" %}
[Egenskapsalternativ för Waydroid](usage/waydroid-prop-options.md)
{% endcontent-ref %}

### Vanliga frågor

{% content-ref url="faq/google-play-certification.md" %}
[Google Play-certifiering](faq/google-play-certification.md)
{% endcontent-ref %}

{% content-ref url="faq/disable-on-screen-keyboard.md" %}
[Stänga av skärmtangentbordet](faq/disable-on-screen-keyboard.md)
{% endcontent-ref %}

{% content-ref url="faq/disable-touch-sounds.md" %}
[Stänga av ljud vid skärmtryck](faq/disable-touch-sounds.md)
{% endcontent-ref %}

{% content-ref url="faq/community-projects-we-like.md" %}
[Projekt i gemenskapen](faq/community-projects-we-like.md)
{% endcontent-ref %}

{% content-ref url="faq/get-waydroid-to-work-through-a-vm.md" %}
[Köra Waydroid i en virtuell maskin](faq/get-waydroid-to-work-through-a-vm.md)
{% endcontent-ref %}

{% content-ref url="faq/using-adb-with-waydroid.md" %}
[Använda ADB med Waydroid](faq/using-adb-with-waydroid.md)
{% endcontent-ref %}

{% content-ref url="faq/setting-up-waydroid-only-sessions.md" %}
[Konfigurera fristående Waydroid-sessioner](faq/setting-up-waydroid-only-sessions.md)
{% endcontent-ref %}

{% content-ref url="faq/setting-up-a-shared-folder.md" %}
[Konfigurera en delad mapp](faq/setting-up-a-shared-folder.md)
{% endcontent-ref %}

{% content-ref url="faq/color-correction-in-mutter.md" %}
[Färgkorrigering i Mutter](faq/color-correction-in-mutter.md)
{% endcontent-ref %}

{% content-ref url="faq/backup-restore-apps-and-data.md" %}
[Säkerhetskopiera och återställa appar och data](faq/backup-restore-apps-and-data.md)
{% endcontent-ref %}

{% content-ref url="faq/using-custom-waydroid-images.md" %}
[Använda anpassade Waydroid-avbildningar](faq/using-custom-waydroid-images.md)
{% endcontent-ref %}

{% content-ref url="faq/install-system-app.md" %}
[Installera en systemapp](faq/install-system-app.md)
{% endcontent-ref %}

### Utveckling

{% content-ref url="development/compile-waydroid-lineage-os-based-images.md" %}
[Bygga LineageOS-baserade Waydroid-avbildningar](development/compile-waydroid-lineage-os-based-images.md)
{% endcontent-ref %}

{% content-ref url="development/manual-patch-resolution.md" %}
[Lösa patchkonflikter manuellt](development/manual-patch-resolution.md)
{% endcontent-ref %}

{% content-ref url="development/compile-waydroid-using-android-generic-project.md" %}
[Bygga Waydroid med Android-Generic Project](development/compile-waydroid-using-android-generic-project.md)
{% endcontent-ref %}

### Felsökning

{% content-ref url="debugging/getting-essential-information.md" %}
[Samla in grundläggande information](debugging/getting-essential-information.md)
{% endcontent-ref %}

{% content-ref url="debugging/networking-issues.md" %}
[Nätverksproblem](debugging/networking-issues.md)
{% endcontent-ref %}

{% content-ref url="debugging/known-issues.md" %}
[Kända problem](debugging/known-issues.md)
{% endcontent-ref %}

{% content-ref url="debugging/troubleshooting.md" %}
[Allmän felsökning](debugging/troubleshooting.md)
{% endcontent-ref %}

### Hjälp till att förbättra dokumentationen

Du kan hjälpa till genom att skicka in en pull request till [dokumentationsförrådet](https://github.com/waydroid/docs).

### Licensiering

{% content-ref url="licensing/licensing.md" %}
[Licensiering](licensing/licensing.md)
{% endcontent-ref %}

## Rapportera fel

Om du hittar ett problem med Waydroid kan du [rapportera ett fel](https://github.com/Waydroid/waydroid/issues/new/choose).

## Kontakta oss

Om du vill komma i kontakt med utvecklarna kan du gå med i Waydroids grupper på:

- [Matrix](https://matrix.to/#/#waydroid:matrix.org)
- [Telegram](https://t.me/WayDroid)
- [Reddit](https://www.reddit.com/r/waydroid/)

## Tack

Vi vill tacka alla fantastiska team och projekt: @Anbox, @LineageOS, @Android-x86, @spurv, @LXC och många fler. Ni visar vägen för öppen innovation inom Linux- och Android-gemenskapen.
