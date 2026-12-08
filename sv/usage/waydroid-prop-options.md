# Waydroids egenskapsalternativ

Waydroid använder olika egenskaper för att styra hur Android-systemet ska fungera.

Ange en egenskap med kommandot `waydroid prop set <egenskap> <värde>`. Om du vill återställa en egenskap kör du `waydroid prop set <egenskap> ""`.

De flesta inställningar börjar gälla först när du startar om Waydroid-sessionen.

## Waydroid-beteende

* `waydroid prop set persist.waydroid.multi_windows` `true/false` (`bool`): Aktiverar eller inaktiverar integrationen med skrivbordets fönsterhantering.
* `waydroid prop set persist.waydroid.height_padding` `0-9999` (`int`): Justerar marginalen i höjdled.
* `waydroid prop set persist.waydroid.width_padding` `0-9999` (`int`): Justerar marginalen i sidled.
* `waydroid prop set persist.waydroid.width` `0-9999` (`int`): Anger önskad skärmbredd.
* `waydroid prop set persist.waydroid.height` `0-9999` (`int`): Anger önskad skärmhöjd.
* `waydroid prop set persist.waydroid.suspend` `true/false` (`bool`, standard: `true` med kärnversion 4.9 eller senare): Låter Waydroid-containern vila efter skärmens tidsgräns när inga appar är aktiva.
* `waydroid prop set persist.waydroid.uevent` `true/false` (`bool`, standard: `false`): Tillåter Android att få direkt åtkomst till enheter som ansluts eller kopplas från medan systemet körs.
* `waydroid prop set persist.waydroid.reverse_scrolling` `true/false` (`bool`, standard: `false`): Vänder rullningsriktningen.

### Appbeteende

* `waydroid prop set persist.waydroid.fake_touch` (sträng, högst 91 tecken): Kommaseparerad lista med paketnamn där musinmatning ska tolkas som pekinmatning. Jokertecknet `*` stöds. Exempel: ange `"com.rovio.*"` för att matcha alla spel från Rovio.
* `waydroid prop set persist.waydroid.fake_wifi` (sträng, högst 91 tecken): Kommaseparerad lista med paketnamn där systemet alltid ska visa att det är anslutet till Wi-Fi. Jokertecknet `*` stöds. Exempel: ange `"com.gameloft.*"` för att matcha alla spel från Gameloft.

### Felsökning

* `waydroid prop set persist.waydroid.no_presentation` `true/false` (`bool`): Inaktiverar protokollet `wp_presentation`.
* `waydroid prop set persist.waydroid.invert_colors` `true/false` (`bool`): Byter färgrymd från RGBA till BGRA.
* `waydroid prop set persist.waydroid.cursor_on_subsurface` `true/false` (`bool`): Ritar pekaren på en underordnad yta i stället för på pekarens egen yta.
* `waydroid prop set persist.waydroid.cursor_force_shm` `true/false` (`bool`): Skickar alltid `wl_shm`-buffertar för pekarytan.
* `waydroid prop set persist.waydroid.no_background_subsurface` `true/false` (`bool`): Skickar inte en svart bakgrundsyta.
* `waydroid prop set persist.waydroid.use_subsurface` `true/false` (`bool`): Skickar överlagrade underordnade ytor i stället för att låta Android sätta samman fönsterlagren.
