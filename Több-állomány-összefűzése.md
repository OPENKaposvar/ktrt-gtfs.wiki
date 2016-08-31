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

### Fejlécek

A `headers` mappában elhelyezett szöveges állományok csak fejléceket tartalmaznak - ezek határozzák meg, hogy az állományok milyen attribútumokat tartalmaznak.

### Részleges állományok

A részleges állományoknál az az általános szabály, hogy az eredeti fájlnévhez hozzáfűzünk egy tetszőleges sorszámot, kiegészítést, `'_'` (_alsóvonás_) karaktert közbeékelve. A `gulp combine` task ezeket az állományokat egybefűzi, majd a `feed` mappában elhelyezi a végeredményt. Fontos megjegyezni: a feldolgozás sorrendje (természetesen a fejléc kivételével, az minden esetben első helyen szerepel) nem garantált.

Az alsóvonás (`'_'`) mögötti rész nem feltétlenül sorszámot kell, hogy tartalmazzon, szabadon megadhatunk bármilyen kulcsszót. Célszerű például szeparálni a `shapes.txt` részleges állományait járatonként szeparálni, úgy mint: `shapes_12A.txt`, `shapes_12Y.txt`, `shapes_81.txt`, stb.