
## CSV format and header

`country_num,subdivision_code,osm_code,name,lexlabel` 

Column | SQL type | JSON type | Semantic and description
-------|----------|----------|-----------
country_num|int | number | [ISO 3166-1_numeric](https://en.wikipedia.org/wiki/ISO_3166-1_numeric), 
subdivision_code|text | string | [ISO 3166-2:BR](https://en.wikipedia.org/wiki/ISO_3166-2:BR), 
osm_code|text|string | name
name|text|string | name in the country's official language.
lexlabel|text|string | name with reduced syntax as Lex URN 



