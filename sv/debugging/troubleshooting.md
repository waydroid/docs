---
description: Om du stöter på problem kan du läsa den officiella felrapporteringen [Waydroids ärendehantering](https://github.com/waydroid/waydroid/issues)
---

# Allmän felsökning

#### Allmänna tips
Waydroid utvecklas snabbt. Om du stöter på problem kan du börja med följande:

1. Kontrollera att Waydroid-paketet är uppdaterat.
2. Kontrollera att du har den senaste Waydroid-avbildningen genom att köra `waydroid upgrade`.
3. Återställ Waydroid:
    * stoppa tjänsten `waydroid-container.service` med `sudo systemctl stop waydroid-container.service`
    * rensa data med `sudo rm -rf /var/lib/waydroid /home/.waydroid ~/waydroid ~/.share/waydroid ~/.local/share/applications/*aydroid* ~/.local/share/waydroid`
    * initiera om med `sudo waydroid init -f` eller `sudo waydroid init -f -i /usr/share/waydroid-extra/images`
    * starta tjänsten igen med `sudo systemctl start waydroid-container.service`

#### Tjänsten för urklippshantering startar inte

Installera [pyclip](https://repology.org/project/python:pyclip/versions).

#### Det fysiska tangentbordet fungerar ibland inte

Tryck på vänster Alt-tangent.

#### Kommandon i Waydroids skal rapporterar att de saknas eller inte är åtkomliga

På Arch-baserade distributioner kan ett känt problem med `lxc-attach` göra att kommandon som `adbd` eller `settings` inte fungerar i Waydroids skal. En möjlig lösning är att ersätta kommandot `sudo waydroid shell` med `sudo lxc-attach -P /var/lib/waydroid/lxc/ -n waydroid --clear-env`.

#### VARNING: Tjänstehanteraren `/dev/binder` har avslutats

Se https://github.com/waydroid/waydroid/issues/136.
Aktivera [PSI](https://www.kernel.org/doc/html/latest/accounting/psi.html) genom att lägga till `psi=1` på kärnans kommandorad.
