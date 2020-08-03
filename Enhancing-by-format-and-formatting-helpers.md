PostgreSQL not offer "lambda" at PLpgSQL or SQL languages, and dynamic execution is not realiable and not faster tham lambds.
The main application for lambdas on mustache temaplates are as "format helper". To do some formating at postgreSQL strings we can use `format(template_with_formatHelpers, VARIADIC sql_array_input)`. For example:
```sql
    SELECT format('%1$s %2$15s %1$L %L', VARIADIC x) from (select ARRAY['first', 'second', '3']) t(x);
    -- first          second 'first' 'second'
```

Como o próprio Mustache já impõe limitações e demanda por escape da sintaxe `{{` ou `}}`, ideal é usar esse tipo de conversão intermediária com regular exppression fixa, `%\d\$[sLI]`, permitindo economizar processamento de espape do format.

Caso o espape do format seja requerido, ou executado como pre-processamento, Pode-se ainda criar uma função de biblioteca para a interpretação de sintaxe complementar, por exemplo para a formatação numérica, de datas, etc. Ver função `to_char()` e demais formatadores nativos do PostgreSQL.
