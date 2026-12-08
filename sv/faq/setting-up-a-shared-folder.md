# Konfigurera en delad mapp

Användaren @wachidadinugroho har tagit fram anvisningar för att dela en mapp mellan Waydroid och värdsystemets filsystem.

Med en delad mapp kan du kopiera och klistra in filer från värdsystemet så att de blir tillgängliga i Waydroid/Android.

`sudo mount --bind <källa> ~/.local/share/waydroid/data/media/0/<mål>`

Kontrollera sedan att målmappen finns:

`sudo ls ~/.local/share/waydroid/data/media/0/`

**Exempel:**

```
 sudo mount --bind ~/Documents ~/.local/share/waydroid/data/media/0/Documents
 sudo mount --bind ~/Downloads ~/.local/share/waydroid/data/media/0/Download
 sudo mount --bind ~/Music ~/.local/share/waydroid/data/media/0/Music
 sudo mount --bind ~/Pictures ~/.local/share/waydroid/data/media/0/Pictures
 sudo mount --bind ~/Videos ~/.local/share/waydroid/data/media/0/Movies
```

Du kan även skapa en egen monteringspunkt.

## Montera det interna lagringsutrymmet

Ett annat alternativ är att montera det interna lagringsutrymmet direkt i en målmapp på värdsystemet. Använd `bindfs` för att ange din användare som ägare till alla monterade filer. Behörigheterna för de ursprungliga filerna i källmappen bevaras.

```
sudo mkdir /mnt/waydroid
sudo bindfs --mirror=$(id -u) ~/.local/share/waydroid/data/media/0 /mnt/waydroid
```
