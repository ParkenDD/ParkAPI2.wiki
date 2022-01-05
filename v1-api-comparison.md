
## Comparison of city metadata:


2022-01-05



### Cities that are in ParkAPI2 but not in ParkAPI1

 - `Buchholz`
 - `Dahlenburg`
 - `Datteln`
 - `Echem`
 - `Ellerau`
 - `Harsefeld`
 - `Kaltenkirchen`
 - `Norderstedt`
 - `Wiesbaden`

---

## `Aachen`

number of lots: 13 (pa1), 13 (pa2)

| path         | PA1                                    | PA2                   |
|:-------------|:---------------------------------------|:----------------------|
| `coords.lat` | `50.774842`                            | `50.776351`           |
| `coords.lng` | `6.083899`                             | `6.083862`            |
| `source`     | `https://www.apag.de/parken-in-aachen` | `None`                |
| `url`        | `http://www.aachen.de/`                | `https://www.apag.de` |



---

## `Aarhus`

number of lots: 8 (pa1), 9 (pa2)

| path             | PA1                                                                                               | PA2                                                                                                |
|:-----------------|:--------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------|
| `active_support` | `True`                                                                                            | `False`                                                                                            |
| `coords.lat`     | `56.153005`                                                                                       | `56.1496278`                                                                                       |
| `coords.lng`     | `10.203201`                                                                                       | `10.2134046`                                                                                       |
| `source`         | `http://www.odaa.dk/api/action/datastore_search?resource_id=2a82a145-0195-4081-a13c-b0e587e9b89c` | `https://www.odaa.dk/api/action/datastore_search?resource_id=2a82a145-0195-4081-a13c-b0e587e9b89c` |
| `url`            | `https://www.aarhus.dk`                                                                           | `https://www.odaa.dk/dataset/parkeringshuse-i-aarhus`                                              |



### lot_ids not in ParkAPI1:

`aarhusdokk1`

---

## `Basel`

number of lots: 16 (pa1), 16 (pa2)

| path              | PA1                                                | PA2                                                           |
|:------------------|:---------------------------------------------------|:--------------------------------------------------------------|
| `active_support`  | `True`                                             | `False`                                                       |
| `attribution.url` | `http://www.parkleitsystem-basel.ch/impressum.php` | `https://www.parkleitsystem-basel.ch/alte_site/impressum.php` |
| `coords.lat`      | `47.5595986`                                       | `47.5581077`                                                  |
| `coords.lng`      | `7.5885761`                                        | `7.5878261`                                                   |
| `source`          | `http://www.parkleitsystem-basel.ch/rss_feed.php`  | `https://www.parkleitsystem-basel.ch/alte_site/rss_feed.php`  |
| `url`             | `http://www.parkleitsystem-basel.ch/status.php`    | `https://www.parkleitsystem-basel.ch/`                        |



---

## `Bonn`

number of lots: 0 (pa1), 10 (pa2)

| path         | PA1                      | PA2                    |
|:-------------|:-------------------------|:-----------------------|
| `coords.lat` | `50.73438`               | `50.735851`            |
| `coords.lng` | `7.09548`                | `7.10066`              |
| `source`     | `http://www.bcp-bonn.de` | `None`                 |
| `url`        | `http://www.bcp-bonn.de` | `https://bcp-bonn.de/` |



### lot_ids not in ParkAPI1:

`bonnaltebahnhofgarage`, `bonnbeethovenparkhaus`, `bonncharlesdegaullestr`, `bonnfriedensplatzgarage`, `bonnmarktgarage`, `bonnmuensterplatzgarage`, `bonnoperngarage`, `bonnparkhaushauptbahnhof`, `bonnstadthausgarage`, `bonnunigarage`

---

## `Dortmund`

number of lots: 19 (pa1), 19 (pa2)

| path         | PA1                                                               | PA2                                                                |
|:-------------|:------------------------------------------------------------------|:-------------------------------------------------------------------|
| `coords.lat` | `51.51148`                                                        | `51.5142273`                                                       |
| `coords.lng` | `7.465229`                                                        | `7.4652789`                                                        |
| `source`     | `http://geoweb1.digistadtdo.de/OWSServiceProxy/client/parken.jsp` | `https://geoweb1.digistadtdo.de/OWSServiceProxy/client/parken.jsp` |



---

## `Dresden`

number of lots: 52 (pa1), 53 (pa2)

| path                      | PA1           | PA2                                                                |
|:--------------------------|:--------------|:-------------------------------------------------------------------|
| `active_support`          | `True`        | `False`                                                            |
| `attribution.contributor` | *not present* | `Landeshauptstadt Dresden / tiefbauamt-verkehrstechnik@dresden.de` |
| `attribution.license`     | *not present* | `None`                                                             |
| `attribution.url`         | *not present* | `None`                                                             |
| `coords.lat`              | `51.05089`    | `51.0493286`                                                       |
| `coords.lng`              | `13.73832`    | `13.7381437`                                                       |



### lot_ids not in ParkAPI1:

`dresdenterrassenuferbus`

---

## `Freiburg`

number of lots: 20 (pa1), 14 (pa2)

| path              | PA1                                                                                                                                                     | PA2                                                                                                                                                      |
|:------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------|
| `active_support`  | `True`                                                                                                                                                  | `False`                                                                                                                                                  |
| `attribution.url` | `http://www.freiburg.de/pb/,Lde/231355.html`                                                                                                            | `None`                                                                                                                                                   |
| `coords.lat`      | `47.9946843`                                                                                                                                            | `47.9960901`                                                                                                                                             |
| `coords.lng`      | `7.8474426`                                                                                                                                             | `7.8494005`                                                                                                                                              |
| `source`          | `http://stadtplan.freiburg.de/wfs/gdm_pls/gdm_plslive?request=getfeature&service=wfs&version=1.1.0&typename=pls&outputformat=geojson&srsname=epsg:4326` | `https://geoportal.freiburg.de/wfs/gdm_pls/gdm_plslive?request=getfeature&service=wfs&version=1.1.0&typename=pls&outputformat=geojson&srsname=epsg:4326` |
| `url`             | `http://www.freiburg.de/pb/,Lde/231355.html`                                                                                                            | `https://www.freiburg.de/pb/,Lde/231355.html`                                                                                                            |



### lot_ids not in ParkAPI1:

`db-100090`

### lot_ids not in ParkAPI2:

`freiburgggrafhalle`, `freiburgkollegiengebaeude`, `freiburgmesseparkplatz`, `freiburgpaedhochschule`, `freiburgwestarkaden`, `freiburgzentrumoberwiehre`, `freiburgzurunterfuehrung`

---

## `Hamburg`

number of lots: 126 (pa1), 39 (pa2)

| path             | PA1                                                               | PA2                              |
|:-----------------|:------------------------------------------------------------------|:---------------------------------|
| `active_support` | `True`                                                            | `False`                          |
| `coords.lat`     | `53.5558`                                                         | `53.5293836`                     |
| `coords.lng`     | `9.9957`                                                          | `9.9868308`                      |
| `url`            | `http://www.geoportal-hamburg.de/Geoportal/geo-online/index.html` | `https://www.hamburg.de/parken/` |



### lot_ids not in ParkAPI1:

`hamburg-10001`, `hamburg-10002`, `hamburg-10003`, `hamburg-10004`, `hamburg-10005`, `hamburg-10006`, `hamburg-10007`, `hamburg-10010`, `hamburg-10011`, `hamburg-10012`, `hamburg-10013`, `hamburg-10014`, `hamburg-10015`, `hamburg-10016`, `hamburg-10017`, `hamburg-10019`, `hamburg-10020`, `hamburg-10021`, `hamburg-10022`, `hamburg-10023`, `hamburg-10024`, `hamburg-10025`, `hamburg-10026`, `hamburg-10028`, `hamburg-10029`, `hamburg-10030`, `hamburg-10032`, `hamburg-10033`, `hamburg-10034`, `hamburg-10035`, `hamburg-10037`, `hamburg-10039`, `hamburg-10040`, `hamburg-10105`, `hamburg-10108`, `hamburg-10111`, `hamburg-10112`, `hamburg-10115`, `hamburg-10118`

### lot_ids not in ParkAPI2:

`10001`, `10002`, `10003`, `10004`, `10005`, `10006`, `10007`, `10010`, `10011`, `10012`, `10013`, `10014`, `10015`, `10016`, `10017`, `10018`, `10019`, `10020`, `10021`, `10022`, `10023`, `10024`, `10025`, `10026`, `10027`, `10028`, `10029`, `10030`, `10031`, `10032`, `10033`, `10034`, `10035`, `10037`, `10038`, `10039`, `10040`, `10045`, `10046`, `10047`, `10048`, `10050`, `10051`, `10052`, `10053`, `10054`, `10055`, `10056`, `10057`, `10058`, `10059`, `10060`, `10062`, `10063`, `10064`, `10065`, `10066`, `10067`, `10068`, `10069`, `10070`, `10071`, `10072`, `10073`, `10074`, `10075`, `10076`, `10077`, `10078`, `10079`, `10080`, `10081`, `10082`, `10083`, `10084`, `10085`, `10087`, `10088`, `10089`, `10090`, `10091`, `10092`, `10093`, `10094`, `10095`, `10096`, `10097`, `10098`, `10099`, `10100`, `10102`, `10103`, `10104`, `10105`, `10106`, `10107`, `10108`, `10109`, `10110`, `10111`, `10112`, `10113`, `10114`, `10115`, `10116`, `10117`, `10118`, `10119`, `1012`, `10120`, `10121`, `10122`, `10123`, `10124`, `10125`, `10126`, `1018`, `1024`, `1044`, `1077`, `1094`, `1096`, `1097`, `1106`, `1107`, `1110`

---

## `Hanau`

number of lots: 14 (pa1), 13 (pa2)

| path                      | PA1                                                              | PA2                                                       |
|:--------------------------|:-----------------------------------------------------------------|:----------------------------------------------------------|
| `attribution.contributor` | *not present*                                                    | `Stadt Hanau`                                             |
| `attribution.license`     | *not present*                                                    | `None`                                                    |
| `attribution.url`         | *not present*                                                    | `None`                                                    |
| `coords.lat`              | `50.133739`                                                      | `50.1335542`                                              |
| `coords.lng`              | `8.917053`                                                       | `8.9168179`                                               |
| `source`                  | `http://www.hanau-neu-erleben.de/reise/parken/072752/index.html` | `https://erleben.hanau.de/reise/parken/072752/index.html` |
| `url`                     | `https://www.hanau.de/`                                          | `https://erleben.hanau.de/reise/parken/index.html`        |



### lot_ids not in ParkAPI2:

`hanauparkhausklinikum`

---

## `Heidelberg`

number of lots: 19 (pa1), 19 (pa2)

| path                      | PA1                                                                                       | PA2                                                                                        |
|:--------------------------|:------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------|
| `active_support`          | `True`                                                                                    | `False`                                                                                    |
| `attribution.contributor` | *not present*                                                                             | `Stadt Heidelberg`                                                                         |
| `attribution.license`     | *not present*                                                                             | `None`                                                                                     |
| `attribution.url`         | *not present*                                                                             | `None`                                                                                     |
| `coords.lat`              | `49.41212`                                                                                | `49.4093582`                                                                               |
| `coords.lng`              | `8.71064`                                                                                 | `8.694724`                                                                                 |
| `source`                  | `http://parken.heidelberg.de/v1/parking-location?key=3wU8F-5QycD-ZbaW9-R6uvj-xm1MG-X07ne` | `https://parken.heidelberg.de/v1/parking-location?key=3wU8F-5QycD-ZbaW9-R6uvj-xm1MG-X07ne` |
| `url`                     | `https://www.heidelberg.de`                                                               | `https://parken.heidelberg.de`                                                             |



---

## `Heilbronn`

number of lots: 8 (pa1), 8 (pa2)

| path                      | PA1                                                                                      | PA2                                                                                 |
|:--------------------------|:-----------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------|
| `attribution.contributor` | *not present*                                                                            | `Stadt Heilbronn`                                                                   |
| `attribution.license`     | *not present*                                                                            | `None`                                                                              |
| `attribution.url`         | *not present*                                                                            | `None`                                                                              |
| `coords.lat`              | `49.142525`                                                                              | `49.142291`                                                                         |
| `coords.lng`              | `9.218716`                                                                               | `9.218655`                                                                          |
| `source`                  | `https://www.heilbronn.de/allgemeine-inhalte/ajax-parkhausbelegung.html?type=1496993343` | `https://www.heilbronn.de/allgemeine-inhalte/ajax-parkhausbelegung?type=1496993343` |
| `url`                     | `https://www.heilbronn.de/startseite.html`                                               | `https://www.heilbronn.de/umwelt-mobilitaet/mobilitaet/parken.html`                 |



---

## `Ingolstadt`

number of lots: 11 (pa1), 11 (pa2)

| path                      | PA1                                                | PA2                                                 |
|:--------------------------|:---------------------------------------------------|:----------------------------------------------------|
| `active_support`          | `True`                                             | `False`                                             |
| `attribution.contributor` | *not present*                                      | `Stadt Ingolstadt`                                  |
| `attribution.license`     | *not present*                                      | `None`                                              |
| `attribution.url`         | *not present*                                      | `https://www.ingolstadt.mobi/impressum.cfm`         |
| `coords.lat`              | `48.76508`                                         | `48.7630165`                                        |
| `coords.lng`              | `11.42372`                                         | `11.4250395`                                        |
| `source`                  | `http://www.ingolstadt.mobi/parkplatzauskunft.cfm` | `None`                                              |
| `url`                     | `http://www.ingolstadt.mobi/parkplatzauskunft.cfm` | `https://www.ingolstadt.mobi/parkplatzauskunft.cfm` |



---

## `Kaiserslautern`

number of lots: 11 (pa1), 12 (pa2)

| path                      | PA1                                                    | PA2                                                                                                  |
|:--------------------------|:-------------------------------------------------------|:-----------------------------------------------------------------------------------------------------|
| `active_support`          | `True`                                                 | `False`                                                                                              |
| `attribution.contributor` | *not present*                                          | `Stadt Kaiserslautern`                                                                               |
| `attribution.license`     | *not present*                                          | `None`                                                                                               |
| `attribution.url`         | *not present*                                          | `None`                                                                                               |
| `coords.lat`              | `49.44435650387989`                                    | `49.4432174`                                                                                         |
| `coords.lng`              | `7.7664756774902335`                                   | `7.7689951`                                                                                          |
| `url`                     | `https://www.kaiserslautern.de/live_tools/pls/pls.xml` | `https://www.kaiserslautern.de/sozial_leben_wohnen/verkehr_parken/autos_und_co/parken/index.html.de` |



### lot_ids not in ParkAPI1:

`db-100158`

---

## `Karlsruhe`

number of lots: 21 (pa1), 21 (pa2)

| path                      | PA1                                         | PA2                                         |
|:--------------------------|:--------------------------------------------|:--------------------------------------------|
| `active_support`          | `True`                                      | `False`                                     |
| `attribution.contributor` | *not present*                               | `Stadt Karlsruhe`                           |
| `attribution.license`     | *not present*                               | `None`                                      |
| `attribution.url`         | *not present*                               | `None`                                      |
| `coords.lat`              | `49.013774`                                 | `49.0068705`                                |
| `coords.lng`              | `8.404425`                                  | `8.4034195`                                 |
| `source`                  | `https://web1.karlsruhe.de/service/Parken/` | `None`                                      |
| `url`                     | `https://www.karlsruhe.de/`                 | `https://web1.karlsruhe.de/service/Parken/` |



### lot_ids not in ParkAPI1:

`karlsruhekreuzstrasseca`, `karlsruhemendelssohnplatzscheckin`, `karlsruhezirkelpc`

### lot_ids not in ParkAPI2:

`karlsruhekreuzstrasse(c&a)`, `karlsruhemendelssohnplatz(scheckin)`, `karlsruhezirkel(p&c)`

---

## `Koeln`

number of lots: 51 (pa1), 49 (pa2)

| path                      | PA1           | PA2                                            |
|:--------------------------|:--------------|:-----------------------------------------------|
| `attribution.contributor` | *not present* | `Stadt Köln`                                   |
| `attribution.license`     | *not present* | `Datenlizenz Deutschland – Zero – Version 2.0` |
| `attribution.url`         | *not present* | `https://www.govdata.de/dl-de/zero-2-0`        |
| `coords.lat`              | `50.941387`   | `50.938361`                                    |
| `coords.lng`              | `6.958249`    | `6.959974`                                     |
| `name`                    | `Köln`        | `Koeln`                                        |



### lot_ids not in ParkAPI1:

`koeln-d-p001`, `koeln-d-p002`, `koeln-d-p004`, `koeln-d-p006`, `koeln-ph01`, `koeln-ph02`, `koeln-ph03`, `koeln-ph04`, `koeln-ph05`, `koeln-ph06`, `koeln-ph07`, `koeln-ph09`, `koeln-ph10`, `koeln-ph11`, `koeln-ph12`, `koeln-ph13`, `koeln-ph14`, `koeln-ph15`, `koeln-ph16`, `koeln-ph17`, `koeln-ph18`, `koeln-ph19`, `koeln-ph20`, `koeln-ph21`, `koeln-ph22`, `koeln-ph23`, `koeln-ph24`, `koeln-ph25`, `koeln-ph26`, `koeln-ph27`, `koeln-ph28`, `koeln-ph29`, `koeln-ph30`, `koeln-ph31`, `koeln-ph32`, `koeln-ph33`, `koeln-ph35`, `koeln-ph36`, `koeln-ph37-1`, `koeln-ph37-2`, `koeln-ph37-3`, `koeln-ph38`, `koeln-w-p001`, `koeln-w-p003`, `koeln-w-p004`, `koeln-w-p006`, `koeln-w-p007`, `koeln-w-p08o`, `koeln-w-p08w`

### lot_ids not in ParkAPI2:

`koelnaltewallgasse`, `koelnamneumarkt`, `koelnanfarina`, `koelnbazaardecologne`, `koelnbplungengasse`, `koelnbrueckenstrasse`, `koelnbrueckmauspfad`, `koelncaecilienstrasse`, `koelndom`, `koelndumontcarré`, `koelngrossstmartin`, `koelnguerzenich`, `koelnhauptbahnhof`, `koelnheumarkt`, `koelnhohestrasse`, `koelnimklapperhof`, `koelnkaiserwilhelmring`, `koelnkarstadt`, `koelnkaufhof`, `koelnkoelnarcaden`, `koelnkskrichmodstr`, `koelnlanxessarenap1`, `koelnlanxessarenap2`, `koelnlanxessarenap3`, `koelnlanxessarenap4`, `koelnmaastrichterstrasse`, `koelnmaritim`, `koelnmarsdorfp+r`, `koelnmediapark`, `koelnopernpassagen`, `koelnp+rstadion(p2)`, `koelnphilharmonie`, `koelnrewecity`, `koelnrheinauhafen`, `koelnrheinauhafeneinfahrtnordbayenturm`, `koelnrheinauhafeneinfahrtsuedoberlaenderwall`, `koelnrheintriadem`, `koelnringkarree`, `koelnrudolfplatz`, `koelnschildergasse`, `koelnsparkasseschaafenstr`, `koelnstadionp1`, `koelnstadionp3`, `koelnstadionp4`, `koelnstadionp6`, `koelnstadionp7`, `koelnstadionp8bus`, `koelntheaterkrebsgasse`, `koelnvonwerthstrasse`, `koelnwolfsstrasse`, `koelnzoo`

---

## `Konstanz`

number of lots: 10 (pa1), 9 (pa2)

| path                      | PA1                                                                   | PA2                                                                   |
|:--------------------------|:----------------------------------------------------------------------|:----------------------------------------------------------------------|
| `attribution.contributor` | *not present*                                                         | `Stadt Konstanz`                                                      |
| `attribution.license`     | *not present*                                                         | `None`                                                                |
| `attribution.url`         | *not present*                                                         | `None`                                                                |
| `coords.lat`              | `47.66033`                                                            | `47.659216`                                                           |
| `coords.lng`              | `9.17582`                                                             | `9.1750718`                                                           |
| `source`                  | `https://www.konstanz.de/start/leben+in+konstanz/parkleitsystem.html` | `None`                                                                |
| `url`                     | `http://www.konstanz.de`                                              | `https://www.konstanz.de/start/leben+in+konstanz/parkleitsystem.html` |



### lot_ids not in ParkAPI2:

`konstanzbykguldenstr`

---

## `Limburg`

number of lots: 16 (pa1), 8 (pa2)

| path                      | PA1                                                  | PA2                                                   |
|:--------------------------|:-----------------------------------------------------|:------------------------------------------------------|
| `attribution.contributor` | *not present*                                        | `Stadt Limburg`                                       |
| `attribution.license`     | *not present*                                        | `None`                                                |
| `attribution.url`         | *not present*                                        | `None`                                                |
| `coords.lat`              | `50.388856`                                          | `50.401267250000004`                                  |
| `coords.lng`              | `8.063907`                                           | `8.06785013031749`                                    |
| `source`                  | `http://p127393.mittwaldserver.info/LM/_pls/pls.php` | `https://p127393.mittwaldserver.info/LM/_pls/pls.php` |
| `url`                     | `https://www.limburg.de/`                            | `https://www.limburg.de/Verkehr/Parken`               |



---

## `Luebeck`

number of lots: 30 (pa1), 23 (pa2)

| path                      | PA1                                                            | PA2                              |
|:--------------------------|:---------------------------------------------------------------|:---------------------------------|
| `attribution.contributor` | *not present*                                                  | `KWL GmbH`                       |
| `attribution.license`     | *not present*                                                  | `None`                           |
| `attribution.url`         | *not present*                                                  | `None`                           |
| `coords.lat`              | `53.86893`                                                     | `53.866444`                      |
| `coords.lng`              | `10.68729`                                                     | `10.684738`                      |
| `name`                    | `Lübeck`                                                       | `Luebeck`                        |
| `source`                  | `http://kwlpls.adiwidjaja.info`                                | `None`                           |
| `url`                     | `http://www.kwl-luebeck.de/parken/aktuelle-parkplatzbelegung/` | `https://www.parken-luebeck.de/` |



### lot_ids not in ParkAPI1:

`luebeckamfischereihafen`, `luebeckcityparkhaushuexstrasse`, `luebeckkanalstrassep1`, `luebeckkanalstrassep2`, `luebeckkanalstrassep3`, `luebeckkanalstrassep4`, `luebeckkanalstrassep5`, `luebeckradissonblu`, `luebeckstmarien`

### lot_ids not in ParkAPI2:

`luebeckamleuchtturm`, `luebeckbaggersand1`, `luebeckbaggersand2`, `luebeckgodewind`, `luebeckhuexstrasse`, `luebeckkanalstrasse1`, `luebeckkanalstrasse2`, `luebeckkanalstrasse3`, `luebeckkanalstrasse4`, `luebeckkanalstrasse5`, `luebeckkarstadt`, `luebecklastadiep4`, `luebeckmaritim`, `luebeckradissonhotel`, `luebeckstmariencentru`

---

## `Magdeburg`

number of lots: 16 (pa1), 15 (pa2)

| path                      | PA1                                            | PA2                                             |
|:--------------------------|:-----------------------------------------------|:------------------------------------------------|
| `attribution.contributor` | *not present*                                  | `ifak e.V. Magdeburg`                           |
| `attribution.license`     | *not present*                                  | `None`                                          |
| `attribution.url`         | *not present*                                  | `https://www.movi.de/service/copyright.shtml`   |
| `coords.lat`              | `52.131692`                                    | `52.1315889`                                    |
| `coords.lng`              | `11.639001`                                    | `11.6399609`                                    |
| `source`                  | `http://www.movi.de/parkinfo/uebersicht.shtml` | `https://www.movi.de/parkinfo/uebersicht.shtml` |



### lot_ids not in ParkAPI1:

`db-100196`, `db-100197`

### lot_ids not in ParkAPI2:

`magdeburgendstellediesdorf`, `magdeburglangelake`, `magdeburgmilchhof`

---

## `Mannheim`

number of lots: 24 (pa1), 24 (pa2)

| path                      | PA1                               | PA2                                        |
|:--------------------------|:----------------------------------|:-------------------------------------------|
| `attribution.contributor` | *not present*                     | `Mannheimer Parkhausbetriebe GmbH`         |
| `attribution.license`     | *not present*                     | `None`                                     |
| `attribution.url`         | *not present*                     | `https://www.parken-mannheim.de/impressum` |
| `coords.lat`              | `49.489781`                       | `49.4892913`                               |
| `coords.lng`              | `8.462498`                        | `8.4673098`                                |
| `source`                  | `https://www.parken-mannheim.de/` | `None`                                     |
| `url`                     | `https://www.mannheim.de/de`      | `https://www.parken-mannheim.de/`          |



---

## `Muenster`

number of lots: 15 (pa1), 15 (pa2)

| path                      | PA1                                                      | PA2                                                       |
|:--------------------------|:---------------------------------------------------------|:----------------------------------------------------------|
| `attribution.contributor` | *not present*                                            | `Amt für Mobilität und Tiefbau Münster`                   |
| `attribution.license`     | *not present*                                            | `None`                                                    |
| `attribution.url`         | *not present*                                            | `https://www.stadt-muenster.de/tiefbauamt/impressum.html` |
| `coords.lat`              | `51.96236`                                               | `51.9625101`                                              |
| `coords.lng`              | `7.62571`                                                | `7.6251879`                                               |
| `name`                    | `Münster`                                                | `Muenster`                                                |
| `source`                  | `http://www.stadt-muenster.de/tiefbauamt/parkleitsystem` | `None`                                                    |
| `url`                     | `http://www.stadt-muenster.de/tiefbauamt/parkleitsystem` | `https://www.stadt-muenster.de/tiefbauamt/parkleitsystem` |



---

## `Nuernberg`

number of lots: 19 (pa1), 19 (pa2)

| path                  | PA1                                                                                      | PA2                                                                                   |
|:----------------------|:-----------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------|
| `active_support`      | `True`                                                                                   | `False`                                                                               |
| `attribution.license` | `custom`                                                                                 | `None`                                                                                |
| `attribution.url`     | `http://www.nuernberg.de/`                                                               | `https://www.nuernberg.de/`                                                           |
| `coords.lat`          | `49.455277`                                                                              | `49.453872`                                                                           |
| `coords.lng`          | `11.077134`                                                                              | `11.077298`                                                                           |
| `name`                | `Nürnberg`                                                                               | `Nuernberg`                                                                           |
| `source`              | `http://www.tiefbauamt.nuernberg.de/site/parken/parkhausbelegung/parkhaus_belegung.html` | `None`                                                                                |
| `url`                 | `https://www.nuernberg.de/internet/stadtportal/index.html`                               | `https://tiefbauamt.nuernberg.de/site/parken/parkhausbelegung/parkhaus_belegung.html` |



---

## `Oldenburg`

number of lots: 13 (pa1), 13 (pa2)

| path                      | PA1                                    | PA2                                                      |
|:--------------------------|:---------------------------------------|:---------------------------------------------------------|
| `attribution.contributor` | *not present*                          | `Stadt Oldenburg`                                        |
| `attribution.license`     | *not present*                          | `None`                                                   |
| `attribution.url`         | *not present*                          | `https://www.oldenburg.de/metanavigation/impressum.html` |
| `coords.lat`              | `53.14118`                             | `53.1389753`                                             |
| `coords.lng`              | `8.21467`                              | `8.2146017`                                              |
| `source`                  | `http://oldenburg-service.de/pls2.php` | `https://oldenburg-service.de/pls2.php`                  |
| `url`                     | `http://www.oldenburg.de`              | `https://oldenburg-service.de/pls/`                      |



---

## `Regensburg`

number of lots: 16 (pa1), 10 (pa2)

| path         | PA1                                                                   | PA2                                                                   |
|:-------------|:----------------------------------------------------------------------|:----------------------------------------------------------------------|
| `coords.lat` | `49.020282`                                                           | `49.0195333`                                                          |
| `coords.lng` | `12.094527`                                                           | `12.0974869`                                                          |
| `source`     | `https://www.einkaufen-regensburg.de/service/parken-amp-anfahrt.html` | `None`                                                                |
| `url`        | `https://www.regensburg.de/`                                          | `https://www.einkaufen-regensburg.de/service/parken-amp-anfahrt.html` |



### lot_ids not in ParkAPI1:

`db-100252`, `regensburgparkrideparkplatzuntererwoehrd`, `regensburgparkrideparkplatzwest`

### lot_ids not in ParkAPI2:

`regensburgkurzzeitparkplaetze`, `regensburgpark&rideparkenamjahnstadionregensburg`, `regensburgpark&rideparkplatzuntererwoehrd`, `regensburgpark&rideparkplatzwest`, `regensburgparkhausandersthedwigsklinik`, `regensburgparkplatzdonaueinkaufszentrum`, `regensburgparkplatzlandesamtfuerfinanzen`, `regensburgparkplatzprotzenweiher`, `regensburgparkplatzwoehrdstrasse`

---

## `Rosenheim`

number of lots: 10 (pa1), 10 (pa2)

| path                      | PA1                         | PA2                                                          |
|:--------------------------|:----------------------------|:-------------------------------------------------------------|
| `attribution.contributor` | *not present*               | `Stadt Rosenheim`                                            |
| `attribution.license`     | *not present*               | `None`                                                       |
| `attribution.url`         | *not present*               | `None`                                                       |
| `coords.lat`              | `47.856756`                 | `47.848085749999996`                                         |
| `coords.lng`              | `12.128548`                 | `12.11601145518155`                                          |
| `url`                     | `https://www.rosenheim.de/` | `https://www.rosenheim.de/stadt-buerger/verkehr/parken.html` |



---

## `Ulm`

number of lots: 9 (pa1), 10 (pa2)

| path                      | PA1                               | PA2                                          |
|:--------------------------|:----------------------------------|:---------------------------------------------|
| `active_support`          | `True`                            | `False`                                      |
| `attribution.contributor` | *not present*                     | `Ulmer Parkbetriebs-GmbH`                    |
| `attribution.license`     | *not present*                     | `None`                                       |
| `attribution.url`         | *not present*                     | `https://www.parken-in-ulm.de/impressum.php` |
| `coords.lat`              | `48.39851`                        | `48.3974003`                                 |
| `coords.lng`              | `9.99109`                         | `9.9934336`                                  |
| `source`                  | `https://www.parken-in-ulm.de/`   | `None`                                       |
| `url`                     | `https://neuulm.ulm.de/stadt-ulm` | `https://www.parken-in-ulm.de/`              |



### lot_ids not in ParkAPI1:

`db-100291`

---

## `Zuerich`

number of lots: 36 (pa1), 31 (pa2)

| path              | PA1                                                                          | PA2                                                    |
|:------------------|:-----------------------------------------------------------------------------|:-------------------------------------------------------|
| `active_support`  | `True`                                                                       | `False`                                                |
| `attribution.url` | `http://www.plszh.ch/impressum.jsp`                                          | `https://www.plszh.ch/impressum.jsp`                   |
| `coords.lat`      | `47.36667`                                                                   | `47.3744489`                                           |
| `coords.lng`      | `8.55`                                                                       | `8.5410422`                                            |
| `name`            | `Zürich`                                                                     | `Zuerich`                                              |
| `source`          | `http://www.pls-zh.ch/plsFeed/rss`                                           | `https://www.pls-zh.ch/plsFeed/rss`                    |
| `url`             | `https://www.stadt-zuerich.ch/portal/de/index/ogd/daten/parkleitsystem.html` | `https://data.stadt-zuerich.ch/dataset/parkleitsystem` |



### lot_ids not in ParkAPI2:

`zuerichparkhauscrowneplaza`, `zuerichparkhaushelvetiaplatz`, `zuerichparkhausopéra`, `zuerichparkplatztheater11`, `zuerichpuls5parkgarage`

