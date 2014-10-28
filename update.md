# /update
Prüft möglicherweise auf neue Versionen oder Haltestellen. Wird beim Starten der App aufgerufen.

In allen Versuchen wurde nur `[]` zurückgegeben.

## Nutzen
Unbekannt

## Parameter
### regionID
`?regionID=1`

Muss `1` sein

### time
`&time=2014-10-21+23:09$2014-10-21+23:09$2014-10-21+23:09`

Aktuelle Uhrzeit. Unklar, warum es mehrfach drinsteht.


### Header: User-Agent
Benötigt `User-Agent` im Header, sonst erhält man Fehlermeldung
`<errordescription>User-Agent not correct. Client: UNKNOWN</errordescription>`.

Ein valider `User-Agent` ist
`User-Agent: easy.GO Client Android v1.2.1 (Mozilla/5.0 (Linux; Android 4.4.4; Nexus 4 Build/KTU84Q) AppleWebKit/537.36 (KHTML, like Gecko) Version/4.0 Chrome/33.0.0.0 Mobile Safari/537.36)`.

## Beisipelrequest (curl)
```sh
    curl 'http://rnv.the-agent-factory.de:8080/easygo2/rest/update?regionID=1&time=2014-10-21+23:09014-10-21+23:09014-10-21+23:09' \
    -H 'User-Agent: easy.GO Client Android v1.2.1 (Mozilla/5.0 (Linux; Android 4.4.4; Nexus 4 Build/KTU84Q) AppleWebKit/537.36 (KHTML, like Gecko) Version/4.0 Chrome/33.0.0.0 Mobile Safari/537.36)'
```
## Bespielresponse
`[]`