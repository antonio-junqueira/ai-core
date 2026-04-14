# Business Metrics Rules

Regras para métricas de negócio e KPIs.

---

## Métricas Fundamentais

### Customer Metrics

```python
def calculate_customer_metrics(df):
    """Calcula métricas de clientes."""
    return {
        'total_customers': df['customer_id'].nunique(),
        'new_customers': df[df['is_new']]['customer_id'].nunique(),
        'active_customers': df[df['is_active']]['customer_id'].nunique(),
        'churn_rate': calculate_churn_rate(df)
    }
```

### Revenue Metrics

```python
def calculate_revenue_metrics(df):
    """Calcula métricas de receita."""
    return {
        'gross_revenue': df['amount'].sum(),
        'net_revenue': df[df['status'] == 'completed']['amount'].sum(),
        'arpu': df.groupby('customer_id')['amount'].sum().mean(),  # Average Revenue Per User
        'arppu': df[df['amount'] > 0].groupby('customer_id')['amount'].sum().mean()  # Paying users only
    }
```

### Transaction Metrics

```python
def calculate_transaction_metrics(df):
    """Calcula métricas de transações."""
    return {
        'total_transactions': len(df),
        'successful_rate': (df['status'] == 'success').mean(),
        'avg_ticket': df['amount'].mean(),
        'median_ticket': df['amount'].median(),
        'tpv': df['amount'].sum()  # Total Payment Volume
    }
```

---

## Métricas de Crescimento

### Month-over-Month (MoM)

```python
def calculate_mom(current, previous):
    """Calcula crescimento mês a mês."""
    if previous == 0:
        return None
    return (current - previous) / previous
```

### Year-over-Year (YoY)

```python
def calculate_yoy(df, metric_column, date_column):
    """Calcula crescimento ano a ano."""
    df['year'] = df[date_column].dt.year
    yearly = df.groupby('year')[metric_column].sum()
    
    yoy = yearly.pct_change()
    return yoy
```

### CAGR (Compound Annual Growth Rate)

```python
def calculate_cagr(initial_value, final_value, years):
    """Calcula taxa de crescimento anual composta."""
    if initial_value <= 0:
        return None
    return (final_value / initial_value) ** (1 / years) - 1
```

---

## Métricas de Retenção

### Cohort Analysis

```python
def build_cohort_retention(df, customer_col, date_col, event_col):
    """Constrói matriz de retenção por cohort."""
    df['cohort'] = df.groupby(customer_col)[date_col].transform('min').dt.to_period('M')
    df['period'] = df[date_col].dt.to_period('M')
    df['cohort_age'] = (df['period'] - df['cohort']).apply(lambda x: x.n)
    
    cohort_data = df.groupby(['cohort', 'cohort_age'])[customer_col].nunique().unstack()
    
    cohort_sizes = cohort_data.iloc[:, 0]
    retention = cohort_data.divide(cohort_sizes, axis=0)
    
    return retention
```

### Churn Rate

```python
def calculate_churn_rate(active_start, churned, active_end):
    """Calcula taxa de churn do período."""
    return churned / active_start

def calculate_monthly_churn(df, customer_col, date_col):
    """Calcula churn mensal baseado em atividade."""
    monthly_active = df.groupby(
        df[date_col].dt.to_period('M')
    )[customer_col].nunique()
    
    # Clientes que estavam ativos no mês anterior mas não no atual
    # (implementação simplificada)
    churn = 1 - (monthly_active / monthly_active.shift(1))
    return churn
```

---

## Métricas Financeiras

### Unit Economics

```python
def calculate_unit_economics(df):
    """Calcula métricas unitárias."""
    return {
        'cac': total_marketing_cost / new_customers,  # Customer Acquisition Cost
        'ltv': avg_revenue_per_customer * avg_customer_lifetime,  # Lifetime Value
        'ltv_cac_ratio': ltv / cac,  # Deve ser > 3
        'payback_months': cac / monthly_revenue_per_customer
    }
```

### Margin Analysis

```python
def calculate_margins(revenue, cogs, operating_expenses):
    """Calcula margens."""
    gross_profit = revenue - cogs
    operating_profit = gross_profit - operating_expenses
    
    return {
        'gross_margin': gross_profit / revenue,
        'operating_margin': operating_profit / revenue,
        'contribution_margin': (revenue - variable_costs) / revenue
    }
```

---

## Segmentação

### RFM Analysis

```python
def calculate_rfm(df, customer_col, date_col, amount_col, reference_date):
    """Calcula scores RFM."""
    rfm = df.groupby(customer_col).agg({
        date_col: lambda x: (reference_date - x.max()).days,  # Recency
        customer_col: 'count',  # Frequency
        amount_col: 'sum'  # Monetary
    }).rename(columns={
        date_col: 'recency',
        customer_col: 'frequency',
        amount_col: 'monetary'
    })
    
    # Score 1-5 para cada dimensão
    rfm['r_score'] = pd.qcut(rfm['recency'], 5, labels=[5,4,3,2,1])
    rfm['f_score'] = pd.qcut(rfm['frequency'].rank(method='first'), 5, labels=[1,2,3,4,5])
    rfm['m_score'] = pd.qcut(rfm['monetary'].rank(method='first'), 5, labels=[1,2,3,4,5])
    
    return rfm
```

---

## Formatação

### Display de Métricas

```python
def format_metric(value, metric_type):
    """Formata métrica para display."""
    formatters = {
        'currency': lambda v: f'R$ {v:,.2f}',
        'percentage': lambda v: f'{v:.1%}',
        'count': lambda v: f'{v:,.0f}',
        'ratio': lambda v: f'{v:.2f}x'
    }
    return formatters.get(metric_type, str)(value)
```

---

## Boas Práticas

1. **Defina métricas claramente**: documente cálculo exato
2. **Use períodos consistentes**: MoM, QoQ, YoY
3. **Considere sazonalidade**: compare períodos equivalentes
4. **Inclua contexto**: não apresente números isolados
5. **Monitore tendências**: não só valores absolutos
6. **Segmente análises**: médias podem esconder padrões

---

## Anti-Patterns

1. **Vanity metrics**: foque em métricas acionáveis
2. **Médias sem distribuição**: sempre analise dispersão
3. **Comparações injustas**: normalize quando necessário
4. **Ignorar outliers**: investigue anomalias
5. **Métricas conflitantes**: entenda trade-offs
