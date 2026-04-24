# SQL Cheatsheet — Limpeza de Dados

## Verificar duplicatas
```sql
SELECT coluna, COUNT(*) AS total
FROM tabela
GROUP BY coluna
HAVING COUNT(*) > 1;
```

## Remover duplicatas (BigQuery)
```sql
SELECT DISTINCT * FROM tabela;

-- Ou mantendo a primeira ocorrência:
SELECT * FROM (
  SELECT *, ROW_NUMBER() OVER (PARTITION BY coluna_id ORDER BY data) AS rn
  FROM tabela
)
WHERE rn = 1;
```

## Tratar valores nulos
```sql
-- Verificar nulos
SELECT * FROM tabela WHERE coluna IS NULL;

-- Substituir nulo por valor padrão
SELECT COALESCE(coluna, 'valor_padrao') FROM tabela;

-- Remover linhas com nulo
SELECT * FROM tabela WHERE coluna IS NOT NULL;
```

## Padronizar texto
```sql
SELECT UPPER(coluna) FROM tabela;   -- maiúsculas
SELECT LOWER(coluna) FROM tabela;   -- minúsculas
SELECT TRIM(coluna)  FROM tabela;   -- remove espaços extras
```

## Verificar formato de datas
```sql
-- BigQuery
SELECT PARSE_DATE('%Y-%m-%d', coluna_data) FROM tabela;
```

## Filtrar outliers
```sql
SELECT * FROM tabela
WHERE valor BETWEEN 0 AND 1000;
```
