Welcome to the abbrev-BR wiki!

Lembretes:

```sql
COPY (
  select  jurisd_local_id, parent_abbrev, abbrev, name, lexlabel
  from optim.jurisdiction where jurisd_base_id=76
) TO '/tmp/jurisdSummary-BR.csv' CSV HEADER;
-- COPY 5598

-- LOAD 
CREATE TABLE jurabbrev_aux (
 jurisd_local_id bigint, parent_abbrev text, abbrev text, name text, lexlabel text
);
COPY jurabbrev_aux
FROM '/tmp/jurisdSummary-BR.csv' CSV HEADER
;

CREATE TABLE jurabbrev (
  ibge_id bigint,name text,abbrev text,tinha text,tinha_score text,regra text
);
SELECT copy_from_csvfolder('jurabbrev', '/tmp/jurisdAbbrev-BR')
;

-- ANALYSIS:
SELECT COUNT(*) FROM jurabbrev
;
SELECT COUNT(*)
FROM jurabbrev j INNER JOIN  jurabbrev_aux a
     ON a.jurisd_local_id=j.ibge_id
;
DROP VIEW IF EXISTS vw_jurabbrev
;
CREATE VIEW vw_jurabbrev AS 
 SELECT a.*, iif(a.abbrev=j.abbrev,'',j.abbrev) as abbrev_new,
        j.tinha_score,
        j.regra,
        iif(j.abbrev>'',j.abbrev,a.abbrev) as abbrevx
 FROM jurabbrev j INNER JOIN  jurabbrev_aux a ON a.jurisd_local_id=j.ibge_id
;
-- Relatórios de falhas:
SELECT parent_abbrev, abbrevx, array_agg(name) as duplicados
FROM vw_jurabbrev WHERE abbrevx>'' GROUP BY 1,2 HAVING COUNT(*)>1 ORDER BY 1,2
;
```