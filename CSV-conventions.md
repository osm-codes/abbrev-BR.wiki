
## CSV format and header

`country_num,subdivision_code,osm_code,name,lexlabel` 

Column | SQL type | Semantic and description
-------|----------|-------------------
country_num|integer NN PK1 | [ISO&#160;3166-1 numeric](https://en.wikipedia.org/wiki/ISO_3166-1_numeric), three-digit country code defined by the International Organization for Standardization (ISO).
subdivision_code|text NN PK2| [ISO&#160;3166-2:BR](https://en.wikipedia.org/wiki/ISO_3166-2:BR),  the entry for Brazil in ISO 3166-2, part of the ISO 3166 standard, which defines codes for the names of the principal subdivisions of a country.
local_num | integer NN PK3 | Local (sovereign) city (or second level subdivisions) identifier, in this case the [standard IBGE numeric code](https://www.ibge.gov.br/explica/codigos-dos-municipios.php).
abbrev|text | abbreviation of the name associated to `local_num`.
name|text NN| name in the country's official language, name associated to `local_num`.
lexlabel|text NN| `name` with reduced syntax, using rules of the [Lex URN](https://en.wikipedia.org/wiki/Lex_(URN)).
abbrev_source | integer | ID of the "Abbreviation sources" section below.
abbrev_score|integer|human election score, filtered by `str_abbrev_minscore()` function.

Note: official local_num and names at [ibge.gov.br/explica/codigos-dos-municipios](https://web.archive.org/web/20210204064331/https://www.ibge.gov.br/explica/codigos-dos-municipios.php).

## Abbreviation sources
Conventions for column `abbrev_source`.

1. OSM.codes process (default).
2. DER-SP and other.
3. Anatel, códigos de 3 letras para todos os ~5500 municípios.  
4. abreviações de municípios no [RegistroBR](https://registro.br/dominio/categorias/)
5. https://www.cdhu.sp.gov.br/documents/20143/37009/nomenclatura-municipios.pdf/debef88d-1ab8-931d-ece9-46ff390e90ae


