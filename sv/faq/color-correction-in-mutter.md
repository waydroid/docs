---
description: Korrigera färgerna när du använder Mutter
---

# Färgkorrigering i Mutter

### Använda en patchad version av Mutter

Om du använder den patchade Mutter-versionen från Waydroid-förrådet med patchen för inverterade färger, GNOME 42 eller senare, eller mutter-rounded, bör Waydroid visa färgerna korrekt.

### Använda standardversionen av Mutter

Om du inte kan installera den patchade versionen av Mutter kör du följande i värdsystemets skal:

```bash
waydroid prop set persist.waydroid.invert_colors true
```

När det här alternativet är aktiverat ska du inte använda det tillsammans med läget för flera fönster.

Du kan också göra detta från Android-skalet:

```bash
settings put secure accessibility_display_inversion_enabled 1
```

Kommandot i Android-skalet korrigerar alla färger utom de i startanimeringen.
