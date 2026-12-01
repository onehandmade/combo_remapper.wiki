# Quick time eventek

A quick time eventek (időzített gombkérések) nehezek, ha gyors és pontos leütések kellenek. Ezek a segítők képernyőolvasás nélkül könnyítik meg őket.

**Használj egy billentyűt gombonként, és csak annak a gombnak a billentyűjét nyomd meg, amelyet a kérés mutat.** Egy rossz gomb egyes minijátékokat véget vethet.

## Kész sorok

| Kérés | Sormód | Kombó | Mi történik |
| --- | --- | --- | --- |
| Gombnyomkodás | **Press** | `burst:x,30,40` | Egy leütés 30-szor megnyomja az `x`-et, 40 ezredmásodperces időközzel (kb. 1,2 másodperc), aztán leáll |
| Bal-jobb nyomkodás | **Press** | `alt:x/c,30,40` | Egy leütés 30-szor váltogatja az `x`-et és a `c`-t |
| Gomb tartása | **Press** | `hold:x,1000` | Egy leütés 1 másodpercig tartja az `x`-et, aztán elengedi |
| Nyomkodás, ameddig kell | **TglTurbo** | `x` | Egyszer megnyomod az indításhoz, még egyszer a leállításhoz |
| Nyomkodás, amíg nyomva tartod a billentyűt | **Turbo** | `x` | Csak addig ismétel, amíg nyomva tartod a kiváltót |

## Hangolás

- `burst:x,30,40`: változtasd a `30`-at (hány leütés) és a `40`-et (hány ezredmásodperces időközzel).
- `hold:x,1000`: változtasd az `1000`-et (meddig tartsa, ezredmásodpercben).
- A **vészleállító billentyű** azonnal leállítja a sorozatot.

## Hagyd, hogy a varázsló elkészítse

A beállítási varázsló létre tudja hozni ezeket a sorokat. Jelöld be a nyomkodás, váltogatás és tartás lehetőségeket.

## Kész profil az RPCS3 emulátorhoz

A programhoz tartozik egy **QTE helper (RPCS3 face buttons)** nevű profil. A négy gombot az 1-től 4-ig terjedő billentyűkre teszi, és hozzáad egy váltogatós nyomkodást, egy egy másodperces tartást és két „nyomkodd tovább" billentyűt. Másold az `.ini` fájlját a `profiles` mappába.

Az RPCS3 emulátor PlayStation-stílusú V, X, B és C kiosztását használja. Ha a játékod más billentyűket használ, cseréld a betűket a sorokban.

## Tippek

- Próbáld ki a sorokat egyszer egy feszült pillanaton kívül, hogy tudd, meddig tart egy sorozat.
- Ha a kérések azért maradnak ki, mert a koppintások túl rövidek, növeld az **Extra leütési időt** a Beállításokban.
- A játékok különböznek. Próbáld ki a sajátodat, mielőtt egy sorra hagyatkozol.
