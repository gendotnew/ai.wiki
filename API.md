Our API is still work in progress, as there will be more endpoints coming in the
future, but for now here's a list of all endpoints.

Note: the full url for any endpoint is `[url]/api/[endpoint]`, for instance if
you're developing locally to get a random map you'd use `http://localhost:3000/api/maps`.

| Endpoint                                | Method | Parameters | Description                     |
|-----------------------------------------|:------:|:----------:|---------------------------------|
| [/maps](#get-maps)                      | GET    | q          | get suggestions or a random map |
| [/maps/[id]](#get-mapsid)               | GET    | -          | get map by ID                   |
| [/maps/path/to/map](#get-mapspathtomap) | GET    | -          | get map by path                 |
