A `trips.txt` állományban járatokat sorolunk fel. Minden bejegyzés tartalmazza egy adott járat útvonalát, megnevezését, az útirányt (oda, vagy vissza), útvonalát (lásd [Shapes állományok](/OPENKaposvar/ktrt-gtfs/wiki/Shapes-állomány)) és egyéb jellemzőket.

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

Példa egy `trips.txt` állományra

```
route_id,service_id,trip_id,trip_headsign,direction_id,shape_id,wheelchair_accessible,bikes_allowed
1,FWD,1FWDO00001,"Helyi autóbusz-állomás - Raktár u.",0,SH1O00001,1,0
1,FWD,1FWDV00037,"Raktár u. - Helyi autóbusz-állomás",1,SH1V00037,1,0
1,FWE,1FWEO00001,"Helyi autóbusz-állomás - Raktár u.",0,SH1O00001,1,0
1,FWE,1FWEV00037,"Raktár u. - Helyi autóbusz-állomás",1,SH1V00037,1,0
1,SWD,1SWDO00001,"Helyi autóbusz-állomás - Raktár u.",0,SH1O00001,1,0
1,SWD,1SWDV00037,"Raktár u. - Helyi autóbusz-állomás",1,SH1V00037,1,0
1,SWE,1SWEO00001,"Helyi autóbusz-állomás - Raktár u.",0,SH1O00001,1,0
1,SWE,1SWEV00037,"Raktár u. - Helyi autóbusz-állomás",1,SH1V00037,1,0
```

A fenti példa az 1-es járat útvonalait határozza meg. Maga az útvonal a `routes.txt`-ben található, a `route_id` mezővel hivatkozunk rá. 
A `trip_id` mezővel egy egyedi azonosítót adunk a járat útvonalának. Ennek képzéséről bővebben lásd lentebb.

A következő mező a menetrendet a járat menetrendjét határozza meg:

* `FWD` - **őszi/téli menetrend** hétköznapok
* `FWE` - **őszi/téli menetrend** hétvége
* `SWD` - **tavaszi/nyári menetrend** hétköznapok
* `SWE` - **tavaszi/nyári menetrend** hétvége

A `trip_headsign` segíti az utazót a járat útvonalának azonosításában. Rendszerint az induló és a végállomást tüntetjük fel itt.
A `direction_id` dönti el a járat útvonalának irányát. 0 esetén oda irányról beszélünk, 1 esetén pedig vissza irányról.
A `shape_id` a `shapes.txt`-ben definiált geometriai útvonal-elemekre hivatkozik, ez a térképes megjelenítéshez szükséges.
A `weelchair_accessible` mezővel megmondjuk, hogy az adott járat útvonala igénybe vehető-e kerekesszékkel. Kaposváron az összes helyijáratos busz alacsonypadlós és a megállók is megfelelő kialakításúak, ezért mindenhova `1`-et írunk.
A `bikes_allowed` mezővel azt jelöljük, hogy kerékpár felvihető-e a buszra az adott járat útvonalán. Legjobb tudomásunk szerint erre nincs mód, ezért mindenhova `0`-t írunk (TODO: utána nézni 😄)

## Azonosító elnevezése

Az azonosító egyértelműen azonosítja egy járat útvonalát. Igyekeztünk minden releváns információt elhelyezni az egyedi azonosítóban, mely a következőképpen épül fel:

> JJJMMMISSSSS

### Magyarázat

* Az első, `J` tag - mely 1-3 karakter hosszúságú lehet - a járatot azonosítja (pl. `1`, vagy `18Y`)
* Az `M`, 3 karakteres tag a menetrend kódja (pl. `SWE`)
* Az `I` karakter a járat irányát jelöli (`O` - oda, `V` - vissza irány)
* Az `S` 5-karakteres tag az adott útvonal `shape_id` azonosítója
