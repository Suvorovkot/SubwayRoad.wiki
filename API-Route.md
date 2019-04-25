## Service
### `GET /metro/&city/route?from=$from&to=&to` : RouteResponse
* `$city` - name of city (String)
* `$from` - from Station name (String)
* `$to` - to Station name (String)
## Spans
### `GET /metro/$city/spans/&id` : List[Span]
* `$city` - name of city (String)
* `$id` - `fromid` or `toid` of station (Int)
### `GET /metro/$city/spans` : List[Span]
* `$city` - name of city (String)
### `PATCH /metro/$city/spans` : String
* `$city` - name of city (String)
* `entity` - Span object
### `POST /metro/$city/spans` : String
* `$city` - name of city (String)
* `entity` - Span object
### `DELETE /metro/$city/spans` : String
* `$city` - name of city (String)
* `entity` - Span object
## Stations
### `GET /metro/$city/stations/&id` : Station
* `$city` - name of city (String)
* `$id` - `id`of station (Int)
### `GET /metro/$city/stations` : List[Stations]
* `$city` - name of city (String)
### `PATCH /metro/$city/stations` : String
* `$city` - name of city (String)
* `entity` - Station object
### `POST /metro/$city/stations` : String
* `$city` - name of city (String)
* `entity` - Station object
### `DELETE /metro/$city/stations` : String
* `$city` - name of city (String)
* `entity` - Station object

