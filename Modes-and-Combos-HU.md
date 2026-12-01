# Módok és kombók

A főablak minden sora:

> **Kiváltó** → **Kombó**, egy **Móddal**

Megnyomod a **kiváltót** (billentyűt, egérgombot vagy kontrollergombot). A program elküldi a **kombót** a játéknak. A **mód** dönti el, hogyan viselkedik a kiváltó. A sorok csak akkor reagálnak, amikor a **Célprogram** van előtérben. Hagyd üresen a célprogramot (vagy írd be: `(any)`), hogy minden ablakban reagáljanak.

## A sor melletti gombok

- A **Vál.** gomb figyeli a következő leütésedet, és beírja a kiváltót.
- Az **Auto** gomb a lenyomott billentyűidet rögzíti a kombóba.
- A **Be** jelölőnégyzet egyetlen sort kapcsol be vagy ki.
- Kattints jobb gombbal egy sorra a próbaindításhoz, az ismétlési időköz beállításához, egérműveletek beszúrásához, a megjegyzés szerkesztéséhez, a sor megkettőzéséhez vagy törléséhez.

## Módok

A programban a módok nevei magyarul jelennek meg. Itt az angol nevek is szerepelnek, hogy könnyű legyen összevetni őket.

| Mód | Mit csinál |
| --- | --- |
| **Hold** (Tartás) | Elküldi a kombót, amíg nyomva tartod a kiváltót, és elengedi, amikor felengeded. |
| **Toggle** (Kapcsoló) | Egyszer megnyomod, hogy lenyomva tartsa a billentyűket, még egyszer, hogy elengedje. |
| **Press** (Lenyomás) | A kombó egy gyors leütése minden alkalommal. |
| **Turbo** (Turbó) | Gyorsan ismétli a kombót, amíg nyomva tartod a kiváltót. |
| **TapHold** (Kopp/Tart) | Egy gyors koppintás az első billentyűt küldi, a tartás a másodikat. |
| **DblTap** (Dupla) | Két gyors leütés (0,35 másodpercen belül) elküldi a kombót. |
| **TglTurbo** (Auto-turbó) | Egyszer megnyomod, és a kombó magától ismétlődik, még egyszer megnyomod, és leáll. |

## Melyik módot használjam?

- Hosszan előre sétálni: **Toggle** az `w` billentyűvel.
- Kattintani vagy nyomkodni anélkül, hogy bármit nyomva tartanál: **TglTurbo**.
- Olyan kombináció, amelyet különben nyomva tartanál (Shift + Szóköz): **Press** egy `down:`/`up:` kombóval.
- Valami, aminek csak addig kell történnie, amíg az ujjad a billentyűn van: **Hold** vagy **Turbo**.
- Két művelet egy billentyűn: **TapHold** (koppintás vagy tartás) vagy **DblTap** (dupla koppintás).

## Kombószavak

A szavakat vesszővel válaszd el.

| Szó | Jelentés |
| --- | --- |
| `w`, `shift`, `space`, `f5` | Billentyűk név szerint |
| `d150` vagy `150` | Várj 150 ezredmásodpercet (egyetlen számjegy valódi billentyű) |
| `mlc` `mrc` `mmc` | Bal, jobb és középső kattintás |
| `mdc` | Dupla kattintás |
| `mdown` `mup` | A bal gomb lenyomva tartása és felengedése |
| `mwd5` `mwu5` | Görgetés le vagy fel 5 fokot |
| `m10,-5` | Az egér mozgatása 10-zel jobbra és 5-tel felfelé (relatív) |
| `mx400,300` | Az egér mozgatása a 400,300 képernyőpozícióra |
| `mm200,0,500` | Sima mozgás: 200 képpont jobbra 500 ezredmásodperc alatt |
| `mshake12,600` | Kamerarázkódás legfeljebb 12 képponttal 600 ezredmásodpercig |
| `mwave0,30,600,15` | Fel-le hullámzás 30 képponttal 15 ezredmásodpercenként 600 ezredmásodpercig |
| `mh300,0` | Egyenletes mozgás másodpercenként 300 képponttal, amíg egy Hold sor nyomva van vagy egy Toggle sor be van kapcsolva |
| `down:q` `up:q` | Egy billentyű (vagy egérgomb, például `lbutton`) lenyomva tartása több lépésen át, majd elengedése |
| `burst:x,30,40` | Az `x` megnyomása 30-szor, 40 ezredmásodperces időközzel |
| `alt:x/c,30,40` | Az `x` és a `c` váltogatása 30-szor |
| `hold:x,800` | Az `x` tartása 800 ezredmásodpercig, majd elengedése |

A `burst`, az `alt` és a `hold` a Press, Turbo, TglTurbo és DblTap módban működik.

## Receptek

| Amit szeretnék | Kombó |
| --- | --- |
| Shift és Szóköz együtt | `down:lshift,d30,space,d40,up:lshift` |
| Egy billentyű tartása fél másodpercig | `down:e,d500,up:e` |
| Egy billentyű háromszori koppintása | `e,d60,e,d60,e` |
| Dupla kattintás | `mdc` |
| Jobb gomb tartása 1 másodpercig | `down:rbutton,d1000,up:rbutton` |
| Ctrl és görgetés (nagyítás) | `down:lctrl,mwd1,up:lctrl` |
| Másolás / beillesztés | `down:lctrl,c,up:lctrl` / `down:lctrl,v,up:lctrl` |
| Alt és Tab | `down:lalt,tab,d100,up:lalt` |
| Görgetés, majd kattintás | `mwd3,d50,mlc` |
| Előre séta, majd fordulás | `down:w,d1000,down:a,d200,up:a,up:w` |
| Húzás az egérrel | `mx400,300,mdown,d50,mm200,0,500,mup` |
| Billentyű tartása és az egér rázása | `down:lctrl,mwave0,30,600,15` |
| Billentyű tartása és a görgő használata | `down:q,mwd2,d40,mwu2,d40` |
| Automatikus kattintás | mód **TglTurbo**, kombó `mlc`, időköz 20 |
| Egy billentyű automatikus nyomkodása | mód **TglTurbo**, kombó `e`, időköz 20 |
| Végtelen séta | mód **Toggle**, kombó `w` |

## Sormegjegyzések és a puskalap

Kattints jobb gombbal egy sorra, és válaszd a **Sormegjegyzés szerkesztése...** pontot, hogy közérthető nevet adj neki, például „Előre séta". A megjegyzések megjelennek a puskalapon, az egygombos vezérlésben és az állapotdobozban, amikor a sor lefut. A profil mentéséhez nyomd meg az **Alkalmaz** gombot.

## Profilok és lapok

A profil egy sorkészlet, `.ini` fájlként mentve a `profiles` mappában. A **Beállítások -> Lapok...** ablakban több profilt sorba állíthatsz lapokként, és egy **Következő lap billentyűvel** (és egy tetszőleges **Előző lap billentyűvel**) válthatsz közöttük. A lenyomva tartott billentyűket minden váltásnál elengedi.

Az **Automatikus profilváltás játék szerint** magától profilt vált, amikor olyan játékra váltasz, amelynek a profiljában az a célprogram szerepel. A **Profil exportálása** a vágólapra másolja a profilt, az **Importálás** pedig visszahozza, így a profilokat könnyű megosztani.

## Ellenőrizd a munkádat

A tálcamenü -> **Továbbiak -> Kombók ellenőrzése** elgépeléseket és hibákat keres a soraidban.
