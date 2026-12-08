# Samla in viktig information

Viktig information finns på två ställen. Använd kommandona nedan för att hämta den. Om någon ber om loggarna bör du skicka hela resultatet från kommandona och bifoga det i eventuella ärenden du skapar:

`sudo systemctl status waydroid-container.service`

`waydroid log`

`sudo waydroid logcat > ~/waydroid-logcat.txt`

Kontrollera också att kärnan stöder Binder och antingen ashmem eller memfd. Du kan kontrollera stödet med något av följande kommandon:

`grep -i -e android -e memfd -e ashmem "/boot/config-$(uname -r)"`

Eller, i vissa distributioner:

`zgrep -i -e android -e memfd -e ashmem /proc/config.gz`

Om stödet saknas kan du behöva byta till en kärna som stöder detta eller undersöka den patchade modulen `anbox-modules.dkms`.

Det är också bra att ta reda på vilken Linux-miljö du använder. Följande kommandon visar relevant information:

`lsb_release -a` och `uname -a`
