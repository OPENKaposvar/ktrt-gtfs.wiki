### Projekt klónozása
Ahhoz, hogy a _Feed_ összetevőivel munkát végezhessünk (módosítsuk, bővítsük, új _Feedet_ hozzunk létre), klónozzuk a `ktrt-gtfs` repositoryt:

    git clone https://github.com/openkaposvar/ktrt-gtfs

Ha a fejlesztői változattal dolgoznánk, jelöljük meg a `devel` branchet:

    git clone https://github.com/openkaposvar/ktrt-gtfs --branch devel

### A projekt felépítése

A _Feed_ összeállítása szigorúan véve a `feed` mappában lévő szöveges állományok ZIP-archívumba másolásából áll, melyet a `dist` mappába írunk ki. A szöveges állományokat a `validator` mappában lévő [Python scripttel](https://github.com/google/transitfeed/wiki/FeedValidator) ellenőriztethetjük le. Bizonyos állományokból [GeoJSON](http://geojson.org) is készíthető - ez szigorúan véve nem a projekt feladata, ám hasznos lehet térinformatikai munkákhoz, vagy szemléltetéshez.

Mivel egyes elemek igen terjedelmesek lehetnek (tipikusan ilyen a `shapes.txt`), ezért a szöveges állományokat több részre oszthatjuk, melyet aztán a _Feed_ előállításakor összefűzünk. Ezek az ún. _részleges állományokat_ a `partials` mappában helyezhetjük el.

### A Build rendszerről

A munkafolyamatok automatizálásához a [Gulp](http://gulpjs.com/) build-rendszert használjuk. A különféle feladatokat a projekt gyökerében található `gulpfile.js` tartalmazza. Ezek a következők:

| Feladat neve | Leírás                                                                           |
|--------------|----------------------------------------------------------------------------------|
| **clean**    | Törli a `dist` és a `geojson` mappák tartalmát                                   |
| **combine**  | A részleges fájlokat egybefűzi és a `feed` mappában kiírja                       |
| **validate** | Ellenőrzi, hogy a `feed` mappában lévő fájlokból érvényes _Feed_ készíthető-e?   |
| **package**  | Elkészíti a `feed` mappában lévő fájlokból a _Feed_-et                           |
| **geojson**  | A `feed/stops.txt` és a `feed/shapes.txt` állományokból GeoJSON állományt készít |



