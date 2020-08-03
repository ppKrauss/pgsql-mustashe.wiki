PostgreSQL not offer "lambda" at PLpgSQL or SQL languages, and dynamic execution is not realiable and not faster tham lambds.
The main application for lambdas on mustache temaplates are as "format helper". To do some formating at postgreSQL strings we can use `format(template_with_formatHelpers, VARIADIC sql_array_input)`. For example:
```sql
    SELECT format('%1$s %2$15s %1$L %L', VARIADIC x) from (select ARRAY['first', 'second', '3']) t(x);
    -- first          second 'first' 'second'
```

Como o próprio Mustache já impõe limitações e demanda por escape da sintaxe `{{` ou `}}`, ideal é usar esse tipo de conversão intermediária com regular exppression fixa, `%\d\$[sLI]`, permitindo economizar processamento de espape do format.

Caso o espape do format seja requerido, ou executado como pre-processamento, Pode-se ainda criar uma função de biblioteca para a interpretação de sintaxe complementar, por exemplo para a formatação numérica, de datas, etc. Ver função `to_char()` e demais formatadores nativos do PostgreSQL. Lembrando que o formato do input é JSONb, a sintaxe desse complemento seria `%\d\$([sLI]|fn[A-Z][a-zA-Z0-9]+_)` com repertório das `fnFrom_to` definido por uma só função. 

Exemplos: `fnNumber_FM999999999990D9999` (função `to_char(x::float8,'FM999999999990D9999')`), `fnIsoDate_localeBr` (função `to_char(x::date,'DD/MM/YYYY')`), `fnNumber_currencyLocaleBr` (...), ...