A `gulp combine` task lehetőséget ad arra, hogy több különálló szöveges állományt egybefűzzünk, mielőtt a `gulp package` taskkal elkészítenénk a tömörített Feedet. Ez jelentősen megkönnyíti a munkát nagyméretű állományok esetén - a `shapes.txt` jó példa erre: már egyetlen útvonal tartalmazhat 20-30 szegmenst, így 10-20 járat esetén már jelentős lesz az állományunk mérete. Ez a hatékonyság rovására megy, növelve a hiba lehetőségét.

## Könyvtárszerkezet

    .
    +-- feed
    |   +-- partial
    |   |   +-- headers
    |   |   |   +-- shapes.txt
    |   |   |
    |   |   +-- shapes_001.txt
    |   |   +-- shapes_002.txt

_Az egyszerűség kedvéért a nem-releváns elemeket nem jelenítjük meg_

## Fejlécek

A `headers` mappában elhelyezett szöveges állományok csak fejléceket tartalmaznak - ezek határozzák meg, hogy az állományok milyen attribútumokat tartalmaznak.

## Részleges állományok

A részleges állományoknál az az általános szabály, hogy az eredeti fájlnévhez hozzáfűzünk egy tetszőleges sorszámot, kiegészítést, `'_'` (_alsóvonás_) karaktert közbeékelve. A `gulp combine` task ezeket az állományokat egybefűzi, majd a `feed` mappában elhelyezi a végeredményt. Fontos megjegyezni: a feldolgozás sorrendje (természetesen a fejléc kivételével, az minden esetben első helyen szerepel) nem garantált.

Az alsóvonás (`'_'`) mögötti rész nem feltétlenül sorszámot kell, hogy tartalmazzon, szabadon megadhatunk bármilyen kulcsszót. Célszerű például szeparálni a `shapes.txt` részleges állományait járatonként szeparálni, úgy mint: `shapes_12A.txt`, `shapes_12Y.txt`, `shapes_81.txt`, stb.

### Megjegyzések

A részleges állományokban lehetőségünk van megjegyzéseket írni, amelyek megkönnyítik a Feeddel való munkát, és az állományok értelmezését. A megjegyzéseket `//` és `/**/` formátumban adhatjuk meg. Előbbit főleg egysoros, utóbbit a terjedelmesebb megjegyzésekhez ajánljuk. Az alábbiakban következzen egy-egy példa mindkettőre:

```
// Ez egy egysoros megjegyzés
1,SWD,1SWDV00037,"Raktár u. - Helyi autóbusz-állomás",1,SH1V00037,1,0
1,SWE,1SWEO00001,"Helyi autóbusz-állomás - Raktár u.",0,SH1O00001,1,0

/*
 * Többsoros megjegyzést is írhatunk a részleges állományokban.
 * Ez a megjegyzés második sora.
 */

15,FWE,4FWEO00259,"Helyi autóbusz-állomás - Koppány vezér u.",0,SH4O00259,1,0
15,FWE,4FWEV00041,"Koppány vezér u. - Helyi autóbusz-állomás",1,SH4V00041,1,0
15,FWE,4FWEV00090,"Koppány vezér u. - Helyi autóbusz-állomás",1,SH4V00090,1,0
```

Mint a fenti példából látszik, a részleges állományoknál az üres sorok használata is megengedett. A megjegyzések és az üres sorok alkalmazásával nagyban javíthatjuk a terjedelmes Feedek olvashatóságát - így könnyebb a munka velük. A kész állományokból a `combine` task eltávolítja ezeket a megjegyzéseket, és felesleges üres sorokat.