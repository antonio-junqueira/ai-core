# Statistics Rules

Regras para análises estatísticas e métricas.

---

## Estatísticas Descritivas

### Medidas de Centralidade

```python
import numpy as np
import pandas as pd
from scipy import stats

def describe_central_tendency(data):
    """Calcula medidas de tendência central."""
    return {
        'mean': np.mean(data),
        'median': np.median(data),
        'mode': stats.mode(data, keepdims=True).mode[0],
        'trimmed_mean': stats.trim_mean(data, 0.1)  # 10% trimmed
    }
```

### Medidas de Dispersão

```python
def describe_dispersion(data):
    """Calcula medidas de dispersão."""
    return {
        'std': np.std(data),
        'variance': np.var(data),
        'range': np.max(data) - np.min(data),
        'iqr': np.percentile(data, 75) - np.percentile(data, 25),
        'cv': np.std(data) / np.mean(data)  # coeficiente de variação
    }
```

### Percentis

```python
percentiles = [10, 25, 50, 75, 90, 95, 99]
for p in percentiles:
    value = np.percentile(data, p)
    print(f"P{p}: {value:,.2f}")
```

---

## Testes de Hipótese

### T-Test (Duas Amostras)

```python
from scipy import stats

def compare_groups(group_a, group_b, alpha=0.05):
    """Compara médias de dois grupos."""
    stat, p_value = stats.ttest_ind(group_a, group_b)
    
    result = {
        'statistic': stat,
        'p_value': p_value,
        'significant': p_value < alpha,
        'mean_a': np.mean(group_a),
        'mean_b': np.mean(group_b),
        'difference': np.mean(group_a) - np.mean(group_b)
    }
    
    return result
```

### Chi-Square (Independência)

```python
def test_independence(contingency_table, alpha=0.05):
    """Testa independência entre variáveis categóricas."""
    chi2, p_value, dof, expected = stats.chi2_contingency(contingency_table)
    
    return {
        'chi2': chi2,
        'p_value': p_value,
        'dof': dof,
        'significant': p_value < alpha
    }
```

### Mann-Whitney U (Não-paramétrico)

```python
def compare_distributions(sample_a, sample_b, alpha=0.05):
    """Compara distribuições sem assumir normalidade."""
    stat, p_value = stats.mannwhitneyu(sample_a, sample_b, alternative='two-sided')
    
    return {
        'statistic': stat,
        'p_value': p_value,
        'significant': p_value < alpha
    }
```

---

## Intervalos de Confiança

### Para Média

```python
def confidence_interval_mean(data, confidence=0.95):
    """Calcula intervalo de confiança para a média."""
    n = len(data)
    mean = np.mean(data)
    se = stats.sem(data)
    
    ci = stats.t.interval(confidence, n-1, loc=mean, scale=se)
    
    return {
        'mean': mean,
        'ci_lower': ci[0],
        'ci_upper': ci[1],
        'confidence': confidence
    }
```

### Para Proporção

```python
def confidence_interval_proportion(successes, total, confidence=0.95):
    """Calcula intervalo de confiança para proporção."""
    p = successes / total
    z = stats.norm.ppf((1 + confidence) / 2)
    se = np.sqrt(p * (1 - p) / total)
    
    return {
        'proportion': p,
        'ci_lower': max(0, p - z * se),
        'ci_upper': min(1, p + z * se),
        'confidence': confidence
    }
```

---

## Correlação

### Pearson (Linear)

```python
def correlation_analysis(x, y):
    """Analisa correlação linear."""
    r, p_value = stats.pearsonr(x, y)
    
    strength = 'fraca' if abs(r) < 0.3 else 'moderada' if abs(r) < 0.7 else 'forte'
    direction = 'positiva' if r > 0 else 'negativa'
    
    return {
        'r': r,
        'r_squared': r**2,
        'p_value': p_value,
        'interpretation': f'Correlação {strength} {direction}'
    }
```

### Spearman (Monotônica)

```python
rho, p_value = stats.spearmanr(x, y)
```

---

## Tamanho de Amostra

### Para Teste A/B

```python
from statsmodels.stats.power import TTestIndPower

def required_sample_size(effect_size, power=0.8, alpha=0.05):
    """Calcula tamanho de amostra necessário."""
    analysis = TTestIndPower()
    n = analysis.solve_power(
        effect_size=effect_size,
        power=power,
        alpha=alpha,
        ratio=1.0,
        alternative='two-sided'
    )
    return int(np.ceil(n))
```

### Effect Size (Cohen's d)

```python
def cohens_d(group_a, group_b):
    """Calcula Cohen's d effect size."""
    n1, n2 = len(group_a), len(group_b)
    var1, var2 = np.var(group_a, ddof=1), np.var(group_b, ddof=1)
    
    pooled_std = np.sqrt(((n1-1)*var1 + (n2-1)*var2) / (n1+n2-2))
    
    return (np.mean(group_a) - np.mean(group_b)) / pooled_std
```

---

## Boas Práticas

### Interpretação de P-Valores

| P-Value | Interpretação |
|---------|---------------|
| < 0.001 | Evidência muito forte |
| < 0.01 | Evidência forte |
| < 0.05 | Evidência moderada |
| >= 0.05 | Evidência insuficiente |

### Reportar Resultados

```python
def format_result(test_name, statistic, p_value, ci=None):
    """Formata resultado de teste estatístico."""
    significance = "p < 0.001" if p_value < 0.001 else f"p = {p_value:.3f}"
    
    result = f"{test_name}: statistic = {statistic:.3f}, {significance}"
    
    if ci:
        result += f", 95% CI [{ci[0]:.3f}, {ci[1]:.3f}]"
    
    return result
```

---

## Anti-Patterns

1. **P-hacking**: não ajuste análise até achar significância
2. **Ignorar tamanho de amostra**: sempre considere poder estatístico
3. **Confundir correlação com causalidade**
4. **Múltiplas comparações sem correção**: use Bonferroni
5. **Ignorar pressupostos**: verifique normalidade, homocedasticidade
6. **Reportar só p-value**: inclua effect size e IC
