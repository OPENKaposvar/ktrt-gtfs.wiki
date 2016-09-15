Az `agency.txt` állomány a tömegközlekedést bonyolító társasággal kapcsolatos információkat hordozza. Egy állomány több társaság adatait is tartalmazhatja, jellemzően erre akkor kerül sor, ha a _Feed_ több üzemeltető járatait tartalmazza.

Esetünkben a fájl csupán egyetlen sort tartalmaz (a fejléccel együtt kettőt) - a [Kaposvári Tömegközlekedési Zrt.](http://kaposbusz.hu/) adatait.

> Ennek az állománynak kötelezően szerepelnie kell a _Feed_-ben

## Adatmezők

| Mező neve         | Leírás                                                                               |
|-------------------|--------------------------------------------------------------------------------------|
| `agency_id`       | A társaság egyedi azonosítója. Egy bejegyzés esetén nem kötelező, de mi definiáljuk. |
| `agency_name`     | A társaság megnevezése.                                                              |
| `agency_url`      | A társaság honlapjához tartozó `URL`.                                                |
| `agency_timezone` | Időzóna, melyben a társaság működik - értelemszerűen fixen Közép-Európa.             |
| `agency_phone`    | A társaság nyilvános telefonszáma (információ).                                      |
| `agency_lang`     | Az a nyelv, amelyen a társaság elsősorban kommunikál - értelemszerűen magyar.        |

Az `agency.txt` valahogy így fest mostanság:

````
agency_id, agency_name,agency_url,agency_timezone,agency_phone,agency_lang
KTZrt,Kaposvári Tömegközlekedési Zrt.,http://kaposbusz.hu,Europe/Budapest,+36(82)411 750,hu
````