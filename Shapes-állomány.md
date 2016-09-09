# A Shapes állomány

A `shapes.txt` szöveges állomány az egyes állomány útvonalát leíró pontokat tartalmazza (_szélességi fok_, _hosszúsági fok_).

> Ez egy opcionális, de nagyon hasznos állomány

## Adatmezők

Az alábbi táblázat tartalmazza azokat a mezőket, amelyeket a _Feed_-ben megadunk:

| Mező neve           | Leírás                                                   |
|---------------------|----------------------------------------------------------|
| `shape_id`          | Az útvonalat leíró geometriai alakzat egyedi azonosítója |
| `shape_pt_sequence` | Az útvonal aktuális pontjának növekvő sorszáma           |
| `shape_pt_lon`      | Az útvonal aktuális pontjának hosszúsági foka            |
| `shape_pt_lan`      | Az útvonal aktuális pontjának szélességi foka            |

Példa egy `shapes.txt` állományra

```
shape_id,shape_pt_sequence,shape_pt_lon,shape_pt_lan
SH4O0001,1,17.790057529886,46.353943587193
SH4O0001,2,17.789989380797,46.353940648298
SH4O0001,3,17.789905681381,46.353942877994
SH4O0001,4,17.789692188367,46.353973814479
SH4O0001,5,17.789207500898,46.354037432299
SH4O0001,6,17.788976290793,46.354061913937
SH4O0001,7,17.788937915447,46.354070763955
SH4O0001,8,17.788890411243,46.354088017176
SH4O0001,9,17.788859989705,46.354104055234
SH4O0001,10,17.788835145161,46.354124724384
```

### Azonosító elnevezése

A `shape_id` egy egyedi azonosító, mellyel hivatkozhatunk egy adott útvonalra a _Feed_-en belül. Azon kívül, hogy egyedinek kell lennie, fontos, hogy könnyen beazonosítható legyen egy adott útvonal. Ezért a következő elnevezési szabályt hoztuk:

> `SH <jid> [O|V] <oid>`
>   1   2     3     4

1. Az `SH` előtaggal jelöljük, hogy egy `shape`-elem azonosítójáról van szó
2. A `jid` a járat azonostója, amelyhez tartozik a `shape`-elem. Egy járathoz több `shape` is rögzíthető!
3. Ha a harmadik elem `O`, a `shape` az _oda irány_ útvonalát írja le, ha `V` akkor a _vissza irányt_
4. A `oid` az eredeti adatbázisból, 4 helyi-értékig `0`-val feltöltve.

### Néhány példa az azonosítók elnevezésére

> SH12V0001

A **12**-es járat _vissza iránya_, az eredeti _KT Zrt_-s azonosítója: `0001`

> SH4YO0302

A **4Y** járat _oda iránya_, eredeti _KT Zrt_-s azonosítója: `0302`.