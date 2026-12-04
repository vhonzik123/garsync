# Kde jsme a jak navázat

Stav k 4. 12. 2026: **verze 1.0.3 (trasy importované do Moje Mapy) je ve forku a uživatel ji vyzkoušel; čeká na odeslání pull requestu autorovi originálu.**

## Co kde je

| Kde | Stav |
|---|---|
| Repozitář | fork <https://github.com/vhonzik123/garsync>, větev `main`; originál je `upstream` |
| Sestavení | `dist/chrome`, `dist/edge`, `dist/firefox`, `dist/test` a zipy 1.0.3 (mimo git); postup v [TECHNICKY_NAVRH.md](TECHNICKY_NAVRH.md) |
| Větev pro autora | `imported-routes` ve forku: originál `6dcd15e` a jeden commit jen s kódem a testy |
| Návrh pro autora originálu | text a obrázky v místní složce `upstream-proposal/` (mimo git) |
| Ověřeno | testy 4/4; zkoušky v anonymním prohlížeči se smyšlenou trasou; zkouška uživatele (4. 12., rozsah nezapsaný) |
| Neověřeno | Firefox |

## Čeká na uživatele

1. Otevřít pull request: <https://github.com/jhnngrg/garsync/compare/main...vhonzik123:garsync:imported-routes>, text z `upstream-proposal/PODNET.md`.

## Další kroky

Podle [TODO.md](TODO.md).
