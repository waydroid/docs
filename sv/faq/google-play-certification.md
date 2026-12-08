# Google Play-certifiering

När du startar Waydroid med GAPPS för första gången får du ett meddelande om att enheten inte är certifierad av **Google Play Protect**.
Följ anvisningarna på skärmen för att certifiera enheten själv, eller använd genvägen nedan:

* Öppna en terminal.
* Kör följande kommando:
```sh
sudo waydroid shell -- sh -c "sqlite3 /data/data/*/*/gservices.db 'select value from main where name = \"android_id\";'"
```
* Registrera enheten i ditt Google-konto på [https://www.google.com/android/uncertified](https://www.google.com/android/uncertified) med siffersträngen som kommandot skrev ut.
* Vänta några minuter medan Googles tjänster uppdateras. Starta sedan om Waydroid:
```sh
waydroid session stop
```
