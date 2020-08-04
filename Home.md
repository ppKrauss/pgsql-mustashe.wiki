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
2. split and replace: split template by placeholders and join it as a "zip". Best for performance, because execute each find/replace operation once... But to optimize need to [wait this an answer here](https://stackoverflow.com/q/63217721/287948).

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

## Loop and conditional blocks
First try a function specialized in the template conditional expansion. Example:

    {{#in_ca}} Well, x dollars, after taxes.{{/in_ca}}

```sql
CREATE or replace FUNCTION jsonb_text_mustache_expand(j JSONb, tpl text) RETURNS text AS $f$
       WITH blks AS (
        SELECT  x[1] vname, '{{#'||x[1]||'}}' op, '{{/'||x[1]||'}}' cl, x[2] as inner_blk
        FROM regexp_matches( tpl, '\{\{#([^\{\}]+)\}\}(.+?)\{\{/\1\}\}', 'g') t1(x)
             RIGHT JOIN (SELECT true) t2 ON true
      )
      SELECT  agg_replace(
                 tpl,
                 op||inner_blk||cl,
                 CASE WHEN j?vname AND (j->vname)::boolean THEN inner_blk ELSE '' END
              )
      FROM blks
$f$ LANGUAGE SQL IMMUTABLE;
SELECT jsonb_text_mustache_expand('{"in_ca":true}'::jsonb, 'First {{#in_ca}} Well, x dollars, after taxes.{{/in_ca}}!');

-- ASSERTS deste stub:
--  'First  Well, x dollars, after taxes!' = jsonb_text_mustache_expand('{"in_ca":true}'::jsonb, 'First {{#in_ca}} Well, x dollars, after taxes{{/in_ca}}!');
-- 'First !' = jsonb_text_mustache_expand('{"in_ca":false}'::jsonb, 'First {{#in_ca}} Well, x dollars, after taxes{{/in_ca}}!');
-- 'First !' = jsonb_text_mustache_expand('{"z":true}'::jsonb, 'First {{#in_ca}} Well, x dollars, after taxes{{/in_ca}}!');
```

Now expand it to produce a loop for template `{{#repo}} <li>{{name}}</li> {{/repo}}` and JSON 
```json
{"repo": [
    { "name": "resque" },
    { "name": "hub" },
    { "name": "rip" }
  ]
}
```
To debug we need to see all returned cases:
```sql
CREATE or replace FUNCTION jsonb_text_mustache_expand(j JSONb, tpl text) RETURNS SETOF text AS $f$
       WITH blks AS (
        SELECT  x[1] vname, '{{#'||x[1]||'}}' op, '{{/'||x[1]||'}}' cl, x[2] as inner_blk
        FROM regexp_matches( tpl, '\{\{#([^\{\}]+)\}\}(.+?)\{\{/\1\}\}', 'g') t1(x)
             RIGHT JOIN (SELECT true) t2 ON true
       )
        SELECT  replace( 
                  tpl,
                  op||inner_blk||cl,   -- abaixo ainda falta recursão mustache(inner_blk,
                  string_agg( CASE WHEN is_array OR is_true THEN (E'\n'||inner_blk||' # '||jitem::text) ELSE '' END, '')
                )
        FROM (
         SELECT *, jsonb_array_elements(
             CASE WHEN is_array THEN j->vname ELSE '[true]'::jsonb END
         ) AS jitem
         FROM blks, LATERAL (
           SELECT j?blks.vname AND jsonb_typeof(j->blks.vname)='array' AS is_array, 
                  j?blks.vname AND CASE
                     jsonb_typeof(j->blks.vname) WHEN 'boolean' THEN (j->vname)::boolean WHEN 'null' THEN false ELSE true
                  END AS is_true
         ) t3
        ) t4
        GROUP BY tpl, op, inner_blk, cl
$f$ LANGUAGE SQL IMMUTABLE;
-- TESTING:
SELECT i, jsonb_text_mustache_expand(j,tpl)
FROM (VALUES
  (1,'{{#repo}} <li>{{name}}</li> {{/repo}}', '{"repo":[{ "name": "resque" },{ "name": "hub" },{ "name": "rip" }]}'::jsonb),
  (2,'Begin {{#repo}} <li>{{name}}</li> {{/repo}} end', '{"repo":true}'::jsonb),
  (3,'Hello {{name}}, blk-begin{{#x}} <li>{{name}}</li> {{/x}} blk-end', '{"repo":[true,false]}'::jsonb)
) AS t (i,tpl,j);
```

## Project decisions

The [lazy evaluation strategy](https://en.wikipedia.org/wiki/Lazy_evaluation) can be good for an SQL database, because it can cache the place-holder templates... But it is not so practical to "prepare and use" as function cache, because loop and conditional blocks are not knowed before final values. It is practical only on DTD-prepare documents. So, we stay with the alternative strategy, that is **to execute each block recursively**, that results in a *eager evaluation*.

```sql
CREATE or replace FUNCTION jsonb_text_mustache_placeholder(j JSONb, tpl text) RETURNS text AS $f$
      SELECT agg_replace(t2.r,placeholder,val)
      FROM (
       SELECT  tpl, '{{'||x[1]||'}}' as placeholder,  COALESCE(j->>x[1],'') as val
       FROM regexp_matches( tpl, '\{\{([^#/\{\}]+)\}\}', 'g') taux1(x) -- not blocks
      ) t1 RIGHT JOIN (SELECT tpl AS r) t2 ON true
$f$ LANGUAGE SQL IMMUTABLE;

CREATE or replace FUNCTION jsonb_text_mustache(
  j JSONb, 
  tpl text,
  r_sep text DEFAULT '', --  or E'\n'
  count_loops int DEFAULT 0
) RETURNS text AS $f$
       WITH blks AS (
        SELECT  x[1] vname, '{{#'||x[1]||'}}' op, '{{/'||x[1]||'}}' cl, x[2] as inner_blk
        FROM regexp_matches( tpl, '\{\{#([^\{\}]+)\}\}(.+?)\{\{/\1\}\}', 'g') t1(x)  -- only blocks
             RIGHT JOIN (SELECT true) nop1 ON true
       ), -- \blks
       blk_result AS (
        SELECT  replace( 
                  tpl,
                  COALESCE( op||inner_blk||cl, '' ),  -- recursive:
                  string_agg( CASE 
                    WHEN is_array OR is_true THEN r_sep||CASE 
                       WHEN count_loops<10 THEN jsonb_text_mustache(jitem,inner_blk,r_sep,count_loops+1)
                       ELSE inner_blk
                       END
                    ELSE '' 
                   END,  '')
                ) AS tpl_result
        FROM (
         SELECT *, jsonb_array_elements(
             CASE WHEN is_array THEN j->vname ELSE '[true]'::jsonb END
         ) AS jitem
         FROM blks, LATERAL (
           SELECT j?blks.vname AND jsonb_typeof(j->blks.vname)='array' AS is_array, 
                  j?blks.vname AND CASE
                     jsonb_typeof(j->blks.vname) WHEN 'boolean' THEN (j->vname)::boolean WHEN 'null' THEN false ELSE true
                  END AS is_true
         ) t3
        ) t4
        RIGHT JOIN (SELECT true) nop2 ON true
        GROUP BY tpl, op, inner_blk, cl
       ) -- \blk_result
       SELECT jsonb_text_mustache_placeholder(j,tpl_result)
       FROM blk_result
$f$ LANGUAGE SQL IMMUTABLE;
```