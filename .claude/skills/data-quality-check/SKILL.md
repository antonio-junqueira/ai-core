# Data Quality Check Skill

Validar qualidade de dataset sistematicamente.

---

## Trigger

Use esta skill quando:
- Antes de usar dataset em análise crítica
- Validar pipeline de dados
- Investigar problemas de qualidade

---

## Workflow

### Passo 1: Identificar Dataset

Pergunte ao usuário:
- Qual tabela/DataFrame validar?
- Quais colunas são críticas?
- Quais são as expectativas (nulls, ranges, etc)?

### Passo 2: Executar Validações

```python
from pyspark.sql import functions as F
from typing import List, Dict, Any

def run_quality_checks(df, config: Dict[str, Any]) -> Dict[str, Any]:
    """Executa todas as validações de qualidade."""
    
    results = {
        'passed': [],
        'failed': [],
        'warnings': []
    }
    
    # 1. Verificar volume
    total_rows = df.count()
    if config.get('min_rows') and total_rows < config['min_rows']:
        results['failed'].append(f"Volume abaixo do esperado: {total_rows:,} < {config['min_rows']:,}")
    else:
        results['passed'].append(f"Volume OK: {total_rows:,} registros")
    
    # 2. Verificar completude
    for col in config.get('required_columns', []):
        null_count = df.filter(F.col(col).isNull()).count()
        null_pct = (null_count / total_rows) * 100
        if null_count > 0:
            results['failed'].append(f"{col}: {null_pct:.2f}% nulls ({null_count:,})")
        else:
            results['passed'].append(f"{col}: sem nulls")
    
    # 3. Verificar unicidade
    for col in config.get('unique_columns', []):
        distinct = df.select(col).distinct().count()
        if distinct != total_rows:
            duplicates = total_rows - distinct
            results['failed'].append(f"{col}: {duplicates:,} duplicatas")
        else:
            results['passed'].append(f"{col}: valores únicos")
    
    # 4. Verificar ranges
    for col, (min_val, max_val) in config.get('ranges', {}).items():
        out_of_range = df.filter(
            (F.col(col) < min_val) | (F.col(col) > max_val)
        ).count()
        if out_of_range > 0:
            results['failed'].append(f"{col}: {out_of_range:,} fora do range [{min_val}, {max_val}]")
        else:
            results['passed'].append(f"{col}: dentro do range esperado")
    
    # 5. Verificar valores esperados
    for col, expected in config.get('expected_values', {}).items():
        actual = {row[0] for row in df.select(col).distinct().collect()}
        unexpected = actual - set(expected)
        if unexpected:
            results['warnings'].append(f"{col}: valores inesperados: {unexpected}")
        else:
            results['passed'].append(f"{col}: valores dentro do esperado")
    
    # 6. Verificar freshness
    if config.get('date_column'):
        max_date = df.agg(F.max(config['date_column'])).collect()[0][0]
        if config.get('max_age_days'):
            from datetime import datetime, timedelta
            threshold = datetime.now() - timedelta(days=config['max_age_days'])
            if max_date < threshold:
                results['failed'].append(f"Dados desatualizados: último registro em {max_date}")
            else:
                results['passed'].append(f"Dados atualizados: último registro em {max_date}")
    
    return results
```

### Passo 3: Configuração de Validações

```python
quality_config = {
    'min_rows': 1000,
    'required_columns': ['customer_id', 'transaction_date', 'amount'],
    'unique_columns': ['transaction_id'],
    'ranges': {
        'amount': (0, 1000000),
        'age': (18, 120)
    },
    'expected_values': {
        'status': ['pending', 'completed', 'failed', 'cancelled'],
        'country': ['BR']
    },
    'date_column': 'created_at',
    'max_age_days': 1
}
```

### Passo 4: Gerar Relatório

```markdown
# Relatório de Qualidade de Dados

## Dataset
- **Tabela**: catalog.schema.table
- **Data da Validação**: YYYY-MM-DD HH:MM
- **Registros**: X,XXX,XXX

## Resumo
- ✅ **Passed**: X checks
- ❌ **Failed**: X checks  
- ⚠️ **Warnings**: X checks

## Detalhes

### ✅ Validações OK
- Volume OK: 1,500,000 registros
- customer_id: sem nulls
- transaction_id: valores únicos

### ❌ Validações com Falha
- amount: 150 valores fora do range [0, 1000000]
- status: valores inesperados: {'unknown', 'error'}

### ⚠️ Avisos
- email: 5.2% nulls (não crítico)

## Recomendações
1. Investigar valores de amount fora do range
2. Mapear novos valores de status
3. Considerar tratamento de emails nulos

## Score de Qualidade
**85%** (17/20 checks passed)
```

### Passo 5: Ações Recomendadas

```python
def suggest_actions(results):
    """Sugere ações baseadas nos resultados."""
    actions = []
    
    for failure in results['failed']:
        if 'nulls' in failure:
            col = failure.split(':')[0]
            actions.append(f"Investigar origem de nulls em {col}")
        elif 'duplicatas' in failure:
            col = failure.split(':')[0]
            actions.append(f"Implementar deduplicação em {col}")
        elif 'fora do range' in failure:
            col = failure.split(':')[0]
            actions.append(f"Validar regra de negócio para {col}")
    
    return actions
```

---

## Output

Forneça:
1. Score geral de qualidade (%)
2. Lista de validações passed/failed
3. Ações recomendadas
4. Query/código para investigação

---

## Exemplo de Uso

```
Usuário: Valide a qualidade da tabela catalog.payments.transactions

Assistente:
Executando validações de qualidade...

📊 Score de Qualidade: 85%

✅ Passed (17):
- Volume OK: 2.5M registros
- transaction_id único
- amount sem nulls
...

❌ Failed (3):
- status: 150 valores 'unknown'
- amount: 23 valores negativos
- created_at: dados de há 3 dias

⚠️ Warnings (2):
- description: 12% nulls
- category: valor 'OTHER' em 40%

Recomendações:
1. Investigar status 'unknown' - query: [SQL]
2. Verificar amounts negativos - query: [SQL]
3. Validar pipeline de ingestão
```
