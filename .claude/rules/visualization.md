# Visualization Rules

Regras para criação de visualizações de dados efetivas.

---

## Princípios Gerais

### Escolha o Gráfico Certo

| Objetivo | Tipo de Gráfico |
|----------|-----------------|
| Comparar categorias | Bar chart |
| Mostrar tendência temporal | Line chart |
| Mostrar proporções | Pie/Donut (poucos itens), Stacked bar |
| Correlação entre variáveis | Scatter plot |
| Distribuição | Histogram, Box plot |
| Parte-todo | Treemap, Stacked bar |

### Hierarquia Visual

1. **Título claro**: O que o gráfico mostra
2. **Eixos rotulados**: Unidades e contexto
3. **Legenda**: Somente se necessário
4. **Anotações**: Destacar pontos importantes
5. **Fonte**: Origem dos dados

---

## Matplotlib

### Setup Padrão

```python
import matplotlib.pyplot as plt
import matplotlib.ticker as ticker

plt.style.use('seaborn-v0_8-whitegrid')

COLORS = {
    'primary': '#820AD1',  # Nubank purple
    'secondary': '#00A88F',
    'accent': '#FF5E5E',
    'neutral': '#666666'
}

def setup_figure(figsize=(10, 6)):
    fig, ax = plt.subplots(figsize=figsize)
    ax.spines['top'].set_visible(False)
    ax.spines['right'].set_visible(False)
    return fig, ax
```

### Bar Chart

```python
fig, ax = setup_figure()

ax.bar(categories, values, color=COLORS['primary'])
ax.set_xlabel('Categoria')
ax.set_ylabel('Valor (R$)')
ax.set_title('Receita por Categoria')

ax.yaxis.set_major_formatter(ticker.FuncFormatter(lambda x, _: f'R$ {x:,.0f}'))

plt.tight_layout()
plt.show()
```

### Line Chart

```python
fig, ax = setup_figure()

ax.plot(dates, values, color=COLORS['primary'], linewidth=2)
ax.fill_between(dates, values, alpha=0.3, color=COLORS['primary'])

ax.set_xlabel('Data')
ax.set_ylabel('Volume')
ax.set_title('Evolução do Volume Mensal')

plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```

---

## Plotly

### Setup

```python
import plotly.express as px
import plotly.graph_objects as go

TEMPLATE = 'plotly_white'
```

### Interactive Bar Chart

```python
fig = px.bar(
    df,
    x='category',
    y='value',
    title='Receita por Categoria',
    color_discrete_sequence=['#820AD1']
)

fig.update_layout(
    template=TEMPLATE,
    xaxis_title='Categoria',
    yaxis_title='Valor (R$)',
    showlegend=False
)

fig.show()
```

### Time Series

```python
fig = px.line(
    df,
    x='date',
    y='value',
    title='Evolução Temporal',
    color='category'
)

fig.update_layout(
    template=TEMPLATE,
    hovermode='x unified'
)

fig.show()
```

---

## Seaborn

### Heatmap de Correlação

```python
import seaborn as sns

plt.figure(figsize=(10, 8))
correlation_matrix = df.corr()

sns.heatmap(
    correlation_matrix,
    annot=True,
    cmap='RdYlBu_r',
    center=0,
    fmt='.2f'
)

plt.title('Matriz de Correlação')
plt.tight_layout()
plt.show()
```

### Distribution Plot

```python
fig, ax = plt.subplots(figsize=(10, 6))

sns.histplot(df['amount'], kde=True, ax=ax, color=COLORS['primary'])

ax.set_xlabel('Valor')
ax.set_ylabel('Frequência')
ax.set_title('Distribuição de Valores')

plt.show()
```

---

## Formatação de Números

```python
def format_currency(value):
    return f'R$ {value:,.2f}'.replace(',', 'X').replace('.', ',').replace('X', '.')

def format_percentage(value):
    return f'{value:.1%}'

def format_thousands(value):
    if value >= 1_000_000:
        return f'{value/1_000_000:.1f}M'
    elif value >= 1_000:
        return f'{value/1_000:.1f}K'
    return str(value)
```

---

## Acessibilidade

### Cores

- Use paletas colorblind-friendly
- Não dependa só de cor para diferenciar
- Mantenha contraste suficiente

```python
COLORBLIND_PALETTE = ['#0077BB', '#33BBEE', '#009988', '#EE7733', '#CC3311']
```

### Anotações

```python
ax.annotate(
    'Pico em Dezembro',
    xy=(peak_x, peak_y),
    xytext=(peak_x, peak_y + offset),
    arrowprops=dict(arrowstyle='->', color='gray'),
    fontsize=10
)
```

---

## Para Apresentações

### Dimensões Recomendadas

- **Slides**: 10x6 inches, 150 DPI
- **Dashboard**: 800x500 pixels
- **Relatório**: 8x5 inches, 300 DPI

### Salvar para Slides

```python
fig.savefig(
    'chart.png',
    dpi=150,
    bbox_inches='tight',
    facecolor='white',
    edgecolor='none'
)
```

---

## Anti-Patterns

1. **Gráficos 3D** - evite, distorcem percepção
2. **Muitas cores** - limite a 5-7 categorias
3. **Eixo Y truncado** - pode enganar
4. **Pie charts com muitas fatias** - use bar chart
5. **Dual Y-axis** - geralmente confunde
6. **Decoração excessiva** - mantenha simples
7. **Legendas desnecessárias** - rotule diretamente quando possível
