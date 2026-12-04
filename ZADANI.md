# Zadání nové fičury

Zadání je převzaté z rozhovoru na claude.ai (4. 12. 2026). Pod ním jsou rozhodnutí a zjištění z implementace.

## Zadání: GarSync – podpora GPX tras importovaných do Moje Mapy

### Kontext

Používám Chrome doplněk **GarSync** (https://github.com/jhnngrg/garsync). Posílá trasu z Mapy.com do Garmin Connect a odtud do hodinek. Trasy naplánované v plánovači (nové, uložené i sdílené) mu fungují. **GPX trasy importované do Moje Mapy** ale podle README výslovně nepodporuje. A právě ty potřebuju.

Typický případ: z několika uložených etap (např. Stezka Českem sever 3 a 4) si udělám vlastní úsek (Luž → Oldřichovské sedlo, 57,4 km). Nahraju ho zpět do Moje Mapy přes **Importovat GPX** a pak ho chci jedním klikem poslat do hodinek.

### Cíl

Upravit GarSync tak, aby uměl poslat do Garmin Connect i položku z Moje Mapy, která vznikla importem GPX. Výsledek se má chovat stejně jako u naplánované trasy: uloží se jako soukromá trasa (course) a odešle se do vybraných zařízení.

### Co víme

#### Z README GarSync
- Trasu z Mapy.com čtou content skripty `extension/content/mapy.js` a `extension/content/mapy-bridge.js`. Parsování je v `extension/lib/mapy-route.js`.
- GPX se stahuje stejným exportem, jaký používá tlačítko Export na Mapy.com. Když stav stránky není dostupný, použijí se body z URL.
- Typ trasy na Mapy.com (pěšky, kolo…) předvybírá sport v Garminu.
- Nahrávání do Garminu (`lib/garmin-api.js`, `background.js`): import GPX → uložení course → odeslání do zařízení. **Tuhle část by nemělo být potřeba měnit.**
- Testy jsou v `extension/test/`, build ve `store/build.sh`.

#### Ze zkušenosti s Mapy.com (ověřeno v prohlížeči)
- Detail uložené položky v Moje Mapy má v URL parametr `dim=…`, např. `https://mapy.com/cs/turisticka?dim=…&x=…&y=…&z=…`. Složka má `mid=…`.
- Export u uložené položky: **⋮ (vpravo nahoře v detailu) → Exportovat** → potvrzovací dialog „Exportovat <název> jako soubor GPX?“ → **Exportovat**.
- Export **funguje i u importované GPX trasy**. Vytvoří stažení souboru `export.gpx`, tedy `<a download>` s blob nebo data URL. Obsah je GPX 1.1 s `<trk><trkseg><trkpt lat lon><ele>`.
- Při otevírání detailu volá stránka `POST https://mapy.com/api/mapybox-ng/`. Odtud jsou nejspíš data položky. Neověřoval jsem, co přesně vrací.
- Importovaná trasa se v seznamu zobrazuje jako „Cesta X km“. Typ aktivity (pěšky/kolo) u ní **pravděpodobně chybí**.

### Postup

1. **Nejdřív projdi kód** (`mapy.js`, `mapy-bridge.js`, `mapy-route.js`) a zjisti:
   - jak doplněk pozná, že stránka zobrazuje trasu, a proč importovanou trasu nepozná (detekce podle URL, stavu stránky, typu položky?),
   - jak přesně volá export GPX.
2. **Rozšiř detekci** o importované GPX položky v Moje Mapy (detail s `dim=`).
3. **Získej GPX stejnou cestou jako u ostatních tras**, tedy přes export Mapy.com. Pokud export importované položky jde jinou cestou, obal ho tak, aby se nic nestahovalo do složky Stažené (zachytit blob nebo data URL v kontextu stránky).
4. **Sport:** když položka nemá typ aktivity, ať popup nabídne výběr sportu s výchozí hodnotou **turistika (hiking)**. Nehádej.
5. **Název trasy** v Garminu převezmi z `<trk><name>` v GPX, případně z názvu položky v Moje Mapy.
6. Přidej **testy** do `extension/test/` pro detekci importované položky a pro výchozí sport.
7. Aktualizuj README: v sekci o nepodporovaných trasách odeber importované GPX a doplň popis chování.

### Pravidla pro kód

- **Každá funkce musí mít popis v hlavičce** (JSDoc komentář).
- **Respektuj existující formátování** souborů (odsazení, uvozovky, středníky…).
- **Nepřepisuj existující kód**, pokud to není pro tuhle změnu nutné. Žádné refaktoringy navíc.
- Logování přes template literals (`` `…${x}…` ``), v duchu f-stringů.
- Žádná nová data se neposílají nikam jinam než do Garmin Connect. Zásady soukromí doplňku musí zůstat pravdivé.

### Akceptační kritéria

- [ ] Na detailu importované GPX trasy v Moje Mapy jde v popupu GarSync trasu poslat do Garminu.
- [ ] V Garmin Connect vznikne soukromá trasa se správným názvem a geometrií (délka sedí s Mapy.com, ± zaokrouhlení).
- [ ] Trasa se zařadí k odeslání do vybraných hodinek.
- [ ] Do složky Stažené se nic neuloží.
- [ ] Naplánované, uložené i sdílené trasy fungují beze změny (regrese).
- [ ] Testy prochází, `store/build.sh` vytvoří balíček.

### Výstup

- Upravený fork, který si nahraju v Chrome jako rozbalený doplněk (`chrome://extensions` → Režim pro vývojáře → Načíst rozbalené).
- Krátké shrnutí změn a volitelně návrh PR pro autora GarSync.
