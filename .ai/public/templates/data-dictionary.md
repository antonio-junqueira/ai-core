# Dicionário de Dados: [Nome da Tabela/Dataset]

## Metadata

| Campo | Valor |
|-------|-------|
| **Tabela** | catalog.schema.table_name |
| **Descrição** | Breve descrição do propósito da tabela |
| **Owner** | team-name@nubank.com.br |
| **Última Atualização** | YYYY-MM-DD |
| **Frequência de Atualização** | Diária / Horária / Real-time |
| **Retenção** | X dias / meses / anos |

---

## Visão Geral

### Propósito

[Descreva para que serve esta tabela e em que contextos é utilizada]

### Principais Casos de Uso

1. [Caso de uso 1]
2. [Caso de uso 2]
3. [Caso de uso 3]

### Relacionamentos

```
┌─────────────────┐     ┌─────────────────┐
│   customers     │────<│  transactions   │
│  (customer_id)  │     │  (customer_id)  │
└─────────────────┘     └─────────────────┘
                              │
                              ▼
                        ┌─────────────────┐
                        │    products     │
                        │   (product_id)  │
                        └─────────────────┘
```

---

## Schema

### Colunas

| Coluna | Tipo | Nullable | PK/FK | Descrição |
|--------|------|----------|-------|-----------|
| `id` | STRING | Não | PK | Identificador único do registro |
| `customer_id` | STRING | Não | FK → customers.id | Identificador do cliente |
| `amount` | DOUBLE | Sim | - | Valor da transação em BRL |
| `status` | STRING | Não | - | Status do registro |
| `created_at` | TIMESTAMP | Não | - | Data/hora de criação |
| `updated_at` | TIMESTAMP | Sim | - | Data/hora da última atualização |
| `dt` | DATE | Não | Partition | Data de partição |

### Particionamento

| Tipo | Coluna(s) | Descrição |
|------|-----------|-----------|
| Partição | `dt` | Particionado por data |
| Z-Order | `customer_id` | Otimizado para queries por cliente |

---

## Detalhamento de Colunas

### `id`

- **Tipo**: STRING
- **Formato**: UUID v4
- **Exemplo**: `550e8400-e29b-41d4-a716-446655440000`
- **Regra de negócio**: Gerado automaticamente na criação do registro

### `status`

- **Tipo**: STRING
- **Valores possíveis**:

| Valor | Descrição | Frequência |
|-------|-----------|------------|
| `pending` | Aguardando processamento | ~5% |
| `completed` | Processado com sucesso | ~90% |
| `failed` | Falha no processamento | ~3% |
| `cancelled` | Cancelado pelo usuário | ~2% |

### `amount`

- **Tipo**: DOUBLE
- **Unidade**: BRL (Reais)
- **Range esperado**: 0.01 - 1,000,000.00
- **Tratamento de nulls**: Null indica valor não aplicável
- **Observações**: Valores negativos indicam estorno

### `created_at`

- **Tipo**: TIMESTAMP
- **Timezone**: UTC
- **Formato**: ISO 8601
- **Exemplo**: `2024-01-15T14:30:00.000Z`

---

## Qualidade dos Dados

### Métricas Atuais

| Coluna | Completude | Valores Únicos | Min | Max |
|--------|------------|----------------|-----|-----|
| id | 100% | 10,000,000 | - | - |
| customer_id | 100% | 500,000 | - | - |
| amount | 95% | - | 0.01 | 500,000 |
| status | 100% | 4 | - | - |

### Validações Aplicadas

- [ ] Chave primária única
- [ ] Foreign keys válidas
- [ ] Amounts positivos (exceto estornos)
- [ ] Datas no passado ou presente
- [ ] Status em lista de valores permitidos

### Problemas Conhecidos

| Issue | Descrição | Impacto | Workaround |
|-------|-----------|---------|------------|
| ISS-001 | 5% de nulls em amount | Baixo | Filtrar nulls em análises de valor |

---

## Linhagem de Dados

### Origem

```
[Sistema Origem] → [Pipeline ETL] → [Esta Tabela]
```

### Dependências Upstream

| Tabela | Tipo | Descrição |
|--------|------|-----------|
| raw.events | Source | Eventos brutos |
| catalog.customers | Lookup | Dados de clientes |

### Dependências Downstream

| Tabela/Dashboard | Tipo | Descrição |
|------------------|------|-----------|
| analytics.daily_summary | Derived | Agregação diária |
| Dashboard Operacional | Consumer | Métricas real-time |

---

## Exemplos de Uso

### Query Básica

```sql
SELECT 
    customer_id,
    COUNT(*) as transaction_count,
    SUM(amount) as total_amount
FROM catalog.schema.table_name
WHERE dt = current_date() - 1
  AND status = 'completed'
GROUP BY customer_id
```

### Join com Customers

```sql
SELECT 
    t.*,
    c.name,
    c.segment
FROM catalog.schema.table_name t
JOIN catalog.customers c ON t.customer_id = c.id
WHERE t.dt >= '2024-01-01'
```

---

## Contato e Suporte

| Papel | Contato |
|-------|---------|
| Owner | team-name@nubank.com.br |
| Slack | #channel-name |
| Documentação | [Link para Confluence] |

---

## Changelog

| Data | Versão | Alteração |
|------|--------|-----------|
| 2024-01-01 | 1.0 | Criação inicial |
| 2024-02-15 | 1.1 | Adicionada coluna `updated_at` |
