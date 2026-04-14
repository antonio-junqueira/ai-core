# Data Explore Skill

Workflow completo de exploração inicial de dados.

---

## Trigger

Use esta skill quando:
- Iniciando análise de novo dataset
- Precisar entender estrutura de dados desconhecidos
- Validar qualidade antes de análise profunda

---

## Workflow

### Passo 1: Identificar Fonte de Dados

Pergunte ao usuário:
- Qual tabela/arquivo analisar?
- Qual o contexto de negócio?
- Existem filtros iniciais (data, segmento)?

### Passo 2: Carregar Amostra

```python
# Para tabelas Databricks
df = spark.table("catalog.schema.table_name").limit(10000)

# Ou com filtro de partição
df = spark.sql("""
    SELECT * 
    FROM catalog.schema.table 
    WHERE dt >= date_sub(current_date(), 30)
    LIMIT 10000
""")
```

### Passo 3: Análise de Schema

```python
def analyze_schema(df):
    """Analisa estrutura do DataFrame."""
    print("=== SCHEMA ===")
    df.printSchema()
    
    print("\n=== COLUNAS ===")
    for col in df.columns:
        dtype = dict(df.dtypes)[col]
        print(f"  {col}: {dtype}")
    
    print(f"\n=== DIMENSÕES ===")
    print(f"Linhas: {df.count():,}")
    print(f"Colunas: {len(df.columns)}")
```

### Passo 4: Análise de Completude

```python
from pyspark.sql import functions as F

def analyze_nulls(df):
    """Analisa valores nulos por coluna."""
    total = df.count()
    
    null_analysis = []
    for col in df.columns:
        null_count = df.filter(F.col(col).isNull()).count()
        null_pct = (null_count / total) * 100
        null_analysis.append({
            'column': col,
            'nulls': null_count,
            'pct': null_pct
        })
    
    return pd.DataFrame(null_analysis).sort_values('pct', ascending=False)
```

### Passo 5: Análise de Distribuição

```python
def analyze_distributions(df, numeric_cols=None, categorical_cols=None):
    """Analisa distribuições das colunas."""
    
    # Numéricas
    if numeric_cols:
        print("=== NUMÉRICAS ===")
        df.select(numeric_cols).summary().show()
    
    # Categóricas
    if categorical_cols:
        print("=== CATEGÓRICAS ===")
        for col in categorical_cols:
            print(f"\n{col}:")
            df.groupBy(col).count().orderBy(F.desc("count")).show(10)
```

### Passo 5.5: Análise de Volumetria

Analise volume de entidades (clientes, contas) por dimensões temporais e categorias.

#### Perguntas a Responder:
- Há dias com volume de clientes muito diferente da média?
- Como os clientes estão distribuídos por categoria?
- Alguma categoria está crescendo/diminuindo ao longo do tempo?
- Qual é a granularidade da tabela (1 linha por cliente? por transação?)

#### 5.5.1 Volumetria Temporal (por data)

```python
def analyze_volume_by_date(df, id_col="customer__id", date_col="event_date"):
    """Analisa volume de IDs únicos por data para detectar anomalias."""
    volume = df.groupBy(date_col).agg(
        F.countDistinct(id_col).alias("unique_ids"),
        F.count("*").alias("total_rows")
    ).orderBy(date_col)
    
    # Estatísticas para detectar anomalias
    stats = volume.select(
        F.avg("unique_ids").alias("avg"),
        F.stddev("unique_ids").alias("std")
    ).collect()[0]
    
    # Marca dias com variação > 2 std
    threshold_lower = stats["avg"] - 2 * stats["std"]
    threshold_upper = stats["avg"] + 2 * stats["std"]
    
    return volume.withColumn(
        "anomaly",
        F.when((F.col("unique_ids") < threshold_lower) | 
               (F.col("unique_ids") > threshold_upper), "SIM").otherwise("NAO")
    )
```

#### 5.5.2 Volumetria por Categoria

```python
def analyze_volume_by_category(df, id_col="customer__id", category_cols=None):
    """Analisa distribuição de IDs únicos por categorias."""
    results = {}
    
    for cat_col in category_cols:
        volume = df.groupBy(cat_col).agg(
            F.countDistinct(id_col).alias("unique_ids"),
            F.count("*").alias("total_rows")
        ).withColumn(
            "rows_per_id", F.col("total_rows") / F.col("unique_ids")
        ).orderBy(F.desc("unique_ids"))
        
        results[cat_col] = volume
    
    return results
```

#### 5.5.3 Volumetria Cruzada (data x categoria)

```python
def analyze_volume_cross(df, id_col="customer__id", date_col="event_date", category_col=None):
    """Analisa volume de IDs por data segmentado por categoria."""
    return df.groupBy(date_col, category_col).agg(
        F.countDistinct(id_col).alias("unique_ids")
    ).orderBy(date_col, category_col)
```

#### 5.5.4 Análise de Chaves da Tabela

```python
def analyze_table_keys(df, potential_keys=["customer__id", "account__id", "id"]):
    """Analisa cardinalidade de diferentes chaves potenciais."""
    total = df.count()
    
    key_analysis = []
    for key in potential_keys:
        if key in df.columns:
            unique = df.select(key).distinct().count()
            key_analysis.append({
                "key": key,
                "unique_values": unique,
                "total_rows": total,
                "ratio": unique / total,
                "is_unique": unique == total
            })
    
    return pd.DataFrame(key_analysis)
```

### Passo 6: Identificar Anomalias

```python
def identify_anomalies(df, numeric_cols):
    """Identifica potenciais anomalias."""
    anomalies = []
    
    for col in numeric_cols:
        stats = df.select(
            F.min(col).alias('min'),
            F.max(col).alias('max'),
            F.avg(col).alias('avg'),
            F.stddev(col).alias('std')
        ).collect()[0]
        
        # Verifica valores extremos (> 3 std)
        lower = stats['avg'] - 3 * stats['std']
        upper = stats['avg'] + 3 * stats['std']
        
        outliers = df.filter(
            (F.col(col) < lower) | (F.col(col) > upper)
        ).count()
        
        if outliers > 0:
            anomalies.append({
                'column': col,
                'outliers': outliers,
                'range': f"[{stats['min']}, {stats['max']}]"
            })
    
    return anomalies
```

### Passo 7: Gerar Relatório

```markdown
## Relatório de Exploração

### Dataset
- **Tabela**: [nome]
- **Período**: [datas]
- **Registros**: [count]

### Schema
| Coluna | Tipo | Nulls % | Observações |
|--------|------|---------|-------------|
| col1   | string | 0% | OK |
| col2   | double | 5% | Verificar |

### Qualidade
- **Completude**: X% das colunas sem nulls
- **Unicidade**: Chaves únicas verificadas
- **Anomalias**: X outliers identificados

### Volumetria
- **Granularidade**: X linhas por customer__id (média)
- **Período**: [data_min] a [data_max]
- **Volume diário**: ~Y customers/dia (std: Z)
- **Anomalias temporais**: N dias com variação > 2 std

| Categoria | Customers | % do Total |
|-----------|-----------|------------|
| cat_a     | 100k      | 45%        |
| cat_b     | 80k       | 36%        |

### Próximos Passos
1. [Ação recomendada 1]
2. [Ação recomendada 2]
```

---

## Output

Ao final, forneça:
1. Resumo executivo do dataset
2. Tabela de qualidade por coluna
3. Principais descobertas
4. Recomendações para análise

---

## Exemplo de Uso

```
Usuário: Explore a tabela catalog.payments.transactions

Assistente: [Executa workflow completo e retorna relatório estruturado]
```
