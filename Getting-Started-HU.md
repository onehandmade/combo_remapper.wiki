# Első lépések

Ez az oldal a semmiből elvezet egy működő profilig egy játékban.

## Mire van szükséged

- Windows 10 vagy 11.
- [AutoHotkey v2](https://www.autohotkey.com/). **v2** kell, a v1 nem jó.
- A Combo ReMapper szkript (`Combo_ReMapper_9_8.ahk` vagy újabb).

## Telepítés

1. Telepítsd az AutoHotkey v2-t.
2. Tedd a szkriptet **egy saját mappába** (ne zip fájlba), és kattints rá duplán.
3. Fogadd el a Windows kérdését (UAC), amikor rendszergazdai jogot kér. Ez az alapértelmezés, és szükséged van rá, ha a játék rendszergazdaként fut.
4. Megjelenik egy tálcaikon az óra közelében.

A program a profiljait a szkript melletti `profiles` mappában tartja. Ha a szkript mappájába nem lehet írni (például Program Files), a `%AppData%\ComboReMapper` mappát használja.

## Az első profilod a varázslóval

Az első indításkor egy üdvözlőablak felajánlja a **beállítási varázslót**. Megnyithatod a tálcaikon -> **Beállítási varázsló...** menüből is.

1. **Válaszd ki a kezedet.** A varázsló olyan billentyűket választ, amelyeket az a kéz könnyen elér. Bal kéz esetén ez az F, G, X, T, B és a számbillentyűk. Jobb kéz esetén a J, K, L, U, I, O, H, N, M és a numerikus billentyűzet.
2. **Nevezd el a profilt**, és válaszd ki a játékot a megnyitott programok listájából. Ez a **Célprogram**. A profil csak akkor reagál, amikor az a program van előtérben.
3. **Sorold fel a billentyűket, amelyeket a játék már használ.** A varázsló ezeket soha nem veszi el.
4. **Jelöld be, mit szeretnél, hogy egy billentyű csináljon:** előre séta, automatikus kattintás, egy billentyű automatikus nyomkodása, Shift tartása, Ctrl tartása vagy Shift + Szóköz együtt.
5. Nyomd meg a **Profil létrehozása** gombot, olvasd el az összefoglalót, és erősítsd meg.

A **Mit csinál mindez?** gomb elmagyaráz minden kérdést, és minden mezőhöz tartozik egy súgóbuborék.

## Játék

1. Indítsd el a játékot.
2. Nyomd meg az **F1** billentyűt, hogy lásd a billentyűidet a puskalapon. Nyomd meg újra, hogy lásd a pontos kombókat, harmadszor pedig bezárja.
3. Nyomd meg a beállított billentyűket.
4. Ha bármi elromlik, nyomd meg a **vészleállító billentyűt**: **F2** a balkezes, **F8** a jobbkezes beállításnál. Ez kikapcsolja az egész átalakítót, és elenged minden lenyomva tartott billentyűt. Még egyszer megnyomva visszakapcsolja.

Amíg az átalakító ki van kapcsolva, egyetlen billentyűdet sem fogja el. Pontosan úgy működnek, mint egy hagyományos billentyűzeten.

## Kész profil használata

Másold egy profil `.ini` fájlját a szkript melletti `profiles` mappába. Utána válaszd ki a főablakban, vagy a tálcaikon -> **Profilváltás** menüben. Az **Importálás** gombbal a vágólapra másolt profilt is beillesztheted.

## Ha a játék nem veszi figyelembe a billentyűket

1. Ellenőrizd a **Célprogram** nevét. Nyisd meg a Feladatkezelőt, és hasonlítsd össze a játék valódi programnevével.
2. Próbálj ki másik **bemeneti módot** (Játék, Klasszikus vagy Hibrid) a Beállításokban vagy a tálcamenüben.
3. Futtasd a programot rendszergazdaként, ha a játék is úgy fut.
4. Növeld az **Extra leütési időt** a Beállításokban, ha a rövid koppintások kimaradnak.

További segítség a [[Hibaelhárítás|Troubleshooting HU]] oldalon van.

## Következő lépések

- [[Módok és kombók|Modes and Combos HU]], hogy saját sorokat készíthess.
- [[Kisegítő eszközök|Accessibility Tools HU]] a remegésszűrőhöz, a billentyűzetes egérhez és az egygombos vezérléshez.
