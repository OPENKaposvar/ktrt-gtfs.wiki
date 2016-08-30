## Projekt klónozása
Ahhoz, hogy a _Feed_ összetevőivel munkát végezhessünk (módosítsuk, bővítsük, új _Feedet_ hozzunk létre), klónoznunk kell a `ktrt-gtfs` repositoryt számítógépünkön:

    git clone https://github.com/openkaposvar/ktrt-gtfs

Ha a fejlesztői változattal dolgoznánk, jelöljük meg a `devel` branchet:

    git clone https://github.com/openkaposvar/ktrt-gtfs --branch devel

## A projekt szerekezete

A munkafolyamatok automatizálásához a [Gulp](http://gulpjs.com/) build-rendszert használjuk. A különféle folyamatokat a projekt gyökerében található `gulpfile.js` tartalmazza.