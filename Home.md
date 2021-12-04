Welcome to the abbrev-BR wiki!

Lembretes:

```sql
copy (
  select  jurisd_local_id, parent_abbrev, abbrev, name, lexlabel
  from optim.jurisdiction where jurisd_base_id=76
) to '/tmp/jurisdSummary-BR.csv' CSV HEADER;
-- COPY 5598

-- LOAD 
create table jurabbrev (ibge_id bigint,name text,abbrev text,tinha text,tinha_score text,regra text);
select copy_from_csvfolder('jurabbrev', '/tmp/jurisdAbbrev-BR');
```