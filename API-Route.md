## Service
### `GET /metro/&city/route?from=$from&to=&to` : RouteResponse
* `$city` - name of city (String)
* `$from` - from Station name (String)
* `$to` - to Station name (String)
## Spans
### `GET /metro/$city/spans/&id` : List[Span]
* `$city` - name of city (String)
* `$id` - `fromid` or `toid` of station
### `GET /metro/$city/spans` : List[Span]
* `$city` - name of city (String)
### `PATCH /metro/$city/spans` : String
* `$city` - name of city
* `entity` - Span object
### `POST /metro/$city/spans` : String
* `$city` - name of city
* `entity` - Span object
### `DELETE /metro/$city/spans` : String
* `$city` - name of city
* `entity` - Span object

