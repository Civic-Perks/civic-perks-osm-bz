# Belize — OpenStreetMap places and cities

The named places and the cities of **Belize** (BZ), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 7,644 places in 1 part(s) of this repository
- 833 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **4 cities**, **16 towns** and 813 smaller settlements, 833 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Belize City | city | 17.5003 | -88.1989 |
| Belmopan | city | 17.2502 | -88.7700 |
| Chetumal | city | 18.5024 | -88.2958 |
| San Ignacio & Santa Elena | city | 17.1583 | -89.0682 |
| Bella Vista | town | 16.5095 | -88.5317 |
| Benque Viejo del Carmen | town | 17.0704 | -89.1369 |
| Corozal | town | 18.3943 | -88.3887 |
| Dangriga | town | 16.9667 | -88.2247 |
| Independence | town | 16.5346 | -88.4158 |
| Indian Creek | town | 17.7522 | -88.7192 |
| Ladyville | town | 17.5532 | -88.2887 |
| Little Belize | town | 18.2011 | -88.3593 |
| Neuland | town | 18.0508 | -88.2418 |
| Orange Walk | town | 18.0804 | -88.5614 |
| Punta Gorda | town | 16.0991 | -88.8079 |
| San Ignacio | town | 17.1528 | -89.0762 |
| San Pedro | town | 17.9204 | -87.9622 |
| Santa Elena | town | 17.1651 | -89.0575 |
| Shipyard | town | 17.9216 | -88.6636 |
| Spanish Lookout | town | 17.2439 | -89.0044 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
