# Technický návrh

## 1. Stávající kód (verze 1.0.2, commit `6dcd15e`)

Rozšíření Manifest V3 v čistém JavaScriptu, bez závislostí a bez sestavovacího kroku. Pro Chrome, Edge a Firefox.

| Soubor v `extension/` | Co dělá |
|---|---|
| `content/mapy-bridge.js` | běží ve stránce Mapy.com (world `MAIN`), čte trasu ze stavu plánovače a posílá ji přes `postMessage` |
| `content/mapy.js` | vlastní řada tlačítek pod *Uložit / Sdílet / Export* (`EXTRA_ACTIONS`), dialog ve shadow DOM, stažení GPX |
| `lib/mapy-route.js` | dekódování `rc` z URL, adresa exportu GPX, odhad sportu, vložení waypointů (`addWaypoints`) |
| `background.js` | volání Garmin Connect: přímo z workeru (cookies + CSRF token + pravidlo `declarativeNetRequest`), jinak přes záložku na pozadí |
| `lib/garmin-api.js` | klient interního `/gc-api`: zařízení, profil, `uploadCourse` (import GPX → uložení kurzu → odeslání do zařízení) |
| `content/garmin.js` | stejná volání uvnitř stránky Garmin Connect (záložní režim) |
| `lib/i18n.js` | texty EN a CS |
| `lib/flags.js` | přepínače fičur |
| `popup/` | panel na liště: návod a volba jazyka |

### Průchod odesláním

1. Tlačítko *Garmin* otevře dialog; souběžně se načítá účet Garmin a trasa.
2. Trasa: parametry ze stavu stránky, jinak z URL → `/api/tplannerexport` na Mapy.com vrátí GPX.
3. Volitelně se průjezdní body doplní jako `<wpt>` (z nich Garmin udělá Course Points).
4. `background.js` → `uploadCourse`: `/course-service/course/import`, `/course-service/course`, `/device-service/devicemessage/messages`.

### Rizika

- Rozhraní Mapy.com (stav `window.Mapy.CML.state.route`, export) i Garmin `/gc-api` jsou interní a mohou se kdykoli změnit.
- Nahrání se nesmí zopakovat po neúspěchu jinak než v prvním, nic neukládajícím kroku (`err.stage === "import"`).

### Testy a sestavení

- Čtyři testy v `extension/test/`; na Windows (Node 24.19.0) 4. 12. 2026 všechny prošly.
- `store/build.sh` potřebuje `python3`, `zip` a `cpio`. Na tomto počítači je dodává místní `.venv` (mimo git): `python3.exe` je kopie `python.exe` z venv, `.venv/Scripts/cpio` je náhradní skript. Po smazání nebo přesunu projektu se musí vytvořit znovu.
- Sestavení v Git Bash z kořene (`sed` kvůli CRLF v pracovní kopii): `PYTHONUTF8=1 PATH="/c/dev/garsync/.venv/Scripts:$PATH" bash -c "$(sed 's/\r$//' store/build.sh)" /c/dev/garsync/store/build.sh`
- Pro vývoj sestavení potřeba není: složku `extension/` jde v Chrome nebo Edge načíst přes *Načíst rozbalené*.

## 2. Nová fičura: trasy importované do Moje Mapy

**Schváleno a naprogramováno 4. 12. 2026, čeká na zkoušku na skutečném účtu.** Fičura je zapnutá i v běžném sestavení; verze v manifestu je 1.0.3 (změněno dodatečně na přání uživatele), návod v popupu se nemění; zkouší se jen v Chrome; README se obnoví z `f6ed24d^`. Sestavení na Windows: místní `.venv` v projektu (mimo git) s `python3.exe` a náhradním skriptem `cpio`.

### Proč to dnes nejde

Panel uložené položky nemá `.route-actions`, takže se tlačítko *Garmin* nevloží. Položka navíc není ve stavu plánovače ani v URL `rc`.

### Jak Mapy.com položku drží (skripty 2.85.15, vyzkoušeno na smyšlené položce)

- Import GPX vytvoří položku typu `path` (GPX s časy může skončit jako `track` = aktivita; mimo zadání). Výchozí `trackType` je `pesky`, uživatel ho může změnit.
- Detail vykresluje komponenta `Mapy.getComponent("path")` (jen world `MAIN`) do `DIV#pathcontent` (potomci `.ui-heroheader`, `.mymapsBox`, `UL.stats`, `DIV`). Při překreslení nejdřív vyprázdní `innerHTML`.
- `_data = { id, type, title, usertitle, data: { info: { totalLength (m), trackType } } }`.
- Export: `POST /api/mapybox-export/v1/path/gpx?id=<id>&rand=<náhodné číslo>`, `Content-Type: application/x-www-form-urlencoded`, tělo `export=gpx`. Neexistující id vrací 404. **Odpověď na skutečné položce není ověřená** (nemáme přihlášený účet).
- Stav plánovače `Mapy.CML.state.route` může na stránce zůstat i při otevřené položce, proto se pro položku nesmí použít `loadRoute()`.

### Změny

| Soubor | Změna |
|---|---|
| `content/mapy-bridge.js` | druhý posluchač: `getItem` → `item` s `{ id, title, km, trackType }` nebo `null` (aktivní komponenta `path`, `_data.type === "path"`, vyplněné id) |
| `content/mapy.js` | `ensureItemButtons()`: pod `#pathcontent > ul.stats` řádek s tlačítkem *Garmin*, jen když bridge položku vrátí; `loadItem()`: POST na export, do Stažených se nic neuloží; `openDialog(load = loadRoute)` |
| `lib/mapy-route.js` | `buildPathExportUrl(id, rand)`, `garminSportForTrackType(trackType)` |
| `lib/flags.js`, `store/build.sh` | přepínač `importedRoutes` (i v zápisu `flags.js` pro sestavení TEST), nový test v seznamu |
| `lib/i18n.js` | `error.NO_ITEM` (EN, CS) |
| `test/` | rozšířit `mapy-route.test.mjs`, nový `mapy-bridge.test.mjs`, opravit `background-modes.test.mjs` pro Windows |

- **Název:** `<trk><name>` z exportovaného GPX, jinak název položky, jinak výchozí.
- **Sport:** `pesky` 3, `beh` 1, `nakole` / `ekolo` / `gravel` 2, `horske_kolo` 5, `silnicni_kolo` 10, jinak a bez typu 3 (turistika). V dialogu jde změnit. Tabulka je vlastní, protože převod přes kritérium plánovače by z `nakole` udělal horské kolo.
- **Délka:** `info.totalLength / 1000`, jinak výpočet z GPX.
- **Course Points:** u položek se nenabízejí.
- Odesílání do Garminu (`background.js`, `garmin-api.js`) beze změny. Data jdou jen z Mapy.com do Garmin Connect, zásady soukromí platí dál.

### Rizika

- Spoléhá na interní `Mapy.getComponent("path")._data` a export `mapybox-export`.
- Když skutečný export nevrátí GPX přímo, dialog ohlásí chybu exportu a bude potřeba upravit `loadItem()`.
- Ve Firefoxu se může POST z content scriptu chovat jinak než ze stránky.
- Styl tlačítka mimo panel plánovače je potřeba zkontrolovat na snímku.
