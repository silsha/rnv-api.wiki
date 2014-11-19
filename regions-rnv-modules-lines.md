# /regions/rnv/modules/lines 
## Nutzen
Haltestellen einer Linie abfragen. Vermutlich werden die nächsten Abfahrten mit ausgegeben.

Zu beachten ist, dass nicht alle Haltestellen auf der Route ausgegeben werden. Die App zeigt hingegen mehr an.

## Parameter
### hafasID
`?hafasID=116`

ID der Haltestelle. Zu finden in der [Haltestellenliste](/silsha/rnv-api/wiki/regions-rnv-modules-stations-packages-1).

### lineID
`lineID=4`

Liniennummer

### stopIndex
`stopIndex=0`

12-stopIndex = Anzahl der Ausgaben.

### tourType
`tourType=454AUS`

Unbekannt. Wert kann aus [/regions/rnv/modules/stationmonitor/element](/silsha/rnv-api/wiki/regions-rnv-modules-stationmonitor-element) (Abfahrten einer Haltestelle abfragen) gewonnen werden (`typeOfTour`).

### tourID
`tourID=3101812137`

Eindeutige ID der Tour? Wert kann aus Wert kann aus [/regions/rnv/modules/stationmonitor/element](/silsha/rnv-api/wiki/regions-rnv-modules-stationmonitor-element) (Abfahrten einer Haltestelle abfragen) gewonnen werden (`tourId`).

### time
`time=20%3A04`

Uhrzeit.

## Beisipelrequest (curl)
```sh
    curl 'http://rnv.the-agent-factory.de:8080/easygo2/rest/regions/rnv/modules/lines?hafasID=116&lineID=4&stopIndex=0&tourType=454AUS&tourID=3101812137&time=20%3A04' \
    -H 'User-Agent: easy.GO Client Android v1.2.1 (Mozilla/5.0 (Linux; Android 4.4.4; Nexus 4 Build/KTU84Q) AppleWebKit/537.36 (KHTML, like Gecko) Version/4.0 Chrome/33.0.0.0 Mobile Safari/537.36)' \
    -H 'Accept-Language: de' \
    -H 'Accept: application/json'
```

## Bespielresponse
```json
    {
      "ticker": "",
      "predictedTimeList": [
        "2014-10-23 20:04",
        "2014-10-23 20:06",
        "2014-10-23 20:10",
        "2014-10-23 20:11",
        "2014-10-23 20:13",
        "2014-10-23 20:15",
        "2014-10-23 20:17",
        "2014-10-23 20:19",
        "2014-10-23 20:21",
        "2014-10-23 20:24",
        "2014-10-23 20:26",
        "2014-10-23 20:28"
      ],
      "stationIDs": [
        "116",
        "134",
        "856",
        "940",
        "658",
        "656",
        "910",
        "2814",
        "2810",
        "2203",
        "6649",
        "5700"
      ],
      "lineIDs": [
        "Bad Dürkheim Bahnhof",
        "Bad Dürkheim Ost",
        "Friedelsheim",
        "Gönnheim",
        "Ellerstadt West",
        "Ellerstadt Ost",
        "Fußgönheim",
        "Maxdorf Süd",
        "Maxdorf",
        "Ruchheim",
        "Westlich B 9",
        "Oggersheim"
      ],
      "timeList": [
        "2014-10-23 20:04+0",
        "2014-10-23 20:06+0",
        "2014-10-23 20:10+0",
        "2014-10-23 20:11+0",
        "2014-10-23 20:13+0",
        "2014-10-23 20:15+0",
        "2014-10-23 20:17+0",
        "2014-10-23 20:19+0",
        "2014-10-23 20:21+0",
        "2014-10-23 20:24+0",
        "2014-10-23 20:26+0",
        "2014-10-23 20:28+0"
      ],
      "directionList": [
        "Berliner Platz",
        "Berliner Platz",
        "Berliner Platz",
        "Berliner Platz",
        "Berliner Platz",
        "Berliner Platz",
        "Berliner Platz",
        "Berliner Platz",
        "Berliner Platz",
        "Berliner Platz",
        "Berliner Platz",
        "Berliner Platz"
      ],
      "validFromIndex": -1
    }
```