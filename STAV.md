# Kde jsme a jak navázat

Stav k 4. 12. 2026: **verze 1.0.3 (trasy importované do Moje Mapy) je sestavená a ve forku, čeká na zkoušku na skutečném účtu.**

## Co kde je

| Kde | Stav |
|---|---|
| Repozitář | fork <https://github.com/vhonzik123/garsync>, větev `main`; originál je `upstream` |
| Sestavení | `dist/chrome`, `dist/edge`, `dist/firefox`, `dist/test` a zipy 1.0.3 (mimo git); postup v [TECHNICKY_NAVRH.md](TECHNICKY_NAVRH.md) |
| Návrh pro autora originálu | místní složka `upstream-proposal/` (mimo git), neodeslaný |
| Ověřeno | testy 4/4; skutečná Mapy.com se smyšlenou trasou: Chrome s vloženými skripty (i tlačítko a dialog v plánovači) a Edge s načteným rozšířením |
| Neověřeno | export skutečné trasy z přihlášeného účtu, odeslání do Garminu, Firefox, skutečné rozšíření v Chrome |

## Čeká na uživatele

1. Zkouška (TODO, krok 8): vypnout GarSync z obchodu, načíst `dist/chrome` přes *Načíst rozbalené*, otevřít importovanou trasu v Moje Mapy, odeslat. Zkontrolovat název, délku, hodinky a že se nic neuložilo do Stažených; potom i naplánovanou, uloženou a sdílenou trasu.
2. Po zkoušce rozhodnout o odeslání návrhu autorovi.

## Další kroky

Podle [TODO.md](TODO.md).
