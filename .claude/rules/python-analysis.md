# Python Analysis Rules

Regras para análise de dados com Python, Pandas e NumPy.

---

## Pandas Best Practices

### Leitura de Dados

```python
import pandas as pd

df = pd.read_csv(
    'data.csv',
    dtype={'id': str, 'amount': float},
    parse_dates=['created_at'],
    usecols=['id', 'amount', 'created_at']
)
```

### Exploração Inicial

```python
def explore_dataframe(df: pd.DataFrame) -> None:
    """Exploração padrão de DataFrame."""
    print(f"Shape: {df.shape}")
    print(f"\nDtypes:\n{df.dtypes}")
    print(f"\nNulls:\n{df.isnull().sum()}")
    print(f"\nDescribe:\n{df.describe()}")
    print(f"\nHead:\n{df.head()}")
```

### Evite Loops - Use Vetorização

❌ **Não faça:**
```python
for i, row in df.iterrows():
    df.loc[i, 'new_col'] = row['col1'] + row['col2']
```

✅ **Faça:**
```python
df['new_col'] = df['col1'] + df['col2']
```

---

## Manipulação de Dados

### Method Chaining

```python
result = (
    df
    .query('status == "active"')
    .assign(month=lambda x: x['date'].dt.to_period('M'))
    .groupby('month')
    .agg(total=('amount', 'sum'))
    .reset_index()
)
```

### Tratamento de Nulls

```python
df['col'] = df['col'].fillna(0)

df = df.dropna(subset=['required_column'])

df['col'] = df['col'].fillna(df['col'].median())
```

### Agregações

```python
agg_df = df.groupby('category').agg(
    total=('amount', 'sum'),
    count=('id', 'count'),
    avg=('amount', 'mean')
).reset_index()
```

---

## Performance

### Use Categorias para Strings Repetitivas

```python
df['status'] = df['status'].astype('category')
```

### Evite Append em Loops

❌ **Não faça:**
```python
result = pd.DataFrame()
for chunk in chunks:
    result = result.append(chunk)
```

✅ **Faça:**
```python
result = pd.concat(chunks, ignore_index=True)
```

### Query vs Boolean Indexing

```python
df.query('age > 30 and status == "active"')

df[(df['age'] > 30) & (df['status'] == 'active')]
```

---

## NumPy

### Operações Vetorizadas

```python
import numpy as np

arr = np.array([1, 2, 3, 4, 5])
result = np.where(arr > 3, arr * 2, arr)
```

### Broadcasting

```python
matrix = np.random.rand(100, 10)
normalized = (matrix - matrix.mean(axis=0)) / matrix.std(axis=0)
```

---

## Type Hints

```python
from typing import List, Dict, Optional
import pandas as pd

def process_data(
    df: pd.DataFrame,
    columns: List[str],
    filters: Optional[Dict[str, str]] = None
) -> pd.DataFrame:
    """Processa DataFrame com filtros opcionais."""
    ...
```

---

## Estrutura de Análise

```python
# 1. Imports
import pandas as pd
import numpy as np
from typing import List, Dict

# 2. Constantes
DATE_COLUMN = 'created_at'
AMOUNT_COLUMN = 'amount'

# 3. Funções auxiliares
def load_data(path: str) -> pd.DataFrame:
    ...

def clean_data(df: pd.DataFrame) -> pd.DataFrame:
    ...

def analyze(df: pd.DataFrame) -> pd.DataFrame:
    ...

# 4. Execução principal
if __name__ == '__main__':
    df = load_data('data.csv')
    df_clean = clean_data(df)
    results = analyze(df_clean)
```

---

## Reprodutibilidade

```python
import random
import numpy as np

SEED = 42
random.seed(SEED)
np.random.seed(SEED)
```

---

## Anti-Patterns

1. **iterrows() para transformações** - use vetorização
2. **Modificação durante iteração** - crie novas colunas
3. **Ignorar dtypes** - especifique tipos na leitura
4. **Não verificar duplicatas** - sempre valide
5. **Hardcoded magic numbers** - use constantes nomeadas
