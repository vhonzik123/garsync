# TODO

## Příprava
- [x] Fork `vhonzik123/garsync`, klon, remote `upstream`
- [x] Průzkum stávajícího kódu ([TECHNICKY_NAVRH.md](TECHNICKY_NAVRH.md), oddíl 1)
- [x] Získat text rozhovoru se zadáním
- [x] Sepsat [ZADANI.md](ZADANI.md)
- [x] Schválit návrh fičury ([TECHNICKY_NAVRH.md](TECHNICKY_NAVRH.md), oddíl 2) a otevřené otázky

## Fičura
- [x] 1. Opravit `extension/test/background-modes.test.mjs` na Windows (`fileURLToPath`)
- [x] 2. `buildPathExportUrl`, `garminSportForTrackType` a testy
- [x] 3. Bridge `getItem`, `mapy-bridge.test.mjs`, seznam testů v `build.sh`
- [x] 4. Přepínač `importedRoutes` (`flags.js` i zápis v `build.sh`), text `error.NO_ITEM`
- [x] 5. Tlačítko v `#pathcontent`, `loadItem`, `openDialog(load)`, zkouška v prohlížeči
- [x] 6. README
- [x] 7. Sestavení
- [ ] 8. Zkouška na skutečném účtu (uživatel); potom upravit v README větu o neověření

## K rozhodnutí
- [ ] `store/privacy-policy.html` neuvádí technické údaje o připojení ke Garminu, které doplněk ukládá (starší stav z originálu)
- [ ] Poslat návrh autorovi originálu (podklady v místní složce `upstream-proposal/`, mimo git)

## Verze 1.0.3
- [x] Zvýšit verzi, otestovat, sestavit
- [x] Commit a push do forku
