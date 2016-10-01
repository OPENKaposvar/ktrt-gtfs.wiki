A `trips.txt` állományban járatokat sorolunk fel. Rögzítjük, melyik menetrendben szerepel (*őszi/téli* vagy *tavaszi/nyári*), a járat megnevezését (általában a két végállomás nevét tüntetjük fel), irányát, stb.

> Ez az állomány kötelező eleme a Feednek.

## Adatmezők

Az alábbi táblázat tartalmazza azokat a mezőket, amelyeket a Feed-ben megadunk:

| Mező neve               | Leírás                                                   |
|-------------------------|----------------------------------------------------------|
| `route_id`              | Útvonal egyedi azonosítója                               |
| `service_id`            | A menetrend egyedi azonosítója                           |
| `trip_id`               | A járat egyedi azonosítója                               |
| `trip_headsign`         | A járat megnevezése                                      |
| `direction_id`          | Útirány-azonosító. 0 - oda irány, 1 - vissza irány       |
| `shape_id`              | A járat útvonalát leíró alakzat egyedi azonosítója       |
| `wheelchair_accessible` | Kerekesszékkel igénybe vehető a járat? 0 - nem, 1 - igen |
| `bikes_allowed`         | Kerékpár szállítható a járaton? 0 - nem, 1 - igen        |