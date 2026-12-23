# Slovenia — OpenStreetMap places and cities

The named places and the cities of **Slovenia** (SI), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 144,800 places in 12 part(s) of this repository
- 11,075 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 10,059 transport stops and 676 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **4 cities**, **69 towns** and 11,002 smaller settlements, 11,075 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Celje | city | 46.2294 | 15.2617 |
| Kranj | city | 46.2433 | 14.3549 |
| Ljubljana | city | 46.0500 | 14.5069 |
| Maribor | city | 46.5576 | 15.6456 |
| Ajdovščina | town | 45.8886 | 13.9049 |
| Bled | town | 46.3684 | 14.1101 |
| Bovec | town | 46.3386 | 13.5524 |
| Brežice | town | 45.9039 | 15.5931 |
| Cerknica | town | 45.7937 | 14.3619 |
| Cerkno | town | 46.1280 | 13.9881 |
| Domžale | town | 46.1394 | 14.5945 |
| Dravograd | town | 46.5896 | 15.0236 |
| Gorenja vas | town | 46.1051 | 14.1448 |
| Gornja Radgona | town | 46.6770 | 15.9913 |
| Grosuplje | town | 45.9572 | 14.6555 |
| Hrastnik | town | 46.1456 | 15.0817 |
| Idrija | town | 46.0024 | 14.0273 |
| Ilirska Bistrica | town | 45.5637 | 14.2453 |
| Izola / Isola | town | 45.5399 | 13.6594 |
| Jesenice | town | 46.4324 | 14.0624 |
| Kamnik | town | 46.2257 | 14.6119 |
| Kobarid | town | 46.2456 | 13.5792 |
| Koper / Capodistria | town | 45.5480 | 13.7305 |
| Kostanjevica na Krki | town | 45.8457 | 15.4202 |
| Kočevje | town | 45.6430 | 14.8553 |
| Krško | town | 45.9576 | 15.4947 |
| Laško | town | 46.1538 | 15.2355 |
| Lenart | town | 46.5764 | 15.8310 |
| Lendava / Lendva | town | 46.5640 | 16.4526 |
| Litija | town | 46.0576 | 14.8314 |
| Ljutomer | town | 46.5187 | 16.1967 |
| Logatec | town | 45.9178 | 14.2234 |
| Medvode | town | 46.1402 | 14.4131 |
| Mengeš | town | 46.1638 | 14.5712 |
| Metlika | town | 45.6501 | 15.3174 |
| Mežica | town | 46.5195 | 14.8521 |
| Murska Sobota | town | 46.6625 | 16.1655 |
| Nova Gorica | town | 45.9582 | 13.6475 |
| Novo mesto | town | 45.8040 | 15.1697 |
| Ormož | town | 46.4072 | 16.1489 |
| Piran / Pirano | town | 45.5285 | 13.5685 |
| Postojna | town | 45.7753 | 14.2140 |
| Prevalje | town | 46.5461 | 14.9170 |
| Ptuj | town | 46.4198 | 15.8717 |
| Radeče | town | 46.0661 | 15.1819 |
| Radovljica | town | 46.3435 | 14.1720 |
| Ravne na Koroškem | town | 46.5446 | 14.9623 |
| Ribnica | town | 45.7400 | 14.7260 |
| Rogaška Slatina | town | 46.2330 | 15.6384 |
| Ruše | town | 46.5387 | 15.5139 |
| Sevnica | town | 46.0097 | 15.3037 |
| Sežana | town | 45.7092 | 13.8731 |
| Slovenj Gradec | town | 46.5091 | 15.0791 |
| Slovenska Bistrica | town | 46.3919 | 15.5728 |
| Slovenske Konjice | town | 46.3382 | 15.4230 |
| Tolmin | town | 46.1829 | 13.7333 |
| Trbovlje | town | 46.1559 | 15.0540 |
| Trebnje | town | 45.9079 | 15.0071 |
| Tržič | town | 46.3637 | 14.3095 |
| Velenje | town | 46.3593 | 15.1150 |
| Višnja Gora | town | 45.9554 | 14.7441 |
| Vrhnika | town | 45.9663 | 14.2981 |
| Zagorje ob Savi | town | 46.1342 | 14.9953 |
| Zreče | town | 46.3716 | 15.3900 |
| Čabar | town | 45.5962 | 14.6464 |
| Črnomelj | town | 45.5701 | 15.1923 |
| Šempeter pri Gorici | town | 45.9303 | 13.6399 |
| Šentjur | town | 46.2168 | 15.3938 |
| Škofja Loka | town | 46.1653 | 14.3067 |
| Šoštanj | town | 46.3774 | 15.0459 |
| Žalec | town | 46.2518 | 15.1632 |
| Železniki | town | 46.2258 | 14.1693 |
| Žiri | town | 46.0511 | 14.1106 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
