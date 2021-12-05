
## CSV format and header

`country_num,subdivision_code,osm_code,name,lexlabel` 

Column | SQL type | JSON type | Semantic and description
-------|----------|----------|-----------
country_num|int | number | [ISO&#160;3166-1 numeric](https://en.wikipedia.org/wiki/ISO_3166-1_numeric), three-digit country code defined by the International Organization for Standardization (ISO).
subdivision_code|text | string | [ISO&#160;3166-2:BR](https://en.wikipedia.org/wiki/ISO_3166-2:BR),  the entry for Brazil in ISO 3166-2, part of the ISO 3166 standard, which defines codes for the names of the principal subdivisions of a country.
local_num | int | number | Local (sovereign) city (or second level subdivisions) identifier, in this case the [standard IBGE numeric code](https://www.ibge.gov.br/explica/codigos-dos-municipios.php).
abbrev|text|string | abbreviation of the name associated to `local_num`.
name|text|string | name in the country's official language, name associated to `local_num`.
lexlabel|text|string | `name` with reduced syntax, using rules of the [Lex URN](https://en.wikipedia.org/wiki/Lex_(URN)).

PS: official local_num and names at [ibge.gov.br/explica/codigos-dos-municipios](https://web.archive.org/web/20210204064331/https://www.ibge.gov.br/explica/codigos-dos-municipios.php).


