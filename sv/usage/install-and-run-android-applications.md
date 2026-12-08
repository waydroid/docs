# Installera och köra Android-appar

Waydroid har flera kommandon för att hantera appar. Visa dem med `waydroid app --help`:

```text
usage: waydroid app [-h] {install,remove,launch,intent,list} ...

options:
  -h, --help            show this help message and exit

subaction:
  {install,remove,launch,intent,list}
    install             push a single package to the container and install it
    remove              remove single app package from the container
    launch              start single application
    intent              start single application
    list                list installed applications
```

Installera en Android-app så här:

```bash
waydroid app install xyz.apk
```

Starta sedan appen från programmenyn på skrivbordet.

Om du känner till appens Android-paketnamn, till exempel `com.xxx.yyy`, kan du även starta den från kommandoraden:

```bash
waydroid app launch com.foo.bar
```

APK-filer som du hittar på nätet stöder ibland bara ARM och fungerar då inte på x86_64.

Du kan installera [F-Droid](https://f-droid.org) för att hitta och installera appar med ett grafiskt gränssnitt. Om du installerade en GAPPS-avbildning kan du i stället använda Play Butik.
