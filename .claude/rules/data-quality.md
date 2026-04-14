# Data Quality Rules

Regras para validação e garantia de qualidade de dados.

---

## Validações Essenciais

### Completude (Nulls)

```python
def check_completeness(df, required_columns):
    """Verifica colunas obrigatórias sem nulls."""
    for col in required_columns:
        null_count = df.filter(F.col(col).isNull()).count()
        total = df.count()
        null_pct = (null_count / total) * 100
        print(f"{col}: {null_pct:.2f}% nulls ({null_count}/{total})")
        if null_pct > 0:
            raise ValueError(f"Coluna {col} tem nulls")
```

### Unicidade

```python
def check_uniqueness(df, key_columns):
    """Verifica se chaves são únicas."""
    total = df.count()
    distinct = df.select(key_columns).distinct().count()
    if total != distinct:
        duplicates = total - distinct
        raise ValueError(f"Encontradas {duplicates} duplicatas")
```

### Range de Valores

```python
def check_range(df, column, min_val, max_val):
    """Verifica se valores estão no range esperado."""
    out_of_range = df.filter(
        (F.col(column) < min_val) | (F.col(column) > max_val)
    ).count()
    if out_of_range > 0:
        raise ValueError(f"{out_of_range} valores fora do range [{min_val}, {max_val}]")
```

---

## Tratamento de Nulls

### Estratégias

```python
df = df.fillna(0, subset=['numeric_column'])

df = df.fillna('UNKNOWN', subset=['string_column'])

df = df.fillna({'col1': 0, 'col2': 'default'})

median_value = df.approxQuantile('amount', [0.5], 0.01)[0]
df = df.fillna(median_value, subset=['amount'])
```

### Documentar Tratamentos

```python
# Sempre documente decisões de tratamento de nulls
NULL_TREATMENT = {
    'amount': 'filled with 0 - represents no transaction',
    'category': 'filled with UNKNOWN - missing categorization',
    'date': 'rows dropped - date is required'
}
```

---

## Schema Evolution

### Verificar Schema Esperado

```python
def validate_schema(df, expected_schema):
    """Valida schema do DataFrame."""
    actual = set((f.name, str(f.dataType)) for f in df.schema.fields)
    expected = set((f.name, str(f.dataType)) for f in expected_schema.fields)
    
    missing = expected - actual
    extra = actual - expected
    
    if missing:
        raise ValueError(f"Colunas faltando: {missing}")
    if extra:
        print(f"Colunas extras (ignoradas): {extra}")
```

### Schema como Código

```python
EXPECTED_SCHEMA = StructType([
    StructField("customer_id", StringType(), nullable=False),
    StructField("amount", DoubleType(), nullable=True),
    StructField("created_at", TimestampType(), nullable=False),
])
```

---

## Detecção de Anomalias

### Outliers (IQR)

```python
def detect_outliers_iqr(df, column):
    """Detecta outliers usando método IQR."""
    quantiles = df.approxQuantile(column, [0.25, 0.75], 0.01)
    q1, q3 = quantiles[0], quantiles[1]
    iqr = q3 - q1
    lower_bound = q1 - 1.5 * iqr
    upper_bound = q3 + 1.5 * iqr
    
    outliers = df.filter(
        (F.col(column) < lower_bound) | (F.col(column) > upper_bound)
    )
    return outliers, lower_bound, upper_bound
```

### Distribuição Inesperada

```python
def check_distribution(df, column, expected_values):
    """Verifica se valores estão dentro do esperado."""
    actual_values = df.select(column).distinct().collect()
    actual_set = {row[0] for row in actual_values}
    
    unexpected = actual_set - set(expected_values)
    if unexpected:
        raise ValueError(f"Valores inesperados em {column}: {unexpected}")
```

---

## Freshness (Atualidade)

```python
def check_freshness(df, date_column, max_age_days=1):
    """Verifica se dados estão atualizados."""
    max_date = df.agg(F.max(date_column)).collect()[0][0]
    age = (datetime.now() - max_date).days
    
    if age > max_age_days:
        raise ValueError(f"Dados com {age} dias de atraso (máximo: {max_age_days})")
```

---

## Relatório de Qualidade

```python
def generate_quality_report(df):
    """Gera relatório completo de qualidade."""
    report = {
        'total_rows': df.count(),
        'columns': len(df.columns),
        'null_summary': {},
        'duplicates': None,
        'schema': df.schema.json()
    }
    
    for col in df.columns:
        null_count = df.filter(F.col(col).isNull()).count()
        report['null_summary'][col] = {
            'nulls': null_count,
            'pct': (null_count / report['total_rows']) * 100
        }
    
    return report
```

---

## Checklist de Validação

Antes de usar um dataset, verifique:

- [ ] **Completude**: Colunas obrigatórias sem nulls
- [ ] **Unicidade**: Chaves primárias únicas
- [ ] **Consistência**: Valores dentro do esperado
- [ ] **Atualidade**: Dados recentes
- [ ] **Schema**: Estrutura conforme esperado
- [ ] **Volume**: Quantidade de registros plausível
- [ ] **Referencial**: FKs válidas (quando aplicável)

---

## Anti-Patterns

1. **Ignorar nulls** - sempre trate explicitamente
2. **Assumir tipos** - valide schema
3. **Não documentar tratamentos** - registre decisões
4. **Validar só uma vez** - valide em cada etapa do pipeline
5. **Ignorar outliers** - analise e documente
