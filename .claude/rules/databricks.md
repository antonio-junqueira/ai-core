# Databricks Rules

Regras para uso de Databricks, notebooks e Unity Catalog.

---

## Notebooks

### Estrutura Padrão

```python
# MAGIC %md
# MAGIC # Título da Análise
# MAGIC 
# MAGIC **Objetivo**: Descrição do objetivo
# MAGIC 
# MAGIC **Autor**: nome@nubank.com.br
# MAGIC 
# MAGIC **Data**: 2024-01-15
```

### Células de Setup

```python
# Setup - primeira célula
from pyspark.sql import functions as F
from pyspark.sql.window import Window
import pandas as pd
import matplotlib.pyplot as plt

# Configurações
spark.conf.set("spark.sql.adaptive.enabled", "true")
```

### Widgets para Parâmetros

```python
dbutils.widgets.text("start_date", "2024-01-01")
dbutils.widgets.text("end_date", "2024-01-31")
dbutils.widgets.dropdown("environment", "dev", ["dev", "staging", "prod"])

start_date = dbutils.widgets.get("start_date")
end_date = dbutils.widgets.get("end_date")
```

---

## Unity Catalog

### Nomenclatura de Tabelas

```
catalog.schema.table_name
```

- **catalog**: ambiente/domínio (ex: nubank_prod, sandbox)
- **schema**: área de negócio (ex: credit, payments)
- **table_name**: snake_case descritivo

### Leitura de Tabelas

```python
df = spark.table("catalog.schema.table_name")

# Com filtro de partição
df = spark.sql("""
    SELECT * 
    FROM catalog.schema.table_name
    WHERE dt >= '2024-01-01'
""")
```

### Verificar Permissões

```sql
SHOW GRANTS ON TABLE catalog.schema.table_name
```

---

## Delta Lake

### Time Travel

```python
df_yesterday = spark.read.format("delta").option(
    "timestampAsOf", "2024-01-14"
).table("catalog.schema.table")

df_version = spark.read.format("delta").option(
    "versionAsOf", 5
).table("catalog.schema.table")
```

### Histórico

```sql
DESCRIBE HISTORY catalog.schema.table_name
```

### Otimização

```sql
OPTIMIZE catalog.schema.table_name ZORDER BY (column1, column2)
```

---

## Clusters

### Seleção de Cluster

- **Interactive clusters**: para desenvolvimento e exploração
- **Job clusters**: para execução agendada em produção
- **SQL Warehouses**: para queries SQL ad-hoc

### Boas Práticas

1. Use clusters compartilhados para exploração
2. Configure autoscaling para workloads variáveis
3. Monitore custos no cluster dashboard
4. Termine clusters quando não estiver usando

---

## SQL no Databricks

### Usar %sql Magic

```sql
%sql
SELECT 
  customer_id,
  SUM(amount) as total
FROM catalog.schema.transactions
WHERE dt BETWEEN '2024-01-01' AND '2024-01-31'
GROUP BY customer_id
```

### Criar Views Temporárias

```python
df.createOrReplaceTempView("temp_analysis")
```

```sql
%sql
SELECT * FROM temp_analysis WHERE amount > 1000
```

---

## Secrets

### Acessar Secrets

```python
secret_value = dbutils.secrets.get(
    scope="my-scope",
    key="my-secret"
)
```

### Listar Scopes

```python
dbutils.secrets.listScopes()
```

---

## File System (DBFS)

### Operações Básicas

```python
dbutils.fs.ls("/path/to/directory")

dbutils.fs.head("/path/to/file", 1000)

dbutils.fs.cp("/source", "/destination")
```

### Montar Storage

```python
dbutils.fs.mount(
    source="abfss://container@storage.dfs.core.windows.net/",
    mount_point="/mnt/data"
)
```

---

## Debugging

### Exibir DataFrame

```python
display(df)

df.show(100, truncate=False)
```

### Spark UI

- Acessar via "Spark UI" no menu do cluster
- Verificar plano de execução
- Analisar stages e tasks
- Identificar data skew

---

## Boas Práticas

1. **Documente notebooks** com cells markdown
2. **Use widgets** para parâmetros configuráveis
3. **Evite hardcode** de paths e datas
4. **Limpe temp views** ao final
5. **Verifique permissões** antes de acessar tabelas
6. **Use Delta Lake** para tabelas persistentes
7. **Monitore custos** de cluster
