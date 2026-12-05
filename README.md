# Planinarska mapa Durmitora

Ovo je planinarska mapa masiva Durmitor (Crna Gora). Na senčenom reljefu iz digitalnog modela terena prikazani su staze, markirane rute, vrhovi, jezera i pristupni putevi iz OpenStreetMap-a.

## Interaktivna mapa (javno dostupna)

Web mapa je javno objavljena na GitHub Pages i može je otvoriti svako, bez prijave:

**https://bijesnivranac.github.io/durmitor-staze/**

(direktna adresa: https://bijesnivranac.github.io/durmitor-staze/web/)

Na mapi su slojevi koji se uključuju i isključuju, pretraga vrhova, jezera, domova i sela, spisak markiranih ruta sa dužinama i popup na svakom elementu. Radi i na telefonu.

## Sadržaj

| Putanja | Šta je |
|---|---|
| `durmitor_staze.qgz` | QGIS projekat (QGIS 3.44 LTR, EPSG:32634) sa svim slojevima, stilovima i natpisima |
| `durmitor_web_mapa.html` | Interaktivna web mapa (Leaflet) u jednom fajlu, koja se otvara dvoklikom |
| `web/index.html` | Isti fajl kao `durmitor_web_mapa.html` |
| `web/*.geojson`, `web/reljef.jpg` | Izvorni podaci web mape (pojednostavljeni GeoJSON i reljef renderovan u EPSG:3857) |
| `web/index_izvor_fetch.html` | Starija verzija web mape, koja podatke čita iz fajlova pored nje. Sa diska ne radi, nego samo preko web servera |
| `data/durmitor.osm` | Sirovi OSM izvod preko Overpass API-ja (upit u `data/q.txt`) |
| `data/osm_durmitor.gpkg` | OSM konvertovan u GeoPackage (`data/osmconf_durmitor.ini`) |
| `data/durmitor_karta.gpkg` | Tematski slojevi: staze, rute, putevi, vrhovi, poi, naselja, parking, jezera, rijeke, np_granica |
| `data/dem_N43_00_E0*_00.tif` | Copernicus DEM GLO-30, originalne pločice (Git LFS) |
| `data/dem_durmitor_utm.tif` | DEM isječen i reprojektovan u UTM 34N, 25 m |
| `data/hillshade.tif`, `data/slope.tif` | Višesmjerni senčeni reljef i nagib |
| `data/izohipse.gpkg` | Izohipse na 50 m |

Rasteri (`*.tif`) su u Git LFS-u, pa za kloniranje treba `git lfs install`.

## Obuhvat

Područje je 43.02–43.28° N, 18.85–19.30° E: Žabljak, Crno jezero, Bobotov kuk, Škrčka jezera, kanjon Sušice i Pivska planina.

## Kako je napravljeno

1. Kroz Overpass API su preuzeti staze (`highway=path/footway/track/bridleway`), planinarske rute (`route=hiking`), putevi, vrhovi, prevoji, izvori, domovi, skloništa, kampovi, vidikovci, parkinzi, naselja, vode i granica NP-a.
2. Dvije Copernicus GLO-30 pločice su spojene u VRT, isječene na obuhvat i reprojektovane u EPSG:32634 (25 m, kubna interpolacija).
3. Iz DEM-a su pomoću GDAL-a napravljeni višesmjerni senčeni reljef (z = 1.3), nagib i izohipse na 50 m.
4. Stilizovanje je urađeno u QGIS-u: hipsometrija sa senčenjem (multiply), izohipse podebljane i označene na 250 m, staze po težini (`sac_scale`), putevi po kategoriji i natpisi sa prioritetom po visini vrha.
5. Za web mapu je reljef renderovan u EPSG:3857, a vektori su izvezeni u GeoJSON i ugrađeni u jedan HTML. Natpisi se raspoređuju bez preklapanja, uz pretragu i spisak ruta.

## Izvori i licence

- Vektorski podaci: © OpenStreetMap saradnici, [ODbL](https://www.openstreetmap.org/copyright)
- Reljef: Copernicus DEM GLO-30, © DLR e.V. 2010–2014 i © Airbus Defence and Space GmbH 2014–2018, dostavljeno u okviru programa COPERNICUS Evropske unije i Evropske svemirske agencije

Stanje staza na terenu može se razlikovati od mape.
