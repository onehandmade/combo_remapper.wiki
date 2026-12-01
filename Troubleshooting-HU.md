# Hibaelhárítás

Mindig hasznos: a program a hibákat és azt, hogy mi futott le, a szkript melletti `combo_remapper.log` fájlba írja. A tálcamenü -> **Továbbiak -> Naplófájl megnyitása** megmutatja. Ha valami elromlott, használd a **Továbbiak -> Diagnosztika másolása** pontot, és illeszd be az eredményt egy hibajelentésbe.

| Probléma | Mit próbálj |
| --- | --- |
| A program nem csinál semmit, vagy csak egy tálcaikont mutat | Győződj meg róla, hogy **AutoHotkey v2** (nem v1), és hogy a szkript egy normál mappában van, nem egy zip fájlban. Fogadd el a Windows kérdését (UAC), amikor rendszergazdai jogot kér. Ha nem tudod, indítsd `/noadmin` kapcsolóval, vagy állítsd a `RunAsAdmin=0` értéket a `remapper_global.ini` fájlban. Ha megjelenik egy *indítási probléma* ablak, másold a szövegét egy hibajelentésbe. Ellenőrizd, hogy a vírusirtód nem blokkolta-e. |
| A billentyűk nem csinálnak semmit a játékban | Ellenőrizd a **Célprogram** nevét a Feladatkezelőben, futtasd a programot rendszergazdaként, vagy próbálj ki másik bemeneti módot. |
| Egy billentyű egyáltalán nem csinál semmit | Lehet, hogy egy másik sor, a vészleállító billentyű vagy egy másik gyorsbillentyű már használja. A tálcamenü -> Továbbiak -> **Kombók ellenőrzése** megmondja. |
| A billentyűk az átalakító kikapcsolása után is blokkoltnak tűnnek | Frissíts a 9.8-as vagy újabb verzióra. A régebbi verziók kikapcsolt átalakítónál is elfogták a billentyűket. Ha még mindig előfordul, nézd meg, hogy az állapotdoboz a *REMAPPER: DISABLED* feliratot mutatja-e, majd másold ki a diagnosztikát. |
| Az időzített kérések vagy a rövid koppintások kimaradnak | Növeld az **Extra leütési időt** a Beállításokban. |
| Egy lenyomva tartott billentyű beragadt | Nyomd meg a vészleállító billentyűt. |
| Egy sima bal kattintás új lapon nyit meg hivatkozásokat (például Chrome-ban) | Valószínűleg beragadt egy Ctrl, Shift vagy a középső gomb. Nyomd meg a vészleállító billentyűt. A 9.6-os verzió óta a program magától is elengedi a beragadt módosítókat egy pillanat után. Ha mégis előfordul, másold ki a diagnosztikát, amíg történik. |
| A program nem indul el a Windowsszal | Lásd lent. |
| A varázsló nem jelenik meg | Nyisd meg a tálcamenüből. A **Ne kérdezd újra** gomb megnyomása után nem jelenik meg indításkor. |
| A program rossz nyelven van | Válaszd ki a nyelvet a Beállításokban vagy a tálcamenüben. |

## Automatikus indítás a Windowsszal

Pipáld be a Beállításokban az **Automatikus indítás a Windows indulásakor** jelölőnégyzetet. Azonnal érvényesül, és egy rövid üzenet megmondja, hogyan állította be.

A program először egy **ütemezett feladatot** próbál létrehozni (neve `ComboReMapper_AutoStart`). Ez kb. 5 másodperccel a bejelentkezésed után indul, rendszergazdai joggal és UAC-kérdés nélkül. Ha ez nem hozható létre, például mert a program nem rendszergazdaként fut, egy **indítási bejegyzésre** vált a rendszerleíró adatbázisban. Ilyenkor a Windows minden indításkor UAC-kérdést mutathat.

Ha nem indul el:

1. Pipáld be újra a négyzetet, és olvasd el az üzenetet.
2. Nyisd meg a naplót, és keresd az `Auto-start:` kezdetű sorokat. Újraindítás után a naplóban szerepelnie kell a `started by Windows auto-start` szövegnek.
3. Győződj meg róla, hogy a program rendszergazdaként futott, amikor bepipáltad.
4. Ha átmozgattad vagy átnevezted a szkriptet, vagy az AutoHotkey-t másik helyre telepítetted újra, kapcsold ki, majd be a jelölőnégyzetet. A feladat a régi elérési utakat tárolja.
5. A szkript olyan meghajtón legyen, amely bejelentkezéskor már elérhető, nem pendrive-on vagy hálózati meghajtón.
6. A Feladatütemezőben keresd a `ComboReMapper_AutoStart` feladatot. Jobb gombbal a *Futtatás* paranccsal kipróbálhatod.
7. Egy zárolt munkahelyi vagy iskolai gép nem biztos, hogy engedi a feladatokat vagy az indítási bejegyzéseket.

Ha még mindig nem működik, küldd el egy hibajelentésben az `Auto-start:` sorokat és a látott üzenetet.

## A program által használt fájlok

| Fájl vagy mappa | Cél |
| --- | --- |
| `Combo_ReMapper_9_8.ahk` | A program. |
| `profiles\` | Profilonként vagy lapként egy `.ini` fájl. |
| `lang\` | További nyelvek `.po` fájlként, és az exportált sablon. |
| `remapper_global.ini` | Az egész programra érvényes beállítások, például a nyelv, a megjelenés, a Futtatás rendszergazdaként és a naplózás. |
| `combo_remapper.log` | Hibák és hogy mi futott le. Körülbelül 250 KB után új fájlt kezd. |
