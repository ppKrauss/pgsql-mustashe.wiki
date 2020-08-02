Step by step. Starting with a stub function:

```sql
CREATE FUNCTION jsonb_text_mustache(j JSONb, tpl text) RETURNS text AS $f$
      SELECT tpl -- STUB
$f$  LANGUAGE SQL IMMUTABLE;
CREATE FUNCTION jsonb_text_mustache(j JSON, tpl text) RETURNS text AS $wrap$
      SELECT jsonb_text_mustache($1::jsonb,$2)
$wrap$ LANGUAGE SQL IMMUTABLE;
```

## Replace one or zero placeholders
Example: `jsonb_text_mustache('{"name":"Chris"}'::jsonb, 'Hello {{name}}')`.

```sql
CREATE or replace FUNCTION jsonb_text_mustache(j JSONb, tpl text) RETURNS text AS $f$
      SELECT COALESCE(t1.r,t2.r)
      FROM (
       SELECT replace(  tpl, '{{'||x[1]||'}}',  COALESCE(j->>x[1],'')  ) r
       FROM regexp_matches( tpl, '\{\{([^\{\}]+)\}\}', 'g') taux1(x)
       LIMIT 1
      ) t1 RIGHT JOIN (SELECT tpl AS r) t2 ON true
$f$ LANGUAGE SQL IMMUTABLE;

DO $test$begin
  ASSERT 'Hello!' = jsonb_text_mustache('{"name":"Chris"}'::jsonb, 'Hello!');
  ASSERT 'Hello Chris' = jsonb_text_mustache('{"name":"Chris"}'::jsonb, 'Hello {{name}}');
  ASSERT 'Hello ' = jsonb_text_mustache('{"name":"Chris"}'::jsonb, 'Hello {{xname}}');
  ASSERT 'Hello ' = jsonb_text_mustache('{"xname":"Chris"}'::jsonb, 'Hello {{name}}');
  ASSERT 'Hello ' = jsonb_text_mustache(null::jsonb, 'Hello {{name}}');
end;$test$;
```

## Replace two or more placeholders

Example: `jsonb_text_mustache('{"name":"Chris"}'::jsonb, 'Hello {{name}}. Bye {{name}}!')`

...
