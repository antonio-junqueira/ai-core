# PySpark Rules

Regras para processamento de dados em larga escala com PySpark.

---

## Inicialização

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F
from pyspark.sql.types import *

spark = SparkSession.builder.getOrCreate()
```

---

## Leitura de Dados

### Delta Lake

```python
df = spark.read.format("delta").load("path/to/delta")

df = spark.table("catalog.schema.table_name")
```

### Com Schema Explícito

```python
schema = StructType([
    StructField("id", StringType(), False),
    StructField("amount", DoubleType(), True),
    StructField("created_at", TimestampType(), True)
])

df = spark.read.schema(schema).parquet("path/to/data")
```

---

## Transformações

### Use Funções do Módulo F

```python
from pyspark.sql import functions as F

df = (
    df
    .withColumn("year", F.year("date"))
    .withColumn("amount_clean", F.coalesce(F.col("amount"), F.lit(0)))
    .filter(F.col("status") == "active")
)
```

### Evite UDFs Quando Possível

❌ **Não faça (lento):**
```python
@udf
def custom_logic(x):
    return x * 2

df = df.withColumn("doubled", custom_logic("amount"))
```

✅ **Faça:**
```python
df = df.withColumn("doubled", F.col("amount") * 2)
```

### Se Precisar de UDF, Use Pandas UDF

```python
from pyspark.sql.functions import pandas_udf
import pandas as pd

@pandas_udf("double")
def multiply_pandas(s: pd.Series) -> pd.Series:
    return s * 2

df = df.withColumn("doubled", multiply_pandas("amount"))
```

---

## Agregações

```python
from pyspark.sql import functions as F

result = (
    df
    .groupBy("category", "month")
    .agg(
        F.sum("amount").alias("total"),
        F.count("*").alias("count"),
        F.avg("amount").alias("average"),
        F.countDistinct("customer_id").alias("unique_customers")
    )
)
```

---

## Performance

### Particionamento

```python
df.repartition(100, "date")

df.coalesce(10)
```

### Cache Estratégico

```python
df_cached = df.filter(...).cache()
df_cached.count()  # força materialização
```

### Broadcast Joins

```python
from pyspark.sql.functions import broadcast

result = large_df.join(
    broadcast(small_df),
    on="key",
    how="left"
)
```

### Filter Pushdown

```python
df = (
    spark.read.format("delta")
    .load("path")
    .filter(F.col("dt") == "2024-01-01")  # pushdown para storage
)
```

---

## Window Functions

```python
from pyspark.sql.window import Window

window_spec = Window.partitionBy("customer_id").orderBy("date")

df = df.withColumn(
    "running_total",
    F.sum("amount").over(window_spec)
)

df = df.withColumn(
    "rank",
    F.row_number().over(window_spec)
)
```

---

## Escrita de Dados

### Delta Lake

```python
(
    df.write
    .format("delta")
    .mode("overwrite")
    .partitionBy("year", "month")
    .save("path/to/output")
)
```

### Com Opções de Merge

```python
from delta.tables import DeltaTable

delta_table = DeltaTable.forPath(spark, "path/to/delta")

(
    delta_table.alias("target")
    .merge(
        df.alias("source"),
        "target.id = source.id"
    )
    .whenMatchedUpdateAll()
    .whenNotMatchedInsertAll()
    .execute()
)
```

---

## Debugging

### Explain Plan

```python
df.explain(extended=True)
```

### Estatísticas

```python
df.describe().show()

df.summary().show()
```

### Verificar Partições

```python
print(f"Partitions: {df.rdd.getNumPartitions()}")
```

---

## Anti-Patterns

1. **collect() em dados grandes** - processe distribuído
2. **UDFs simples** - use funções built-in
3. **Muitas transformações narrow** - agrupe operações
4. **Ignorar skew** - monitore distribuição de chaves
5. **Cache excessivo** - libere com unpersist()
6. **Shuffle desnecessário** - minimize repartition/joins
