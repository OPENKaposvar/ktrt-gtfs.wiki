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
SH4O1,1,17.790057529886,46.353943587193
SH4O1,2,17.789989380797,46.353940648298
SH4O1,3,17.789905681381,46.353942877994
SH4O1,4,17.789692188367,46.353973814479
SH4O1,5,17.789207500898,46.354037432299
SH4O1,6,17.788976290793,46.354061913937
SH4O1,7,17.788937915447,46.354070763955
SH4O1,8,17.788890411243,46.354088017176
SH4O1,9,17.788859989705,46.354104055234
SH4O1,10,17.788835145161,46.354124724384
```
