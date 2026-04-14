# SQL Analysis Rules

Regras para escrita de queries SQL em análises de dados.

---

## Estrutura de Queries

### Use CTEs para Legibilidade

```sql
WITH 
  base_data AS (
    SELECT *
    FROM catalog.schema.table
    WHERE date_column >= '2024-01-01'
  ),
  
  aggregated AS (
    SELECT 
      dimension,
      COUNT(*) as count,
      SUM(amount) as total
    FROM base_data
    GROUP BY dimension
  )

SELECT * FROM aggregated;
```

### Evite Subconsultas Aninhadas

❌ **Não faça:**
```sql
SELECT * FROM (
  SELECT * FROM (
    SELECT * FROM table WHERE x = 1
  ) WHERE y = 2
) WHERE z = 3
```

✅ **Faça:**
```sql
WITH 
  step1 AS (SELECT * FROM table WHERE x = 1),
  step2 AS (SELECT * FROM step1 WHERE y = 2)
SELECT * FROM step2 WHERE z = 3
```

---

## Performance

### Filtros de Partição Primeiro

Sempre filtre por colunas de partição no início:

```sql
SELECT *
FROM catalog.schema.table
WHERE dt BETWEEN '2024-01-01' AND '2024-01-31'  -- partição primeiro
  AND status = 'active'                          -- depois outros filtros
```

### Evite SELECT *

Especifique colunas explicitamente:

```sql
SELECT 
  customer_id,
  transaction_date,
  amount
FROM transactions
```

### Limite em Explorações

Sempre use LIMIT em queries exploratórias:

```sql
SELECT * FROM large_table LIMIT 1000
```

---

## Joins

### Especifique Tipo de Join

```sql
SELECT a.*, b.name
FROM table_a a
LEFT JOIN table_b b ON a.id = b.id  -- explícito
```

### Cuidado com Duplicatas em Joins

Verifique cardinalidade antes de joins:

```sql
-- Verificar se é 1:1
SELECT id, COUNT(*) 
FROM table 
GROUP BY id 
HAVING COUNT(*) > 1
```

---

## Agregações

### Use COALESCE para Nulls

```sql
SELECT 
  category,
  COALESCE(SUM(amount), 0) as total
FROM transactions
GROUP BY category
```

### Agregações Condicionais

```sql
SELECT
  COUNT(CASE WHEN status = 'active' THEN 1 END) as active_count,
  COUNT(CASE WHEN status = 'inactive' THEN 1 END) as inactive_count
FROM users
```

---

## Convenções

### Nomes em snake_case

```sql
SELECT 
  customer_id,
  first_name,
  created_at
FROM customers
```

### Indentação Consistente

- Keywords em maiúsculas (SELECT, FROM, WHERE)
- Colunas indentadas
- Operadores alinhados

### Comentários

```sql
-- Objetivo: Calcular receita mensal por produto
-- Autor: nome@nubank.com.br
-- Data: 2024-01-15

SELECT 
  product_id,
  DATE_TRUNC('month', created_at) as month,
  SUM(amount) as revenue
FROM orders
WHERE status = 'completed'  -- exclui cancelados
GROUP BY 1, 2
```

---

## Anti-Patterns a Evitar

1. **SELECT * em produção** - sempre especifique colunas
2. **Funções em colunas de filtro** - impede uso de índices
3. **DISTINCT desnecessário** - indica problema na query
4. **OR em grande volume** - considere UNION ALL
5. **Cartesian joins** - sempre use ON clause
