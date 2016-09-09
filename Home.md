# A Kaposvári Tömegközlekedési Zrt. GTFS Feedjéről
_At this moment the Wiki is available only in Hungarian. Sorry for the inconvenience!_


[Kaposváron](http://www.kaposvar.hu/) a köztulajdonban lévő [Kaposvári Tömegközlekedési Zrt.](http://ktrt.hu/) lát el tömegközlekedési feladatokat. A hivatalos honlapon [online menetrend](http://kaposbusz.hu/index.php?pg=2&id=%20) és [útvonaltervező](http://kaposbusz.hu/online/online.php?pg=3&&lng=hu) is található, azonban az autóbuszvonalakat, járatokat a cég nem teszi közzé feldolgozható formátumban. Jelen projekttel az a célunk, hogy ezen változtassunk és a mindenkori járatinformációkat, útvonalakat más rendszerek számára feldolgozható formátumban mindenki számára elérhetővé tegyük.

## Mi az a GTFS?
A **GTFS** a _General Transit Feed Specification_ rövidítése. Lényegében egy ZIP-formátummal tömörített mappáról van szó, melyben több kötelező, illetve opcionális elemet tartalmazó szöveges állomány található.

### Kötelező elemek

| Állomány neve      | Leírás                                                       |
|--------------------|--------------------------------------------------------------|
| **agency.txt**     | A közlekedési vállalattal kapcsolatos információk            |
| **stops.txt**      | Megállók felsorolása                                         | 
| **routes.txt**     | Útvonalak felsorolása                                        |
| **trips.txt**      | Konkrét járatok felsorolása                                  |
| **stop_times.txt** | Járatonkénti, adott megállóhoz tartozó időpontok felsorolása |
| **calendar.txt**   | Menetrendek kezdő-, befejező dátumát tartalmazza, illetve meghatározza, a hét mely napjára érvényes az adott menetrend |

### Opcionális elemek

| Állomány neve           | Leírás                                                                           |
|-------------------------|----------------------------------------------------------------------------------|
| **calendar_dates.txt**  | Kivételeket (_értsd: ünnepnapok_) tartalmazó lista                               |
| **fare_attributes.txt** | Menetdíjjal kapcsolatos információk                                              |
| **fare_rules.txt**      | Menetdíj alkalmazásával kapcsolatos információk (zónák, stb.)                    |
| [shapes.txt](//github.com/OPENKaposvar/ktrt-gtfs/wiki/Shapes-állomány)| Útvonalak térképes ábrázolásával kapcsolatos információk |
| **frequencies.txt**     | Akkor használjuk, ha egy járat bizonyos időközönként jár, nem konkrét időpontban |
| **transfers.txt**       | Átszállásokkal kapcsolatos információk                                           |
| **feed_info.txt**       | A feeddel kapcsolatos egyéb információk                                          |

## Mire jó?

A fenti állományokban található információkat feldolgozva különféle rendszerek képesek menetrendet, útvonaltervet készíteni, de térinformatikai analízisekhez is felhasználhatjuk a GTFS feedeket.
Ebből is világosan látszik, hogy ezek az állományok gépeknek - pontosabban szoftvereknek - készülnek, nem nekünk embereknek.