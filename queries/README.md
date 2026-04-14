# Queries SQL

Este diretório contém queries SQL organizadas por propósito.

## Estrutura

```
queries/
├── exploration/     # Queries de exploração
├── analysis/        # Queries de análise
├── reports/         # Queries para relatórios
└── utils/           # Queries utilitárias
```

## Convenções

### Nomenclatura

```
[categoria]_[descrição].sql

Exemplos:
exploration_customer_profile.sql
analysis_monthly_revenue.sql
report_daily_kpis.sql
```

### Template de Query

```sql
-- =============================================================================
-- Query: [Nome descritivo]
-- Author: nome@nubank.com.br
-- Date: YYYY-MM-DD
-- Objective: [O que esta query faz]
-- 
-- Parameters:
--   {{start_date}} - Data inicial (YYYY-MM-DD)
--   {{end_date}}   - Data final (YYYY-MM-DD)
--
-- Dependencies:
--   - catalog.schema.table1
--   - catalog.schema.table2
--
-- Output:
--   [Descrição das colunas de output]
-- =============================================================================

WITH base_data AS (
    SELECT *
    FROM catalog.schema.table
    WHERE dt BETWEEN '{{start_date}}' AND '{{end_date}}'
),

transformed AS (
    SELECT 
        column1,
        column2,
        SUM(amount) as total
    FROM base_data
    GROUP BY 1, 2
)

SELECT * FROM transformed
ORDER BY total DESC
```

## Boas Práticas

1. **Documente no header** - propósito, parâmetros, dependências
2. **Use CTEs** para legibilidade
3. **Filtre partições primeiro** para performance
4. **Especifique colunas** - evite SELECT *
5. **Comente lógica complexa** inline
6. **Versionamento** - descreva mudanças em commits
