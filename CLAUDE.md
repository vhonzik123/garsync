# GarSync (fork)

Rozšíření prohlížeče, které pošle trasu naplánovanou na Mapy.com do Garmin Connect a do hodinek nebo cyklopočítače. Fork [jhnngrg/garsync](https://github.com/jhnngrg/garsync) (MIT), do kterého doplňujeme vlastní fičuru.

## Kde co je

**Při navázání na práci začni souborem [STAV.md](STAV.md)**; po dokončení práce ho aktualizuj.

1. [ZADANI.md](ZADANI.md) – co má nová fičura dělat.
2. [TECHNICKY_NAVRH.md](TECHNICKY_NAVRH.md) – jak funguje stávající kód a jak se fičura zapojí.
3. [TODO.md](TODO.md) – úkoly.

## Dohody

- Dokumenty i komunikace česky. Kód, komentáře a commit zprávy anglicky jako v originále.
- Texty v UI vždy anglicky i česky (`extension/lib/i18n.js`).
- Testy: `node --test "extension/test/*.test.mjs"` (z kořene repozitáře).
- Build: `store/build.sh` (výstup v `dist/`).
- Nové fičury se zkoušejí za přepínačem v `extension/lib/flags.js` (v originále je zapíná jen sestavení *GarSync TEST*).
- Remote `origin` je fork `vhonzik123/garsync`, `upstream` originál. Commit a push jen na výslovný pokyn.
- Fork je **veřejný**: nepatří do něj osobní údaje, GPX vlastních tras ani cookies a tokeny z Garminu.
- Licence MIT a copyright původního autora zůstávají.

## Pravidla pro kód (platí pro všechny)

- Každá funkce má popis v hlavičce (JSDoc, anglicky).
- Respektuj existující formátování souboru (odsazení, uvozovky, středníky).
- Nepřepisuj existující kód, pokud to není nutné pro danou změnu. Žádné refaktoringy navíc.
- Logování přes template literals (`` `…${x}…` ``).

## Workflow s agenty

Hlavní konverzace je dirigent: sama kód nepíše, jen deleguje na agenty v `.claude/agents/`.

1. Načti [STAV.md](STAV.md) a [TODO.md](TODO.md) a vyber další úkol.
2. **architekt** (Opus) projde [ZADANI.md](ZADANI.md), [TECHNICKY_NAVRH.md](TECHNICKY_NAVRH.md) a kód a připraví plán po krocích. Když se návrh mění, aktualizuje i TECHNICKY_NAVRH.md.
3. Plán mi ukaž a počkej na schválení.
4. Pro každý krok: **vyvojar** (Sonnet) implementuje, **tester** (Haiku) ověří.
   Když tester hlásí NEPROŠLO, vrať chybu vývojáři. Po 3 neúspěšných pokusech se zastav a zeptej se mě.
5. Po posledním zeleném testu **nasazovac** (Haiku) spustí build.
6. Na konci aktualizuj [STAV.md](STAV.md) a odškrtni hotové položky v [TODO.md](TODO.md). Necommituj, dokud neřeknu.

## Nasazení k vyzkoušení

Rozbalený doplněk z `dist/` → `chrome://extensions` → Režim pro vývojáře → Načíst rozbalené.
