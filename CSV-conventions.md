
## CSV format and header

`country_num,subdivision_code,osm_code,name,lexlabel` 

Column | SQL type | JSON type | Semantic and description
-------|----------|----------|-----------
country_num|int | number | [ISO&160;3166-1 numeric](https://en.wikipedia.org/wiki/ISO_3166-1_numeric), three-digit country code defined by the International Organization for Standardization (ISO).
subdivision_code|text | string | [ISO&160;3166-2:BR](https://en.wikipedia.org/wiki/ISO_3166-2:BR), 
local_num | int | number | IBGE's numeric code
abbrev|text|string | abbreviation
name|text|string | name in the country's official language.
lexlabel|text|string | name with reduced syntax as Lex URN 


## CNPJ de doadores

Prefeituras municipais. Por exemplo PREFEITURA MUNICIPAL DE PRIMAVERA DE RONDONIA tem [CNPJ 84723030000116](http://cnes2.datasus.gov.br/Listar_Mantidas.asp?VCnpj=84723030000116). Ver fonte em [](https://dados.gov.br/dataset/lista-de-municipios-do-siafi/resource/eebb3bc6-9eea-4496-8bcf-304f33155282), `TABMUN-SIAFI.xlsx` com 312996 bytes e SHA256 14a5f76464c362934b774382a6ee5f2a78d6e3661238a068d0ff801734c87016.


