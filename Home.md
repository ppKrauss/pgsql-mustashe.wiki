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

The key function is [`regexp_matches`](https://www.postgresql.org/docs/current/functions-string.html)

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
  ASSERT 'Hello!' = jsonb_text_mustache('{"name":"Chris"}'::jsonb, 'Hello!') , 't1';
  ASSERT 'Hello Chris' = jsonb_text_mustache('{"name":"Chris"}'::jsonb, 'Hello {{name}}') , 't2';
  ASSERT 'Hello Chris' = jsonb_text_mustache('{"otherName":"Chris"}'::jsonb, 'Hello {{otherName}}') , 't3';
  ASSERT 'Hello ' = jsonb_text_mustache('{"name":"Chris"}'::jsonb, 'Hello {{xname}}') , 't4';
  ASSERT 'Hello ' = jsonb_text_mustache('{"xname":"Chris"}'::jsonb, 'Hello {{name}}') , 't5';
  ASSERT 'Hello ' = jsonb_text_mustache(null::jsonb, 'Hello {{name}}') , 't6';
end;$test$;
```

## Replace two or more placeholders

Example: `jsonb_text_mustache('{"name":"Chris"}'::jsonb, 'Hello {{name}}. Bye {{name}}!')`

There are two possible estrategies to remove the `LIMIT 1` and implement something more: 

1. aggregare replaces: accumulate replaces in a sequence of find/replaces into the same string.
2. split and replace: split template by placeholders and join it as a "zip". Best for performance, because execute each find/replace operation once.

Lets try the first:
```sql
-- DROP function agg_replace_fn CASCADE;
CREATE or replace FUNCTION agg_replace_fn(oldtxt text, txt text, fnd text, rpl text) RETURNS text AS $f$
  SELECT CASE
     WHEN oldtxt>'' AND txt>'' AND fnd>'' THEN replace( oldtxt, fnd, rpl )
     WHEN (oldtxt IS NULL OR oldtxt='') AND txt>'' AND fnd>'' THEN replace( txt, fnd, rpl )
     ELSE COALESCE(txt,'')
     END
$f$ LANGUAGE SQL IMMUTABLE;
CREATE AGGREGATE agg_replace(text,text,text) (
  sfunc = agg_replace_fn,
  stype = text,
  initcond = '' -- NULL
);

CREATE or replace FUNCTION jsonb_text_mustache(j JSONb, tpl text) RETURNS text AS $f$
      SELECT agg_replace(t2.r,placeholder,val)
      FROM (
       SELECT  tpl, '{{'||x[1]||'}}' as placeholder,  COALESCE(j->>x[1],'') as val
       FROM regexp_matches( tpl, '\{\{([^\{\}]+)\}\}', 'g') taux1(x)
      ) t1 RIGHT JOIN (SELECT tpl AS r) t2 ON true
$f$ LANGUAGE SQL IMMUTABLE;

DO $test$begin
  ASSERT 'Hello Chris. Bye Chris!' = jsonb_text_mustache('{"name":"Chris"}'::jsonb, 'Hello {{name}}. Bye {{name}}!');
  ASSERT 'Hello . Bye !' = jsonb_text_mustache('{"xname":"Chris"}'::jsonb, 'Hello {{name}}. Bye {{name}}!');
  ASSERT 'Hello Chris. Bye Mary!' = jsonb_text_mustache('{"name":"Chris","otherName":"Mary"}'::jsonb, 'Hello {{name}}. Bye {{otherName}}!');
  ASSERT 'Hello Chris. Bye !' = jsonb_text_mustache('{"name":"Chris","otherName":"Mary"}'::jsonb, 'Hello {{name}}. Bye {{xname}}!');
  -- ... and all old ASSERTs:
  ASSERT 'Hello!' = jsonb_text_mustache('{"name":"Chris"}'::jsonb, 'Hello!') , 't1';
  ASSERT 'Hello Chris' = jsonb_text_mustache('{"name":"Chris"}'::jsonb, 'Hello {{name}}') , 't2';
  ASSERT 'Hello Chris' = jsonb_text_mustache('{"otherName":"Chris"}'::jsonb, 'Hello {{otherName}}') , 't3';
  ASSERT 'Hello ' = jsonb_text_mustache('{"name":"Chris"}'::jsonb, 'Hello {{xname}}') , 't4';
  ASSERT 'Hello ' = jsonb_text_mustache('{"xname":"Chris"}'::jsonb, 'Hello {{name}}') , 't5';
  ASSERT 'Hello ' = jsonb_text_mustache(null::jsonb, 'Hello {{name}}') , 't6';
end;$test$;
```