# SQL Optimize Skill

Otimizar queries SQL para melhor performance.

---

## Trigger

Use esta skill quando:
- Query demora muito para executar
- Precisar processar grandes volumes
- Otimizar custos de processamento

---

## Workflow

### Passo 1: Coletar Query Original

Peça ao usuário:
- Query completa
- Tempo atual de execução
- Volume de dados esperado
- Contexto de uso (ad-hoc, dashboard, pipeline)

### Passo 2: Análise de Problemas

```sql
-- Verificar plano de execução
EXPLAIN EXTENDED [query]
```

#### Checklist de Problemas Comuns

```markdown
- [ ] SELECT * (colunas desnecessárias)
- [ ] Sem filtro de partição
- [ ] Funções em colunas de filtro
- [ ] Joins sem predicados eficientes
- [ ] Subconsultas correlacionadas
- [ ] DISTINCT desnecessário
- [ ] ORDER BY em grande volume
- [ ] Cartesian joins acidentais
```

### Passo 3: Aplicar Otimizações

#### 3.1 Filtros de Partição

```sql
-- Antes (full scan)
SELECT * FROM transactions WHERE YEAR(date) = 2024

-- Depois (partition pruning)
SELECT * FROM transactions WHERE dt >= '2024-01-01' AND dt < '2025-01-01'
```

#### 3.2 Projeção de Colunas

```sql
-- Antes
SELECT * FROM large_table

-- Depois
SELECT id, name, amount FROM large_table
```

#### 3.3 Eliminar Funções em Filtros

```sql
-- Antes (não usa índice)
SELECT * FROM users WHERE LOWER(email) = 'user@email.com'

-- Depois (se coluna armazenada em lowercase)
SELECT * FROM users WHERE email = 'user@email.com'
```

#### 3.4 Reescrever Subconsultas

```sql
-- Antes (subconsulta correlacionada - lenta)
SELECT *
FROM orders o
WHERE amount > (SELECT AVG(amount) FROM orders WHERE customer_id = o.customer_id)

-- Depois (window function)
SELECT *
FROM (
    SELECT *, AVG(amount) OVER (PARTITION BY customer_id) as avg_amount
    FROM orders
) t
WHERE amount > avg_amount
```

#### 3.5 Otimizar Joins

```sql
-- Antes (join em expressão)
SELECT * FROM a JOIN b ON LOWER(a.key) = LOWER(b.key)

-- Depois (normalizar dados previamente ou usar broadcast)
SELECT /*+ BROADCAST(b) */ * 
FROM a JOIN b ON a.key = b.key
```

#### 3.6 Usar CTEs para Legibilidade e Cache

```sql
WITH 
  filtered_data AS (
    SELECT * FROM large_table
    WHERE dt = '2024-01-01'
  ),
  
  aggregated AS (
    SELECT category, SUM(amount) as total
    FROM filtered_data
    GROUP BY category
  )

SELECT * FROM aggregated
```

### Passo 4: Verificar Melhoria

```sql
-- Comparar planos de execução
EXPLAIN COST [query_original]
EXPLAIN COST [query_otimizada]

-- Métricas a comparar
-- - Bytes scanned
-- - Stages
-- - Tasks
-- - Estimated rows
```

### Passo 5: Sugestões Adicionais

```markdown
## Otimizações de Infraestrutura

### Particionamento
- Particionar por data se queries filtram por período
- Considerar ZORDER em colunas frequentes de filtro

### Caching
- Usar CACHE TABLE para tabelas frequentemente acessadas
- Implementar materialized views para agregações recorrentes

### Estatísticas
- ANALYZE TABLE para atualizar estatísticas
- Ajuda o optimizer a escolher melhor plano
```

---

## Output

Forneça:
1. Query otimizada
2. Lista de mudanças aplicadas
3. Estimativa de melhoria
4. Sugestões adicionais (se aplicável)

---

## Exemplo de Uso

```
Usuário: Esta query demora 15 minutos:

SELECT *
FROM catalog.transactions t
JOIN catalog.customers c ON t.customer_id = c.id
WHERE YEAR(t.created_at) = 2024
AND c.status = 'active'

Assistente:

📊 Análise da Query Original:
- ❌ SELECT * (muitas colunas)
- ❌ YEAR() em filtro (full scan)
- ❌ Join sem hint de broadcast

✅ Query Otimizada:

WITH active_customers AS (
    SELECT id, name, segment
    FROM catalog.customers
    WHERE status = 'active'
)

SELECT 
    t.id,
    t.amount,
    t.created_at,
    c.name,
    c.segment
FROM catalog.transactions t
JOIN /*+ BROADCAST(c) */ active_customers c 
    ON t.customer_id = c.id
WHERE t.dt >= '2024-01-01' 
  AND t.dt < '2025-01-01'

Mudanças:
1. Filtro de partição (dt) ao invés de YEAR()
2. Projeção específica de colunas
3. CTE para pré-filtrar customers
4. Broadcast hint para tabela pequena

Estimativa: Redução de 15min → 2min (~85% melhoria)
```

---

## Anti-Patterns a Evitar

1. **SELECT *** - sempre projete colunas necessárias
2. **Funções em WHERE** - impede partition pruning
3. **OR em grande volume** - considere UNION ALL
4. **DISTINCT como band-aid** - corrija a causa raiz
5. **Joins sem filtros** - filtre antes de join quando possível
