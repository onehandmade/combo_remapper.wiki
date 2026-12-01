# Kisegítő eszközök

Nyisd meg a **Beállítások -> Kisegítő eszközök...** ablakot (vagy a tálcamenüt). Ezek a beállítások az egész programra érvényesek, nem profilonként.

## Szerkesztés játék közben

Nyomd meg az **ablakbillentyűt** (alapból `F12`), hogy a Combo ReMapper ablaka a játék elé kerüljön. Nyomd meg újra, hogy elrejtse, és visszatérj. A tálcaikonra duplán kattintva ugyanez történik.

- Amíg az ablak elöl van, a sorbillentyűk ki vannak kapcsolva, így nyugodtan gépelhetsz a mezőkbe anélkül, hogy bármi elsülne. Amikor visszatérsz a játékhoz, újra bekapcsolnak.
- A játéknak **ablakos vagy szegély nélküli** módban kell futnia. Egy kizárólagos teljes képernyős játék bármelyik ablakot elrejtheti.
- A játékról való elváltás a lenyomva tartott billentyűket és kapcsolókat is elengedi, így szerkesztés közben semmi nem ragad be. Ehhez Célprogram kell.
- Az ablak bezárása az X-szel kilép a programból. Az elrejtéshez használd az ablakbillentyűt.

## Remegésszűrő

Segít, ha remeg a kezed, vagy véletlenül nyomsz meg billentyűket.

- **Az ismételt leütés figyelmen kívül hagyása ennyi időn belül (ms).** Miután egy leütést elfogadott, ugyanannak a kiváltónak egy újabb leütését ezen az időn belül figyelmen kívül hagyja. Próbálj 150-től 400-ig. A 0 kikapcsolja.
- **A billentyűt ennyi ideig kell nyomva tartani (ms).** Egy leütés csak akkor számít, ha ennyi ideig lenyomva tartod. A 0 kikapcsolja.

A **DblTap** sorokra nem vonatkozik, mert ezekhez két gyors leütés kell.

## Billentyűzetes egér

A billentyűzettel mozgatja a kurzort és kattint, arra az esetre, ha az egér használata nehéz. Kapcsold be és ki a saját billentyűjével (alapból `F11`) vagy a tálcamenüben: **Továbbiak -> Billentyűzetes egér be / ki**.

| Művelet | Alapértelmezett billentyű |
| --- | --- |
| Mozgás fel / balra / le / jobbra | `E` / `S` / `D` / `F` |
| Bal / jobb / középső kattintás | `Q` / `W` / `R` |
| Görgetés fel / le | `T` / `G` |

- Egy kattintásbillentyű nyomva tartásával húzhatsz.
- A kurzor gyorsul, minél tovább tartasz nyomva egy mozgásbillentyűt. Ezt kikapcsolhatod. A **Sebesség** képpont/másodpercben értendő.
- A billentyűk csak akkor működnek, amikor a billentyűzetes egér **be van kapcsolva**. A vészleállító billentyű azonnal kikapcsolja.
- Bármelyik billentyűt megváltoztathatod a **Bind** (hozzárendelés) gombjával. Az üresen hagyott billentyűt nem használja.

## Egygombos vezérlés

Egy billentyű végigléptet a műveleteiden, így egyetlen kapcsoló vagy gomb is elég.

1. Nyomd meg a kapcsolóbillentyűt. Megjelenik a profil műveleteinek listája.
2. **Automatikus mód:** a kiemelés magától halad lefelé a listán. Nyomd meg a billentyűt, amikor a kívánt művelet ki van emelve.
   **Léptető mód:** koppints a billentyűre a következő műveletre lépéshez, és tartsd nyomva kb. 0,7 másodpercig a kiválasztáshoz.
3. A kiválasztott művelet úgy fut le, mintha a saját billentyűjét nyomtad volna meg.

A **Press**, **Toggle** és **TglTurbo** sorokkal működik a legjobban. A lista minden sor megjegyzését mutatja, utána a módját, ezért adj a soraidnak érthető megjegyzést. Magától bezárul, ha semmit nem választasz. A sebességet lépésenkénti ezredmásodpercben állíthatod. Tálcamenü pont: **Egygombos vezérlés menü**.

## Kontroller

A kontroller alapból **ki van kapcsolva**. A **Beállítások -> Kontroller...** ablakban kiválaszthatod a kontrollertípust (van egy PS4 kontroller beállítás és egy kezdő profil), és beállíthatod a karokat. A gombok, az irányok és a karok kombókat válthatnak ki, és egy kar mozgathatja az egeret.

## Nyelvek

Válaszd ki a nyelvet a Beállításokban vagy a tálcamenüben (Továbbiak -> Nyelv). Saját nyelvhez nyomd meg a **Sablon exportálása** gombot a Beállításokban. Ez létrehozza a `lang\template.po` fájlt. Fordítsd le, írd a fájl elejére egy megjegyzéssorba, hogy `# Language: A nyelv neve`, és add hozzá a **Nyelvfájl hozzáadása...** gombbal. Egyszerre több fájlt is hozzáadhatsz.
