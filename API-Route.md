### `GET /metro/&city/route?from=$from&to=&to` : RouteResponse
* `$city` - name of city (String)
* `$from` - from Station name (String)
* `$to` - to Station name (String)
### `GET /metro/$city/spans/&id` : List[Span]
* `$city` - name of city (String)
* `$id` - fromid or toid of station
### `GET /metro/$city/spans` : List[Span]
* `$city` - name of city (String)

